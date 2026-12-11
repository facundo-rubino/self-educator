---
id: modelos-locales-limitan-a-la-clase-4b-en-equipos-chicos
title: La clase de 58 GB no generaliza a la mayoría de aprendices y equipos chicos
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-10'
updated: '2026-12-11'
sources:
- d985f93e1c9cf96c
- deab8d07a90817e3
tags:
- 4b
- accesibilidad
- generalizacion
- hardware
- local-llm
base_confidence: 0.55
half_life_days: 120
last_reinforced: '2026-12-11'
provenance:
  scale: S
  query: null
links:
- to: modelos-locales-en-hardware-de-consumo-2022-m2-64gb
  type: contradicts
- to: datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b
  type: relates_to
- to: local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas
  type: contradicts
- to: modelos-locales-en-hardware-de-consumo-2022-m2-64gb
  type: relates_to
---

## What it is
El demo presenta dos tiers: 2.7 GB (alcanzable en un portátil típico) y ~58 GB (no). El tier grande implica hardware sustancial, así que la capacidad de titular no es alcanzable en la mayoría de portátiles de desarrollo, y los modelos locales de este tamaño pueden rendir por debajo de APIs frontera en tareas agénticas de código, algo que los docs no benchmarkean.

## Evidence
- El demo usa un modelo de 2.7 GB y otro de ~58 GB — source: d985f93e1c9cf96c
- No se reportan benchmarks de los modelos en tareas agénticas — source: d985f93e1c9cf96c

## Why it matters
El tier realista de experimentación para un equipo chico es la clase 4B. Cualquier expectativa de capacidad basada en el tier 35B-A3B exige hardware que la mayoría no tiene, y sin benchmarks no se sabe si ese tier siquiera rinde en el trabajo que importa.

Contradice a `local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas`: el sandbox tiene un techo de hardware que el demo no discute. Se relaciona con `modelos-locales-en-hardware-de-consumo-2022-m2-64gb`: la clase de 58 GB es alcanzable, pero solo en hardware de gama alta.

## Links
- contradicts → [[modelos-locales-en-hardware-de-consumo-2022-m2-64gb]]
- relates_to → [[datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b]]
- contradicts → [[local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas]]
- relates_to → [[modelos-locales-en-hardware-de-consumo-2022-m2-64gb]]
