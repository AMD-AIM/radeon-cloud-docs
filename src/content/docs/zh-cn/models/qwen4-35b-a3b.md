---
title: Qwen4-35B-A3B
description: "运行在 AMD Instinct MI300X 上的 Qwen4-35B-A3B：超长上下文（100 万 token）和图片输入。"
sidebar:
  order: 7
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen4-35B-A3B</code></span>
</div>

## 模型简介

Qwen4-35B-A3B 是 Qwen 的 MoE 模型（总参数 35B，激活约 3B），这里运行在 AMD Instinct MI300X 上。

:::note[两个 Qwen4-35B-A3B 怎么选？]
Token Factory 上有同一系列的两个模型，按需求选择：

| | `Qwen4-35B-A3B` | `Qwen4-35B-A3B-Radeon`（预览） |
|---|---|---|
| 运行硬件 | AMD Instinct MI300X | AMD Radeon W7900D |
| 上下文 | 1,048,576 token | 131,072 token（128K） |
| 输入 | 文本 + 图片 | TBD（计划仅文本） |
| 工具调用 / JSON 模式 | TBD | 支持工具调用 / 暂不支持 JSON 模式 |
| 价格（输入 / 缓存读取 / 输出，每百万 token 的 pts） | 0.035 / 0.0007 / 0.07 | TBD（计划 0.018 / 0.00037 / 0.037） |

需要超长上下文、图片或 JSON 模式时选 `Qwen4-35B-A3B`；预览结束后，低成本的纯文本对话可选 `Qwen4-35B-A3B-Radeon`。
:::

:::note[仅在中国站提供]
本模型的端点是 `https://developer.amd.com.cn/radeon/api/v1`，Radeon Cloud Global 不提供。
:::

## 在 Radeon Cloud 上

### 概览

| | |
|---|---|
| 上下文长度 | 1,048,576 token |
| 最大输出 | TBD |
| 输入模态 | 文本 + **图片** |
| 流式输出 | TBD |
| 工具调用 | TBD |
| JSON 输出 | TBD |
| 思考 | TBD |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| 0.035 | 0.0007 | 0.07 |

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)。TBD（如有本模型的专门规则）。

### 思考

TBD（默认行为、可用的 `reasoning_effort` 取值、如何关闭）。

### 图片输入

TBD（如何发送图片、限制、用量所在字段）。
