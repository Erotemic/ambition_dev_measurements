# Desert Skirmisher combat review

## Setup

- The Sandbox uses `npc_review_desert_skirmisher`. The west exit connects to `npc_review_frost_sword`.
- The trace uses Hard difficulty, Scout, and a fixed 60 Hz step. The captures use Medium visual quality and the plane renderer.
- The baseline uses Ambition `201cf2a4b1` with the new room and the old combat data. The combat data is from `7bceec7f95`. The final capture uses `c25a48bb98`. The map is `066ff1c` and the sprite source is `f0e4ec54`.

## Results

| Case | Result |
| --- | --- |
| Legacy kit, Scout 130 px east or west | The Skirmisher stayed at its spawn and made zero attacks through tick 200. |
| First bow trial | Arrows at y354 passed above standing Scout. Moving the muzzle to y375 put the shot through the torso lane. |
| Bow shot contact | The drawn arrow stayed in the bow on frame 9. The projectile appeared on frame 10. |
| Bow shove contact | The contact region appeared on frame 6 and stayed through frame 7. The Skirmisher then stepped back 13 px. |
| Full clear | Scout stepped out of the shove and hit on tick 80. Scout jumped the arrow and hit again on tick 217. The Skirmisher died. Scout had 60 of 60 HP. |
| Scout waits on the upper step | The Skirmisher moved toward its level firing distance and did not fire into the floor or aim up. |
| Room connections and reset | Scout crossed the east and west exits. After the clear, Scout left and returned. The snapshots show a live Skirmisher again by tick 390. |

The cast first used the body's live facing for its muzzle. In the
crossing case the draw faced right and Scout ran left past the
archer. The archer was at x463.84. The first arrow sample appeared
at x455.20 and then moved right. With the fix, the first sample
appeared at x486.48 and moved right at the same speed. Commit
`c6348c064e` carries the move's facing through the shot event.
Commit `22f76a9e3c` keeps the established firing direction for
moves with no aim request.

The merged app check and 194 move tests passed. The 17 projectile
dispatch tests and 59 Goblin renderer tests passed. The targeted
quality variants check reported zero defects.

The mixed Goblin fight still needs a review. The upper step gives
Scout a place outside the bow's level lane.

## Reproduce

Use the full clear input on the [Goblin combat progression page](../../../docs/planning/game/goblin-combat-progression.md#desert-skirmisher).
To reproduce the crossing case, start Scout at `520,376@1`, hold
`left@34`, and release at tick 62. Capture ticks 50 through 63 with
`--stride 1 --art-snapshot`.
