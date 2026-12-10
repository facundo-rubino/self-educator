---
id: modelos-locales-limitan-a-la-clase-4b-en-equipos-chicos
title: La clase de 58 GB no generaliza a la mayoría de aprendices y equipos chicos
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
- deab8d07a90817e3
tags:
- local-llm
- hardware
- generalizacion
- 4b
base_confidence: 0.55
half_life_days: 120
last_reinforced: '2026-12-10'
provenance:
  scale: S
  query: null
links:
- to: modelos-locales-en-hardware-de-consumo-2022-m2-64gb
  type: contradicts
- to: datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b
  type: relates_to
---

## What it is
El hardware de referencia (M2, 64 GB RAM) es de gama alta. La mayoría de aprendices y equipos chicos opera por debajo de ese umbral, así que solo alcanza la clase 4B. Los claims del clúster sobre modelos grandes no generalizan a esa población.

## Evidence
- El hardware citado es un M2 de 2022 con 64 GB RAM — source: deab8d07a90817e3
- El crítico advierte que la mayoría de aprendices se limita a la clase 4B — source: d985f93e1c9cf96c

## Why it matters
Si la conclusión práctica solo aplica a quien ya tiene 64 GB, el argumento de coste cero por alumno se debilita: el hardware es la partida que se paga una vez y limita la clase de modelo.

Matiza la observación de hardware del post: tener el dato del M2 no significa que sea hardware típico. Contradice en la práctica la lectura de «dos tiers disponibles» en equipos chicos.

## Links
- contradicts → [[modelos-locales-en-hardware-de-consumo-2022-m2-64gb]]
- relates_to → [[datasette-llama-server-dos-tiers-de-modelo-4b-y-35b-a3b]]
