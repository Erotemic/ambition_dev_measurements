# Portal Lab sprite effects, 2026-12-05

Ambition commit `1918cffc5e`. The unoptimized desktop capture used
llvmpipe with two workers at Medium and 960 × 600. Both modes had one
gameplay output, one body, 26 portal apertures, and 160 prepared planar
meshes at tick 270. The capture put the player at (1850, 872) at tick 60
and equipped the helmet and shield at ticks 61 and 72.

| Measurement | 2D | Side-on 2.5D |
| --- | ---: | ---: |
| Frame wall time p50 / p95, ticks 150–270 | 36.5 / 41.3 ms | 68.3 / 76.5 ms |
| Live portal capture cameras | 1 | 1 |
| Images in the asset store | 318 | 317 |
| Total decoded image bytes | 124,042,708 | 122,994,132 |
| Visible plane sprite entities, last census sample | 49 | 12 |
| Transparent 2D pass mean CPU / GPU span | 0.042 / 8.32 ms | 0.031 / 5.64 ms |
| Transparent 3D pass mean CPU / GPU span | — | 0.089 / 43.50 ms |

Each mode has one 120-frame wall-time run. Census data comes from two
separate runs in the reverse order. The pass means include samples from
the start of each run. The sprite census counts entities and does not
count GPU draw calls. The GPU spans come from a software adapter. Pixel 5
verification remains open.

At Medium, the desktop comparison inset shows the same Portal Lab
projectile, helmet, and shield in both views. The cart ramp and cart
layers keep their image crop, pivot, placement, and color. The Mary-O
capture at tick 123 shows Solid Snake begin its defeat animation while
Mary-O keeps her normal color.

The capture files and logs are in `tmp/renderer-parity/` in the checkout
used for the runs.
