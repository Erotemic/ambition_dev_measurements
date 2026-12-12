# Gnome defender combat review

The native replays used Hard at 60 Hz in the three home rooms from map
revision `0f9ab24`. The baseline and revised takes used engine revision
`5cbb13c7cd`. The revised takes used the authored defense moves and
renderer revision `fd5c046f`. The Medium captures used the plane renderer.

The gnomes started peaceful. The three light hits that provoked them
dealt no damage. In the baseline, the same swipe hit Scout at tick 173
in each room. Its region extended from the feet to the torso.
Each new move puts its region at the fist or boot for one contact pose.
The gnomes can then step back to reset their spacing.

| Resident | First hit on standing Scout, west | First hit on standing Scout, east | Scout's counter after evasion |
| --- | --- | --- | --- |
| Hobford Gnome | 2 HP at tick 182 | 2 HP at tick 180 | 4 HP at tick 219 |
| Cooperage Tinker | 2 HP at tick 177 | 2 HP at tick 174 | 4 HP at tick 219 |
| Cottage Forager | 2 HP at tick 187 | 2 HP at tick 185 | 4 HP at tick 223 |

Scout kept 60 HP and defeated the defender in each counter take. Two
additional Tinker takes changed the start of the dodge by two or four
ticks and gave the same result. In the Medium counter captures, the punch,
jab, and kick regions met the hand or boot at ticks 182, 176, and 188.
The three strikes missed Scout. All three captures reached the defender's
death pose. The dark boot is harder to see against the lower wall in the
Cottage than the two fists are in their rooms.

The app compile check and the exact Forager quality variant check passed.
The review used driven input after placement. It did not include a
blind or audio playtest.

## Reproduce the counter takes

Place Scout on the west side at tick 40. Press attack on ticks 54,
91, and 128. Release on the next tick each time. Then use the inputs
below. Ranges include their end ticks.

| Room | Scout start | Inputs after provocation |
| --- | --- | --- |
| `hobford_cottage` | `444,328` | Left 168–174, right 187–193, aim right and attack 202. |
| `brackenford_cooperage` | `357,328` | Left 168–173, right 187–192, aim right and attack 202. |
| `brackenford_cottage` | `513,328` | Jump 170–184, aim right and attack 206. |

Stand still after the third attack to reproduce a west-side hit. For an
east-side hit, place Scout at x 502, 415, or 571 in the same room order.
Press left on ticks 49 and 50 before the first attack.

```bash
AMBITION_QUALITY_PROFILE=medium AMBITION_SPRITE_WATCH=0 \
  target/debug/capture_scene brackenford_cottage player target/forager-counter.png \
  864x486 --renderer plane --art-snapshot --player-at 513,328@40 \
  --at-tick 146 --frames 31 --stride 3 \
  --player-holds attack@54 --player-holds none@55 \
  --player-holds attack@91 --player-holds none@92 \
  --player-holds attack@128 --player-holds none@129 \
  --player-holds jump@170 --player-holds none@185 \
  --player-holds aim_right+attack@206 --player-holds none@207
```
