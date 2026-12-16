---
title: "Starting a home AI lab on a new laptop"
slug: home-ai-lab-new-laptop
date: 2026-04-13 02:34:00 -0400
summary: "New to local AI, I installed AMD's AI software bundle on my Ryzen AI Max laptop and worked through the first errors."
unlisted: false
project: builds
---

In April 2026 I started learning to run AI models on my own computer. My laptop is an ASUS ROG Flow Z13 with AMD's Ryzen AI Max chip, which has a lot of shared memory, and that makes it a good fit for running bigger models locally.

On Apr 12 I said it plainly: "New to local ai." I asked for the best ways to learn, using Windows and AMD's own tools while tinkering with VS Code, the terminal, Python and Obsidian. My thinking was that if a Windows or AMD tool could handle something for now, I'd rather use that while I learned the more advanced stuff.

In the early hours of Apr 13, I installed AMD's AI software bundle. Most of it worked: "Everything but comfyui seems to be working." ComfyUI, a tool for making images with AI, gave me trouble. I had expected Python to be installed with the bundle, but it wasn't, so I installed Python 3.13 from a link in the Windows Start menu. I guessed it was the Microsoft Store version, and I kept getting errors while following the ComfyUI install instructions. Ollama, a tool for running language models, also looked like an older version.

Around the same time, I started setting up AnythingLLM, an app for chatting with your own documents and models, and planned a shared folder for models.

It was a start full of small errors, which is how I learn best: set something up, get it wrong, and fix it.
