# Encryption and Recovery

## The short version

Backup data is encrypted on the Windows computer before upload. The account has a random 32-byte vault master key. That master key—not the account password—is the key material used for the encrypted repository.

The master key is placed inside a versioned encrypted envelope. The current envelope has:

- a password-protected unlock slot; and
- a one-time offline vault-recovery slot.

Both slots unlock the same master key. Changing an account password does not intentionally create a new backup key or re-encrypt all stored backups.

## Account recovery is not vault recovery

Email links, authenticator codes, and account recovery codes can prove control of the SaveState account. They do not decrypt existing backups.

To unlock an existing vault after account recovery, the client still needs one of these:

- the previous vault password;
- the offline vault recovery key; or
- the matching master key remembered in Windows Credential Manager on a trusted device.

This separation prevents email-only account recovery from silently becoming a backup-decryption key.

## Store the offline key safely

The offline vault recovery key is shown once when the envelope is created. Store it separately from the computer being backed up. A password manager, encrypted removable medium stored elsewhere, or a controlled offline record are common choices.

Do not:

- save the only copy inside the protected computer;
- email it to yourself in plain text;
- paste it into support tickets; or
- confuse it with MFA or account recovery codes.

If every vault unlock factor is lost, SaveState may be able to restore account access but cannot make the old encrypted backup data decryptable.

## Remember me

When **Remember me on this PC** is enabled, the session and decrypted master key are stored in Windows Credential Manager. Explicit sign-out removes both after active backup work is stopped or sign-out is cancelled. Use this option only on a trusted Windows account.

## Technical summary

The envelope uses AES-256-GCM to wrap the master key. The password slot derives its wrapping key using a fixed Argon2id profile. The API stores the encrypted envelope, key identifier, and a one-way possession verifier; it does not receive a plaintext copy of the master key.

The account password is still sent to the SaveState API over HTTPS for authentication. SaveState therefore describes this as **client-side encryption**, not strict zero-knowledge authentication.

The complete developer invariants are documented in [`docs/VAULT_RECOVERY.md`](https://github.com/SaveState-Cloud/savestate-desktop/blob/main/docs/VAULT_RECOVERY.md).

