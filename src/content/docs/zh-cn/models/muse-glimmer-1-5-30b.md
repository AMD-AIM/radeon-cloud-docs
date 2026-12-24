---
title: Muse-Glimmer-1.5-30B
description: Meta 的 30B 视觉语言模型：100 万上下文、始终开启的四档思考、图片输入与工具调用。
sidebar:
  order: 8.6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Muse-Glimmer-1.5-30B</code></span>
</div>

## 规格

本服务使用的权重为 **[meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)**，
是 Meta 于 2026 年 12 月发布的 30B 模型，主要面向编程和智能体任务。

| | |
|---|---|
| 架构 | `MuseGlimmerForConditionalGeneration`，`model_type = muse_glimmer` |
| 层数 | 52——每 3 层滑动窗口注意力接 1 层全注意力，循环 |
| 隐藏维度 | 6,656；前馈维度 19,968 |
| 注意力 | 32 个 Q 头、2 个 KV 头（GQA），头维度 128 |
| 滑动窗口 | 2,048 token |
| 词表 | 202,048 |
| 视觉编码器 | 50 层，宽度 1,536，16 头，patch 14，空间合并 2 |
| 许可证 | Apache 2.0 |

## 概览

| | |
|---|---|
| 上下文长度 | 1,048,576 token |
| 输入模态 | 文本 + 图片 |
| 流式 | ✅ |
| 工具调用 | ✅——`tool_choice` 不能强制调用，见[工具](#工具) |
| JSON 输出 | ✅ `json_object` 和 `json_schema` |
| 思考 | ✅——始终开启 |
| 推理引擎 | SGLang |
| 稳定性 | `experimental` |

## 思考模式

模型每次都会先思考再回答，`reasoning_effort` 只决定思考多少，共四档。不传时用最长的 `xhigh`：

| 取值 | 实际档位 |
|---|---|
| 不传、`xhigh`、`max` | `xhigh`，最长的一档 |
| `high` | `high` |
| `medium` | `medium` |
| `low`、`minimal`、`none` | `low`，最短的一档 |

其他取值返回 400。

:::tip[简单问题建议传 `low`]
默认档位下，打个招呼也可能先思考几百个 token；传 `low` 只要几十个。
:::

:::caution[`none` 关不掉思考]
`none` 和 `chat_template_kwargs: {"enable_thinking": false}` 都能传，但模型仍会按 `low` 档思考，
也照样返回 `reasoning`。这时非流式响应里的 `reasoning_tokens` 是 `0`，而思考 token 其实已计入
`completion_tokens`。想看到准确的思考 token 数，请直接传 `low`。
:::

思考文本在 `choices[0].message.reasoning`，流式时在 `choices[0].delta.reasoning`。思考 token 数在
`usage.completion_tokens_details.reasoning_tokens`，并已计入 `usage.completion_tokens`。

思考和正文共用同一份 `max_tokens` 预算。`content` 为空且 `finish_reason` 为 `"length"` 时，调大
`max_tokens`，或传 `reasoning_effort: "low"`。

## `messages`

`system` 消息可以不给，也可以有多条，排在 `user` 之后也接受。`developer` 按 `system` 处理。
不认识的角色名返回 400。

## 图片输入

用 `image_url` 内容块传图片，`data:` URL 和 `https://` URL 都可以，一条消息可以放多张。`https://`
图片由服务端下载，下载失败时请求返回 400。

```json
{
  "model": "Muse-Glimmer-1.5-30B",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,iVBORw0KGgo..." } },
      { "type": "text", "text": "图里写了什么？" }
    ]
  }]
}
```

图片 token 数在 `usage.prompt_tokens_details.image_tokens`。一张 1024×1024 的图计 1,369 个；更大的图会先缩小，
单张最多计 4,096 个。

这个接口不支持视频输入。

## 工具

`tools` 在默认的 `tool_choice: "auto"` 下正常工作，一次回复可以包含多个调用。

:::caution[`tool_choice` 不能强制调用]
`tool_choice: "required"` 和指定函数都能传，但不会强制生效：问题用不到工具时，模型会直接用文字回答，
没有 `tool_calls`。使用前请先检查有没有 `tool_calls`。
:::

## 限制

| | |
|---|---|
| 上下文窗口 | 1,048,576 token，提示加输出 |
| 输入 | 文本和图片 |
| JSON 输出 | `response_format: {"type": "json_object"}` 或 `{"type": "json_schema", ...}` |
| 思考档位 | `low`、`medium`、`high`、`xhigh`，不能关闭 |
| 工具调用 | `tool_choice: "auto"`；`required` 和指定函数不会强制生效 |

提示加 `max_tokens` 超出窗口时，`max_tokens` 会自动降到放得下；提示或 `max_tokens` 单独就超出窗口时返回 400。

:::caution[提示越长，等第一个 token 越久]
整个窗口都能用，但模型要先读完提示才开始输出。服务空闲时，第一个 token 大约要等：128K 提示 20 秒，
256K 1 分钟，512K 3 分钟，接近 1M 时 11 分钟；忙时更久。请用流式（`stream: true`），并调大客户端超时。

开头相同的后续请求通常会用上缓存，几秒内就开始输出。
:::

## 示例

```bash
curl https://developer.amd.com.cn/radeon/api/v1/chat/completions \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Muse-Glimmer-1.5-30B",
    "reasoning_effort": "low",
    "max_tokens": 1024,
    "messages": [
      { "role": "system", "content": "用一句话回答。" },
      { "role": "user", "content": "天空为什么是蓝色的？" }
    ]
  }'
```
