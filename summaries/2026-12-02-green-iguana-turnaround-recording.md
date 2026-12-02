# Green Iguana turnaround recording

A cold turnaround measures the center of the idle sprite. The earlier
measurement got an empty image in record-only mode. The sheet builder
then painted the frames. Renderer revision `59186ff8` measures the
center on a raster input canvas and keeps the original draw records.

| Measure | Before | After |
|---|---:|---:|
| Median sheet seconds | 2.775 | 1.495 |
| Median process peak RSS, MiB | 120.9 | 108.3 |

Run three fresh processes per path on the Linux VM with an Intel
Core i9-11900K, Python 3.12.3, and Pillow 12.2.0. Use
`load_module_targets("characters", "green_iguana")` and time its
`render_sheet` call. Use the same source for all runs. Restore only the
previous turnaround center function for the before runs. Alternate
the order across pairs.

All three before runs used the painted fallback. All three after runs
used the record-only path. The seven output files matched in every run.
Strict parity also matched the products against the pre-change checkout.
The timing covers sheet generation and its file writes.
