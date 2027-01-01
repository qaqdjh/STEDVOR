# 安装与登录 / Quick start

[中文首页](../README.md) · [English overview](../README.en.md) · [0.1.10](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10)

[English](#english) · [校验文件 / Verify ZIP](downloads.md)

1. 确认 Mac 使用 Apple 芯片，系统为 macOS 26 或更高版本。推荐从[官网自动校验下载](https://stedvor.com/download-full.html#packages)，也可在 [GitHub 发行页](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10) 的 Assets 中选择 `STEDVOR-0.1.10-macos-arm64.zip`。
2. 核对文件，解压后将 STEDVOR 拖入「应用程序」。本版使用本地签名，未经 Apple Developer ID 签名和公证。请先阅读[首次打开说明](https://stedvor.com/download-full.html#installation)。
3. 打开应用，可选择「继续使用免费功能」。要使用账号权益，在桌面输入官网用户名，选择密码或「用浏览器登录」。在个人 Mac 上勾选「记住此设备」可保持登录。

### 首次打开

从「应用程序」打开。若 Apple 无法验证应用，点「完成」。仅在来源可信且校验一致时，打开「系统设置 → 隐私与安全性 → 安全性」，找到 STEDVOR，点「仍要打开」，再次确认，按系统提示验证身份。[Apple 说明](https://support.apple.com/zh-cn/102445)

若提示损坏或恶意软件，或没有对应选项，请停止并[联系支持](feedback.md)。请勿关闭系统保护。

### 登录和重开

首次注册请按提示验证邮箱并保存恢复码。回到「设置 → 账户与订阅 → 登录 / 注册」，输入官网用户名，按提示确认协议。选择「用浏览器登录」时，在网页核对桌面显示的确认码并授权，再返回应用；也可直接用密码登录。订阅用户可在「订阅与授权」查看权益。

### 试用公开行情

选择 Testnet，进入「市场扫描」，确认交易所和产品，点击「刷新行情」，核对快照时间与数据来源。无需下单或启动机器人。缺失数据不等于零。

### 第一次因子实验

[看 48 秒操作演示](https://stedvor.com/tour.html#demo) · [查看 186 笔合成交易的手续费对照](https://stedvor.com/tour.html#case-study)

选择「继续使用免费功能」。下图来自 0.1.9 的离线演示。实际实验需要可用的公开行情，不需要绑定交易所。

**1. 先把想法写成一个问题**

打开「研究 → 因子实验室」，选「反转」。这里的因子是一种给品种排序的方法。过去 5 小时跌得越多，反转因子的分数越高。我们想知道，高分组接下来是否表现更好。

**2. 留一段数据检查结果**

选择 Binance Testnet 公开行情和 BTC、ETH、SOL 基准池。用 15 分钟 K 线，预测跨度选 8 根，也就是 2 小时。点「运行当前因子」，看未参与拟合的留出样本和覆盖率。样本太少时先不要下结论。

[![留一段数据检查结果](../assets/factor-lab-019.png)](../assets/factor-lab-019.png)

**3. 把交易成本算进去**

点「配置当前公式收益回测」。核对交易对、方向、手续费、滑点与资金费口径，再点「启动完整交易收益回测」。比较扣费前后结果和最大回撤。这一步检验单个交易对的交易规则。前一步比较的是多个品种的相对表现。

**4. 决定是否生成草稿**

开通订阅或相应体验权益后，在符合条件的回测结果中点「生成自动交易策略」。确认后只保存草稿。在「策略库」选 Testnet，打开刚生成的草稿详情，点「上架运行库」。回到同一张策略卡，点「运行策略」并选「仅扫描」，核对版本、交易对与周期后确认启动扫描。扫描只生成信号。自动执行另需上架、授权与风控检查。

[![决定是否生成草稿](../assets/factor-costs-019.png)](../assets/factor-costs-019.png)

第二张图演示订阅界面。回测尚未完成，所以生成按钮不可用。参数仅说明操作方法。若行情不足，先检查交易所、产品、历史覆盖与网络，再继续。

[安全与透明](https://stedvor.com/security.html) · [功能对照](editions.md)

## English

1. Check for Apple Silicon and macOS 26 or later. Use the [verified website download](https://stedvor.com/download-full-en.html#packages) or choose `STEDVOR-0.1.10-macos-arm64.zip` under Assets on the [GitHub release](https://github.com/qaqdjh/STEDVOR/releases/tag/v0.1.10).
2. Verify and unpack the ZIP. Drag STEDVOR to Applications. The app is locally signed and has no Apple Developer ID signature or notarization. Read the [first launch guide](https://stedvor.com/download-full-en.html#installation).
3. Choose Continue with free features, or enter your website username in the app and use your password or Sign in with browser. On a personal Mac, select Remember this device to stay signed in.

Open STEDVOR from Applications. If Apple cannot verify the app, click Done. Only after confirming the source and checksum, go to System Settings → Privacy & Security → Security, locate STEDVOR, select Open Anyway, confirm again and authenticate if prompted. [Apple guidance](https://support.apple.com/en-us/102445)

If macOS reports malware or damage, or the option is missing, stop and [contact support](feedback.md). Keep system security enabled.

When registering, verify your email if prompted and save your recovery code. In the app, open Settings → Account & subscription → Sign in / Register, enter your website username and review the agreement if prompted. Select Sign in with browser, match the code shown in the app and approve it on the website, then return to the app. You can also sign in with your password. View entitlements under Subscription & access.

To explore public markets, select Testnet and open Market Scanner. Check the exchange and product, refresh prices and check the timestamp. No order or bot is needed.

---

[历史资料，仅适用旧版 / Previous preview only](https://github.com/qaqdjh/STEDVOR/blob/10626ec6255af10009d5be19fb73be523c1df357/docs/quick-start.md)

## 更新和换机 / Updates and migration

1. 暂停使用过的账户及环境中正在运行的策略和独立扫描器，确认都已停止。记下「设置 → 系统与更新」中的修订号及「数据与存储」中的实际目录。
2. 在旧应用「设置 → 备份与恢复」创建备份，将备份 ZIP 复制到数据目录以外。退出应用，在访达中拷贝整个旧应用到独立的修订号文件夹，或保留该修订的原安装 ZIP。核对新包后替换「应用程序」中的应用，从那里打开。
3. 核对新修订号以及既有策略和研究记录。数据目录相同时，就地升级沿用原数据。只有两边目录确实不同且需要迁移时，才备份目标数据并暂存、恢复来源备份。
4. 需要回退时，先保留升级后新增的资料，退出新版并把保存的旧应用拷回「应用程序」。只有旧版正常打开且需要还原资料时，才使用由该修订创建的升级前备份。遇到不兼容或无法启动，请保留原件并联系支持。[两种目录的具体操作与回退](https://stedvor.com/download-full.html#basic-migration)

1. Stop active strategies and standalone scanners in each account and environment you used. Confirm both have stopped. Note the old revision under Settings → System & updates and the actual directories under Data & storage.
2. In the old app, create a backup under Settings → Backup & restore and copy its ZIP outside the data directory. Quit the app. In Finder, copy the entire old app to a separate folder named after its revision, or save its original installer ZIP. After verifying the new installer, replace the app in Applications and open it there.
3. Check the new revision and your existing strategies and research records. When the data directory is the same, the new app uses the existing data. Only migrate a backup if the directories actually differ and you want to transfer data. Back up the destination before staging the source backup.
4. To roll back, save any records created since the update first. Quit the new app, copy the saved old app back to Applications and open it. If data also needs restoring and the old app opens, use a pre-upgrade backup created by that revision. If the app cannot open or reports incompatible data, keep both copies and contact support. [Directory-specific steps and rollback](https://stedvor.com/download-full-en.html#basic-migration)

### 换到另一台 Mac

1. 在旧 Mac 保持登录，打开「设置 → 账户与订阅」。要带走最新的标准策略、自选和布局，选「上传到云端」并保管好同步口令。要带走因子、策略历史或已完成的回测，使用有效体验或订阅权益，进入「研究档案迁移」，点「导出加密档案」。保存档案文件并单独保管档案口令。
2. 在新 Mac 登录同一账号。从云端导入时输入同步口令；恢复研究时，把档案文件复制到新 Mac，点「打开换机档案」，输入档案口令并预览。按需恢复策略历史或重放回测，核对策略版本和结果。
3. 两台 Mac 可以同时登录。旧机不再使用时，可从设备列表退出旧设备。交易所密钥须在新机配置；恢复的策略是独立草稿，需要自行上架和启动。退出账号会保留已有的币安交易授权。

### Move to another Mac

1. Stay signed in on the old Mac and open Settings → Account & subscription. Choose **Upload** in Cloud sync to take your latest standard strategies, watchlists and layouts with you. Keep the sync passphrase. For factors, strategy history or completed backtests, use an active trial or subscription, open **Research archive** and choose **Export encrypted archive**. Save the file and keep its archive passphrase separately.
2. Sign in to the same account on the new Mac. Use the sync passphrase to import a cloud snapshot. For research records, copy the archive to the new Mac, choose **Open an archive from another device**, enter its passphrase and review the preview. Restore strategy history or replay a backtest as needed, then check the versions and results.
3. Both Macs can stay signed in. When you retire the old Mac, you can sign it out from the device list. Configure exchange keys on the new Mac. Restored strategies are independent drafts that you can publish to the run library and start separately. Signing out preserves existing Binance trading grants.

### First factor experiment

[Watch the 48-second walkthrough](https://stedvor.com/tour-en.html#demo) · [Compare commissions across 186 simulated trades](https://stedvor.com/tour-en.html#case-study)

Continue with free features. These offline screenshots show the 0.1.9 interface. Running the experiment requires public market data, without exchange keys.

**1. Start with a question**

Open Research → Factor Lab and choose Reversion (反转), the five-hour rule -RET_TIME("5h"). The screenshots use Chinese labels. A factor is a rule for ranking markets. Here, a bigger drop in the last five hours gives a market a higher score. Do higher scores precede stronger returns?

**2. Check a separate period**

Choose public Binance Testnet data and the BTC, ETH and SOL benchmark. Set 15-minute candles and a horizon of eight bars, or two hours. Run the current factor. Check coverage and the holdout sample, which was kept separate during fitting. A small sample may be inconclusive.

[![Check a separate period](../assets/factor-lab-019.png)](../assets/factor-lab-019.png)

**3. Include execution costs**

Configure a return backtest for the current formula (配置当前公式收益回测). Check the pair, direction, fees, slippage and funding, then start the full return backtest (启动完整交易收益回测). Compare results before and after costs and check maximum drawdown. The single-pair test answers a different question from the cross-market ranking.

**4. Decide whether to save a draft**

With eligible trial or subscription access, select Generate automated strategy (生成自动交易策略) on a qualifying backtest. Check the formula, thresholds and risk settings. Confirm to save a draft. In Strategy Library, select Testnet, open the new draft and add it to the run library (上架运行库). On the same card, choose Run strategy (运行策略), then Scan only (仅扫描). Check the version, pair and interval before confirming the scan. Scanning only produces signals. Automated trading requires separate listing, authorization and risk checks.

[![Decide whether to save a draft](../assets/factor-costs-019.png)](../assets/factor-costs-019.png)

The second image shows the subscription view before a result is ready. The disabled generation button is expected. The settings illustrate the controls. If data is missing, check the venue, product, historical coverage and network first.

[Security and transparency](https://stedvor.com/security-en.html) · [Compare features](editions.md#english)
