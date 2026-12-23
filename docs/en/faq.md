**English** | [简体中文](../zh/faq.md) · [Back to README](../../README.md)

# Frequently Asked Questions (FAQ)

> Updated **2026-12-22** · Applies to **Inling Browser Free Beta**

### 1. What is Inling Browser?

Inling Browser is an ad-free AI mobile browser currently in free public beta across **iOS, iPadOS, HarmonyOS, and Android**. It brings together zero browser ads or feeds, mobile browser extensions and userscripts, 7-group end-to-end encrypted sync, Reader Mode, a built-in PDF viewer, and optional in-page AI.

### 2. Is it free and ad-free? Will ads be added later?

It is free during beta (`$0`) and keeps the browser UI free of ads, splash pop-ups, and news feeds. *(Note: "ad-free" means Inling does not inject browser ads or feeds—third-party websites can still show their own ads unless filtered by an extension or rule.)* Future monetization is planned around the upcoming AI learning platform rather than browser splash ads.

### 3. Can I use it without creating an account?

Yes. Guest mode requires no sign-in for normal browsing, four Reader Mode paper tones, immersive full screen, the built-in PDF viewer, and userscripts. An account is only needed if you choose to enable cloud sync or hosted AI features.

### 4. Can I turn off all AI features?

Yes. Turning off all AI features under **Settings → AI & Scripts** hides AI controls, ends active chats, and **stops further AI requests**. Browsing, Reader Mode, PDFs, extensions, and userscripts continue working normally, and existing chats and model configurations remain intact if you re-enable AI later.

### 5. Does BYOK route my API key through Inling's servers? Who bills for it?

No, your API key stays on your device. Enter your provider's protocol, endpoint URL, API key, and model name under **Settings → AI & Scripts**; your device authenticates directly with that provider. Billing, rate limits, and data policies belong strictly to your chosen provider.

### 6. Can I sync only bookmarks or extensions without syncing history or AI chats?

Yes. End-to-end encrypted sync is split into **7 independent groups**, each with its own toggle and cloud delete control: **bookmarks, tabs (including Cloud Tabs), browsing history, passwords, browser settings, extensions and userscripts, and AI chats (text and images share one switch)**. Website login cookies never sync—Cloud Tabs simply reopen URLs across devices.

### 7. What happens if I forget my 6-digit sync PIN?

**It cannot be recovered or reset.** Your device encrypts data locally before upload, and only ciphertext is stored on the server. Because Inling cannot read your data or reset a forgotten **6-digit PIN**, save it in a password manager as soon as you set it up.

### 8. Which extensions and userscripts work on Android, HarmonyOS, and iOS?

Android ships two separate APKs: **Chromium** (Chrome Web Store, Edge Add-ons, `.crx`) and **GeckoView** (Firefox `.xpi`). **HarmonyOS (ArkWeb)** opens local `.crx` packages carrying a **Chrome Web Store publisher signature**. **iOS/iPadOS** requires **OS 18.4 or later** for extensions. Built-in `.user.js` userscripts work on all three platforms. ([Compatibility details](./extensions-compatibility.md))

### 9. Is there a desktop app for macOS, Windows, or Linux yet?

Not yet. Desktop versions (macOS, Windows, Linux) and the next-gen AI learning platform are upcoming and not publicly released as of `2026-12-22`. If you need live desktop tab and history sync today, Brave, Dia, Comet, Edge, or Firefox is a better fit right now.

### 10. How does Inling compare to Kiwi Browser, Brave, Dia, and Arc Search?

- **Kiwi Browser:** Archived in January 2025 with no further security patches; Inling offers active Chromium and GeckoView Android builds plus cross-OS sync.
- **Brave:** Strong default Shields blocking on desktop + mobile; desktop Brave (`v1.69+`) adds local BYOM, while Inling focuses on mobile extensions/userscripts and local mobile BYOK.
- **Dia:** Desktop-first (macOS/Windows) with Atlassian-routed chat and no public mobile app yet; Inling targets iOS, HarmonyOS, and Android with local BYOK and a global AI shutoff.
- **Arc Search:** Mobile AI, sign-in, and sync ended November 23, 2026, and Android support ended December 22, 2026. ([Full comparisons](./comparison.md))

### 11. What works offline?

Offline, you can browse bookmarks and history stored on-device, plus any webpages cached locally. Opening new URLs, updating Cloud Tabs, or using cloud AI requires an internet connection.

### 12. Where do I report bugs or extension compatibility issues?

- **Extension / Userscript compatibility:** [Open a Compatibility Issue](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml)
- **Installation help or bug reports:** Email `customer-support@inling.net` or join [Discord](https://discord.gg/9d4DHqTQG) with your device model, OS version, beta channel, and exact error—never include passwords, API keys, or your sync PIN.
- **Website FAQ:** [https://inling.app/faq/](https://inling.app/faq/)
