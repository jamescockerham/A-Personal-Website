---
title: "One tray icon to switch my desktop between modes"
slug: tray-mode-switch
date: 2026-12-01 06:26:00 -0500
summary: "A small menu by the clock switches my Windows desktop between modes, and it works with or without Rainmeter."
unlisted: false
project: builds
---

I use my laptop for very different things: everyday work, tinkering, playing and VR. Each of those works best with its own setup, so I have desktop "modes", sometimes called activities, such as Home, Lab, Play, Server and Sessions. On Dec 1 I got a small tray icon, the kind that sits by the clock, to switch between them.

Earlier that morning, a small command-line tool called `modectl` was built, so an assistant can list the modes, check which one is active, and switch. Then I asked for the tray icon to start when I log in, to work together with Rainmeter, and to work on its own too.

Here's what it does now:

- It starts at login, about 20 seconds after I sign in, and only one copy ever runs.
- When Rainmeter is running, picking a mode from the tray also loads the matching Rainmeter layout.
- When Rainmeter isn't running, the Display choices are greyed out and the menu offers to start Rainmeter. The Activities, VR, Models and Status choices still work.

A backup was made first, and nothing was switched while it was set up.

Having one place to switch modes keeps things simple. I don't have to remember which scripts or layouts go with which task. I just pick the mode.
