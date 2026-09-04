# Database Backups

SaveState Desktop supports native logical backups for MySQL and MariaDB, including compatible XAMPP installations.

## Before starting

You need:

- a reachable MySQL or MariaDB server;
- a database account with enough permission to read the selected data;
- compatible dump and client tools installed on the computer; and
- enough SaveState profile capacity for an automated database profile.

Use a dedicated database account with only the permissions required for backup and restore testing.

## Create a database backup

1. Open **Databases**.
2. Choose **Add database backup**.
3. Enter a clear backup name.
4. Enter the connection string and password.
5. Let SaveState scan for database tools, or select the correct executables in the advanced section.
6. Choose **Test Connection**. A successful test is required before the profile can be saved.
7. Choose the scope:
   - every non-system database;
   - selected databases; or
   - selected tables.
8. Choose whether to include database creation statements and, when supported, users and grants.
9. Enter optional local backup times and a repeat interval.
10. Save the database backup.

The database password is stored in Windows Credential Manager, not in the visible profile data.

## How database data is handled

The native database dump is streamed directly into Kopia. Restore data is streamed into the native database client. SaveState does not need to create an intermediate plaintext SQL dump file for these operations.

## Consistency warning

VSS gives a stable filesystem view but does not guarantee logical consistency for every stateful application. Use SaveState's native MySQL or MariaDB workflow—or the database vendor's supported dump/snapshot process—rather than treating copied live database files as a complete database backup.

## Restore testing

Test into a non-production database environment. Confirm schemas, records, application behavior, users, grants, character sets, and time zones as applicable. A completed dump is not a substitute for a tested application recovery.

