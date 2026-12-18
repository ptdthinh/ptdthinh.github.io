---
layout: page
title: Multi-camera Poultry Behavior Monitoring
description: Contact-free, vision-based system that monitors 400+ birds to support pedigree selection (BroilerTrack, DeepBroilerTrack).
importance: 1
related_publications: false
---

<!-- TBD media: tracking video with IDs across views (under 10 MB), BEV view, behavior statistics chart, photo of the camera setup. -->

**What it is.** A contact-free, vision-based system that runs continuously to monitor 400+ birds, using multi-camera tracking and RFID to extract behavioral statistics of every bird for pedigree selection at Aviagen.

**How it works.** I lead the development and built the full pipeline, from camera setup, calibration, and annotation tooling to multi-camera multi-object tracking (MOT) and behavior recognition.

- **BroilerTrack** tracks birds by position on a unified plane instead of by appearance, since the birds look nearly identical.
- **DeepBroilerTrack** fuses all camera views end to end in a bird's-eye view (BEV).
- A new **Multi-View Broiler dataset** with 6 synchronized cameras (2 top-view, 4 side-view).

**Key results.**

- Over 85% MOTA among visually identical birds.
- 0.91 F1 in behavior recognition.

**Publications.** [BroilerTrack](https://www.sciencedirect.com/science/article/pii/S277237552500543X) (Smart Agricultural Technology, 2025) and [DeepBroilerTrack](https://www.sciencedirect.com/science/article/pii/S2772375526003837) (Smart Agricultural Technology, 2026).
