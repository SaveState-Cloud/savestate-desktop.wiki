# Troubleshooting

## A scheduled backup did not run

Check these in order:

1. Confirm that the profile is enabled and has at least one backup time.
2. Confirm that the time is correct for the Windows machine's local clock and time zone.
3. Confirm that SaveState Vault was running and Windows was awake.
4. Confirm that the account was signed in and the vault was unlocked.
5. Confirm that the source folder, drive, network share, or database was available.
6. Check the profile and recent job status for a specific error.
7. Check account storage and automated-profile limits.
8. Run the profile manually after fixing the cause.

## A backup failed with a read error

SaveState fails a snapshot when Kopia cannot read a file or directory instead of treating an incomplete snapshot as successful. Check Windows permissions, locked files, disconnected drives, unavailable network paths, and endpoint-security logs.

VSS is used when available, but it does not make every file or application readable in every situation.

## Repository key mismatch

A repository-key mismatch means the selected encrypted repository was created with a different vault key. SaveState refuses to overwrite or reinterpret it because that could destroy recoverable data.

Try the previous vault password, the offline vault recovery key, or a trusted remembered device. Account email recovery or MFA alone cannot decrypt that repository. Do not delete the repository unless you have positively confirmed that its encrypted contents are disposable.

## The vault remains locked after password recovery

This is expected when account access was recovered but the old vault key has not been unlocked. Use the previous vault password, offline vault recovery key, or a matching remembered device. See [[Encryption and Recovery|Encryption-and-Recovery]].

## A restore fails

Check that:

- the destination exists and is writable;
- there is enough free space;
- another program is not locking the destination;
- endpoint security is not blocking the operation;
- the account is online and authenticated; and
- the vault key is unlocked.

For deduplicated backups, use **Restore All** when selective restore is unavailable.

## Discord notifications do not arrive

Use **Test Notification**. If it fails, create a fresh Discord webhook, paste the new URL, save, and test again. Confirm that the webhook still exists and can post to the selected channel.

## Windows warns about the installer

Only use the official download page or GitHub Releases. Verify the installer against `SHA256SUMS`. The current signing status is explained in [[Installation]].

## Still stuck?

For ordinary product help, use [SaveState support](https://savestate.dk/support). For a reproducible desktop-client defect that does not contain private customer information, use [GitHub Issues](https://github.com/SaveState-Cloud/savestate-desktop/issues).

Do not put credentials, recovery keys, private customer data, or undisclosed vulnerabilities in a public issue. Report suspected security problems privately through [GitHub Security Advisories](https://github.com/SaveState-Cloud/savestate-desktop/security/advisories/new).

