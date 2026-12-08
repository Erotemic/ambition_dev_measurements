# Smash FQ1 contact baseline and first changes

## Scout and Goblin

Run the shipped composition with `smash_cpu_report match-report 18
player_robot_v3 --opponent goblin --runs 3` at rung 5. Each revision used
seed indices 0 to 2. These are medians per live minute for both seats.

| Revision | Moves | Attack whiffs | Damage |
| --- | ---: | ---: | ---: |
| `8ff6748819` before the spacing fix | 111.2 | 50.2 | 240.0 |
| `03939452ca` center-to-edge spacing | 119.8 | 69.0 | 210.5 |
| `7f76d01049` contact region scoring | 128.3 | 58.1 | 242.9 |

Rung 5 has the rollout disabled. These runs exercise attack selection and
spacing. The rollout unit test covers the anti-air and near-edge cases.

## Alice's forward aerial

Use `moveset_takes --characters npc_alice --target pointed_polygon --verbs
attack_air_forward --target-offsets '12,-16;32,-16;54,-16;32,-4;32,38'`.
Offsets are in pixels in Alice's facing and down axes at the press. The
target is passive and can fall. The before take uses renderer revision
`fc27bfee`. The after take uses `73f63a38`.

| Forward | Down | Before | After |
| ---: | ---: | --- | --- |
| 12 | -16 | Miss | Miss |
| 32 | -16 | Miss | Hit |
| 54 | -16 | Hit | Hit |
| 32 | -4 | Miss | Miss |
| 32 | 38 | Miss | Miss |

At 32 px forward and 16 px up, the new cut hits once for 8 damage. The
target center is 4.9 px forward and 47.7 px down on action tick 11, when
the hit occurs. At the same position before the change, the bounds overlap
and the strike hull misses. At the 12 px start, the target is behind Alice
when the attack becomes active. Medium-quality game captures show the
lower pole path and the target's hit reaction.

## GNU-ton's shoulder platform

Run `fight_discovery --room gnu_ton_shoulders --policy aggressor --seconds
28 --seeds 1` at `8ff6748819`, with map pin `9c5853e`. Scout dealt 17
damage and took four hits. The scholar used two jabs in the first phase.
The run recorded no damage from his fighter moves.
