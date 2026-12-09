# Smash portal recovery

The native match captures used the Medium preset at 768 by 432. The
fixture set each fighter's initial position and velocity. The seat then
pressed up and Special through the normal controller path. The figures
below exclude the change in camera position when the fixture placed the
body. Frames are four simulation ticks apart.

| Capture | Input | Entrance | Exit | First frame after transit | Body travel across transit sample | Camera center travel |
|---|---|---|---|---:|---:|---:|
| Alice | Neutral horizontal aim, left side | (11.5, 410.4) | (102.1, 158.8) | 160 | 222.5 px | 17.0 px |
| GNU-ton | Left aim, right side | (618.7, 386.4) | (474.0, 166.1) | 156 | 245.7 px | 6.1 px |
| Alice | Neutral horizontal aim, below the main deck | (318.0, 421.7) | (318.0, 151.9) | 160 | 221.4 px | 9.4 px |

The left and right casts began at tick 93. Both apertures were visible without a link
at tick 104 and had a link by tick 152. During the 44 ticks from 104 to
148, Alice moved 7.7 px down and GNU-ton moved 3.7 px down. The exit was
visible before transit in both captures. Alice landed at tick 176 and
GNU-ton at tick 172. Both pairs closed after use. The camera eased toward
the fighters after the pair closed. Alice also landed at tick 176 in
the below-stage sequence.

In an onstage exchange, the opposing Alice launched the caster during
startup. The cast began at tick 96 and ended between ticks 104 and 108.
In the repeat, both apertures were visible at tick 104. The hit
launched the caster before tick 108. Both apertures closed and no body
crossed the pair.

The core rim test gave the same falling body a solid and a guided rim.
The guide moved the body 2 px inward and kept its velocity toward the
opening. The solid rim, an oversized body, and a blocked sideways path
all stopped. The native recovery used the directed links and ordinary
portal transit.

In a second GNU-ton capture, the fixture moved him 3.0 px beyond the
fit interval during his cast. At tick 148, his center was at x = 601.2.
Once he dropped, the rim moved him to x = 604.2 and kept his downward
speed at 325 px/s. He crossed at tick 156 and both mouths closed.

```sh
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene --route smash_gameplay /tmp/alice.png 768x432 \
  --character npc_alice --at-tick 92 --frames 25 --stride 4 \
  --player-at '20,402@92:-175,280' --player-holds up+special@93 --player-holds none@96 --art-snapshot
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene --route smash_gameplay /tmp/gnu.png 768x432 \
  --character npc_gnu_ton --at-tick 92 --frames 25 --stride 4 \
  --player-at '616,392@92:175,280' --player-holds up+left+special@93 --player-holds none@96 --art-snapshot
```

For the rim capture, add `--player-at '601.2,354@136:0,-12'` to the
GNU-ton command. Start at tick 132 and use a stride of two ticks to see
the correction.

## Scout's Phase Shift

The same up-special input at tick 136 moved Scout up 210 px between
ticks 142 and 144 in both captures. The camera center moved 60.7 px
across that sample before the change and 9.5 px with the predicted
destination. Before transit, the new camera had already increased the
visible height from 273.6 px at tick 136 to 329.6 px at tick 142. The
earlier camera was at 264.1 px at tick 142. The move kept its 0.14 s
startup. These captures use two simulation ticks between frames.

```sh
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene --route smash_gameplay /tmp/scout.png 768x432 \
  --character player_robot_v3 --at-tick 132 --frames 18 --stride 2 --player-at 485,276@90 \
  --player-holds shield@35 --player-holds none@96 --player-holds left+blink@104 \
  --player-holds none@110 --player-holds up+special@136 --player-holds none@139 --art-snapshot
```
