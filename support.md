---
layout: page
title: Famulus Support
---


For bugs, suggestions, or privacy questions, email: **www.sheng.xing@gmail.com**

---

## Common questions

### AI chat does not respond

Famulus does not bundle model credits. Configure your own compatible AI provider and API key under Settings ▸ Models / API Keys.
Common causes are exhausted quota, a revoked key, provider downtime, or a network-unreachable endpoint.

**Never email your API key.** Troubleshooting does not require the complete secret.

### Dictation is unavailable

The current chat-dictation path uses the on-device Speech capabilities introduced in iOS 26, so it requires iOS 26 or later plus
microphone permission. Older systems report the feature as unavailable rather than silently switching to a background recording path.

### Where are my notes?

Notes are Markdown content kept in a local app workspace or a location you explicitly choose through the system file interface. The
current App Store release does not require a proprietary Famulus cloud-storage format.

### How do I delete my data?

Delete conversations/local content in the app, clear provider keys, or delete the app. Content you explicitly placed in an external
file location must be removed from that location separately. For content already sent to an AI provider, use that provider's data
management/deletion mechanisms.

### Why can't I find read-aloud, ledger, remote execution, or automation?

Those capabilities are not part of Famulus 1.0's public App Store feature surface. The first release focuses on AI chat, a local
Markdown workspace, a knowledge base, and built-in help/privacy documentation. Screen recording, background audio, downloaders,
Computer Use, remote shell/MCP, and user-defined HTTP tools are also excluded from the public build.

## Requirements

- iOS 16 or later
- Current chat dictation requires iOS 26 or later
- AI chat requires your own compatible provider API key

## When reporting a bug, include

- iOS version and device model
- Famulus version and build (Settings ▸ About)
- Steps that triggered the issue, what happened, and what you expected
- For provider issues: provider name only — **never send the complete API key**
