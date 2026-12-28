# Kazentic Desktop

Manage projects, conversations, time and customer relationships in one desktop app.

[**Kazentic Desktop 1.1.16 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.16)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/Kazentic_1.1.16_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/Kazentic_1.1.16_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/Kazentic_1.1.16_windows-x86_64-nsis.exe) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/Kazentic_1.1.16_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/Kazentic_1.1.16_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.16/BUILD-INFO.json)

## What’s new in 1.1.16

- **Analytics opens first.** See your day, tasks and time after signing in, reopening Kazentic or switching workspaces. If you left Analytics open, Kazentic can restore its saved filters.
- **Chat links open the conversation.** Following a Chat notification takes you directly to the message. Reopening Kazentic normally won’t repeat a previous timer action.
- **Chat stays up to date with fewer reloads.** Kazentic counts new channel messages locally and avoids unnecessary refreshes while Chat is idle.

This update keeps the existing storage for saved sessions, chat drafts and activity tracking.

## Desktop features

- **CRM** supports leads, deals, contacts, saved views, activity, project links and CSV exports.
- **Analytics** brings tasks, time, approvals, project health and team capacity into customizable views.
- **Notes** supports templates, checklists, images from Files and turning a checklist item into a project task.
- **Docs** lets you create and edit documents and pages, organize content with pins and stars, comment, and manage access.
- **Forms** includes a form and quiz builder, previews, publishing, response summaries, individual grading and CSV export.
- **Calendar** brings events, task dates and team availability together. You can manage events and log time from the calendar.
- **Files** adds browsing, previews, uploads, downloads, sharing and Trash. To use Folder Sync, choose a local folder and a Kazentic folder. Saving a setup starts no transfers. Two-way sync requires an enabled workspace and an explicit **Start sync**.
- **Projects and Sprints** include project lists and cards, task boards, sprint planning, goals and progress reports.
- **Time Tracker** supports task timers, breaks, time entries, reviews and reports. Device Tracking records eligible activity separately and can continue while Kazentic runs in the tray.
- **Chat and notifications** support channels, direct conversations, threads, attachment previews, saved text drafts, mentions and desktop alerts.
- **People and workspaces** include member and team directories, personal preferences, workspace settings, payroll, leave and announcements.
- **Recruitment** is available in team and organization workspaces. Personal workspaces offer **Find Jobs**.

Use your existing Kazentic account. Features depend on workspace type, permissions, plan and service availability. You can also use [Kazentic on the web](https://app.kazentic.com).

## Updating an existing installation

1. Save your work and let pending messages and uploads finish. If you use Device Tracking, update during a break. Recording pauses while Kazentic is closed.
2. Quit Kazentic from the app menu. Closing the window can leave the app running in the tray.
3. Use the same installer format as before. Install over your current copy and keep your app data and saved credentials.
4. Reopen Kazentic and check your workspace, drafts, timer and Device Tracking status.

**macOS** · Choose the DMG for your processor. These LOCAL-TEST builds use Kazentic’s local signing identity and lack Apple Developer ID signing and notarization. macOS may block the app or ask for Keychain access again. If prompted, choose **Unlock saved session** in Kazentic and respond only in the macOS dialog.

**Windows** · Use the x64 EXE for a new installation or to update an existing EXE installation. If you installed via MSI, wait for a matching MSI. The EXE has no Authenticode signature. We verified the installer contents and upgrade settings. Installation and startup on Windows remain untested.

**Linux and Ubuntu** · Use the x64 AppImage or the amd64 DEB. We tested both packages in an isolated Ubuntu 22.04 environment.

The EXE, AppImage and DEB have separate signatures verified with Kazentic’s updater public key. This Early Access release requires manual installation. Automatic updates remain off.

GitHub’s source archives contain the public README. Choose a platform installer above to run Kazentic.
