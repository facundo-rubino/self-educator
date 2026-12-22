---
id: material-docente-reproducible-frente-a-migracion-de-defaults
title: La migración silenciosa de defaults de modelo obliga a pinear strings explícitos
  en material docente y CI
type: pattern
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
- a838964430cf125e
tags:
- reproducibility
- teaching
- ci
- versioning
base_confidence: 0.35
half_life_days: 365
last_reinforced: '2026-12-22'
provenance:
  scale: S
  query: null
links:
- to: opus-5-6-migracion-automatica-de-picks-guardados
  type: derived_from
- to: verificar-etiqueta-de-cluster-antes-de-compilar-claim-sobre-su-tema
  type: relates_to
---

## What it is
Cuando un proveedor migra los picks guardados de un modelo viejo a un modelo nuevo, la conducta de un proyecto, un ejemplo docente o un baseline de estimación cambia sin cambio en el código. La mitigación es pinear strings de modelo explícitamente y re-validar outputs tras el upgrade.

## Evidence
- Los picks guardados de Opus 5.5 y Sonnet 5.5 se migran a 5.6, en Enterprise solo cuando un admin lo permite — source: 4e68712e63bc45c4
- El release viene con 2x de límite de uso y reset gratuito temporal; el modelo por defecto es 5.6 en la mayoría de planes — source: a838964430cf125e

## Why it matters
El default es la palanca principal por la que el cambio de modelo llega a un proyecto sin que nadie del equipo lo note. Para un lead que enseña o calibra estimaciones, pinear el string de modelo y volver a correr los ejemplos didácticos es requisito, no higiene opcional.

Derivado de `opus-5-6-migracion-automatica-de-picks-guardados`. Se relaciona con `verificar-etiqueta-de-cluster-antes-de-compilar-claim-sobre-su-tema`: en ambos casos, un identificador visualmente plausible no garantiza que el comportamiento subyacente sea el esperado.

## Links
- derived_from → [[opus-5-6-migracion-automatica-de-picks-guardados]]
- relates_to → [[verificar-etiqueta-de-cluster-antes-de-compilar-claim-sobre-su-tema]]
