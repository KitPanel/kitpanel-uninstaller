# Changelog

All notable changes to KitPanel Uninstaller are listed here.

## v0.1.1-beta (2026-12-27)

### Download

- `KitPanelUninstaller-v0.1.1-beta-win-x64.zip` — Free edition, Windows x64, **Standalone `.exe`** inside (no installer required).
- `SHA256SUMS.txt`

Verify the ZIP with the checksum before running it. See the
[README](README.md#verify-the-sha-256-checksum) for instructions.

### What's New & Fixed

#### Redesigned Batch Uninstall

- New 4-stage monochrome dialog: **Review & Configure → Live Progress Queue** (with `Skip current` and `Stop batch`) → **Unified Leftovers Review** (grouped by app) → **Complete Summary**.
- Single System Restore Point option offered before the batch starts.
- Clear tier limits: **3 apps Free**, **10 apps Pro & Trial**, **Unlimited Ultra**.
- Theme-aware logo, accurate cancel/stop notifications, and a new multi-select right-side inspector showing all checked apps with their combined size.

#### Complete Uninstall & Leftover Removal

- Fixed missed main `.exe` and nested install folders: `InstallPathResolver` now infers install paths from `DisplayIcon`, `UninstallString`, `QuietUninstallString`, `App Paths`, shortcuts, and `%LocalAppData%\Programs`.
- Explicit 64-bit/32-bit registry view handling.
- Detached native uninstaller waits for Inno Setup, NSIS, and MSI helpers.
- Safe target process stopping via `ProcessSafety`.
- Shortcut target-path matching.
- Depth-1 `Program Files\<Vendor>\<App>` scan.
- `FileDeletionHelper` clears `ReadOnly`/`Hidden`/`System` attributes and adds a `MoveFileEx` reboot fallback.

#### Ambient Mode Audio Fix

- Fixed buzzing/broken playback on other PCs by embedding and caching the MP3 cleanly and removing the legacy fallback.
- Audio is pre-extracted and warmed up asynchronously for faster first start; fails silently when no audio device is present.

#### Custom Groups Multi-Select Fix

- Fixed adding multiple checked apps via `New Group`, `Add to Group...`, and `Remove from Group` by syncing checkbox state immediately and snapshotting targets before opening dialogs.
- Added group actions to the grid right-click menu.

#### UI & Notification Polish

- Fixed top-left logo rendering/contrast in Single and Batch uninstall dialogs across Light, Dark, and Ambient modes.
- Updated upgrade/trial notification handling and tier copy.

#### Licensing & Trial Protection

- Added single-use redeem-code claiming (1 PC per key, reinstall re-activation allowed on the same PC, revocation support).
- Added server-backed 7-day Pro Trial with clock-rollback protection.

## v0.1.0-beta — 2026-12-25

**Gone means gone.**

First public beta release of KitPanel Uninstaller for Windows 10/11 x64.
This release ships the **Free edition** ZIP.

### Download

- `KitPanelUninstaller-v0.1.0-beta-win-x64.zip`
- `SHA256SUMS.txt`

Verify the ZIP with the checksum before running it. See the
[README](README.md#verify-the-sha-256-checksum) for instructions.

### Highlights

- **Uninstaller workspace** — installed-program list with search,
  system-component filter, inspector drawer, batch actions and status bar.
- **Deep cleanup** — leftover file and registry detection and removal,
  registry cleaner, junk-file cleaner, browser cleaner, Office cleaner and
  Windows cleaner.
- **System tools** — autorun manager, Windows apps, Windows tools, process
  monitor, traced programs, history and log database.
- **Backup and evidence tools** — backup/restore manager and evidence remover.
- **Hunter Mode** — catches newly installed programs and bundled extras.
- **Storage Explorer** — finds large, duplicate and orphaned files.
- **Plans & Features** — Free, Pro and Ultra tiers with a 7-day Pro Trial,
  Redeem Code support, and upgrade links to
  <https://kitpanelhq.web.app/#pricing>.
- **Update check** — the app can check the public GitHub Releases page for a
  newer version from the settings menu.
- **Monochrome KitPanel design** — light and dark themes, English and German.
- **Portable, single-file self-contained build** — extract the ZIP and run
  `KitPanel Uninstaller.exe`. No installer or admin rights required.

### Tiers

- **Free** — core uninstaller, 4 cleaners, batch uninstall up to 3 apps and
  the 7-day Pro Trial.
- **Pro** — adds traced programs, Hunter Mode, logs database, evidence remover,
  unrecoverable delete, backup manager and restore points, custom groups,
  real-time monitoring and batch uninstall up to 10 apps.
- **Ultra** — adds Storage Explorer, Advanced Mode, unlimited batch and
  priority support.

### Known limits

- Beta quality; some secondary views are still being polished.
- Binaries are unsigned; SmartScreen warnings are expected.
- Windows x64 only. No MSI/MSIX installer or Start Menu shortcuts.
- No automatic self-install; updates are checked from GitHub Releases.

### Safety

This beta can permanently delete files, folders and registry entries. Back up
important data or create a System Restore point before using destructive
features. Read `BETA_DISCLAIMER.md` in the ZIP.
