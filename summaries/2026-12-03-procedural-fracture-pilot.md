# Breakable props pilot

The [baseline](2026-12-03-procedural-fracture-baseline.md) records the old
Avian bursts and the original sprite pages. The pilot map is in submodule
commit `c131f5e`. The intact vessel sheets are in `b245fe29`. The ceramic,
glass, and crystal cues are in `3875a44`.

## Publication

The crate and seam use one idle frame and one atlas page per tier. Each
idle sample has the same RGBA pixels as the previous publication. The
published PNG bytes and decoded RGBA8 bytes for the two pages together
are below.

| Tier | PNG bytes, old → current | RGBA8 bytes, old → current |
| --- | ---: | ---: |
| Full | 25,657 → 10,970 | 622,652 → 151,092 |
| Half | 45,284 → 17,397 | 177,000 → 39,184 |
| Quarter | 15,729 → 5,569 | 51,352 → 10,388 |
| Potato | 1,847 → 796 | 6,284 → 1,240 |

The three new vessel targets passed the quality conversion check. The
sound bank has 881 entries. The 12 new cue files use synthesized tones
and noise. The bank accepted all entries and passed regeneration
coverage. The audio file in the capture folder plays the isolated
material clips, followed by ceramic and glass breaks mixed with a
robot slash.

## Presentation and route

Use `target/procedural-fracture-captures/` in the source checkout. The
ceramic, glass, and silver sequences use Medium in the Sandbox. The
Votive Mound sequence shows the offering jar on its ledge. The Sample
Stope sequence shows a partial harvest at Low and High. The art snapshots
use the live sprite and atlas handles.

The same-room split capture follows two bodies from different camera
positions. Both views show the same pottery pieces. At tick 91 one body
has crossed to the secret room. The other view still shows its pottery
pieces in the lab. See `lab-split-follow.png` and `lab-split-rooms.png`.
The portal comparison uses the active entry window and the
camera at its mapped far-side frame. With the seam edge and rim excluded,
all 41,300 pixels were within the checker threshold of 12 channel values.
The mean largest channel difference was 0.014. See
`fracture-portal-seam/result.json` in the capture folder.
An isolated olive jar burst changes 2,408 interior window pixels from
the same view without the burst. See `portal-preview.png` and
`portal-preview-control.json`.
`lab-ceramic-rolled.0001.png` shows a native pot break at 22 degrees of
camera roll. In `rope-cut.0004.png`, the player has cut the rope and the
anvil strikes the Behemoth. Six new debris meshes start at the landing.
The capture uses the visible application with Avian off.

The renderer fixture uses two atlas pages on one non-breakable prop. Its
pieces keep the same poses and handles when cameras join, deactivate,
and reactivate. The intact witness uses a flipped foreground prop. The
enabled and inert instances share the crop, tint, anchor, and draw order.
The enabled source hides after a break without the fracture subscriber.
The depletion fixture releases the same six pieces after successive hits
or one lethal hit. Room rewind restores the source and removes its pieces.
The card test keeps two viewports and releases the plane when the output
switches.

The follow-up recordings are in
`target/procedural-fracture-completion-captures/`. The four-second
`lab-route.mp4` shows movement and attacks at normal camera scale.
`fracture-contact-sheet.png` shows the intact objects, impacts,
and settling pieces from four real hits.
Frames 0003 and 0007 of `glass` show the impact and settling in the
plane and card views together. Frames 0000, 0003, and 0007 of `wood`
show the intact crate, the impact, and the settling cut pieces in the
oblique view. Frame 0003 of `votive` shows the jar break and its coin
on the exploration route. The `mine-low` and `mine-high` runs use the
same controls in Sample Stope. The break admits four planes at Low and
six at High. The adapter uses swept motion in both because that room
has collision outside the rigid backend's supported geometry.

## Hobford, Workshop, and the Sandbox shelf

