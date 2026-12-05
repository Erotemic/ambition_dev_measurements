# Admiral reaction action clock

2026-12-05. The simulation advances the reaction clock in its existing pose
clock pass. Its elapsed time follows the body's proper time and the share of
the step released by local hitstop. Recoil and launch start over on a new
strike. Tumble starts at its own beat and keeps its clock on a hit that
does not take the body out of tumble. The sprite and the rig modifiers
sample this age. The row supplies its published loop rule.

The projection regression failed before the reaction clock was passed to
the clip request. The fixed run held the same sample across a frozen tick
and a render-only update. A 20 ms simulation step at half proper time with
half the step released spent 5 ms. A second hit in the same recoil row
returned to time zero. The test also observed the separate launch and
tumble origins and continued tumble after an unrelated strike count change.

The shipped Smash round used the Admiral's ordinary jab against an Admiral
at half proper time. The struck body published an action time while the
game remained live. The animator bound the published sheet and reported the
same occurrence and age. Its frame and tween held during local hitstop,
then resumed. The no-window application test took 12.31 s in the
combined run. The rendering tests also checked the Admiral's published
parts during the hold and on a repeated recoil. The view, sheet, and
rigged-render filters passed 5, 24, and 56 tests respectively. The
combined run used the reaction change on `be43daf398`. The existing
move-occurrence rewind and CPU and human local-hitstop checks also passed.

The offscreen renderer used Medium, llvmpipe, and the game's camera.
In the jab capture, `hit_mid` stayed at cell 0 and age zero through
hitstop. The first released step added 6.67 ms. The row reached cell 2
at 106.67 ms. In the forward smash, the target moved from `hit_mid` to
`launch_horizontal` at cell 0. Launch stayed at age zero through the
remaining freeze, then spent 0.83 ms on the first released step.
The up smash drew `launch_up`, then started tumble at cell 0 and age
zero on the same strike occurrence. Tumble reached cell 6 at 466.67 ms
before the floor reaction took over.

The live rollback schema matched baseline 573, including the new
reaction clock. The peer checksum projection retained its 205 rows.
The physical pose clock still supplies hurt geometry and landmarks.
Guard-break and floor-recovery episodes remain open under CLIP1.
