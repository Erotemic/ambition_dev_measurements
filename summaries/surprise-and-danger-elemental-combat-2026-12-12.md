# Surprise and Danger Elemental combat review

The Sandbox rooms are in map assets `78d99b2`. Use those rooms with
Ambition `75240b3fbc` for the baseline. The revised content is in
`b4645ee423` with sprite renderer `37decd1f`.

| Take on Hard | Surprise Elemental | Danger Elemental |
| --- | --- | --- |
| Baseline facing right | Contact hit at 123. Melee ignored at 136. | Contact hit at 172. Melee ignored at 215. |
| Revised facing right | Tick 136, 4 HP from the palm. | Tick 161, 6 HP from the blade. |
| Revised facing left | Tick 132, 4 HP from the palm. | Tick 160, 6 HP from the blade. |
| Scout on the lower platform | Tick 227, 4 HP. | Tick 259, 6 HP. |
| First return hit | Tick 177 after a jump across the snap. | Tick 215 after a jump above both blades. |
| Win with 60 HP | Tick 177 | Tick 265 |

The first Danger charge moved sideways while its near blade was too
high to hit standing Scout. The revised approach comes down to the
floor before it pauses and commits. It traveled 32.1 px during the
active interval in the take where Scout jumped. The near blade covers
the low lane and the far blade covers the higher lane. The Medium
take with an earlier jump showed that the higher blade can catch
Scout as Scout comes down.

Surprise gathers its paper folds and tucks its hand before the color
and the front palm open. The revised windup lasts long enough for
the final compressed pose to reach the snap. Danger lifts its near
blade so the warning is clear at floor height.

The two [replay commands](../../../docs/planning/game/enemy-patterns.md#surprise-and-danger-elementals)
use real player inputs after placement at tick 40. The Medium captures
in `target/npc-kit-review/pop-up-elementals` include side-by-side
baseline and revised attacks, counter sequences, and separate
orthographic strike views with the geometry overlay.
