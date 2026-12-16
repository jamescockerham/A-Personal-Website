---
title: "From idea to 3D: making Fallout 4 props with local AI"
slug: fallout-4-props-local-ai
date: 2026-12-07 01:22:00 -0500
summary: "Four wasteland-style prop concepts were made with a local image model, and two of them became 3D models."
unlisted: false
project: builds
---

Early on Dec 7, I tried a small pipeline for making game props with AI that runs on my own hardware: first a picture of the prop, then a 3D model made from that picture. The theme was Fallout 4 style props. No game or mod files were touched.

**Step 1: concept images.** A local image model, Z-Image-Turbo, made four pictures, each about a minute and a half:

- a rusty olive-green military ammo crate with a hinged lid
- a retro 1950s tabletop radio, scratched and dusty
- a battered oil lantern with a cracked glass globe
- a dented, rusty red jerry gas can

Each one was a single object, centered on a plain light grey background, in a post-apocalyptic retro-futuristic 1950s style.

**Step 2: pictures to 3D.** The two best shapes, the ammo crate and the radio, went to TRELLIS-3D, a model that turns a picture into a 3D model. The ammo crate took about 16 and a half minutes, and the radio about 18 minutes. The lantern and gas can stayed as concept images only, because thin frames and glass are harder to turn into 3D.

There was one lesson: both 3D models came out with more than 100,000 triangles, so they should be simplified before they're used in a game. Converting them for the game is a later step.

It's a nice example of what local AI can do, from a short description to a 3D object, without sending anything to an outside service.
