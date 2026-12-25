---
title: FAQ
description: Short answers to common questions about AMD Radeon Cloud.
sidebar:
  order: 2
---

## Getting started

**Do I need to launch an instance to call a model?**
No. Token Factory is free and always on. Get an API key from [Token Factory](https://developer.amd.com.cn/radeon/tokenfactory) and start calling. It's on the China site only. See [Token Factory](/radeon-cloud-docs/guides/token-factory/).

**Can I run more than one instance?**
No. Each account can have one instance at a time. Destroy it to launch another.

**How many GPUs can I get?**
It depends on the sizes assigned to your account. **Size** in the launch form lists them, and `rcc catalog list` shows the same list.

**How do I get credits on the China site?**
Exchange AMD AI Developer Program points for a coupon on [兑取算力](https://developer.amd.com.cn/points/redeem), then redeem it under **Credits & Usage → Redeem credits**. 1 point buys 1 hour, up to 20 points a day. See [AMD AI Developer Program](/radeon-cloud-docs/guides/developer-program/).

**I registered for a hackathon. Why do I only see workshops?**
Check that you're on the site in your invitation and that your account email matches the one you registered with. If the hackathon is still missing, ask the organizer to check the participant list. You don't need a workshop passcode. See [Join a hackathon](/radeon-cloud-docs/guides/community-event/#join-a-hackathon).

**Do I need an SSH key if I only use the browser for a hackathon?**
Yes. [Add your public key](/radeon-cloud-docs/guides/ssh/#add-your-public-key) in **Settings** before you launch. Once the instance is ready, you can open the notebook without connecting over SSH.

**Who do I contact?**
Email [member-service@mail.developer.amd.com.cn](mailto:member-service@mail.developer.amd.com.cn). [Troubleshooting](/radeon-cloud-docs/resources/troubleshooting/#still-stuck) lists what to include.

## Cost

**What spends credits?**
Standard instances, including those running your own model services, spend 1 credit per GPU per hour. Token Factory and instances launched from **Community → Event** don't spend your credits.

**Am I charged while an instance is idle?**
An idle standard instance still spends credits. An idle hackathon instance still uses the event's GPU-hours. [Destroy it](/radeon-cloud-docs/guides/destroy/) when you're done.

**Will my instance be stopped for me?**
Standard instances are deleted when you run out of credits or reach the **Auto-reclaim** time. [Event instances](/radeon-cloud-docs/guides/community-event/) have their own time limits. Save your files before you reach the limit.

**Are Token Factory usage and credits the same thing?**
No. Token Factory has its own daily usage cap, counted in points (pts). See it on **Credits & Usage**, or with [`GET /v1/usage`](/radeon-cloud-docs/api/usage/).

## Storage

**Do my files survive?**
Only files under `/workspace`, and only if you launched with **Persistent /workspace**. Otherwise everything is deleted with the instance. See [Keep your data](/radeon-cloud-docs/guides/storage/).

**Can I add persistent storage to a running instance?**
No. Storage is chosen at launch. Destroy the instance and launch again with **Persistent /workspace**.

**How much persistent storage do I get?**
25 GB. Some accounts can choose 100 GB. The two are separate volumes, so files saved on one don't show up on the other.

**How big is the system disk?**
Up to 190 GB. Your home directory and the packages you install with `pip` live on it; writes past 190 GB fail. For large datasets, use a temporary workspace (local storage); for models, prefer a mounted model. Persistent workspace storage is 25 GB or 100 GB.

## Models and compatibility

**Does my CUDA code work?**
Usually, at the PyTorch level. ROCm builds of PyTorch support the `torch.cuda.*` API, so high-level PyTorch code usually runs unchanged. Hand-written CUDA kernels need porting with HIP, and libraries that ship only CUDA binaries won't work.

**Which models are in Token Factory?**
The list changes. See the [model catalog](/radeon-cloud-docs/models/overview/), or call [`GET /v1/models`](/radeon-cloud-docs/api/models/) instead of hard-coding names.

**Can I serve any model on my own instance?**
Any model vLLM supports that fits in the GPU memory of the size you chose. Weights are downloaded on first start, so large models take a few minutes before they answer. See [Serve a model](/radeon-cloud-docs/guides/serve-model/).

**Does streaming work?**
Yes. Set `stream: true` on chat completions.

**Can I send more than one `system` message?**
It depends on the model. For Qwen3.8-27B, ROCm-Handbook-27B and the MiniCPM-V-4.7 models, `system` is optional: a conversation with only a `user` message is valid. If provided, there can be at most one `system` message, and it must come first; a second one, or one placed later, returns `400 System message must be at the beginning.` One `system` message at the start works on every model. See [Troubleshooting](/radeon-cloud-docs/resources/troubleshooting/).

**Are embeddings available?**
Yes. In Token Factory, send text to `POST /v1/embeddings` with [Qwen3-Embedding-8B](/radeon-cloud-docs/models/qwen3-embedding-8b/). A model service on your instance serves whatever vLLM supports, which usually includes `/v1/embeddings` too.

## Access

**Can I share my endpoint with a teammate?**
Not through the platform. To expose a service publicly, run it in the instance and use [rc-tunnel](/radeon-cloud-docs/guides/tunnel/), with your own authentication in front of it.

**Can I use an API key to open JupyterLab or launch instances?**
No. API keys work for Token Factory only. JupyterLab and the console need a browser session, and scripts manage instances with [Radeon Cloud CLI](/radeon-cloud-docs/cli/overview/).

**Why can't I launch an instance?**
Usually one of these: no free node in the resource pool, not enough credits, an instance already running, or an account still under review. See [Troubleshooting](/radeon-cloud-docs/resources/troubleshooting/#launching).

## Operations

**Can I script launches?**
Yes, with Radeon Cloud CLI. See [Scripting and automation](/radeon-cloud-docs/cli/automation/). Always delete the instance at the end of the script, even when it fails, so a crash doesn't leave it running.

**Does the endpoint URL stay the same when I launch again?**
Don't rely on it. The base URL and key can change, so copy them from the instance card after each launch and keep them in configuration, not in code.
