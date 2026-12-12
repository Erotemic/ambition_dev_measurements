# Dwarf Guard combat review

The baseline used the original Guard data from `784ff5eeee`.
In the Sandbox the Guard did not respond to three blocked strikes
by tick 190. The first strike in each town placement was also blocked.

The map source is `198b69b`. The sprite source is `66bd3a31`.
The capture and headless binaries were built with engine revision
`c25a48bb98` and load the revised game data from disk. The app
compile check ran on `5a0e79c732` with the revised data in the
checkout. The traces use Scout at 60 Hz on Hard. The captures use
the Medium visual preset.

| Case | Result |
| --- | --- |
| Provocation | Three jabs were blocked at ticks 38, 74 and 113. Both town Guards then struck Scout at tick 155. |
| Planted blow | The Sandbox Guard hit at tick 155 from either facing for 2 HP. |
| Advancing blow | After Scout moved away, the Guard started its drive at tick 192. It hit at tick 213 for 2 HP. Scout avoided the drive with a jump in a separate take. |
| Counter and clear | Scout stepped away, returned for a heavy strike at tick 191, then interrupted the next drive and defeated the Guard at tick 258 with 60 HP. |
| Exits | Scout crossed the link between the Shaman and Guard rooms in both directions. |

The first capture showed the contact regions extending past the
visible gauntlets. The revised regions start near the forearm and
end at the fist. The regions overlap the visible gauntlets during
both strikes, including as the planted blow starts to retract.
The runtime uses the existing provocation messages and hit effects.

The app check passed. The renderer passed 34 tests for dwarf
rigs, pose timing and foot contact. The Dwarf Guard quality
product passed its freshness check.

[Reproduce the clear](../../../docs/planning/game/enemy-patterns.md#dwarf-guard).
