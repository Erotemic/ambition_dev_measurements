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
