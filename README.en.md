[简体中文](README.md) · **English**　|　[Guide](GUIDE.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**Save your Codex quota for work that needs a second look.** Review an architecture change with your usual model. In the same project, switch to CodeBuddy to add tests or inspect logs. Switch back for review. You choose when to switch and can keep your default provider.

[WBLink 1.7.2 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.2)

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638/detection)
  - SHA-256 `c26a4756783b4384648093d428cb14caff49df9226855004635a2fd496851638`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/WBLink-1.7.2-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b/detection)
  - SHA-256 `1a6a1b152a6f6d3dd099283a5be1605c162932cdb07182207e8cb6023d323a9b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.2/SHA256SUMS.txt)

**Both EXEs are unsigned (no Authenticode).** Windows SmartScreen may show “Unknown publisher” or “Windows protected your PC”. Download only from this repository and compare the full SHA-256. Stop if it differs. The update manifest is signed separately. **VirusTotal scans are pending.** The VirusTotal links are hash lookups only. No scan result has been verified.

**Search for `6.3` in Models to find GPT-6.3 Astra.** New installations select and pin GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5. Search by name or model ID without losing selections outside the results. If Astra is missing, check your CodeBuddy account access and click **Reload**.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

## Get started

1. Install and sign in to Codex Desktop. Pick Online to fetch runtimes or Setup for bundled Python and Node.js. Both need connectivity for initial setup.
2. Follow WBLink’s home screen to prepare CC Switch and sign in to CodeBuddy. If prompted, add WBLink to Codex aggregation in CC Switch and keep your original default provider.
3. Save your work, restart Codex and select a model marked **(WBLink)**. Try a short task without project data. Charges may apply.

![Workflow](assets/workflow.en.png)

## Model choices

Start with **GPT-6.2 Sol or Claude Sonnet 5.5**. GPT-6.3 Astra can cost more. Claude Haiku 5.5 missed a reordered image pair once and passed a fresh run. Check image order yourself. Earlier tests covered only single images on MiniMax M3.1 Flash and saw slow compaction on GLM-5.4. We do not recommend Opus 5.5, Luna, GLM-5.3 Flash or DeepSeek V4.1 Flash. Kimi K2.8 Preview may lose identifiers across turns. Nonzero exits remain unverified on Kimi. Echo has been removed. Other routes lack full validation on this version.

<details><summary>The 16 slots and explicit IDs</summary>

The Codex 0.179.0 subagent picker showed up to 16 entries in our tests. With nine official entries first, the next seven slots prioritize the following enabled, available routes. Ordering never enables a model.

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

Use a full ID for a synced model outside the list. Entry 17 worked with `codex -m "ccs-wblink/claude-sonnet-4.6"` in our test catalog. Check that the ID exists in yours.

</details>

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink supports up to four concurrent ACP workers. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

Independent, closed-source software unaffiliated with the platforms. See the installed `Licenses` folder and runtime licenses. macOS is planned.
