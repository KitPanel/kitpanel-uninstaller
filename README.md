<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/uninstaller-mark-dark.png" />
  <img src="assets/uninstaller-mark-light.png" alt="KitPanel Uninstaller" width="160" />
</picture>

<h1>KitPanel Uninstaller</h1>

<p><strong>Gone means gone.</strong></p>

<p>
  <a href="https://github.com/KitPanel/kitpanel-uninstaller/releases/latest"><img src="https://img.shields.io/badge/version-v0.2.0--beta-111111?style=flat-square&amp;labelColor=555555" alt="v0.2.0-beta" /></a>
  <a href="https://kitpanelhq.web.app/uninstaller"><img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-111111?style=flat-square&amp;labelColor=555555" alt="Windows 10/11 x64" /></a>
  <a href="https://dotnet.microsoft.com/"><img src="https://img.shields.io/badge/runtime-.NET%2010%20Self--Contained-111111?style=flat-square&amp;labelColor=555555" alt=".NET 10 Self-Contained" /></a>
  <a href="https://github.com/KitPanel/kitpanel-uninstaller/releases/latest"><img src="https://img.shields.io/badge/format-Standalone%20.exe-111111?style=flat-square&amp;labelColor=555555" alt="Standalone .exe in ZIP" /></a>
  <a href="https://kitpanelhq.web.app/uninstaller#pricing"><img src="https://img.shields.io/badge/trial-7--Day%20Free%20Pro%20Trial%20%C2%B7%20No%20Card-FF6B00?style=flat-square&amp;labelColor=111111" alt="7-Day Free Pro Trial · No Card" /></a>
</p>

<p>
  <strong>Every download automatically unlocks a 7-Day Free Pro Trial on first launch - no credit card and no account required.</strong>
</p>

<p>
  <a href="https://github.com/KitPanel/kitpanel-uninstaller/releases/latest"><strong>Download v0.2.0-beta</strong></a>
  &nbsp;·&nbsp;
  <a href="https://kitpanelhq.web.app/uninstaller"><strong>Product Page</strong></a>
  &nbsp;·&nbsp;
  <a href="https://kitpanelhq.web.app/uninstaller#pricing"><strong>Pricing</strong></a>
  &nbsp;·&nbsp;
  <a href="https://kitpanelhq.web.app"><strong>KitPanel HQ</strong></a>
  &nbsp;·&nbsp;
  <a href="https://x.com/kitpanel"><strong>@kitpanel on X</strong></a>
</p>

</div>

---

> [!WARNING]
> **Beta software.** KitPanel Uninstaller can permanently delete files, folders, and registry entries. Read the release notes before use. Back up important data or create a System Restore point before use.

> [!NOTE]
> This repository hosts releases and documentation only. The Free edition ships as a **Standalone `.exe`** inside a ZIP for Windows 10/11 x64 - no installer required, and no separate .NET install is needed.

## Screenshots

Real app views in **Light Mode**, **Dark Mode**, and **Ambient Mode**.

### Light & Dark Mode - Free

| Light (White) Mode | Dark Mode |
| :---: | :---: |
| ![Uninstaller in Light Mode](assets/screenshots/uninstaller-light-free.png) | ![Browsers Cleaner in Dark Mode](assets/screenshots/browsers-cleaner-dark-free.png) |
| **Uninstaller** - installed apps with clean monochrome cards and checkboxes. | **Browsers Cleaner** - browser caches and leftovers in a tree with real icons and sizes. |

### Ambient Mode - Ultra

<p align="center">
  <img src="assets/screenshots/plans-ambient-ultra.png" alt="Plans and Features in Ambient Mode" width="860" />
</p>

**Plans & Features** - Free, Pro and Ultra cards over the midnight-indigo starfield and frosted glass.

## Quick Start

