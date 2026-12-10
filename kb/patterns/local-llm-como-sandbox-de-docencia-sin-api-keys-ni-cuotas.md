---
id: local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas
title: Modelos locales como sandbox de demostración de agentes sin API keys ni cuotas
type: pattern
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-10'
updated: '2026-12-10'
sources:
- d985f93e1c9cf96c
tags:
- local-llm
- docencia
- sandbox
- coste
base_confidence: 0.3
half_life_days: 365
last_reinforced: '2026-12-10'
provenance:
  scale: S
  query: null
links:
- to: local-llm-sin-api-hospedada-como-capacidad-concreta
  type: derived_from
- to: local-llm-como-sandbox-docencia-hipotesis-sin-evidencia
  type: relates_to
- to: coste-y-latencia-de-modelos-locales-no-medidos
  type: relates_to
---

## What it is
Si el agente corre sobre un modelo servido localmente, una demostración en clase no necesita claves de API, cupos ni facturación por uso. La barrera de entrada a una demo de agentes cae a instalar un runtime.

## Evidence
- El flujo del plugin corre el modelo localmente y lo expone a Datasette Agent — source: d985f93e1c9cf96c

## Why it matters
El coste por alumno y el riesgo de agotar cuota desaparecen del diseño de un ejercicio. Lo que queda es el coste de hardware, que ya está pagado en el equipo del docente.

Deriva de la capacidad de no exfiltración, aplicada al aula. Es una implicación del analista, no un claim de los documentos: el clúster no describe ningún uso docente.

*Nota de alcance: inferencia desde el mecanismo; el perfil `teaching` absorbe la docencia entry-level y esta nota no compite por ese cupo.*

## Links
- derived_from → [[local-llm-sin-api-hospedada-como-capacidad-concreta]]
- relates_to → [[local-llm-como-sandbox-docencia-hipotesis-sin-evidencia]]
- relates_to → [[coste-y-latencia-de-modelos-locales-no-medidos]]
