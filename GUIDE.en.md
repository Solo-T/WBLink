[简体中文](GUIDE.md) · **English**　|　[Home](README.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink 1.7.2 · Windows guide

**Search for `6.3` in Models to find GPT-6.3 Astra.** New installations select and pin GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5. Search by name or model ID without losing selections outside the results. If Astra is missing, check your CodeBuddy account access and click **Reload**.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

[WBLink 1.7.2 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.2)

**Both EXEs are unsigned (no Authenticode).** Windows SmartScreen may show “Unknown publisher” or “Windows protected your PC”. Download only from this repository and compare the full SHA-256. Stop if it differs. The update manifest is signed separately. **VirusTotal scans are pending.** The VirusTotal links are hash lookups only. No scan result has been verified.

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638/detection)
  - SHA-256 `c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b/detection)
  - SHA-256 `1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/SHA256SUMS.txt)

```powershell
Get-FileHash .\WBLink-1.7.2-Windows-x64-*.exe -Algorithm SHA256
```

## First connection

1. Install and sign in to Codex Desktop. Pick Online to fetch runtimes or Setup for bundled Python and Node.js. Both need connectivity for initial setup.
2. Follow WBLink’s home screen to prepare CC Switch and sign in to CodeBuddy. If prompted, add WBLink to Codex aggregation in CC Switch and keep your original default provider.
3. Save your work, restart Codex and select a model marked **(WBLink)**. Try a short task without project data. Charges may apply.

## Models and subagents

In Models, refresh the account catalog, select your models, sync to CC Switch and restart Codex when prompted. Upgrades preserve selections. Closing the window keeps WBLink in the tray.

The Codex 0.179.0 subagent picker showed up to 16 entries in our tests. With nine official entries first, the next seven slots prioritize the following enabled, available routes. Ordering never enables a model.

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

Use a full ID for a synced model outside the list. Entry 17 worked with `codex -m "ccs-wblink/claude-sonnet-4.6"` in our test catalog. Check that the ID exists in yours.

Start with **GPT-6.2 Sol or Claude Sonnet 5.5**. GPT-6.3 Astra can cost more. Claude Haiku 5.5 missed a reordered image pair once and passed a fresh run. Check image order yourself. Earlier tests covered only single images on MiniMax M3.1 Flash and saw slow compaction on GLM-5.4. We do not recommend Opus 5.5, Luna, GLM-5.3 Flash or DeepSeek V4.1 Flash. Kimi K2.8 Preview may lose identifiers across turns. Nonzero exits remain unverified on Kimi. Echo has been removed. Other routes lack full validation on this version.

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink supports up to four concurrent ACP workers. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

## Upgrade and rollback

Check for updates in Settings, finish your work, quit the service and restart to verify the version.

Back up model selections and usage, switch to the original provider and finish active tasks. Disable automatic updates, undo integration in Settings, check that other members remain and quit WBLink. Verify and run your previous installer from Releases, then check the version and models. The 1.7.0 preview shows 1.7.0. Keep the CC Switch database.
