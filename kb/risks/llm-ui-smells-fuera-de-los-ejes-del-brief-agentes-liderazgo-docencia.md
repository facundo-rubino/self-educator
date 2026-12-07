---
id: llm-ui-smells-fuera-de-los-ejes-del-brief-agentes-liderazgo-docencia
title: «LLM UI smells» no cubre los ejes del brief de agentes, liderazgo ni docencia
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
- brief
- ui-design
- tangencial
- docencia
base_confidence: 0.12
half_life_days: 120
last_reinforced: '2026-12-07'
provenance:
  scale: S
  query: null
links:
- to: llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia
  type: supports
- to: tooltip-accessibility-fuera-de-ejes-del-brief
  type: relates_to
---

## What it is
El tema del clúster es diseño de UI y estilística de output generado. El puente hacia el brief (revisión y mentoría de output agéntico; entrenar la discriminación de estudiantes entre output plausible y decisión de diseño deliberada) es un encuadre de valor del analista, no un hallazgo del documento.

## Evidence
- El documento trata de tells de UI generada por LLM, sin discusión de estimación, secuenciación, liderazgo de equipos ni docencia — source: e028f1db21539ef8
- El post solo menciona «herramientas como Claude para trabajo de UI»; no describe práctica de equipo ni de aula — source: e028f1db21539ef8

## Why it matters
Tratar «revisar smells» como habilidad de revisión y mentoría es una recomendación derivada, no evidencia. Compilarlo como hallazgo sobre liderazgo o docencia inflaría el grafo con un puente que la fuente no sostiene.

Mismo modo de fallo que la accesibilidad de tooltips y otros clústeres de craft táctico: relevancia lateral al brief que se convierte en nota de riesgo explícita para no contaminar el cupo.

## Links
- supports → [[llm-ui-smells-tells-estilisticos-anunciados-sin-metodologia]]
- relates_to → [[tooltip-accessibility-fuera-de-ejes-del-brief]]
