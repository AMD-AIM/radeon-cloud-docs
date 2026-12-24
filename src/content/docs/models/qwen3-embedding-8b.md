---
title: Qwen3-Embedding-8B
description: "Qwen's 8B text embedding model: turns text into vectors for search and retrieval, on the OpenAI-compatible embeddings endpoint."
sidebar:
  order: 12.5
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/embeddings</span>
  <span class="rc-auth">model: <code>Qwen3-Embedding-8B</code></span>
</div>

:::caution[This model is not on `/v1/chat/completions`]
It takes text and returns vectors. `messages`, `max_tokens`, `temperature` and `stream` do not
apply.
:::

The weights served here are **[Qwen/Qwen3-Embedding-8B](https://huggingface.co/Qwen/Qwen3-Embedding-8B)**,
Qwen's 8B embedding model for search, retrieval (RAG), classification and clustering. It covers more
than 100 languages, and source code.

## At a glance

| | |
|---|---|
| Endpoint | `POST /v1/embeddings` |
| Input | text: one string, or an array of up to 256 |
| Output | one vector per text, 4,096 numbers by default |
| Length of each text | up to 40,960 tokens |
| Size of a request | up to 1,000,000 characters in total |
| Streaming | ❌ |
| Billing | per input token, reported as `usage.prompt_tokens` |
| Stability | `experimental` |

[`GET /v1/models`](/radeon-cloud-docs/api/models/) shows `context_length` as `0` for this model. Go by
the table above.

## Request

| Field | | |
|---|---|---|
| `model` | required | `Qwen3-Embedding-8B`, with exactly this capitalisation |
| `input` | required | a string, or an array of 1–256 strings. Empty strings are refused |
| `dimensions` | optional | the length of the vectors, 32–4,096. Default 4,096 |
| `encoding_format` | optional | `float` (default) or `base64`, which is about a third of the size |

A request over any limit returns 400. Text is never cut off to fit: one text that is too long fails
the whole request.

:::caution[Token IDs are refused]
`input` takes text only. LangChain's `OpenAIEmbeddings` sends token IDs unless you create it with
`check_embedding_ctx_length=False`.
:::

### Search: start each query with an instruction

For search, put a one-line instruction in front of each **query**. Send the documents as they are.

```text
Instruct: Given a web search query, retrieve relevant passages that answer the query
Query:What is the capital of China?
```

Adapt the instruction to your task, and write it in English even when your text is in another
language. Qwen reports 1–5% better results with an instruction than without.

## Response

```json
{
  "object": "list",
  "data": [
    { "object": "embedding", "index": 0, "embedding": [0.0306, 0.0134, -0.0072, ...] }
  ],
  "model": "Qwen3-Embedding-8B",
  "usage": { "prompt_tokens": 2, "total_tokens": 2 }
}
```

`data` is in the same order as `input`. Vectors are normalised to a length of about 1, so the dot
product of two vectors works as their cosine similarity. Compare only vectors made with the same
`dimensions`.

## Example

```bash
curl https://developer.amd.com.cn/radeon/api/v1/embeddings \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "Qwen3-Embedding-8B", "input": "Hello"}'
```

Scoring two documents against a query, with the OpenAI SDK:

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://developer.amd.com.cn/radeon/api/v1",
    api_key=os.environ["RADEON_API_KEY"],
)

task = "Given a web search query, retrieve relevant passages that answer the query"
query = "What is the capital of China?"
documents = [
    "The capital of China is Beijing.",
    "Gravity is a force that attracts two bodies towards each other.",
]

response = client.embeddings.create(
    model="Qwen3-Embedding-8B",
    input=[f"Instruct: {task}\nQuery:{query}"] + documents,
)
query_vector, *document_vectors = [item.embedding for item in response.data]
for text, vector in zip(documents, document_vectors):
    score = sum(a * b for a, b in zip(query_vector, vector))
    print(f"{score:.2f}  {text}")
```

It prints scores like these; the last digit can vary:

```text
0.74  The capital of China is Beijing.
0.08  Gravity is a force that attracts two bodies towards each other.
```
