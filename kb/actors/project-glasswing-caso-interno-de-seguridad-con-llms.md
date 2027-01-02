---
id: project-glasswing-caso-interno-de-seguridad-con-llms
title: 'Project Glasswing: caso interno de seguridad con LLMs, no corroboración independiente'
type: actor
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2027-01-02'
updated: '2027-01-02'
sources:
- sig-1319d95f1a82
- 48abbf91d3309b20
tags:
- security
- case-study
- llm
- corroboration
base_confidence: 0.3
half_life_days: 120
last_reinforced: '2027-01-02'
provenance:
  scale: S
  query: null
links:
- to: corroboracion-0-5-en-cluster-de-un-solo-documento-no-es-consenso
  type: derived_from
- to: pipeline-amenaza-descubrimiento-verificacion-triage-patch-como-flujo-de-seguridad
  type: relates_to
- to: anecdota-arquitectonica-de-fuente-unica-no-es-evidencia-de-practica
  type: relates_to
---

## What it is
«Using LLMs to Secure Source Code» reporta lecciones de un programa interno llamado Project Glasswing: un estudio de caso de ingeniería de seguridad aplicada, no una aserción general. El crítico señala que dos entradas del clúster cubren el mismo material de Glasswing, de modo que la corroboración aparente está inflada y el clúster es casi de una sola fuente.

## Evidence
- Lecciones de un programa interno «Project Glasswing» — source: 48abbf91d3309b20
- Dos entradas cubren el mismo material de Glasswing: la corroboración aparente es inflada — source: sig-1319d95f1a82

## Why it matters
Un caso interno puede aportar lecciones operativas, pero no es validación independiente ni base para estandarizar un flujo. Debe citarse como caso, no como consenso.

Se sigue de `corroboracion-0-5-en-cluster-de-un-solo-documento-no-es-consenso` y comparte el problema de `anecdota-arquitectonica-de-fuente-unica-no-es-evidencia-de-practica`. Se relaciona con el pipeline de seguridad como su posible caso aplicado.

## Links
- derived_from → [[corroboracion-0-5-en-cluster-de-un-solo-documento-no-es-consenso]]
- relates_to → [[pipeline-amenaza-descubrimiento-verificacion-triage-patch-como-flujo-de-seguridad]]
- relates_to → [[anecdota-arquitectonica-de-fuente-unica-no-es-evidencia-de-practica]]
