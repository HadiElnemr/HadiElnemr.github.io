---
layout: page
title: Master's Thesis
description: Improved Automated Generation of Tracking Bounds for First-Order Algorithms in Time-Varying Optimisation
img: /assets/img/master_thesis/periodic_objective_t0.png
importance: 1
category: Research and Theses
---

My master's thesis was titled _Improved Automated Generation of Tracking Bounds for First-Order Algorithms in Time-Varying Optimisation_. I wrote it at the <a href='https://www.ist.uni-stuttgart.de/'>Institute for Systems Theory and Automatic Control (IST)</a> at the <a href='https://www.uni-stuttgart.de/'>University of Stuttgart</a>, Germany, and submitted it in January 2026.

The thesis was examined by <a href='https://www.ist.uni-stuttgart.de/institute/team/Iannelli/'>Prof. Dr. Andrea Iannelli</a> and Prof. Dr. Marco Aiello, and supervised by <a href='https://www.ist.uni-stuttgart.de/institute/team/Jakob-00004/'>Fabian Jakob M.Sc.</a>

In time-varying optimisation, the objective function changes over time, so an algorithm has to track a moving minimiser instead of converging to a fixed one.
The thesis builds on the framework of <a href='https://arxiv.org/abs/2501.07461'>Jakob and Iannelli, 2025</a>, which automatically derives tracking bounds for first-order algorithms.
The framework models an algorithm as a linear parameter-varying (LPV) system in feedback with first-order oracles, and constructs provable bounds on the tracking error using integral quadratic constraints (IQCs).
It remained unclear how tight these bounds are in practice and whether they offer meaningful insights.

<img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/master_thesis/periodic_objective.png' | relative_url }}" alt="A periodic two-dimensional objective function shown at three time steps"/>
<div class="caption">
   The periodic two-dimensional objective function of the first case study at different time steps.
</div>

The framework yields an infinite family of bounds, each obtained by solving a semidefinite program (SDP).
The thesis extends it with a heuristic that chooses among these bounds to tighten the resulting tracking error certificate.
It also proposes a systematic approach for modelling multistep algorithms in the framework, and tests the framework on a range of algorithms, including their multistep versions.

The algorithms are compared in several case studies: a periodic two-dimensional problem, a time-varying quadratic program, a robotic manipulator tracking an elliptical path, and an online convex optimisation setting.
The results show that tightened tracking certificates can be achieved using this framework.

The full thesis is published in the University of Stuttgart's repository: <a href='https://doi.org/10.18419/opus-18098'>doi:10.18419/opus-18098</a>.
