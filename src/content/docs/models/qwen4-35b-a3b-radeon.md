---
title: Qwen4-35B-A3B-Radeon (Preview)
description: "Preview: the Qwen4-35B-A3B family on AMD Radeon W7900D at a lower price."
sidebar:
  order: 8
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen4-35B-A3B-Radeon</code></span>
</div>

:::caution[Preview]
This model is in preview: behaviour and limits may still change, and it may be taken offline for
updates. For production use, prefer [Qwen4-35B-A3B](/radeon-cloud-docs/models/qwen4-35b-a3b/).
:::

## About the model

Qwen4-35B-A3B-Radeon is the same Qwen4-35B-A3B model family, served by Radeon Cloud on
AMD Radeon W7900D at a lower price.

:::note[Which Qwen4-35B-A3B?]
Token Factory lists two entries of the same model family. Pick by what you need:

| | `Qwen4-35B-A3B` | `Qwen4-35B-A3B-Radeon` (Preview) |
|---|---|---|
| Runs on | AMD Instinct MI300X | AMD Radeon W7900D |
| Context | 1,048,576 tokens | 131,072 tokens (128K) |
| Input | text + images | TBD (planned text only) |
| Tool calling / JSON mode | TBD | tools ✅ / JSON mode not yet |
| Price (input / cache read / output, pts per 1M) | 0.035 / 0.0007 / 0.07 | TBD (planned 0.018 / 0.00037 / 0.037) |

Use `Qwen4-35B-A3B` for very long contexts, images or JSON mode. Use `Qwen4-35B-A3B-Radeon` for
lower-cost text chat once it leaves preview.
:::

:::note[Available on the China site only]
This model is served at `https://developer.amd.com.cn/radeon/api/v1`. It is not available on
Radeon Cloud Global.
:::

## On Radeon Cloud

### At a glance

| | |
|---|---|
| Context length | 131,072 tokens (128K) |
| Max output | TBD (planned 32,768 tokens) |
| Input modalities | TBD (planned text only) |
| Streaming | TBD |
| Tool calling | ✅ |
| JSON output | ❌ not supported yet |
| Thinking | TBD (planned on by default, can be turned off) |

### Usage rates

In pts per million tokens. See [Usage and quota](/radeon-cloud-docs/api/usage/).

| Input | Cache read | Output |
|---:|---:|---:|
| TBD (0.018) | TBD (0.00037) | TBD (0.037) |

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply. TBD(any model-specific rule).

### Thinking

Thinking is on by default (TBD: confirm live). To turn it off, send `reasoning_effort: "none"`, or
`chat_template_kwargs: {"enable_thinking": false}`.

`reasoning_effort` accepts the gateway's values: `none` `minimal` `low` `medium` `high` `xhigh` `max`.
Any other value returns `400` before reaching the model.
