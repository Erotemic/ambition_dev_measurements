# Android profile summary

## Status
- profile-build: 0
- simpleperf-record: 0
- adb-pull-perf: 0
- simpleperf-device-callgraph: 0
- simpleperf-device-flat-comm-dso-symbol: 0
- simpleperf-host-callgraph: 127
- simpleperf-host-flat-comm-dso-symbol: 127
- simpleperf-stat: 0
- gfxinfo-after-record: 0
- gfxinfo-framestats-after-record: 0
- perf.data bytes: 6429846

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 6435. Samples lost: 0.

## Top simpleperf report lines
```text
4.57%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.15%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
0.99%     android_main     /data/app/~~c0H5zCQ5PThBYC_BTfc-aA==/org.erotemic.ambition.sandbox-IkzVoU1KfgiMhScxnRvbNA==/lib/arm64/libambition_app.so  libambition_app.so[+44828d64]
0.90%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
0.82%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.73%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.42%     android_main     /data/app/~~c0H5zCQ5PThBYC_BTfc-aA==/org.erotemic.ambition.sandbox-IkzVoU1KfgiMhScxnRvbNA==/lib/arm64/libambition_app.so  libambition_app.so[+4eded470]
0.36%     Compute Task Po  /data/app/~~c0H5zCQ5PThBYC_BTfc-aA==/org.erotemic.ambition.sandbox-IkzVoU1KfgiMhScxnRvbNA==/lib/arm64/libambition_app.so  libambition_app.so[+44828d64]
0.36%     android_main     /data/app/~~c0H5zCQ5PThBYC_BTfc-aA==/org.erotemic.ambition.sandbox-IkzVoU1KfgiMhScxnRvbNA==/lib/arm64/libambition_app.so  libambition_app.so[+4a048964]
0.36%     android_main     /data/app/~~c0H5zCQ5PThBYC_BTfc-aA==/org.erotemic.ambition.sandbox-IkzVoU1KfgiMhScxnRvbNA==/lib/arm64/libambition_app.so  libambition_app.so[+4b04f30c]
0.34%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa4879435f0]
0.31%     IO Task Pool (1  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.31%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::deallocate(void*, scudo::
0.30%     AudioTrack       /apex/com.android.runtime/lib64/bionic/libm.so                                                                            __powf_finite
0.30%     IO Task Pool (0  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.28%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.26%     Async Compute T  /data/app/~~c0H5zCQ5PThBYC_BTfc-aA==/org.erotemic.ambition.sandbox-IkzVoU1KfgiMhScxnRvbNA==/lib/arm64/libambition_app.so  libambition_app.so[+4bc92020]
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]   32.281s-37.295s frames=230 p50=20.7ms p95=31.3ms p99=36.2ms max=45.6ms archetypes=2464 (+11) entities=2904
[frame-census]   37.295s-42.314s frames=184 p50=22.1ms p95=50.6ms p99=147.0ms max=206.4ms archetypes=2499 (+35) entities=3655
[frame-census]   42.314s-47.317s frames=223 p50=21.6ms p95=31.8ms p99=45.6ms max=48.8ms archetypes=2501 (+2) entities=3627
[frame-census]   47.317s-52.351s frames=188 p50=22.5ms p95=42.2ms p99=61.1ms max=494.1ms archetypes=2543 (+42) entities=4370
[frame-census]   52.351s-57.355s frames=181 p50=26.5ms p95=42.3ms p99=45.1ms max=49.9ms archetypes=2543 (+0) entities=4420
[frame-census]   57.355s-62.377s frames=160 p50=31.0ms p95=43.4ms p99=47.2ms max=50.8ms archetypes=2544 (+1) entities=4426
[frame-census]   62.377s-67.396s frames=209 p50=22.9ms p95=34.0ms p99=44.5ms max=61.7ms archetypes=2546 (+2) entities=4420
[frame-census]   67.396s-72.417s frames=211 p50=23.2ms p95=33.4ms p99=40.8ms max=65.0ms archetypes=2557 (+11) entities=4464
[frame-census]   72.417s-77.419s frames=195 p50=22.9ms p95=36.8ms p99=62.9ms max=303.0ms archetypes=2563 (+6) entities=3214
[frame-census]   77.419s-82.435s frames=225 p50=20.5ms p95=32.4ms p99=36.7ms max=118.5ms archetypes=2563 (+0) entities=3235
[frame-census]   82.435s-87.454s frames=234 p50=20.9ms p95=30.7ms p99=36.2ms max=40.5ms archetypes=2563 (+0) entities=3245
[frame-census]   87.454s-92.465s frames=216 p50=21.5ms p95=35.5ms p99=64.4ms max=103.5ms archetypes=2573 (+10) entities=3220
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#            count  event_name         # count / runtime
  62950.863268(ms)  cpu-clock          #            
           536,733  context-switches   # 8.473 K/sec
            92,430  page-faults        # 1.459 K/sec
Total test time: 30.027501 seconds.
```

