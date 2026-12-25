# Kazentic Desktop

Manage projects, conversations, time and customer relationships in one desktop app.

[**Kazentic Desktop 1.1.12 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.12)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/Kazentic_1.1.12_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/Kazentic_1.1.12_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/Kazentic_1.1.12_windows-x86_64-nsis.exe) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/Kazentic_1.1.12_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/Kazentic_1.1.12_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.12/BUILD-INFO.json)

## What’s new in 1.1.12

- **Time Tracker** now keeps grouped task pages separate when you choose **Load more**. If a request fails, you can retry without resetting the task list.
- **My Tasks**, the timer picker, manual time entry, Analytics and Calendar use the same task search API. Searches keep special characters and multilingual text intact.
- **Analytics** shows when the next scheduled event starts. **CRM** includes layout and hover refinements.
- The desktop app now uses GET for 46 read operations across work, documents, files, people and billing. Creating or editing records, recording time and saving drafts keep their existing behavior.

**Compatibility** · Your server needs the new GET routes. Check with your workspace administrator before upgrading if you are unsure. This Early Access build was tested against the API contract in isolation. A signed-in production upgrade is still unverified.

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

This release requires manual installation. Choose the installer for your system above.

1. Save edits and let pending messages and uploads finish.
2. Quit Kazentic from its menu. Closing the window can leave the app running in the tray. Device activity recording pauses while the app is closed.
3. Install over your current copy, keeping app data and saved credentials. Reopen Kazentic and check your workspace, chat drafts, timer and tracking status.

**macOS** · Both DMGs use Kazentic’s local test identity. They lack Apple Developer ID signing and notarization. macOS may ask for Keychain access again.

**Windows** · Use the x64 EXE for a new installation or an upgrade from an EXE. If you used an MSI, wait for a matching MSI before upgrading. The EXE lacks Authenticode signing. Its contents were verified after cross-compilation. Windows startup remains untested.

**Linux and Ubuntu** · Choose the x64 AppImage or the amd64 DEB. Both packages were launched in an isolated Ubuntu 22.04 environment.

The Windows EXE, AppImage and DEB have detached signatures verified with the existing Kazentic updater key. Automatic updates remain off for this release.

GitHub’s source archives contain the public README. Use the platform installers above to run Kazentic.
