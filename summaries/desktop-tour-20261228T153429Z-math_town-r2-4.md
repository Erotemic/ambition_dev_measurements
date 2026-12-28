# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `ef64e5de52d8` on `main` |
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

Observed span of the game's own log: **70.5s**.

## Frame time

62 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      3.3       2   205.0   329.6   329.6   329.6    329.6
      4.3     121     8.4     5.8     9.9    61.7    180.6
      5.4      85    11.6     9.4    19.6    45.8     82.4
      6.4      92    10.9    10.9    15.2    18.8     30.4
     40.5      94    10.7    10.1    15.0    25.1     29.2
     64.6      93    10.8    10.2    16.0    27.8     28.7
     51.6      95    10.6    10.3    15.1    18.6     27.9
      7.4      93    10.8    10.2    15.9    19.0     27.7
```

Full series: `frame_times.csv`.

7 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    8.272s     329.6 ms
    8.529s     180.6 ms
   10.035s      82.4 ms
    7.943s      79.9 ms
    8.786s      61.9 ms
    9.364s      45.5 ms
    9.260s      38.6 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 339 images / 64.6 MP in total; 18 were notable enough to print.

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
      2.2        5       2      1       0      1
      5.4        6       2      1       0      1
      8.4        6       2      1       0      1
     11.4        6       2      1       0      1
     14.4        6       2      1       0      1
     17.4        6       2      1       0      1
     20.4        6       2      1       0      1
     23.5        6       2      1       0      1
     26.5        6       2      1       0      1
     29.5        6       2      1       0      1
     32.5        6       2      1       0      1
     35.5        6       2      1       0      1
     38.5        6       2      1       0      1
     41.5        6       2      1       0      1
     44.5        6       2      1       0      1
     47.6        6       2      1       0      1
     50.6        6       2      1       0      1
     53.6        6       2      1       0      1
     56.6        6       2      1       0      1
     59.6        6       2      1       0      1
     62.6        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=2.2s.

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

Peak active portal capture rigs: **0** of 0 at t=2.2s.

```text
        t  rigs  active  budget
      2.2     0       0  captures<=2
      7.4     0       0  captures<=2
     12.4     0       0  captures<=2
     17.4     0       0  captures<=2
     22.4     0       0  captures<=2
     27.5     0       0  captures<=2
     32.5     0       0  captures<=2
     37.5     0       0  captures<=2
     42.5     0       0  captures<=2
     47.6     0       0  captures<=2
     52.6     0       0  captures<=2
     57.6     0       0  captures<=2
     62.6     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **0** (largest dimension 0px) at t=2.2s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2430        0        0
       end       4096        2901        7        1
      peak       4096        2901        7        1
