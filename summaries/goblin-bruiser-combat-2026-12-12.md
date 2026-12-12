# Goblin Bruiser combat review

The Sandbox room uses map revision `73e997e`. The baseline and revised
tests used engine revision `d13ae2a026`. The revised tests used the
Bruiser's two authored moves and renderer revision `812327e4`.
The native takes ran at 60 Hz on Hard. The captures used Medium
and the plane renderer.

The baseline uses the legacy hammer swipe. In the Medium take,
the torso-height box strikes Scout while the club is still overhead.
The box also covers a gap in front of the foreman.

The foreman now pulls the stone behind his hip and steps into a low
sweep. When Scout is close and the foreman is at rest, he draws back
his free arm for a check. The forearm stays extended briefly at
contact. The contact region lies on the free arm. The club's two
contact regions follow the stone as it drops. The sprite path adds
coverage back to the body. The explicit regions keep this sweep's
damage at the stone head. In one early render Scout returned too soon
and the low stone hit his feet.

| Native take | First hit from west | First hit from east |
| --- | --- | --- |
| Baseline, start 100 px away at tick 40 | 4 HP at tick 114 | 4 HP at tick 124 |
| Low club sweep, same start | 4 HP at tick 131 | 4 HP at tick 141 |
| Forearm check, start 23 px away at tick 5 | 2 HP at tick 31 | 2 HP at tick 31 |

Scout jumped the sweep, landed, and dealt 1 HP at tick 164. Scout stepped
out of the forearm and dealt 4 HP at tick 65. Scout kept 60 HP through each
counter. The native route from the Woods crossed the High Meadow and
Gate Clearing, drew out the Freight Yard foreman, and won the encounter
in 1,145 fight frames. The Sandbox exit also loaded successfully in both
directions between this room and Power Creep V.

The renderer passed 36 goblin rig tests. The exact quality variant
check passed. The Medium counter takes show the regions at the club
head and forearm. Audio and first-read playtests remain open.

## Reproduce the counters

| Start in `npc_review_goblin_bruiser` | Inputs |
| --- | --- |
| `349.35327,376@40` | Jump 113–128. Attack 162. |
| `457,376@5` | Left 20–25, right 36–45. Aim right and attack 48. |

```bash
AMBITION_QUALITY_PROFILE=medium AMBITION_SPRITE_WATCH=0 \
  target/debug/capture_scene npc_review_goblin_bruiser player target/bruiser-jump.png \
  864x486 --renderer plane --art-snapshot --player-at 349.35327,376@40 \
  --at-tick 95 --frames 41 --stride 2 \
  --player-holds jump@113 --player-holds none@129 \
  --player-holds attack@162 --player-holds none@163

cargo test --locked -j1 -p ambition_app --test app_it -- \
  the_player_walks_from_the_woods_to_the_siding_and_wins_its_fight --ignored --nocapture
```
