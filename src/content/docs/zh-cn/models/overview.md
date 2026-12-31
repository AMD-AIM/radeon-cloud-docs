---
title: 模型目录
description: Token Factory 里各模型支持的输入和返回的内容。
sidebar:
  label: 总览
  order: 1
---

每个模型一页，对应 `https://developer.amd.com.cn/radeon/api/v1` 上提供的模型。

当前有哪些模型以 [`GET /v1/models`](/radeon-cloud-docs/zh-cn/api/models/) 为准 ——
这里有页面并不代表该模型当前在线。除以下六个各走自己的端点外，其余都在 `/v1/chat/completions` 上应答：
[Qwen3-Embedding-8B](/radeon-cloud-docs/zh-cn/models/qwen3-embedding-8b/)（文本向量）、
[MinerU2.5-Pro](/radeon-cloud-docs/zh-cn/models/mineru2-5-pro/)（文档 OCR）、
[OmniVoice](/radeon-cloud-docs/zh-cn/models/omnivoice/)（语音合成），以及
[Clef](/radeon-cloud-docs/zh-cn/models/clef/)、[d3](/radeon-cloud-docs/zh-cn/models/d3/) 和
[d3-flash](/radeon-cloud-docs/zh-cn/models/d3-flash/)（决策）。

:::note[最后更新：2026-12-31]
模型换了推理引擎，行为就可能跟着变。

**新增：[ROCm-Handbook-27B](/radeon-cloud-docs/zh-cn/models/rocm-handbook-27b/)**（2026-12-24），AMD ROCm 中文问答模型，每次提问都要附上参考资料。

**新增：[Muse-Glimmer-1.5-30B](/radeon-cloud-docs/zh-cn/models/muse-glimmer-1-5-30b/)**（2026-12-24），Meta 的 30B 模型，100 万上下文，支持图片输入和工具调用，每次都会思考。

