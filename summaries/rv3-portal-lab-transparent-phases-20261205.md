# Portal Lab transparent phases, 2026-12-05

Ambition commit `f977fcad97`. The desktop window opened Portal Lab with
the player at the starting position and no input. Both runs used Medium,
960 × 600, and llvmpipe with two workers. The sample comes from the last
five one-second observations after the room cover opened in each mode.

| Prepared transparent batches per observed frame | 2D | Side-on 2.5D |
| --- | ---: | ---: |
| 2D phases | 25–26 | 1 |
| 3D phases | 0 | 69–73 |
| Total | 25–26 | 70–74 |

The witness reads the sorted phases after Bevy prepares the render resources.
It counts each nonempty batch once and advances by its batch length, as
Bevy does when it dispatches each draw function. The count covers the
transparent phases of all queued views. Opaque passes, UI, postprocessing,
and GPU command counts need other measurements. The installed Vulkan
overlay stopped during capture. This run records the render-phase batches.

The witness source and both logs are in `tmp/renderer-parity/` in the
checkout used for the runs.
