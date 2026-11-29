---
title: Qwen3.8-Flash-Next
description: "Fast: Qwen's open-weight Flash model on AMD Radeon GPUs, with a 262,144-token window and thinking on by default."
sidebar:
  order: 5
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen3.8-Flash-Next</code></span>
</div>

## About the model

**Fast.** Qwen3.8-Flash-Next is Qwen's open-weight Flash model, served here on AMD Radeon GPUs.
It is built for quick, low-cost chat and reasoning. Like Qwen3.8-27B, it thinks before it
answers unless you turn thinking down.

Model background is in Qwen's [blog post](https://qwen.ai/blog?id=qwen3.8-flash-next).

:::note[Available on the China site only]
This model is served at `https://developer.amd.com.cn/radeon/api/v1`. It is not available on
Radeon Cloud Global.
:::

## On Radeon Cloud

### At a glance

| | |
|---|---|
| Context length | 262,144 tokens |
| Input modalities | TBD(verify: text only, or text + images) |
| Streaming | ✅ |
| Tool calling | TBD(verify) |
| JSON output | TBD(verify) `json_object` |
| Thinking | ✅ — **on by default** |

### Usage rates

In pts per million tokens. See [Usage and quota](/radeon-cloud-docs/api/usage/).

| Input | Cache read | Output |
|---:|---:|---:|
| 0.11 | 0.0022 | 0.22 |

### Limits

The usual [rate limits](/radeon-cloud-docs/api/rate-limits/) apply, including **8 concurrent requests
per API key**. This model adds one rule for long prompts:

- **At most one request of 128K tokens or more (estimated input) runs at a time per API key and per
  account.** A second one while the first is still running returns `429` with `Retry-After`. Shorter
  requests are not affected.

### Thinking

**Omitting the thinking parameter does not turn thinking off.** A plain request already returns a
populated `reasoning`, and the thinking pass draws on the same `max_tokens` budget as the answer.
If `content` comes back empty, raise `max_tokens` or ask for less thinking.

Clients that read only `content` while streaming see nothing until thinking ends. Read `reasoning`
too if you want to show progress.

Accepted `reasoning_effort` values: TBD(verify against the live model).

### `messages`

TBD(verify: `system` placement rules and whether `developer` is accepted).
