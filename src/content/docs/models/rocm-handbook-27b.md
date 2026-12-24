---
title: ROCm-Handbook-27B
description: "A Chinese question-answering model for AMD ROCm, fine-tuned from Qwen3.8-27B: how to include reference text, message rules and limits."
sidebar:
  order: 6.5
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>ROCm-Handbook-27B</code></span>
</div>

ROCm-Handbook-27B answers developers' questions about AMD ROCm, such as installation, drivers,
frameworks, inference engines and hardware. It is fine-tuned from
[Qwen3.8-27B](/radeon-cloud-docs/models/qwen3-8-27b/) and answers from the reference text you
include in the question.

:::caution[Include reference text in every question]
Without it, model names, versions and figures may be wrong.
:::

## At a glance

| | |
|---|---|
| Language | Chinese. It also answers in English, but its English has not been evaluated |
| Context length | 262,144 tokens |
| Input modalities | text + images |
| Streaming | ✅ |
| Tool calling | ✅ |
| JSON output | ✅ `json_object` and `json_schema` |
| Thinking | ❌ — answers directly |
| Inference engine | SGLang |
| Stability | `experimental` |

## Writing the question

Search the [ROCm documentation](https://rocm.docs.amd.com/) or your own material first, then put
the results in the question. Three to five references are enough:

```text
参考资料：
[1] <title>：<text>
[2] <title>：<text>

请只根据参考资料回答，末尾写“参考：[编号]”；资料里没有答案就直接说没有。
问题：<your question>
```

The instruction asks the model to answer only from the references, to end with the numbers of the
ones it used, and to say so when they don't contain the answer.

- Send `temperature: 0`.
- In a multi-turn chat, attach references to the current question only. Keep earlier questions and
  answers in the history without theirs.

To build the search, you can use [Qwen3-Embedding-8B](/radeon-cloud-docs/models/qwen3-embedding-8b/).

## Thinking

This model never thinks. It accepts every `reasoning_effort` value and ignores it.
`usage.completion_tokens_details.reasoning_tokens` is always `0`.

## `messages`

A `system` message is optional, but there can be at most one and it must come first. Otherwise the
request returns 400:

```
System message must be at the beginning.
```

Spell the role `system`. `developer` returns 400 with `Unexpected message role.`

## Image input

Send an `image_url` content part, as with
[Qwen3.8-27B](/radeon-cloud-docs/models/qwen3-8-27b/#image-input). Both `data:` URLs and `https://`
URLs are accepted, and a message can hold several images. An `https://` image is downloaded by the
server; if the download fails, the request returns 400.

Image tokens are reported in `usage.prompt_tokens_details.image_tokens`. They grow with the image
size: 1,024 for a 1024×1024 image and 16,384 for a 4096×4096 one. Scale large images down before
you send them.

## Limits

| | |
|---|---|
| Context window | 262,144 tokens, prompt plus output |
| JSON output | `response_format: {"type": "json_object"}` or `{"type": "json_schema", ...}` |
| Tool calling | `tool_choice`: `auto`, `none`, `required` or a named function |

A prompt over the window returns 400. If `max_tokens` doesn't fit in the rest of the window, it is
lowered to fit.

On an idle server the first token takes about 20 seconds at 128K tokens and 30 seconds at 250K, so
use `stream: true` for long prompts. Accuracy drops near the full window: in a lookup test the
model got 10 of 10 right at 200K tokens and 8 of 10 at 250K.

## Example

The question asks how to fix a permission error on `/dev/kfd`:

```bash
curl https://developer.amd.com.cn/radeon/api/v1/chat/completions \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "ROCm-Handbook-27B",
    "temperature": 0,
    "messages": [
      { "role": "user", "content": "参考资料：\n[1] 普通用户运行 rocminfo 报 Permission denied：把用户加进 render 和 video 组，重新登录后生效：sudo usermod -a -G render,video $LOGNAME\n[2] 只用其中几张显卡：设置环境变量 HIP_VISIBLE_DEVICES=0,1，程序就只能看到第 0 和第 1 张卡\n\n请只根据参考资料回答，末尾写“参考：[编号]”；资料里没有答案就直接说没有。\n问题：rocminfo 提示 /dev/kfd 没权限，怎么办？" }
    ]
  }'
```

The reply in `choices[0].message.content` looks like this. The wording can vary slightly:

```text
把当前用户加入 render 和 video 组，然后重新登录。命令为：sudo usermod -a -G render,video $LOGNAME。

参考：[1]
```
