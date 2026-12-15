# Edge-LLM-on-Android

## 📱 Local AI on a Smartphone: Native `llama.cpp` LLM Inference on Android (ARM64)

![OS](https://img.shields.io/badge/OS-Android%20%7C%20Arch%20Linux%20ARM-blue)
![Environment](https://img.shields.io/badge/Environment-Termux%20%7C%20ARM64-purple)
![Engine](https://img.shields.io/badge/Engine-llama.cpp%20(GGUF)-orange)
![Status](https://img.shields.io/badge/Status-100%25%20Working-brightgreen)

This repository documents the successful native compilation and execution of a complete **offline Large Language Model (LLM) inference pipeline** running directly on an Android smartphone (ARM64) using Termux and `llama.cpp`.

Running multi-billion-parameter language models natively on mobile devices is notoriously challenging due to strict RAM budgets (Android's Low Memory Killer / OOM daemon), Link-Time Optimization (LTO) memory spikes during compilation, and thermal throttling across big.LITTLE CPU clusters. This repository provides the **automated ARM64 build scripts**, **core-pinning (`taskset`) configurations**, **memory-safe compiler flags**, and an **end-to-end quantized coding assistant benchmark** (`Qwen2.5-Coder-1.5B-Instruct` Q4_K_M).
