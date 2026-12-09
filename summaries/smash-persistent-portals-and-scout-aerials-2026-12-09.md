# Smash portal traversal, match restart, and Scout aerials

## Setup

Use the hosted Smash inputs, the motion kernel tests, and the existing
capture and move exercise tools. The local art publication had missing
members. The runs used an isolated asset selection with regenerated
GNU-ton sprites and replacement music of the same authored cues. The
rendered takes used the medium quality preset. They contain no audio.
The recorded game ticks use the simulation clock.

## Portal use

- A motion kernel test puts a body through one portal with a second
  aperture close to the first exit. The second cut exceeds the hop budget.
  The body can move away while the first cut remains admitted.
- In the match capture, start GNU-ton near the flat stage's left edge and
  press jump, then up-special with jump held. At tick 106, the two mouths
  are visible and the body is falling from `(9.7, 110.1)`. The two mouths
  are at `(9.7, 227.8)` and `(113.5, 209.0)`. Between ticks 133 and 136
  the body crosses and the camera center changes by 5.8 px in the view's
  world coordinates. The body lands at tick 148.
- Another press at tick 160 does not jump during the landing commitment.
  A jump at tick 174 returns from the other side at tick 184. The next
  horizontal input moves the body away. It reaches x = 53.4 at tick 223.
- The other fighter opens a second pair later in the match. At tick 433
  the first pair is active and the next pair is opening. At tick 476 all
  four mouths have active channels. By tick 516 only the second pair
  remains. The first return through the pair and the four-mouth take do
  not reproduce the reported indefinite trap.
- In a separate take, an up-special pressed in hitstun did not begin.
  An opponent hit GNU-ton in another take while his portals were opening.
  Both apertures closed before transit.
- In the neutral onstage take, the fighter moves from `(224, 263)`
  to `(324, 118)` at transit. He lands at `(324, 267.5)`.

## Input and normal attacks

The Delete test resets two human seats, then two human seats and two CPU
seats. It compares fighter forms, controller identities, match identity,
and stocks. The hosted test also presses V on Scout and finds no
projectile. The direct pad recovery test covers Alice on Narrow and
GNU-ton on Platforms, with jump and up-special together in the latter.

Scout's neutral aerial played in five takes against Goblin. The local
target offsets at the press were `(32, -12)`, `(-32, -20)`,
`(8, -50)`, `(-65, -100)`, and `(0, -110)` px. Each take has one
received hit for 6 damage. The first three hits occur at tick 29 of
their takes. The distant rear target is first hit in the third region
at tick 40. The fifth target is hit at tick 33 as the bodies approach
vertically. In the first experiment, the rig's full sweep shape gave
all four samples the same bounds. The explicit regions changed those
bounds.

In the directional takes, the forward cut hit the target that started in
front. The back cut hit the target that started behind and the one that
started above. Its front target missed. The rising cut hit the three
targets during their descent. The damage per hit was 9, 11 and 7 for the
three directions. These are single attacks against a passive opponent.
They do not measure sustained exchanges.

## GNU-ton's actual arena

Use the arena's aggressor replay with seed 0, an aim at the scholar, and
the rising portal route. Cap each bout at 65 s. The earlier executable
and the new executable use the same restored asset selection. They use
their source revisions' simulation code.

| Run | Phase 2 fighter control | Scholar moves during that control | Hits from those moves | Damage Scout dealt to the boss |
| --- | ---: | ---: | ---: | ---: |
| Earlier executable | 5.71 s | 5 | 2 | 35 |
| Persistent boarding and initial handoff | 0.26 s | 1 | 0 | 36 |
| Resume after scripted action, fixed-offset scholar portal | 35.76 s | 6 | 0 | 18 |
| Support-relative scholar portal and clear-exit input | 7.01 s | 13 | 4 | 37 |

A general dash in the replay changed the opening and left Scout in
Phase 1. The next run confined that dash to the boarding sequence.
A steeper boarding exit increased returns through its exit.
Scout immediately steered back toward the
target after he emerged. The final replay uses the shallower exit and
continues away from the mouth before steering toward the target.

In the final run Scout boards at 28.67 s. The giant interrupts the
first exchange. The fighter brain resumes at 29.62 s. GNU-ton first
uses Action at a Distance, then uses low tilts, a dash attack and neutral
aerials near the floor. Two tilts and two portal attacks hit Scout.
Scout uses two more low portal transits during Phase 2. The encounter
reaches Enrage. Scout takes 15 hits and the boss has 5 of 42 health
at the time cap.

Six of the 13 scholar moves are still portal casts. The arena has 29.1 s
without a move or threat in the final run, compared with 25.9 s in the
earlier run. The result shows a longer shared exchange and more contact.
Fight pacing remains open. A take ended early when an
authored file change reloaded the room. That take is excluded.
