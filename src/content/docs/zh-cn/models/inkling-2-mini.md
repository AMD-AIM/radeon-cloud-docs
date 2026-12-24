---
title: Inkling-2-Mini
description: TF 上的看图模型：读图表、发票、截图、照片，速度快、价格低。Thinking Machines 的 Inkling-2-Mini，运行在 AMD Radeon GPU 上。
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Inkling-2-Mini</code></span>
</div>

:::caution[本模型已于 2026-12-12 00:00（北京时间）下线]
Inkling-2-Mini 已停止提供，请求会返回 HTTP 400 错误（"Requested model Inkling-2-Mini not supported"）；本页保留备查。请改用
[Qwen4-35B-A3B](/radeon-cloud-docs/zh-cn/models/qwen4-35b-a3b/)（支持思考、工具调用、长上下文和图片输入），只需看图理解的也可改用 [MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/zh-cn/models/minicpm-v4-7-35b-a3b/)：改 `model` 即可，图片输入的用法不变。
:::

## 模型简介

**TF 上的看图模型：读图表、发票、截图、照片，速度快、价格低。**

Inkling-2-Mini 是 Thinking Machines 发布的开放权重模型，这里运行在 AMD Radeon GPU 上。
它是 MoE 模型，接受文本和图片输入；除非关闭思考，它会先思考再回答。

| | |
|---|---|
| 参数量 | 总计 26.4B，每 token **激活 3.4B** |

:::note[仅在中国站提供]
本模型的端点是 `https://developer.amd.com.cn/radeon/api/v1`，Radeon Cloud Global 不提供。
:::

## 在 Radeon Cloud 上

### 概览

| | |
|---|---|
| 上下文长度 | 131,072 token |
| 最大输出 | 32,768 token |
| 输入模态 | 文本 + **图片** |
| 流式输出 | ✅ |
| 工具调用 | ✅ |
| JSON 输出 | ✅ `json_object` |
| 思考 | ✅ ——**默认开启**；只有 `none` 能关闭 |
| 上线日期 | 2026-11-30 |

提示加 `max_tokens` 超过 131,072 时返回 `400`（`context_length_exceeded`）。`max_tokens` 超过 32,768 时返回 `400`：

```
The requested max_tokens (32769) exceeds the maximum output tokens allowed for model Inkling-2-Mini (32768)
```

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

只有同一对话的后续请求会命中缓存。在不同对话之间共用的 system 提示不会被缓存，按完整输入价格计费。

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)，包括**每个 API Key 最多 8 个并发请求**。本模型对长提示另有一条规则：

- **每个 API Key、每个账户同一时间最多运行一个 64K（65,536）token 及以上（按输入估算）提示的请求。**
  只统计文本 token，图片不会触发这条规则。第一个还在运行时再发第二个，会返回 `429`、`Retry-After: 30`，
  错误码为 `large_prompt_concurrency_rate_limit_exceeded`。较短的请求不受影响。

:::note[首次读取长提示较慢]
约 4 万 token 的新提示首个 token 约需 25 秒，约 12.5 万 token 时约需 2 分钟；同一对话的后续轮次会复用缓存，几秒内开始返回（实测约 4 秒）。长提示建议使用流式输出（stream），客户端超时设为 600 秒以上；非流式请求整体上限约 10 分钟。
:::

### 思考

**不传思考参数并不会关闭思考。** 思考和回答共用同一个 `max_tokens` 预算；如果 `content` 为空，请调高 `max_tokens`。

`reasoning_effort` 接受 `none` `minimal` `low` `medium` `high` `xhigh` `max`，其他取值返回 `400`。

:::caution[在这个模型上只有 `none` 能关闭思考]
`minimal` 和其他取值仍会思考（实测 `minimal` 返回了 32 个思考 token）。要跳过思考，请发 `none`。
这一点和 [Qwen3.8-Flash-Next](/radeon-cloud-docs/zh-cn/models/qwen3-8-flash-next/) 不同，那个模型发 `minimal` 也能跳过思考。
:::

思考内容在 `choices[0].message.reasoning`。思考 token 数在 `usage.completion_tokens_details.reasoning_tokens`，没有顶层的
`usage.reasoning_tokens`。思考 token 计入 `completion_tokens`，并照常计费。

### `messages`

`system` 消息位置任意，可以有多条。`developer` 作为 `system` 的别名也接受。

### 图片输入

支持：在 `content` 数组里放一个 `image_url` 内容块。

图片须以 base64 data URL 放在 `image_url.url` 中，例如 `data:image/png;base64,…`。不支持 http(s) 图片链接、文件路径，以及音频或文件类内容块，会返回 `400`（http(s) 链接的报错是 `images must be sent as base64 data: URLs`）。

| | |
|---|---|
| 格式 | JPEG、PNG、GIF、BMP、WebP、TIFF、AVIF |
| 单张图片 | 最大 20 MiB |
| 单个请求 | 最多 8 张图片，图片合计最大 40 MiB |

- 图片会缩放到最多 0.8 百万像素，每张最多约 250 个输入 token，小图更少。图片 token 计入 `usage.prompt_tokens`，按输入单价计费。
- 图片计入 131,072 token 的上下文。
- 含图片的请求不享受提示缓存折扣和加速；对话中一旦带入图片，此后每一轮都按完整输入处理和计费。长对话/Agent 场景尽量不要在历史里反复携带截图。

### 发送图片（base64）

**curl。** 把本地文件编码后放进 data URL：

```bash
IMG=$(base64 -w0 chart.png)   # macOS：IMG=$(base64 -i chart.png | tr -d '\n')
curl https://developer.amd.com.cn/radeon/api/v1/chat/completions \
  -H "Authorization: Bearer $RADEON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Inkling-2-Mini",
    "messages": [{"role": "user", "content": [
      {"type": "text", "text": "这张图表说明了什么？"},
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,'"$IMG"'"}}
    ]}]
  }'
```

图片较大时命令行可能过长，可以把 JSON 请求体写入文件，再用 `-d @body.json` 发送。

**Python（openai SDK）。** 读取文件、编码，再作为 data URL 发送：

```python
import base64, os
from openai import OpenAI

client = OpenAI(base_url="https://developer.amd.com.cn/radeon/api/v1",
                api_key=os.environ["RADEON_API_KEY"])

with open("invoice.jpg", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

resp = client.chat.completions.create(
    model="Inkling-2-Mini",
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "列出发票明细和总金额。"},
        {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{b64}"}},
    ]}],
)
print(resp.choices[0].message.content)
```

如果图片在网上，请自己下载后再编码，接口不会代为抓取链接：

```python
import requests
b64 = base64.b64encode(requests.get("https://example.com/photo.png", timeout=30).content).decode()
```

data URL 中的类型请与图片一致（`image/png`、`image/jpeg`、`image/webp` 等）。
