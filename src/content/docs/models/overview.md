---
title: Model catalog
description: What each model in Token Factory accepts and returns.
sidebar:
  label: Overview
  order: 1
---

One page per model, for the models served at `https://developer.amd.com.cn/radeon/api/v1`.

[`GET /v1/models`](/radeon-cloud-docs/api/models/) is the source of truth for what is available —
a page existing here does not guarantee the model is currently published. All of them answer on
`/v1/chat/completions` except six, which have their own endpoints:
[Qwen3-Embedding-8B](/radeon-cloud-docs/models/qwen3-embedding-8b/) (text embeddings),
[MinerU2.5-Pro](/radeon-cloud-docs/models/mineru2-5-pro/) (document OCR),
[OmniVoice](/radeon-cloud-docs/models/omnivoice/) (text-to-speech), and
[Clef](/radeon-cloud-docs/models/clef/), [d3](/radeon-cloud-docs/models/d3/) and
[d3-flash](/radeon-cloud-docs/models/d3-flash/) (decisions).

:::note[Last updated 2026-12-31]
Behaviour can change when a model moves to a different inference engine.

**New: [ROCm-Handbook-27B](/radeon-cloud-docs/models/rocm-handbook-27b/)** (2026-12-24), a Chinese question-answering model for AMD ROCm. Include reference text in every question.

**New: [Muse-Glimmer-1.5-30B](/radeon-cloud-docs/models/muse-glimmer-1-5-30b/)** (2026-12-24), Meta's 30B model with a 1M-token context, image input and tools. It always thinks.

