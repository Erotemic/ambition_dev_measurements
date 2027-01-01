# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `cd20bb47f057` on `main` |
| working tree | clean |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `profile` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.98.0 (88d9e12ae 2026-08-18)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-202-generic #212-Ubuntu SMP Thu Oct 15 16:49:38 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `n/a` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393480 kB

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Auto` | `Fifo` |

**REFRESH/CAP-LIMITED BENCHMARK:** VSync (`Fifo`) and/or a frame
cap were active. Steady FPS near the monitor refresh rate is
not the game's uncapped throughput. Native hotspot and stall
measurements are still informative.

## Renderer

```text
AdapterInfo { name: "Intel(R) HD Graphics 630 (KBL GT2)", vendor: 32902, device: 22811, device_type: IntegratedGpu, device_pci_bus_id: "0000:00:02.0", driver: "Intel open-source Mesa driver", driver_info: "Mesa 23.2.1-1ubuntu3.1~22.04.4", backend: Vulkan, subgroup_min_size: 8, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **55.9s**.

## Frame time

44 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     13.6       2   576.9   967.9   967.9   967.9    967.9
      9.2      34    31.7    16.1    20.7   524.2    524.2
     41.3      19    75.0    37.5   136.8   474.8    474.8
     10.2      36    41.0    17.3    71.3   422.8    422.8
     12.3       6   204.9   301.6   372.1   372.1    372.1
     11.3       4   186.6   250.7   279.6   279.6    279.6
     22.8      26    44.4    32.0    94.4   197.5    197.5
     46.4      30    37.6    25.0   111.2   194.8    194.8
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   17.444s     976.6 ms
   13.004s     524.1 ms
   14.498s     419.7 ms
   14.078s     397.6 ms
   16.175s     372.1 ms
   15.746s     354.5 ms
   16.468s     292.8 ms
   14.781s     282.8 ms
   15.031s     250.6 ms
   17.629s     184.3 ms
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
    1      188     True  central_hub_complex -> math_gate_hall
    2       25     True  math_gate_hall -> math_town_street
```

Frames over 33.4 ms AFTER the last transition was logged (t=49.978s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1364 images / 473.0 MP in total; 117 were notable enough to print.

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
      4.8        4       3      1       0      1
      7.1        4       3      1       0      1
      9.2        4       3      1       0      1
     11.3        6       4      1       1      1
     13.6        6       4      1       1      1
     15.6        6       4      1       1      1
     17.7        6       4      1       1      1
     19.7        8       6      1       3      1
     21.7        6       4      1       1      1
     23.8        6       4      1       1      1
     25.8        6       4      1       1      1
     27.9        8       6      1       3      1
     29.9        6       4      1       1      1
     31.9        6       4      1       1      1
     33.9        6       4      1       1      1
     35.9        6       4      1       1      1
     37.9        6       4      1       1      1
     40.0        8       6      1       3      1
     42.3        5       3      1       0      1
     44.3        5       3      1       0      1
     46.4        7       5      1       2      1
     48.4        7       3      1       0      1
     50.4        5       3      1       0      1
```

Peak world-rendering cameras: **1** at t=4.8s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=4.8s.

```text
        t  rigs  active  budget
      4.8     0       0  captures<=2
      8.1     0       0  captures<=2
     11.3     0       0  captures<=2
     14.6     0       0  captures<=2
     17.7     0       0  captures<=2
     20.7     0       0  captures<=2
     23.8     0       0  captures<=2
     26.8     0       0  captures<=2
     29.9     0       0  captures<=2
     32.9     0       0  captures<=2
     35.9     0       0  captures<=2
     39.0     0       0  captures<=2
     42.3     0       0  captures<=2
     45.3     0       0  captures<=2
     48.4     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **3** (largest dimension 341px) at t=19.7s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1715        0        0
       end       8192        2410        7        1
      peak       8192        2410       18        1
```

Entity count rose by 6144 and then held flat at 8192 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **528** (138 visible), text2d 53, per-view projections 22 at t=47.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4065** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.142          1.968       43  render/msaa_writeback/elapsed_gpu
         0.706          5.625       43  render/ui/elapsed_gpu
         0.507          0.794       43  render/upscaling/elapsed_gpu
         0.365          1.129       39  render/main_opaque_pass_2d/elapsed_gpu
         0.023          0.058       39  render/main_opaque_pass_2d/elapsed_cpu
         0.020          0.056       43  render/ui/elapsed_cpu
         0.004          0.009       43  render/msaa_writeback/elapsed_cpu
         0.003          0.009       43  render/upscaling/elapsed_cpu
         0.002          0.022       43  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.002       43  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   1038477.860   13408708.000       43  render/ui/fragment_shader_invocations
     91178.667      95008.000       39  render/main_opaque_pass_2d/fragment_shader_invocations
       742.000       2378.000       43  render/ui/vertex_shader_invocations
       370.000       1188.000       43  render/ui/clipper_primitives_out
       370.000       1188.000       43  render/ui/clipper_invocations
         4.000          4.000       39  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       39  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       39  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       43  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       43  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       43  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       43  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
tracy-capture produced no trace (no trace; tracy-capture said: Connecting to 127.0.0.1:8086...)
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 1388 frames, summing to 32.92ms:

```text
   14.32 ms   43.5%  PreUpdate
   10.67 ms   32.4%  Update
    3.62 ms   11.0%  PostUpdate
    2.46 ms    7.5%  outside
    0.76 ms    2.3%  Last
    0.57 ms    1.7%  RunFixedMainLoop
    0.30 ms    0.9%  First
    0.13 ms    0.4%  StateTransition
    0.09 ms    0.3%  SpawnScene
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   14.32    30.18     2.11   PreUpdate
   10.67    16.11     1.51   Update
    3.62     5.76     1.59   PostUpdate
    2.46     5.28     2.14   outside
    0.76     1.10     1.44   Last
    0.57     0.93     1.62   RunFixedMainLoop
    0.30     0.75     2.53   First
    0.13     0.20     1.49   StateTransition
    0.09     0.12     1.37   SpawnScene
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
  75.7%  game binary + its Rust/C deps
  22.6%  kernel
   1.5%  GPU driver / graphics stack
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
     3.46%  sprite-sheet-wa  libc.so.6                       [.] __memcmp_avx2_movbe
     2.44%  ambition_game_b  ambition_game_bin               [.] core::slice::sort::unstable::quicksort::quicksort::<alloc::string::String, <[alloc::string::String]>::sort_unstable_by_key<usize, <allo
     1.82%  ambition_game_b  libc.so.6                       [.] __memmove_avx_unaligned_erms
     1.66%  ambition_game_b  ambition_game_bin               [.] <tracing_tracy::TracyLayer as tracing_subscriber::layer::Layer<tracing_subscriber::layer::layered::Layered<tracing_subscriber::filter::
     1.50%  ambition_game_b  ambition_game_bin               [.] _mi_page_malloc_zero
     1.45%  ambition_game_b  ambition_game_bin               [.] core::slice::sort::unstable::ipnsort::<alloc::string::String, <[alloc::string::String]>::sort_unstable_by_key<usize, <alloc::string::St
     1.33%  IO Task Pool (1  ambition_game_bin               [.] <fdeflate::decompress::Decompressor>::read
     1.22%  IO Task Pool (0  ambition_game_bin               [.] <fdeflate::decompress::Decompressor>::read
     1.20%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     1.13%  Compute Task Po  ambition_game_bin               [.] <tracing_tracy::TracyLayer as tracing_subscriber::layer::Layer<tracing_subscriber::layer::layered::Layered<tracing_subscriber::filter::
     1.13%  ambition_game_b  ambition_game_bin               [.] <sharded_slab::pool::Pool<tracing_subscriber::registry::sharded::DataInner>>::get
     1.06%  sprite-sheet-wa  ambition_game_bin               [.] <alloc::collections::btree::node::NodeRef<alloc::collections::btree::node::marker::Mut, alloc::string::String, alloc::collections::btre
     1.05%  ambition_game_b  ambition_game_bin               [.] mi_theap_umalloc
     0.91%  ambition_game_b  ambition_game_bin               [.] blake3_hash_many_avx2
     0.86%  ambition_game_b  [unknown]                       [.] 0000000000000000
     0.86%  ambition_game_b  ambition_game_bin               [.] <str as core::fmt::Debug>::fmt
     0.82%  ambition_game_b  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::is_disjoint
     0.79%  Compute Task Po  libc.so.6                       [.] __memmove_avx_unaligned_erms
     0.75%  ambition_game_b  libc.so.6                       [.] __memcmp_avx2_movbe
     0.74%  sprite-sheet-wa  ambition_game_bin               [.] <alloc::collections::btree::map::BTreeMap<alloc::string::String, alloc::string::String>>::insert
     0.70%  Compute Task Po  [kernel.kallsyms]               [k] syscall_return_via_sysret
     0.70%  IO Task Pool (1  [unknown]                       [.] 0000000000000000
     0.68%  IO Task Pool (0  [kernel.kallsyms]               [k] get_mem_cgroup_from_mm
     0.66%  ambition_game_b  [kernel.kallsyms]               [k] __irqentry_text_end
     0.63%  Compute Task Po  [unknown]                       [.] 0000000000000000
     0.61%  ambition_game_b  ambition_game_bin               [.] <sharded_slab::pool::Pool<tracing_subscriber::registry::sharded::DataInner>>::create_with::<<tracing_subscriber::registry::sharded::Reg
     0.60%  Compute Task Po  ambition_game_bin               [.] <&mut bevy_ui_render::gradient::prepare_gradient as core::ops::function::FnMut<(bevy_ecs::system::commands::Commands, bevy_ecs::change_
     0.55%  Compute Task Po  libvulkan_intel.so              [.] 0x0000000000094239
     0.55%  ambition_game_b  [kernel.kallsyms]               [k] syscall_return_via_sysret
     0.53%  ambition_game_b  ambition_game_bin               [.] mi_free
     0.52%  IO Task Pool (1  ambition_game_bin               [.] png::filter::paeth::unfilter
     0.52%  Compute Task Po  ambition_game_bin               [.] core::fmt::write
     0.50%  ambition_game_b  [kernel.kallsyms]               [k] clear_page_erms
     0.46%  ambition_game_b  ambition_game_bin               [.] <alloc::raw_vec::RawVecInner<_>>::reserve::do_reserve_and_handle::<alloc::alloc::Global>
     0.44%  IO Task Pool (1  libc.so.6                       [.] __memmove_avx_unaligned_erms
```

## Assets and render resources

- Decoded images: 103 → 1395 (484.8 MP, 1939.3 MB of decode work).
- Images resident at end: 457.
- **Resident image BYTES at end: 1891.9 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **575 images (272.5 MP)** at 16.2s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 174) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 19 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **60 of 117 notable decodes landed during SETTLED play** (113.2 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
  16.3MP  at 13.908s  content://ambition_shared/__art/bundles/e08158b5fb662d763cf69e1ccb144c9dbb69a997c69f24e899319df5394515e9/runtime/full/sprites/gnu_ton_scholar_fighter_spritesheet.png
  15.5MP  at 14.309s  content://ambition_shared/__art/bundles/1e268dd77c85dbb473c7908e599c8ab6b15ff6577c75d862f3a086814aca696d/runtime/full/sprites/wolfenstein_parts.png
   7.0MP  at 13.791s  content://ambition_shared/__art/bundles/09b10bb4d2ee35491a309e1e9ffbedde05f12e8dbd39699471793b93248bdb0d/runtime/full/sprites/flying_spaghetti_monster_boss_parts.png
   6.6MP  at 13.791s  content://ambition_shared/__art/bundles/a5e388fcfbbb1c902e82b7665e93c76734f3de420b41098345cff84bcb861910/runtime/full/sprites/george_booul_parts.png
   2.2MP  at 14.097s  content://ambition_shared/__art/bundles/ce767a536162269a59aeb0261337775bcf4a97331d2f0442b8d6768e09c8f885/runtime/full/sprites/history_fukuzawa_yukichi_spritesheet.png
   2.0MP  at 13.791s  content://ambition_shared/__art/bundles/80745c0124efff328bff191637d56f9d9e0e345cf366d48026ed98cbd2454839/runtime/full/sprites/gnu_ton_boss/giant_gnu_parts.png
   1.6MP  at 13.979s  content://ambition_shared/backgrounds/parallax_layers/alarm_near_background.png
   1.6MP  at 13.979s  content://ambition_shared/__art/bundles/3c3af744b2e089e9979da2dbb045c361e3356f2261276911808d3bc1e8bb73ce/runtime/full/sprites/ramen_nujan_parts.png
   1.6MP  at 14.380s  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_near_background.png
   1.6MP  at 15.241s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/__art/bundles/c53c2ae4998bbeb05bf0b348f4f34074b28bcea982da8f9c54acfa2e00e8dd4b/runtime/full/sprites/noether_parts.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 139
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 389952 bytes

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
