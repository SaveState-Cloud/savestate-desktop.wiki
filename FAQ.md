# Frequently Asked Questions

## Which operating systems are supported?

The released client supports Windows 10 and Windows 11 on x64 computers. Linux distribution is not currently released.

## Is SaveState a complete disk-image backup?

No. It protects selected files, folders, application recovery data, and native MySQL or MariaDB logical dumps. It is not a bare-metal system-image product.

## Are backups encrypted before upload?

Yes. Backup contents are encrypted on the Windows computer before upload. Read [[Encryption and Recovery|Encryption-and-Recovery]] for the important account and key boundaries.

## Can SaveState support recover my encrypted backups from email alone?

No. Email, MFA, and account recovery codes can restore account access, but they cannot decrypt an existing vault. You still need the previous vault password, offline vault recovery key, or a matching remembered device.

## What happens if I lose every vault recovery method?

The old encrypted data becomes unrecoverable. This is why the one-time offline vault recovery key must be stored separately and checked before acknowledgement.

## Do scheduled backups run while the app is closed?

No. The app must be running with a usable signed-in and unlocked workspace, and Windows must be awake.

## What time zone do schedules use?

The Windows machine's local time zone. The app also displays UTC equivalents for verification.

## Can I keep unlimited backup versions?

A profile retention value of `0` means unlimited profile retention, but account storage quotas and service lifecycle rules still apply.

## Why is the stored size smaller than my source data?

Kopia uses content-defined deduplication and zstd compression before encrypted storage. Savings depend on the workload and should not be assumed in advance.

## Can I restore individual files?

The app can browse and selectively restore compatible backups. Selective restore is not available for every deduplicated format; use **Restore All** when the app requires it.

## Does VSS guarantee a consistent database backup?

No. VSS provides a stable filesystem view but does not guarantee logical consistency for every application. Use the native MySQL/MariaDB backup workflow or the application's supported recovery process.

## Is the desktop application open source?

Yes. The desktop source is public and licensed under GPL-3.0-only. SaveState's hosted API, website, billing, storage infrastructure, operator Engine, and partner services are separate components and are not included in this repository.

## Where should I report a bug?

Use [GitHub Issues](https://github.com/SaveState-Cloud/savestate-desktop/issues) for reproducible desktop defects that contain no secrets or customer data. Use [SaveState support](https://savestate.dk/support) for account or product help.

Report security problems privately through [GitHub Security Advisories](https://github.com/SaveState-Cloud/savestate-desktop/security/advisories/new).

