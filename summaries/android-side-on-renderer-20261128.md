# Android 2D and side-on 2.5D baseline, 2026-11-28

The current side-on 2.5D mode drew fewer frames in both rooms on the Pixel 5.
The Hall was below 40 FPS in both modes. Math Town was above 40 FPS in 2D
and below it in side-on 2.5D.

| Room and interval | 2D FPS | Side-on 2.5D FPS | FPS change | 2D p50 / p95 (ms) | Side-on p50 / p95 (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Hall of Characters, after sampling | 19.3 | 15.4 | −20.1% | 49.4 / 78.4 | 64.4 / 81.1 |
| Math Town Street, during sampling | 46.7 | 27.6 | −40.8% | 21.2 / 30.5 | 36.3 / 49.7 |
| Math Town Street, after sampling | 46.9 | 30.4 | −35.1% | 21.6 / 31.1 | 32.6 / 45.4 |

## Captures

Pixel 5, Android 14, arm64, Medium, and the `android-profile` Cargo profile.
Each capture used a 40-second warmup and a 60-second, 99 Hz simpleperf record.
Both Math Town runs waited for arrival in `math_town_street` before warmup.
The side-on logs identify the active renderer. The 2D launches omit the card
feature and the card launch flag.

| Room | Mode | Run summary | Build HEAD | Android thermal status before / after record |
| --- | --- | --- | --- | --- |
| Hall | 2D | [150134Z](android-all-hall-auto-20261128T150134Z.md) | `11490eeba145` | 0 / 0 |
| Hall | Side-on 2.5D | [155648Z](android-all-hall-auto-20261128T155648Z.md) | `a5808a89246c` | 1 / 1 |
| Math Town | 2D | [153232Z](android-all-math_town-auto-20261128T153232Z.md) | `11490eeba145` | 1 / 1 |
| Math Town | Side-on 2.5D | [160658Z](android-all-math_town-auto-20261128T160658Z.md) | `bbf13de16e38` | 1 / 1 |

## Timing method

Use complete `[frame-census]` windows. Match device log timestamps to the start
time of the saved `simpleperf-record.command.txt` and the requested 60 seconds.
FPS is total frames divided by elapsed seconds. The p50 and p95 columns give
the median of that percentile across the selected windows.

The Hall 2D log retained only windows after sampling. Use the same interval
for both runs, 35 to 75 seconds after the expected end of the record command.
This interval falls in the subsequent simpleperf counter run. Each Hall run
contributes seven windows, and the table also shows Math Town in that interval.
Both Math Town runs retain 11 complete windows during CPU sampling.

| Room and interval | 2D frames / seconds | Side-on frames / seconds | Median ECS entities, 2D / side-on |
| --- | ---: | ---: | ---: |
| Hall, after sampling | 679 / 35.268 | 541 / 35.188 | 5,943 / 6,553 |
| Math Town, during sampling | 2,572 / 55.122 | 1,523 / 55.149 | 2,604 / 2,900 |
| Math Town, after sampling | 1,644 / 35.064 | 1,069 / 35.157 | 2,604 / 2,915 |

## Limits

Each mode has one run per room. Builds and CPU frequency limits differed.
The side-on mode still uses 2D preparation and composition, and Scout had a
visible black square in that mode. These results describe the current game
configuration. The isolated renderer cost and the effect of the visual defect
remain open.

All four CPU sample captures completed without lost samples. Their summaries
preserve the CPU reports. The reports cannot locate GPU work, and the device
did not expose GPU clock values in these captures. The Android play ledger
groups these modes under the same key and its FPS covers a different set of
windows. Use the paired intervals above for this comparison.
