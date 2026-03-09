# CEX-DEX 做市策略代码学习笔记

这份文档面向想读懂 Hummingbot 中 **CEX-DEX 做市**代码的人。

这里对应的代码目录是：

- `hummingbot/strategy/cross_exchange_market_making/`

它的核心思想不是“在两边同时主动做市”，而是：

1. **在 maker 侧挂单**，争取吃到更好的挂单价格；
2. **在 taker 侧对冲**，把 maker 成交后暴露出来的仓位风险快速对掉；
3. 只在“预计还有利润”的情况下继续挂单或重新挂单。

如果把场景说得更直白一点，就是：

- 你把单挂在一个更适合做市的市场上（常见是 CEX，也可以是别的支持 maker 的市场）；
- 一旦有人把你的挂单吃掉，你立刻去另一个市场（常见是 DEX / AMM / Gateway 市场，也可以是其他 taker 市场）把风险平掉；
- 这样你赚的是 **maker 报价和 taker 对冲价格之间的差值**，而不是裸露方向风险。

---

## 1. 先看哪几个文件

如果你只想先抓主线，建议按这个顺序看：

### 1.1 启动入口

- `hummingbot/strategy/cross_exchange_market_making/start.py`

这个文件负责：

- 读取配置；
- 初始化 maker / taker 两个市场；
- 组装策略运行时需要的数据结构；
- 创建 `CrossExchangeMarketMakingStrategy` 实例并调用 `init_params(...)`。

你可以把它理解成“把策略接上线”的地方。

### 1.2 配置模型

- `hummingbot/strategy/cross_exchange_market_making/cross_exchange_market_making_config_map_pydantic.py`

这个文件负责定义策略参数，比如：

- `min_profitability`：最低利润要求；
- `order_amount`：每次下单量；
- `slippage_buffer`：对冲时给 taker 单预留的滑点；
- `order_refresh_mode`：挂单刷新方式；
- `conversion_rate_mode`：maker / taker 交易对不完全一致时的换算方式。

你可以把它理解成“这套策略允许你调哪些旋钮”。

### 1.3 主策略

- `hummingbot/strategy/cross_exchange_market_making/cross_exchange_market_making.py`

这是最核心的文件，基本所有设计都在这里。

最值得优先关注的方法有：

- `tick(...)`
- `main(...)`
- `process_market_pair(...)`
- `get_market_making_size(...)`
- `get_market_making_price(...)`
- `did_fill_order(...)`
- `check_and_hedge_orders(...)`
- `check_if_still_profitable(...)`

### 1.4 关键数据结构

- `hummingbot/strategy/maker_taker_market_pair.py`
- `hummingbot/strategy/market_trading_pair_tuple.py`
- `hummingbot/strategy/cross_exchange_market_making/order_id_market_pair_tracker.pyx`

这几个文件负责把“maker 市场 / taker 市场 / 订单 / 市场对”的关系组织起来。

---

## 2. 一句话理解这套策略

这套策略本质上是在做一件事：

> **用 taker 市场的可成交价格，反推出 maker 市场应该挂什么价格与挂多大。**

所以它不是先拍脑袋决定“我要挂 100 的 bid / 101 的 ask”，而是先问：

- 如果我在 taker 侧立刻对冲，能用什么价格成交？
- 扣掉我要求的最小利润后，maker 侧最多/最少能挂到什么价？
- 我的 maker / taker 两边余额是否支持这个单子？
- 如果 maker 这边真的成交了，taker 那边是否还能及时对冲？

你可以把它理解成一个 **“先想退出价格，再决定进入价格”** 的做市模型。

---

## 3. 核心角色：maker 与 taker

在这套设计里，“maker / taker”是策略角色，不一定死等于某个固定市场类型。

### maker 侧做什么？

maker 侧负责：

- 把 bid / ask 挂在订单簿上；
- 尽量吃到挂单优势；
- 作为利润来源的“报价端”。

### taker 侧做什么？

taker 侧负责：

- 在 maker 单成交后，立刻反向下单；
- 把仓位风险锁住；
- 作为“对冲端”和“真实退出价格”的参考。

### 为什么这特别适合 CEX-DEX？

因为很多时候：

- CEX 的订单簿深度、挂撤单体验更适合做 maker；
- DEX / AMM 更适合作为对冲或搬仓的一侧；
- 但 DEX 会有滑点、Gas、链上确认等额外成本。

代码里也能看出这一点：