```

Peak sprites: **133** (0 visible), text2d 79, per-view projections 49 at t=5.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5576** in 42 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         4.572          5.168       60  render/main_transparent_pass_3d/elapsed_gpu
         0.988          1.117       60  render/main_opaque_pass_3d/elapsed_gpu
         0.447          0.603       61  render/upscaling/elapsed_gpu
         0.293          1.772       61  render/ui/elapsed_gpu
         0.145          0.386       60  render/main_transparent_pass_3d/elapsed_cpu
         0.054          0.157       60  render/main_opaque_pass_3d/elapsed_cpu
         0.048          0.048       61  render/main_opaque_pass_2d/elapsed_cpu
         0.027          0.054       61  render/ui/elapsed_cpu
         0.017          0.046       60  render/early_mesh_preprocessing/elapsed_gpu
         0.006          0.007       61  render/main_opaque_pass_2d/elapsed_gpu
         0.005          0.026       60  render/early_mesh_preprocessing/elapsed_cpu
         0.005          0.025       60  render/bin_unpacking/elapsed_cpu
         0.004          0.023       61  render/upscaling/elapsed_cpu
         0.003          0.021       60  render/bin_unpacking/elapsed_gpu
         0.001          0.004       61  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.002       61  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8013554.667    8054772.000       60  render/main_transparent_pass_3d/fragment_shader_invocations
   1918900.000    1918900.000       60  render/main_opaque_pass_3d/fragment_shader_invocations
    274398.689    4437096.000       61  render/ui/fragment_shader_invocations
      4021.133       4687.000       60  render/main_transparent_pass_3d/vertex_shader_invocations
      2010.067       2343.000       60  render/main_transparent_pass_3d/clipper_invocations
      1386.417       1460.000       60  render/main_transparent_pass_3d/clipper_primitives_out
       639.574        826.000       61  render/ui/vertex_shader_invocations
       332.000        332.000       60  render/main_opaque_pass_3d/vertex_shader_invocations
       318.787        412.000       61  render/ui/clipper_primitives_out
       318.787        412.000       61  render/ui/clipper_invocations
       277.333        320.000       60  render/early_mesh_preprocessing/compute_shader_invocations
       166.000        166.000       60  render/main_opaque_pass_3d/clipper_invocations
        84.000         84.000       60  render/main_opaque_pass_3d/clipper_primitives_out
         3.000          3.000       61  render/main_opaque_pass_2d/vertex_shader_invocations
         1.000          1.000       61  render/main_opaque_pass_2d/clipper_invocations
         1.000          1.000       61  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       61  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       61  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       61  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       61  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       61  render/main_opaque_pass_2d/fragment_shader_invocations
         0.000          0.000       60  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 5832 frames, summing to 10.71ms:

```text
    3.23 ms   30.1%  outside
    2.48 ms   23.1%  Update
    2.25 ms   21.0%  PreUpdate
    1.96 ms   18.3%  PostUpdate
    0.25 ms    2.4%  Last
    0.17 ms    1.6%  First
    0.13 ms    1.2%  AfterFirst
    0.12 ms    1.1%  AfterUpdate
    0.06 ms    0.5%  SpawnScene
    0.04 ms    0.4%  RunFixedMainLoop
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.23     3.41     1.06   outside
    2.48     3.19     1.29   Update
    2.25     3.45     1.53   PreUpdate
    1.96     4.09     2.08   PostUpdate
    0.25     0.45     1.78   Last
    0.17     0.24     1.39   First
    0.13     0.18     1.37   AfterFirst
    0.12     0.15     1.29   AfterUpdate
    0.06     0.07     1.18   SpawnScene
    0.04     0.05     1.22   RunFixedMainLoop
    0.03     0.03     1.15   StateTransition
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
  98.6%  the game itself
   1.4%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 98.6%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  79.1%  game binary + its Rust/C deps
  18.0%  kernel
   2.2%  GPU driver / graphics stack
   0.7%  audio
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
     2.84%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.51%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.51%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     1.39%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.28%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     1.21%  ambition_game_b  ambition_game_bin              [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::run                                                                      
     0.96%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.87%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.72%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.67%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.64%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::message::message_registry::MessageRegistry>::run_updates                                                                     
     0.61%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     0.55%  content-look     [kernel.kallsyms]              [k] inode_permission                                                                                                                        
     0.55%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.55%  ambition_game_b  [kernel.kallsyms]              [k] migrate_task_rq_fair                                                                                                                    
     0.53%  threaded-ml      [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.49%  ambition_game_b  ambition_game_bin              [.] ambition_sprite_sheet::character::rigged::art_overhang                                                                                  
     0.48%  Async Compute T  ambition_game_bin              [.] _RNvNtNtNtNtCs6RfYC6TnJv3_4naga5front4wgsl5parse5lexer13consume_token.llvm.15813076109004415812                                         
     0.48%  Compute Task Po  ambition_game_bin              [.] <std::sys::sync::condvar::futex::Condvar>::wait                                                                                         
     0.46%  cpal_alsa_out    ambition_game_bin              [.] <kira::backend::resources::ResourceStorage<kira::track::sub::Track>>::remove_and_add::<<kira::backend::resources::mixer::Mixer>::on_star
     0.45%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.44%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.44%  ambition_game_b  ambition_game_bin              [.] <murmur3::murmur3_32::MurmurHasher as core::hash::Hasher>::finish                                                                       
     0.43%  ambition_game_b  ambition_game_bin              [.] <ambition_sprite_part_format::parts::Published>::validate_hierarchy                                                                     
     0.42%  ambition_game_b  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.40%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                           
     0.39%  ambition_game_b  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                        
     0.39%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.39%  ambition_game_b  [kernel.kallsyms]              [k] xas_create_range                                                                                                                        
     0.38%  ambition_game_b  ambition_game_bin              [.] _RNvXsa_NtNtCsjGkSgScIaCn_8bevy_ecs6system15function_systemINtB5_14FunctionSystemFINtNtB7_5query5QueryRNtNtCsdB4Q1ypQ535_11bevy_render4v
     0.37%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::World>::register_bundle_info::<ambition_render::rendering::actors::rigged::readiness::SourceDraw>                     
     0.37%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.36%  content-look     [kernel.kallsyms]              [k] link_path_walk.part.0.constprop.0                                                                                                       
     0.36%  ambition_game_b  [kernel.kallsyms]              [k] copy_user_enhanced_fast_string                                                                                                          
     0.35%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
```

## Assets and render resources

- Decoded images: 80 → 339 (64.6 MP, 258.6 MB of decode work).
- Images resident at end: 339.
- **Resident image BYTES at end: 258.6 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **169 images (19.0 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ No notable texture decoded while gameplay was live.

18 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 544524 bytes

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

