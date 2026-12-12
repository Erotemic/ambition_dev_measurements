# Fretjaw's Cantina combat review

The native take ran at 60 Hz on Hard in `goblin_cantina_lair` from map
revision `73e997e`. The baseline used engine revision `d677b3e124`.
The revised take used `a0d540216b`, the registered Fretjaw move and
profile, and renderer revision `902d9276`. The captures used Medium.

In the baseline, Fretjaw moved about 11 px in one windup. The generic
attack reached Scout at tick 149, with the gavel raised and a large
region in front of Fretjaw's torso.

Fretjaw now raises the gavel beside his head and shows his free hand.
His feet stay in place as he strikes. The active region covers the
gavel head at ticks 184 and 188 in the counter capture. He lowers
the gavel before he can strike again. The plane and oblique takes
show the same warning, miss, and return strike.

| Native take | Result |
| --- | --- |
| Stand near Fretjaw through tick 285 | Scout kept 60 HP. Fretjaw did not start a move. |
| Provoke, then stand on the west side once Fretjaw turns | The rap took 2 HP at tick 184. |
| Provoke, then move right while Fretjaw notices Scout | The rap took 2 HP at tick 177. |
| Provoke, step back, and return for the counter | Scout kept 60 HP and defeated Fretjaw with a 4 HP hit at tick 219. |

The ready state still uses the Cantina talk prompt. Interact beside
Fretjaw entered dialogue mode. The app check, 36 goblin rig tests, and
the two exact quality variant checks passed. Audio and first-read
playtests remain open.

## Reproduce the counter

The first three attacks provoke Fretjaw. For the left-facing hit,
stand still after the third attack. For the right-facing hit, walk
right on ticks 132–143. To see Scout step clear and return, use the
command below. Use `--renderer oblique` for the second view.

```bash
AMBITION_QUALITY_PROFILE=medium AMBITION_SPRITE_WATCH=0 \
  target/debug/capture_scene goblin_cantina_lair player target/fretjaw-counter.png \
  864x486 --renderer plane --art-snapshot --player-at 129.7417,360@40 \
  --at-tick 152 --frames 40 --stride 2 \
  --player-holds left@47 --player-holds none@49 \
  --player-holds attack@54 --player-holds none@55 \
  --player-holds attack@91 --player-holds none@92 \
  --player-holds attack@128 --player-holds none@129 \
  --player-holds left@169 --player-holds none@177 \
  --player-holds right@190 --player-holds none@198 \
  --player-holds aim_right+attack@202 --player-holds none@203
```
