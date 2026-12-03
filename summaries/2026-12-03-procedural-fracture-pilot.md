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

## Compositions

The normal and build feature graph of `ambition_app_tools --features sim`
excludes the renderer, Avian, and Bevy PBR. The graph for
`ambition_render --no-default-features --features fracture` excludes
native breakables, actor and session implementations, Avian, and PBR.
The executable built with `ambition_app_tools --features capture` has
the plane and card renderer, with no Avian dependency. The assembled
facade keeps the existing native breakable owner.
The browser and Android feature graphs also resolve without Avian.

The visible game uses swept motion on the current room geometry. The
optional Avian feature keeps the isolated physics harness. Authored
fracture rows use the same swept path and reuse their atlas frames.
An author can use a room that has only intact art with the same override.
The existing physics settings select swept admission when the fracture
renderer is installed. The rigid adapter is available to isolated hosts
with supported block floors.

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
The rigid adapter passed all 16 tests with its explicit installer.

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

## Open checks

The workspace feature-union job stopped at five compile errors in the
Smash capture host. Its calls to `smash_roster`, `smash_roster_at_levels`,
and `smash_stage` lack the selected pack argument. The call sites and
signatures match the source before this task. The default Smash host
test lane passed.

The isolated compile report test fails when it reads a missing synthesis
row. The Sandbox schema drift check reports older boss, lift, and NPC
fields. The field differences are the same as before this task. All eight
changed worlds passed the world schema validator.

The cue bank passed regeneration checks. The material audio capture is
available for listening. A listening review remains open.
