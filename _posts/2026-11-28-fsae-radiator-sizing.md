---
title: "Sizing a Single Sidepod Radiator with an ε-NTU Sweep"
categories: [Formula SAE]
tags: [FSAE, Cooling, MATLAB, Heat Transfer]
image: /assets/img/cooling-sweep.jpg
show_image: false
thumb_fit: contain
summary: "Estimating the heat load on our CBR600RR from an energy balance, then using a MATLAB ε-NTU sweep to size a single sidepod radiator and its fan."
---

## How much heat?

I started with an energy balance. On a hot day at endurance throttle, assuming about 30% of the fuel energy goes to the coolant, the engine needs to reject roughly 22 kW (21.8 kW in the model). That's in line with what other teams running this engine see.

## Sizing the core

With the heat load known, I wrote a MATLAB ε-NTU model of a crossflow core, with both fluids unmixed, 95 &deg;C water, 40 &deg;C air and 40 L/min coolant flow. Then I swept air mass flow through the core for a few values of UA.

{% include figure.html src="/assets/img/cooling-sweep.jpg" caption="Heat rejected vs. air mass flow through the core for UA of 600, 675 and 750 W/K." %}

The result: the core needs a UA of at least 675 W/K at 0.67 kg/s of air. The air side is the limiting side. With the fan alone and the car stopped, it only rejects about 15 kW, which is something to keep in mind for long waits in the queue.

## Why one radiator

We went with a single sidepod radiator and a 9 in SPAL puller fan, running plain water. One radiator means fewer joints and fewer places to leak or fail than a dual setup. Sidepod ducting pushes more air through the core and makes the radiator more effective. The radiator is angled to fit the sidepod, and there's a swirl pot to pull air out of the system.

## Testing

On the engine stand we'll measure radiator inlet and outlet temperatures and coolant flow. That gives the heat actually rejected, which we can compare directly to the model.