**新增：[Hy4.1-flash](/radeon-cloud-docs/zh-cn/models/hy4-1-flash/)**（2026-12-24），取代 Hy4-flash，老名字仍可调用。它不接受
`reasoning_effort: "low"`，所以通用档位只有 `medium`，见[用一套代码调用所有模型](#用一套代码调用所有模型)。

**新增：[Qwen3-Embedding-8B](/radeon-cloud-docs/zh-cn/models/qwen3-embedding-8b/)**（2026-12-16），文本向量模型，走 `/v1/embeddings`。

**新增：[Qwen3.8-Flash-Next](/radeon-cloud-docs/zh-cn/models/qwen3-8-flash-next/)**（2026-11-29），速度快的纯文本模型，默认开启思考。

**新增：[Gemma-4-31B-IT](/radeon-cloud-docs/zh-cn/models/gemma-4-31b-it/)。** 下面各表也补上了
[MiniCPM-V-4.7-1B](/radeon-cloud-docs/zh-cn/models/minicpm-v4-7-1b/) 和
[MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/zh-cn/models/minicpm-v4-7-35b-a3b/)。

**MiniCPM5-1B 已不再对外提供**，其说明页已移除。
同体量级由 [MiniCPM5-2B](/radeon-cloud-docs/zh-cn/models/minicpm5-2b/) 提供。
:::

:::caution[d3 和 d3-flash 已于北京时间 2027-01-01 00:00 下线]
这两个模型已停止提供，请求会返回 HTTP 400 错误（`model_not_found`，"Decision model not found: d3"）；它们的说明页和下面各表里的对应行保留备查，并标注「（已下线）」。同一接口 `POST /v1/systemone` 上可改用
[Clef](/radeon-cloud-docs/zh-cn/models/clef/)：把 `model` 改为 `Clef`，同样支持 `choice`、`noul`、`score` 三种问题，但部分字段写法不同（如 `noul` 的问题写法、`score` 最多 10 级），请对照 Clef 页面调整。Clef 不接受视频；`state` 超过 16,384 token 时会被截断，而不是拒绝。
:::

:::caution[Inkling-2-Mini 已于 2026-12-12 00:00（北京时间）下线]
该模型已停止提供，请求会返回 HTTP 400 错误（"Requested model Inkling-2-Mini not supported"）；它的说明页和下面各表里的对应行保留备查，并标注「（已下线）」。请改用
[Qwen4-35B-A3B](/radeon-cloud-docs/zh-cn/models/qwen4-35b-a3b/)（支持思考、工具调用、长上下文和图片输入），只需看图理解的也可改用 [MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/zh-cn/models/minicpm-v4-7-35b-a3b/)；把 `model` 改为对应模型名即可。
:::

:::caution[DeepSeek-V4-Flash-Vision-Exp 已于 2026-10-25 下线]
该模型已停止提供。它的[说明页](/radeon-cloud-docs/zh-cn/models/deepseek-v4-flash-vision-exp/)和下面各表里的对应行保留备查，
并标注「（已下线）」。要发图片请改用
[DeepSeek-V4.1-Flash](/radeon-cloud-docs/zh-cn/models/deepseek-v4-1-flash/)，或「图片输入」表里的其他模型。
:::

## 模型 ID 与卡片标题

`model` 字段要填模型 ID，一字不差。可以从 Token Factory 模型卡片上的 **Model** 一栏复制，
也可以读 [`GET /v1/models`](/radeon-cloud-docs/zh-cn/api/models/) 里的 `id`。
卡片标题和 `name` 字段可能与 ID 不同，都不能代替 ID 使用，除非 `GET /v1/models` 把它们列在该模型的
`aliases` 里：

| 模型 ID（调用时填这个） | 卡片标题 | `/v1/models` 里的 `name` |
|---|---|---|
| `DeepSeek-V4-Flash` | DeepSeek-V4-Flash-0731 | DeepSeek-V4-Flash |
| `DeepSeek-V4.1-Flash` | DeepSeek-V4.1-Flash-1214 | DeepSeek-V4.1-Flash |
| `Gemma-4-31B-IT` | Gemma-4-31B-IT | Gemma 4 31B |
| `Muse-Glimmer-1.5-30B` | Muse-Glimmer-1.5-30B | Muse Glimmer 1.5 30B |

其余模型的 ID、卡片标题和 `name` 都相同。

目前有两个别名可用：`DeepSeek-V4.1-Flash-1214` 对应 `DeepSeek-V4.1-Flash`，`Hy4-flash` 对应 `Hy4.1-flash`。

## 规格

**默认思考** 指请求里没要求思考时模型也会思考，见[思考模式](#思考模式)。

| 模型 | 上下文 | 图像输入 | 默认思考 |
|---|---|:---:|:---:|
| [DeepSeek-V4-Flash](/radeon-cloud-docs/zh-cn/models/deepseek-v4-flash/) | 1,048,576 | ❌ | ❌ |
| [DeepSeek-V4-Flash-Vision-Exp](/radeon-cloud-docs/zh-cn/models/deepseek-v4-flash-vision-exp/)（已下线） | 1,048,576 | ✅ | ❌ |
| [DeepSeek-V4.1-Flash](/radeon-cloud-docs/zh-cn/models/deepseek-v4-1-flash/) | 1,048,576 | ✅ | ❌ |
| [Qwen3.8-27B](/radeon-cloud-docs/zh-cn/models/qwen3-8-27b/) | 262,144 | ✅ | ✅ |
| [ROCm-Handbook-27B](/radeon-cloud-docs/zh-cn/models/rocm-handbook-27b/) | 262,144 | ✅ | ❌ |
| [Qwen4-35B-A3B](/radeon-cloud-docs/zh-cn/models/qwen4-35b-a3b/) | 1,048,576 | ✅ | ✅ |
| [Qwen3.8-Flash-Next](/radeon-cloud-docs/zh-cn/models/qwen3-8-flash-next/) | 262,144 | ❌ | ✅ |
| [Inkling-2-Mini](/radeon-cloud-docs/zh-cn/models/inkling-2-mini/)（已下线） | 131,072 | ✅ | ✅ |
| [GLM-5.3-Flash](/radeon-cloud-docs/zh-cn/models/glm-5-3-flash/) | 262,144 | ❌ | ✅ |
| [MiMo-V2.6-Flash](/radeon-cloud-docs/zh-cn/models/mimo-v2-6-flash/) | 1,048,576 | ✅ | ✅ |
| [MiniCPM5-2B](/radeon-cloud-docs/zh-cn/models/minicpm5-2b/) | 131,072 | ❌ | ❌ |
| [MiniCPM-V-4.7-1B](/radeon-cloud-docs/zh-cn/models/minicpm-v4-7-1b/) | 262,144 | ✅ | ❌ |
| [MiniCPM-V-4.7-35B-A3B](/radeon-cloud-docs/zh-cn/models/minicpm-v4-7-35b-a3b/) | 262,144 | ✅ | ❌ |
| [Gemma-4-31B-IT](/radeon-cloud-docs/zh-cn/models/gemma-4-31b-it/) | 262,144 | ✅ | ❌ |
| [Hy4.1-flash](/radeon-cloud-docs/zh-cn/models/hy4-1-flash/) | 1,048,320 | ✅ | ✅ |
| [Muse-Glimmer-1.5-30B](/radeon-cloud-docs/zh-cn/models/muse-glimmer-1-5-30b/) | 1,048,576 | ✅ | ✅ |

以下六个模型不在此表，下面的参数对它们不适用：

| 模型 | 端点 | 输入 | 返回 | 计费单位 |
|---|---|---|---|---|
| [Qwen3-Embedding-8B](/radeon-cloud-docs/zh-cn/models/qwen3-embedding-8b/) | `POST /v1/embeddings` | 文本，每次最多 256 条 | 每条文本一个向量 | 输入 token |
| [MinerU2.5-Pro](/radeon-cloud-docs/zh-cn/models/mineru2-5-pro/) | `POST /v1/ocr` | PDF 或图片 | Markdown | 页 |
| [OmniVoice](/radeon-cloud-docs/zh-cn/models/omnivoice/) | `POST /v1/audio/speech` | 文本，最多 4,096 个字符 | 音频文件 | 输入字符 |
| [Clef](/radeon-cloud-docs/zh-cn/models/clef/) | `POST /v1/systemone` | 情境、可选图片、带类型的问题 | 每个答案的概率 | 输入 token |
| [d3](/radeon-cloud-docs/zh-cn/models/d3/)（已下线） | `POST /v1/systemone` | 情境、可选图片和视频、带类型的问题 | 每个答案的概率 | 输入 token |
| [d3-flash](/radeon-cloud-docs/zh-cn/models/d3-flash/)（已下线） | `POST /v1/systemone` | 情境、可选图片和视频、带类型的问题 | 每个答案的概率 | 输入 token |

## 用量单价

Token Factory 的用量以 pts 计量。pts 不是钱，也和积分无关，见[用量和配额](/radeon-cloud-docs/zh-cn/api/usage/)。
单价除注明外，单位都是每百万 token 多少 pts。单价可能调整，以模型卡片上的当前值为准。

| 模型 | 输入 | 输出 | 缓存命中 |
|---|---:|---:|---:|
| DeepSeek-V4-Flash | 0.14 | 0.28 | 0.0028 |
| DeepSeek-V4-Flash-Vision-Exp（已下线） | 0.14 | 0.28 | 0.0028 |
| DeepSeek-V4.1-Flash | 0.28 | 0.56 | 0.0056 |
| Qwen3.8-27B | 0.035 | 0.07 | 0.0007 |
| ROCm-Handbook-27B | 0.035 | 0.07 | 0.0007 |
| Qwen4-35B-A3B | 0.035 | 0.07 | 0.0007 |
| Qwen3.8-Flash-Next | 0.03666 | 0.07333 | 0.00073 |
| Inkling-2-Mini（已下线） | 0.035 | 0.07 | 0.0007 |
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
| d3（已下线） | 0.035 | — | — |
| d3-flash（已下线） | 0.035 | — | — |
| OmniVoice | 每百万字符 0.035 | — | — |
| MinerU2.5-Pro | 每页 0.001 | — | — |

卡片上有三处和实际计费不一致：

- Clef、d3、d3-flash 和 OmniVoice 的卡片上还显示了 **Cache read** 单价，但这几个模型不按缓存命中计费。
- OmniVoice 卡片上的输入单价标的是每百万 token，实际按每百万输入字符计费。
- MinerU2.5-Pro 的卡片上没有单价，实际按处理的页数计费。

## `reasoning_effort` 支持的取值

各模型接受的档位不一样，按下表取值：

| 模型 | 支持的取值 |
|---|---|
| DeepSeek-V4-Flash | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| DeepSeek-V4-Flash-Vision-Exp（已下线） | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| DeepSeek-V4.1-Flash | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Qwen3.8-27B | `low` `medium` `xhigh` |
| ROCm-Handbook-27B | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Qwen4-35B-A3B | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Qwen3.8-Flash-Next | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Inkling-2-Mini（已下线） | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| GLM-5.3-Flash | `low` `medium` `high` |
| MiMo-V2.6-Flash | `none` `minimal` `low` `medium` `high` `xhigh` `max` |
| Hy4.1-flash | `none` `medium` `high` `xhigh` `max` |
| Muse-Glimmer-1.5-30B | `none` `minimal` `low` `medium` `high` `xhigh` `max` |

这个参数可以整个不传。MiniCPM5-2B 不返回分离的思考内容，`reasoning_effort` 对它不适用。

MiMo-V2.6-Flash 接受所有取值，但不会按取值调整：2026-10-19 的测试中，包括 `none` 在内的每个取值，返回的都是同样简短的 `reasoning`。它的思考无法关闭。

ROCm-Handbook-27B 也接受所有取值，但都不起作用，它不思考。

Muse-Glimmer-1.5-30B 也接受所有取值，思考同样无法关闭：`none` 和 `minimal` 与 `low` 同档，是最短的一档。

MiniCPM-V-4.7-1B、MiniCPM-V-4.7-35B-A3B 和 Gemma-4-31B-IT 用
`chat_template_kwargs: {"enable_thinking": true}` 开启思考。它们如何处理 `reasoning_effort` 尚未验证。

:::caution[`high` 在 Qwen3.8-27B 上是 400]
`high` 是多数 OpenAI 兼容客户端表达「多想一会儿」时发的值，也恰恰是唯一一个
DeepSeek 系列都收、而 [Qwen3.8-27B](/radeon-cloud-docs/zh-cn/models/qwen3-8-27b/) **拒收**的值：

```
Unexpected reasoning effort high. Supported types are xhigh (default), medium, and low.
```

那个模型的顶层档位叫 `xhigh`，`minimal` 和 `max` 同样被它拒绝。
:::

:::caution[`xhigh` 在 GLM-5.3-Flash 上是 422]
[GLM-5.3-Flash](/radeon-cloud-docs/zh-cn/models/glm-5-3-flash/) 和 Qwen3.8-27B 恰好相反，
只收 OpenAI 那三个值：

```
reasoning_effort: unknown variant `xhigh`, expected one of `low`, `medium`, `high`
```

所以「多想一会儿」的两个写法在本平台是互斥的：`xhigh` 在 GLM-5.3-Flash 上失败，
`high` 在 Qwen3.8-27B 上失败。**没有任何一个值能同时命中两边的最高档。**
注意状态码也不同——GLM-5.3-Flash 返回 **422**（值在反序列化阶段就被拒），
Qwen3.8-27B 返回的是校验器报的 **400**。
:::

:::caution[`low` 在 Hy4.1-flash 上是 400]
[Hy4.1-flash](/radeon-cloud-docs/zh-cn/models/hy4-1-flash/) 的 chat template 只有两种模式：关闭和 `high`。
`none` 关闭思考，`medium` 及以上开启；`minimal` 和 `low` 被拒绝：

```
reasoning_effort error : low, should be no_think/high
```

API 不接受 `no_think`，请传 `none`。
:::

:::tip[一套代码打所有思考模型，就用 `medium`]
这是上表所有模型都接受的唯一取值。最高档的名字不通用——Qwen3.8-27B 用 `xhigh`，
GLM-5.3-Flash 用 `high`，DeepSeek 系列 `xhigh`、`max`、`high` 都收，彼此不能互换。要按模型选值时，读
[`GET /v1/models`](/radeon-cloud-docs/zh-cn/api/models/) 确认当前发布的是哪几个模型，再对照上表。
:::

## 思考模式

| 模型 | 请求里不带思考参数时 | 顶层 `reasoning_tokens` |
|---|:---:|:---:|
| DeepSeek-V4-Flash | 不思考 | ✅ |
| DeepSeek-V4-Flash-Vision-Exp（已下线） | 不思考 | ✅ |
| DeepSeek-V4.1-Flash | 不思考 | ✅ |
| Qwen3.8-27B | **照样思考** | ❌ |
| ROCm-Handbook-27B | 不思考 | ✅ |
| Qwen4-35B-A3B | **照样思考** | ✅ |
| Qwen3.8-Flash-Next | **照样思考** | ❌ |
| Inkling-2-Mini（已下线） | **照样思考** | ❌ |
| GLM-5.3-Flash | **照样思考** | ❌ |
| MiMo-V2.6-Flash | **照样思考** | ❌ |
| MiniCPM5-2B | 不思考 | ❌ |
| MiniCPM-V-4.7-1B | 不思考 | 未验证 |
| MiniCPM-V-4.7-35B-A3B | 不思考 | 未验证 |
| Gemma-4-31B-IT | 不思考 | 未验证 |
| Hy4.1-flash | **照样思考** | ✅ |
| Muse-Glimmer-1.5-30B | **照样思考** | ✅ |

Qwen3.8-27B 的用量字段是在它更早的 vLLM 部署上测得的。

思考文本从 `choices[0].message.reasoning` 读。MiniCPM5-2B 和 ROCm-Handbook-27B 直接给答案，
该字段为空、`reasoning_tokens` 为 `0`，答案从 `content` 读。

token 数用 **`usage.completion_tokens_details.reasoning_tokens`**，有两个例外：
[Qwen3.8-27B](/radeon-cloud-docs/zh-cn/models/qwen3-8-27b/) 在更早的部署上完全不返回
`completion_tokens_details` 对象；[MiMo-V2.6-Flash](/radeon-cloud-docs/zh-cn/models/mimo-v2-6-flash/)
即使思考了也在这里报 `0`。所以它们的思考 token 无法与其余输出分开统计，
但仍然计入 `usage.completion_tokens`，也仍然计费。Muse-Glimmer-1.5-30B 只有在传
`reasoning_effort: "none"` 且非流式时报 `0`，要看准确数字请传 `low`。

:::caution[Qwen3.8-27B 和 GLM-5.3-Flash 默认就在思考，而且思考要花 `max_tokens`]
Qwen3.8-27B 上，不带 `reasoning_effort` 的请求照样思考，
而思考和正文共用同一份 `max_tokens` 预算。对非思考模型够用的预算，换到这里可能返回空 `content`。
要么调大 `max_tokens`，要么传 `reasoning_effort: "low"`。
:::

## 编写 `messages`

| 模型 | `system` 消息 | 角色名 |
|---|---|---|
| DeepSeek-V4-Flash | 位置任意，可多条 | `system` 或 `developer` |
| DeepSeek-V4-Flash-Vision-Exp（已下线） | 位置任意，可多条 | `system` 或 `developer` |
| DeepSeek-V4.1-Flash | 位置任意，可多条 | `system` 或 `developer` |
| Qwen3.8-27B | **可省略；如提供，最多一条且必须在首位** | `system` |
| ROCm-Handbook-27B | **可省略；如提供，最多一条且必须在首位** | `system` |
| Qwen4-35B-A3B | 位置任意，可多条 | `system` 或 `developer` |
| Qwen3.8-Flash-Next | 位置任意，可多条 | `system` 或 `developer` |
| Inkling-2-Mini（已下线） | 位置任意，可多条 | `system` 或 `developer` |
| GLM-5.3-Flash | 位置任意，可多条 | `system` |
| MiMo-V2.6-Flash | 位置任意，可多条 | `system` 或 `developer` |
| MiniCPM5-2B | 位置任意，可多条 | `system` |
| MiniCPM-V-4.7-1B | **可省略；如提供，最多一条且必须在首位** | `system` |
| MiniCPM-V-4.7-35B-A3B | **可省略；如提供，最多一条且必须在首位** | `system` |
| Gemma-4-31B-IT | 一条，放在首位；其他位置未验证 | `system` |
| Hy4.1-flash | 位置任意，可多条 | `system` 或 `developer` |
| Muse-Glimmer-1.5-30B | 位置任意，可多条 | `system` 或 `developer` |

三个 DeepSeek 模型、MiMo-V2.6-Flash、Qwen3.8-Flash-Next、Inkling-2-Mini、Hy4.1-flash 和 Muse-Glimmer-1.5-30B 把 `developer` 当作 `system` 的别名接受。
Qwen3.8-27B 和 ROCm-Handbook-27B 报 `Unexpected message role.`，GLM-5.3-Flash 和
MiniCPM5-2B 报反序列化错误，并指出是第几条消息：

```
Failed to deserialize the JSON body into the target type: messages[0]: unknown role: developer
```

MiniCPM-V-4.7 两个模型和 Gemma-4-31B-IT 尚未验证 `developer` 角色。
较新的 OpenAI SDK 会发 `developer` 代替 `system`，如果你用的是这种，请改回。

Qwen3.8-27B、ROCm-Handbook-27B 和 MiniCPM-V-4.7 两个模型的限制来自它们自带的 Jinja chat template，不是网关加的规则。
违规时报 `System message must be at the beginning.`

**所有模型都能接受的写法**：一条 `system` 消息、放在数组下标 `0`、角色名写 `system`。

## 结构化输出与工具

每个对话模型都支持：

- `response_format: {"type": "json_object"}`
- `tools` + `tool_choice` 的函数调用

`parallel_tool_calls` 参数各模型都接受，但一轮返回多个 `tool_calls` 属于模型自主行为，
不要在设计上依赖它。

:::caution[Hy4.1-flash 和 Muse-Glimmer-1.5-30B 的 `tool_choice` 不能强制调用]
[Hy4.1-flash](/radeon-cloud-docs/zh-cn/models/hy4-1-flash/) 和
[Muse-Glimmer-1.5-30B](/radeon-cloud-docs/zh-cn/models/muse-glimmer-1-5-30b/) 接受 `tool_choice: "required"` 和指定函数，
但不强制执行：它们可能直接用文字回答，没有 `tool_calls`。
:::

## 图片输入

以下对话模型收图，`content` 数组里放 `image_url` 内容块即可：

| 模型 | 图片用量报在哪里 |
|---|---|
| DeepSeek-V4-Flash-Vision-Exp（已下线） | `usage.prompt_tokens_details.image_tokens`，示例值 115 |
| DeepSeek-V4.1-Flash | `usage.prompt_tokens_details.image_tokens`，示例值 202 |
| Qwen3.8-27B | `usage.prompt_tokens_details.multimodal_tokens.image`，示例值 72，测于更早的部署 |
| ROCm-Handbook-27B | `usage.prompt_tokens_details.image_tokens`，1024×1024 的图计 1,024 |
| MiMo-V2.6-Flash | `usage.prompt_tokens_details.image_tokens` |
| MiniCPM-V-4.7-1B | `usage.prompt_tokens_details.image_tokens` |
| MiniCPM-V-4.7-35B-A3B | `usage.prompt_tokens_details.image_tokens` |
| Gemma-4-31B-IT | 未验证 |
| Inkling-2-Mini（已下线） | 计入 `usage.prompt_tokens`，每张最多约 250 |
| Hy4.1-flash | `usage.prompt_tokens_details.image_tokens`，示例值 72 |
| Muse-Glimmer-1.5-30B | `usage.prompt_tokens_details.image_tokens`，1024×1024 的图计 1,369 |

:::caution[Qwen3.8-27B 的图片计数多嵌了一层]
在更早的部署上，Qwen3.8-27B 报的是 `prompt_tokens_details.multimodal_tokens.image`，
而不是 `prompt_tokens_details.image_tokens`。跨模型统计图片用量的代码两种都要读。
:::

```json
{
  "model": "DeepSeek-V4.1-Flash",
  "messages": [{
    "role": "user",
    "content": [
      { "type": "image_url", "image_url": { "url": "data:image/png;base64,iVBORw0KGgo..." } },
      { "type": "text", "text": "这张图里写了什么？" }
    ]
  }]
}
```

要发图请先确认目标模型在上表里——其余对话模型是纯文本的。要从 PDF 或扫描件里取文字，用
[MinerU2.5-Pro](/radeon-cloud-docs/zh-cn/models/mineru2-5-pro/)：返回 Markdown，按页计费。

## 用一套代码调用所有模型

所有对话模型都接受的写法：

- 一条 `system` 消息，放在下标 `0`，角色名写 `system`
- `reasoning_effort` 用 `medium`，或者整个不传（**别用 `low`**，Hy4.1-flash 会 400；**别用 `high`**，Qwen3.8-27B 会 400；
  **也别用 `xhigh`**，GLM-5.3-Flash 会 422）
- 思考文本从 `choices[0].message.reasoning` 读
- 思考 token 数从 `usage.completion_tokens_details.reasoning_tokens` 读（Qwen3.8-27B 在更早的部署上不给，MiMo-V2.6-Flash 报 `0`）
- 要 JSON 用 `response_format: {"type": "json_object"}`
- `content` 只放文本；要发图先确认模型支持，并注意 Qwen3.8-27B 的计量字段可能不同
- `max_tokens` 按目标模型的窗口算，从 131,072 到 1,048,576 差了 8 倍

## 所有模型的共同点

| | |
|---|---|
| 接受的参数 | `temperature` `max_tokens` `top_p` `stream` `response_format` `tools` `tool_choice` `parallel_tool_calls` `reasoning_effort` |
| 原样转发 | `chat_template_kwargs` |
| 会被静默丢弃 | `stop` `seed` `logit_bias` `logprobs` `top_logprobs` `top_k` `min_p` `repetition_penalty` |
| 开启思考的写法 | `reasoning_effort`（或等价的 `reasoning.effort`）；MiniCPM-V-4.7 两个模型和 Gemma-4-31B-IT 用 `chat_template_kwargs.enable_thinking` |
| 上报的分词器 | `GPT` |
| 稳定性 | `experimental` |

其他参数会在请求到达推理后端之前被剔除——不报错，也不生效。确实需要这些参数，
请自己部署[模型服务](/radeon-cloud-docs/zh-cn/api/model-services/)，它会把请求体原样透传给
vLLM 或 SGLang。
