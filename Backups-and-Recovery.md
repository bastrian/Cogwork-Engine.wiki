# Backups and recovery

## Logical backups

Settings → Backup and migration exports pack indexes, synchronized files,
override layers, generated packages, build manifests, server options, and cached
Modrinth metadata.

It intentionally excludes accounts, password hashes, application keys, cron
tokens, sessions, audit logs, transient jobs, and database credentials.

Restore validates archive paths, entry count, expanded size, metadata, and pack
indexes before importing. Pack-ID collisions are rejected by default. Enable
overwrite only when intentionally restoring the same installation, and make an
independent backup first.

## Complete disaster recovery

For SQLite, preserve:

- `storage/config.php`;
- the configured SQLite database;
- the entire `storage/` directory.

For MySQL, preserve `storage/config.php`, a database dump, and `storage/`.
Logical Cogwork Engine backups are portable between SQLite and MySQL, but they
do not replace a complete account/database backup.

Keep Minecraft world backups independently. Generated server packages and the
application backup do not guarantee protection of a running server's world.
