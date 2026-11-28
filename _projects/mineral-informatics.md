---
layout: page
title: Mineral Informatics with Manifold Learning
description: Symmetry-aware descriptors and diffusion maps for 1,593 P-bearing minerals
img: assets/img/mineral_manifold.jpg
importance: 2
category: research
---

Mineral classification is naturally discrete: 230 space groups and 32 crystallographic point groups. I developed a 9-dimensional group-theoretic descriptor that maps these symmetry classes into a continuous vector space, preserving their intrinsic hierarchies.

Building on it, I constructed a four-level (L1-L4), 90-dimensional mineral representation framework covering crystallographic symmetry, structural geometry, atomic coordination, and polyhedral topology. Data for 1,593 P-bearing minerals were compiled from RRUFF and IMA resources, with redundant features screened by correlation and variance analysis.

Diffusion-based manifold learning and geodesic distance metrics applied to the curated feature matrices resolve nonlinear patterns in mineral similarity and structural relationships, offering a quantitative route to studying mineral evolution.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mineral_manifold.jpg" title="Manifold embedding" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Add your manifold-embedding figure here (upload as assets/img/mineral_manifold.jpg).
</div>
