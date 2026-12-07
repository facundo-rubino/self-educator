---
id: llm-ui-smells-truncamiento-impide-enumerar-la-lista-completa
title: '«LLM UI smells» llega truncado: cualquier resumen de «la lista completa» excede
  la evidencia'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-07'
updated: '2026-12-07'
sources:
- e028f1db21539ef8
tags:
- ingesta
- truncamiento
- alcance
base_confidence: 0.12
half_life_days: 120
last_reinforced: '2026-12-07'
provenance:
  scale: S
  query: null
links:
- to: llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia
  type: supports
- to: ingesta-truncada-como-riesgo-sistemico-de-cobertura
  type: relates_to
---

## What it is
El texto se trunca a mitad de frase; la enumeración de tells queda incompleta. Además, los tells pueden quedar obsoletos rápido por iteración de modelos y tooling, lo que haría frágil cualquier rúbrica hard-codeada.

## Evidence
- El post entrega solo una lista parcial antes de que el texto se trunque — source: e028f1db21539ef8

## Why it matters
Presentar «la lista canónica de UI smells» como completa sería inventar más allá del material ingerido. Cualquier checklist derivada debería marcarse como provisional y revisarse al cambiar de modelo o herramienta.

Instancia concreta del riesgo sistémico de ingesta truncada: el clúster se evalúa sobre un cuerpo incompleto. También se conecta con la vida útil corta de cualquier regla atada a versión de modelo.

## Links
- supports → [[llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia]]
- relates_to → [[ingesta-truncada-como-riesgo-sistemico-de-cobertura]]
