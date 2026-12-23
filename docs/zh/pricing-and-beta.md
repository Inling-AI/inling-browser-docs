[English](../en/pricing-and-beta.md) | **简体中文** · [返回主文档](../../README_CN.md)

# 免费内测、安装渠道与更新说明

> 更新至 **2026-12-22** · 适用范围：**Inling 浏览器免费内测版**（最新版本号以渠道及 [更新日志](https://www.inlingai.com/changelog/) 为准）

这份说明把 Inling 浏览器当前的免费范围、BYOK 的费用归属、三端内测渠道以及最新版本更新一次讲清楚。

## 费用与可用状态

| 项目 | 当前状态（`2026-12-22`） | 说明 |
| --- | --- | --- |
| **Inling 浏览器（iOS / iPadOS / 鸿蒙 / Android）** | **免费内测（0 元）** | 零广告、零信息流、零开屏弹窗；阅读模式、内置 PDF、扩展与用户脚本、7 组端到端加密同步全部可用（ps：第三方网页自带广告仍可能出现，需靠扩展或过滤规则处理） |
| **访客模式** | **免费、免注册** | 不登录账号即可使用纯净浏览、阅读模式、沉浸全屏、内置 PDF 阅读器与用户脚本 |
| **自己填 API Key（BYOK）** | **可选、按所选服务商计费** | 填入哪家模型的 Key，费用、额度与数据政策就由该模型服务商直接决定，密钥保存在本地、不经过 Inling 服务器 |
| **桌面版（macOS / Windows / Linux）** | **即将推出** | 目前尚未公开发布桌面客户端 |
| **下一代 AI 学习平台** | **即将推出（定价待定）** | 包含学习笔记本、动态学习路径、练习纠错与复习，具体价格将在正式上线前公布 |

## 三端内测安装渠道

**Inling 浏览器目前尚未上架 Apple App Store、Google Play 和华为应用市场正式商用商店**，三端均通过官方内测通道或官网 APK 分发。请只从原官方渠道安装和升级，避免安装来源不明的同名安装包。

| 平台 | 分发渠道 | 安装直达入口 | 安装步骤与注意点 |
| --- | --- | --- | --- |
| **iOS / iPadOS**（iPhone / iPad） | **Apple TestFlight** | [打开 TestFlight 邀请](https://testflight.apple.com/join/4J83KA4Q) | 先按提示从 App Store 免费安装 TestFlight，再重新打开邀请链接接受测试。名额与最低系统以 TestFlight 实时显示为准；**扩展运行时要求 iOS / iPadOS 18.4 及以上**；iPad 支持宽屏侧栏。（[iOS 安装指南](https://www.inlingai.com/download/ios/)） |
| **HarmonyOS 鸿蒙**（华为手机 / 平板 / 折叠屏） | **华为 AppTest** | [打开华为 AppTest 邀请](https://appgallery.huawei.com/apptest/6r4f8jAedsE) | 在要安装的华为设备上打开链接，登录华为账号确认测试资格后加入测试，后续也在 AppTest 更新。本地 `.crx` 扩展需具备 Chrome 商店发布者签名。（[鸿蒙安装指南](https://www.inlingai.com/download/harmonyos/)） |
| **Android 安卓**（手机 / 平板） | **官网 APK** | [下载官网 APK 安装包](https://api.inling.net/api/v1/downloads?platform=android) | 安卓分为 **Chromium 版**（连 Chrome/Edge 商店与 `.crx`）和 **GeckoView 版**（跑 Firefox `.xpi`）两个独立包；非应用市场分发，版本更新需回官网获取，不随系统商店静默更新。（[Android 安装指南](https://www.inlingai.com/download/android/)） |

## 近期更新要点

- **AI 对话与互动呈现：** 翻新对话气泡与流式回复效果，在消息上向右滑可快捷引用继续追问；增强对话内互动图表展示，新增异常回复举报入口，自定义模型协议命名更清晰。
- **全屏沉浸阅读与内置 PDF：** 大屏阅读模式支持全屏沉浸与曲面翻页效果；重构标签页内 PDF 阅读器提升清晰度，增强三端从其他应用直接交由 Inling 打开 PDF 的支持。
- **起始页与跨设备标签页：** 起始页新增磨砂与简洁平面质感并优化缓存预热；「其他设备的标签页」升级为按设备横向轮播预览，统一跨端移动版/桌面版切换比例。
- **用户脚本编辑与稳定性：** 打开体积较大的用户脚本时，默认开启分段预览，并将脚本信息头独立出来编辑，减少长代码浏览和修改时的卡顿；Android Chromium 版在网页渲染进程意外退出后支持自动重建恢复，减少白屏卡住的情况。
- **旧版云同步下线提醒：** 因云同步底层架构升级，旧版本客户端的云同步服务已下线，无法继续开启或同步，升级到最新版本即可恢复多端同步。
- **完整更新日志：** [官网更新日志](https://www.inlingai.com/changelog/)

## 安装遇到问题怎么办？

将**设备型号、系统版本、安装渠道和错误提示**发送至 `customer-support@inling.net`，或在 [QQ 交流群 `334511247`](https://qm.qq.com/q/Ez6CUV8VOM) 反馈。**发送截图或日志前请务必移除密码、API 密钥与 6 位同步 PIN。**
