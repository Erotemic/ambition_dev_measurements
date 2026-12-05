# RV3 shared sheet frames, 2026-12-05

Ambition change `4fa57f4387`. The same unoptimized `capture_scene` executable
ran both views on the VM's llvmpipe adapter with two llvmpipe workers. Medium
quality, 960 × 600, one simulation tick per frame. Each interval contains 180
frames from tick 180 to tick 360. The second run used the reverse view order.

| Room | Plane p50 / p95, run 1 | Plane, run 2 | Side-on, run 1 | Side-on, run 2 |
|---|---:|---:|---:|---:|
| Hall of Characters | 62.4 / 75.7 ms | 62.6 / 77.7 ms | 94.1 / 109.8 ms | 93.4 / 103.5 ms |
| Math Town Street | 48.7 / 56.2 ms | 49.0 / 60.0 ms | 100.9 / 109.3 ms | 100.1 / 108.8 ms |

The Hall snapshots contain 440 bodies and 446 prepared planar meshes in each
mode. Math Town contains seven bodies and 73 meshes. A plane view bound every
mesh in the count. The side-on view made zero plane bindings for the same
count. These counts cover prepared planar meshes. They exclude ordinary
sprite bindings and private portal or composition cameras.

Medium inset captures at the Fell show the sheep, shepherd and Scout in both
views. The workshop capture shows the cart's near rail in front of Scout's hit
flash. At Portal Lab, both views show the flash across the opening. Scout is
at x 300 on ticks 84 and 86 and at x 600 on tick 88 in both views. The visible
portal pieces number zero, four and seven at those ticks in both views.

Raw shots, frame samples and logs live in `/tmp/ambition-rv3-sheet-scene` on
the capture machine. These wall times compare view modes. The capture build
has no Git revision in its report, and the comparison does not isolate CPU and
GPU work. The VM has no attached Pixel 5 for the device comparison.
