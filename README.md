# KitPanel Uninstaller

**Gone means gone.** A clean, modern Windows uninstaller and cleanup toolkit.

KitPanel Uninstaller removes a program, its leftovers, its registry keys and its
traces — and shows you exactly what it found before anything is deleted. It is a
portable Windows 10/11 x64 app built with .NET 10. No installer, no background
service and no account are needed.

- Product page: <https://kitpanelhq.web.app/uninstaller>
- Pricing and plans: <https://kitpanelhq.web.app/#pricing>
- Releases: <https://github.com/kitpanel/kitpanel-uninstaller/releases>

> **Beta software.** KitPanel Uninstaller can permanently delete files, folders
> and registry entries. Read the Beta Safety Disclaimer inside the download
> (`BETA_DISCLAIMER.md`) before use. Test on a VM or keep backups first.

## Download

Get the latest Free edition from the
[Releases page](https://github.com/kitpanel/kitpanel-uninstaller/releases/latest):

- `KitPanelUninstaller-v0.1.0-beta-win-x64.zip` — Free edition, Windows x64,
  self-contained (no separate .NET install required).
- `SHA256SUMS.txt` — SHA-256 checksum for the ZIP.

This repository is a **releases and documentation** repository. It contains no
source code.

## Install and run

1. Download `KitPanelUninstaller-v0.1.0-beta-win-x64.zip`.
2. Verify its SHA-256 checksum (see below).
3. Extract the ZIP to any folder.
4. Run `Uninstaller.UI.exe`.

To remove the app, delete the extracted folder. App data is stored under
`%LOCALAPPDATA%\ProjectUninstaller` and can be removed separately.

## Verify the SHA-256 checksum

Compare the hash of your downloaded ZIP with the value in `SHA256SUMS.txt`.

PowerShell:

```powershell
Get-FileHash .\KitPanelUninstaller-v0.1.0-beta-win-x64.zip -Algorithm SHA256
```

Command Prompt:

```bat
certutil -hashfile KitPanelUninstaller-v0.1.0-beta-win-x64.zip SHA256
```

The hash must match `SHA256SUMS.txt` exactly. If it does not match, do not run
the file.

## Free vs Pro vs Ultra

All editions use the same app binary. Tiers unlock extra tools at runtime in the
app (Plans & Features page, Redeem Code, or the automatic 7-day Pro Trial).

| | Free | Pro | Ultra |
|---|---|---|---|
| Core uninstaller, Windows Apps, Autorun, Windows Tools, History | Yes | Yes | Yes |
| 4 Cleaners (Windows, Office, Browsers, Junk Files) | Yes | Yes | Yes |
| Batch uninstall | Up to 3 apps | Up to 10 apps | Unlimited |
| Traced Programs | — | Yes | Yes |
| Hunter Mode | — | Yes | Yes |
| Logs Database | — | Yes | Yes |
| Evidence Remover | — | Yes | Yes |
| Unrecoverable Delete | — | Yes | Yes |
| Backup Manager & Restore Points | — | Yes | Yes |
| Custom Groups | — | Yes | Yes |
| Real-Time Monitoring | — | Yes | Yes |
| Storage Explorer | — | — | Yes |
| Advanced Mode | — | — | Yes |
| Priority Support | — | — | Yes |

The Free edition is free forever. See
<https://kitpanelhq.web.app/#pricing> for current Pro and Ultra prices.

## Requirements

- Windows 10 or 11, x64.
- The .NET 10 runtime is bundled in the ZIP.

## Known limits in v0.1.0-beta

- Beta quality; some secondary views are still being polished.
- Binaries are not code-signed, so SmartScreen warnings are expected.
- No installer, Start Menu shortcuts or Add/Remove Programs entry.
- Windows x64 only.
- Tier gating is a runtime feature switch, not a security boundary.

## Links

- Website: <https://kitpanelhq.web.app/uninstaller>
- Pricing: <https://kitpanelhq.web.app/#pricing>
- Releases: <https://github.com/kitpanel/kitpanel-uninstaller/releases>
- Organization: <https://github.com/kitpanel>

See [CHANGELOG.md](CHANGELOG.md) for release history.
