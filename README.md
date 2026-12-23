# ZeehoX 投屏 · 安装说明与码表预览

「ZeehoX 投屏」是 **HarmonyOS NEXT** 应用，把手机画面投到 ZEEHO 仪表，**不需要登录**。

> **两个安装包分开下载。已签名包要先登记设备；未签名包不能直接安装。**
>
> - 已签名包：[`zeehox-cast-1.0.9.hap`](https://zeehox.github.io/zeehox-release/zeehox-cast-1.0.9.hap)。调试签名，只能装在已登记 UDID 的手机上。把 UDID 私信发给开发者（抖音 ID `79107510411`，或邮件）后，等开发者重新发布已签名包再下载。
> - 未签名包：[`zeehox-cast-1.0.9-unsigned.hap`](https://zeehox.github.io/zeehox-release/zeehox-cast-1.0.9-unsigned.hap)。不能直接安装。自行签名需要包名为 `com.arter.zeehox.cast`、且包含本机 UDID 的调试 Profile。这个包名已登记在本开发者的应用下，其他人的账号能否为这个包名生成调试 Profile 尚未验证。请用「鸿蒙HDC助手」在另一台 Android 手机上签名安装未签名包，见安装说明。

> 另有需要极核账号的「ZeehoX 完整版」（`com.arter.zeehoo`），只在 [HAP Store](https://www.sydxky.cn/detail.php?id=1788) 发布，同样用鸿蒙HDC助手安装（助手里点「下载并安装」）。两个版本的区别与完整版风险说明见 [下载页](https://zeehox.github.io/zeehox-release/)。

本仓库是它的静态网站，包括：

- [安装说明](https://zeehox.github.io/zeehox-pages/install.html)：用鸿蒙HDC助手安装的完整步骤，含开发者模式与无线调试；
- [连接方式与排查](https://zeehox.github.io/zeehox-pages/help.html)：五种连接仪表的方式、搜不到仪表的排查步骤，以及怎样导出日志 zip 发给开发者；
- [码表主题预览](https://zeehox.github.io/zeehox-pages/)：在浏览器里查看 6 套自绘「虚拟码表」样式。

ZeehoX Cast is a HarmonyOS NEXT app that casts a speedometer or the phone screen to ZEEHO
dashboards without signing in. This site hosts its install guide and a live preview of the meter styles.

## 功能 Features

| 模式 | 说明 |
| --- | --- |
| 虚拟码表 | 手机本机绘制码表画面投到仪表，6 套样式可选；车速可用手机 GPS 估算；灭屏后可继续投屏 |
| 整屏镜像 | 把手机屏幕实时投到仪表；需要在系统弹窗里允许录屏，**灭屏时没有画面**（鸿蒙系统限制） |

- 在仪表打开投屏页后，在应用里「搜索附近仪表」，按名称连接，再到仪表上确认；可记住配对，打开应用自动连接虚拟码表。
- 不登录，所以码表上的电量与续航显示 `--`；应用也无法判断车型是否支持投屏，不支持的车型会在连接时失败。
- 第三方工具，与 ZEEHO 官方无关；已测试可用：极核 AE5i Pro + HUAWEI Mate 80 Pro Max（虚拟码表、整屏镜像）。

## 安装 Install

应用没有上架华为应用市场，统一用开发者做的 [鸿蒙HDC助手](https://zeehox.github.io/hdcutils/) 安装，步骤见 [install.html](https://zeehox.github.io/zeehox-pages/install.html)：不用电脑，需要另一台 Android 手机。在 Android 手机上从 [助手下载页](https://zeehox.github.io/hdcutils/) 装好最新版，通过 WiFi 无线调试连上鸿蒙手机，用自己的华为账号自动签名并安装；也可以只查 UDID 发给开发者。其他人的账号能否为本应用包名生成调试 Profile 尚未验证。

UDID 属于设备标识，请不要公开贴出。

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
