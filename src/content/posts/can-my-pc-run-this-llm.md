---
title: "Can My PC Run This LLM? A 5-Step Check"
excerpt: "Check whether your PC can run a local LLM in five steps: find your VRAM and RAM, read the model's total, compare two limits. Worked examples included."
category: "Guides"
pubDate: 2026-11-30
readingTime: 6
keyAnswer: "A model runs fully on your GPU if its total (weights plus KV cache, times 1.10) is at or below your VRAM. It still runs, but slower, if the total is at or below VRAM plus your RAM minus 4 GB. Above that, it does not run."
keyNumber: "24 GB GPU, Llama 3.1 70B (46.3 GB): 16 GB RAM fails, 64 GB RAM runs"
calc:
  model: "bartowski-deepseek-r1-distill-qwen-32b-gguf"
  quant: "Q4_K_M"
  ctx: "8K"
author: "Haseeb"
tags: ["Can I run it", "VRAM requirements", "CPU offloading", "System RAM"]
faq:
  - question: "How do I know if my PC can run a local LLM?"
    answer: "Find your VRAM and RAM, get the model's total from the calculator, then compare it with your VRAM. If it is higher, compare it with VRAM plus RAM minus 4 GB. Under the first limit it runs on the GPU. Under the second it runs with offloading, slower."
  - question: "Can I run an LLM with only system RAM and no GPU?"
    answer: "Yes, if the total fits in your RAM minus about 4 GB for the operating system. It is much slower than running on a GPU, because system RAM has far less memory bandwidth than VRAM."
  - question: "Is the model file size the number I should check?"
    answer: "No. The file is only the weights. Llama 3.1 8B at Q4_K_M is a 4.58 GB file but needs about 6.1 GB at 8K context, because of the KV cache and runtime overhead."
  - question: "Why does the calculator say my model does not fit when I have enough VRAM on paper?"
    answer: "Other programs use VRAM too, and the calculator does not subtract display memory. Run nvidia-smi and compare the free memory with the model's total. Under vLLM the GPU also needs about the total divided by 0.90."
---

Your PC can run a local LLM if the model's memory total fits in your GPU's VRAM. If it does not fit, the model can still run from system RAM, only much slower. You can check this in five steps and about two minutes, before you download a single file.

This guide shows where to find your VRAM and RAM, how to get a model's total from the calculator, and how to read the answer. Four worked examples are included, so nothing is left to guesswork.

## The short version: 5 steps

1. Find your VRAM and your RAM.
2. Pick the model, quantization and context length.
3. Read the model's total in the calculator.
4. Compare the total with two limits.
5. Read the verdict.

The file size on the download page is not the number to check. The total is. The rest of this guide walks through each step.

## Step 1: Find your VRAM and your RAM

On Windows, open Task Manager with Ctrl+Shift+Esc and go to the Performance tab. Click your GPU and read "Dedicated GPU memory". That is your VRAM. Click Memory to read your total RAM.

On a PC with an NVIDIA card, this command shows the same VRAM, plus how much is already in use:

```cmd
nvidia-smi --query-gpu=name,memory.total,memory.used --format=csv
```

On a Mac, the CPU and GPU share one pool of unified memory. LocalNodeOps treats about 75% of it as usable for a model. That is an assumption, not a measurement.

**Check the used number too.** A browser, a game launcher or a second model can already hold part of your VRAM. The calculator does not subtract that for you.

<!-- SCREENSHOT: Task Manager, Performance tab, GPU selected, "Dedicated GPU memory" visible -->

## Step 2: Pick the model, quantization and context length

You need three choices before any number means anything:

- **Model.** For example Llama 3.1 8B or DeepSeek R1 Distill Qwen 32B.
- **Quantization.** Q4_K_M is the usual starting point. Q8_0 keeps more quality but is much bigger: 6.1 GB becomes 9.8 GB for the 8B model, and 22.5 GB becomes 37.9 GB for the 32B model.
- **Context length.** 8K is a sensible default for chat. Longer context needs more memory, because the KV cache grows with it.

Not sure what to pick? The [GPU matchmaker](/matchmaker) lists models that fit your VRAM and RAM, so you can start from your hardware instead.

## Step 3: Read the model's total

