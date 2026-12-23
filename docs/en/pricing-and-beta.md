**English** | [简体中文](../zh/pricing-and-beta.md) · [Back to README](../../README.md)

# Pricing, Beta Channels & Release Notes

> Updated **2026-12-22** · Applies to **Inling Browser Free Beta** (see [What's New](https://inling.app/changelog/) for the latest version number)

This page summarizes what is free during the Inling Browser beta, how BYOK billing works, where to install on each platform, and highlights from recent updates.

## Pricing & Availability

| Item | Current Status (`2026-12-22`) | Details |
| --- | --- | --- |
| **Inling Browser (iOS / iPadOS / HarmonyOS / Android)** | **Free Beta (`$0`)** | Zero browser ads, feeds, or launch pop-ups; Reader Mode, built-in PDF viewer, extensions, userscripts, and 7-group E2EE sync are included *(third-party sites can still display their own ads)* |
| **Guest Mode** | **Free (`$0`), No Account** | Browse without signing in; includes Reader Mode, immersive full screen, built-in PDF viewer, and userscripts |
| **Bring Your Own Key (BYOK)** | **Optional, Direct to Provider** | Usage charges, quotas, and data policies belong strictly to your chosen provider; your API key stays local and never passes through Inling's servers |
| **Desktop Builds (macOS / Windows / Linux)** | **Coming Soon** | No public desktop build has been released yet |
| **Next-Generation AI Learning Platform** | **Coming Soon (Pricing TBD)** | Study notebooks, adaptive paths, practice, mistake correction, and review; plans will be published before launch |

## Beta Installation Channels

**Inling Browser is not yet listed on the formal Apple App Store, Google Play Store, or Huawei AppGallery production storefronts.** All platforms ship via official beta channels or our official APK link. Always update from the original channel you installed from and avoid third-party mirrors.

| Platform | Beta Channel | Direct Link | Setup Notes |
| --- | --- | --- | --- |
| **iOS / iPadOS** (iPhone & iPad) | **Apple TestFlight** | [Open TestFlight Invite](https://testflight.apple.com/join/4J83KA4Q) | Install TestFlight from the App Store first, then reopen the invite link to join. Available places and minimum OS are shown live in TestFlight. **Extensions require iOS/iPadOS 18.4 or later.** iPad adds a widescreen sidebar. ([iOS guide](https://inling.app/download/ios/)) |
| **HarmonyOS** (Huawei phones, tablets & foldables) | **Huawei AppTest** | [Open AppTest Invite](https://appgallery.huawei.com/apptest/6r4f8jAedsE) | Open on your Huawei device, sign in with your Huawei ID, confirm device eligibility, and join. Updates arrive via AppTest. Local `.crx` extensions require a Chrome Web Store publisher signature. ([HarmonyOS guide](https://inling.app/download/harmonyos/)) |
| **Android** (Phones & tablets) | **Official APK** | [Download Official APK](https://api.inling.net/api/v1/downloads?platform=android) | Split into **Chromium** (Chrome/Edge stores & `.crx`) and **GeckoView** (Firefox `.xpi`) builds. Because it isn't distributed via Google Play, updates do not install silently through Play Store. ([Android guide](https://inling.app/download/android/)) |

## Recent Updates

- **AI Chat & Interactive Replies:** Redesigned chat bubbles with softer streaming replies, swipe-right to quote messages in follow-ups, richer interactive visuals inside chats, an AI reply reporting option, and clearer protocol naming for custom endpoints.
- **Full-Screen Reading & Rebuilt PDF Viewer:** Wide-screen full-screen Reader Mode with curved page-turn animation, sharper in-tab PDF rendering, and improved external PDF handoff into Inling across Android, iOS, and HarmonyOS.
- **Start Page & Cloud Tabs:** Updated frosted and flat Start Page styles with prewarm caching, per-device horizontal Cloud Tabs carousel, unified mobile/desktop site switching, and refined bottom-bar collapse behavior.
- **Large Userscripts & Stability:** Segmented preview and separate metadata header editing for long `.user.js` scripts, plus automatic webpage renderer recovery on the Android Chromium build after unexpected crashes.
- **Legacy Cloud Sync Retired:** Older client builds can no longer connect to cloud sync following the backend upgrade—update to the latest version to continue syncing across devices.
- **Full Changelog:** [What's New](https://inling.app/changelog/)

## Installation Support

Email `customer-support@inling.net` or ask in [Discord](https://discord.gg/9d4DHqTQG) with your **device model, OS version, installation channel, and exact error message**. **Never include passwords, API keys, or your 6-digit sync PIN.**
