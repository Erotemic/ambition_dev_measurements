# Goblin Shaman combat review

## Setup

The Sandbox room is `npc_review_goblin_shaman` in map revision
`e16960b`. The baseline uses the original Shaman profile from
`0990a38f93`. The runtime capture binary is from `c25a48bb98`
and loads the revised data and sprite bundles from disk. The
traces use Scout at 60 Hz on Hard. The captures use Medium visual
quality. The sprite sources are from `ccbee56d`. The Hall placement
still uses its stand-still brain override.

## Results

| Case | Result |
| --- | --- |
| Baseline | The Shaman made no attacks by tick 205. A close hit from the west moved it by knockback. It did not attack or pursue Scout after the hit. |
| Stationary Scout at range | The Shaman closed and hit with a ward for 2 HP at tick 76 from each side. |
| Stationary Scout at close range | The staff hit for 2 HP at tick 37 from each side. The active volume begins on frame 6 and closes after frame 7. |
| Step inside the ward | Scout passed between the ward and the Shaman. The counter hit for 4 damage at tick 96 with 60 HP from each side. |
| Jump the ward | Scout jumped into reach and hit for 4 damage at tick 127 with 60 HP. |
| Interrupt the cast | Scout struck the Shaman at tick 59. The ward did not fire on tick 75. The Shaman later started a close staff attack. |
| Clear | Scout stepped inside the first ward and followed the first hit with a second on tick 168. The Shaman died. Scout had 60 HP. |
| Step and exits | The Shaman reached the lower step and landed a staff hit on Scout by tick 212. Both directions of the link to the paired Goblin room loaded. |

The first capture showed a thin ring about half the width of the
attack. It stayed bright in recovery. The revised trace and pulse
share the attack's center and draw across its 35 px diameter.
The frame capture shows the warning before tick 75. The pulse
appears on tick 75, and the strike stays active through tick 84.
By tick 86 the strike has closed and the ring is gone.

The app check passed. The renderer checks passed for the Goblin
parts and effects, and the two changed quality products passed
their freshness checks.

Use the clear inputs (`git show 6509983423^:docs/planning/game/goblin-combat-progression.md` in Ambition)
to repeat the recorded fight.
