# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `05ccd1ca465f` on `main` |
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

Observed span of the game's own log: **120.9s**.

## Frame time

102 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     18.2      90    11.2     6.7    13.4   131.7    205.3
     19.2      70    14.4     7.6    41.9    49.9    167.1
      5.1      52     9.8     5.6     8.8    88.0    129.5
     20.2      68    14.8    13.0    20.0    30.0     98.4
     31.2      90    11.2     9.9    17.9    68.3     71.9
     60.4      51    20.1    16.8    37.3    66.9     66.9
     32.2      90    11.2    10.6    18.1    38.2     57.5
     62.4      61    16.4    15.3    31.9    32.8     47.1
```

Full series: `frame_times.csv`.

39 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   30.499s     205.3 ms
   31.916s     166.7 ms
   17.933s     132.2 ms
   30.630s     131.7 ms
   32.562s      95.4 ms
   17.801s      86.8 ms
   43.423s      75.6 ms
   43.762s      68.3 ms
   72.619s      66.8 ms
   31.089s      65.6 ms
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
    1        0     True  central_hub_complex -> character_gallery_foyer
    2        0     True  character_gallery_foyer -> hall_of_characters_passage
    3        0     True  hall_of_characters_passage -> hall_of_characters
    4        0     True  hall_of_characters -> hall_of_characters_passage
    5        0     True  hall_of_characters_passage -> character_gallery_foyer
    6        0     True  character_gallery_foyer -> central_hub_complex
    7       89     True  central_hub_complex -> primeval_trailhead
    8       24     True  primeval_trailhead -> primeval_treetops
    9       35     True  primeval_treetops -> primeval_canopy
   10        0     True  primeval_canopy -> primeval_tyrant_hall
   11        0     True  primeval_tyrant_hall -> primeval_canopy
   12       26     True  primeval_canopy -> primeval_treetops
   13       34     True  primeval_treetops -> primeval_trailhead
   14        0     True  primeval_trailhead -> central_hub_complex
   15        0     True  central_hub_complex -> character_gallery_foyer
```

Frames over 33.4 ms AFTER the last transition was logged (t=117.654s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1496 images / 484.6 MP in total; 140 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 12 image(s), 59.4 MP
  character-sheet          5    41.8 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.1        5       2      1       0      1
      9.1        5       2      1       0      1
     14.2        5       2      1       0      1
     19.2        7       3      1       1      1
     24.2        6       2      1       0      1
     29.2        6       2      1       0      1
     34.2       10       2      1       0      1
     39.3       10       2      1       0      1
     44.3       10       2      1       0      1
     49.3        6       2      1       0      1
     54.3        6       2      1       0      1
     59.4        7       3      1       1      1
     64.4        6       2      1       0      1
     69.4        6       2      1       0      1
     74.4        6       2      1       0      1
     79.5        6       2      1       0      1
     84.5        8       4      1       2      1
     89.5        8       4      1       2      1
     94.6        6       2      1       0      1
     99.6        7       3      1       1      1
    104.6        8       4      1       2      1
```

Peak world-rendering cameras: **1** at t=4.1s.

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

Peak active portal capture rigs: **0** of 0 at t=4.1s.

```text
        t  rigs  active  budget
      4.1     0       0  captures<=2
     12.2     0       0  captures<=2
     20.2     0       0  captures<=2
     28.2     0       0  captures<=2
     36.2     0       0  captures<=2
     44.3     0       0  captures<=2
     52.3     0       0  captures<=2
     60.4     0       0  captures<=2
     68.4     0       0  captures<=2
     76.5     0       0  captures<=2
     84.5     0       0  captures<=2
     92.5     0       0  captures<=2
    100.6     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 576px) at t=32.2s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2387        0        0
       end       4096        3541        1        1
      peak       4096        3541      134        1
