# Sphinx combat review

Ambition commit `c4489997e9` and sprite renderer commit `33e6cc0c`.
The baseline distance take at `3616e05d8b` used only the pounce.
Its first hit took 4 HP at tick 206. The revised distance take
started a running pounce at tick 180 and took the same 4 HP
at tick 206.

| Hard-mode take | Result |
| --- | --- |
| Stand in reach after provocation, east and west | The wing gust moved Scout 19.6 px by tick 195 in each direction. Scout kept 60 HP. |
| Jump the gust | Scout hit at tick 196 with full health. |
| Step out of the gust | Scout returned and took 4 HP from the Sphinx at tick 227 with full health. |
| Draw out the running pounce | Scout stepped clear and took 4 HP from the Sphinx at tick 250 with full health. |
| Counter each move in sequence | Scout hit at ticks 227 and 364 and kept 60 HP through tick 420 in the headless take. The Medium plane take showed a third hit during the next pounce's startup and the Sphinx defeated by tick 431. |

The first gust design moved grounded Scout 1.2 px. The next
design raised Scout off the ground and moved it 60 px. The final
gust applies a short horizontal push. It leaves grounded Scout
on the floor and does no damage.

The Medium orthographic take showed the raised wings with no
contact at tick 178. Frames 8, 9, and 10 contained the dust and
the three successive strike positions at ticks 181, 184, and 187.
The region advanced 4 px at each frame boundary. In recovery
at tick 193, the dust and the active region were gone. The
Medium plane take showed the pounce's active region at foot
contact, then a gap before Scout returned.

All 27 Sphinx rig tests passed. Fifteen samples from the
existing pounce, idle, run, and fly rows matched the previous
renderer pixel for pixel. The quality check found complete
conversion evidence for the Sphinx and no defects.
