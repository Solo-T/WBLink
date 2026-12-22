[简体中文](GUIDE.md) · **English**　|　[Home](README.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md)

# Connect CodeBuddy to Codex on Windows

**Platforms** · Windows x64 1.6.8 available · [macOS planned](#macos)

**Before you start** · On Windows x64, sign in to Codex and check that your existing models appear. You need permission to use CodeBuddy Code CLI. Keep your CC Switch configuration if you have one. This guide uses CC Switch 4.0.60.

[Installation](#first-run) · [Usage](#everyday-use) · [Security and privacy](#security-and-privacy) · [Disconnect](FAQ.en.md#disconnect)

## Choose an installer

| File | When to use it |
| --- | --- |
| **[Online.exe · 0.85 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Online.exe)** | Recommended. Downloads Python and Node.js from their official sites during setup. |
| [Setup.exe · 46.49 MiB](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/WBLink-1.6.8-Windows-x64-Setup.exe) | Includes both runtimes. First-time CodeBuddy setup, missing dependencies and sign-in still require internet access. |

Both packages provide the same features. GitHub’s **Source code** archives contain only public documentation and images.

<details>
<summary>Verify your download before running it</summary>

The EXEs are not Windows code-signed. Download from this repository’s [release page](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8). Run this command in your downloads folder and compare the result with the matching entry in [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.6.8/SHA256SUMS.txt). Do not run files with mismatched hashes.

```powershell
Get-FileHash .\WBLink-1.6.8-Windows-x64-*.exe -Algorithm SHA256
```

The app uses the signed `WBLink-Windows-x64.json` update manifest automatically.

</details>

## First run

### 1. Install WBLink and sign in

Run one installer. WBLink prepares the CodeBuddy CLI. On **Home**, click **Install CC Switch** if needed, finish the wizard and start CC Switch once. Follow prompts for missing Microsoft components.

Back in WBLink, choose **Sign in to CodeBuddy**, review the data notice and continue in the official window. Leave it open until you finish signing in. **Catalog found** means WBLink found the local model list. It does not confirm access to every model.

### 2. Check aggregation

WBLink registers its provider and selected models. If Home already shows the synced count, continue to step 3. If **Confirm aggregation** appears, follow these steps.

| Where | What to do |
| --- | --- |
| **Codex → Aggregation** | Under available providers click **+** next to WBLink. It should appear in the added list with a model count. |
| **Switch to aggregation mode** | If Codex is still in direct mode, click this button and confirm your original default provider. Keep **OpenAI Official** if you previously used the official account. |
| **WBLink → Home** | Wait for CC Switch to generate the catalog. Confirm the synced model count. |

Keep WBLink as a member, not the default provider. If the model list is unavailable, check your Codex sign-in and default provider. [Troubleshooting](FAQ.en.md) · [CC Switch aggregation guide](https://github.com/farion1231/cc-switch/blob/v4.0.60/docs/guides/aggregation-mode-guide-zh.md)

![Home steps and selectable models with sample data](assets/overview.en.png)

### 3. Choose a model in Codex

Save your work and fully quit and reopen Codex. Open a new chat and select any model ending in `（WBLink）`. Choose your usual model whenever you want to switch back.

![Illustration of the model picker and a sample chat](assets/codex-demo.en.png)

**Check the connection.** First check the suffix without sending a message. To test a real reply, try “How do I remove duplicates from a Python list while keeping the original order?” Then check **Usage → Recent requests**. This can cost credits. If you see no reply, check [troubleshooting](FAQ.en.md#requests-and-updates) before resending.

## Switch models in the same project

Suppose saving sometimes creates duplicate records. First check that you can share the relevant project content with each service, then pick a model for each task.

1. **Find the cause.** In your Codex project, choose a model from your existing OpenAI provider, such as GPT-6.3 if you have access. Ask it to trace the save operation, identify possible duplicate submissions and review the proposed fix.
2. **Add a regression test.** Save your changes and start a new chat in the same project. Choose a model marked `（WBLink）`. Try asking “Look at the current diff and add a regression test that checks that clicking Save twice creates only one record.”
3. **Review the result.** Select your usual model again for the final review. You can leave the integration and your CC Switch default provider in place.

Point the new chat to the relevant files, changes or acceptance criteria. Don’t assume it has the previous chat history. Each service tracks usage separately. WBLink’s Usage page only covers requests routed through WBLink.

## Everyday use

| Task | Steps |
| --- | --- |
| Choose models | Scroll through **Models**, tick your choices, then click **Sync to CC Switch**. To restore the preset selection click **Reset** and sync again. Restart Codex when prompted. |
| Compare options | Each model lists suggested tasks, limitations, input type and its account rate when available. A multiplier is not a per-request cost. |
| Review usage | Filter **Usage** by model to check reported credits, success rate, median time to first token and recent requests. |
| Update | In **Settings**, check for updates or enable automatic downloads. The updater follows stable releases. Verified downloads are installed on the next launch. |
| Stop temporarily | **Settings → Quit WBLink and stop service** keeps your configuration. |
| Remove the integration | Move your default and subagent models back to other providers, then choose **Settings → Disconnect**. [Full instructions](FAQ.en.md#disconnect) |

**Model changes.** **Models → Reload** reads the last complete local catalog. If a selected route disappears, review your selection and sync again. A refresh does not make a paid request. Image input depends on the model.

**Tray and updates.** Keep WBLink and CC Switch running. Minimize or click × to hide WBLink. Click its tray icon to restore it. To update now, choose **Settings → Check now → Download → Restart to update** after tasks finish. If the window will not reopen, right-click the tray icon, choose **Quit WBLink** and run the [current installer](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8).

**Preferences.** Choose **Settings → Appearance** for light (default) or dark. **Settings → Language** offers System default, Simplified Chinese and English. Both choices persist.

![Usage and Settings showing sample values](assets/usage.en.png)

**Reading the numbers.** Success rate excludes cancellations. Median time to first token uses successful requests with timing data. A missing credit value means **Not reported**, not zero. The screenshots use sample data from the 1.6.3 interface.

<a id="media"></a>

## Generate or edit media

1. In Codex, select a WBLink model and start a message with one of the examples below. Plain requests such as “Generate an image of a green paper plane” also work.
2. Check the selected model, tool and prompt in the WBLink dialog. Approve once to send the description and any attached reference to CodeBuddy. The default is **No** and the dialog expires after 90 seconds. Declining stops the media request.
3. Open the file link in the reply or choose **Usage → CodeBuddy media → Open folder**.

| Task | Example | Attachment in this message |
| --- | --- | --- |
| Generate an image | `@wb-image Green paper plane on a cream background` | None |
| Edit an image | `@wb-edit Change the plane to blue` | One PNG, JPEG or WebP |
| Generate a short video | `@wb-video The paper plane glides over a lake` | Optional single reference image |

Attach the image in the current message. A filename or earlier message will not supply the reference. ImageGen and VideoGen are CodeBuddy tools. They do not establish a chat model’s native media capabilities. Raw audio and video input, speech transcription and standalone audio generation are unavailable through this integration.

**Costs and interruptions.** Inference and generation may be charged separately, including with Hy4. An unreported cost is unknown. After submission, closing the client may not cancel a job. Check the output folder and provider usage before submitting again. WBLink does not automatically retry. It blocks matching jobs for 30 minutes across conversations and model changes when the mode, normalized prompt and reference bytes match. A changed prompt or re-encoded file can count as a new job.

<a id="route-checks"></a>

## How to read model badges

**Recommended** means the route passed this release’s checks. Updates keep your choices. Click **Reset** in Models, review the changes, then sync to CC Switch to adopt the new list. Save your work before restarting Codex. With CC Switch 4.0.60, WBLink can open CC Switch so you can confirm the restart there. If no prompt appears, quit and reopen Codex manually.

- The Windows checks used a real Codex app-server and isolated profiles. Each recommended model completed ten sequential read-only tool calls and returned the correct first and last values. An isolated port simulated aggregation forwarding without changing the active CC Switch configuration.
- Each route read a random image, retrieved three values from a synthetic 96-turn history with an image, and used a local test tool to inspect two video frames and an audio measurement. This does not test raw audio or video input. Each recommended route separately passed at least one live media generation task.
- The median time for the ten tool steps had to be at most 8 seconds per step. The long-context image response had to start within 30 seconds. These are test thresholds on one machine. They do not predict your network speed.
- In a sample of 21 generation tasks, the provider usage list showed 20 image and one video entries, matching the output counts. This does not verify each final charge. Failed requests may still incur costs.

**Red warnings** describe known issues. A model without a badge may still be selectable. New catalog entries require verification before they can be recommended.

## Security and privacy

| Activity | What happens |
| --- | --- |
| Model requests | Codex → CC Switch → local WBLink → local CodeBuddy CLI → CodeBuddy service. The WBLink project runs no relay server. Prompts, chat context, attachments and tool results may be sent to CodeBuddy. |
| Sign-in and configuration | Sign in through CodeBuddy. WBLink reads its local model catalog and manages its provider and aggregation entries in CC Switch and the Codex catalog. Keep your account folder private. |
| Installation and updates | The online installer downloads runtimes from python.org and nodejs.org. Setup may also contact npm, Microsoft and GitHub. Updates come from GitHub Releases. |
| Verification | The app is closed source. The update manifest is signed, while the EXEs have no Windows Authenticode signature. Compare SHA-256 with the [release file list](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8). A matching hash verifies the file against the published copy, not its safety. |

WBLink records usage metadata such as timestamps, request IDs, models, reported credits and latency in `%LOCALAPPDATA%\WBLink\usage.jsonl`. The [CLI](https://www.codebuddy.cn/docs/cli/overview) and [CC Switch](https://github.com/farion1231/cc-switch/blob/v4.0.60/LICENSE) are installed separately and retain their own terms. The installed app includes third-party notices in `Licenses` and `python/LICENSE.txt` for Node.js, npm, WebView2 SDK and Python.

Usage is based on local receipts. Blocking duplicate submissions and background samples cannot guarantee a single charge per task. Tool rounds and resubmissions may incur additional charges. Check your CodeBuddy bill for final amounts.

WBLink is an independent utility. Product and model names identify compatible services. No affiliation, endorsement or third-party account rights are implied. Check the [CodeBuddy terms](https://www.codebuddy.cn/agreement/), particularly sections 6.5 and 8.2, and your organization's policies before connecting. If your permissions are unclear, confirm with the provider first.

## macOS

**Planned.** Only Windows x64 installers are available today. There is no Mac download or release date yet. The instructions above apply to Windows only.
