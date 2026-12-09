---
title: 4-2-1 exhaust tuned with 1D simulation
group: featured
order: 3
team: Rice Racing FSAE
when: Fall 2026
result: "We picked a 4-2-1 Tri-Y header from WAVE length sweeps. A faculty review said the first design was tuned too far toward low-end torque, so we reopened it and are retesting with shorter primaries."
role: Led the exhaust design and reviewed the simulation runs and hand calcs.
team_size: Rice Racing powertrain group
tools: Realis WAVE, SolidWorks, hand calcs
status: Retesting primary length
image: /assets/img/exhaust-header-2.jpg
thumb_light: true
alt: Exhaust header and muffler model
---

## The problem

The exhaust needed to add power where the restrictor lets the engine make it (8,000 to 12,000 rpm), fit on the right side of the car (the chain and differential own the left), and stay under the 110 dBC noise limit.

## What I did

We settled on a 4-2-1 Tri-Y header with 1.5 in primaries, 1.75 in secondaries and a 2.0 in collector. Cylinders 1 and 4 share a secondary, and so do 2 and 3. That spaces the exhaust pulses evenly in each secondary, which helps scavenging.

We swept primary length from 20 to 36 in and secondary length in WAVE, and picked the setup with the most area under the curve in the target band.

{% include figure.html src="/assets/img/exhaust-sweep.jpg" size="md" light=true caption="Power curves for primary lengths from 20 to 36 in." %}

I didn't want to trust the simulation alone, so every winner got checked against a wave-tuning hand calc for primary length (L = aθ / 12N). If a gain only showed up at a single rpm point, I treated it as a model artifact rather than a real improvement.

Packaging choices:

- **TIG-welded stainless**, mainly because it's easy for us to build. JMD Tubes supplies the tube.
- **Routed forward on the right side.** That moves the noise test point away from the loud rear of the car and leaves room for more bends, which also cuts noise.
- **Muffler sized for 110 dBC**, with room for a quarter-wave resonator if idle noise is a problem.

## Results

Our first design came out at about 30 in primaries and 8 in secondaries. When Dr. Woods reviewed it, he pointed out it was tuned too far toward low-end torque and recommended shorter primaries. We went back to the sweeps instead of defending the first answer.

## What's next

Retest with shorter primaries, lock the lengths, then build and verify noise on the engine stand.
