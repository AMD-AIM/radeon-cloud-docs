---
title: Qwen4-35B-A3B
description: 通义 35B 混合专家视觉语言模型，每 token 约激活 3B：100 万上下文、思考档位、图片输入与消息规则。
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen4-35B-A3B</code></span>
</div>

## 规格

这里跑的权重是 **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)**，通义官方发布的 Qwen4-35B-A3B FP8 量化版。

| | |
|---|---|
| 架构 | `Qwen4MoeForConditionalGeneration`，`model_type = qwen4_moe` |
| 层数 | 40——每 3 层线性注意力接 1 层全注意力，循环 |
| 隐藏维度 | 2,048 |
| 全注意力 | 16 个 Q 头、2 个 KV 头（GQA），头维度 256 |
| 线性注意力 | 16 个 key 头、32 个 value 头，头维度 128 |
| 专家 | 256 个路由专家，每 token 选 8 个，另有 1 个共享专家；专家维度 512 |
| 词表 | 248,320 |
| 视觉塔 | 27 层，宽度 1,152，16 头，patch 16，空间合并 2 |
| 多 token 预测 | 1 层 |
| 量化 | FP8，`e4m3`，块 `[128, 128]`，激活动态缩放，用在路由专家（含多 token 预测层的）和 n-gram 嵌入表上；其余部分保持 `bfloat16` |

## 概览

| | |
|---|---|
| 上下文长度 | 1,048,576 token |
| 输入模态 | 文本 + 图片 |
| 流式 | ✅ |
| 工具调用 | ✅ |
| JSON 输出 | ✅ `json_object` 和 `json_schema` |
| 思考 | ✅——默认开启 |
| 推理引擎 | SGLang |
| 稳定性 | `experimental` |

## 思考模式

不主动关掉就一直开着；不传 `reasoning_effort` 时是 `high` 档。模型只有 `off`、`low`、`high`、
`xhigh` 四档，`reasoning_effort` 的取值按下表落到其中一档，其他取值返回 400：

| 取值 | 实际档位 |
|---|---|
| 不传 | `high` |
| `none` | `off`——不思考直接回答 |
| `minimal` `low` | `low` |
| `medium` `high` | `high`——`medium` 不是单独一档，效果与 `high` 相同 |
| `xhigh` `max` | `xhigh`，最长的一档 |

:::tip[和 Qwen3.8-27B 不同，这里可以传 `high`]
[Qwen3.8-27B](/radeon-cloud-docs/zh-cn/models/qwen3-8-27b/) 会拒收 `high`，它的顶层档位叫 `xhigh`。
Qwen4-35B-A3B 接受上表的所有取值，客户端传 `high` 不用改。
:::

思考文本在 `choices[0].message.reasoning`，流式时在 `choices[0].delta.reasoning`。思考 token 数在
`usage.completion_tokens_details.reasoning_tokens`，并已计入 `usage.completion_tokens`。

思考和正文共用同一份 `max_tokens` 预算。`content` 为空且 `finish_reason` 为 `"length"` 时，调大
`max_tokens`，或传 `reasoning_effort: "low"` / `"none"`。

## `messages`

`system` 消息可以不给，也可以有多条，排在 `user` 之后也接受。`developer` 按 `system` 处理。可用的角色是
`system`、`developer`、`user`、`assistant`、`tool`，其他角色名返回 400。

## 图片输入

用 `image_url` 内容块传图片，`data:` URL 和 `https://` URL 都可以。`https://` 图片由服务端下载，对方
拒绝下载时请求返回 400。

```json
{
  "model": "Qwen4-35B-A3B",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,iVBORw0KGgo..." } },
      { "type": "text", "text": "图里写了什么？" }
    ]
  }]
}
```

图片 token 数在 `usage.prompt_tokens_details.image_tokens`。

## 限制

| | |
|---|---|
| 上下文窗口 | 1,048,576 token，提示加输出 |
| JSON 输出 | `response_format: {"type": "json_object"}` 或 `{"type": "json_schema", ...}` |
| 思考档位 | `off`、`low`、`high`、`xhigh` |

## 示例

```bash
curl https://developer.amd.com.cn/radeon/api/v1/chat/completions \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen4-35B-A3B",
    "reasoning_effort": "low",
    "max_tokens": 512,
    "messages": [
      { "role": "system", "content": "用一句话回答。" },
      { "role": "user", "content": "天空为什么是蓝色的？" }
    ]
  }'
```
