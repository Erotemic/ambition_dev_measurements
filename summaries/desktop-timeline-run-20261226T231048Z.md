# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `18c62780caa1` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.98.0 (88d9e12ae 2026-08-18)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room frontier_siding_rail_station ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:railway` |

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

Observed span of the game's own log: **180.7s**.

## Frame time

161 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     14.0      28    39.3    11.0   121.5   562.2    562.2
     10.9      83    14.5     6.6    30.2   181.4    307.4
      9.7       3   195.7   162.9   284.4   284.4    284.4
     13.0      56    18.6    11.2    23.7    75.6    284.3
     18.1      66    15.3    12.0    25.5    52.9    124.7
     11.9      50    19.8    12.2    84.2   108.7    108.7
     15.0      76    13.0    10.6    23.2    38.5     97.1
     19.1      64    15.8    14.8    25.4    30.2     47.6
```

Full series: `frame_times.csv`.

30 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   22.211s     562.2 ms
   19.178s     307.4 ms
   17.866s     284.4 ms
   21.144s     284.2 ms
   18.543s     181.4 ms
   17.582s     163.0 ms
   18.006s     139.9 ms
   25.975s     124.6 ms
   21.648s     121.4 ms
   20.094s     108.7 ms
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
    1        0     True  frontier_siding_rail_station -> frontier_siding_rail_station
    2        0     True  frontier_siding_rail_station -> frontier_belt
```

Frames over 33.4 ms AFTER the last transition was logged (t=26.022s): **8**, worst 52.9 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 729 images / 340.2 MP in total; 78 were notable enough to print.

```text
ordered by: frame
before frontier_siding_rail_station: 11 image(s), 25.0 MP
  parallax                 5    11.0 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  character-sheet          1     1.3 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      8.6        5       2      1       0      1
     17.0        6       2      1       0      1
     25.1        6       2      1       0      1
     33.2        6       2      1       0      1
     41.2        6       2      1       0      1
     49.3        6       2      1       0      1
     57.3        6       2      1       0      1
     65.4        6       2      1       0      1
     73.4        6       2      1       0      1
     81.5        6       2      1       0      1
     89.5        6       2      1       0      1
     97.6        6       2      1       0      1
    105.7        6       2      1       0      1
    113.8        6       2      1       0      1
    121.8        6       2      1       0      1
    129.9        6       2      1       0      1
    137.9        6       2      1       0      1
    146.0        6       2      1       0      1
    154.1        6       2      1       0      1
    162.2        6       2      1       0      1
    170.2        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=8.6s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=8.6s.

```text
        t  rigs  active  budget
      8.6     0       0  captures<=2
     22.1     0       0  captures<=2
     35.2     0       0  captures<=2
     48.3     0       0  captures<=2
     61.4     0       0  captures<=2
     74.4     0       0  captures<=2
     87.5     0       0  captures<=2
    100.6     0       0  captures<=2
    113.8     0       0  captures<=2
    126.9     0       0  captures<=2
    140.0     0       0  captures<=2
    153.1     0       0  captures<=2
    166.2     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=18.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2395        0        0
       end      16384        3216       76        1
      peak      16384        3216       76        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1576** (0 visible), text2d 466, per-view projections 184 at t=153.1s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5427** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         6.077         10.980      159  render/main_transparent_pass_3d/elapsed_gpu
         0.618          1.442      159  render/main_opaque_pass_3d/elapsed_gpu
         0.514          0.728      160  render/upscaling/elapsed_gpu
         0.362          2.122      160  render/ui/elapsed_gpu
         0.166          0.413      159  render/main_transparent_pass_3d/elapsed_cpu
         0.097          0.101      160  render/main_opaque_pass_2d/elapsed_gpu
         0.038          0.094      159  render/main_opaque_pass_3d/elapsed_cpu
         0.027          0.064      160  render/ui/elapsed_cpu
         0.017          0.049      159  render/early_mesh_preprocessing/elapsed_gpu
         0.014          0.037      160  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.021      159  render/early_mesh_preprocessing/elapsed_cpu
         0.004          0.024      160  render/upscaling/elapsed_cpu
         0.004          0.011      159  render/bin_unpacking/elapsed_cpu
         0.003          0.022      159  render/bin_unpacking/elapsed_gpu
         0.001          0.015      160  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.003      160  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   7562930.264    9595784.000      159  render/main_transparent_pass_3d/fragment_shader_invocations
    935184.679    1756416.000      159  render/main_opaque_pass_3d/fragment_shader_invocations
    270878.400    4437120.000      160  render/ui/fragment_shader_invocations
     79866.000      83520.000      160  render/main_opaque_pass_2d/fragment_shader_invocations
      4412.233       8739.000      159  render/main_transparent_pass_3d/vertex_shader_invocations
      2205.616       4369.000      159  render/main_transparent_pass_3d/clipper_invocations
       952.283       2634.000      159  render/main_transparent_pass_3d/clipper_primitives_out
       626.400        838.000      160  render/ui/vertex_shader_invocations
       312.200        418.000      160  render/ui/clipper_primitives_out
       312.200        418.000      160  render/ui/clipper_invocations
       218.396       2413.000      159  render/main_opaque_pass_3d/vertex_shader_invocations
       217.358        320.000      159  render/early_mesh_preprocessing/compute_shader_invocations
       109.226       1207.000      159  render/main_opaque_pass_3d/clipper_invocations
        38.943        171.000      159  render/main_opaque_pass_3d/clipper_primitives_out
         3.956          4.000      160  render/main_opaque_pass_2d/vertex_shader_invocations
         1.956          2.000      160  render/main_opaque_pass_2d/clipper_invocations
         1.956          2.000      160  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      160  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      160  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      160  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      160  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      159  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 10587 frames, summing to 15.36ms:

