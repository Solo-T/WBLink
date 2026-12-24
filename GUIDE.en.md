[简体中文](GUIDE.md) · **English**　|　[Home](README.en.md) · [FAQ](FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# WBLink 1.7.3 · Windows guide

**1.7.3 supports CC Switch 4.0.61.** Improvements cover consecutive subagent waves, reordered images and read-only MCP access. Existing users can check for updates in Settings.

Search Models by name or ID. New installations prioritize GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5 where available. If 6.3 is missing, check your CodeBuddy account catalog and reload.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

[WBLink 1.7.3 · Windows x64](https://github.com/Solo-T/WBLink/releases/tag/v1.7.3)

**Verify SHA-256 before installing.** Setup has no Authenticode signature. SmartScreen may show “Unknown publisher”. The update manifest is signed separately. Some scanners flagged an earlier preview. This build has a different hash and no verified VirusTotal result. Stop on a security alert or hash mismatch. Keep protection enabled.

- [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/WBLink-1.7.3-Windows-x64-Setup.exe) · 46.67 MiB · [SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/v1.7.3/SHA256SUMS.txt)
  - SHA-256 `0daba14e27c18319c5884d3d8a6da198ce1c10f13f4b0d52866a6536009b5ec9`

```powershell
Get-FileHash .\WBLink-1.7.3-Windows-x64-Setup.exe -Algorithm SHA256
```

## First connection

1. Install and sign in to Codex Desktop. Verify the hash and run Setup. Python and Node.js are included. Initial component setup needs an internet connection.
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

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink keeps four ACP workers warm and normally runs six in parallel. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

## Upgrade and rollback

Check for updates in Settings, finish your work, quit the service and restart to verify the version.

Unregister the optional dispatcher if you enabled it and restore managed slots first. Back up model selections and usage, switch to the original provider and finish active tasks. Disable automatic updates, undo integration in Settings, check that other members remain and quit WBLink. Verify and run your previous installer from Releases, then check the version and models. The 1.7.0 preview shows 1.7.0. Keep the CC Switch database.

## Concurrency and access

WBLink keeps four workers warm and normally runs six in parallel. Codex also limits each window and counts the parent. To change this, enable managed Codex slots in Settings, save work and confirm restart. Normal service exit restores managed fields by default. Hiding the window leaves the service running. Review any external edit conflicts. Start at six slots. Twelve or more can saturate the CPU.

Background sampling uses the selected model by default and may consume credits. Enable background sample blocking to limit this traffic. Large tool catalogs can increase input costs.

## Optional read-only ThreeQian dispatch

Skip this for ordinary chats. Check that the parent has connected to `3000-node-flow`. Open PowerShell beside the installed WBLink.exe. If Codex CLI is not on PATH, append `--codex` and the full path to a trusted codex.exe to both commands.

~~~powershell
.\python\python.exe -I -B -X utf8 .\app\wblink_dispatch.pyc --login-mcp 3000-node-flow --allow-read 3000-node-flow.gateway_browse_routes
.\python\python.exe -I -B -X utf8 .\app\wblink_dispatch.pyc --register --allow-read 3000-node-flow.gateway_browse_routes
~~~

The first command opens the official authorization page. Run the second only for first registration. Restart Codex. Use `wblink_list_models` to pick an exact ID and pass `model`, `task`, `cwd` and the following options to `wblink_dispatch_task`.

~~~json
{"sandbox":"read-only","inherit_mcps":["3000-node-flow"],"approve_read_tools":["3000-node-flow.gateway_browse_routes"]}
~~~

Only grant the specified read scope for one HTTPS service. The dispatcher keeps this login separate from the parent. Reauthorize on `mcp_login_required`. Review endpoint or permission conflicts before proceeding. Never preapprove writes. Use `--unregister` to remove registration. This does not revoke OAuth access.
