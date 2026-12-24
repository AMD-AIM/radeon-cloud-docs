---
title: Model Recipes
description: Check an existing instance or launch a managed Qwen4 or Qwen3.8 service and verify inference.
---

[Sign in with RCC](/radeon-cloud-docs/cli/quickstart/) and run `rcc ps`. If you have a development instance, start with the first option. Otherwise go to managed deployment.

## Interactive Model Recipes

Choose a model to preview or copy a command. Only running a launch command in your terminal consumes credits.

[Open the model and command builder in a full tab ↗](/radeon-cloud-docs/recipes/?lang=en)

<iframe title="Interactive Model Recipes" src="/radeon-cloud-docs/recipes/?lang=en" width="100%" height="740" loading="lazy" allow="clipboard-write" style="border:0;border-radius:12px"></iframe>

## Run inside an existing instance

Compare the image version or digest, GPU count, free memory, weight revision and mount path with the requirements of your model. A tag alone cannot confirm an exact image match. Check these manually. A managed dry run does not inspect software inside an instance.

Connect with `rcc instance ssh` after configuring SSH. Run these checks inside the instance.

```bash
rocm-smi
command -v vllm
command -v strata
```

Check the version and weight format for the engine you plan to use. Leave any running service intact.

**vLLM example** — With a compatible vLLM image and complete Qwen2.5 weights, replace the directory with your local model path and bind the server to loopback.

```bash
vllm serve /models/Qwen2.5-0.5B-Instruct --tensor-parallel-size 1 --host 127.0.0.1 --port 8000
```

In another instance terminal run `curl -fsS http://127.0.0.1:8000/v1/models` and verify the model ID. Use a [tunnel](/radeon-cloud-docs/guides/tunnel/) for local access. Press Ctrl+C in the server terminal to stop it.

**Strata** — Qwen4 needs the corresponding stage and DF2 pack. Qwen3.8 needs MTP and its dedicated pack. If the image provides `strata`, check `strata --help` and follow the launcher and configuration shipped with that image. Stop if the required files are missing. The presets below apply only to managed deployments.

## Create a managed service with RCC

RCC 1.4.0 defaults to V2. Run `rcc serve list` to check your account's catalog. The following profiles passed short chat requests on one HF GPU on the Global test site. Other sites may have different catalogs and permissions.

| Model | Engine and quantization | Model ID for requests |
| --- | --- | --- |
| Qwen4-35B-A3B | Strata · UD-Q4_K_XL | `Qwen4-35B-A3B` |
| Qwen3.8-Flash-Next | Strata · IQ3_XXS | `Qwen3.8-Flash-Next-IQ3_XXS` |

### Preview the plan

```bash
rcc serve Qwen4-35B-A3B --engine strata --dry-run
rcc serve Qwen3.8-Flash-Next --engine strata --dry-run
```

A dry run allocates no instance. Check the model, engine and resource template. Remove unsupported overrides. Both profiles use INT8 KV cache. Omit TP and EP.

### Start one model

The commands below allocate a GPU and consume credits. Check your current instance first and choose only one command.

| Deployment | Command |
| --- | --- |
| Qwen4 site default | `rcc serve Qwen4-35B-A3B` |
| Qwen3.8 site default | `rcc serve Qwen3.8-Flash-Next` |
| Pin the Qwen4 Strata profile | `rcc serve strata-qwen4-35b-a3b-ud-q4-k-xl` |
| Pin the Qwen3.8 Strata profile | `rcc serve strata-qwen38-flash-next-iq3-xxs` |

### Verify and release

```bash
rcc serve status --until-ready --interval 5 --timeout 600
rcc serve probe
```

Wait for `ready` before probing. Check both model discovery and inference. A timeout stops the wait while billing may continue. Inspect `rcc serve logs`, `rcc events` and `rcc serve history --limit 5`. Save your work and confirm the target with `rcc ps`. Only run `rcc instance delete --yes` when you intend to release the current instance. Check `rcc ps` again.
