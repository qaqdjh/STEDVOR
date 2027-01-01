# 发行记录 / Releases

[中文首页](../README.md) · [English overview](../README.en.md) · [0.1.10](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10)

## STEDVOR 0.1.10

**macOS 26+ · Apple Silicon**

[下载与校验 / Download and verify](downloads.md) · [快速开始 / Quick start](quick-start.md)

- 因子实验室可以连续查看不同回测报告，再从选中的报告生成策略草稿。同一交易对在不同交易所的报告各自保留来源和版本。
- 访客切换界面语言后会回到刚才的设置页，仍可随时从账户菜单登录。
- 导出研究档案时，取消口令确认会回到原来的预览。换用其他界面语言时，自己写的研究标题和笔记保留原文。
- 组合风险卡说明了表现提醒的计算口径，按策略版本和交易对查看最近 15 笔已核对的结算。数据不足时，界面会显示原因。
- 风控页会用所选语言区分仅扫描、自动开仓和紧急禁止开仓。策略名与拒单原文按原样显示。开仓模拟的按钮、表单和限额设置也使用所选语言。
- 检查更新、系统状态和工作台显示同一服务版本。系统浏览器无法自动打开时，更新提示会给出可手动访问的官网下载地址。

升级前请停止正在运行的策略和扫描器，备份数据并保留原应用。同一台 Mac 就地升级时可沿用当前数据目录。

### English

- In Factor Lab, you can open several backtest reports in succession and create a strategy draft from the one you select. Reports for the same symbol on different exchanges retain their own source and version.
- Guests return to Settings after switching languages. Sign-in remains available from the account menu.
- Cancelling the passphrase confirmation during a research archive export returns you to the preview. Your research titles and notes keep their original wording when you change the interface language.
- The portfolio risk card explains how performance alerts use the last 15 reconciled settlements for each strategy version and trading pair. It also explains when there are too few settlements to calculate an alert.
- The risk page distinguishes scanning, automatic entries and emergency entry blocking in your chosen language. Strategy names and original rejection messages keep their wording. The entry simulator, its fields and the risk limit settings also use the selected language.
- The update checker, system status and dashboard show the same service version. If your browser cannot open the download page automatically, the update message includes the website address.

Before upgrading, stop active strategies and scanners, back up your data, and keep the previous app. An in-place upgrade on the same Mac can use the existing data directory.

