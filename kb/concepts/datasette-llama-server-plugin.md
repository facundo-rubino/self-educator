---
id: datasette-llama-server-plugin
title: 'datasette-llama-server: subproceso llama-server expuesto vía Datasette Agent'
type: concept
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
tags:
- advent-day-9
- datasette
- llama-cpp
- llama.cpp
- local-llm
- plugin
- plugins
base_confidence: 0.5
half_life_days: 180
last_reinforced: '2026-12-11'
provenance:
  scale: S
  query: null
links:
- to: datasette-agent-arrastra-datasette-llm-y-llm
  type: relates_to
- to: local-llm-sin-api-hospedada-como-capacidad-concreta
  type: supports
- to: datasette-llama-server-single-author-sin-benchmarks
  type: relates_to
- to: local-llm-sin-api-hospedada-como-capacidad-concreta
  type: relates_to
- to: datasette-llama-server-mac-bundle-uvx-un-comando
  type: relates_to
- to: datasette-llama-server-single-author-sin-benchmarks
  type: contradicts
---

## What it is
`datasette-llama-server` es un plugin de Datasette que arranca un subproceso `llama-server` de llama.cpp y expone los modelos locales como modelos promptables a través de Datasette Agent. El demo corre Qwen 3.5 4B (2.7 GB) y un 35B-A3B (~58 GB) localmente. Elimina la necesidad de una API remota de LLM para analizar datos y construir apps pequeñas.

## Evidence
- El plugin arranca un subproceso `llama-server` de llama.cpp para servir modelos locales consultables vía Datasette Agent — source: d985f93e1c9cf96c
- El demo usa Qwen 3.5 4B (2.7 GB) y Qwen 4 35B-A3B (58 GB) para analizar datos y construir apps — source: d985f93e1c9cf96c

## Why it matters
Para un dev que lidera proyectos, permite prototipar análisis de datos asistido por agente y apps internas pequeñas sin claves de API, sin coste por token y sin egreso de datos. La existencia de un tier de 2.7 GB y uno de ~58 GB marca expectativas de hardware: el primero es alcanzable en un portátil típico, el segundo no.

Se relaciona con `local-llm-sin-api-hospedada-como-capacidad-concreta` porque el ensamblado concreto confirma esa capacidad de forma operativa. Se vincula con `datasette-llama-server-mac-bundle-uvx-un-comando` como la pieza de empaquetado del mismo demo. Contradice a `datasette-llama-server-single-author-sin-benchmarks`: no hay latencia, throughput ni accuracy reportados, así que «promptable» está afirmado, no demostrado.

## Links
- relates_to → [[datasette-agent-arrastra-datasette-llm-y-llm]]
- supports → [[local-llm-sin-api-hospedada-como-capacidad-concreta]]
- relates_to → [[datasette-llama-server-single-author-sin-benchmarks]]
- relates_to → [[local-llm-sin-api-hospedada-como-capacidad-concreta]]
- relates_to → [[datasette-llama-server-mac-bundle-uvx-un-comando]]
- contradicts → [[datasette-llama-server-single-author-sin-benchmarks]]