```

Peak sprites: **145** (23 visible), text2d 100, per-view projections 44 at t=22.2s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5426** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.072         10.757       88  render/main_transparent_pass_3d/elapsed_gpu
         0.675          2.811      102  render/ui/elapsed_gpu
         0.506          0.861      102  render/upscaling/elapsed_gpu
         0.169          0.566       88  render/main_transparent_pass_3d/elapsed_cpu
         0.152          0.543      102  render/main_opaque_pass_2d/elapsed_gpu
         0.026          0.064      102  render/ui/elapsed_cpu
         0.019          0.059       88  render/early_mesh_preprocessing/elapsed_gpu
         0.018          0.057      102  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.014       88  render/early_mesh_preprocessing/elapsed_cpu
         0.004          0.016       88  render/bin_unpacking/elapsed_cpu
         0.004          0.023      102  render/upscaling/elapsed_cpu
         0.003          0.017       88  render/bin_unpacking/elapsed_gpu
         0.002          0.006       88  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.020      102  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.003       88  render/main_opaque_pass_3d/elapsed_gpu
         0.001          0.005      102  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6615021.545   10945736.000       88  render/main_transparent_pass_3d/fragment_shader_invocations
    846137.961    4776528.000      102  render/ui/fragment_shader_invocations
     73745.882      95008.000      102  render/main_opaque_pass_2d/fragment_shader_invocations
     20224.000      25403.000       88  render/main_transparent_pass_3d/vertex_shader_invocations
     10111.318      12701.000       88  render/main_transparent_pass_3d/clipper_invocations
      2310.068       4517.000       88  render/main_transparent_pass_3d/clipper_primitives_out
       623.922       1654.000      102  render/ui/vertex_shader_invocations
       310.961        826.000      102  render/ui/clipper_primitives_out
       310.961        826.000      102  render/ui/clipper_invocations
       132.364        256.000       88  render/early_mesh_preprocessing/compute_shader_invocations
         3.863          4.000      102  render/main_opaque_pass_2d/vertex_shader_invocations
         1.863          2.000      102  render/main_opaque_pass_2d/clipper_invocations
         1.863          2.000      102  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      102  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      102  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      102  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      102  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       88  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       88  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       88  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       88  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       88  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 9993 frames, summing to 10.26ms:

```text
    2.81 ms   27.4%  Update
    2.68 ms   26.1%  outside
    2.35 ms   22.9%  PreUpdate
    1.89 ms   18.4%  PostUpdate
    0.29 ms    2.9%  Last
    0.11 ms    1.0%  First
    0.07 ms    0.7%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.81     6.17     2.20   Update
    2.68     7.14     2.66   outside
    2.35     7.19     3.06   PreUpdate
    1.89     3.73     1.97   PostUpdate
    0.29     0.47     1.58   Last
    0.11     0.28     2.62   First
    0.07     0.18     2.66   RunFixedMainLoop
    0.04     0.06     1.63   SpawnScene
    0.02     0.05     2.35   StateTransition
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
  80.0%  game binary + its Rust/C deps
  17.4%  kernel
   2.3%  GPU driver / graphics stack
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
     2.70%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     2.61%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     2.01%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.81%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.67%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.66%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     1.64%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.26%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.06%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::float::<f32>                                                                                                      
     1.03%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     0.90%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.68%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.67%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.61%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.57%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::check_char                                                                                                        
     0.53%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.53%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.53%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.52%  Compute Task Po  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     0.52%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.49%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.48%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.47%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.47%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.45%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::identifier                                                                                                        
     0.43%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.43%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.42%  ambition_game_b  ambition_game_bin              [.] ron::parse::is_whitespace_char                                                                                                          
     0.38%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.38%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.37%  IO Task Pool (1  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.37%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.36%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.33%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.32%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
```

## Assets and render resources

- Decoded images: 77 → 1496 (484.6 MP, 1938.4 MB of decode work).
- Images resident at end: 442.
- **Resident image BYTES at end: 1938.4 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 30 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **386 images (147.3 MP)** at 21.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 17 notable decode(s) (41.3 MP) landed AFTER the first `room-loaded` (frame 2037) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   1.9MP  f   2043  content://ambition_shared/__art/bundles/ff5530ce7c692970f2ae632aab0a0829338deb9fd3e9733ce859acfc80d87549/runtime/full/sprites/full/workshop_rear_wall_spritesheet.png
   3.8MP  f   2045  content://ambition_shared/__art/bundles/7017a18272e783c4dc6d217048e5cf58b86926d329f325f46850feaab88c4f31/runtime/full/sprites/full/fantasy_ridge_buttress_spritesheet.png
   1.6MP  f   2052  content://ambition_shared/__art/bundles/ae88421f7e16d117dc300cb7a4c3e0a41b1d5e07d54f230f5509c5591f0d46ae/runtime/full/sprites/full/fantasy_workshop_roof_spritesheet.png
   1.4MP  f   2055  content://ambition_shared/__art/bundles/dfa30a1f607e541412a24db0937b23aa1fffae3347517354ef747d7bb2ebbc07/runtime/full/sprites/full/interdimensional_gate_portal_spritesheet.png
   4.4MP  f   2056  content://ambition_shared/__art/bundles/dfa30a1f607e541412a24db0937b23aa1fffae3347517354ef747d7bb2ebbc07/runtime/full/sprites/full/interdimensional_gate_ring_spritesheet.png
   2.7MP  f   2058  content://ambition_shared/__art/bundles/75acb97a5415522ab309b56d4b34f28ee0ea73c27eb25b3bb166ecb8c46efe90/runtime/full/sprites/full/hill_meadow_oak_spritesheet.png
   1.0MP  f   2059  content://ambition_shared/__art/bundles/03a833881620fdd87d337c8e27a8f700f618ee7b2ee1c670d24079bfc1d04fdb/runtime/full/sprites/full/hill_salt_gallery_spritesheet.png
   2.2MP  f   2060  content://ambition_shared/__art/bundles/9564c189ae16480976b3287ff49c1a581c0fbb53409f2c7bce087373582d718d/runtime/full/sprites/full/hill_salt_mouth_spritesheet.png
```

⚠ 107 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **14 of 140 notable decodes landed during SETTLED play** (23.5 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   4.2MP  at 22.978s  content://ambition_shared/backgrounds/parallax_layers/full/basement_near_background.png
   2.4MP  at 102.811s  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   2.2MP  at 22.978s  content://ambition_shared/backgrounds/parallax_layers/full/basement_foreground.png
   2.0MP  at 22.930s  content://ambition_shared/backgrounds/parallax_layers/full/basement_far_backplate.png
   1.9MP  at 102.811s  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  at 60.485s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_near_background.png
   1.6MP  at 63.172s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_near_background.png
   1.3MP  at 22.916s  content://ambition_shared/backgrounds/parallax_layers/full/basement_sky.png
   1.3MP  at 102.796s  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   1.0MP  at 60.461s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_far_backplate.png
```

Textures decoded more than once:

```text
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   3x  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   3x  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_far_backplate.png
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
- `perf.data`: 1365472 bytes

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

