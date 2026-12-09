---
title: Wet-sump oil pan and slosh CFD
group: featured
order: 2
team: Rice Racing FSAE
when: Fall 2026
result: "I designed a baffled wet-sump pan and simulated oil slosh over a lap segment in Fluent. Hard braking left the pickup uncovered for 0.32 s, so the next version gets a lid on the baffle box."
role: Designed the pan in SolidWorks and set up and ran the Fluent slosh simulation.
team_size: Rice Racing powertrain group
tools: SolidWorks, ANSYS Fluent (VOF, transient)
status: Second revision in progress
image: /assets/img/oil-pan-cad-white.jpg
alt: SolidWorks model of the oil pan with a baffle box around the pickup
---

## The problem

Early on we decided to keep the engine wet sump instead of converting to dry sump. That keeps the car simpler, but it only works if the pan keeps oil at the pickup through hard braking, cornering and acceleration. If the pickup sucks air for even a fraction of a second, you can lose a bearing.

## What I did

I designed a new pan in SolidWorks with a baffle box around the pickup. The box has one-way trap doors so oil can flow in but can't easily slosh back out, and oil draining back from the crankcase runs toward the pickup.

To find out whether it actually worked, I set up a transient volume-of-fluid model in ANSYS Fluent and ran it on the machines in Rice's computation lab. The load case is a 5 second slice of a lap:

| Case | Value |
|---|---|
| Braking | 1.2 g |
| Cornering | 1.5 g |
| Acceleration | 0.7 g |
| Oil in pan | 1.6 L |

{% include figure.html src="/assets/img/oil-pan-slosh.jpg" size="sm" light=true caption="Oil free surface partway through the run." %}

## Results

Hard braking throws oil over the 11 mm wall of the box. The box goes from 81% full down to 29%, and the pickup is uncovered for 0.32 seconds. That's too long.

{% include figure.html src="/assets/img/oil-pan-poster.jpg" size="md" light=true caption="Box fill fraction and pickup exposure over the run." %}

## What's next

The next version puts a lid on the baffle box, with a target of zero time uncovered. The simulation is already set up, so I can test that change directly instead of guessing.
