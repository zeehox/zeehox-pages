# ZeehoX 投屏 · 安装说明与码表预览

「ZeehoX 投屏」是 **HarmonyOS NEXT** 应用，把手机画面投到 ZEEHO 仪表，**不需要登录**。

> **重要：鸿蒙调试安装必须先登记设备，开发者重新发包后才能安装。**
> 安装包是华为开发者调试签名，只能装在签名时已登记 UDID 的手机上：
>
> 1. 手机打开开发者模式和 USB 调试，用 `hdc shell bm get --udid` 查出 UDID；
> 2. 把 UDID 私信发给开发者（抖音 ID `79107510411`，或邮件）；
> 3. 开发者把你的 UDID 加入白名单，**重新签名并重新发包**；
> 4. 下载**重新发布后的新包**再安装。
>
> 第 3 步完成之前下载的包，无论版本号是否相同都装不上（提示签名或设备校验失败）。

本仓库是它的静态网站，包括：

- [安装说明](https://zeehox.github.io/zeehox-pages/install.html)：开发者模式教程、加入签名白名单、用 `hdc` 或 WorkBuddy 安装；
- [码表主题预览](https://zeehox.github.io/zeehox-pages/)：在浏览器里查看 6 套自绘「虚拟码表」样式。

ZeehoX Cast is a HarmonyOS NEXT app that casts a speedometer or the phone screen to ZEEHO
dashboards without signing in. This site hosts its install guide and a live preview of the meter styles.

## 功能 Features

| 模式 | 说明 |
| --- | --- |
| 虚拟码表 | 手机本机绘制码表画面投到仪表，6 套样式可选；车速可用手机 GPS 估算；灭屏后可继续投屏（长时间灭屏未在实车充分验证） |
| 整屏镜像 | 把手机屏幕实时投到仪表；需要在系统弹窗里允许录屏，**灭屏时没有画面**（鸿蒙系统限制） |

- 在仪表打开投屏页后，在应用里「搜索附近仪表」，按名称连接，再到仪表上确认；可记住配对，打开应用自动连接虚拟码表。
- 不登录，所以码表上的电量与续航显示 `--`；应用也无法判断车型是否支持投屏，不支持的车型会在连接时失败。
- 第三方工具，与 ZEEHO 官方无关；投屏功能目前只在开发者自己的车辆上测试过。

## 安装 Install

包名 `com.arter.zeehox.cast`。应用没有上架应用市场，使用华为调试签名，**只能装在已登记 UDID 的手机上**：

1. 手机打开开发者模式和 USB 调试，用 `hdc shell bm get --udid` 查出 UDID；
2. 私信开发者（抖音 ID `79107510411`，或邮件）加入白名单。UDID 属于设备标识，请不要公开贴出；
3. 到 [下载页](https://zeehox.github.io/zeehox-release/) 下载最新签名包，`hdc install -r` 安装。

只提供已签名的安装包，不提供未签名包。完整图文步骤、常见问题，以及可直接复制给 WorkBuddy 等 AI 助手的提示词，
见 [install.html](install.html)。

## 码表样式 Styles

| key | 中文 | English |
| --- | --- | --- |
| classic | 赛博运动 | Cyber Sport |
| sport | 竞速仪表 | Moto Sport |
| minimal | 极简日间 | Daylight Clean |
| lexus | 雷克萨斯 F | Lexus F Sport |
| ktm | KTM 橙带 | KTM Tape |
| rush | 极速光轨 | Light Rush |

- 码表由应用本机绘制（样式参考 [zeewho-labs/themes](https://github.com/zeewho-labs/themes)），**与仪表自带的官方主题无关**。
- 预览页与应用里的码表画面一致；速度 / 电量 / 续航 / 时间为示例值，
  应用没有的数据（功率、胎压等）不显示，无数据时显示 `--`。

开发者 arter · 抖音 ID 79107510411 · arterforyou1206@gmail.com
