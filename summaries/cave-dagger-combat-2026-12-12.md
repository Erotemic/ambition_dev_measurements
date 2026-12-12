# Cave Dagger combat

The Sandbox room used map commit `22d57dc`. The baseline used Ambition
content `c178e120b5`. The revised kit is in `7da10e6a5d`. The native
probe and capture tools used runtime code from `a6ce035a50` and loaded
the room and kit from disk.

- From 73 px to either side, the legacy Cave Dagger stood at its spawn
  through tick 240. It did not turn or start an attack.
- The revised Cave Dagger hit stationary Scout for 2 HP on Hard on tick
  98 from the west and 73 from the east. The running thrust uses the
  level `shiv_lunge` blade pose. Its footwork advances 18.3 px during
  the thrust and stops at the start of recovery.
- The first version of the standing cut hurt Scout at tick 53 while the
  blade was still overhead. The final cut uses the next forward pose.
  It hits at tick 59. Scout stepped away and hit back at tick 71 with
  full health in a separate take.
- Scout jumped the first thrust and hit at ticks 140 and 206. The second
  hit defeated the Cave Dagger. Scout had 60 HP on Hard. The plane
  capture confirms the Cave Dagger was dead by tick 207.
- Scout started on the lower step at `686,304@40`. The Cave Dagger
  climbed it and landed the cut at tick 254. Scout also crossed both edge
  exits between the Cave Dagger and Truth Elemental rooms.

Medium visual-quality output is in `target/npc-kit-review/cave-dagger/`.
The final clear is `clear.mp4`. `cut-final.mp4` shows the delayed
contact and `cut-stepout.mp4` shows the answer.
The command is in the Cave Dagger section of the Goblin combat progression
plan.
