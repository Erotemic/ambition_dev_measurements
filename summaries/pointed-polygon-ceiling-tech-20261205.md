# Pointed Polygon ceiling-tech capture

2026-12-05. `capture_scene` stages a native launch below the flat Smash
stage. The movement kernel accepts the launch. The first seat receives a
Dash press through its normal input. The snapshot records the contact and
recovery state beside the art the renderer selects. The capture tool source
is Ambition `e8877bcb21`, on base `51e68ccbb1`.

All captures used the Medium profile at 960 × 540 on llvmpipe. The active
plane and side-on cameras drew the same `ceiling_tech` frames at ticks
188–199. The published sheet and parts used the Half tier. The capture
record checks which gameplay output was active in each frame.

| Tick | Native result | Drawn row and frame |
| --- | --- | --- |
| 181 | The fighter tumbles upward after the staged launch | `launch_up` 0 |
| 187 | The head contacts the underside. Vertical velocity reaches zero. | `launch_up` 1 |
| 188 | `CeilingTech` ends the tumble. Downward velocity is 137.07 px/s. | `ceiling_tech` 0 |
| 205 | The extended plane capture reaches the last authored frame. | `ceiling_tech` 5 |
| 206 | The recovery flag ends. | `fall` 0 |

Without the Dash press, the same launch contacts the underside on tick 187.
On tick 188 the fighter still tumbles and draws `launch_up` frame 1, with
17.07 px/s downward velocity. A plain `--player-at` placement with the same
initial velocity draws `jump` and does not enter tumble. The final capture
tool build repeated ticks 187–189 in the side-on view after the parser
cleanup.

The sprite animator uses its sheet clock for this row. The body's getup
invulnerability still selects the clip. The full recovery episode and its
clock stay with ACT3.

## Reproduce

```bash
export AMBITION_QUALITY_PROFILE=medium AMBITION_CLIP_TRACE=1 LP_NUM_THREADS=2
target/debug/capture_scene --route smash_gameplay /tmp/polygon-ceiling-tech.png 960x540 \
  --character pointed_polygon --renderer plane --art-snapshot \
  --player-at 320,410@180:0,-500:launch --player-holds dash@184 --player-holds none@185 \
  --at-tick 180 --frames 29
```

Use `--renderer side-on --frames 20` for the card view. Use
`--player-holds none@179 --frames 20` in place of both timed holds for the
no-press control. The art snapshots identify seat 0, its native reaction
and head contact, the active renderer, and the selected row and frame.
