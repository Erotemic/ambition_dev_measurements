# Frost Sword combat

Ambition content `c9eac4215e` supplied the legacy kit.
`fc1def2e7f` contains the revised kit and pins map `22ce96b`
and sprite renderer `98f83cab`. The captures and initial native
runs loaded that content with tools built from `a6ce035a50`.

- The legacy body stood at x480 through tick 200 from both sides.
  It did not attack. The new body holds outside reach, then closes.
- On Hard, its advancing cut dealt 2 HP at ticks 117 and 111.
  Its withdrawing cut dealt 2 HP at tick 71 in both facings.
  It stepped back 15.4 px while it finished the close cut.
- Scout stepped out of the withdrawing cut and hit at tick 116.
  Scout jumped the advance and won a separate fight at tick 245.
  Scout had 60 HP in both takes. The render snapshot confirms the
  Frost Sword died at tick 245.
- On the lower step, the Frost Sword closed and cut Scout at tick
  230. Scout also crossed both exits between the Cave Dagger and
  Frost Sword rooms with ordinary movement.
- The first render used the generic slash for both moves. With the
  new publication, the first active advance frame draws
  `running_cut` frame 4. The first active withdrawal frame draws
  `retreating_slash` frame 3. The Medium quality check found no
  defects in the one targeted product.

Medium captures are in `target/npc-kit-review/frost-sword/`.
`advance-final.mp4`, `withdraw-final.mp4` and `stepout.mp4` show
individual responses. `clear.mp4` shows the full fight. The command
is in the Frost Sword section of the Goblin combat progression plan.
