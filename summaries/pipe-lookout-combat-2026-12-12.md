# Pipe Lookout combat review

The baseline is the original Goblin placement in `under_town_pipes`
from `77cb5921b8`. The new map source is `c7f45b6`. The lookout
uses the same sword sprite, `dirt_kick` and `shiv_lunge` rows.
The capture and headless binaries were built with engine revision
`c25a48bb98` and load the current game data from disk. The app
compile check passed on `77cb5921b8` with the new data in the
checkout. The traces use Scout at 60 Hz on Hard. The captures use
the Medium visual preset.

| Case | Result |
| --- | --- |
| Baseline | The Goblin started by swinging east even when Scout stood west. From the west Scout took 24 HP at tick 105. From the east Scout took 24 HP at tick 69. A closer take recorded a separate body-contact hit. |
| Stationary Scout | The lookout's thrust dealt 2 HP at tick 71 from the west and tick 69 from the east. The low kick dealt 2 HP at tick 33 from either side. |
| Leave the thrust lane | Scout stepped out, returned and landed a heavy strike with 60 HP at tick 102 from the west or tick 103 from the east. |
| Jump | Scout jumped the boot at close range. Scout also passed over the thrust in a separate take and landed a counter at tick 116 with 60 HP. |
| Clear | After the first west-side counter, Scout closed again and defeated the lookout at tick 170 with 60 HP. |
| Raised approach | Scout crossed from the stone at x1326. The first version of the lookout followed its old route up to the stone after Scout landed and first struck at tick 229. With local pursuit, it turned on the east bank and first struck at tick 103. |

The frame overlays show the low region around the boot and the narrow
thrust region on the point. The map comparison found the character
and controller changes at the same placement. It found no terrain
changes. The fight uses the ordinary native melee controller.

Reproduce the clear (`git show 6509983423^:docs/planning/game/goblin-combat-progression.md` in Ambition).
