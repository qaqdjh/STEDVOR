# STEDVOR · 截图说明 / Screenshot guide

[中文首页](../README.md) · [English overview](../README.en.md) · [版本与权益 / Plans](editions.md) · [下载与校验 / Verify the build](downloads.md)

组合风险和策略衰减使用 0.1.10。其余截图来自 0.1.9 正式版（构建 20261227042828864）。所有截图均使用离线示例数据。图中包含免费与订阅功能。界面里的报价、收益、持仓和提醒只用于演示操作，不能作为真实交易或历史业绩的证明。

Portfolio risk and performance alerts use the 0.1.10 interface. All other screenshots use release 0.1.9, build 20261227042828864. All use offline sample data. They include free and subscription features. Prices, performance, positions and alerts are illustrative. No live trading account was used.

## 工作台 / Dashboard

先看账户来源和更新时间，再核对策略状态与风险限额。

Check the balance source and refresh time alongside strategy status and risk limits.

[![STEDVOR 0.1.9 · Dashboard](../assets/dashboard-019.png)](../assets/dashboard-019.png)

## 市场扫描 / Market scanner

把价格变化、成交额和波动并排比较，找到值得细看的品种。

Compare changes, turnover and volatility before opening a chart.

[![STEDVOR 0.1.9 · Market scanner](../assets/market-scanner-019.png)](../assets/market-scanner-019.png)

## 市场分析 / Market analysis

用涨跌分布和市场宽度判断单个品种的表现是否普遍。

Use market breadth and rankings to see how widespread a move is.

[![STEDVOR 0.1.9 · Market analysis](../assets/market-analysis-019.png)](../assets/market-analysis-019.png)

## 异动监控 / Market monitor

查看哪些品种触发了涨跌或振幅条件。命中条件不会下单。

See which markets met the change or range threshold. A match does not place an order.

[![STEDVOR 0.1.9 · Market monitor](../assets/anomaly-monitor-019.png)](../assets/anomaly-monitor-019.png)

## 因子实验室 / Factor Lab

免费功能。先读反转公式，再选择用于检验的时间段。

Free features. Inspect the reversal formula and set aside a period for validation.

[![STEDVOR 0.1.9 · Factor Lab](../assets/factor-lab-019.png)](../assets/factor-lab-019.png)

## 回测成本与草稿入口 / Costs and strategy draft

订阅界面。先核对交易成本，图中尚未完成回测，生成按钮不可用。

Subscription view. The draft action stays disabled until an eligible backtest is available.

[![STEDVOR 0.1.9 · Costs and strategy draft](../assets/factor-costs-019.png)](../assets/factor-costs-019.png)

## 策略库 / Strategy library

对照方向、杠杆和版本。上架与启动是两个独立操作。

Compare direction, leverage and versions. Listing and starting a strategy are separate actions.

[![STEDVOR 0.1.9 · Strategy library](../assets/strategy-library-019.png)](../assets/strategy-library-019.png)

## 回测配置 / Backtest setup

图中回测尚未运行。初始资金是模拟参数。

The backtest has not run. Starting capital is a simulation input.

[![STEDVOR 0.1.9 · Backtest setup](../assets/backtest-workspace-019.png)](../assets/backtest-workspace-019.png)

## Testnet 交易工作区 / Testnet workspace

对照 BTCUSDT 图表和持仓列表。图中持仓为模拟数据。

Review the BTCUSDT chart and example positions in the Testnet workspace.

[![STEDVOR 0.1.9 · Testnet workspace](../assets/testnet-workspace-019.png)](../assets/testnet-workspace-019.png)

## 组合风险 / Portfolio risk

在同一 Testnet 环境合并三家交易所的 U 本位永续敞口，分别查看多仓和空仓。

Compare long and short exposure across three venues for USDT perpetuals in the same Testnet environment.

[![STEDVOR 0.1.10 · 组合风险](../assets/portfolio-risk-0.1.10-zh.png)](../assets/portfolio-risk-0.1.10-zh.png)

[Open the English portfolio risk screenshot](../assets/portfolio-risk-0.1.10-en.png)

## 策略衰减提醒 / Performance alerts

取同一策略版本、同一交易对最近 15 笔已核对的结算，按时间顺序每 5 笔一组。三组平均净收益率依次下降且最后一组为负时提醒，不自动调仓。

For each strategy version and trading pair, the latest 15 verified settlements form three chronological groups of five. An alert appears when the mean net return per trade falls from one group to the next and the last mean is negative. Positions stay unchanged.

[![STEDVOR 0.1.10 · 策略衰减提醒](../assets/strategy-decay-0.1.10-zh.png)](../assets/strategy-decay-0.1.10-zh.png)

[Open the English performance alerts screenshot](../assets/strategy-decay-0.1.10-en.png)

## 降仓对照与后续复验 / Position sizing and forward checks

对符合条件的亏损成交，单独保留相对降仓 20% 的对照版本，跟踪后续样本。原策略不变。

For eligible losing trades, compare a separate version with 20% less exposure on new data. The original stays unchanged.

[![STEDVOR 0.1.9 · Position sizing and forward checks](../assets/strategy-improvement-019.png)](../assets/strategy-improvement-019.png)

## AI 配置入口 / AI setup

未配置模型时可从这里进入设置。图中未调用模型。

Open provider settings from the AI workspace. No model was queried.

[![STEDVOR 0.1.9 · AI setup](../assets/ai-workspace-019.png)](../assets/ai-workspace-019.png)
