# RV3 desktop portal and card output, 2026-12-05

## Method

Ambition ran offscreen on Vulkan llvmpipe with LLVM 20.1.2 and two
llvmpipe threads. The capture tool used an unoptimized dev build at
`d5f6b32b30`. The earlier comparison used `7cff2a1e50`. Both
outputs used Medium at 960 × 600. Each run recorded 180 frame intervals
from simulation ticks 180 to 360, before image readback. The run order was
2D then side-on in the first pass and side-on then 2D in the second pass.
Only one gameplay output was active in each run.

```bash
export AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2
capture_scene ROOM player OUT.png 960x600 --renderer MODE \
  --measure-from 180 --at-tick 360 --art-snapshot
```

## Frame intervals

Values are median and 95th-percentile frame time in milliseconds.

| Room | 2D, pass 1 | Side-on, pass 1 | 2D, pass 2 | Side-on, pass 2 |
| --- | ---: | ---: | ---: | ---: |
| Hall of Characters | 62.5 / 72.2 | 93.7 / 107.2 | 62.9 / 71.9 | 93.1 / 104.7 |
| Math Town Street | 48.8 / 56.1 | 101.1 / 112.2 | 49.2 / 58.2 | 100.7 / 108.5 |

All views showed Scout. The Hall snapshots had 440 simulation bodies and
446 prepared surfaces. Math Town had seven bodies and 73 prepared surfaces.
The 2D runs bound all these surfaces to plane draws. Side-on bound zero in
each room. The prepared surface counts include the two warm-up quads.

The previous cut gave 2D medians of 61.8 to 62.2 ms in the Hall and 49.0 to
49.7 ms in Math Town. Its side-on medians were 92.8 to 93.8 ms and 100.9 to
101.0 ms. The repeated runs show similar frame cost after the final mesh
change.

## Portal Lab

The capture set the initial position and velocity at tick 78 and started
a hit flash at tick 79. Normal movement carried Scout through the authored
pair. The three exposures show approach, clipping at the entry, and the
emergence at the exit. At ticks 84 and 86, Scout was at x=300. At tick 88
he was at x=600. Plane, side-on, oblique and the combined plane and card
capture used the same simulation positions. The snapshots record one live
carry family at ticks 86 and 88, with four and seven visible pieces.
Private plane capture bindings remained available in side-on mode. The
capture covers visual crossing with a given approach.

```bash
capture_scene portal_lab 450,820 OUT.png 1280x720 --renderer MODE \
  --player-at 300,831@78:0,220 --player-flash 79 \
  --at-tick 84 --frames 3 --stride 2 --art-snapshot
```

## Math gate

A dial to LEGAL in Math Gate Hall showed the purple membrane in both
outputs at tick 170. The snapshots show one prepared sprite-effect quad.
The 2D output bound the quad to a plane mesh. The side-on output drew the
membrane with no plane binding for that quad.

## Asset replacement

The native rig test removes or despawns the producer and checks that the
root keeps its part-reader leases and withdraws its placed answers. A new
producer can answer those leases. The offscreen two-room App test holds
GPU admission during backdrop changes. It checks both rooms, an alternate
sky, a superseded Potato request, and two views returning to the same room.

The focused native pass ran 20 sprite-effect tests, 103 portal presentation
tests and 104 renderer tests. The shader-effect test checks frame preparation
and cancellation. The portal warm-up test checks that one prepared quad gains
a plane binding when a plane camera is present.

## Limits

Frame intervals include simulation, shared presentation preparation and
the software GPU. They do not isolate one render pass or a CPU or GPU
saving. The Pixel 5 was unavailable. The desktop result does not establish
a device performance gain or certify rollout.
