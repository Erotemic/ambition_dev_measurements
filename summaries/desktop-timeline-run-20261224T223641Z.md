# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `cc15792391ab` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `profile` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `n/a` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz
- logical_cpus=16
- MemTotal:       131727464 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | 21084 |
| Tracy collector RAM limit (MiB) | 10543 |
| collector save threshold | 6% of system RAM |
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
AdapterInfo { name: "NVIDIA GeForce RTX 3090", vendor: 4318, device: 8708, device_type: DiscreteGpu, device_pci_bus_id: "0000:01:00.0", driver: "NVIDIA", driver_info: "595.112.07", backend: Vulkan, subgroup_min_size: 32, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **1182.7s**.

## Frame time

122 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
    100.8      15   195.9    70.2    87.3  1959.6   1959.6
     14.7      21   113.7    25.9   155.3  1549.0   1549.0
     12.4      40    40.4    15.1    23.6   993.8    993.8
    106.1       4   226.3   270.9   325.2   325.2    325.2
    105.1       4   303.4   317.6   322.2   322.2    322.2
    103.9      13   100.0    74.9   170.7   239.5    239.5
     39.2      13    79.1    59.5   153.3   231.0    231.0
     56.6      11   102.6    95.7   203.3   203.3    203.3
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   20.960s    1549.0 ms
   18.669s     993.7 ms
   21.257s     155.5 ms
   19.411s     155.3 ms
   22.707s     148.6 ms
    9.195s     145.3 ms
   21.102s     142.3 ms
    9.050s     135.1 ms
   21.370s     112.3 ms
   19.255s      92.3 ms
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
    2       92     True  central_hub_complex -> frontier_siding_station
    3        0     True  frontier_siding_station -> frontier_siding_street
    4        0     True  frontier_siding_street -> frontier_siding_trestle
    5        0     True  frontier_siding_trestle -> frontier_freight_tail
    6        0     True  frontier_freight_tail -> frontier_freight_cars
    7        0     True  frontier_freight_cars -> frontier_rustler_head
    8        0     True  frontier_rustler_head -> frontier_belt
```

Frames over 33.4 ms AFTER the last transition was logged (t=62.376s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1380 images / 544.2 MP in total; 143 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 20 image(s), 77.9 MP
  character-sheet          5    41.8 MP
  unknown                  5     9.8 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.9 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.6        5       3      1       0      1
      7.8        5       3      1       0      1
     15.7        7       4      1       1      1
     21.8        7       4      1       1      1
     27.9        6       3      1       0      1
     34.1        6       3      1       0      1
     40.2        6       3      1       0      1
     46.2        6       3      1       0      1
     52.4        6       3      1       0      1
     58.6        6       3      1       0      1
     64.8        6       3      1       0      1
     70.9        6       3      1       0      1
     77.1        6       3      1       0      1
     83.2        6       3      1       0      1
     89.4        6       3      1       0      1
     95.6        6       3      1       0      1
    102.8        6       3      1       0      1
    109.2        6       3      1       0      1
    115.4        6       3      1       0      1
    121.6        6       3      1       0      1
    127.8        6       3      1       0      1
```

Peak world-rendering cameras: **1** at t=1.6s.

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

Peak active portal capture rigs: **0** of 0 at t=1.6s.

```text
        t  rigs  active  budget
      1.6     0       0  captures<=2
     12.4     0       0  captures<=4
     23.9     0       0  captures<=4
     34.1     0       0  captures<=4
     44.2     0       0  captures<=4
     54.5     0       0  captures<=4
     64.8     0       0  captures<=4
     75.0     0       0  captures<=4
     85.3     0       0  captures<=4
     95.6     0       0  captures<=4
    107.2     0       0  captures<=4
    117.4     0       0  captures<=4
    127.8     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=24.9s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2342        0        0
       end      16384        3469       77        1
      peak      16384        3469       77        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1244** (0 visible), text2d 172, per-view projections 100 at t=76.0s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5550** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.366          1.104      111  render/main_transparent_pass_3d/elapsed_gpu
         0.211          0.304      111  render/clustering/elapsed_gpu
         0.191          0.557      111  render/main_transparent_pass_3d/elapsed_cpu
         0.095          0.161      121  render/msaa_writeback/elapsed_gpu
         0.093          0.358      121  render/ui/elapsed_gpu
         0.061          0.182      111  render/main_opaque_pass_3d/elapsed_gpu
         0.054          0.143      111  render/main_opaque_pass_3d/elapsed_cpu
         0.044          0.088      121  render/ui/elapsed_cpu
         0.043          0.071      121  render/upscaling/elapsed_gpu
         0.041          0.091      111  render/clustering/elapsed_cpu
         0.031          0.043      111  render/early_mesh_preprocessing/elapsed_gpu
         0.029          0.050      121  render/main_opaque_pass_2d/elapsed_cpu
         0.013          0.016      111  render/bin_unpacking/elapsed_gpu
         0.010          0.043      121  render/main_opaque_pass_2d/elapsed_gpu
         0.007          0.042      111  render/bin_unpacking/elapsed_cpu
         0.004          0.021      111  render/early_mesh_preprocessing/elapsed_cpu
         0.004          0.005      121  render/main_transparent_pass_2d/elapsed_gpu
         0.004          0.019      121  render/msaa_writeback/elapsed_cpu
         0.003          0.035      121  render/upscaling/elapsed_cpu
         0.001          0.012      121  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6074103.613   12395749.000      111  render/main_transparent_pass_3d/fragment_shader_invocations
   1594324.649    4385856.000      111  render/main_opaque_pass_3d/fragment_shader_invocations
    796927.851   13263491.000      121  render/ui/fragment_shader_invocations
     76920.099      94116.000      121  render/main_opaque_pass_2d/fragment_shader_invocations
      3961.793      15123.000      111  render/main_transparent_pass_3d/vertex_shader_invocations
      1980.315       7561.000      111  render/main_transparent_pass_3d/clipper_invocations
       878.748       2078.000      111  render/main_transparent_pass_3d/clipper_primitives_out
       660.711       1634.000      121  render/ui/vertex_shader_invocations
       329.355        816.000      121  render/ui/clipper_primitives_out
       329.355        816.000      121  render/ui/clipper_invocations
       200.649        320.000      111  render/early_mesh_preprocessing/compute_shader_invocations
        66.883        146.000      111  render/main_opaque_pass_3d/vertex_shader_invocations
        33.405         72.000      111  render/main_opaque_pass_3d/clipper_invocations
        24.928         66.000      111  render/main_opaque_pass_3d/clipper_primitives_out
         3.917          4.000      121  render/main_opaque_pass_2d/vertex_shader_invocations
         1.917          2.000      121  render/main_opaque_pass_2d/clipper_invocations
         1.917          2.000      121  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      121  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      121  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      121  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      121  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      111  render/bin_unpacking/compute_shader_invocations
```

- CPU pass timings: **measured** (10 spans).
- GPU pass timings: **measured** (10 spans).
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
  130189.9         1 130189909.6 130189909.6   100%  bevy_app
  129905.0         1 129905035.5 129905035.5   100%  render thread
  127362.6      2803   45437.9 1966284.3     2%  update
  120738.2      2803   43074.6 1963566.7     2%  main app
  120719.5      2803   43068.0 1963561.0     2%  schedule{name=Main}
   75383.5      2803   26893.9 1938539.3     3%  schedule{name=PreUpdate}
   69846.8      2803   24918.6 1935947.1     3%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   69345.9      6863   10104.3 1898307.8     3%  ggrs{name="HandleRequests"}
   69245.8      6863   10089.7 1898298.7     3%  schedule{name="AdvanceWorld"}
   69160.5      6863   10077.3 1898291.5     3%  schedule{name=AdvanceWorld}
   68838.7      6863   10030.4 1898262.3     3%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   68771.1      6863   10020.6 1898255.5     3%  schedule{name=GgrsSchedule}
   26030.1      2803    9286.5 1027896.6     4%  schedule{name=Update}
   22177.9      2803    7912.2  196212.3     1%  sub app{name=RenderApp}
   22147.1      2803    7901.2  196202.8     1%  schedule{name=RenderRecovery}
   22018.4      2803    7855.3  196103.4     1%  system{name="bevy_render::run_render_schedule"}
   21932.6      2803    7824.7  196058.3     1%  schedule{name=Render}
   13892.8      2803    4956.4   55563.4     0%  schedule{name=PostUpdate}
    9179.0      2803    3274.7   28225.0     0%  system{name="bevy_render::renderer::render_system"}
    9169.5      2803    3271.3   28222.5     0%  main_render_schedule
    8853.1    104927      84.4    3957.8     0%  par_for_each{query="(bevy_ecs::entity::Entity, &mut ambition_geometry::geometry::CenteredA
    8633.9      2803    3080.2   28093.6     0%  schedule{name=RenderGraph}
    6585.0      2803    2349.3  118851.8     2%  sub app{name=RenderExtractApp}
    6203.6      2803    2213.2   27078.4     0%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    6139.8      2803    2190.5   34686.8     1%  schedule{name=ExtractSchedule}
    5292.8         1 5292794.3 5292794.3   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    4927.2   2024715       2.4    4622.3     0%  multithreaded executor
    3328.9      2267    1468.4   25344.2     1%  camera_schedule{camera="Camera 0 (621v0)"}
    3305.9      2267    1458.3   25336.6     1%  schedule{name=Core3d}
    3067.2      6863     446.9   14198.2     0%  system{name="ambition_platformer2d_actor::body::actors::update::integrate_sim_bodies"}
    2635.0      6517     404.3   11676.1     0%  schedule{name=Core2d}
    2222.4      2803     792.9   14212.0     1%  schedule{name=Last}
    2193.1      6863     319.6 1889756.5    86%  system{name="ambition_platformer2d_actor::body::navigation::advise_navigation"}
    1893.1      2803     675.4    7217.7     0%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    1622.2      3262     497.3    2728.6     0%  system{name="ambition_platformer2d_runtime::journey_dormancy::advance_dormant_journeys"}
    1438.7      1969     730.7    7200.2     1%  queue_submit{count=14}
    1416.5         4  354127.3  959848.1    68%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    1223.0      2802     436.5   11688.3     1%  camera_schedule{camera="Camera 9 (619v0)"}
    1052.2      2802     375.5    1845.0     0%  camera_schedule{camera="Camera 7 (620v0)"}
     907.5    369225       2.5     222.1     0%  par_for_each{query="(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibili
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
  125396.3      44752.4      2803    9833.0  update
  118774.6      42389.2      2803    7973.6  main app
  118755.9      42382.6      2803    7968.0  schedule{name=Main}
   73445.0      26211.6      2803    1000.6  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 2794 frames, summing to 45.92ms:

```text
   26.77 ms   58.3%  PreUpdate
    9.39 ms   20.4%  Update
    4.99 ms   10.9%  PostUpdate
    3.19 ms    7.0%  outside
    0.82 ms    1.8%  Last
    0.30 ms    0.6%  First
    0.28 ms    0.6%  RunFixedMainLoop
    0.10 ms    0.2%  StateTransition
    0.09 ms    0.2%  SpawnScene
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   26.77    59.34     2.22   PreUpdate
    9.39    15.96     1.70   Update
    4.99     8.83     1.77   PostUpdate
    3.19     9.41     2.95   outside
    0.82     1.24     1.51   Last
    0.30     0.87     2.92   First
    0.28     0.44     1.60   RunFixedMainLoop
    0.10     0.16     1.60   StateTransition
    0.09     0.12     1.36   SpawnScene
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
  77.3%  profiler (Tracy)
  22.6%  the game itself
   0.1%  audio
```

```text
profiler (Tracy) overhead : 77.3%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 22.6%
native attribution        : PROFILER-CONTAMINATED
```

⚠⚠ **The native profile below is PROFILER-CONTAMINATED and must not be quoted.**

⚠ The game's own census is NOT a way around this. `frame_times.csv`,
`frame_spikes.csv` and `runtime_census.csv` are recorded by a process the
profiler is running inside, so they carry the same inflation the native
profile does. Only RATIOS between them survive.

**Tracy cost 77% of sampled cycles.** Its symbol-resolution and
compression threads compete with the game for the same cores, so every frame
time, zone duration and plugin-build number here is inflated too.

Zone RATIOS remain usable — the instrumentation is uniform across systems.
Absolute per-frame costs are not. For an honest frame time, re-run:

```bash
scripts/measure/profile_desktop.sh --no-tracy
```

which drops `--features profile` (and with it the per-system zones), and
compare its frame census against this one to size the gap.

## Where the native time went

```text
  56.5%  game binary + its Rust/C deps
  42.9%  kernel
   0.5%  GPU driver / graphics stack
   0.0%  audio
   0.0%  software rasterizer (CPU emulating a GPU)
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
    19.17%  Tracy Profiler   ambition_game_bin                      [.] tracy::Profiler::Dequeue(tracy::moodycamel::ConsumerToken&)                                                                     
     7.30%  Tracy Profiler   [kernel.kallsyms]                      [k] do_sys_poll                                                                                                                     
     4.77%  Tracy Profiler   [kernel.kallsyms]                      [k] clear_bhb_loop                                                                                                                  
     3.82%  Tracy Profiler   [kernel.kallsyms]                      [k] _copy_from_user                                                                                                                 
     3.34%  Tracy Profiler   libc.so.6                              [.] __poll                                                                                                                          
     2.18%  Tracy Profiler   [kernel.kallsyms]                      [k] __fdget                                                                                                                         
     2.04%  Tracy Profiler   [kernel.kallsyms]                      [k] do_poll.constprop.0                                                                                                             
     1.99%  Tracy Profiler   [kernel.kallsyms]                      [k] entry_SYSRETQ_unsafe_stack                                                                                                      
     1.71%  Tracy Profiler   libc.so.6                              [.] __GI___pthread_disable_asynccancel                                                                                              
     1.63%  Tracy Profiler   [kernel.kallsyms]                      [k] tcp_poll                                                                                                                        
     1.62%  Tracy Profiler   ambition_game_bin                      [.] tracy::LZ4_compress_fast_continue(tracy::LZ4_stream_u*, char const*, char*, int, int, int)                                      
     1.47%  Tracy Profiler   [kernel.kallsyms]                      [k] do_syscall_64                                                                                                                   
     1.39%  Tracy Profiler   libc.so.6                              [.] pthread_mutex_trylock@@GLIBC_2.34                                                                                               
     1.31%  Tracy Profiler   libc.so.6                              [.] pthread_mutex_unlock@@GLIBC_2.2.5                                                                                               
     1.15%  Tracy Profiler   [kernel.kallsyms]                      [k] arch_exit_to_user_mode_prepare.isra.0                                                                                           
     1.06%  Tracy Profiler   libc.so.6                              [.] __GI___pthread_enable_asynccancel                                                                                               
     1.03%  Tracy Profiler   [kernel.kallsyms]                      [k] fput                                                                                                                            
     0.92%  Tracy Profiler   [kernel.kallsyms]                      [k] __x64_sys_poll                                                                                                                  
     0.78%  Tracy Profiler   [kernel.kallsyms]                      [k] sock_poll                                                                                                                       
     0.76%  Tracy Profiler   ambition_game_bin                      [.] tracy::Profiler::DequeueSerial()                                                                                                
     0.75%  Tracy Profiler   ambition_game_bin                      [.] tracy::rpmalloc(unsigned long)                                                                                                  
     0.74%  Tracy Profiler   [kernel.kallsyms]                      [k] syscall_return_via_sysret                                                                                                       
     0.67%  Tracy Profiler   libc.so.6                              [.] __strlen_evex                                                                                                                   
     0.65%  ambition_game_b  ambition_game_bin                      [.] _RNvXs1_Csib7PK0c4L1R_13tracing_tracyNtB5_10TracyLayerINtNtCskIfMrsG6M1O_18tracing_subscriber5layer5LayerINtNtBS_7layered7Layere
     0.64%  Tracy Profiler   [kernel.kallsyms]                      [k] check_stack_object                                                                                                              
     0.63%  Tracy Profiler   [kernel.kallsyms]                      [k] its_return_thunk                                                                                                                
     0.63%  ambition_game_b  libc.so.6                              [.] __memmove_evex_unaligned_erms                                                                                                   
     0.61%  Tracy Profiler   [kernel.kallsyms]                      [k] entry_SYSCALL_64_after_hwframe                                                                                                  
     0.57%  Tracy Profiler   [kernel.kallsyms]                      [k] entry_SYSCALL_64                                                                                                                
     0.52%  ambition_game_b  ambition_game_bin                      [.] _RNvXNtNtNtCs8IWREunDxpw_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run     
     0.51%  Tracy Profiler   [kernel.kallsyms]                      [k] syscall_exit_to_user_mode                                                                                                       
     0.47%  Tracy Profiler   [kernel.kallsyms]                      [k] tcp_stream_memory_free                                                                                                          
     0.46%  Tracy Profiler   ambition_game_bin                      [.] tracy::Profiler::Worker()                                                                                                       
     0.44%  Tracy Profiler   [kernel.kallsyms]                      [k] __check_object_size.part.0                                                                                                      
     0.44%  Tracy Profiler   ambition_game_bin                      [.] tracy::Socket::HasData()                                                                                                        
```

## Assets and render resources

- Decoded images: 32 → 1380 (544.2 MP, 2177.0 MB of decode work).
- Images resident at end: 866.
- **Resident image BYTES at end: 2177.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **363 images (119.4 MP)** at 20.5s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 535) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 78 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **6 of 143 notable decodes landed during SETTLED play** (12.1 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   4.2MP  at 19.101s  content://ambition_shared/backgrounds/parallax_layers/full/cave_near_background.png
   2.2MP  at 19.101s  content://ambition_shared/backgrounds/parallax_layers/full/cave_foreground.png
   2.0MP  at 19.101s  content://ambition_shared/backgrounds/parallax_layers/full/cave_far_backplate.png
   1.3MP  at 19.101s  content://ambition_shared/backgrounds/parallax_layers/full/cave_sky.png
   1.3MP  at 25.355s  content://ambition_shared/backgrounds/parallax_layers/full/frontier_planet_sky_sky.png
   1.1MP  at 23.471s  content://ambition_shared/__art/bundles/08ba45575614142d5deeb81b21a7dc9f7bdf4565e5341edcb4891fee4632de6f/runtime/full/sprites/full/frontier_siding_station_house_spritesheet.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/__art/bundles/7d7280d0ef3977a9ec6b33368bbcaa03276e5dde1025d031fcbe5fbd3971be28/runtime/full/sprites/full/earth_elemental_spritesheet.png
   2x  content://ambition_shared/__art/bundles/1d1d3756d2732b4039d044d5d5fd00f7d48d4c607b3682be9792cba6bc58f07d/runtime/full/sprites/full/bismuth_elemental_spritesheet.png
   2x  content://ambition_shared/__art/bundles/2e89c715e8721d7d15dcb7beeb8d8d15c7ef733e5f3122eaee51628fb0cbf8e9/runtime/full/sprites/full/rocq_parts.png
   2x  content://ambition_shared/__art/bundles/30c2421da45fc38572ad3d3aac04dada9dbf40f0d41a480a471d9d92a1424312/runtime/full/sprites/full/fire_elemental_spritesheet.png
   2x  content://ambition_shared/__art/bundles/af8c4004d25b0724e07d4cade6505954fffc84e6f85bee47ab06b133c3748ab5/runtime/full/sprites/full/camel_parts.png
   2x  content://ambition_shared/__art/bundles/e5937360fdbe82806ede5e390f58ed770b58aa296c8db4f162ce5d2969ce780d/runtime/full/sprites/full/hermit_crab_parts.png
   2x  content://ambition_shared/__art/bundles/9e504f0fb2cda8fb7f5447bb7e7eab4a50a6169c2c042b4f4e92c0d49824d029/runtime/full/sprites/full/snake_eyes_parts.png
   2x  content://ambition_shared/__art/bundles/11abe316f41acc20c7832599bc4d75c415a150d6f7618fea1b1315a18b535120/runtime/full/sprites/full/sodium_elemental_parts.png
   2x  content://ambition_shared/__art/bundles/c7eb59133b33f4cfd8c131ad5cffc5019c122472f54f8b848cbefbd60f46a7eb/runtime/full/sprites/full/salt_elemental_parts.png
   2x  content://ambition_shared/__art/bundles/772e065e0dabb84c57916031070e7eaf614fe411b5417e3e58ac74324efcbb62/runtime/full/sprites/full/lightning_elemental_spritesheet.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 4322628 bytes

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

