# Mockingbird Sky portal parallax on 2026-12-05

The portal capture drew the four wrap panels at the same position. The
clouds stayed still in the capture. The fix places the four panels across
the mapped view and uses the room's scroll clock. A test checks the panel
size, spacing, flip, and motion through portals at scales 0.5 and 2.

The desktop captures used Medium quality at 960 × 600 on llvmpipe. For
each renderer, read the portal target at tick 72 and again at tick 80.
The oblique rows use the spatial capture of the same portal.

```bash
AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2 capture_scene \
  mockingbird_sky 620,460 scene.png 960x600 --renderer oblique \
  --player-at 617,515@60 --portal-convention reflection \
  --portal-at 20:0:540,455:1,0:105 --portal-at 20:1:700,455:-1,0:105 \
  --portal-windows seamless --at-tick 79 --dump-targets-at 72
```

Use `--at-tick 87 --dump-targets-at 80` for the second capture. Use
`--renderer plane` for the 2D view. Take the mean x position of the pixels with all three RGB
channels at or above 200 in the left half of the top tenth of the
portal target. This region shows the upper-left cloud.

| Portal target | Old x at tick 72 | Old x at tick 80 | New x at tick 72 | New x at tick 80 |
| --- | ---: | ---: | ---: | ---: |
| 2D | 63.5 | 63.5 | 133.1 | 85.7 |
| Oblique 2.5D | 63.5 | 63.5 | 155.8 | 116.5 |

The 2D and oblique targets were 512 × 600 and 512 × 649 pixels. The old
build used the renderer from `305612ca6d` with the damage flash fix.
The new build used the parallax fix on `3e8b3a6fb3`.
