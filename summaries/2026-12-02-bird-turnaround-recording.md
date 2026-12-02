# Bird turnaround recording

The cold turnaround needed the horizontal center of the idle art. A
record-only canvas gave it an empty image. The sheet builder then repeated
the build with frame painting. Renderer revision `ba773e28` paints the
idle measurement on a raster input canvas and keeps the turnaround draw
records.

| Target | Median seconds before | Median seconds after | Peak RSS before, MiB | Peak RSS after, MiB |
|---|---:|---:|---:|---:|
| Black Swan | 3.905 | 2.098 | 182.3 | 135.6 |
| Haast's Eagle | 8.222 | 4.004 | 339.4 | 203.7 |
| Dodo | 3.951 | 2.095 | 134.5 | 107.1 |
| Moa | 3.048 | 1.622 | 126.0 | 102.2 |

Run three fresh processes for each target and revision. Alternate the
order of the revisions. The Linux VM reports a Core i9-11900K and runs
Python 3.12.3 with Pillow 12.2.0. Use `load_module_targets("characters", name)`
and time the target's `render_sheet(output_directory)` call. Use the
median process peak RSS. The timing scope covers the sheet render and
the files it writes. Portraits, quality conversion, and the publication
coordinator are outside this scope.

The before revision `ae902e47` used the fallback in all 12 runs. All 12
after runs used the record-only path. The emitted files matched in every
run. A separate strict parity check matched the products for the four
birds, Elephant, Woolly Mammoth, Manticore, and Sphinx.
