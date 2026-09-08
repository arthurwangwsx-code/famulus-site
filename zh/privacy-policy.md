---
layout: page
title: Famulus 隐私政策
---


**版本：** 1.0

**生效日期：** 2026-09-08

**开发者：** Arthur Wang

**联系邮箱：** www.sheng.xing@gmail.com

---

## 1. 概要

Famulus 是本地优先的个人 AI 工作台。我们不运营 Famulus 账号系统、广告网络、分析服务或 AI 请求中转服务器。
你的本地聊天、Markdown 工作区和知识库由 App 或你明确选择的文件位置保存。只有当你主动调用 AI 功能时，
完成该请求所需的内容才会直接发送给你配置的 AI Provider。

## 2. 我们不运营的数据收集系统

Famulus 不包含由开发者运营的账号/登录服务、广告 SDK、跨 App 跟踪、行为分析 SDK 或开发者 AI relay。
这不代表第三方 AI Provider “不会处理数据”：当你主动使用 AI 时，对应 Provider 会按自己的条款处理请求内容。

## 3. 本地数据

| 数据 | 存储位置 | 删除方式 |
|---|---|---|
| 聊天记录 | App 本地存储 | App 内删除会话，或删除 App |
| Markdown 笔记/工作区 | App 存储或你通过系统文件界面明确选择的位置 | 删除对应文件/工作区 |
| 知识库索引与本地元数据 | App 本地存储 | 删除对应内容，或删除 App |
| AI Provider 密钥 | iOS Keychain | 在 App 中清除对应配置 |

Famulus 不会因为某个文件已经存在于 Vault/Wiki 就自动把整个资料库上传给模型。

## 4. 发送给你选择的 AI Provider 的数据

Famulus 自己不提供模型额度。使用 AI 对话需要配置兼容 Provider 和 API Key。

- **发送什么：**你主动提交的对话文字、附件，以及你明确要求 AI 处理的笔记/知识内容和必要上下文。
- **什么时候发送：**只有你主动触发需要 Provider 的 AI 操作时。
- **发送给谁：**你在 Famulus 中配置的 Provider 或自定义兼容 endpoint，设备直接连接，不经过开发者服务器。
- **Provider 如何处理：**由你选择的 Provider 条款和隐私政策决定，包括账号关联、保留期限和训练政策。

当前内置的 Provider 选项包括 **DeepSeek** 和 **Anthropic**，你也可以配置兼容 endpoint。发送个人或机密信息前，
请先阅读所选 Provider 的政策：

- DeepSeek：[隐私政策](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html)和
  [开放平台服务条款](https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html)。
  DeepSeek 当前政策说明，输入可能包括文字、文件和照片，并可能用于提供/改进服务和训练其技术；相关个人数据
  可能在中华人民共和国境内处理和存储。
- Anthropic：[隐私政策](https://www.anthropic.com/legal/privacy)。

如果你填写自建或第三方兼容 endpoint，该 endpoint 的运营者可能看到请求内容，请只使用你信任的服务。

## 5. 系统权限

当前 App Store 版本可能请求以下权限，且只在用户主动触发对应功能时使用：

| 权限 | 用途 |
|---|---|
| **相机** | 用户主动拍摄或扫描准备附加到对话/本地工作区的图片或文档 |
| **麦克风** | 用户主动开始聊天语音输入时采集当前语音；停止输入后即停止采集 |
| **语音识别** | 支持系统语音转文字能力；实际可用能力取决于 iOS 版本和系统支持 |

当前公开版本不包含 ReplayKit 屏幕录制、后台录音或后台音频模式，也不包含位置、通讯录、健康、日历、邮件等
个人数据模块。

## 6. 第三方图片/文件选择

当你通过 iOS 系统选择器选择图片或文件时，Famulus 只接收你明确选择的项目。App 不需要为了这一操作静默遍历
你未授权的文件提供商或整个照片库。

## 7. 保留与删除

开发者没有 Famulus 云端账号库可供执行“服务端删除”。你可以在 App 中删除会话/本地内容、清除 Provider Key，
或删除 App。存放在你自行选择的外部文件位置中的内容，需要在该位置自行删除。

已经发送给第三方 AI Provider 的内容应按该 Provider 提供的机制管理或申请删除；开发者没有其副本或账号权限，
无法代替 Provider 完成删除。

## 8. 跨境处理

Famulus 不通过开发者服务器转发 AI 请求。你与所选 Provider 之间的数据处理地点取决于该 Provider 的基础设施、
账户和地区政策。DeepSeek 当前政策说明，相关个人数据可能在中华人民共和国境内处理和存储。使用前请阅读
所选 Provider 的最新条款。

## 9. 安全

- Provider Key 存在 iOS Keychain。
- 与网络 Provider 的请求使用其 HTTPS/TLS endpoint。
- 本地数据受 iOS 沙盒和设备安全机制保护。
- 当前公开版本不包含远程 shell、SSH、MCP、Computer Use、用户自定义 HTTP/URL 工具、Applet runtime 或下载器。

## 10. 儿童

Famulus 不面向 13 岁以下儿童。第三方 AI 模型可能生成不可预测内容，监护人应结合所选 Provider 的服务条款判断
是否适合未成年人使用。

## 11. 政策变更

如果数据类别、用途或接收方发生实质性变化，我们会更新本政策的版本/生效日期，并在适当位置提供更新后的说明。

## 12. 联系我们

隐私相关问题请发送邮件至 **www.sheng.xing@gmail.com**。

Famulus 内也提供帮助与隐私说明，供用户在 App 内查看。
