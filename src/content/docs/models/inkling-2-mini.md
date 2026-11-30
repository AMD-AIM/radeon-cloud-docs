---
title: Inkling-2-Mini
description: "Thinking Machines' Inkling-2-Mini on AMD Radeon GPUs: a small mixture-of-experts model that takes text and images, with thinking on by default."
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Inkling-2-Mini</code></span>
</div>

## About the model

Inkling-2-Mini is an open-weight model from Thinking Machines, served here on AMD Radeon GPUs.
It is a mixture-of-experts model that takes text and images and thinks before it answers unless
you turn thinking off.

| | |
|---|---|
| Parameters | 26.4B total, **3.4B activated** per token |

:::note[Available on the China site only]
This model is served at `https://developer.amd.com.cn/radeon/api/v1`. It is not available on
Radeon Cloud Global.
:::

## On Radeon Cloud

### At a glance

| | |
|---|---|
| Context length | 131,072 tokens |
| Max output | 32,768 tokens |
| Input modalities | text + **images** |
| Streaming | ✅ |
| Tool calling | ✅ |
| JSON output | not verified |
| Thinking | ✅ — **on by default**; `none` turns it off |

### Usage rates

In pts per million tokens. See [Usage and quota](/radeon-cloud-docs/api/usage/).

| Input | Cache read | Output |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

Only continuations of the same conversation are cached. A system prompt shared across different
conversations is not cached and is billed at the full input rate.

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply, including **8 concurrent requests
per API key**. This model adds one rule for long prompts:

- **At most one request of 64K (65,536) prompt tokens or more runs at a time per API key**. Only text
  tokens count toward this threshold; images don't trigger it. A second one while the first is still running returns `429` with `Retry-After`.
  Shorter requests are not affected.

:::note[The first read of a long prompt is slow]
A new prompt of about 41K tokens takes about 28 seconds to the first token, and one of about 125K
about 2 minutes. Follow-up turns in the same conversation reuse the cache and start in about
0.5 seconds. For long prompts use streaming and a client timeout of 600 seconds or more; non-streaming
requests are capped at about 10 minutes overall.
:::

### Thinking

**Omitting the thinking parameter does not turn thinking off.** The thinking pass draws on the same
`max_tokens` budget as the answer; if `content` comes back empty, raise `max_tokens`.

`reasoning_effort` accepts `none` `minimal` `low` `medium` `high` `xhigh` `max`; any other value
returns `400`. To skip thinking, send `none`.

Where the thinking token count is reported has not been verified on this model.

### `messages`

`system` placement and the `developer` role have not been verified on this model. The shape every
model accepts is a single `system` message at index `0`, with the role spelled `system`.

### Image input

Supported: put an `image_url` content part in the `content` array.

Send images as base64 data URLs in `image_url.url`, e.g. `data:image/png;base64,…`. http(s) image
URLs, file paths, and audio or file content parts are not supported and return `400`.

| | |
|---|---|
| Formats | JPEG, PNG, GIF, BMP, WebP, TIFF, AVIF |
| Per image | up to 20 MiB |
| Per request | up to 8 images, 40 MiB of images in total |

- Images are scaled down to at most 0.8 megapixels. Each counts as about 230–250 input tokens and is
  billed at the input rate.
- Images count toward the 131,072-token context.
- Images are not cached: repeating the same image in a later request is billed again in full.

Where image usage is reported in `usage` has not been verified on this model.
