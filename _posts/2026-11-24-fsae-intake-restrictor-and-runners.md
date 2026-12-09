---
feature: 2
hero_image: /assets/img/intake-render-dark.jpg
hero_fit: tall
kicker: Formula SAE / Intake
title: "Designing an Intake Around a 20 mm Restrictor"
categories: [Formula SAE]
tags: [FSAE, Intake, WAVE, ANSYS Fluent, CFD, CBR600RR]
image: /assets/img/intake-render.jpg
summary: "How I set runner length and plenum volume for our CBR600RR intake with 1D WAVE sweeps, then used ANSYS Fluent to check flow through the restrictor, diffuser and plenum."
---

Every Formula SAE intake starts with the same constraint: all the air going into the engine has to pass through one 20 mm restrictor. Our intake design was about making the most of that hole.

## How much air can we actually get?

The first step was a hand calculation of choked flow through the throat. Once the flow at the throat reaches Mach 1 it can't go any faster, which caps mass flow at about 0.07 kg/s. Comparing that against the engine's air demand at different volumetric efficiencies shows the engine running into the choke limit around 12,000 rpm.

{% include figure.html src="/assets/img/restrictor-choke.jpg" size="medium" caption="Engine air demand vs. choked restrictor flow. The restrictor caps the engine at roughly 12,000 rpm, which set our 8,000 to 12,000 rpm target band." %}

That works out to a power ceiling of roughly 66 to 79 kW. Our WAVE model predicts 55 to 60 kW, so an 80 hp goal is realistic. It also told us not to chase peak power. The diffuser after the throat recovers pressure, so the throat chokes with the plenum at about 0.85 to 0.9 of ambient pressure instead of the 0.53 you'd get from an ideal nozzle. That's why the diffuser shape matters so much.

## Runner length and plenum volume in WAVE

I used Realis WAVE to sweep runner length and plenum volume, and scored each setup on area under the power curve between 8,000 and 12,000 rpm rather than on peak numbers.

{% include figure.html src="/assets/img/intake-runner-sweep.jpg" caption="WAVE sweep of intake runner length from 50 to 350 mm, brake power vs. engine speed." %}

Along the way I compared:

- 1x4 vs. 2x2 plenum layouts
- annular vs. plain cone diffusers
- bellmouth spacing inside the plenum

## Checking it in 3D

WAVE treats the plenum as a lumped volume, so it can't tell you whether one cylinder is getting starved or whether the diffuser is separating. For that I moved the geometry into ANSYS Fluent. WAVE pulse data at the runners became the boundary conditions for a transient 3D run.

{% include figure.html src="/assets/img/venturi.jpg" size="small" caption="Velocity through the restrictor and diffuser." %}

Getting the transient model to behave took real work. I spent a lot of time on residual convergence, step discontinuities in mass flow, and modeling valve motion. I'd originally planned to use VECTIS, but licensing limits pushed us to a WAVE plus Fluent toolchain, and that combination has worked well.

## Fuel injection

We're moving from the stock dual-stage injection to a single injector per runner, using the stock CBR600RR primary injectors (16450-MFJ-D01, Denso 1060). That meant designing injector bosses into the custom runners and placing them so the spray targets the valves.
