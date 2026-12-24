# Kazentic Desktop

Track sales from lead to deal, review your work in Analytics and manage projects, conversations and time in one desktop app.

[**Kazentic Desktop 1.1.11 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.11)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/Kazentic_1.1.11_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/Kazentic_1.1.11_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/Kazentic_1.1.11_windows-x86_64-nsis.exe) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/Kazentic_1.1.11_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/Kazentic_1.1.11_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.11/BUILD-INFO.json)

## What’s new in 1.1.11

**CRM** brings leads, deals, people and companies together. Switch between Board and List, save filtered views and follow activity from the record. Convert leads to deals, link projects and export a view as CSV.

**Analytics** replaces the workspace Dashboard. Open Today to see tasks and tracked time, or use Needs you to review items that need your attention. Customize the board with project, capacity and trend cards. The Dashboard inside Projects stays in place.

Available cards, records and actions depend on your workspace permissions and connected services.

## Other desktop features

- **Notes** supports templates, checklists, images from Files and turning a checklist item into a project task.
- **Docs** lets you create and edit documents and pages, organize content with pins and stars, comment, and manage access.
- **Forms** includes a form and quiz builder, previews, publishing, response summaries, individual grading and CSV export.
- **Calendar** brings events, task dates and team availability together. You can manage events and log time from the calendar.
- **Files** adds browsing, previews, uploads, downloads, sharing and Trash. To use Folder Sync, choose a local folder and a Kazentic folder. Saving a setup starts no transfers. Two-way sync requires an enabled workspace and an explicit **Start sync**.
- **Chat** improves initial loading and image attachment previews. The macOS menu bar uses a white, bordered Kazentic icon.

- **Projects and Sprints** include project lists and cards, task boards, sprint planning, goals and progress reports.
- **Time Tracker** supports task timers, breaks, time entries, reviews and reports. Device Tracking records eligible activity separately and can continue while Kazentic runs in the tray.
- **Chat and notifications** support channels, direct conversations, threads, attachments, saved text drafts, mentions and desktop alerts.
- **People and workspaces** include member and team directories, personal preferences, workspace settings, payroll, leave and announcements.
- **Recruitment** is available in team and organization workspaces. Personal workspaces offer **Find Jobs**.

Use your existing Kazentic account. Features depend on workspace type, permissions, plan and service availability. You can also use [Kazentic on the web](https://app.kazentic.com).

## Updating an existing installation

This Early Access release uses manual installation. Choose the package for your system from the table above.

1. Save any edits and wait for messages and uploads to finish.
2. Quit Kazentic from its menu. Closing the window can leave it running in the tray. Device activity recording pauses while the app is closed.
3. Install over the existing copy. Keep the app data and saved credentials. Reopen Kazentic and check your workspace, chat drafts, timer and tracking status.

**macOS** uses Kazentic’s local test signing identity. The builds lack Developer ID signing and Apple notarization. macOS may request Keychain access again.

**Windows** has an x64 EXE installer for new installations and existing EXE installations. If you used an MSI, wait for a matching MSI before upgrading. The EXE lacks Authenticode signing. It was cross-compiled and its contents were verified. Launch on Windows remains untested.

**Linux and Ubuntu** offer an x64 AppImage and an amd64 DEB. The detached signatures for the EXE, AppImage and DEB were checked against Kazentic’s updater key and version 1.1.11.

Regression tests cover login, draft storage and activity tracking. Signed-in upgrades have not been tested on every platform.

GitHub’s source archives contain the public README. Choose an installer above to run Kazentic.
