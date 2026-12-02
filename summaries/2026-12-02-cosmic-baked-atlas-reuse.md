# Cosmic Mary-O baked atlas reuse

The six baked transitions of `mary_o_v2_cosmic` use 90 distinct raster
regions across 180 frames. Exact raster reuse reduces the size of the page
that the rig loads. Each frame keeps its original animation data.

| Tier | Required baked page before and after | RGBA8 bytes before | RGBA8 bytes after |
|---|---|---:|---:|
| Full | 4096 × 4092 to 3264 × 2799 | 67,043,328 | 36,543,744 |
| Half | 2300 × 1863 to 1663 × 1407 | 17,139,600 | 9,359,364 |
| Quarter | 1152 × 943 to 831 × 712 | 4,345,344 | 2,366,688 |
| Potato | 320 × 253 to 256 × 184 | 323,840 | 188,416 |

The Full page uses 29.09 MiB fewer texture bytes (45.5%). The part page
uses 5,550,080 bytes in both Full runs. These counts exclude driver
allocations.

Generate the target in separate libraries with
`scripts/regen/sprites.sh --target mary_o_v2_cosmic --force --jobs 1`.
Use the old packer for the first build and renderer commit `993130e4` for
the second. Run `scripts/regen/quality_variants.sh --sprites-only --target mary_o_v2_cosmic`
to check the tier products. The compared bundle IDs were
`c09ce839c1416d63a003b7d6d6ebc408abdad24b042603bd5946c41f4e5a3c2b` and
`f4e6ac7ebc178d3f87e111cc630950198d96285c5d22a4ab50e85a9ed9a350c6`.
Compare each decoded RON frame and part rectangle plus its one-pixel
border. All 215 frame rectangles and 73 part rectangles matched at each
tier. The actor and portrait products matched.

The Vulkan llvmpipe smoke test on the development VM loaded the Full
products on the direct and composed paths. Both paths reported the same
texture byte counts as the table. The run used one moving actor, three
warmup frames and six measured frames. For that run, use
`rigged_sprite_bench --target mary_o_v2_cosmic --render --actors 1 --moving 1 --frames 6 --warmup 3`.
Hardware frame time and total device memory remain unmeasured.
