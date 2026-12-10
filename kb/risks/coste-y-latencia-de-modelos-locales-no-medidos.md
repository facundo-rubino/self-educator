---
id: coste-y-latencia-de-modelos-locales-no-medidos
title: Coste y latencia de la inferencia local no medidos en el clúster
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
- deab8d07a90817e3
tags:
- local-llm
- latencia
- coste
- medicion-ausente
base_confidence: 0.55
half_life_days: 120
last_reinforced: '2026-12-10'
provenance:
  scale: S
  query: null
links:
- to: datasette-llama-server-single-author-sin-benchmarks
  type: derived_from
- to: modelos-locales-limitan-a-la-clase-4b-en-equipos-chicos
  type: relates_to
---

## What it is
Ninguno de los dos documentos reporta latencia, tokens/s, tiempo de carga ni coste energético del flujo local. «Funciona en el demo» no establece que sea viable para uso interactivo sostenido.

## Evidence
- Sin benchmark, latencia, accuracy ni comparación de coste en ninguno de los dos documentos — source: deab8d07a90817e3
- El flujo se presenta como demo, no como carga medida — source: d985f93e1c9cf96c

## Why it matters
La viabilidad de un agente local para analizar datos depende de la latencia interactiva. Sin ese dato, el caso de uso es plausible, no demostrado.

Deriva de la ausencia general de benchmarks del clúster. Afecta al esquema de dos tiers: el tier grande podría ser inusable en interactivo pese a caber en RAM.

## Links
- derived_from → [[datasette-llama-server-single-author-sin-benchmarks]]
- relates_to → [[modelos-locales-limitan-a-la-clase-4b-en-equipos-chicos]]
