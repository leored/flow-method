---
tags:
  - patron
estado: activo
---
# Resolución diferida

> Quien escribe no resuelve la referencia: deja una marca. Una pasada posterior la resuelve mecánicamente y la juzga semánticamente.

## Problema

Escribir es local: un párrafo, una sección. Resolver una referencia es global: exige el catálogo completo de requisitos, las fuentes originales, los demás documentos del [[Flow]].

Forzar la resolución en el momento de escribir es caro, y es exactamente donde el modelo alucina. Presionado por producir una cita completa que no tiene delante, el agente inventa *"artículo 34.2 de la Ley 9/2017"*. Un humano con prisa hace lo mismo de memoria.

Y hay un problema anterior: **una afirmación en prosa no admite [[Check]] determinista.** No existe forma de dar pass/fail a "el texto está respaldado". Una cita inventada y una cita real son, sobre el papel, el mismo objeto: texto.

## Solución

Quien escribe no resuelve. Deja una **marca tipada** — una deuda declarada, localizable por un script — y la resolución ocurre en una pasada posterior que sí tiene contexto global.

La pasada aplica [[reparto-codigo-juicio|Reparto código/juicio]] a través del tiempo. El paso determinista envuelve al agente por los dos lados:

| Paso | Ejecutor | Qué hace |
|------|----------|----------|
| **Marcar** | Agente o humano, al escribir | Decisión semántica mínima: "esto necesita respaldo", "esto apunta a REQ-001" |
| **Resolver** | Script, idempotente | Recoge todas las marcas y resuelve lo mecánico: ¿existe el identificador? ¿en qué documento? ¿responde la fuente? Descarta lo irresoluble sin gastar un token |
| **Juzgar** | Agente | Solo sobre lo que sobrevivió: ¿la fuente sostiene lo que el documento afirma? |
| **Verificar** | Script, idempotente | Ninguna referencia llega al Activo sin comprobar que resuelve |

El orden no es indiferente. El paso determinista va donde puede **reducir o refutar** el trabajo del agente: antes, construyendo la lista de trabajo y matando las referencias imposibles; después, comprobando que lo publicado es real. Nunca en lugar del agente.

### Tipos de marca

Cada tipo de deuda es una marca con su propio resolutor:

| Marca | Deuda | Resolución mecánica | Juicio semántico |
|-------|-------|---------------------|------------------|
| `[VERIFICAR]` | Afirmación sin respaldo: un dato económico, una referencia legal | Localizar la fuente candidata | ¿La fuente sostiene la afirmación? |
| `REQ-001`, `ANS-003` | Referencia a un elemento trazable que vive en otro documento | ¿Existe el identificador? ¿dónde? | ¿El uso es coherente con el enunciado del requisito? |

## Reparto de responsabilidades

| Va en el script | Va en el agente |
|-----------------|-----------------|
| Encontrar todas las marcas del documento | Decidir que una afirmación necesita respaldo |
| Resolver identificadores contra el catálogo | Contrastar el contenido con la fuente |
| Descartar lo que no resuelve, antes de gastar juicio | Emitir veredicto: correcto, dudas o incorrecto |
| Construir el enlace y comprobar que resuelve | Redactar la salvedad cuando el veredicto es "dudas" |
| Contar las marcas pendientes | — |

## Convenciones

1. **La marca es sintáctica y única por tipo.** Un script tiene que poder encontrarlas todas con una expresión regular. Si la sintaxis admite variantes, el recuento miente.
2. **Quien marca no resuelve.** El resolutor es una ejecución separada, con otro conjunto de inputs: las fuentes. Si el mismo agente puede poner la marca y limpiarla en la misma pasada, se absuelve solo y el patrón se desmonta.
3. **El script envuelve al agente**, antes y después. La pasada previa evita gastar juicio en referencias que nunca iban a resolver; la posterior es la que garantiza que ninguna referencia inventada llega al documento.
4. **La pasada es idempotente y convergente.** Corre muchas veces sobre el mismo documento a lo largo de su vida; dos ejecuciones seguidas sobre el mismo contenido no cambian nada.
5. **La marca resuelta no desaparece:** se sustituye por su forma resuelta más su [[Traza]] — qué fuente, qué veredicto, cuándo. Borrarla pierde la auditoría de qué se verificó.
6. **Veredicto ternario en el juicio, binario en el Check.** El agente distingue correcto / dudas / incorrecto. "Dudas" escala a un humano; no bloquea en silencio ni se cuenta como resuelto.

## Verificación

Norma obligatoria: **ningún [[Activo]] con `estado: aprobado` contiene marcas sin resolver.**

El [[Check]] cuenta marcas. Cero pendientes, pass. Es determinista porque pregunta por el recuento, no por la calidad del juicio: el veredicto semántico es ternario, pero el Check es binario y no tiene que valorar nada.

Las marcas con veredicto "dudas" no cuentan como resueltas. Requieren un Check de aprobación humana en el mismo [[Gate]], que es lo que impide que una duda se cierre sola.

## Ventajas

- **La alucinación se vuelve visible** — una cita inventada en prosa es indistinguible de una real; con marca, es un token que se cuenta y se bloquea
- **Escritura barata** — el autor no interrumpe la redacción para irse a buscar fuentes
- **Contexto adecuado** — la resolución ocurre donde está la información, no donde está la frase
- **Verificabilidad** — convierte "confía en el modelo" en un recuento

## Modos de fallo

- **Autoabsolución.** El agente marca y limpia en la misma ejecución. Es el fallo más frecuente y el más silencioso: todo parece verificado.
- **Ceremonia vacía.** Sin una fuente de verdad contra la que resolver o refutar, la marca es un TODO disfrazado. El patrón solo aplica donde existe catálogo, fuente o documento contra el que contrastar.
- **Marca ambigua.** Si la sintaxis tiene variantes, el script pierde ocurrencias y el recuento da cero cuando quedan marcas. Es peor que no tener marcas: produce falsa seguridad.
- **Deuda acumulada.** Si ningún Gate obliga a cerrar las marcas, el documento avanza con la deuda dentro y el patrón solo ha añadido ruido al texto.

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[reparto-codigo-juicio\|Reparto código/juicio]] | Este patrón es su especialización a través del tiempo |
| [[Check]] | La marca es lo que hace posible un veredicto determinista sobre una afirmación en prosa |
| [[Gate]] | Es donde se comprueba que no queda deuda sin resolver |
| [[Traza]] | Cada marca resuelta deja registro de qué se verificó y contra qué |
| [[normas-obligatorias\|Normas obligatorias]] | "Ningún Activo aprobado contiene marcas sin resolver" es una de ellas |
