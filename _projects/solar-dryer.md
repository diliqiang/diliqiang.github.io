---
layout: project
title: Convective solar dryer
description: Drying mangoes and other food with solar heat in Haiti
category: Thermal design
importance: 4
goal: Give rural families and small businesses in Haiti a clean way to dry food without burning wood or charcoal.
work: Bachelor's team project (class of 2015–2020, report completed in 2022) with James Christopher Forestal and Jean-Elie Remy at the Faculté des Sciences, Université d'État d'Haïti, supervised by Jean Robert Altidor, engineer at the Bureau des Mines et de l'Énergie (BME). We designed an indirect solar dryer with forced convection, and I was responsible for the thermal design.
status: Completed design study
topics: Renewable energy, thermal design
figures:
- image: /assets/img/projects/solar-dryer-figure-23.png
  caption: 'Figure 23 of our report (original, in French): section view of the whole system, with the solar collector on the left and the drying cabinet on the right.'
- image: /assets/img/projects/solar-dryer-figure-24.png
  caption: 'Figure 24 of our report (original, in French): the energy balance around the drying cabinet, with the product (P), the air (A) and the heat losses (Qp).'
---

## Why it matters

In remote parts of Haiti, food is often dried on the ground, on mats, on flat rocks or on roofs. This costs nothing, but dust, animals and microorganisms spoil the food, and it often dries too much or too little.

The Bureau des Mines et de l'Énergie (BME) encouraged the faculty to look for alternatives to cutting wood for heat. Our project was part of that effort.

## How it works

1. **Solar collector:** the sun heats outside air behind a plexiglass cover.
2. **Drying cabinet:** blowers push the warm air over 10 trays, away from dust and direct sun. An electric heater can help when there is not enough sun.
3. **Heat recovery:** the used air passes through a coil in a water tank, and the warm water is used to prepare the food before drying.
4. **Solar electricity:** a panel and a battery run the blowers day and night, so the dryer works where there is no grid.

## Design steps and results

| Step | Result |
| --- | --- |
| Load per cycle | 30 kg of fresh mangoes |
| Moisture content | from 85% to 12% |
| Water to remove | about 25 kg |
| Drying air | 25 °C outside, heated to 50 °C |
| Air flow needed | 0.034 kg/s, about 114 m³/h |
| Thermal power, with 20% added for losses | about 1 kW (corrected from 2 kW in the report) |
| Solar collector | 3.6 m² (3.4 m² with the corrected calculation), facing south, tilted 30° |
| Drying time | 24 hours, 8 hours a day over 3 sunny days |
| Warm water recovered | about 150 L a day |
| Electrical system | four blowers (39 W in total), 190 W solar panel, 12 V 200 Ah battery |
| Estimated cost of one unit | about US$1,000 at March 2022 prices |

These are calculated design values, not measurements. I explain the calculation and the corrections in [How I sized a solar dryer for 30 kg of mangoes]({{ '/blog/2026/how-i-sized-a-solar-dryer/' | relative_url }}).

## What the study covered

- Solar radiation, and how air dries food
- The main types of solar dryer, compared with each other
- A field visit to workshops in Camp-Perrin, Haiti, where mangoes are dried for export
- Design and sizing of the collector, cabinet, heat recovery and electrical system
- Operation, maintenance, cost and environmental impact
