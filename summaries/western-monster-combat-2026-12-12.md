# Western monster combat review

The Sandbox rooms in map revision `61f85a4` place the three Hall
characters on the same flat floor. Each resident starts peaceful.
The native fixed-step tests used Hard at 60 Hz. The captures used
Medium and the plane renderer. The baseline and the app check used
engine revision `4a1abdc4ac`. The baseline used the new rooms and
the old combat data. The app check and revised tests used the new
move and profile data. The final Card Shark captures used renderer
revision `dd93f8eb`.

In the baseline, three light strikes provoked each resident. The
fourth took 1 HP. None of the residents started an attack through
tick 242. Their sprites already contained attack poses. Card Shark
also had a separate projectile sheet.

The Cactus Cat crouches and paws forward during a short rush. It
stops at the end of the paw strike. Snake Eyes keeps its coil in
place and retracts its fangs after the bite. Card Shark bends for
the bite and keeps the deck in its other hand. The ranged attack
shows the drawn card before release. The first ranged take went
above Scout. The hand now lowers for release and the card follows
a level path at Scout's torso height. The first bite capture used
the card fan during anticipation. The bite now shows the open
jaw in that interval.

| Native check | West | East |
| --- | --- | --- |
| Cactus Cat pounce, stand still after provocation | 2 HP at tick 168 | 2 HP at tick 168 |
| Snake Eyes bite, stand still after provocation | 2 HP at tick 181 | 2 HP at tick 177 |
| Card Shark bite, stand still after provocation | 4 HP at tick 169 | 4 HP at tick 169 |
| Card Shark throw, step back after provocation | 2 HP at tick 242 | 2 HP at tick 242 |

Scout crossed over the pounce and defeated the cat at tick 205.
Scout stepped out of the fangs and defeated Snake Eyes at tick 224.
Scout crossed behind the shark's bite, landed a heavy strike at tick
203, and defeated it with a light strike at tick 264. Scout finished
all three routes with 60 of 60 HP. In a separate take, Scout jumped
the first card and took 4 HP from the shark at tick 277 without
taking damage. The native simulation loaded the Snake Eyes and
Card Shark rooms through their east exits and loaded Snake Eyes
from the Card Shark room's west exit.

In the Medium captures, the cat and the snake reached their death
rows by ticks 205 and 225. Card Shark showed its open jaw before
the missed bite and reached its death row by tick 265. The east
throw capture showed a card in the hand at tick 222 and in flight
at tick 228. The west take showed the same release from the
opposite hand view.

## Reproduce the west approach

In each room, start Scout at `446,376@40`, or at `446.5,376@40` for
Card Shark. Press attack on ticks 54, 91, and 128. Release the input
on the next tick after each attack. These inputs provoke the resident.
Stand still after the third strike to take the close attack.

Input changes for the counter routes follow. Times are capture ticks.
Release each attack on the next tick.

| Room | Inputs after provocation |
| --- | --- |
| `npc_review_cactus_cat` | Jump 153, add right 155, release jump 171 and right 174. Left 181–186. Aim left and attack 188. |
| `npc_review_snake_eyes` | Left 163–168, right 193–200. Aim right and attack 207. |
| `npc_review_card_shark` | Jump 150, add right 151, release jump 164 and right 170. Left 179–184. Aim left and attack 186. Left 236–258. Attack 262. |
| `npc_review_card_shark`, card counter | Left 132–149. Right 223–248 with jump 228–242. Aim right and attack 260. |

```bash
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  npc_review_card_shark player target/card-counter.png 864x486 \
  --renderer plane --art-snapshot --player-at 446.5,376@40 \
  --at-tick 202 --frames 29 --stride 3 \
  --player-holds attack@54 --player-holds none@55 \
  --player-holds attack@91 --player-holds none@92 \
  --player-holds attack@128 --player-holds none@129 \
  --player-holds left@132 --player-holds none@150 \
  --player-holds right@223 --player-holds right+jump@228 \
  --player-holds right@243 --player-holds none@249 \
  --player-holds aim_right+attack@260 --player-holds none@261
```
