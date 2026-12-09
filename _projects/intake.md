---
title: Intake design around a 20 mm restrictor
group: featured
order: 1
team: Rice Racing FSAE
when: 2025–2026
result: "The restrictor chokes our CBR600RR at about 12,000 rpm, so I tuned runner length and plenum volume for the 8,000 to 12,000 rpm band instead of peak power. The custom plenum flows about 20% more than the stock layout with the restrictor fitted."
role: Powertrain lead. I set up the 1D and CFD models and own the intake design.
team_size: Rice Racing powertrain group (10+ engineers)
tools: Realis WAVE, ANSYS Fluent, SolidWorks, hand calcs
status: Designed for the 2027 car. Engine fire-up comes first, on the stock intake.
image: /assets/img/intake-render.jpg
dark_image: true
alt: Intake assembly with air filter, restrictor, diffuser, plenum and runners
---

## The problem

Every Formula SAE car has to pull all of its intake air through a single 20 mm restrictor. Our car runs a Honda CBR600RR, and with the restrictor in place, airflow is what decides how much power we make. The intake had to get the most out of that hole without starving any one cylinder.

## What I did

**Found the limit first.** Before any simulation I worked out choked flow through the throat by hand. Once the air hits Mach 1 the mass flow can't go up, and for our throat that's roughly 0.07 kg/s. Plotting that against the engine's air demand showed the engine running into the wall at about 12,000 rpm.

{% include figure.html src="/assets/img/restrictor-choke.jpg" size="sm" light=true caption="Engine air demand vs. choked restrictor flow. Everything above about 12,000 rpm is off the table." %}

That puts a ceiling of roughly 66 to 79 kW on the engine. Our WAVE model predicts 55 to 60 kW, so an 80 hp target is realistic. It also meant chasing peak power was pointless. What matters is the area under the curve between 8,000 and 12,000 rpm.

The diffuser after the throat turned out to matter more than I expected. Because it recovers pressure, the throat chokes with the plenum at about 0.85 to 0.9 of ambient, not the 0.53 you'd get from a plain nozzle.

**Swept the geometry in WAVE.** I ran sweeps of runner length (50 to 350 mm) and plenum volume and scored each one on area under the power curve in the target band. I also compared 1x4 and 2x2 plenum layouts, annular and plain cone diffusers, and bellmouth spacing.

{% include figure.html src="/assets/img/intake-runner-sweep.jpg" light=true caption="WAVE sweep of runner length, brake power vs. engine speed." %}

**Checked it in 3D.** WAVE treats the plenum as one lumped volume, so it can't tell you if a cylinder is being starved or if the diffuser is separating. I took the WAVE pressure pulses at the runners and used them as boundary conditions for a transient Fluent model.

Getting that model to behave took a while. I worked through residuals that wouldn't converge, step jumps in mass flow and valve motion. I'd planned to use VECTIS for this, but licensing limits pushed us to WAVE plus Fluent, and that combination has worked well.

{% include figure.html src="/assets/img/venturi.jpg" size="xs" caption="Velocity through the restrictor and diffuser." %}

**Injection.** We're dropping the stock dual-stage injection for one injector per runner, using the stock CBR600RR primary injectors (Denso 1060). I placed the injector bosses in the new runners so the spray hits the valves.

## Results

- Runner length and plenum volume set from the sweeps, tuned for the band the car actually uses
- About 20% more flow than the stock layout with the restrictor, from the CFD and 1D work together
- Plenum designed to be 3D printed

## What's next

We're starting the engine on a minimal rig first, with stock throttle bodies and no airbox. Once it runs reliably on the MoTeC M130, the custom intake goes on.