当前交易范围 / Current trading scope: [中文](https://stedvor.com/security.html#q4) · [English](https://stedvor.com/security-en.html#q4)

## STEDVOR 0.1.9

修订版 `2e61dbaf83` 更新了工作台跨钱包余额和因子研究的完整依据，修复实时行情连接与断网恢复。同名设备现在有独立编号，被远程退出的设备会清除旧列表并提示重新登录。

Revision `2e61dbaf83` shows balances across wallets and the full rationale for factor research. It fixes live market connections and recovery after a network interruption. Devices with the same name now have distinct identifiers. A remotely signed-out device clears its old device list and prompts for sign-in.

从市场扫描带入因子实验，先读公式和样本条件，再核对扣费后的结果。符合条件时可以预览策略草稿，确认保存后仍需单独启用。工作台精简了行情提示，余额显示来源和更新时间。未配置 AI 时可直接找到设置入口。

Take a market idea into Factor Lab, check the formula and sample requirements, then compare results after costs. Preview eligible strategy drafts before saving. Starting a strategy requires a separate action. The dashboard shows balance sources and update times, and AI setup is easier to find.

在「设置 → 系统与更新」查看本机修订号，本次 0.1.9 为 `20261228191759890`。安装包另用完整 SHA-256 校验，前十位为 `2e61dbaf83`。升级时先停止策略和独立扫描器，分别保留数据备份及旧应用。[逐步升级与回退](https://stedvor.com/download-full.html#basic-migration)

In Settings → System & updates, the local revision for this 0.1.9 release is `20261228191759890`. Verify the installer ZIP separately with the full SHA-256, which starts with `2e61dbaf83`. Before upgrading, stop strategies and standalone scanners and save separate copies of your data and old app. [Upgrade and rollback steps](https://stedvor.com/download-full-en.html#basic-migration)

0.1.9 版本目录与对应 GitHub Assets 提供同一份修订包。GitHub 的 `v0.1.9` 标签保留首发时的资料，里面的校验值适用于首发文件。[首发标签快照](https://github.com/qaqdjh/STEDVOR/blob/5c25e27c147b170b179cb84f27ddd866d37bd6fa/docs/downloads.md)

The archived 0.1.9 directory and its GitHub release provide the same revised installer. The `v0.1.9` tag preserves the initial documentation and its original checksum. [Initial tagged snapshot](https://github.com/qaqdjh/STEDVOR/blob/5c25e27c147b170b179cb84f27ddd866d37bd6fa/docs/downloads.md)

| 0.1.9 安装包 / Installer | SHA-256 |
| --- | --- |
| 当前官网下载及 GitHub Assets / Current website download and GitHub Assets | `2e61dbaf834c8da9e4a9cee8b8dae3433581f8a7dcd2a7955fdbd3619dd14b09` |
| 首发标签快照 / Initial tagged snapshot | `3927b2f8d6f76bb6d00830d2cd5e0a637b8fa0e3fa23fe8141e44516ef5cc747` |

[官网校验文件 / Website checksums](https://stedvor.com/releases/v0.1.9/SHA256SUMS.txt?revision=2e61dbaf834c8da9e4a9cee8b8dae3433581f8a7dcd2a7955fdbd3619dd14b09) · [GitHub 校验文件 / GitHub checksums](https://github.com/qaqdjh/STEDVOR/releases/download/v0.1.9/SHA256SUMS.txt)

**0.1.9 交易限制**　OKX 杠杆现货，以及 Bitget UTA 的杠杆现货、币本位交割和新币本位永续，暂不支持主网手动或自动开仓、加仓。其他产品仍受账户模式、地区、交易所权限和风控限制。[查看交易条件](https://stedvor.com/security.html#q4)

**Trading limits in 0.1.9**　Manual and automated Mainnet opening and position increases are unavailable for OKX margin spot and Bitget UTA margin spot, coin-margined delivery and new coin-margined perpetuals. Account mode, region, permissions and risk checks still apply to other products. [Check trading requirements](https://stedvor.com/security-en.html#q4)

[下载与校验 / Download and verify](downloads.md)

## STEDVOR 0.1.8

[两份历史 ZIP 的区别 / How to verify the two 0.1.8 ZIPs](downloads.md#核对旧版--earlier-downloads)


0.1.8 修订版为 3f8287cc84。本次更新支持将因子研究结果转为策略，增加策略表现衰减提醒、组合风险敞口分析和研究档案迁移，并改进了现货交易记录的读取与核对。

Revision 3f8287cc84. This update adds strategies derived from factor research, performance decay alerts, portfolio exposure analysis and research archive migration. It also improves spot trade history loading and reconciliation.

[GitHub 发行页](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.8) · [安装与登录](quick-start.md) · [校验值](downloads.md)

[GitHub release](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.8) · [Install and sign in](quick-start.md#english) · [Checksum](downloads.md)

Apple Silicon · macOS 26+ · [历史发行 / All releases](https://github.com/qaqdjh/STEDVOR/releases)

### 0.1.8

改进了市场波动率展示、现货借款识别和策略版本核对。OKX 杠杆现货及 Bitget UTA 杠杆现货、币本位交割、新币本位永续暂不开放主网手动或自动开仓、加仓。升级前请停止策略、退出应用并备份旧版。

Improved market volatility display, spot borrowing checks and strategy version checks. Manual and automated position opening and increases remain unavailable on Mainnet for OKX margin spot and Bitget UTA margin spot, coin-margined delivery and new coin-margined perpetuals. Stop strategies, quit the app and back up the previous version before upgrading.

---

[历史资料，仅适用旧版 / Previous preview only](https://github.com/qaqdjh/STEDVOR/blob/10626ec6255af10009d5be19fb73be523c1df357/docs/release-notes.md)
