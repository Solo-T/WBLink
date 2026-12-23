[简体中文](FAQ.md) · **English**　|　[Home](README.en.md) · [Guide](GUIDE.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# Frequently asked questions · 1.7.0

**[Pre-release · v1.7.0-preview](https://github.com/Solo-T/WBLink/releases/tag/v1.7.0-preview)** · Windows x64 · [Stable 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

Install this preview manually. It displays 1.7.0 in the app. If a later stable build also displays 1.7.0, install that build manually. The stable updater only offers higher versions.

<details>
<summary>Downloads, SmartScreen and file verification</summary>

The EXEs are unsigned (no Authenticode). Windows SmartScreen may show a warning. Verify the source and compare the full SHA-256 against [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) before running. Stop if they differ. VirusTotal links look up the file hash. No scan result is claimed.

| Installer | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [Look up hash](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [Look up hash](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

</details>

### Can I convert CodeBuddy credits into Codex quota?

No. Requests on selected WBLink routes go to CodeBuddy. Your original route retains its own billing rules. One task may include several legitimate tool continuations.

### Why are my models missing?

Check CodeBuddy sign-in, the CC Switch proxy, Codex aggregation and WBLink membership. Reload the local catalog, review your selection and sync. Save your work, fully quit Codex and reopen it. Catalogs change. Missing routes are never silently replaced.

### What should I do about errors or slow responses?

Check the time, model, status and credits in Usage before resubmitting. If a duplicate was blocked, review files and tool results before repeating any action. If asked for full history, restore the original thread or start a new one with the current goals, constraints and finished steps. For support, share versions, sanitized error codes and reproduction steps. Keep credentials, prompts and raw logs private.

### Which inputs work?

Check the local catalog for text and image support. Text-only routes reject images locally. Native audio, video and media generation are outside this bridge release. Codex built-in tools have their own capabilities. One image test cannot establish long-session, subtask or other client behavior.

### Data and billing

`Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service`

WBLink runs up to two concurrent ACP workers. The project operates no relay. Selected context, tool outputs and images go to the official service. Send only material you have permission to share. The official CLI handles sign-in and may cache images locally. WBLink records usage in a local `usage.jsonl`. Charges for cancelled requests may be unknown. Check your provider statement for final billing.

This independent, closed-source tool has no official affiliation. See `Licenses` and the runtime notices for third-party terms.

### Which routes can I choose?

| Choice | Routes | 1.7.0 observations |
|---|---|---|
| Recommended defaults | GPT-6.2 Sol, Claude Sonnet 5.5 | 15 submissions each. Passed ten tool actions, nonzero exit detection, three image rounds, cancellation, worker restart and manual compaction |
| Higher cost | GPT-6.3 Astra | Passed the same checks at 4.34× on the test account. Extended sessions need a separate test |
| Limited coverage | MiniMax M3.1 Flash | Passed file work, single-image input and compaction. No multi-image test |
| Allow extra time | Claude Haiku 5.5, GLM-5.4 | Haiku passed image ordering. Five responses on turn three took about 118 s combined. GLM had single-image coverage and took about 60 s to compact |
| Not recommended | Claude Opus 5.5 | An extra command after ten actions was denied. Final response incomplete, compaction untested. Slowest request around 94 s |
| Not recommended | GPT-6 Luna, GLM-5.3 Flash IOA, DeepSeek V4.1 Flash | Luna missed a reread and a single image. GLM failed the second round reversal. DeepSeek missed the reread and repeated-image order on turn three across sessions |

**Other routes**　Echo auto-selects models and has been removed. Kimi K2.8 Preview is not recommended and remains opt-in with a red warning about unreliable ID recall across turns. Nonzero exit handling has not been retested live on Kimi. GLM-5.3-IOA stopped on `invalid_args` before the validation update and has not been retested since. Other older routes, including GPT-6.2 Astra, have not been revalidated for 1.7.0. Start with the recommended defaults.

## Disconnect and roll back

Back up your model selection and usage, switch to the original provider and wait for tasks to finish. Choose **Settings → Disconnect**, verify the other aggregation members, then quit WBLink. To downgrade, download an earlier release, verify its hash and run it. Check the version, default provider and model list. Keep the CC Switch database intact.