## gfxinfo excerpt
```text
Total frames rendered: 0
Janky frames: 0 (0.00%)
Janky frames (legacy): 0 (0.00%)
50th percentile: 4950ms
90th percentile: 4950ms
95th percentile: 4950ms
99th percentile: 4950ms
Number Missed Vsync: 0
HISTOGRAM: 5ms=0 6ms=0 7ms=0 8ms=0 9ms=0 10ms=0 11ms=0 12ms=0 13ms=0 14ms=0 15ms=0 16ms=0 17ms=0 18ms=0 19ms=0 20ms=0 21ms=0 22ms=0 23ms=0 24ms=0 25ms=0 26ms=0 27ms=0 28ms=0 29ms=0 30ms=0 31ms=0 32ms=0 34ms=0 36ms=0 38ms=0 40ms=0 42ms=0 44ms=0 46ms=0 48ms=0 53ms=0 57ms=0 61ms=0 65ms=0 69ms=0 73ms=0 77ms=0 81ms=0 85ms=0 89ms=0 93ms=0 97ms=0 101ms=0 105ms=0 109ms=0 113ms=0 117ms=0 121ms=0 125ms=0 129ms=0 133ms=0 150ms=0 200ms=0 250ms=0 300ms=0 350ms=0 400ms=0 450ms=0 500ms=0 550ms=0 600ms=0 650ms=0 700ms=0 750ms=0 800ms=0 850ms=0 900ms=0 950ms=0 1000ms=0 1050ms=0 1100ms=0 1150ms=0 1200ms=0 1250ms=0 1300ms=0 1350ms=0 1400ms=0 1450ms=0 1500ms=0 1550ms=0 1600ms=0 1650ms=0 1700ms=0 1750ms=0 1800ms=0 1850ms=0 1900ms=0 1950ms=0 2000ms=0 2050ms=0 2100ms=0 2150ms=0 2200ms=0 2250ms=0 2300ms=0 2350ms=0 2400ms=0 2450ms=0 2500ms=0 2550ms=0 2600ms=0 2650ms=0 2700ms=0 2750ms=0 2800ms=0 2850ms=0 2900ms=0 2950ms=0 3000ms=0 3050ms=0 3100ms=0 3150ms=0 3200ms=0 3250ms=0 3300ms=0 3350ms=0 3400ms=0 3450ms=0 3500ms=0 3550ms=0 3600ms=0 3650ms=0 3700ms=0 3750ms=0 3800ms=0 3850ms=0 3900ms=0 3950ms=0 4000ms=0 4050ms=0 4100ms=0 4150ms=0 4200ms=0 4250ms=0 4300ms=0 4350ms=0 4400ms=0 4450ms=0 4500ms=0 4550ms=0 4600ms=0 4650ms=0 4700ms=0 4750ms=0 4800ms=0 4850ms=0 4900ms=0 4950ms=0
GPU HISTOGRAM: 1ms=0 2ms=0 3ms=0 4ms=0 5ms=0 6ms=0 7ms=0 8ms=0 9ms=0 10ms=0 11ms=0 12ms=0 13ms=0 14ms=0 15ms=0 16ms=0 17ms=0 18ms=0 19ms=0 20ms=0 21ms=0 22ms=0 23ms=0 24ms=0 25ms=0 4950ms=0
```

## Symbol candidates
```text
# libambition_app.so candidates
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/811a2b7dddfdba81/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/788f7b5257578e69/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
```
