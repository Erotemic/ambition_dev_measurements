# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `e6ca1b8e4132` on `main` |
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

Observed span of the game's own log: **71.0s**.

## Frame time

49 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     17.9     103   107.5     6.7    18.4    50.6  10180.7
      4.9       2   279.8   451.5   451.5   451.5    451.5
      5.9     116     8.6     6.0     8.8    62.1    229.5
     18.9      77    13.5     8.0    17.8   123.4    196.9
      6.9      79    12.8     8.0    40.0    79.8    142.8
     21.0     104    10.4     9.6    13.7    30.5    122.1
     23.1      68    15.1    13.8    24.3    26.3     81.2
     22.0      70    14.3    13.8    20.0    24.6     67.0
```

Full series: `frame_times.csv`.

18 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   24.002s   10180.9 ms
   10.928s     451.4 ms
   11.225s     229.5 ms
   24.805s     197.0 ms
   12.223s     142.9 ms
   24.146s     123.7 ms
   27.079s     122.1 ms
   10.477s     107.6 ms
   28.461s      81.3 ms
   12.856s      79.9 ms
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

Frames over 33.4 ms AFTER the last transition was logged (t=27.102s): **2**, worst 81.3 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 788 images / 321.9 MP in total; 75 were notable enough to print.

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
      3.7        5       2      1       0      1
      5.9        5       2      1       0      1
     17.9        6       2      1       0      1
     20.0        6       2      1       0      1
     22.0        6       2      1       0      1
     24.1        6       2      1       0      1
     26.1        6       2      1       0      1
     28.1        6       2      1       0      1
     30.1        6       2      1       0      1
     32.1        6       2      1       0      1
     34.1        6       2      1       0      1
     36.2        6       2      1       0      1
     38.2        6       2      1       0      1
     40.2        6       2      1       0      1
     42.2        6       2      1       0      1
     44.2        6       2      1       0      1
     46.2        6       2      1       0      1
     48.2        6       2      1       0      1
     50.3        6       2      1       0      1
     52.3        6       2      1       0      1
     54.3        6       2      1       0      1
     56.3        6       2      1       0      1
     58.3        6       2      1       0      1
     60.3        6       2      1       0      1
     62.3        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=3.7s.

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

Peak active portal capture rigs: **0** of 0 at t=3.7s.

```text
        t  rigs  active  budget
      3.7     0       0  captures<=2
     17.9     0       0  captures<=2
     22.0     0       0  captures<=2
     26.1     0       0  captures<=2
     30.1     0       0  captures<=2
     34.1     0       0  captures<=2
     38.2     0       0  captures<=2
     42.2     0       0  captures<=2
     46.2     0       0  captures<=2
     50.3     0       0  captures<=2
     54.3     0       0  captures<=2
     58.3     0       0  captures<=2
     62.3     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=21.0s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2443        0        0
       end      16384        3257       85        1
      peak      16384        3257       85        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1525** (0 visible), text2d 342, per-view projections 137 at t=37.2s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5675** in 42 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.512          9.981       47  render/main_transparent_pass_3d/elapsed_gpu
         1.159          3.014       47  render/main_opaque_pass_3d/elapsed_gpu
         0.506          0.757       48  render/upscaling/elapsed_gpu
         0.385          1.698       48  render/ui/elapsed_gpu
         0.168          0.189       48  render/main_opaque_pass_2d/elapsed_gpu
         0.141          0.380       47  render/main_transparent_pass_3d/elapsed_cpu
         0.057          0.183       47  render/main_opaque_pass_3d/elapsed_cpu
         0.035          0.037       48  render/main_opaque_pass_2d/elapsed_cpu
         0.034          0.070       48  render/ui/elapsed_cpu
         0.016          0.032       47  render/early_mesh_preprocessing/elapsed_gpu
         0.007          0.027       47  render/early_mesh_preprocessing/elapsed_cpu
         0.006          0.024       48  render/upscaling/elapsed_cpu
         0.006          0.022       47  render/bin_unpacking/elapsed_cpu
         0.003          0.024       48  render/main_transparent_pass_2d/elapsed_cpu
         0.003          0.006       47  render/bin_unpacking/elapsed_gpu
         0.002          0.020       48  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   5179157.106    7441656.000       47  render/main_transparent_pass_3d/fragment_shader_invocations
   1781625.362    2847280.000       47  render/main_opaque_pass_3d/fragment_shader_invocations
    421952.500    4436664.000       48  render/ui/fragment_shader_invocations
     74820.000      83520.000       48  render/main_opaque_pass_2d/fragment_shader_invocations
      4889.809       8967.000       47  render/main_transparent_pass_3d/vertex_shader_invocations
      2444.404       4483.000       47  render/main_transparent_pass_3d/clipper_invocations
      1024.043       2792.000       47  render/main_transparent_pass_3d/clipper_primitives_out
       648.583        830.000       48  render/ui/vertex_shader_invocations
       565.277       2753.000       47  render/main_opaque_pass_3d/vertex_shader_invocations
       323.292        414.000       48  render/ui/clipper_primitives_out
       323.292        414.000       48  render/ui/clipper_invocations
       282.681       1377.000       47  render/main_opaque_pass_3d/clipper_invocations
       253.277        448.000       47  render/early_mesh_preprocessing/compute_shader_invocations
        99.277        254.000       47  render/main_opaque_pass_3d/clipper_primitives_out
         3.896          4.000       48  render/main_opaque_pass_2d/vertex_shader_invocations
         1.896          2.000       48  render/main_opaque_pass_2d/clipper_invocations
         1.896          2.000       48  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       48  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       48  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       48  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       48  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       47  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 4038 frames, summing to 14.77ms:

