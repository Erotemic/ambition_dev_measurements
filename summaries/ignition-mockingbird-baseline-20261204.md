# Mockingbird ignition baseline

Build the native `capture_scene` tool at superproject commit `d9091a8a05`:

```sh
cargo build --locked -p ambition_app_tools --features game --bin capture_scene
```

Capture the fight in `mockingbird_sky` with the Medium visual preset. This
command holds the boss at 60% health and lets the conductor select the phase:

```sh
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene mockingbird_sky \
  405,270 864x480 red.png --fit-room --player-at 350,255@12 --art-snapshot \
  --boss-hp 0.60 --at-tick 300 --measure-from 145
```

The tests ran on Linux with llvmpipe. Frame times include simulation and the
full frame. The scenes have different attacks, poses, and backgrounds. Use
these figures to repeat the baseline. They give no isolated GPU or fire cost.

| Phase at capture | Boss health | Measure ticks | Frames | p50 ms | p95 ms | p99 ms |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| Initial | 100% | 45–122 | 77 | 29.51 | 35.22 | 56.29 |
| Red fire | 60% | 145–300 | 155 | 35.17 | 49.37 | 61.44 |
| Space and cold fire | 20% | 445–600 | 155 | 31.57 | 45.31 | 54.26 |

Art snapshots show a hidden flame mesh in the initial phase and a visible
mesh at the other two cuts. The shorter health-step sequence also shows
cuts where the mesh becomes hidden during the fight while the boss lives.
The sharks have separate authored fire. Compare the hull and wing edges when
you inspect the fight.