- `is_gateway_market(...)` 会识别 taker 是否是 Gateway 市场；
- 如果 taker 是链上 / AMM 市场，策略会特别处理：
  - `get_order_price(...)`
  - 网络手续费 `network_transaction_fee`
  - `slippage_buffer`

所以这套代码的设计明显是在照顾 **“一边像 CEX，一边像 DEX”** 的混合场景。

---

## 4. 运行主线：程序每一轮在做什么

最重要的入口是 `tick(...)`。

你可以把它理解成：**每个时钟周期，策略都重新检查一次“我现在应该不应该挂单、撤单、重挂、对冲”**。

整体流程大致是：

```text
tick()
  ├─ 检查市场是否 ready
  ├─ 检查汇率是否 ready
  ├─ 如有需要，更新 gateway 报价
  └─ main()
       └─ process_market_pair()
            ├─ 检查已有 maker 单是否要撤
            ├─ 检查是否还能继续保留
            └─ 如果没有单，就尝试创建新的 maker 单
```

### 4.1 `tick(...)`

`tick(...)` 主要负责“总控”：

- 市场是否准备好；
- 换汇数据是否准备好；
- 网络状态是否正常；
- 是否需要去刷新 gateway 报价；
- 是否可以启动这一轮主逻辑。

这里很像一个调度器，而不是交易逻辑本身。

### 4.2 `main(...)`

`main(...)` 会把当前活跃的 maker 订单整理好，然后对每个 `market_pair` 调用：

- `process_market_pair(...)`

也就是说，真正的交易决策在 `process_market_pair(...)`。

### 4.3 `process_market_pair(...)`

这个方法的思路非常重要。它做两类事：

1. **先处理旧单**
2. **再决定要不要挂新单**

具体来说，它会：

- 采样价格；
- 遍历当前 maker 活跃订单；
- 检查这些订单：
  - 现在还赚钱吗？
  - 余额还够不够？
  - 价格有没有漂移？
- 如果需要，先撤掉旧单；
- 如果当前 bid / ask 缺失，再尝试创建新单。

这是一种很经典的交易系统设计：

> **先维护已有状态，再创建新状态。**

这样可以避免一边旧单没处理完，一边又乱下新单。

---

## 5. 这套策略最关键的设计思想

下面是我认为最值得学习的几个设计点。

### 5.1 用 `MakerTakerMarketPair` 抽象两边市场

`MakerTakerMarketPair` 很简单，但非常关键。

它把一个策略实例真正关心的内容明确成：

- maker 市场及交易对；
- taker 市场及交易对。

好处是：

- 策略逻辑不需要写死某个交易所名字；
- 代码会一直围绕“角色”来思考，而不是围绕“Binance / Uniswap”这种具体实现来思考；
- 后面做价格、余额、对冲时，逻辑会更统一。

这是一个非常值得学习的设计思路：  
**先把“角色”抽象清楚，再写策略行为。**

### 5.2 价格不是凭空定的，而是从对冲价格倒推

`get_market_making_price(...)` 是这套策略的灵魂之一。

它不是看 maker 市场随便挂一个价，而是：

1. 先算 taker 侧如果现在立刻对冲，大概会成交在什么价格；
2. 再把这个价格换算到 maker 的计价单位；
3. 最后叠加 `min_profitability`，得到 maker 应该挂的价格。

以 maker bid 为例，思路是：

- maker 买入；
- 未来需要在 taker 卖出对冲；
- 所以 maker 买价必须足够低，低到 taker 卖出后仍然有利润。

对应代码里就是类似：

- 先取 taker 可卖出的价格；
- 再做汇率换算；
- 最后用 `taker_price / (1 + min_profitability)` 倒推 maker bid。

这背后的思想非常实用：

> **maker 挂单价格 = taker 可对冲价格 - 利润空间 - 各种摩擦成本**

### 5.3 下单量也不是固定值，而是“理想值”和“可行值”的最小值

`get_market_making_size(...)` 的思路也很值得学。

它先得到一个基础下单量：

- 如果配置了 `order_amount`，就用固定值；
- 否则按组合比例限制来算。

然后继续问几个现实问题：

- maker 这边余额够吗？
- taker 这边对冲余额够吗？
- 考虑滑点后还能不能成交？
- 量化到交易所精度后还有没有意义？

最后真正下单量通常会变成多个限制条件里的最小值。

这体现出一个很成熟的工程思路：

> **策略想做多大，不等于系统真正能做多大。**

### 5.4 先赚钱，再考虑挂得“漂亮”

`adjust_order_enabled` 和价格采样逻辑说明：