The placement captures are in `target/procedural-fracture-placement/`.
Frame 0002 of `ceramic-hobford` shows a real strike breaking the
terracotta pot on the lower street. The other two pots are at the well
and the inn. `ceramic-workshop` shows a strike breaking the stoneware
practice jar by the plinth. The Workshop also has a bowl on the loft.
The footage begins after Scout wakes so that normal controls are
available. The Intro generator owns all five placements.

The Sandbox lab adds a jumpable shelf with a metal bell, woven bags,
a crystal deposit, and an authored-cut seam. The end of the shelf
collapses under a body. Frame 0005 of `lab-stand` shows its native heart
pickup. The ground floor has a breakable pogo orb west of the spawn.
The `lab-pogo` run uses a real down attack in the air. The first rebound
moves Scout up 32.25 pixels in three ticks. The LDtk Float field can
store whole health values. The Rust loader tests passed all 87 cases.
The combat fixture sends one hit to the orb in the attacker's room. An
orb with the same ID in another room receives no hit.

The lab and the room beyond the breakable wall have 23 breakables.
They include all ten new ceramic shapes. The stoneware jar and footed
amphora use authored destruction. The other eight vessels use automatic
geometry. Frame 0002 of `ceramic-jar` and frame 0001 of `ceramic-annex`
show the authored pieces after a real strike. The sprite renderer passed
21 ceramic tests. All ten targets have complete quality conversion evidence.
The sprite source is in `b563d87a`. The map pin is `4d80a14`.
The semantic map diff shows the placement and sprite changes in these
rooms. Their collision geometry, doors, and routes stay the same.

## Compositions

The normal and build feature graph of `ambition_app_tools --features sim`
excludes the renderer, Avian, and Bevy PBR. The graph for
`ambition_render --no-default-features --features fracture` excludes
native breakables, actor and session implementations, Avian, and PBR.
The executable built with `ambition_app_tools --features capture` has
the plane and card renderer, with no Avian dependency. The assembled
facade keeps the existing native breakable owner.
The browser and Android feature graphs also resolve without Avian.
The assembled browser library passes `cargo check` for
`wasm32-unknown-unknown` with `web_served_assets`.

The visible game uses swept motion by default. The optional Avian
adapter moves pieces that the fracture renderer already admitted. The
same plan supplies the pose, fade, and atlas frame for both backends.
An author can use a room that has only intact art with the same override.
The adapter accepts at most four pieces in rooms with at most eight
static solid boxes. Room changes and time changes return those pieces to
swept motion. Avian applies gravity at each body's position in its own
room. The tests use crossed room gravity, a thin floor, a floor-absent
control, a live floor removal, a rewind of one of two rooms, and a
single step during a pause. The final physics crate run passed 14 tests.

## Native play

The two legacy Sandbox wall tests passed with real attacks, traversal, and
save and load. The authored silver test passed with real attacks and native
pickup motion. The initial share and final share add to five coins. Each
pickup starts locked, moves up, and reaches the wallet through normal
collection. Re-entry builds a new full deposit. The rotated slope fixture
uses the native pickup system and an empty second room as its control.
The timed barrel stays broken on an early room return. A return after the
deadline permits a new break and a second two-coin pickup. The silver
route pays five coins at Low and Medium.
The persistent wall test collects a stackable health cell, loads the
save, and finds the wall spent and the item in the bag. The five script
factory tests include malformed material and reward fields and an edit
that changes the size of new props. Four effect-quarantine tests and the
two-live-room rollback test also passed.

The forced-rollback combat test passed after the Avian feature was removed
from the visible default. All four runtime rollback schema checks passed
at version 564. The additional row saves the pickup launch. The frozen
peer-checksum row set is the same as it was at version 563.
The broad `rollback_` filter passed 84 tests and skipped eight. Its one
failure found a new resource in the visible composition. The backend
selection now uses the existing physics settings. The resource audit
passed on the corrected visible app, together with the Cut Rope cue and
persistent pickup tests.
The final pickup schedule passed seven tests for room return, save and
load, and forced rollback. The renderer-only tests passed all six cases.

