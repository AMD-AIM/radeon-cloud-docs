---
title: Inkling-2-Mini
description: Thinking Machines 的 Inkling-2-Mini，运行在 AMD Radeon GPU 上：小型 MoE 文本模型，默认开启思考。
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Inkling-2-Mini</code></span>
</div>

## 模型简介

Inkling-2-Mini 是 Thinking Machines 发布的开放权重模型，这里运行在 AMD Radeon GPU 上。
它是 MoE 模型，除非关闭思考，它会先思考再回答。

| | |
|---|---|
| 参数量 | 总计 26.4B，每 token **激活 3.4B** |

:::note[仅在中国站提供]
本模型的端点是 `https://developer.amd.com.cn/radeon/api/v1`，Radeon Cloud Global 不提供。
:::

## 在 Radeon Cloud 上

### 概览

| | |
|---|---|
| 上下文长度 | 131,072 token |
| 最大输出 | TBD token |
| 输入模态 | 仅文本 |
| 流式输出 | TBD |
| 工具调用 | ✅ |
| JSON 输出 | TBD `json_object` |
| 思考 | ✅ ——**默认开启**；`none` 可关闭 |
| 上线日期 | TBD |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

只有同一对话的后续请求会命中缓存。在不同对话之间共用的 system 提示不会被缓存，按完整输入价格计费。

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)，包括**每个 API Key 最多 8 个并发请求**。本模型对长提示另有一条规则：

- **每个 API Key 同一时间最多运行一个 64K（65,536）token 及以上提示的请求**（TBD：是否也按账户限制）。
  第一个还在运行时再发第二个，会返回 `429` 和 `Retry-After`（TBD：取值和错误码）。较短的请求不受影响。

:::note[首次读取长提示较慢]
约 4 万 token 的新提示首个 token 约需 28 秒，接近 13 万 token 时需数分钟；同一对话的后续轮次会复用缓存，约 0.6 秒开始返回。长提示建议使用流式输出（stream），客户端超时设为 600 秒以上；非流式请求整体上限约 10 分钟。
:::

### 思考

**不传思考参数并不会关闭思考。** 思考和回答共用同一个 `max_tokens` 预算；如果 `content` 为空，请调高 `max_tokens`。

`reasoning_effort` 接受 `none` `minimal` `low` `medium` `high` `xhigh` `max`，其他取值返回 `400`。要跳过思考，请发 `none`。

思考 token 数所在字段：TBD。

### `messages`

TBD（`system` 消息的位置规则，以及是否接受 `developer`）。

### 图片输入

本部署不支持。带 `image_url` 的请求会返回 `400`（具体报错：TBD）。

需要图片输入，请用[图片输入](/radeon-cloud-docs/zh-cn/models/overview/#图片输入)一节列出的模型。
