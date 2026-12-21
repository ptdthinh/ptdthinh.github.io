---
layout: page
title: Multi-camera Poultry Behavior Monitoring
description: A contact-free, fully vision-based system that tracks every bird across many cameras to measure individual behavior, deployed to monitor 400+ birds.
img: assets/img/projects/broilertrack_planner.png
importance: 1
related_publications: false
---

<style>
  .post h2 { margin-top: 3rem; margin-bottom: 1rem; }
  .note-box { border-left: 4px solid var(--global-theme-color); background: var(--global-code-bg-color); padding: 0.8rem 1rem; border-radius: 0.25rem; margin-bottom: 1.5rem; font-size: 0.95rem; }
  .flow { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 0.4rem; margin: 1rem 0 0.5rem; }
  .flow .step { border: 1px solid var(--global-divider-color); border-radius: 0.5rem; padding: 0.5rem 0.8rem; text-align: center; font-size: 0.9rem; min-width: 8.5rem; }
  .flow .step b { display: block; font-size: 0.95rem; }
  .flow .arrow { color: var(--global-theme-color); font-size: 1.2rem; }
  .video-wrap { position: relative; width: 100%; padding-top: 56.25%; border-radius: 0.5rem; overflow: hidden; margin-bottom: 1.5rem; }
  .video-wrap iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
  .figure-pair { display: grid; grid-template-columns: 1.648fr 1.333fr; gap: 1rem; align-items: start; }
  @media (max-width: 576px) { .figure-pair { grid-template-columns: 1fr; } }
  .video-pair { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
  @media (max-width: 576px) { .video-pair { grid-template-columns: 1fr; } }
  .narrow-figure { max-width: 640px; margin: 0 auto; }
  .pilot-table { width: 100%; font-size: 0.95rem; }
  .pilot-table th, .pilot-table td { padding: 0.4rem 0.6rem; vertical-align: top; }
</style>

<div class="note-box">
  This is an ongoing industry collaboration. Due to confidentiality and biosecurity, method details and the real installation are not shown.
  <a href="#preliminary-studies">BroilerTrack and DeepBroilerTrack</a> are my preliminary studies in preparation for the full setting.
</div>

## Overview

A contact-free, fully vision-based system that runs continuously in a dense pen, with nearly 1 sq ft per bird, and follows every bird across many synchronized cameras. The tracks are turned into behavior statistics for each individual bird to support breeding decisions. In the real deployment, the system monitors 400+ birds.

I lead this project and am responsible for all of its work, from the hardware and software setup to the deep learning methods and pipelines, through to the project transfer and real deployment.

<div class="flow">
  <div class="step"><b>Capture</b>synchronized multi-camera video</div>
  <div class="arrow">&rarr;</div>
  <div class="step"><b>Calibration</b>intrinsic &amp; extrinsic</div>
  <div class="arrow">&rarr;</div>
  <div class="step"><b>Detection &amp; tracking</b>one ID per bird across all views</div>
  <div class="arrow">&rarr;</div>
  <div class="step"><b>Behavior analysis</b>statistics per bird</div>
</div>

## Intrinsic Calibration

Before planning the setup, I calibrate each camera's intrinsic parameters with an AprilTag board, moved through many poses automatically by a robot arm. The board's dense corner points give many more reference points than a chessboard, which matters for modeling the strong distortion of wide-angle lenses. Extrinsic calibration is done on site and is not shown.

<div class="video-wrap z-depth-1">
  <iframe src="https://www.youtube-nocookie.com/embed/kPvnCb0IEFI" title="Intrinsic camera calibration" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
</div>

## Camera Setup: plan before building

With the intrinsic parameters in hand, I simulate camera poses to plan coverage before the real installation. The simulator uses the calibrated lens model to show what each camera sees, how much of the floor is covered by several cameras at once, and where blind spots remain. The example below recreates the 6-camera pen from my <a href="#preliminary-studies">BroilerTrack</a> study.

<div class="figure-pair">
  <div>
{% include figure.liquid loading="eager" path="assets/img/projects/broilertrack_planner.png" title="Camera setup simulation" class="img-fluid rounded z-depth-1" zoomable=true %}
    <div class="caption">Simulated camera setup.</div>
  </div>
  <div>
{% include figure.liquid loading="eager" path="assets/img/projects/pilot_setup.jpg" title="Real pilot setup" class="img-fluid rounded z-depth-1" zoomable=true %}
    <div class="caption">The real pilot setup.</div>
  </div>
</div>

<p class="text-center">
  <a class="btn btn-sm z-depth-0" role="button" href="{{ '/assets/html/broilertrack_planner.html' | relative_url }}" target="_blank" rel="noopener">Open the interactive simulation &#8599;</a>
</p>

<div class="caption">Best viewed on a desktop. Drag cameras in the plan, orbit the 3D view, and open any camera's simulated image.</div>

## Data & Annotation

Multi-camera tracking data needs a box and a consistent ID for every bird in every frame, which is far too slow to label by hand. I built **TrackMe** on top of the LabelMe image annotator, adding tracking capability and semi-automatic labeling.

<div class="narrow-figure">
{% include figure.liquid loading="lazy" path="assets/img/publication_preview/trackme.png" title="TrackMe annotation tool" class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

<p class="text-center">
  <a class="btn btn-sm z-depth-0" role="button" href="https://arxiv.org/abs/2410.15518">TrackMe paper</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/UARK-AICV/TrackGUI">Code</a>
</p>

**Tracking capability**

- **Object IDs.** Each box carries a track ID, saved with the annotation. Every ID gets its own color, and a panel lists the IDs in the current frame.
- **Video navigation.** A navigation panel shows the current frame, the total frame count and the editing status, so long videos can be reviewed frame by frame.
- **Edits across frame ranges.** Remove boxes, swap two IDs or swap labels over a whole range of frames at once, instead of fixing each frame separately.

**Semi-automatic labeling**

- **Box and ID interpolation.** Label a bird at two keyframes, and TrackMe fills in the boxes between them with Gaussian process regression. It is fast and needs no GPU.
- **Automatic ID association.** A detector finds the boxes and a tracker links them over time, either from scratch or starting from the IDs in the current frame.
- **Correct, then propagate.** After fixing an ID error, tracking restarts from the corrected frame and carries the fix forward, while earlier frames stay untouched.

In my data pipeline, one portion of the video is labeled by hand, a detector trained on it predicts boxes for the rest, and annotators only correct them. Boxes are amodal: a partly hidden bird is still boxed in full.

## Preliminary Studies

Both studies use my Multi-View Broiler dataset: 6 synchronized cameras (2 top-view, 4 side-view) around 4 ft &times; 6 ft pens, placed so every spot is seen by at least four cameras. BroilerTrack covers a 3-bird and a 10-bird pen; DeepBroilerTrack uses the 10-bird pen.

<table class="pilot-table table table-sm">
  <thead>
    <tr><th></th><th>BroilerTrack (2025)</th><th>DeepBroilerTrack (2026)</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Idea</b></td>
      <td>Track in each camera view, then group detections by position on a shared ground plane instead of by appearance, since the birds look nearly identical.</td>
      <td>End-to-end: fuse all views into a shared bird's-eye view early, track there, and pass IDs back to every camera view.</td>
    </tr>
    <tr>
      <td><b>Results</b></td>
      <td>88.6 MOTA in the image views on the 10-bird pen.</td>
      <td>97.3 MOTA in the image views and 98.0 on the ground plane, with 2.5 ID switches on average.</td>
    </tr>
    <tr>
      <td><b>Scaling</b></td>
      <td>&mdash;</td>
      <td>26.2 FPS; fits up to 20 cameras on one 24 GB GPU.</td>
    </tr>
    <tr>
      <td><b>Paper</b></td>
      <td><a href="https://doi.org/10.1016/j.atech.2025.101312">Smart Agricultural Technology</a></td>
      <td><a href="https://doi.org/10.1016/j.atech.2026.102163">Smart Agricultural Technology</a></td>
    </tr>
  </tbody>
</table>

These pilots established the capture, calibration and annotation pipeline used for the full setting.

## Multi-view Tracking

<div class="video-pair">
  <div>
  <div class="video-wrap z-depth-1">
    <iframe src="https://www.youtube-nocookie.com/embed/LJKQBRO2w4Y" title="Poultry tracking on the BEV plane" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
  </div>
  <div class="caption">Tracking on the bird's-eye-view (BEV) ground plane.</div>
  </div>
  <div>
  <div class="video-wrap z-depth-1">
    <iframe src="https://www.youtube-nocookie.com/embed/mTPa60_nFMI" title="Poultry tracking in the camera views" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
  </div>
  <div class="caption">Tracking in the camera views, with the same ID for each bird in every view.</div>
  </div>
</div>

## Behavior Monitoring

<div class="video-wrap z-depth-1">
  <iframe src="https://www.youtube-nocookie.com/embed/d1GjD9iSyWk" title="Poultry behavior monitoring visualization" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
</div>

<div class="caption">Behavior recognition shown across multiple camera views.</div>
