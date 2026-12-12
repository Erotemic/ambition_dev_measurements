# Faerie combat review

Ambition baseline `4f17c06a27`, revised combat `fca835a5ac`, wing
warning `5dc48e53dc`, sprite renderer `7f9189c9`. The native Hard
takes used the residents in
`intro_woods`, `intro_millstream`, and `fantasy_mountain_shelter`.
Scout started 27 px to the right of each resident at tick 40. Each
take used three provocation strikes and then moved Scout away.

| Resident | First hit before the change | First release after the change | First hit after the change |
| --- | ---: | ---: | ---: |
| Faerie, Woods | 243 | 238 | 257 |
| Neutral faerie, Millstream | 271 | 255 | 275 |
| Trail faerie, Mountain Shelter | 196 | 193 | 207 |

Each first mote took 2 HP. In the baseline Woods take the first
mote left a right-facing faerie with a velocity of (-34, 308) px/s.
After the change each first mote traveled at (310, 0) px/s. The
mirrored Woods take had the same release and hit ticks and a
velocity of (-310, 0) px/s. In Mountain Shelter a 10 px height
tolerance let the first mote pass above Scout. A 4 px tolerance
gave the first hit shown here.

In the Woods, an idle Scout took no damage through tick 520. After
provocation Scout jumped the first mote, landed a hit at tick 269,
and won with 60 HP at tick 308. In a second take, Scout ran past the
cast from ticks 207 through 236 and stopped. The palm contact region
reached Scout at tick 268 and took 2 HP at tick 269 in both facings.
Scout stepped away from the palm in a third take, returned during
recovery, and won at tick 301 with 60 HP. Before the palm
used the same height check as the cast, it started 13 px above Scout
in a close approach and the painted hand passed above the hurt region.
The revised faerie moved to a clear lane and used a mote in that take.

The Medium captures show the long cast tell, the mote leaving the
hand, and the close approach during recovery. All 119 retained
frames per variant matched the previous renders pixel for pixel.
The new cast and palm frames fit each canvas. All three quality
products had complete conversion evidence.

Scout hid the hand during the close warning. The upper wings now
rise above Scout before the palm starts. The wing edit changed four
warning frames on each palm row and kept the contact polygons. All
20 samples of the close approach kept the same two body states.

A six-frame local rollback pass compared eight samples from tick 230
through 251. The two body states, faerie animation frames, and mote
positions agreed. Scout's stationary idle pose differed by one frame
in each sample.
