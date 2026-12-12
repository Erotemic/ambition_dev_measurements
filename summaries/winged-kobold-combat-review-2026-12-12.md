# Winged Kobold combat review

Ambition commit `5326ae18b8`, renderer commit `e20fa546`, and Sandbox map
commit `1da92e2`. The Hall placement stood still beside Scout in
the baseline. The combat takes start at fixed positions at tick 40.
The tests use Hard difficulty, 60 Hz, and normal Scout inputs after
that tick.

| Test | Result |
| --- | --- |
| Stand to the west | The first rake took 4 HP at tick 173. |
| Stand to the east | The first rake took 4 HP at tick 184. |
| Step back before contact | Scout returned and hit at tick 189 with 60 HP. |
| Jump toward the descent | Scout hit at tick 150 with 60 HP. |
| Cross two committed rakes and turn back to hit | Scout hit at ticks 200 and 403. The second hit killed the Kobold. Scout kept 60 HP. |
| Stand on the upper platform east of the spawn | The Kobold reached the platform and hit at tick 351. |

In the Medium plane take, the Kobold kept its west facing while Scout
crossed to the east. The windup at tick 170 had no strike region. The
extended talon frames at ticks 173, 176, and 179 had the region on
the west side. The recovery at tick 188 had no strike region. The
Kobold was dead at tick 404. The Medium orthographic take also showed
the rake against a stationary Scout.

After the fight, Scout used the west exit and returned from the
Kelpie room. The take at tick 590 showed one living Kobold
at its start position and no live strikes.

The renderer's 49 Kobold rig tests passed. The quality check found
complete evidence for the Winged Kobold product and no defects.
The Sandbox map check found no issues.
