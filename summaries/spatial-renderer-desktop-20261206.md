# Desktop spatial renderer cost on llvmpipe

On 2026-12-06, run the native development game in `flame_lab` at 1280 × 800
with the Medium quality preset. Use Vulkan llvmpipe with two worker threads
in Xvfb on an Intel Core i7-7700HQ. Leave Scout at the entrance. Run one
application instance at a time. Use the four `frame-census` intervals that
start after 15 seconds. Each reported time is the median of the interval
percentiles.

| Renderer | Frames | p50 (ms) | p95 (ms) |
| --- | ---: | ---: | ---: |
| 2D before the change | 223 | 88.0 | 104.9 |
| 2D with both projections installed | 218 | 88.8 | 120.8 |
| Orthographic cards before the change | 123 | 164.3 | 188.5 |
| Orthographic with spatial scenery | 120 | 166.2 | 191.3 |
| Perspective with spatial scenery | 124 | 165.2 | 186.0 |

The spatial measurements include the backdrop aspect-ratio change at
`ee6a6e9bfd`. The active orthographic view costs about as much as the old card
view in this room. On this software adapter, both spatial modes take about
twice the median frame time of 2D. The 2D median stayed within one millisecond
and its measured tail increased over this short sample. This run covers
one indoor scene on a software adapter.
