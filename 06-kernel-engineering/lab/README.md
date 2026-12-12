# Lab stub — fused Triton kernel

Start from the current official Triton tutorials:

- https://triton-lang.org/main/getting-started/tutorials/index.html
- Fused softmax: https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html
- Matrix multiplication: https://triton-lang.org/main/getting-started/tutorials/03-matrix-multiplication.html

Triton is the practical path, including on AMD. CUDA graphs remain NVIDIA-only.
- Add a correctness assertion against PyTorch.
- Time both versions over a range of sizes.
- Optional: wrap a short sequence in a CUDA graph if on NVIDIA.

Commit the kernel and numbers under `../results/`.
