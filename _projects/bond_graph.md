---
layout: page
title: Bond Graph Projects
description: Exoskeleton actuator and kinetic wire modelling (Bond Graph course)
img: /assets/img/bond_graph/exoskeleton/full_bond_graph.png
importance: 4
# github: https://github.com/HadiElnemr/
category: Course Projects
---

<!-- <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/sensors_course/hardware.jpg' | relative_url }}" alt="" title="example image"/>
<div class="caption">
   Hardware Assembly
</div> -->

<!-- <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/sensors_course/team.jpg' | relative_url }}" alt="" title="example image"/>
<div class="caption">
   The Team: David Michael, Hadi Elnemr, Ahmed Fathy, Mohammed Ashraf, Ahmed Shaban. (Left to right)
</div> -->

## Exploring Actuators Modelling for Human-Machine Interactions using Bond Graphs

The development of innovative actuators has opened up exciting possibilities in robotics and wearable technology. I did two projects in this course, on two types of actuators: pressure-sensed actuators and kinetic wires. Pressure-sensed actuators offer precise control over motion, with potential applications in wearable exoskeletons. Kinetic wires enable complex movements without plastic deformation, making them ideal for various applications. This study aims to model and investigate both types, exploring their potential to enhance human-machine interactions, including wearable technology, industrial automation, and prosthetics.

_The first actuator had already been modelled in an existing paper (<a href='https://doi.org/10.1109/CEEC.2018.8674199'>Barjuei et al., 2018</a>), so that project was an exercise in using the bond graph technique on a complex system. The second project proposes a model of its own._

# Project 1: Pressure-sensed actuator for a wearable exoskeleton

**Modelling**

<div align="center">
    <img src="/assets/img/bond_graph/exoskeleton/soft_tissue.png" alt="Alt text" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Soft Tissue
</div>

<div align="center">
    <img src="/assets/img/bond_graph/exoskeleton/Lumped_model.png" alt="Alt text" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Lumped model
</div>

<div align="center">
    <img src="/assets/img/bond_graph/exoskeleton/full_bond_graph.png" alt="Alt text" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Full bond graph
</div>

<div align="center">
    <img src="/assets/img/bond_graph/exoskeleton/20_sim_interface.png" alt="Alt text" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   20-Sim interface
</div>

<div align="center">
    <img src="/assets/img/bond_graph/exoskeleton/updated_bond_graph.png" alt="Alt text" class="img-fluid rounded z-depth-1" />
</div>

<div class="caption">
   Updated Bond Graph
</div>

# Project 2: Kinetic wire modelling

Kinetic wires are plain metal wires bent into spring-like shapes at chosen locations, so that they can undergo large motions without being plastically deformed. Their design and fabrication is studied by <a href='https://doi.org/10.1145/3272127.3275089'>Xu et al., 2018</a>. I found little work on modelling their dynamics, so this project proposes a bond graph model of a kinetic wire.

**Modelling**

The wire is treated as a cantilever beam and modelled with finite elements based on the Rayleigh beam model. Each element relates the forces and moments at its two ends to the displacements and rotations there through a stiffness matrix that depends on the flexural rigidity _EI_ and the element length _l_.

<div align="center">
    <img src="{{ '/assets/img/bond_graph/kinetic_wire/beam_element.png' | relative_url }}" alt="A beam element with a force, a moment, a displacement and a rotation at each end" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Forces and displacements acting on a beam element
</div>

The wire, taken as galvanised steel with a diameter of 3 mm, is divided into three elements of 0.2 m each, clamped at one end.

<div align="center">
    <img src="{{ '/assets/img/bond_graph/kinetic_wire/finite_elements.png' | relative_url }}" alt="A cantilever beam clamped to a wall and divided into three equal elements" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Beam model with finite elements
</div>

**Bond graph**

In the bond graph, each node of the lumped model has a translational mass and a rotary inertia, and the stiffness matrix of each element is represented by a C-field element with four ports. The clamped end is modelled with zero flow sources, and an effort source acts on the free end. The model was built in 20-sim and has neither differentially causalled elements nor algebraic loops.

<div align="center">
    <img src="{{ '/assets/img/bond_graph/kinetic_wire/bond_graph.png' | relative_url }}" alt="Bond graph with three four-port C-field elements linking the translational and rotational 1-junctions of four nodes" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Bond graph model of the lumped kinetic wire
</div>

**Hardware**

To try out the concept, I bought galvanised steel wires with diameters of 2 mm and 3 mm and bent them into shapes that lower the stiffness of the wire and allow motion without plastic deformation.

<div align="center">
    <img src="{{ '/assets/img/bond_graph/kinetic_wire/hardware_wires.jpg' | relative_url }}" alt="Seven steel wires bent into coils, waves and loops" class="img-fluid rounded z-depth-1" />
</div>
<div class="caption">
   Kinetic wires of diameters 3 mm and 2 mm formed into different shapes
</div>

The project stopped at the model and the hardware samples; it did not include simulation results or a comparison with measurements.

Both projects were part of the 10th semester Bond Graph course by Assoc. Prof. Dr. Amir R. Ali.
