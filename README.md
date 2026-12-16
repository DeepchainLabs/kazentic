# Kazentic Desktop

Manage project work, share documents, collect responses and track time with your team.

[**Kazentic Desktop 1.1.9 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.9)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/Kazentic_1.1.9_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/Kazentic_1.1.9_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/Kazentic_1.1.9_windows-x86_64-nsis.exe) |
| Windows x64 | [MSI installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/Kazentic_1.1.9_windows-x86_64-msi.msi) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/Kazentic_1.1.9_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/Kazentic_1.1.9_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.9/BUILD-INFO.json)

## What’s new in 1.1.9

- **Docs** lets you create and edit documents and pages, organize content with pins and stars, comment, and manage access.
- **Forms** includes a form and quiz builder, previews, publishing, response summaries, individual grading and CSV export.
- **Calendar** brings events, task dates and team availability together. You can manage events and log time from the calendar.
- **Files** adds browsing, previews, uploads, downloads, sharing and Trash. To use Folder Sync, choose a local folder and a Kazentic folder. Saving a setup starts no transfers. Two-way sync requires an enabled workspace and an explicit **Start sync**.
- **Chat** improves initial loading and image attachment previews. The macOS menu bar uses a white, bordered Kazentic icon.

## Work together from your desktop

- **Projects and Sprints** include project lists and cards, task boards, sprint planning, goals and progress reports.
- **Time Tracker** supports task timers, breaks, time entries, reviews and reports. Device Tracking records eligible activity separately and can continue while Kazentic runs in the tray.
- **Chat and notifications** support channels, direct conversations, threads, attachments, saved text drafts, mentions and desktop alerts.
- **People and workspaces** include member and team directories, personal preferences, workspace settings, payroll, leave and announcements.
- **Recruitment** is available in team and organization workspaces. Personal workspaces offer **Find Jobs**.

Use your existing Kazentic account. Features depend on workspace type, permissions, plan and service availability. You can also use [Kazentic on the web](https://app.kazentic.com).

## Updating an existing installation

Automatic updates are not enabled for this Early Access release. Install the matching package manually. On Windows, keep using the same installer format. On Ubuntu or Debian, use a package manager that installs dependencies.

1. Save edits, wait for chat drafts to save and let sends and uploads finish.
2. Quit Kazentic from its menu. Closing the window can leave it running in the tray. Device activity recording pauses while the app is closed.
3. Install over your existing copy, keeping application data and saved credentials in place. Reopen Kazentic and check your workspace, drafts and active timer.

**macOS** builds are signed with a local test certificate. They lack Apple Developer ID signing and notarization. If macOS requests access to a saved session, select **Unlock saved session** in Kazentic and authorize it in the macOS Keychain dialog. Enter your Mac password only in that system dialog.

**Windows** installers lack Authenticode signatures. System security settings may restrict installation. A signed-in upgrade has yet to be verified on every platform and installer format.

This repository hosts desktop downloads and product information. GitHub’s generated source archives contain the public README. Choose an installer above to run Kazentic.
