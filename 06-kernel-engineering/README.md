# Stage 6: Kernel-Level Engineering

**Time box:** 1–2 evening sessions

**Core path:** Yes

## Learning objectives

- Write or modify a fused Triton kernel (RMSNorm, Softmax, or a simple attention fragment).
- Benchmark it against the native PyTorch implementation.
- Explain why operator fusion and CUDA graphs reduce overhead.
- Identify, from a profile, where Python or kernel-launch overhead dominates.

## Prerequisites

Stage 1 (GPU foundations) recommended.

## Primary sources

- Triton tutorials (current official docs):
  - Index: https://triton-lang.org/main/getting-started/tutorials/index.html
  - Fused softmax: https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html
  - Matrix multiplication: https://triton-lang.org/main/getting-started/tutorials/03-matrix-multiplication.html
- FlashAttention papers (for the attention case)
- CUDA graphs documentation (NVIDIA path)

## Practical note (December 2026)

Triton remains the recommended practical path for this module, and AMD support in current Triton has improved (the official matmul tutorial includes a HIP / rocBLAS comparison path). On a Framework Desktop, Triton goes through ROCm/HIP, not the Vulkan backend used for Ollama and llama.cpp. If that ROCm stack is flaky, run this lab on a short-lived NVIDIA instance. Nsight and CUDA graphs still want NVIDIA hardware. Use the current Triton release and the tutorial URLs above. Do not pin an old Triton version from an earlier note.

## Lab: Fused kernel vs PyTorch

1. Implement a small fused kernel in Triton (start from the official RMSNorm or Softmax example).
2. Benchmark it against the equivalent PyTorch ops for increasing sizes.
3. Capture timing and, if available, a profiler note on launch overhead.
4. Record numbers and config in `results/kernel.md`.

**Success criteria:** Correctness check plus a measured speedup (or lack of one) with an explanation of the dominant factor.

## Stretch

- Add a CUDA graph around a small sequence of ops and re-measure.
- Compare against a FlashAttention-style kernel if available.
