# ShileiXia

**Edge AI Deployment · NPU Inference Acceleration · Embedded Systems**

Focusing on zero-retraining operator graph optimization, low-dependency C++17 heterogeneous runtimes, and deterministic bare-metal / embedded Linux engineering.

---

## Featured Open-Source Project

### [convnext-rknn-nchw-opt](https://github.com/ShileiXia/convnext-rknn-nchw-opt)

[![CI](https://github.com/ShileiXia/convnext-rknn-nchw-opt/actions/workflows/ci.yml/badge.svg)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/ShileiXia/convnext-rknn-nchw-opt?color=1E50A2)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/releases/tag/v1.0.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F766E.svg)](https://github.com/ShileiXia/convnext-rknn-nchw-opt/blob/main/LICENSE)

- **Pure-NCHW Graph Rewrite**: Replaces `LayerNorm2d` with 4 static `1×1 Conv2d` ops + `1/√C` FP16 overflow-safe scaling, eliminates all `Transpose` nodes (`46 → 0`), and absorbs `LayerScale` offline with zero retraining.
- **Zero-Dependency C++17 Worker Pool**: Independent per-core `rknn_context` pool (`CORE_0 / CORE_1 / CORE_2`) eliminating RK3588 cross-core synchronization stalls, paired with IEEE 754 FP16/FP32 bitwise codec and Linux thermal/memory telemetry.
- **Measured Gains (`192×192` backbone)**: `382.94 ms → 53.74 ms` (**7.13×** speedup, FP16) / `50.34 ms` (**7.61×**, INT8) on RK3588; 180 s soak locked at `1 GHz` with `+0.93 °C` peak rise (`49.92 → 50.85 °C`, zero throttling).

---

## Engineering Focus & Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Edge AI & NPU Deployment** | C++17 Multithreading · Rockchip RK3588 / RK3572 (RKNPU2 / RKNN3) · ONNX Graph Rewrite · FP16 / INT8 Quantization · PyTorch |
| **Embedded & Systems** | Embedded Linux (Debian / Buildroot) · ARM Cortex-M · Bare-metal C · GNU Linker Scripts · LwIP (Raw API) · SPI / I2C / RS485 / UART / ADC / PWM |
| **Toolchains & Quality** | CMake · Ninja · GCC / `arm-none-eabi-gcc` · GitHub Actions CI · Linux Shell · Python |

---

*Open to Edge AI Deployment & Embedded Systems engineering internships.*
