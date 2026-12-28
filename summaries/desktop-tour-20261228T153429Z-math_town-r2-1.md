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
      3.4       2   210.9   339.3   339.3   339.3    339.3
      4.4     120     8.3     5.7     8.8    59.2    250.6
      5.4      89    11.3     9.1    25.5    39.5     89.5
     51.6      97    10.4     9.8    14.5    18.4     27.4
     23.5      97    10.4    10.1    15.4    19.1     27.3
     27.5      97    10.4     9.9    15.7    18.6     27.3
     35.5      97    10.4     9.8    14.5    25.4     27.1
     16.4      98    10.4    10.1    15.0    17.5     27.0
```

Full series: `frame_times.csv`.

6 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    8.147s     339.2 ms
    8.490s     250.6 ms
   10.003s      89.5 ms
    7.808s      82.3 ms
    8.696s      59.3 ms
    9.190s      39.5 ms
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
      2.1        5       2      1       0      1
      5.4        6       2      1       0      1
      8.4        6       2      1       0      1
     11.4        6       2      1       0      1
     14.4        6       2      1       0      1
     17.4        6       2      1       0      1
     20.5        6       2      1       0      1
     23.5        6       2      1       0      1
     26.5        6       2      1       0      1
     29.5        6       2      1       0      1
     32.5        6       2      1       0      1
     35.5        6       2      1       0      1
     38.5        6       2      1       0      1
     41.6        6       2      1       0      1
     44.6        6       2      1       0      1
     47.6        6       2      1       0      1
     50.6        6       2      1       0      1
     53.6        6       2      1       0      1
     56.6        6       2      1       0      1
     59.7        6       2      1       0      1
     62.7        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=2.1s.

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

Peak active portal capture rigs: **0** of 0 at t=2.1s.

```text
        t  rigs  active  budget
      2.1     0       0  captures<=2
      7.4     0       0  captures<=2
     12.4     0       0  captures<=2
     17.4     0       0  captures<=2
     22.5     0       0  captures<=2
     27.5     0       0  captures<=2
     32.5     0       0  captures<=2
     37.5     0       0  captures<=2
     42.6     0       0  captures<=2
     47.6     0       0  captures<=2
     52.6     0       0  captures<=2
     57.6     0       0  captures<=2
     62.7     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **0** (largest dimension 0px) at t=2.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2430        0        0
       end       4096        2901        7        1
      peak       4096        2901        7        1
