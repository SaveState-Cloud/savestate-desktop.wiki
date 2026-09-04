# Installation

## Requirements

- Windows 10 or Windows 11
- An x64 computer
- An internet connection
- A SaveState account with an active backup entitlement
- Enough free disk space for installation and any files you restore

## Download

Use one of the official sources:

- [SaveState download page](https://savestate.dk/download)
- [Latest GitHub release](https://github.com/SaveState-Cloud/savestate-desktop/releases/latest)

GitHub releases normally provide two Windows installers:

- `SaveState.Vault_<version>_x64-setup.exe` — the normal interactive installer.
- `SaveState.Vault_<version>_x64_en-US.msi` — useful for Windows Installer or managed deployment.

Do not download SaveState installers from mirrors, file-sharing sites, advertisements, or unsolicited messages.

## Verify the download

Each official release includes `SHA256SUMS`. To calculate the hash of a downloaded installer in PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 ".\SaveState.Vault_<version>_x64-setup.exe"
```

Compare the result with the matching entry in `SHA256SUMS` on the same GitHub release. The values must match exactly.

## Windows warnings

The project is applying for free Authenticode signing through SignPath. Until that process is complete, Windows SmartScreen may warn about an unsigned or uncommon installer. Only continue after confirming that the file came from an official source and its SHA-256 hash matches. Cancel if the source or hash is uncertain.

Tauri updater artifacts have a separate cryptographic signature. Automatic updates are installed only while backup-engine work is idle.

## First launch

1. Open SaveState Vault.
2. Sign in with your SaveState account.
3. If this is a new vault, save the one-time offline vault recovery key somewhere separate from the computer.
4. Continue with [[Getting Started|Getting-Started]].

## Uninstalling

Use **Installed apps** in Windows Settings. Uninstalling the client does not automatically prove that remote backup data was deleted. Manage stored backups and account retention through SaveState before uninstalling if deletion is your goal.
