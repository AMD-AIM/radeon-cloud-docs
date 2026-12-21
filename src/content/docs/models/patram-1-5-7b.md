---
title: Patram1.5-7B
description: "BharatGen's 7B vision-language model for document understanding: a 32,768-token window, up to 5 images per request, no tool calling."
sidebar:
  order: 18
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Patram1.5-7B</code></span>
</div>

## About the model

The weights served here are **[bharatgenai/Patram1.5-7B](https://huggingface.co/bharatgenai/Patram1.5-7B)**,
BharatGen's 7B vision-language model for document understanding: reading forms, invoices, scanned
pages and tables, and turning a page into structured text or Markdown.

Send `Patram1.5-7B` as `model`.

## On Radeon Cloud

:::note[Token Factory, Global — verified 2026-12-21]
These behaviours were verified on the Global Token Factory on 2026-12-21. Current availability
comes from [`GET /v1/models`](/radeon-cloud-docs/api/models/), and current usage rates are on the
model's card in the console.
:::

### At a glance

| | |
|---|---|
| Context length | 32,768 tokens (prompt + output) |
| Max output | 8,192 tokens |
| Input modalities | Text, image (up to 5 images per request) |
| Streaming | ✅ |
| Tool calling | ❌ not supported |
| Thinking | ❌ no thinking mode |
| Inference engine | vLLM |

### `messages`

Use ordinary `user` / `assistant` turns, and keep them alternating. A `system` message is accepted
at the start. Images go in a user message's `content` array, alongside text parts.

### Image input

Send images as base64 `data:` URLs; `http(s)` image URLs are not supported. An A4 page costs about
2,800 prompt tokens, and a single image at most about 3,700, so budget the 32,768-token window
accordingly. Keep each request body under 5 MiB.

```bash
curl https://<base-url>/v1/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Patram1.5-7B",
    "messages": [
      {"role": "system", "content": "You extract fields from documents and answer in JSON."},
      {"role": "user", "content": [
        {"type": "text", "text": "Extract the invoice number, date and total."},
        {"type": "image_url", "image_url": {"url": "data:image/png;base64,<BASE64_IMAGE>"}}
      ]}
    ],
    "max_tokens": 1024
  }'
```

Converting one page to Markdown usually takes 800–2,000 output tokens. Generation runs at about 47
tokens per second per request, with the first token after about 1.2 s for a page.
