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

The bound target store had no debug or release game executable at intake.
Burst timing, collision body census, and live texture residency still need
measurement with the legacy path. The table measures publication products.
