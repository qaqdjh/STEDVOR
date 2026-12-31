# 发行记录 / Releases

[中文首页](../README.md) · [English overview](../README.en.md) · [0.1.9](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.9)

## STEDVOR 0.1.9

修订版 `2e61dbaf83` 更新了工作台跨钱包余额和因子研究的完整依据，修复实时行情连接与断网恢复。同名设备现在有独立编号，被远程退出的设备会清除旧列表并提示重新登录。

Revision `2e61dbaf83` shows balances across wallets and the full rationale for factor research. It fixes live market connections and recovery after a network interruption. Devices with the same name now have distinct identifiers. A remotely signed-out device clears its old device list and prompts for sign-in.

从市场扫描带入因子实验，先读公式和样本条件，再核对扣费后的结果。符合条件时可以预览策略草稿，确认保存后仍需单独启用。工作台精简了行情提示，余额显示来源和更新时间。未配置 AI 时可直接找到设置入口。

Take a market idea into Factor Lab, check the formula and sample requirements, then compare results after costs. Preview eligible strategy drafts before saving. Starting a strategy requires a separate action. The dashboard shows balance sources and update times, and AI setup is easier to find.

在「设置 → 系统与更新」查看本机修订号，本次 0.1.9 为 `20261228191759890`。安装包另用完整 SHA-256 校验，前十位为 `2e61dbaf83`。更新前请先停止策略、退出应用并备份旧版。

In Settings → System & updates, the local revision for this 0.1.9 release is `20261228191759890`. Verify the installer ZIP separately with the full SHA-256, which starts with `2e61dbaf83`. Stop strategies, quit the app and back up the previous version before upgrading.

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
