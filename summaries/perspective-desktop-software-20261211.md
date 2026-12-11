# Side-on perspective on the Linux software adapter

The desktop game selected side-on perspective on a normal launch on
2026-12-11. The game used Vulkan llvmpipe on an Intel i9-11900K VM with Xvfb.
Each run used Flame Lab, the starting view, Medium quality and
`AMBITION_PROFILE_CENSUS=1`. The runs took place during asset work. Each
row reports one run. Use the numbers as observations of this setup.

| Launch | Sample interval (s) | Frames | Wall p50 (ms) | Wall p95 (ms) | CPU / GPU pass spans | Resident images |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Before the change, orthographic default | 10.20–15.40 | 22 | 239.6 | 297.5 | 9 / 9 | 841 |
| Perspective default | 10.22–15.44 | 19 | 271.7 | 322.6 | 9 / 9 | 841 |
| Explicit orthographic | 10.21–15.28 | 33 | 144.9 | 231.0 | 9 / 9 | 841 |
| Explicit 2D | 10.19–15.21 | 43 | 114.5 | 143.1 | 4 / 4 | 841 |
| Steam Deck environment flag, 2D | 10.27–15.33 | 27 | 184.8 | 251.4 | 4 / 4 | 841 |

The last diagnostic sample for the main transparent 3D pass reported
0.127 ms CPU and 109.35 ms device time in perspective. In orthographic
it reported 0.128 ms CPU and 90.32 ms device time. Device time here measures
the software adapter. All five runs had one active world view and zero
offscreen targets in Flame Lab.

In Fractal Woods, Ctrl+F5 cycled through angled, inset, 2D, orthographic,
and back to side-on perspective. The inset used two active world views.
Other modes used one. The final perspective census had the same number of
cameras and offscreen views as the initial perspective census.

## Offscreen workloads

Each capture used the same software adapter, Medium, 960 × 540,
`--camera-zoom duel`, `--measure-from 56`, and `--at-tick 102`. The
numbers are wall time per frame for 46 samples before image readback.
The paired views of Fractal Woods used 480 × 540 viewports. Portal Scale
Lab had one active portal window. The card modes also kept its plane
capture camera.

| Workload | 2D p50 / p95 (ms) | Orthographic p50 / p95 (ms) | Perspective p50 / p95 (ms) |
| --- | ---: | ---: | ---: |
| Portal Scale Lab | 29.9 / 37.1 | 51.9 / 56.8 | 52.0 / 59.5 |
| Fractal Woods, two views | 38.2 / 52.0 | 68.3 / 81.3 | 70.4 / 83.7 |

These runs measure the capture tool. Desktop GPU, Steam Deck and Android
performance measurements remain open.
