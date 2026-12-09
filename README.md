# Fern — Legacy Minecraft Server Versions Mirror

This repository is a mirror of old Minecraft **server** jar files, hosted for Fern.

## Why does this exist?

Mojang only hosts recent versions on their official servers — these old ones (the 1.0–1.1 releases, the `b1.0`–`b1.8.1` betas, and the `a1.1.0`–`a1.2.6` alphas) are no longer available from them. I found them on the internet, downloaded them, and decided to host them myself so that Fern can be self-sufficient.

All of these files were found and downloaded from the [BetaCraft server archive](https://files.betacraft.uk/server-archive/), maintained by [BetaCraft](https://betacraft.uk), a project dedicated to legacy Minecraft versions. Thanks to them for keeping these around.

## Layout

```
releases/   1.0.0, 1.1, 1.2.1 - 1.2.4
beta/       b1.0 – b1.8.1
alpha/      a1.1.0 – a1.2.6
```

## Version → file mapping

Most files are named directly after their version, but a few are not. This table is the complete and authoritative mapping from version to file:

### Releases

| Version | File |
| ------- | ---- |
| 1.0, 1.0.1 | `releases/1.0.1.jar` |
| 1.1 | `releases/1.1.jar` |
| 1.2.1 | `releases/1.2.1.jar` |
| 1.2.2 | `releases/1.2.2.jar` |
| 1.2.3 | `releases/1.2.3.jar` |
| 1.2.4 | `releases/1.2.4.jar` |

### Betas

| Version | File |
| ------- | ---- |
| 1.0 | `beta/b1.0.jar` |
| 1.1 | `beta/b1.1.jar` |
| 1.1_01 | `beta/b1.1_01.jar` |
| 1.1_02 | `beta/b1.1_02.jar` |
| 1.2 | `beta/b1.2.jar` |
| 1.2_01 | `beta/b1.2_01.jar` |
| 1.3_01 | `beta/b1.3-1731.jar` |
| 1.4 | `beta/b1.4.jar` |
| 1.4_01 | `beta/b1.4_01.jar` |
| 1.5 | `beta/b1.5.jar` |
| 1.5_01 | `beta/b1.5_01.jar` |
| 1.6 | `beta/b1.6.jar` |
| 1.6.1 | `beta/b1.6.1.jar` |
| 1.6.2 | `beta/b1.6.2.jar` |
| 1.6.3 | `beta/b1.6.3.jar` |
| 1.6.4 | `beta/b1.6.4.jar` |
| 1.6.5 | `beta/b1.6.5.jar` |
| 1.6.6 | `beta/b1.6.6.jar` |
| 1.7 | `beta/b1.7.jar` |
| 1.7.2 | `beta/b1.7.2.jar` |
| 1.7.3 | `beta/b1.7.3.jar` |
| 1.8 | `beta/b1.8.jar` |
| 1.8.1 | `beta/b1.8.1.jar` |

### Alphas

Alpha files are named `a<version>.jar`. Note that in a few cases a single file covers two version numbers — in those cases the file is named after the first of the two versions.

| Version | File |
| ------- | ---- |
| 1.1.0 | `alpha/a1.1.0.jar` |
| 1.1.2, 1.1.2_01 | `alpha/a1.1.2_01.jar` |
| 1.2.0 | `alpha/a1.2.0.jar` |
| 1.2.0_1, 1.2.0_2 | `alpha/a1.2.0_1.jar` |
| 1.2.1 | `alpha/a1.2.1.jar` |
| 1.2.2 | `alpha/a1.2.2.jar` |
| 1.2.3 | `alpha/a1.2.3.jar` |
| 1.2.3_05 | `alpha/a1.2.3_05.jar` |
| 1.2.4_01 | `alpha/a1.2.4_01.jar` |
| 1.2.5 | `alpha/a1.2.5.jar` |
| 1.2.6 | `alpha/a1.2.6.jar` |

## Legal notice

I do **not** own any of these versions. Minecraft, and its server files, are the property of Mojang Studios / Microsoft. This mirror exists solely to keep Fern functional with the legacy versions and to preserve access to files that are no longer officially available.

If Mojang — or anyone else with a legitimate claim — has any problem with this repository or with any file hosted in it, please reach out to me at any time and I will take the content down right away.
