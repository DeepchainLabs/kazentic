# Kazentic Desktop

Manage projects, conversations, time and customer relationships in one desktop app.

[**Kazentic Desktop 1.1.14 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.14)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/Kazentic_1.1.14_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/Kazentic_1.1.14_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/Kazentic_1.1.14_windows-x86_64-nsis.exe) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/Kazentic_1.1.14_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/Kazentic_1.1.14_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.14/BUILD-INFO.json)

## What’s new in 1.1.14

- **Chat** now uses the workspace’s channel list to show categories and channels that could be missing on desktop. The sidebar refreshes when access or channel order changes and marks private categories with a lock.
- **Kazentic’s new logo** appears on the sign-in, startup and offline screens and on the desktop app icons. The macOS menu-bar icon keeps its white outline.
- **Saved sign-in** has a shorter warning and a clearer way to unlock your session if the system requests permission.
- **Media** supports HEIC, HEIF and AVIF on upload surfaces that use the media service.

This update keeps the same application identifier and storage for saved sessions, chat drafts and activity tracking.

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

1. Save your work and let pending messages and uploads finish. If you’re recording activity, update during a break. Recording pauses while Kazentic is closed.
2. Quit Kazentic from the app menu. Closing the window can leave it running in the tray.
3. Use the same installer format as before. Install over your current copy and keep your app data and saved credentials.
4. Reopen Kazentic and check your workspace, drafts, timer and device tracking status.

**macOS** · Choose the DMG for your processor. These LOCAL-TEST builds use Kazentic’s local signing identity and lack Apple Developer ID signing and notarization. macOS may block opening the app or ask for Keychain access again. If prompted, choose **Unlock saved session** in Kazentic and respond only in the macOS dialog.

**Windows** · The x64 EXE is for new installations and upgrades from the EXE. If you installed via MSI, wait for a matching MSI. The EXE has no Authenticode signature. We verified the installer contents and upgrade settings. Installation and startup on Windows remain untested.

**Linux and Ubuntu** · Use the x64 AppImage or the amd64 DEB. We tested both packages in an isolated Ubuntu 22.04 environment.

The EXE, AppImage and DEB include separate signatures verified with Kazentic’s updater public key. This Early Access release requires manual installation. Automatic updates remain off.

GitHub’s source archives contain the public README. Choose a platform installer above to run Kazentic.
