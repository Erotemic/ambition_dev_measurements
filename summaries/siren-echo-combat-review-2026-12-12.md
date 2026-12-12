# Siren combat review

Ambition content commit `e6f9c2302f`. Sprite renderer commit
`d06fb86b`, SFX renderer commit `07f6afa`, and Sandbox map commit
`e9c26cd`. The Hall placement stood still near Scout in the baseline.
The combat takes use the new Sandbox room, Hard difficulty, and a fixed
60 Hz. Input moved Scout after the start position on tick 40.

| Test | First result |
| --- | --- |
| East and west echo tests | The outgoing echo took 4 HP at ticks 122 and 128. |
| Jump in place at x 620.5 | The outgoing echo did no damage. The return took 4 HP at tick 163. |
| Jump toward the Siren from x 585.5, strike, then move past her | Scout hit at tick 136 and kept 60 HP through the first echo. |
| Stand in the rake lane on opposite sides | The rake took 2 HP at tick 83 in both tests. |
| Step back from the rake, then close | Scout hit at tick 96 with 60 HP. |

In the Medium orthographic take, the echo traveled west through tick
146. It faced east at tick 149 and traveled toward the Siren. In the
Medium plane take, Scout crossed above the echo and hit the Siren. The
two side exits between the Siren and Naga rooms worked. Scout swam
from x 762 to the edge of the shallows and continued on foot.

The selected SFX bank contains 909 cues. Its Siren entry is a 480 ms
stereo Ogg at 48 kHz. The bytes match the authored cue render.
