<div align="center">

<img src="./assets/icon.webp" width="84" alt="Inling Browser icon" />

# Inling 浏览器 · Inling Browser

让手机和平板浏览更专注的跨端 AI 浏览器。

[English](./README.md) · [**安装内测版**](https://www.inlingai.com/download/) · [中文官网](https://www.inlingai.com/) · [详细文档](#详细文档) · [问题反馈](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml)

</div>

---

Inling 浏览器目前在 **iOS、iPadOS、鸿蒙 HarmonyOS 和 Android** 开放免费内测（文档更新至 `2026-12-22`）。浏览器本身保持零广告、零开屏弹窗与零信息流，同时支持移动端扩展与用户脚本、7 组端到端加密同步、阅读模式与内置 PDF 阅读器，以及可自填密钥或一键彻底关闭的页内 AI。

## 界面预览

| 纯净起始页 | 移动端扩展 | 7 组加密同步 | 页内 AI |
| :---: | :---: | :---: | :---: |
| <img src="./assets/zh/hero-home.webp" width="190" alt="Inling 浏览器纯净起始页" /> | <img src="./assets/zh/extensions-tabs.webp" width="190" alt="Inling 浏览器移动端扩展管理" /> | <img src="./assets/zh/encrypted-sync.webp" width="190" alt="Inling 浏览器 7 组端到端加密同步" /> | <img src="./assets/zh/agent-browser-use.webp" width="190" alt="Inling 浏览器页内 AI" /> |

## 主要功能

- **纯净浏览与访客模式**：浏览器自身零广告、零开屏、零信息流（第三方网页内嵌广告仍可能出现）；免登录即可使用纯净浏览、阅读模式、沉浸全屏、内置 PDF 与用户脚本。
- **移动端扩展与用户脚本**：Android 按 Chromium / GeckoView 拆包支持 `.crx` 与 `.xpi` 生态，鸿蒙支持带 Chrome 商店发布者签名的 `.crx`，iOS `18.4+` 支持扩展；三端均内置 `.user.js` 用户脚本管理器。
- **多工作区与专注阅读**：按学习、研究和日常拆分独立工作区；配备四套纸感阅读模式、沉浸全屏、高性能内置 PDF 阅读器，并支持用自然语言临时调整网页排版。
- **7 组端到端加密同步**：书签、标签页（含云端标签页）、浏览历史、密码、浏览器设置、扩展与用户脚本、AI 对话（含对话图片）7 组各自独立开关，本机加密后凭自设 6 位 PIN 解密。
- **按需呼出与可控的页内 AI**：网页内双指下滑即可针对当前页追问、发送多图提问、附出处联网检索或跨页筛选；支持本地保存 API Key（BYOK）直连自选模型服务商，也可在设置里一键彻底关闭全部 AI。
- **后续计划**：桌面版（macOS、Windows、Linux）与下一代 AI 学习平台（学习笔记本、动态路径、练习与复习，定价待定）即将推出。

## 支持平台与安装

Inling 浏览器目前尚未上架 Apple App Store、Google Play 和华为应用市场正式商用商店，三端均通过官方内测渠道或官网 APK 分发：

| 平台 | 分发渠道 | 安装入口 | 说明 |
| --- | --- | --- | --- |
| **iOS / iPadOS** | Apple TestFlight | [打开 TestFlight](https://testflight.apple.com/join/4J83KA4Q) | 扩展功能需系统 **18.4 及以上**；iPad 默认提供宽屏侧栏布局 · [安装指南](https://www.inlingai.com/download/ios/) |
| **HarmonyOS 鸿蒙** | 华为 AppTest | [打开 AppTest](https://appgallery.huawei.com/apptest/6r4f8jAedsE) | 适配华为手机、平板与折叠屏；本地 `.crx` 需带 Chrome 商店发布者签名 · [安装指南](https://www.inlingai.com/download/harmonyos/) |
| **Android 安卓** | 官网 APK | [下载 APK](https://api.inling.net/api/v1/downloads?platform=android) | 分发 Chromium 与 GeckoView 两个独立安装包；需回官网更新 · [安装指南](https://www.inlingai.com/download/android/) |

## 隐私与同步

自填 API Key（BYOK）保存在本机设备中，发起请求时直接向所选模型服务商认证，不经过 Inling 服务器；费用、额度与数据处理规则以该服务商条款为准。在「设置 → AI 与脚本」一键关闭全部 AI 功能后，界面入口隐藏且停止发送任何 AI 请求。

开启云同步时，数据先在设备本地加密为密文再上传，解密依赖用户自设的 6 位 PIN。Inling 无法读取加密数据，也无法代为找回或重置遗忘的 PIN。具体细节见 [隐私、BYOK 与加密同步](./docs/zh/privacy-byok-sync.md) 与官网 [隐私政策](https://www.inlingai.com/legal/privacy-policy/)。

## 详细文档

- [移动端扩展与用户脚本兼容说明](./docs/zh/extensions-compatibility.md) —— 四套运行时的具体边界、6 类常见扩展测试观察及脚本取舍
- [隐私、BYOK 与 7 组端到端加密同步](./docs/zh/privacy-byok-sync.md) —— 密钥直连、全局关闭 AI 与 6 位 PIN 同步细节
- [浏览器横向对比](./docs/zh/comparison.md) —— 对比 Brave、Dia、Comet、Arc Search、Orion，及 Kiwi 停更后 Android 替代方案
- [免费内测、安装渠道与更新说明](./docs/zh/pricing-and-beta.md) —— 免费边界、三端安装注意与近期更新要点
- [常见问题（FAQ）](./docs/zh/faq.md) —— 访客模式、扩展支持、桌面版进度等 12 个常见问题解答

## 关于这个仓库

本仓库用于托管 Inling 浏览器的中英双语说明文档、三端扩展与脚本兼容记录，并通过 [GitHub Issues](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml) 收集扩展兼容问题与产品反馈。

Inling 浏览器并非开源软件，本仓库**不包含客户端源代码**。日常使用求助或反馈也可以加入 [QQ 交流群 `334511247`](https://qm.qq.com/q/Ez6CUV8VOM) 或联系 [customer-support@inling.net](mailto:customer-support@inling.net)。
