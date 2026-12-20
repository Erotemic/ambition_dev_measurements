# Android audio footprint, 2026-12-20

Select the runtime audio products before changing their quality. The selected
Android asset inputs contain 1,058.97 MiB of Ogg music. The Ambition pack
compiler declares 483.13 MiB of that music. In the inspected selection,
535.59 MiB of section mixes and grouped layers have no declaration in the
Ambition pack. Another 40.26 MiB of full tracks have no declaration in that
pack. Check all installed providers before using these numbers as a release
exclusion list. Keep Vorbis for the first Android audio quality profile.

## Scope and method

The preceding [Android texture measurement](android-texture-delivery-2026-12-20.md)
recorded a 3,181 MiB x86_64 APK set with 1,059 MiB of Ogg. The APK files from
that run were unavailable. The December 10 contract in the checkout had
1,022.05 MiB of Ogg and came from an older publication. This investigation
used the current Android source selection at superproject `7746b73fda`
with music renderer `786e020e01` and SFX renderer `5c847a376e`. Its Ogg
total agrees with the previous APK measurement to the reported precision.

The census used `collect_sources_and_inputs(repo, "android", policy="local")`
in `scripts/package/package_asset_guard.py`. The later Android filter acts
on images. The split writer stores Ogg bytes without ZIP compression and
gives each installed Ogg path its own entry. File hashes detect exact payload
copies. libsndfile read the codec, rate, channels, and frame count of each
Ogg and each bank payload. Effective kb/s includes the container bytes and
uses 1,000 bits per second as the unit. MiB uses 1,048,576 bytes.

## Measured audio

All 777 Ogg files are stereo Vorbis at 48 kHz. Music duration is the sum of
file lengths. Multiple layers cover the same part of a score. The Vorbis
headers report nominal rates of 160, 192, 224, or 256 kb/s. The effective
rates vary with the signal.

| Product | Files | MiB | Total minutes | Duration min / p50 / p90 / max (s) | Effective rate min / p50 / p90 / max (kb/s) |
| --- | ---: | ---: | ---: | --- | --- |
| Full tracks and radio mixes | 186 | 442.96 | 372.5 | 3.2 / 99.5 / 197.5 / 549.8 | 110.7 / 154.3 / 197.4 / 235.8 |
| Adaptive section mixes | 122 | 101.56 | 83.9 | 3.4 / 21.2 / 102.4 / 219.4 | 113.0 / 166.1 / 200.1 / 242.4 |
| Playback section mixes | 29 | 26.54 | 24.4 | 13.6 / 43.6 / 65.5 / 199.1 | 115.5 / 147.0 / 158.5 / 179.6 |
| Grouped playback layers | 440 | 487.91 | 557.7 | 3.1 / 83.8 / 148.6 / 421.8 | 3.0 / 128.2 / 155.6 / 237.3 |

The SFX bank contains 928 stereo clips at 48 kHz. Its size is 17.57 MiB
before ZIP compression and 10.22 MiB with the split writer's deflate method.
The table and names use 0.08 MiB. The renderer's automatic format policy
uses PCM WAV at or below 300 ms and Ogg above 300 ms. The current bank
contains these payloads.

| SFX payload | Clips | Raw MiB | Duration min / p50 / p90 / max (s) | Effective rate min / p50 / p90 / max (kb/s) |
| --- | ---: | ---: | --- | --- |
| PCM WAV, signed 16-bit | 368 | 12.32 | 0.038 / 0.180 / 0.270 / 0.300 | 1,537 / 1,538 / 1,540 / 1,545 |
| Vorbis Ogg | 560 | 5.16 | 0.304 / 0.540 / 1.150 / 5.760 | 25.6 / 128.3 / 173.8 / 226.9 |

The bank marks four clips as loops. It also contains the sampled Wilhelm
scream and the other authored effects. The census found no separate voice,
WAV, MP3, FLAC, or Opus files in the Android selection. The 178 music
description JSON files add 19.45 MiB before compression and 2.70 MiB
when individually deflated. Seven appear as compiler-selected description
inputs and use 1.06 MiB before compression and 0.13 MiB after deflate.
Music and SFX registries and the game cue catalog are separate text inputs.

## Why the products ship

