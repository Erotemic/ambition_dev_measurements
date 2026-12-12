# Truth Elemental combat review

The Sandbox room is in map assets `a265cf0`. The baseline used
Ambition content `f386a3029f`. The revised content is `0989ec3465`
with sprite renderer `43519b82`. The capture and headless binaries
were built from `a6ce035a50` and loaded the content from the checkout.

In the baseline, the eastbound bolt left at tick 190. Its velocity was
about (445, 180) px/s. The cast showed a stationary square before that
bolt left. The revised ink square leaves the parentheses when the release
poses start. Two rules mark the shot height in advance. The flash at the
muzzle marks release while the opening frames of the flight appear.

| Hard take | Result |
| --- | --- |
| Scout on the right | Release at tick 115. The square traveled east at 385 px/s and took 4 HP at tick 130. |
| Scout on the left | Release at tick 110. The square traveled west at 385 px/s and took 4 HP at tick 125. |
| Scout on the lower platform | The square took 4 HP at tick 192. |
| Scout starts 395 px from the Elemental | The Elemental approached, fired at tick 242, and hit at tick 265. |
| Scout jumps left across the square | Scout hit at ticks 163 and 213 and won with 60 HP. |
| Scout runs inside the muzzle | Scout hit during the warning at tick 110. The square still flew east. Scout won at tick 176 with 60 HP. |

Medium captures include the plane and orthographic views. See
`target/npc-kit-review/truth-elemental/comparison.mp4` for the shots
and `jump-counter.mp4` and `inside-counter.mp4` for the two responses.
The [review command](../../../docs/planning/game/enemy-patterns.md#truth-elemental)
uses real input after the fixture places Scout at tick 40.
