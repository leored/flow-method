---
tags:
  - patron
estado: activo
---
# Exigencia de hechos

> Antes de dejar producir, exigir hechos concretos y verificables. Lo que cambia el resultado es la búsqueda, no la pregunta.

## Problema

Un agente produce contenido plausible sin haber mirado el contexto. Sale correcto en la forma y vacío en el fondo: el capítulo genérico, el módulo documentado por lo que su nombre sugiere, la estimación sin comparable.

El [[Gate]] no lo detecta, y eso es lo grave. El [[Activo]] tiene todas sus secciones, sus marcas resueltas y su front-matter completo. Formalmente pasa. El fallo no está en lo que el Activo contiene, sino en lo que su autor no llegó a saber.

Y hay un problema anterior: **preguntarle a un modelo si lo ha hecho bien no funciona.** A *"¿has revisado el contexto?"* la respuesta es siempre que sí. Está verificado experimentalmente. La autoevaluación no cambia lo que se produce, porque no obliga a mirar nada.

## Solución

Denegar el primer intento de producir y exigir hechos verificables. Permitir el reintento cuando estén presentados.

El mecanismo no está en el bloqueo: está en que **para responder hay que ir a buscar**, y esa búsqueda crea contexto que antes no existía. La diferencia medida en pruebas A/B con la misma tarea es de más de dos puntos sobre diez. Los dos resultados funcionan; solo uno es profundo.

| Paso | Ejecutor | Qué hace |
|------|----------|----------|
| **Denegar** | Script, en la primera escritura del Activo | Corta y devuelve la lista de hechos exigidos |
| **Investigar** | Agente | Busca. Es el paso donde ocurre el valor |
| **Presentar** | Agente | Expone los hechos con su referencia localizable |
| **Permitir** | Script | Deja pasar el reintento |

La segunda etapa es la que distingue el patrón. Un control que solo deniega enseña a insistir; uno que dice qué buscar enseña a investigar.

### Qué es un hecho exigible

| Sirve | No sirve |
|-------|----------|
| «Cita el identificador y la sección del documento origen» | «¿Has revisado el documento origen?» |
| «Lista los ficheros que referencian este componente» | «¿Es coherente con el resto?» |
| «Nombra el proyecto comparable y en qué se diferencia» | «¿Está bien dimensionado?» |

Regla para distinguirlos: si el hecho se puede responder sin abrir ningún fichero, no es un hecho exigido — es una pregunta retórica.

### Declaración

En el front-matter de la skill que produce el Activo:

```yaml
---
name: documentar-modulo
exige_hechos:
  - "Lista los servicios que consumen este módulo (busca, no supongas)"
  - "Enumera las funciones o endpoints públicos, con su firma"
  - "Cita el componente de 02-estructura/arquitectura.md al que corresponde"
---
```

### Ejemplo

En un flow de documentación técnica, la skill que documenta un módulo tiene los tres hechos de arriba exigidos.

| Paso | Qué ocurre |
|------|-----------|
| El agente intenta escribir el Activo | Se deniega. Recibe los tres hechos |
| Busca los consumidores | Descubre tres servicios, uno fuera del alcance documentado |
| Enumera los endpoints | Descubre dos marcados como deprecados que la arquitectura no menciona |
| Presenta los hechos | Se permite el reintento |
| Escribe | La documentación incluye los tres consumidores y abre una discrepancia con la arquitectura |

El valor está en el segundo y tercer paso. **La discrepancia con la arquitectura no la habría encontrado nadie:** no es un fallo del Activo que se estaba escribiendo, es un fallo de uno que ya estaba aprobado. Aparece porque alguien tuvo que ir a mirar.

Dónde ponerlo en ese mismo flow:

| Skill | ¿Exige hechos? | Por qué |
|-------|----------------|---------|
| Documentar un módulo | Sí | Es donde el agente generaliza |
| Escribir la guía de operación | Sí | Ídem, y además cruza varios módulos |
| Generar el índice | No | Mecánico: deriva de lo que ya hay |
| Compilar el entregable | No | Transformación de formato |

Dos de cuatro. Aplicarlo a las cuatro convertiría cada paso en un trámite y el agente aprendería a responder por cumplir.

## Reparto de responsabilidades

| Va en el script | Va en el agente |
|-----------------|-----------------|
| Detectar la primera escritura del Activo | Buscar los hechos exigidos |
| Devolver la lista literal de hechos | Presentarlos con referencia localizable |
| Permitir el reintento cuando están presentados | Producir el Activo con el contexto adquirido |
| Comprobar que la presentación existe, no que sea buena | Escalar lo que la búsqueda revele sobre otros Activos |

El script **no juzga la calidad de los hechos**. Comprueba que se han presentado. Valorarlos sería pedirle un veredicto semántico y el patrón dejaría de ser determinista.

## Convenciones

1. **Cada hecho obliga a una búsqueda.** Si se puede contestar de memoria, sobra.
2. **El hecho pide una referencia, no una opinión.** «Lista los ficheros que lo referencian», no «valora si es coherente».
3. **Se deniega una vez por Activo, no en cada escritura.** Repetirlo en cada edición convierte el patrón en ruido.
4. **Dos o tres puntos por flow.** Se colocan donde el agente tiende a generalizar, no en todas las skills.
5. **La exigencia se declara donde se produce**, en la skill, no en una regla global. Es una propiedad de la tarea.

## Verificación

**No admite [[Check]] determinista, y es deliberado.** Un Check puede comprobar que los hechos se presentaron; no puede comprobar que la investigación fue real ni que el Activo mejoró por ella. Valorarlo sería pedirle un veredicto semántico.

El patrón no protege un invariante del método: mejora la calidad de una producción. Su efecto se mide comparando resultados con y sin exigencia, no con un pass/fail por ejecución.

Por eso no es una norma obligatoria y no debe presentarse como tal. Lo que sí es verificable es lo mecánico: que la skill declara `exige_hechos` y que el script está enganchado.

## Ventajas

- **Corrige aguas arriba** — el fallo se evita antes de escribir, no se detecta después
- **Descubre fallos ajenos** — la búsqueda encuentra incoherencias en Activos ya aprobados
- **Barato de declarar** — tres líneas en el front-matter de la skill
- **Sustituye a la autoevaluación**, que está medida y no funciona

## Modos de fallo

- **Autoevaluación disfrazada.** «¿Estás seguro?» o «¿has revisado X?» no exigen nada. Es el fallo más común y anula el patrón por completo.
- **Inflación.** En todas las skills se convierte en trámite y se responde por cumplir. Dos o tres por flow.
- **Solo denegar.** Sin la lista de hechos, el agente aprende a reintentar. La segunda etapa es la que funciona.
- **Hecho no verificable.** Pedir un juicio en lugar de una referencia devuelve una opinión y no obliga a buscar.
- **Adopción prematura.** En un flow sin el resto de controles en marcha, se percibe como obstáculo arbitrario. Va al final.

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[Gate]] | Complementario y distinto: el Gate valida el Activo producido; esto condiciona su producción |
| [[Check]] | No lo admite sobre su efecto. Solo sobre su cableado |
| [[Activo]] | Es lo que se está por escribir cuando el patrón interviene |
| [[Agent Harness]] | El patrón vive enteramente aquí: skill más script de intercepción |
| [[reparto-codigo-juicio\|Reparto código/juicio]] | Mismo reparto: el script acota, el agente juzga |
| [[resolucion-diferida\|Resolución diferida]] | Complementarios en el tiempo: esto exige contexto antes de escribir, aquel resuelve deuda después |