**New: [Hy4.1-flash](/radeon-cloud-docs/models/hy4-1-flash/)** (2026-12-24), which replaces Hy4-flash; the old name still
works. It rejects `reasoning_effort: "low"`, so the portable tier is `medium` — see
[One client for every model](#one-client-for-every-model).

**New: [Qwen3-Embedding-8B](/radeon-cloud-docs/models/qwen3-embedding-8b/)** (2026-12-16), text embeddings on `/v1/embeddings`.

**New: [Qwen3.8-Flash-Next](/radeon-cloud-docs/models/qwen3-8-flash-next/)** (2026-11-29), a fast text model with thinking on by default.

**New: [Gemma-4-31B-IT](/radeon-cloud-docs/models/gemma-4-31b-it/).** The tables below now also
cover [MiniCPM-V-4.7-1B](/radeon-cloud-docs/models/minicpm-v4-7-1b/) and
[MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/models/minicpm-v4-7-35b-a3b/).

**MiniCPM5-1B is no longer published.** Its page has been removed;
[MiniCPM5-2B](/radeon-cloud-docs/models/minicpm5-2b/) serves the same size class.
:::

:::caution[d3 and d3-flash were retired at 2026-12-31 16:00 UTC (2027-01-01 00:00 Beijing time)]
They are no longer served, and requests return an HTTP 400 error (`model_not_found`, "Decision model not found: d3"). Their pages and their rows in the tables below are kept for reference and marked *(retired)*. On the same endpoint (`POST /v1/systemone`), switch to
[Clef](/radeon-cloud-docs/models/clef/): change `model` to `Clef`. It has the same three question types (`choice`, `noul`, `score`), but some fields differ (how a `noul` question is written, at most 10 `score` levels), so check the Clef page. Clef takes no video, and a `state` over 16,384 tokens is truncated rather than rejected.
:::

:::caution[Inkling-2-Mini was retired at 2026-12-11 16:00 UTC (2026-12-12 00:00 Beijing time)]
It is no longer served and requests return an HTTP 400 error ("Requested model Inkling-2-Mini not supported"). Its page and its rows in the tables below are kept for reference and marked *(retired)*. Switch to
[Qwen4-35B-A3B](/radeon-cloud-docs/models/qwen4-35b-a3b/) (thinking, tools, long context, image input), or to [MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/models/minicpm-v4-7-35b-a3b/) for image understanding only; change `model` accordingly.
:::

:::caution[DeepSeek-V4-Flash-Vision-Exp was retired on 2026-10-25]
It is no longer served. Its [page](/radeon-cloud-docs/models/deepseek-v4-flash-vision-exp/) and its
rows in the tables below are kept for reference and marked *(retired)*. For image input use
[DeepSeek-V4.1-Flash](/radeon-cloud-docs/models/deepseek-v4-1-flash/) or another model in
[Image input](#image-input).
:::

## Model ID and card title

Send the model ID in `model`, exactly as written. Copy it from the **Model** field on the model's
card in Token Factory, or from `id` in [`GET /v1/models`](/radeon-cloud-docs/api/models/). The
card title and the `name` field can differ from the ID. They don't work in its place, unless
`GET /v1/models` lists them in the model's `aliases`:

| Model ID (send this) | Card title | `name` in `/v1/models` |
|---|---|---|
| `DeepSeek-V4-Flash` | DeepSeek-V4-Flash-0731 | DeepSeek-V4-Flash |
| `DeepSeek-V4.1-Flash` | DeepSeek-V4.1-Flash-1214 | DeepSeek-V4.1-Flash |
| `Gemma-4-31B-IT` | Gemma-4-31B-IT | Gemma 4 31B |
| `Muse-Glimmer-1.5-30B` | Muse-Glimmer-1.5-30B | Muse Glimmer 1.5 30B |

For every other model, the ID, the card title and `name` are the same.

Two aliases work today: `DeepSeek-V4.1-Flash-1214` for `DeepSeek-V4.1-Flash`, and `Hy4-flash` for
`Hy4.1-flash`.

## Specifications

**Thinks by default** means the model thinks even when the request doesn't ask it to. See
[Thinking](#thinking).

| Model | Context | Image input | Thinks by default |
|---|---|:---:|:---:|
| [DeepSeek-V4-Flash](/radeon-cloud-docs/models/deepseek-v4-flash/) | 1,048,576 | ❌ | ❌ |
| [DeepSeek-V4-Flash-Vision-Exp](/radeon-cloud-docs/models/deepseek-v4-flash-vision-exp/) *(retired)* | 1,048,576 | ✅ | ❌ |
| [DeepSeek-V4.1-Flash](/radeon-cloud-docs/models/deepseek-v4-1-flash/) | 1,048,576 | ✅ | ❌ |
| [Qwen3.8-27B](/radeon-cloud-docs/models/qwen3-8-27b/) | 262,144 | ✅ | ✅ |
| [ROCm-Handbook-27B](/radeon-cloud-docs/models/rocm-handbook-27b/) | 262,144 | ✅ | ❌ |
| [Qwen4-35B-A3B](/radeon-cloud-docs/models/qwen4-35b-a3b/) | 1,048,576 | ✅ | ✅ |
| [Qwen3.8-Flash-Next](/radeon-cloud-docs/models/qwen3-8-flash-next/) | 262,144 | ❌ | ✅ |
| [Inkling-2-Mini](/radeon-cloud-docs/models/inkling-2-mini/) *(retired)* | 131,072 | ✅ | ✅ |
| [GLM-5.3-Flash](/radeon-cloud-docs/models/glm-5-3-flash/) | 262,144 | ❌ | ✅ |
| [MiMo-V2.6-Flash](/radeon-cloud-docs/models/mimo-v2-6-flash/) | 1,048,576 | ✅ | ✅ |
| [MiniCPM5-2B](/radeon-cloud-docs/models/minicpm5-2b/) | 131,072 | ❌ | ❌ |
| [MiniCPM-V-4.7-1B](/radeon-cloud-docs/models/minicpm-v4-7-1b/) | 262,144 | ✅ | ❌ |
| [MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/models/minicpm-v4-7-35b-a3b/) | 262,144 | ✅ | ❌ |
| [Gemma-4-31B-IT](/radeon-cloud-docs/models/gemma-4-31b-it/) | 262,144 | ✅ | ❌ |
| [Hy4.1-flash](/radeon-cloud-docs/models/hy4-1-flash/) | 1,048,320 | ✅ | ✅ |
| [Muse-Glimmer-1.5-30B](/radeon-cloud-docs/models/muse-glimmer-1-5-30b/) | 1,048,576 | ✅ | ✅ |

Six models are not in this table, and the parameters below do not apply to them:

| Model | Endpoint | Takes | Returns | Billed per |
|---|---|---|---|---|
| [Qwen3-Embedding-8B](/radeon-cloud-docs/models/qwen3-embedding-8b/) | `POST /v1/embeddings` | text, up to 256 per request | a vector for every text | input token |
| [MinerU2.5-Pro](/radeon-cloud-docs/models/mineru2-5-pro/) | `POST /v1/ocr` | a PDF or an image | Markdown | page |
| [OmniVoice](/radeon-cloud-docs/models/omnivoice/) | `POST /v1/audio/speech` | text, up to 4,096 characters | an audio file | input character |
| [Clef](/radeon-cloud-docs/models/clef/) | `POST /v1/systemone` | a state, optional images, typed questions | a probability for every answer | input token |
| [d3](/radeon-cloud-docs/models/d3/) *(retired)* | `POST /v1/systemone` | a state, optional images and videos, typed questions | a probability for every answer | input token |
| [d3-flash](/radeon-cloud-docs/models/d3-flash/) *(retired)* | `POST /v1/systemone` | a state, optional images and videos, typed questions | a probability for every answer | input token |

## Usage rates

Token Factory meters usage in points (pts). Points aren't money and are separate from your
credits; see [Usage and quota](/radeon-cloud-docs/api/usage/). Rates are in pts per million tokens
unless noted. They can change, so check the model's card for the current values.

| Model | Input | Output | Cache read |
|---|---:|---:|---:|
| DeepSeek-V4-Flash | 0.14 | 0.28 | 0.0028 |
| DeepSeek-V4-Flash-Vision-Exp *(retired)* | 0.14 | 0.28 | 0.0028 |
| DeepSeek-V4.1-Flash | 0.28 | 0.56 | 0.0056 |
| Qwen3.8-27B | 0.035 | 0.07 | 0.0007 |
| ROCm-Handbook-27B | 0.035 | 0.07 | 0.0007 |
| Qwen4-35B-A3B | 0.035 | 0.07 | 0.0007 |
| Qwen3.8-Flash-Next | 0.03666 | 0.07333 | 0.00073 |
| Inkling-2-Mini *(retired)* | 0.035 | 0.07 | 0.0007 |
| GLM-5.3-Flash | 0.14 | 0.28 | 0.0028 |
| MiMo-V2.6-Flash | 0.14 | 0.28 | 0.0028 |
| MiniCPM5-2B | 0.035 | 0.07 | 0.0007 |
| MiniCPM-V-4.7-1B | 0.035 | 0.07 | 0.0007 |
| MiniCPM-V-4.7-35B-A3B | 0.035 | 0.07 | 0.0007 |
| Gemma-4-31B-IT | 0.035 | 0.07 | 0.0007 |
| Hy4.1-flash | 0.07 | 0.14 | 0.0014 |
| Muse-Glimmer-1.5-30B | 0.035 | 0.07 | 0.0007 |
| Qwen3-Embedding-8B | 0.035 | — | — |
| Clef | 0.035 | — | — |
| d3 *(retired)* | 0.035 | — | — |
| d3-flash *(retired)* | 0.035 | — | — |
| OmniVoice | 0.035 per million characters | — | — |
| MinerU2.5-Pro | 0.001 per page | — | — |

Three things on the cards differ from what is billed:

- The Clef, d3, d3-flash and OmniVoice cards also show a **Cache read** rate. Those models are not
  billed for cache reads.
- The OmniVoice card labels its input rate per 1M tokens. It is billed per million input characters.
- The MinerU2.5-Pro card shows no rate. It is billed per page processed.

## Supported `reasoning_effort` values

The accepted tiers differ per model:

| Model | Accepted values |
|---|---|
| DeepSeek-V4-Flash | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| DeepSeek-V4-Flash-Vision-Exp *(retired)* | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| DeepSeek-V4.1-Flash | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Qwen3.8-27B | `low` `medium` `xhigh` |
| ROCm-Handbook-27B | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Qwen4-35B-A3B | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Qwen3.8-Flash-Next | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Inkling-2-Mini *(retired)* | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| GLM-5.3-Flash | `low` `medium` `high` |
| MiMo-V2.6-Flash | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Hy4.1-flash | `none` `medium` `high` `xhigh` `max` |
| Muse-Glimmer-1.5-30B | `none` `minimal` `low` `medium` `high` `xhigh` `max` |

The parameter may also be omitted entirely. MiniCPM5-2B does not return separated thinking, so
`reasoning_effort` does not apply to it.

MiMo-V2.6-Flash accepts every value but doesn't act on it: in tests on 2026-10-19, every value,
`none` included, returned the same short `reasoning`. You can't turn its thinking off.

ROCm-Handbook-27B also accepts every value and ignores it. It never thinks.

Muse-Glimmer-1.5-30B also accepts every value and always thinks: `none` and `minimal` give the same tier as
`low`, its shortest.

MiniCPM-V-4.7-1B, MiniCPM-V-4.7-35B-A3B and Gemma-4-31B-IT turn thinking on with
`chat_template_kwargs: {"enable_thinking": true}` instead. How they treat `reasoning_effort` has
not been verified.

:::caution[`high` is a 400 on Qwen3.8-27B]
`high` is what most OpenAI-compatible clients send for "think hard", and it is the one value that
is accepted by the DeepSeek models and **rejected** by
[Qwen3.8-27B](/radeon-cloud-docs/models/qwen3-8-27b/):

```
Unexpected reasoning effort high. Supported types are xhigh (default), medium, and low.
```

That model's top tier is `xhigh`. `minimal` and `max` are rejected by it too.
:::

:::caution[`xhigh` is a 422 on GLM-5.3-Flash]
[GLM-5.3-Flash](/radeon-cloud-docs/models/glm-5-3-flash/) is the mirror image of Qwen3.8-27B:
it takes the OpenAI trio and nothing else.

```
reasoning_effort: unknown variant `xhigh`, expected one of `low`, `medium`, `high`
```

So the two names for "think hard" are mutually exclusive across this catalogue: `xhigh` fails on
GLM-5.3-Flash, `high` fails on Qwen3.8-27B. No single literal reaches the top tier of both. Note
the status codes differ too — GLM-5.3-Flash returns **422** because the value is rejected during
deserialisation, while Qwen3.8-27B returns **400** from a validator.
:::

:::caution[`low` is a 400 on Hy4.1-flash]
[Hy4.1-flash](/radeon-cloud-docs/models/hy4-1-flash/)'s chat template has only two modes, off and
`high`. `none` turns thinking off and `medium` and above keep it on; `minimal` and `low` are
rejected:

```
reasoning_effort error : low, should be no_think/high
```

`no_think` is not accepted by the API; send `none`.
:::

:::tip[For one client across the thinking models, use `medium`]
It is the only value every model in the table accepts. The name of the top tier is not
portable — Qwen3.8-27B spells it `xhigh`, GLM-5.3-Flash spells it `high`, the DeepSeek models
accept `xhigh` and `max` and `high`, and they are not interchangeable. To pick per model, read
[`GET /v1/models`](/radeon-cloud-docs/api/models/) for what is currently published and match it
against the table above.
:::

## Thinking

| Model | Without a thinking parameter | Top-level `reasoning_tokens` |
|---|:---:|:---:|
| DeepSeek-V4-Flash | does not think | ✅ |
| DeepSeek-V4-Flash-Vision-Exp *(retired)* | does not think | ✅ |
| DeepSeek-V4.1-Flash | does not think | ✅ |
| Qwen3.8-27B | **thinks anyway** | ❌ |
| ROCm-Handbook-27B | does not think | ✅ |
| Qwen4-35B-A3B | **thinks anyway** | ✅ |
| Qwen3.8-Flash-Next | **thinks anyway** | ❌ |
| Inkling-2-Mini *(retired)* | **thinks anyway** | ❌ |
| GLM-5.3-Flash | **thinks anyway** | ❌ |
| MiMo-V2.6-Flash | **thinks anyway** | ❌ |
| MiniCPM5-2B | does not think | ❌ |
| MiniCPM-V-4.7-1B | does not think | not verified |
| MiniCPM-V-4.7-35B-A3B | does not think | not verified |
| Gemma-4-31B-IT | does not think | not verified |
| Hy4.1-flash | **thinks anyway** | ✅ |
| Muse-Glimmer-1.5-30B | **thinks anyway** | ✅ |

The Qwen3.8-27B usage values were measured on its earlier vLLM deployment.

Thinking text arrives in `choices[0].message.reasoning`. MiniCPM5-2B and ROCm-Handbook-27B answer
directly, so that field is empty and `reasoning_tokens` is `0` — read `content` for their answers.

For the token count use **`usage.completion_tokens_details.reasoning_tokens`**. There are two
exceptions. [Qwen3.8-27B](/radeon-cloud-docs/models/qwen3-8-27b/) omitted the
`completion_tokens_details` object on its earlier deployment, and
[MiMo-V2.6-Flash](/radeon-cloud-docs/models/mimo-v2-6-flash/) reports `0` there even when it
thinks. Their thinking tokens cannot be separated from the rest of the output. They are still
counted in `usage.completion_tokens`, and still billed. Muse-Glimmer-1.5-30B reports `0` only in
non-streaming replies to `reasoning_effort: "none"`; send `low` to get the count.

:::caution[Thinking is on by default on Qwen3.8-27B and GLM-5.3-Flash, and it spends `max_tokens`]
On Qwen3.8-27B a request with no `reasoning_effort` still thinks, and the
thinking pass draws on the same `max_tokens` budget as the answer. A budget that was generous for
a non-thinking model can come back with an empty `content`. Either raise `max_tokens` or send
`reasoning_effort: "low"`.
:::

## Writing `messages`

| Model | `system` messages | Role name |
|---|---|---|
| DeepSeek-V4-Flash | any position, more than one allowed | `system` or `developer` |
| DeepSeek-V4-Flash-Vision-Exp *(retired)* | any position, more than one allowed | `system` or `developer` |
| DeepSeek-V4.1-Flash | any position, more than one allowed | `system` or `developer` |
| Qwen3.8-27B | **optional; at most one, and first if present** | `system` |
| ROCm-Handbook-27B | **optional; at most one, and first if present** | `system` |
| Qwen4-35B-A3B | any position, more than one allowed | `system` or `developer` |
| Qwen3.8-Flash-Next | any position, more than one allowed | `system` or `developer` |
| Inkling-2-Mini *(retired)* | any position, more than one allowed | `system` or `developer` |
| GLM-5.3-Flash | any position, more than one allowed | `system` |
| MiMo-V2.6-Flash | any position, more than one allowed | `system` or `developer` |
| MiniCPM5-2B | any position, more than one allowed | `system` |
| MiniCPM-V-4.7-1B | **optional; at most one, and first if present** | `system` |
| MiniCPM-V-4.7-35B-A3B | **optional; at most one, and first if present** | `system` |
| Gemma-4-31B-IT | one, first; other placements not verified | `system` |
| Hy4.1-flash | any position, more than one allowed | `system` or `developer` |
| Muse-Glimmer-1.5-30B | any position, more than one allowed | `system` or `developer` |

The three DeepSeek models, MiMo-V2.6-Flash, Qwen3.8-Flash-Next, Inkling-2-Mini, Hy4.1-flash and Muse-Glimmer-1.5-30B accept `developer` as an alias for `system`.
Qwen3.8-27B and ROCm-Handbook-27B reject it with `Unexpected message role.`, and GLM-5.3-Flash and
MiniCPM5-2B reject it with a deserialisation error naming the offending index:

```
Failed to deserialize the JSON body into the target type: messages[0]: unknown role: developer
```

The `developer` role has not been verified on the MiniCPM-V-4.7 models or Gemma-4-31B-IT. Newer
OpenAI SDKs emit `developer` in place of `system`. If yours does, override it back.

The constraints on Qwen3.8-27B, ROCm-Handbook-27B and the two MiniCPM-V-4.7 models come from the Jinja chat templates
shipped with their weights, not from a gateway rule. A violation returns
`System message must be at the beginning.`

**The shape every model accepts**: a single `system` message at index `0`, with the role spelled
`system`.

## Structured output and tools

Every chat model here supports:

- `response_format: {"type": "json_object"}`
- function calling via `tools` + `tool_choice`

`parallel_tool_calls` is accepted everywhere, but emitting several `tool_calls` in one turn is the
model's own choice — do not build on it.

:::caution[`tool_choice` cannot force a call on Hy4.1-flash or Muse-Glimmer-1.5-30B]
[Hy4.1-flash](/radeon-cloud-docs/models/hy4-1-flash/) and
[Muse-Glimmer-1.5-30B](/radeon-cloud-docs/models/muse-glimmer-1-5-30b/) accept `tool_choice: "required"`
and named functions but do not enforce them: they may answer in text with no `tool_calls`.
:::

## Image input

These chat models take images; put an `image_url` content part in the `content` array:

| Model | Where image usage is reported |
|---|---|
| DeepSeek-V4-Flash-Vision-Exp *(retired)* | `usage.prompt_tokens_details.image_tokens`, 115 in the sample |
| DeepSeek-V4.1-Flash | `usage.prompt_tokens_details.image_tokens`, 202 in the sample |
| Qwen3.8-27B | `usage.prompt_tokens_details.multimodal_tokens.image`, 72 in the sample, on its earlier deployment |
| ROCm-Handbook-27B | `usage.prompt_tokens_details.image_tokens`, 1,024 for a 1024×1024 image |
| MiMo-V2.6-Flash | `usage.prompt_tokens_details.image_tokens` |
| MiniCPM-V-4.7-1B | `usage.prompt_tokens_details.image_tokens` |
| MiniCPM-V-4.7-35B-A3B | `usage.prompt_tokens_details.image_tokens` |
| Gemma-4-31B-IT | not verified |
| Inkling-2-Mini *(retired)* | counted in `usage.prompt_tokens`, up to about 250 per image |
| Hy4.1-flash | `usage.prompt_tokens_details.image_tokens`, 72 in the sample |
| Muse-Glimmer-1.5-30B | `usage.prompt_tokens_details.image_tokens`, 1,369 for a 1024×1024 image |

:::caution[Qwen3.8-27B nested the image count one level deeper]
On its earlier deployment, Qwen3.8-27B reported `prompt_tokens_details.multimodal_tokens.image`
instead of `prompt_tokens_details.image_tokens`. Code that tallies image usage across models
should read both shapes.
:::

```json
{
  "model": "DeepSeek-V4.1-Flash",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,iVBORw0KGgo..." } },
      { "type": "text", "text": "What does this image say?" }
    ]
  }]
}
```

Check the table above before sending images; the remaining chat models are text-only. To pull text
out of a PDF or a scan, use [MinerU2.5-Pro](/radeon-cloud-docs/models/mineru2-5-pro/) — it returns
Markdown and is billed per page.

## One client for every model

The shape every chat model here accepts:

- a single `system` message at index `0`, with the role spelled `system`
- `reasoning_effort` of `medium`, or omitted entirely — **not `low`** (400 on Hy4.1-flash),
  **not `high`** (400 on Qwen3.8-27B) and **not `xhigh`** (422 on GLM-5.3-Flash)
- read thinking text from `choices[0].message.reasoning`
- read thinking tokens from `usage.completion_tokens_details.reasoning_tokens` (Qwen3.8-27B
  omitted it on its earlier deployment, and MiMo-V2.6-Flash reports `0`)
- use `response_format: {"type": "json_object"}` for JSON
- keep `content` textual unless the target model supports images
- size `max_tokens` against the target model's window — they span 131,072 to 1,048,576, an
  eightfold difference

## Common to every model

| | |
|---|---|
| Accepted parameters | `temperature`, `max_tokens`, `top_p`, `stream`, `response_format`, `tools`, `tool_choice`, `parallel_tool_calls`, `reasoning_effort` |
| Forwarded unchanged | `chat_template_kwargs` |
| Silently dropped | `stop`, `seed`, `logit_bias`, `logprobs`, `top_logprobs`, `top_k`, `min_p`, `repetition_penalty` |
| How to turn thinking on | `reasoning_effort` (or the equivalent `reasoning.effort`); `chat_template_kwargs.enable_thinking` on the MiniCPM-V-4.7 models and Gemma-4-31B-IT |
| Reported tokenizer | `GPT` |
| Stability | `experimental` |

Other parameters are stripped before the request reaches the inference backend — no error, no
effect. If you need them, serve the model yourself as a
[model service](/radeon-cloud-docs/api/model-services/), which forwards the request body to vLLM
untouched.
