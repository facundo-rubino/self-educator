---
id: afirmacion-95-por-ciento-codigo-escrito-por-ia-sin-metodologia
title: '«95% del código escrito por IA»: cifra sin denominador, muestra ni línea base'
type: risk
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
- 6eddc494c27c13a5
tags:
- agents
- measurement
- estimation
- claim
base_confidence: 0.35
half_life_days: 120
last_reinforced: '2027-01-02'
provenance:
  scale: S
  query: null
links:
- to: afirmacion-de-novedad-sin-linea-base
  type: derived_from
- to: merged-prs-triplicados-no-es-evidencia-de-productividad-por-agentes
  type: relates_to
- to: coste-por-tarea-no-es-precio-por-token
  type: relates_to
---

## What it is
El documento de framing afirma que «saying that 95% of your code was written by AI is no longer surprising» y que la IA «writes the large majority of code in some shops». El crítico lo califica como una hedge infalsifiable alrededor de un denominador no especificado y de unos «some shops» no representativos: se presenta como un vibe, no como un finding.

## Evidence
- «95% of your code was written by AI is no longer surprising» — source: 6eddc494c27c13a5
- No hay metodología, medición ni baseline para la cifra — source: sig-1319d95f1a82
- El crítico llama a la cifra «an unfalsifiable hedge around an unspecified denominator and an unrepresentative 'some shops'» — source: sig-1319d95f1a82

## Why it matters
Si se tomara «95%» como dato, un líder re-basaría estimaciones hacia capacidad de revisión e integración sin evidencia. La cifra no puede usarse en estimación, secuenciación ni docencia sin datos independientes.

Se sigue de `afirmacion-de-novedad-sin-linea-base` (sostener un «ahora» sin línea base). Contrasta con el mismo problema de evidencia que `merged-prs-triplicados-no-es-evidencia-de-productividad-por-agentes` y con `coste-por-tarea-no-es-precio-por-token` (una cifra agregada no implica la métrica que se quiere sostener).

## Links
- derived_from → [[afirmacion-de-novedad-sin-linea-base]]
- relates_to → [[merged-prs-triplicados-no-es-evidencia-de-productividad-por-agentes]]
- relates_to → [[coste-por-tarea-no-es-precio-por-token]]
