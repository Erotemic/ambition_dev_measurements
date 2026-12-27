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
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room math_town_street ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:math_town` |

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
      3.1       2   226.2   357.6   357.6   357.6    357.6
      4.2     103    10.3     7.0    17.1    60.0    183.5
      5.2      74    13.2    10.2    21.5    43.9     86.2
     50.5      79    12.8    12.2    16.2    32.7     39.7
     27.3      80    12.5    12.4    16.6    22.9     37.4
     28.3      78    12.9    12.5    19.6    26.0     37.3
     13.2      81    12.5    12.3    16.4    28.9     36.2
     65.6      80    12.7    12.2    16.9    27.6     35.3
```

Full series: `frame_times.csv`.

16 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    7.947s     359.4 ms
    8.189s     183.4 ms
    7.587s      93.7 ms
    9.769s      86.2 ms
    8.428s      60.0 ms
    9.104s      43.7 ms
    8.967s      42.3 ms
   55.176s      39.6 ms
    9.006s      38.5 ms
   31.723s      37.3 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 337 images / 64.1 MP in total; 18 were notable enough to print.

```text
ordered by: frame
before math_town_street: 7 image(s), 15.5 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  character-sheet          1     1.5 MP
  parallax                 1     1.3 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.9        5       2      1       0      1
      7.2        6       2      1       0      1
     12.2        6       2      1       0      1
     17.3        6       2      1       0      1
     22.3        6       2      1       0      1
     27.3        6       2      1       0      1
     32.4        6       2      1       0      1
     37.4        6       2      1       0      1
     42.4        6       2      1       0      1
     47.5        6       2      1       0      1
     52.5        6       2      1       0      1
     57.5        6       2      1       0      1
     62.6        6       2      1       0      1
     67.6        6       2      1       0      1
     72.6        6       2      1       0      1
     77.7        6       2      1       0      1
     82.7        6       2      1       0      1
     87.8        6       2      1       0      1
     92.8        6       2      1       0      1
     97.8        6       2      1       0      1
    102.8        6       2      1       0      1
    107.9        6       2      1       0      1
    112.9        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=1.9s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=1.9s.

```text
        t  rigs  active  budget
      1.9     0       0  captures<=2
     11.2     0       0  captures<=2
     20.3     0       0  captures<=2
     29.4     0       0  captures<=2
     38.4     0       0  captures<=2
     47.5     0       0  captures<=2
     56.5     0       0  captures<=2
     65.6     0       0  captures<=2
     74.7     0       0  captures<=2
     83.7     0       0  captures<=2
     92.8     0       0  captures<=2
    101.8     0       0  captures<=2
    110.9     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **0** (largest dimension 0px) at t=1.9s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2403        0        0
       end       4096        2868        7        1
      peak       4096        2868        7        1
