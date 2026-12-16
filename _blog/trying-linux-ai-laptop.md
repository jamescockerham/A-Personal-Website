---
title: "Trying Linux on the AI laptop"
slug: trying-linux-ai-laptop
date: 2026-05-14 04:12:00 -0400
summary: "A fresh Bazzite Linux install on my laptop, and setting up AMD's Strix Halo toolboxes for running local AI models."
unlisted: false
project: builds
---

On May 14, 2026, I did a fresh install of Bazzite, a Linux distribution, on my laptop, and started setting it up for local AI with AMD's Strix Halo toolboxes. The toolboxes are ready-made containers for running AI models on this chip.

The first hour was mostly small errors:

- The `toolbox` command wasn't installed.
- Bazzite offered its own container tool, distrobox, instead.
- The ASUS laptop tools `asusctl` and `rog-control-center` weren't found at first. A little later, `asusctl` was working.

Then came the model toolbox. Inside it, `pip` and `huggingface-cli` weren't found, so I didn't have any models in the toolbox yet. But a check of the graphics chip worked: it found one ROCm device, the AMD Radeon 8060S graphics, with a large pool of memory available to it.

Later that morning, the ComfyUI toolbox, for making images, failed to download at first with an "access to the resource is denied" error. By about 7:20 AM it was running, and I was downloading a 3D model file for it.

I also asked how to make the models in the toolbox available to apps like Jan and AnythingLLM, and how to keep the toolbox's model server available on demand.

Trying Linux was a new direction for my local AI setup, and like most of my projects, it started with fixing one error at a time.
