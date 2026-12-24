[简体中文](FAQ.md) · **English**　|　[Home](README.en.md) · [Guide](GUIDE.en.md) · [Changelog](CHANGELOG.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases)

# FAQ · 1.7.3

**1.7.3 supports CC Switch 4.0.61.** Improvements cover consecutive subagent waves, reordered images and read-only MCP access. Existing users can check for updates in Settings.

Search Models by name or ID. New installations prioritize GPT-6.2 Sol, Claude Sonnet 5.5, GPT-6.3 Astra and Claude Haiku 5.5 where available. If 6.3 is missing, check your CodeBuddy account catalog and reload.

Upgrades keep your selection. To switch to these four, choose **Models → Reset**, review the selection, click **Sync to CC Switch** and restart Codex if prompted. Availability depends on your account catalog and route status. Astra has a higher rate. Check image order on Haiku.

### Can I transfer Codex quota?

No. The providers meter usage separately.

Codex → CC Switch → local WBLink → CodeBuddy Code CLI (ACP) → official service. WBLink keeps four ACP workers warm and normally runs six in parallel. The project runs no relay. Selected context, images and tool outputs go upstream. Send only authorized data. The official CLI may cache images locally. Usage comes from local `usage.jsonl`. Cancellation costs can be unknown. Check your provider’s bill.

### Why are some models missing from the picker?

The Codex 0.179.0 subagent picker showed up to 16 entries in our tests. With nine official entries first, the next seven slots prioritize the following enabled, available routes. Ordering never enables a model.

1. GPT-6.2 Sol
2. Claude Sonnet 5.5
3. GPT-6.3 Astra
4. Claude Haiku 5.5
5. MiniMax M3.1 Flash
6. GLM-5.4
7. GPT-6.2 Astra

Use a full ID for a synced model outside the list. Entry 17 worked with `codex -m "ccs-wblink/claude-sonnet-4.6"` in our test catalog. Check that the ID exists in yours.

### Why is a response slow or blocked?

High-effort tasks may take time to produce text. Check usage and task status before resending. A model mismatch or a failed turn already dispatched can trigger a block. Start a new turn only after the previous task ends.

Start with **GPT-6.2 Sol or Claude Sonnet 5.5**. GPT-6.3 Astra can cost more. Claude Haiku 5.5 missed a reordered image pair once and passed a fresh run. Check image order yourself. Earlier tests covered only single images on MiniMax M3.1 Flash and saw slow compaction on GLM-5.4. We do not recommend Opus 5.5, Luna, GLM-5.3 Flash or DeepSeek V4.1 Flash. Kimi K2.8 Preview may lose identifiers across turns. Nonzero exits remain unverified on Kimi. Echo has been removed. Other routes lack full validation on this version.

The 1.7.1 local HTTP replay used 2,900 requests per version and configuration. Compared with 1.7.0, total P99 fell from 23.35 to 23.09 ms in memory and from 31.69 to 21.48 ms with persistence. In memory, connection P99 rose 1.28 ms while parsing, dispatch and writing improved. A prior 1.23 ms total P99 regression received a limited waiver after tracing connection scheduling. These measurements exclude cloud inference.

### How do I verify or roll back?

**Verify SHA-256 before installing.** Setup has no Authenticode signature. SmartScreen may show “Unknown publisher”. The update manifest is signed separately. Some scanners flagged an earlier preview. This build has a different hash and no verified VirusTotal result. Stop on a security alert or hash mismatch. Keep protection enabled.

Unregister the optional dispatcher if you enabled it and restore managed slots first. Back up model selections and usage, switch to the original provider and finish active tasks. Disable automatic updates, undo integration in Settings, check that other members remain and quit WBLink. Verify and run your previous installer from Releases, then check the version and models. The 1.7.0 preview shows 1.7.0. Keep the CC Switch database.

### Why did my subtask return 422?

Cross-provider delegation can arrive without readable task text. Start in a WBLink parent window or send the task explicitly using the [guide](GUIDE.en.md). If non-interactive approval fails or times out, check permissions and tool receipts before submitting again.
