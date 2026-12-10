---
id: datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b
title: 'Dos tiers de modelo en el demo: 4B para baja RAM, MoE 35B-A3B para 64 GB'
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
- deab8d07a90817e3
tags:
- local-llm
- model-tiers
- moe
- hardware
base_confidence: 0.4
half_life_days: 180
last_reinforced: '2026-12-10'
provenance:
  scale: S
  query: null
links:
- to: datasette-llama-server-plugin
  type: derived_from
- to: modelos-locales-en-hardware-de-consumo-2022-m2-64gb
  type: supports
- to: nombres-de-modelo-qwen-3-5-y-qwen-4-posible-desalineacion-de-version
  type: relates_to
---

## What it is
El demo del plugin sirve dos clases de modelo: uno pequeño (Qwen 3.5 4B, 2.7 GB) y un MoE grande (Qwen 4 35B-A3B, 58 GB). La estrategia de dos tiers — chico para tareas rápidas de baja RAM, grande para razonamiento pesado — aparece como práctica demostrada, no como recomendación argumentada.

## Evidence
- El mismo plugin corre Qwen 3.5 4B (2.7 GB) y Qwen 4 35B-A3B (58 GB) — source: d985f93e1c9cf96c
- Los modelos citados como usados incluyen Mistral 7B, Gemma 3, OpenAI OSS-20B, Qwen 3 MoE y Qwen 2.5 Coder — source: deab8d07a90817e3

## Why it matters
Si el tier grande cabe en 64 GB, la separación chico/grande deja de ser una decisión de infraestructura y pasa a ser una decisión por tarea. El límite real es la RAM del equipo, no la existencia del modelo.

Depende del plugin para tener sentido operativo. Se apoya en la observación de hardware del post compañero, que fija dónde cae el umbral de 58 GB.

## Links
- derived_from → [[datasette-llama-server-plugin]]
- supports → [[modelos-locales-en-hardware-de-consumo-2022-m2-64gb]]
- relates_to → [[nombres-de-modelo-qwen-3-5-y-qwen-4-posible-desalineacion-de-version]]