Open the [VRAM calculator](/hardware), choose your three settings, and read the total. It comes from one formula:

**Total = (weights + KV cache) x 1.10**

Weights are the model file. The KV cache is the memory the model uses to hold the conversation. The 10% covers runtime overhead. The full method is in [VRAM Math: Sizing Hardware for Local LLMs](/docs/vram-math-2026).

Here are four totals at Q4_K_M and 8K context, from the same calculator:

| Model | Total at 8K |
|---|---|
| Llama 3.1 8B | 6.1 GB |
| gpt-oss-20b (MoE) | 12.1 GB |
| DeepSeek R1 Distill Qwen 32B | 22.5 GB |
| Llama 3.1 70B | 46.3 GB |

For more sizes and context lengths, see [How Much VRAM Do You Need to Run an LLM?](/posts/how-much-vram-do-you-need-to-run-an-llm).

## Step 4: Compare the total with two limits

Your PC has two limits:

- **Limit A (GPU only):** your VRAM.
- **Limit B (GPU plus RAM):** your VRAM plus your RAM minus 4 GB. The 4 GB is left for the operating system. This is the rule the LocalNodeOps matchmaker uses, and it is an estimate.

Write both numbers down next to the model's total.

## Step 5: Read the verdict

| If the total is | Verdict | What to expect |
|---|---|---|
| At or below Limit A | Fits on the GPU | The fast case. Leave a little spare memory. |
| Above Limit A, at or below Limit B | Runs with offloading | Part of the model runs from system RAM, which is slower. |
| Above Limit B | Does not run | Pick a smaller model, a lower quantization or a shorter context. |

Offloading works, but speed drops, because the layers in system RAM are read much more slowly than layers in VRAM. [CPU Offloading & System RAM Utilization](/docs/cpu-offloading) explains why.

## Four worked examples

| PC (VRAM / RAM) | Model at Q4_K_M, 8K | Total | Limit A | Limit B | Verdict |
|---|---|---|---|---|---|
| 8 GB / 16 GB | Llama 3.1 8B | 6.1 GB | 8 GB | 20 GB | Fits on the GPU |
| 12 GB / 32 GB | DeepSeek R1 Distill Qwen 32B | 22.5 GB | 12 GB | 40 GB | Runs with offloading |
| 24 GB / 16 GB | Llama 3.1 70B | 46.3 GB | 24 GB | 36 GB | Does not run |
| 24 GB / 64 GB | Llama 3.1 70B | 46.3 GB | 24 GB | 84 GB | Runs with offloading |

Look at the last two rows. The GPU is the same, only the RAM changed. That one change moves the verdict from "does not run" to "runs, slower". A GPU upgrade is not always the first thing to buy.

## If the answer is no

Three changes shrink the total, and you can test each one in the calculator:

- **Lower the quantization.** The 32B model drops from 37.9 GB at Q8_0 to 22.5 GB at Q4_K_M.
- **Shorten the context.** The same 32B model needs 21.4 GB at 4K instead of 22.5 GB at 8K.
- **Pick a smaller model.** The [model directory](/models) lists the options.

## Three mistakes that flip the answer

1. **Using the file size as the total.** The Llama 3.1 8B file is 4.58 GB, but the total is 6.1 GB.
2. **Ignoring what already uses your VRAM.** Run `nvidia-smi` first. If the model should fit but does not load, [Diagnosing CUDA Out-of-Memory Errors](/posts/diagnosing-cuda-oom-errors) walks through the cause.
3. **Forgetting the engine.** The numbers above are for llama.cpp. Under vLLM the GPU needs about the total divided by 0.90, so the 32B model at 22.5 GB needs about 25.0 GB and misses a 24 GB card.

All figures here are estimates from the calculator, not measurements on LocalNodeOps hardware. Leave some spare memory.

## Run the check on your own PC

1. Open the [VRAM calculator](/hardware) and read the total for your model.
2. Or open the [GPU matchmaker](/matchmaker), enter your VRAM and RAM, and read the "Best pick".
3. For the basics behind these numbers, see [Local LLM Running Requirements](/posts/local-llm-running-requirements).

Both tools are free, with no sign-up. If a result looks wrong for your setup, tell us on the [contact page](/contact).