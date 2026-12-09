---
feature: 5
hero_image: /assets/img/exhaust-header-2-dark.jpg
kicker: Formula SAE / Exhaust
title: "Tuning a 4-2-1 Exhaust with 1D Simulation"
categories: [Formula SAE]
tags: [FSAE, Exhaust, WAVE, CBR600RR]
image: /assets/img/exhaust-header-2.jpg
summary: "Choosing primary and secondary lengths for our 4-2-1 Tri-Y header with WAVE sweeps, checking them with wave-tuning hand calcs, and going back to retest after a faculty review."
---

The exhaust uses a 4-2-1 Tri-Y header with 1.5 in primaries, 1.75 in secondaries and a 2.0 in collector. Cylinders 1 and 4 pair up, as do 2 and 3. That spaces the exhaust pulses evenly in each secondary, which helps scavenging.

## Picking lengths

I ran WAVE sweeps of primary length (20 to 36 in) and secondary length and picked the setup with the most area under the power curve from 8,000 to 12,000 rpm. The restrictor sets that band, so there's no point tuning for anything above it.

{% include figure.html src="/assets/img/exhaust-sweep.jpg" size="medium" caption="Power curves for exhaust primary lengths from 20 to 36 in (cylinders 1 and 4)." %}

Before trusting any simulation result I checked it against a wave-tuning hand calculation for primary length, L = a&theta;/(12N). If a gain only showed up in a single rpm bin, I treated it as a likely model artifact instead of a real improvement.

## Getting it wrong, then fixing it

Our first design landed at about 30 in primaries and 8 in secondaries. When Dr. Woods reviewed it, he pointed out that it was tuned too far toward low-end torque and recommended shorter primaries. We went back and are retesting instead of defending the first answer.

## Packaging and noise

- **Material:** TIG-welded stainless steel, mainly because it's easy to manufacture. JMD Tubes is our tube supplier.
- **Routing:** the exhaust runs forward on the right side, since the chain and differential own the left. Running it forward also moves the noise test point away from the loud rear of the car and gives room for more bends, which cuts noise.
- **Muffler:** sized for the 110 dBC limit, to be verified on the stand. If idle noise is a problem we have room for a quarter-wave resonator.

{% include figure.html src="/assets/img/exhaust-header.jpg" size="medium" caption="Header routing." %}
