---
title: Qwen4-35B-A3B
description: "Qwen4-35B-A3B on AMD Instinct MI300X: long context (1M tokens) and image input."
sidebar:
  order: 7
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen4-35B-A3B</code></span>
</div>

## About the model

Qwen4-35B-A3B is a Qwen mixture-of-experts model (35B total, about 3B active), served here on
AMD Instinct MI300X.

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
| Context length | 1,048,576 tokens |
| Max output | TBD |
| Input modalities | text + **images** |
| Streaming | TBD |
| Tool calling | TBD |
| JSON output | TBD |
| Thinking | TBD |

### Usage rates

In pts per million tokens. See [Usage and quota](/radeon-cloud-docs/api/usage/).

| Input | Cache read | Output |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply. TBD(any model-specific rule).

### Thinking

TBD(default, accepted `reasoning_effort` values, how to turn it off).

### Image input

TBD(how to send images, limits, where usage is reported).
