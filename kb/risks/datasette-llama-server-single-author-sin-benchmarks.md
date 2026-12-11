---
id: datasette-llama-server-single-author-sin-benchmarks
title: 'datasette-llama-server: dos posts del mismo autor, cero benchmarks, cero engagement'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-10'
updated: '2026-12-11'
sources:
- 193b34dce4625083
- d985f93e1c9cf96c
- deab8d07a90817e3
tags:
- autopromocion
- autopublicacion
- benchmark-ausente
- corroboracion
- datasette
- local-llm
- single-source
base_confidence: 0.65
half_life_days: 120
last_reinforced: '2026-12-11'
provenance:
  scale: S
  query: null
links:
- to: local-llm-tooling-maturity-inferencia-desde-un-plugin
  type: supports
- to: corroboracion-0-5-en-cluster-de-un-solo-documento-no-es-consenso
  type: supports
- to: datasette-llama-server-plugin
  type: relates_to
- to: datasette-llama-server-plugin
  type: contradicts
- to: generalizar-un-proyecto-personal-a-practica-profesional-es-inferencia
  type: supports
- to: local-llm-impresion-de-good-now-sin-medicion
  type: supports
---

## What it is
Los dos documentos del clúster son posts de release/demo RSS con engagement cero, casi con certeza del mismo autor anunciando dos artefactos solapados (el plugin y su bundle macOS). Dos posts de la misma persona sobre el mismo código no son corroboración: son una fuente con dos sombreros. No hay latencia, throughput, accuracy ni demostración de que los modelos Qwen funcionen competentemente en tareas reales de análisis de datos o de construcción de apps dentro de Datasette.

## Evidence
- Ambos documentos son posts de release/demo RSS con engagement cero — source: d985f93e1c9cf96c, 193b34dce4625083
- No se reportan benchmarks, latencia, throughput ni accuracy de ninguno de los dos modelos en las tareas afirmadas — source: d985f93e1c9cf96c
- «Analizar datos y construir apps» es framing aspiracional del autor de la herramienta, no un resultado observado — source: d985f93e1c9cf96c

## Why it matters
Presentar el ensamblado como hallazgo sería sobreinterpretar un anuncio de empaquetado. Envolver llama.cpp, Datasette y un plugin de agente en un subproceso y un binario estilo homebrew es packaging, no un descubrimiento; el `uvx` de un comando es conveniencia, no evidencia de capacidad. Sin validación independiente ni número alguno, ninguna afirmación sobre aptitud de los modelos para el flujo se sostiene.

Contradice a `datasette-llama-server-plugin`: el sujeto es una demo, no un resultado medido. Apoya a `generalizar-un-proyecto-personal-a-practica-profesional-es-inferencia` y a `local-llm-impresion-de-good-now-sin-medicion`: el mismo modo de fallo (una impresión de autor presentada como capacidad) y la misma falta de medición.

## Links
- supports → [[local-llm-tooling-maturity-inferencia-desde-un-plugin]]
- supports → [[corroboracion-0-5-en-cluster-de-un-solo-documento-no-es-consenso]]
- relates_to → [[datasette-llama-server-plugin]]
- contradicts → [[datasette-llama-server-plugin]]
- supports → [[generalizar-un-proyecto-personal-a-practica-profesional-es-inferencia]]
- supports → [[local-llm-impresion-de-good-now-sin-medicion]]
