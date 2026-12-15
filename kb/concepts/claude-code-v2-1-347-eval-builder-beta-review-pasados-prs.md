---
id: claude-code-v2-1-347-eval-builder-beta-review-pasados-prs
title: 'Claude Code v2.1.347: `/eval-builder` (beta) prueba `/code-review` contra
  PRs pasados'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-15'
updated: '2026-12-15'
sources:
- 5fa10795420207e9
tags:
- claude-code
- eval-builder
- code-review
- release
- single-source
base_confidence: 0.35
half_life_days: 180
last_reinforced: '2026-12-15'
provenance:
  scale: S
  query: null
links:
- to: claude-code-v2-1-347-singleton-changelog-engagement-cero
  type: derived_from
- to: changelog-de-release-como-senal-de-craft-y-tooling-no-de-practica-medida
  type: relates_to
- to: anthropic-claude-code-eval-tooling-build-eval-hill-climb
  type: relates_to
---

## What it is
Claude Code v2.1.347 añade `/eval-builder` en beta (planes de pago de Claude) para testear `/code-review` contra los pull requests pasados del usuario y reportar si un cambio en `REVIEW.md` ayuda. Convierte la calidad de revisión en algo potencialmente medible contra el corpus histórico de PRs del propio dev, con un archivo de convención escrito como variable.

## Evidence
- `/eval-builder` añadido en beta sobre planes de pago: prueba `/code-review` contra PRs pasados y determina si un cambio en `REVIEW.md` ayuda — source: 5fa10795420207e9
- El documento es un changelog v2.1.347 con source RSS y engagement=0 — source: 5fa10795420207e9

## Why it matters
Sugiere un patrón de tooling de revisión: adjuntar ejemplos concretos (PRs) y un archivo de convención (`REVIEW.md`), y medir si la calidad mejora, en lugar de afinar prompts a ojo. La misma inversión podría servir para docencia: el archivo de convención y el problem set de un aprendiz como objetivo de scoring.

La nota existe solo por el changelog de fuente única (ver `claude-code-v2-1-347-singleton-changelog-engagement-cero`). Se relaciona con el tooling de evals `build_eval`/`hill-climb` documentado antes para Claude Code (`anthropic-claude-code-eval-tooling-build-eval-hill-climb`) y con la lectura de changelogs como señal de craft, no de práctica medida.

## Links
- derived_from → [[claude-code-v2-1-347-singleton-changelog-engagement-cero]]
- relates_to → [[changelog-de-release-como-senal-de-craft-y-tooling-no-de-practica-medida]]
- relates_to → [[anthropic-claude-code-eval-tooling-build-eval-hill-climb]]
