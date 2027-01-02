---
id: pipeline-amenaza-descubrimiento-verificacion-triage-patch-como-flujo-de-seguridad
title: 'Pipeline «threat model → discover → verify → triage → patch»: flujo de seguridad
  propuesto, no validado como estándar'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2027-01-02'
updated: '2027-01-02'
sources:
- sig-1319d95f1a82
- b8a2ffe60796b1b8
tags:
- security
- agents
- workflow
- code-review
base_confidence: 0.4
half_life_days: 180
last_reinforced: '2027-01-02'
provenance:
  scale: S
  query: null
links:
- to: harness-agentico-de-seis-pasos-para-asegurar-codigo
  type: relates_to
- to: eval-discipline-como-capa-de-medicion-del-trabajo-con-agentes
  type: relates_to
- to: afirmar-practica-desde-ausencia-de-contenido-en-feed-de-releases
  type: contradicts
---

## What it is
Un flujo de revisión de seguridad asistida por LLM se describe como: construir un threat model, descubrir vulnerabilidades, verificar, triage y parchear. La forma operativa es directamente reusable como artefacto de liderazgo (checklist de revisión de cambios generados por IA) y como estructura para enseñar a auditar código generado. El crítico advierte que se afirma como «estándar» sin demostrar que lo sea ni que sea efectivo.

## Evidence
- «build a threat model, discover vulnerabilities, verify, triage, and patch» — source: b8a2ffe60796b1b8
- La pieza es una superficie de la misma tesis de framing agéntico, sin medición ni metodología — source: sig-1319d95f1a82

## Why it matters
La revisión de seguridad es la aplicación más acotada y con output verificable (un parche) y failure mode obvio, lo que la hace un lugar más seguro para construir fluidez de equipo que la generación abierta. Pero la forma del pipeline es una propuesta, no una práctica validada.

Se relaciona con `harness-agentico-de-seis-pasos-para-asegurar-codigo` (otro harness ordenado de pasos) y con `eval-discipline-como-capa-de-medicion-del-trabajo-con-agentes`. Contradice la presunción de `afirmar-practica-desde-ausencia-de-contenido-en-feed-de-releases` en el sentido de que aquí hay un procedimiento nombrado; pero el crítico niega que esté demostrado como estándar o efectivo.

## Links
- relates_to → [[harness-agentico-de-seis-pasos-para-asegurar-codigo]]
- relates_to → [[eval-discipline-como-capa-de-medicion-del-trabajo-con-agentes]]
- contradicts → [[afirmar-practica-desde-ausencia-de-contenido-en-feed-de-releases]]
