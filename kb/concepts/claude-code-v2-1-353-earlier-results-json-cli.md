---
id: claude-code-v2-1-353-earlier-results-json-cli
title: 'Claude Code v2.1.353: campo `earlier_results` en `claude -p --output-format
  json`'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-19'
updated: '2026-12-19'
sources:
- 1a3387bdcae23005
tags:
- claude-code
- changelog
- cli
- json
- multi-turn
base_confidence: 0.3
half_life_days: 180
last_reinforced: '2026-12-19'
provenance:
  scale: S
  query: null
links:
- to: claude-code-v2-1-353-skills-desde-mcp-servers-ga
  type: relates_to
---

## What it is
`claude -p --output-format json` añade `earlier_results`, que devuelve las respuestas de turnos previos cuando trabajo en segundo plano dispara un nuevo turno.

## Evidence
- «`claude -p --output-format json` gained an `earlier_results` field returning the answers of earlier turns when background work starts another turn» — source: 1a3387bdcae23005

## Why it matters
Permite a automatizaciones scripteadas de varios turnos retener contexto previo, relevante para corridas repetibles tipo CI más que para uso interactivo. Sin medición de utilidad.

Es otra pieza del mismo changelog v2.1.353 y comparte con `claude-code-v2-1-353-skills-desde-mcp-servers-ga` el estatus de release note sin argumento.

## Links
- relates_to → [[claude-code-v2-1-353-skills-desde-mcp-servers-ga]]
