# Forward-smash timing and Hash Collision — 2026-12-05

## Admiral

The Medium offscreen render used llvmpipe, the normal Smash stage, a
passive Infinite Sandbag 192 px away, and the same 37-tick input hold.
The source-timing control replaced seat zero's prepared moveset before the
press. The subject and target had zero hit pause in the measured frames.

| Timing | Duration | First strike tick / clock / source phase / cell | Last strike tick / clock / source phase / cell | First tick without playback |
| --- | ---: | --- | --- | ---: |
| Source | 0.80 s | 47 / 0.3533 s / 0.4417 / 6 | 50 / 0.4033 s / 0.5042 / 7 | 74 |
| Smash | 0.90 s | 45 / 0.3000 s / 0.4250 / 5 | 47 / 0.3333 s / 0.4917 / 6 | 82 |

Tick zero is the first press. Sheet cells are numbered from zero. The
source phase at the authored opening is 0.425. The 60 Hz source run first
crosses that boundary at 0.3533 s. On the selected Smash clock, the same
opening would have used cell 4 without the source map. Both captured first
strike frames show the cleave and swing effect. Recovery samples near
phase 0.755 draw cell 10. Both takes return to idle after playback ends.
Repeating the input at tick 74 or 82 starts a second forward smash at
tick 75 or 83, respectively.

The inspector records the move phase from simulation before capture and
reads the sheet cell from the presentation of that same seat. On this
stage the animator is on the feature visual. The selected sheet is
`pirate_admiral`, bundle `afe3a8291066`, with a 14-cell attack row.

A separate take with `--spacing 120` reproduced the inspector's readiness
defect. The body was grounded and the run flag cleared on neutral input,
but its horizontal speed was still approximately 302 px/s when it started
a dash attack. After the settled check waits for the body to stop, the
same request produces only forward smash. The gap at the press after
braking was 66.9 px.

## Alice

The selected `alice_v2` bundle `ad8765c72c90` has a 16-cell
`hash_collision` track. Cells 6–8 have the pole hull. Two preceding
windows use the moveset rectangles.

| Live strike | Opening tick | Shape | Damage value |
| --- | ---: | --- | ---: |
| First pin | 8 | Rectangle, 56 × 24 px | 2 |
| Second pin | 12 | Rectangle, 56 × 24 px | 2 |
| Launcher | 15 | Convex volume | 10 |

These were produced by a normal down-special press from the stock seat
spacing. The target was out of reach. The earlier forecast phase probe
still needs a geometry comparison with this selected publication.

## Reproduce

Build `moveset_render` with `-p ambition_app_tools --features game --bin moveset_render`.
Use a separate output directory for each take.

```sh
export AMBITION_QUALITY_PROFILE=medium LP_NUM_THREADS=2
target/debug/moveset_render --character npc_pirate_admiral --verb smash_forward \
    --adapter software --frames 96 --overlay art --out /tmp/admiral-smash
target/debug/moveset_render --character npc_pirate_admiral --verb smash_forward \
    --adapter software --frames 96 --overlay art --source-moveset --out /tmp/admiral-source
target/debug/moveset_render --character npc_alice --verb special_down \
    --adapter software --frames 52 --overlay art,strikes --out /tmp/alice-hash
```

For the second-press check add `--repress 82` to the Smash take and
`--repress 74` to the source take. For the coasting check add
`--spacing 120` to the Smash take. The five `moveset_render` unit tests
and 17 `move_exercise` tests passed.
