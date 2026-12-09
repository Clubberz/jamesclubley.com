---
title: Boxster race car (senior design)
group: featured
order: 4
team: Rice Motorsports / Senior Design
when: 2026–2027
result: "My capstone team is turning a basket-case 2004 Porsche Boxster into a Collegiate Racing Series car. For more power we compared headers, forced induction and a standalone ECU, and chose headers: about +15 PS on average in our 1D model, with the engine internals left alone."
role: Lead for the Rice Motorsports prototype build
team_size: 8-person capstone team
tools: Realis WAVE, Autodesk Fusion, fabrication
status: Car runs and drives. Upgrades underway.
image: /assets/img/boxster-headers.jpg
thumb_light: true
alt: Header design for the Boxster's 2.7 flat six
---

## The problem

The car is a 2004 986 Boxster, a manual with the base 2.7 flat six. It came to us as a basket case. The goal is to race it in the CRS B-Series, an open class that shares the track with Spec ND Miatas, and later use it for driver training at Rice Motorsports. The rule we set ourselves: cheap changes that make it fast.

## What I did

**Got it running.** The engine already had its IMS bearing done and a new clutch, and it's back in the car. One early win: the replacement shifter linkage costs $650, so we made our own in-house for about 10% of that.

**Compared three ways to add power.** On the stock engine the car makes 228 PS and 260 Nm. We used a WAVE model of the 2.7 to compare options.

{% include figure.html src="/assets/img/boxster-options.jpg" light=true caption="The three power options from our design review." %}

| Option | Gain | Cost and risk | Decision |
|---|---|---|---|
| Headers | +18 PS at 6,300 rpm, +15 PS average (1D model) | Bolt-on, engine internals untouched | **Chosen** |
| Turbo or supercharger | Estimated +25 to +78 hp | About $6,000 plus an ECU and E85. Stock rods and Lokasil bores make it a reliability risk | Not pursued |
| Standalone ECU and E85 | About +9 hp on its own | About $4,250 for ECU and fuel system | Not now |

I'd also rather keep it naturally aspirated for the sound.

**Hardtop from a scan.** The Boxster is a convertible, and we want a hardtop. I'm designing it in Fusion from a chassis mesh, borrowing the roof shape from a scan of a Cayman, which shares the Boxster's body.

{% include figure.html src="/assets/img/cayman-mesh.jpg" caption="Fitting surfaces to the scanned body mesh in Fusion." %}

## What's next

Headers first. After that we're looking at an aero package built with 3D printing and composites, and we're pitching sponsors for an ECU, composites and metal.
