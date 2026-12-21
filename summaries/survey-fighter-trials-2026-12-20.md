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
