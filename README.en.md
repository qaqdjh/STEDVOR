<p align="center">
  <img src="assets/stedvor-lockup.svg" alt="STEDVOR" width="420">
</p>

<h1 align="center">STEDVOR</h1>

<p align="center"><strong>Test every trading idea before you trade.</strong><br>Financial data analysis and quantitative research for Mac</p>

<p align="center"><strong>STEDVOR 0.1.10</strong> · Apple Silicon · macOS 26+ · <a href="https://stedvor.com/download-full-en.html#packages">Download for Mac</a> · <a href="https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10">GitHub Releases</a></p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="https://stedvor.com/en.html">Website</a> ·
  <a href="docs/quick-start.md#english">Quick start</a> ·
  <a href="#features-and-screenshots">Features and screenshots</a> ·
  <a href="#editions">Editions</a> ·
  <a href="#platform-and-downloads">Platform and downloads</a> ·
  <a href="docs/feedback.md">Feedback</a>
</p>

**Does a bigger drop lead to a stronger rebound?** Use Factor Lab to compare five-hour moves in BTC, ETH and SOL with returns over the next two hours. Then add fees and slippage to see what remains.

Choose **Continue with free features** and open **Research → Factor Lab → Reversion**. Read the formula, run the experiment, then backtest one market with fees and slippage. Compare the results before and after costs. No exchange account is required. Follow the [illustrated walkthrough](docs/quick-start.md#first-factor-experiment), [compare access](docs/editions.md#english) or read about [security and transparency](https://stedvor.com/security-en.html).

**Is the strategy losing its edge?** Split 15 settled trades into three groups. The average net return drops from +4% to +2% to −2%. [Work through the example and download its 15 rows](docs/strategy-decay.md#english).

[Watch the 48-second walkthrough](https://stedvor.com/tour-en.html#demo) · [Why did five trades with a gross profit have no net gain?](https://stedvor.com/tour-en.html#case-study)

Two runs on the same synthetic prices returned −7.72% with no commission and −11.92% at 0.05% per side. The video shows the report, draft creation and Scan only setup. Chinese UI with English captions. No orders were placed.

[![STEDVOR 0.1.9 Factor Lab](assets/factor-lab-019.png)](assets/factor-lab-019.png)

*0.1.9 · Offline view of the free interface before running the experiment.*

## From testing an idea to reviewing a strategy

| Workflow | What you can do |
| --- | --- |
| Turn research into a strategy | Save an eligible factor backtest as a separate draft with its formula, thresholds and risk settings. |
| Scan or automate | “Scan only” generates signals without placing orders. Automated execution requires a published strategy, a matching account, environment and product, plus authorization and risk checks. |
| Watch for performance decay | Review recent settlements for the same strategy version. Incomplete data or too few trades prevent a conclusion. |
| Check portfolio exposure | Compare gross and net exposure across strategies. Supported USDT perpetuals can be viewed together across the three exchanges. |
| Compare a revision | On eligible reports, simulate a smaller position and save a separate comparison version. Test it on later data while the original stays unchanged. |
| Move your research | Export an encrypted archive. Use the same account and a separate passphrase to restore it. Exchange keys, running state and original PDFs stay behind. |

Some steps require eligible access and an exchange account. See [current product limits](docs/release-notes.md).

## Software scope and funds

STEDVOR is financial data analysis and quantitative research software for individual investors and small teams. You can scan crypto markets, track unusual moves, research factors, backtest strategies and review performance. Manual and automated trading require user configuration and authorization. Availability depends on the edition, account entitlements and trading product.

Data for China A-shares, US stocks and Hong Kong stocks is planned. Stock quotes and trading are not available in this version. No launch date has been set.

**Fees for paid software editions purchase a licence to use the software.** The developer does not receive users' trading capital or provide trading-fund deposits, custody, order matching or settlement services.

Users manage their own exchange accounts, API permissions and operating decisions. For trading connections actually supported by an edition, the software submits orders through exchange APIs configured and authorized by the user. **If a supported live connection is used, orders execute in the user's own exchange account; the developer does not handle trading funds.**

## Quick start

1. Check for Apple Silicon and macOS 26 or later. Use the [verified website download](https://stedvor.com/download-full-en.html#packages) or choose `STEDVOR-0.1.10-macos-arm64.zip` under Assets on the [GitHub release](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10).
2. Verify and unpack the ZIP. Drag STEDVOR to Applications. The app is locally signed and has no Apple Developer ID signature or notarization. Read the [first launch guide](https://stedvor.com/download-full-en.html#installation).
3. Choose Continue with free features, or enter your website username in the app and use your password or Sign in with browser. On a personal Mac, select Remember this device to stay signed in.

## What you can do

| Your task | How the workspace helps |
| --- | --- |
| Find markets worth investigating | Filter and sort candidates, inspect mini charts and save filter presets. |
| Put a move in market context | Compare market breadth, volatility, funding rates and data coverage. |
| Follow unusual market activity | Set change and volatility thresholds and inspect the reasons a candidate matched. |
| Examine a research idea | Run factor statistics and factor return backtests; use the strategy workflow for versioned strategy research. |
| Practice execution and inspect records | Use manual or bot execution on supported Testnet products and review orders, fills, settlement and reconciliation. |

## Features and screenshots

> Portfolio risk and performance alerts show the 0.1.10 interface. The other screenshots show 0.1.9. All examples use offline sample data. The screens include subscription features. No live accounts or trading results are shown.

### Dashboard · Where did this balance come from?

Check the balance source and refresh time alongside strategy status and risk limits.

[![STEDVOR 0.1.9 · Dashboard](assets/dashboard-019.png)](assets/dashboard-019.png)

### Market scanner: compare candidates in one list

Inspect prices, 24-hour changes, turnover, intraday volatility, funding rates, open interest and RSI where available. Configure fields, filters and sorting, save presets, view mini candlestick charts and open a candidate's chart.

Source, freshness and coverage information remain visible. Missing fields are not treated as zero. Enhanced sources such as CoinGecko depend on your configuration; basic scanning does not require registering with those providers first.

[![STEDVOR 0.1.9 · Market scanner](assets/market-scanner-019.png)](assets/market-scanner-019.png)

### Market analysis: understand the wider market

Organize a universe by exchange, product, turnover range and filters. Compare market breadth, change rankings, average volatility, funding rates and derivatives coverage to place an individual market in context.

[![STEDVOR 0.1.9 · Market analysis](assets/market-analysis-019.png)](assets/market-analysis-019.png)

*Use market breadth and rankings to see how widespread a move is.*

### Market monitor: inspect why a candidate matched

Set change and intraday-volatility conditions and organize matching markets into an observation list. Each row retains trigger conditions, available indicators and a mini chart, so the reason for inclusion stays visible.

[![STEDVOR 0.1.9 · Market monitor](assets/anomaly-monitor-019.png)](assets/anomaly-monitor-019.png)

*See which markets met the change or range threshold. A match does not place an order.*

### Factor lab: investigate a historical hypothesis

Organize formulas and templates, run statistical experiments, compare results and save candidates. Factor return backtests expose research outputs such as costs, equity and drawdown. Reports and exports help retain inputs and results for later comparison.

After an eligible return backtest, users with access can generate a separate, unpublished strategy version. The original experiment stays available. Saving a draft does not start trading.

### Strategy library: manage rules, parameters and versions

The research workflow brings together configurations, versions, archiving and backtest entry points. Saved setups support testing a specified version and examining historical returns, drawdown and costs. Parameter optimization operates within supported templates and input conditions.

[![STEDVOR 0.1.9 · Strategy library](assets/strategy-library-019.png)](assets/strategy-library-019.png)

*Compare direction, leverage and versions. Listing and starting a strategy are separate actions.*

Current one-click strategy backtesting targets supported USDT-margined perpetual workflows. Optimization has template and input restrictions; support is not claimed for arbitrary markets or strategies.

### Testnet: connect charts, execution and records

Inspect a product's chart, indicators, market order book, positions and order records in the Testnet workspace. Manual orders require checking inputs and environment. Bots require explicit configuration, enablement and start; trade management retains cancellation, settlement, reconciliation and recovery workflows.

[![STEDVOR 0.1.9 · Testnet workspace](assets/testnet-workspace-019.png)](assets/testnet-workspace-019.png)

*Review the BTCUSDT chart and example positions in the Testnet workspace.*

Check the exchange, product and Testnet account before starting a simulation.

### After a run · Check exposure and compare versions

<details>
<summary>Portfolio risk</summary>

Compare long and short exposure across three venues for USDT perpetuals in the same Testnet environment.

[![STEDVOR 0.1.10 · Portfolio risk](assets/portfolio-risk-0.1.10-en.png)](assets/portfolio-risk-0.1.10-en.png)

</details>

<details>
<summary>Performance alerts</summary>

For each strategy version and trading pair, the latest 15 verified settlements form three chronological groups of five. An alert appears when the mean net return per trade falls from one group to the next and the last mean is negative. Positions stay unchanged.

[![STEDVOR 0.1.10 · Performance alerts](assets/strategy-decay-0.1.10-en.png)](assets/strategy-decay-0.1.10-en.png)

</details>

<details>
<summary>Position sizing and forward checks</summary>

For eligible losing trades, compare a separate version with 20% less exposure on new data. The original stays unchanged.

[![STEDVOR 0.1.9 · Position sizing and forward checks](assets/strategy-improvement-019.png)](assets/strategy-improvement-019.png)

</details>

### Backtesting and AI: support research and interpretation

Strategy backtests help examine historical performance, drawdown and costs. AI supports general questions and research assistance using your configured provider, model, key and quota. Historical tests and AI outputs need further evaluation; they do not guarantee future returns or prediction accuracy.

<details>
<summary>Backtest setup and AI provider settings</summary>

[![STEDVOR 0.1.9 · Backtest setup](assets/backtest-workspace-019.png)](assets/backtest-workspace-019.png)

*The backtest has not run. Starting capital is a simulation input.*

[![STEDVOR 0.1.9 · AI setup](assets/ai-workspace-019.png)](assets/ai-workspace-019.png)

*Open provider settings from the AI workspace. No model was queried.*

</details>

See [screenshot context](docs/screenshots.md) for the full notes.

## A typical workflow

1. **Observe:** Build candidates with scanning and monitoring; check source, freshness and missing inputs.
2. **Research:** Examine a factor hypothesis with statistics and return backtests; use the strategy workflow when general strategy research is needed.
3. **Compare:** Fix inputs, versions and cost assumptions, compare results and retain reports.
4. **Test:** Configure manual or bot execution on supported Testnet products and check parameters and environment before acting.
5. **Review:** Inspect orders, fills, settlement and reconciliation before adjusting the next experiment.

This describes the product workflow. Edition entitlements and support for each trading product must be checked separately.

## Editions

[Compare free and subscription features](docs/editions.md#english) · [Release and product limits](docs/release-notes.md)

Free and subscription features share one installer. Free features need no activation. Paid features require online verification. Review [plans, prices and terms](https://stedvor.com/purchase-en.html) before purchase. Third-party fees are separate.

## Platform and downloads

[Website download](https://stedvor.com/download-full-en.html#packages) · [GitHub release](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10) · [Install and sign in](docs/quick-start.md#english) · [Checksum](docs/downloads.md)

Choose the named macOS ZIP under Assets. Code → Download ZIP and Source code contain this documentation only.

## Feedback

Use this repository's **Issues** to discuss tasks, workflow improvements and unclear parts of the screenshots. Start with the [product feedback template](https://github.com/qaqdjh/STEDVOR/issues/new?template=product_feedback.md) and [feedback notes](docs/feedback.md).

For account, order or subscription questions, sign in to [Account Center](https://license.stedvor.com/account?lang=en) and choose **Contact support → New ticket**. Issues are public. Keep account details and trading records private. If you cannot sign in, use the support email below.

Official contact: [stedvor.support@gmail.com](mailto:stedvor.support@gmail.com). WeChat ID: `stedvor`.

Describe the page, steps and expected outcome. Do not attach keys, account identifiers, trading databases or private reports.

## Frequently asked questions

### Can I trade with the parameters in these images?

The settings illustrate the workflow. They are not trading recommendations. Historical performance and model estimates cannot guarantee future returns.

### Does viewing Mainnet prices enable live trading?

No. Public prices grant no account permissions. Check the active exchange, product, environment and authorization separately.

### Do all data sources require my own key?

Basic scanning does not require CoinGecko or CoinGlass keys. AI, enhanced data and external services follow their provider's configuration, quota and fee requirements.

### Does this repository contain application source code?

It currently contains product descriptions, screenshots and feedback materials. Application source code is not provided here. Application source remains private; scoped source review or independent auditing is optional. See the [licensing and source policy](docs/licensing.md).

### Does a public repository mean the software is open source or materials may be freely reused?

**Copyright © 2026 qaqdjh. All rights reserved.** The [all-rights-reserved copyright notice](LICENSE) covers original text, screenshots and brand assets to the extent owned by their rights holder. Third-party rights remain with their respective owners. Beyond applicable law and GitHub's Terms of Service, no additional permission to copy, modify, distribute or commercially use these materials is granted.

The [historical Basic preview terms](docs/basic-preview-terms.md) apply to that preview only. This repository grants no application source or distribution rights.
