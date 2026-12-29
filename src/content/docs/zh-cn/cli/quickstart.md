---
title: RCC 终端快速入门
description: 选择站点、检查账号和资源，并在部署前确认模型或工作区配置。
---

本指南针对 RCC 1.4.0。请等安装包发布、目标站点开通 V2 后使用。下面的检查不会申请 GPU。

## 安装和登录

```bash
python -m pip install --upgrade amd-oneclick-sdk==1.4.0
rcc --version
```

Linux 或 macOS 可将 `python` 换成 `python3`。从下表选一条登录命令，在浏览器中核对站点和账号后授权。

| 站点 | 登录命令 |
| --- | --- |
| 中国站 | `rcc auth login --site china` |
| Global 站 | `rcc auth login --site global` |

没有浏览器时加 `--no-browser`，在自己的设备上打开终端给出的链接。不要把授权链接或令牌发给其他人。

## 检查当前环境

```bash
rcc doctor
rcc credits status
rcc ps
rcc catalog list
rcc serve list
```

先确认自检通过、账号和站点正确，再检查余额、已有实例、资源模板和模型目录。目录只表示有申请权限。自检失败时，用 `rcc --json doctor` 查看原因，检查登录状态及站点的 Extension 服务。

## 选择任务

- **部署模型**　按 [Model Recipes](/radeon-cloud-docs/zh-cn/cli/model-recipes/) 预检，已有实例时先核对镜像。
- **创建开发实例**　从目录选择环境、资源池和模板。把下面三个占位值换成实际 ID。执行会申请资源并消耗积分。

```bash
rcc instance create --env ENV --pod-type POOL --resource-template SIZE --pvc-size 100GB
```

`--pvc-size` 可选 `25GB` 或 `100GB`，指定后启用持久工作区，不能同时传 `--no-pvc`。100GB 需要相应权限。该参数用于创建时选择容量，不能给运行中的实例扩容。

使用 `rcc instance status --watch` 查看启动进度。就绪后使用 `rcc instance open` 或 [SSH](/radeon-cloud-docs/zh-cn/guides/ssh/) 连接。关闭终端不会释放实例。先保存数据、用 `rcc ps` 核对目标，再按[删除实例](/radeon-cloud-docs/zh-cn/guides/destroy/)操作。
