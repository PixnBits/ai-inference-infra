# Lab stub — quantization comparison

- On AMD / Framework Desktop, GGUF via Ollama or llama.cpp (Vulkan) is the practical local format. FP8 comparisons belong on modern NVIDIA hardware.
- For a new quantized checkpoint, use llm-compressor. Do not start from AutoAWQ. Existing AWQ or GPTQ checkpoints are fine to measure if you already have them.
- vLLM or SGLang (current stable release or official container) is appropriate when you are on NVIDIA or a working ROCm stack.
- A small set of fixed prompts is enough for the quality proxy.
- Record exact model IDs, quantization configs, and hardware.

Place scripts and results under `../results/`.
