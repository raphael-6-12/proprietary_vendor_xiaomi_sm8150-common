# Open-source OpenCL (rusticl)

Replaces the Qualcomm OpenCL stack (libOpenCL, libCB, libllvm-qcom, libq3dtools_*) on raphael.

| File | What | Source |
|---|---|---|
| `lib64/libRusticlOpenCL.so.part{0,1}` | Mesa rusticl, freedreno on KGSL, stripped (joined at build time by `cat`, md5 `be137661`) | raphael-6-12/android_external_mesa branch `opencl` ad2f67a083d (Mesa 26.3.1), static LLVM/Clang 18.1.8 + SPIRV-LLVM-Translator, NDK r27c, aarch64-linux-android34 |
| `lib64/libOpenCL.so`, `lib/libOpenCL.so` | Khronos OpenCL ICD loader with a built-in default ICD `libRusticlOpenCL.so` (vendor processes get no environment variables) | KhronosGroup/OpenCL-ICD-Loader + notes `tools/clre/icd-loader-default-filenames.patch`, `-DKHR_ICD_DEFAULT_FILENAMES=\"libRusticlOpenCL.so\"`, NDK r27c android-34 |

64-bit only: no 32-bit rusticl. The 32-bit loader is there because 32-bit libfastcvopt links libOpenCL.so
(loaded by the 32-bit Codec2 service); it reports no platform and FastCV stays on the CPU.

Rebuild rusticl (see notes HANDOVER-OPENCL.md for the toolchain):

    ninja -C build-rusticl src/gallium/targets/rusticl/libRusticlOpenCL.so
    llvm-strip -o libRusticlOpenCL.so build-rusticl/src/gallium/targets/rusticl/libRusticlOpenCL.so
    split -b 60M -d -a 1 libRusticlOpenCL.so lib64/libRusticlOpenCL.so.part

Runtime notes: on Android rusticl reports the vendor driver's identity ("QUALCOMM Adreno(TM)",
"OpenCL 2.0 Adreno(TM) 640"); turn that off with `setprop debug.mesa.rusticl.qcom.identity false`.
Kernel disk cache: apps in their code_cache, the camera provider in /data/vendor/camera.

Licenses: Mesa (MIT), LLVM/Clang (Apache-2.0 WITH LLVM-exception), SPIRV-LLVM-Translator (Apache-2.0 WITH
LLVM-exception), Khronos ICD loader (Apache-2.0).
