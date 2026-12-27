# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `cc5b6f60205f` on `main` |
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
| scenario | `ambition-autoplay:smash_4p` |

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

Observed span of the game's own log: **120.4s**.

## Frame time

109 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      5.6       3    92.6    98.5   169.0   169.0    169.0
     17.7     125     8.8     7.0    11.2    64.8     99.4
     96.3      86    11.7    10.9    16.9    19.4     93.8
     18.7      90    11.2    10.2    18.6    21.5     83.0
      9.6     141     7.1     6.7     8.0    12.1     63.5
     99.3      60    16.8    15.8    37.3    53.9     59.0
    100.3      65    15.4    13.3    25.7    50.3     57.8
     69.1      91    11.1    10.8    16.8    20.6     55.0
```

Full series: `frame_times.csv`.

28 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   10.223s     169.1 ms
   22.364s      99.3 ms
   10.054s      98.4 ms
  100.380s      93.8 ms
   22.837s      82.9 ms
   21.952s      64.7 ms
   13.477s      63.4 ms
  103.644s      58.9 ms
  104.573s      57.9 ms
   52.587s      54.9 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 360 images / 109.4 MP in total; 27 were notable enough to print.

```text
ordered by: frame
before smash_stage: 26 image(s), 56.2 MP
  portrait                14    22.3 MP
  character-parts          2    11.7 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.6        5       2      1       0      1
      9.6        5       2      1       0      1
     14.6        5       2      1       0      1
     19.7        5       2      1       0      1
     24.8        5       2      1       0      1
     29.8        5       2      1       0      1
     34.8        5       2      1       0      1
     39.9        5       2      1       0      1
     44.9        5       2      1       0      1
     50.0        7       3      1       1      1
     55.0        8       2      1       0      1
     60.0        9       2      1       0      1
     65.1        9       2      1       0      1
     70.1        9       2      1       0      1
     75.1        9       2      1       0      1
     80.2       11       4      1       2      1
     85.2        9       2      1       0      1
     90.2        9       2      1       0      1
     95.2        9       2      1       0      1
    100.3       11       2      1       0      1
    105.3        9       2      1       0      1
    110.3        9       2      1       0      1
```

Peak world-rendering cameras: **1** at t=4.6s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  Cast bubble camera, rigged impostor camera, rigged impostor unpremultiply camera
           other  Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=4.6s.

```text
        t  rigs  active  budget
      4.6     0       0  captures<=2
     13.6     0       0  captures<=2
     22.8     0       0  captures<=2
     31.8     0       0  captures<=2
     40.9     0       0  captures<=2
     50.0     0       0  captures<=2
     59.0     0       0  captures<=2
     68.1     0       0  captures<=2
     77.1     0       0  captures<=2
     86.2     0       0  captures<=2
     95.2     0       0  captures<=2
    104.3     0       0  captures<=2
    113.4     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 288px) at t=63.0s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2379        0        0
       end       4096        2978        4        0
      peak       4096        2978        4        0
```

Peak sprites: **528** (0 visible), text2d 10, per-view projections 6 at t=74.1s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5418** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.664          3.672       96  render/main_transparent_pass_3d/elapsed_gpu
         0.893          4.208      108  render/ui/elapsed_gpu
         0.486          0.777      108  render/upscaling/elapsed_gpu
         0.269          1.253       96  render/main_transparent_pass_3d/elapsed_cpu
         0.030          0.245      108  render/main_opaque_pass_2d/elapsed_gpu
         0.023          0.068      108  render/ui/elapsed_cpu
         0.020          0.042       96  render/early_mesh_preprocessing/elapsed_gpu
         0.019          0.034      108  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.023       96  render/bin_unpacking/elapsed_cpu
         0.004          0.022      108  render/upscaling/elapsed_cpu
         0.004          0.020       96  render/bin_unpacking/elapsed_gpu
         0.003          0.025       96  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.008       96  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.003       96  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.003      108  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.006      108  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   4991592.750    6769724.000       96  render/main_transparent_pass_3d/fragment_shader_invocations
    817613.630    5609500.000      108  render/ui/fragment_shader_invocations
     20106.667      83520.000      108  render/main_opaque_pass_2d/fragment_shader_invocations
     18883.083      20503.000       96  render/main_transparent_pass_3d/vertex_shader_invocations
      9441.042      10251.000       96  render/main_transparent_pass_3d/clipper_invocations
      2285.188       4435.000       96  render/main_transparent_pass_3d/clipper_primitives_out
       391.667       2982.000      108  render/ui/vertex_shader_invocations
       218.000        576.000       96  render/early_mesh_preprocessing/compute_shader_invocations
       194.833       1490.000      108  render/ui/clipper_primitives_out
       194.833       1490.000      108  render/ui/clipper_invocations
         3.241          4.000      108  render/main_opaque_pass_2d/vertex_shader_invocations
         1.241          2.000      108  render/main_opaque_pass_2d/clipper_invocations
         0.833          2.000      108  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      108  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      108  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      108  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      108  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       96  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       96  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       96  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       96  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       96  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 10680 frames, summing to 10.28ms:

```text
    3.33 ms   32.4%  outside
    2.46 ms   23.9%  PreUpdate
    2.18 ms   21.2%  Update
    1.79 ms   17.4%  PostUpdate
    0.27 ms    2.7%  Last
    0.13 ms    1.2%  First
    0.06 ms    0.6%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.33     7.19     2.16   outside
    2.46     6.41     2.61   PreUpdate
    2.18     5.43     2.49   Update
    1.79     3.93     2.20   PostUpdate
    0.27     0.40     1.47   Last
    0.13     0.29     2.35   First
    0.06     0.15     2.56   RunFixedMainLoop
    0.04     0.08     2.14   SpawnScene
    0.02     0.05     2.22   StateTransition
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
  99.4%  the game itself
   0.6%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.4%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  75.5%  game binary + its Rust/C deps
  20.6%  kernel
   3.6%  GPU driver / graphics stack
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
     2.52%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.17%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.95%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.94%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.87%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.59%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.27%  Compute Task Po  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     1.08%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.75%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.72%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::unbounded::Unbounded<async_task::runnable::Runnable>>::pop                                                           
     0.71%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.71%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.66%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.65%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.62%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.57%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.57%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.54%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.50%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.48%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.48%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.45%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.45%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.41%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.40%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.39%  Compute Task Po  ambition_game_bin              [.] _mi_page_free_collect                                                                                                                   
     0.38%  Compute Task Po  [kernel.kallsyms]              [k] futex_wake                                                                                                                              
     0.37%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.34%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.32%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.31%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.30%  ambition_game_b  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.29%  ambition_game_b  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                        
     0.28%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.28%  Compute Task Po  [kernel.kallsyms]              [k] __schedule                                                                                                                              
```

## Assets and render resources

- Decoded images: 82 → 367 (111.3 MP, 445.2 MB of decode work).
- Images resident at end: 314.
- **Resident image BYTES at end: 437.8 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 22 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **89 images (49.6 MP)** at 21.6s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ No notable texture decoded while gameplay was live.

Textures decoded more than once:

```text
   2x  content://ambition_shared/__art/bundles/28e5e9aa75ff07da0fd845393495917200d14c5f7bb7f8493a8d7f16775097bc/runtime/full/sprites/full/player_robot_v3_portraits.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1159544 bytes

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

