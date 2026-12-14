# Open-source OpenCL (rusticl)

Replaces the Qualcomm OpenCL stack (libOpenCL, libCB, libllvm-qcom, libq3dtools_*) on raphael. The libraries are
listed in device/xiaomi/sm8150-common proprietary-files.txt (section OpenCL) and live in proprietary/; Android.bp and
sm8150-common-vendor.mk come from setup-makefiles.py.

| File | What | Source |
|---|---|---|
| `proprietary/vendor/lib64/libRusticlOpenCL.so` | Mesa rusticl, freedreno on KGSL, stripped (md5 `c9410c39`) | raphael-6-12/android_external_mesa branch `opencl` b5339d50ab0, NDK r27c, aarch64-linux-android34 |
| `proprietary/vendor/lib64/libclc_llvm.so` | rusticl's OpenCL C compiler (static LLVM/Clang 18.1.8 + SPIRV-LLVM-Translator), stripped (md5 `c2bf9847`). dlopened from next to the driver only when a kernel is not in the disk cache; the driver refuses a libclc_llvm.so from another build (GNU build id) | same build (`-Dclc-llvm-dlopen=true`) |
| `proprietary/vendor/lib64/libOpenCL.so` | Khronos OpenCL ICD loader with the same default ICD, plus `clGetDeviceImageInfoQCOM` (cl_qcom_ext_host_ptr): MiuiCamera's Long exposure plugin (libcamera_ambilight_ambt_qcom.so) links it directly and does not load without it. It forwards to the ICD when the ICD offers the function, otherwise it derives row/slice pitch from CL_DEVICE_IMAGE_PITCH_ALIGNMENT | AOSP external/OpenCL-ICD-Loader + `rusticl/icd-loader-qcom-aosp.patch` (built in the ROM tree as libOpenCL, `stl: "none"`), llvm-strip |
| `proprietary/vendor/lib/libOpenCL.so` | Khronos OpenCL ICD loader with a built-in default ICD `libRusticlOpenCL.so` (vendor processes get no environment variables) | KhronosGroup/OpenCL-ICD-Loader + notes `tools/clre/icd-loader-default-filenames.patch`, `-DKHR_ICD_DEFAULT_FILENAMES=\"libRusticlOpenCL.so\"`, NDK r27c android-34 |

64-bit only: no 32-bit rusticl. The 32-bit loader is there because 32-bit libfastcvopt links libOpenCL.so
(loaded by the 32-bit Codec2 service); it reports no platform and FastCV stays on the CPU.

Rebuild (see notes HANDOVER-OPENCL.md for the toolchain; meson setup as there plus `-Dclc-llvm-dlopen=true`).
Always replace both libraries together: the driver only loads the compiler it was built with.

    ninja -C build-rusticl src/gallium/targets/rusticl/libRusticlOpenCL.so src/compiler/clc/libclc_llvm.so
    llvm-strip -o proprietary/vendor/lib64/libRusticlOpenCL.so build-rusticl/src/gallium/targets/rusticl/libRusticlOpenCL.so
    llvm-strip -o proprietary/vendor/lib64/libclc_llvm.so build-rusticl/src/compiler/clc/libclc_llvm.so

Runtime notes: on Android rusticl reports the vendor driver's identity ("QUALCOMM Adreno(TM)",
"OpenCL 2.0 Adreno(TM) 640"); turn that off with `setprop debug.mesa.rusticl.qcom.identity false`.
Kernel disk cache: apps in their code_cache, the camera provider in /data/vendor/camera.

Licenses: Mesa (MIT), LLVM/Clang (Apache-2.0 WITH LLVM-exception), SPIRV-LLVM-Translator (Apache-2.0 WITH
LLVM-exception), Khronos ICD loader (Apache-2.0).
