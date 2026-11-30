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
| Context length | 131,072 tokens |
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

Only continuations of the same conversation are cached. A system prompt shared across different
conversations is not cached and is billed at the full input rate.

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply, including **8 concurrent requests
per API key**. This model adds one rule for long prompts:

- **At most one request of 64K (65,536) prompt tokens or more runs at a time per API key** (TBD: also
  per account). A second one while the first is still running returns `429` with `Retry-After`
  (TBD: value and error code). Shorter requests are not affected.

:::note[The first read of a long prompt is slow]
A new prompt of about 40K tokens takes about 28 seconds to the first token, and one close to 128K
several minutes. Follow-up turns in the same conversation reuse the cache and start in about
0.6 seconds. For long prompts use streaming and a client timeout of 600 seconds or more; non-streaming
requests are capped at about 10 minutes overall.
:::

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
