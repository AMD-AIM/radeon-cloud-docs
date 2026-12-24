---
title: Muse-Glimmer-1.5-30B
description: "Meta's 30B vision-language model: 1M context, thinking that is always on with four tiers, image input and tool calling."
sidebar:
  order: 8.6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Muse-Glimmer-1.5-30B</code></span>
</div>

## Specifications

The weights served here are **[meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)**,
Meta's 30B model for coding and agent work, released in December 2026.

| | |
|---|---|
| Architecture | `MuseGlimmerForConditionalGeneration`, `model_type = muse_glimmer` |
| Layers | 52 — three sliding-window layers, then one full-attention layer, repeated |
| Hidden dimension | 6,656; feed-forward dimension 19,968 |
| Attention | 32 query heads, 2 KV heads (GQA), head dim 128 |
| Sliding window | 2,048 tokens |
| Vocabulary | 202,048 |
| Vision encoder | 50 layers, width 1,536, 16 heads, patch 14, spatial merge 2 |
| License | Apache 2.0 |

## At a glance

| | |
|---|---|
| Context length | 1,048,576 tokens |
| Input modalities | text + images |
| Streaming | ✅ |
| Tool calling | ✅ — `tool_choice` cannot force a call, see [Tools](#tools) |
| JSON output | ✅ `json_object` and `json_schema` |
| Thinking | ✅ — always on |
| Inference engine | SGLang |
| Stability | `experimental` |

## Thinking

The model always thinks before it answers. `reasoning_effort` only sets how much, in four tiers;
omitting it gives `xhigh`, the longest:

| Value | Tier |
|---|---|
| omitted, `xhigh`, `max` | `xhigh`, the longest |
| `high` | `high` |
| `medium` | `medium` |
| `low`, `minimal`, `none` | `low`, the shortest |

Any other value returns 400.

:::tip[Send `low` for simple questions]
At the default tier even a greeting can take a few hundred thinking tokens. At `low` it takes a
few dozen.
:::

:::caution[`none` doesn't turn thinking off]
`none` and `chat_template_kwargs: {"enable_thinking": false}` are accepted, but the model still
thinks at the `low` tier and still returns `reasoning`. Without streaming, `reasoning_tokens` then
reads `0`, although `completion_tokens` includes the thinking tokens. Send `low` to get the real
count.
:::

Thinking text arrives in `choices[0].message.reasoning`; when streaming, in
`choices[0].delta.reasoning`. The thinking token count is in
`usage.completion_tokens_details.reasoning_tokens`, and it is included in
`usage.completion_tokens`.

Thinking draws on the same `max_tokens` budget as the answer. If `content` comes back empty with
`finish_reason: "length"`, raise `max_tokens` or send `reasoning_effort: "low"`.

## `messages`

`system` messages are optional, and there can be more than one; a `system` message after a `user`
turn is accepted. `developer` is treated as `system`. An unknown role name returns 400.

## Image input

Send an `image_url` content part. Both `data:` URLs and `https://` URLs are accepted, and a
message can hold several images. An `https://` image is downloaded by the server; if the download
fails, the request returns 400.

```json
{
  "model": "Muse-Glimmer-1.5-30B",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,iVBORw0KGgo..." } },
      { "type": "text", "text": "What does this image say?" }
    ]
  }]
}
```

Image tokens are reported in `usage.prompt_tokens_details.image_tokens`. A 1024×1024 image counts
as 1,369. Larger images are scaled down, so one image never counts for more than 4,096.

Video input is not available through this API.

## Tools

`tools` works with the default `tool_choice: "auto"`, and one reply can contain several calls.

:::caution[`tool_choice` cannot force a call]
`tool_choice: "required"` and a named function are accepted but not enforced. If the question
doesn't need a tool, the model answers in text with no `tool_calls`, so check for `tool_calls`
before using it.
:::

## Limits

| | |
|---|---|
| Context window | 1,048,576 tokens, prompt plus output |
| Input | text and images |
| JSON output | `response_format: {"type": "json_object"}` or `{"type": "json_schema", ...}` |
| Thinking tiers | `low`, `medium`, `high`, `xhigh`; cannot be turned off |
| Tool calling | `tool_choice: "auto"`; `required` and named functions are not enforced |

If the prompt plus `max_tokens` is over the window, `max_tokens` is lowered to fit. A prompt, or a
`max_tokens`, that is over the window on its own returns 400.

:::caution[Long prompts take a while to start]
The whole window is usable, but the model reads the full prompt before its first token. On an idle
server that takes about 20 seconds at 128K tokens, 1 minute at 256K, 3 minutes at 512K and 11
minutes near 1M. It takes longer when the service is busy. Use `stream: true` and raise your client
timeout.

Follow-up requests that start with the same text usually reuse the cache and begin within seconds.
:::

## Example

```bash
curl https://developer.amd.com.cn/radeon/api/v1/chat/completions \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Muse-Glimmer-1.5-30B",
    "reasoning_effort": "low",
    "max_tokens": 1024,
    "messages": [
      { "role": "system", "content": "Answer in one sentence." },
      { "role": "user", "content": "Why is the sky blue?" }
    ]
  }'
```
