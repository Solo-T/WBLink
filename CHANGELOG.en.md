[简体中文](CHANGELOG.md) · **English**　|　[Home](README.en.md) · [Guide](GUIDE.en.md) · [FAQ](FAQ.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink changelog

## [1.7.3](https://github.com/Solo-T/WBLink/releases/tag/v1.7.3) · Windows x64

- Setup includes Python and Node.js. Install Codex Desktop first. Initial setup requires internet access. New setups target CC Switch 4.0.61, CodeBuddy Code 2.191.6 and Codex CLI 0.180.0.
- Availability follows the account catalog. Removed models require explicit reselection. A cross-provider task without readable input returns 422. Start in a WBLink parent window or use the optional local dispatcher.
- Fixes cover repeated images in new orders and PowerShell execution in isolated tasks. High-effort multi-image requests get at least 90 seconds for initial progress within the overall deadline. Read-only ThreeQian dispatch supports separate OAuth login.
- Managed Codex slots and background sample blocking are off by default. Background calls may use credits. Cancellation costs may be unknown. Queue timeouts can return 503. WBLink does not resubmit when billing is uncertain.

## [1.7.2](https://github.com/Solo-T/WBLink/releases/tag/v1.7.2) · Windows x64

**Search for `6.3` in Models to find GPT-6.3 Astra.** New installations select and pin GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5. Search by name or model ID without losing selections outside the results. If Astra is missing, check your CodeBuddy account access and click **Reload**.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

The defaults reflect live tests on 1.7.1. Version 1.7.2 was tested offline for search, selection, sync, upgrades and rollback. No new model calls were made.

## [1.7.1](https://github.com/Solo-T/WBLink/releases/tag/v1.7.1) · Windows x64

Four concurrent workers and progress events for long waits. Improved tool continuation, manual compaction and duplicate prevention after a failed turn. Isolated tests covered three subagent target models and read-only MCP. Confirm permissions for your own business tools.

The Codex 0.179.0 subagent picker showed up to 16 entries in our tests. With nine official entries first, the next seven slots prioritize the following enabled, available routes. Ordering never enables a model.

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

Use a full ID for a synced model outside the list. Entry 17 worked with `codex -m "ccs-wblink/claude-sonnet-4.6"` in our test catalog. Check that the ID exists in yours.

Local HTTP replay used 2,900 requests per version and configuration. Compared with 1.7.0, total P99 fell from 23.35 to 23.09 ms in memory and from 31.69 to 21.48 ms with persistence. In memory, connection P99 rose 1.28 ms while parsing, dispatch and writing improved. A prior 1.23 ms total P99 regression received a limited waiver after tracing connection scheduling. These measurements exclude cloud inference.

Start with **GPT-6.2 Sol or Claude Sonnet 5.5**. GPT-6.3 Astra can cost more. Claude Haiku 5.5 missed a reordered image pair once and passed a fresh run. Check image order yourself. Earlier tests covered only single images on MiniMax M3.1 Flash and saw slow compaction on GLM-5.4. We do not recommend Opus 5.5, Luna, GLM-5.3 Flash or DeepSeek V4.1 Flash. Kimi K2.8 Preview may lose identifiers across turns. Nonzero exits remain unverified on Kimi. Echo has been removed. Other routes lack full validation on this version.

## 1.7.0 · Pre-release

**[Pre-release · v1.7.0-preview](https://github.com/Solo-T/WBLink/releases/tag/v1.7.0-preview)** · Windows x64 · [Previous stable 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

Install this preview manually. It displays 1.7.0 in the app. If a later stable build also displays 1.7.0, install that build manually. The stable updater only offers higher versions.

<details>
<summary>Downloads, SmartScreen and file verification</summary>

The EXEs are unsigned (no Authenticode). Windows SmartScreen may show a warning. Verify the source and compare the full SHA-256 against [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) before running. Stop if they differ. VirusTotal links look up the file hash. No scan result is claimed.

| Installer | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [Look up hash](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [Look up hash](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

</details>

- Uses the official CLI's ACP entry. Handles namespaced tools, additional tool lists and result association. Compaction blocks tool execution and asks for history if context cannot be recovered.
- Prevents resubmission of a failed dispatch in the same turn. Cancellation signals the CLI and retires the affected worker. Model identity is checked before success.
- Selects models from the local catalog. The two core batches covered ten routes. Six completed their assigned tasks with different coverage. These are desktop engine checks using synthetic files and images, not an assurance of equivalent performance in every GUI workflow.

| Choice | Routes | 1.7.0 observations |
|---|---|---|
| Recommended defaults | GPT-6.2 Sol, Claude Sonnet 5.5 | 15 submissions each. Passed ten tool actions, nonzero exit detection, three image rounds, cancellation, worker restart and manual compaction |
| Higher cost | GPT-6.3 Astra | Passed the same checks at 4.34× on the test account. Extended sessions need a separate test |
| Limited coverage | MiniMax M3.1 Flash | Passed file work, single-image input and compaction. No multi-image test |
| Allow extra time | Claude Haiku 5.5, GLM-5.4 | Haiku passed image ordering. Five responses on turn three took about 118 s combined. GLM had single-image coverage and took about 60 s to compact |
| Not recommended | Claude Opus 5.5 | An extra command after ten actions was denied. Final response incomplete, compaction untested. Slowest request around 94 s |
| Not recommended | GPT-6 Luna, GLM-5.3 Flash IOA, DeepSeek V4.1 Flash | Luna missed a reread and a single image. GLM failed the second round reversal. DeepSeek missed the reread and repeated-image order on turn three across sessions |

**Other routes**　Echo auto-selects models and has been removed. Kimi K2.8 Preview is not recommended and remains opt-in with a red warning about unreliable ID recall across turns. Nonzero exit handling has not been retested live on Kimi. GLM-5.3-IOA stopped on `invalid_args` before the validation update and has not been retested since. Other older routes, including GPT-6.2 Astra, have not been revalidated for 1.7.0. Start with the recommended defaults.

### Data and billing

`Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service`

WBLink runs up to two concurrent ACP workers. The project operates no relay. Selected context, tool outputs and images go to the official service. Send only material you have permission to share. The official CLI handles sign-in and may cache images locally. WBLink records usage in a local `usage.jsonl`. Charges for cancelled requests may be unknown. Check your provider statement for final billing.

This independent, closed-source tool has no official affiliation. See `Licenses` and the runtime notices for third-party terms.

See the [guide](GUIDE.en.md) for rollback. Older entries describe their original releases.

## [1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9) · Subagents and tool calls

- Improves initial assignments, follow-ups and replies for Codex v2 subagents. Start from a WBLink model. If the parent provides no readable task text, WBLink stops before contacting CodeBuddy.
- Fixes repeated lookups during a single read-only directory check. Improves multi-turn tool calls, image handling and cache usage reporting. Switching models may trigger a separate context compaction request. Failed requests can incur charges.
- Eight routes are recommended by default. Upgrading keeps your selection. See Models for individual checks and known issues. Raw audio and video input remain unavailable. Media generation tools may cost extra.

**Upgrade**　Once tasks finish, use **Settings → Check now**, download the update and restart WBLink. Review the selected models, sync to CC Switch, save your work and fully restart Codex.

## [1.6.8](https://github.com/Solo-T/WBLink/releases/tag/v1.6.8) · CodeBuddy media and model checks

- Generate and edit images or make short videos from text or one reference image. Confirm each job in WBLink. Generation may be billed separately. [Media guide](GUIDE.en.md#media)
- Added duplicate protection for matching media requests across reconnects and model changes. Improved multi-step calls and image handling.
- Hy4 and Claude Opus 5.5 join the 18 recommendations. Both Gemini routes remain optional after raw audio and video input failed through the CLI. Existing selections stay in place.

## [1.6.7](https://github.com/Solo-T/WBLink/releases/tag/v1.6.7) · Tested model recommendations

- Updated tool calls and multi-step result handling for CC Switch 4.0.60 and Codex 0.179. First-time setup verifies the official 4.0.60 MSI and leaves existing installs in place.
- The **Recommended** badge marks 18 routes that passed a ten-step tool chain, image input, a 96-turn synthetic history and local media tool checks. Red warnings flag known issues. Availability, speed and charges vary by account, network and upstream service.
- Existing selections are preserved. To use the new set, choose **Models → Reset → Sync to CC Switch**, then restart Codex if prompted. To update WBLink, finish any running tasks and choose **Settings → Check now**.

## [1.6.6](https://github.com/Solo-T/WBLink/releases/tag/v1.6.6) · Astra tool calls and retry errors

- Improved Astra follow-ups after multiple tool calls. WBLink now shows the model the tool name and arguments for recognized calls in the history, reducing the chance of copying internal wrappers.
- When WBLink blocks a duplicate retry, it preserves the original failure category, such as an undeclared tool or invalid arguments. Separate tool rounds can still consume credits.
- On 1.6.5, finish active tasks, then open **Settings → Check now → Download → Restart to update**. Keep your existing CC Switch configuration.

## [1.6.5](https://github.com/Solo-T/WBLink/releases/tag/v1.6.5) · Restore from the tray

- Fixed a window that could stay minimized after clicking the tray icon or launching the desktop shortcut. Clicking × still hides the window in the tray.
- If the old panel is inaccessible, finish active tasks, quit from the tray and run the new installer. Otherwise choose **Settings → Check now → Download → Restart to update**.

## [1.6.4](https://github.com/Solo-T/WBLink/releases/tag/v1.6.4) · Recovery after End task

- The background service releases its port after active tasks finish if the launcher exits unexpectedly.
- The installer checks ownership before asking an orphaned service from a standard 1.6.3 installation to quit.

## [1.6.3](https://github.com/Solo-T/WBLink/releases/tag/v1.6.3) · Model catalog and appearance

- The new window waits for the old window to exit during an update. Codex shows one `（WBLink）` suffix.
- Model names and order follow the last complete local CodeBuddy CLI catalog. **Models → Reload** rereads it. Review unavailable models before syncing.
- Added an independent W icon and **Settings → Appearance**. Light is the default. Your choice of light or dark persists across restarts.

## [1.6.2](https://github.com/Solo-T/WBLink/releases/tag/v1.6.2) · Home status

- Fixed false warnings when CC Switch reformatted configuration. Home refreshes after aggregation and clears outdated restart prompts when Codex restarts.

## [1.6.1](https://github.com/Solo-T/WBLink/releases/tag/v1.6.1) · Language

- **Settings → Language** supports System default, Simplified Chinese and English. System default uses Simplified Chinese on Chinese Windows and English otherwise. Changes apply immediately and persist locally without changing models or conversations.

## [1.6.0](https://github.com/Solo-T/WBLink/releases/tag/v1.6.0) · Windows preview

- Introduced the Windows tray app, CC Switch setup, model selection and local usage statistics.
