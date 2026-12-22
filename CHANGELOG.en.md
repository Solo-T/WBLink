[简体中文](CHANGELOG.md) · **English**　|　[Home](README.en.md) · [Guide](GUIDE.en.md) · [All releases](https://github.com/Solo-T/WBLink/releases)

# WBLink changelog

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
