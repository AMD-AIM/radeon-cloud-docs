---
title: ROCm-Handbook-27B
description: AMD ROCm 中文问答模型，由 Qwen3.8-27B 微调：怎么附参考资料、消息规则与限制。
sidebar:
  order: 6.5
---

<div class="rc-endpoint">
  <span class="rc-method" data-m="POST">POST</span>
  <span class="rc-path">/v1/chat/completions</span>
  <span class="rc-auth">model: <code>ROCm-Handbook-27B</code></span>
</div>

ROCm-Handbook-27B 回答开发者关于 AMD ROCm 的问题，比如安装、驱动、框架、推理引擎和硬件。它由
[Qwen3.8-27B](/radeon-cloud-docs/zh-cn/models/qwen3-8-27b/) 微调而来，根据你附在问题里的参考资料作答。

:::caution[每次提问都要附上参考资料]
不附资料直接问，型号、版本和数值可能出错。
:::

## 概览

| | |
|---|---|
| 语言 | 中文。用英文提问也能回答，但英文效果没有评测过 |
| 上下文长度 | 262,144 token |
| 输入模态 | 文本 + 图片 |
| 流式 | ✅ |
| 工具调用 | ✅ |
| JSON 输出 | ✅ `json_object` 和 `json_schema` |
| 思考 | ❌——直接回答 |
| 推理引擎 | SGLang |
| 稳定性 | `experimental` |

## 怎么提问

先在 [ROCm 文档](https://rocm.docs.amd.com/)或你自己的资料里搜一遍，再把搜到的内容放进问题，三到五条就够：

```text
参考资料：
[1] <标题>：<内容>
[2] <标题>：<内容>

请只根据参考资料回答，末尾写“参考：[编号]”；资料里没有答案就直接说没有。
问题：<你的问题>
```

模型会在末尾写出用到了哪几条；资料里没有答案时，它会直接说没有。

- `temperature` 传 `0`。
- 多轮对话时，只给当前这个问题附资料。历史里保留之前的问题和回答，去掉当时附的资料。

搜索这一步可以用 [Qwen3-Embedding-8B](/radeon-cloud-docs/zh-cn/models/qwen3-embedding-8b/) 来做。

## 思考模式

这个模型不思考。`reasoning_effort` 传什么值都接受，但不起作用；
`usage.completion_tokens_details.reasoning_tokens` 始终是 `0`。

## `messages`

`system` 消息可以不给，但最多一条，且必须放在最前，否则返回 400：

```
System message must be at the beginning.
```

角色名请写 `system`。写 `developer` 会返回 400，报 `Unexpected message role.`

## 图片输入

在 `content` 里放 `image_url` 内容块，写法和
[Qwen3.8-27B](/radeon-cloud-docs/zh-cn/models/qwen3-8-27b/#图片输入) 一样。`data:` URL 和 `https://` URL
都接受，一条消息可以放多张图。`https://` 图片由服务端下载，下载失败时返回 400。

图片 token 数在 `usage.prompt_tokens_details.image_tokens` 里，图越大越多：1024×1024 的图计 1,024，
4096×4096 的图计 16,384。大图请先缩小再发。

## 限制

| | |
|---|---|
| 上下文窗口 | 262,144 token，prompt 与输出合并计算 |
| JSON 输出 | `response_format: {"type": "json_object"}` 或 `{"type": "json_schema", ...}` |
| 工具调用 | `tool_choice` 可用 `auto`、`none`、`required` 和指定函数 |

提示超出窗口时返回 400。`max_tokens` 超出窗口剩下的部分时，会自动降低。

服务空闲时，12.8 万 token 的提示约 20 秒出第一个字，25 万 token 约 30 秒，长提示请用 `stream: true`。
接近满窗口时准确率会下降：在查找测试里，20 万 token 时 10 题全对，25 万 token 时对 8 题。

## 示例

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

`choices[0].message.content` 大致如下，措辞可能略有不同：

```text
把当前用户加入 render 和 video 组，然后重新登录。命令为：sudo usermod -a -G render,video $LOGNAME。

参考：[1]
```
