# 2D and 2.5D render-pass census

The desktop development build uses the ignition-frame changes in
`eadfbe4b8a`. The Linux software adapter was llvmpipe (LLVM 20.1.2).
Each run used Medium at 960 × 600, two host CPUs, and two llvmpipe
threads. The captures ran one after the other. Each one measured 120
frames from tick 120 to tick 240. The three outputs have the same body
states at tick 240 in each room. The inset has one logical view and two
active gameplay outputs.

Each time is the median of the last five values for that pass label.
The census reports twice per second. Bevy reports the latest span for
each label, and several cameras can share a label. The CPU columns show
the time to encode the named pass. The adapter columns use its timestamp
queries. The target count includes private capture targets.

| Room | Output | 2D transparent CPU (ms) | 2D transparent adapter (ms) | 3D transparent CPU (ms) | 3D transparent adapter (ms) | Adapter timing labels | Image targets |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Portal Lab | 2D | 0.044 | 15.09 | — | — | 3 | 5 |
| Portal Lab | Side-on | <0.001 | 0.01 | 0.066 | 39.94 | 8 | 6 |
| Portal Lab | Inset | 0.047 | 17.41 | 0.064 | 11.77 | 8 | 6 |
| Hall of Characters | 2D | 0.036 | 23.08 | — | — | 3 | 7 |
| Hall of Characters | Side-on | <0.001 | 0.01 | 0.170 | 49.50 | 8 | 8 |
| Hall of Characters | Inset | 0.043 | 22.66 | 0.182 | 16.59 | 8 | 8 |

The side-on run has one full-size 3D output. The inset runs a smaller
3D output beside the full-size 2D output. The census found eight
pipeline statistic labels in 2D and 18 in each mode with a 3D view.

## Reproduce the capture

Build `capture_scene` with `--features game`, then run:

```bash
taskset -c 0,1 env AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2 \
  AMBITION_PROFILE_CENSUS=1 AMBITION_PROFILE_CENSUS_HZ=2 \
  target/debug/capture_scene portal_lab 420,720 /tmp/portal-side-on.png 960x600 \
  --renderer side-on --measure-from 120 --at-tick 240 --art-snapshot
```

Use `--renderer plane` for 2D and `--card-view` for the inset. For
the Hall of Characters, use `hall_of_characters player`.
