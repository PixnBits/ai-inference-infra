# 05-quantization: Formats, Calibration, and Trade-offs

**Objectives**
- Compare FP16 / BF16, FP8, and INT4 (AWQ/GPTQ style) on the same model.
- Measure VRAM, latency, throughput, and a quality proxy (perplexity or sample outputs).
- Understand PTQ vs QAT at a high level and when calibration data matters.

**Time**: 1–2 evening sessions.

**Hardware notes**
Framework Desktop can run quantized models via Ollama or llama.cpp (GGUF, Vulkan backend). vLLM or SGLang on ROCm 10.x can be tried, but Vulkan is the more stable single-user path. Cloud NVIDIA is the place for FP8 and TensorRT-LLM comparisons.

**Practical note (December 2026)**
**GGUF** remains the practical local format for Ollama and llama.cpp on AMD. **FP8** is the mature production choice on modern NVIDIA hardware (Hopper and later). For producing new weight-quantized checkpoints (AWQ, GPTQ, FP8, and similar), prefer **[llm-compressor](https://github.com/vllm-project/llm-compressor)** over older AutoAWQ tooling. AutoAWQ is deprecated; existing AWQ checkpoints still load, but do not start a new quantization from it. Use the current stable engine or official container and record the version. See the root README status note.

**Primary sources**
- AWQ and GPTQ papers
- llm-compressor docs (preferred tool for new weight quantization)
- vLLM / SGLang quantization docs
- TensorRT-LLM calibration notes (optional, NVIDIA)

**Lab**
1. Load the same mid-size model (e.g. 7B–13B) in at least two precisions.
2. Measure peak VRAM, tokens/s, and TTFT under identical prompts.
3. Run a small quality check (fixed prompt set or perplexity on a short corpus).
4. Publish full config, the Pareto of quality vs. speed/memory, and one observation.

**Success criteria**
- Clear numbers showing the trade-off.
- Ability to recommend a precision for a given SLO and hardware budget.
