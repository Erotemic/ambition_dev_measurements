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
- perf.data bytes: 4047428

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 8630. Samples lost: 0.

## Top simpleperf report lines
```text
3.15%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6bd310]
2.28%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6f1bac]
1.71%     Async Compute T  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
1.55%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  @plt
1.44%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6f19ac]
1.18%     Async Compute T  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            pthread_getspecific
1.03%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.93%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.63%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c649fe4]
0.60%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
0.56%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c64bcf0]
0.45%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6525a4]
0.43%     Compute Task Po  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.43%     android_main     /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4509dd78]
0.41%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6cb19c]
0.39%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6bd648]
0.37%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4509dd64]
0.37%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4509dd68]
0.36%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6caf78]
0.34%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6bd6ac]
0.34%     IO Task Pool (0  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.32%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4509d9b8]
0.31%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4509dd78]
0.29%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6bd670]
0.28%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c6bd654]
0.28%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            pthread_getspecific
0.27%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c649e70]
0.27%     Async Compute T  /data/app/~~jn9VM_e0c_gd6qXWQk1KLg==/org.erotemic.ambition.sandbox-SzRmyojdppTce2k1TNG9zw==/lib/arm64/libambition_app.so  libambition_app.so[+4c64c184]
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]   36.106s-41.858s frames=6 p50=882.6ms p95=1328.9ms p99=1328.9ms max=1328.9ms archetypes=2507 (+0) entities=29197
[frame-census]   41.858s-47.330s frames=2 p50=4544.8ms p95=4544.8ms p99=4544.8ms max=4544.8ms archetypes=2507 (+0) entities=29197
[frame-census]   47.330s-52.386s frames=4 p50=898.0ms p95=2395.7ms p99=2395.7ms max=2395.7ms archetypes=2507 (+0) entities=29197
[frame-census]   52.386s-57.404s frames=5 p50=951.5ms p95=1312.3ms p99=1312.3ms max=1312.3ms archetypes=2507 (+0) entities=29194
[frame-census]   57.404s-62.787s frames=9 p50=487.8ms p95=1005.0ms p99=1005.0ms max=1005.0ms archetypes=2508 (+1) entities=29214
[frame-census]   62.787s-67.996s frames=11 p50=461.7ms p95=532.5ms p99=532.5ms max=532.5ms archetypes=2510 (+2) entities=29264
[frame-census]   67.996s-73.321s frames=11 p50=500.1ms p95=550.7ms p99=550.7ms max=550.7ms archetypes=2510 (+0) entities=29299
[frame-census]   73.321s-78.359s frames=10 p50=507.7ms p95=543.5ms p99=543.5ms max=543.5ms archetypes=2518 (+8) entities=29304
[frame-census]   78.359s-83.422s frames=10 p50=523.4ms p95=554.2ms p99=554.2ms max=554.2ms archetypes=2518 (+0) entities=29299
[frame-census]   83.422s-88.533s frames=10 p50=510.9ms p95=536.5ms p99=536.5ms max=536.5ms archetypes=2518 (+0) entities=29299
[frame-census]   88.533s-93.539s frames=11 p50=533.2ms p95=867.4ms p99=867.4ms max=867.4ms archetypes=2544 (+26) entities=5505
[frame-census]   93.539s-98.546s frames=157 p50=26.9ms p95=65.2ms p99=106.7ms max=136.5ms archetypes=2576 (+32) entities=5552
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#            count  event_name         # count / runtime
  56327.401687(ms)  cpu-clock          #            
           106,747  context-switches   # 1.891 K/sec
           274,182  page-faults        # 4.858 K/sec
Total test time: 30.010823 seconds.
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
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/61eba655d6eb88b8/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/811a2b7dddfdba81/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/788f7b5257578e69/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
```
