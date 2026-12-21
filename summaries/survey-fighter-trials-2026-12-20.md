# Alice and Bob in a room

## Initial comparison

I used a temporary test in the hosted `app_it` harness at `462164ec7b`
with concurrent local changes. I ran `switch_lab` at 60 Hz. Each trial
used one hostile with the resident move table and a still primary body
at x = 550. I placed the attacker at the stated offset, facing the
target. I reset horizontal positions and velocity after the bodies
settled. I read the live pool before the first tick. I recorded move
starts by playback instance and changes to the target's health for
180 ticks. The simulation continued between trials. Contact separation,
room geometry and residual player state could change the effective gap.

The survey arm used the prepared melee profile with its nominal range,
speed and tactics. I omitted spawn jitter. The alternative used a level 5
fighter with seed 157 and the same notice time, pursuit effort and radius.
Both used the classic actor grants. Neither could grab, dodge or shield.
This is a decision comparison. I set the brain directly after the challenge.
It does not test the transition from peaceful work to combat.

| Attacker position | Alice survey | Alice fighter | Bob survey | Bob fighter |
|---|---:|---:|---:|---:|
| 50 px left | 8 | 9 | 9 | 15 |
| 50 px right | 0 | 9 | 0 | 9 |
| 100 px left | 16 | 0 | 18 | 12 |
| 100 px right | 0 | 0 | 18 | 12 |

Each number is health lost by the target. At close range, the fighter
used a larger part of the kit from both sides. At 100 px the survey
policy could land two running attacks. Alice started six attacks from
the left without damage. A separate `AMBITION_RANK_TRACE=1` run showed
`cipher_sweep` ranked first at a box gap of 68 px. At 100 px from the
right, neither Alice started an attack. The fighter moved farther away.
Check the approach before changing damage.

## Guard

The driver held shield through tick 119. The CPU received no attack
input from the driver. From 50 px left, with Grab added, Alice started
her grab on tick 30, a pummel on 48 and a down throw on 58. The target
lost 3 health on 52 and 5 on 66. With no Grab she started `nonce_flick`.

In a separate run Bob started at x = 665. The player was at x = 607
on tick 5. With only Grab added, the first rank trace showed the foe
shielding, a 35 px box gap and 300 ms of delay. Eleven of twelve options
passed admission. `bob_grab` ranked first. It started on tick 38. Bob
started a pummel on tick 62 and an up throw on 79. The two health changes
were 5 on tick 69 and 10 on tick 88. Ignore the initial pool reset in
that run. No lethal damage or percent conclusion follows from this sample.

## Defense

I repeated the 50 px approaches with a player attack on tick 20 and
every 50 ticks after that. I counted ticks with active guard or evasion.
From the right, Alice with dodge evaded for 13 ticks and dealt 13
damage. With shield alone, she guarded for 60 ticks and dealt none.
Bob with dodge evaded for 13 ticks and dealt 9 from either side.
With shield alone, he dealt 12 from each side. With all three grants,
neither fighter dealt damage from either side in these four samples.
These are short trials with different contact histories. They support
a trial of dodge and grab together. They do not isolate shield as the
cause of a stall.

## Medium captures

I built the hosted `moveset_render` and `smash_cpu_report` with the
fighter changes in `ae7b8f5299` and the inspector changes in progress.
I used the software adapter and checked the Medium preset in the log.
Ticks start at the press. Sound requests include intervening ticks when
the camera skips a tick. The test does not measure speaker output.

| Exercise | Observation |
|---|---|
| Bob grabs Alice at (30, 0). Press attack at 26 and up attack at 48. Sample every third tick. | Grip request on 5. First held pose on 6. Pummel in view on 36. Light impact and 5 damage on 42. Up throw in view on 54. Swing on 61. The first sample after release shows 15 total damage on 63. |
| Alice runs left and grabs Bob at (34, −3). Use the same presses with a down throw. | Grip on 8. The early attack did not produce a pummel. Swing on 56. The next sample shows 5 damage and release. |
| Both residents and Projectile Polygon miss with standing and running grabs. Face left and start the target at (190, −22). | Six correct move IDs. No play request in any take. |
| Each polygon faces a copy with guard held from tick 0 through 39. | The line caught at (82, 0) on 8. The travelling collar caught at (49, 0) on 9. The first held samples were on 8 and 10. Neither acquisition dealt damage. |
| Bob uses the neutral special against Alice at (44, 0). Sample each tick. | Damage totals were 2, 4, 6 and 17 on 11, 15, 18 and 22. Three chinks and one gong occurred on those ticks. The last hit added 11 in this match. The raw move states 12. |
| Repeat against CPU Alice at (61, 0). | The same four sounds and total damage. Alice answered with her own attack. This does not establish a forced string. |

The first line test placed Bob above the floor to clear his taller body.
He evaded in the air. Use a grounded guard to check capture. The first
art pass put the wire below the arm. I repeated the grounded sample
after I changed the arm keys and increased the hold distance from 14
to 26 px. The bodies now have separate silhouettes. A short gap during
extension led to the change to the near edge of the reach.

## Unforced matches

I ran `target/debug/smash_cpu_report match-report 30 npc_alice
--opponent npc_bob --level 5 --runs 3` and reversed the seats.
The host loaded 26 roster entries. Ignore the old report footer about
a mirror and the demo. It printed the same text for every builder and
pair. I checked the matchup header and the hosted builder.

| First seat | Run | Live ticks | Starts | Misses | Damage | KOs |
|---|---:|---:|---:|---:|---:|---:|
| Alice | 0 | 1687 | 35 | 17 | 159 | 0 |
| Alice | 1 | 1682 | 44 | 20 | 123 | 2 |
| Alice | 2 | 1683 | 32 | 16 | 135 | 0 |
| Bob | 0 | 1663 | 36 | 13 | 149 | 0 |
| Bob | 1 | 1679 | 31 | 17 | 125 | 0 |
| Bob | 2 | 1665 | 33 | 11 | 135 | 0 |

Each row combines both seats. All six runs had zero held ticks.
The median counts of misses against an evasion were 9 and 6 for
the two orders. The median counts of recovery moves were 2 and 1.
Some misses have a useful purpose. These totals do not tell us how
many reachable shield openings lasted through reaction and startup.

I also ran `capture-probe 20 --character projectile_polygon --opponent
pugnacious_polygon`. No forced input occurred. The brawler started
three collars and two ordinary grabs. The match contained two holds
for 1.5 s in total, two pummels, one up throw and one down throw.
No hold expired. A request can repeat on each active tick. Do not
use the 20 request messages as the count of separate moves.

## Second room trial

I repeated the fighter arm with seed 157 after `ae7b8f5299`. The
resident arm used the prepared actor grants. I held the brain fixed
between arms. Each cell gives damage to the target in 180 ticks.
The swing, jump and retreat columns use the resident grants. The
player pressed attack at 20 and each 50 ticks thereafter, jumped at
18 or moved away on ticks 11 through 34, respectively.

