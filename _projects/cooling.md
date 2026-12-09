---
title: Radiator sizing with an ε-NTU sweep
group: fsae
order: 10
team: Rice Racing FSAE
when: Fall 2026
result: "Sized a single sidepod radiator for a 21.8 kW heat load. The core needs a UA of at least 675 W/K at 0.67 kg/s of air."
role: Did the energy balance and wrote the MATLAB model.
team_size: Rice Racing powertrain group
tools: MATLAB, hand calcs
status: Hardware chosen. Stand testing next.
image: /assets/img/cooling-sweep.jpg
thumb_light: true
alt: Heat rejected vs. air mass flow plot
---

## The problem

We needed to know how big the radiator had to be before buying one, and whether one radiator would do or we'd need two.

## What I did

**Heat load.** On a hot day at endurance throttle, assuming about 30% of the fuel energy goes into the coolant, the engine needs to reject about 22 kW (21.8 kW in the model). That lines up with what other teams running this engine report.

**Core sizing.** I wrote an ε-NTU model in MATLAB for a crossflow core with both fluids unmixed, 95 °C water, 40 °C air and 40 L/min of coolant, then swept air mass flow through the core for a few values of UA.

{% include figure.html src="/assets/img/cooling-sweep.jpg" light=true caption="Heat rejected vs. air mass flow for UA of 600, 675 and 750 W/K." %}

## Results

- The core needs **UA ≥ 675 W/K at 0.67 kg/s of air**. The air side is the limit.
- With just the fan and the car stopped, it only rejects about 15 kW. That's worth knowing for long waits in the queue.
- We went with **one sidepod radiator** and a 9 in SPAL puller fan, running plain water. One radiator means fewer joints and fewer places to leak, and sidepod ducting pushes more air through the core.

## What's next

On the engine stand we'll measure radiator inlet and outlet temperatures and coolant flow, which gives the heat actually rejected, and compare it to the model.
