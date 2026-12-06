---
id: datasette-llm-0-2a0-alpha-y-release-autopublicado
title: 'Riesgo: datasette-llm 0.2a0 es una release alpha auto-publicada por el autor
  del plugin'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-06'
updated: '2026-12-06'
sources:
- 411aa57abd1cd557
tags:
- datasette
- alpha
- fuente-unica
- sesgo-de-vendor
base_confidence: 0.75
half_life_days: 120
last_reinforced: '2026-12-06'
provenance:
  scale: S
  query: null
links:
- to: datasette-llm-0-2a0-subcomando-datasette-llm
  type: contradicts
- to: documento-unico-engagement-cero-no-sostiene-practica-de-ensamblado-condicional
  type: relates_to
- to: datasette-alpha-features-no-son-settled
  type: supports
---

## What it is
El contenido factual de datasette-llm 0.2a0 descansa en un único release note RSS, auto-publicado por el autor del plugin. La segunda cita del análisis no es evidencia independiente: es el mismo documento dividido en dos aserciones. No hay corroboración de changelog, README, metadatos PyPI ni discusión externa en el clúster.

## Evidence
- El clúster contiene exactamente un documento; citarlo dos veces da impresión falsa de triangulación — source: 411aa57abd1cd557
- Es una release alpha (0.2a0): la superficie de CLI y el comportamiento de dependencias pueden cambiar antes de estable — source: 411aa57abd1cd557
- El fragmento está truncado («Previously you nee...»), así que la comparación antes/después completa se desconoce — source: 411aa57abd1cd557

## Why it matters
Un release note propio es el testigo menos neutral de la importancia de un cambio de empaquetado. Cualquier confianza por encima de «un blog post lo dice» es injustificada. La confianza se ajusta a 0.30.

Contradice la lectura de que el subcomando constituya un hallazgo con respaldo (contradicts con la nota del subcomando, que registra el hecho pero no su significancia). Refuerza el patrón ya presente de que las features en alpha no están asentadas (supports con `datasette-alpha-features-no-son-settled`) y comparte la forma de fallo de los clústeres de documento único (relates_to con la nota de engagement cero y ensamblado condicional).

## Links
- contradicts → [[datasette-llm-0-2a0-subcomando-datasette-llm]]
- relates_to → [[documento-unico-engagement-cero-no-sostiene-practica-de-ensamblado-condicional]]
- supports → [[datasette-alpha-features-no-son-settled]]
