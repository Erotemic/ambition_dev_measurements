# Kappa combat review

The original Kappa at `ac37ae63b4` used Webbed Shove. On
Hard, the first shove hit at tick 166 and took 2 HP.

| Water test | Result |
| --- | --- |
| Add a shallow pool east of the start | The resident stopped at first water contact at x 649.4. Scout waited at x 719.5 through tick 420. |
| Give the resident Swim | The Kappa entered and hit Scout with the land shove at tick 239. The Kappa still had floor contact. |
| Enable Swimming Sweep | The Kappa started the sweep at tick 207 with floor contact. The strike first reached a stationary Scout at tick 238. Damage resolved at tick 239 and took 2 HP. A west-facing sweep also took 2 HP. |
| Swim clear and return | Scout moved away during the tell, then returned for a hit at tick 256. The third hit defeated the Kappa at tick 313. Scout kept 60 HP. |
| Stand on dry ground | The first shove still took 2 HP at tick 166. |

The Medium orthographic contact take showed the load below the chin
before the hit region appeared. The hands reached into the strike
region at sweep frames 7 and 8. The Medium plane take showed the
retreat, return, and defeat. A later sweep also started while the
Kappa was off the floor after a hit.

A six-frame local rollback check covered ticks 224 through 245.
Both takes gave the same body state, actor clips and frames, and
strike positions at all eight samples. A hit spark used a different
frame after rollback at tick 245.

Ambition content and code commit `ab668deaeb`, sprite renderer commit
`b584c1f4`, and map commit `80fda0a`. All ten Kappa renderer tests
passed. The variant check found complete conversion evidence and
no defects. The game has a Kappa in the Sandbox and an exhibition
seat in the Hall. The combat review used the Sandbox.
