---
id: coste-por-tarea-no-es-precio-por-token
title: 'El coste por tarea no se sigue del precio por token: la métrica que sostiene
  «half the cost per task»'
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
- ccd002d0039fa9e7
- 47d75ca7595c157b
tags:
- cost-per-task
- pricing
- benchmark
- derived-metric
base_confidence: 0.4
half_life_days: 180
last_reinforced: '2026-12-22'
provenance:
  scale: S
  query: null
links:
- to: precio-de-token-no-es-coste-total-de-tarea
  type: derived_from
- to: opus-5-6-primer-puesto-artificial-analysis-index-65
  type: relates_to
---

## What it is
El coste por tarea es una cifra derivada cuyo denominador depende del consumo de tokens sobre el task mix del agregador, no del workload del lector. Opus 5.6 aparece a menos de la mitad del Cost per Task frente a Fable 5.2 sin cambio en precios de lista ($4/$20 y $2/$10 por Mtok), y el titular llama a esto «10x drop in cost of intelligence».

## Evidence
- Opus 5.6 toma el #1 en Artificial Analysis a menos de la mitad del Cost per Task frente a Fable 5.2 — source: ccd002d0039fa9e7
- El titular del clúster vende el release como SOTA LLM más un «10x drop in cost of intelligence» — source: 47d75ca7595c157b
- Los precios de lista de Sonnet 5.6 y Opus 5.6 son los mismos que los de sus predecesores — source: ccd002d0039fa9e7

## Why it matters
La implicación operativa es re-correr los propios baselines de coste por tarea en vez de aceptar el índice del agregador: el coste por tarea de AA se mide sobre su task mix, no sobre agentic coding ni docencia. El «10x» del titular no está directamente soportado por los documentos, que describen coste por tarea contra un modelo concreto y precios de lista sin cambio.

Es derivado de `precio-de-token-no-es-coste-total-de-tarea`: el precio por token es un precio de insumo, no un coste completado. Se apoya lateralmente en `opus-5-6-primer-puesto-artificial-analysis-index-65` como la fuente del dato de coste por tarea.

## Links
- derived_from → [[precio-de-token-no-es-coste-total-de-tarea]]
- relates_to → [[opus-5-6-primer-puesto-artificial-analysis-index-65]]
