---
id: llm-ui-smells-sin-linea-base-humana-como-heuristica-no-defecto
title: 'Los «smells» son heurísticas sin línea base humana: penalizarlos puede rechazar
  convenciones legítimas'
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
- heuristica
- calidad
- review
- sesgo
base_confidence: 0.12
half_life_days: 120
last_reinforced: '2026-12-07'
provenance:
  scale: S
  query: null
links:
- to: llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia
  type: supports
---

## What it is
No hay comparación con UI escrita por humanos que establezca que los tells distinguen output agéntico de output convencional. Un «smell» es una heurística, no un defecto: penalizar tells estilísticos puede rechazar convenciones de diseño legítimas o castigar output meramente convencional.

## Evidence
- El claim presenta la lista como universalmente reconocible («everyone is familiar»), sobre un contexto nicho, específico de herramienta, en inglés y de UI web — source: e028f1db21539ef8
- No se ofrece frecuencia medida ni comparación con output humano — source: e028f1db21539ef8

## Why it matters
Codificar estos tells en un rúbrica de revisión convierte gusto personal en criterio aparentemente objetivo. Si se adopta sin calibrar, un equipo puede rechazar decisiones de diseño válidas por parecerse a un tell.

Directamente derivada de la nota principal de tells; es la advertencia operativa para quien intente convertir la observación en checklist de equipo.

## Links
- supports → [[llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia]]
