---
id: claude-code-changelogs-v2-1-336-relevance-1-00-como-artefacto-del-scorer
title: 'relevance 1.00 en los changelogs de Claude Code v2.1.336/v2.1.331: artefacto
  del scorer'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-04'
updated: '2026-12-04'
sources:
- a792ff06fb5ee890
- c7226d7faec92965
tags:
- claude-code
- pipeline
- scoring
base_confidence: 0.5
half_life_days: 120
last_reinforced: '2026-12-04'
provenance:
  scale: S
  query: null
links:
- to: claude-code-v2-1-336-y-v2-1-331-changelogs-sin-contenido-sobre-practica
  type: supports
- to: relevance-1-00-por-keyword-matching-no-por-ajuste-tematico
  type: supports
---

## What it is
El clúster recibe relevance 1.00 con novelty 0.10 mientras su contenido es plumbing de release. El propio pipeline que asigna la relevance es el que se usa para concluir que el clúster es falso positivo: citar ese score como respaldo es circular. El solapamiento es léxico («Code Mode», «AI agents»), no temático.

## Evidence
- El clúster puntúa relevance 1.00 y novelty 0.10 sobre dos changelogs de producto — source: a792ff06fb5ee890, c7226d7faec92965
- Los nombres de feature (Code Mode, hooks, status line) son ambiguos y el changelog no explica comportamiento, calidad ni uso apropiado — source: a792ff06fb5ee890, c7226d7faec92965

## Why it matters
Confiar en la relevance 1.00 para promover este clúster desperdicia capacidad de analista y contamina la KB acumulativa. La conclusión honesta es un resultado nulo (fuera de alcance, sin señal), no un hallazgo con confianza alta.

Sostiene (supports) la nota de que los changelogs no aportan práctica, y coincide con el riesgo general ya registrado de que relevance 1.00 refleja keyword matching (supports).

## Links
- supports → [[claude-code-v2-1-336-y-v2-1-331-changelogs-sin-contenido-sobre-practica]]
- supports → [[relevance-1-00-por-keyword-matching-no-por-ajuste-tematico]]
