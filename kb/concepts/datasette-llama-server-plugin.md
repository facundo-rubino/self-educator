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
updated: '2026-12-10'
sources:
- d985f93e1c9cf96c
tags:
- datasette
- llama-cpp
- local-llm
- plugin
- advent-day-9
base_confidence: 0.5
half_life_days: 180
last_reinforced: '2026-12-10'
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
---

## What it is
Plugin de Datasette que lanza un subproceso `llama-server` de llama.cpp para servir modelos locales, promptables a través de Datasette Agent. El mecanismo concreto — subproceso + superficie de agente existente — es lo verificable del ítem.

## Evidence
- datasette-llama-server corre `llama-server` como subproceso y lo hace promptable desde Datasette Agent — source: d985f93e1c9cf96c
- El demo sirve un modelo chico y uno grande con el mismo plugin — source: d985f93e1c9cf96c

## Why it matters
Es un punto de integración, no un modelo nuevo: un harness de agente ya existente apunta a un servidor local compatible. Eso es lo que envejece lento frente a los nombres de modelo citados.

Se apoya en el ecosistema Datasette Agent/datasette-llm ya compilado: el plugin añade un backend local a una cadena de plugins existente, no un producto aislado.

## Links
- relates_to → [[datasette-agent-arrastra-datasette-llm-y-llm]]
- supports → [[local-llm-sin-api-hospedada-como-capacidad-concreta]]
- relates_to → [[datasette-llama-server-single-author-sin-benchmarks]]
