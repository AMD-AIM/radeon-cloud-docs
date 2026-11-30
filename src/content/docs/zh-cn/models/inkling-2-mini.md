---
title: Inkling-2-Mini
description: Thinking Machines 的 Inkling-2-Mini，运行在 AMD Radeon GPU 上。TBD（核对后补一句话简介）。
sidebar:
  order: 6
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>TBD（以 /v1/models 中的模型 ID 为准）</code></span>
</div>

## 模型简介

Inkling-2-Mini 是 Thinking Machines 发布的开放权重模型，这里运行在 AMD Radeon GPU 上。
TBD（依据官方模型卡补充简介）。

:::note[仅在中国站提供]
本模型的端点是 `https://developer.amd.com.cn/radeon/api/v1`，Radeon Cloud Global 不提供。
:::

## 在 Radeon Cloud 上

### 概览

| | |
|---|---|
| 上下文长度 | TBD token |
| 输入模态 | TBD |
| 流式输出 | TBD |
| 工具调用 | TBD |
| JSON 输出 | TBD `json_object` |
| 思考 | TBD（默认是否开启，以及如何关闭） |
| 上线日期 | TBD |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| TBD | TBD | TBD |

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)，包括**每个 API Key 最多 TBD 个并发请求**。
TBD（如有长提示规则请补充，否则删除本句）。

### 思考

TBD（不带思考参数时的行为；可用的 `reasoning_effort` 取值；哪个值能关闭思考；思考 token 数在哪个字段）。

### `messages`

TBD（`system` 消息的位置规则，以及是否接受 `developer`）。

### 图片输入

TBD（是否支持；不支持时图片请求返回的错误）。
