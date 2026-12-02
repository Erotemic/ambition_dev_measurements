# Published PNG payload sharing, 2026-12-02

- Runtime and package code: Ambition `0eb1c9cdc`.
- Publication store: sprite renderer `24416179`.
- Baseline package measurements: [shared embedded content](2026-12-02-shared-embedded-content.md).
- SHA-256 of `published.json` in both runs:
  `d40356e89d21e25e43f541d61a74ce51377ec70e208d451bea67a533e2b7d750`.

`./scripts/regen/sprites.sh --share-selected-pngs` linked 1,785 selected
bundle members. The selection file has the same bytes. The bundle names,
member paths, and recipe and parent records keep their identities.

## Android staging

Compare the output of `package_asset_guard.py compose --profile android`
before and after. For each previous published PNG, look up its SHA-256
in the object directory of its library. Use the previous path for each
other file. The new contract has an entry for every resulting path. That
entry has the same size and SHA-256 and includes all the source and
declaration records of the previous entries.

| Measure | Before | After |
| --- | ---: | ---: |
| Files | 37,484 | 35,867 |
| Bytes | 3,729,219,998 | 3,658,957,243 |

The stage holds 70,262,755 fewer bytes (67.0 MiB). The two Full GNUton boss
sheet names use one payload of 54,336,215 bytes. The two reduced sheet
families keep their different bytes. One additional pair of identical
318,428-byte PNGs belongs to two sources. One is a game file and one is a
published library member.

The installed reader test opens one file through two different bundle
addresses. The quality fallback selects the same asset name as before.
The package tests for Android, Steam Deck, and Web preserve both sets of
source records and refuse a source whose bytes differ from its digest.
The Asset Inspector scan finds both published Full GNUton sheet names at
15,038 by 11,975 pixels with the same SHA-256.

## Android APK

`./build_for_android.sh --size-report` assembled the ARM64 debug APK with a
release native library. The final ZIP audit accepted all 35,867 asset files.
Every previous APK asset maps to an entry with the same size and CRC.

| Measure | Before bytes | After bytes |
| --- | ---: | ---: |
| APK | 3,382,618,751 | 3,310,563,047 |
| Assets in APK | 3,192,041,878 | 3,121,779,123 |
| Native library in APK | 165,162,608 | 166,030,222 |
| Extracted native library | 639,454,144 | 641,646,080 |

The APK is 68.7 MiB smaller. The extracted library grew by 2.1 MiB with
the new lookup data. There was no Android device for installation,
startup, or memory measurements.

## Sheet dependency check

Twelve members of `target:gnu_ton_boss` have only source records in the
previous package contract. They are the Full, body, and hands variants of
the fused sheet across four tiers. Ten objects have only those sources in
the new contract and hold 123,898,640 bytes. Two objects also serve another
selected source. Check the runtime consumers of these variants before
changing their publication roles.
