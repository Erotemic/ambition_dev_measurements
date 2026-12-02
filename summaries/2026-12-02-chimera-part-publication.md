# Hydra, Wyvern, and Sphinx sprite publication

Build renderer revision `1cdf34b2` with the normal sprite publisher. In
the test library, generation
`d01d625ef9459269a9de352e2b3e0871f20145fef0faaece6a05ef00157b36ee`
selects the three targets. All quality variants have complete conversion
evidence.

| Target | Part clips | Max draws per key | Full part page | Full part image bytes |
|---|---:|---:|---:|---:|
| Hydra | 23 | 54 | 702 × 596 | 1,673,568 |
| Wyvern | 31 | 32 | 896 × 782 | 2,802,688 |
| Sphinx | 41 | 37 | 960 × 814 | 3,125,760 |

Run the native `rigged_sprite_bench` on Vulkan llvmpipe with
`--render --actors 1 --moving 1 --frames 12 --warmup 3`.
Use `--clip attack_side` for Hydra, `--clip takeoff` for Wyvern, and
`--clip fly` for Sphinx. Both paths report zero baked image bytes.
The composed path retains 6,422,528 additional target bytes in each run.
These counts are texture sizes. Hardware timing and driver allocations
need a hardware run.
