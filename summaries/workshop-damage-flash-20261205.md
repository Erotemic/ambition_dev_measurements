# Workshop damage flash on 2026-12-05

The damage flash made Scout disappear on tick 78 in the plane and inset
views. The flash requested an atlas cell before the cell could show the
body. The fix uses the current body draw for the damage flash. The gate
effect still requests the full body image for its dissolve.

Both captures used Medium quality at 960 × 600 on llvmpipe. The old capture
used the renderer from `71215f9377`. The new capture used the fix on
`305612ca6d`. In each capture, the flash starts on tick 75.

```bash
AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2 \
  capture_scene intro_wake_room 900,246 frame.png 960x600 --card-view \
  --at-tick 74 --frames 4 --stride 4 --player-flash 75 --art-snapshot
```

The counts include pixels with each RGB channel at or above 235. The
plane rectangle is x 305–371 and y 310–364. The inset rectangle is
x 654–688 and y 451–485. Both rectangles contain Scout's head.

| Tick | Old plane | Old inset | New plane | New inset |
| --- | ---: | ---: | ---: | ---: |
| 74 | 555 | 150 | 555 | 150 |
| 78 | 0 | 0 | 1,546 | 382 |
| 82 | 1,659 | 414 | 1,554 | 392 |
| 86 | 1,659 | 414 | 1,554 | 392 |

On tick 78, both views show Scout's flash behind the cart rail with the fix.
