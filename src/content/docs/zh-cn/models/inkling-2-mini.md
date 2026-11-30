---
title: Inkling-2-Mini
description: Thinking Machines 的 Inkling-2-Mini，运行在 AMD Radeon GPU 上：小型 MoE 模型，支持文本和图片输入，默认开启思考。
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
它是 MoE 模型，接受文本和图片输入；除非关闭思考，它会先思考再回答。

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
| 最大输出 | 32,768 token |
| 输入模态 | 文本 + **图片** |
| 流式输出 | ✅ |
| 工具调用 | ✅ |
| JSON 输出 | 未核实 |
| 思考 | ✅ ——**默认开启**；`none` 可关闭 |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

只有同一对话的后续请求会命中缓存。在不同对话之间共用的 system 提示不会被缓存，按完整输入价格计费。

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)，包括**每个 API Key 最多 8 个并发请求**。本模型对长提示另有一条规则：

- **每个 API Key 同一时间最多运行一个 64K（65,536）token 及以上提示的请求**。只统计文本 token，图片不会触发这条规则。
  第一个还在运行时再发第二个，会返回 `429` 和 `Retry-After`。较短的请求不受影响。

:::note[首次读取长提示较慢]
约 4.1 万 token 的新提示首个 token 约需 28 秒，约 12.5 万 token 时约需 2 分钟；同一对话的后续轮次会复用缓存，约 0.5 秒开始返回。长提示建议使用流式输出（stream），客户端超时设为 600 秒以上；非流式请求整体上限约 10 分钟。
:::

### 思考

**不传思考参数并不会关闭思考。** 思考和回答共用同一个 `max_tokens` 预算；如果 `content` 为空，请调高 `max_tokens`。

`reasoning_effort` 接受 `none` `minimal` `low` `medium` `high` `xhigh` `max`，其他取值返回 `400`。要跳过思考，请发 `none`。

思考 token 数所在的字段尚未在本模型上核实。

### `messages`

`system` 消息的位置规则和 `developer` 角色尚未在本模型上核实。所有模型都接受的写法是：在开头放一条 `system` 消息，角色名写 `system`。

### 图片输入

支持：在 `content` 数组里放一个 `image_url` 内容块。

图片须以 base64 data URL 放在 `image_url.url` 中，例如 `data:image/png;base64,…`。不支持 http(s) 图片链接、文件路径，以及音频或文件类内容块，会返回 `400`。

| | |
|---|---|
| 格式 | JPEG、PNG、GIF、BMP、WebP、TIFF、AVIF |
| 单张图片 | 最大 20 MiB |
| 单个请求 | 最多 8 张图片，图片合计最大 40 MiB |

- 图片会缩放到最多 0.8 百万像素，每张约计 230–250 个输入 token，按输入单价计费。
- 图片计入 131,072 token 的上下文。
- 图片不会被缓存：后续请求重复发送同一张图片会再次全额计费。

图片用量在 `usage` 中所在的字段尚未在本模型上核实。
