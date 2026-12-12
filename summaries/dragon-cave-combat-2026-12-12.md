# Brackenford Dragon combat review

The game tools used the runtime at `6619731521`. The revised data is
at `3b0c9d9721` and `28474db45c`. The sprite source is `cdebedb9`.
The headless takes used Hard. The rendered takes used Medium at
864 × 486 px.

- The cave Dragon repelled the first three attacks and began its
  retaliation at tick 150. The old move used two rectangles on ticks
  182–205 before hitstop. The low rectangle hit Scout for 4 HP at 183.
- In the revised take the forepaw raked on ticks 181–191 before hitstop.
  It passed short at the first pose and hit stationary Scout for 4 HP
  at 186 in the second pose. The muzzle reached higher on the next beat.
  Scout took 6 HP at 201 when a jump from farther away entered the bite.
- On the ground at a longer distance, the Dragon's fireball still dealt
  4 HP at tick 231. It came from the mouth.
- Scout stepped back at 160, came back at 213, and hit at 234 with
  60 HP. The cave take shows the separate attack poses and the return
  hit. The cave is dim. The Sandbox take shows both poses in full light.
- With Scout inside its turn band on the rear flank in the Sandbox, the
  Dragon used to rake the empty side. With the shared backstep it made
  16.5 px of space, turned, and hit for 4 HP at 194.

31 Dragon-family renderer checks passed. The quality check reported
zero defects for the Dragon. See the Dragon section of
`docs/planning/game/enemy-patterns.md` for the cave replay inputs.