`music.sh` calls the score renderer. The renderer publishes the full track
as `full.ogg`, section mixes under `adaptive/`, and the score's game
playback exports under `playback/`. Each cue becomes an immutable library
bundle. The current producer requires a full track for each accepted cue.
It selects all published media under that cue. The music registry admits
tracks by score and library policy. The game cue catalog independently
selects inline paths, published mastered mixes, or published grouped
layers. The Android asset contract carries all selected library files.
Its scan of a playback description also follows all product paths in that
description, including descriptions that the active pack does not use.

The SFX producer makes one bank from the active collection. WAV intermediates
and additional Ogg files stay in the renderer output. Music scratch stems,
review and audition exports, old versions, and source recordings stay at
their authoring locations. One exception in purpose is the published
`full.ogg` derived from the preview. It is a real radio asset where the
registry declares it. When the preview contains inter-section gaps, the
publisher decodes the preview, joins the sections, and encodes a Vorbis q8
soundtrack. A future profile can build this soundtrack directly from the
mastered PCM. The stock Android build selects `static_content`. Its native
embedded library can also carry the bank and library metadata while the
asset split carries the served copies. The native size contribution was
not measured from an APK in this investigation.

| Music product | Declared in Ambition pack | Outside those declarations |
| --- | ---: | ---: |
| Full track | 174 files, 402.70 MiB | 12 files, 40.26 MiB |
| Adaptive section mix | 6 files, 1.40 MiB | 116 files, 100.16 MiB |
| Playback section mix | 26 files, 22.78 MiB | 3 files, 3.77 MiB |
| Grouped layer | 74 files, 56.25 MiB | 366 files, 431.67 MiB |
| **Total** | **280 files, 483.13 MiB** | **497 files, 575.84 MiB** |

These counts use the content compiler's `--no-asset-check --package-inputs`
asset declarations. All 280 resolve to existing files. The Mary-O, Sanic,
and Smash music registries also name full tracks that the Ambition pack
declares. The counts do not prove gameplay reachability or that every
other provider and startup path is covered.

The 124 cues that have grouped layers also ship a top-level `full.ogg`.
The census found zero playback sections with both a playback full mix and
grouped layers for that same section. `shoulders_at_rest` has a radio mix
and five gameplay layers. Each serves a distinct consumer and uses a
different mastering path. `dinosaur_liberators_adaptive` has a 2.90 MiB
top-level mix outside the registry declarations. The game chooses grouped
layers and the radio has a separate `dinosaur_liberators` track. Its
top-level mix is a removal candidate. Dropping grouped layers from a live
cue would remove the gain changes that make it adaptive.

Fifteen single-loop pairs contain the same bytes in `full.ogg` and the
section path. Examples include `blazingly_fast`, `long_lofi_drift`, and
`super_smash_siblings_theme`. One stored payload per hash saves 35.30 MiB
in the measured corpus. All fifteen extra copies are already in the
candidate removals, so do not add the two savings. SHA-256 does not
identify differently encoded copies of the same composition. Keep
alternate recordings with separate consumers.

## Encode experiments

The music renderer ran against the authored scores and installed sampled
instruments. A temporary wrapper captured 24-bit FLAC from the PCM at
the encoder input. The experiments covered full preview masters,
section mixes, and all layers in the town loop of `shoulders_at_rest`
and the song loop of `dinosaur_liberators_adaptive`. `embedded_theme`
provided a third full master and section set. `a_possible_morning`
provided a fourth master and two more grouped layers. The 14 SFX samples
used existing
WAVs and fresh WAV renders, including the wormhole and lift loops, crowd
cheer, T-rex scream, and sampled voice. FFmpeg 6.1.1 encoded Vorbis with
`libvorbis -q:a` and Opus with `libopus -application audio -vbr on`.
The experiments used the same PCM for each quality comparison.

| Encoder profile | Mix kb/s | Layer kb/s | Estimated savings on all 777 files (MiB) | Estimated extra savings after selecting 280 files (MiB) |
| --- | ---: | ---: | ---: | ---: |
| Vorbis q5, 48 kHz stereo | 148 | 103 | 141 | 43 |
| Vorbis q4, 48 kHz stereo | 118 | 85 | 316 | 131 |
| Vorbis q3, 48 kHz stereo | 103 | 76 | 403 | 174 |
| Vorbis q2, 48 kHz stereo | 88 | 65 | 498 | 219 |
| Vorbis q3, 32 kHz stereo | 98 | 70 | 442 | 190 |
| Vorbis q3, 48 kHz mono on every file | 69 | 51 | 620 | 277 |
| Opus 96 kb/s VBR, stereo | 108 | 96 | 305 | 151 |
| Opus 80 kb/s VBR, stereo | 89 | 80 | 431 | 208 |
| Opus 64 kb/s VBR, stereo | 70 | 66 | 555 | 266 |

