# Automaton Life backdrop on 2026-12-05

The live cell field was missing in the 2.5D sky and in the oblique portal
capture. The field now publishes a tiled panel. Both renderers use the
same image and texture region for each view.

The desktop captures used Medium quality at 960 × 600 on llvmpipe. They
show the room at tick 75. The old build used the scrolling portal fix on
`3e8b3a6fb3`. The new build used the cell backdrop fix on `2b08798b1f`.

```bash
AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2 capture_scene \
  automaton_life 650,486 scene.png 960x600 --renderer side-on \
  --player-at 663,620@55 --at-tick 75 --art-snapshot
```

Count the pixels in the top-left 270 × 250 rectangle for which green is
at least 72, blue is at least 98, and green is at least 1.36 times red.
This rectangle covers the cell field.

| View | Old count | New count |
| --- | ---: | ---: |
| 2D | 3,161 | 3,161 |
| Side-on 2.5D | 0 | 3,161 |

The 2D pixels in this rectangle are identical before and after the fix.

For the split capture, use `player` instead of `650,486` and add
`--split 2240,600@28`. Both 2.5D views show the field. Their live camera
centers are about 1,410 room units apart on the x axis.

For the portal capture, use `--renderer oblique` and add these arguments.

```text
--portal-at 20:0:520,447:1,0:90 --portal-at 20:1:750,447:-1,0:90
--portal-convention reflection --portal-windows seamless --dump-targets-at 72
```

In the top eighth of the spatial capture, excluding the first four
columns, the same color test counts 0 pixels before the fix and 168
after it. The 2D fallback target for this aperture also counts 168
after the fix.
