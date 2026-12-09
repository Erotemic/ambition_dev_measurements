# GNU-ton Phase 2 and Scout sword strikes

## Setup

The baseline is `0d1b88baff94`. Use `fight_discovery --room gnu_ton_arena
--policy aggressor --aim-at-boss --use-rising-portals --seconds 65`.
The aggressor uses normal steering, jumps and dashes. The two baseline
seeds give the same actions because this policy has no random branch.
Use level 5 and 40 seconds for the single `smash_cpu_report match-report`
bouts.

The local game publication was missing members. These runs used the
isolated media selection from the persistent portal pass. The Scout trial
added only the regenerated Scout target to that selection. The captures
use Medium quality and have no audio. After an independent renderer merge,
the new Scout bundle passed its quality-variant check. Both bundles had
identical forward and back strike tracks.

## Arena

| Setup | First Phase 2 handoff | Shared control in Phase 2 | Scholar moves / casts / contacts | Time with no move or threat | Result |
|---|---:|---:|---:|---:|---|
| Baseline | 28.67 s | 7.01 s | 13 / 6 / 4 | 29.1 s | 5 hearts at 65 s |
| Early stomp and mounted buck rule | 16.05 s | 20.17 s | 17 / 5 / 4 | 26.1 s | Boss defeated at 63.7 s |
| Carried supports and nominal exit-height bias | 16.05 s | 26.98 s | 20 / 7 / 2 | 27.0 s | 8 hearts at 65 s |
| Carried supports, no height bias | 16.05 s | 28.33 s | 20 / 7 / 2 | 21.2 s | Boss defeated at 56.2 s |
| Floor visible during long falls | 16.05 s | 9.87 s | 13 / 1 / 3 | 24.4 s | 1 heart at 65 s |

The early stomp gives Scout access before detached fist pressure. At
17.73 s, GNU-ton's forward aerial hit. His low tilt hit at 18.17 s.
A second forward aerial and low tilt hit at 21.20 and 22.92 s in that
trial. Shared control continued when the fighters fell off the shoulders.
The giant advanced its own pattern and Enrage still ran.

The nominal exit-height bias encouraged repeated climbing casts. Removing
the bias did not change their count. The late decision trace showed
why the loop could continue. From about
`(1282, 373)`, the scholar's tactical view had three pieces of terrain.
The hall floor was below that view. A body that could fall to solid
ground chose `Recovery` and cast again. The terrain view now includes
support in the body's direct fall path. It keeps the same opponent
reaction delay.
In the floor-view trial, Phase 2 lasted 16.7 s. GNU-ton used the portal
once in neutral. The other starts were ordinary attacks. A second
forward aerial hit at 25.65 s, before the scripted recovery and
transition. Scout boarded again during Enrage at 36.98 and 49.22 s.
An experiment let shared control resume once GNU2 published its shoulders.
The full replay still had zero seconds of shared control during Enrage.
The experiment was removed. Check the escort's formation and the
scholar's scripted recovery before changing the phase gate again.

## Smash exchanges and sword poses

The initial temporal admission trial gave Alice and Fia 51 move starts
and 27 whiffs, compared with 69 and 44 in the baseline. In that trial,
Fia's first and second jabs made contact at action ticks 477 and 485.
Alice caught Fia with a grab from a 37 px centre gap at tick 577. The
pummel, up-throw, and Nonce Flick all followed with contact. The
Space and Punish trial on the same version cut the total starts to
32, with 24 whiffs. Alice took 6 damage and Fia took 70. Keep that
experimental policy off.

Scout and Goblin gave mixed results. The first temporal trial reduced
total whiffs from 38 to 24 with the old sheet. The trial with Scout's
pose tracks reduced total whiffs to 25, but Scout almost never chose
the directional aerials. Scout and Goblin took 8 and 128 damage in
that run, compared with 46 and 92 at baseline. The follow-up trial gives
quick swings some allowance for position error around each live region.
Scout and Goblin took 28 and 134 damage, with 29 total whiffs. Scout
still chose the neutral aerial over the directional cuts. Alice and Fia
repeated the 51 starts and 27 whiffs from the first trial.

The forward and back aerials each use 14 poses. The renderer reads the
sword from its posed hand and publishes local volumes and their combined
shape. Each move has two successive windows and the one-hit contact
ledger applies to both. In the repeated input takes, the forward cut
did 9 damage at `(36, -35)` and the back cut did 11 at `(-40, -46)`.
Both preserved their wrong-side misses. The previous back cut also
hit the target directly overhead at `(0, -90)`. The posed back cut
missed that target by 1.4 px horizontally. The up aerial retains that role.
A separate forward cut missed a lower opponent near `(18, -28)` by 2 px.
Review the jump-in height and expected coverage on a controller.

## Checks

- Smash app and integration tests passed (80 tests, six ignored).
- Fighter option tests passed (84 tests). Perception tests passed (44).
- The portal adapter tests passed (18) and the recovery module tests
  passed (four).
- The workspace policy tests passed (35). Four focused renderer tests
  passed. The selected quality product had no defects.