The follow-up run of
`cargo test -p ambition_app --features physics_debris --test app_it -- a_broken_wall_stays_broken`
passed nine tests. One down attack rebounds and takes one of the orb's
two health points. The shelf platform collapses and returns after its
timer. The run compares the exact health, pickup positions, lock,
and wallet results at Low with swept motion and High with rigid motion.
A partial harvest stays when another participant holds the room live.
After a new room instance loads, the deposit is full. The death test
restores a real checkpoint, rebuilds the deposit, and takes back the
coin from the abandoned attempt. The same share can then be collected.
The checkpoint test failed before the pickup used the room-owned grant
rule.

The follow-up also passed 30 assembled behavioral and replay cases
with Avian off. The breakables tests passed nine cases including an
invalid reward, two identical placements in different live rooms, and
two drops from a timed return. A source that retires before commands
run still produces its one pickup and its one break notification. All
75 item tests passed after the checkpoint change. The interaction and
actor runs passed seven and 595 cases. One actor diagnostic is ignored
by the existing suite.

The eight changed worlds pass LDtk schema validation. The census found
31 previous breakable platform and pogo placements with their banners.
The 17 previous hit rewards each still pay two coins. The content adds
13 opt-in decorative props. The Votive room retains its previous editor
layout.

The focused Rust runs passed 86 LDtk, 75 item, six breakable, and 16
secondary physics unit tests. The four isolated fracture renderer tests
include a custom row, multiple views and atlas pages, per-piece fade, and
retraction. The absence checker passed all 53 contracts. Its Python tests
passed 191 cases with 14 skips.
The workspace policy checks passed all 35 cases. The actor slash and all
three Sanic scattered-ring tests passed. The Smash host passed 81 tests
with six skips. The standalone headless tool
stepped the lab, the secret room, Votive Mound, and Sample Stope for 200
ticks each without a room failure.

## Desktop cost

Linux desktop, Xvfb, Mesa llvmpipe Vulkan, Medium, 640 × 360 plane view.
The camera stayed at (534, 425) in `science_mine_pocket`. The tool made
the seam requests on tick 65. Each burst used the same bounds and fixed
seeds. Frames 48 to 135 include the frame loop, native simulation, and
drawing. The old values are from one run. The current ranges cover two
runs per burst size.

| Requests | Old tick 65, ms | Current tick 65, ms | Old live median / p95, ms | Current live median / p95, ms | Current peak pieces / accents |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0 | 25.59 | 24.57–24.65 | 24.35 / 28.29 | 23.50–23.58 / 26.78–29.28 | 0 / 0 |
| 1 | 27.06 | 27.59–29.52 | 23.99 / 25.93 | 23.54–23.77 / 26.44–26.54 | 6 / 12 |
| 10 | 29.22 | 27.95–28.51 | 24.47 / 30.07 | 23.44–23.70 / 25.67–25.76 | 24 / 36 |
| 50 | 28.46 | 28.65–29.96 | 23.95 / 26.88 | 23.65–23.79 / 26.63–26.66 | 24 / 36 |

The live period covers ticks 70 to 120. The software frame samples show
similar cost in steady play. The current path accepts six textured pieces
for one Medium burst. It limits new pieces to 24 that frame. The shared
room budget fixture gives the generic impact in a second room four places
during a flood of 50 requests in the first room. No floor proxy is live
during these runs. The cold scene setup includes ordinary art demand and
shader preparation. Timing starts once the source is on screen.

The stress shots have 261 images before, during, and after fracture.
The 50-request case reaches 24 new meshes and 24 new materials. Tick 135
has zero live fracture pieces. After bursts at ticks 65, 151, and 237,
tick 335 has 261 images, 44 meshes, and eight materials. These are the
counts before the first burst.

With a second local view, the 10-request case still reaches 24 meshes,
24 materials, and 36 accents. The image count stays at 262 through the
burst. See `final-split-budget.log` in the capture folder.

The measurements use a software renderer. GPU pass timing and native
mobile and Steam Deck measurements remain open.

## Shared rigid motion

