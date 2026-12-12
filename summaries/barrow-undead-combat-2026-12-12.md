# Barrow undead combat review

The baseline used the Barrow Crawler profile from `b3ca1fc458`.
The capture and headless binaries use engine revision
`c25a48bb98` and load the current data from disk. The traces
use Scout at 60 Hz on Hard. The captures use the Medium visual
preset.

| Case | Result |
| --- | --- |
| Crawler from the west, King's Barrow | The first hit moved from tick 200 to tick 150. The raised-arm tell and the attack duration stayed the same. |
| Crawler from the east, King's Barrow | The first hit moved from tick 89 to tick 80. It still dealt 2 HP. |
| Low arch | The ceiling stopped the jump and the lunge hit. Scout stepped back in a separate take and defeated the Crawler at tick 184 with 60 HP. |
| Watch Crypt | The first hit moved from tick 87 to tick 78. Scout jumped over the lunge and defeated the Crawler from behind at tick 126 with 60 HP. |
| Shambler | Scout stepped out of the hand strike and returned to defeat the Shambler at tick 113 with 60 HP. |
| Wight | A jab hit during the lift at tick 53. The Wight kept its swing and dealt 4 HP at tick 82. A heavy strike at tick 64 interrupted the maul in a separate take. |

The Crawler's contact region follows the hand. The retreat take
shows the strike pass in front of Scout before the counter. The
Shambler and Wight kept their existing move data.

[Reproduce the Crawler counter](../../../docs/planning/game/enemy-patterns.md#barrow-undead).
