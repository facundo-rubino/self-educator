---
id: llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia
title: '«LLM UI smells»: tells estilísticos de UI generada por LLM enunciados sin
  metodología'
type: concept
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
- llm-ui
- craft
- code-review
- ui-design
base_confidence: 0.12
half_life_days: 180
last_reinforced: '2026-12-07'
provenance:
  scale: S
  query: null
links:
- to: claude-code-system-prompt-sin-datos-de-eficacia
  type: relates_to
- to: afirmacion-de-capacidad-desde-fragmento-de-una-linea
  type: relates_to
---

## What it is
Post puntero que afirma que la UI generada con asistencia de LLM muestra «tells» estilísticos reconocibles, análogos a los del texto generado por LLM (p. ej. «worth naming», «No X, no Y», «that's why X mattered»). Atribuye una lista canónica de estos «UI smells» a un Gist recopilado por Taylor Finley, citado como referencia útil.

## Evidence
- El texto generado por LLM tiene tells ampliamente reconocidos: «worth naming», «No X, no Y», «that's why X mattered» — source: e028f1db21539ef8
- Tells estilísticos análogos aparecen en UI asistida por LLM y se notan más cuanto más se apoya uno en herramientas como Claude para trabajo de UI — source: e028f1db21539ef8
- Una colección de estos «UI smells» fue compilada por Taylor Finley en un Gist, citado como referencia — source: e028f1db21539ef8

## Why it matters
Si los tells fueran discriminantes, una «pasada de smells» en revisión de código y de diseño de output agéntico añadiría una señal de calidad más allá de la corrección. Con esta evidencia, sin embargo, el post no entrega metodología, datos, ejemplos ni frecuencia medida: es una observación de oficio anecdótica, no una tendencia validada.

Se relaciona con el patrón de que un artefacto de prompt o producto no trae datos de eficacia y con el modo de fallo de afirmar capacidades desde fragmentos breves. Ninguna nota existente cubre «tells de UI generada por LLM»; esta es la primera instancia en el grafo.

## Links
- relates_to → [[claude-code-system-prompt-sin-datos-de-eficacia]]
- relates_to → [[afirmacion-de-capacidad-desde-fragmento-de-una-linea]]
