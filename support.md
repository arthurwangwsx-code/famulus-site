---
layout: page
title: Famulus Support
---


Bug, suggestion, or a privacy question — email me directly: **www.sheng.xing@gmail.com**

I'm an independent developer; expect a reply within a few working days.

---

## Try these first

### Chat does nothing / spins forever

Famulus **ships no AI model of its own**. You need to supply your own provider API key.

Open Settings ▸ Models and confirm a valid key is there. If one is and it still fails, the usual causes are: the key is out of quota, the provider revoked it, or the custom endpoint you entered is unreachable.

### The dictation button does nothing

It needs iOS 26 or later — dictation uses the system's on-device transcription, which older versions don't have.

Also check that Famulus has microphone access under Settings ▸ Privacy & Security ▸ Microphone. Transcription runs entirely on your device; no audio is uploaded.

### Read-aloud stops when I lock the screen

It shouldn't. If it does, check that Famulus isn't restricted under Settings ▸ Privacy & Security, and that Low Power Mode is off — Low Power Mode throttles background audio.

### Where are my notes? Can I take them with me?

Yes. Notes are ordinary Markdown files. If you enabled iCloud they're in your own iCloud Drive — open them in Finder on a Mac, or any Markdown editor you like. **There is no export step, because they were never locked into a proprietary format.**

### How do I delete everything?

Deleting the app deletes all of its sandbox data — chat history, ledger, books, keys.

If you enabled iCloud sync, your notes remain in your own iCloud account; manage them under Settings ▸ Apple Account ▸ iCloud.

Conversation content that already reached an AI provider must be deleted through that provider. We hold no copy and cannot act on your behalf. See the [privacy policy](privacy-policy.md).

---

## Requirements

- iOS 17 or later
- Dictation requires iOS 26
- The AI chat features require your own model provider API key

## Reporting a bug — include these and it goes much faster

- iOS version and device model
- Famulus version (Settings ▸ About)
- What you did, and what you expected instead
- For chat issues: which provider (**never send me your key**)

> ⚠️ **Never include your API key in an email.** Nothing about troubleshooting requires it.
