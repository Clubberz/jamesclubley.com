---
title: Fuel system for a floor-mounted tank
group: fsae
order: 12
team: Rice Racing FSAE
when: Fall 2026
result: "Laid out a fuel system for a tank with no room under it for a surge tank: a HydraMat pickup, external pump and the stock CBR600RR rail."
role: Set the layout and sizing and reviewed the fuel subteam's proposals.
team_size: Fuel subteam within powertrain
tools: WAVE fuel-flow map, hand calcs, SolidWorks
status: Layout set
image: /assets/img/fuel-system.jpg
thumb_light: true
alt: Fuel system block diagram
---

## The problem

The fuel tank is a wedge built into the chassis and mounted on the floor. That's good for center of gravity, but there's no room below it for a gravity-fed surge tank, which is the usual way to keep a pump fed in long corners.

## What I did

Without a surge tank, the pickup itself has to stay wet. We're using a Holley HydraMat in the tank. It holds fuel by surface tension and feeds from anywhere it's wet, so the pump keeps getting fuel when everything sloshes to one side.

The layout runs from the tank and HydraMat to an external pump, a filter, a regulator at about 3 bar, then the stock CBR600RR rail and four injectors. I wanted to keep the stock rail since it's proven and fits the engine.

**Sizing**

- Peak demand is about 21 kg/h at the restrictor limit, from the WAVE fuel-flow map
- The pump target is about 60 L/h, roughly twice demand
- The tank holds about 7 L usable

Along the way we looked at an OEM-style returnless in-tank pump, and the fuel subteam proposed a Walbro GSL394 mounted above the tank with no return line. I flagged that layout for review, and we went with the external pump and HydraMat.