| Body and start | Classic | Resident | Swing | Jump | Retreat |
|---|---:|---:|---:|---:|---:|
| Alice 50 left | 18 | 12 | 0 | 12 | 23 |
| Alice 50 right | 9 | 19 | 0 | 0 | 16 |
| Bob 50 left | 15 | 15 | 21 | 15 | 9 |
| Bob 50 right | 15 | 6 | 9 | 12 | 9 |
| Alice 100 left | 0 | 0 | — | — | — |
| Alice 100 right | 0 | 8 | — | — | — |
| Bob 100 left | 9 | 18 | — | — | — |
| Bob 100 right | 0 | 9 | — | — | — |

Alice on the left first closed to x = 455 and started `one_time_pad`
too far away. She then reversed several times near x = 470. From the
right at x = 650 she had 118 px of floor behind her. The view correctly
classified disadvantage. The available movement choices were retreat,
jump and, with the grant, dodge. She faced the target and walked toward
the wall. Use `AMBITION_FIGHTER_TRACE=1` and `AMBITION_RANK_TRACE=1`
together to separate these two failures.

The initial attempt to test a real provocation used an enemy with an
explicit passive controller. Its disposition became hostile before
the challenge grace ended. It kept the passive controller. Exclude
these samples from comparisons of authored fighter policy. The real
void brawler test in `enemy_attacks_player` caught Scout with the
collar in the authored room.

## Separate cue comparison

I mixed the source WAVs at the four observed rivet ticks at 60 Hz.
Each metal chink lasts 165 ms. Three overlap at this cadence. Their
unscaled sum with the gong reached a peak of 1.003. Keeping the first
chink and using two 70 ms light impacts before the gong reduced the
peak to 0.710. This preserves the metal attack and separates the two
inner taps from the finish. It is an isolated comparison. The game
also applies gain, listener position, other effects and the mixer.

## Approach and challenge after the correction

At `b2cf019717` I repeated the 100 px trials in `switch_lab`. For
the fixed controller I used the level 5 profile and seed 157 again.
For the challenge I set the character to peaceful, with its normal
retaliation mode, and sent `ActorStimulus::Challenged` from the
primary body. This bypasses the conversation and its grace time.
I did not set the new brain in this arm. The first observation on
tick 5 showed a hostile fighter with dodge and grab and no shield.
I sampled each fight for 240 ticks. The table uses the first 180
ticks for comparison with the earlier trial.

| Body and start | Earlier fixed | New fixed | Actual challenge |
|---|---:|---:|---:|
| Alice 100 left | 0 | 17 | 10 |
| Alice 100 right | 8 | 9 | 9 |
| Bob 100 left | 18 | 18 | 6 |
| Bob 100 right | 9 | 15 | 24 |

At x = 650, Bob challenged from the right started `piston_charge`
on ticks 43 and 103. Each dealt 12. Alice from the left started
`key_exchange` on 31 and dealt 10 on 42. In a second location I
placed the primary body at x = 150 and each attacker at x = 50.
Alice dealt 14 and Bob dealt 21. Keep the same caveat about drift.
This confirms that both can close from the walls. The comparison
does not estimate a change in expected damage.

## Pressure and recovery

With the same challenge and an attack from the player every 50 ticks
starting on tick 20, both fighters evaded. From 50 px left, Alice
dealt 10 on tick 220. From the right she dealt 4 on 105. Bob used
`steam_lift` on 48 from either side. From the left his center moved
from x = 487 at 40 to x = 552 at 50, across the target at x = 545.
He rose and missed, then dealt 9 with a dash attack on 202. From
the right he dealt none within 240 ticks. Replay the roll and the
direction of the first active shape. The trace does not show whether
a shorter reply could have started safely.

In a second temporary hosted test I placed each fighter 90 px outside
the left edge and 80 px below the stage top with downward speed
300 px/s. I pressed up special on tick 0 and gave no lateral input.
Alice crossed her portal at 31 and landed on 42. I placed a second
body at the same start on 43. It crossed at 68. Bob rose above
the platform but stayed at x = −10 and fell back below it. The
trial did not test a steered recovery, a ceiling or interruption.

## Grounded replies and steering

I repeated the 50 px pressure trial. Before the change, Bob moved at
about 658 px/s during the roll. The decision on tick 46 used the
current gap. At the start of the strike, the expected positions of
the target were 56 and 51 px behind Bob. Both were outside the lift.

With a second check at the start of the strike, Bob used
`pressure_release` on tick 48 from each side. The first reply
still missed. From the left, `piston_charge` dealt 12 on tick 120.
From the right, the dash attack dealt 9 on tick 196. Alice dealt
10 and 4 in the same trials as before. This is one input sequence.

I repeated the recovery from 90 px outside and 80 px below the
platform. I held right from tick 1. Alice used the portal and landed
on 42. Bob crossed the left edge on the rise and landed on 99.
Neither fighter used a ledge hold.

## Two residents

I placed Alice at x = 455 and the player at 550 in `switch_lab`.
Bob started on the left at 413 or on the right at 687. I sent
`Challenged` to both residents. I selected the same challenger for
each resident. This trial bypassed the call for help. The player
had 60 health after the first step. The raptor started with 200.

| Challenger | Health at tick 239 with Bob on the left | Health at tick 239 with Bob on the right |
|---|---:|---:|
| Raptor at x = 618 | 148 | 157 |
| Player | 44 | 29 |

When the raptor was the sole challenger, the player kept all 60
health. In the player trial with both residents on the left, the
centers of both residents were at x = 568 on tick 220. Review
overlap during a jump before tuning how much space to leave.

I added a second raptor at x = 356 and removed the first on tick
120. With the default relations, both residents selected the
challenger on tick 1. They lost the target on ticks 138 to 141 and
selected no other target through 239. Only the first raptor had
a personal grudge against it.

With one-way hostility from NPCs to enemies set before the first
step, the probe saw no fighter target. It could not distinguish
an absent fighter brain from an empty observation. I repeated the
trial with the same change on tick 40, after both had selected
the challenger. Bob selected the second raptor on 55 from the
left and 63 from the right. Alice switched on 138 in both trials.
From the right, Bob selected the removed challenger again from
127 to 139 in the delayed view. Both residents selected the
second raptor at 239. The trace samples the target in the delayed
view each tick. A sample does not imply a new input.

## Hostility before a challenge

I repeated the two-raptor trial with faction hostility on tick 0,
1 or 40. I recorded the brain, disposition and grudge. On tick 0
before `e9d7941fbd`, both residents had a hostile disposition and
a grudge but kept `StandStill`. Neither started a move in 240 ticks
in either formation. A delay of one tick let both start as fighters.

After the change with hostility on tick 0, both residents used
`Fighter` at the first sample. Both selected a target on tick 1.
Alice started `challenge` on 31 in both formations. Bob started
`tap_test` on 44 from the left and `bob_dash_attack` on 44 from the
right. Both selected the surviving raptor at 239.

I also ran `the_party_drives_off_the_bear` with the normal controls.
Scout, Alice and Bob all appeared in the bear's wound record. At
retreat the bear had 77 health, Scout 54, Alice 10 and Bob 7.
The bear had struck Scout. The test starts with the party at the
gate. It does not measure travel to the encounter.

