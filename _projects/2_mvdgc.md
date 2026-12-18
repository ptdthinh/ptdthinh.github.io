---
layout: page
title: "MVDGC: Geometry-aware Multi-view Detection"
description: Each object is modeled as a 3D cylinder linked to every camera view, for joint 3D and 2D detection (TMLR 2026).
importance: 2
related_publications: false
---

<!-- TBD media: pipeline figure, GIF of cylinders projected into each camera view. -->

**What it is.** A geometry-based framework and 3D object representation that models each object as a cylinder linked to every camera view. It detects jointly in bird's-eye view (BEV) and in each image, and carries identities from BEV to every view.

**Key results.**

- SOTA detection and tracking on WildTrack and MultiViewX.
- 95.7 MODA on MultiViewX and 94.2 MODA on WildTrack; 92.1 MOTA on both.
- IDF1 of 95.8 and 84.1.
- Generalizes to unseen camera layouts and transfers from simulation to real scenes (sim-to-real).

**Links.** [Paper (OpenReview)](https://openreview.net/forum?id=40cVQX5Mxc) · [Code](https://github.com/UARK-AICV/MVDGC)
