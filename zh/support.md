---
layout: page
title: Famulus 支持
---


遇到问题、想提建议，或者对隐私有疑问，都可以直接发邮件：**www.sheng.xing@gmail.com**

---

## 常见问题

### AI 对话没有回复

Famulus 不自带模型额度，需要你配置自己的兼容 AI Provider 与 API Key。请打开「设置 ▸ 模型 / API Keys」确认
Provider、endpoint 和 Key 有效。常见失败原因包括额度不足、Key 失效、Provider 服务不可用或网络无法访问 endpoint。

**不要通过支持邮件发送 API Key。** 排查问题不需要完整密钥。

### 语音输入不可用

当前聊天语音输入使用 iOS 26 的端上 Speech 能力，因此需要 iOS 26 或更高版本，并需要麦克风权限。
旧系统会明确显示不可用，不会在后台改走隐藏录音方案。

### 笔记存在哪里？

笔记是 Markdown 内容，保存在 App 本地工作区或你通过系统文件界面明确选择的位置。当前 App Store 首版没有
“必须使用 Famulus 云端”的专有存储要求。

### 如何删除数据？

你可以在 App 内删除会话和本地内容、清除 Provider Key，或删除 App。你明确放到外部文件位置的内容，需要在
对应位置自行删除。已经发送给 AI Provider 的内容，请使用该 Provider 提供的数据管理/删除机制。

### 为什么找不到朗读、账本、远程执行或自动化？

这些能力不属于 Famulus 1.0 的公开 App Store 功能面。当前首版只聚焦 AI 对话、Markdown 本地工作区、知识库和
内置帮助/隐私文档；录屏、后台音频、下载器、Computer Use、远程 shell/MCP 和用户自定义 HTTP 工具也没有打进公开包。

## 系统要求

- iOS 16 或更高版本
- 当前聊天语音输入需要 iOS 26 或更高版本
- AI 对话需要你自备兼容 Provider 的 API Key

## 报问题时建议附上

- iOS 版本与设备型号
- Famulus 版本和 Build（「设置 ▸ 关于」）
- 触发问题的步骤、实际结果和期望结果
- 如果是 Provider 问题：Provider 名称即可，**不要发送完整 API Key**