```text
    4.70 ms   30.6%  Update
    4.10 ms   26.7%  PreUpdate
    3.37 ms   21.9%  PostUpdate
    2.55 ms   16.6%  outside
    0.39 ms    2.5%  Last
    0.12 ms    0.8%  First
    0.06 ms    0.4%  RunFixedMainLoop
    0.05 ms    0.3%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    4.70     6.43     1.37   Update
    4.10    10.69     2.61   PreUpdate
    3.37     5.26     1.56   PostUpdate
    2.55     6.34     2.49   outside
    0.39     0.44     1.12   Last
    0.12     0.33     2.72   First
    0.06     0.11     1.78   RunFixedMainLoop
    0.05     0.05     1.12   SpawnScene
    0.02     0.04     1.58   StateTransition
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
  99.6%  the game itself
   0.4%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.6%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  78.0%  game binary + its Rust/C deps
  19.6%  kernel
   2.2%  GPU driver / graphics stack
   0.2%  audio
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
     2.13%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.02%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.63%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.57%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.56%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.54%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.40%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.98%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.98%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.71%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.64%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.59%  Compute Task Po  ambition_game_bin              [.] <&mut ambition_render::rendering::card_view::paint_order::extract_cards as core::ops::function::FnMut<(bevy_render::extract_param::Extra
     0.51%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.49%  Compute Task Po  ambition_game_bin              [.] _mi_page_free_collect                                                                                                                   
     0.48%  ambition_game_b  ambition_game_bin              [.] <core::iter::adapters::flatten::FlatMap<core::iter::adapters::zip::Zip<core::iter::adapters::copied::Copied<core::slice::iter::Iter<u64>
     0.47%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.47%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.43%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.43%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.43%  ambition_game_b  ambition_game_bin              [.] <&mut ambition_render::rendering::card_view::world_mesh::realize_color_meshes as core::ops::function::FnMut<(bevy_ecs::system::query::Qu
     0.43%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.42%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.41%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::vis
     0.39%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.38%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.36%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.36%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::vis
     0.36%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.34%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.34%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.34%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.33%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.32%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.31%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.31%  ambition_game_b  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
```

## Assets and render resources

- Decoded images: 85 → 730 (340.3 MP, 1361.4 MB of decode work).
- Images resident at end: 713.
- **Resident image BYTES at end: 1361.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **596 images (276.6 MP)** at 17.9s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 84) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 3 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **3 of 78 notable decodes landed during SETTLED play** (11.7 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   6.7MP  at 51.408s  content://ambition_shared/__art/bundles/18e673385016e8941e516cdc2edd07fd5016649adee283fb632d8d0ef5fc0405/runtime/full/sprites/full/air_elemental_spritesheet.png
   3.9MP  at 51.360s  content://ambition_shared/__art/bundles/ffc4cebfef20c089f376d4643be0c17cc1fc385a5963a9c02f57b03c2718503a/runtime/full/sprites/full/fia_touched_parts.png
   1.1MP  at 17.815s  content://ambition_shared/__art/bundles/0c53a34cbab6cc7ba9f7108c291e4ae6a13ee96baa02c3d6778196e9d3ae8528/runtime/full/sprites/full/rocq_parts.png
```

78 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1507960 bytes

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

