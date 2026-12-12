# Stage 3: Modern Serving Engines & Batching

**Time box:** 1–2 evening sessions (2–4 hours)

**Core path:** Yes

## Learning objectives

By the end of this module you can:

- Explain PagedAttention and why contiguous KV-cache allocation wastes memory.
- Describe continuous batching and chunked prefill and when each helps.
- Deploy or run a model with vLLM or SGLang and measure throughput vs latency under different batching settings.
- Tune a parameter (e.g., chunk size or max batch size) and show the effect on a metric.

## Prerequisites

- Stage 2 complete.
- Ability to install and run vLLM or SGLang (or a cloud instance if local hardware is limited).

## Primary sources

- Kwon et al., PagedAttention paper (SOSP 2023).
- vLLM and SGLang documentation / design notes on continuous batching and chunked prefill.
- Original vLLM blog post.
- Root README, “Status as of December 2026”, for current engine versions. Do not pin an old install command.

## Current engines (December 2026)

Use the **current stable release or the official container**, and record the exact image or package version you ran. As of mid-December 2026 that is **vLLM ~0.35** and **SGLang v1.0**.

Continuous batching and chunked prefill are now defaults, not optional flags you turn on. PagedAttention-style block management is likewise on by default. The lab is still a before/after measurement: change one batching-related knob (chunk size, max sequences, or an explicit disable of a default) and show the effect on throughput or latency.

**RadixAttention** (SGLang) is that engine’s counterpart to PagedAttention for prefix caching. Paging stops the KV cache from needing one contiguous allocation; the radix tree shares common prefixes across requests. Measuring that reuse is Stage 4.

On a Framework Desktop, a single-user run is often easier in Ollama or llama.cpp with Vulkan. Use a short-lived NVIDIA instance when you want a full continuous-batching scale test. See the root status note.

## Lab: Deploy a model and tune batching

1. Install the current stable vLLM or SGLang using the official container or the documented install for your platform. Do not copy an old pinned command.
2. Serve a model that fits your hardware (or a small one).
3. Measure throughput and latency (or TTFT / inter-token latency) under the defaults versus one batching-related change (chunk size, max num sequences, or continuous batching / chunked prefill explicitly disabled).
4. Tune one parameter (chunk size, max num sequences, etc.) and record the change.
5. Write `results/batching.md` with full config, before/after numbers, and an explanation of why the change helped or hurt.

**Success criteria:** You can show a measurable difference from a batching-related change and explain it in terms of memory utilization or request interleaving.

## Estimated sessions

1. Get the serving engine running and capture baseline numbers.
2. Tune and compare.

## Stretch goals

- Compare vLLM vs SGLang on the same model and hardware.
- Measure VRAM utilization with and without PagedAttention-style management (if visible).