## Recovery with an obstacle or a hit

I repeated the steered recovery with a solid roof. Relative to the
left edge and stage top, the roof went from (−165, −112) to (95, −92).
The main platform began at (80, 300). Alice crossed the portal and
landed on the roof. She ran off the right side and landed on the
main platform at 110. Bob hit the underside. His vertical velocity
changed from −554 px/s at 20 to +66 at 25. He caught the ledge at 43.
Neither body overlapped the solid at the end of a step.

I removed the roof. I put a second Alice 26 px to the left and
started her jab with the recovery. In both trials the strike landed
on tick 2. Playback of the recovery stopped on the same tick. Alice
did not cross a portal. Bob did not rise. Neither reached support
within 120 ticks with only right input after the first press.

## One ranged press

I ran a separate challenge in `switch_lab` for each character and
grant set. Scout started at x = 550. Each resident started on the
left. I held the projectile button from tick 18 through 20 and
released on 21. Each sample lasted 125 ticks. I ran each case
with the resident grants and with a shield added.

Before `fe904a743f`, all eight trials at 280 and 360 px recorded
one point of projectile damage to the resident. After the change
the trials gave these results.

| Fighter and distance | Resident grants | With shield |
|---|---|---|
| Alice 280 | Hit on 47 | Hit on 47 |
| Bob 280 | Dodge on 47. No damage on 49. His aerial dealt 6 on 94. | Guard from 47 for 10 ticks. No damage. |
| Alice 360 | Dodge on 49. No damage on 52. | Guard from 49 for 5 ticks. Hit on 56. |
| Bob 360 | Hit on 60 | Hit on 60 |

In the 160 px trial from either side, the change did not alter the
reported actions or damage. Do not use the right starts at 280 and
360 px. Those bodies went out of the world. The 150 ms prediction
uses constant velocity and the shot center. It ignores friendly
fire. It cannot predict a bounce or a change of direction.

## Keyboard and pad timing

A temporary test used the host input maps at 60 updates per second.
I swapped the two characters between the keyboard and pad seats in
Smash. I started Ambition as each character and repeated the sequence
on each device. The pad and key events were synthetic. I read the
ground state, velocity, facing and move instance after each update.

I pressed right on 2 and released on 7. The pad used 45% travel.
After ten updates the change was 1.8 to 4 px in Smash. The first
keyboard seat was still landing when the sequence started. In
Ambition the keyboard gave 18.6 px and the pad gave 7.3 px for both
characters. I held full left on 26, reversed on 40 and released
on 47. Both Smash fighters faced right on 43 and still moved left
on release. In Ambition both turned on 40 and moved right on 41.

I pressed jump on 70, released on 72 and pressed attack on 80,
131 and 139. I held each attack for two updates. The keyboard
used Z and X. The pad used East and South in Smash and South and
West in Ambition. The results below agreed across both devices.

| Game and body | Leaves ground | Aerial starts | Ground contact | Aerial playback ends | Jab starts | Next playback from press on 139 |
|---|---:|---:|---:|---:|---:|---:|
| Smash Alice | 72 | 80 | 105 | 105 | 131 | 148 |
| Smash Bob | 72 | 80 | 102 | 102 | 131 | 148 |
| Ambition Alice | 70 | 80 | 90 | 99 | 131 | 145 |
| Ambition Bob | 70 | 80 | 90 | 102 | 131 | 148 |

Alice played `entropy_pool` and `challenge`. Bob played
`loose_bearing` and `tap_test`. The second jab had a new move
instance in every trial. These ticks describe playback. The end
of playback does not prove that a new attack is legal on that tick.

## Tether throws

I used the Medium stage in `moveset_render` with Projectile Polygon
and a guard from ticks 4 to 40. The target offset was (82, 1.55)
for Alice and (82, -1) for Bob. I pressed attack with a direction
on tick 39. In both cases, back gave the forward clip and 8 damage.
After `0a24290aa9`, back gave the back clip and 9 damage in both
directions. The target stayed 36 px ahead until release.

At `d907d3554f` I repeated the left-facing back throw on both
targets. Alice landed to the right with 21 px between centers.
Bob landed with 38 px. Facing right, Bob had 6 px of separation
on tick 84 with the shallow angle and 38 px with the higher angle.
The input stayed down after release. The captor took a step.

In the four clean views the cast played at 0 and the catch at 8.
The throw sound played at 50 for forward and up, at 51 for back
and down. Forward sent Alice ahead for 8 damage. Up sent Bob
straight up for 8. Down bounced Alice up and ahead for 7. Back
sent Bob over the shoulder for 9. These are single exchanges.

## Two threats

In a temporary `switch_lab` test I challenged both residents with
one raptor. I made both raptors hostile on tick 1. I removed the
challenger on 120. The second raptor had a passive controller in
one run and its normal controller in the other.

When both observers stood on the left, both chose the second
raptor. With one observer on each side, Alice chose the second
raptor and Bob chose the challenger. Bob changed to the second
on 141. This pattern held for both controllers. The primary
body took no damage. There was no sustained attack to interrupt.

## Attack on a companion

I used the same room with one observer. I placed a passive companion
at x = 579, the observer at 450, a passive hostile at 377 and the
primary attacker at 550. Contact moved the actors apart. The
observer had a grudge against the attacker. I compared no attack
with a press every 42 ticks from tick 4. I recorded the choice in
the delayed view each tick. The policy can make decisions less often.

The first hit came on tick 6. Alice first selected the attacker
on 20 with the press and on 34 without it. Bob did so on 23
and 56. In the attack trial Alice saw startup on 20, neutral
on 23 and startup again on 24. Her choice changed each time.
After `d099726e79`, the same attack stayed visible. Alice chose
the attacker from 20 through 48. Her side special started on
40 and hit the passive hostile. Bob changed back to the passive
hostile on 35 and selected the attacker again on 62.

Neither observer interrupted the attacker in this repeat. In 150
ticks the passive companion lost 5 health with Alice and 4 with
Bob. This trial checks delayed recognition and distinguishes it
from a successful intervention.

## Spacing and rescue

I repeated the press trial at four initial center distances. The
passive hostile started to the left of the observer at 73% of
that distance. At x = 550 the attacker and the companion straddled
the breakable wall at 560. The attacker took damage from Alice
at 78 px on tick 92 and from Bob at 125 px on tick 62. At 100 px
Alice started `key_exchange` facing right on 40. Her center moved
from 457 to 445 on 48. The left hostile lost 10 health. The trace
does not attribute the change of direction to a collision.

I moved the whole group 140 px left to put the attacker and the
companion on the same side of the wall. Each row shows the first
tick the attacker took damage and the health the companion lost
in 150 ticks.

| Initial distance | Alice hit | Companion loss | Bob hit | Companion loss |
|---|---|---:|---|---:|
| 60 px | None | 4 | None | 4 |
| 78 px | 92, Key Exchange | 3 | 111, Loose Bearing | 4 |
| 100 px | 140, Key Exchange | 3 | None | 4 |
| 125 px | 48, dash attack | 4 | 63, Piston Charge | 4 |

