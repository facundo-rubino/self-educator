---
id: nombres-de-modelo-qwen-3-5-y-qwen-4-posible-desalineacion-de-version
title: '«Qwen 3.5» y «Qwen 4»: nombres de modelo posiblemente desalineados o forward-dated'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-10'
updated: '2026-12-10'
sources:
- d985f93e1c9cf96c
tags:
- nombres-de-modelo
- versionado
- verificacion
base_confidence: 0.55
half_life_days: 120
last_reinforced: '2026-12-10'
provenance:
  scale: S
  query: null
links:
- to: datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b
  type: relates_to
- to: riesgo-de-over-indexar-nombres-de-modelos
  type: supports
---

## What it is
Los identificadores citados («Qwen 3.5 4B», «Qwen 4 35B-A3B») parecen cadenas de versión mal etiquetadas o adelantadas a la fecha del documento. El crítico lo señala explícitamente como ruido que pone en duda el anclaje factual.

## Evidence
- Los nombres de modelo del demo son Qwen 3.5 4B (2.7 GB) y Qwen 4 35B-A3B (58 GB) — source: d985f93e1c9cf96c
- El crítico: los identificadores «parecen alucinados o mal etiquetados» — source: d985f93e1c9cf96c

## Why it matters
Citar estas versiones concretas en una recomendación de equipo propagaría un dato no verificado. La nota durable es el patrón de dos tiers, no los nombres.

Afecta a la nota de tiers: los tamaños (2.7 GB, 58 GB) son el dato útil; los nombres son ruido. Se apoya en el patrón de over-indexar en un nombre de modelo sin evidencia.

## Links
- relates_to → [[datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b]]
- supports → [[riesgo-de-over-indexar-nombres-de-modelos]]