The first two columns are measurements from four full masters and thirteen
grouped layers. The last two columns are estimates. They multiply each
type's total file duration by the measured bytes per second. Use the
full-master rate for full tracks and section mixes. Use the grouped-layer
rate for stems. Each row is an independent option. The last column uses a
483.13 MiB retained baseline and can be added to the 575.84 MiB selection
estimate if all candidates are confirmed. The samples span several
arrangements. They do not cover the entire radio catalog. Sparse layers
can use fewer bytes in Vorbis than in Opus at its requested VBR setting.

With Vorbis q5 as the same-PCM control, q4 reduced the two adaptive
master-and-layer sets from 22.65 to 18.59 MiB, a reduction of 18%. q3
reduced them to 16.56 MiB, a reduction of 27%. The experiments measured a
further 39 MiB of potential savings across the whole corpus at 32 kHz
versus q3 at 48 kHz. At the same quality, all-mono is an upper bound.
For example, if the owner approves mono for 10% of the retained layer
seconds and those layers behave like the sample, the additional saving
is about 1 MiB at q3. The left-minus-right signal in the test stems
ranges from about 1.5 to 26.6 dB below their left-plus-right signal.
The result supports per-layer approval for mono.

Seven measured Vorbis SFX clips took 157 KiB in the bank and 155 KiB at
stereo q3. The 24 kHz mono Vorbis test used 81 KiB. Extrapolating that
mono result to all 560 Vorbis clips would save about 2.5 MiB before ZIP
compression. Some stereo clips need both channels. A separate in-memory
bank model re-encoded only its 368 lossless WAV payloads and deflated the
bank. It measured these changes from the 10.22 MiB compressed baseline.

| Change to WAV clips | Raw MiB saved | Deflated MiB saved |
| --- | ---: | ---: |
| Convert the 209 byte-equivalent left/right clips to mono, 48 kHz | 3.25 | 1.04 |
| Resample all WAV clips to 32 kHz stereo | 4.10 | 2.21 |
| Resample all WAV clips to 24 kHz stereo | 6.15 | 3.41 |
| Use 24 kHz and make only the equal-channel WAV clips mono | 7.78 | 4.11 |

These results cover the asset split. A native-bank change can affect the
base APK too. The model gives the reason to leave SFX quality work until
after music selection and encoding.

## Timing and codec compatibility

The five town layers decoded to 6,283,636 frames each at 48 kHz and
4,189,091 frames each at 32 kHz in the existing Kira decoder. The six
Dinosaur song layers decoded to 6,702,546 frames at 48 kHz and
4,468,364 at 32 kHz in the existing Kira decoder. libsndfile also returned the
expected lengths for the tested Opus outputs. Check the runtime decoder
whenever it changes. For Vorbis q3, the largest change to the last-to-first
sample step of any layer was -64.5 dBFS on the town loop and -43.3 dBFS
on the Dinosaur loop. The largest change on the three probed SFX loops
was -58.5 dBFS. These are peak edge-difference measurements. They
do not establish audible transparency or seamless transitions in the game.

Ambition uses its vendored `bevy_kira_audio` 0.26.0 with Kira 0.12.4
and Symphonia 0.6.1, with WAV and Ogg/Vorbis enabled. The Ogg loader reads
bytes and creates a static Kira sound. WAV/Vorbis bank clips also decode
to static sounds. Opus failed in the existing Kira build with
`unsupported audio codec`. Android's media APIs can decode Opus, but
Ambition does not use those APIs for this path. Adding Opus needs a decoder
integration, loader and manifest support, Android package support for
the chosen extension, and an exact trim at both ends. The Ogg Opus
granule position uses a 48 kHz clock. The decoder must honor pre-skip and
the final granule even when the source had a lower rate.