Alice saw the attack on 20 and Bob on 23. At 78 px Alice had
already selected the other target when the hit landed. At 125 px
her dash hit on the same tick as the second hit on the companion.
Do not count each contact as a rescue. These are individual runs.

## Strike timing during a rescue

I repeated the eight open floor runs above after `f6f46efeea`
and `8fc66f1e25`. I used the same 150 ticks and the same four
presses. The columns give the first hit on the attacker and
the total health that the companion lost.

| Initial distance | Alice hit | Companion loss | Bob hit | Companion loss |
|---|---|---:|---|---:|
| 60 px | 117, Key Exchange | 4 | 118, Piston Charge | 4 |
| 78 px | 92, Key Exchange | 3 | 72, Piston Charge | 4 |
| 100 px | 54, Key Exchange | 4 | 65, Piston Charge | 4 |
| 125 px | 48, dash attack | 4 | 70, Piston Charge | 4 |

I also tried the change to target selection alone. It kept the
attacker in focus during recovery. Alice started Key Exchange on
40 from the 100 px start. Her velocity was +640 px/s on 47.
The AI pressed dodge on 48. Her velocity became −707 px/s. Her
body and move still faced right. The AI saw its own phase as
neutral. The passive hostile took 10 damage.

With the strike clock and the change to burst selection, the
same move kept +629 px/s on 48. The attacker took 10 damage
on 54. The passive hostile took none in that exchange.

The attacker took damage in eight runs. It had taken damage in
five before the changes. The companion lost 31 health across
the eight runs. It had lost 30. The attacker stayed within
0.05 px of x = 410 in both sets. These runs show an improvement
in contact. They do not show an improvement in protection or
an escape by displacement.

## Lift from the floor

In the 100 px run, Key Exchange gave the attacker a velocity of
(194.5, −73.7) px/s on 54. Hitstop kept that velocity through 63.
On 64 the body rose but lost all side speed. The movement test
reproduced this loss with a rising launch from rest on a floor.

At `ba3f2efaf4` I repeated the eight trials. On 64 the attacker
moved from x = 410 to 413.24 and kept the side speed. It landed
at 419.73 on 66. In Bob's 100 px run the attacker landed at
424.26 on 78. Both fighters hit the attacker in all four runs.
Alice also connected with Collision Dive on 127 from the 125 px
start. Losses for the companions stayed the same in each run.
The attacks moved the opponent but left it close to the companion.

## Observed reach

I repeated the eight runs at `c3125fe907`. On tick 30 of the 60 px
run, Alice saw 94.06 px of reach for Blade Rise. The move box had
given her 48 px. The new value uses the sprite strike at the size
of the attacker. Bob changed targets later in the fight at 78 and
100 px. First contact and companion loss stayed the same in each
run. The companions lost 31 health in total.

In a separate trial I increased the value of a grab and a safe
approach during an attack on an ally. At 60 px Bob caught the idle
opponent. Total loss stayed at 31. I discarded the change.

## Rescue near a hazard

At `c3125fe907` I put the helper at x = 310, the attacker at 410,
the companion at 468 and the idle hostile at 237 in `switch_lab`.
The attacker faced right. I used the four attack presses and 150 ticks
from the spacing trial. For the passive control I omitted the challenge.
The attacker had 60 health. In the finish trial I applied 59 damage
before the first press. In a separate trial I added a 4 × 28 px hazard
at y = 315. I measured clearance from the right edge of the attacker.

The table gives hits on the companion and the tick of the attacker's
death. I read the hits from `ResolvedBodyHit` and the cause and tick
of death from `ActorDiedMessage`.

| Condition | Alice helps | Bob helps |
|---|---|---|
| Passive, clear floor | 3 | 4 |
| Active, clear floor | 4 | 4 |
| Active, one health | 2, melee on 54 | 2, melee on 65 |
| Passive, 5 px clearance | 3 | 4 |
| Active, 5 px clearance | 3, hazard on 113 | 3, hazard on 130 |
| Active, 18 px clearance | 4 | 4 |
| Initial overlap of 6 px | 0, hazard on 0 | 0, hazard on 0 |

Alice hit on 54 with Key Exchange. Bob hit on 65 with Piston Charge.
The strike times stayed the same across the active trials with an
initial gap. At 5 px the attacker still hit the companion on 90.
The hazard killed the attacker at x = 419.73 with Alice and 424.27
with Bob. A hit can give temporary protection against a hazard.
Immediate contact with terrain is insufficient to predict defeat.

At 5 px Bob prevented one hit relative to his passive control.
Alice broke even. On clear floor Alice pushed the attacker far
enough to hit both residents on 132. These are single runs.
The results do not show that either fighter aimed for the hazard.

## Throws near an ally

In `switch_lab` a challenger at x = 410 held guard. I gave the
challenger shield for this trial. Each resident started 36 px
away, on the left or right. The passive partner stood 65 px ahead,
65 px behind or 180 px ahead of the resident. An idle hostile
stood at 160. The resident used the survey grants and the normal
challenge response. I did not supply grab, pummel or throw input.

In the first 12 runs each resident started a grab. Neither reached
a pummel or a throw. Capture acquisition discarded the personal
grudge that let a strike hit the challenger. At `189ea49cd8` I
repeated all 12 runs. The first grab, pummel and throw started on
31, 49 and 59 for Alice and 44, 68 and 85 for Bob. Both facings
gave the same choices. Damage includes the pummel and stops at
release.

| Partner | First throw | Alice damage | Bob damage |
|---|---|---:|---:|
| 65 px ahead | Back | 11 | 16 |
| 65 px behind | Forward | 10 | 15 |
| 180 px ahead | Down | 8 | 13 |

These runs check choice and execution against guard. The partner
stood still. The challenger did not try to escape or attack again.

## Alice back throw

I used the Medium stage inspector. Alice stood 33 px from the
other body. The vertical offset was 0 for Alice and −2.5 px for
Bob. I asked for guard on 4 through 40 and a back attack on 39.
The stick stayed down through release. The table gives the distance
between body centers along the floor on tick 98. The throw did
8 damage each time.

| Local direction | Alice | Bob |
|---|---:|---:|
| (−1, −0.28) | 3.5 px | 12.5 px |
| (−1, −0.82) | 15.5 px | 19.9 px |
| (−1, −1.10) | 16.6 px | 28.7 px |

In the room trial with the partner 65 px ahead, I measured from
the partner's start to the challenger on tick 85. The gaps were
84.9, 97.0 and 94.8 px in the same order on both sides. I kept
the higher arc in `e93fca09a9` for the separation against Bob.
The higher arc also gives the target more time in the air.

## Struggle during grab recovery

In a hosted Smash round I put a level 5 fighter opposite a
guarding Alice on the main platform. I started Projectile Polygon
72 px away and the others 34 px away. Alice pressed attack on
the first tick after the catch and then every 10 or 6 ticks.
The control had no attack input. I read the capture relation and
damage at release. A throw can start and fail to hit.

