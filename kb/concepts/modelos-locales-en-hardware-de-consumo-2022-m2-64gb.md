---
id: modelos-locales-en-hardware-de-consumo-2022-m2-64gb
title: La clase de modelo de 58 GB es alcanzable en hardware de consumo (M2 2022,
  64 GB RAM)
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-10'
updated: '2026-12-10'
sources:
- deab8d07a90817e3
tags:
- local-llm
- hardware
- m2
- ram
base_confidence: 0.45
half_life_days: 180
last_reinforced: '2026-12-10'
provenance:
  scale: S
  query: null
links:
- to: datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b
  type: supports
- to: modelos-locales-limitan-a-la-clase-4b-en-equipos-chicos
  type: relates_to
---

## What it is
El hardware de referencia del post es un Mac M2 de 2022 con 64 GB de RAM y 1 TB de disco. Eso sitúa la clase de modelo de 58 GB dentro del rango de máquinas prosumer, no solo de servidores.

## Evidence
- Hardware de referencia: M2 de 2022 con 64 GB RAM y 1 TB de almacenamiento — source: deab8d07a90817e3
- Setup usado: llama.cpp crudo con Open WebUI entre otros — source: deab8d07a90817e3

## Why it matters
Mueve el umbral de «modelo grande» de capex de servidor a equipo personal de gama alta. Ese es el dato que hace plausible el tier grande del demo.

Sostiene el esquema de dos tiers del plugin: sin esta observación de hardware, el tier de 58 GB sería una promesa sin soporte.

## Links
- supports → [[datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b]]
- relates_to → [[modelos-locales-limitan-a-la-clase-4b-en-equipos-chicos]]
