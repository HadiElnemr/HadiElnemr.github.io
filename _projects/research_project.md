---
layout: page
title: Research Project
description: Implementation of a Data-Driven State-Feedback Controller for a Self-Stabilising Bicycle
img: /assets/img/research_project/minibike.jpg
importance: 2
category: Research and Theses
---

My research project (Forschungsarbeit) was titled _Implementation of a Data-Driven State-Feedback Controller for a Self-Stabilising Bicycle_. I did it at the <a href='https://www.ist.uni-stuttgart.de/'>Institute for Systems Theory and Automatic Control (IST)</a> at the <a href='https://www.uni-stuttgart.de/'>University of Stuttgart</a>, Germany, as part of my master's studies, and submitted it in May 2025.

The project was examined by <a href='https://www.ist.uni-stuttgart.de/institute/team/Iannelli/'>Prof. Dr.-Ing. Andrea Iannelli</a> and Jun.-Prof. Dr.-Ing. Florian Pfaff, and supervised by Yifan Xie M.Sc.

Riding a bicycle is a common activity for humans, but designing a controller that stabilises a bicycle autonomously is a significant engineering challenge.
Traditional model-based controllers, such as linear quadratic regulators (LQR) and model predictive control (MPC), require an accurate system model.
However, some parameters of a bicycle, such as the centre of gravity, are difficult to determine and may change with varying loads or additional passengers.

<img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/research_project/minibike.jpg' | relative_url }}" alt="The model-scale MiniBike with its control board, steering servo and drive motor"/>
<div class="caption">
   The MiniBike used in the experiments.
</div>

In this project, a data-driven state-feedback controller is implemented to stabilise an autonomous mini-bike by solving a semidefinite program (SDP).
The method does not identify the system model of the bicycle and designs the controller directly from noisy collected data.

Two models of the bicycle, with different fork angles, are used to test and assess the controller, and it is compared in simulation with an LQR controller and a data-driven min-max MPC controller.
Along with the simulations, experiments on a model-scale bicycle demonstrate successful stabilisation using noisy data generated based on the system dynamics.

The full report is available <a href="{{ '/assets/pdf/Research_Project_Elnemr.pdf' | relative_url }}">here (PDF)</a>.
