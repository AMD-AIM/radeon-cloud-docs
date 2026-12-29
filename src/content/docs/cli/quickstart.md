---
title: RCC terminal quickstart
description: Choose a site, check your account and select a model or persistent workspace.
---

Use this guide once the RCC 1.4.0 package is published and your site provides V2. The initial checks do not allocate a GPU.

## Install and sign in

```bash
python -m pip install --upgrade amd-oneclick-sdk==1.4.0
rcc --version
```

On Linux and macOS you may need `python3`. Choose one command and confirm the account and site in your browser.

| Site | Sign-in command |
| --- | --- |
| China | `rcc auth login --site china` |
| Global | `rcc auth login --site global` |

On a headless machine, add `--no-browser` and open the link on your own device. Keep the link and token private.

## Check the environment

```bash
rcc doctor
rcc credits status
rcc ps
rcc catalog list
rcc serve list
```

Confirm the site and account, credits, current instance, resource templates and available profiles. Access to a template does not guarantee free GPUs. If the checks fail, inspect `rcc --json doctor` and verify your session and the site's Extension service.

## Choose a task

- **Serve a model** using [Model Recipes](/radeon-cloud-docs/cli/model-recipes/). Check the image first if you have an instance.
- **Start a development instance** by replacing the three placeholders below with catalog IDs. This allocates resources and consumes credits.

```bash
rcc instance create --env ENV --pod-type POOL --resource-template SIZE --pvc-size 100GB
```

`--pvc-size` enables a persistent workspace of `25GB` or `100GB` at creation. The larger size requires access. Do not combine this flag with `--no-pvc`. It cannot resize a running instance.

Follow startup with `rcc instance status --watch`. Once ready, use `rcc instance open` or [SSH](/radeon-cloud-docs/guides/ssh/). Closing the terminal leaves the instance running. Save your work and check `rcc ps` before [destroying the instance](/radeon-cloud-docs/guides/destroy/).
