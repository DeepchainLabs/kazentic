# Kazentic Desktop

Take notes, manage projects, chat with your team and track time in one place.

[**Kazentic Desktop 1.1.10 · Early Access**](https://github.com/DeepchainLabs/kazentic/releases/tag/v1.1.10)

## Downloads

| Platform | Installer |
| --- | --- |
| macOS · Apple Silicon | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/Kazentic_1.1.10_aarch64_LOCAL-TEST.dmg) |
| macOS · Intel | [DMG · LOCAL-TEST](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/Kazentic_1.1.10_x86_64_LOCAL-TEST.dmg) |
| Windows x64 | [EXE installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/Kazentic_1.1.10_windows-x86_64-nsis.exe) |
| Windows x64 | [MSI installer](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/Kazentic_1.1.10_windows-x86_64-msi.msi) |
| Linux x64 | [AppImage](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/Kazentic_1.1.10_linux-x86_64-appimage.AppImage) |
| Ubuntu or Debian amd64 | [DEB package](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/Kazentic_1.1.10_linux-x86_64-deb.deb) |

[SHA-256 checksums](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/SHA256SUMS) · [Build and verification details](https://github.com/DeepchainLabs/kazentic/releases/download/v1.1.10/BUILD-INFO.json)

## What’s new in 1.1.10

Open **Work → Notes** to capture an idea, plan a meeting or turn a checklist into a project task. Access depends on your workspace permissions.

- Start with a template or a blank note. Add headings, checklists, links and images from Files. Write in the side panel or expand to a full page.
- Switch between cards and a list. Pin notes, filter by owner or type, and restore trashed notes within 30 days.
- New notes are private. Choose **Protected** to share a read-only note with selected people. Choosing a team adds its current members. Review the recipients again if team membership changes. Images keep their own Files permissions.
- Convert a note to a project task and optionally include unchecked items as subtasks. Project members can see the task content. The original note keeps its sharing settings.

## Other desktop features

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

Automatic updates are not enabled for this Early Access release. Install the matching package manually. Keep the same installer format on Windows.

1. Save edits and chat drafts. Wait for sends and uploads to finish.
2. Quit Kazentic from its menu. Closing the window can leave it running in the tray. Device activity recording pauses while the app is closed.
3. Install over your current copy. Keep saved credentials and application data in place. Reopen Kazentic and check your workspace, drafts, timer and tracking status.

**macOS** builds use a local test certificate and lack Apple Developer ID signing and notarization. macOS may ask you to authorize access to your saved session again. Enter your Mac password only in the system Keychain dialog.

**Windows** installers lack Authenticode signatures. System security settings may restrict installation.

Regression tests cover login, chat draft storage and activity tracking. A signed-in upgrade has yet to be verified on every platform and installer format.

GitHub’s source archives contain the public README. Choose an installer above to run Kazentic.
