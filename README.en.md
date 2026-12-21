<div align="center">

<img src="assets/WBLink.png" width="92" alt="WBLink">

# WBLink

[简体中文](README.md)　·　**English**

**Use your CodeBuddy models from the Codex model picker.**

[![Windows x64](https://img.shields.io/badge/Windows-x64-1769aa?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4)
[![v1.6.4 stable](https://img.shields.io/badge/v1.6.4-Stable-00866b?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4)
[![Download online installer](https://img.shields.io/badge/Download-0.83%20MiB-007b63?style=flat-square)](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Online.exe)

[Download for Windows](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Online.exe) · [Setup](#setup) · [FAQ](FAQ.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases) · [Report an issue](https://github.com/Solo-T/WBLink/issues)

</div>

WBLink is a Windows tray app that connects your [CodeBuddy Code CLI](https://www.codebuddy.cn/docs/cli/overview) account to Codex through [CC Switch](https://github.com/farion1231/cc-switch). Keep your existing default provider and choose a model marked **（WBLink）** when you want to use CodeBuddy.

For example, ask one model about an error screenshot and open another chat to review your fix. Codex still handles tools, commands, file edits and approvals. You do not need the WorkBuddy desktop client or a manually configured API key for this connection.

> [!IMPORTANT]
> **WBLink 1.6.4 is a stable release for Windows x64.** Install and sign in to Codex first. You may need to confirm aggregation in CC Switch. Your CodeBuddy account determines model access and charges. [Known limitations](#known-limitations)

![WBLink Home and Models screens](assets/overview.en.png)

## 1.6.4 fixes reopening after End task

Ending WBLink in Task Manager could leave the local service running. Once active work finishes, the service now releases the port if its launcher has exited. Minimizing or clicking × still keeps WBLink in the tray.

- **Already seeing “Port in use”?** For a standard 1.6.3 installation, finish active tasks and run the 1.6.4 installer directly. It checks the old launcher, installation path and ownership of both local ports before asking an orphaned service to quit. Leave other Python processes alone.
- **Still able to open WBLink?** Choose **Settings → Check now → Download → Restart to update**. For a manual install, first quit any running older version from the tray.
- If the warning persists, save your work and restart Windows. Check for other applications using port 18527 if necessary.

## Appearance and models

**Settings → Appearance** switches between light (default) and dark. **Models → Reload** rereads the local CodeBuddy CLI catalog. Review missing routes before syncing to CC Switch and restart Codex if cached labels persist.

## Language

Choose **Settings → Language** (设置 → 语言) to switch between **System default**, **简体中文** and **English**. Chinese Windows displays Simplified Chinese by default. Other Windows languages use English. Your choice applies immediately and persists across restarts. It does not change your model selections, conversations or the language of other apps.

**Upgrading manually?** Wait for active tasks to finish. In Settings, choose **Quit WBLink and stop service** (退出 WBLink 并停止服务), then run either installer below. Closing the window alone leaves WBLink running.

## Choose an installer

| File | When to use it |
| --- | --- |
| **[Online.exe · 0.83 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Online.exe)** | Recommended. Downloads Python and Node.js from their official sites during setup. |
| [Setup.exe · 46.47 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/WBLink-1.6.4-Windows-x64-Setup.exe) | Includes both runtimes. First-time CodeBuddy setup, missing dependencies and sign-in still require internet access. |

Both packages provide the same features. GitHub’s **Source code** archives contain only public documentation and images.

<details>
<summary>Verify your download</summary>

The EXEs are not Windows code-signed. Download from this repository’s [release page](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4). Run this command in your downloads folder and compare the result with the matching entry in [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.6.4/SHA256SUMS.txt). Do not run files with mismatched hashes.

```powershell
Get-FileHash .\WBLink-1.6.4-Windows-x64-*.exe -Algorithm SHA256
```

The app uses the signed `WBLink-Windows-x64.json` update manifest automatically.

</details>

## Setup

### 1. Check Codex

Sign in to Codex and make sure your current models are visible. You also need access to CodeBuddy Code CLI. If you already use CC Switch, keep your configuration. This version was tested with **CC Switch 4.0.59**.

### 2. Open WBLink

1. Run the installer. WBLink prepares CodeBuddy on first launch.
2. On **Home**, click **Install CC Switch** and finish its setup wizard. If it is already installed, click **Open CC Switch**. Follow any runtime installation prompts.
3. Click **Sign in to CodeBuddy**. Complete sign-in in the official window and wait for **Catalog found**.

### 3. Confirm aggregation

WBLink registers its provider and selected models automatically. If Home already shows the synced model count, skip to step 4. Otherwise open CC Switch.

| Where | What to do |
| --- | --- |
| **Codex → Aggregation** | Under available providers click **+** next to WBLink. It should appear in the added list with a model count. |
| **Switch to aggregation mode** | If Codex is still in direct mode, click this button and confirm your original default provider. Keep **OpenAI Official** if you previously used the official account. |
| **WBLink → Home** | Wait for CC Switch to generate the catalog. Confirm the synced model count. |

Keep WBLink as a member, not the default provider. If the model list is unavailable, check your Codex sign-in and default provider. [Troubleshooting](FAQ.en.md) · [CC Switch aggregation guide](https://github.com/farion1231/cc-switch/blob/v4.0.59/docs/guides/aggregation-mode-guide-zh.md)

### 4. Pick a model in Codex

Save your work and fully quit and reopen Codex. Start a new chat and select a model such as **GPT-6.2-Sol（WBLink）**. Try a simple question without project data, then check **Usage → Recent requests**. Sending messages may consume credits.

Keep both WBLink and CC Switch running. Closing the WBLink window minimizes it to the system tray.

## Everyday use

| Task | Steps |
| --- | --- |
| Choose models | Scroll through **Models**, tick your choices, then click **Sync to CC Switch**. To restore the preset selection click **Reset defaults** and sync again. Restart Codex when prompted. |
| Compare options | Each model lists suggested tasks, limitations, input type and its account rate when available. A multiplier is not a per-request cost. |
| Review usage | Filter **Usage** by model to check reported credits, success rate, median time to first token and recent requests. |
| Update | In **Settings**, check for updates or enable automatic downloads. The updater follows stable releases. Verified downloads are installed on the next launch. |
| Stop temporarily | **Settings → Quit WBLink and stop service** keeps your configuration. |
| Remove the integration | Move your default and subagent models back to other providers, then choose **Settings → Disconnect**. [Full instructions](FAQ.en.md#disconnect) |

<details>
<summary><strong>18 recommended defaults, subject to account availability</strong></summary>

| Family | Models |
| --- | --- |
| GPT | GPT-6.2 Sol, GPT-6.2 Astra, GPT-6.1 Sol |
| Claude | Opus 5.5, Sonnet 5.5, Haiku 5.5, Sonnet 4.6 |
| Gemini | 3.1 Pro, 3.5 Flash |
| Kimi | K3.1 Pro, K3.1 Pro High Speed |
| MiniMax | M4, M4 High Speed |
| Hy4 | Hy4, Hy4 Flash |
| Other | GLM 5.4, DeepSeek V4.1 Flash, Xiaomi MiMo V2.6 Pro |

Other eligible models from your account catalog are available after sign-in. Extra models have not all been tested. The WBLink suffix identifies the route.

</details>

<details>
<summary><strong>Usage and Settings preview</strong></summary>

![Usage, language, updates and connection settings](assets/usage.en.png)

</details>

Screens show the 1.6.3 interface with sample data.

## Known limitations

- The previous Windows image test passed on 16 of 18 routes. The protocol rejected the **Claude Sonnet 5.5** reply. **Hy4** missed the exact color sequence. The instructions have been adjusted, but these routes still need live retesting. No new paid tests were run for this patch.
- A clean Windows profile passed installation, sign-in, automatic provider registration and manual aggregation confirmation. Final catalog generation still needs to be tested in a fresh environment with Codex signed in. An existing installation listed all 18 routes after restart.
- Vision means image input. It does not guarantee image generation or audio and video support. Public summaries and their display depend on the provider and Codex.

## Data and billing

WBLink is an independent utility. Product and model names identify compatible services. No affiliation, endorsement or third-party account rights are implied. Check the [CodeBuddy terms](https://www.codebuddy.cn/agreement/), particularly sections 6.5 and 8.2, and your organization's policies before connecting. If your permissions are unclear, confirm with the provider first.

WBLink reads the local CLI model catalog and records usage metadata such as timestamps, request IDs, models, reported credits and latency in `%LOCALAPPDATA%\WBLink\usage.jsonl`. Updates contact GitHub. Keep the account folder private. The [CLI](https://www.codebuddy.cn/docs/cli/overview) and [CC Switch](https://github.com/farion1231/cc-switch/blob/v4.0.59/LICENSE) are installed separately and retain their own terms. The installed app includes third-party notices in `Licenses` and `python/LICENSE.txt` for Node.js, npm, WebView2 SDK and Python.

When you select a WBLink route, relevant prompts, context, attachments and tool results pass through the local service to CodeBuddy. Only send information you are authorized to share with that service. WBLink does not provide accounts or credits.

Usage is based on local receipts. Blocking duplicate submissions and background samples cannot guarantee a single charge per task. Tool rounds and resubmissions may incur additional charges. Check your CodeBuddy bill for final amounts.

---

WBLink is an independent third-party utility unaffiliated with OpenAI, Tencent or the CC Switch team. This repository distributes Windows installers and guides. [Report issues](https://github.com/Solo-T/WBLink/issues) without credentials, private logs or project content.
