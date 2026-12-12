# Cave Dagger and Goblin Shaman paired review

The map source is `c2e3d31` and the room is
`npc_review_dagger_and_ward`. The room uses the existing Cave Dagger
and Goblin Shaman combat data. The capture and headless binaries use
engine revision `c25a48bb98` and load the current data from disk.
The traces use Scout at 60 Hz on Hard. The captures use the Medium
visual preset. Both directions of the edge link to the Dwarf Guard
room loaded.

| Case | Result |
| --- | --- |
| Stationary at x335 | The Cave Dagger hit at tick 58. The Shaman stayed back until Scout moved closer. |
| Stationary at x390 | The Dagger cut and the ward reached the same lane at ticks 139 and 142. Earlier damage left Scout immune to these contacts. |
| Jump the overlap | Scout jumped right at tick 130. The frame at tick 143 shows both enemy strikes below Scout. The trace shows no new damage until tick 195. Scout countered the Shaman at tick 186. |
| Jump the first thrust | From x335 Scout landed behind the Cave Dagger and hit it at tick 104 with 60 HP. Staying in place let the Shaman's ward reach Scout at tick 190. |
| Clear | Scout stepped between the ward and its caster and hit the Shaman at tick 201. The Dagger hit once at tick 222. Scout defeated the Dagger at tick 254 and the Shaman at tick 320, with 58 HP. Both enemies are down in the rendered take. |

The pair needs room for a vertical escape or a step toward the caster.
The Sandbox floor and platforms kept both routes open. The ward and
blade remained visible when both were active.

[Reproduce the clear](../../../docs/planning/game/goblin-combat-progression.md#cave-dagger-and-goblin-shaman-together).
