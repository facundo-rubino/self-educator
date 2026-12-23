---
id: llm-anthropic-0-32-relevance-1-00-artefacto-de-keyword-matching
title: 'Relevance 1.00 en llm-anthropic 0.32: artefacto de keyword matching sobre
  «llm-anthropic»'
type: risk
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-23'
updated: '2026-12-23'
sources:
- eae5c43b75a77e3a
tags:
- scoring
- falso-positivo
- pipeline
base_confidence: 0.7
half_life_days: 120
last_reinforced: '2026-12-23'
provenance:
  scale: S
  query: null
links:
- to: llm-anthropic-0-32-changelog-de-release-no-es-evidencia-de-practica
  type: supports
- to: relevance-1-00-por-keyword-matching-no-por-ajuste-tematico
  type: derived_from
- to: llm-anthropic-0-29-topic-match-espurio-por-vocabulario
  type: relates_to
---

## What it is
La relevancia alta del clúster de `llm-anthropic 0.32` refleja el match léxico del token `llm-anthropic` frente al topic, no cobertura temática. El propio informe identifica el score de 1.00 como artefacto de keyword matching y clasifica el veredicto como WEAK.

## Evidence
- «High relevance score (1.00) likely reflects keyword matching on 'llm-anthropic' rather than genuine topical coverage, creating a false-positive cluster» — source: eae5c43b75a77e3a
- El crítico concluye que la confianza de 0.32 es artefacto del mapeo topic-keyword y ajusta a 0.08: «Nothing here would survive removal of the keyword bridge» — source: eae5c43b75a77e3a

## Why it matters
Un clúster puede sobrevivir al filtro determinista solo por el nombre del paquete. Verificar el contenido antes de compilar un claim evita propagar falsos positivos aguas abajo.

Es un caso más del patrón `relevance-1-00-por-keyword-matching-no-por-ajuste-tematico` y del `llm-anthropic-0-29-topic-match-espurio-por-vocabulario`. Sostiene directamente a `llm-anthropic-0-32-changelog-de-release-no-es-evidencia-de-practica`.

## Links
- supports → [[llm-anthropic-0-32-changelog-de-release-no-es-evidencia-de-practica]]
- derived_from → [[relevance-1-00-por-keyword-matching-no-por-ajuste-tematico]]
- relates_to → [[llm-anthropic-0-29-topic-match-espurio-por-vocabulario]]
