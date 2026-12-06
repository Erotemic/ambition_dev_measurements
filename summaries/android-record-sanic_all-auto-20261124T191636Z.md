# Android profile summary

## Status
- profile-build: 0
- simpleperf-record: 0
- adb-pull-perf: 0
- simpleperf-device-callgraph: 124
- simpleperf-device-flat-comm-dso-symbol: 0
- simpleperf-host-callgraph: 127
- simpleperf-host-flat-comm-dso-symbol: 127
- perf.data bytes: 8760876

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 22439. Samples lost: 0.

## Top simpleperf report lines
```text
5.41%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.39%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.14%     android_main     /data/app/~~qRKEeLYb3Sfi1qTI-6YonQ==/org.erotemic.ambition.sandbox-HZ7D1OVFT3sI_2KtWluT2A==/lib/arm64/libambition_app.so  libambition_app.so[+44842b34]
1.07%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
0.94%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.73%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.36%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa4879435f0]
0.35%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::allocate(unsigned long, s
0.35%     Compute Task Po  /data/app/~~qRKEeLYb3Sfi1qTI-6YonQ==/org.erotemic.ambition.sandbox-HZ7D1OVFT3sI_2KtWluT2A==/lib/arm64/libambition_app.so  libambition_app.so[+44842b34]
0.34%     android_main     /data/app/~~qRKEeLYb3Sfi1qTI-6YonQ==/org.erotemic.ambition.sandbox-HZ7D1OVFT3sI_2KtWluT2A==/lib/arm64/libambition_app.so  libambition_app.so[+4ee16ac8]
0.33%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.33%     android_main     /data/app/~~qRKEeLYb3Sfi1qTI-6YonQ==/org.erotemic.ambition.sandbox-HZ7D1OVFT3sI_2KtWluT2A==/lib/arm64/libambition_app.so  libambition_app.so[+4b07c7cc]
0.32%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            pthread_getspecific
0.31%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796e324]
0.27%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!940f66b05f2a8911c494435445d321!4783c89!
0.27%     android_main     /data/app/~~qRKEeLYb3Sfi1qTI-6YonQ==/org.erotemic.ambition.sandbox-HZ7D1OVFT3sI_2KtWluT2A==/lib/arm64/libambition_app.so  libambition_app.so[+44842b24]
0.26%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::deallocate(void*, scudo::
0.25%     android_main     /data/app/~~qRKEeLYb3Sfi1qTI-6YonQ==/org.erotemic.ambition.sandbox-HZ7D1OVFT3sI_2KtWluT2A==/lib/arm64/libambition_app.so  @plt
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]   55.485s-60.488s frames=178 p50=27.8ms p95=41.2ms p99=45.7ms max=45.7ms archetypes=2296 (+1) entities=7408
[frame-census]   60.488s-65.514s frames=157 p50=31.3ms p95=46.8ms p99=58.7ms max=61.3ms archetypes=2342 (+46) entities=7412
[frame-census]   65.514s-70.517s frames=155 p50=29.9ms p95=50.9ms p99=59.5ms max=62.9ms archetypes=2342 (+0) entities=7458
[frame-census]   70.517s-75.526s frames=193 p50=24.8ms p95=38.6ms p99=44.5ms max=56.2ms archetypes=2342 (+0) entities=7310
[frame-census]   75.526s-80.530s frames=230 p50=19.4ms p95=35.2ms p99=55.1ms max=82.7ms archetypes=2344 (+2) entities=3191
[frame-census]   80.530s-85.530s frames=234 p50=20.0ms p95=33.0ms p99=38.6ms max=131.1ms archetypes=2345 (+1) entities=3130
[frame-census]   85.530s-90.531s frames=210 p50=22.5ms p95=40.6ms p99=48.5ms max=51.3ms archetypes=2345 (+0) entities=5323
[frame-census]   90.531s-95.552s frames=231 p50=20.2ms p95=33.4ms p99=39.6ms max=68.9ms archetypes=2345 (+0) entities=5235
[frame-census]   95.552s-100.562s frames=215 p50=21.5ms p95=34.6ms p99=54.3ms max=128.9ms archetypes=2345 (+0) entities=5231
[frame-census]  100.562s-105.571s frames=232 p50=20.7ms p95=31.8ms p99=40.1ms max=43.1ms archetypes=2345 (+0) entities=5329
[frame-census]  105.571s-110.588s frames=223 p50=19.8ms p95=43.8ms p99=87.2ms max=102.4ms archetypes=2345 (+0) entities=7304
[frame-census]  110.588s-115.591s frames=170 p50=28.7ms p95=41.7ms p99=48.7ms max=51.9ms archetypes=2345 (+0) entities=7368
```

## Sanic act frame times
```text
[sanic-autoplay] BEGIN act=1 t=15.744s
[sanic-autoplay] CLEAR act=1 t=23.235s frames=347 seconds=7.463 fps=46.50 p50=18.10ms p95=30.35ms
[sanic-autoplay] BEGIN act=2 t=27.525s
[sanic-autoplay] CLEAR act=2 t=44.333s frames=805 seconds=16.789 fps=47.95 p50=19.24ms p95=32.60ms
[sanic-autoplay] BEGIN act=3 t=48.724s
[sanic-autoplay] CLEAR act=3 t=68.499s frames=644 seconds=19.751 fps=32.61 p50=29.04ms p95=47.40ms
[sanic-autoplay] BEGIN act=1 t=72.819s
[sanic-autoplay] CLEAR act=1 t=80.021s frames=347 seconds=7.186 fps=48.29 p50=19.12ms p95=32.47ms
[sanic-autoplay] BEGIN act=2 t=84.316s
[sanic-autoplay] CLEAR act=2 t=102.129s frames=784 seconds=17.791 fps=44.07 p50=20.77ms p95=34.98ms
[sanic-autoplay] BEGIN act=3 t=106.498s
```

- hub games: all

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
