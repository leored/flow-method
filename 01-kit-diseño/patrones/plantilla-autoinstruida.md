---
tags:
  - patron
estado: activo
---
# Plantilla autoinstruida

> Las instrucciones de generación de un Activo viven como comentarios dentro de la propia Plantilla, no en el componente que la utiliza.

## Problema

Cuando un Agente, Skill o Comando genera un [[Activo]] a partir de una [[Plantilla]] (`*.template.md`), las instrucciones de generación tienen que vivir en algún sitio. Si viven en el Agente o la Skill:

- Ocupan contexto siempre, aunque en esa sesión no se genere el Activo
- Evolucionan separadas de la Plantilla: cada cambio en el entregable obliga a tocar el [[Agent Harness]]
- Son invisibles para el humano que genera el documento manualmente

## Solución

Las instrucciones se embeben como comentarios HTML junto a la sección que gobiernan:

```markdown
## Análisis de viabilidad
<!-- instrucción: Evalúa viabilidad técnica y económica por separado.
Cierra con un veredicto explícito: viable / viable con condiciones / no viable.
No incluyas estimaciones de coste sin fuente. -->
```

Los comentarios son invisibles en la vista renderizada (Obsidian y el formato del cliente) y solo entran en contexto cuando el Agente lee la Plantilla para generar el Activo. Es el mismo principio de divulgación progresiva con el que se diseñan las Skills: el conocimiento se carga bajo demanda.

## Reparto de responsabilidades

| Va en la Plantilla | Va en la Skill / Agente |
|--------------------|-------------------------|
| Reglas de contenido: tono, qué incluye cada sección, criterios de calidad | Orquestación: cuándo se genera, con qué inputs |
| Ejemplos de secciones bien resueltas | Dónde se guarda el Activo resultante |
| Longitudes y formatos esperados | Qué [[Gate]] valida el resultado |

## Convenciones

1. Sintaxis única: `<!-- instrucción: ... -->`
2. Cada comentario junto a la sección que gobierna, no en un bloque monolítico al inicio
3. Las reglas transversales a varias Plantillas (idioma, tono general) no se duplican: viven como Regla del flow (`rules/`)

## Verificación

Norma obligatoria con su [[Check]]: el Activo generado no contiene ningún comentario de instrucción. El veredicto es determinista — es una búsqueda de `<!-- instrucción:` sobre el Activo producido.

## Ventajas

- **Contexto bajo demanda** — el Agente solo carga las instrucciones cuando genera el documento
- **Co-evolución** — Plantilla e instrucciones versionan juntas, sin tocar Agentes ni Skills
- **Simetría humano/IA** — quien rellena la Plantilla a mano recibe exactamente la misma guía

## Modos de fallo

- **Plantillas que son Skills encubiertas.** Si la frontera del reparto se difumina y la Plantilla empieza a decidir cuándo se genera el Activo o dónde se guarda, ha dejado de ser una Plantilla.
- **Instrucción filtrada al entregable.** El comentario es invisible al renderizar, pero no al convertir a otros formatos según la herramienta. De ahí que el Check sea obligatorio y no opcional.

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[Plantilla]] | Es el objeto que aloja las instrucciones |
| [[Activo]] | Es lo que se genera a partir de la Plantilla |
| [[Agent Harness]] | Este patrón reduce lo que hay que mantener en él |
| [[normas-obligatorias\|Normas obligatorias]] | "El Activo no contiene comentarios de instrucción" es una de ellas |
