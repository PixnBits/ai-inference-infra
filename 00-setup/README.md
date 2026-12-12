# Stage 0: Setup & Entry Points

**Time box:** 1 evening session (1.5–2.5 hours)

**Core path:** Yes

## Learning objectives

By the end of this module you can:

- Verify that your development environment can run basic GPU or CPU kernel experiments and profiling.
- Identify whether you are on an NVIDIA, AMD, or CPU-only path and know the cheapest way to access NVIDIA hardware for later labs if needed.
- Capture a baseline measurement (e.g. matrix-multiply throughput or simple attention) with full hardware and software configuration recorded.
- Explain the difference between the systems-first and ML-engineering-first entry paths.

## Prerequisites

- A workstation or laptop with Linux (Ubuntu preferred) or the ability to spin up a short-lived cloud GPU instance.
- Basic familiarity with Python, git, and the command line.

## Local hardware (December 2026)

Record which path you are on. The success criteria below do not change. Version context for serving engines is in the root README (“Status as of December 2026”). Use a current stable release or the official container, not an old pin.

- **Framework Desktop / AMD Ryzen AI (Strix Halo, unified memory).** Start the baseline with **Ollama or llama.cpp and the Vulkan backend**. That is the more stable single-user path on this machine. ROCm 10.x wheels and containers exist (vLLM 0.35 images target ROCm 10.1) and can be tried, but ROCm is currently less reliable than Vulkan for low-concurrency work. Note the driver, the Vulkan or ROCm version, and that memory is the unified pool.
- **NVIDIA, local or a short-lived cloud instance.** CUDA toolkit, Nsight Compute/Systems, and PyTorch or Triton. Cloud NVIDIA is the right place later for Nsight, pure CUDA graphs, and high-concurrency continuous batching.
- **CPU only.** Python timing and a simple memory counter are enough for the baseline.

## Primary sources

- CUDA C++ Programming Guide (for NVIDIA path)
- Triton tutorials (https://triton-lang.org)
- Nsight Compute and Nsight Systems documentation (NVIDIA)
- ROCm documentation if on AMD (optional; try after Vulkan works)
- Ollama or llama.cpp Vulkan docs, if that is your local path

## Lab: Environment verification and baseline measurement

1. Record your full hardware configuration (CPU, GPU/APU, RAM, OS, relevant driver versions).
2. Install or verify the tools you will use:
   - For NVIDIA: CUDA toolkit, Nsight Compute/Systems, Python with PyTorch or Triton.
   - For AMD (Framework Desktop / Ryzen AI): Ollama or llama.cpp with the Vulkan backend for the baseline. ROCm 10.x can be tried after that. Later CUDA-specific labs (Nsight, CUDA graphs, high-concurrency batching) use a short-lived NVIDIA cloud instance.
   - Always: Python, git, a simple profiler (or time + memory counters).
3. Run a small baseline: either a pure-Python or PyTorch matrix multiply, or a tiny Triton kernel if available. Measure wall-clock time and (if possible) memory bandwidth or utilization.
4. Write a short note in `results/baseline.md` that includes the config, the command you ran, the numbers, and one observation.

**Success criteria:** You have a committed `results/` note with reproducible numbers and full config. You can point to which path (NVIDIA local, AMD local + cloud later, or pure CPU) you are on.

## Estimated sessions

1. Tool installation and baseline measurement.

## Stretch goals

- Install and run a simple Nsight profile of a PyTorch operation (if NVIDIA).
- Compare CPU vs GPU (or iGPU) throughput on the same matrix size.
