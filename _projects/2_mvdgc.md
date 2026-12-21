---
layout: page
title: "MVDGC: Joint 3D and 2D Multi-view Pedestrian Detection via Dual Geometric Constraints"
description: Each pedestrian is modeled as a 3D cylinder linked to every camera view, for joint 3D and 2D detection and tracking (TMLR 2026).
img: assets/img/projects/mvdgc_overview.png
importance: 2
related_publications: false
---

<style>
  .post h2 { margin-top: 3rem; margin-bottom: 1rem; }
  .mvdgc-figure { max-width: 560px; margin: 0 auto; }
  .video-wrap { position: relative; width: 100%; padding-top: 56.25%; border-radius: 0.5rem; overflow: hidden; margin-bottom: 1.5rem; }
  .video-wrap iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
  .mvdgc-table { width: 100%; text-align: center; font-size: 0.95rem; }
  .mvdgc-table th, .mvdgc-table td { padding: 0.35rem 0.5rem; }
  .mvdgc-table td:first-child, .mvdgc-table th:first-child { text-align: left; }
</style>

<p>
  <a class="btn btn-sm z-depth-0" role="button" href="https://openreview.net/forum?id=40cVQX5Mxc">Paper (OpenReview)</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://arxiv.org/abs/2607.00273">arXiv</a>
  <a class="btn btn-sm z-depth-0" role="button" href="https://github.com/UARK-AICV/MVDGC">Code</a>
</p>

**MVDGC** jointly detects pedestrians on the bird's-eye-view (BEV) ground plane and as 2D boxes in every camera view, using a small set of 3D cylindrical queries. Because each cylinder is tied to every camera through geometry, identities tracked in BEV carry straight back into each image.

<div class="mvdgc-figure">
{% include figure.liquid loading="eager" path="assets/img/projects/mvdgc_overview.png" title="MVDGC overview" class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

<div class="caption">
  MVDGC in three steps: initialize 3D cylindrical queries across the BEV, project each into all camera views to gather features, then refine the cylinder's position and shape. The result is joint 3D-BEV and 2D image-view detection and tracking.
</div>

## The problem

Most multi-view detectors project image features onto a dense BEV map. Perspective projection distorts those features, and a dense heatmap adds quantization error, which hurts localization in crowds. Methods that detect in each image first and match afterwards struggle under occlusion. And BEV-only methods cannot pass their track IDs back to the camera views.

## The approach

- **3D cylindrical queries.** Each pedestrian hypothesis is a vertical cylinder with a ground point, height and radius. Its projection into a camera is a 2D box, so the 2D boxes weakly supervise the cylinder's shape.
- **Multi-view feature sampling.** Each cylinder is projected into all cameras with the calibration matrices, and features are sampled with deformable cross-attention.
- **Intra- and inter-view interaction.** Queries attend to each other within a view, then across views for the same pedestrian.
- **Adaptive multi-view fusion.** Per-query weights decide how much each camera contributes, and the fused feature refines the cylinder.
- **Dual geometric constraints.** Training supervises both the BEV position and the projected 2D boxes, so the two outputs stay consistent.

## Results

State-of-the-art detection and tracking on WildTrack and MultiViewX, among methods that use the same inputs.

<table class="mvdgc-table table table-sm">
  <thead>
    <tr><th>Dataset</th><th>MODA</th><th>MODP</th><th>Precision</th><th>Recall</th><th>MOTA</th><th>IDF1</th></tr>
  </thead>
  <tbody>
    <tr><td>WildTrack</td><td>94.2</td><td>83.8</td><td>97.4</td><td>96.9</td><td>92.1</td><td>95.8</td></tr>
    <tr><td>MultiViewX</td><td>95.7</td><td>93.0</td><td>98.8</td><td>96.9</td><td>92.1</td><td>84.1</td></tr>
  </tbody>
</table>

<div class="caption">BEV detection (MODA, MODP, precision, recall) and BEV tracking (MOTA, IDF1).</div>

In the camera views, carrying BEV identities back to each image raises MOTA on WildTrack from 30.8 to 72.9 compared with MeMOTR. On the GMVD benchmark, which tests on 10 unseen scenes, MVDGC reaches the highest MODP (79.6) and precision (93.0).

## Qualitative results

**WildTrack**

<div class="video-wrap z-depth-1">
  <iframe src="https://www.youtube-nocookie.com/embed/4o12srhnOMw" title="MVDGC qualitative results on WildTrack" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
</div>

**MultiViewX**

<div class="video-wrap z-depth-1">
  <iframe src="https://www.youtube-nocookie.com/embed/8ZTqTjagQh8" title="MVDGC qualitative results on MultiViewX" loading="lazy" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; fullscreen" allowfullscreen></iframe>
</div>

## Citation

{% raw %}
```bibtex
@article{phan2026mvdgc,
  title   = {{MVDGC}: Joint 3D and 2D Multi-view Pedestrian Detection via Dual Geometric Constraints},
  author  = {Phan, Thinh and Vo, Hao and Vo, Khoa and Ngo, Thanh and Pham, Cuong and Le, Ngan},
  journal = {Transactions on Machine Learning Research},
  year    = {2026}
}
```
{% endraw %}
