[简体中文](README.md) · **English**　|　[Guide](GUIDE.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**Save your Codex quota for work that needs a second look.** Review an architecture change with your usual model. In the same project, switch to CodeBuddy to add tests or inspect logs. Switch back for review. You choose when to switch and can keep your default provider.

[WBLink 1.7.1 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.1)

- [Online.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/WBLink-1.7.1-Windows-x64-Online.exe) · 0.96 MiB · [VirusTotal](https://www.virustotal.com/gui/file/664259982634946df1f31e27940d21f8172cf09d2d07dc7ffd4a5f94490e4f13/detection)
  - SHA-256 `664259982634946df1f31e27940d21f8172cf09d2d07dc7ffd4a5f94490e4f13`
- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/WBLink-1.7.1-Windows-x64-Setup.exe) · 46.60 MiB · [VirusTotal](https://www.virustotal.com/gui/file/9c7ef27efe26380cb1da255315d0420808ab696b9e037569cf27166485c3b75b/detection)
  - SHA-256 `9c7ef27efe26380cb1da255315d0420808ab696b9e037569cf27166485c3b75b`
- [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.1/SHA256SUMS.txt)

**Both EXEs are unsigned (no Authenticode).** Windows SmartScreen may show “Unknown publisher” or “Windows protected your PC”. Download only from this repository and compare the full SHA-256. Stop if it differs. The update manifest is signed separately. **VirusTotal scans are pending.** The links below are hash lookups only. No scan result has been verified.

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
