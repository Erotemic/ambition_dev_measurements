# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `84fe3f9a909d` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.99.1 (58cf8f9c3 2026-10-13)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-147-generic #147-Ubuntu SMP PREEMPT_DYNAMIC Thu Sep 24 11:33:16 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `n/a` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz
- logical_cpus=16
- MemTotal:       131727480 kB

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Off` | `Immediate` |

VSync and frame cap were off in all sampled rows.

## Renderer

```text
AdapterInfo { name: "NVIDIA GeForce RTX 3090", vendor: 4318, device: 8708, device_type: DiscreteGpu, device_pci_bus_id: "0000:01:00.0", driver: "NVIDIA", driver_info: "595.99.02", backend: Vulkan, subgroup_min_size: 32, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **58.8s**.

## Frame time

33 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     46.5       1  2297.4  2297.4  2297.4  2297.4   2297.4
     24.5       1  2256.8  2256.8  2256.8  2256.8   2256.8
     33.4       1  2236.2  2236.2  2236.2  2236.2   2236.2
     51.0       1  2231.3  2231.3  2231.3  2231.3   2231.3
     53.2       1  2214.8  2214.8  2214.8  2214.8   2214.8
     29.0       1  2208.2  2208.2  2208.2  2208.2   2208.2
     31.2       1  2205.3  2205.3  2205.3  2205.3   2205.3
     37.8       1  2196.0  2196.0  2196.0  2196.0   2196.0
```

Full series: `frame_times.csv`.

41 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   51.865s    2297.5 ms
   29.871s    2256.7 ms
   38.713s    2236.3 ms
   56.284s    2231.5 ms
   58.498s    2214.8 ms
   34.272s    2208.2 ms
   36.477s    2205.2 ms
   43.079s    2196.0 ms
   47.421s    2194.2 ms
   32.064s    2192.8 ms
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
    1      643     True  central_hub_complex -> central_hub_complex
    2        4     True  central_hub_complex -> portal_lab
```

Frames over 33.4 ms AFTER the last transition was logged (t=14.865s): **26**, worst 2297.5 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1059 images / 487.6 MP in total; 141 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 8 image(s), 28.0 MP
  unknown                  5    21.3 MP
  vanity-card              1     3.0 MP
  boss-sheet               1     2.5 MP
  fx-sheet                 1     1.2 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.2        4       3      1       0      1
      3.2        4       3      1       0      1
      4.2        4       3      1       0      1
      5.3        4       3      1       0      1
      6.6        6       4      1       1      1
      7.6        6       4      1       1      1
      8.6        6       4      1       1      1
      9.6        6       4      1       1      1
     10.6        6       4      1       1      1
     11.8       43       6      1       3      1
     12.8       45       7      1       4      1
     13.8       45       5      3       2      1
     14.8       45       3      1       0      1
     15.8       45       3      1       0      1
     16.8       45       3      1       0      1
     17.8       45       3      1       0      1
     18.8       45       3      1       0      1
     19.8       45       3      1       0      1
     20.8       45       4      2       1      1
     23.2       46      11      2       8      1
     24.5       46      11      2       8      1
     26.8       46      11      2       8      1
     29.0       46      11      2       8      1
     31.2       46      11      2       8      1
     33.4       46      11      2       8      1
     35.6       46      11      2       8      1
     37.8       46      11      2       8      1
     40.0       46      11      2       8      1
     42.1       46      11      2       8      1
     44.3       46      11      2       8      1
     46.5       46      11      2       8      1
     48.8       46      11      2       8      1
     51.0       46      11      2       8      1
     53.2       46      11      2       8      1
```

Peak world-rendering cameras: **3** at t=13.8s.

⭐ **The world was drawn 3 times in one frame at peak.** Only
cameras that draw the SIMULATED WORLD are counted — main gameplay, a
split-screen local view, a portal capture rig — so the HUD is not one of
these. Each is a full pass over the visible population. Check
`camera_views.csv` for which roles were live together and at what
resolution each drew.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Main Camera
       offscreen  Portal carry camera 0, Portal carry camera 1, Portal carry camera 2, rigged impostor camera, rigged 
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
  portal_capture  Portal view capture (c128), Portal view capture (c129), Portal view capture (c130), Portal view capt
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **2** of 34 at t=13.8s.

```text
        t  rigs  active  budget
      2.2     0       0  captures<=2
      4.2     0       0  captures<=4
      6.6     0       0  captures<=4
      8.6     0       0  captures<=4
     10.6     0       0  captures<=4
     12.8    34       0  captures<=4
     14.8    34       0  captures<=4
     16.8    34       0  captures<=4
     18.8    34       0  captures<=4
     20.8    34       1  captures<=4
     24.5    34       1  captures<=4
     29.0    34       1  captures<=4
     33.4    34       1  captures<=4
     37.8    34       1  captures<=4
     42.1    34       1  captures<=4
     46.5    34       1  captures<=4
     51.0    34       1  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **41** (largest dimension 1600px) at t=23.2s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1674        0        0
       end       8192        2480       11        1
      peak       8192        2480       18        1
```

Entity count rose by 6144 and then held flat at 8192 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **355** (63 visible), text2d 57, per-view projections 20 at t=16.8s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **3928** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.159          2.250       33  render/msaa_writeback/elapsed_gpu
         0.044          0.124       33  render/ui/elapsed_gpu
         0.030          0.042       29  render/main_opaque_pass_2d/elapsed_cpu
         0.021          0.046       33  render/upscaling/elapsed_gpu
         0.014          0.023       33  render/ui/elapsed_cpu
         0.009          0.019       29  render/main_opaque_pass_2d/elapsed_gpu
         0.003          0.004       33  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.004       33  render/msaa_writeback/elapsed_cpu
         0.002          0.007       33  render/upscaling/elapsed_cpu
         0.000          0.001       33  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   1008817.727   13360872.000       33  render/ui/fragment_shader_invocations
    274423.034     542146.000       29  render/main_opaque_pass_2d/fragment_shader_invocations
       679.576        790.000       33  render/ui/vertex_shader_invocations
       338.788        394.000       33  render/ui/clipper_primitives_out
       338.788        394.000       33  render/ui/clipper_invocations
        81.828        104.000       29  render/main_opaque_pass_2d/vertex_shader_invocations
        27.483         36.000       29  render/main_opaque_pass_2d/clipper_invocations
         1.138          4.000       29  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       33  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       33  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       33  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       33  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
--no-tracy was passed; no per-system or per-render-pass timings were collected
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 2753 frames, summing to 19.33ms:

```text
   15.15 ms   78.4%  PreUpdate
    1.86 ms    9.6%  Update
    1.16 ms    6.0%  outside
    0.88 ms    4.6%  PostUpdate
    0.13 ms    0.7%  Last
    0.05 ms    0.3%  First
    0.04 ms    0.2%  RunFixedMainLoop
    0.03 ms    0.2%  SpawnScene
    0.02 ms    0.1%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   15.15    19.50     1.29   PreUpdate
    1.86     5.02     2.71   Update
    1.16     2.59     2.24   outside
    0.88     2.11     2.39   PostUpdate
    0.13     0.21     1.59   Last
    0.05     0.11     2.13   First
    0.04     0.10     2.37   RunFixedMainLoop
    0.03     0.06     2.03   SpawnScene
    0.02     0.04     2.26   StateTransition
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
  99.7%  the game itself
   0.3%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.7%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  81.4%  game binary + its Rust/C deps
  15.8%  kernel
   2.7%  GPU driver / graphics stack
   0.1%  audio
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
    12.36%  ambition_game_b  libc.so.6                              [.] __memmove_evex_unaligned_erms                                                                                                   
     5.41%  ambition_game_b  ambition_game_bin                      [.] _RNvMNtNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_cast4arcsNtB2_5Scene4pose                                 
     5.35%  ambition_game_b  ambition_game_bin                      [.] _RNvMNtNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_cast4arcsNtB2_5Scene11sample_pose.llvm.1533969964612624829
     2.72%  ambition_game_b  ambition_game_bin                      [.] _RNvNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame6motion18rotation_ending_at                                             
     2.64%  ambition_game_b  ambition_game_bin                      [.] _RNvMs_NtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame6motionNtB4_20PreparedApertureStep11sample_wide                      
     2.38%  sprite-sheet-wa  libc.so.6                              [.] __memcmp_evex_movbe                                                                                                             
     2.34%  ambition_game_b  ambition_game_bin                      [.] _RNvXNtNtCsgFX3jaOk65H_5alloc3vec14spec_from_iterINtB4_3VecNtNtNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_ca
     1.73%  ambition_game_b  ambition_game_bin                      [.] _RNvMNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame10similarityNtB2_4Sim221from_wide_translation                          
     1.34%  ambition_game_b  ambition_game_bin                      [.] _mi_page_malloc_zero                                                                                                            
     1.14%  ambition_game_b  ambition_game_bin                      [.] _RNvMNtNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_cast6curvedNtB2_5Rigid7relaxed                            
     1.03%  ambition_game_b  ambition_game_bin                      [.] mi_free                                                                                                                         
     0.91%  sprite-sheet-wa  ambition_game_bin                      [.] _RINvMs_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree6searchINtNtB7_4node7NodeRefNtNtBY_6marker3MutNtNtBb_6string6StringINtNtB7_
     0.81%  ambition_game_b  libm.so.6                              [.] __sincos_fma                                                                                                                    
     0.71%  ambition_game_b  ambition_game_bin                      [.] _RNvMNtNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_cast4arcsNtB2_5Scene6states.llvm.15339699646126248291     
     0.71%  ambition_game_b  ambition_game_bin                      [.] trunc                                                                                                                           
     0.66%  ambition_game_b  ambition_game_bin                      [.] _mi_theap_realloc_zero                                                                                                          
     0.60%  sprite-sheet-wa  [kernel.kallsyms]                      [k] _copy_to_iter                                                                                                                   
     0.52%  Compute Task Po  libc.so.6                              [.] __memmove_evex_unaligned_erms                                                                                                   
     0.51%  ambition_game_b  ambition_game_bin                      [.] _RNvXNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run      
     0.51%  sprite-sheet-wa  ambition_game_bin                      [.] _RNvMsi_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree3mapINtB5_8BTreeMapNtNtBb_6string6StringB17_E6insertCs5anpJWpuiW2_21ambitio
     0.49%  ambition_game_b  ambition_game_bin                      [.] _mi_malloc_generic                                                                                                              
     0.45%  ambition_game_b  ambition_game_bin                      [.] _RNvMs5_NtCsgFX3jaOk65H_5alloc7raw_vecNtB5_11RawVecInner11finish_growCs49pwjju8Y1G_26ambition_platformer2d_core.llvm.26521690609
     0.44%  ambition_game_b  libm.so.6                              [.] __cos_fma                                                                                                                       
     0.41%  Compute Task Po  ambition_game_bin                      [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                              
     0.41%  ambition_game_b  libm.so.6                              [.] __sin_fma                                                                                                                       
     0.41%  ambition_game_b  ambition_game_bin                      [.] _RNvNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_cast4clip                                                    
     0.41%  ambition_game_b  ambition_game_bin                      [.] mi_realloc_aligned                                                                                                              
     0.36%  ambition_game_b  ambition_game_bin                      [.] _RINvNvMs2_NtCsgFX3jaOk65H_5alloc7raw_vecINtB8_11RawVecInnerpE7reserve21do_reserve_and_handleNtNtBa_5alloc6GlobalECs49pwjju8Y1G_
     0.34%  ambition_game_b  libc.so.6                              [.] __memcmp_evex_movbe                                                                                                             
     0.32%  ambition_game_b  [nvidia]                               [k] _nv046207rm                                                                                                                     
     0.30%  Compute Task Po  ambition_game_bin                      [.] _mi_page_malloc_zero                                                                                                            
     0.28%  ambition_game_b  ambition_game_bin                      [.] _RNvMs_NtNtNtCs49pwjju8Y1G_26ambition_platformer2d_core5frame13material_cast4arcsNtB4_9CurveCell2at                             
     0.28%  Compute Task Po  ambition_game_bin                      [.] _RNvXs5_NtCscJLDsxKi8GJ_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCs28NoSLtwhar_10bevy_tasks9task_poolNtB19_8TaskPool1
     0.26%  IO Task Pool (2  ambition_game_bin                      [.] _RNvMs_NtCs76NnKijaBrg_8fdeflate10decompressNtB4_12Decompressor4read                                                            
```

## Assets and render resources

- Decoded images: 98 → 1059 (487.6 MP, 1950.4 MB of decode work).
- Images resident at end: 345.
- **Resident image BYTES at end: 1950.4 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 9 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **812 images (342.6 MP)** at 10.3s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 34 GENERATED image(s) were allocated during gameplay (47.6 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

⚠ FIRST ROOM: 3 notable decode(s) (9.1 MP) landed AFTER the first `room-loaded` (frame 778) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   2.3MP  f    784  content://ambition_shared/__art/bundles/35da43c2f5ae3c2236b8af4f5b25456ff3b8ae83918fe6c014174d742d58f695/runtime/full/sprites/gravity_apple_spritesheet.png
   4.6MP  f    784  content://ambition_shared/__art/bundles/ae30f3cc2d1fbcb189139784f0222cd84eecb1889c1a19ddc5ec7a03dfbe6f87/runtime/full/sprites/imperfect_cellular_automaton_parts.png
   2.2MP  f    784  content://ambition_shared/__art/bundles/621549ad898d596d8e4512865deee74b1c7d0de5323a6d6c209273883bc08d0b/runtime/full/sprites/bob_parts.png
```

⚠ 42 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

Textures decoded more than once:

```text
  70x  <runtime-generated>
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 472404 bytes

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

