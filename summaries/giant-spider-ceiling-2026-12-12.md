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

The counter can be reproduced from the Giant Spider section of
`docs/planning/game/enemy-patterns.md`. Check the turn of the body
when the drop starts near a wall.
