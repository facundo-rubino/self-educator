---
id: coste-por-tarea-como-palanca-de-presupuesto-en-flujos-agenticos
title: Re-correr los baselines propios de coste por tarea antes de adoptar el titular
  del agregador
type: question
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-22'
updated: '2026-12-22'
sources:
- ccd002d0039fa9e7
- 4e68712e63bc45c4
tags:
- presupuesto
- agents
- cost-per-task
- evaluation
base_confidence: 0.3
half_life_days: 120
last_reinforced: '2026-12-22'
provenance:
  scale: S
  query: null
links:
- to: coste-por-tarea-no-es-precio-por-token
  type: relates_to
- to: presupuesto-vs-cuota-como-primitiva-de-diseno-de-agente
  type: relates_to
---

## What it is
Pregunta abierta que el clúster plantea sin responder: si el «half the cost per task» de Opus 5.6 transfiere a los workloads propios de agentic coding, revisión de código en contexto largo, y asistentes de estudio/docencia de un lead-dev. El dato es del task mix de Artificial Analysis, no del propio.

## Evidence
- Opus 5.6 #1 en Artificial Analysis a menos de la mitad del Cost per Task frente a Fable 5.2 — source: ccd002d0039fa9e7
- Opus 5.6 es el Opus por defecto en la mayoría de planes, con 1M de contexto y $4/$20 por Mtok — source: 4e68712e63bc45c4

## Why it matters
Si la cifra se sostuviera, el coste de correr loops agénticos, revisión con contexto largo y asistentes de estudio baja de forma material sin cambio en precios de lista. La conclusión operativa es re-baselinear con un task mix propio en vez de confiar en el índice del agregador — pero el clúster no trae ninguna medición de workload de agente ni de docencia, así que la transferencia es hipótesis.

Se apoya en `coste-por-tarea-no-es-precio-por-token` como la razón de por qué no basta con leer el precio. Toca a `presupuesto-vs-cuota-como-primitiva-de-diseno-de-agente`: un modelo de coste por tarea es una primitiva de diseño, y su magnitud no es transferible desde el task mix de un tercero.

## Links
- relates_to → [[coste-por-tarea-no-es-precio-por-token]]
- relates_to → [[presupuesto-vs-cuota-como-primitiva-de-diseno-de-agente]]
