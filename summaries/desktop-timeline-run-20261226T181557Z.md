# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `0ce688494e29` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `profile` |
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
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | 7908 |
| Tracy collector RAM limit (MiB) | 3954 |
| collector save threshold | 9% of system RAM |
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
     19.6      27   133.3    25.4   108.6  2773.0   2773.0
     21.4       6   304.4   101.0  1323.7  1323.7   1323.7
     16.0      39    41.9    20.9    24.4   828.3    828.3
     23.4      13    80.4    53.3    63.5   410.6    410.6
     58.3      13    84.3    66.7    97.1   246.3    246.3
      3.2       1   148.0   148.0   148.0   148.0    148.0
     57.2      18    61.5    53.5    93.5   146.1    146.1
      4.2      42    23.6    19.4    24.0   136.8    136.8
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   25.373s    2773.1 ms
   27.256s    1320.6 ms
   21.796s     828.0 ms
   28.814s     410.6 ms
   25.745s     214.9 ms
    9.082s     146.7 ms
    9.311s     136.6 ms
   22.518s     108.3 ms
   25.530s     100.4 ms
    9.175s      92.7 ms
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
    8      204     True  central_hub_complex -> primeval_trailhead
    9       88     True  primeval_trailhead -> primeval_treetops
   10       86     True  primeval_treetops -> primeval_canopy
   11        0     True  primeval_canopy -> primeval_tyrant_hall
   12        0     True  primeval_tyrant_hall -> primeval_canopy
   13       89     True  primeval_canopy -> primeval_treetops
   14       92     True  primeval_treetops -> primeval_trailhead
   15        0     True  primeval_trailhead -> central_hub_complex
   16        0     True  central_hub_complex -> character_gallery_foyer
```

Frames over 33.4 ms AFTER the last transition was logged (t=115.638s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1625 images / 486.2 MP in total; 140 were notable enough to print.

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
      2.1        5       3      1       0      1
      7.3        5       3      1       0      1
     12.3        5       3      1       0      1
     21.4        7       4      1       1      1
     26.5        6       3      1       0      1
     31.6        8       5      1       2      1
     36.7       10       3      1       0      1
     41.8       10       7      1       4      1
     46.9       10       3      1       0      1
     52.0        6       3      1       0      1
     57.2        9       4      1       1      1
     62.4        7       4      1       1      1
     67.5        6       3      1       0      1
     72.7        6       3      1       0      1
     77.8        6       3      1       0      1
     82.9        6       3      1       0      1
     87.9        8       5      1       2      1
     93.0        8       5      1       2      1
     98.2        8       5      1       2      1
    103.3        9       6      1       3      1
    108.5        7       4      1       1      1
    113.5        6       3      1       0      1
```

Peak world-rendering cameras: **1** at t=2.1s.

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

Peak active portal capture rigs: **0** of 0 at t=2.1s.

```text
        t  rigs  active  budget
      2.1     0       0  captures<=2
     10.3     0       0  captures<=2
     22.4     0       0  captures<=2
     30.6     0       0  captures<=2
     38.7     0       0  captures<=2
     46.9     0       0  captures<=2
     55.1     0       0  captures<=2
     63.4     0       0  captures<=2
     71.6     0       0  captures<=2
     79.8     0       0  captures<=2
     87.9     0       0  captures<=2
     96.1     0       0  captures<=2
    104.4     0       0  captures<=2
    112.5     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 576px) at t=33.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2362        0        0
       end       4096        3482        1        1
      peak       4096        3482      129        1
```

