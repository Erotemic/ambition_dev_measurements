# Oriotoko combat review

Ambition content commit `be8243501e`, renderer commit `9d87553e`,
and Sandbox map commit `159511d`. In the original Void Heart take,
Scout stood near Oriotoko through tick 420. Oriotoko did not attack.
The revised take kept the same result with both actors at full health.

| Hard-mode take | Result |
| --- | --- |
| Stand in reach to the east and to the west after three ordinary hits | The sweep took 4 HP at tick 195 in each take. |
| Jump the sweep | Scout hit Oriotoko at tick 199 and kept 60 HP. |
| Step clear of the sweep, then return | Scout hit at tick 239 for 4 HP and kept 60 HP. |
| Repeat the step out and return | Scout kept 60 HP through tick 420 of the headless take. The Medium plane take showed Oriotoko alive at tick 437 and defeated by tick 440. |

The first three strikes from Scout caused no damage. They triggered
provocation. After that Oriotoko backed up 11 px to place the hand in
range. The Medium orthographic sequence showed no strike at tick 191,
one at ticks 194 through 212, and none at tick 221. The part samples
put the extended right hand at x 33.9 to 54.5 px and y 10.5 to 24.1 px
from the body center. The left hand traced the opposite lane. The
contact region is 18 by 14 px around the palm and fingers.

The Oriotoko rig suite passed all 8 tests. The quality product had
complete conversion evidence and no defects. The Sandbox map check
reported no findings.

After the defeat, Scout left through the west exit and returned
from the Winged Kobold room. The snapshot at tick 650 showed the
defeated resident and no live strikes. The placement keeps the
resident's death across room loads.
