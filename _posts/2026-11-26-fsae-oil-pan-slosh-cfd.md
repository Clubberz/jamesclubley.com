---
feature: 3
hero_image: /assets/img/oil-pan-cad-dark.jpg
kicker: Formula SAE / Lubrication
title: "Designing a Wet-Sump Oil Pan and Simulating Oil Slosh"
categories: [Formula SAE]
tags: [FSAE, Oil Pan, ANSYS Fluent, CFD, SolidWorks]
image: /assets/img/oil-pan-cad.jpg
summary: "A new wet-sump oil pan with trap-door baffles, and transient Fluent simulations of oil slosh over a 5 second lap segment to find where the pickup gets uncovered."
---

We decided early to stay wet sump rather than go dry sump. That only works if the pan keeps oil at the pickup through hard braking, cornering and acceleration, so I designed a new pan and built a simulation to test it.

## The design

The pan uses a baffle box around the pickup with one-way trap doors. Oil can flow into the box but can't easily slosh back out. Oil returning from the crankcase drains toward the pickup.

## Slosh simulation

To check it, I set up a transient volume-of-fluid simulation in ANSYS Fluent and ran it on the machines in Rice's computation lab. The load case is a 5 second lap segment with 1.2 g braking, 1.5 g cornering and 0.7 g acceleration, with 1.6 L of oil in the pan.

<div class="figure-row">
{% include figure.html src="/assets/img/oil-pan-slosh.jpg" caption="Oil free surface during the run." %}
{% include figure.html src="/assets/img/oil-pan-poster.jpg" caption="Slosh results, including fill fraction of the box and pickup exposure over time." %}
</div>

## What it showed

Hard braking pushes oil over the 11 mm wall of the box. The box goes from 81% full down to 29% full, and the pickup is uncovered for 0.32 seconds. That's long enough to matter.

The next version is a lidded box, with a target of zero time uncovered. Having the simulation set up means I can test that change directly instead of guessing.
