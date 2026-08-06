---
tags:
  - patron
estado: stub
---
# Normas obligatorias

> Toda norma de obligado cumplimiento se implementa dos veces: como instrucción y como Gate que comprueba que se cumple.

## Problema

Cuando implementamos instrucciones o Normas dentro de un [[Flow]], no todas tienen el mismo peso. Algunas son recomendaciones y otras son invariantes del método. Una norma que solo existe como instrucción en un Agente depende de que el Agente la respete: es una convención, no una garantía.

<!-- pendiente: la formulación original anunciaba varias categorías de norma y solo
definió "obligatorias". Falta cerrar el resto de categorías. Ver Temas pendientes. -->

## Solución

Las normas obligatorias se implementan por duplicado:

| Cara | Dónde vive | Qué hace |
|------|------------|----------|
| **Aplicación** | Regla, Agente o [[Plantilla]] | Dice qué hay que hacer |
| **Comprobación** | [[Check]] dentro de un [[Gate]] | Verifica que se ha hecho |

Sin la segunda cara, la norma no es obligatoria: es una preferencia.

## Reparto de responsabilidades

| Va en la instrucción | Va en el Check |
|----------------------|----------------|
| Formular la norma en positivo, donde se aplica | Emitir veredicto determinista sobre el [[Activo]] |
| Explicar el porqué, para que se aplique con criterio | Bloquear el avance si no se cumple |

## Convenciones

1. Ninguna norma se declara obligatoria sin nombrar el Check que la comprueba.
2. Si una norma no admite verificación determinista, no es obligatoria: es una recomendación, y se documenta como tal.

## Verificación

El propio patrón es verificable a nivel de flow: cada norma marcada como obligatoria tiene un Check asociado, y cada Check está asignado a un Gate.

## Ventajas

- **Distinción honesta** — separa lo que el método garantiza de lo que solo sugiere
- **Sin normas huérfanas** — obliga a decidir, al escribir la norma, si de verdad es exigible

## Modos de fallo

- **Norma sin Check.** Queda como decoración: aparenta exigencia y no la tiene.
- **Inflación de obligatorias.** Si todo es obligatorio, cada Gate acumula Checks y el flow se atasca. Ver el principio de valor por defecto del [[Manifesto|manifiesto]].

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[Check]] | Es la cara verificable de la norma |
| [[Gate]] | Es donde corre el Check |
| [[plantilla-autoinstruida\|Plantilla autoinstruida]] | Aporta una norma obligatoria: el Activo no contiene comentarios de instrucción |
| [[resolucion-diferida\|Resolución diferida]] | Aporta otra: ningún Activo aprobado contiene marcas sin resolver |
