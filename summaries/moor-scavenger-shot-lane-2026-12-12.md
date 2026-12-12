# Moor Scavenger shot lane

The baseline used Ambition content `5006cad09c`. The revised takes
used the catalog in `afa5e6930d`. The first native input runs and
captures used tools built from `a6ce035a50`. The room and item were
the native Moor placement and gun-sword.

- At `848,616@40`, Scout jumped during the second Scavenger's first
  warning. In the baseline the barrel pointed left at release. The
  sword traveled right and up at (434.4, -247.5) px/s on tick 122.
  The revised second Scavenger held its right-facing warning and fired
  at (500, 0) px/s on tick 122. Scout hit at 140 and 226 with 60 HP.
- The aim probe built at `9232c58bcc` restored target-point aim for
  the baseline take. The simulation view reported rightward aim at
  release. The emitter aimed up from the hand toward a point 7.6 px
  to its right and 4.3 px above it. The level shot had no target point.
- On Hard, the second Scavenger hit stationary Scout for 4 HP at tick
  125 from the west and at 142 from the east. The east-Moor Scavenger
  fired left at tick 91 after Scout crossed its barrel. Scout struck
  it at tick 93.
- Scout defeated the first Scavenger at tick 512 and had 60 HP.
  The rendered replay reports both Scavengers dead on tick 512.
  The final Scavenger's death row is visible, but its gun stays level
  through the fall. The body emits no further shot.

Medium visual-quality output is under
`target/npc-kit-review/goblin-scavenger/`. `shot-comparison.mp4` has
the old release at left and the revised release at right.
`level-impact.mp4` shows the orthographic floor hit.
`west-pair-complete.mp4` shows the plane replay through the final fall.

Run this take from the Ambition root to repeat the full fight.

```bash
AMBITION_SPRITE_WATCH=0 AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  intro_moor player target/moor-west-clear.png 864x486 \
  --renderer plane --player-at 848,616@40 --at-tick 84 --frames 125 --stride 4 \
  --player-holds jump@89 --player-holds left+jump@90 --player-holds jump@109 --player-holds none@110 \
  --player-holds aim_left+attack@123 --player-holds none@124 \
  --player-holds left@169 --player-holds left+jump@176 --player-holds left@196 --player-holds none@198 \
  --player-holds aim_left+attack@209 --player-holds none@210 \
  --player-holds left@259 --player-holds left+jump@265 --player-holds left@286 --player-holds none@325 \
  --player-holds right@333 --player-holds none@360 --player-holds aim_right+attack@382 --player-holds none@383 \
  --player-holds right@429 --player-holds aim_right+attack@443 --player-holds none@444 \
  --player-holds right@478 --player-holds none@489 --player-holds aim_right+attack@495 --player-holds none@496
```
