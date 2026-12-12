# Forest Spearman on steps

The native replays use Hard at 60 Hz. They use engine revision
`2ab68a9ffb` and map revision `73e997e` in `npc_review_forest_spear`.
The room has a lower OneWay step and a higher OneWay step.

Scout starts on the lower step. The Spearman jumps from the floor,
settles on that step, and deals 2 HP with the haft at tick 240.
When Scout jumps east onto the upper step, the Spearman jumps to
the lower step and then jumps east again. He settles on the
upper step and deals 2 HP with the haft at tick 305.

Scout can walk east out of the upper jab and return west. A heavy
strike does 4 HP at tick 342 while Scout has 60 HP. The hit knocks
the Spearman off the ledge. In the take where Scout stands
still, the Spearman completes the jab and walks back off the west
edge of the upper step under his own control. The drop from the
upper position starts by tick 355.

The Medium plane capture shows the second jump, the planted jab,
and Scout's return strike.

## Retreat at the lip

Engine revision `f847abeae6` routes voluntary backsteps through the
floor constraint. In the unopposed take, the Spearman stops at
`x = 752.53` from ticks 345 through 350 with his center on the upper
step at `y = 232`. He follows the same initial route and lands the
jab at tick 305. His next thrust reaches Scout at tick 385 on the
upper step. The old take had fallen to the lower step by tick 370.

The heavy counter still lands at tick 342 and sends him off the
ledge. Scout keeps 60 HP. The lower-step hits stay at ticks 240
and 346. The flat-floor take has the same sampled positions, move
states and damage events through tick 385.

The Medium before and after takes use the unopposed upper-step
inputs, start at tick 309, and use 36 frames at a stride of two.
The local sync test rewinds five frames and captures ticks 344
through 352. The characters and combat unit suites passed.
The workspace policy suite reports the existing module-size
violation in `capture_scene.rs`. That file has 5,084 lines at
the baseline and after this change.

## Reproduce the upper-step counter

With the same placement, omit the controls from tick 295 onward to
let the upper jab hit Scout. Omit all controls to review the lower jab.

```bash
AMBITION_QUALITY_PROFILE=medium AMBITION_SPRITE_WATCH=0 \
  target/debug/capture_scene npc_review_forest_spear player target/spear-upper.png \
  864x486 --renderer plane --art-snapshot --player-at 679.2205,298@40 \
  --at-tick 237 --frames 39 --stride 3 \
  --player-holds jump@102 --player-holds jump+right@106 \
  --player-holds right@129 --player-holds none@131 \
  --player-holds right@295 --player-holds none@303 \
  --player-holds left@315 --player-holds none@323 \
  --player-holds aim_left+attack@325 --player-holds none@326
```
