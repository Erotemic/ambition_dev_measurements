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
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room frontier_capital_lower_wards ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:railway_road` |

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

Observed span of the game's own log: **70.6s**.

## Frame time

62 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      3.1       2   219.3   343.4   343.4   343.4    343.4
      6.1      59    17.0    11.6    23.3    98.7    211.2
      4.1     114     8.7     6.3     9.3    72.7    188.3
      8.1      61    16.5    12.6    25.5    56.3    131.8
      5.1      54    18.7    10.1    74.6   112.0    127.1
      9.1      63    16.1    14.7    26.6    27.7     79.4
     21.2      63    15.8    15.2    19.8    27.2     44.3
     24.2      69    14.6    14.7    18.6    19.0     31.2
```

Full series: `frame_times.csv`.

17 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    7.671s     345.1 ms
   10.083s     211.1 ms
    7.925s     188.2 ms
   12.264s     131.6 ms
    8.869s     126.8 ms
    9.334s     112.0 ms
    9.120s     104.0 ms
    9.856s      95.5 ms
    7.326s      94.0 ms
   13.616s      79.4 ms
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
    1        0     True  frontier_capital_lower_wards -> frontier_belt
```

Frames over 33.4 ms AFTER the last transition was logged (t=12.314s): **4**, worst 79.4 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 788 images / 323.7 MP in total; 76 were notable enough to print.

```text
ordered by: frame
before frontier_capital_lower_wards: 12 image(s), 23.3 MP
  character-sheet          6     9.3 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  parallax                 1     1.3 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.9        5       2      1       0      1
      5.1        6       2      1       0      1
      8.1        8       4      1       2      1
     11.1        6       2      1       0      1
     14.1        6       2      1       0      1
     17.2        6       2      1       0      1
     20.2        6       2      1       0      1
     23.2        6       2      1       0      1
     26.2        6       2      1       0      1
     29.2        6       2      1       0      1
     32.3        6       2      1       0      1
     35.3        6       2      1       0      1
     38.3        6       2      1       0      1
     41.3        6       2      1       0      1
     44.4        6       2      1       0      1
     47.4        6       2      1       0      1
     50.4        6       2      1       0      1
     53.4        6       2      1       0      1
     56.4        6       2      1       0      1
     59.4        6       2      1       0      1
     62.4        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=1.9s.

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

Peak active portal capture rigs: **0** of 0 at t=1.9s.

