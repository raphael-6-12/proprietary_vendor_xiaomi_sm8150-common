# Open-source NNAPI (oss-hta, oss-gpu)

Two AIDL `android.hardware.neuralnetworks` V4 devices in one service, registered next to Qualcomm's NN HAL
(qti-default/-dsp/-gpu/-hta stay):

- `oss-hta`: the SM8150 NPU through our `msm_npu` kernel driver. The graph compiler is still Qualcomm's
  `libhta_hexagon_runtime.so` (proprietary-files), dlopen'ed. Quant8 models; preferred over the GPU for those.
- `oss-gpu`: the Adreno GPU, replacing qti-gpu (`unnhal-acc-adreno.so`, which falls back to the CPU on this
  ROM and crashes on float models): NNAPI model -> TFLite model -> TFLite GPU delegate on OpenCL (rusticl;
  needs android_external_mesa `opencl` c82f3393bd3 or later for images created from buffers).

Listed in device/xiaomi/sm8150-common proprietary-files.txt (section "Neural networks - open-source"), with the
.rc in proprietary/vendor/etc/init and the VINTF fragment in proprietary/vendor/etc/vintf/manifest; Android.bp and
sm8150-common-vendor.mk come from setup-makefiles.py. The TFLite libraries keep their file names under the module
names libtensorflowlite{,_gpu}_jni.oss-nnapi (external/tensorflow has libtensorflowlite_jni).

| File | What | Source |
|---|---|---|
| `proprietary/vendor/bin/hw/android.hardware.neuralnetworks-service.oss` (md5 `f4caee6f`) | the service | raphael-6-12/npu-nnapi 9ef6bb0, `./build.sh` (NDK r27c, android33) |
| `proprietary/vendor/lib64/libtensorflowlite_jni.so` (md5 `91a704a5`) | TFLite C API | org.tensorflow:tensorflow-lite:2.16.1 AAR, arm64-v8a |
| `proprietary/vendor/lib64/libtensorflowlite_gpu_jni.so` (md5 `61577cb2`) | TFLite GPU delegate | org.tensorflow:tensorflow-lite-gpu:2.16.1 AAR, arm64-v8a |

Runs as `system` in `vendor_hal_neuralnetworks_default` (Qualcomm's NN HAL domain: NPU and GPU access), cpu
group `nnapi-hal`; the service pins itself to cores 4-7. Labels: device tree `sepolicy/vendor`.

Licenses: npu-nnapi (Apache-2.0), TensorFlow Lite (Apache-2.0).
