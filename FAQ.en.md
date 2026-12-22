[简体中文](FAQ.md) · **English**

# Troubleshooting WBLink

[Home](README.en.md) · [Full guide](GUIDE.en.md) · [Download](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9) · [Report an issue](https://github.com/Solo-T/WBLink/issues)

[Installation](#installation) · [Sign-in and aggregation](#sign-in-and-aggregation) · [Requests and updates](#requests-and-updates) · [Disconnect](#disconnect)

## Why did my subagent receive no task text?

After upgrading, sync your models to CC Switch and fully restart Codex. Start a new conversation with a WBLink model and delegate a self-contained task. Some parents provide only a protected payload. WBLink stops before inference if the text is unavailable. You can send the task directly in a regular chat.

## Why do I see multiple usage entries for one message?

A model may request a tool and then read the result in a second inference. Switching models may also compact the conversation using the previous model. Compare the timestamps and models in Usage before resubmitting. The provider determines the final charge.

## Why can Hy4 generate a video but not read a video file?

CodeBuddy routes generation to a separate tool, which may incur charges even for zero-rate chat. Direct video and audio input require a different interface. Gemini 3.1 Pro and 3.5 Flash failed the raw input checks through this CLI and are excluded from the defaults. This result applies to this connection only. [Media guide](GUIDE.en.md#media)

## Is there a Mac version?

A macOS version is planned. There is no download or release date yet. These troubleshooting steps apply to WBLink 1.6.9 on Windows x64.

## Why are my models different after updating?

WBLink keeps your existing selections, including routes that now have warnings. To switch to the tested set, select **Models → Reset → Sync to CC Switch** and restart Codex if prompted. Models missing from your account or missing image support may reduce the count below 8. [Test scope](GUIDE.en.md#route-checks)

## Duplicate request blocked

Codex may retry an interrupted response. When WBLink blocks a match, it makes no additional CodeBuddy call for that retry. The original request may already have consumed credits.

Read the first part of the error, then check **Usage → Recent requests**. If a tool was unavailable or its arguments were invalid, check which changes already took effect. Specify the remaining work and available tools before continuing. Avoid repeated submissions. A new turn can incur charges. Check your CodeBuddy bill for final amounts.

## The tray icon is present but the window is missing

Click the tray icon once or double-click the desktop shortcut. If an older version stays minimized, wait for tasks to finish, right-click its tray icon, choose **Quit WBLink**, and run the [current installer](https://github.com/Solo-T/WBLink/releases/tag/v1.6.9). Keep your existing CC Switch configuration.

## Port in use after End task

Check for an older WBLink instance in the tray. Quit it once work finishes. For an orphaned service from a standard 1.6.3 installation, the current installer can request a clean shutdown after verifying ownership. Leave other Python processes alone. Save your work and restart Windows if needed. A persistent conflict may mean another application is using port 18527.

## Home still shows Pending after setup

If Home reports both a catalog mismatch and external provider edits, install the current stable release. Keep the CC Switch proxy running while Home refreshes. WBLink can repair known catalog regeneration changes when the provider settings are equivalent.

If the warning remains, check your original default provider, WBLink membership and any manual edits to provider settings or model lists. Keep your configuration. Share only version numbers and redacted messages in a report. Never upload databases, tokens or sign-in files.

## Model names or availability differ from CodeBuddy

1. Compare with `/model list` in the [CodeBuddy CLI](https://www.codebuddy.cn/docs/cli/slash-commands) using the same account and profile. WBLink reads the last complete local CLI catalog. It does not query the cloud on every refresh.
2. Choose **Models → Reload**. Review missing routes and select the models to keep, then sync to CC Switch. Do not remove your main provider. Restart Codex if its list is cached.
3. If the catalog is missing, check sign-in. A temporary read failure preserves saved choices. No substitute model is selected for an old conversation.

## Update or change the theme

Finish active work and choose **Settings → Restart to update** after downloading. For an unresponsive older window, use the tray's Quit action before launching the installer manually. **Settings → Appearance** defaults to light and remembers dark mode.

## Change the language

Open **Settings → Language** (设置 → 语言). Choose **English**, **简体中文**, or **System default**. To change the language of a model’s reply, ask for it in the conversation.

## Installation

| Problem | What to try |
| --- | --- |
| The online installer cannot download a runtime | Check access to python.org and nodejs.org. Alternatively use the Setup package, which includes both runtimes. CodeBuddy setup and sign-in still require a connection. |
| CC Switch will not download | Get `CC-Switch-v4.0.60-Windows.msi` from the [official release](https://github.com/farion1231/cc-switch/releases/tag/v4.0.60). Keep its exact name and place it in `%USERPROFILE%\Downloads`. Click Install CC Switch again. WBLink verifies the checksum. If verification fails, move the file aside and download it again from the official release. |
| VCRUNTIME140_1.dll is missing | Retry CC Switch setup from Home. If necessary, repair or install [Microsoft Visual C++ v14 x64](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist). Save your work before restarting Windows if prompted. |
| The window is missing | Check the hidden system tray icons. Before upgrading, wait for tasks to finish, then quit the previous version from Settings. |

## Sign-in and aggregation

**Still waiting for sign-in?** Complete the official CodeBuddy authorization and leave the sign-in window open until the catalog loads. If you closed it early, sign in again from Home. Never share the authorization URL, codes or tokens.

**WBLink appears as a provider, but the models are missing from Codex.**

1. In CC Switch, go to **Codex → Aggregation**. Viewing the tab alone does not enable the mode.
2. If WBLink is still available to add, click **+** next to it and check that it appears among the added providers.
3. If Codex is in direct mode, switch to aggregation mode and confirm your original default. Keep **OpenAI Official** if you were using your official account.
4. If CC Switch cannot read the catalog, confirm Codex is installed and signed in, and that the default provider can list models.
5. Wait until Home shows the synced count. Save your work, fully quit Codex, reopen it and look for **（WBLink）** in a new chat.

If this still fails, use **Settings → Diagnostics**. Keep your CC Switch database and Codex configuration intact.

**A model cannot be selected.** Access depends on your account and the current catalog. Missing input limits can also disable a model. **Reset** changes the selection. Click **Sync to CC Switch** to apply it.

## Requests and updates

**No reply.** Confirm both apps are running. Check **Usage → Recent requests** for a receipt before resending. Submitting again may incur a new charge.

**Credits and success rate differ.** Success rate excludes canceled requests and does not measure answer quality. A failed response can still incur a charge, and a complex task can use more than one call. Missing credit values are marked **Not reported**. Refer to your CodeBuddy bill.

**No reasoning summary.** Public summaries depend on the model and the Codex interface. A missing expand button does not necessarily indicate failure.

**Update check failed.** The built-in updater looks for the latest stable release. If the update manifest is unavailable, download the installer from [Releases](https://github.com/Solo-T/WBLink/releases).

## Disconnect

Switch the Codex default and subagent models to other routes. Wait until tasks finish, then choose **Settings → Disconnect** in WBLink and confirm. Review other members of the aggregation before changing CC Switch settings. To stop the local service, select **Quit WBLink and stop service**.

## Reporting problems

Include the Windows, WBLink and CC Switch versions, steps to reproduce, the affected model and input type, and a redacted error message.

**Issues are public.** Do not attach raw logs, account folders, configuration files, databases, login codes, secrets or screenshots containing private project data.
