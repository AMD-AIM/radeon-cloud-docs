---
title: Inkling-2-Mini
description: "Thinking Machines' Inkling-2-Mini on AMD Radeon GPUs. TBD(one-line summary after verification)."
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>TBD(model ID as listed in /v1/models)</code></span>
</div>

## About the model

Inkling-2-Mini is an open-weight model from Thinking Machines, served here on AMD Radeon GPUs.
TBD(short description from the vendor's model card).

:::note[Available on the China site only]
This model is served at `https://developer.amd.com.cn/radeon/api/v1`. It is not available on
Radeon Cloud Global.
:::

## On Radeon Cloud

### At a glance

| | |
|---|---|
| Context length | TBD tokens |
| Input modalities | TBD |
| Streaming | TBD |
| Tool calling | TBD |
| JSON output | TBD `json_object` |
| Thinking | TBD (default on/off, and how to turn it off) |
| Available since | TBD |

### Usage rates

In pts per million tokens. See [Usage and quota](/radeon-cloud-docs/api/usage/).

| Input | Cache read | Output |
|---:|---:|---:|
| TBD | TBD | TBD |

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply, including **TBD concurrent requests
per API key**. TBD(any long-prompt rule, or remove this sentence).

### Thinking

TBD(behaviour without a thinking parameter; accepted `reasoning_effort` values; which value turns
thinking off; where the reasoning token count is reported).

### `messages`

TBD(`system` placement rules and whether `developer` is accepted).

### Image input

TBD(supported, or the error an image request returns).
