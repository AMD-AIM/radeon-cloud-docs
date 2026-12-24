---
title: Model Recipes 模型部署
description: 从当前站点的配方目录选择模型，一键启动托管推理服务，或在已有实例中运行推理引擎。
---

Model Recipes 将模型权重、运行镜像、推理引擎和启动参数组合成一份部署配方。使用站点默认配方时，只需提供模型名，RCC 就会申请 GPU 并启动推理服务。

如果已有可用的 GPU 实例，可以[在实例中运行推理引擎](#在已有实例中运行)，避免重复申请资源。

## 查看可用配方

按[终端快速入门](/radeon-cloud-docs/zh-cn/cli/quickstart/)登录目标站点，在本机终端执行以下命令。

```bash
rcc serve list
```

目录取决于站点和账号权限。页面下方只展示部分示例。即使模型没有出现在下拉框里，只要当前目录提供对应配方，就可以通过 CLI 部署。

## 启动托管服务

将 `MODEL` 替换为目录中的模型名。先运行第一条命令预检配方和参数，确认后再执行第二条命令。RCC 在启动时检查镜像和 GPU 库存。**预检不创建实例，启动服务会消耗积分。**

```bash
rcc serve MODEL --dry-run
```

```bash
rcc serve MODEL
```

### 选择部署配置

- **使用默认配置**。选择「启动命令」，由当前站点按模型名匹配默认配方。
- **指定配方版本**。先执行「参数预检」，再执行「完整配方」。两条命令使用相同的配方 ID、版本和引擎参数。`--no-wait` 让命令在提交后立即返回，服务仍需加载模型。

<iframe data-recipes="true" title="模型配方与 RCC 命令生成器" src="/radeon-cloud-docs/recipes/" width="100%" height="740" allow="clipboard-write" style="border:0;display:block"></iframe>

[在独立页面打开命令生成器 ↗](/radeon-cloud-docs/recipes/)

### 如何理解配方参数

配方中的 GPU 数量和张量并行度决定资源申请与模型切分方式。量化格式需要与权重匹配，KV 缓存精度会影响显存占用。上下文长度和并发上限是引擎配置值，实际吞吐量取决于输入长度和可用显存。

不同引擎接受的参数可能不同。调整参数后，先给同一条启动命令加上 `--dry-run` 检查兼容性。调用服务时，请使用服务返回的 API 模型名，配方 ID 只用于选择部署配置。

## 验证服务并释放资源

如果服务仍在启动，先等待状态变为 `ready`，再运行探测命令检查模型列表和一次推理请求。

```bash
rcc serve status --until-ready --interval 5 --timeout 600
rcc serve probe
```

等待超时后，实例可能仍在计费。用 `rcc serve logs` 查看启动日志，用 `rcc events` 查看资源事件。结束体验时先保存数据，运行 `rcc ps` 核对当前实例，确认要释放后再执行 `rcc instance delete --yes`。再次运行 `rcc ps` 确认资源已释放。

## 在已有实例中运行

先在控制台手动核对镜像版本与摘要、可用显存、权重格式和挂载路径。托管配方的 `--dry-run` 无法检查已有实例中的依赖。配置好 SSH 后，运行 `rcc instance ssh` 进入实例，在实例终端用 `rocm-smi` 查看 GPU。

以 vLLM 单卡部署为例，确认 `command -v vllm` 能找到引擎，并将 `/path/to/model` 替换为实际权重目录。选择未占用的端口。

```bash
vllm serve /path/to/model --tensor-parallel-size 1 --host 127.0.0.1 --port 8000
```

另开一个实例终端，运行 `curl -fsS http://127.0.0.1:8000/v1/models` 检查模型 ID。从本机访问时使用[隧道](/radeon-cloud-docs/zh-cn/guides/tunnel/)。按 Ctrl+C 停止前台服务，实例会继续运行。

使用 Strata 等带有专用启动脚本的引擎时，按镜像说明核对引擎版本、模型文件和配置包，再运行配套脚本。
