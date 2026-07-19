# Using Cogwork Engine

## Packs

Create an empty pack by selecting a Minecraft version, loader, and compatible
loader version, or import an existing local `.mrpack` or Modrinth version. An
import is staged for review before it creates a permanent pack.

Each pack keeps its index, synchronized files, override layers, packages,
server settings, and build history isolated from other packs.

## Managing mods

Search the cached or live Modrinth catalog, inspect compatibility, and add exact
versions. Bulk selection and private JAR uploads are supported. Private files
are hash-tracked but cannot be repaired automatically if their source is gone.

Environment flags describe whether a file is required, optional, or unsupported
on the client and server. Duplicate projects and filenames are rejected.

## Recommended workflow

1. **Refresh catalog** to update cached project metadata.
2. **Sync files** to download or repair indexed files.
3. **Validate** to find missing files, bad hashes, invalid environments, and
   override conflicts.
4. **Check updates** and review compatible changes.
5. **Apply updates**; Cogwork Engine backs up the current index first.
6. **Build** the required client or server profile.

## Background jobs

Imports, synchronization, updates, migration scans, and builds run as resumable
steps. Keep the job page open to process them in the browser. Closing or
refreshing the page is safe; reopening it continues the job. Failed and
cancelled jobs can be retried.

An administrator can configure the optional cron URL from Settings. Prefer an
`Authorization: Bearer` header over a query-string token whenever the hosting
cron interface supports custom headers.
