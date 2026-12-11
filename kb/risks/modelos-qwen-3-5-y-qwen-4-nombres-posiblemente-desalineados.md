---
id: modelos-qwen-3-5-y-qwen-4-nombres-posiblemente-desalineados
title: '«Qwen 3.5» y «Qwen 4»: nombres de modelo posiblemente desalineados o forward-dated'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-11'
updated: '2026-12-11'
sources:
- d985f93e1c9cf96c
tags:
- nombres-de-modelo
- verificacion
- local-llm
base_confidence: 0.55
half_life_days: 120
last_reinforced: '2026-12-11'
provenance:
  scale: S
  query: null
links:
- to: datasette-llama-server-plugin
  type: contradicts
- to: riesgo-de-over-indexar-nombres-de-modelos
  type: supports
---

## What it is
Las designaciones «Qwen 3.5 4B» y «Qwen 4 35B-A3B» del demo no corresponden a releases de Qwen establecidas. Eso sugiere que los detalles del post son laxos, lo que debilita la confianza en los tamaños y versiones declarados.

## Evidence
- El demo se describe con Qwen 3.5 4B (2.7 GB) y Qwen 4 35B-A3B (58 GB) — source: d985f93e1c9cf96c

## Why it matters
Los tamaños citados (2.7 GB, 58 GB) son el núcleo cuantitativo del claim. Si los nombres de modelo no son verificables, las cifras pueden estar mal atribuidas y el lector no puede reproducir el experimento con el modelo real.

Contradice a `datasette-llama-server-plugin`: la parte medible del anuncio descansa en etiquetas no verificables. Apoya a `riesgo-de-over-indexar-nombres-de-modelos`: la presencia de designaciones no establecidas es exactamente ese modo de fallo.

## Links
- contradicts → [[datasette-llama-server-plugin]]
- supports → [[riesgo-de-over-indexar-nombres-de-modelos]]
