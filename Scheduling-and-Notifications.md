# Scheduling and Notifications

## Local-time scheduling

Backup times are entered using the Windows machine's local clock. For example, `14:15` means 14:15 in the machine's current time zone. The app shows the corresponding UTC times after entry so the conversion can be checked.

You can enter multiple comma-separated times, such as:

```text
02:00, 14:00
```

The repeat interval is measured in days and is only used when at least one backup time is configured. Leave the time field blank for a manual-only profile.

## What a scheduled job requires

At the scheduled time:

- SaveState Vault must be running;
- the relevant account workspace must be signed in and the vault unlocked;
- Windows must be awake;
- the source must be available; and
- the account must have sufficient entitlement and storage capacity.

Check the Windows clock and time-zone setting if the displayed local and UTC times are unexpected.

## Missed jobs and retries

Transient scheduled-backup failures use bounded automatic retries. Credential, encryption-key, missing-tool, and quota failures wait for customer action instead of retrying forever. When the scheduler detects overdue work, it performs a bounded catch-up rather than launching an unlimited queue of duplicate missed runs.

Review the profile state and recent job details after a failure. Fix the underlying cause, then run the profile manually if you need an immediate backup.

## Discord webhook notifications

SaveState can deliver backup and restore alerts to a Discord webhook without installing a Discord bot.

1. In Discord, open **Server Settings → Integrations → Webhooks**.
2. Create a webhook and copy its URL.
3. In SaveState Vault, open **Settings → Notifications**.
4. Paste the URL.
5. Choose which events should be sent.
6. Save the settings.
7. Choose **Test Notification** and confirm that Discord receives it.

Supported choices include successful and failed backups, successful and failed restores, and scheduled-backup reminders. After saving, the webhook credential is treated as write-only by the interface.

