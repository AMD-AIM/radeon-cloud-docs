---
title: Qwen3-Embedding-8B
description: 通义 8B 文本向量模型：把文本转成向量，用于搜索和检索，使用兼容 OpenAI 的 embeddings 接口。
sidebar:
  order: 12.5
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/embeddings</span>
  <span class="rc-auth">model: <code>Qwen3-Embedding-8B</code></span>
</div>

:::caution[这个模型不在 `/v1/chat/completions` 上]
它接收文本，返回向量。`messages`、`max_tokens`、`temperature`、`stream` 都不适用。
:::

本服务使用的权重为 **[Qwen/Qwen3-Embedding-8B](https://huggingface.co/Qwen/Qwen3-Embedding-8B)**，
是通义的 8B 向量模型，适合搜索、检索增强（RAG）、分类和聚类，支持 100 多种语言，也支持代码。

## 概览

| | |
|---|---|
| 端点 | `POST /v1/embeddings` |
| 输入 | 文本：一个字符串，或最多 256 个字符串的数组 |
| 输出 | 每条文本一个向量，默认 4,096 维 |
| 单条长度 | 最多 40,960 token |
| 单次请求总量 | 合计最多 1,000,000 个字符 |
| 流式 | ❌ |
| 计费 | 按输入 token，对应 `usage.prompt_tokens` |
| 稳定性 | `experimental` |

[`GET /v1/models`](/radeon-cloud-docs/zh-cn/api/models/) 里，这个模型的 `context_length` 显示为 `0`，
请以上表为准。

## 请求

| 字段 | | |
|---|---|---|
| `model` | 必填 | `Qwen3-Embedding-8B`，大小写要完全一致 |
| `input` | 必填 | 一个字符串，或 1–256 个字符串的数组；不能有空字符串 |
| `dimensions` | 可选 | 向量维度，32–4,096，默认 4,096 |
| `encoding_format` | 可选 | `float`（默认）或 `base64`，后者体积约为三分之一 |

超出任何一项上限都返回 400。文本不会被截断：数组里只要有一条超长，整个请求就会失败。

:::caution[不接受 token 编号]
`input` 只收文本。LangChain 的 `OpenAIEmbeddings` 默认发送 token 编号，创建时要加上
`check_embedding_ctx_length=False`。
:::

### 搜索：给每条查询加一行说明

做搜索时，在每条**查询**前面加一行任务说明，文档原样发送：

```text
Instruct: Given a web search query, retrieve relevant passages that answer the query
Query:中国的首都是哪里？
```

说明可以按你的任务改写。即使文本是中文，也建议用英文写这一行。据通义的测试，加上说明后效果能提高 1%–5%。

## 响应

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

`data` 的顺序和 `input` 一致。向量已归一化，长度约为 1，两个向量的点积可以直接当余弦相似度用。
只有 `dimensions` 相同的向量才能互相比较。

## 示例

```bash
curl https://developer.amd.com.cn/radeon/api/v1/embeddings \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "Qwen3-Embedding-8B", "input": "Hello"}'
```

用 OpenAI SDK 给两篇文档按相关度打分：

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://developer.amd.com.cn/radeon/api/v1",
    api_key=os.environ["RADEON_API_KEY"],
)

task = "Given a web search query, retrieve relevant passages that answer the query"
query = "中国的首都是哪里？"
documents = [
    "中国的首都是北京。",
    "引力是使两个物体相互吸引的力。",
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

输出大致如下，末位数字可能略有浮动：

```text
0.74  中国的首都是北京。
0.09  引力是使两个物体相互吸引的力。
```
