# Operations and troubleshooting

## Routine operation

- Refresh cached catalog data after imports and periodically afterward.
- Synchronize before validation and server builds.
- Validate before every release; errors block builds, warnings do not.
- Keep the job page open or configure cron for queued work.
- Retain application/database backups and separate world backups.
- Keep PHP, Apache, and the host operating system supported and patched.

Administration → System is divided into Overview, Features, Security,
Integrations, Maintenance, Data & backups, and Updates. Health diagnostics stay
on Overview; selecting another area displays only its related controls.

## Upgrades

Replace application files while preserving the entire `storage/` directory and
its configuration. Database migrations are additive and run on the next request.
Create a backup first and test major upgrades on a copy when possible.

## Troubleshooting

- **Job appears idle:** reopen its page, retry it, or invoke cron. Review the
  current item and recent activity.
- **Catalog refresh fails:** existing cached metadata remains usable. Retry when
  Modrinth recovers.
- **Build is blocked:** open Validation and resolve every error.
- **Server build reports missing files:** run Sync files and restore missing
  private JARs manually.
- **Upload is rejected:** check `upload_max_filesize`, `post_max_size`, available
  disk space, archive limits, and file validity.
- **Restore collision:** use an empty installation or deliberately enable
  overwrite after taking another backup.
- **Application error:** use the displayed reference identifier to find the
  corresponding full error in the PHP/server log.
- **Passkey setup asks to sign in again:** confirm the current password in
  Account Security. Sensitive factor changes require authentication within the
  previous 15 minutes.
- **External connection fails:** inspect the Modrinth-specific or general
  outbound proxy separately and use the corresponding connection test.

## Security checks

Terminate HTTPS before exposing the application. Confirm protected directories,
repository metadata, Composer files, and documentation return HTTP 403 or 404.
Use unique passwords, restrict access further where practical, rotate an exposed
cron token, and periodically test restoration.
