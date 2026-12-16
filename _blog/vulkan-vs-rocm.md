---
title: "Vulkan vs ROCm for local AI on my Ryzen AI Max laptop"
slug: vulkan-vs-rocm
date: 2026-11-30 14:24:00 -0500
summary: "On the same laptop and the same models, Vulkan was faster than ROCm in every speed test."
unlisted: false
project: builds
---

I run AI models locally on my laptop, a Ryzen AI Max machine running the Linux distribution CachyOS. There are two ways for the AI software to use its graphics chip: **Vulkan** and **ROCm**. On Nov 30 I compared them, and I also compared two local AI servers, Lemonade and hal0, on the same models.

To keep the test fair, one server was paused while the other ran, so they didn't fight over the graphics chip. Each model was loaded a few times and the middle runs were averaged. Speed is measured in tokens per second, which is roughly how fast the model writes its answer.

The results, in tokens per second:

| Model | Server | Vulkan | ROCm |
|---|---|---:|---:|
| Qwen3.6-35B | Lemonade | 71.3 | 65.1 |
| Qwen3.6-35B | hal0 | 61.1 | 51.1 |
| Gemma-4-26B | Lemonade | 69.4 | 62.8 |
| Gemma-4-26B | hal0 | 54.9 | 47.5 |

Vulkan was faster every time. Lemonade was faster than hal0 on both models, although the Gemma comparison isn't quite fair, because hal0 ran Gemma without its speed-up helper (the MTP draft model).

Then I tried hal0 again with its tuned settings. The gap got smaller: Qwen3.6-35B went to 62.1 on Vulkan and 60.9 on ROCm. A SABER Q5 version of Qwen3.6-35B reached 67.5 on Vulkan and 58.5 on ROCm, hal0's fastest result that day.

My takeaway: on this laptop, Vulkan is the faster choice for local AI. Your results may differ on other hardware, so it's worth running your own test.