The follow-up captures are in `target/procedural-fracture-completion-captures/`.
Both Medium preview modes emit six planes and 12 accents from the same
request. With Avian selected, four of those planes get rigid motion and
the room gets one compound floor collider. `harvest.0003.png` and
`harvest.0006.png` show an actual silver hit, the textured pieces, and the
native coin pickup. The capture reports four active rigid pieces during
the hit. The visual checks use direct game controls and repeatable
capture input.

Two paired 50-request runs used Mesa software rendering at 640 × 360.
The burst was at tick 65 in `breakable_wall_lab_secret`. Each live window
contains 51 samples, from ticks 70 through 120. Other build and tooling
jobs were active, so these figures describe the captured runs.

| Motion | Live median, ms | Live p95, ms | Peak planes / accents / rigid pieces / floor |
| --- | ---: | ---: | ---: |
| Swept | 33.52–52.63 | 39.72–61.89 | 24 / 36 / 0 / 0 |
| Avian enabled | 56.90–62.10 | 84.11–104.69 | 24 / 36 / 4 / 1 |

Both modes kept 229 images through the burst. The 24 added meshes and
materials returned to 26 meshes and eight materials. Tick 158 has no
live pieces or floor. See `burst-*.log` and `burst-*.frame-ms.json`.
The Potato performance run reached two meshes and two accents with
zero rigid bodies. The image count stayed at 225. Tick 158 returned
to the startup counts. See `potato-budget.log`.

## Audio check

The cue bank passed regeneration checks. The follow-up capture includes
the material clips in isolation and ceramic and glass breaks mixed with
the light slash and the strong impact. The four mixes peak between
−7.59 and −2.22 dBFS. The break stays between −8.58 and +0.11 dB RMS
relative to the attack. The ceramic break's spectral centroid is 602 Hz.
The glass break's centroid is 1,558 Hz. See `material-sword-comparison.wav`
and `audio-measurements.json`. The spectrogram shows the decay of each
clip. This host has no listening input. Destruction cues use one group
per listening room. The existing mixer limits overlapping voices in
that group and gives a heavy break priority.

## Wider checks

The repository feature union compiled all workspace test targets with
`--no-run`. The focused execution used those binaries for 17 app cases,
14 debris cases, and six Smash controller-seat cases. The app cases
include forced rollback, Lua factories, purchase and collection, room
return, pogo, and the Workshop raid. The complete union execution
stopped during the earlier app integration run. The default-feature job
passed 295 app tests and 42 app-tools tests. The separate no-Avian
integration run passed 30 cases.

The workspace feature-union attempts found old pack selection callers.
The Smash capture host and controller fixture, the Mary-O capture host,
and the Sanic keyboard fixture now pass the pack generation to those
calls. The Mary-O demo lane passed 148 integration tests and skipped
four. The Smash demo lane passed 18 unit tests and 70 integration
tests, including all six controller-seat tests. It skipped six.
The actor sound-route test and the mixer voice-limit test passed.
The Sanic input test passed with the selected pack. Its demo lane passed
59 integration tests and failed seven visible presentation cases. The
isolated player-sprite case reproduced the missing renderable Sanic.

The isolated compile report test fails when it reads a missing synthesis
row. The LDtk tool run from the repository root passed 295 tests. It
reported the existing boss timing, Sandbox schema drift, missing Hall
dialogue, and blank intro signage failures. All eight changed worlds
passed the world schema validator. The sprite tool lane passed all 71
tests. The quality and sound bank checks passed for the published art
and cue files.

The session-authority check reports a separate optional portal phase in
`CrossingAdmission`. That optional read is present on upstream main.

The repo tooling lane executed 1,837 passing tests, 18 failures, and
32 skips. Two failures covered the debris settings receipt and hidden
test count. Both passed on the corrected tree. The other failures name
the unlinked Workshop raid draft, four stale crate maps, the prior
music renderer pin, the session-owner census, runtime-frame history,
the sprite page-size limit, and the optional portal phase above.
