# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `b08061971b03` on `main` |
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
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393468 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | 4 |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | ? |
| Tracy collector RAM limit (MiB) | ? |
| collector save threshold | 10% of system RAM |
| exporter RAM limit (MiB) | auto |

Tracy runtime scopes, when enabled, cover the launched game and collector
separately after compilation. Attached games are outside these scopes.
Limits and scope results are in `tracy-runtime-memory.txt`; host memory
snapshots are in `memory-*.txt`.

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Off` | `Immediate` |

VSync and frame cap were off in all sampled rows.

## Renderer

```text
AdapterInfo { name: "Intel(R) HD Graphics 630 (KBL GT2)", vendor: 32902, device: 22811, device_type: IntegratedGpu, device_pci_bus_id: "0000:00:02.0", driver: "Intel open-source Mesa driver", driver_info: "Mesa 23.2.1-1ubuntu3.1~22.04.4", backend: Vulkan, subgroup_min_size: 8, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **120.6s**.

## Frame time

108 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     20.5     118     8.5     6.6     8.7    14.2    196.6
      7.5      17    19.8     5.6    91.5   157.1    157.1
     21.5      53    19.2    14.8    41.3    56.6    153.5
     22.5      74    13.5    11.5    20.7    34.0     85.2
     33.6      89    11.2    10.0    17.6    68.5     72.8
     11.5     140     7.2     6.7     8.3    11.2     59.5
     34.6      96    10.5     9.9    15.8    36.1     51.7
    104.0      71    14.1    13.1    22.5    24.8     48.4
```

Full series: `frame_times.csv`.

35 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   24.577s     196.5 ms
   12.031s     157.1 ms
   25.572s     153.6 ms
   11.874s      91.5 ms
   26.536s      85.2 ms
   37.413s      72.7 ms
   37.789s      68.4 ms
   15.300s      59.4 ms
   25.366s      56.5 ms
   25.419s      52.9 ms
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
    1        0     True  central_hub_complex -> central_hub_complex
    2        0     True  central_hub_complex -> character_gallery_foyer
    3        0     True  character_gallery_foyer -> hall_of_characters_passage
    4        0     True  hall_of_characters_passage -> hall_of_characters
    5        0     True  hall_of_characters -> hall_of_characters_passage
    6        0     True  hall_of_characters_passage -> character_gallery_foyer
    7        0     True  character_gallery_foyer -> central_hub_complex
    8      108     True  central_hub_complex -> primeval_trailhead
    9       22     True  primeval_trailhead -> primeval_treetops
   10       22     True  primeval_treetops -> primeval_canopy
   11        0     True  primeval_canopy -> primeval_tyrant_hall
   12        0     True  primeval_tyrant_hall -> primeval_canopy
   13       23     True  primeval_canopy -> primeval_treetops
   14       40     True  primeval_treetops -> primeval_trailhead
   15        0     True  primeval_trailhead -> central_hub_complex
   16        0     True  central_hub_complex -> character_gallery_foyer
   17        0     True  character_gallery_foyer -> hall_of_characters_passage
   18        0     True  hall_of_characters_passage -> hall_of_characters
```

Frames over 33.4 ms AFTER the last transition was logged (t=119.624s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1484 images / 484.0 MP in total; 177 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 16 image(s), 69.1 MP
  character-sheet          5    41.8 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      6.5        5       2      1       0      1
     11.5        5       2      1       0      1
     16.5        5       2      1       0      1
     21.5        7       3      1       1      1
     26.6        6       2      1       0      1
     31.6        6       2      1       0      1
     36.6       10       6      1       4      1
     41.6       10       2      1       0      1
     46.6       10       2      1       0      1
     51.7        6       2      1       0      1
     56.7        6       2      1       0      1
     61.7        7       3      1       1      1
     66.8        6       2      1       0      1
     71.8        6       2      1       0      1
     76.8        6       2      1       0      1
     81.9        6       2      1       0      1
     86.9        8       4      1       2      1
     91.9        8       2      1       0      1
     96.9        6       2      1       0      1
    102.0        7       3      1       1      1
    107.0        6       2      1       0      1
    112.0        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=6.5s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=6.5s.

```text
        t  rigs  active  budget
      6.5     0       0  captures<=2
     15.5     0       0  captures<=2
     24.5     0       0  captures<=2
     33.6     0       0  captures<=2
     42.6     0       0  captures<=2
     51.7     0       0  captures<=2
     60.7     0       0  captures<=2
     69.8     0       0  captures<=2
     78.9     0       0  captures<=2
     87.9     0       0  captures<=2
     96.9     0       0  captures<=2
    106.0     0       0  captures<=2
    115.1     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 576px) at t=34.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2379        0        0
       end       4096        3513      131        1
      peak       4096        3513      131        1
```

Peak sprites: **145** (24 visible), text2d 80, per-view projections 45 at t=24.5s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5423** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         2.962         10.781       94  render/main_transparent_pass_3d/elapsed_gpu
         0.628          2.704      108  render/ui/elapsed_gpu
         0.503          0.852      107  render/upscaling/elapsed_gpu
         0.161          0.566       94  render/main_transparent_pass_3d/elapsed_cpu
         0.138          0.716      108  render/main_opaque_pass_2d/elapsed_gpu
         0.027          0.094      108  render/ui/elapsed_cpu
         0.019          0.053       94  render/early_mesh_preprocessing/elapsed_gpu
         0.017          0.047      108  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.029      107  render/upscaling/elapsed_cpu
         0.003          0.028       94  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.009       94  render/bin_unpacking/elapsed_cpu
         0.003          0.017       94  render/bin_unpacking/elapsed_gpu
         0.002          0.017       94  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.017       94  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.003      108  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004      108  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6462137.532   10659296.000       94  render/main_transparent_pass_3d/fragment_shader_invocations
    783648.778    4779316.000      108  render/ui/fragment_shader_invocations
     76512.889     332928.000      108  render/main_opaque_pass_2d/fragment_shader_invocations
     19749.468      24043.000       94  render/main_transparent_pass_3d/vertex_shader_invocations
      9874.064      12021.000       94  render/main_transparent_pass_3d/clipper_invocations
      2165.936       4353.000       94  render/main_transparent_pass_3d/clipper_primitives_out
       612.537        922.000      108  render/ui/vertex_shader_invocations
       305.278        460.000      108  render/ui/clipper_primitives_out
       305.278        460.000      108  render/ui/clipper_invocations
       122.553        256.000       94  render/early_mesh_preprocessing/compute_shader_invocations
         3.843          4.000      108  render/main_opaque_pass_2d/vertex_shader_invocations
         1.861          2.000      108  render/main_opaque_pass_2d/clipper_invocations
         1.861          2.000      108  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      108  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      108  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      108  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      108  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       94  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       94  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       94  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       94  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       94  render/main_opaque_pass_3d/clipper_invocations
```

- CPU pass timings: **measured** (8 spans).
- GPU pass timings: **measured** (8 spans).
- Pipeline statistics: **measured** (22 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
--no-tracy was passed; no per-system or per-render-pass timings were collected
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 10882 frames, summing to 9.98ms:

```text
    2.68 ms   26.9%  Update
    2.66 ms   26.7%  outside
    2.20 ms   22.0%  PreUpdate
    1.92 ms   19.3%  PostUpdate
    0.29 ms    2.9%  Last
    0.11 ms    1.1%  First
    0.06 ms    0.6%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.68     6.23     2.32   Update
    2.66     7.10     2.67   outside
    2.20     6.82     3.10   PreUpdate
    1.92     3.79     1.97   PostUpdate
    0.29     0.43     1.52   Last
    0.11     0.27     2.50   First
    0.06     0.16     2.75   RunFixedMainLoop
    0.04     0.07     1.71   SpawnScene
    0.02     0.05     2.39   StateTransition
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
  99.2%  the game itself
   0.8%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.2%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  77.1%  game binary + its Rust/C deps
  20.6%  kernel
   2.0%  GPU driver / graphics stack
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
     2.40%  Compute Task Po  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     2.28%  Compute Task Po  ambition_game_bin               [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                 
     2.26%  ambition_game_b  [unknown]                       [.] 0000000000000000                                                                                                                       
     2.25%  Compute Task Po  [unknown]                       [.] 0000000000000000                                                                                                                       
     2.18%  Compute Task Po  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                
     1.49%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run           
     1.21%  ambition_game_b  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     0.73%  Compute Task Po  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::intersection                                                                                               
     0.68%  ambition_game_b  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.67%  ambition_game_b  libc.so.6                       [.] __memcmp_avx2_movbe                                                                                                                    
     0.66%  Compute Task Po  [kernel.kallsyms]               [k] psi_group_change                                                                                                                       
     0.65%  Compute Task Po  ambition_game_bin               [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                               
     0.63%  IO Task Pool (1  ambition_game_bin               [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                               
     0.63%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                 
     0.56%  IO Task Pool (0  ambition_game_bin               [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                               
     0.55%  Compute Task Po  [kernel.kallsyms]               [k] entry_SYSCALL_64_after_hwframe                                                                                                         
     0.54%  Compute Task Po  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.52%  content-look     [kernel.kallsyms]               [k] __d_lookup_rcu                                                                                                                         
     0.51%  ambition_game_b  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                
     0.48%  ambition_game_b  ambition_game_bin               [.] mi_free                                                                                                                                
     0.48%  IO Task Pool (1  ambition_game_bin               [.] <fdeflate::decompress::Decompressor>::read                                                                                             
     0.46%  Compute Task Po  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     0.45%  ambition_game_b  [kernel.kallsyms]               [k] psi_group_change                                                                                                                       
     0.45%  ambition_game_b  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     0.44%  Async Compute T  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     0.41%  Compute Task Po  [kernel.kallsyms]               [k] entry_SYSCALL_64                                                                                                                       
     0.38%  IO Task Pool (0  ambition_game_bin               [.] <fdeflate::decompress::Decompressor>::read                                                                                             
     0.37%  IO Task Pool (1  ambition_game_bin               [.] <symphonia_codec_vorbis::floor::Floor1 as symphonia_codec_vorbis::floor::Floor>::synthesis                                             
     0.35%  Async Compute T  ambition_game_bin               [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                   
     0.35%  Compute Task Po  ambition_game_bin               [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#
     0.33%  threaded-ml      [kernel.kallsyms]               [k] rt_mutex_slowlock_block.constprop.0                                                                                                    
     0.33%  ambition_game_b  ambition_game_bin               [.] blake3_hash_many_avx2                                                                                                                  
     0.30%  IO Task Pool (1  ambition_game_bin               [.] symphonia_core::dsp::fft::no_simd::transform                                                                                           
     0.30%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                         
     0.30%  IO Task Pool (1  ambition_game_bin               [.] <symphonia_core::dsp::mdct::Imdct>::imdct                                                                                              
```

## Assets and render resources

- Decoded images: 82 → 1619 (620.9 MP, 2483.8 MB of decode work).
- Images resident at end: 512.
- **Resident image BYTES at end: 1936.2 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 36 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **383 images (139.9 MP)** at 23.4s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 16 notable decode(s) (40.2 MP) landed AFTER the first `room-loaded` (frame 2000) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   3.1MP  f   2020  content://ambition_shared/__art/bundles/3a35675343ec1903544d18ce5c8fe30d1262024309d84cf551af46abb4869e8b/runtime/full/sprites/full/cove_cave_spritesheet.png
   1.0MP  f   2023  content://ambition_shared/__art/bundles/8973e5d4310a03669c3dc2d33afe8d3d032df6b20528eaef4efd2ed8ba8391cb/runtime/full/sprites/full/fantasy_cave_mountain_falls_spritesheet.png
   5.2MP  f   2026  content://ambition_shared/__art/bundles/6f87993a56ca1f27a11d99861f0199d586df08f9134c71c62c25a57c16876fc6/runtime/full/sprites/full/fantasy_fell_bank_spritesheet.png
   1.3MP  f   2030  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   3.8MP  f   2030  content://ambition_shared/__art/bundles/7017a18272e783c4dc6d217048e5cf58b86926d329f325f46850feaab88c4f31/runtime/full/sprites/full/fantasy_ridge_buttress_spritesheet.png
   2.4MP  f   2032  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   1.9MP  f   2033  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  f   2033  content://ambition_shared/__art/bundles/ae88421f7e16d117dc300cb7a4c3e0a41b1d5e07d54f230f5509c5591f0d46ae/runtime/full/sprites/full/fantasy_workshop_roof_spritesheet.png
```

⚠ 151 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **10 of 177 notable decodes landed during SETTLED play** (13.8 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   2.4MP  at 103.874s  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   1.9MP  at 103.874s  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  at 62.691s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_near_background.png
   1.6MP  at 65.342s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_near_background.png
   1.3MP  at 103.858s  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   1.0MP  at 62.678s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_foreground.png
   1.0MP  at 62.690s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_sky.png
   1.0MP  at 62.691s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_far_backplate.png
   1.0MP  at 65.325s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_sky.png
   1.0MP  at 65.342s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_far_backplate.png
```

Textures decoded more than once:

```text
   3x  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   3x  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   3x  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_near_background.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_foreground.png
   2x  content://ambition_shared/__art/bundles/9e2c9173aca1cf1023fe42d04159d496acbd67b603bfb6bde8cd5d46728f715a/runtime/full/sprites/full/bad_apple_spritesheet.png
   2x  content://ambition_shared/__art/bundles/bcb746c74c41f414a12ee513330133d284859fb21dc03a33c4d71fcdadbc217e/runtime/full/sprites/full/black_caiman_parts.png
   2x  content://ambition_shared/__art/bundles/eccf917eb4fc99255ae2166acb7ed7ceec3d52586cebbac98cce70c877339fff/runtime/full/sprites/full/brainstorm_spritesheet.png
   2x  content://ambition_shared/__art/bundles/adb8bcdf1beb7108e76fd2a4aee498ef1809cf7613e9dc438b5ad5c36a9d710b/runtime/full/sprites/full/anchoring_bias_spritesheet.png
   2x  content://ambition_shared/__art/bundles/32d0db9d3420e10a040d94f822c5ec87f0f719208addfd5eda6ab1abb75498ef/runtime/full/sprites/full/living_statue_spritesheet.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1201420 bytes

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