- 策略先保证订单有利润空间；
- 在这个前提下，再尽量把价格贴近 maker 订单簿顶端，提高成交概率。

所以它会结合：

- taker 对冲价格；
- `min_profitability`；
- maker 顶部买一 / 卖一；
- 历史价格采样窗口。

这说明代码不是单纯在追最优排队位置，而是在做一个平衡：

- **先保证可对冲且有利润**
- **再优化 maker 侧报价竞争力**

### 5.5 用历史价格采样，减少因为瞬时噪声频繁撤单

`take_suggested_price_sample(...)` 和 `get_top_bid_ask_from_price_samples(...)` 的设计很实用。

它们不是只盯着“这一瞬间”的最优价，而是保留一个短窗口样本：

- bid 取样本中的较大值；
- ask 取样本中的较小值。

你可以把它理解成一种轻量版的抗抖动机制。

作用是：

- 避免被短暂跳动的盘口骗着频繁重挂；
- 降低撤单重挂过于敏感的问题；
- 让 maker 报价更稳定。

再配合 `anti_hysteresis_duration`，就形成了两个层次的“降噪”：

1. **价格采样**：降低瞬时噪声影响；
2. **反迟滞时间**：限制调整频率。

这也是非常典型的交易系统设计：  
**策略逻辑不只要会算，还要抗噪音。**

### 5.6 maker 成交之后，不是“结束”，而是“对冲开始”

很多初学者会误以为：

> maker 单成交 = 策略完成一次交易

但在这个策略里并不是。

真正完整的一轮是：

1. maker 单成交；
2. 系统收到成交事件；
3. 把成交记录存起来；
4. 调用 `check_and_hedge_orders(...)`；
5. 在 taker 侧发出反向订单；
6. taker 对冲完成后，才算把风险真正锁住。

这说明这套策略是典型的 **事件驱动 + 状态跟踪** 设计，而不是“下单后就不管”的脚本式设计。

---

## 6. maker 成交后，代码如何对冲

这部分是整个策略最核心的闭环。

### 6.1 事件入口：`did_fill_order(...)`

当订单成交时，`did_fill_order(...)` 会先判断：

- 这是不是 maker 订单的成交？
- 这个成交事件以前有没有处理过？

如果是新的 maker 成交，就进入：

- `hedge_filled_maker_order(...)`

### 6.2 先记录，再对冲

`hedge_filled_maker_order(...)` 不会立刻拍脑袋下一笔单，而是先把成交记录放到：

- `_order_fill_buy_events`
- `_order_fill_sell_events`

这样做的好处是：

- 能处理部分成交；
- 能把多次 fill 累积起来；
- 后续统一决定是否达到最小下单量、余额是否足够、是否该一次性对冲。

### 6.3 真正的对冲：`check_and_hedge_orders(...)`

这里会把“还没被对冲的 maker 成交”汇总起来，然后分两种情况：

#### 情况 A：maker buy 成交

说明你已经买入了资产，需要去 taker **卖出** 对冲。

#### 情况 B：maker sell 成交

说明你已经卖出了资产，需要去 taker **买入** 对冲。

这个函数会继续考虑：

- taker 余额够不够；
- 量化后是否达到最小下单量；
- 滑点缓冲是否足够；
- 对冲订单价格应该怎么加 buffer。

如果对冲单失败、取消或过期，代码还会通过：

- `did_cancel_order(...)`
- `did_fail_order(...)`
- `did_expire_order(...)`

去重新尝试 hedging。

这说明作者在设计上非常清楚一件事：

> **对冲才是真正的风险关闭动作，所以失败后不能轻易放弃。**

---

## 7. 利润、滑点、Gas、换汇是怎么一起考虑的

这也是 CEX-DEX 场景里最值得学习的地方。

### 7.1 最低利润门槛

`min_profitability` 决定策略至少要留出多少利润空间。

它不是最终真实净利润，但它是报价时的最基本门槛。

### 7.2 滑点缓冲

`slippage_buffer` 主要用在 taker 侧对冲单。

原因很现实：

- maker 成交之后，你在 taker 侧通常更在意“尽快成交”；
- 尤其在 DEX / AMM / Gateway 场景，链上报价与真实成交之间往往有偏差；
- 所以要在价格上主动留 buffer，换更高的成交确定性。

### 7.3 汇率换算

如果 maker / taker 两边的 base 或 quote 不完全相同，就不能直接比较价格。

所以策略引入了：

- `conversion_rate_mode`

主要有两种方式：

1. 用 Oracle 汇率；
2. 用固定汇率。

这让策略能处理类似：

