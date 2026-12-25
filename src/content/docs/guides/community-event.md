---
title: Join a workshop or hackathon
description: Launch a workshop with a passcode or use your hackathon GPU-hours to start an instance, open a notebook and save your work.
sidebar:
  label: Join an event
---

Sign in to the AMD Radeon Cloud site in your invitation ([China](https://developer.amd.com.cn/radeon/community/event) or [Global](https://radeon-global.anruicloud.com/community/event)) and open **Community → Event**. Launch from the event card to use the organizer's GPUs. A standard launch from **Home** uses your personal credits instead.

- [Join a workshop](#join-a-workshop) with the passcode from the organizer.
- [Join a hackathon](#join-a-hackathon) with the account you registered. Add an SSH public key before you launch.

![The Community menu in the console with Event selected](../../../assets/guide/en/event-menu.png)

## Join a workshop

1. Under **Workshop**, find the session named in your invitation.
2. Enter the organizer's code in **Passcode**. The code `EXAMPLE` below is just an illustration.
3. Click **Launch**. The organizer has already set up the environment, so you don't need to pick an image.

![Example workshop card with a passcode entered and Launch enabled](../../../assets/guide/en/event-workshop.png)

Once the instance is ready, [open the notebook](#open-the-notebook). If the card lists an auto-delete time, [save your files](#save-your-work-and-destroy-the-instance) before then.

If you see **Incorrect passcode**, check that you chose the right session, then confirm the passcode with the organizer.

## Join a hackathon

Register with the email address you use on the event's site. Once the organizer adds it to the participant list, the event name and dates appear under **Hackathon**. You can launch when the event starts. No passcode is required.

![Example hackathon showing the dates, remaining GPU-hours, time left today and SSH key status](../../../assets/guide/en/event-hackathon.png)

### Check your remaining time

- **Hackathon GPU-hours** shows your balance for this event. Each hour is charged when it starts. For example, running two GPUs for one hour uses two GPU-hours.
- **Today** shows how much longer you can run an instance today. It resets at midnight in the event's time zone. Some events show **No daily limit**.

In this example, you have 12 GPU-hours left, but you can run an instance for at most 3 more hours today. The instance can't run past the end of the event, even if you have hours left.

### Check your SSH key

Hackathons require an SSH public key even if you plan to work entirely in the browser. If you're working alone and **SSH key** says **On file**, go straight to [Choose how to launch](#choose-how-to-launch).

<details>
<summary>Add an SSH public key</summary>

1. Copy the public key from the `.pub` file on your computer. If you don't have one yet, [generate a key pair and copy the public key](/radeon-cloud-docs/guides/ssh/#add-your-public-key).
2. Click **Manage keys** on the hackathon card.
3. In **Settings**, click **New SSH key**.
4. Enter a **Title** that identifies the person or device, such as `Sam's laptop`.
5. Paste the full public key into **Key** and click **New SSH key**. Never paste your private key.

![New SSH key dialog with fields for the title and public key](../../../assets/guide/en/event-ssh.png)

Return to **Community → Event** and check that **SSH key** now says **On file**.

</details>

### Share an instance with your team

If the organizer allows teams to share an instance, only the team lead needs to launch it. Everyone can connect at the same time using their own SSH keys. **Never share your account password or private key.**

1. Each teammate [sets up an SSH key pair](/radeon-cloud-docs/guides/ssh/#add-your-public-key) on their own computer and sends only the public key from the `.pub` file to the team lead.
2. **Before launching**, the lead clicks **Manage keys** and adds each public key separately to the team's registered account. Each account can hold up to 10 public keys.
3. The lead [launches the instance](#choose-how-to-launch). When the instance card shows **SSH is ready**, the lead sends the SSH command on the card to the team.
4. Each teammate runs that command in their own terminal and [connects to the same instance](/radeon-cloud-docs/guides/ssh/#connect) with their own private key.

:::caution[Only add keys from teammates you trust]
Everyone has a separate terminal, but all teammates log in as `root` and share the GPUs, files, processes and GPU-hours.

When the team finishes, remove any keys you no longer need in **Settings**. Adding or removing keys affects future launches only. It doesn't change access to a running instance.
:::

### Choose how to launch

The example below shows both options. Your organizer may offer just one.

- **Use the organizer's environment.** Click **Launch** on its card. When the instance is ready, [open the notebook](#open-the-notebook).
- **Choose your own image and size.** Click **Configure** on the **Custom launch** card.

![Example launch options: Launch opens a prepared environment and Configure lets you choose your own](../../../assets/guide/en/event-options.png)

### Customize your instance

Here's how to try a PyTorch example in a notebook. The organizer has already selected the resource pool.

1. Choose a **Size**. One GPU is usually enough for a test run. Each option lists the GPU-hours it uses per hour.
2. Under **Image**, choose **PyTorch · Stable** if it's available. See [Choose an image](/radeon-cloud-docs/guides/images/).
3. Leave **Model** at **None** unless you want to mount a model.
4. If **Workspace** is available, select **Keep between launches** to reuse the files in `/workspace` next time.
5. Check the event name at the top of the dialog and your remaining hours at the bottom. Click **Launch instance**.

![Custom launch with the PyTorch image, no model mounted and the workspace kept between launches](../../../assets/guide/en/event-custom.png)

## Open the notebook

When the dialog says **Your instance is ready**, click **Open notebook** to open JupyterLab. If you closed the dialog, you'll find the same button on the instance card on **Home**.

![The ready dialog with Open notebook in the bottom right](../../../assets/guide/en/launch-ready.png)

To check the GPU, choose **File → New → Terminal** in JupyterLab and run `rocm-smi`. It lists the GPUs on your instance. See [Check the GPU](/radeon-cloud-docs/guides/jupyterlab/#check-the-gpu).

To use your own terminal, wait for **SSH is ready** on the instance card, then copy the command. See [Connect over SSH](/radeon-cloud-docs/guides/ssh/#connect).

## Save your work and destroy the instance

Closing your browser leaves the instance running. An idle hackathon instance still uses GPU-hours.

1. In the JupyterLab file browser, right-click any file you want to keep and choose **Download**. For other options, see [Keep your data](/radeon-cloud-docs/guides/storage/#before-you-destroy-an-instance).
2. Return to **Home** and click **Destroy instance** on the instance card.
3. Check the instance name in the [confirmation dialog](/radeon-cloud-docs/guides/destroy/#destroy-from-home) and click **Destroy**. Files in a temporary workspace are deleted with the instance.

## If you can't launch

- **Only workshops appear.** Check the site in your invitation and the email you registered with. If the hackathon is still missing, ask the organizer to check the participant list and event dates.
- **An instance is already running.** You can run one at a time. Save your files before you [destroy the current instance](/radeon-cloud-docs/guides/destroy/).
- **You have GPU-hours left but can't launch the selected size.** You need enough for one hour at that size. Try a size with fewer GPUs.
- **You've reached today's limit.** Try again tomorrow if the event is still running. If you've used all your GPU-hours for the event, contact the organizer.
