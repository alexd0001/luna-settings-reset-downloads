# Installation and operating guide

**LUNA Settings Reset Beta 0.3.0 · macOS only**
Author: **trinidub** · Support: **alex@trinidub.de**

[Public overview](https://github.com/alexd0001/luna-settings-reset-downloads) · [Latest downloads](https://github.com/alexd0001/luna-settings-reset-downloads/releases/latest)

## Selective reset and named backups

Choose the settings areas explicitly: **Workspace**, **LUNA preferences (plist/cache)** and/or **LUNA settings JSON**. Preferences and JSON are selected by default; Workspace is optional. Only resetting Workspace requests a new sign-in. The plist preference cache is cleared only when the plist area is selected.

To save a working setup without resetting anything, enter a label such as **Stable studio setup** and choose **Schedule backup after LUNA quits**. The helper waits for LUNA to close, then copies the checked areas; the original settings and preference cache stay unchanged. Select all three areas for a complete settings snapshot. A fresh dated folder is created on the Desktop, so reusing a label never overwrites an older backup.

New backups record their exact scope and completion state. Restoring a selective backup touches only its recorded areas, leaving all unselected settings alone. A new safety backup is made first. A selected item absent from a snapshot remains absent after restore. Legacy backups without scope metadata retain their original full-three-area restoration behavior. Incomplete snapshots are refused for automatic restoration.

Backups remain local and may include account/workspace data. They are not session or audio backups. The helper never schedules work just because it is installed or opened, never quits LUNA automatically, and never resumes an interrupted scheduled operation.

## Before you start

Use this utility when you intend to reset LUNA’s global preferences or return to a previous settings snapshot. A status check does not identify the cause of a LUNA exit hang, and a reset may not resolve it.

You need macOS, LUNA 3.1.2+ and Node.js 22+. Install Node separately if needed; the setup does not download it. Keep independent backups of important sessions and media. Backups and temporary restore copies need available disk space.

## First-time installation

1. Download the named `.lunaaddon`, the macOS Setup ZIP and, optionally, `SHA256SUMS.txt` from the release’s **Assets** section.
2. Extract the **entire ZIP**. Leave `Install.command`, `installer.mjs`, `payload/` and the launcher together until setup finishes.
3. Double-click **Install.command**. It opens in Terminal and explains what it installs. Enter `y` to proceed. Use your normal signed-in macOS account; do not use `sudo`.
4. Wait for the installation result. It installs a local helper, a user LaunchAgent and a launcher in `~/Applications`. No settings operation is scheduled by setup.
5. Import/open the `.lunaaddon` with LUNA. LUNA’s import workflow can also use this public download repository’s URL.
6. When macOS requests access needed for Desktop backups, review the request and grant it if you want the utility to create/read those backups. The package is not Apple-notarized; macOS may require approval in **System Settings → Privacy & Security** before running it.

You can verify downloads from Terminal in the folder containing both downloaded packages and `SHA256SUMS.txt`:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## Open the dashboard

Open **LUNA Settings Reset.app** in your home Applications folder (`~/Applications`). When LUNA is running, the launcher toggles the native Add On window; if it is already visible, invoking the launcher can hide it. Invoke it again to show it. Without LUNA, the launcher opens the local browser dashboard.

You can open **http://localhost:8792/** directly in a browser while the helper is running. Its **Open / hide LUNA window** button toggles the native window when connected to LUNA. A LUNA session does not need to be open.

The Installed table under LUNA Settings is for management. On the tested LUNA home screen, the top Add Ons menu did not have a Windows submenu; the launcher and dashboard button provide a direct route.

## Read-only checks

- **Reset status** shows whether an operation is idle, waiting, running, complete, cancelled or failed. The internal running phase may be displayed as `resetting` for either a reset or restore; read its accompanying message.
- **Status check → Refresh checks** checks the LUNA process, the three settings paths and the settings JSON syntax. A missing file is reported as missing; it does not automatically mean LUNA is broken.
- **Backups & restore → Refresh backups** lists recognized Desktop backups and the number of supported settings items found in each.

These checks and refresh buttons do not reset or restore anything. Backups that fail basic recognition are not offered for automatic restore. Additional structural checks take place before the actual restore.

## Reset LUNA settings

1. Save your work in LUNA. Review the reset paths and the sign-in notice in the dashboard.
2. In **Schedule a reset**, check the acknowledgement and type **RESET** exactly.
3. Click **Schedule reset after LUNA quits**.
4. Quit LUNA yourself. The helper does not quit it for you. If LUNA is unresponsive, macOS Force Quit is a manual option; unsaved work may be lost.
5. After LUNA has remained closed for at least three seconds, the helper moves the existing settings into a dated Desktop backup and clears LUNA’s preference domain only when that area is selected.
6. Wait until the browser dashboard reports completion. Reopen LUNA; sign in again if Workspace was reset. Reconfigure global preferences as needed.

If LUNA is already closed when you schedule the operation from the browser, it can start after the same short delay. Do not reopen LUNA before completion.

### Reset targets

Only these current-user paths are reset:

```text
~/Library/Application Support/Universal Audio/workspace
~/Library/Preferences/com.uaudio.luna.plist
~/Library/Preferences/Universal Audio/LUNAprefs.json
```

Missing items are skipped. Backups retain their `Library` hierarchy. The utility clears the macOS `com.uaudio.luna` preferences domain so cached preferences are not reused; it does not terminate the shared preferences service.

If none of the three locations exists, the helper reports that nothing was changed. It does not create an empty reset backup in that case.

## Restore a backup

1. Save your work. Under **Backups & restore**, choose the desired recognized snapshot and click **Restore …**.
2. Check the displayed backup name carefully.
3. Check the restore acknowledgement, type **RESTORE** exactly and click **Schedule restore after LUNA quits**.
4. Quit LUNA and wait for completion in the browser dashboard.
5. Reopen LUNA. Depending on the restored settings, signing in or changing preferences may be necessary.

The helper validates and stages the selected backup before replacing current settings. It first moves the current supported settings into a **new safety backup**. The selected snapshot stays unchanged.

Restore treats the snapshot as the state to return to: a supported settings item absent from the selected snapshot remains absent afterwards. It is not a merge with current settings. Symbolic links and unsupported backup structures are refused.

If an operation fails, read its message and retain the backups. The helper attempts to put previous settings back when possible and reports a safety-backup path if manual recovery is needed. Do not repeatedly schedule another operation without understanding the result.

## Cancel or check a scheduled operation

While the state is **waiting**, click **Cancel scheduled operation**. You can use the browser dashboard after closing the LUNA window.

**Closing a window does not cancel an operation.** A pending request expires after 15 minutes. It is not automatically resumed after a helper restart.

Once actual backup/reset/restore work has begun, the cancel button is disabled. Let it finish, keep LUNA closed and check the result before restarting LUNA or shutting down the helper.

## Find backups and results

Backups are stored on your Desktop in folders named **LUNA Settings Backup …**. Their contents follow the same `Library` paths as the originals.

The result remains visible at **http://localhost:8792/** and in the Add On next time it opens. **Show backup in Finder** requires the LUNA GUI connection; otherwise open the dated folder from your Desktop.

For manual recovery, close LUNA, preserve any newer settings separately, then copy the saved items back to their original paths. Reopen LUNA afterwards. Keep safety backups until you have confirmed the desired settings work.

## Common problems

| Symptom | What to check |
|---|---|
| Add On asks for the macOS helper | Extract the full Setup ZIP and run Install.command. The .lunaaddon alone cannot install the helper. |
| Node.js is missing or too old | Install Node.js 22+ separately, then rerun setup. |
| Local dashboard cannot be reached | Check that setup finished and the user helper is running. Inspect the logs below; reinstalling the helper is an option when no operation is pending. |
| An older interface appears | Save your work, quit and reopen LUNA. This tested build can retain an old Add On page/manifest in memory. |
| Window disappears when the launcher runs | The launcher toggles visibility. Invoke it again, or use the browser dashboard. |
| Operation stays waiting | LUNA may still be running. Closing a session or the Add On window does not quit the LUNA application. |
| Backup list is empty | Refresh it and check the Desktop folder/access permissions. Backups from another Mac must be copied to this Mac’s Desktop in their original structure. |
| Restore is refused | Read the reason. The utility rejects unrecognized folders, missing supported items, symbolic links and some unsafe structures. |
| Installer reports a pending operation | Cancel the waiting request, or let the active operation finish, before updating. |
| Port 8792 is already used | Check for an existing helper or conflicting local service. Avoid starting duplicate helpers. |

## Updates and removal

Before updating, cancel a waiting request or let an active operation finish. Run the new helper setup and import the matching .lunaaddon. If the Node executable used during setup has moved or been removed, reinstall the helper with a valid Node installation.

To remove the helper, first make sure no operation is active, then run:

```sh
launchctl bootout gui/$(id -u)/de.alex.luna-settings-reset
```

Using Finder, remove its LaunchAgent plist, installed runtime folder and launcher listed below. Remove the Add On through LUNA if desired. Retain Desktop backups if you may need them; uninstalling the helper does not automatically remove them.

## Installed locations

| Item | Location |
|---|---|
| Runtime | `~/Library/Application Support/trinidub/LUNA Settings Reset/` |
| Launcher | `~/Applications/LUNA Settings Reset.app` |
| User LaunchAgent | `~/Library/LaunchAgents/de.alex.luna-settings-reset.plist` |
| Logs | `~/Library/Logs/LUNA Settings Reset/` |
| Last operation status | `~/Library/Application Support/LUNA Settings Reset/status.json` |

The helper listens on the local loopback address `127.0.0.1:8792` and runs independently of LUNA. Previous runtime/launcher folders may be retained with a `.previous-…` suffix after an update. These are installation backups, distinct from the Desktop settings snapshots.

## Help and beta status

Contact **alex@trinidub.de** with the app version, macOS/LUNA versions, the operation attempted and the displayed error. Do not post passwords, API keys, complete settings backups or private session files in public issues. Review any log before sharing it.

This is an independent beta by trinidub, not an official Universal Audio product. The included macOS launcher is locally signed but not Apple-notarized. Testing used isolated fixtures; installation and real settings operations on another Mac/account still need manual evaluation. There is no guarantee that a reset fixes a LUNA hang.

[Limited evaluation permission](https://github.com/alexd0001/luna-settings-reset-downloads/blob/main/LICENSE) · [Third-party notices](https://github.com/alexd0001/luna-settings-reset-downloads/blob/main/THIRD-PARTY-NOTICES.md) · [UA’s original preference reset instructions](https://help.uaudio.com/hc/en-us/articles/360056953411-LUNA-Uninstall-Reinstall-Procedure-macOS)
