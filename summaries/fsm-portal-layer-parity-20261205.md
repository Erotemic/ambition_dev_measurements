# Flying Spaghetti Monster portal capture

The development build runs on llvmpipe at Medium, with a 960 × 600
output. The captures show the same boss pose at tick 250 in
`flying_spaghetti_monster_arena`. The portal pair cuts the boss after
three hits. The capture report gives the family count and allocated
texture bytes.

| Build | Output | Capture families | Texture bytes |
| --- | --- | ---: | ---: |
| `716d5ffea8` | 2D | 3 | 18,087,936 |
| `e4a549dcf3` | 2D | 2 | 17,039,360 |
| `e4a549dcf3` | Side-on | 2 | 17,039,360 |

The first capture puts the sauce in its own family. The other two
captures put the body and the sauce on the same capture layer. The
sauce stays on the boss where the portal cuts its image.

Build `capture_scene` with the `game` feature. Use `plane` or
`side-on` as the renderer:

```bash
AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2 \
  target/debug/capture_scene flying_spaghetti_monster_arena 625,470 \
  sauce-portal.png 960x600 --renderer plane --player-at 470,540@36 \
  --boss-blow 100x6 --boss-blow 170x6 --boss-blow 230x6 \
  --portal-at 240:0:685,470:-1,0:100 --portal-at 240:1:410,485:1,0:100 \
  --at-tick 250 --art-snapshot
```
