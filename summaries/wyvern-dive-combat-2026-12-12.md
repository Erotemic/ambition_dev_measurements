# Wyvern dive review

The Sandbox takes used the runtime from `6619731521`, authored data at
`edcbd1ab39`, and sprite source `2371edff`. The headless takes used Hard.
The rendered takes used Medium at 864 × 486 px.

- Before the change, the Wyvern stayed on the floor and bit Scout for 4 HP
  at tick 165 from the east approach.
- The Wyvern repelled the first three attacks. It then climbed, showed
  its wings, and descended with its jaws forward. The first bite landed
  for 4 HP at ticks 226 and 227 from opposite sides.
- Scout crossed under it from the east at tick 211, turned back toward
  it at 233, and landed a recovery hit at 241. Scout kept 60 HP through
  tick 278.
- 31 Dragon-family renderer checks passed. The Wyvern quality check
  reported zero defects. The Sandbox platform take remains open.

See the Dragon family section of `docs/planning/game/enemy-patterns.md`
for the counter input sequence.
