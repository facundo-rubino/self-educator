---
id: aceptacion-de-criterios-dependientes-de-proveedor-en-features-multimodales
title: Los criterios de aceptación en features multimodales deben ser dependientes
  del proveedor
type: pattern
topic: 'Cómo un dev que lidera proyectos y también enseña a programar hace mejor su
  trabajo: agentes de IA aplicados a programar, gestionar y enseñar, liderazgo técnico
  de equipos chicos (estimación, secuenciamiento, alcance, organización personal),
  oficio de software engineering en general, y productividad y técnicas de estudio.
  # Docencia de programación entry-level se mudó al profile `teaching` de # pogba
  (KB acumulativa aparte); ya no compite por cupo en este brief.'
created: '2026-09-17'
updated: '2026-12-12'
sources:
- 19cb8032958cd964
- d4324dca52ba829d
tags:
- criterios-de-aceptacion
- estimacion
- multimodal
- proveedores
base_confidence: 0.3
half_life_days: 365
last_reinforced: '2026-12-12'
provenance:
  scale: XL
  query: null
links:
- to: divergencia-de-rechazo-nombrar-figuras-publicas-por-proveedor
  type: derived_from
- to: divergencia-de-rechazo-entre-proveedores
  type: relates_to
- to: probe-de-rechazo-por-identidad-en-produccion
  type: relates_to
- to: criterios-de-aceptacion-dependientes-de-proveedor
  type: derived_from
- to: normas-de-uso-de-ia-como-aprendizaje-social-con-cat-hicks
  type: relates_to
---

## What it is
Cuando una feature depende de la respuesta de un modelo multimodal, el criterio de aceptación no puede ser único: debe variar por proveedor porque el comportamiento de rechazo y de identificación difiere entre ellos. El patrón conecta con la discusión de ética y normas de uso de IA.

## Evidence
- El clúster toca ética y normas de IA (externalidades, política de pureza, «hacer la IA aburrida») y el diálogo sobre aprendizaje y ética con la Dra. Cat Hicks — source: d4324dca52ba829d

## Why it matters
Fijar un criterio único obliga a elegir un proveedor como referencia implícita y rompe la feature cuando cambia. Criterios por proveedor hacen explícito el acoplamiento en lugar de esconderlo.

Se deriva del patrón ya existente de criterios de aceptación dependientes de proveedor. Se relaciona con la nota sobre normas de uso de IA como aprendizaje social.

## Links
- derived_from → [[divergencia-de-rechazo-nombrar-figuras-publicas-por-proveedor]]
- relates_to → [[divergencia-de-rechazo-entre-proveedores]]
- relates_to → [[probe-de-rechazo-por-identidad-en-produccion]]
- derived_from → [[criterios-de-aceptacion-dependientes-de-proveedor]]
- relates_to → [[normas-de-uso-de-ia-como-aprendizaje-social-con-cat-hicks]]
