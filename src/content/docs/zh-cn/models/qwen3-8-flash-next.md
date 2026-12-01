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
| 输入模态 | 仅文本 |
| 流式输出 | ✅ |
| 工具调用 | ✅ |
| JSON 输出 | ✅ `json_object`（不能与 `tools` 同时使用） |
| 思考 | ✅ ——**默认开启**；`none` 可关闭 |
| 上线日期 | 2026-11-29 |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| 0.03666 | 0.00073 | 0.07333 |

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)，包括**每个 API Key 最多 8 个并发请求**。
本模型对长提示另有一条规则：

- **每个 API Key、每个账户同一时间最多运行一个 128K（约 131,072）token 及以上（按输入估算）的请求。**
  第一个还在运行时再发第二个，会返回 `429`、`Retry-After: 30`，错误码为
  `large_prompt_concurrency_rate_limit_exceeded`。较短的请求不受影响。

另外两点：

- **输出长度：** 不设置 `max_tokens` 时，输出默认最多 32,768 token（`finish_reason` 为 `length`）。需要更长输出时请显式设置 `max_tokens`，不超过模型的最大输出。
- **结构化输出与工具调用：** `response_format`（结构化输出）不能与 `tools` 同时使用，会返回 `400`（`structured response_format with tools/MCP is not supported`）；如需工具调用，请去掉 `response_format`，或在提示词中说明 JSON 格式。

### 思考

**不传思考参数并不会关闭思考。** 普通请求就会返回内容不为空的 `reasoning`，而且思考和回答共用同一个
`max_tokens` 预算。如果 `content` 为空，请调高 `max_tokens`，或要求少思考一些。

流式输出时只读 `content` 的客户端，在思考结束前看不到任何内容；想显示进度，请同时读取 `reasoning`。

`reasoning_effort` 接受 `none` `minimal` `low` `medium` `high` `xhigh` `max`。

要跳过思考，请发 `reasoning_effort: "none"`：回复中没有 `reasoning`，思考 token 为 `0`。`minimal` 同样不返回思考内容。

思考 token 数在 `usage.completion_tokens_details.reasoning_tokens`，没有顶层的
`usage.reasoning_tokens`。思考 token 计入 `completion_tokens`，并照常计费。

### `messages`

`system` 消息位置任意，可以有多条。`developer` 作为 `system` 的别名也接受。

### 图片输入

不支持。带 `image_url` 的请求会返回 `400`：

```
Model Qwen3.8-Flash-Next does not support image input. Remove the image content or use a vision-capable model.
```

需要图片输入，请用[图片输入](/radeon-cloud-docs/zh-cn/models/overview/#图片输入)一节列出的模型。
