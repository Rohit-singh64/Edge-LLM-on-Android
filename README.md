# Edge-LLM-on-Android

## 📱 Local AI on a Smartphone: Native `llama.cpp` LLM Inference on Android (ARM64)

![OS](https://img.shields.io/badge/OS-Android%20%7C%20Arch%20Linux%20ARM-blue)
![Environment](https://img.shields.io/badge/Environment-Termux%20%7C%20ARM64-purple)
![Engine](https://img.shields.io/badge/Engine-llama.cpp%20(GGUF)-orange)
![Status](https://img.shields.io/badge/Status-Working-brightgreen)

This repository documents the native compilation, memory/core optimization, and benchmarking of a complete **offline Large Language Model (LLM) inference pipeline** running directly on an Android smartphone (ARM64) using Termux and `llama.cpp`.

Running multi-billion-parameter language models natively on mobile devices is challenging due to strict RAM limits (Android's Low Memory Killer / OOM daemon), Link-Time Optimization (LTO) memory spikes during compilation, and thread scheduling bottlenecks across big.LITTLE CPU clusters. This repository provides **automated ARM64 build scripts**, **CPU core-pinning (`taskset`) configurations**, **memory-safe CMake flags**, and an **end-to-end offline Embedded C code-generation benchmark**.

---

## 🚀 Method 1: Quick Start (Automated Setup & Run)

If you want to set up the toolchain, compile `llama.cpp`, and run the offline benchmark automatically using the provided scripts:

### 1. Clone This Repository
```bash
git clone [https://github.com/Rohit-singh64/Edge-LLM-on-Android.git](https://github.com/Rohit-singh64/Edge-LLM-on-Android.git)
cd Edge-LLM-on-Android
chmod +x scripts/*.sh
mkdir -p build && cd build
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DGGML_NATIVE=ON \
    -DGGML_LTO=OFF \
    -DLLAMA_BUILD_TESTS=OFF \
    -DLLAMA_BUILD_EXAMPLES=ON \
    -DLLAMA_CURL=OFF

## 🚀 Method 2: Step-by-Step Manual Build (From Source)
If you want to understand or customize each compilation and optimization step manually inside Termux (ARM64):

### 1.Update Termux & Install Build Toolchain
pkg update -y && pkg upgrade -y
pkg install -y git cmake clang make wget curl python procps util-linux

###2. Clone Upstream
git clone --depth 1 [https://github.com/ggml-org/llama.cpp.git](https://github.com/ggml-org/llama.cpp.git)
cd llama.cpp
###3. Configure CMake (ARM64 NEON + OOM-Safe Flags)
Disable LTO (-DGGML_LTO=OFF) to prevent high linker RAM spikes on mobile devices, while keeping native ARM64 SIMD (NEON / DotProd) optimizations enabled:
mkdir -p build && cd build
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DGGML_NATIVE=ON \
    -DGGML_LTO=OFF \
    -DLLAMA_BUILD_TESTS=OFF \
    -DLLAMA_BUILD_EXAMPLES=ON \
    -DLLAMA_CURL=OFF

###4. Compile with Performance-Core Pinning
Bind compiler jobs to the SoC's performance cores (e.g., cores 4-7) and limit parallel jobs (-j 4) to prevent thermal throttling or Android OOM kills:

taskset -c 4-7 cmake --build . --config Release -j 4

##⚙️ End-to-End Demo: Offline Embedded C Assistant (Q4_K_M)
Once compiled, we run a quantized 1.5B parameter coding model (Qwen2.5-Coder-1.5B-Instruct-Q4_K_M, ~1.12 GB) completely offline to generate bare-metal AVR microcontroller register configuration code.
###1. Download Quantized GGUF Model
mkdir -p ~/Edge-LLM-on-Android/models
wget -O ~/Edge-LLM-on-Android/models/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf \
  [https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF/resolve/main/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF/resolve/main/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf)

##2. Run Throughput Benchmark (pp512 & tg128)
taskset -c 4-7 ./bin/llama-bench \
  -m ~/Edge-LLM-on-Android/models/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf \
  -t 4 -p 512 -n 128

###3. Run Offline Inference & Measure Peak Memory (RSS)
/usr/bin/time -v taskset -c 4-7 ./bin/llama-cli \
  -m ~/Edge-LLM-on-Android/models/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf \
  -t 4 -c 2048 -b 256 -n 128 \
  -p "Write a bare-metal C function for ATmega328P to configure Timer1 in CTC mode for a 1ms interrupt at 16MHz."
