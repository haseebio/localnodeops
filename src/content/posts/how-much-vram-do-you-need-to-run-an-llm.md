---
title: "How Much VRAM Do You Need to Run an LLM?"
excerpt: "VRAM needs by model size, quantization and context length, with exact numbers from the calculator: 6.1 GB for 8B, 22.5 GB for 32B, 46.3 GB for 70B."
category: "Hardware"
pubDate: 2026-11-25
readingTime: 7
keyAnswer: "At Q4_K_M and 8K context, an 8B model needs about 6.1 GB of VRAM, a 32B model about 22.5 GB and a 70B model about 46.3 GB. Quantization and context length can move those numbers by 2x or more."
keyNumber: "8B = 6.1 GB, 32B = 22.5 GB, 70B = 46.3 GB (Q4_K_M, 8K)"
calc:
  model: "bartowski-deepseek-r1-distill-qwen-32b-gguf"
  quant: "Q4_K_M"
  ctx: "8K"
author: "Haseeb"
tags: ["VRAM requirements", "KV cache", "Quantization", "Context length"]
faq:
  - question: "How much VRAM do I need for a 7B or 8B model?"
    answer: "About 6.1 GB for Llama 3.1 8B at Q4_K_M with 8K context, so an 8 GB card runs it. At Q8_0 the same model needs about 9.8 GB, which fits a 12 GB card."
  - question: "How much VRAM do I need for a 70B model?"
    answer: "About 46.3 GB at Q4_K_M with 8K context, and 54.6 GB at 32K. A single 24 GB card cannot hold it. Part of it has to run from system RAM, which is much slower."
  - question: "Does context length change how much VRAM I need?"
    answer: "Yes. The file stays the same, but the KV cache grows with context. DeepSeek R1 Distill Qwen 32B at Q4_K_M needs 22.5 GB at 8K, 24.7 GB at 16K and 29.1 GB at 32K."
  - question: "Is 8 GB of VRAM enough for a local LLM?"
    answer: "It is enough for an 8B model at Q4_K_M with a moderate context, which needs about 6.1 GB at 8K. It is not enough for 20B or larger models. The GPU matchmaker shows exactly what fits your card."
---

At Q4_K_M and 8K context, an 8B model needs about 6.1 GB of VRAM, a 32B model about 22.5 GB and a 70B model about 46.3 GB. Quantization and context length can move those numbers by 2x or more, so the real answer depends on three choices.

## How much VRAM do you need? The short answer

Here are the totals for four models at Q4_K_M with 8K context, and the GPU size that holds them:

| Model | Total VRAM at 8K | Fits on |
|---|---|---|
| Llama 3.1 8B | 6.1 GB | 8 GB card |
| gpt-oss-20b (MoE) | 12.1 GB | 16 GB card |
| DeepSeek R1 Distill Qwen 32B | 22.5 GB | 24 GB card |
| Llama 3.1 70B | 46.3 GB | 48 GB of VRAM, with 1.7 GB to spare |

These come from the same formula the [VRAM calculator](/hardware) uses. They are estimates, so leave a little spare memory.

## The formula behind every number

**Total VRAM = (weights + KV cache) x 1.10**

Weights are the model file. The KV cache is the memory the model uses to remember the conversation. The 10% covers runtime overhead.

Take Llama 3.1 8B at Q4_K_M with 8K context:

1. Weights: 4.58 GB (the real file)
2. KV cache: about 1.00 GB
3. Add them: 5.58 GB
4. Multiply by 1.10: 6.14 GB

That is the 6.1 GB in the table. The full method is in [VRAM Math: Sizing Hardware for Local LLMs](/docs/vram-math-2026), and the worked version is in [How to Calculate Local LLM VRAM](/posts/how-to-calculate-local-llm-vram).

## VRAM requirements by quantization

Quantization changes the weights, and the weights are most of the total. Each row is a different file of the same model, at 8K context:

| Model | Q4_K_M | Q8_0 |
|---|---|---|
| Llama 3.1 8B | 6.1 GB | 9.8 GB |
| DeepSeek R1 Distill Qwen 32B | 22.5 GB | 37.9 GB |
| Llama 3.1 70B | 46.3 GB | 79.6 GB |

Full 16-bit weights are bigger still. The bf16 file of the 32B model is 61.0 GB and needs about 69.3 GB at 8K, roughly three times its Q4_K_M total. See [Q4_K_M vs Q8_0](/posts/q4-km-vs-q8-0-vram-difference) for what you give up in quality.

## Context length changes the answer

The file never changes, but the KV cache keeps growing. Here is the same Q4_K_M file at different context lengths:

| Context | Llama 3.1 8B | DeepSeek R1 Distill Qwen 32B | Llama 3.1 70B |
|---|---|---|---|
| 4K | 5.6 GB | 21.4 GB | 44.9 GB |
| 8K | 6.1 GB | 22.5 GB | 46.3 GB |
| 16K | 7.2 GB | 24.7 GB | 49.1 GB |
| 32K | 9.4 GB | 29.1 GB | 54.6 GB |

On a 24 GB card the 32B model fits at 8K and misses at 16K. That is the pattern behind [Why Your 24GB VRAM Isn't Enough](/posts/why-your-24gb-vram-isnt-enough).

At 128K, a model that supports that context needs 22.6 GB for the 8B and 87.6 GB for the 70B. The KV cache alone for the 70B is 40.0 GB, more than its weights.

## Mixture-of-experts models still need the whole file

A model like gpt-oss-20b only uses part of its parameters for each token, but you still have to store all of it. Its Q4_K_M file is 10.8 GB, so it needs about 12.1 GB at 8K. Its KV cache stays small as context grows. Even at 128K its total is 15.2 GB. MoE helps speed, not the memory you must have.

## Your engine changes the total too

The numbers above are for llama.cpp, which reserves the KV cache for the full context when the model loads. vLLM reserves a share of GPU memory, so the GPU needs about the total divided by 0.90.

The 32B model at 22.5 GB fits a 24 GB card under llama.cpp. Under vLLM it needs about 25.0 GB (22.5 divided by 0.90), so it does not fit. The calculator has an engine toggle that applies the rule for you.

## Check your own setup in 60 seconds

1. Open the [VRAM calculator](/hardware). Pick your model, quantization and context length, and read the total.
2. Not sure which model to try? Open the [GPU matchmaker](/matchmaker), set your VRAM, RAM and context, and read the "Best pick".
3. Want to compare models? Browse the [model directory](/models).

Both tools are free, with no sign-up. If a number looks wrong to you, tell us on the [contact page](/contact).