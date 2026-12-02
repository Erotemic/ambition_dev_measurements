# Shared embedded content, 2026-12-02

## Inputs

- Ambition implementation: `928222c90`.
- SHA-256 of the selected `published.json`:
  `d40356e89d21e25e43f541d61a74ce51377ec70e208d451bea67a533e2b7d750`.
- SHA-256 of the Android staged asset hash list:
  `f2ccdd3f817ee6022bc56d2f2fa6ddb1f1eb26b869aa629085f80e14ecbd330c`.
- November 23 comparison APK:
  `ambition_platformer2d_actor_monolith-debug-arm64-v8a.apk`. It contains
  the asset selection from that date.

## Linked payloads

Search each executable for the full byte sequence of each payload. Obtain
the byte sequence from the owner build's generated `include_bytes!` paths.
The November sample uses the local ARM64 release library. The current sample
uses `cargo build -p ambition_app --features static_content --bin ambition_game_bin`
on Linux.

| Payload | Bytes | November ARM64 copies | Current Linux copies | Current ARM64 copies |
| --- | ---: | ---: | ---: | ---: |
| `boss_core.png` | 17,367 | 6 | 1 | 1 |
| `door_zone.png` | 6,807 | 6 | 1 | 1 |
| `player_robot_v3_portraits.png` | 261,976 | 6 | 1 | 1 |
| `robot_parts.png` | 115,821 | 6 | 1 | 1 |
| `sandbag_parts.png` | 87,832 | 6 | 1 | 1 |

The five largest current prepared part tables each occur once in both
current executables. They have 1,269,865 to 1,697,070 bytes. The native owner emits
15,758 payload references for 255,838,921 bytes. The native and served
library views pass the test for shared metadata and equal asset paths.

## Reader and asset staging

- The installed asset reader test passed with the Bevy feature.
- The Linux static executable passed the shared-host acceptance cycle from
  `/tmp` with `BEVY_ASSET_ROOT` set to the Android staging directory.
  Ambition, Sanic, and Mary-O loaded. The host returned to the launcher and
  exited. The run used `AMBITION_QUALITY_PROFILE=medium`.
- The Android release asset audit accepted 37,484 files and 3,729,219,998
  staged bytes.
- The staged set contains 18,844 PNG paths for 17,226 distinct SHA-256
  values. Duplicate entries account for 70,581,183 bytes.
  Duplicate members of published bundles account for 70,262,755 bytes.
  The Full GNUton boss sheet names account for 54,336,215 of those bytes.
  The reduced tiers have different bytes at the two paths.

## APK sizes

Build with `CARGO_NET_OFFLINE=true ./build_for_android.sh --size-report`. The
result is `ambition_platformer2d_actor-debug-arm64-v8a.apk`. The ZIP audit
accepted all 37,484 staged files. The packaged native library and the
sampled stripped library have the same size and CRC.

| Measure | November 23 bytes | December 2 bytes |
| --- | ---: | ---: |
| APK | 2,927,018,363 | 3,382,618,751 |
| Native library in APK | 384,588,667 | 165,162,608 |
| Extracted native library | 1,546,557,936 | 639,454,144 |
| Assets in APK | 2,520,433,918 | 3,192,041,878 |
| Uncompressed assets | 2,935,972,831 | 3,729,219,998 |

The compressed native library decreased by 209 MiB. The extracted library
decreased by 865 MiB. Assets in the APK increased by 640 MiB. The full APK
increased by 434 MiB. The snapshots use different asset selections and
executable revisions, so the size differences include those changes.
There was no Android device for installation, startup, or memory measurements.
