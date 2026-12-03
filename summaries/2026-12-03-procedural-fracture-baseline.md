# Procedural fracture baseline

Source commit `6f897cda250b`. Map commit `d598380d700e`. Sprite source
commit `be354a1030e`. The damage, effect, and debris source files match
the plan's reference commit `0b703d221386`.

## Map and art

The 31 inline map placements include 26 platforms and 5 pogo orbs.
Eleven have named looks. Eleven are persistent, nine have a timed return,
seven return when the room loads again, and four do not return.

The two targets each contain one idle frame and six fragment frames. Each
target has one PNG page at each tier. Read these values from the products of
`./scripts/regen/sprites.sh --target breakable_wood_crate --target mine_seam_wall`
in publication `07c749a7ebc7`. The RGBA8 column is width × height × 4.

| Source | Tier | Page size in pixels | PNG bytes | RGBA8 bytes | RON bytes |
|---|---|---:|---:|---:|---:|
| Crate | Full | 251 × 245 | 7,543 | 245,980 | 1,266 |
| Crate | Half | 125 × 126 | 17,658 | 63,000 | 873 |
| Crate | Quarter | 124 × 46 | 6,614 | 22,816 | 869 |
| Crate | Potato | 50 × 10 | 581 | 2,000 | 849 |
| Seam | Full | 298 × 316 | 18,114 | 376,672 | 1,221 |
| Seam | Half | 190 × 150 | 27,626 | 114,000 | 843 |
| Seam | Quarter | 123 × 58 | 9,115 | 28,536 | 835 |
| Seam | Potato | 51 × 21 | 1,266 | 4,284 | 840 |

The crate cuts cover 11,022 of 14,526 nontransparent source pixels. Two
or more cuts cover 287 of these pixels. The seam cuts cover 18,903 of
21,504 nontransparent pixels, with overlap at 105 pixels. Counted the
union and overlap of the source cut masks before adding edge color.

## Runtime

`cargo test -p ambition_breakables -p ambition_interaction --lib` passed
10 tests. The live room collapse fixture changed one support to broken and
published one fracture in its room. The support at the same position in the
other room stayed intact.

The native feature owns health and publishes room effects through
`VfxInRoom`. The renderer reads that channel for dust. The optional Avian
subscriber reads it for pieces and builds static collision on first use in
each room. Both read tuning from the prop sheet. The renderer has a shared
planar mesh path for the 2D and card views. The old fragments use sprites.

The resolved normal and build dependency tree for
`ambition_app --no-default-features --features rl_sim` includes native
breakables and the debris room marker crate. It excludes `ambition_render`,
Avian, and Bevy PBR. The default app includes all three. The current
`ambition_render` dependency tree reaches breakables through
`ambition_sim_view`, which both reads the breakable component and links the
actor and session crates. The renderer by itself excludes Avian and PBR.

## Visible legacy burst

Ran `capture_scene` from the tree at `ddd5f121f` with the legacy piece
rows and Avian still available. Used Linux desktop through Xvfb and the
Mesa llvmpipe Vulkan CPU adapter. Used Medium, a 640 × 360 plane view,
`science_mine_pocket`, a fixed camera at (534, 425), and a 48 × 112
seam preview at tick 65. All runs measured ticks 48 through 135.
The values are wall-clock milliseconds between frames, with one run per
condition. They include drawing and the simulation.

| Burst | Frame 65 | Frames 65–67 median / max | Frames 70–120 median / p95 | Peak pieces / accents / floor |
|---|---:|---:|---:|---:|
| Dormant | 25.59 | 25.59 / 28.82 | 24.35 / 28.29 | 0 / 0 / 0 |
| 1 legacy | 27.06 | 32.78 / 32.92 | 23.99 / 25.93 | 4 / 12 / 5 |
| 10 legacy | 29.22 | 30.02 / 32.83 | 24.47 / 30.07 | 24 / 36 / 5 |
| 50 legacy | 28.46 | 31.55 / 33.22 | 23.95 / 26.88 | 24 / 36 / 5 |
| 1 automatic, initial | 28.22 | 28.22 / 33.06 | 23.52 / 25.22 | 6 / 12 / 0 |

The asset registry held 262–263 images just before tick 65. Each run
kept the same image count at the burst and at tick 135. The legacy
single-burst run reported 69.2 MB in the room's global image census
at exit. The Medium seam page had finished drawing before the burst.
All 24 legacy pieces in each heavy run were still live at tick 135.
The automatic shot showed the same vein texture on moving geometric
pieces. It still used ballistic motion at this revision.

The image counts include the full application. The sample has no separate
GPU timing, Android timing, or per-burst memory measurement. The single
runs do not establish a performance change. Capture images and raw logs
are in `target/procedural-fracture-captures/` in the source checkout.


## Intact publication

Published the crate and seam from sprite commit `ca85f3ab` in selection
`36382a194e77`. Each tier has one page and one idle frame. Each sampled
idle rectangle has the same size and RGBA pixels as its legacy tier.
The three changed quality conversions and the Full sources have
accepted publication evidence.

| Source | Tier | Page size in pixels | PNG bytes | RGBA8 bytes | RON bytes |
|---|---|---:|---:|---:|---:|
| Crate | Full | 125 × 125 | 2,738 | 62,500 | 699 |
| Crate | Half | 64 × 64 | 6,170 | 16,384 | 456 |
| Crate | Quarter | 33 × 33 | 2,178 | 4,356 | 458 |
| Crate | Potato | 10 × 10 | 235 | 400 | 453 |
| Seam | Full | 98 × 226 | 8,232 | 88,592 | 666 |
| Seam | Half | 50 × 114 | 11,227 | 22,800 | 437 |
| Seam | Quarter | 26 × 58 | 3,391 | 6,032 | 435 |
| Seam | Potato | 10 × 21 | 561 | 840 | 455 |

The paired Medium crate previews each started with 295 images. The baked
burst drew four pieces and made seven static floor proxies. The authored
cuts drew six meshes with one shared material and made no floor proxies.
The Medium seam cuts drew six meshes with one shared material and no
floor proxies, with 262 images before and during the burst.

The Sandbox `breakable_wall_lab` strike showed the same wall texture
on the pieces at tick 101 in the side-on card view, the oblique card
view, and the combined 2D and card view. The comparisons used the same
three input presses and a fixed camera near the wall.
