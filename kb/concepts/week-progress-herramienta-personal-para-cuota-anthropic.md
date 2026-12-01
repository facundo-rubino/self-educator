---
id: week-progress-herramienta-personal-para-cuota-anthropic
title: '«Week Progress»: herramienta personal para hacer legible la cuota de Anthropic'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-01'
updated: '2026-12-01'
sources:
- ea22d40fed81f2a8
tags:
- productividad-personal
- observabilidad
- claude-code
- cuotas
base_confidence: 0.05
half_life_days: 180
last_reinforced: '2026-12-01'
provenance:
  scale: S
  query: null
links:
- to: ranking-openrouter-mide-consumo-no-calidad
  type: relates_to
- to: cluster-de-un-documento-sin-engagement-no-sostiene-generalizacion
  type: derived_from
---

## What it is
Un dev construyó un tool personal, «Week Progress», que convierte el avance de la semana en un porcentaje para compararlo visualmente con el porcentaje de cuota de suscripción Anthropic que reporta Claude Code. La motivación declarada es concreta: los límites se resetean el miércoles a las 11am y Claude Code reporta cuotas en porcentaje, de modo que el autor no podía juzgar su ritmo de consumo (72% el lunes a las 14:30). El propio autor lo describe como «another extremely specific tool».

## Evidence
- El documento describe construir un tool que visualiza el avance de la semana como porcentaje comparable con el reporte porcentual de allowance de Anthropic — source: ea22d40fed81f2a8
- Motivación: los límites de suscripción resetean los miércoles a las 11am mientras Claude Code reporta cuotas en porcentaje; el autor estaba al 72% el lunes a las 14:30 — source: ea22d40fed81f2a8
- El autor se autodescribe el artefacto como «another extremely specific tool», señalando tooling personal de propósito estrecho — source: ea22d40fed81f2a8

## Why it matters
Solo documenta que un dev resolvió con instrumentación ad-hoc la fricción de que una cuota de IA se exprese como porcentaje sin contexto temporal. No demuestra mejora de trabajo, cambio de conducta ni práctica generalizable; es una anécdota de proyecto personal de un solo autor.

Se relaciona con ranking-openrouter-mide-consumo-no-calidad en cuanto a la diferencia entre métricas de consumo y métricas de calidad. Deriva de cluster-de-un-documento-sin-engagement-no-sostiene-generalizacion: un ítem RSS aislado con engagement cero no soporta generalización.

## Links
- relates_to → [[ranking-openrouter-mide-consumo-no-calidad]]
- derived_from → [[cluster-de-un-documento-sin-engagement-no-sostiene-generalizacion]]
