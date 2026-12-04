# Rectangular walking cost with distant slope geometry

Compare the pre-ECP core build at `864c0dd74b` with the paired-support
build at `09aed23351`. Each build steps a default rectangle on one long
flat block. The mixed room adds an open grade beyond the walk. Use the
same 12,000 steps at 60 Hz for each room. Change direction every 60 steps.
The final position and velocity agree across the rooms and builds.

Both unoptimized core builds run in one process on one virtual CPU of the
i7-7700HQ host. Read thread CPU time after a warm-up. Alternate the build
and room order. The table reports medians of eight samples in microseconds
per step while the app test build also runs.

| Room | Before | After | Median paired change |
| --- | ---: | ---: | ---: |
| Flat | 139.9 | 144.3 | −5.2 |
| Distant grade | 159.6 | 164.8 | +2.1 |

The paired changes range from −44.4 to +25.3 on flat ground and from
−42.3 to +37.6 with a distant grade. This control gives the cost range
for the debug build under load. It cannot resolve small changes in
shipping performance.
