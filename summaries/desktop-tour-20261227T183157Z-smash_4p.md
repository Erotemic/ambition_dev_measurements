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

Observed span of the game's own log: **120.5s**.

## Frame time

112 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      3.1      18    16.7     5.5    93.7   117.4    117.4
     15.3     120     9.2     7.0    13.4    64.7    105.3
     53.5      61    16.5    14.7    35.0    45.9     81.4
     16.3      90    11.2    10.2    18.0    22.7     78.9
     41.4      76    13.2    11.6    17.8    20.8     61.5
     73.6      65    15.3    14.5    23.5    26.6     51.7
    103.8      71    14.1    13.7    19.0    23.2     49.6
    108.9      82    12.6    11.2    19.6    42.5     48.7
```

Full series: `frame_times.csv`.

45 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    7.752s     119.6 ms
   19.976s     105.3 ms
    7.632s      92.8 ms
   57.727s      81.4 ms
   20.478s      78.8 ms
   19.631s      64.6 ms
   45.308s      61.4 ms
   77.419s      50.4 ms
  108.461s      49.6 ms
  113.519s      48.6 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 396 images / 124.0 MP in total; 27 were notable enough to print.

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
      2.1        5       2      1       0      1
      7.1        5       2      1       0      1
     12.2        5       2      1       0      1
     17.3        5       2      1       0      1
     22.3        5       2      1       0      1
     27.3        5       2      1       0      1
     32.4        5       2      1       0      1
     37.4        5       2      1       0      1
     42.4        6       2      1       0      1
     47.4        7       2      1       0      1
     52.5        7       2      1       0      1
     57.5        8       2      1       0      1
     62.5        9       2      1       0      1
     67.6        9       2      1       0      1
     72.6        9       2      1       0      1
     77.7        9       2      1       0      1
     82.7        9       2      1       0      1
     87.7        9       2      1       0      1
     92.7        9       2      1       0      1
     97.8        9       3      1       1      1
    102.8        9       2      1       0      1
    107.8        9       2      1       0      1
    112.9        9       2      1       0      1
```

Peak world-rendering cameras: **1** at t=2.1s.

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

Peak active portal capture rigs: **0** of 0 at t=2.1s.

```text
        t  rigs  active  budget
      2.1     0       0  captures<=2
     11.1     0       0  captures<=2
     20.3     0       0  captures<=2
     29.3     0       0  captures<=2
     38.4     0       0  captures<=2
     47.4     0       0  captures<=2
     56.5     0       0  captures<=2
     65.6     0       0  captures<=2
     74.6     0       0  captures<=2
     83.7     0       0  captures<=2
     92.7     0       0  captures<=2
    101.8     0       0  captures<=2
    110.9     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **8** (largest dimension 576px) at t=74.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2387        0        0
       end       4096        2985        4        0
      peak       4096        2985        5        0
```

Peak sprites: **400** (0 visible), text2d 20, per-view projections 8 at t=85.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5426** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.585          3.606       99  render/main_transparent_pass_3d/elapsed_gpu
         0.881          5.196      112  render/ui/elapsed_gpu
         0.503          0.797      111  render/upscaling/elapsed_gpu
         0.281          1.354       99  render/main_transparent_pass_3d/elapsed_cpu
         0.047          0.405      112  render/main_opaque_pass_2d/elapsed_gpu
         0.022          0.059      112  render/ui/elapsed_cpu
         0.020          0.057      112  render/main_opaque_pass_2d/elapsed_cpu
         0.018          0.039       99  render/early_mesh_preprocessing/elapsed_gpu
         0.004          0.025       99  render/bin_unpacking/elapsed_cpu
         0.004          0.025      111  render/upscaling/elapsed_cpu
         0.004          0.019       99  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.007       99  render/bin_unpacking/elapsed_gpu
         0.002          0.007       99  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.003       99  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.011      112  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.006      112  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   5070800.162    6836576.000       99  render/main_transparent_pass_3d/fragment_shader_invocations
    813377.036    5609480.000      112  render/ui/fragment_shader_invocations
     28290.857      83520.000      112  render/main_opaque_pass_2d/fragment_shader_invocations
     18933.747      21047.000       99  render/main_transparent_pass_3d/vertex_shader_invocations
      9466.374      10523.000       99  render/main_transparent_pass_3d/clipper_invocations
      2417.192       4913.000       99  render/main_transparent_pass_3d/clipper_primitives_out
       389.054       2982.000      112  render/ui/vertex_shader_invocations
       227.556        512.000       99  render/early_mesh_preprocessing/compute_shader_invocations
       193.536       1490.000      112  render/ui/clipper_primitives_out
       193.536       1490.000      112  render/ui/clipper_invocations
         3.312          4.000      112  render/main_opaque_pass_2d/vertex_shader_invocations
         1.330          2.000      112  render/main_opaque_pass_2d/clipper_invocations
         0.911          2.000      112  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      112  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      112  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      112  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      112  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       99  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       99  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       99  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       99  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       99  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 10578 frames, summing to 10.66ms:

```text
    3.57 ms   33.4%  outside
    2.54 ms   23.8%  PreUpdate
    2.18 ms   20.5%  Update
    1.83 ms   17.2%  PostUpdate
    0.28 ms    2.7%  Last
    0.13 ms    1.2%  First
    0.07 ms    0.6%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.57     7.58     2.13   outside
    2.54     6.65     2.61   PreUpdate
    2.18     5.48     2.51   Update
    1.83     4.16     2.27   PostUpdate
    0.28     0.44     1.54   Last
    0.13     0.30     2.35   First
    0.07     0.18     2.54   RunFixedMainLoop
    0.04     0.08     2.15   SpawnScene
    0.02     0.05     2.24   StateTransition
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
  75.6%  game binary + its Rust/C deps
  20.1%  kernel
   3.9%  GPU driver / graphics stack
   0.4%  audio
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
     2.62%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.41%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     2.33%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.10%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.86%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.50%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.45%  Compute Task Po  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     1.04%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.98%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.83%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.79%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.75%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.70%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.66%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.64%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.64%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.63%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.51%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.46%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.45%  Compute Task Po  [kernel.kallsyms]              [k] futex_wake                                                                                                                              
     0.43%  Compute Task Po  ambition_game_bin              [.] _mi_page_free_collect                                                                                                                   
     0.41%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.41%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.40%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.39%  ambition_game_b  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.38%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.36%  Compute Task Po  [kernel.kallsyms]              [k] _raw_spin_lock                                                                                                                          
     0.36%  ambition_game_b  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.35%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.34%  Compute Task Po  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.34%  Compute Task Po  [kernel.kallsyms]              [k] mark_wake_futex                                                                                                                         
     0.32%  Compute Task Po  ambition_game_bin              [.] <async_executor::Executor>::spawn::<core::result::Result<(), alloc::boxed::Box<dyn core::any::Any + core::marker::Send>>, futures_lite::
     0.31%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.31%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.30%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
```

## Assets and render resources

- Decoded images: 77 → 401 (125.0 MP, 500.0 MB of decode work).
- Images resident at end: 334.
- **Resident image BYTES at end: 496.2 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 20 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **132 images (14.1 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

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
- `perf.data`: 1204148 bytes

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

