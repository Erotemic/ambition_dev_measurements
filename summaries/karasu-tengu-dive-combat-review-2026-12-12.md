# Karasu-tengu combat review

Ambition content commit `fb31ed03f9` and sprite renderer commit
`639682d5`. The Sandbox review used `npc_review_karasu_tengu`.
At `672bac25b9`, Karasu-tengu stayed at y 365 as Scout waited on
the platform at y 296. It paced below Scout without a strike through
tick 520.

| Hard-mode take | Result |
| --- | --- |
| Stand close without attacking | Karasu-tengu stayed at rest through tick 520. |
| Stand on the floor after drawing it away | The descending cut took 4 HP at tick 259 in both facings. |
| Stand on the lower platform | Karasu-tengu climbed to y 198 and hit Scout at tick 304. |
| Cross behind the blade | The cut missed. Scout turned and defeated Karasu-tengu at tick 293 from either side with 60 HP. |
| Step away and return | Scout defeated Karasu-tengu on the floor at tick 340 with 60 HP. |
| Move along the platform during the cut | Scout returned for the finishing hit at tick 334 with 60 HP. |

The Medium floor take showed the raised sword and open wings during
the wait. The blade cut down before the wings opened again. The
Medium platform take showed that the cut can reach the ledge.
The 218 retained Karasu-tengu frames and all 254 Daitengu frames
matched the previous renders pixel for pixel. The 52 new Karasu-tengu
frames fit the canvas. The variant check found complete evidence
and no defects for both targets.

A six-frame local rollback check compared 11 samples from tick 239
through 269. The body states, Karasu-tengu animation frames, and
strike geometry agreed. Scout's stationary idle differed by one
frame at six samples before contact.

The combat overlay showed the three active circles along the sword
at tick 258 in both facings. The normal capture keeps the overlay
off. The strike regions were absent before the sword came down.
