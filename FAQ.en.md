[简体中文](FAQ.md) · **English**

# Troubleshooting WBLink

[Home](README.en.md) · [Releases](https://github.com/Solo-T/WBLink/releases) · [Report an issue](https://github.com/Solo-T/WBLink/issues)

## 1.6.5 restores the minimized window

- Click the WBLink tray icon or double-click the desktop shortcut to restore the same window. Clicking × still hides it in the tray.
- If the old window will not reopen, finish active tasks, right-click the tray icon, choose **Quit WBLink** and run the **1.6.5 installer**. Keep your existing installation and CC Switch settings.
- If the window still opens, choose **Settings → Check now → Download → Restart to update**.

## 1.6.4 fixes reopening after End task

Ending WBLink in Task Manager could leave the local service running. Once active work finishes, the service now releases the port if its launcher has exited. Minimizing or clicking × still keeps WBLink in the tray.

- **Already seeing “Port in use”?** For a standard 1.6.3 installation, finish active tasks and run the 1.6.4 installer directly. It checks the old launcher, installation path and ownership of both local ports before asking an orphaned service to quit. Leave other Python processes alone.
- **Still able to open WBLink?** Choose **Settings → Check now → Download → Restart to update**. For a manual install, first quit any running older version from the tray.
- If the warning persists, save your work and restart Windows. Check for other applications using port 18527 if necessary.

## Home still shows Pending after setup

If Home reports both a catalog mismatch and external provider edits, update WBLink to 1.6.2 or later. Keep the CC Switch proxy running while Home refreshes. WBLink can repair known catalog regeneration changes when the provider settings are equivalent.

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
| CC Switch will not download | Get `CC-Switch-v4.0.59-Windows.msi` from the [official release](https://github.com/farion1231/cc-switch/releases/tag/v4.0.59). Keep its exact name and place it in `%USERPROFILE%\Downloads`. Click Install CC Switch again. WBLink verifies the checksum. If verification fails, move the file aside and download it again from the official release. |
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

**A model cannot be selected.** Access depends on your account and the current catalog. Missing input limits can also disable a model. **Reset defaults** changes the selection. Click **Sync to CC Switch** to apply it.

## Requests and updates

**No reply.** Confirm both apps are running. Check **Usage → Recent requests** for a receipt before resending. Submitting again may incur a new charge.

**Credits and success rate differ.** Success rate counts completed requests and does not measure answer quality. A failed response can still incur a charge, and a complex task can use more than one call. Missing credit values are marked **Not reported**. Refer to your CodeBuddy bill.

**No reasoning summary.** Public summaries depend on the model and the Codex interface. A missing expand button does not necessarily indicate failure.

**Update check failed.** The built-in updater looks for the latest stable release. If the update manifest is unavailable, download the installer from [Releases](https://github.com/Solo-T/WBLink/releases).

## Disconnect

Switch the Codex default and subagent models to other routes. Wait until tasks finish, then choose **Settings → Disconnect** in WBLink and confirm. Review other members of the aggregation before changing CC Switch settings. To stop the local service, select **Quit WBLink and stop service**.

## Reporting problems

Include the Windows, WBLink and CC Switch versions, steps to reproduce, the affected model and input type, and a redacted error message.

**Issues are public.** Do not attach raw logs, account folders, configuration files, databases, login codes, secrets or screenshots containing private project data.
