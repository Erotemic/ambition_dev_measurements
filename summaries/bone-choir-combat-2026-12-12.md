# Bone Choir gallery combat review

The baseline uses the archer data from `61a58f8f08`.
The revised sprite source is `5593d9b6`. The capture and
headless binaries use engine revision `c25a48bb98` and load
the current content from disk. The traces use Scout at 60 Hz
on Hard. The captures use the Medium visual preset.

| Case | Result |
| --- | --- |
| Baseline gallery | The bow aimed down during the draw. The first arrow traveled west with a small downward component and hit at tick 137. |
| Baseline aisle | From the gallery the archer sent a steep shot down toward the aisle. The sword skeleton was the only enemy that hit Scout during this take. |
| Revised gallery | The bow points along the balcony. The first arrow traveled at 520 px/s along that line from either facing and hit at tick 139 for 2 HP. |
| West approach | Scout crossed the gap from the previous gallery with one jump. The archer fired after Scout landed on the balcony. |
| Cross during the draw | Scout passed to the east of the archer before release. The first arrow still traveled west along the drawn lane. |
| Jump and clear | Scout jumped toward the archer, cleared the arrow and defeated it at tick 179 with 60 HP. |
| Close range | The bow swat dealt 2 HP at tick 20. |
| Revised aisle | The archer fired no shots through tick 245. Scout stepped back from the sword skeleton, returned and defeated it at tick 90 in a separate take with 60 HP. |

The release frame shows the bow start to relax. The first arrow is
visible in flight at tick 134. It was absent from the previous
sample at tick 132. Both skeleton rig checks and the archer's
quality product freshness check passed.

[Reproduce the archer counter](../../../docs/planning/game/enemy-patterns.md#bone-choir-gallery).
