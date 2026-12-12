# Free Radical and Naga combat review

Ambition content commits: `2f74eb6107` and `61f5b42f2c`. Sprite renderer
commits: `949bd985` and `4a0fe9d1`. Sandbox map commit: `986f733`.
The simulation used the normal room, fixed 60 Hz, and Hard difficulty.
Scout started at the test position on tick 40. Input drove Scout after
the start. The Medium renders used the plane and orthographic views.

| Room and test | First result |
| --- | --- |
| Eureka Test Range, original west approach | Body contact took 2 HP at tick 175. The melee strike at tick 202 found Scout immune after the contact. |
| Eureka Test Range, revised west approach at the same start | The Dividing Mite took 2 HP at tick 192. The spark found Scout immune at tick 207. Free Radical body contact did no damage. |
| Eureka Test Range, revised spark at other starts | The spark took 4 HP at tick 210 toward the west and at tick 397 toward the east. |
| Eureka Test Range, step or jump | Scout hit the Free Radical at ticks 235 and 230 with 60 HP. |
| Naga review room, stand in the claw lane | The rake took 2 HP at ticks 64 and 65, one test for each direction. |
| Naga review room, allow the approach | The bite took 4 HP at ticks 124 and 105, one test for each direction. |
| Naga review room, step out and return | Scout hit the Naga at tick 81 after the rake and at tick 150 after the bite. Scout had 60 HP. |
| Naga review room, jump and strike down | Scout hit the Naga at tick 80 after the rake and at tick 144 after the bite. Scout had 60 HP. |

The rendered Free Radical step test shows the spark on the contact frames
at ticks 208, 211, and 214. The arcs and contact are gone at tick 217.
The Naga plane take shows the bite on frames 6 and 7 of its strike row.
No active region remains on frame 8. The final orthographic rake take
shows the raised claw before the active region. Scout crossed both
floor-level exits between the Naga and Lightning Elemental rooms.
