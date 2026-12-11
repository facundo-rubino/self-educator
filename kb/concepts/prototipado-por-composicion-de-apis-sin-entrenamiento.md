---
id: prototipado-por-composicion-de-apis-sin-entrenamiento
title: Prototipado de agentes por composición de APIs, sin entrenamiento de modelos
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-09-22'
updated: '2026-12-11'
sources:
- 193b34dce4625083
- 49140f9d5133d3c7
- d985f93e1c9cf96c
tags:
- agentes
- apis
- composicion
- composicion-de-apis
- prototipado
base_confidence: 0.3
half_life_days: 180
last_reinforced: '2026-12-11'
provenance:
  scale: XL
  query: null
links:
- to: stack-de-ai-coach-voz-a-voz
  type: derived_from
- to: agent-based-stack-de-ai-coach-voz-a-voz
  type: relates_to
- to: stack-de-ai-coach-voz-a-voz
  type: relates_to
- to: agentes-abatatan-ports-mantener-sigue-costoso
  type: relates_to
- to: ai-coach-voz-a-voz-ensamblado-de-servicios
  type: supports
- to: ai-coach-voz-a-voz-ensamblado-de-servicios
  type: derived_from
- to: datasette-llama-server-plugin
  type: supports
- to: composicion-de-servicios-de-catalogo-no-es-practica-de-ingenieria-demostrada
  type: contradicts
---

## What it is
El valor del artefacto es de composición: piezas preexistentes (llama.cpp, Datasette, un plugin de agente) se ensamblan en un subproceso envoltorio más un binario empaquetado. No hay entrenamiento de modelos ni investigación nueva; es integración y empaquetado.

## Evidence
- El plugin envuelve un subproceso `llama-server` de llama.cpp dentro de Datasette — source: d985f93e1c9cf96c
- El paquete companion añade un binario precompilado para el arranque de un comando — source: 193b34dce4625083

## Why it matters
Para un dev que lidera, la lección es que el prototipado de agentes hoy es mayormente composición de APIs existentes. Eso abarata el ensamblaje, pero no dice nada sobre la calidad del resultado.

Apoya a `datasette-llama-server-plugin`: el plugin es un caso de composición. Contradice a `composicion-de-servicios-de-catalogo-no-es-practica-de-ingenieria-demostrada`: componer APIs en un proyecto personal no demuestra práctica de ingeniería.

## Links
- derived_from → [[stack-de-ai-coach-voz-a-voz]]
- relates_to → [[agent-based-stack-de-ai-coach-voz-a-voz]]
- relates_to → [[stack-de-ai-coach-voz-a-voz]]
- relates_to → [[agentes-abatatan-ports-mantener-sigue-costoso]]
- supports → [[ai-coach-voz-a-voz-ensamblado-de-servicios]]
- derived_from → [[ai-coach-voz-a-voz-ensamblado-de-servicios]]
- supports → [[datasette-llama-server-plugin]]
- contradicts → [[composicion-de-servicios-de-catalogo-no-es-practica-de-ingenieria-demostrada]]
