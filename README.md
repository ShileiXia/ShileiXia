# ShileiXia

**Edge AI Deployment · NPU / GPU Inference Acceleration · Embedded Systems**

Focusing on hardware-aware operator graph optimization, zero-dependency C++17 / CUDA runtimes, and deterministic bare-metal / embedded Linux engineering.

---

## Featured Dual-Ecosystem Companion Repositories

Demonstrating **hardware-aware optimization across Rockchip NPU and NVIDIA GPU**: the identical pure-NCHW `4×(1×1) Conv2d` rewrite delivers a **7.13× speedup on RK3588 NPU**, yet **slows down TensorRT 10.9 on RTX 5060 by 1.76×–1.85×** because Myelin already fuses native `LayerNorm + Transpose`.

| Dimension | [convnext-rknn-nchw-opt](https://github.com/ShileiXia/convnext-rknn-nchw-opt) (`v1.0.0`) | [convnext-trt-cuda-opt](https://github.com/ShileiXia/convnext-trt-cuda-opt) (`v2.0.0`) |
| :--- | :--- | :--- |
| **Target Ecosystem** | Rockchip **RK3588 / RK3572** (RKNPU2 / RKNN3) | NVIDIA **RTX 5060 Laptop** (Blackwell `sm_120`, 26 SMs, TRT 10.9) |
| **Status** | [![CI](https://github.com/ShileiXia/convnext-rknn-nchw-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/ShileiXia/convnext-rknn-nchw-opt?color=1E50A2)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/releases/latest) | [![CI](https://github.com/ShileiXia/convnext-trt-cuda-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/ShileiXia/convnext-trt-cuda-opt/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/ShileiXia/convnext-trt-cuda-opt?color=0F766E)](https://github.com/ShileiXia/convnext-trt-cuda-opt/releases/latest) |
| **Core Engineering** | Zero-retraining pure-NCHW `4×(1×1) Conv2d` rewrite (`Transpose: 46 → 0`), absorbed `LayerScale`, RAII `3×` single-core `rknn_context` pool (`CORE_0/1/2`), IEEE 754 FP16 codec & thermal/memory telemetry | TRT 10.9 C++17 (`IOptimizationProfile`, `enqueueV3`, CUDA 12 `ThreadLocal` Graph), **4-stage custom CUDA `LayerNorm2d` suite** (`+1` padded SMEM + Warp-Shuffle Welford), zero-OpenCV fused resize/preprocess, symmetric INT8 Q/DQ, dual-stream `nsys` audit |
| **Measured Highlights** | `192×192`: `382.94 → 53.74 ms` (**7.13×**, FP16) / `50.34 ms` (**7.61×**, INT8); 180 s soak locked at `1 GHz` (`49.92 → 50.85 °C`, zero throttling) | `LayerNorm2d` `auto_nchw`: S1 **`9.43 µs`**, S4 **`9.75 µs`** (**`20.6×`** vs. naive thread/px); Dynamic INT8 Q/DQ **`2,303.6 img/s`** peak (`B=16`, **`3.40×`** smaller); static FP16+Graph **`1,306.94 QPS`** (`-93.2%` idle gaps); 0-copy `224` dual-stream **`762.7 FPS`** (`1080p` single-CE serialization diagnosed via `nsys`) |
| **License** | [MIT](https://github.com/ShileiXia/convnext-rknn-nchw-opt/blob/main/LICENSE) | [MIT](https://github.com/ShileiXia/convnext-trt-cuda-opt/blob/main/LICENSE) |

---

## Engineering Focus & Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Edge AI & Inference Acceleration** | C++17 Multithreading · CUDA 12.8 (`sm_120`, Shared Memory, Warp Shuffle) · TensorRT 10.9 (`IOptimizationProfile`, `enqueueV3`, CUDA Graph) · Nsight Systems · Rockchip RK3588 / RK3572 (RKNPU2 / RKNN3) · ONNX Graph Rewrite · FP16 / Explicit INT8 Q/DQ · PyTorch |
| **Embedded & Systems** | Embedded Linux (Debian / Buildroot) · ARM Cortex-M · Bare-metal C · GNU Linker Scripts · LwIP (Raw API) · SPI / I2C / RS485 / UART / ADC / PWM |
| **Toolchains & Quality** | CMake · Ninja · GCC / `nvcc` / `arm-none-eabi-gcc` · GitHub Actions CI · Linux Shell · Python |

---

*Open to Edge AI Deployment, Inference Acceleration & Embedded Systems engineering internships.*
