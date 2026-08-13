---
tags:
  - indice
---
# Patrones de diseño del Agent Harness

Cuando implementamos un [[Flow]] — cuando pasamos del diseño a la implementación — tenemos que desarrollar un conjunto de elementos que se conocen como [[Agent Harness]]. Los patrones de este directorio son las soluciones recurrentes que aparecen al construirlo.

Un patrón por fichero. Todos comparten la estructura de [[plantilla-patron|plantilla-patron.md]].

## Catálogo

| Patrón | Qué resuelve | Estado |
|--------|--------------|--------|
| [[reparto-codigo-juicio\|Reparto código/juicio]] | Acciones que mezclan cálculo y criterio: el agente juzga, el script calcula y verifica | Activo |
| [[resolucion-diferida\|Resolución diferida]] | Referencias que no se pueden resolver al escribir: se marcan y se resuelven en una pasada posterior | Activo |
| [[plantilla-autoinstruida\|Plantilla autoinstruida]] | Dónde viven las instrucciones de generación de un Activo | Activo |
| [[sello-de-derivacion\|Sello de derivación]] | El derivado guarda la huella de sus fuentes: si la fuente cambia, caduca | Activo |
| [[coherencia-referencial\|Coherencia referencial]] | Un mismo identificador declarado en varios documentos: se comparan inventarios, no contenidos | Activo |
| [[exigencia-de-hechos\|Exigencia de hechos]] | Exigir hechos verificables antes de dejar producir: la búsqueda es lo que cambia el resultado | Activo |
| [[normas-obligatorias\|Normas obligatorias]] | Normas que necesitan un Gate que compruebe que se cumplen | Stub |

## Cómo añadir un patrón

1. Copia `plantilla-patron.md` con nombre en kebab-case: `nombre-del-patron.md`
2. Rellena todas las secciones. Si una no aplica, decláralo en lugar de borrarla
3. Añade la fila al catálogo de arriba
4. Enlaza el patrón desde los conceptos de `specs/00-conceptos/` que toque

## Qué es y qué no es un patrón

Un patrón describe **cómo se implementa** algo dentro de un flow, y es reutilizable entre flows distintos. Se distingue de:

- Un **concepto** (`specs/00-conceptos/`), que define *qué es* algo. Los patrones usan los conceptos, no los redefinen
- Una **decisión de diseño** ([[guia-diseño-flow|guía de diseño]]), que se toma una vez al diseñar el flow
- Un **patrón de FlowApp** ([[Patrones de Diseño]]), que es de interfaz y no de Agent Harness
