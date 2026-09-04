# Getting Started

This guide takes you from a new installation to a tested backup.

## 1. Sign in

Open SaveState Vault and enter your account email and password. **Remember me on this PC** stores the session and decrypted vault master key in Windows Credential Manager. Use it only on a Windows account and computer you trust.

## 2. Save the vault recovery key

When a new encrypted vault is created, SaveState displays a one-time offline vault recovery key.

1. Copy the key.
2. Store it somewhere separate from the computer being backed up, such as a password manager or an offline record.
3. Confirm that it was saved only after you have checked the copy.

This key is not the same as an email recovery link, authenticator code, or account recovery code. Those can restore access to the account, but they cannot decrypt existing backups.

## 3. Make a Quick Backup

1. Open **Quick Backup**.
2. Choose the vault folder where the backup should appear.
3. Select **Backup Files** or **Backup Folder**.
4. Choose the source on your computer.
5. Leave the app open until the operation reports completion.

The client encrypts data before it is uploaded.

## 4. Confirm that the backup appears

Open **My Backups** and refresh the list if needed. Navigate through the vault folders and confirm that the new backup is present.

## 5. Test a restore

1. Select the backup in **My Backups**.
2. Choose **Restore** or browse the backup.
3. Select a temporary destination folder that is different from the live source.
4. Restore the data.
5. Open representative restored files and confirm that they work.

Do not wait for an emergency to perform the first restore test.

## 6. Create a reusable profile

Open **Backup Profiles**, create a profile, select a source folder, and choose either:

- no backup time for a manual-only profile; or
- one or more times for automatic backups.

Times are entered using this computer's local clock. The app shows the UTC equivalents. See [[Backups and Profiles|Backups-and-Profiles]] and [[Scheduling and Notifications|Scheduling-and-Notifications]].

