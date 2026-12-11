---
id: datasette-llama-server-mac-bundle-uvx-un-comando
title: 'datasette-llama-server-mac: binario macOS precompilado para arrancar el stack
  con un `uvx`'
type: concept
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-12-11'
updated: '2026-12-11'
sources:
- 193b34dce4625083
tags:
- datasette
- empaquetado
- reproducibilidad
- macos
base_confidence: 0.42
half_life_days: 180
last_reinforced: '2026-12-11'
provenance:
  scale: S
  query: null
links:
- to: datasette-llama-server-plugin
  type: relates_to
- to: local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas
  type: relates_to
- to: datasette-llama-server-mac-es-alpha-y-plataforma-especifica
  type: contradicts
---

## What it is
`datasette-llama-server-mac` 1.1.1a0 empaqueta un binario `llama-server` de macOS compilado para que todo el stack Datasette + Datasette Agent + llama-server arranque con un solo comando `uvx --with ...`. El empaquetado se construyó explícitamente para hacer reproducible el vídeo demo con un comando.

## Evidence
- El paquete incluye un binario `llama-server` de macOS precompilado para que un único comando `uvx` arranque Datasette + Datasette Agent + llama-server — source: 193b34dce4625083
- El empaquetado se hizo específicamente para que el vídeo demo sea reproducible con un comando — source: 193b34dce4625083

## Why it matters
El patrón de publicar stacks de LLM local como bundles `uvx` de un solo comando —incluyendo el binario de plataforma— es replicable para hacer demos y onboarding reproducibles en un equipo chico. Baja el coste de setup que de otro modo bloquea la experimentación.

Se relaciona con `datasette-llama-server-plugin` porque empaqueta el mismo stack. Conecta con `local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas`: la reproducibilidad de un comando reduce el coste de setup, aunque el ángulo de docencia entry-level queda fuera de este brief. Contradice a `datasette-llama-server-mac-es-alpha-y-plataforma-especifica`: es alpha y específico de macOS, así que portabilidad y mantenimiento frente a los cambios de llama.cpp aguas arriba son riesgos reales.

## Links
- relates_to → [[datasette-llama-server-plugin]]
- relates_to → [[local-llm-como-sandbox-de-docencia-sin-api-keys-ni-cuotas]]
- contradicts → [[datasette-llama-server-mac-es-alpha-y-plataforma-especifica]]
