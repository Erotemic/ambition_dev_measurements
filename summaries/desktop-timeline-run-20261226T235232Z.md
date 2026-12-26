# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `239df5589d2e` on `main` |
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

105 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     34.4      75    13.2    10.1    16.8    22.5    252.6
     21.2     116     8.7     6.8     9.2    17.2    174.1
     22.3      49    20.8    15.3    49.0   162.5    162.5
      8.2      35    13.2     5.4    10.7   150.8    150.8
     35.4      82    12.4    11.0    18.2    49.8     86.6
     33.4     101    10.5    10.1    15.6    24.6     76.8
     23.3      80    12.4    11.2    22.0    27.4     74.6
     12.2     140     7.2     6.6     7.8    10.8     61.1
```

Full series: `frame_times.csv`.

37 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   40.888s     252.6 ms
   27.555s     174.1 ms
   28.586s     162.5 ms
   15.043s     150.8 ms
   14.892s     118.4 ms
   42.264s      86.5 ms
   40.416s      76.8 ms
   29.443s      74.6 ms
   18.321s      61.1 ms
   69.697s      53.3 ms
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
    8       69     True  central_hub_complex -> primeval_trailhead
    9       24     True  primeval_trailhead -> primeval_treetops
   10       27     True  primeval_treetops -> primeval_canopy
   11        0     True  primeval_canopy -> primeval_tyrant_hall
   12        0     True  primeval_tyrant_hall -> primeval_canopy
   13       25     True  primeval_canopy -> primeval_treetops
   14       39     True  primeval_treetops -> primeval_trailhead
   15        0     True  primeval_trailhead -> central_hub_complex
   16        0     True  central_hub_complex -> character_gallery_foyer
```

Frames over 33.4 ms AFTER the last transition was logged (t=114.438s): **1**, worst 34.2 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1495 images / 483.8 MP in total; 140 were notable enough to print.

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
      7.2        5       2      1       0      1
     12.2        5       2      1       0      1
     17.2        5       2      1       0      1
     22.3        7       3      1       1      1
     27.3        6       2      1       0      1
     32.3        6       2      1       0      1
     37.4       10       2      1       0      1
     42.4       10       2      1       0      1
     47.5       10       2      1       0      1
     52.5        6       2      1       0      1
     57.5        6       2      1       0      1
     62.5        7       3      1       1      1
     67.6        6       2      1       0      1
     72.6        6       2      1       0      1
     77.6        6       2      1       0      1
     82.6        6       2      1       0      1
     87.7        6       2      1       0      1
     92.7        6       2      1       0      1
     97.7        6       2      1       0      1
    102.8        7       3      1       1      1
    107.8        8       2      1       0      1
    112.8        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=7.2s.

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

Peak active portal capture rigs: **0** of 0 at t=7.2s.

```text
        t  rigs  active  budget
      7.2     0       0  captures<=2
     15.2     0       0  captures<=2
     23.3     0       0  captures<=2
     31.3     0       0  captures<=2
     39.4     0       0  captures<=2
     47.5     0       0  captures<=2
     55.5     0       0  captures<=2
     63.6     0       0  captures<=2
     71.6     0       0  captures<=2
     79.6     0       0  captures<=2
     87.7     0       0  captures<=2
     95.7     0       0  captures<=2
    103.8     0       0  captures<=2
    111.8     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 576px) at t=35.4s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2379        0        0
       end       4096        3504        1        1
      peak       4096        3504      131        1
```

Peak sprites: **145** (24 visible), text2d 80, per-view projections 45 at t=25.3s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5423** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.035         10.950       91  render/main_transparent_pass_3d/elapsed_gpu
         0.556          2.798      105  render/ui/elapsed_gpu
         0.503          1.332      105  render/upscaling/elapsed_gpu
         0.155          0.462       91  render/main_transparent_pass_3d/elapsed_cpu
         0.142          0.749      105  render/main_opaque_pass_2d/elapsed_gpu
         0.026          0.067      105  render/ui/elapsed_cpu
         0.018          0.034       91  render/early_mesh_preprocessing/elapsed_gpu
         0.017          0.041      105  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.021       91  render/bin_unpacking/elapsed_cpu
         0.003          0.017      105  render/upscaling/elapsed_cpu
         0.003          0.008       91  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.006       91  render/bin_unpacking/elapsed_gpu
         0.002          0.004       91  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.003       91  render/main_opaque_pass_3d/elapsed_gpu
         0.001          0.003      105  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.005      105  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6560533.011   10667576.000       91  render/main_transparent_pass_3d/fragment_shader_invocations
    704783.352    4776624.000      105  render/ui/fragment_shader_invocations
     76427.581     332928.000      105  render/main_opaque_pass_2d/fragment_shader_invocations
     19798.670      23971.000       91  render/main_transparent_pass_3d/vertex_shader_invocations
      9898.648      11985.000       91  render/main_transparent_pass_3d/clipper_invocations
      2155.110       4317.000       91  render/main_transparent_pass_3d/clipper_primitives_out
       614.876        922.000      105  render/ui/vertex_shader_invocations
       306.438        460.000      105  render/ui/clipper_primitives_out
       306.438        460.000      105  render/ui/clipper_invocations
       125.187        256.000       91  render/early_mesh_preprocessing/compute_shader_invocations
         3.867          4.000      105  render/main_opaque_pass_2d/vertex_shader_invocations
         1.867          2.000      105  render/main_opaque_pass_2d/clipper_invocations
         1.867          2.000      105  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      105  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      105  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      105  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      105  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       91  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       91  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       91  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       91  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       91  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 10514 frames, summing to 10.05ms:

