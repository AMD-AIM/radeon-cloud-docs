---
title: Qwen4-35B-A3B
description: "Qwen's 35B mixture-of-experts vision-language model with about 3B active: 1M context, thinking tiers, image input and message rules."
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen4-35B-A3B</code></span>
</div>

## Specifications

The weights served here are **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)**,
Qwen's official FP8 release of Qwen4-35B-A3B.

| | |
|---|---|
| Architecture | `Qwen4MoeForConditionalGeneration`, `model_type = qwen4_moe` |
| Layers | 40 — three linear-attention layers, then one full-attention layer, repeated |
| Hidden dimension | 2,048 |
| Full attention | 16 query heads, 2 KV heads (GQA), head dim 256 |
| Linear attention | 16 key heads, 32 value heads, head dim 128 |
| Experts | 256 routed, 8 per token, plus a shared expert; expert dimension 512 |
| Vocabulary | 248,320 |
| Vision tower | 27 layers, width 1,152, 16 heads, patch 16, spatial merge 2 |
| Multi-token prediction | 1 layer |
| Quantisation | FP8, `e4m3`, block `[128, 128]`, dynamic activation scaling, applied to the routed experts (including those in the multi-token-prediction layer) and the n-gram embedding table; everything else stays in `bfloat16` |

## At a glance

| | |
|---|---|
| Context length | 1,048,576 tokens |
| Input modalities | text + images |
| Streaming | ✅ |
| Tool calling | ✅ |
| JSON output | ✅ `json_object` and `json_schema` |
| Thinking | ✅ — on by default |
| Inference engine | SGLang |
| Stability | `experimental` |

## Thinking

Thinking is on unless you turn it off; omitting `reasoning_effort` gives the `high` tier. The model
has only four tiers — `off`, `low`, `high` and `xhigh` — and each `reasoning_effort` value maps onto
one of them as below; any other value returns 400:

| Value | Tier |
|---|---|
| omitted | `high` |
| `none` | `off` — answers without thinking |
| `minimal` `low` | `low` |
| `medium` `high` | `high` — `medium` is not a separate tier and behaves exactly like `high` |
| `xhigh` `max` | `xhigh`, the longest |

:::tip[Unlike Qwen3.8-27B, `high` works here]
[Qwen3.8-27B](/radeon-cloud-docs/models/qwen3-8-27b/) rejects `high` and calls its top tier
`xhigh`. Qwen4-35B-A3B accepts every value in the table, so a client that sends `high` needs no
change.
:::

Thinking text arrives in `choices[0].message.reasoning`; when streaming, in `choices[0].delta.reasoning`. The thinking token count is in
`usage.completion_tokens_details.reasoning_tokens`, and it is included in
`usage.completion_tokens`.

Thinking draws on the same `max_tokens` budget as the answer. If `content` comes back empty with
`finish_reason: "length"`, raise `max_tokens` or send `reasoning_effort: "low"` or `"none"`.

## `messages`

`system` messages are optional, and there can be more than one; a `system` message after a `user`
turn is accepted. `developer` is treated as `system`. The accepted roles are `system`,
`developer`, `user`, `assistant` and `tool`; any other role is a 400.

## Image input

Send an `image_url` content part. Both `data:` URLs and `https://` URLs are accepted. An
`https://` image is downloaded by the server; if the host refuses the download, the request fails
with 400.

```json
{
  "model": "Qwen4-35B-A3B",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,iVBORw0KGgo..." } },
      { "type": "text", "text": "What does this image say?" }
    ]
  }]
}
```

Image tokens are reported in `usage.prompt_tokens_details.image_tokens`.

## Limits

| | |
|---|---|
| Context window | 1,048,576 tokens, prompt plus output |
| JSON output | `response_format: {"type": "json_object"}` or `{"type": "json_schema", ...}` |
| Thinking tiers | `off`, `low`, `high`, `xhigh` |

## Example

```bash
curl https://developer.amd.com.cn/radeon/api/v1/chat/completions \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen4-35B-A3B",
    "reasoning_effort": "low",
    "max_tokens": 512,
    "messages": [
      { "role": "system", "content": "Answer in one sentence." },
      { "role": "user", "content": "Why is the sky blue?" }
    ]
  }'
```
