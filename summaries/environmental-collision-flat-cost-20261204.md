# Rectangular walking cost with distant slope geometry

Compare the pre-ECP core build at `864c0dd74b` with the paired-support
build at `09aed23351`. Each build steps a default rectangle on one long
flat block. The mixed room adds an open grade beyond the walk. Use the
same 12,000 steps at 60 Hz for each room. Change direction every 60 steps.
The final position and velocity agree across the rooms and builds.

Both unoptimized core builds run in one process on one virtual CPU of the
i7-7700HQ host. Read thread CPU time after a warm-up. Alternate the build
and room order. The table reports medians of eight samples in microseconds
per step after the app build. The GGRS test ran on the same VM.

| Room | Before | After | Median paired change | Range of paired changes |
| --- | ---: | ---: | ---: | ---: |
| Flat | 100.1 | 103.9 | +2.9 | −9.0 to +11.3 |
| Distant grade | 113.8 | 118.1 | +5.8 | −12.8 to +14.3 |

During the app build, the same probe gave paired medians of −5.2 on flat
ground and +2.1 with a distant grade. The ranges were −44.4 to +25.3 and
−42.3 to +37.6. These runs give the cost range for the debug build under
two loads. Shipping performance remains unmeasured.