```

Peak sprites: **151** (0 visible), text2d 79, per-view projections 49 at t=5.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5576** in 42 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         4.554          5.574       60  render/main_transparent_pass_3d/elapsed_gpu
         1.009          1.229       60  render/main_opaque_pass_3d/elapsed_gpu
         0.458          0.586       61  render/upscaling/elapsed_gpu
         0.291          1.778       61  render/ui/elapsed_gpu
         0.146          0.424       60  render/main_transparent_pass_3d/elapsed_cpu
         0.051          0.110       60  render/main_opaque_pass_3d/elapsed_cpu
         0.038          0.040       61  render/main_opaque_pass_2d/elapsed_cpu
         0.026          0.073       61  render/ui/elapsed_cpu
         0.016          0.040       60  render/early_mesh_preprocessing/elapsed_gpu
         0.008          0.008       61  render/main_opaque_pass_2d/elapsed_gpu
         0.006          0.026       60  render/early_mesh_preprocessing/elapsed_cpu
         0.005          0.025       60  render/bin_unpacking/elapsed_cpu
         0.004          0.025       61  render/upscaling/elapsed_cpu
         0.003          0.017       60  render/bin_unpacking/elapsed_gpu
         0.002          0.018       61  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.002       61  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8013472.400    8054772.000       60  render/main_transparent_pass_3d/fragment_shader_invocations
   1918900.000    1918900.000       60  render/main_opaque_pass_3d/fragment_shader_invocations
    274418.426    4437120.000       61  render/ui/fragment_shader_invocations
      4018.800       4531.000       60  render/main_transparent_pass_3d/vertex_shader_invocations
      2008.900       2265.000       60  render/main_transparent_pass_3d/clipper_invocations
      1386.150       1460.000       60  render/main_transparent_pass_3d/clipper_primitives_out
       640.492        826.000       61  render/ui/vertex_shader_invocations
       332.000        332.000       60  render/main_opaque_pass_3d/vertex_shader_invocations
       319.246        412.000       61  render/ui/clipper_primitives_out
       319.246        412.000       61  render/ui/clipper_invocations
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

Mean milliseconds per frame over 5955 frames, summing to 10.50ms:

```text
    3.67 ms   34.9%  outside
    2.44 ms   23.3%  Update
    2.15 ms   20.5%  PreUpdate
    1.44 ms   13.7%  PostUpdate
    0.24 ms    2.3%  Last
    0.17 ms    1.6%  First
    0.14 ms    1.4%  AfterFirst
    0.12 ms    1.1%  AfterUpdate
    0.06 ms    0.5%  SpawnScene
    0.04 ms    0.4%  RunFixedMainLoop
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.67     3.69     1.01   outside
    2.44     3.02     1.24   Update
    2.15     3.27     1.52   PreUpdate
    1.44     2.55     1.77   PostUpdate
    0.24     0.41     1.70   Last
    0.17     0.24     1.40   First
    0.14     0.20     1.41   AfterFirst
    0.12     0.15     1.29   AfterUpdate
    0.06     0.07     1.15   SpawnScene
    0.04     0.06     1.37   RunFixedMainLoop
    0.02     0.03     1.24   StateTransition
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
  98.5%  the game itself
   1.5%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 98.5%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  76.5%  game binary + its Rust/C deps
  20.0%  kernel
   2.6%  GPU driver / graphics stack
   1.0%  audio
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
     4.41%  ambition_game_b  [unknown]                       [.] 0000000000000000                                                                                                                       
     2.93%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run           
     1.68%  content-look     [kernel.kallsyms]               [k] __d_lookup_rcu                                                                                                                         
     1.48%  ambition_game_b  libc.so.6                       [.] __memcmp_avx2_movbe                                                                                                                    
     1.35%  ambition_game_b  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     1.20%  content-look     [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     1.17%  ambition_game_b  ambition_game_bin               [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                        
     1.16%  ambition_game_b  ambition_game_bin               [.] mi_free                                                                                                                                
     1.04%  content-look     [kernel.kallsyms]               [k] inode_permission                                                                                                                       
     0.81%  ambition_game_b  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     0.80%  ambition_game_b  ambition_game_bin               [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::apply_deferred                                                          
     0.76%  ambition_game_b  ambition_game_bin               [.] blake3_hash_many_avx2                                                                                                                  
     0.69%  ambition_game_b  ambition_game_bin               [.] <antlr_rust::parser_atn_simulator::ParserATNSimulator>::closure_checking_stop_state::<antlr_rust::parser::BaseParser<yarnspinner_compil
     0.65%  ambition_game_b  ambition_game_bin               [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::run                                                                     
     0.52%  ambition_game_b  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     0.49%  ambition_game_b  [kernel.kallsyms]               [k] __mod_lruvec_page_state                                                                                                                
     0.47%  ambition_game_b  ambition_game_bin               [.] <wgpu_core::command::CommandEncoder>::finish                                                                                           
     0.46%  ambition_game_b  ambition_game_bin               [.] bevy_sprite_render::render::queue_sprites                                                                                              
     0.45%  threaded-ml      [kernel.kallsyms]               [k] rt_mutex_slowlock_block.constprop.0                                                                                                    
     0.45%  ambition_game_b  ambition_game_bin               [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::run_unsafe                                                              
     0.41%  ambition_game_b  ambition_game_bin               [.] <ron::parse::Parser>::skip_ws                                                                                                          
     0.40%  IO Task Pool (0  ambition_game_bin               [.] <fdeflate::decompress::Decompressor>::read                                                                                             
     0.40%  Compute Task Po  ambition_game_bin               [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                         
     0.39%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                          
     0.39%  ambition_game_b  ambition_game_bin               [.] mi_theap_malloc_aligned                                                                                                                
     0.38%  ambition_game_b  ambition_game_bin               [.] <antlr_rust::parser_atn_simulator::ParserATNSimulator>::closure_work::<antlr_rust::parser::BaseParser<yarnspinner_compiler::parser::gen
     0.37%  cpal_alsa_out    ambition_game_bin               [.] <kira::backend::resources::mixer::Mixer>::process                                                                                      
     0.37%  content-look     [kernel.kallsyms]               [k] link_path_walk.part.0.constprop.0                                                                                                      
     0.36%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                         
     0.34%  cpal_alsa_out    libm.so.6                       [.] __powf_fma                                                                                                                             
     0.34%  ambition_game_b  libc.so.6                       [.] __strlen_avx2                                                                                                                          
     0.33%  ambition_game_b  ambition_game_bin               [.] <wgpu_hal::vulkan::CommandBuffer as core::any::Any>::type_id                                                                           
     0.32%  ambition_game_b  libvulkan_intel.so              [.] 0x0000000000400130                                                                                                                     
     0.32%  threaded-ml      [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     0.31%  ambition_game_b  ambition_game_bin               [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                       
```

## Assets and render resources

- Decoded images: 80 → 339 (64.6 MP, 258.6 MB of decode work).
- Images resident at end: 339.
- **Resident image BYTES at end: 258.6 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **203 images (49.0 MP)** at 10.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ No notable texture decoded while gameplay was live.

18 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 534836 bytes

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

