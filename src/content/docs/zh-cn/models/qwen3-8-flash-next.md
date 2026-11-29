---
title: Qwen3.8-Flash-Next
description: 快：Qwen 开放权重的 Flash 模型，运行在 AMD Radeon GPU 上，上下文 262,144 token，默认开启思考。
sidebar:
  order: 5
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen3.8-Flash-Next</code></span>
</div>

## 模型简介

**快。** Qwen3.8-Flash-Next 是 Qwen 开放权重的 Flash 模型，这里运行在 AMD Radeon GPU 上，
面向快速、低成本的对话和推理。和 Qwen3.8-27B 一样，除非调低思考，它会先思考再回答。

模型背景见 Qwen 的[博客](https://qwen.ai/blog?id=qwen3.8-flash-next)。

:::note[仅在中国站提供]
本模型的端点是 `https://developer.amd.com.cn/radeon/api/v1`，Radeon Cloud Global 不提供。
:::

## 在 Radeon Cloud 上

### 概览

| | |
|---|---|
| 上下文长度 | 262,144 token |
| 输入模态 | TBD（待核对：仅文本，或文本 + 图片） |
| 流式输出 | ✅ |
| 工具调用 | TBD（待核对） |
| JSON 输出 | TBD（待核对）`json_object` |
| 思考 | ✅ ——**默认开启** |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| 0.11 | 0.0022 | 0.22 |

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)，包括**每个 API Key 最多 8 个并发请求**。
本模型对长提示另有一条规则：

- **每个 API Key、每个账户同一时间最多运行一个 128K token 及以上（按输入估算）的请求。**
  第一个还在运行时再发第二个，会返回 `429` 和 `Retry-After`。较短的请求不受影响。

### 思考

**不传思考参数并不会关闭思考。** 普通请求就会返回内容不为空的 `reasoning`，而且思考和回答共用同一个
`max_tokens` 预算。如果 `content` 为空，请调高 `max_tokens`，或要求少思考一些。

流式输出时只读 `content` 的客户端，在思考结束前看不到任何内容；想显示进度，请同时读取 `reasoning`。

可用的 `reasoning_effort` 取值：TBD（以线上模型核对）。

### `messages`

TBD（待核对：`system` 消息的位置规则，以及是否接受 `developer`）。