1. **Download** - get `KitPanelUninstaller-v0.2.0-beta-win-x64.zip` from [Releases](https://github.com/KitPanel/kitpanel-uninstaller/releases/latest).
2. **Verify SHA-256** - compare the file hash with [`SHA256SUMS.txt`](SHA256SUMS.txt) using the snippet below.
3. **Extract & run** - unzip to any folder and run the **Standalone `.exe`**, `KitPanel Uninstaller.exe` - no installer required (the ZIP contains only this single self-contained executable).

> [!TIP]
> **7-Day Free Pro Trial included with every download.** Every download automatically unlocks a **7-Day Free Pro Trial** on first launch - no credit card and no account required. When the trial ends, the app stays on Free.

> **SHA-256 verified auto-updates (since v0.1.2-beta).** KitPanel Uninstaller can now update itself: the Update available notice downloads the release ZIP and its SHA256SUMS.txt over HTTPS, verifies the SHA-256 strictly, and swaps the standalone .exe safely with backup and rollback before relaunching. Manual ZIP downloads are no longer required for future releases.

## New in v0.2.0-beta

- **Move to Drive (Pro, unlocked in the 7-day free trial):** move installed apps, AppData/cache folders, or custom/Documents folders to another drive with NTFS directory junctions so apps keep launching from the exact same spot. Includes a whole-PC drive selector, lazy expandable trees, sorting, cross-tab multi-select batch moving, media-aware `robocopy`, byte/count verification, atomic `.kp_bak` backup and rollback, one-click `Move Back (Undo)`, and a read-only Detected Junctions inspector.
- **Hardened leftover cleanup:** stricter leftover matching keeps generic tokens (`games`, `launcher`, `client`, etc.) from touching unrelated shortcuts, Steam icons, or launcher metadata. Only High-confidence matches are pre-checked.
- **Stability:** fixed the `Move to Drive` startup resource crash, fixed `LoadingBanner` clipping, and enabled `IncludeNativeLibrariesForSelfExtract=true` permanently for clean-PC single-file launches.

## What's Included

Items marked **Pro** or **Ultra** need that edition. Everything else is in Free.

| Group | Tools |
| :--- | :--- |
| **Uninstall & Leftovers** | Uninstaller workspace · Deep leftover cleanup · Forced uninstall · Registry cleaner · Batch uninstall up to 3 apps **Free** · Hunter Mode **Pro** · Traced Programs **Pro** |
| **Move to Drive** | Move installed apps, AppData/cache, and custom/Documents folders to another drive with NTFS junctions **Pro** (unlocked in the 7-day free trial) |
| **4 Cleaners** | Windows cleaner · Office cleaner · Browsers cleaner · Junk files cleaner |
| **Privacy & Shredder** | Evidence Remover **Pro** · Unrecoverable Delete **Pro** · Real-Time Monitoring **Pro** · Logs Database **Pro** |
| **System Tools & Backup** | Autorun manager · Windows Apps · Windows Tools · History · Backup Manager & Restore Points **Pro** · Custom Groups **Pro** · Storage Explorer **Ultra** · Advanced Mode **Ultra** |

## Editions & Early Bird Pricing

> [!IMPORTANT]
> **Early Bird discounts are live for a limited time:** **Pro 50% OFF** (~~$12~~ **$5.99** one-time) and **Ultra 48% OFF** (~~$29~~ **$14.99 / year**).

| Edition | Price | Highlights |
| :--- | :--- | :--- |
| **Free** | **$0** · forever | Core tools · Batch Uninstall up to 3 apps · **7-Day Free Pro Trial included** |
| **Pro** · `Recommended` · **`50% OFF Early Bird`** | ~~$12~~ **$5.99** one-time · Forever | Batch up to 10 apps · Real-Time Monitoring · Traced Programs · Hunter Mode · Logs · Evidence Remover · Unrecoverable Delete · Backup Manager & Restore Points · Custom Groups |
| **Ultra** · **`48% OFF Early Bird`** | ~~$29~~ **$14.99 / year** (or **$2.99 / mo**) · Pro → Ultra Year 1: **$9.99** | Everything in Pro · Storage Explorer · Advanced Mode · Unlimited Batch · Priority Support · **Coming Soon:** AI Leftover Analysis & Cloud Sync |

The Free edition is free forever. Compare plans and use Redeem Code inside the app under **Plans & Features** - see [Pricing](https://kitpanelhq.web.app/uninstaller#pricing).

## Verify Download (SHA-256)

```powershell
$zip = "KitPanelUninstaller-v0.2.0-beta-win-x64.zip"
Get-FileHash .\$zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

The hash must match [`SHA256SUMS.txt`](SHA256SUMS.txt) exactly. The same checksum is attached to the release. If it does not match, do not run the file.

## Requirements & Beta Limits

- Windows 10 or 11, x64. The .NET 10 runtime is bundled in the Standalone `.exe` inside the ZIP.
- Binaries are unsigned; SmartScreen warnings are expected.
- No installer, Start Menu shortcuts, or Add/Remove Programs entry. To remove the app, delete the extracted executable/folder.
- App data is stored under `%LOCALAPPDATA%\ProjectUninstaller`.
- Beta quality: some secondary views are still being polished.
- Tier gating is a runtime feature switch, not a security boundary.

---

<div align="center">

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/kitpanel-wordmark-dark.png" />
    <img src="assets/kitpanel-wordmark-light.png" alt="KitPanel" width="84" />
  </picture>
</p>

<p><strong>Power tools. Total control.</strong> - KitPanel · Built in Nepal</p>

<p>
  <a href="https://kitpanelhq.web.app/uninstaller">Product Page</a> ·
  <a href="https://kitpanelhq.web.app/uninstaller#pricing">Pricing</a> ·
  <a href="https://kitpanelhq.web.app">KitPanel HQ</a> ·
  <a href="https://github.com/KitPanel/kitpanel-uninstaller/releases">Releases</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://x.com/kitpanel">@kitpanel</a>
</p>

</div>
