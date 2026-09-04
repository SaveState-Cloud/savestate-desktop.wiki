# SaveState Desktop Wiki

SaveState Desktop is the official open-source Windows client for [SaveState](https://savestate.dk), an encrypted cloud backup service. The app creates and restores encrypted backups, manages reusable backup profiles, and runs scheduled jobs on your computer.

## Start here

- [[Installation]] — download and install the Windows app safely.
- [[Getting Started|Getting-Started]] — sign in, protect your recovery key, create a backup, and test a restore.
- [[Backups and Profiles|Backups-and-Profiles]] — understand Quick Backup, scheduled profiles, retention, and folders.
- [[Database Backups|Database-Backups]] — protect MySQL and MariaDB databases.
- [[Restoring Data|Restoring-Data]] — restore a complete backup or selected files when supported.
- [[Encryption and Recovery|Encryption-and-Recovery]] — understand what protects your data and what you must keep safe.
- [[Scheduling and Notifications|Scheduling-and-Notifications]] — configure local-time schedules and Discord webhook alerts.
- [[Troubleshooting]] — solve common installation, backup, schedule, login, and restore problems.
- [[Privacy and Security|Privacy-and-Security]] — see what leaves the device and how to report a vulnerability.
- [[Building and Contributing|Building-and-Contributing]] — build the client and contribute under GPL-3.0-only.
- [[Frequently Asked Questions|FAQ]] — short answers to common questions.

## Current product boundary

The released client supports Windows 10 and Windows 11 on x64 computers. It protects selected files, folders, application recovery data, and native MySQL or MariaDB logical dumps. It is not a bare-metal disk-image product, and Linux distribution is not currently released.

Backup contents are encrypted on the computer before upload. SaveState processes limited operational metadata so the app and customer dashboard can show backups, schedules, storage usage, and job health. Read [[Encryption and Recovery|Encryption-and-Recovery]] and [[Privacy and Security|Privacy-and-Security]] before relying on the service for critical data.

## Important backup rule

A completed backup is only half of a recovery plan. Create a representative test restore and confirm that the recovered files or application actually work.

## Official links

- [SaveState website](https://savestate.dk)
- [Latest Windows release](https://github.com/SaveState-Cloud/savestate-desktop/releases/latest)
- [Source repository](https://github.com/SaveState-Cloud/savestate-desktop)
- [Public feature overview](https://savestate.dk/features)
- [Private vulnerability report](https://github.com/SaveState-Cloud/savestate-desktop/security/advisories/new)
