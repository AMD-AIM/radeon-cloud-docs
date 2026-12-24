---
title: Model Recipes
description: Choose a recipe from your site catalog, launch a managed inference service, or run an engine on an existing GPU instance.
---

A model recipe pairs model weights with a runtime image, an inference engine and launch settings. To use your site's default recipe, give RCC the model name. RCC allocates the GPU resources and starts the inference service.

Already have a GPU instance? [Run the engine on that instance](#run-on-an-existing-instance) to avoid a second allocation.

## Find available recipes

[Sign in to your site](/radeon-cloud-docs/cli/quickstart/) and run this command in your local terminal.

```bash
rcc serve list
```

Your site and account permissions determine which recipes you can use. The builder shows a few examples. You can deploy any model in your catalog through the CLI, even if it does not appear in the dropdown.

## Launch a managed service

Replace `MODEL` with a model name from the catalog. Run the first command to check the recipe and its settings. Run the second command when you are ready. RCC checks the image and GPU availability at launch. **A dry run creates no instance. Launching a service consumes credits.**

```bash
rcc serve MODEL --dry-run
```

```bash
rcc serve MODEL
```

### Choose a configuration

- **Use site defaults.** Choose **Launch** to let the site select its default recipe by model name.
- **Pin a recipe version.** Run **Dry run** followed by **Full recipe**. Both commands use the same profile ID, version and engine settings. The `--no-wait` flag returns control to your terminal while the service loads the model.

<iframe data-recipes="true" title="Model recipes and RCC command builder" src="/radeon-cloud-docs/recipes/?lang=en" width="100%" height="740" allow="clipboard-write" style="border:0;display:block"></iframe>

[Open the command builder in a separate tab ↗](/radeon-cloud-docs/recipes/?lang=en)

### Understand the settings

The GPU count determines the allocation. Tensor parallelism controls how the engine splits the model across GPUs. Quantization must match the weights, and KV cache precision affects memory use. Context and concurrency limits are engine settings. Actual throughput depends on input length and available GPU memory.

Engines accept different options. After changing a setting, add `--dry-run` to the same command to check compatibility. Use the model name returned by the service for API requests. The profile ID identifies a deployment configuration.

## Verify and release

If the service is still starting, wait for `ready`. Then run the probe to check the model list and send an inference request.

```bash
rcc serve status --until-ready --interval 5 --timeout 600
rcc serve probe
```

Billing may continue after a timeout. Check `rcc serve logs` for startup logs and `rcc events` for resource events. Save your work and check the current instance with `rcc ps`. Run `rcc instance delete --yes` only when you intend to release that instance. Run `rcc ps` again to confirm release.

## Run on an existing instance

Check the image version and digest, available GPU memory, weight format and mount path manually. A managed dry run cannot inspect dependencies in an existing instance. Once SSH is configured, connect with `rcc instance ssh` and run `rocm-smi` inside the instance.

For a single-GPU vLLM deployment, check that `command -v vllm` finds the engine. Replace `/path/to/model` with the local weights directory and choose an unused port.

```bash
vllm serve /path/to/model --tensor-parallel-size 1 --host 127.0.0.1 --port 8000
```

In a second instance terminal, run `curl -fsS http://127.0.0.1:8000/v1/models` to check the model ID. Use a [tunnel](/radeon-cloud-docs/guides/tunnel/) for local access. Press Ctrl+C to stop the foreground service. The instance keeps running.

For engines such as Strata that ship with a dedicated launcher, follow the image instructions to check the engine version, model files and configuration pack before running the supplied script.