A host probe used the existing release Kira library and median-of-five
loads on each 131-second town layer, including reading the file. The
median across five layers was 139 ms for stereo Vorbis q5, 133 ms for
stereo q3, and 89 ms for stereo q3 at 32 kHz. Mono q3 at 48 kHz also
took 89 ms. Kira stores a two-float frame even for mono, so at a fixed
sample rate mono and lower bitrate both retain the same decoded frame
allocation. At 48 kHz the frame storage uses 0.366 MiB per second per
layer. A drop to 32 kHz removes a third of that storage. Decoding a
file once costs CPU at load time. The mixer still works with the active
decoded layers during playback.

A separate FFmpeg host probe of two town layers took 123–161 ms of
user CPU for q3 Vorbis and 213–292 ms for 64–96 kb/s Opus. The
different decoders make this only a relative host observation. Android
CPU, load latency, memory peaks, audio underruns, and power consumption
were not measured. Phase-sensitive layer changes and loop transitions
need a device listen test.

References for codec support and trimming are [Kira 0.12.4](https://docs.rs/kira/0.12.4/kira/),
[Symphonia 0.6.1](https://docs.rs/symphonia/0.6.1/symphonia/),
[Android supported media formats](https://developer.android.com/media/platform/supported-formats),
and [RFC 7845](https://www.rfc-editor.org/rfc/rfc7845.html).

## Proposed work

1. **Select audio from provider requirements.** Medium complexity.
   Include the radio registry, frontend and demo music, room music,
   encounter claims, and each published cue's selected product set.
   Compose from all providers compiled into the Android product. Use the
   existing content compiler's requirements as the authority. Publish a
   runtime playback description that contains the selected products and
   their frame data. Keep the complete render report in the review store.
   The current asset scan follows all products in selected descriptions,
   so a package-only filter would leave stale references. For this
   snapshot, 535.59 MiB of section and layer selection is the main target.
   Verify the extra 40.26 MiB of full-track candidates before removing them.
   Share an installed payload by digest for aliases that still have two
   consumers. The current measured overlap makes its independent benefit
   zero after the proposed selection.
2. **Publish a library audio profile.** Medium complexity. Put the
   Android encoding policy with the library's producer configuration.
   Select it at package composition and at static content generation.
   Keep the desktop profile and its current quality. Use the same logical
   cue IDs, authored gain policy, and section clocks for both. Give the
   audio profile its own named publication roots and selection, separate
   from the visual scale tiers. Generate a complete cue or bank before
   it becomes available. Record the source fingerprint, renderer and
   encoder settings, and profile in the existing generation receipt.
   Let the asset contract resolve the selected variant and audit its
   installed bytes. Keep a single bank payload authority in the Android
   view and make its address agree with any embedded catalog entries.
3. **Try stereo Vorbis q4 for mixes and q3 for grouped layers at 48 kHz.**
   Encoding policy has low complexity once profile selection exists.
   The existing decoder keeps section frame coordinates in
   their existing rate domain. The model gives about 348 MiB retained
   music and about 711 MiB saved versus the 1,059 MiB baseline if all
   497 candidates are confirmed. At that saving the 3,181 MiB APK set
   would be about 2.41 GiB, with other payloads held constant. Take both
   variants from the same mastered or grouped PCM render, after any
   wrap or soundtrack splice. Select a more conservative quality by
   cue when rehearsal exposes artifacts.
4. **Verify whole sections at the codec boundary and in the game.**
   Confirm exact decoded frame lengths and start alignment for every
   layer in one section. Exercise repeated loops, pickups, outgoing
   tails, bar-quantized transitions, and muted layers that enter during
   a loop. Listen to the summed arrangements level-matched against
   desktop and check sparse intros, cymbals, stereo cues, and dense
   fights on a representative Android device. A lower sample rate has
   medium to high complexity because the producer must translate onset,
   markers, musical end, and file end from the same section clock.
   Resample loops with periodic boundary context and use the same
   frame-count rule for every layer. Only approve mono where stereo
   placement and phase are expendable.
5. **Leave Opus for a later codec comparison.** High complexity.
   The 80 kb/s experiment adds only about 34 MiB of savings beyond
   stereo q3 on the retained corpus. The 64 kb/s result has more
   potential and needs stronger fidelity evidence. At those targets
   measure cold asset loads and multi-layer transitions on Android with
   the candidate runtime decoder. SFX PCM resampling has lower
   complexity and can be evaluated independently if a few more MiB
   matter.

No production assets or production code changed. There was no Android APK
rebuild or device playback in this investigation.
