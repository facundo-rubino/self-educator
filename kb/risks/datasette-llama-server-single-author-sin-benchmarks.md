---
id: datasette-llama-server-single-author-sin-benchmarks
title: 'El clúster es de un solo autor: sin benchmark, latencia, accuracy ni coste'
type: risk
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
- single-source
- benchmark-ausente
- autopromocion
- corroboracion
base_confidence: 0.65
half_life_days: 120
last_reinforced: '2026-12-10'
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
---

## What it is
Ambos documentos son del mismo autor y describen su propio plugin y su propia experiencia. La corroboración es 0.50 y no hay ninguna cifra de rendimiento: ni tokens/s, ni latencia, ni accuracy, ni coste frente a una API.

## Evidence
- La evidencia son dos posts del mismo autor, autopromocionales, con corroboración 0.50 — source: d985f93e1c9cf96c
- Ninguno de los dos documentos aporta benchmark, latencia, accuracy ni comparación de coste — source: deab8d07a90817e3

## Why it matters
El mecanismo es verificable; los números no existen. Cualquier comparación local vs. hospedado derivada de este clúster sería invención.

Sostiene la nota de inferencia de madurez: sin medición independiente, el framing «milestone» descansa en la autodescripción. Se apoya en el patrón de que una corroboración de 0.50 en un clúster de un solo autor no es consenso.

## Links
- supports → [[local-llm-tooling-maturity-inferencia-desde-un-plugin]]
- supports → [[corroboracion-0-5-en-cluster-de-un-solo-documento-no-es-consenso]]
- relates_to → [[datasette-llama-server-plugin]]
