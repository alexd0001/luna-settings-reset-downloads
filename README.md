# LUNA Settings Reset

**Inspect, back up, reset and restore LUNA’s global settings on macOS.**

LUNA Settings Reset is an independent utility by **trinidub** for the preference-reset workflow described by Universal Audio. It provides a small dashboard for checking the three settings locations, keeping backups and scheduling a reset or restore after LUNA has closed.

It can be useful when troubleshooting unexpected settings behavior or when UA Support recommends resetting preferences. It does not diagnose the cause of a hang or guarantee that resetting preferences will fix it.

**macOS only · Beta 0.2.2 · Author: trinidub · Contact: alex@trinidub.de**

[Download the latest release](https://github.com/alexd0001/luna-settings-reset-downloads/releases/latest) · [Installation and operating guide](USAGE.md)

## What it does

| Feature | Behavior |
|---|---|
| Status check | Reports whether LUNA is running, whether the settings locations exist and whether the settings JSON can be parsed. Checks are read-only. |
| Backups | Lists recognized LUNA Settings Backup folders on your Desktop. |
| Reset | Moves existing settings into a dated backup, then clears LUNA’s preferences domain. Requires acknowledgement and typing `RESET`. |
| Restore | Stages the selected snapshot, keeps a safety backup of current settings, then restores the three supported locations. Requires acknowledgement and typing `RESTORE`. |
| Scheduling | Waits for LUNA to be closed for at least three seconds. Pending requests can be cancelled and expire after 15 minutes. |

The helper never quits or force-quits LUNA. Installing or opening the app does not start a reset or restore. **Closing the dashboard does not cancel a scheduled operation.**

## Download both packages

The latest release contains:

| File | Purpose |
|---|---|
| `LUNA-Settings-Reset-0.2.2.lunaaddon` | The Add On installed/imported by LUNA. |
| `LUNA-Settings-Reset-macOS-Setup-0.2.2.zip` | The required external helper, installer and macOS launcher. |
| `SHA256SUMS.txt` | Checksums for verifying those downloads. |

**Requirements:** macOS, LUNA 3.1.2 or later and separately installed **Node.js 22 or later**. Node is not bundled. The macOS launcher is locally signed, not Apple-notarized.

The external helper is needed because a reset must run after LUNA has quit. Importing the `.lunaaddon` alone cannot install that helper.

## Quick start

1. Install Node.js 22+ if necessary. Download and extract the **entire macOS Setup ZIP**.
2. Open **Install.command**, read its explanation and confirm with `y`. Run as your normal macOS user, without `sudo`.
3. Import the **.lunaaddon** into LUNA.
4. Open **LUNA Settings Reset.app** from your home Applications folder (`~/Applications`). The local dashboard is also available at **http://localhost:8792/** while the helper runs.
5. Review **Status check** before choosing an operation. Follow the [reset](USAGE.md#reset-luna-settings) or [restore](USAGE.md#restore-a-backup) instructions.

The Installed table in LUNA Settings manages Add Ons; it does not launch them. The launcher toggles the LUNA window when LUNA is running, and opens the local browser dashboard otherwise. If LUNA retains an older page, save your work and restart LUNA once.

## Exact scope

Only these locations in the current user’s home folder are reset:

```text
~/Library/Application Support/Universal Audio/workspace
~/Library/Preferences/com.uaudio.luna.plist
~/Library/Preferences/Universal Audio/LUNAprefs.json
```

Existing items are moved into **LUNA Settings Backup …** folders on the Desktop. The utility also clears only the macOS `com.uaudio.luna` preferences domain. Resetting `workspace` requires signing in to LUNA again.

Sessions, recordings, audio media, plug-ins, the LUNA application and other Add Ons are outside these reset targets. Keep independent backups before using beta software.

## Documentation and troubleshooting

The [operating guide](USAGE.md) covers first-time installation, opening the app, status checks, reset, restore, cancellation, common errors, update and uninstall instructions.

Based on [Universal Audio’s LUNA preference reset instructions](https://help.uaudio.com/hc/en-us/articles/360056953411-LUNA-Uninstall-Reinstall-Procedure-macOS). This is an independent utility and is not an official Universal Audio product.

## Beta validation

Version 0.2.2 passed **34 Node tests and 7 isolated shell tests**. Checks included runtime relocation, installer dry-run, archive integrity/privacy checks and the setup page shown when the helper is missing. Reset and restore tests used temporary fixtures rather than changing live user settings.

Installation on another Mac/account and a real settings operation there still require manual beta evaluation. These checks are not a guarantee against data loss or application hangs.

## License and repository contents

This repository provides public downloads and user documentation. The development repository stays private. Limited installation/evaluation permission is in [LICENSE](LICENSE); third-party terms are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and `licenses/`.

The full EULA drafts, personal address, test fixtures, credentials and development folders are not part of this public repository. Packaged JavaScript remains inspectable; minification is not technical copy protection.

## Download statistics

[View download counts by version and file](stats/README.md). Updated daily, with downloadable CSV data and saved daily snapshots. These are aggregate GitHub downloads, not installations or unique users; repeat downloads and verification downloads are included. No tracking is added to the apps.
