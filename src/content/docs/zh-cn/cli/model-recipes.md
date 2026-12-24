---
title: Model Recipes 模型部署
description: 选择已有实例或托管部署，预检 Qwen4 和 Qwen3.8 配方并验证推理结果。
---

先按 [RCC 终端快速入门](/radeon-cloud-docs/zh-cn/cli/quickstart/) 登录，运行 `rcc ps`。如果已经有可访问的开发实例，先看第一种方式。如果没有实例，直接使用第二种方式。

## Model Recipes 交互预览

选择模型后可切换启动命令、参数预检、查询目录和完整配方。页面只生成命令，运行启动命令会消耗积分。

[全屏打开模型配方与命令生成器 ↗](/radeon-cloud-docs/recipes/)

<iframe title="Model Recipes 交互预览" src="/radeon-cloud-docs/recipes/" width="100%" height="740" loading="lazy" allow="clipboard-write" style="border:0;border-radius:12px"></iframe>

## 在已有实例中运行

先在控制台核对当前实例的镜像版本或摘要、GPU 卡数、可用显存、权重版本和挂载目录。镜像只有标签、没有可核对的摘要时，不能确认它与配方完全一致。这里需要手动核对。`rcc serve --dry-run` 用于查询托管配方，无法验证实例里的依赖。

使用 `rcc instance ssh` 进入已配置 SSH 的实例。在实例终端里运行以下检查。

```bash
rocm-smi
command -v vllm
command -v strata
```

只需要检查准备使用的引擎。找到命令后，还要核对它的版本及权重格式。不要覆盖实例上正在运行的服务。

**vLLM 示例**　如果实例已有兼容的 vLLM 和完整的 Qwen2.5 权重，将路径替换为实际目录，再启动一个只监听本机的服务。

```bash
vllm serve /models/Qwen2.5-0.5B-Instruct --tensor-parallel-size 1 --host 127.0.0.1 --port 8000
```

另开一个实例终端，执行 `curl -fsS http://127.0.0.1:8000/v1/models`，确认返回模型 ID。要从本地访问，请使用[隧道](/radeon-cloud-docs/zh-cn/guides/tunnel/)。在启动终端按 Ctrl+C 停止服务。

**Strata**　Qwen4 需要匹配的 stage 和 DF2 pack，Qwen3.8 需要 MTP 和专用 pack。在提供 `strata` 的镜像里先运行 `strata --help`，按该镜像配套的启动脚本和配置运行。缺少配套文件时停止操作，避免直接套用托管参数。下表只覆盖托管方式。

## 用 RCC 创建托管服务

RCC 1.4.0 默认使用 V2。先执行 `rcc serve list`，以当前账号实际返回的配方为准。以下两款预设在 Global 测试站的 HF 单卡环境验证过短对话，其他站点的可用性取决于目录和权限。

| 模型 | 引擎与量化 | 调用时的模型 ID |
| --- | --- | --- |
| Qwen4-35B-A3B | Strata · UD-Q4_K_XL | `Qwen4-35B-A3B` |
| Qwen3.8-Flash-Next | Strata · IQ3_XXS | `Qwen3.8-Flash-Next-IQ3_XXS` |

### 先预检

```bash
rcc serve Qwen4-35B-A3B --engine strata --dry-run
rcc serve Qwen3.8-Flash-Next --engine strata --dry-run
```

预检不创建实例。检查输出中的模型、引擎和资源模板。若提示组合不受支持，去掉未声明的参数。两款预设均使用 INT8 KV 缓存，不需要指定 TP 或 EP。

### 只启动一款

下面的命令会申请 GPU 并消耗积分。确认没有需要保留的当前实例，再执行所选模型的命令。

| 部署目标 | 命令 |
| --- | --- |
| Qwen4 默认配置 | `rcc serve Qwen4-35B-A3B` |
| Qwen3.8 默认配置 | `rcc serve Qwen3.8-Flash-Next` |
| 固定 Qwen4 的 Strata 配方 | `rcc serve strata-qwen4-35b-a3b-ud-q4-k-xl` |
| 固定 Qwen3.8 的 Strata 配方 | `rcc serve strata-qwen38-flash-next-iq3-xxs` |

### 验证服务并释放资源

```bash
rcc serve status --until-ready --interval 5 --timeout 600
rcc serve probe
```

等到 `ready` 后再执行探测。确认模型列表和实际推理均成功。超时只会停止等待，实例可能仍在计费。使用 `rcc serve logs`、`rcc events` 和 `rcc serve history --limit 5` 排查。保存需要的数据，用 `rcc ps` 核对实例后，只有确认要释放时才运行 `rcc instance delete --yes`。最后再次执行 `rcc ps` 确认已释放。
