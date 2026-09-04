# Backups and Profiles

## Quick Backup

Quick Backup is for a one-off selection of files or one folder. It does not create a reusable schedule.

1. Open **Quick Backup**.
2. Choose a destination folder in the SaveState vault.
3. Select one or more files, or select a folder.
4. Keep the app open until completion.

## Backup profiles

A backup profile remembers:

- a profile name;
- one source folder;
- optional local backup times;
- a repeat interval in days;
- retention; and
- the automatically created destination folder in the vault.

To create one, open **Backup Profiles**, choose **Create Backup Profile**, name it, select the source folder, and save it.

### Manual-only profiles

Leave **Backup Times** blank. The repeat interval is ignored until at least one time is present. You can still run the profile manually.

### Scheduled profiles

Enter one or more times such as `02:00, 14:00`. They use the Windows machine's local clock. The app displays UTC equivalents so you can verify the conversion.

The app must be running with a usable signed-in and unlocked account workspace for scheduled work. Keep the machine awake and ensure the source is available at run time. Read [[Scheduling and Notifications|Scheduling-and-Notifications]] for missed jobs and retries.

### Retention

Retention keeps the latest `N` backups made by that profile. A value of `0` means unlimited profile retention, subject to the account's storage and lifecycle rules.

Each profile gets its own vault folder. Moving a backup version out of that folder preserves it independently from the profile's latest-N cleanup.

### Deleting a profile

Deleting a profile can optionally delete backups still stored inside that profile's folder. Backups moved elsewhere are preserved. Read the confirmation carefully before continuing.

## What happens during a backup

SaveState uses Kopia to split and deduplicate content, compress it with zstd, encrypt it, and store an encrypted snapshot. On Windows, the client asks Kopia to use Volume Shadow Copy in `when-available` mode. If VSS is unavailable, normal traversal is used. File or directory read errors fail the snapshot instead of reporting an incomplete backup as successful.

Compression and deduplication savings depend on the files. A successful snapshot confirms capture and storage, not that every application can be recovered correctly. Test a restore.

## Signing out during active work

If a backup is active, sign-out warns before stopping it. Confirming sign-out stops the active operation and cleans up its uncommitted snapshot. Cancelling leaves the session and operation in place.

