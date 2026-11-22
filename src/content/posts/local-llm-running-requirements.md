---
title: "Local LLM Running Requirements: RAM, VRAM and Storage"
seoTitle: "Local LLM Requirements: RAM, VRAM, Storage"
excerpt: "What it takes to run a local LLM: VRAM, system RAM and disk space by model size, with exact numbers from the calculator and a 60-second check for your PC."
category: "Guides"
pubDate: 2026-11-21
readingTime: 7
keyAnswer: "Memory decides everything. A 4-bit 8B model needs about 6.1 GB of VRAM at 8K context, a 32B model about 22.5 GB, and a 70B model about 46.3 GB. System RAM and storage matter next, CPU and GPU speed last."
keyNumber: "Llama 3.1 8B Q4_K_M at 8K = 6.1 GB, 70B = 46.3 GB"
calc:
  model: "bartowski-meta-llama-3-1-8b-instruct-gguf"
  quant: "Q4_K_M"
  ctx: "8K"
author: "Haseeb"
tags: ["Local LLM requirements", "VRAM", "System RAM", "Hardware"]
faq:
  - question: "What are the minimum requirements to run a local LLM?"
    answer: "Enough fast memory to hold the model. A 4-bit 8B model needs about 6.1 GB of VRAM at 8K context, so an 8 GB card runs it. Without a GPU the model runs from system RAM, which works but is slower. Check your exact model and context length in the VRAM calculator."
  - question: "Do I need a GPU to run a local LLM?"
    answer: "No. A model can run entirely from system RAM on the CPU. It is slower, because memory bandwidth sets the speed, and system RAM is much slower than GPU memory. The Ryzen 9 7950X card on this site shows an estimated 16 tokens per second for a 7B model, CPU-only, and it is labelled Estimated."
  - question: "How much system RAM do I need?"
    answer: "The model has to fit somewhere. If it fits in VRAM, system RAM only needs to cover your operating system and tools. If it does not, the overflow goes to system RAM, and the matchmaker counts your RAM minus 4 GB kept for the operating system."
  - question: "Why does the same model need more memory at a longer context?"
    answer: "The KV cache grows with context length. The DeepSeek R1 Distill Qwen 32B model at Q4_K_M needs 22.5 GB at 8K context, 24.7 GB at 16K and 29.1 GB at 32K, with the same 18.5 GB file."
---

Memory decides what you can run. A 4-bit 8B model needs about 6.1 GB of VRAM at 8K context, a 32B model about 22.5 GB, and a 70B model about 46.3 GB. Everything else on this page is detail around those numbers.

## Local LLM hardware requirements at a glance

Four things matter, in this order:

1. **VRAM** (or unified memory on a Mac): the memory the model must fit into.
2. **System RAM**: the overflow space, and the room your operating system needs.
3. **Storage**: space for the model files.
4. **CPU and GPU speed**: they set how fast text appears, not whether the model runs.

## VRAM requirements: the number that decides everything

Total VRAM follows one formula: **(weights + KV cache) x 1.10**. Weights are the model file. The KV cache grows with context length. The 10% covers runtime overhead.

Here is what that gives for six models at Q4_K_M with 8K context. File sizes are the real files synced from Hugging Face. The KV cache is an estimate.

| Model | Q4_K_M file | Total VRAM at 8K |
|---|---|---|
| Llama 3.1 8B | 4.6 GB | 6.1 GB |
| gpt-oss-20b | 10.8 GB | 12.1 GB |
| Devstral Small 2507 | 13.3 GB | 16.1 GB |
| Qwen3-Coder 30B-A3B | 17.3 GB | 19.8 GB |
| DeepSeek R1 Distill Qwen 32B | 18.5 GB | 22.5 GB |
| Llama 3.1 70B | 39.6 GB | 46.3 GB |

Check your own model and context in the [VRAM calculator](/hardware), or see every synced model in the [model directory](/models).

## System requirements by GPU memory

What fits fully on the GPU, at Q4_K_M with 8K context:

| GPU memory | Fits fully | Total at 8K |
|---|---|---|
| 8 GB | Llama 3.1 8B | 6.1 GB |
| 16 GB | gpt-oss-20b | 12.1 GB |
| 24 GB | DeepSeek R1 Distill Qwen 32B | 22.5 GB |
| 32 GB | GLM-4.7-Flash | 26.8 GB |
| 48 GB | Llama 3.1 70B | 46.3 GB |

Devstral Small 2507 needs 16.1 GB, so it misses a 16 GB card by 0.1 GB. That is why the exact number matters more than a rounded rule of thumb. The [GPU matchmaker](/matchmaker) sorts every synced model for your own VRAM, RAM and context.

## Context length changes the answer

The file never changes, but the KV cache keeps growing. DeepSeek R1 Distill Qwen 32B at Q4_K_M, with the same 18.5 GB file:

| Context | Total VRAM |
|---|---|
| 8K | 22.5 GB |
| 16K | 24.7 GB |
| 32K | 29.1 GB |

On a 24 GB card it fits at 8K and not at 16K. If a page lists one VRAM number per model and no context length, treat it as a rough guide. The detailed math is in [VRAM Math: Sizing Hardware for Local LLMs](/docs/vram-math-2026).

## System RAM requirements

An older version of Ollama's README suggests at least 8 GB of RAM for 7B models, 16 GB for 13B models and 32 GB for 33B models. Treat that as a floor for running on RAM, not as an answer about your GPU.

When a model does not fit in VRAM, the overflow runs from system RAM. The matchmaker counts your RAM minus 4 GB kept for the operating system. With a 24 GB GPU and 32 GB of RAM, that is 24 GB of VRAM plus 28 GB of usable RAM. A 70B model at 46.3 GB can load that way, but part of it runs at system-memory speed. Expect a big drop in speed. See [CPU Offloading and System RAM](/docs/cpu-offloading) for why.

## Storage requirements

The model file is the main cost. A 4-bit 8B model is about 4.6 GB, a 32B model about 18.5 GB and a 70B model about 39.6 GB. Keep spare room if you want more than one quantization of the same model.

## CPU and GPU compute

A faster chip helps less than people expect, because memory bandwidth is what limits generation speed. An RTX 4090 has about 1,008 GB/s of memory bandwidth, while DDR5-6000 in dual channel has a theoretical 96 GB/s. That gap is why a model running from system RAM is slower. Every speed figure on this site is labelled Estimated until it has been measured. Browse them on the [hardware cards](/hardware/rtx-4090-24gb-inference).

On Apple Silicon the GPU can use about 75% of unified memory, so a 16 GB Mac has about 12 GB for the model. See the [Mac mini M4 card](/hardware/mac-mini-m4-16gb).

## Minimum specs to run a local LLM: a 60-second check

1. Open the [VRAM calculator](/hardware) and choose your model, quantization and context length.
2. Read the total. If it is below your VRAM, you are fine. If it is above, read the "Your options" panel.
3. Not sure which model to try? Open the [GPU matchmaker](/matchmaker), set your VRAM and RAM, and read the "Best pick".

Both tools are free, with no sign-up. The estimates are not measurements, so leave a little spare memory. If a number looks wrong, tell us on the [contact page](/contact).