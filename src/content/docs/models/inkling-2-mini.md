---
title: Inkling-2-Mini
description: "Thinking Machines' Inkling-2-Mini on AMD Radeon GPUs: a small mixture-of-experts text model with thinking on by default."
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
It is a mixture-of-experts model that thinks before it answers unless you turn thinking off.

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
| Context length | TBD tokens |
| Max output | TBD tokens |
| Input modalities | text only |
| Streaming | TBD |
| Tool calling | ✅ |
| JSON output | TBD `json_object` |
| Thinking | ✅ — **on by default**; `none` turns it off |
| Available since | TBD |

### Usage rates

In pts per million tokens. See [Usage and quota](/radeon-cloud-docs/api/usage/).

| Input | Cache read | Output |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply, including **8 concurrent requests
per API key**. TBD(any long-prompt rule, or remove this sentence).

### Thinking

**Omitting the thinking parameter does not turn thinking off.** The thinking pass draws on the same
`max_tokens` budget as the answer; if `content` comes back empty, raise `max_tokens`.

`reasoning_effort` accepts `none` `minimal` `low` `medium` `high` `xhigh` `max`; any other value
returns `400`. To skip thinking, send `none`.

Where the thinking token count is reported: TBD.

### `messages`

TBD(`system` placement rules and whether `developer` is accepted).

### Image input

Not supported on this deployment. A request with an `image_url` part returns `400` (exact message: TBD).

For images, use a model listed under [Image input](/radeon-cloud-docs/models/overview/#image-input).
