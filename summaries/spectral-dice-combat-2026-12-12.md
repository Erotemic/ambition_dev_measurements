# Spectral dice combat review

The two enemies occupied display seats in the Hall of Fantasy
Creatures. The baseline used hostile copies in Switch Lab. Body
contact took 2 HP before each signature attack could hit. The
Quantum Die's first melee strike and the Dealer's Hand's first
projectile both arrived during Scout's invulnerability. The hand
threw a rock. In a separate Medium capture of the old Quantum Die
move without contact damage, the sprite used its idle row through
the strike.

The revised tests used the two Sandbox combat review rooms from
map revision `9502147`. Native simulation used Hard at 60 Hz. Scout
started at the floor on tick 1. All later movement and attacks
used normal player input. The Medium captures used the plane
renderer and sprite source `3a4f4242`. The simulation and app check
used engine `6126561383` with the revised content.

| Enemy and input | West approach | East approach |
| --- | --- | --- |
| Quantum Die, stand still | 2 HP from the pulse at tick 173 | 2 HP from the pulse at tick 173 |
| Quantum Die, step out and return | Defeat at tick 194, 60 HP | Defeat at tick 194, 60 HP |
| Dealer's Hand, stand still | 2 HP from the die at tick 116 | 2 HP from the die at tick 126 |
| Dealer's Hand, jump in | Overhead blade at tick 135, 60 HP | Overhead blade at tick 140, 60 HP |

Scout defeated the hand at tick 363 in a longer west approach.
Four overhead strikes took its four HP. The third approach took
one die hit. Scout finished with 58 of 60 HP. Both edge exits
loaded the adjoining review room in the live simulation.

The pulse shows a twin at the center of the active region, 24 px
ahead of the original die. The windup forms the twin before
damage begins. The bright pulse uses attack frames 5–7. The
original die stays in place and returns to full brightness.
The hand's release row begins with an open hand. In the west
capture the die overlaps the fingertips at tick 109 and has moved
toward Scout at tick 113. The hostile review rooms cover both
facings in isolation.

## Replay the pulse and return strike

```bash
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  npc_review_quantum_die player target/die-counter.png 864x486 \
  --renderer plane --art-snapshot --player-at 385,376@1 \
  --at-tick 143 --frames 34 --stride 2 \
  --player-holds left@164 --player-holds none@173 \
  --player-holds aim_right+attack@177 --player-holds none@178
```

Stand still at `385,376` west or `575,376` east to see the pulse hit.
The east counter uses right at tick 164 and aim left during the strike.

## Replay the die toss

```bash
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  npc_review_dealers_hand player target/hand-shot.png 864x486 \
  --renderer plane --art-snapshot --player-at 324.25,376@1 \
  --at-tick 83 --frames 31 --stride 2
```

The east stationary start is `634.25,376`. In the west fight
recording, the hand reacts to the first three overhead hits and
starts its death row by the sample at tick 366.

```bash
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  npc_review_dealers_hand player target/hand-win.png 864x486 \
  --renderer plane --art-snapshot --player-at 324.25,376@1 \
  --at-tick 82 --frames 92 --stride 4 \
  --player-holds right@106 --player-holds right+jump@116 \
  --player-holds jump@122 --player-holds none@130 \
  --player-holds aim_up+attack@132 --player-holds none@133 \
  --player-holds left@175 --player-holds left+jump@182 \
  --player-holds jump@193 --player-holds none@196 \
  --player-holds aim_up+attack@203 --player-holds none@204 \
  --player-holds right@253 --player-holds right+jump@261 \
  --player-holds jump@273 --player-holds none@277 \
  --player-holds aim_up+attack@288 --player-holds none@289 \
  --player-holds left+jump@331 --player-holds left@345 \
  --player-holds none@346 --player-holds aim_up+attack@360 \
  --player-holds none@361
```
