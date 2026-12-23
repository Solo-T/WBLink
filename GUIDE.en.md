[简体中文](GUIDE.md) · **English**　|　[Home](README.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink 1.7.0 for Windows

**[Pre-release · v1.7.0-preview](https://github.com/Solo-T/WBLink/releases/tag/v1.7.0-preview)** · Windows x64 · [Stable 1.6.9](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9)

Install this preview manually. It displays 1.7.0 in the app. If a later stable build also displays 1.7.0, install that build manually. The stable updater only offers higher versions.

The EXEs are unsigned (no Authenticode). Windows SmartScreen may show a warning. Verify the source and compare the full SHA-256 against [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/SHA256SUMS.txt) before running. Stop if they differ. VirusTotal links look up the file hash. No scan result is claimed.

| Installer | SHA-256 | VirusTotal |
|---|---|---|
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Online.exe) · 0.92 MiB | `a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6` | [Look up hash](https://www.virustotal.com/gui/file/a1c4383354c0376f4aeca225ca7d3cf3116e276fa9fb7886fc64ef64e23c5ff6/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.0-preview/WBLink-1.7.0-Windows-x64-Setup.exe) · 46.56 MiB | `4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2` | [Look up hash](https://www.virustotal.com/gui/file/4574ece648d6636bc1968e95df1777f66892b350a48e89e6bda5b64f916078d2/detection) |

## Before installing

Sign in to Codex on Windows x64, confirm your existing models are available and prepare an account with access to CodeBuddy Code CLI. Keep your existing CC Switch configuration. Tests used CC Switch 4.0.60 and CodeBuddy Code CLI 2.191.3.

Use the table above to download one installer and the matching `SHA256SUMS.txt`. Choose **Online** (about 0.92 MiB) on a reliable network or **Setup** (about 46.56 MiB, includes Python and Node.js) if runtime downloads are difficult. Both require internet access for sign-in and model use. Open PowerShell in Downloads. Compare the entire hash for the matching file. Stop if it differs.

```powershell
Get-FileHash .\WBLink-1.7.0-Windows-x64-*.exe -Algorithm SHA256
```

## Connect

1. **Start WBLink.** Follow the home screen to prepare components. If CC Switch is missing, complete its installer and start it once. Sign in to CodeBuddy in the official window. Review the local model catalog.
2. **Confirm aggregation.** If WBLink already shows a synchronized model count, continue. Otherwise, if prompted, open **Codex → Aggregation** in CC Switch. Add WBLink, switch to aggregation mode and keep the existing default provider. Keep OpenAI Official if you previously used the official account.
3. **Save your work and restart Codex.** Select a model marked **(WBLink)**. Try a nonsensitive question and check the model and result on the Usage page. Even this first test may cost credits.

## Everyday use

- In **Models**, reload the local catalog. Upgrades preserve saved choices. For the current recommendations, choose **Reset**, review your selection and **Sync to CC Switch**. Restart Codex if prompted.
- **Usage** shows local records. Tool continuations can create several submissions in one conversation. Match credits to receipts. Review tool results and file changes before approving more work.
- **Settings** includes language, appearance and updates. Closing the window keeps WBLink in the tray. Click its tray icon to restore it. Choose Quit to stop the service.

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

## Disconnect and roll back

Back up your model selection and usage, switch to the original provider and wait for tasks to finish. Choose **Settings → Disconnect**, verify the other aggregation members, then quit WBLink. To downgrade, download an earlier release, verify its hash and run it. Check the version, default provider and model list. Keep the CC Switch database intact.
