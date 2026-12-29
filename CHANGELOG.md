# Changelog

All notable changes to KitPanel Uninstaller are listed here.

## v0.2.0-beta (2026-12-29)

### Download

- `KitPanelUninstaller-v0.2.0-beta-win-x64.zip` - Free edition, Windows x64, **Standalone `.exe`** inside (no installer required).
- `SHA256SUMS.txt`

Verify the ZIP with the checksum before running it. See the
[README](README.md#verify-the-sha-256-checksum) for instructions.

### What's New & Fixed

#### New: Move to Drive (PRO, unlocked in 7-day free trial)

- Move installed apps, AppData/cache folders, or custom/Documents folders to another drive with NTFS directory junctions so apps keep launching from the exact same spot.
- Whole-PC drive selector, lazy expandable trees, `A-Z` / `Z-A` / `#` / `Size` / `Drive` sorting, cross-tab multi-select batch moving, right-click junction menu, and real app icons.
- Media-aware `robocopy` (SSD-to-SSD tuned, HDD-safe low threading), byte/count verification, atomic `.kp_bak` backup and rollback, one-click `Move Back (Undo)`, read-only Detected Junctions inspector, Feature Preview tab, and locked Free preview page.

#### Critical safety fix: Leftover scanner isolation

- Hardened leftover matching so generic tokens (`games`, `launcher`, `client`, etc.) can never delete unrelated Desktop/Start Menu shortcuts, Steam shortcut icons (`\steam\games\*.ico`), or Riot/other launcher metadata.
- Added `.url` target verification, foreign launcher exclusions, shared-root rejection, and confidence gating (only High-confidence matches are pre-checked).

#### Stability & packaging

- Enabled `IncludeNativeLibrariesForSelfExtract=true` permanently for clean-PC single-file launches.
- Fixed a `Move to Drive` startup resource crash.
- Fixed `LoadingBanner` clipping.

#### Polish & onboarding

- Added `Move to Drive` tutorial step (`12 / 29`).
- Updated the final tutorial step to `You're ready to use KitPanel Uninstaller`.
- Added a subtle `Leave a review` Trustpilot link in Settings.
- Note: 729 automated tests passing, 0 build warnings.

## v0.1.2-beta (2026-12-28)

### Download

- `KitPanelUninstaller-v0.1.2-beta-win-x64.zip` - Free edition, Windows x64, **Standalone `.exe` inside (no installer required).
- `SHA256SUMS.txt`

Verify the ZIP with the checksum before running it. See the
[README](README.md#verify-the-sha-256-checksum) for instructions.

### What's New & Fixed

#### In-App Auto-Updater

- One-click update flow from the `Update available` notice: downloads the release ZIP and `SHA256SUMS.txt` from GitHub over HTTPS, verifies the SHA-256 strictly (fails closed on missing or mismatched hashes), guards against Zip Slip, swaps the single-file `.exe` safely with backup and rollback, and relaunches.
- The update dialog matches Light, Dark, and Ambient themes and shows clear `Downloading` / `Verifying SHA-256` / `Installing & restarting` states.
- Starting with `v0.1.2-beta`, manual ZIP downloads are no longer required for future releases.

#### Storage Explorer Overhaul

- Dramatically faster scanning (up to ~7.6× faster on large drives in testing) with a persistent versioned GZip hash cache across scans and responsive cancellation.
- Hierarchical expandable tree views across all 5 tabs (`Folders`, `Big Files`, `Duplicate Files`, `Old Downloads & Installers`, `Empty Folders & Orphan Caches`) with size bars and comma-formatted counts.
- Real Windows app and file icons with crisp generic fallbacks.
- Default `Duplicates ≥ 1 MB` filter and opt-in `Include system/dev folders` toggle (keeps total folder sizes accurate).
- Accurate `Reclaimable` calculation (excludes Big Files and active installed app binaries; counts only extra duplicate copies).
- Redesigned context-aware toolbar (red-outlined `Unrecoverable Shred`, duplicate-only actions separated) and matching right-click context menus across every tab.

#### Security & Licensing Hardening

- Local license records are protected with Windows DPAPI (`CurrentUser`) and bound to the machine HWID, so copied AppData records fail closed to Free on another PC.

#### Fixes & Polish

- Fixed a pre-selection checkbox bug on startup.
- Refined the Ambient Mode music credit into a subtle hover tip on the toggle.
- Added category section headers in Horizontal Top-Nav mode.
- Updated onboarding wording (`Welcome to KitPanel Uninstaller`).
## v0.1.1-beta (2026-12-27)

### Download

- `KitPanelUninstaller-v0.1.1-beta-win-x64.zip` - Free edition, Windows x64, **Standalone `.exe`** inside (no installer required).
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

## v0.1.0-beta (2026-12-25)

**Gone means gone.**

First public beta release of KitPanel Uninstaller for Windows 10/11 x64.
This release ships the **Free edition** ZIP.

### Download

- `KitPanelUninstaller-v0.1.0-beta-win-x64.zip`
- `SHA256SUMS.txt`

Verify the ZIP with the checksum before running it. See the
[README](README.md#verify-the-sha-256-checksum) for instructions.

### Highlights

- **Uninstaller workspace** - installed-program list with search,
  system-component filter, inspector drawer, batch actions and status bar.
- **Deep cleanup** - leftover file and registry detection and removal,
  registry cleaner, junk-file cleaner, browser cleaner, Office cleaner and
  Windows cleaner.
- **System tools** - autorun manager, Windows apps, Windows tools, process
  monitor, traced programs, history and log database.
- **Backup and evidence tools** - backup/restore manager and evidence remover.
- **Hunter Mode** - catches newly installed programs and bundled extras.
- **Storage Explorer** - finds large, duplicate and orphaned files.
- **Plans & Features** - Free, Pro and Ultra tiers with a 7-day Pro Trial,
  Redeem Code support, and upgrade links to
  <https://kitpanelhq.web.app/#pricing>.
- **Update check** - the app can check the public GitHub Releases page for a
  newer version from the settings menu.
- **Monochrome KitPanel design** - light and dark themes, English and German.
- **Portable, single-file self-contained build** - extract the ZIP and run
  `KitPanel Uninstaller.exe`. No installer or admin rights required.

### Tiers

- **Free** - core uninstaller, 4 cleaners, batch uninstall up to 3 apps and
  the 7-day Pro Trial.
- **Pro** - adds traced programs, Hunter Mode, logs database, evidence remover,
  unrecoverable delete, backup manager and restore points, custom groups,
  real-time monitoring and batch uninstall up to 10 apps.
- **Ultra** - adds Storage Explorer, Advanced Mode, unlimited batch and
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
