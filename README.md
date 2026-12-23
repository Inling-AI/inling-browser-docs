<div align="center">

<img src="./assets/icon.webp" width="84" alt="Inling Browser icon" />

# Inling Browser

Ad-free mobile browser with extensions, userscripts, encrypted sync, and optional in-page AI.

[简体中文](./README_CN.md) · [**Install Beta**](https://inling.app/download/) · [Official Site](https://inling.app/) · [Documentation](#documentation) · [Feedback](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml)

</div>

---

Inling Browser is an ad-free mobile browser currently in free beta (docs updated `2026-12-22`) across **iOS, iPadOS, HarmonyOS, and Android**. It keeps the browser itself free of launch ads, pop-ups, and news feeds while supporting mobile browser extensions, built-in userscripts, 7-group end-to-end encrypted sync, Reader Mode, a built-in PDF viewer, and optional in-page AI with BYOK and a one-switch shutoff.

## Screenshots

| Clean Start Page | Mobile Extensions | 7-Group Encrypted Sync | In-Page AI |
| :---: | :---: | :---: | :---: |
| <img src="./assets/en/hero-home.webp" width="190" alt="Inling Browser clean start page" /> | <img src="./assets/en/extensions-tabs.webp" width="190" alt="Inling Browser mobile extensions manager" /> | <img src="./assets/en/encrypted-sync.webp" width="190" alt="Inling Browser 7-group encrypted sync" /> | <img src="./assets/en/agent-browser-use.webp" width="190" alt="Inling Browser in-page AI" /> |

## Key Features

- **Ad-Free Browsing & Guest Mode**: Zero browser ads, launch pop-ups, or news feeds *(third-party websites still serve their own ads)*. Guests can browse without signing in and use Reader Mode, immersive full screen, the built-in PDF viewer, and userscripts.
- **Mobile Extensions & Userscripts**: Android ships separate Chromium (`.crx`) and GeckoView (`.xpi`) builds, HarmonyOS installs local `.crx` packages carrying a Chrome Web Store publisher signature, and iOS `18.4+` supports extensions—all alongside a built-in `.user.js` userscript manager.
- **Workspaces & Focused Reading**: Separate tabs into dedicated workspaces, read with four eye-friendly Reader Mode paper tones and a built-in PDF viewer, or reshape cluttered pages using plain-English layout requests.
- **7-Group End-to-End Encrypted Sync**: Toggle sync and clear cloud data independently for bookmarks, tabs (including Cloud Tabs), history, passwords, settings, extensions & userscripts, and AI chats (text and images share one switch), encrypted locally and unlocked with your 6-digit PIN.
- **Optional In-Page AI with BYOK & Off-Switch**: Swipe down with two fingers on any page to ask follow-up questions, attach multiple images, search with sources, or filter across pages. Bring your own local API key (BYOK) for direct provider authentication, or turn off all AI features globally with one switch.
- **Roadmap**: Desktop apps (macOS, Windows, Linux) and a next-generation AI learning platform (study notebooks, adaptive paths, practice & review — pricing TBD) are coming soon.

## Platforms & Installation

Inling Browser is not yet listed on the formal Apple App Store, Google Play Store, or Huawei AppGallery storefronts; all platforms distribute through official beta channels or our official APK link:

| Platform | Channel | Direct Entry | Notes |
| --- | --- | --- | --- |
| **iOS / iPadOS** | Apple TestFlight | [Open TestFlight](https://testflight.apple.com/join/4J83KA4Q) | Extensions require **iOS/iPadOS 18.4+**; iPad adds a widescreen sidebar · [Install guide](https://inling.app/download/ios/) |
| **HarmonyOS** | Huawei AppTest | [Open AppTest](https://appgallery.huawei.com/apptest/6r4f8jAedsE) | Tuned for Huawei phones, tablets, and foldables; local `.crx` requires a Chrome Web Store publisher signature · [Install guide](https://inling.app/download/harmonyos/) |
| **Android** | Official APK | [Download APK](https://api.inling.net/api/v1/downloads?platform=android) | Separate Chromium and GeckoView APK builds; updates arrive via the official download page · [Install guide](https://inling.app/download/android/) |

## Privacy & Sync

When you configure BYOK under `Settings → AI & Scripts`, your API key stays on your device and authenticates directly with your chosen model provider without routing through Inling's servers; provider billing, quotas, and data policies apply. Flipping the global AI switch off hides all AI controls and stops further AI requests.

With cloud sync enabled, your device encrypts each selected group before upload and protects the key with a user-set 6-digit PIN. Inling cannot read encrypted payloads or recover a forgotten PIN. Read [Privacy, BYOK & 7-Group Encrypted Sync](./docs/en/privacy-byok-sync.md) and our [Privacy Policy](https://inling.app/legal/privacy-policy/) for full details.

## Documentation

- [Mobile Extensions & Userscripts Compatibility](./docs/en/extensions-compatibility.md) — Exact boundaries across the 4 mobile runtimes, 6 tested add-on examples, and when built-in scripts are simpler
- [Privacy, BYOK & 7-Group Encrypted Sync](./docs/en/privacy-byok-sync.md) — Local BYOK routing, one-switch AI shutoff behavior, and 6-digit PIN rules
- [Browser Comparisons](./docs/en/comparison.md) — Side-by-side comparisons against Brave, Dia, Comet, Arc Search, and Orion, plus 7 Android alternatives to Kiwi Browser
- [Pricing, Beta Channels & Release Notes](./docs/en/pricing-and-beta.md) — Free beta scope, platform setup notes, and recent release highlights
- [Frequently Asked Questions](./docs/en/faq.md) — 12 straight answers on guest mode, extensions, sync recovery, and desktop progress

## About this Repository

This repository hosts bilingual product documentation, mobile extension compatibility notes, and tracks user feedback via [GitHub Issues](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml).

Inling Browser is not open-source software, and this repository **does not contain client source code**. For install help or community discussion, join [Discord](https://discord.gg/9d4DHqTQG) or email [customer-support@inling.net](mailto:customer-support@inling.net).