```text
        t  rigs  active  budget
      1.9     0       0  captures<=2
      7.1     0       0  captures<=2
     12.1     0       0  captures<=2
     17.2     0       0  captures<=2
     22.2     0       0  captures<=2
     27.2     0       0  captures<=2
     32.3     0       0  captures<=2
     37.3     0       0  captures<=2
     42.3     0       0  captures<=2
     47.4     0       0  captures<=2
     52.4     0       0  captures<=2
     57.4     0       0  captures<=2
     62.4     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=8.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2406        0        0
       end      16384        3215       79        1
      peak      16384        3215       79        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1604** (0 visible), text2d 665, per-view projections 152 at t=60.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5443** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         5.393         12.249       60  render/main_transparent_pass_3d/elapsed_gpu
         0.894          2.845       60  render/main_opaque_pass_3d/elapsed_gpu
         0.496          0.727       61  render/upscaling/elapsed_gpu
         0.379          3.920       61  render/ui/elapsed_gpu
         0.163          0.533       60  render/main_transparent_pass_3d/elapsed_cpu
         0.088          0.202       61  render/main_opaque_pass_2d/elapsed_gpu
         0.043          0.078       60  render/main_opaque_pass_3d/elapsed_cpu
         0.034          0.078       61  render/ui/elapsed_cpu
         0.019          0.040       61  render/main_opaque_pass_2d/elapsed_cpu
         0.018          0.044       60  render/early_mesh_preprocessing/elapsed_gpu
         0.007          0.025       60  render/early_mesh_preprocessing/elapsed_cpu
         0.006          0.024       60  render/bin_unpacking/elapsed_cpu
         0.005          0.024       61  render/upscaling/elapsed_cpu
         0.004          0.017       60  render/bin_unpacking/elapsed_gpu
         0.003          0.033       61  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.003       61  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8820896.867   11482232.000       60  render/main_transparent_pass_3d/fragment_shader_invocations
   1299722.333    3112596.000       60  render/main_opaque_pass_3d/fragment_shader_invocations
    297385.443    4436684.000       61  render/ui/fragment_shader_invocations
     78043.279      83520.000       61  render/main_opaque_pass_2d/fragment_shader_invocations
      4500.933       7255.000       60  render/main_transparent_pass_3d/vertex_shader_invocations
      2249.967       3627.000       60  render/main_transparent_pass_3d/clipper_invocations
       939.050       2078.000       60  render/main_transparent_pass_3d/clipper_primitives_out
       633.410        830.000       61  render/ui/vertex_shader_invocations
       315.705        414.000       61  render/ui/clipper_primitives_out
       315.705        414.000       61  render/ui/clipper_invocations
       206.933        384.000       60  render/early_mesh_preprocessing/compute_shader_invocations
       186.050       2377.000       60  render/main_opaque_pass_3d/vertex_shader_invocations
        93.050       1189.000       60  render/main_opaque_pass_3d/clipper_invocations
        33.517        158.000       60  render/main_opaque_pass_3d/clipper_primitives_out
         3.934          4.000       61  render/main_opaque_pass_2d/vertex_shader_invocations
         1.934          2.000       61  render/main_opaque_pass_2d/clipper_invocations
         1.934          2.000       61  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       61  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       61  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       61  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       61  render/main_transparent_pass_2d/clipper_primitives_out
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

Mean milliseconds per frame over 4240 frames, summing to 14.75ms:

```text
    4.76 ms   32.3%  Update
    4.30 ms   29.2%  PreUpdate
    3.56 ms   24.2%  PostUpdate
    1.47 ms   10.0%  outside
    0.37 ms    2.5%  Last
    0.13 ms    0.9%  First
    0.08 ms    0.5%  RunFixedMainLoop
    0.05 ms    0.3%  SpawnScene
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    4.76     6.72     1.41   Update
    4.30     8.98     2.09   PreUpdate
    3.56     5.44     1.53   PostUpdate
    1.47     2.32     1.58   outside
    0.37     0.46     1.24   Last
    0.13     0.18     1.35   First
    0.08     0.13     1.58   RunFixedMainLoop
    0.05     0.06     1.20   SpawnScene
    0.03     0.04     1.34   StateTransition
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
  99.3%  the game itself
   0.7%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.3%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  83.3%  game binary + its Rust/C deps
  14.2%  kernel
   2.1%  GPU driver / graphics stack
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
     3.02%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.79%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.40%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     1.26%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     1.02%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.91%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     0.79%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.75%  ambition_game_b  ambition_game_bin              [.] <&mut ambition_render::rendering::card_view::labels::realize_card_labels as core::ops::function::FnMut<(bevy_ecs::system::commands::Comm
     0.70%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.67%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.63%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.59%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.58%  ambition_game_b  [kernel.kallsyms]              [k] cap_vm_enough_memory                                                                                                                    
     0.53%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::vis
     0.51%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::float::<f32>                                                                                                      
     0.51%  IO Task Pool (1  ambition_game_bin              [.] symphonia_core::dsp::fft::no_simd::transform                                                                                            
     0.47%  ambition_game_b  ambition_game_bin              [.] <core::iter::adapters::flatten::FlatMap<core::iter::adapters::zip::Zip<core::iter::adapters::copied::Copied<core::slice::iter::Iter<u64>
     0.47%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.41%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.41%  ambition_game_b  ambition_game_bin              [.] <core::iter::adapters::map::Map<core::iter::adapters::map::Map<core::iter::adapters::map::Map<bevy_ecs::query::iter::QueryIter<(&ambitio
     0.40%  ambition_game_b  ambition_game_bin              [.] <&mut ambition_render::rendering::card_view::world_mesh::realize_color_meshes as core::ops::function::FnMut<(bevy_ecs::system::query::Qu
     0.40%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.39%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.38%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.37%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_shared_tangle::lifecycle::room_instance::LiveRooms>::of                                                          
     0.35%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::vis
     0.35%  Async Compute T  ambition_game_bin              [.] naga::front::wgsl::parse::lexer::consume_any::<naga::front::wgsl::parse::lexer::is_word_part>                                           
     0.34%  ambition_game_b  ambition_game_bin              [.] <<&mut bincode::de::Deserializer<_, _> as serde_core::de::Deserializer>::deserialize_tuple::Access<bincode::de::read::SliceReader, binco
     0.34%  IO Task Pool (0  ambition_game_bin              [.] png::filter::paeth::unfilter                                                                                                            
     0.32%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.32%  ambition_game_b  [kernel.kallsyms]              [k] select_task_rq_fair                                                                                                                     
     0.32%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     0.31%  ambition_game_b  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                        
     0.31%  ambition_game_b  ambition_game_bin              [.] <&mut ambition_platformer2d_runtime::door_locks::answer_door_lock_presses as core::ops::function::FnMut<(ambition_replay_messages::Repla
     0.31%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::integration::integrate_velocity_clusters                                                          
```

## Assets and render resources

- Decoded images: 80 → 788 (323.7 MP, 1295.0 MB of decode work).
- Images resident at end: 762.
- **Resident image BYTES at end: 1295.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **501 images (233.4 MP)** at 10.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 127) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 19 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **1 of 76 notable decodes landed during SETTLED play** (1.2 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.2MP  at 56.143s  sprites/full/entities/flame_tongues.png
```

76 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 567288 bytes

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

