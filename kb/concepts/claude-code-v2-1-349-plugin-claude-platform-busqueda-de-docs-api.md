---
id: claude-code-v2-1-349-plugin-claude-platform-busqueda-de-docs-api
title: 'Claude Code v2.1.349: plugin integrado «Claude Platform» que busca la documentación
  de la API mientras construyes'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-17'
updated: '2026-12-17'
sources:
- a6bdb600cb03edfb
tags:
- claude-code
- release-note
- retrieval
base_confidence: 0.2
half_life_days: 180
last_reinforced: '2026-12-17'
provenance:
  scale: S
  query: null
links:
- to: claude-code-v2-1-349-changelog-de-release-singleton
  type: derived_from
---

## What it is
Claude Code v2.1.349 añade un plugin integrado llamado «Claude Platform» que indexa y busca la documentación de la API de Claude durante la construcción. Está disponible en Pro, Max y Ultra en sesiones de terminal interactivas y se puede desactivar con /plugin.

## Evidence
- Se añadió un plugin integrado «Claude Platform» que busca la documentación de la API de Claude mientras construyes, disponible en Pro/Max/Ultra en terminal interactivo y desactivable con /plugin — source: a6bdb600cb03edfb

## Why it matters
Es un ejemplo más de assistance grounded en documentación dentro de la herramienta: el paquete de docs de API entra en el contexto del agente en lugar de pedirlo manualmente. No hay medición de si reduce errores, context-switching ni tiempo de tarea.

Deriva del changelog de v2.1.349; es un caso concreto de la tendencia a retrieval dentro de la herramienta que el analista anotó pero no la evidencia que la sostenga.

## Links
- derived_from → [[claude-code-v2-1-349-changelog-de-release-singleton]]
