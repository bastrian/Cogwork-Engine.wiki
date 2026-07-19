# Server packs and build profiles

## Server configuration

Each pack stores its required Java version, minimum and maximum memory,
`server.properties`, Linux and Windows launch commands, exact-path exclusions,
override controls, and EULA state. `{MIN}` and `{MAX}` in launch commands are
replaced with the configured memory values.

Cogwork Engine never accepts the Minecraft EULA automatically. Generated packs
write the explicitly stored choice to `eula.txt`; review the current EULA before
enabling it.

## Build profiles

- **Standard** — chosen `.mrpack`, server ZIP, or combined target
- **Client** — client `.mrpack` without server-only files
- **Dedicated server** — server ZIP using saved server configuration
- **Lightweight client** — only client-required files
- **Development** — required and optional client-compatible files
- **Optional-mod bundle** — entries optional in either environment

Server builds apply common overrides followed by server overrides. They exclude
client overrides and files marked unsupported on the server. Synchronize files
before building so selected JARs can be verified with their recorded hashes.

Every successful normal build records a reproducibility manifest containing its
exact index, inputs, options, catalog timestamps, and package checksum. Rebuild
uses that manifest without changing the current pack.