| Fighter | Catch tick | First pummel start before and after | Damage at 6 presses/s before and after | Damage at 10 presses/s before and after |
|---|---:|---:|---:|---:|
| Bob | 52 | 82 to 55 | 0 to 13 | 0 to 5 |
| Projectile Polygon | 140 | After the sample to 149 | 0 to 11 | 0 to 4 |
| Pugnacious Polygon, collar | 53 | 81 to 56 | 4 to 12 | 0 to 12 |

The first pummel column uses the control. The first sample ended
at tick 174. The repeat allowed 260 ticks. Alice as the attacker
chose other moves. After the change each control and the slower
struggle took a pummel and a throw. At the faster rate Bob and
Projectile Polygon lost the captive after the pummel. The tether
pulled for nine ticks. The pummel hit on 152. The down throw
started on 158. At tick 165 the fast escape prevented the throw
damage. The collar beat both rates in this sample. Check the
approach and the miss when judging the cost of the collar.

## A partner crosses the grip

I repeated the shield challenge at 36 px on both sides in
`switch_lab`. The partner started 65 px ahead of the resident.
On tick 20 I set a patrol toward the resident at 90 or 155 px/s.
The table gives the partner position relative to the resident
along the facing axis. Positive values are in front. The two
orientations gave the same choices and timing.

| Captor | Patrol | Catch | Throw start | Partner at start | Release | Partner at release |
|---|---|---:|---|---:|---:|---:|
| Alice | Walk | 34 | Back on 48 | +28.7 | 56 | +23.4 |
| Alice | Run | 34 | Up on 48 | +9.0 | 55 | −2.6 |
| Bob | Walk | 49 | Up on 70 | −4.3 | 79 | −11.1 |
| Bob | Run | 49 | Forward on 70 | −47.8 | 79 | −64.4 |

When only the center set the side, Alice threw back toward
the runner. The runner was 5 px behind her at release. With
body widths in the comparison, Alice and Bob threw up during
a crossing. I also repeated the walk with an attack press every
six ticks during the hold. A raptor 70 px behind the resident
started to fight on tick 28. On tick 56 Alice completed the
throw and took a hit. Bob lost his grip before dealing damage
on both sides. A faster grip still permits an interruption.

## Closing on a shield

In Smash, level 5 Alice faced an Alice who held guard from the
first tick. I used the same platform and initial facing as in the
struggle trial. The first aerial used a sighting from before I
moved the bodies. Compare the decisions after landing. Each row
is one starting position with the same seed.

At 46 px the first aerial left 73 px between centers. The first
four sweeps hit guard on ticks 46, 76, 107 and 142. The guard had
spent 46.5 points when an aerial hit the defender on tick 183.
In the repeat the first two sweeps hit guard. Alice then walked
into range. The gap was 44 px when she started the grab.

| Initial gap | Grab | Start | Catch | First pummel hit | Down throw hit |
|---|---|---:|---:|---:|---:|
| 26 | Standing | 118 | 123 | 130 | 144 |
| 34 | Running | 108 | 116 | 123 | 137 |
| 38 | Running | 53 | 61 | 68 | 82 |
| 46 | Standing | 118 | 123 | 130 | 144 |
| 56 | Standing | 48 | 53 | 60 | 74 |

At 46 px the pummel and throw did 8 damage against six and ten
attack presses per second. At 15 and 20 presses per second the
defender escaped with 3 damage. I also released guard and pressed
attack every 26 ticks from the release. With release on tick 61
or 85 the first counter hit on tick 74 or 98, as before. Release
on tick 101 or 107 stopped the catch. These are input samples.
They do not establish a player reaction time or a win rate.

## Attack queued before the catch

I repeated the 46 px guard trial. The defender released guard
and pressed attack on tick 121. The guard release and the attack
buffer each had 0.167 s left. Alice caught the defender on tick
123. The guard release kept the press until the lock ended.
At `e12fccad0d` the jab started on tick 132 during the hold.
It hit Alice for 3 damage and ended the capture on tick 134.
The defender made no other press during that hold.

With move starts subject to the control hold, the buffer had
0.150 s left on tick 132. It expired before the throw on tick
144. No jab started in the hold. Starting the counter on tick
113 or 117 also gave no hit in the hold. Starting on tick 107
still hit Alice on tick 120 and stopped the catch. The defender
could still make a new press after the release.

## Tether through a group

In a hosted Smash round I placed Bob 65 px ahead of Projectile
Polygon and Alice 120 px ahead. All three stood on the same
platform. I stopped the two CPU controllers and pressed grab on
tick 4. I changed Bob's team and repeated both ways. I read the
endpoint from the animation facts and the hold from the captive.

| Bob's team | Aim on ticks 4 to 11 | Catch on tick 12 | Position on tick 21 |
|---|---:|---|---|
| Projectile Polygon | 120 px | Alice | Alice at 36 px, Bob at 65 px |
| Alice | 65 px | Bob | Bob at 36 px, Alice at 120 px |

Both facings gave the same result. The endpoint is the aim of
the cast. The renderer moves the claw from the wrist toward that
point as the cast advances. The first frame of the pull started
at the same endpoint. The line ended at the grip on tick 21.
This trial measured body positions and animation state. It did
not measure how well a player could see the claw behind a crowd.

## Claw visibility in a group

I repeated the team change with the Medium preset. I put Bob
65 px ahead of Projectile Polygon and Alice 120 px ahead.
Both stood still. I pressed grab on tick 0 and selected a back
throw on tick 19. I compared 32 frames for each team at the
stage camera distance and in a close view.

The claw caught Alice on tick 8 when Bob was an ally. On tick
14 Bob covered almost all of Alice. Her name and the tip of a
boot were visible. With the new draw order I could see her
face, coat and boots as she passed Bob. The claw stayed in
front of her. When Bob was an opponent, I could see him in
front of Projectile Polygon at the grip.

The comparison used the sound requests from the frames at game
speed. The slow replay was silent. This check did not include
the full sound mix or a physical controller.

## Bob under pressure on clear floor

I started a new 60 Hz session in `switch_lab` for each input.
I placed the player at x = 420 and Bob at 370 or 470. I gave
the player dodge and removed dash for the comparison. I checked
the position and evasion state after each press. I challenged
Bob with his resident abilities and pressed attack on tick 20.
The blade hit Bob on tick 22. I recorded 131 ticks per run.

Before the change, Bob rolled through the player on ticks 42
to 54 and started a grab on 59. A second blade press on 56 missed
unless the player turned on 55. After a turn, the blade hit Bob
on 58. A turn on 59 and a press on 60 interrupted the grab on 62.

When the player rolled through Bob on 56, the grab missed. Bob
started a wrench swing on 94 and chose a short hop on 97 during
startup. On 100 his center was 41 px above the player. With
the jump removed he stayed on the floor but still missed. The
attack press increased the gap from 68 to 75 px by tick 100.

With the recoil forecast and the check for an expired strike,
Bob kept his first reply on the ground. He no longer rolled on
42. The same player inputs then gave different results.

