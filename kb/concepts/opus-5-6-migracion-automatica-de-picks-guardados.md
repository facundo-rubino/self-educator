---
id: opus-5-6-migracion-automatica-de-picks-guardados
title: Picks guardados de Opus 5.5 y Sonnet 5.5 migran silenciosamente a 5.6
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-22'
updated: '2026-12-22'
sources:
- 4e68712e63bc45c4
tags:
- versioning
- migration
- reproducibility
- claude
base_confidence: 0.4
half_life_days: 180
last_reinforced: '2026-12-22'
provenance:
  scale: S
  query: null
links:
- to: opus-5-6-sonnet-5-6-anuncio-anthropic
  type: derived_from
- to: arquitectura-de-prompt-cambia-sin-aviso
  type: relates_to
---

## What it is
Los picks de Opus 5.5 y Sonnet 5.5 guardados en una cuenta se migran automáticamente a 5.6 cuando el nuevo modelo se convierte en el default. En Enterprise, la migración espera a que un admin la permita.

## Evidence
- Las selecciones guardadas de Opus 5.5 y Sonnet 5.5 en una cuenta se migran a 5.6; en Enterprise, solo cuando un admin lo permite — source: 4e68712e63bc45c4

## Why it matters
El comportamiento de un proyecto puede cambiar sin cambiar código. Para un lead que calibra estimaciones, arma CI o produce material docente reproducible, la migración silenciosa de defaults es un riesgo de regresión. La mitigación es pinear strings de modelo explícitamente y re-validar outputs tras cada upgrade.

Hija de `opus-5-6-sonnet-5-6-anuncio-anthropic`. Comparte familia con `arquitectura-de-prompt-cambia-sin-aviso`: el comportamiento de un sistema de IA cambia sin aviso y bajo el mismo identificador visible.

## Links
- derived_from → [[opus-5-6-sonnet-5-6-anuncio-anthropic]]
- relates_to → [[arquitectura-de-prompt-cambia-sin-aviso]]
