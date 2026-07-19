# Users and permissions

## Roles

**Administrators** can manage all users and packs, backups, migration replacement
mappings, and application settings. **Users** see packs they own and packs that
have been shared with them.

The account created by the installer is an administrator. Existing packs from
older single-user installations are assigned to that account during migration.

## Sharing packs

Pack owners can grant predefined Viewer, Contributor, or Maintainer access, or
select individual capabilities. Permissions cover viewing, metadata, mods,
synchronization, updates, migration, builds, server settings, sharing, and
deletion.

New and migrated packs are private to their creator. Only owners and
administrators can transfer ownership. Authorization is enforced on routes and
downloads; hiding a button is only a usability feature.

## Account administration

Administrators can create, disable, re-enable, promote, demote, and recover
accounts. They can send a single-use password-reset link or explicitly reset
all authentication factors. Transfer owned packs before deleting an owner.
Password, role, enabled-state, and factor-reset changes invalidate older
sessions.

Deleting an account removes its personal history and replaces retained
references with a non-identifying Deleted User label. Email addresses are
required so password recovery can be configured reliably.

Ownership and permission changes are recorded in the audit log. If the final
administrator account becomes inaccessible, recover a protected database backup
rather than editing authorization rows through the web.
