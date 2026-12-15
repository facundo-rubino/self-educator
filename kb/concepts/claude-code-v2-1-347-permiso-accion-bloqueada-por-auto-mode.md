---
id: claude-code-v2-1-347-permiso-accion-bloqueada-por-auto-mode
title: 'Claude Code v2.1.347: prompt de permiso cuando auto mode bloquea una acción
  necesaria'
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
- permisos
- auto-mode
- release
- single-source
base_confidence: 0.35
half_life_days: 180
last_reinforced: '2026-12-15'
provenance:
  scale: S
  query: null
links:
- to: claude-code-v2-1-347-eval-builder-beta-review-pasados-prs
  type: relates_to
- to: claude-code-v2-1-347-singleton-changelog-engagement-cero
  type: derived_from
- to: claude-code-v2-1-328-modo-auto-por-defecto-en-proveedores-cloud
  type: relates_to
---

## What it is
Claude Code v2.1.347 añade un prompt que aparece cuando auto mode bloquea una acción que el agente necesita y el agente se detiene sin ella. En terminal, `ctrl+x y` siempre permite el comando y `ctrl+x o` lo permite una vez.

## Evidence
- Prompt añadido para permitir una acción bloqueada por auto mode, mostrado cuando el agente se detiene sin ella; en terminal `ctrl+x y` permite siempre y `ctrl+x o` permite una vez — source: 5fa10795420207e9
- Entry de changelog v2.1.347, fuente RSS, engagement=0 — source: 5fa10795420207e9

## Why it matters
La ergonomía de la frontera de permiso (`permitir siempre` vs `permitir una vez`) es una decisión de política, no un hábito por desarrollador. Un líder que estandariza el uso de agentes en un equipo chico debería codificar cuándo va cada atajo. También sugiere que las corridas autónomas se esperan largas: la supervisión se corre de mirar paso a paso a revisar checkpoints.

Se apoya en la misma entrada de release única (`claude-code-v2-1-347-singleton-changelog-engagement-cero`) y en el cambio a auto mode por defecto documentado en la v2.1.328 (`claude-code-v2-1-328-modo-auto-por-defecto-en-proveedores-cloud`).

## Links
- relates_to → [[claude-code-v2-1-347-eval-builder-beta-review-pasados-prs]]
- derived_from → [[claude-code-v2-1-347-singleton-changelog-engagement-cero]]
- relates_to → [[claude-code-v2-1-328-modo-auto-por-defecto-en-proveedores-cloud]]