```text
    2.70 ms   26.9%  outside
    2.69 ms   26.8%  Update
    2.25 ms   22.4%  PreUpdate
    1.89 ms   18.8%  PostUpdate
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
    2.70     7.16     2.65   outside
    2.69     6.12     2.27   Update
    2.25     6.95     3.09   PreUpdate
    1.89     3.72     1.97   PostUpdate
    0.29     0.45     1.56   Last
    0.11     0.26     2.49   First
    0.06     0.16     2.73   RunFixedMainLoop
    0.04     0.07     1.72   SpawnScene
    0.02     0.05     2.34   StateTransition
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
  99.5%  the game itself
   0.5%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.5%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  79.7%  game binary + its Rust/C deps
  18.1%  kernel
   2.1%  GPU driver / graphics stack
   0.1%  audio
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
     2.11%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.95%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.79%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.78%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.53%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.43%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.05%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.93%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.76%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::floor::Floor1 as symphonia_codec_vorbis::floor::Floor>::synthesis                                              
     0.73%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.70%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.66%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.62%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.54%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.51%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.50%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.50%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.49%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.48%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.47%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.46%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.45%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.45%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.45%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.44%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.42%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.41%  ambition_game_b  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.40%  Compute Task Po  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     0.40%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.39%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::unbounded::Unbounded<async_task::runnable::Runnable>>::pop                                                           
     0.38%  ambition_game_b  ambition_game_bin              [.] <&mut bincode::de::Deserializer<bincode::de::read::SliceReader, bincode::config::WithOtherLimit<bincode::config::WithOtherTrailing<binco
     0.38%  ambition_game_b  ambition_game_bin              [.] <antlr_rust::parser_atn_simulator::ParserATNSimulator>::closure_work::<antlr_rust::parser::BaseParser<yarnspinner_compiler::parser::gene
     0.37%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.36%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_core::dsp::mdct::Imdct>::imdct                                                                                               
     0.35%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
```

## Assets and render resources

- Decoded images: 82 → 1495 (483.8 MP, 1935.4 MB of decode work).
- Images resident at end: 440.
- **Resident image BYTES at end: 1935.4 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 30 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **383 images (139.9 MP)** at 25.6s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 14 notable decode(s) (32.7 MP) landed AFTER the first `room-loaded` (frame 2008) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   3.1MP  f   2033  content://ambition_shared/__art/bundles/3a35675343ec1903544d18ce5c8fe30d1262024309d84cf551af46abb4869e8b/runtime/full/sprites/full/cove_cave_spritesheet.png
   1.0MP  f   2035  content://ambition_shared/__art/bundles/8973e5d4310a03669c3dc2d33afe8d3d032df6b20528eaef4efd2ed8ba8391cb/runtime/full/sprites/full/fantasy_cave_mountain_falls_spritesheet.png
   5.2MP  f   2038  content://ambition_shared/__art/bundles/6f87993a56ca1f27a11d99861f0199d586df08f9134c71c62c25a57c16876fc6/runtime/full/sprites/full/fantasy_fell_bank_spritesheet.png
   3.8MP  f   2042  content://ambition_shared/__art/bundles/7017a18272e783c4dc6d217048e5cf58b86926d329f325f46850feaab88c4f31/runtime/full/sprites/full/fantasy_ridge_buttress_spritesheet.png
   1.6MP  f   2046  content://ambition_shared/__art/bundles/ae88421f7e16d117dc300cb7a4c3e0a41b1d5e07d54f230f5509c5591f0d46ae/runtime/full/sprites/full/fantasy_workshop_roof_spritesheet.png
   1.4MP  f   2048  content://ambition_shared/__art/bundles/dfa30a1f607e541412a24db0937b23aa1fffae3347517354ef747d7bb2ebbc07/runtime/full/sprites/full/interdimensional_gate_portal_spritesheet.png
   2.4MP  f   2049  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   4.4MP  f   2049  content://ambition_shared/__art/bundles/dfa30a1f607e541412a24db0937b23aa1fffae3347517354ef747d7bb2ebbc07/runtime/full/sprites/full/interdimensional_gate_ring_spritesheet.png
```

⚠ 114 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **10 of 140 notable decodes landed during SETTLED play** (13.8 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   2.4MP  at 106.999s  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   1.9MP  at 107.016s  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  at 65.175s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_near_background.png
   1.6MP  at 67.854s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_near_background.png
   1.3MP  at 106.986s  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   1.0MP  at 65.161s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_far_backplate.png
   1.0MP  at 65.161s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_sky.png
   1.0MP  at 65.175s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_foreground.png
   1.0MP  at 67.840s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_sky.png
   1.0MP  at 67.840s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_far_backplate.png
```

Textures decoded more than once:

```text
   3x  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   3x  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_near_background.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/lab_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/lab_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/lab_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/lab_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/alarm_sky.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1203208 bytes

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

