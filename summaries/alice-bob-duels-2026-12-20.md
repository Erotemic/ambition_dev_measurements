# Alice and Bob in separate Smash mirror fights

On 2026-12-20 the checkout was at `5726883765` with local changes.
I used the existing hosted test executable `app_it-7c3253733c7a1fb2`
(SHA-256 `1aa2824471b26046c9e0315a72b2d1bd76fa47409f5fd66e5522ed134dd75761`).
Its build revision was not verified. To repeat with a fresh build, run
this command from the main repository for each fighter.

```sh
for fighter in npc_alice npc_bob; do
    AMBITION_DUEL_FIGHTER="$fighter" AMBITION_DUEL_RUNG=5 \
        cargo test -p ambition_app --test app_it -- \
        smash_cpus_damage_each_other --include-ignored --nocapture
done
```

Each test seated two copies of one fighter for 3618 ticks including
countdown. Each passed. Neither match ended during the sample. The table
gives the two seats in order. Damage is the sum of resolved hits dealt to
the opposing seat. It excludes movement of the percent meter from other
causes. Starts include recovery and capture actions.

| Fighter | Starts | Distinct moves per seat | Damage dealt | Ticks in hitstun | Total knockouts |
|---|---|---|---|---|---:|
| Alice | 26 / 42 | 9 / 12 | 73 / 96 | 474 / 370 | 0 |
| Bob | 31 / 34 | 12 / 15 | 149 / 66 | 375 / 619 | 1 |

- Alice started `one_time_pad` 4 / 7 times for 37 / 37 damage.
  Seat 0 started `elliptic_curve` five times. Neither seat started a grab.
- Bob started `rivet_gun` 6 / 4 times for 48 / 4 damage and
  `ground_anchor` 5 / 4 times for 39 / 26. Each seat started one grab.
  Seat 1 also started a pummel and an up throw. The meter and hit sums
  differ for Bob. Use the same counter for each comparison.

One sample per character cannot establish balance or hit rate. A start
can yield several hits. A start without damage can serve another purpose.
