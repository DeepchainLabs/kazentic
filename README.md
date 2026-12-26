# Kazentic Desktop

Manage projects, conversations, time and customer relationships in one desktop app.

[**Kazentic Desktop 1.1.13 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.13)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/Kazentic_1.1.13_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/Kazentic_1.1.13_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/Kazentic_1.1.13_windows-x86_64-nsis.exe) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/Kazentic_1.1.13_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/Kazentic_1.1.13_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.13/BUILD-INFO.json)

## What’s new in 1.1.13

- **My Tasks and Calendar** load tasks correctly when a filter includes multiple statuses. This also fixes the default My Tasks list and the Calendar’s **My tasks due** view.
- **Leaves, Analytics and CRM** keep all selected values when filtering leave requests, approval cards and leads.
- **Notes** supports date ranges such as **Last modified → This month**. Choose **Load more** to check additional notes in large collections.
- **Files** shows workspace information when you open Details at the top level without selecting an item.
- **Members** shows an accurate guest count, including zero when there are no guests.

The desktop app uses 46 migrated GET routes. Your server needs to support these routes. This update keeps the same app identifier and storage for sign-in, chat drafts and activity tracking.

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
3. Install over your current copy. Keep app data and saved credentials. Reopen Kazentic and check your workspace, chat drafts, timer and tracking status.

**macOS** · Both LOCAL-TEST disk images use Kazentic’s local signing identity. They lack Apple Developer ID signing and notarization. macOS may ask for Keychain access again.

**Windows** · Use the x64 EXE for a new installation or an upgrade from an EXE. If you used an MSI, wait for a matching MSI before upgrading. The EXE lacks Authenticode signing. We verified the cross-compiled installer and its contents. Installation and startup on Windows remain untested.

**Linux and Ubuntu** · Choose the x64 AppImage or the amd64 DEB. Both packages were launched in an isolated Ubuntu 22.04 environment.

The Windows EXE, AppImage and DEB have detached signatures verified with the existing Kazentic updater key. Automatic updates remain off for this release.

GitHub’s source archives contain the public README. Use the platform installers above to run Kazentic.
