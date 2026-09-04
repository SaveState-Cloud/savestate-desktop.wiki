# Restoring Data

## Restore a complete backup

1. Open **My Backups**.
2. Navigate to the folder containing the backup.
3. Choose the backup's restore action.
4. Select a destination folder.
5. Confirm **Restore All**.
6. Leave the app open until the restore finishes.

SaveState downloads the encrypted repository data and decrypts it on your computer. A temporary hidden staging directory is used so an incomplete restore does not appear as a completed destination.

## Browse and selectively restore

The backup browser can display the contents of compatible backups and let you select files. Selective restore is not currently supported for every deduplicated backup format. If the app says selective restore is unavailable, use **Restore All** and copy the files you need from the restored result.

## Restore destination

For testing, choose an empty destination that is separate from the live source. This avoids overwriting current files and makes comparison easier.

Before restoring large backups, check:

- available disk space;
- permission to write to the destination;
- antivirus or endpoint rules that could block restored files; and
- whether another application has the destination files open.

## Database restores

Database restore points use the configured native database client. Restore into a safe non-production environment first. Validate the recovered database and application before replacing a live system.

## After a restore

Open representative files, compare expected dates and contents, and run the recovered application where applicable. Record the result and repeat restore tests periodically.

