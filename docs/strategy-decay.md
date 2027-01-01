# 15 笔交易，怎么看出策略最近变弱了？

[English](#english) · [下载样本 CSV](https://raw.githubusercontent.com/qaqdjh/STEDVOR/main/examples/strategy-decay.csv) · [在官网阅读](https://stedvor.com/strategy-decay.html)

15 笔交易里，有赚有亏。想知道最近表现怎样，可以先问一个具体的问题：同一个策略版本在 ETHUSDT 上，最近五笔平均每笔赚了多少，上两个五笔又是多少？

这个例子取自 STEDVOR 0.1.10 的隔离验证样本。15 笔都属于策略版本 `#9 v1` 和交易对 `ETHUSDT`，按结算先后排列。任何人都可以用表格复算，无需账号。样本中的盈亏均为模拟值。

| 结算顺序 | 每笔净收益率 | 五笔均值 |
| --- | --- | ---: |
| 1–5 | +20%、0%、0%、0%、0% | +4% |
| 6–10 | +5%、+5%、0%、0%、0% | +2% |
| 11–15 | −5%、−5%、0%、0%、0% | −2% |

**自己算一遍。** 打开 [15 行原始样本](../examples/strategy-decay.csv)。第一笔的净盈亏是 2 USDT，入场名义金额是 10 USDT，净收益率就是 2 ÷ 10 × 100% = 20%。第 2 到 5 笔的净盈亏都是零，所以第一组平均每笔是 4%。另外两组按相同方法分别得到 2% 和 −2%。CSV 的 `net_return_pct` 已用百分数表示，20 代表 20%。

**为什么要看单笔？** 第一笔的入场规模是 10 USDT，第三笔是 1,000 USDT。即使第三笔规模大得多，在这个指标里每笔交易仍各占五分之一。它回答的是“最近的信号平均每笔表现怎样”。要看账户实际赚了多少，需要另查账户盈亏。

**在软件里查看。** 使用有效体验或订阅，进入「风控」，选定交易所、环境和「U 本位永续」，点「开启敞口监测」。在「敞口和表现怎么算？」可核对计算口径。每次取同一版本、同一交易对最近 15 笔可核实结算，再分为三组。三组均值依次严格下降，且最后一组低于零时，会出现复查提醒。样本不足或结算不完整时，界面会说明原因。

收到提醒后，可以打开最近五笔结算逐笔查。这个例子里，亏损来自两笔，其余三笔持平。提醒本身不会调整仓位或下单。

[查看 0.1.10 中文界面截图](../assets/strategy-decay-0.1.10-zh.png) · [下载 Mac 版](https://stedvor.com/download-full.html#packages)

## English

### Is this strategy losing its edge? Start with 15 settled trades

[Download the sample CSV](https://raw.githubusercontent.com/qaqdjh/STEDVOR/main/examples/strategy-decay.csv) · [Read on the website](https://stedvor.com/strategy-decay-en.html)

Take one strategy version and one market. How did its last five trades perform on average? What about the five before that, and the five before those? This 0.1.10 verification fixture contains 15 simulated settlements for version `#9 v1` on `ETHUSDT`, ordered from oldest to newest. You can follow along in a spreadsheet without an account.

| Settlement order | Net return on each trade | Five-trade average |
| --- | --- | ---: |
| 1–5 | +20%, 0%, 0%, 0%, 0% | +4% |
| 6–10 | +5%, +5%, 0%, 0%, 0% | +2% |
| 11–15 | −5%, −5%, 0%, 0%, 0% | −2% |

**Check the arithmetic.** Open the [15 sample rows](../examples/strategy-decay.csv). The first trade earned 2 USDT net on 10 USDT of entry notional, giving 2 ÷ 10 × 100% = 20%. The next four trades broke even, so the first five averaged 4%. Repeat for the next two groups to get 2% and −2%. The CSV column `net_return_pct` stores percentages. A value of 20 means 20%.

**Why average each trade?** The first trade had 10 USDT of entry notional and the third had 1,000 USDT. Each contributes one fifth of its group average. This answers a question about the performance of an average trade. For the amount the account earned or lost, look at account P&L.

**Find it in the app.** With an active trial or subscription, open **Risk**, select a venue, environment and USDT perpetuals, then enable exposure monitoring. Open the calculation help to see the formula. The monitor takes the last 15 verified settlements for a single strategy version and pair. A review alert appears when all three group averages strictly decline and the last is negative. Incomplete evidence or too few trades leaves the result undetermined.

Read the latest five individually. In this sample two trades lost money and three broke even. The alert can prompt a review. It does not resize a position or place an order.

[See the 0.1.10 English screen](../assets/strategy-decay-0.1.10-en.png) · [Download for Mac](https://stedvor.com/download-full-en.html#packages)
