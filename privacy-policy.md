---
layout: page
title: Famulus Privacy Policy
---


**Version:** 1.0
**Effective date:** 2026-08-06
**Developer:** Arthur Wang
**Contact:** www.sheng.xing@gmail.com

---

## 1. In one sentence

Famulus has no servers, no accounts, and no analytics. Your notes, ledger, books, and reading history live **only on your own device**. The only thing that ever leaves it is conversation content you actively send — and that goes straight to the AI provider **you configured yourself**. We neither proxy it nor keep a copy.

## 2. Scope

This policy explains how Arthur Wang ("we") handles information when you use the Famulus iOS app and this support site.

## 3. What we collect

**We collect nothing.**

Concretely, Famulus contains no account or login system, no analytics SDK, no advertising or advertising identifiers, no crash-reporting service, and no server operated by us. The app makes no network request you didn't ask for.

## 4. Three kinds of data

### 4.1 Data that stays on your device

| Data | Where it lives | Backup | How to delete |
|---|---|---|---|
| Chat history | Database inside the app sandbox | With your iPhone backup | Delete the conversation in-app, or delete the app |
| Notes | Markdown files (optionally in your own iCloud) | With your iCloud account | Delete the files |
| Knowledge base | Index derived from those notes | Same as above | Removed with the notes |
| Ledger entries | Database inside the app sandbox | With your iPhone backup | Delete the entry in-app, or delete the app |
| Books and reading progress | App sandbox | With your iPhone backup | Delete in-app, or delete the app |
| AI provider keys | iOS Keychain | With your encrypted iPhone backup | Clear them in-app, or delete the app |

None of this is ever sent to us — there is nowhere for it to arrive.

### 4.2 Data sent to the AI provider you chose

Famulus ships no AI model of its own. You must supply **your own** API key before the chat features work.

- **What is sent:** the text you send in a conversation, plus any image you attach.
- **When:** only when you tap send. Nothing is sent ahead of time or in the background.
- **To whom:** the provider **you configured in Settings**, directly. Not through us.
- **What they do with it:** governed by your agreement with that provider, **not by this policy**. Whether they retain it, for how long, and whether they train on it — read their privacy policy.
- **What we know:** nothing. We cannot see what you sent, to whom, or how much.

> If you configure a custom endpoint (self-hosted or a third-party relay), whoever operates that endpoint can see your conversation content. Only point it at endpoints you trust.

### 4.3 On-device AI

Where your device supports it, Famulus can use Apple's on-device model capabilities. That path is handled by iOS and governed by Apple's privacy terms.

## 5. System permissions

The public release requests exactly three, and only when you trigger them:

| Permission | When | What for |
|---|---|---|
| **Microphone** | While you hold the dictation button in the chat composer | Turning speech into text. Transcription happens **on your device**; no audio file is written, nothing is uploaded, and it stops the moment you let go. |
| **Speech recognition** | Same as above | Required by iOS to use its on-device transcription. |
| **Camera** | When you tap to take a photo | Capturing a single photo for the assistant to read (a receipt, for example). Never used in the background. |

**We do not request photo library access.** Attaching an image goes through the iOS system picker — the app never sees your library, only the specific images you hand it.

**We do not request** location, contacts, calendar, reminders, health, or motion and fitness. In the public release the code behind those features is not compiled in at all.

## 6. Background audio

Famulus declares the background audio capability for exactly one reason: **read-aloud must keep playing after you lock the screen**, so you can listen the way you'd listen to an audiobook. The app plays or records nothing in the background outside a read-aloud session you started.

## 7. Retention and deletion

We hold none of your data, so there is no "deletion request" to send us.

- **Delete one item:** delete the conversation, note, ledger entry, or book in-app.
- **Delete everything:** deleting the app deletes all of its sandbox data. If you enabled iCloud sync, manage that data under iOS Settings ▸ Apple Account ▸ iCloud.
- **Delete what already reached an AI provider:** request it from that provider. We have no copy and no authority to act on your behalf.

## 8. Your choices

- Revoke microphone, speech recognition, or camera access at any time in iOS Settings. The related feature stops working; the app will not crash or demand a substitute permission.
- Clear your AI provider keys at any time in-app. Chat stops working; your local data is untouched.
- You can use notes, ledger, reading, and read-aloud without configuring any AI provider at all.

## 9. Children

Famulus is not directed at children under 13 and does not knowingly collect information from them. Because AI responses come from third-party models and are inherently unpredictable, parents should decide for themselves whether it is appropriate for a minor.

## 10. International transfers

We transfer nothing, so no cross-border transfer occurs on our side. Where your data goes between you and your AI provider depends on that provider's infrastructure — see their privacy policy.

## 11. Security

- Provider keys are stored in the iOS Keychain, protected by device encryption.
- Communication with AI providers uses HTTPS/TLS.
- Local data is protected by the iOS sandbox and your device passcode or biometrics.
- We keep no server logs, because we run no server.

## 12. Changes

Material changes update the version and effective date at the top of this page. Significant changes to data categories, purposes, or recipients will also be surfaced inside the app.

## 13. Contact

Privacy questions: **www.sheng.xing@gmail.com**

The app also ships an offline copy of this policy under Settings ▸ About ▸ Help & Legal, semantically consistent with this page.