```

Peak sprites: **143** (0 visible), text2d 155, per-view projections 49 at t=5.2s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5429** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         5.447          8.030      110  render/main_transparent_pass_3d/elapsed_gpu
         0.852          1.115      110  render/main_opaque_pass_3d/elapsed_gpu
         0.462          0.603      111  render/upscaling/elapsed_gpu
         0.285          1.700      111  render/ui/elapsed_gpu
         0.159          0.333      110  render/main_transparent_pass_3d/elapsed_cpu
         0.035          0.084      110  render/main_opaque_pass_3d/elapsed_cpu
         0.025          0.054      111  render/ui/elapsed_cpu
         0.019          0.562      110  render/early_mesh_preprocessing/elapsed_gpu
         0.018          0.020      111  render/main_opaque_pass_2d/elapsed_cpu
         0.007          0.007      111  render/main_opaque_pass_2d/elapsed_gpu
         0.004          0.021      111  render/upscaling/elapsed_cpu
         0.004          0.017      110  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.008      110  render/bin_unpacking/elapsed_cpu
         0.003          0.021      110  render/bin_unpacking/elapsed_gpu
         0.001          0.020      111  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004      111  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
  10776552.727   11493144.000      110  render/main_transparent_pass_3d/fragment_shader_invocations
   1510776.000    1510776.000      110  render/main_opaque_pass_3d/fragment_shader_invocations
    231326.450    4437076.000      111  render/ui/fragment_shader_invocations
      4151.327       5019.000      110  render/main_transparent_pass_3d/vertex_shader_invocations
      2075.164       2509.000      110  render/main_transparent_pass_3d/clipper_invocations
      1434.018       1866.000      110  render/main_transparent_pass_3d/clipper_primitives_out
       633.820        826.000      111  render/ui/vertex_shader_invocations
       315.910        412.000      111  render/ui/clipper_primitives_out
       315.910        412.000      111  render/ui/clipper_invocations
       224.000        224.000      110  render/main_opaque_pass_3d/vertex_shader_invocations
       223.418        256.000      110  render/early_mesh_preprocessing/compute_shader_invocations
       112.000        112.000      110  render/main_opaque_pass_3d/clipper_invocations
        52.000         52.000      110  render/main_opaque_pass_3d/clipper_primitives_out
         3.000          3.000      111  render/main_opaque_pass_2d/vertex_shader_invocations
         1.000          1.000      111  render/main_opaque_pass_2d/clipper_invocations
         1.000          1.000      111  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      111  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      111  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      111  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      111  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      111  render/main_opaque_pass_2d/fragment_shader_invocations
         0.000          0.000      110  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 9414 frames, summing to 12.00ms:

```text
    3.53 ms   29.4%  outside
    3.03 ms   25.3%  Update
    2.72 ms   22.7%  PreUpdate
    2.13 ms   17.8%  PostUpdate
    0.33 ms    2.7%  Last
    0.13 ms    1.1%  First
    0.06 ms    0.5%  RunFixedMainLoop
    0.05 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.53     7.97     2.26   outside
    3.03     5.17     1.71   Update
    2.72     5.97     2.19   PreUpdate
    2.13     4.59     2.15   PostUpdate
    0.33     0.46     1.42   Last
    0.13     0.32     2.51   First
    0.06     0.12     1.92   RunFixedMainLoop
    0.05     0.09     2.01   SpawnScene
    0.02     0.04     1.63   StateTransition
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
   0.7%  audio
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
  75.8%  game binary + its Rust/C deps
  21.3%  kernel
   2.5%  GPU driver / graphics stack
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
     2.89%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     2.20%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     2.16%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.01%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.93%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.67%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.19%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.85%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.84%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.75%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.74%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.73%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.70%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.66%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.60%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.57%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.53%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.48%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.48%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.47%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.43%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.42%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::unbounded::Unbounded<async_task::runnable::Runnable>>::pop                                                           
     0.37%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.36%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.33%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.33%  Compute Task Po  ambition_game_bin              [.] _RNvMs1_NtCs14YtULSvDw6_10async_task3rawINtB5_7RawTaskINtCs5qQLzTMshYY_14async_executor15AsyncCallOnDropINtNtCsl3tN2pGYYNh_12futures_lit
     0.33%  ambition_game_b  ambition_game_bin              [.] unicode_ident::is_xid_continue                                                                                                          
     0.32%  ambition_game_b  ambition_game_bin              [.] <wgpu_core::track::texture::TextureUsageScope>::merge_single                                                                            
     0.32%  ambition_game_b  ambition_game_bin              [.] <async_task::task::FallibleTask<core::result::Result<(), alloc::boxed::Box<dyn core::any::Any + core::marker::Send>>> as core::future::f
     0.30%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.30%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                           
     0.29%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.29%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.29%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                           
     0.28%  ambition_game_b  [kernel.kallsyms]              [k] available_idle_cpu                                                                                                                      
```

## Assets and render resources

- Decoded images: 80 → 337 (64.1 MP, 256.5 MB of decode work).
- Images resident at end: 337.
- **Resident image BYTES at end: 256.5 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **221 images (34.3 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ No notable texture decoded while gameplay was live.

18 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1078332 bytes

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

