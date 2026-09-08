---
layout: page
title: Famulus Privacy Policy
---


**Version:** 1.0

**Effective date:** 2026-09-08

**Developer:** Arthur Wang

**Contact:** www.sheng.xing@gmail.com

---

## 1. Summary

Famulus is a local-first personal AI workspace. We do not operate a Famulus account system, advertising network, analytics service,
or developer AI relay. Local chats, Markdown workspaces, and knowledge-base data are kept by the app or in a file location you
explicitly choose. Content is sent to your configured AI provider only when you initiate an AI operation that requires it.

## 2. What we do not operate

Famulus contains no developer-operated account/login service, advertising SDK, cross-app tracking, behavioral analytics SDK, or AI
request proxy. This does not mean third-party AI providers process no data: when you intentionally use AI, the selected provider
handles the request under its own terms and privacy policy.

## 3. Local data

| Data | Where it is kept | How to delete it |
|---|---|---|
| Chat history | Local app storage | Delete the conversation in the app, or delete the app |
| Markdown notes/workspaces | App storage or a location you explicitly choose through the system file interface | Delete the file/workspace |
| Knowledge-base indexes and local metadata | Local app storage | Delete the corresponding content, or delete the app |
| AI provider keys | iOS Keychain | Clear the provider configuration in the app |

Famulus does not automatically upload an entire Vault or Wiki simply because content exists there.

## 4. Data sent to the AI provider you choose

Famulus does not sell or bundle AI model credits. AI chat requires a compatible provider and your own API key.

- **What is sent:** conversation text you submit, attachments you choose, and note/knowledge content plus context you explicitly ask AI to process.
- **When:** only when you initiate an AI operation that requires a provider.
- **To whom:** the provider or compatible endpoint you configured in Famulus, directly from your device and not through a developer server.
- **How the provider processes it:** governed by that provider's terms and privacy policy, including account association, retention, and training policies.

The current built-in provider choices include **DeepSeek** and **Anthropic**. You can also configure a compatible endpoint. Review the
policy for the provider you select before sending personal or confidential information:

- DeepSeek: [Privacy Policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) and
  [Open Platform Terms](https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html).
  DeepSeek's current policy says inputs can include text, files, and photos, may be used to provide and improve the service and train
  its technology, and may be processed and stored in the People's Republic of China.
- Anthropic: [Privacy Policy](https://www.anthropic.com/legal/privacy).

If you configure a self-hosted or third-party compatible endpoint, its operator may see request content. Use only endpoints you trust.

## 5. System permissions

The current App Store build may request these permissions only when you initiate the corresponding feature:

| Permission | Purpose |
|---|---|
| **Camera** | Capture or scan an image/document you choose to attach to a conversation or local workspace |
| **Microphone** | Capture speech while you actively use chat dictation; capture stops when dictation stops |
| **Speech recognition** | Support system speech-to-text capabilities; availability depends on the iOS version and system support |

The current public build has no ReplayKit screen recording, background recording, or background-audio mode. It also excludes the
location, contacts, health, calendar, and mail feature modules.

## 6. System photo/file pickers

When you use an iOS system picker, Famulus receives only the items you explicitly select. It does not need to silently enumerate
unapproved file providers or your entire photo library for that operation.

## 7. Retention and deletion

There is no Famulus cloud account database operated by the developer. You can delete conversations/local content in the app, clear
provider keys, or delete the app. Content stored in an external location you chose must be deleted from that location separately.

Content already sent to a third-party AI provider must be managed through that provider's mechanisms. We have no copy or account
authority that would let us delete it on the provider's behalf.

## 8. International processing

Famulus does not relay AI requests through developer servers. Processing locations between you and an AI provider depend on the
provider's infrastructure, your account, and regional policies. For DeepSeek, the current provider policy states that personal data
may be processed and stored in the People's Republic of China. Review the selected provider's current terms before use.

## 9. Security

- Provider keys are stored in the iOS Keychain.
- Network provider requests use the provider's HTTPS/TLS endpoint.
- Local data is protected by the iOS sandbox and device security.
- The current public build excludes remote shell/SSH, MCP, Computer Use, user-defined HTTP/URL tools, applet runtimes, and downloaders.

## 10. Children

Famulus is not directed at children under 13. Third-party AI models can produce unpredictable content, so guardians should also
consider the terms and suitability of the AI provider they choose.

## 11. Changes

Material changes to data categories, purposes, or recipients will update this policy's version/effective date and the relevant
in-app disclosure.

## 12. Contact

Privacy questions: **www.sheng.xing@gmail.com**

Famulus also provides help and privacy information inside the app.