```text
    6.08 ms   41.2%  PreUpdate
    4.24 ms   28.7%  Update
    2.56 ms   17.4%  PostUpdate
    1.15 ms    7.8%  outside
    0.29 ms    1.9%  Last
    0.12 ms    0.8%  First
    0.10 ms    0.7%  AfterUpdate
    0.10 ms    0.7%  AfterFirst
    0.05 ms    0.3%  RunFixedMainLoop
    0.05 ms    0.3%  SpawnScene
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    6.08     7.66     1.26   PreUpdate
    4.24     6.42     1.51   Update
    2.56     4.26     1.66   PostUpdate
    1.15     1.87     1.62   outside
    0.29     0.38     1.32   Last
    0.12     0.17     1.44   First
    0.10     0.15     1.42   AfterUpdate
    0.10     0.15     1.49   AfterFirst
    0.05     0.08     1.60   RunFixedMainLoop
    0.05     0.07     1.42   SpawnScene
    0.03     0.04     1.46   StateTransition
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
  99.5%  the game itself
   0.5%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.5%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  88.3%  game binary + its Rust/C deps
   9.7%  kernel
   1.9%  GPU driver / graphics stack
   0.1%  audio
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
     2.86%  ambition_game_b  libc.so.6                [.] __memcmp_avx2_movbe                                                                                                                           
     2.25%  ambition_game_b  ambition_game_bin        [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run                  
     1.39%  ambition_game_b  [unknown]                [.] 0000000000000000                                                                                                                              
     1.26%  ambition_game_b  ambition_game_bin        [.] _mi_page_malloc_zero                                                                                                                          
     1.20%  ambition_game_b  libc.so.6                [.] __memmove_avx_unaligned_erms                                                                                                                  
     1.06%  ambition_game_b  ambition_game_bin        [.] blake3_hash_many_avx2                                                                                                                         
     0.97%  ambition_game_b  ambition_game_bin        [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                               
     0.85%  ambition_game_b  [kernel.kallsyms]        [k] clear_page_erms                                                                                                                               
     0.84%  IO Task Pool (0  ambition_game_bin        [.] <fdeflate::decompress::Decompressor>::read                                                                                                    
     0.69%  IO Task Pool (0  ambition_game_bin        [.] <bevy_asset::server::AssetServer>::load_internal::{closure#0}                                                                                 
     0.65%  ambition_game_b  ambition_game_bin        [.] <ron::parse::Parser>::skip_ws                                                                                                                 
     0.64%  Async Compute T  ambition_game_bin        [.] <&mut serde_json::de::Deserializer<serde_json::read::StrRead> as serde_core::de::Deserializer>::deserialize_i32::<<i32 as serde_core::de::Dese
     0.62%  IO Task Pool (1  ambition_game_bin        [.] png::filter::paeth::unfilter                                                                                                                  
     0.62%  IO Task Pool (1  ambition_game_bin        [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                      
     0.60%  IO Task Pool (0  [kernel.kallsyms]        [k] __bio_clone_fast                                                                                                                              
     0.52%  IO Task Pool (0  ambition_game_bin        [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                      
     0.51%  ambition_game_b  ambition_game_bin        [.] core::slice::sort::unstable::ipnsort::<bevy_ecs::component::info::ComponentId, <bevy_ecs::component::info::ComponentId as core::cmp::PartialOr
     0.50%  IO Task Pool (1  ambition_game_bin        [.] <fdeflate::decompress::Decompressor>::read                                                                                                    
     0.49%  Compute Task Po  [unknown]                [.] 0000000000000000                                                                                                                              
     0.43%  ambition_game_b  ambition_game_bin        [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::run                                                                            
     0.38%  ambition_game_b  ambition_game_bin        [.] <ambition_platformer2d_shared_tangle::lifecycle::room_instance::LiveRooms>::of                                                                
     0.38%  ambition_game_b  ambition_game_bin        [.] wgpu_core::device::map_buffer                                                                                                                 
     0.38%  ambition_game_b  ambition_game_bin        [.] mi_free                                                                                                                                       
     0.37%  ambition_game_b  ambition_game_bin        [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::visibilit
     0.36%  Async Compute T  ambition_game_bin        [.] _RINvNvXs7_NtCsfHxWF1Pm9RR_10serde_json2deINtB8_9SeqAccesspENtNtCsfXJeoJFC8Tg_10serde_core2de9SeqAccess17next_element_seed16has_next_elementNt
     0.34%  ambition_game_b  ambition_game_bin        [.] mi_theap_malloc_aligned                                                                                                                       
     0.33%  IO Task Pool (0  ambition_game_bin        [.] core::ptr::drop_glue::<core::option::Option<png::common::Info>>                                                                               
     0.33%  Compute Task Po  ambition_game_bin        [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::visibilit
     0.32%  ambition_game_b  ambition_game_bin        [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                                
     0.32%  ambition_game_b  [kernel.kallsyms]        [k] __irqentry_text_end                                                                                                                           
     0.32%  ambition_game_b  ambition_game_bin        [.] foldhash::hash_bytes_long                                                                                                                     
     0.32%  ambition_game_b  ambition_game_bin        [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                              
     0.32%  ambition_game_b  ambition_game_bin        [.] ambition_sprite_sheet::character::rigged::art_overhang                                                                                        
     0.31%  ambition_game_b  ambition_game_bin        [.] _RINvMs3_NtCs4PtFAhM96bO_9hashbrown3mapINtB6_7HashMapNtNtCscHgRw1M2fX5_5alloc6string6StringINtNtBS_3vec3VecTNtNtCsfSODk1ys4Gf_17ambition_sim_v
     0.31%  ambition_game_b  ambition_game_bin        [.] <&mut ambition_render::rendering::card_view::realize_card_scenery as core::ops::function::FnMut<(bevy_ecs::system::commands::Commands, bevy_ec
```

## Assets and render resources

- Decoded images: 82 → 788 (321.9 MP, 1287.7 MB of decode work).
- Images resident at end: 762.
- **Resident image BYTES at end: 1287.7 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **469 images (175.4 MP)** at 19.3s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 143) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 19 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

75 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 446500 bytes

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

