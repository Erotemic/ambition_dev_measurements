# GNUton comparison sheets, 2026-12-02

The runtime boss layer loader needs a published sheet record for each layer.
The three fused comparison names have no such records. The fused sheet
record names `gnu_ton_boss_spritesheet.png`. The giant's standalone hands
record names `giant_gnu_hands_spritesheet.png`. Both remain in the runtime
package.

The renderer change is `ab21a5e4`. A normal build skips the body comparison
layer across the fused sheet's 472 frames. The `--reference` command still
paints the body comparison. A one-frame probe used the real fused and hands
painters. It confirmed that the runtime and reference paths emit the same
fused and hands PNGs and sheet records. The GNUton seam and motion suite
passed 55 tests.

## Publication lineage

- Source bundle: `4b83f3910a2f1daf58951a6302aa7dfd618f61f5024fd4fbe7da8fc7c80db08e`.
- Result bundle: `c6e4933add84e56cb14627aef953fde952929e0a2a0f5aa1813eb4faae6f8d98`.

The new bundle keeps the old render recipe and names its source bundle in
`recipe.publication_revision`. The full, body, and hands comparison PNGs
from all four tiers went to review. All twelve keep their exact SHA-256 and
size. All retained runtime files in the selection keep their hashes. The
original bundle stays available.

## Matched Android staging

Both stages use the same runtime content apart from the comparison members.
The check maps the target's retained paths to its new bundle ID and compares
the SHA-256 and size of every retained file. The ten omitted objects have
no other runtime source in the selection. Two image payloads still serve
retained members.

| Measure | Before | After |
| --- | ---: | ---: |
| Files | 35,889 | 35,879 |
| Bytes | 3,660,912,488 | 3,537,013,848 |

The stage saved 123,898,640 bytes (118.2 MiB). Each installed PNG with a
`_spritesheet` source name has a recorded dependency from the runtime
sheet parser. The desktop headless game loaded `gnu_ton_arena` from the
updated publication and completed 60 ticks.

The Asset Inspector scan finds the retained fused and hands sheets. The
accepted manifest lists the comparison PNGs under review.

## Android APK

The ARM64 build and ZIP audit passed for all 35,879 assets. The previous
APK was 3,310,563,047 bytes. The new APK is 3,188,023,827 bytes. The ten
omitted entries occupied 123,898,640 bytes in the previous ZIP.
Other published assets changed between APKs. The matched staging
comparison isolates the change to the GNUton sheets. There was no
attached Android device for startup or memory measurements.