Peak sprites: **150** (0 visible), text2d 75, per-view projections 44 at t=57.2s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5613** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
        14.185         28.517       91  render/main_transparent_pass_3d/elapsed_gpu
         1.136          1.922      104  render/msaa_writeback/elapsed_gpu
         0.801          6.103      104  render/ui/elapsed_gpu
         0.487          0.746      104  render/upscaling/elapsed_gpu
         0.155          0.385       91  render/main_transparent_pass_3d/elapsed_cpu
         0.110          0.571      104  render/main_opaque_pass_2d/elapsed_gpu
         0.029          0.075      104  render/ui/elapsed_cpu
         0.021          0.047      104  render/main_opaque_pass_2d/elapsed_cpu
         0.014          0.034       91  render/early_mesh_preprocessing/elapsed_gpu
         0.004          0.009      104  render/msaa_writeback/elapsed_cpu
         0.004          0.016       91  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.007       91  render/bin_unpacking/elapsed_cpu
         0.003          0.020      104  render/upscaling/elapsed_cpu
         0.003          0.017       91  render/bin_unpacking/elapsed_gpu
         0.002          0.018       91  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.010       91  render/main_opaque_pass_3d/elapsed_gpu
         0.001          0.003      104  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.014      104  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8402231.077   12654600.000       91  render/main_transparent_pass_3d/fragment_shader_invocations
    959923.462    4779008.000      104  render/ui/fragment_shader_invocations
     74295.077      95008.000      104  render/main_opaque_pass_2d/fragment_shader_invocations
      2005.022       3651.000       91  render/main_transparent_pass_3d/vertex_shader_invocations
      1001.835       1825.000       91  render/main_transparent_pass_3d/clipper_invocations
       803.758       1580.000       91  render/main_transparent_pass_3d/clipper_primitives_out
       638.538       1686.000      104  render/ui/vertex_shader_invocations
       318.269        842.000      104  render/ui/clipper_primitives_out
       318.269        842.000      104  render/ui/clipper_invocations
       131.516        256.000       91  render/early_mesh_preprocessing/compute_shader_invocations
         3.875          4.000      104  render/main_opaque_pass_2d/vertex_shader_invocations
         1.875          2.000      104  render/main_opaque_pass_2d/clipper_invocations
         1.875          2.000      104  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      104  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      104  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      104  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      104  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       91  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       91  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       91  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       91  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       91  render/main_opaque_pass_3d/clipper_invocations
