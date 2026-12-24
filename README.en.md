[简体中文](README.md) · **English**　|　[Guide](GUIDE.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

<img src="assets/WBLink.png" width="64" alt="">

# WBLink

**Save your Codex quota for work that needs a second look.** Review an architecture change with your usual model. In the same project, switch to CodeBuddy to add tests or inspect logs. Switch back for review. You choose when to switch and can keep your default provider.

[WBLink 1.7.3 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.3)

- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/WBLink-1.7.3-Windows-x64-Setup.exe) · 46.67 MiB · [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/SHA256SUMS.txt)
  - SHA-256 `0daba14e27c18319c5884d3d8a6da198ce1c10f13f4b0d52866a6536009b5ec9`

**Verify SHA-256 before installing.** Setup has no Authenticode signature. SmartScreen may show “Unknown publisher”. The update manifest is signed separately. Some scanners flagged an earlier preview. This build has a different hash and no verified VirusTotal result. Stop on a security alert or hash mismatch. Keep protection enabled.

**1.7.3 supports CC Switch 4.0.61.** Improvements cover consecutive subagent waves, reordered images and read-only MCP access. Existing users can check for updates in Settings.

Search Models by name or ID. New installations prioritize GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5 where available. If 6.3 is missing, check your CodeBuddy account catalog and reload.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

## Get started

1. Install and sign in to Codex Desktop. Verify the hash and run Setup. Python and Node.js are included. Initial component setup needs an internet connection.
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

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink keeps four ACP workers warm and normally runs six in parallel. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

Independent, closed-source software unaffiliated with the platforms. See the installed `Licenses` folder and runtime licenses. macOS is planned.
