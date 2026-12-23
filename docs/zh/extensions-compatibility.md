[English](../en/extensions-compatibility.md) | **简体中文** · [返回主文档](../../README_CN.md)

# 移动端扩展与用户脚本兼容说明

> 更新至 **2026-12-22** · 适用范围：**Inling 浏览器免费内测版**

把桌面浏览器扩展装到手机上，最常遇到的几个问题都很具体：包明明装进去了但网页没反应、弹窗在竖屏下被裁掉一半，或者切到别的 App 再回来时脚本已经被系统后台回收。因为底层内核和系统沙箱机制不同，各端能跑什么、卡在哪里差别很大，下面按四套运行时把边界列清楚。

## 各平台运行时说明

| 平台与内核 | 扩展安装入口 | 关键系统与签名约束 | 原生用户脚本（Userscript） |
| --- | --- | --- | --- |
| **Android · Chromium 版** | Chrome 网上应用店、Microsoft Edge 加载项商店（`.crx`） | 行为最接近桌面 Chrome；Chrome 商店连通性看当前网络环境，Edge 加载项商店通常更容易直连 | 支持（贴链接或导本地 `.user.js`） |
| **Android · GeckoView 版** | Firefox Add-ons（`.xpi`） | 走火狐扩展生态，安装时需选择 Firefox 对应版本 | 支持（贴链接或导本地 `.user.js`） |
| **鸿蒙 · ArkWeb** | 本地打开 `.crx` 安装包 | **ArkWeb 要求 `.crx` 必须带 Chrome 商店发布者签名**，未签名或非商店来源包无法加载；因此鸿蒙版未接入 Edge 商店 | 支持（贴链接或导本地 `.user.js`） |
| **iOS / iPadOS · WebKit** | 内置扩展商店或兼容本地扩展包 | 需要 **iOS / iPadOS 18.4 及以上** 才启用扩展运行时；后台保活和部分高级改请求头、重定向接口受 WebKit 沙箱限制 | 支持（贴链接或导本地 `.user.js`） |

## 6 类常见扩展测试观察

发版前我们会挑选几类常见扩展做实际测试，涵盖页面脚本注入、样式与 DOM 修改、弹窗、网络拦截规则以及多脚本管理等接口。扩展作者自身也在频繁更新 Manifest 与权限，下表记录的是真实测试观察与常见注意点，不代表对所有第三方插件或未来版本的绝对承诺：

| 扩展类别 | 示例扩展 | 测试重点 | 移动端注意点 |
| --- | --- | --- | --- |
| **格式化与轻工具** | JSON Formatter | 基础 Content Script 注入与渲染 | 兼容性稳定，一般装完即生效，可打开任意 JSON 链接验证 |
| **网页外观与换肤** | Dark Reader | 大范围 CSS / DOM 改写 | 复杂动态网站可能轻微掉帧；折叠屏展开或合上后如排版错位，刷新页面即可恢复 |
| **单页应用（SPA）增强** | SponsorBlock | SPA 路由监听与页面控件注入 | 手机版网页（`m.*`）DOM 结构常与桌面版不同，未触发时可尝试切到「桌面版网站」 |
| **密码管理与弹窗** | Bitwarden | Popup 弹窗、持久化存储与表单填充 | 弹窗易受屏幕宽度限制；横屏、平板或 iPad 宽屏下操作比手机竖屏更顺手 |
| **声明式内容规则** | AdGuard | Declarative Net Request（DNR）规则编译 | 基础拦截较稳，但修改请求头、复杂重定向等高级规则各端支持深度不同，建议针对核心规则实测 |
| **脚本管理器** | Tampermonkey | 多脚本共存与跨站请求权限 | 轻量阅读脚本建议优先用 Inling **内置用户脚本**，更省内存；仅在强依赖 Tampermonkey 专属私有 API 时再装完整扩展 |

<img src="../../assets/zh/extensions-tabs.webp" width="260" alt="Inling 浏览器移动端扩展管理页面" />

> **测试建议：** 不要一次性导入大量扩展。每次先装 1 个核心扩展，在两个常用网站确认可用后，**切去其他应用等 1 分钟再切回**，验证扩展弹窗和脚本在移动系统后台策略下是否依然正常。

## 什么时候不用装完整扩展？

1. **只跑几个 Greasy Fork 阅读脚本：** 直接在「扩展与脚本 → 用户脚本」里贴 `.user.js` 链接或导入本地文件即可。单个脚本出错时管理页会标出具体行号，不会拖慢启动。如果脚本强依赖 Tampermonkey / Violentmonkey 的桌面高级私有 API，仍需使用脚本管理器。
2. **只想调字号、行距或精简排版：** 在网页菜单点「适配此网页」，用自然语言描述你想修改的排版效果，可实时预览、保存或撤销，不必单独找油猴脚本。（详见 [一句话改网页排版实操](https://www.inlingai.com/blog/ai-webpage-reshaping-guide/)）
3. **换新设备不想重新逐个找插件：** 在 7 组端到端加密同步中开启「扩展与用户脚本」，新设备输入 6 位 PIN 解锁后，打开「云端扩展库」即可按当前平台内核一键重装。（详见 [同步范围说明](https://www.inlingai.com/faq/#sync-scope) · [多机跨系统同步指南](https://www.inlingai.com/blog/cross-platform-browser-sync-ios-harmonyos-android/)）

## 提交兼容问题反馈

如果某个常用的扩展或脚本在 Inling 浏览器上表现异常或无法加载，欢迎带上**设备型号、系统版本、扩展名称与复现步骤**反馈给我们：

- [提交扩展兼容 Issue](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml)
- 邮件联系：`customer-support@inling.net`
- 各端下载与更新：[下载总览](https://www.inlingai.com/download/) · [Android](https://www.inlingai.com/download/android/) · [鸿蒙](https://www.inlingai.com/download/harmonyos/) · [iOS / iPadOS](https://www.inlingai.com/download/ios/) · [更新日志](https://www.inlingai.com/changelog/)
