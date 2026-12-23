**English** | [简体中文](../zh/extensions-compatibility.md) · [Back to README](../../README.md)

# Mobile Extensions & Userscripts Compatibility

> Updated **2026-12-22** · Applies to **Inling Browser Free Beta**

Desktop browser extensions don't behave uniformly across mobile devices. Different engines and OS sandboxes impose hard constraints—from HarmonyOS `.crx` signing checks to iOS `18.4+` runtime requirements and aggressive mobile background memory killing. Below are the exact boundaries for Inling Browser's four mobile runtimes.

## The Four Mobile Runtimes

| Platform & Engine | Extension Source | OS & Signing Constraints | Built-In Userscripts |
| --- | --- | --- | --- |
| **Android · Chromium build** | Chrome Web Store, Microsoft Edge Add-ons (`.crx`) | Closest to desktop Chrome. Chrome Web Store reachability depends on your network; Edge Add-ons is often easier to reach directly. | Yes (URL or local `.user.js` file) |
| **Android · GeckoView build** | Firefox Add-ons (`.xpi`) | Runs the Firefox add-on ecosystem; select the Firefox version of the extension. | Yes (URL or local `.user.js` file) |
| **HarmonyOS · ArkWeb** | Local `.crx` package | **ArkWeb requires `.crx` packages to carry a Chrome Web Store publisher signature.** Inling omits Edge Add-ons on HarmonyOS for this reason. | Yes (URL or local `.user.js` file) |
| **iOS / iPadOS · WebKit** | In-app store or compatible local package | **Requires iOS or iPadOS 18.4 or later.** WebKit restricts background persistence and some advanced header/redirect network rules. | Yes (URL or local `.user.js` file) |

## Tested Extension Categories

Before cross-platform releases, we test representative extensions across core WebExtension capabilities (content script injection, CSS/DOM overrides, popups, Declarative Net Request, and script management). Because extension authors regularly change manifests and permissions, treat these notes as practical test observations rather than permanent guarantees across every update.

| Category | Example Tested | Focus | Mobile Notes & Caveats |
| --- | --- | --- | --- |
| **Formatting utilities** | JSON Formatter | Basic content script injection & rendering | Generally works immediately after install; open a raw JSON endpoint to verify. |
| **Appearance & styling** | Dark Reader | Broad CSS/DOM rewriting on dynamic pages | Complex pages can drop frames slightly; refresh after unfolding/folding a foldable if layout shifts. |
| **Single-page apps (SPAs)** | SponsorBlock | SPA route listeners & page-control injection | Mobile sites (`m.*`) use different DOM hooks than desktop; switch to Desktop Site mode if controls don't appear. |
| **Password managers** | Bitwarden | Extension popup UI, storage & form autofill | Popups depend on screen width; landscape mode, tablets, and iPads are far easier to navigate than narrow portrait phones. |
| **Declarative network rules** | AdGuard | Declarative Net Request (DNR) rule compilation | Standard filtering holds up well, while header modifications and complex redirects vary by runtime; test the specific rule set you rely on. |
| **Script managers** | Tampermonkey | Multi-script orchestration & cross-origin requests | Use Inling's **built-in userscript runtime** for lightweight reading scripts to save RAM; install full Tampermonkey only when a script requires manager-specific private APIs. |

<img src="../../assets/en/extensions-tabs.webp" width="260" alt="Inling Browser mobile extensions manager" />

> **Testing tip:** Install one extension at a time, test it on two sites you actually use, **switch to another app for one minute, and switch back** to confirm the popup and scripts survive mobile background memory cleanup.

## When You Don't Need a Full Extension

1. **Running a few Greasy Fork reading scripts:** Go to **Extensions & Scripts → Userscripts**, paste a `.user.js` link, or import a local file. If one script fails, the manager reports the exact line without slowing startup or breaking other scripts. *(Scripts requiring Tampermonkey/Violentmonkey private APIs still need a full script manager.)*
2. **Adjusting font sizes, margins, or layout clutter:** Open the page menu, describe the change in plain English, preview it live, and save or undo it per site without searching for scripts. ([Guide: Webpage Reshaping](https://inling.app/blog/ai-webpage-reshaping-guide/))
3. **Moving to a second device:** Enable **Extensions & Userscripts** in 7-group encrypted sync, unlock on the new device with your 6-digit PIN, and open the **Cloud Extension Library** to reinstall the matching package for that OS engine. ([Sync scope](https://inling.app/faq/#sync-scope) · [Cross-platform sync guide](https://inling.app/blog/cross-platform-browser-sync-ios-harmonyos-android/))

## Report a Compatibility Issue

If an extension or `.user.js` script fails on your device, send us the extension name, device model, OS version, and reproduction steps:

- [Open an Extension Compatibility Issue](https://github.com/Inling-AI/inling-browser-docs/issues/new?template=extension-compat.yml)
- Email: `customer-support@inling.net`
- Setup pages: [All Downloads](https://inling.app/download/) · [Android](https://inling.app/download/android/) · [HarmonyOS](https://inling.app/download/harmonyos/) · [iOS & iPadOS](https://inling.app/download/ios/) · [Changelog](https://inling.app/changelog/)
