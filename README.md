# ShileiXia

**Edge AI Deployment · NPU / GPU Inference Acceleration · Embedded RTOS & Firmware**

Focusing on hardware-aware operator graph optimization, zero-dependency C++17 / CUDA runtimes, and deterministic bare-metal / static RTOS embedded engineering.

---

## Featured Full-Stack Embedded Portfolio (3-Repo Matrix)

End-to-end engineering across **Domestic NPU, NVIDIA GPU, and Real-Time MCU / RTOS**:

| Layer | Repository | Target Platform | Status | Core Engineering & Verified Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **Domestic NPU** | [convnext-rknn-nchw-opt](https://github.com/ShileiXia/convnext-rknn-nchw-opt) (`v1.0.0`) | Rockchip **RK3588 / RK3572** (RKNPU2 / RKNN3) | [![CI](https://github.com/ShileiXia/convnext-rknn-nchw-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/ShileiXia/convnext-rknn-nchw-opt?color=1E50A2)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/releases/latest) | Zero-retraining pure-NCHW `4×(1×1) Conv2d` rewrite (`Transpose: 46 → 0`), RAII `3×` single-core `rknn_context` pool, IEEE 754 FP16 codec. `192×192`: `382.94 → 53.74 ms` (**7.13×** FP16) / `50.34 ms` (**7.61×** INT8); 180 s soak locked at `1 GHz` (`49.92 → 50.85 °C`, zero throttling). |
| **NVIDIA GPU** | [convnext-trt-cuda-opt](https://github.com/ShileiXia/convnext-trt-cuda-opt) (`v2.0.0`) | NVIDIA **RTX 5060 Laptop** (Blackwell `sm_120`, TRT 10.9) | [![CI](https://github.com/ShileiXia/convnext-trt-cuda-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/ShileiXia/convnext-trt-cuda-opt/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/ShileiXia/convnext-trt-cuda-opt?color=0F766E)](https://github.com/ShileiXia/convnext-trt-cuda-opt/releases/latest) | TRT 10.9 C++17 (`IOptimizationProfile`, `enqueueV3`, CUDA 12 `ThreadLocal` Graph), **4-stage custom CUDA `LayerNorm2d`** (`+1` padded SMEM + Warp-Shuffle Welford), explicit INT8 Q/DQ, dual-stream `nsys` audit. `auto_nchw` S4 **`9.75 µs`** (**`20.6×`** vs. thread/px); INT8 **`2,303.6 img/s`** peak (**`3.40×`** smaller); static FP16+Graph **`1,306.94 QPS`** (`-93.2%` idle gaps). |
| **Real-Time MCU / RTOS** | [stm32f4-freertos-deterministic-node](https://github.com/ShileiXia/stm32f4-freertos-deterministic-node) (`v1.0.0`) | **STM32F407VG** (ARM Cortex-M4F, Static FreeRTOS v11.1.0) | [![CI](https://github.com/ShileiXia/stm32f4-freertos-deterministic-node/actions/workflows/ci.yml/badge.svg)](https://github.com/ShileiXia/stm32f4-freertos-deterministic-node/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/ShileiXia/stm32f4-freertos-deterministic-node?color=115E59)](https://github.com/ShileiXia/stm32f4-freertos-deterministic-node/releases/latest) | Clean-room C11 zero-heap firmware (`--wrap` trap + `nm` audit: **`0` heap symbols**), dual-sector ping-pong NVM, `.noinit` fault blackbox, CAN 2.0B backpressure queue, DWT WCET & cooperative `IWDG` supervisor. `FLASH` **`14,936 B`** (`1.90%`), `SRAM` **`8,428 B`** (`6.43%`), `CCMRAM` **`1,024 B`** (`1.56%`); `140/140` torn-write cuts passed under `ASan/UBSan` *(board-free verification; no physical oscilloscope traces)*. |

> **Cross-Hardware Compiler Takeaway**: The identical pure-NCHW `4×(1×1) Conv2d` rewrite delivers a **7.13× speedup on RK3588 NPU**, yet **slows down TensorRT 10.9 on RTX 5060 by 1.76×–1.85×** because Myelin already fuses native `LayerNorm + Transpose`.

All three repositories are released under the **MIT License**.

---

## Engineering Focus & Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Edge AI & Inference Acceleration** | C++17 Multithreading · CUDA 12.8 (`sm_120`, Shared Memory, Warp Shuffle) · TensorRT 10.9 (`IOptimizationProfile`, `enqueueV3`, CUDA Graph) · Nsight Systems · Rockchip RK3588 / RK3572 (RKNPU2 / RKNN3) · ONNX Graph Rewrite · FP16 / Explicit INT8 Q/DQ · PyTorch |
| **Embedded & Real-Time Systems** | FreeRTOS (Static) · ARM Cortex-M4F · C11 · CAN 2.0B · Embedded Linux (Debian / Buildroot) · Bare-metal C · GNU Linker Scripts · LwIP (Raw API) · SPI / I2C / RS485 / UART / ADC / PWM |
| **Toolchains & Quality** | CMake · Ninja · GCC / `nvcc` / `arm-none-eabi-gcc` · ASan/UBSan · GitHub Actions CI · Linux Shell · Python |

---

*Open to Edge AI Deployment, Inference Acceleration & Embedded Systems engineering internships.*
