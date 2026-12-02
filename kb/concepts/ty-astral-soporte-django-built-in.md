---
id: ty-astral-soporte-django-built-in
title: ty incluye soporte para Django de serie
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
- django
- tooling
- type-checking
base_confidence: 0.2
half_life_days: 180
last_reinforced: '2026-12-02'
provenance:
  scale: S
  query: null
links:
- to: ty-astral-python-type-checker-1-0
  type: derived_from
---

## What it is
The `ty` 1.0 announcement states that `ty` ships with built-in support for Django [e6327e3063837b3f].

## Evidence
- `ty` has built-in Django support — source: e6327e3063837b3f
- No Django-community confirmation, version matrix, or limitation is given in the cluster — source: not present in e6327e3063837b3f or any other doc in the cluster

## Why it matters
If the support is real and usable, it widens the population of web projects where strict typing is practical. Until confirmed outside the announcement, it is a feature claim, not an ecosystem fact.

`derived_from` the 1.0 announcement. No independent note in the cluster corroborates it; the absence is itself recorded in the vendor-single-source risk note.

## Links
- derived_from → [[ty-astral-python-type-checker-1-0]]
