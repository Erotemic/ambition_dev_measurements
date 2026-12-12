# Daitengu fan combat review

Ambition content commit `941ee26ca3` and sprite renderer commit
`85b99a8c`. The Sandbox review used `npc_review_daitengu`. On the
baseline at `ab668deaeb`, Scout moved away after provocation. Daitengu
ran about 100 px along the floor and hit Scout with Fan Sweep at
tick 220.

| Hard-mode take | Result |
| --- | --- |
| Stand close without attacking | Daitengu stayed at rest through tick 520. |
| Stand close after provocation | Fan Sweep took 2 HP at tick 170 in both facings. |
| Step away after provocation | Daitengu held x 480. The first gust left at tick 190 and took 2 HP at tick 205 in both facings. |
| Jump toward Daitengu | Scout cleared the gust and landed a hit at tick 227 from each side. |
| Follow after the master moved back | Scout defeated Daitengu at tick 375 from each side with 60 HP. |

The Medium orthographic take showed the fan held in front before
release. The gust was ahead of the fan at tick 192 and next to Scout
at tick 201. The Medium plane take showed the jump, return hit, and
defeat.

A six-frame local rollback check compared nine samples from tick 183
through 207. Both takes gave the same body state, Daitengu animation
frames, and gust positions. The idle frame for Scout differed by
one frame at seven samples.

The 218 retained Daitengu frames and the 232 Karasu-tengu frames
matched the previous renders pixel for pixel. The 36 fan cast frames
fit the canvas. The gust uses one frame for its shape. Projectile
motion and rotation are runtime effects. The variant check found
complete conversion evidence and no defects for both targets.
