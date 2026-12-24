---
title: Model Recipes
description: Deploy Qwen4, Qwen3.8 or MiniCPM-V on a Radeon PRO W7900D with RCC and verify your service.
---

Choose **Qwen4-35B-A3B** or **Qwen3.8-Flash-Next** for text chat with Strata. For questions about an image, choose **MiniCPM-V-4.6**. The builder selects vLLM automatically.

Run `rcc serve` locally to allocate a GPU and launch a managed service. If you already have a development instance, [run inside that instance](#run-inside-an-existing-instance) to avoid a second allocation.

## Before you begin

1. [Sign in with RCC](/radeon-cloud-docs/cli/quickstart/) on the target site. RCC 1.4.0 uses V2 by default.
2. Run `rcc doctor` to check your environment, `rcc ps` to check your instance and `rcc serve list` to see the recipes available to your account.
3. Check the resource template. These Global test site recipes use one **AMD Radeon PRO W7900D** with 48 GB of VRAM and 55 GiB of system memory. Availability and permissions vary by site.

## Launch a managed service

Select a model and run the **Dry run** command locally. Check the model, engine and resource template before running **Launch**. **A dry run allocates no GPU. Launching a service consumes credits.**

<iframe data-recipes="true" title="Model recipes and RCC command builder" src="/radeon-cloud-docs/recipes/?lang=en" width="100%" height="740" allow="clipboard-write" style="border:0;display:block"></iframe>

[Open the builder in a separate tab ↗](/radeon-cloud-docs/recipes/?lang=en)

## Choose your settings

**Launch** requests the site default by model name. **Full recipe** pins the profile ID and version and returns immediately with `--no-wait`. Run only one. Choose **Full recipe** to reproduce the settings in your dry run.

### Text chat with Strata

Qwen4 uses UD-Q4_K_XL weights and Qwen3.8 uses IQ3_XXS. Both use an INT8 KV cache. Leave TP and EP to the engine. The configured context limit is `--max-model-len 262144`. Both profiles passed short chat tests on the Global test site. Test long prompts separately.

Use `Qwen4-35B-A3B` or `Qwen3.8-Flash-Next-IQ3_XXS` in API requests. Check the model ID returned by the service.

### Visual questions with vLLM

MiniCPM-V runs on one GPU with `--tp 1`. The scheduler considers up to 64 sequences per iteration with `--max-num-seqs 64`. Actual concurrency depends on image size and text length. The engine budgets 90% of GPU memory with `--gpu-memory-utilization 0.9`. Start with one image and a short question using `minicpm-v`.

## Verify and release

```bash
rcc serve status --until-ready --interval 5 --timeout 600
rcc serve probe
```

Wait for `ready` before probing. Check both model discovery and inference. A timeout stops the wait while billing may continue. Inspect `rcc serve logs`, `rcc events` and `rcc serve history --limit 5`. Save your work and confirm the target with `rcc ps`. Only run `rcc instance delete --yes` when you intend to release the current instance. Check `rcc ps` again.

## Run inside an existing instance

Compare the image version or digest, GPU count, free memory, weight revision and mount path with the requirements of your model. A tag alone cannot confirm an exact image match. Check these manually. A managed dry run does not inspect software inside an instance.

Connect with `rcc instance ssh` after configuring SSH. Run these checks inside the instance.

```bash
rocm-smi
command -v vllm
command -v strata
```

Check the version and weight format for the engine you plan to use. Leave any running service intact.

**vLLM example** — With a compatible vLLM image and complete MiniCPM-V-4.6 weights, replace the directory with your local model path and bind the server to loopback.

```bash
vllm serve /models/MiniCPM-V-4.6 --tensor-parallel-size 1 --host 127.0.0.1 --port 8000
```

In another instance terminal run `curl -fsS http://127.0.0.1:8000/v1/models` and verify the model ID. Use a [tunnel](/radeon-cloud-docs/guides/tunnel/) for local access. Press Ctrl+C in the server terminal to stop it.

**Strata** — Qwen4 needs the corresponding stage and DF2 pack. Qwen3.8 needs MTP and its dedicated pack. If the image provides `strata`, check `strata --help` and follow the launcher and configuration shipped with that image. Stop if the required files are missing.
