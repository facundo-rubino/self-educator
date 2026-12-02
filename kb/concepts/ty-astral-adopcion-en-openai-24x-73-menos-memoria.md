---
id: ty-astral-adopcion-en-openai-24x-73-menos-memoria
title: 'ty en OpenAI: 24x de speedup mediano y 73% menos memoria pico, cifras autodeclaradas
  por Astral'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-02'
updated: '2026-12-02'
sources:
- e6327e3063837b3f
tags:
- python
- tooling
- type-checking
- openai
- performance
base_confidence: 0.15
half_life_days: 180
last_reinforced: '2026-12-02'
provenance:
  scale: S
  query: null
links:
- to: ty-astral-python-type-checker-1-0
  type: derived_from
- to: ty-astral-anuncio-vendor-single-source-sin-corroboracion
  type: contradicts
- to: ty-astral-rendimiento-relativo-workload-especifico
  type: supports
---

## What it is
Astral reports that `ty` is the default and most widely deployed type checker at OpenAI, covering many millions of lines of critical Python, and that internal migration produced a median 24x speedup and a 73% reduction in peak memory [e6327e3063837b3f].

## Evidence
- `ty` is described as the default type checker at OpenAI — source: e6327e3063837b3f
- Median 24x speedup and 73% peak-memory reduction after migration — source: e6327e3063837b3f
- All three figures are self-reported by the vendor in its own release announcement — source: e6327e3063837b3f

## Why it matters
If a type checker stops being the slow step, strict typing becomes a cheap default rather than a negotiated exception — a meaningful input for a lead enforcing quality gates on a small team. But because the numbers are vendor-sourced and workload-specific, they cannot be planned against without independent reproduction.

`derived_from` the 1.0 announcement. `contradicts` the risk that treats the figures as established results. `supports` the note on workload-specificity: relative speedups are exactly the kind of claim that is most likely not to transfer.

## Links
- derived_from → [[ty-astral-python-type-checker-1-0]]
- contradicts → [[ty-astral-anuncio-vendor-single-source-sin-corroboracion]]
- supports → [[ty-astral-rendimiento-relativo-workload-especifico]]
