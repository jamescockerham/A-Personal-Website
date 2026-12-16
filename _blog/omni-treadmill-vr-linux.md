---
title: "Getting an omni treadmill working with VR on Linux"
slug: omni-treadmill-vr-linux
date: 2026-11-30 14:36:00 -0500
summary: "WiVRn and the open-source katwalk-linux driver got my Quest headset and omni treadmill set up on Linux."
unlisted: false
project: builds
---

I have an omni treadmill for VR, the kind you walk on in place. On Windows it uses KAT's own software. On Nov 30 I set up my laptop's Linux side (CachyOS) to use it with my Quest headset instead.

The pieces are mostly open source:

- **WiVRn** connects the Quest to the Linux PC wirelessly. On Linux it takes the place of SteamVR.
- **katwalk-linux** is an open-source driver for the treadmill. It turns walking on the treadmill into movement in the game.
- **WayVR** shows my desktop windows inside VR.

By that afternoon, everything was installed and working on Linux, including the treadmill's walking piece, and the PC could see the treadmill's USB receiver. There was one catch: the shoe and waist sensors weren't sending anything. They were probably off or asleep. So the lesson is simple: wake the shoe and waist sensors before you start.

The next day, I got the headset connected. WiVRn worked, and Skyrim VR ran on Linux, including its load area. I also added a "Skyrim VR + KAT Walk" entry to the Quest's app list, which starts the treadmill helper and then the game, and a small Godot VR demo room for testing.

It's been a fun project: getting hardware that was made for Windows to work on Linux, one small step at a time.