- maker：`ETH-USDT`
- taker：`WETH-DAI`

这种并不完全同构的交易对。

### 7.4 DEX / Gateway 的额外链上成本

在 `check_if_still_profitable(...)` 里，如果 taker 是 Gateway 市场，代码还会特别把：

- `network_transaction_fee`

考虑进来。

这很关键，因为在 CEX-DEX 场景中，很多“看起来有价差”的机会，最后其实会被：

- 滑点
- Gas
- 流动性不足

吃掉。

这也是这套代码非常接近真实交易环境的一点。

---

## 8. 为什么说它是“做市 + 对冲”，不是普通搬砖

普通搬砖更像：

- A 便宜就买；
- B 贵就卖；
- 直接同时执行。

而这里更像：

1. 先在 maker 侧持续挂单；
2. 等别人来成交你的单；
3. 成交后再去 taker 侧对冲；
4. 通过持续维护 bid / ask 来重复这个过程。

所以这套策略更接近：

- **inventory-aware market making**
- **maker-taker hedged market making**

而不是最简单的瞬时双边套利。

---

## 9. 如果你要跟着代码学习，推荐阅读顺序

我建议这样读：

### 第一步：先读入口和配置

看：

- `start.py`
- `cross_exchange_market_making_config_map_pydantic.py`

目标不是记细节，而是先回答两个问题：

1. 这个策略启动时需要哪些信息？
2. 它让用户能控制哪些关键参数？

### 第二步：只盯主循环

看：

- `tick(...)`
- `main(...)`
- `process_market_pair(...)`

目标是先建立一张心里的运行图：

- 每一轮进来先干嘛；
- 旧单怎么处理；
- 新单什么时候创建。

### 第三步：专门读“价格”和“数量”

看：

- `get_market_making_size(...)`
- `get_market_making_price(...)`
- `calculate_effective_hedging_price(...)`

这一步最重要，因为这决定了策略到底“为什么敢挂这个价、挂这个量”。

### 第四步：专门读“成交后怎么对冲”

看：

- `did_fill_order(...)`
- `hedge_filled_maker_order(...)`
- `check_and_hedge_orders(...)`

这一步会让你真正看懂：  
**做市策略的风险不是在挂单时消失的，而是在对冲成功时才真正关闭。**

### 第五步：最后再看细节优化

看：

- `check_if_still_profitable(...)`
- `check_if_sufficient_balance(...)`
- `check_if_price_has_drifted(...)`
- `take_suggested_price_sample(...)`

这时你就会明白，很多“看起来啰嗦”的代码，本质上都是在做：

- 风险控制；
- 降噪；
- 降低误判；
- 防止频繁撤挂；
- 提高真实成交后的可对冲性。

---

## 10. 你可以从这份代码里学到什么设计方法

如果你不是只想看懂 Hummingbot，而是想学习“怎么设计类似系统”，我建议重点吸收下面几点：

### 10.1 先做角色抽象，再做业务流程

先有：

- maker
- taker
- market pair

再有后面的价格、下单、对冲逻辑。

### 10.2 先从退出条件反推进入价格

不要先想“我要挂什么价”，而是先想：

- 如果成交了，我怎么退？
- 我退的时候还能赚钱吗？

### 10.3 用事件驱动处理成交后的异步动作

maker 成交、taker 对冲、失败重试，这些都不是一个同步函数能优雅处理完的。

所以事件驱动是自然选择。

### 10.4 用状态结构管理复杂交易过程

比如：

- 哪个 maker 单对应哪些 taker 单；
- 哪些 fill 已经对冲，哪些还没对冲；
- 哪些订单还在进行中。

这类状态跟踪是交易系统写稳的关键。

### 10.5 不要只优化“理论利润”，要优化“真实可执行性”

这份代码一直在问现实问题：

- 能成交吗？
- 余额够吗？
- 滑点扛得住吗？
- Gas 算了吗？
- 对冲失败怎么办？

这比单纯做一个纸面套利公式重要得多。

---

## 11. 最后，用一句大白话总结

如果把整套策略翻成最朴素的人话，就是：

> **我先看另一边能不能把风险平掉；如果能，而且还有利润，我就把单挂出去；一旦挂单成交，我就马上去另一边把仓位对掉。**

所以这套策略最核心的三件事就是：

1. **定价**：maker 挂什么价才值得；
2. **定量**：挂多大才真的做得了；
3. **对冲**：成交后怎样把风险关掉。

只要你把这三件事读通了，`cross_exchange_market_making` 这部分代码你就真正入门了。
