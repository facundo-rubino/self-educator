---
id: llm-anthropic-0-32-identificadores-de-modelo-no-verificados-fuera-del-wrapper
title: 'Riesgo: «claude-opus-5.6» y «claude-sonnet-5.6» pueden ser etiquetas de un
  wrapper de terceros, no nombres oficiales'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-25'
updated: '2026-12-25'
sources:
- eae5c43b75a77e3a
tags:
- llm-anthropic
- modelos
- nombres-de-modelo
- verificacion
base_confidence: 0.35
half_life_days: 120
last_reinforced: '2026-12-25'
provenance:
  scale: S
  query: null
links:
- to: claude-opus-5-5-identificador-no-verificable
  type: relates_to
- to: senal-de-mercado-no-es-hallazgo-de-practica-de-ingenieria
  type: relates_to
---

## What it is
Los identificadores `claude-opus-5.6` y `claude-sonnet-5.6` solo aparecen en el changelog de `llm-anthropic` 0.32 — source: eae5c43b75a77e3a. El documento no aclara si corresponden a un lanzamiento público oficial de Anthropic o a una convención interna del wrapper; bien puede ser un reflejo circular de la taxonomía del scraper — source: eae5c43b75a77e3a.

## Evidence
- Única fuente: eae5c43b75a77e3a, sin verificación del upstream de Anthropic ni del PR #110 — source: eae5c43b75a77e3a
- Sin benchmarks, precios, context window ni latencias — source: eae5c43b75a77e3a

## Why it matters
Un nombre de modelo no verificado no debe convertirse en insumo de configuración, currículo o evaluación de proveedor. Coherente con el patrón ya registrado sobre over-indexar nombres de modelo sin evidencia.

Relacionado con `claude-opus-5-5-identificador-no-verificable` (misma clase de riesgo para otro identificador) y con `senal-de-mercado-no-es-hallazgo-de-practica-de-ingenieria`.

## Links
- relates_to → [[claude-opus-5-5-identificador-no-verificable]]
- relates_to → [[senal-de-mercado-no-es-hallazgo-de-practica-de-ingenieria]]