| Bob starts | Player action | Result |
|---|---|---|
| Left | Wait | The slam on 39 missed. Bob started the rivet gun on 113. |
| Left | Attack again on 56 | The blade hit on 58. Bob hit back with the charge on 129. |
| Left | Roll on 56 and dodge again on 92 or 100 | Both presses started evasion. Bob pursued and started the rivet gun on 113. |
| Right | Wait or try to dodge on 56 | The charge hit on 49 for 12. The late press gave no evade on 56. |
| Right | Roll left on 43 | The charge missed. Bob rolled on 67 and started the rivet gun on 93. |

The stage limits affected the risk score for the charge. These
runs show replies in one room. They do not measure a hit rate.

## Wrench contact on the floor

I used the Medium software renderer at `2fbcdf619e` with the move
data before and after `1ddfe76f69`. I gave Bob a down special against
Scout. The view width was 320 px. The target offset on the vertical
axis was 3.305 px. The inspector selected `bulkhead_drop`.

At horizontal offsets of 45, 60 and 65 px, all 26 combat observations
per trial were the same before and after the change. The strike was
active on ticks 10 to 15. Scout took 12 damage at 45 and 60 px.
The strike missed at 65 px. At tick 10 the strike ended at x = 279.34.
The nearest edge of the published hurt box was at x = 280.28. The
collision box extended to x = 273.97. The new stroke also missed at
63 and 64 px. With Bob facing left at 45 px, Scout took 12 damage.

The old move requested a shock wave and a landing puff on tick 10.
Both supplied sound on a miss. The new move requested a heavy swing on
5 and a brass spark at the wrench on 10. A hit added one metal gong.

At 45 px Scout started above the floor and landed on tick 6. A shield
input from tick 0 or 4 started an air dodge. The shield was visible
on 10 but the body still had protection from the dodge. The damage
resolver reported `Ignored`. With shield input from tick 8 it reported
`Blocked` on 10. The block added one `world.rock.hit` and no gong.
These are requests before the audio mix. The room trial with an
attacking player can have a different hurt box.

## Aim during blade rise

I repeated the clear floor trial in `switch_lab` with a new 60 Hz
session for each run. I used the resident profile after a challenge.
I sent attack on 20 and 56. The player started at x = 420 and had
dodge and shield. I removed dash. Each run lasted 131 ticks.

With Bob at x = 370, the first attack hit on 22. Bob started
`bulkhead_drop` on 39. From tick 49 through 54 the right edge of
the strike was at x = 410.68. The movement box started at 404.97.
The published hurt box started at 411.28. The strike missed for
its full active interval. The second blade hit on 58.

I compared the first move before and after `74e4d1be75`. The
distance in the table is positive if the resident started to the
left of the player. The ticks in parentheses give first damage
from that move to the player.

| Resident | Distance in px | Before | After |
|---|---|---|---|
| Bob | 50, 55 | Bulkhead Drop missed | Piston Charge (49) |
| Bob | −50 | Piston Charge (49) | Piston Charge (49) |
| Bob | 46 | Grab and pummel (55) | Grab and pummel (55) |
| Bob | 72 | Piston Charge (51) | Piston Charge (51) |
| Alice | 46, 50, −50 | Challenge missed | Key Exchange (46) |
| Alice | 55 | Key Exchange (46) | Key Exchange (46) |
| Alice | 72 | Key Exchange (48) | Key Exchange (48) |

I replaced the second attack with a dodge on 43 at 50 px on each
side. The player evaded each lunge and took no damage in all four
runs. With shield held from 0 through 119 and one attack input on
20, both residents chose grab from each side. Alice started on 31
and Bob on 39. Each used a pummel and a down throw.

These are replies to one repeated input. Alice used the same opening
at all five positions against the blade. The trial does not show how
often she repeats it against a moving opponent. A single envelope
can still include empty space between two hurt regions.

## Retreat before the grab

I repeated the Alice trial from x = 370. I moved the player to
the right until tick 34 and pressed attack on 20. Only the first
tick of movement changed.

| Movement starts | First move from Alice | Result |
|---|---|---|
| 0 or 5 | One Time Pad on 55 | Hit on 68 or 70 |
| 11 or 15 | Grab on 31 | Miss |
| 20 | Grab on 31 | Pummel hit on 42 |
| 25 | Key Exchange on 38 | Hit on 48 |

On the tick 11 run, Alice was at x = 370 and the player at 509.7
when the grab started. In the tick 20 run the player was at 421.4.
The movement input also affected the player attack. The tick 11
run used blade rise. The tick 20 run used a forward smash. Do not
infer a reaction threshold from this comparison.

## Claw position during the pull

I compared the Medium group trial before and after `7b9ae2ace1`.
The old tooth tips stopped at the captive's center. The gap was
visible as Alice passed Bob. During the pull, the renderer now puts
the center of the jaws at the capture point. The wrist stays fixed
to the gauntlet.

I compared 32 frames per team at each of two camera distances.
The 128 pairs had equal combat observations. The same fighter was
caught on tick 8 in each pair of runs. The sound requests were
equal. The comparison used the isolated cues at game speed.

## Tether in the void

I ran Magical Void Ledges at 60 Hz. I placed Scout on the floor
near the Void Projectile Polygon at x = 4100. Tick 0 follows the
first room step. With the old ability list the enemy opened with
a boomerang at 100 px. With Grab in the list (`20c43bd11d`), the opening depended
on distance.

| Gap in px | First move | Result |
|---|---|---|
| 42 | Down tilt | No catch in 240 ticks |
| 100, either side | Tether | Catch on 54. The gap closed to 36 px by 63. |
| 190 | Charge shot | Dash grab on 99. Catch on 106. |
| 280 | Charge shot | Two dash grabs missed. |

A shield on the left did not stop the catch. On the right a jump
or a dodge on tick 49 avoided it. The miss requested the spool cue.
The catch also requested the grip cue on 54. A pummel requested a
light impact on 66. The down throw requested a heavy swing on 79.

I compared 44 Medium frames from tick 47 with the same camera at
(4150, 500). Scout hid the jaws on contact. In `34d210a1a8` the
jaws stay visible as they close and pull Scout to the caster.

I set Scout's health on tick 40. Before `39f8c7aebf` both lethal
moves left Scout at zero health through the end of the trial.
The lethal pummel also kept the hold. The control shot killed
Scout on 111 and Scout returned on 174.

| Health | Result after repair | Return at full health |
|---|---|---|
| 1 | Pummel killed Scout and ended the hold on 67. | 130 |
| 2 | Pummel left one point. Up throw released on 78 and killed on 79. | 142 |
| 60 | Pummel on 67 and down throw on 80 each took one point. | No death |

In a separate trial I gave Scout a hold on the enemy. I sent a
pummel request for 100 damage. A scene limit kept one of seven
health points. After I removed the limit, the next pummel killed
the enemy and ended the hold. This trial checks damage reception.
It does not test a player input.

### Tether timing and the first shot

