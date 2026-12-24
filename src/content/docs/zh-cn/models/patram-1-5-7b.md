---
title: Patram1.5-7B
description: "BharatGen 的 7B 文档理解视觉语言模型：32,768 token 上下文，每次请求最多 5 张图片，不支持工具调用。"
sidebar:
  order: 18
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Patram1.5-7B</code></span>
</div>

## 关于模型

本服务使用的权重为 **[bharatgenai/Patram1.5-7B](https://huggingface.co/bharatgenai/Patram1.5-7B)**，
这是 BharatGen 面向文档理解的 7B 视觉语言模型，适合识别表单、发票、扫描页和表格，并把页面转成结构化文本或 Markdown。

调用时把 `model` 设为 `Patram1.5-7B`。

## 在 Radeon Cloud 上

:::note[Token Factory，Global 站，2026-12-21 验证]
以下行为于 2026-12-21 在 Global 站 Token Factory 上验证。模型是否可用以
[`GET /v1/models`](/radeon-cloud-docs/zh-cn/api/models/) 为准，当前费率见控制台中该模型的卡片。
:::

### 概览

| | |
|---|---|
| 上下文长度 | 32,768 token（输入与输出合计） |
| 最大输出 | 8,192 token |
| 输入模态 | 文本、图片（每次请求最多 5 张） |
| 流式输出 | ✅ |
| 工具调用 | ❌ 不支持 |
| 思考模式 | ❌ 无 |
| 推理引擎 | vLLM |

### `messages`

使用普通的 `user` / `assistant` 轮次，并保持交替。可以在开头放一条 `system` 消息。图片放在 user 消息的 `content` 数组里，与文本部分并列。

### 图片输入

请用 base64 `data:` URL 发送图片，不支持 `http(s)` 图片链接。一页 A4 约占 2,800 个输入 token，单张图片最多约 3,700 个，请据此规划 32,768 token 的上下文。单次请求体请控制在 5 MiB 以内。

```bash
curl https://<base-url>/v1/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Patram1.5-7B",
    "messages": [
      {"role": "system", "content": "You extract fields from documents and answer in JSON."},
      {"role": "user", "content": [
        {"type": "text", "text": "提取发票号码、日期和总金额。"},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,<BASE64_IMAGE>"}}
      ]}
    ],
    "max_tokens": 1024
  }'
```

把一页转成 Markdown 通常需要 800–2,000 个输出 token。单个请求的生成速度约为每秒 47 个 token，一页的首个 token 约在 1.2 秒后返回。
