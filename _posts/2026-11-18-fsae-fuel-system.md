---
title: "Fuel System: Floor Tank, HydraMat and an External Pump"
categories: [Formula SAE]
tags: [FSAE, Fuel System, CBR600RR]
image: /assets/img/fuel-system.jpg
show_image: false
thumb_fit: contain
summary: "Laying out the fuel system for a floor-mounted wedge tank with no room for a surge tank: a Holley HydraMat pickup, external pump, regulator and the stock CBR600RR rail."
---

{% include figure.html src="/assets/img/fuel-system.jpg" caption="Fuel system layout." %}

The fuel tank is a wedge-shaped tank built into the chassis structure and mounted on the floor. That placement is good for center of gravity, but it leaves no vertical room below the tank for a gravity-fed surge tank. That one constraint shaped the rest of the system.

## Keeping the pump fed

Without a surge tank, the pickup has to stay wet in long corners and under hard braking. We're using a Holley HydraMat in the tank. It holds fuel by surface tension and feeds from any wet area, so the pump keeps getting fuel when the fuel sloshes to one side.

From the HydraMat, fuel goes to an external pump, then a filter, then a regulator at about 3 bar, then the stock CBR600RR fuel rail and four injectors. I wanted to keep the stock rail because it's proven and fits the engine.

## Sizing

- **Peak demand:** about 21 kg/h at the restrictor limit, from the WAVE fuel-flow map.
- **Pump target:** about 60 L/h, roughly twice the demand for margin.
- **Tank:** about 7 L usable, sized from fuel use calculations.

## Options we looked at

Earlier on we looked at a returnless, OEM-style in-tank pump in the GSS340 class. The fuel subteam also proposed a Walbro GSL394 external inline pump mounted above the tank with no return line. I flagged that layout for review. We settled on the external pump with the HydraMat pickup.
