---
id: datasette-agent-arrastra-datasette-llm-y-llm
title: Instalar Datasette Agent arrastra datasette-llm, que a su vez arrastra LLM
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-06'
updated: '2026-12-06'
sources:
- 411aa57abd1cd557
tags:
- datasette
- dependencias
- llm
- packaging
base_confidence: 0.3
half_life_days: 180
last_reinforced: '2026-12-06'
provenance:
  scale: S
  query: null
links:
- to: datasette-llm-0-2a0-subcomando-datasette-llm
  type: relates_to
- to: dependencia-transitiva-no-declarada-como-fuente-de-rotura-aguas-arriba
  type: relates_to
- to: datasette-llm-0-2a0-alpha-y-release-autopublicado
  type: derived_from
---

## What it is
La instalación de Datasette Agent siempre incorpora datasette-llm como dependencia, y datasette-llm a su vez incorpora la librería LLM. Adoptar Datasette Agent implica por tanto vendorizar LLM de forma transitiva.

## Evidence
- Instalar Datasette Agent siempre arrastra datasette-llm como dependencia, que a su vez arrastra la librería LLM — source: 411aa57abd1cd557

## Why it matters
Una cadena de dependencias no elegida explícitamente condiciona el pinning de versiones en un proyecto. Quien adopte Datasette Agent hereda la versión de LLM que fije datasette-llm, no la que el equipo elija.

Es la segunda aserción del mismo documento que sostiene la nota del subcomando (relates_to). Conecta con el patrón conocido de dependencia transitiva como fuente de rotura aguas arriba (relates_to): la cadena datasette-llm → llm es exactamente el tipo de acoplamiento que ese patrón advierte. Ambas notas comparten la misma debilidad de fuente única, descrita en la nota de riesgo de release alpha.

## Links
- relates_to → [[datasette-llm-0-2a0-subcomando-datasette-llm]]
- relates_to → [[dependencia-transitiva-no-declarada-como-fuente-de-rotura-aguas-arriba]]
- derived_from → [[datasette-llm-0-2a0-alpha-y-release-autopublicado]]
