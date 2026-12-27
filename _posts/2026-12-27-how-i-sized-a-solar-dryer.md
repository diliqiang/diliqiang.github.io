---
layout: post
title: How I sized a solar dryer for 30 kg of mangoes
description: How much water, air, heat and sunlight it takes to dry 30 kg of mangoes, and two mistakes I found when I checked our design again.
topic: Renewable energy
---

To dry 30 kg of fresh mangoes in three sunny days, a dryer needs about 1 kW of heat and a solar collector of about 3.4 m². This article shows how to get there, step by step.

The example comes from my bachelor's project at the Faculté des Sciences, Université d'État d'Haïti. I worked with James Christopher Forestal and Jean-Elie Remy, and Jean Robert Altidor supervised us. I was responsible for the thermal design.

For this article I checked our calculation again. I found two mistakes, and I explain both below.

## The problem

In remote parts of Haiti, food is often dried on the ground, on mats or on roofs. It costs nothing, but dust, animals and microorganisms spoil the food.

Our dryer keeps the food in a closed cabinet. The sun heats air in a flat collector, and small fans push that air over 10 trays of sliced mango. The [project page]({{ '/projects/solar-dryer/' | relative_url }}) describes the whole system.

<figure>
  <img src="{{ '/assets/img/projects/solar-dryer-figure-23.png' | relative_url }}" alt="Figure 23 of our report (original, in French): section view of the whole system, with the solar collector on the left and the drying cabinet on the right." style="max-width: 100%; height: auto">
  <figcaption>Figure 23 of our report (original, in French): section view of the whole system, with the solar collector on the left and the drying cabinet on the right.</figcaption>
</figure>

We started from these values:

| Input | Value |
| --- | --- |
| Fresh mangoes | 30 kg |
| Water content at the start | 85% |
| Water content at the end | 12% |
| Outside air | 25 °C, 60% relative humidity |
| Air entering the cabinet | 50 °C |
| Air leaving the cabinet | 29 °C, 80% relative humidity |
| Drying time | 24 hours of sun (3 days × 8 hours) |

## Step 1: How much water must leave?

The dry part of the mango does not change, so the water to remove is:

Water = 30 kg × (0.85 − 0.12) / (1 − 0.12) = **24.9 kg**, or about 25 kg.

Most of a fresh mango is water: 30 kg of fruit becomes about 5 kg of dried mango.

## Step 2: How much air is needed?

Warm air carries the water away. A psychrometric chart shows how much water the air holds at each point:

- Air entering the cabinet holds 12 g of water per kg of dry air.
- Air leaving the cabinet holds 20.5 g per kg.

Each kilogram of air therefore removes 8.5 g of water.

Air = 25,000 g / 8.5 g per kg = **2,941 kg of air**

Over 24 hours of drying, this is 0.034 kg/s, or about 114 m³/h at 50 °C.

## Step 3: How much heat is needed?

<figure>
  <img src="{{ '/assets/img/projects/solar-dryer-figure-24.png' | relative_url }}" alt="Figure 24 of our report (original, in French): the energy balance around the drying cabinet, with the product (P), the air (A) and the heat losses (Qp)." style="max-width: 100%; height: auto">
  <figcaption>Figure 24 of our report (original, in French): the energy balance around the drying cabinet, with the product (P), the air (A) and the heat losses (Qp).</figcaption>
</figure>

The collector must heat this air from 25 °C to 50 °C. On the chart, the energy in the air (its enthalpy) rises from 55.5 to 81.5 kJ per kg.

Heat = 0.034 kg/s × (81.5 − 55.5) kJ/kg = **0.89 kW**

We added 20% for heat lost through the walls, which gives **1.06 kW**.

## Step 4: How big is the collector?

We used an average of 625 W/m² of sunlight over the 8 hours. We also assumed that the collector turns 50% of that light into useful heat.

Area = 1,062 W / (625 W/m² × 0.50) = **3.4 m²**

Efficiency matters a lot here. At 60% the collector would need 2.8 m², and at 40% it would need 4.2 m².

## Two mistakes in our first calculation

Our report gave 3.6 m², which is close to 3.4 m². But that was partly luck, because two mistakes almost cancelled each other.

1. **We counted some heat twice.** We added 0.67 kW to evaporate the water. But the hot air already supplies that heat: this is why it cools from 50 °C to 29 °C in the cabinet. With the fan airflow we used, our total was 2.07 kW instead of 1.06 kW.
2. **We left out the collector efficiency.** We assumed 50% in the text, but the area formula only included the 92% of light that passes through the plexiglass cover.

| Calculation | Heat needed | Collector area |
| --- | --- | --- |
| Our report | 2.07 kW | 3.6 m² |
| Only the efficiency corrected | 2.07 kW | 6.6 m² |
| Both mistakes corrected | 1.06 kW | 3.4 m² |

Correcting only the efficiency would give a collector almost twice as big as needed.

## A quick check

Evaporating 25 kg of water takes about 16.5 kWh. Over three days, 3.6 m² of collector receives about 54 kWh of sunlight. The dryer would therefore use about 31% of the sunlight to evaporate water, which is possible with a 50% efficient collector.

## What this calculation does not show

- These are design values. They are not measurements from a working dryer.
- Fruit dries more slowly near the end, so the air then leaves with less water. Real drying could need more air or more time.
- Cloudy days need a backup. Our design included an electric heater.

## What I learned

- Follow the energy. If the air cools while the water evaporates, that heat is already counted.
- Use every assumption you write down. An efficiency that is not in the formula changes nothing.
- A result that looks right can still hide mistakes, so check it in a second way.

## Reference

J. C. Forestal, J. R. Diligent and J.-E. Remy, _Conception d'un séchoir solaire destiné au séchage de mangues_, bachelor's project report, Faculté des Sciences, Université d'État d'Haïti, 2022.
