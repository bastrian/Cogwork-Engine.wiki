# Migration workbench

The migration workbench compares newer Minecraft releases across Forge,
NeoForge, Fabric, and Quilt. It helps answer which target retains the greatest
part of the current pack; it cannot prove that a migrated pack or world will run
correctly.

## Analysis

The resumable scan checks each Modrinth project for a target version and reports:

- directly compatible mods;
- unavailable or blocked mods;
- unknown results caused by service failures or local-only JARs;
- required dependency additions and removals;
- same-project cross-loader versions;
- curated replacement suggestions.

Mark mods as essential, normal, or optional so recommendations reflect their
importance. Different-project replacements always require explicit approval.

## Applying a target

Applying a recommendation creates a separate pack. It never rewrites the source
pack. Cogwork Engine copies applicable override layers and server settings,
updates Minecraft, loader, loader version, and Java guidance, and records a
migration manifest.

After creating the migration copy:

1. Synchronize its files.
2. Resolve every validation error and manually review unknown entries.
3. Review loader-specific configuration and scripts.
4. Build both the intended client and dedicated-server packages.
5. Test with a copied world and inspect the complete startup log.

Modrinth compatibility is publisher-declared metadata. Always retain the
original pack and an independent world backup until testing is complete.
