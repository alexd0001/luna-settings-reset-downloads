# LUNA Settings Reset Beta — macOS setup

<img src="icon.png" alt="Reset icon" width="96">

Author: **trinidub** · Contact: **alex@trinidub.de**

**Public download repository · Development source remains private.**

[Download the latest beta release](https://github.com/alexd0001/luna-settings-reset-downloads/releases/latest)

The release contains a `.lunaaddon` for LUNA and a separate macOS Setup ZIP for its required external helper. Importing the Add On alone does not install the helper.

## Requirements

- macOS and LUNA 3.1.2 or later.
- **Node.js 22 or later, installed separately** from https://nodejs.org/. No Node runtime is included. The helper uses the Node executable present during setup; reinstall the helper if that executable moves.
- Permission to run the setup and access the Desktop when macOS requests it.

This is an independent, unnotarized beta. It is not an official Universal Audio product. Verify the download checksums before installation. A beta reset utility should be used only with independent backups.

## Installation

1. Download and extract the **entire macOS Setup ZIP**. Keep its contents together until setup is finished.
2. Open **Install.command**, review its description and confirm with `y`. Do not run it with sudo. It installs only for your signed-in user.
3. Import the separate **.lunaaddon** release asset into LUNA (or submit this public release repository through LUNA's import workflow).
4. Open **LUNA Settings Reset.app** in your home **Applications** folder. It toggles the LUNA window when LUNA is running; otherwise it opens the local browser dashboard.

The Installed table in LUNA Settings manages Add Ons; it is not a launcher. If LUNA retains the previous version in memory, quit and reopen LUNA after saving your work. The dashboard is always available at **http://localhost:8792/** while the helper runs.

The .lunaaddon cannot install the external macOS helper by itself. If the helper is missing, it displays setup instructions instead of a blank connection error.

## What the helper installs

- Runtime: `~/Library/Application Support/trinidub/LUNA Settings Reset/`
- Launcher: `~/Applications/LUNA Settings Reset.app`
- User LaunchAgent: `~/Library/LaunchAgents/de.alex.luna-settings-reset.plist`
- Logs: `~/Library/Logs/LUNA Settings Reset/`
- Last operation status: `~/Library/Application Support/LUNA Settings Reset/status.json`

The helper listens only on `127.0.0.1:8792`. It continues running after LUNA quits. The installer refuses an update while a reset or restore is pending. Previous installed runtime/launcher folders are retained with a `.previous-…` suffix when replaced.

## Use

Read-only status checks and backup listing do not change settings. For a reset, acknowledge the operation and type **RESET**. For a restore, select a recognized backup, acknowledge replacement and type **RESTORE**. The helper waits for LUNA to be closed for at least three seconds. A pending request expires after 15 minutes and can be cancelled before it starts. Closing the dashboard does not cancel it.

The utility never quits or force-quits LUNA. Save your work and quit LUNA yourself. Do not reopen it until the operation reports completion.

Only these current-user locations are reset:

- `~/Library/Application Support/Universal Audio/workspace`
- `~/Library/Preferences/com.uaudio.luna.plist`
- `~/Library/Preferences/Universal Audio/LUNAprefs.json`

Existing items move into a dated **LUNA Settings Backup** folder on the Desktop. Resetting workspace requires signing into LUNA again. Restore first keeps a safety backup of the current settings. Sessions, audio, plug-ins and other Add Ons are not reset. The app clears only the `com.uaudio.luna` preferences domain.

These checks are not a diagnosis of LUNA hangs. A reset is not guaranteed to fix an exit hang. No actual reset occurs merely by installing or opening the app.

## Uninstall

Cancel any pending operation and wait for an active backup to finish. Then stop the user helper with `launchctl bootout gui/$(id -u)/de.alex.luna-settings-reset`. Remove its LaunchAgent plist, installed runtime folder and launcher using Finder. Remove the Add On through LUNA if desired. Keep Desktop backups if you may need them; they are not automatically removed.

## License

This beta permits installation and evaluation on your own devices. Original application code remains proprietary; redistribution and modified distributions require written permission from trinidub, subject to mandatory law. Third-party components retain their own licenses, included with the downloads. The full EULA drafts are not part of this public release and have not been activated.

Packaged JavaScript can be inspected; minification does not provide technical copy protection. The development repository, test fixtures, private EULA drafts and signing/account material are not included.

## Validation status

The 0.2.1 beta passed 34 Node tests and 7 isolated shell tests. Release checks included relocation of the runtime/installer, installer dry-run, archive privacy audit, and the missing-helper setup page. Settings reset and restore were tested with temporary fixtures, not by changing the publisher’s live LUNA settings. Installation on a separate Mac/account is still a manual beta check. No Apple notarization is claimed.
