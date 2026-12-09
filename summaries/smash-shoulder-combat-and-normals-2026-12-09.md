# Smash recovery and shoulder combat

Work from review revision `c204fa7a53a6`. The rendered takes used Medium
at 768 × 432. Simulations and videos are in
`target/combat-campaign/shoulder-normals` in the campaign checkout.

## Recovery and blink

Alice began at x = −348, y = 402 with leftward and downward velocity.
The up-special press opened both mouths and she fell through the entrance.
Between sampled ticks 124 and 126 she moved to x = 102 and y = 214.
She landed on the stage at y = 268. The camera expanded during the fall.
The solid stage under the exit kept the landing inside the match.
The hosted gamepad test also checks that Alice lands on Narrow and
GNU-ton lands on Platforms after a low, aimed entry at the rim. Neither
recovery costs a stock.

In Ambition's central hub, a quick press and release moved Scout 190 px.
The camera moved 4.2 px over the two ticks that contain the transit.
The held Precision Blink moved Scout 431 px. The camera tracked the
destination during the hold, including 37 px over one three-tick sample.
It moved 2.4 px over the sample that contains transit. Check the reticle
movement with a pad during held aim. The takes have no audio.

In Smash, Phase Shift moved Scout 210 px while the camera center moved
25 px across the two-tick transit sample. The earlier take measured 9.5 px
over those two ticks. In both takes the camera began to expand during the
windup. The new take shows the digital arrival and the return to the fall
row at tick 162, when the move ends. The camera keeps easing.

## GNU-ton in the arena

The replay uses Scout's normal inputs and the rising stomp portal in
`gnu_ton_arena`. The first independent-sequence trial let Scout board at
28.67 s and 32.75 s. The giant's stomp, fluxions and other orders continued.
Scout dealt 15 damage during Phase 2 and defeated the boss at 64.2 s.
The scholar's two periods of fighter control lasted 0.26 s and 1.67 s.
He started about 89 px below Scout in both cases and used no fighter move
during either period. This trial resolved the frozen order clock but did
not produce sustained fighting. Requiring the scholar to be at shoulder
height changed neither handoff nor the exchange. That condition was
removed.

The fighter decision trace showed only two terrain blocks and classified
each early decision as recovery. The movement kernel stood on shoulder
lines that the tactical view omitted. The view now includes near-flat
lines carried by a body as one-way supports. The next arena replay showed
up to eight terrain regions, approach and jump choices, and selections for
neutral air and down-air. It showed four periods of fighter control
totalling approximately 2.8 s. No authored fighter move started. Scout
dealt 14 damage in Phase 2 and reached Enrage with the boss at 8 HP at
the 65 s cap. The giant's beat sequence continued.

The next trace showed a queued attack with no input budget after handoff.
The room ladder had replaced the engine profile with its authored rung and
reset the fighter state. The handoff now starts with the room's rung and
allows one press after the scripted approach. It uses the same input rate
limit for subsequent presses.

In the final 65 s replay, Scout boarded at 28.67 s and 32.25 s. He hit GNU-ton
during the first neutral aerial's startup. The second engagement lasted
3.65 s and included two upward aerials that reached Scout at 32.57 s and
33.07 s. A neutral aerial and a later forward aerial made no contact. The
scholar spent 5.71 s under fighter control across three engagements. The
giant continued to use stomp, portal kick and other orders. Scout dealt
14 damage in Phase 2. The fight reached Enrage and ended at the cap with
8 boss HP left. After the third engagement the scholar fell to the floor
and went back to scripted control. This replay did not exercise the
scholar's own portal recovery or establish a sustained duel.

## Fia's ordinary attacks

The normal kit comparison used the same inputs and Alice started 40 px
in front. Both kits hit with the jab string, three tilts, dash attack,
neutral air, and forward air. The three other directional aerials
missed at this bearing and height in both passes.

The rising palm replaces the spinning kick pose for up-air. The two
active windows cover its forward scoop and the high palm extension.
The air take at (+17, −40) and directly above at (0, −55) made contact
in both passes. The new early hit does 6 damage at four ticks after the
press. The previous hit did 8 at three ticks. The revised back heel
made contact 40 px behind Fia, with 7 damage at seven ticks. The
previous back air did 10 at five ticks in that setup. The early
downward stamp hit for 7 against Alice at (+9, +8). The first test
position (+9, +30) put Alice inside the stage and gave no comparison.

Against a scheduled forward-tilt press, Sweep the Bench dealt 4 damage
at tick 4. Set Pin was requested at tick 18 and dealt another 5 at tick
22 while Alice was still in hitstun. The sweep's two active windows
dealt damage once. The timed take demonstrates a follow-up opportunity
under these conditions. Sustained CPU conversion still needs a match.

Fia also captured Scout during shield at 26 px forward once the take
placed his feet on the stage. The first take used equal body-center
height. That left the shorter Scout airborne from the press through the
grab window. Check body support when comparing attacks on different rigs.

In one 24 s CPU bout at rung 5, the rear heel made contact on two of three
uses. The miss ended 26 px beyond its contact region. Both forward thrusts
and the one neutral air made contact. Fia used none of the other revised
normals. The bout ended with 85 combined damage and 20 whiffs across 35
moves. This is one seed. The result gives a live example of the rear
attack's use and leaves sustained improvements open.
