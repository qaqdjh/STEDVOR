<p align="center">
  <img src="assets/stedvor-lockup.svg" alt="STEDVOR" width="420">
</p>

<h1 align="center">STEDVOR</h1>

<p align="center"><strong>让每一个交易想法，都经过验证。</strong><br>Mac 上的金融数据分析与量化研究软件</p>

<p align="center"><strong>STEDVOR 0.1.10</strong> · Apple Silicon · macOS 26+ · <a href="https://stedvor.com/download-full.html#packages">下载 Mac 版</a> · <a href="https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10">GitHub Releases</a></p>

<p align="center">
  <a href="README.en.md">English</a> ·
  <a href="https://stedvor.com/">官网</a> ·
  <a href="docs/quick-start.md">快速开始</a> ·
  <a href="#功能与截图">功能与截图</a> ·
  <a href="#版本范围">版本范围</a> ·
  <a href="#平台与下载">平台与下载</a> ·
  <a href="docs/feedback.md">产品反馈</a>
</p>

**跌得越多，反弹也越强吗？** 比较 BTC、ETH 和 SOL 过去 5 小时的涨跌与随后 2 小时的表现。再选一个交易对跑回测，看看手续费和滑点对结果影响有多大。

选择「继续使用免费功能」，从「研究 → 因子实验室」打开「反转」。先看公式，再运行实验；选一个交易对做含手续费和滑点的回测，在报告里比较扣费前后的结果。全程无需绑定交易所。可以先看[图解教程](docs/quick-start.md#第一次因子实验)，或了解[免费与订阅的区别](docs/editions.md)和[安全与透明](https://stedvor.com/security.html)。

**策略最近变弱了吗？** 把 15 笔已结算交易分成三组，平均每笔净收益率从 +4% 降到 +2%，最后变成 −2%。[跟着案例复算，下载这 15 笔样本](docs/strategy-decay.md)。

[看 48 秒操作演示](https://stedvor.com/tour.html#demo) · [5 笔毛利为正，为什么扣费后没赚钱？](https://stedvor.com/tour.html#case-study)

用同一组合成行情做了两次回测。只把手续费从零改成单边 0.05%，收益率就从 −7.72% 降到 −11.92%。视频演示如何检查结果、保存草稿并选择「仅扫描」。示例未下单。

[![STEDVOR 0.1.9 因子实验室](assets/factor-lab-019.png)](assets/factor-lab-019.png)

*0.1.9 · 免费界面离线示例，实验尚未运行。*

## 从验证想法到复盘策略

| 工作流程 | 你能做什么 |
| --- | --- |
| 从因子到策略 | 把符合条件的因子回测保存为独立策略草稿，保留公式、阈值和风险参数。 |
| 仅扫描或自动执行 | 仅扫描会生成信号。策略上架后，自动执行还需核对账户、环境、产品和权限，并通过风控。 |
| 策略衰减提醒 | 用同一版本的近期结算记录检查表现变化。数据不完整或样本不足时，暂不判断。 |
| 组合敞口 | 查看多策略的总敞口和净敞口。在支持的 U 本位永续产品中，可合并查看三家交易所的数据。 |
| 复盘与版本对照 | 在符合条件的报告中降低模拟仓位，保存为独立对照版本。用后续行情复验，原策略不受影响。 |
| 带走研究档案 | 加密导出研究和回测，换机后用同一账号与档案口令恢复。交易密钥、运行状态和原始 PDF 需另行处理。 |

部分步骤需要有效权益和交易所账户。请先核对[当前产品限制](docs/release-notes.md)。

## 软件定位与资金边界

STEDVOR 是面向个人投资者和小型团队的金融数据分析与量化研究软件。你可以扫描加密资产行情、跟踪异动、研究因子、回测策略并复盘收益。手动下单和自动交易需要用户配置并授权，具体范围取决于版本、账户权益和所选交易产品。

A 股、美股和港股数据接入仍在规划中，当前版本不提供股票行情或交易功能。上线时间尚未确定。

**付费软件版本的费用对应软件使用许可。** 开发者不接收用户交易本金，也不提供交易资金充值、托管、撮合或结算服务。

用户自行管理交易所账户、API 权限和操作决策。对于版本实际支持的交易连接功能，软件通过用户自行配置并授权的交易所 API 提交订单。**如使用获支持的实盘连接，订单在用户自己的交易所账户执行，开发者不经手交易资金。**

## 快速开始

1. 确认 Mac 使用 Apple 芯片，系统为 macOS 26 或更高版本。推荐从[官网自动校验下载](https://stedvor.com/download-full.html#packages)，也可在 [GitHub 发行页](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10) 的 Assets 中选择 `STEDVOR-0.1.10-macos-arm64.zip`。
2. 核对文件，解压后将 STEDVOR 拖入「应用程序」。本版使用本地签名，未经 Apple Developer ID 签名和公证。请先阅读[首次打开说明](https://stedvor.com/download-full.html#installation)。
3. 打开应用，可选择「继续使用免费功能」。要使用账号权益，在桌面输入官网用户名，选择密码或「用浏览器登录」。在个人 Mac 上勾选「记住此设备」可保持登录。

## 你可以用它做什么

| 你的任务 | STEDVOR 中的工作方式 |
| --- | --- |
| 从大量品种中找到观察对象 | 筛选和排序市场列表，查看迷你 K 线，保存筛选预设。 |
| 判断市场整体状态 | 观察上涨与下跌品种分布、波动、资金费率及数据覆盖。 |
| 跟踪市场异动 | 设置涨跌与波动阈值，查看触发条件与候选梯队。 |
| 把想法变成可检查的研究 | 运行因子统计与收益回测；在策略研究流程中管理版本和比较回测。 |
| 练习交易与核对执行记录 | 在受支持的 Testnet 产品中进行人工或机器人执行，查看订单、成交、结算与对账记录。 |

## 功能与截图

> 组合风险和策略衰减来自 0.1.10，其余截图来自 0.1.9。以下为离线示例，含订阅功能。图中余额、持仓和盈亏均为示例。

### 工作台 · 这笔余额来自哪里？

先看账户来源和更新时间，再核对策略状态与风险限额。

[![STEDVOR 0.1.9 · 工作台](assets/dashboard-019.png)](assets/dashboard-019.png)

### 市场扫描：把候选品种放在同一张表里

集中查看最新价、24h 涨跌、成交额、日内波动、资金费率、未平仓量和 RSI 等行情字段。你可以调整显示字段、筛选和排序，保存预设，通过迷你 K 线查看走势，再进入对应品种的图表。

列表保留来源、更新时间与覆盖说明。缺失字段不会当作零值；CoinGecko 等增强来源按实际配置提供数据，基础扫描不要求先注册这些提供方。

[![STEDVOR 0.1.9 · 市场扫描](assets/market-scanner-019.png)](assets/market-scanner-019.png)

### 市场分析：从单个品种转向整体市场

按交易所、市场类型、成交额范围与筛选条件组织观察集合，查看市场宽度、涨跌幅排名、平均波动、资金费率与衍生品数据覆盖。这样可以把一个品种的变化放回它所处的市场环境中。

[![STEDVOR 0.1.9 · 市场分析](assets/market-analysis-019.png)](assets/market-analysis-019.png)

*用涨跌分布和市场宽度判断单个品种的表现是否普遍。*

### 异动监控：知道候选为什么出现在列表中

设置涨跌幅与日内波动条件，把符合条件的品种组织为观察列表。每一行保留触发条件、行情指标与迷你走势，便于继续查看，而不是只给出一个无法解释的排名。

[![STEDVOR 0.1.9 · 异动监控](assets/anomaly-monitor-019.png)](assets/anomaly-monitor-019.png)

*查看哪些品种触发了涨跌或振幅条件。命中条件不会下单。*

### 因子实验室：检查研究想法是否有历史依据

通过公式与模板组织因子，进行统计实验、结果比较和候选保存，并查看因子收益回测、成本、权益与回撤等研究结果。报告与导出让你可以保留一次实验的输入和结果，继续分析或与后续实验比较。

完成符合条件的收益回测后，订阅或体验用户可按权益选择「生成自动交易策略」。确认后得到未上架的独立版本，原研究记录保留。保存草稿不会启动交易。

### 策略库：管理规则、参数和版本

策略研究流程将策略配置、版本、归档恢复与回测入口放在一起。保存方案后，可以对指定版本进行回测，再查看历史收益、回撤和交易成本；参数优化按受支持的模板与条件运行。

[![STEDVOR 0.1.9 · 策略库](assets/strategy-library-019.png)](assets/strategy-library-019.png)

*对照方向、杠杆和版本。上架与启动是两个独立操作。*

当前一键策略回测面向受支持的 U 本位永续流程；参数优化有模板与输入条件限制，不承诺适用于任意市场或任意策略。

### Testnet：在测试环境中连接图表、执行与记录

在 Testnet 工作区查看品种图表、指标、市场订单簿、持仓与订单记录，填写人工订单并检查执行环境。机器人需要明确配置、启用和启动；交易管理保留撤单、记录核对、结算与异常恢复等必要流程。

[![STEDVOR 0.1.9 · Testnet 交易工作区](assets/testnet-workspace-019.png)](assets/testnet-workspace-019.png)

*对照 BTCUSDT 图表和持仓列表。图中持仓为模拟数据。*

使用模拟交易前，请核对交易所、产品与 Testnet 账号。

### 策略运行后 · 看敞口、查衰减、对照新版本

<details>
<summary>组合风险</summary>

在同一 Testnet 环境合并三家交易所的 U 本位永续敞口，分别查看多仓和空仓。

[![STEDVOR 0.1.10 · 组合风险](assets/portfolio-risk-0.1.10-zh.png)](assets/portfolio-risk-0.1.10-zh.png)

</details>

<details>
<summary>策略衰减提醒</summary>

取同一策略版本、同一交易对最近 15 笔已核对的结算，按时间顺序每 5 笔一组。三组平均净收益率依次下降且最后一组为负时提醒，不自动调仓。

[![STEDVOR 0.1.10 · 策略衰减提醒](assets/strategy-decay-0.1.10-zh.png)](assets/strategy-decay-0.1.10-zh.png)

</details>

<details>
<summary>降仓对照与后续复验</summary>

对符合条件的亏损成交，单独保留相对降仓 20% 的对照版本，跟踪后续样本。原策略不变。

[![STEDVOR 0.1.9 · 降仓对照与后续复验](assets/strategy-improvement-019.png)](assets/strategy-improvement-019.png)

</details>

### 回测与 AI：辅助研究和解释

策略回测帮助检查历史表现、回撤与成本；AI 可用于普通问答和研究辅助，按所选提供方配置用户自己的 Key 与额度。AI 输出与历史回测需要继续检验，不能当作未来收益或预测准确率的保证。

<details>
<summary>查看回测配置与 AI 提供方设置</summary>

[![STEDVOR 0.1.9 · 回测配置](assets/backtest-workspace-019.png)](assets/backtest-workspace-019.png)

*图中回测尚未运行。初始资金是模拟参数。*

[![STEDVOR 0.1.9 · AI 配置入口](assets/ai-workspace-019.png)](assets/ai-workspace-019.png)

*未配置模型时可从这里进入设置。图中未调用模型。*

</details>

所有截图的详细上下文见 [截图说明](docs/screenshots.md)。

## 一条典型工作流程

1. **观察：**用市场扫描和异动监控建立候选列表，检查数据来源、时效与缺失情况。
2. **研究：**提出因子假设，做统计和因子收益回测；需要完整策略研究时进入策略库。
3. **比较：**固定输入、策略版本和成本假设，比较不同结果，保留报告。
4. **测试：**在受支持的 Testnet 产品中配置人工或机器人执行，明确检查参数与环境后操作。
5. **核对：**检查订单、成交、结算和对账记录，再决定下一轮研究如何调整。

这是产品的工作方式说明。不同版本的页面范围和不同产品的支持情况需要分别确认。

## 版本范围

[对比免费功能和订阅权益](docs/editions.md) · [当前版本与产品限制](docs/release-notes.md)

免费功能和订阅功能使用同一个安装包。免费功能无需激活。付费功能需要有效的在线授权，具体权益、费用和期限见[官网订阅说明](https://stedvor.com/purchase.html)。第三方服务费用另计。

## 平台与下载

[官网下载](https://stedvor.com/download-full.html#packages) · [GitHub 发行页](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10) · [安装与登录](docs/quick-start.md) · [校验值](docs/downloads.md)

请选择 Assets 下带有 macos-arm64 的应用安装包。Code → Download ZIP 和 Source code 只包含本仓库的介绍资料。

## 产品反馈

欢迎通过本仓库的 **Issues** 讨论希望完成的任务、需要改进的流程，以及截图中不清楚的部分。可使用 [产品反馈模板](https://github.com/qaqdjh/STEDVOR/issues/new?template=product_feedback.md)，并参考 [反馈说明](docs/feedback.md)。

账户、订单或订阅问题请登录[账户中心](https://license.stedvor.com/account?lang=zh)，选择 **联系支持 → 新建工单**。GitHub 问题公开可见，请勿附上账户资料或交易记录。无法登录时，请使用下方支持邮箱。

官方联系邮箱：[stedvor.support@gmail.com](mailto:stedvor.support@gmail.com)。 微信号：`stedvor`。

提交反馈时，请描述页面、操作步骤和预期结果；不要附上密钥、账户标识、交易数据库或私有报告。

## 常见问题

### 能直接用这些截图里的参数交易吗？

截图参数只用于演示操作，不能直接作为交易建议。历史表现和模型估计都不能保证未来收益。

### 看到 Mainnet 行情就能实盘交易吗？

不能。公开行情不授予账户权限，请分别核对交易所、产品、环境和授权状态。

### 是否需要为所有数据先配置 Key？

基础扫描不要求配置 CoinGecko 或 CoinGlass Key。AI、增强数据和外部服务按实际提供方要求配置，额度和费用由提供方决定。

### 这个仓库包含软件源码吗？

当前仓库提供产品介绍、截图与反馈材料，未提供应用源码。应用源码保持私有；后续源码审阅或独立审计属于可选安排，详见 [许可与源码政策](docs/licensing.md)。

### 公开仓库是否意味着软件开源或可以自由转载？

**Copyright © 2026 qaqdjh. All rights reserved.** 本仓库采用[保留全部权利的版权声明](LICENSE)，适用于权利人拥有的原创文案、截图和品牌素材；第三方内容的权利仍归各自权利人。除适用法律及 GitHub 服务条款允许的行为外，未授予额外的复制、修改、分发或商业使用许可。

[旧版 Basic 预览条款](docs/basic-preview-terms.md)仅适用于相应历史版本。公开本仓库不授予应用源码或分发许可。
