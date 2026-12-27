# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `8a794a031fc1` on `main` |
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
| scenario | `ambition-autoplay:mary_o` |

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

Observed span of the game's own log: **70.5s**.

## Frame time

63 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     15.0     136     7.6     6.4     7.8    40.4    115.7
      3.0      11    19.9     5.1   101.1   101.1    101.1
     16.0     105     9.3     9.2    13.1    23.1     80.5
     35.1      99    10.2     9.6    15.9    26.5     31.1
     50.2     106     9.5    10.0    12.4    14.5     23.3
     44.2     115     8.8     9.5    11.5    12.0     23.2
     18.1     115     8.7     9.1    11.4    12.2     22.3
     52.2     112     8.9     9.8    11.8    14.7     22.3
```

Full series: `frame_times.csv`.

5 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   19.507s     115.6 ms
    7.645s     103.2 ms
   19.835s      78.6 ms
    7.542s      70.5 ms
   19.757s      39.4 ms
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
    1       50     True  mary_o_1_1 -> mary_o_1_2
```

Frames over 33.4 ms AFTER the last transition was logged (t=39.428s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 217 images / 43.9 MP in total; 14 were notable enough to print.

```text
ordered by: frame
before mary_o_1_1: 9 image(s), 16.1 MP
  fx-sheet                 3     6.6 MP
  vanity-card              2     4.9 MP
  parallax                 3     3.6 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.0        5       2      1       0      1
      5.0        5       2      1       0      1
      8.0        5       2      1       0      1
     11.0        5       2      1       0      1
     14.0        5       2      1       0      1
     17.1        6       2      1       0      1
     20.1        6       2      1       0      1
     23.1        6       2      1       0      1
     26.1        6       2      1       0      1
     29.1        6       2      1       0      1
     32.1        6       2      1       0      1
     35.1        6       2      1       0      1
     38.2        6       2      1       0      1
     41.2        6       2      1       0      1
     44.2        6       2      1       0      1
     47.2        6       2      1       0      1
     50.2        6       2      1       0      1
     53.2        6       2      1       0      1
     56.2        6       2      1       0      1
     59.2        6       2      1       0      1
     62.3        6       2      1       0      1
     65.3        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=2.0s.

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

Peak active portal capture rigs: **0** of 0 at t=2.0s.

```text
        t  rigs  active  budget
      2.0     0       0  captures<=2
      7.0     0       0  captures<=2
     12.0     0       0  captures<=2
     17.1     0       0  captures<=2
     22.1     0       0  captures<=2
     27.1     0       0  captures<=2
     32.1     0       0  captures<=2
     37.2     0       0  captures<=2
     42.2     0       0  captures<=2
     47.2     0       0  captures<=2
     52.2     0       0  captures<=2
     57.2     0       0  captures<=2
     62.3     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **0** (largest dimension 0px) at t=2.0s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2390        0        0
       end       8192        2983       27        1
      peak       8192        2983       28        1
```

⚠ Entity count rose by 4096 over the session and was **still
climbing in the second half** (+4096 after t=34.1s). Growth that never falls across room
transitions is the shape of a lifecycle leak; check `runtime_census.csv`
against the room markers in `timeline.md`.

Peak sprites: **568** (0 visible), text2d 35, per-view projections 37 at t=38.2s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5440** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         2.122          4.107       50  render/main_transparent_pass_3d/elapsed_gpu
         0.736          2.839       63  render/ui/elapsed_gpu
         0.497          0.619       62  render/upscaling/elapsed_gpu
         0.111          0.216       50  render/main_transparent_pass_3d/elapsed_cpu
         0.038          0.041       63  render/main_opaque_pass_2d/elapsed_cpu
         0.024          0.060       63  render/ui/elapsed_cpu
         0.018          0.035       50  render/early_mesh_preprocessing/elapsed_gpu
         0.007          0.021       63  render/main_opaque_pass_2d/elapsed_gpu
         0.006          0.024       50  render/bin_unpacking/elapsed_cpu
         0.005          0.029       50  render/early_mesh_preprocessing/elapsed_cpu
         0.004          0.019       62  render/upscaling/elapsed_cpu
         0.003          0.022       50  render/main_opaque_pass_3d/elapsed_cpu
         0.003          0.021       50  render/bin_unpacking/elapsed_gpu
         0.002          0.016       50  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.017       63  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.003       63  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   4279523.040    5230496.000       50  render/main_transparent_pass_3d/fragment_shader_invocations
   1162912.635    4776424.000       63  render/ui/fragment_shader_invocations
     20986.760      25271.000       50  render/main_transparent_pass_3d/vertex_shader_invocations
     10492.880      12635.000       50  render/main_transparent_pass_3d/clipper_invocations
       512.540        884.000       50  render/main_transparent_pass_3d/clipper_primitives_out
       405.333        502.000       63  render/ui/vertex_shader_invocations
       201.683        250.000       63  render/ui/clipper_primitives_out
       201.683        250.000       63  render/ui/clipper_invocations
       102.400        192.000       50  render/early_mesh_preprocessing/compute_shader_invocations
         2.952          3.000       63  render/main_opaque_pass_2d/vertex_shader_invocations
         0.984          1.000       63  render/main_opaque_pass_2d/clipper_invocations
         0.984          1.000       63  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       63  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       63  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       63  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       63  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       63  render/main_opaque_pass_2d/fragment_shader_invocations
         0.000          0.000       50  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       50  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       50  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       50  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       50  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 7817 frames, summing to 8.10ms:

```text
    2.48 ms   30.6%  Update
    2.06 ms   25.5%  PostUpdate
    1.83 ms   22.6%  PreUpdate
    1.24 ms   15.4%  outside
    0.25 ms    3.1%  Last
    0.11 ms    1.4%  First
    0.06 ms    0.7%  RunFixedMainLoop
    0.04 ms    0.5%  SpawnScene
    0.02 ms    0.3%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.48     5.23     2.11   Update
    2.06     3.88     1.88   PostUpdate
    1.83     4.32     2.36   PreUpdate
    1.24     1.77     1.42   outside
    0.25     0.36     1.43   Last
    0.11     0.17     1.47   First
    0.06     0.11     1.86   RunFixedMainLoop
    0.04     0.08     1.77   SpawnScene
    0.02     0.04     1.76   StateTransition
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
  81.5%  game binary + its Rust/C deps
  15.4%  kernel
   2.1%  GPU driver / graphics stack
   0.9%  audio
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
     2.24%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.42%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     1.32%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     1.32%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.28%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     1.18%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     1.17%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.99%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.90%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.65%  content-look     [kernel.kallsyms]              [k] apparmor_inode_getattr                                                                                                                  
     0.62%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.54%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells::{closure#3}                                                    
     0.54%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.47%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.45%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::system::function_system::FunctionSystem<fn(bevy_ecs::system::commands::Commands, core::option::Option<bevy_ecs::change_detect
     0.44%  ambition_game_b  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.44%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.44%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                           
     0.44%  content-look     [kernel.kallsyms]              [k] step_into                                                                                                                               
     0.40%  Compute Task Po  ambition_game_bin              [.] <wgpu_core::global::Global>::render_pass_draw_indexed                                                                                   
     0.40%  ambition_game_b  ambition_game_bin              [.] <async_task::task::Task<core::result::Result<(), alloc::boxed::Box<dyn core::any::Any + core::marker::Send>>> as core::ops::drop::Drop>:
     0.40%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.39%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds                                                                       
     0.37%  threaded-ml      [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.37%  content-look     [kernel.kallsyms]              [k] link_path_walk.part.0.constprop.0                                                                                                       
     0.37%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation                                                            
     0.35%  ambition_game_b  ambition_game_bin              [.] futures_lite::future::block_on::<(), <bevy_tasks::task_pool::Scope<core::result::Result<bevy_app::sub_app::SubApp, async_channel::RecvEr
     0.34%  Compute Task Po  [kernel.kallsyms]              [k] __update_idle_core                                                                                                                      
     0.34%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells                                                                 
     0.34%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters                                                                   
     0.33%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.32%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                           
     0.32%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::integration::integrate_velocity_clusters                                                          
     0.31%  content-look     [kernel.kallsyms]              [k] inode_permission                                                                                                                        
     0.31%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
```

## Assets and render resources

- Decoded images: 77 → 217 (43.9 MP, 175.5 MB of decode work).
- Images resident at end: 186.
- **Resident image BYTES at end: 175.5 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **132 images (14.1 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 1 notable decode(s) (9.1 MP) landed AFTER the first `room-loaded` (frame 1969) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   9.1MP  f   1975  content://ambition_shared/__art/bundles/c90b473a5f792f666111cd9cf9e9194a8d027725a78471a72bdac43ff7231f56/runtime/full/sprites/full/mary_o_v2_cosmic_spritesheet.png
```

⚠ 1 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **3 of 14 notable decodes landed during SETTLED play** (3.6 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.6MP  at 35.786s  content://ambition_shared/backgrounds/parallax_layers/full/starless_near_background.png
   1.0MP  at 35.772s  content://ambition_shared/backgrounds/parallax_layers/full/starless_sky.png
   1.0MP  at 35.772s  content://ambition_shared/backgrounds/parallax_layers/full/starless_far_backplate.png
```

14 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 705580 bytes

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

