# Privacy and Security

## Backup contents

Backup contents and Kopia repository objects are encrypted on the user's computer before upload. The hosted service proxies encrypted repository traffic through SaveState's ciphertext-only API gateway to Backblaze B2 EU Central. Restore traffic follows the reverse route and is decrypted on the user's computer.

The EU-residency statement applies to stored backup objects. It does not claim that every transient gateway-processing or network-routing location is inside the EU.

## Operational metadata

SaveState processes limited readable metadata needed for the app, customer dashboard, schedules, storage usage, and job health. Depending on the operation, this can include:

- snapshot identifiers;
- source path;
- timestamps;
- size and file count;
- vault folder;
- schedule timing; and
- job status.

This operational metadata is separate from the encrypted Kopia repository. It does not include backup file contents, repository passwords, or the decrypted vault master key.

Privacy-limited Engine job events are designed not to include source-folder paths, restore destinations, profile names, filenames, file contents, repository passwords, or decrypted keys. Some of that limited display metadata, such as a snapshot source path, may still be processed separately for the customer dashboard.

## Account and key boundary

The desktop generates and handles the vault master key and encrypts backups before upload. Hosted services handle account authentication, authorization, quotas, billing, storage scope, and operational telemetry.

The account password is transmitted to the API over HTTPS during authentication. The security claim is client-side encryption, not strict zero-knowledge authentication. See [[Encryption and Recovery|Encryption-and-Recovery]].

## Other network requests

The client communicates with `api.savestate.dk` for account operations, repository sessions, usage, backup metadata, schedules, job reports, settings, subscription actions, and update checks. Discord webhook delivery is performed by the hosted service after the user configures it. The runtime interface does not load analytics scripts or web fonts.

## Report a vulnerability

Do not open a public issue for a suspected vulnerability, exposed credential, or method of accessing another customer's data.

Use [GitHub private vulnerability reporting](https://github.com/SaveState-Cloud/savestate-desktop/security/advisories/new). Include the affected version, reproduction steps, likely impact, and suggested remediation if known. Do not access, download, or modify data that does not belong to you.

The repository's complete policies are available in [`PRIVACY.md`](https://github.com/SaveState-Cloud/savestate-desktop/blob/main/PRIVACY.md) and [`SECURITY.md`](https://github.com/SaveState-Cloud/savestate-desktop/blob/main/SECURITY.md).

