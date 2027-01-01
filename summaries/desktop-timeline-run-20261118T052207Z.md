# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `cd20bb47f057` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.98.0 (88d9e12ae 2026-08-18)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-202-generic #212-Ubuntu SMP Thu Oct 15 16:49:38 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `n/a` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393480 kB

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Auto` | `Fifo` |

**REFRESH/CAP-LIMITED BENCHMARK:** VSync (`Fifo`) and/or a frame
cap were active. Steady FPS near the monitor refresh rate is
not the game's uncapped throughput. Native hotspot and stall
measurements are still informative.

## Renderer

```text
AdapterInfo { name: "Intel(R) HD Graphics 630 (KBL GT2)", vendor: 32902, device: 22811, device_type: IntegratedGpu, device_pci_bus_id: "0000:00:02.0", driver: "Intel open-source Mesa driver", driver_info: "Mesa 23.2.1-1ubuntu3.1~22.04.4", backend: Vulkan, subgroup_min_size: 8, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **69.2s**.

## Frame time

60 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      7.3      52    27.4    16.9    21.0    60.3    531.8
      8.5      45    34.5    16.6   116.8   385.3    385.3
      9.5       8    82.2    46.5   266.8   266.8    266.8
     62.2      32    31.6    16.7    84.7   195.5    195.5
     10.6      39    26.0    18.1    43.1   195.3    195.3
      4.9      45    22.2    16.8    25.8   150.5    150.5
     50.1      50    21.6    17.8    28.5   147.2    147.2
     51.1      42    22.4    17.6    30.4   145.4    145.4
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   11.204s     531.7 ms
   12.765s     381.9 ms
   12.383s     356.2 ms
   13.224s     266.9 ms
   14.217s     195.4 ms
   12.957s     192.2 ms
    7.935s     151.7 ms
   12.027s     116.7 ms
   16.961s     112.0 ms
    8.047s     111.9 ms
```

Full list: `frame_spikes.csv`.

## Room reveal

Placeholder rectangles drawn (an actor resolved no sprite), counted over the whole run. The hall reveal fired one hundred and eleven of these on 2026-09-01 and they were the campaign's main evidence:

```text
  never materialized      0   nothing decoded its sheet
  retired                 0   decoded, then dropped by a quality change — a re-realization owed, not art nobody asked for
  undeclared              0   no loaded content declares the name (typo, or art not published)
  total                   0
```

Room transitions, and how long the cover held for art:

```text
  seq  wait_ms  covered  move
    1      169     True  central_hub_complex -> math_gate_hall
    2       18     True  math_gate_hall -> math_town_street
    3       17     True  math_town_street -> math_hotel_lobby
```

Frames over 33.4 ms AFTER the last transition was logged (t=65.163s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1282 images / 462.0 MP in total; 103 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 8 image(s), 28.0 MP
  unknown                  5    21.3 MP
  vanity-card              1     3.0 MP
  boss-sheet               1     2.5 MP
  fx-sheet                 1     1.2 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.8        4       3      1       0      1
      5.9        4       3      1       0      1
      9.5        6       4      1       1      1
     12.6        8       6      1       3      1
     15.6        6       4      1       1      1
     18.6        6       4      1       1      1
     21.7        6       4      1       1      1
     24.7        6       4      1       1      1
     27.8        6       4      1       1      1
     30.8        6       4      1       1      1
     33.9        6       4      1       1      1
     37.0        6       4      1       1      1
     40.0        5       3      1       0      1
     43.0        5       3      1       0      1
     46.0        5       3      1       0      1
     49.1        5       3      1       0      1
     52.1        5       3      1       0      1
     55.1        5       3      1       0      1
     58.1        5       3      1       0      1
     61.2        7       5      1       2      1
     64.2        5       3      1       0      1
```

Peak world-rendering cameras: **1** at t=2.8s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=2.8s.

```text
        t  rigs  active  budget
      2.8     0       0  captures<=2
      8.5     0       0  captures<=2
     13.6     0       0  captures<=2
     18.6     0       0  captures<=2
     23.7     0       0  captures<=2
     28.8     0       0  captures<=2
     33.9     0       0  captures<=2
     39.0     0       0  captures<=2
     44.0     0       0  captures<=2
     49.1     0       0  captures<=2
     54.1     0       0  captures<=2
     59.2     0       0  captures<=2
     64.2     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **3** (largest dimension 341px) at t=12.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1715        0        0
       end       8192        2465        2        1
      peak       8192        2465       18        1
```

Entity count rose by 6144 and then held flat at 8192 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **531** (215 visible), text2d 53, per-view projections 22 at t=53.1s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4065** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.108          1.825       59  render/msaa_writeback/elapsed_gpu
         0.617          5.818       59  render/ui/elapsed_gpu
         0.462          0.670       59  render/upscaling/elapsed_gpu
         0.263          0.557       55  render/main_opaque_pass_2d/elapsed_gpu
         0.022          0.087       59  render/ui/elapsed_cpu
         0.022          0.049       55  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.018       59  render/msaa_writeback/elapsed_cpu
         0.004          0.009       59  render/upscaling/elapsed_cpu
         0.001          0.003       59  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.005       59  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    871793.627   13408752.000       59  render/ui/fragment_shader_invocations
     88950.691      95008.000       55  render/main_opaque_pass_2d/fragment_shader_invocations
       781.797       2378.000       59  render/ui/vertex_shader_invocations
       389.898       1188.000       59  render/ui/clipper_primitives_out
       389.898       1188.000       59  render/ui/clipper_invocations
         4.000          4.000       55  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       55  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       55  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       59  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       59  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       59  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       59  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
--no-tracy was passed; no per-system or per-render-pass timings were collected
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 2934 frames, summing to 20.94ms:

```text
    9.88 ms   47.2%  outside
    4.59 ms   21.9%  Update
    3.83 ms   18.3%  PreUpdate
    1.77 ms    8.4%  PostUpdate
    0.49 ms    2.4%  Last
    0.17 ms    0.8%  First
    0.12 ms    0.6%  RunFixedMainLoop
    0.05 ms    0.2%  SpawnScene
    0.03 ms    0.1%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    9.88    10.83     1.10   outside
    4.59     8.98     1.96   Update
    3.83    10.67     2.78   PreUpdate
    1.77     3.76     2.13   PostUpdate
    0.49     0.84     1.70   Last
    0.17     0.41     2.38   First
    0.12     0.31     2.58   RunFixedMainLoop
    0.05     0.09     1.90   SpawnScene
    0.03     0.05     1.85   StateTransition
```

⛔⛔ **THIS SPLIT IS NOT CPU WORK.** The game emitted `untrustworthy=render_blocking` for this run: the census attributes wall time between markers, so time spent BLOCKED on the GPU lands in whichever phase brackets it. A phase at 30% here may be waiting, not working, and nothing in the numbers distinguishes the two.

Use it for the frame TOTAL and for comparing one run against another taken the same way. To attribute CPU cost to a phase, take a run with no rendering — or get per-system zones, which need Tracy to actually connect.
```text
```

From `[census] phases`, which needs no profiler and works on every
platform that can write to stderr. `outside` is the gap between the end
of `Last` and the next `First`: present/vsync wait when windowed, the
runner loop when headless. A phase with no mark of its own is charged to
the phase before it, so these are frame shares rather than schedule
totals. Full series: `schedule_phases.csv`.

## Observer effect (what the profiler itself cost)

```text
  98.9%  the game itself
   1.1%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 98.9%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  75.0%  game binary + its Rust/C deps
  22.9%  kernel
   1.8%  GPU driver / graphics stack
   0.3%  audio
```

From `perf-report-by-dso.txt`, SELF time (`--no-children`), so the rows
partition the capture. If the top bucket is not the game binary, ranking
game symbols is ranking the wrong machine layer.

If present, active-match native reports exclude startup and results
screen time; see `match-window.json` for the selected interval.

This split is by SHARED OBJECT, not by thread: statically linked
profiler, allocator, and runtime code all report as the game binary.
Read it together with the observer-effect section above.

Top native symbols:

```text
     4.99%  sprite-sheet-wa  libc.so.6                      [.] __memcmp_avx2_movbe
     1.65%  sprite-sheet-wa  ambition_game_bin              [.] <alloc::collections::btree::map::BTreeMap<alloc::string::String, alloc::string::String>>::insert
     1.64%  ambition_game_b  [unknown]                      [.] 0000000000000000
     1.58%  sprite-sheet-wa  ambition_game_bin              [.] <alloc::collections::btree::node::NodeRef<alloc::collections::btree::node::marker::Mut, alloc::string::String, alloc::collections::btree
     1.46%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.43%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     1.20%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     1.12%  Compute Task Po  [unknown]                      [.] 0000000000000000
     1.12%  ambition_game_b  ambition_game_bin              [.] mi_theap_umalloc
     0.96%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     0.89%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     0.88%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2
     0.86%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     0.83%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::unbounded::Unbounded<async_task::runnable::Runnable>>::pop
     0.71%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.61%  ambition_game_b  [kernel.kallsyms]              [k] __irqentry_text_end
     0.57%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.54%  ambition_game_b  ambition_game_bin              [.] mi_free
     0.51%  sprite-sheet-wa  [kernel.kallsyms]              [k] copy_user_enhanced_fast_string
     0.50%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor
     0.47%  sprite-sheet-wa  ambition_game_bin              [.] <alloc::string::String as core::clone::Clone>::clone
     0.47%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::snapshot::PeerDigest>::bytes
     0.46%  Compute Task Po  [kernel.kallsyms]              [k] mem_cgroup_update_lru_size
     0.46%  IO Task Pool (1  ambition_game_bin              [.] png::filter::paeth::unfilter
     0.43%  Compute Task Po  ambition_game_bin              [.] <&mut bevy_sprite_render::mesh2d::material::extract_mesh_materials_2d<ambition_sprite_fx::SpriteFxMaterial> as core::ops::function::FnMu
     0.42%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.41%  Async Compute T  ambition_game_bin              [.] <core::str::pattern::StrSearcher>::new
     0.41%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks
     0.40%  IO Task Pool (0  ambition_game_bin              [.] symphonia_core::dsp::fft::no_simd::fft32
     0.39%  sprite-sheet-wa  libc.so.6                      [.] __memmove_avx_unaligned_erms
     0.39%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint
     0.39%  ambition_game_b  ambition_game_bin              [.] _mi_strnicmp
     0.39%  ambition_game_b  ambition_game_bin              [.] _mi_theap_realloc_zero
     0.38%  Compute Task Po  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     0.38%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len
```

## Assets and render resources

- Decoded images: 99 → 1294 (472.4 MP, 1889.7 MB of decode work).
- Images resident at end: 431.
- **Resident image BYTES at end: 1848.2 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **456 images (195.7 MP)** at 15.1s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 201) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 26 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **31 of 103 notable decodes landed during SETTLED play** (58.0 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
  15.5MP  at 11.281s  content://ambition_shared/__art/bundles/1e268dd77c85dbb473c7908e599c8ab6b15ff6577c75d862f3a086814aca696d/runtime/full/sprites/wolfenstein_parts.png
   8.6MP  at 11.488s  content://ambition_shared/__art/bundles/0b7fb3d19edca7acaf7deccfb69a979787912c59f6ac19877f985b6d0c159faa/runtime/full/sprites/perfect_cellular_automaton_parts.png
   1.6MP  at 11.506s  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_near_background.png
   1.6MP  at 11.544s  content://ambition_shared/backgrounds/parallax_layers/lab_near_background.png
   1.6MP  at 11.872s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.6MP  at 12.046s  content://ambition_shared/backgrounds/parallax_layers/eclipse_near_background.png
   1.6MP  at 12.238s  content://ambition_shared/backgrounds/parallax_layers/skybridge_near_background.png
   1.6MP  at 18.883s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 37.517s  content://ambition_shared/backgrounds/parallax_layers/math_undercroft_near_background.png
   1.3MP  at 11.506s  content://ambition_shared/__art/bundles/5b226ca12e1937b0991139bde786acf35f614a54f46fb6dee39a1c7faa322106/runtime/full/sprites/woolly_mammoth_spritesheet.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/__art/bundles/c53c2ae4998bbeb05bf0b348f4f34074b28bcea982da8f9c54acfa2e00e8dd4b/runtime/full/sprites/noether_parts.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 435948 bytes

## Files in the local capture directory and shareable archive

Raw `perf.data` and `tracy.trace` are retained in the local capture
directory but omitted from the default shareable archive. Use
`--include-raw-data` to include them in the archive.

| file | contents | local | archived |
| --- | --- | --- | --- |
| `summary.md` | this file | yes | yes |
| `metadata.txt / metadata.json` | build, commit, host, and capture settings | yes | yes |
| `host-environment.txt` | CPU, GPU, DRM nodes, Vulkan ICDs, graphics env overrides | yes | yes |
| `timeline.md` | per-window perf symbols labelled with the game's own log markers | yes | yes |
| `frame_times.csv` | per-census-window frame-time percentiles | yes | yes |
| `frame_spikes.csv` | every frame over 33.4ms, with its wall-clock second | yes | yes |
| `frame_windows.csv` | the always-on 5s frame census | yes | yes |
| `camera_views.csv` | one row per camera per sample: role, target, size, layers | yes | yes |
| `view_totals.csv` | camera/active/world-rendering/offscreen counts per sample | yes | yes |
| `runtime_census.csv` | entity, archetype, component, body, and player counts | yes | yes |
| `draw_census.csv` | sprite/text/projection population and visibility | yes | yes |
| `render_target_census.csv` | offscreen image targets and their bytes | yes | yes |
| `render_diagnostics.csv` | Bevy per-pass CPU/GPU times and pipeline statistics | yes | yes |
| `portal_activity.csv` | portal capture rigs and the budget bounding them | yes | yes |
| `asset_activity.csv` | cumulative decode work and resident images | yes | yes |
| `image_decodes.csv` | every notable texture decode, with its path | yes | yes |
| `image_arrivals.csv` | images reaching Assets<Image> per census window | yes | yes |
| `world_events.csv` | room loads and session starts/ends, with game time | yes | yes |
| `schedule_census.csv` | registered system counts per sample | yes | yes |
| `schedule_phases.csv` | per-frame milliseconds in each main-schedule phase | yes | yes |
| `tracy_summary.md / tracy_zones.csv` | per-Bevy-system and per-render-pass zones | no | no |
| `tracy_zone_windows.csv` | the same zones bucketed into time windows | no | no |
| `tracy.trace` | the raw Tracy trace, for the GUI | no | no |
| `alloc_by_span.csv` | perf_probe: allocations per Bevy system / tracing span | no | no |
| `churn_by_site.csv` | perf_probe: spawns, despawns, inserts, removes per source line | no | no |
| `changes_by_site.csv` | perf_probe: component and resource values marked changed, per source line | no | no |
| `perf_windows/` | one flat perf report per time slice | yes | yes |
| `perf_report.txt` | whole-run flat perf report | yes | yes |
| `perf-report-active.txt` | native symbols restricted to the live-match interval | no | no |
| `perf-report-active-by-dso.txt` | live-match-only shared-object CPU proportions | no | no |
| `perf-report-active-by-thread.txt` | live-match-only thread CPU proportions | no | no |
| `match-window.json` | primary pass live-start/end markers and native filter bounds | no | no |
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | no | no |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |
