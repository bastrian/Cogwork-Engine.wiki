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

Administrators can create, disable, re-enable, promote, demote, and reset
accounts. Transfer owned packs before disabling an owner. Password, role, and
enabled-state changes invalidate older sessions on their next request.

Ownership and permission changes are recorded in the audit log. If the final
administrator account becomes inaccessible, recover a protected database backup
rather than editing authorization rows through the web.
