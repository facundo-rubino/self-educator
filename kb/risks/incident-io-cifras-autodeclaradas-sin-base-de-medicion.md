---
id: incident-io-cifras-autodeclaradas-sin-base-de-medicion
title: 'Riesgo: la cifra $4.500→$1.600 de incident.io es autodeclarada y sin normalizar'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-21'
updated: '2026-12-21'
sources:
- ef6f9aaa6f43510e
- sig-e4c0588ac8be
tags:
- coste
- evidencia-debil
- single-vendor
base_confidence: 0.6
half_life_days: 120
last_reinforced: '2026-12-21'
provenance:
  scale: S
  query: null
links:
- to: incident-io-recorta-gasto-ai-4500-a-1600-por-dev-mes
  type: contradicts
- to: confianza-inflada-en-hallazgo-sobre-ausencia-de-contenido
  type: relates_to
---

## What it is
La caída de gasto de incident.io es un dato de n=1, autodeclarado, sin base de medición explícita (asientos vs. tokens vs. tooling, headcount, créditos prepagados, uso variable). Generalizarla a «los presupuestos por dev son volátiles» es inferencia, no hallazgo.

## Evidence
- Las cifras de incident.io son autodeclaradas, no auditadas, y no normalizan asientos, alcance, créditos prepagados ni passthrough de uso — source: sig-e4c0588ac8be
- El crítico señala que extraer «presupuestos grandes y volátiles» de n=1 es inferencia vestida de hallazgo — source: sig-e4c0588ac8be

## Why it matters
El recorte podría reflejar un patrón de mal uso puntual, un acuerdo de precio único o un cambio de headcount, no una tendencia del mercado de tooling.

Contradice la lectura fuerte de la nota incident.io. Comparte con la nota de confianza inflada el riesgo de tratar una cifra aislada como hallazgo.

## Links
- contradicts → [[incident-io-recorta-gasto-ai-4500-a-1600-por-dev-mes]]
- relates_to → [[confianza-inflada-en-hallazgo-sobre-ausencia-de-contenido]]