```

- CPU pass timings: **measured** (9 spans).
- GPU pass timings: **measured** (9 spans).
- Pipeline statistics: **measured** (22 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)


`perf` cannot produce this: a Bevy system is not a native symbol, and a
render pass is a graph node rather than a function. Counts matter as much
as totals -- a cheap zone entered ten thousand times is a scheduling
problem, not a slow function.

## Whole session, ranked by total time

```text
  total_ms     count   mean_us    max_us  worst  zone
  111798.9      2633   42460.7 2751911.8     2%  update
  102883.3      2633   39074.6 2748474.0     3%  main app
  102868.4      2633   39068.9 2748468.8     3%  schedule{name=Main}
   61965.4      2633   23534.2 2669375.7     4%  schedule{name=PreUpdate}
   56610.8      2633   21500.5 2665422.9     5%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   55975.3      5506   10166.2 2642288.2     5%  ggrs{name="HandleRequests"}
   55911.5      5506   10154.7 2642275.6     5%  schedule{name="AdvanceWorld"}
   55856.9      5506   10144.7 2642222.8     5%  schedule{name=AdvanceWorld}
   55575.0      5506   10093.5 2642041.8     5%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   55534.2      5506   10086.1 2642036.5     5%  schedule{name=GgrsSchedule}
   24288.8      2633    9224.7  884600.1     4%  schedule{name=Update}
   21764.0      2633    8265.9 1307125.3     6%  sub app{name=RenderApp}
   21734.8      2633    8254.8 1307115.5     6%  schedule{name=RenderRecovery}
   21458.4      2633    8149.8 1307034.7     6%  system{name="bevy_render::run_render_schedule"}
   21382.4      2633    8120.9 1307002.8     6%  schedule{name=Render}
   11569.2      2633    4393.9  190144.1     2%  schedule{name=PostUpdate}
    8886.4      2633    3375.0 1251704.6    14%  sub app{name=RenderExtractApp}
    8851.0      2633    3361.6   84693.1     1%  system{name="bevy_render::renderer::render_system"}
    8841.0      2633    3357.8   84690.1     1%  main_render_schedule
    8259.5      2633    3136.9   84513.5     1%  schedule{name=RenderGraph}
    7098.7   1834531       3.9   46239.2     1%  multithreaded executor
    7024.3      2633    2667.8   40137.5     1%  schedule{name=ExtractSchedule}
    5552.3      2633    2108.7   51778.6     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    4868.8         1 4868815.0 4868815.0   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    3845.9         8  480734.5 1872932.2    49%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    3550.9         6  591809.9 1249006.5    35%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="content://amb
    3139.8      7628     411.6   13712.4     0%  schedule{name=Core2d}
    2413.9        10  241391.5 1063376.8    44%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    2358.6      2633     895.8   16050.5     1%  schedule{name=Last}
    2200.5      2018    1090.4   47951.7     2%  camera_schedule{camera="Camera 0 (619v0)"}
    2185.7      2018    1083.1   47940.3     2%  schedule{name=Core3d}
    2127.8      2633     808.1   79854.1     4%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    2053.5         6  342245.2  974645.1    47%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    1679.2         1 1679247.4 1679247.4   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    1554.4         1 1554387.8 1554387.8   100%  plugin build{plugin="ambition_platformer2d_runtime::extension_composition::ExtensionCompos
    1311.7        12  109312.3  416441.3    32%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="content://amb
    1293.4      2633     491.2 1290197.3   100%  system{name="ambition_render::rendering::card_view::world_mesh::finish_card_flash_pipeline
    1226.1      2633     465.7    5264.0     0%  camera_schedule{camera="Camera 9 (617v0)"}
    1210.1         8  151266.4  309613.8    26%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    1092.2        12   91013.2  423824.4    39%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
```

`worst` is the share of the zone's whole-session total spent in its single
slowest call. A zone at 90% is not a per-frame cost at all -- it is one
hitch that a total cannot distinguish from steady work. Rank those with the
steady-state table below, and find WHEN they hit in `frame_spikes.csv`.

## Steady state, ranked by recurring cost

The same zones with each one's SLOWEST call removed, so a one-time
compile/load/build cannot outrank work that recurs. `per_call_us` is what
the zone costs on an ordinary frame; multiply it by the frame count to see
what removing it would actually buy.

```text
 steady_ms  per_call_us     count    min_us  zone
  109047.0      41431.2      2633   14692.5  update
  100134.9      38045.2      2633   11638.9  main app
  100119.9      38039.5      2633   11630.6  schedule{name=Main}
   59296.1      22528.9      2633    1165.4  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 2619 frames, summing to 42.56ms:

```text
   23.56 ms   55.4%  PreUpdate
    9.26 ms   21.8%  Update
    4.43 ms   10.4%  PostUpdate
    3.55 ms    8.3%  outside
    0.92 ms    2.2%  Last
    0.38 ms    0.9%  RunFixedMainLoop
    0.26 ms    0.6%  First
    0.13 ms    0.3%  StateTransition
    0.07 ms    0.2%  SpawnScene
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   23.56    49.07     2.08   PreUpdate
    9.26    15.25     1.65   Update
    4.43     7.34     1.66   PostUpdate
    3.55     9.70     2.73   outside
    0.92     1.36     1.48   Last
    0.38     0.73     1.93   RunFixedMainLoop
    0.26     0.73     2.87   First
    0.13     0.26     1.96   StateTransition
    0.07     0.10     1.36   SpawnScene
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
  89.2%  the game itself
  10.0%  profiler (Tracy)
   0.8%  audio
```

```text
profiler (Tracy) overhead : 10.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 89.2%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  77.8%  game binary + its Rust/C deps
  20.7%  kernel
   1.2%  GPU driver / graphics stack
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
     4.14%  Tracy Profiler   ambition_game_bin              [.] tracy::LZ4_compress_fast_continue                                                                                                       
     2.48%  ambition_game_b  ambition_game_bin              [.] core::slice::sort::unstable::ipnsort::<alloc::string::String, <[alloc::string::String]>::sort_unstable_by_key<usize, <alloc::string::Str
     2.04%  ambition_game_b  ambition_game_bin              [.] core::slice::sort::unstable::quicksort::quicksort::<alloc::string::String, <[alloc::string::String]>::sort_unstable_by_key<usize, <alloc
     1.72%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     1.58%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.46%  ambition_game_b  ambition_game_bin              [.] <tracing_tracy::TracyLayer as tracing_subscriber::layer::Layer<tracing_subscriber::layer::layered::Layered<tracing_subscriber::filter::l
     1.38%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     1.37%  ambition_game_b  ambition_game_bin              [.] <sharded_slab::pool::Pool<tracing_subscriber::registry::sharded::DataInner>>::get                                                       
     1.37%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.95%  ambition_game_b  ambition_game_bin              [.] mi_theap_umalloc                                                                                                                        
     0.73%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.71%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.67%  ambition_game_b  ambition_game_bin              [.] _mi_theap_realloc_zero                                                                                                                  
     0.61%  Tracy Profiler   libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.60%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.58%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.57%  ambition_game_b  ambition_game_bin              [.] core::fmt::write                                                                                                                        
     0.57%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.55%  ambition_game_b  ambition_game_bin              [.] <str as core::fmt::Debug>::fmt                                                                                                          
     0.53%  Tracy Profiler   ambition_game_bin              [.] tracy::Profiler::SendSourceLocationPayload                                                                                              
     0.52%  ambition_game_b  ambition_game_bin              [.] <tracing_subscriber::registry::sharded::Registry as tracing_subscriber::registry::LookupSpan>::span_data                                
     0.52%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.51%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.50%  ambition_game_b  [kernel.kallsyms]              [k] __irqentry_text_end                                                                                                                     
     0.50%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.48%  ambition_game_b  ambition_game_bin              [.] ___tracy_emit_zone_begin_alloc                                                                                                          
     0.47%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.47%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_core::dsp::mdct::Imdct>::imdct                                                                                               
     0.45%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.44%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::floor::Floor1 as symphonia_codec_vorbis::floor::Floor>::synthesis                                              
     0.42%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.42%  ambition_game_b  ambition_game_bin              [.] tracy::rpmalloc                                                                                                                         
     0.40%  ambition_game_b  [i915]                         [k] add_timeline_fence_array                                                                                                                
     0.40%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::floor::Floor1 as symphonia_codec_vorbis::floor::Floor>::synthesis                                              
     0.39%  Tracy Profiler   ambition_game_bin              [.] tracy::rpfree                                                                                                                           
```

## Assets and render resources

- Decoded images: 53 → 1637 (486.4 MP, 1945.7 MB of decode work).
- Images resident at end: 442.
- **Resident image BYTES at end: 1944.8 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 30 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **317 images (93.6 MP)** at 26.1s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 615) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 85 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **17 of 140 notable decodes landed during SETTLED play** (29.2 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   4.2MP  at 107.833s  content://ambition_shared/backgrounds/parallax_layers/full/hub_near_background.png
   2.4MP  at 108.241s  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   2.3MP  at 68.779s  content://ambition_shared/__art/bundles/d0ab113897797eda66f4ce8860731284df9488b428df5bfdd6e9fcad9c22e7f7/runtime/full/sprites/full/treetops_east_spritesheet.png
   2.2MP  at 107.783s  content://ambition_shared/backgrounds/parallax_layers/full/hub_foreground.png
   2.1MP  at 68.779s  content://ambition_shared/__art/bundles/f41f99323791b88dcc79a4d967323ece0b4f1857de470563aabb92445a4f2288/runtime/full/sprites/full/treetops_west_spritesheet.png
   2.0MP  at 107.783s  content://ambition_shared/backgrounds/parallax_layers/full/hub_far_backplate.png
   1.9MP  at 108.241s  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  at 62.168s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_near_background.png
   1.6MP  at 65.433s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_near_background.png
   1.3MP  at 21.553s  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
```

Textures decoded more than once:

```text
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   3x  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   3x  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_near_background.png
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
- `perf.data`: 560064 bytes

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
| `tracy_summary.md / tracy_zones.csv` | per-Bevy-system and per-render-pass zones | yes | yes |
| `tracy_zone_windows.csv` | the same zones bucketed into time windows | yes | yes |
| `tracy.trace` | the raw Tracy trace, for the GUI | yes | no |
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

