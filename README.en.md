<div align="center">

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

[简体中文](README.md) · **English**

**Save your Codex quota for the tasks that matter most.**

Switch between your usual Codex models and CodeBuddy models in the same project. Keep your default provider. No API key to enter.

[![Windows x64](https://img.shields.io/badge/Windows-x64-1769aa?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.6)
[![Stable 1.6.6](https://img.shields.io/badge/v1.6.6-stable-087769?style=flat-square)](https://github.com/Solo-T/WBLink/releases/tag/v1.6.6)
[![Download Online.exe](https://img.shields.io/badge/Download-Online.exe%20%C2%B7%200.83%20MiB-006b55?style=flat-square)](https://github.com/Solo-T/WBLink/releases/download/v1.6.6/WBLink-1.6.6-Windows-x64-Online.exe)

[**Download for Windows**](https://github.com/Solo-T/WBLink/releases/download/v1.6.6/WBLink-1.6.6-Windows-x64-Online.exe) · [Setup](#setup) · [Full guide](GUIDE.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md)

Windows x64 available · macOS planned

</div>

![In one Codex project, choose GPT-6.3 through OpenAI to trace a bug and a CodeBuddy model to write tests](assets/workflow.en.png)

## Why I built WBLink

I kept running low on Codex quota. I wanted to save GPT-6.3 for tricky bugs and critical code reviews. At the time, I couldn’t use GPT-6.3 in WorkBuddy, and I didn’t want to juggle two apps for one project.

I built WBLink to bring the models available through CodeBuddy Code CLI into the Codex model picker using CC Switch aggregation. I can keep the project open and choose a model for each task.

| Fixing one bug in the same project | My choice |
| --- | --- |
| Trace the cause in the logs and review the fix | GPT-6.3 through my existing OpenAI provider |
| Write a regression test from the diff and draft release notes | A CodeBuddy model marked `（WBLink）` |

This is just one way to split the work. **You choose the model manually. Each service tracks usage separately.** You need existing access to GPT-6.3 through OpenAI. Available models depend on your accounts.

## Using WBLink

- **Install one tray app.** No database or Python environment to set up manually. WBLink prepares the [CodeBuddy Code CLI](https://www.codebuddy.cn/docs/cli/overview) and helps install [CC Switch](https://github.com/farion1231/cc-switch). No server URL to enter or WorkBuddy desktop app to install.
- **Keep your current setup.** Choose a model marked `（WBLink）` when you want CodeBuddy. Select your usual model to switch back. **Settings → Disconnect** removes the WBLink integration.
- **Choose models and see usage.** Start with up to 18 recommended routes, then select others from your account catalog. Check image input support, reported credits, success rate, median time to first token and recent requests by model.
- **Route requests locally.** WBLink runs on your PC. The project operates no relay server. Codex still manages file edits, commands and approvals.

> [!IMPORTANT]
> **Where your data goes when you select a WBLink model**  
> Codex → CC Switch → WBLink → CodeBuddy Code CLI on your PC → CodeBuddy online service.  
> Prompts, context, attachments and tool results may leave your PC. Share only authorized content. Calls may cost credits.

<details>
<summary><strong>Security and privacy · Closed source · Unsigned Windows installers</strong></summary>

CodeBuddy handles sign-in. WBLink reads the CLI model catalog and writes local usage records. Installing dependencies and checking for updates also require network access. The update manifest is signed separately. [Check the download and review data handling](GUIDE.en.md#security-and-privacy).

</details>

## Downloads

| Platform | Status | Installer |
| --- | --- | --- |
| Windows x64 | 1.6.6 stable | [Online.exe · 0.83 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.6/WBLink-1.6.6-Windows-x64-Online.exe) (recommended) or [Setup.exe · 46.47 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.6/WBLink-1.6.6-Windows-x64-Setup.exe) |
| macOS | **Planned** | No download available |

Online.exe downloads Python and Node.js. If those downloads fail, use Setup.exe, which includes both runtimes. First-time setup and sign-in still require internet access.

## Setup

1. **Sign in to Codex** on Windows x64. Check that your usual models are available and that your account has CodeBuddy CLI access.
2. **Run the [online installer](https://github.com/Solo-T/WBLink/releases/download/v1.6.6/WBLink-1.6.6-Windows-x64-Online.exe)**. Follow **Home** to prepare CC Switch and sign in to CodeBuddy. If asked, add WBLink under **Codex → Aggregation** in CC Switch and keep your original default provider.
3. **Reopen Codex** after WBLink shows the synced count. In a new chat, choose a model marked `（WBLink）`. Keep both tray apps running.

[Full guide](GUIDE.en.md) · [Verify downloads](https://github.com/Solo-T/WBLink/releases/tag/v1.6.6)

## Feature preview

**Home and Models** · Check setup progress and sync only the models you want.

![WBLink Home and Models](assets/overview.en.png)

**Usage and Settings** · Compare request outcomes, switch themes and manage updates.

![WBLink Usage and Settings](assets/usage.en.png)

*WBLink 1.6.3 screens with sample data. Your catalog and costs will vary.*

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
<summary><strong>Known limitations and test coverage</strong></summary>

- The previous Windows image test passed on 16 of 18 routes. The protocol rejected the **Claude Sonnet 5.5** reply. **Hy4** missed the exact color sequence. The instructions have been adjusted, but these routes still need live retesting. The 1.6.6 live test covered Astra tool calls. Image tests were not repeated.
- A clean Windows profile passed installation, sign-in, automatic provider registration and manual aggregation confirmation. Final catalog generation still needs to be tested in a fresh environment with Codex signed in. An existing installation listed all 18 routes after restart.
- Vision means image input. It does not guarantee image generation or audio and video support. Public summaries and their display depend on the provider and Codex.

</details>

## Roadmap

- [x] Windows tray app, English and Chinese interface, and automatic updates
- [x] CC Switch aggregation, model catalog sync, and local usage statistics
- [ ] macOS desktop app (planned, no release date yet)
- [ ] Verify setup, aggregation and model switching on both platforms

## Help and feedback

[Installation and usage](GUIDE.en.md) · [Troubleshooting](FAQ.en.md) · [Release history](CHANGELOG.en.md) · [Report a problem](https://github.com/Solo-T/WBLink/issues)

Issues are public. Remove credentials, account details and project content before posting. WBLink is an independent third-party tool with no affiliation to OpenAI, Tencent or the CC Switch team.
