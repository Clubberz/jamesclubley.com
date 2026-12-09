---
feature: 1
hero_image: /assets/img/diff-mounts-dark.jpg
kicker: Rice Racing Formula SAE
title: "Rice Racing Powertrain: How the Whole System Fits Together"
categories: [Formula SAE]
tags: [FSAE, CBR600RR, Powertrain, SolidWorks, WAVE]
image: /assets/img/powertrain-overview.jpg
show_image: false
thumb_fit: contain
sticky: true
summary: "An overview of the powertrain I lead on Rice Racing's Formula SAE car: a Honda CBR600RR on gasoline breathing through a 20 mm restrictor, with a custom intake, 4-2-1 exhaust, wet-sump oil pan, external-pump fuel system, single sidepod radiator and a chain-driven Taylor Race differential."
---

I lead the powertrain group on Rice Racing's Formula SAE car. This post is the map for everything else on the site: what's in the package, why each piece looks the way it does, and where to read more.

{% include figure.html src="/assets/img/powertrain-overview.jpg" caption="The powertrain package as it sits in the car." %}

## The engine and the restrictor

The car runs a Honda CBR600RR inline four on gasoline with its integrated gearbox. Like every FSAE car, all of the intake air has to pass through a single 20 mm restrictor. That one rule drives almost every powertrain decision we make. The throat chokes at Mach 1, which caps airflow at roughly 0.07 kg/s, and the engine hits that limit at about 12,000 rpm. So instead of chasing peak power, we tune for area under the curve in the 8,000 to 12,000 rpm band where the car actually lives.

The engine runs a MoTeC M130 ECU. The first fire-up is planned on a minimal rig: stock throttle bodies and primary fuel rail, an external fuel pump, a modified stock harness and no airbox, so we can prove out the basics before the custom parts go on.

## The subsystems

| System | What we're running | Write-up |
|---|---|---|
| Intake | Custom plenum and runners, one injector per runner, set by WAVE sweeps then checked in Fluent | [Intake]({% post_url 2026-11-24-fsae-intake-restrictor-and-runners %}) |
| Exhaust | 4-2-1 Tri-Y header in TIG-welded stainless | [Exhaust]({% post_url 2026-11-20-fsae-exhaust-4-2-1-header %}) |
| Fuel | 7 L floor tank, HydraMat pickup, external pump, stock rail | [Fuel]({% post_url 2026-11-18-fsae-fuel-system %}) |
| Lubrication | New wet-sump pan with trap-door baffles | [Oil pan]({% post_url 2026-11-26-fsae-oil-pan-slosh-cfd %}) |
| Cooling | One sidepod radiator with a 9 in SPAL puller fan | [Cooling]({% post_url 2026-11-28-fsae-radiator-sizing %}) |
| Drivetrain | Taylor Race V3 differential, chain drive, turnbuckle tensioners | [Diff mounts]({% post_url 2026-11-23-fsae-differential-mounts-chain-tensioning %}) |

## The big calls

A few decisions shaped the whole package early on:

- **Stock engine internals.** Reliability over a few extra horsepower.
- **Gasoline over E85.** Simpler fuel system and less to go wrong.
- **Wet sump over dry sump.** Fewer parts, and a well-baffled pan can do the job.
- **Mechanical throttle.** A cable or rod throttle, not electronic throttle control.
- **Off-the-shelf drivetrain parts wherever possible.** They're already tested, so our design time goes into the parts that have to be custom.

{% include figure.html src="/assets/img/chassis-packaging.jpg" caption="Side view of the chassis with the engine and drivetrain packaged in." %}

How the team runs day to day, including the decisions log and design briefs, is in [Running the Powertrain Team]({% post_url 2026-10-15-running-the-powertrain-team %}).
