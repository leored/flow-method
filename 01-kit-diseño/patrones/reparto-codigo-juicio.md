---
tags:
  - patron
estado: activo
---
# Reparto código/juicio

> El agente juzga, la herramienta calcula y verifica. En una misma acción, cada responsabilidad va a su ejecutor natural.

## Problema

La [[guia-diseño-flow|guía de diseño]] plantea la decisión como excluyente: *usar script cuando la tarea es determinista, usar IA cuando requiere comprensión*. En la práctica, muchas acciones no son ni una cosa ni la otra. Contienen las dos.

Valorar el encaje de una oportunidad es el caso típico. Decidir si el cliente encaja exige leer el RFP y aplicar criterio: eso es juicio. Combinar los criterios en una puntuación ponderada es aritmética. Si el agente hace también la aritmética, el total cambia entre ejecuciones y nadie puede reconstruir de dónde salió. Si el script hace también el juicio, no hay juicio: hay una tabla de valores por defecto.

El resultado de no repartir es un [[Activo]] que no es reproducible ni auditable, y sobre el que ningún [[Check]] puede emitir veredicto.

## Solución

Descomponer la acción en dos responsabilidades y asignar cada una a su ejecutor natural:

| Paso | Ejecutor | Qué hace |
|------|----------|----------|
| **Juzgar** | Agente | Interpreta el contenido cualitativo y emite valores para cada criterio, con su justificación |
| **Calcular y verificar** | Script | Combina los valores, comprueba los invariantes y emite el resultado |

La frontera entre los dos es una interfaz explícita: el agente escribe datos estructurados, el script los consume. El script nunca lee prosa.

Implementaciones en `offer-flow`: `fit-scorer`, `billing-plan-calculator`, `economic-offer-validator`.

## Reparto de responsabilidades

| Va en el script | Va en el agente |
|-----------------|-----------------|
| Aritmética, agregación, ponderación | Interpretación del contenido cualitativo |
| Validación de invariantes: totales, rangos, campos obligatorios | Asignación de valor a criterios subjetivos |
| Formato del output | Justificación de cada valor asignado |
| Veredicto determinista | Recomendación, matices y salvedades |

## Convenciones

1. **El agente no calcula el resultado final.** Emite las entradas; el script las combina. Si el agente publica un total, el patrón está roto.
2. **Interfaz estructurada.** El agente escribe YAML o JSON. Un script que parsea texto libre depende de la redacción, y cualquier reformulación lo rompe.
3. **El script es idempotente.** Misma entrada, mismo resultado, siempre.
4. **El script no estima.** Si le falta un dato, falla con un error que nombra el dato ausente. No lo rellena ni lo deduce.
5. **El juicio se registra con su justificación**, no solo con su valor. Un `4` sin razonamiento no es auditable.

## Verificación

Un [[Check]] automático re-ejecuta el script sobre las entradas registradas en el [[Activo]] y compara el resultado con el publicado. Si no coinciden, el Activo fue editado a mano después del cálculo.

El veredicto es determinista por construcción: es una comparación, no una valoración.

## Ventajas

- **Reproducibilidad** — el número no cambia entre ejecuciones ni entre modelos
- **Auditabilidad** — se puede reconstruir cómo se llegó al resultado, entrada por entrada
- **Coste** — el cálculo no consume tokens, y el agente solo gasta contexto en lo que exige criterio
- **Foco** — el agente hace lo que sabe hacer; la aritmética la hace quien no se equivoca

## Modos de fallo

- **Frontera difusa.** El script empieza a corregir entradas, o el agente a redondear totales. Cada uno en su terreno: en cuanto uno invade el del otro, se pierden a la vez la reproducibilidad y el criterio.
- **Script permisivo.** Si acepta entradas incompletas y las completa por su cuenta, deja de ser determinista y el Check deja de significar nada.
- **Interfaz en prosa.** Si el script extrae los valores del texto redactado, el reparto es ficticio: el cálculo depende de cómo escribió el agente.
- **No aplicar cuando** la acción es enteramente mecánica (un script, sin agente) o enteramente interpretativa sin ningún resultado agregable (un agente, sin script). Repartir donde no hay dos naturalezas solo añade una interfaz que mantener.

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[resolucion-diferida\|Resolución diferida]] | Es este mismo reparto aplicado a través del tiempo, con el script a los dos lados del agente |
| [[Check]] | El script es lo que hace posible un veredicto determinista sobre el Activo |
| [[Activo]] | Guarda a la vez las entradas del juicio y el resultado del cálculo |
| [[guia-diseño-flow\|Guía de diseño]] | Matiza su apartado 4.3: script e IA no son alternativas, son capas de una misma acción |
