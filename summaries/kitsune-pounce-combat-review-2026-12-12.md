# Kitsune combat review

Ambition content commit `7f1b430469` and sprite renderer commit
`ed374218`. In the close baseline at `f257b4c7c7`, the Kitsune
chose Foxfire. Its muzzle was ahead of a stationary Scout. The
bolt traveled back toward Scout and took 4 HP at tick 204.

| Hard-mode take | Result |
| --- | --- |
| Stand close to the east or west | The pounce took 2 HP at tick 161 in both facings. |
| Move inside the pounce gap | The Kitsune stepped back 8 px before its first pounce and hit at tick 168. |
| Step clear of the paws | Scout defeated the Kitsune at tick 189 and kept 60 HP. |
| Jump the paws | Scout hit from above at tick 175 and kept 60 HP during the counter. |
| Stay at range | Foxfire left at tick 202 and took 4 HP at tick 211 in both facings. The shot traveled outward from the muzzle. |
| Draw out both moves | Scout stepped clear of the pounce, jumped the Foxfire shot at tick 245, and defeated the Kitsune at tick 293 with 60 HP. |

The Medium orthographic take showed the loaded crouch with no strike
region at tick 157. The forepaws extended into the strike region at
tick 160. The region was gone at tick 175. The Medium plane take showed
both moves and the defeat. A six-frame local rollback check matched the
ordinary take for both actors' animation and position. The shot was
absent at ticks 236 through 242. It had the same position at ticks 245
through 257 in both takes.

All 16 new pounce frames fit the canvas. The 104 retained frames
from the other rows matched the previous renderer pixel for pixel.
The quality check found complete conversion evidence for the Kitsune
and no defects.
