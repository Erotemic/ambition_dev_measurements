# Giant Spider ceiling review

The game tools used the code at `8c14d7e5c7`. The last takes used
the content at `b17b794acd` and the Medium visual profile. The
headless damage takes used Hard difficulty.

- The first drop stopped on the upper platform before it reached Scout.
  The review room now puts that platform west of the drop lane.
- At the east wall the body stayed upside down through the fall. The
  old strike offset put the strike above the body. The strike now
  follows the center of the body. A second take drew the spider 32 px
  away from the wall. It turned 107 degrees in the air and completed
  the turn on landing.
- The spider started its warning at tick 232 and released at 265.
  Stationary Scout took 4 HP at tick 285. The spider landed at 292
  with hitstop in effect during the fall.
- In the counter take Scout moved left at 249, returned at 293, and
  pressed attack at 303. The hit resolved at 305 with Scout at 60 HP.
  The rendered take shows the warning, Scout at the edge of the
  foothold, and the hit after the spider landed.
- In the Woods, the fang lunge hit Scout for 2 HP at tick 99 from one
  side and tick 101 from the other side.
- The Loom Spider played `fall` in both controlled drops. The tall
  drop played `land_hard` at tick 68, and the short drop played `land`
  at tick 112.

## Wall clearance and landing

The review at `fc674d93ee` used the same room and difficulty. The
spider started its warning 8.5 px farther from the wall. The
warning started at tick 236. The spider released at tick 269,
hit stationary Scout for 4 HP at tick 289, and landed at tick 296.
In the Woods the ground fang lunge still dealt 2 HP from each side.

The Medium before and after takes both started the warning at
x = 896.4 px. In the last airborne sample, the old spider was 73
degrees from upright. The revised spider was upright. In the counter
take Scout stepped left at tick 253, returned at 297, and hit at 309
with 60 HP.

The Giant Spider section of `docs/planning/game/enemy-patterns.md`
has the inputs for the counter take.

## Salt Run

The playtests used `4958e96b63` and Salt Run source `8e80c79`. The room
spawns the spider at `(2753, 230.5)`, attached to the roof. From either
side, the warning started at tick 68, the release was at 101, and the
drop dealt 4 HP at 127 on Hard. The ground lunge then dealt 2 HP.

From `(2473, 376)` Scout held right at ticks 50–149 and crossed the
drop lane at full health. In the counter take Scout stepped clear at
87, returned at 134, and hit at 148. Scout moved left at 155 and kept
60 HP through tick 245. Earlier counter takes that waited beside the
spider took 2 HP when it lunged from the floor.

The unaided Medium take showed a dim roof. The Medium replay with the
hatch lantern showed the front legs during the warning, the turn on the
way down, and the recovery hit.
