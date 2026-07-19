# Administration and security

## System administration

Administration → System is organized into focused areas:

- **Overview** shows application health and redacted diagnostics.
- **Features** enables optional capabilities and records changes in the audit log.
- **Security** configures the canonical HTTPS URL, trusted proxies, session
  lifetimes, two-factor policy, password recovery, and emergency recovery.
- **Integrations** configures SMTP, Google reCAPTCHA, Modrinth connectivity, and
  restricted outbound proxies.
- **Maintenance** controls maintenance windows, processing policy, and localized
  announcements.
- **Data & backups** contains retention, portable backup and restore,
  configuration transfer, migration mappings, and cron information.
- **Updates** checks GitHub release metadata and produces an upgrade-readiness
  report. Cogwork Engine never installs an update automatically.

Feature dependencies are validated before saving. Password recovery requires a
sender address and trusted HTTPS; passkeys require trusted HTTPS and two-factor
authentication. The optional reason field adds context to the audit record.

## Account security

Users can register an RFC 6238 authenticator app, generate single-use recovery
codes, and register one or more passkeys such as Windows Hello or a security
key. Store recovery codes offline. Sensitive changes require the current
password when the sign-in is more than 15 minutes old.

After the password step, the sign-in screen adapts to enrolled factors:

- one primary factor displays its matching challenge directly;
- TOTP plus a passkey displays a choice first;
- recovery codes and optional email recovery remain secondary links.

Email codes are a compatibility recovery mechanism only when the two-factor
policy is optional. Enforced administrator or site-wide two-factor policies do
not allow email to bypass an enrolled strong factor.

## Abuse protection and reCAPTCHA

Persistent throttling protects password, recovery, MFA, passkey, and email
operations across sessions. Google reCAPTCHA v3 is optional and can protect
login and forgot-password forms. Administrators choose whether provider outage
continues with local rate limiting and 2FA or blocks the protected operation.

## Maintenance and announcements

Maintenance mode returns HTTP 503 to ordinary users while preserving
administrator access. Administrators choose whether new jobs, queued steps,
cron, outbound mail, and the public status endpoint continue. Preview the page
before activation and keep the documented host-level emergency escape hatch.

Announcements can be localized, scheduled, targeted, dismissed where allowed,
archived, and audited. Critical and maintenance notices remain visible.

## Updates and recovery

The update checker reads only the public Cogwork Engine GitHub release feed.
Before a manual upgrade, download the readiness report, create matching file and
database backups, verify the release SHA-256 checksum, and preserve the prior
application version for rollback. Emergency recovery actions revoke sessions
and require the current administrator password plus explicit confirmation.
