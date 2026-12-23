**English** | [简体中文](../zh/privacy-byok-sync.md) · [Back to README](../../README.md)

# Privacy, BYOK & 7-Group Encrypted Sync

> Updated **2026-12-22** · Applies to **Inling Browser Free Beta**

This document outlines how Inling Browser handles guest access without an account, local Bring Your Own Key (BYOK) routing, the one-switch AI shutoff, and 7-group end-to-end encrypted sync with a 6-digit PIN.

## Five Privacy & Control Checks

| Check | Portal Browsers | Minimal Browsers (Via / Safari) | Inling Browser |
| --- | --- | --- | --- |
| **Launch & New Tab** | Often include feeds, trending cards, or promotions | Minimal or customizable start pages | Zero browser ads, launch pop-ups, or feeds *(third-party websites still serve their own ads)* |
| **Guest Access** | Some features require signing in | Browse without an account | Guest mode works without signing in for browsing, Reader Mode, full screen, built-in PDFs, and userscripts |
| **AI Off-Switch** | Hiding an icon may leave other AI features active | None built in, or governed by OS settings | One switch in `Settings → AI & Scripts` hides AI controls, ends active chats, and stops AI requests |
| **Bring Your Own Key (BYOK)** | Usually locked to the vendor's hosted plan | Not built in | Enter protocol, endpoint, API key, and model name locally |
| **Sync Encryption** | Standard account cloud sync | iCloud (Safari) or backup/sync options (Via) | 7 independent groups encrypted locally before upload, unlocked via a 6-digit PIN |

## How Bring Your Own Key (BYOK) Works

Under **Settings → AI & Scripts**, enter the **protocol, endpoint URL, API key, and model name** from your chosen provider:

- **Local key, direct authentication:** Your API key is stored locally on your device. When you send a prompt, your device authenticates directly with your chosen provider **without routing the key through Inling's servers**.
- **Billing and data policy:** Your chosen provider receives the prompt and the page context needed to answer it. Usage charges, rate limits, and data handling terms are governed strictly by that provider—review their policy before sharing sensitive documents.
- **Reference:** [Using your own model (FAQ)](https://inling.app/faq/#own-model)

## What the One-Switch AI Shutoff Does

Turning off all AI features in **Settings → AI & Scripts**:

- Hides AI entry points, ends active conversations, and **stops further AI requests**.
- Keeps normal browsing, Reader Mode (four paper tones), immersive full screen, the built-in PDF viewer, extensions, and userscripts working normally.
- Preserves your existing chats and BYOK configuration on-device if you turn AI back on later.
- **Reference:** [Turning off AI (FAQ)](https://inling.app/faq/#disable-ai)

## 7-Group End-to-End Encrypted Sync & the 6-Digit PIN

Cross-device sync across **iOS, HarmonyOS, and Android** is split into **7 independent groups**, each with its own sync toggle and cloud deletion control:

1. **Bookmarks**
2. **Tabs** (includes **Cloud Tabs** on the start page to reopen pages from other devices)
3. **Browsing History**
4. **Passwords**
5. **Browser Settings**
6. **Extensions & Userscripts** (includes the Cloud Extension Library for cross-device reinstall)
7. **AI Chats** (conversations and chat images share this single toggle)

<img src="../../assets/en/encrypted-sync.webp" width="260" alt="Inling Browser 7-group encrypted sync settings" />

### Important Sync Notes

- **Save your 6-digit PIN — it cannot be recovered or reset:** Your device encrypts sync data locally before uploading ciphertext, and your **6-digit PIN** unlocks the key on another device. **Inling cannot read your synced data or reset a forgotten PIN.** Store it in a password manager as soon as you set it up.
- **Website login cookies do not sync:** Cloud Tabs reopen URLs across devices, while site login sessions remain local to each device.
- **Related docs:** [Sync Scope](https://inling.app/faq/#sync-scope) · [Sync Privacy](https://inling.app/faq/#privacy) · [Privacy Policy](https://inling.app/legal/privacy-policy/)
