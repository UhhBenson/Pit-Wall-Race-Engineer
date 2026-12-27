# PIT / WALL Race Engineer privacy policy

**Applies to the Windows companion, versions 1.3 and 1.4.** Version 1.4 controls described below are for the upcoming build. Check your installed version in Settings.

## Where your information goes

PIT / WALL saves your racing and profile data locally on your PC for the app to use. The app does not upload or store your profile, microphone audio, race telemetry, sessions or diagnostics on our servers. There is no PIT / WALL account, developer analytics service, remote crash reporting or advertising tracker in these builds. We do not sell your driving data.

## What the app uses

| Information | Purpose and storage |
| --- | --- |
| Driver name, audio devices, gain, voice options, hotkeys and wheel bindings | Restore preferences and personalize radio calls. |
| Local game packets, car position, timing and vehicle condition | Run the dashboard, spotter and strategy tools. Track calibration, driving history, setup comparisons and session reviews can persist across weekends. |
| Speech and feedback | Microphone tests and enabled voice features process audio locally. Hands-free listening processes input while enabled. Normal recognition does not save microphone recordings. Recognized feedback can appear as text in a saved review. |
| Recordings and radio logs | Recording a replay can save game packets including other drivers’ names. Weekend logs can include timestamps, session identifiers, radio text, missed calls, memory use and response times. |
| Diagnostics, local audio and backups | Local crash summaries, missing voice requests, imported clips and backup copies may remain on disk. The app may make safety backups during updates and restores. |

## Network activity

Live timing listens on this PC at 127.0.0.1, UDP port 20777. Speech recognition and radio playback work locally. You do not need a cloud voice account.

Downloads and update checks use GitHub over HTTPS. GitHub and its delivery providers may process or retain connection details such as IP address, time, requested file and app version. The updater uses these requests to check and retrieve releases. It does not attach your driver records. See [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

In **1.3**, opening Settings normally checks GitHub. Clear the update source in Settings to disable checks. Weekend logs are automatic in Live. In **1.4**, weekend logging and checking GitHub when opening Settings are separate opt-ins, both off by default. You can still request updates manually. Turning logging off leaves previous files in place.

## Review, export and delete

You can choose to delete your local data at any time. Finish any recording and leave the active session first so files can close safely.

- **1.3 and 1.4** — Open Settings → Setup & data → My data. The standard installation stores its profile under `%LOCALAPPDATA%\PitWallTester\PIT WALL Data`. For complete removal with the app, uninstall through Windows Installed apps and select the option to remove saved data. Keeping data preserves it for reinstall.
- **1.4** — In Settings → Privacy & Data, open the folder, export all categories to a private ZIP or select a category and choose Delete. Confirming closes the app and deletes the selected files. Settings includes driver history. Select **All local app data** to include local backups, or delete backups separately. The app recreates required empty folders.
- Saved files remain until removed, replaced or rotated. Deleting an original does not remove an independent backup. Exports, copies in synchronized folders, externally saved reports and files you share are under your control. The app cannot delete those copies for you. ZIP exports are not password-protected.

## Getting help

Review reports before sharing. Public GitHub issues are visible to others. Please [open an issue](https://github.com/UhhBenson/Pit-Wall-Race-Engineer/issues) with a version number and a description only. Avoid posting your personal data, recordings or private archives. Windows, game services, backup tools and third-party platforms have their own policies.

[Consumer agreement](CONSUMER-AGREEMENT.md) · [Project home](README.md)