At 100 px I tried a jump and a dodge in separate runs. Either
input on tick 53 or 54 stopped the first catch. On 55 both inputs
came too late. The first sound was on 49. These trials establish
the input order. They do not show that a person can read the cast
in time.

At 160 px the standing grab still caught Scout. At 170, 180, 190,
200 and 220 px the enemy opened with a shot. The first dash grab
started at a gap of 133 to 169 px. It caught Scout before the
shot did any damage.

At 240, 260 and 280 px the shot hit first. The first dash grab
then started at a gap of 230, 245 and 248 px. All three missed.
At 240 px Scout was still in the air when the grab started.
At 300 px the enemy fired twice and did not try a grab in 240
ticks. These are the positions of the bodies at the start of
the move. The trial did not record the brain's delayed sighting.

## Throws through guard in both directions

I used the Medium stage renderer from the claw alignment trial.
The target held guard from tick 4 to 40. I used the [same offsets](#tether-throws)
and pressed attack with a direction on 39. I recorded every tick
through 95. I repeated each throw facing left and right.

In all eight runs the target had guard on at the catch on tick 8.
The hold kept the target 36 px ahead on the last tick before
release. Each pair gave the same clip, damage and landing relative
to the caster. The landing is the first grounded sample after
release. The distance is between body centers on the horizontal axis.

| Clip | Target | Damage | Release tick | Landing tick | Landing position |
|---|---|---|---|---|---|
| Forward | Alice | 8 | 45 | 56 | 67.8 px ahead |
| Back | Bob | 9 | 46 | 78 | 28 px behind |
| Up | Bob | 8 | 45 | 88 | 36 px ahead |
| Down | Alice | 7 | 46 | 69 | 57.7 px ahead |

Each run requested the spool on tick 0, the grip on 8 and one
heavy swing at release. The paired video uses one set of these
cues at game speed. It excludes the music and room mix.

## A shot before a dash grab

I repeated the Void room trial at 60 Hz. I placed Scout on
each side of Projectile Polygon. I recorded the last sighting,
the attack phase, the control request and the actual gap.

At 280 px to the right, a shot hit Scout on tick 99. On
tick 117 the enemy still saw a stationary Scout 195 px away.
The gap after the step was 252 px. The grab on 118 missed.
The last sighting also showed a shot that would cross Scout.
With `8996687b6d` the enemy waited for a new sighting and fired
again on 133. At 220 px a high shot crossed above Scout.
The enemy still used the dash grab on 103 and caught on 110.

At 240 px the enemy started a dash grab on 184. It saw
its own state as neutral and jumped on 187. With `850b44cba3`
it stayed on the ground and caught Scout on 191. At 260 px
the first grab still missed. One sample showed neither the shot
nor the reaction. The second grab caught on 225.

| Initial gap | Scout to the right | Scout to the left |
|---|---|---|
| 100 px with guard | Catch on 54 | Catch on 54 |
| 240 px with guard | Catch on 66 | Catch on 66 |
| 240 px without guard | Catch on 191 | Two shots, no catch |
| 260 px without guard | Catch on 225 | Two shots, no catch |
| 280 px without guard | Two shots, no catch | Two shots, no catch |

These are room positions. They do not give the two fighters
equal space on each side. A catch does not guarantee a throw.

## A launch between the decision and the press

I repeated the Void trial at 60 Hz after the fighter started
to check the selected grab at the time of the press. The fighter
kept its normal observation delay.

At 260 px the enemy queued a dash grab on tick 117. On 118
the delayed view showed Scout moving away at 306 px/s. The
enemy dropped the press and fired again on 134. At 240 ticks
Scout had taken one damage instead of two. The second shot
hit on 244 and the third on 380. Scout took seven damage in
480 ticks. At 280 px the enemy caught Scout on 364, used a
pummel and threw up. Scout took ten damage in 480 ticks.
Neither run gives a hit rate.

At 100, 190, 220 and 240 px to the right the first catches
were still on ticks 54, 106, 110 and 191. With guard on,
Scout was caught on 54 at 100 px and on 66 at 240 px from
either side. I excluded a run that changed sessions during
content reload and repeated it from the start.

## Alice in the throwing lane

The raid fixture can request rest before the wake scene ends.
The wake scene then sent Alice into the workshop. The room was
empty when the night scene checked for her. She arrived during
the raid. With a skip the bomb hit Alice on the third sample
of flight. The item contact record named Alice at x = 1173 px.
Garrett stood at x = 1058 px. His health stayed at eight.
The same contact occurred with and without rollback.

With the rest check on the wake scene, Alice stayed away in
the early rest trial. The bomb crossed the lane. Garrett had
five health at release and one after the blast. In a second
trial I let Alice arrive before requesting rest. She left the
workshop on foot before the raid. I used the same skipped
scene for this trial with rollback off.
The wound and departure checks passed. The last check requires
a rewind. I repeated the full visit with rollback on. Alice
left before the raid. The wound, departure and rewind checks
all passed.

## Direction after the first hit

I repeated the 150 tick rescue with Scout at x = 410 and the
companion at 468. The helper started at 310. I put the idle
enemy at 237. Scout tried Blade Rise on ticks 4, 46, 88 and 130.
On clear ground Bob hit Scout on tick 65. On tick 81 Bob saw
recovery and rolled away. He hit the idle enemy on tick 112.
Alice took hits on ticks 6, 48, 90 and 132.

With the change in `0cdce52597`, Bob rolled past Scout and
hit Scout from the right on tick 125. Scout moved from 424 to
408. Alice was at 513. The last hit still reached her on tick
144. The same sequence occurred with spikes 18 px away. At
5 px the spikes killed Scout on tick 124. Alice took three
hits. She took four in each passive control. With Alice as
helper, Bob took three hits in all six trials. At 5 px Scout
died on tick 113.

I moved the helper to 510 and the idle enemy to 583. The helper
now faced left. Scout could hit both residents on the first
swing. No hazard killed Scout. With all three floor layouts Bob
took three hits and Alice took four. Bob delayed the fourth hit
on Alice from tick 132 in the passive control to tick 147.

## Dash and roll contact

I used the Medium renderer at 60 ticks per second. Alice started
35 px to the left of Bob. Bob stood still. I changed the stick
direction every seven ticks for four intervals. Then I held
right for 20 ticks, released for six and rolled right on tick 54.
Both builds read the same match data with full resistance.

| Movement | Crossings before the roll | First 48 pictures |
| --- | --- | --- |
| Previous | 5 on ticks 5, 8, 19, 22 and 33 | 8 landing, 6 walk, 28 turn and 6 run |
| With `726f03f619` and `e9bef463b0` | 0 | 48 run with all eight frames |

The minimum distance between centers before the roll was 22.4 px
in the repeat. This was the sum of the two half widths. At both
35 and 78 px of initial separation the roll took Alice past Bob
on tick 56. I checked the row and cell that the renderer drew.
A request for the run row alone did not prove that it appeared.

I also watched two level eight CPUs for 1100 host updates. In
the repeat each change of sides included a roll or an airborne
fighter. In a separate 330 frame recording Alice still turned
in place and during braking. Neither sample sets a rate for the
cast. A 48 frame trial for each moving neutral special showed
the tool or pole above the moving legs.

## Sound and speech

I recorded 330 frames at Medium with Alice and Bob under level
eight CPU control. At tick 82 the two sides of Alice's down smash
each requested the phase ripple sound. With `ec30b7b7fa` the
request count fell from 32 to 31. All other cue names, ticks and
their order matched. Frame 87 still showed both ripples. With
`8aefb31bc2` Alice said “Too close!” in place of “Ow! What are
you doing?”

I mixed the requested cues at 60 ticks per second for review.
This isolated mix omits music, position gain and playback variation.
It cannot establish the balance of the live game.

## Approach during a rescue

I repeated the 150 tick trial with each helper on each side.
I kept the clear floor and the two spike positions. The table
shows contact ticks on clear ground. The reference is the
[previous trial](#direction-after-the-first-hit).

| Helper and start | Hits on Scout before | Hits on Scout after | Hits on companion before / after | Hits on helper before / after |
| --- | --- | --- | --- | --- |
| Alice at 310 | 54, 120 | 48, 113 | 3 / 3 | 0 / 1 |
| Bob at 310 | 65, 125 | 55 | 4 / 4 | 0 / 1 |
| Alice at 510 | 91 | 91 | 3 / 3 | 4 / 4 |
| Bob at 510 | 129 | 129 | 4 / 4 | 3 / 3 |

Bob chose to approach but stopped at x = 314.5. He tried to
prepare Piston Charge three times before the first permitted
press. With `87f539f4cb` he kept moving and used the dash attack.
Alice hit Scout on the same tick that Scout hit Bob.
With `0b6abca2e7` Alice continued the lunge on tick 63. She
stayed on Scout and took the swing on tick 132 herself.

Bob had no spot dodge. On tick 106 a neutral press rolled
left with his facing. I tried a roll away from the attack.
From the right start Bob then missed his only counter. In
`8066489a6b` he aimed through the attack. His input and travel
both went left on tick 106 from the left start. From the right
start he hit Scout on tick 129 again.

Spikes at 18 px gave the clear floor result. With spikes at
5 px and the helper at 310, Scout died on tick 107 with Alice
and 114 with Bob. Both companions took three hits. From 510
the spikes did not kill Scout. Earlier contact alone did not
reduce companion loss. Check the risk to both residents.

In three separate Void trials, Scout held a shield. At offsets
of 260, 100 and −240 px the first tether caught Scout on ticks
66, 56 and 60. Each trial included a pummel and a throw. I also
ran the four workshop raid tests and the check that the raiders
wait for the last line. All five passed.

## Bob's dash attack and the next opening

I repeated the rescue at 60 Hz for 150 ticks. The helper started
at x = 310 or 510. Scout stood at 410 and the companion at 468.
Scout pressed attack every 42 ticks from tick 4.

Bob hit on tick 55 from the left. He slid past Scout during
recovery and took the next swing. In `9be18044bb` he stops at
the end of the active interval. With this change alone he tried
Shim on tick 100. Scout still had 0.217 s of protection.

In `ddaaf8ae29` the fighter allows for the age of the observation
and the time to contact. Bob caught Scout on tick 100. He hit
with a pummel on 112, a down throw on 132 and Shim on 147.

| Floor | Hits on Alice before and after | Hits on Bob before and after |
|---|---|---|
| Clear or spikes at 18 px | 4 → 3 | 1 → 0 |
| Spikes at 5 px | 3 → 3 | 1 → 0 |

Scout died on tick 114 near the spikes at 5 px. From the right
Alice still took four hits and Bob took three on each floor.
With Alice as helper the number of hits on each resident stayed
the same. Alice got one more hit on Scout from the right.

In the Medium moveset render Alice stood 72 px away. The
wrench hit on tick 5 in both runs. Bob stopped at x = 358.1
instead of 408.4. The swing started on tick 1. A metal sound
replaced the common hit sound on tick 5. At 170 px only the
swing played. I checked the cue requests and sampled frames.
The comparison clip uses the isolated sounds at their request
times. It does not measure the game mix.

**Scout's reply.** I omitted the third attack on tick 88.
With no reply Bob caught Scout on 97. A jump or a dash on 94
avoided the catch. A jump on 99 gave escape credit. Blade Rise
on 94 let Bob catch Scout on 101.

I restored the attack on 88 and sent attack presses during the
hold at 6, 10 and 20 per second. Bob threw Scout in each trial.
At the highest rate the hold clock showed 0.517 s and the 11
presses gave 2.2 s of credit. The deadline was 4 s. This result
applies to the Ambition room. Smash uses a different deadline.

In the Void repeat against guard, the first tether caught
Scout on ticks 66, 56 and 60 at 260, 100 and −240 px.
At −240 px it took three catches to get a pummel and throw.

## Escape during the throw

I repeated the 60 Hz rescue from the left with Bob. I also
put Scout 260 px from Projectile Polygon in the Void. I gave
Scout a shield in the Void and held guard from tick 6. The
presses below start on the first input tick after a catch.
A delay of six ticks adds 0.10 s to that time.

In `51dac581d4` the flat hold lasts 1.5 s. A press still counts
for 0.2 s. The versus stage keeps 4 s. Smash keeps its damage
curve. A module that sets its own hold time keeps that time.

| Captor | Presses per second | Delay in ticks | First result after the pummel |
|---|---:|---:|---|
| Bob | 0 or 6 | 0 | Throw on 131 |
| Bob | 10 | 0 | Escape on 130 |
| Bob | 10 | 6 | Escape on 131 |
| Bob | 10 | 12 | Throw on 131 |
| Bob | 15 | 6 | Escape on 127 |
| Bob | 20 | 0 | Escape on 118 |
| Projectile Polygon | 0, 6 or 10 | 0 | Throw on 91 |
| Projectile Polygon | 15 | 0 | Escape on 87 |
| Projectile Polygon | 15 | 6 | Throw on 91 |
| Projectile Polygon | 20 | 0 | Escape on 84 |

Bob caught Scout on 100. The pummel hit on 112. With the
shorter deadline alone the throw sound still played on 131
after the escape on 130. With `016aa87b1b` the escape on 130
or 131 set both reaction poses and played one escape sound.
The next hit was Shim eight ticks later in both trials.

Projectile Polygon cast on 59, caught on 66 and hit on 79.
At 15 presses per second the throw started on 84. Scout broke
free on 87. A jump or dash on 88 changed Scout's position by
90. Without a struggle the heavy swing played on 91 and the
throw hit on 92. I used the two sets of sound requests and
the published bank for the comparison. The clip omits music
and spatial effects.

At 20 presses per second the escape came on the throw input
tick. Before `016aa87b1b` that input started a down tilt.
In the repeat the tilt did not start. With guard still up a
new grab on 87 caught Scout on 92. A jump on 85 or 89 or a
dash on 85 avoided the second grab. These scripted rates
do not show how quickly a player can react.
