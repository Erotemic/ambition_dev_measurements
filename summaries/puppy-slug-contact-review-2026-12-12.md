# Puppy Slug contact review

The initial Medium capture used Ambition `1a8cea7c77`. The revised
capture used `a6ce035a50` with the change in `de2659bc53`. The
renderer pin was `0a67e1b5` for both. The capture loads the shader
from the checkout at startup.

| Room | Input after placement at tick 40 | Hard result |
| --- | --- | --- |
| Salt Run | Jump toward the floor crawler | Contact at tick 59 took 2 HP. |
| Salt Run | Brief step toward the slug, then a left heavy strike | Tick 75 hit took 4 HP and killed the slug. Scout kept 60 HP. |
| Under-Town Pipes | Brief step toward the slug, then a left heavy strike | Tick 75 hit took 4 HP and killed the slug. Scout kept 60 HP. |
| Under-Town Pipes | Jump above the slug, then move left | Scout reached the upper platform by tick 90 with 60 HP. The slug kept 2 HP. |

The Salt Run comparison shows the foot and body outline in the
shallow channel at Medium. The stronger contrast makes it easier to
track the outline before contact. The room is still dark. The
in-motion pipe take used the plane renderer. The orthographic take
at tick 520 shows the crawler on the right wall of the gap. The
downward strike in the wall trial did not land. Contact interrupted
Scout at tick 503.

The side-by-side recording is
`target/npc-kit-review/castle-godwin/puppy-slug-salt-run-comparison.mp4`.
The timed counter and the jump in the pipes use the input sequences
in [Enemy Patterns](../../../docs/planning/game/enemy-patterns.md#puppy-slug).
