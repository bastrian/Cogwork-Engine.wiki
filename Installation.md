# Installation

## Requirements

- Apache 2.4 with `.htaccess` and `mod_rewrite` enabled
- PHP 8.3 or newer
- cURL, JSON, mbstring, OpenSSL, PDO, and ZIP PHP extensions
- PDO SQLite or PDO MySQL
- A writable `storage/` directory
- Enough space for mod files, packages, and backups

## Shared-hosting installation

1. Download the latest Cogwork Engine release.
2. Upload its contents into a dedicated directory, for example
   `public_html/cogwork-engine`.
3. Make `storage/` writable by PHP. Prefer `0770`; use the hosting provider's
   recommendation if PHP runs under another account.
4. Before installation, verify that requests to `app/`, `config/`, `lang/`,
   `storage/`, `tests/`, and `vendor/` return HTTP 403 or 404.
5. Open the application URL and follow the installer.

The installer checks the PHP version, extensions, database drivers, storage
permissions, and effective HTTPS state. It asks for the administrator password
twice, creates the first administrator account, and locks itself after a
successful installation.

## Database choice

SQLite is recommended for small and straightforward installations. Its default
database lives below `storage/`, but the advanced installer option can place it
elsewhere. For MySQL, create an empty database and account in the hosting panel
before running the installer.

Credentials and generated secrets are stored in `storage/config.php`. Never
make that file downloadable.

## HTTPS and reverse proxies

Set the canonical URL to the public address users visit, such as
`https://packs.example.com`. If a reverse proxy terminates TLS, add only the IP
or CIDR of the proxy that directly connects to Cogwork Engine. Do not trust all
networks or visitor addresses. Password recovery, TOTP enrollment, passkeys,
and verification links remain unavailable until the effective request is
trusted HTTPS.

## Docker test deployment

```bash
MODRIGHT_BIND=127.0.0.1 MODRIGHT_PORT=8080 docker compose up -d web
docker compose --profile test run --rm test
```

The `MODRIGHT_*` environment names and Docker volume retain their legacy names
for upgrade compatibility.

## After installation

- Enable HTTPS before exposing the application.
- Sign in and complete or skip the introductory tutorial.
- Create ordinary user accounts if needed.
- Import or create a pack, synchronize its files, and validate it before build.
- Configure the optional cron endpoint if browser-driven jobs are unsuitable.
