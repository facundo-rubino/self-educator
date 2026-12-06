---
id: datasette-llm-0-2a0-subcomando-datasette-llm
title: datasette-llm 0.2a0 registra un subcomando `datasette llm` dentro de Datasette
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
- llm
- cli
- configuracion
- packaging
base_confidence: 0.3
half_life_days: 180
last_reinforced: '2026-12-06'
provenance:
  scale: S
  query: null
links:
- to: datasette-llm-0-2a0-alpha-y-release-autopublicado
  type: derived_from
- to: datasette-llm-0-2a0-fuera-de-los-ejes-del-brief
  type: relates_to
- to: mcp-como-infraestructura-de-agentes-relevancia-lateral-al-brief
  type: relates_to
---

## What it is
La versión 0.2a0 de datasette-llm añade un subcomando `datasette llm` que expone los comandos estándar de la CLI de LLM dentro de Datasette. La configuración de proveedor deja de requerir una invocación `llm` separada de nivel superior: una clave se fija con `datasette llm keys set openai`.

## Evidence
- datasette-llm 0.2a0 hace disponibles todos los comandos estándar de LLM bajo `datasette llm`, incluyendo fijar claves con `datasette llm keys set openai` — source: 411aa57abd1cd557

## Why it matters
Colapsa la superficie de configuración de LLM en la CLI de Datasette. Es un cambio ergonómico y de empaquetado, no arquitectónico: no añade capacidades de agente, solo estandariza dónde viven las credenciales dentro de un stack de datos.

Es la nota de contenido fáctico de este clúster. Su lectura está limitada por la nota de riesgo de release alpha y auto-publicado (derived_from), y su conexión con el brief es solo lateral: infraestructura de configuración de tooling LLM, no práctica demostrada (relates_to con la nota de relevancia lateral de MCP como capa de acceso de agentes).

## Links
- derived_from → [[datasette-llm-0-2a0-alpha-y-release-autopublicado]]
- relates_to → [[datasette-llm-0-2a0-fuera-de-los-ejes-del-brief]]
- relates_to → [[mcp-como-infraestructura-de-agentes-relevancia-lateral-al-brief]]
