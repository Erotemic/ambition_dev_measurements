# Indoor darkness mask in The Salt Run

The test used Vulkan through llvmpipe (Mesa 25.2.8, LLVM 20.1.2)
on Linux x86-64. Both executables used Cargo's dev profile. The control
used the previous lighting files. Both used the same game inputs and
one 960 × 540 Ultra view. The selected art publication was
`847f96dbd92b4bd43efd80321091f9b839a4c523d034deb99531790ca24f6f01`.

```sh
AMBITION_QUALITY_PROFILE=ultra WGPU_BACKEND=vulkan capture_scene \
  intro_salt_run 720,340 salt.png 960x540 \
  --player-at 695,345@35 --player-holds right@82 --at-tick 137 --measure-from 82
```

The table shows whole-frame wall time for 55 samples per run, in run order.

| Indoor lighting | Median (ms) | p95 (ms) |
| --- | ---: | ---: |
| Terrain shadows | 38.13 | 46.58 |
| Soft mask | 34.92 | 44.23 |
| Soft mask | 38.38 | 47.78 |
| Terrain shadows | 38.79 | 58.21 |

The timings overlap between variants. The new path removes a 64 KiB
shadow-reach texture per dark view and removes indoor ray marches
and reach uploads. These measurements apply to software rendering.
