---
title: Qwen4-35B-A3B-Radeon（预览）
description: "预览：运行在 AMD Radeon W7900D 上、价格更低的 Qwen4-35B-A3B 系列模型。"
sidebar:
  order: 8
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>Qwen4-35B-A3B-Radeon</code></span>
</div>

:::caution[预览]
本模型处于预览阶段：行为和限制可能还会调整，也可能因更新暂时下线。生产使用请优先选择 [Qwen4-35B-A3B](/radeon-cloud-docs/zh-cn/models/qwen4-35b-a3b/)。
:::

## 模型简介

Qwen4-35B-A3B-Radeon 与 Qwen4-35B-A3B 属于同一模型系列，由 Radeon Cloud 部署在 AMD Radeon W7900D 上，价格更低。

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
| 上下文长度 | 131,072 token（128K） |
| 最大输出 | TBD（计划 32,768 token） |
| 输入模态 | TBD（计划仅文本） |
| 流式输出 | TBD |
| 工具调用 | ✅ |
| JSON 输出 | ❌ 暂不支持 |
| 思考 | TBD（计划默认开启，可关闭） |

### 用量费率

单位为每百万 token 的 pts。参见[用量与额度](/radeon-cloud-docs/zh-cn/api/usage/)。

| 输入 | 缓存读取 | 输出 |
|---:|---:|---:|
| TBD（0.018） | TBD（0.00037） | TBD（0.037） |

### 限制

适用通常的[速率限制](/radeon-cloud-docs/zh-cn/api/rate-limits/)。TBD（如有本模型的专门规则）。

### 思考

默认开启思考（TBD：线上确认）。关闭思考可发 `reasoning_effort: "none"`，或 `chat_template_kwargs: {"enable_thinking": false}`。

`reasoning_effort` 只接受网关支持的取值：`none` `minimal` `low` `medium` `high` `xhigh` `max`，其他取值会在到达模型前返回 `400`。
