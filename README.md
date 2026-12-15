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
