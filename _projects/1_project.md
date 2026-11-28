---
layout: page
title: 3D Thermochemical Convection of the Martian Mantle
description: Multicomponent melting and crustal evolution in early Mars with CITCOMS-MELT
img: assets/img/mars_convection.jpg
importance: 1
category: research
---

The Martian crustal dichotomy and mantle evolution are shaped by thermochemical convection and early magma-ocean solidification. I extend the CITCOMS-MELT finite-element framework to simulate 3D thermochemical convection in Mars with three compositional components (dunite, basalt, and K-Na-basalt), modifying five core C routines of the code.

On top of the convection solver, I developed a pressure-dependent, multicomponent melting parameterization constrained by experimental solidus data through nonlinear optimization. It includes latent heat, solid-liquid partitioning, and composition-dependent melting temperatures.

To keep the composition field accurate over long simulation times, I implemented high-order compositional advection with mass-conserving corrections, which reduces numerical diffusion and suppresses spurious oscillations. Benchmarks of mantle convection are reproduced, and MPI-based parallel simulations probe how mantle compressibility and adiabatic temperature gradients affect Martian buoyancy and melting.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mars_convection.jpg" title="Simulation snapshot" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Add your simulation snapshot or model schematic here (upload as assets/img/mars_convection.jpg).
</div>
