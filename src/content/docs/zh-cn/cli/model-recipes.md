---
title: Model Recipes 模型部署
description: 在 Radeon PRO W7900D 上用 RCC 部署 Qwen4、Qwen3.8 或 MiniCPM-V，检查引擎参数并验证服务。
---

要运行文本对话，可以选择 **Qwen4-35B-A3B** 或 **Qwen3.8-Flash-Next**，两者都使用 Strata。要让模型根据图片回答问题，选择 **MiniCPM-V-4.6**，页面会切换到 vLLM。

在本机运行 `rcc serve` 可以申请 GPU 并启动托管服务。如果已经有开发实例，直接跳到[在已有实例中运行](#在已有实例中运行)，避免重复申请资源。

## 部署前准备

1. 按照 [RCC 终端快速入门](/radeon-cloud-docs/zh-cn/cli/quickstart/) 登录目标站点。RCC 1.4.0 默认使用 V2。
2. 运行 `rcc doctor` 检查环境，用 `rcc ps` 确认当前实例，再用 `rcc serve list` 查看账号可用的配方。
3. 核对资源模板。这里展示的是 Global 测试站的单卡配置，使用一张 **AMD Radeon PRO W7900D**，配备 48 GB 显存和 55 GiB 系统内存。其他站点的库存和权限可能不同。

## 启动托管服务

选择模型后，先复制「参数预检」命令到本机终端执行。确认模型、引擎和资源模板符合预期后，再执行「启动命令」。**预检不创建实例，执行启动命令会消耗积分。**

<iframe data-recipes="true" title="模型配方与 RCC 命令生成器" src="/radeon-cloud-docs/recipes/" width="100%" height="740" allow="clipboard-write" style="border:0;display:block"></iframe>

[在独立页面打开命令生成器 ↗](/radeon-cloud-docs/recipes/)

## 如何选择参数

「启动命令」按模型名请求站点默认配置。「完整配方」固定配方 ID 和版本，并用 `--no-wait` 提交后立即返回。两者任选其一。要复现参数预检的配置，请选「完整配方」。

### Strata 文本对话

Qwen4 使用 UD-Q4_K_XL 量化，Qwen3.8 使用 IQ3_XXS。两款配方都使用 INT8 KV 缓存，由引擎管理并行方式，无需额外指定 TP 或 EP。`--max-model-len 262144` 是启动时设置的上下文上限。Global 测试站验证了短对话，长上下文负载仍需单独测试。

调用 API 时，Qwen4 使用 `Qwen4-35B-A3B`，Qwen3.8 使用 `Qwen3.8-Flash-Next-IQ3_XXS`。请以服务返回的模型列表为准。

### vLLM 视觉问答

MiniCPM-V 使用单卡张量并行（`--tp 1`）。`--max-num-seqs 64` 限制每轮调度的序列数，实际能同时处理的请求数还取决于图片大小和文本长度。`--gpu-memory-utilization 0.9` 将引擎显存预算设为总显存的 90%。首次验证时，先用一张图片和一个简短问题测试 `minicpm-v`。

## 验证服务并释放资源

```bash
rcc serve status --until-ready --interval 5 --timeout 600
rcc serve probe
```

等到 `ready` 后再执行探测。确认模型列表和实际推理均成功。超时只会停止等待，实例可能仍在计费。使用 `rcc serve logs`、`rcc events` 和 `rcc serve history --limit 5` 排查。保存需要的数据，用 `rcc ps` 核对实例后，只有确认要释放时才运行 `rcc instance delete --yes`。最后再次执行 `rcc ps` 确认已释放。

## 在已有实例中运行

先在控制台核对当前实例的镜像版本或摘要、GPU 卡数、可用显存、权重版本和挂载目录。镜像只有标签、没有可核对的摘要时，不能确认它与配方完全一致。这里需要手动核对。`rcc serve --dry-run` 用于查询托管配方，无法验证实例里的依赖。

使用 `rcc instance ssh` 进入已配置 SSH 的实例。在实例终端里运行以下检查。

```bash
rocm-smi
command -v vllm
command -v strata
```

只需要检查准备使用的引擎。找到命令后，还要核对它的版本及权重格式。不要覆盖实例上正在运行的服务。

**vLLM 示例**　如果实例已有兼容的 vLLM 和完整的 MiniCPM-V-4.6 权重，将路径替换为实际目录，再启动一个只监听本机的服务。

```bash
vllm serve /models/MiniCPM-V-4.6 --tensor-parallel-size 1 --host 127.0.0.1 --port 8000
```

另开一个实例终端，执行 `curl -fsS http://127.0.0.1:8000/v1/models`，确认返回模型 ID。要从本地访问，请使用[隧道](/radeon-cloud-docs/zh-cn/guides/tunnel/)。在启动终端按 Ctrl+C 停止服务。

**Strata**　Qwen4 需要匹配的 stage 和 DF2 pack，Qwen3.8 需要 MTP 和专用 pack。在提供 `strata` 的镜像里先运行 `strata --help`，按该镜像配套的启动脚本和配置运行。缺少配套文件时停止操作，避免直接套用托管参数。
