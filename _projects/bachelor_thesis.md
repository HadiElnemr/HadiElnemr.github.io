---
layout: page
title: Bachelor Thesis
description: Lane-level Map Matching Algorithm for Model-scale Vehicles
img: /assets/img/lanelevelmm.png
importance: 3
category: Research and Theses
---

<!--- <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/mctr_project/robot.png' | relative_url }}" alt="" title="example image"/>
<div class="caption">
   Our robot, "HAD"
</div> -->

<!-- <iframe src="https://www.linkedin.com/embed/feed/update/urn:li:ugcPost:6972286553670746113" height="762" width="504" frameborder="0" allowfullscreen="true" title="Embedded post" scrolling="no" ></iframe> -->

My bachelor thesis was titled _Lane-level Map Matching Algorithm for Model-scale Vehicles_. I did it in 2022 at the <a href='https://cpm.embedded.rwth-aachen.de/'>CPM Lab</a> at <a href='https://www.rwth-aachen.de/'>RWTH Aachen University</a>, Germany.

The full thesis is available <a href="{{ '/assets/pdf/Bachelor_Thesis_Elnemr.pdf' | relative_url }}">here (PDF)</a>.

<!-- prettier-ignore-start -->

The **exposé** for my topic is here:
<object data="{{ '/assets/pdf/Expose_Elnemr.pdf' | relative_url }}" type="application/pdf" width="100%" height="600px">
    <p>This browser does not support PDFs. Please download the PDF to view it: <a href="{{ '/assets/pdf/Expose_Elnemr.pdf' | relative_url }}">Download PDF</a>.</p>
</object>

<!-- prettier-ignore-end -->

<!-- <a href='https://embedded.rwth-aachen.de/doku.php?id=en:lehrstuhl:mitarbeiter:alrifaee'> -->
<!-- https://embedded.rwth-aachen.de/doku.php?id=en:lehrstuhl:mitarbeiter:schaefer -->

This opportunity was provided by <a href='https://www.unibw.de/cas/team/bassam-alrifaee'>Dr.-Ing. Bassam Alrifaee</a> (now Univ.-Prof. Dr.-Ing.). My work was supervised by <a href='https://www.embedded.rwth-aachen.de/cms/embedded/der-lehrstuhl/mitarbeiteruebersicht/~bfleef/simon-schaefer/?allou=1'>Simon Schäfer M.Sc.</a> and was done in the <a href='https://www.embedded.rwth-aachen.de/cms/embedded/forschung/~bflcvi/cyber-physical-mobility/?lidx=1'>Cyber-Physical Mobility Group</a>.

<!-- https://embedded.rwth-aachen.de/doku.php?id=en:forschung:mobility -->

The map matching problem arises in the field of autonomous vehicles, where the position of a vehicle is obtained using GNSS sensors on the vehicle.
Like the data of many other sensors, GNSS data contains errors, which come from the way satellites are used to locate a moving vehicle.
Matching a moving vehicle to an HD map using this distorted GNSS data is a well-known challenge.
Many algorithms were implemented and tested to address this specific problem.

An approach using a Hidden Markov Model was implemented and tested by <a href='https://dl.acm.org/doi/abs/10.1145/1653771.1653818'>Newson and Krumm, 2009</a>. It was successful and paved the way for many later papers on this problem.

The work by Newson and Krumm is considered to be _road-level_ map matching.

In this thesis, the objective is to extend the Hidden Markov Model approach to support _lane-level_ map matching, using GNSS data and data acquired by the vehicle itself, such as the heading and yaw rate.

<iframe src="https://www.linkedin.com/embed/feed/update/urn:li:share:6972286552882225152" allowfullscreen="" title="Embedded post" width="504" height="1102" frameborder="0"></iframe>
