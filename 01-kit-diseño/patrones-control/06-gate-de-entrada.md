# Patrón: Gate de entrada

> Exigir hechos concretos antes de dejar producir, porque el acto de buscarlos cambia el resultado.

## Ficha

| | |
|---|---|
| **Problema** | La IA produce algo plausible sin haber mirado el contexto. Sale genérico, y el control de salida no lo detecta porque formalmente está todo |
| **Solución** | Denegar el primer intento y exigir hechos verificables. Permitir el reintento cuando estén presentados. La investigación forzada, no la pregunta, es lo que cambia el resultado |
| **Aplícalo cuando** | Un punto del flow tiende a producir contenido plausible pero superficial, y el coste de eso es alto |
| **No lo apliques cuando** | La tarea es mecánica o el contexto ya está en la conversación. Un gate de entrada en cada skill convierte el flow en un interrogatorio |
| **Coste** | El más alto del catálogo: fricción en cada ejecución. A cambio, es el que más sube la calidad |
| **Depende de** | Nada técnicamente. En la práctica, ponerlo antes que el resto se percibe como un obstáculo arbitrario |

---

## Mecanismo

### El hallazgo

**La autoevaluación no funciona.** A la pregunta *"¿has cumplido las reglas?"* la respuesta es siempre que sí. Está verificado experimentalmente: preguntarle a un modelo si lo ha hecho bien no cambia lo que produce.

Lo que sí funciona es **exigir hechos concretos**, porque para responder hay que ir a buscarlos, y el acto de buscarlos crea contexto que no existía. La diferencia medida en dos pruebas A/B independientes con la misma tarea: 9,0 frente a 6,75 sobre 10. Los dos resultados funcionan; la diferencia está en la profundidad.

### Tres etapas

```
1. DENEGAR   — bloquea el primer intento de producir
2. EXIGIR    — dice exactamente qué hechos hay que presentar
3. PERMITIR  — deja pasar el reintento cuando los hechos están
```

La clave está en la segunda. Un control que solo deniega enseña a insistir; uno que dice qué buscar, enseña a investigar.

### Qué es un buen hecho exigido

| Sirve | No sirve |
|-------|----------|
| «Cita el identificador y la sección del documento origen» | «¿Has revisado el documento origen?» |
| «Lista los ficheros que referencian este componente» | «¿Es coherente con el resto?» |
| «Nombra el proyecto comparable y en qué se diferencia» | «¿Está bien dimensionado?» |
| Obliga a una búsqueda y produce una referencia verificable | Se responde que sí sin mirar nada |

Regla: si el hecho se puede responder sin abrir ningún fichero, no es un hecho exigido — es una pregunta retórica.

### En qué se diferencia del gate de paso

| | [Gate de paso](01-gate-de-paso.md) | Gate de entrada |
|---|---|---|
| **Cuándo** | Antes de avanzar de [[Etapa]] | Antes de producir un [[Activo]] |
| **Qué vigila** | El estado del repositorio | Lo que el agente sabe |
| **Pregunta** | ¿Está esto en verde? | ¿Has investigado antes de escribir? |
| **Vehículo** | `gates.yml` + preflight | Hook `PreToolUse` + declaración en la skill |

---

## Declaración

En el frontmatter de la skill o comando, junto a `requires:`:

```yaml
---
name: <nombre de la skill>
requires:
  - <precondición de estado>          # gate de paso
requires_facts:
  - "<hecho verificable que hay que presentar>"
  - "<hecho verificable que hay que presentar>"
---
```

Se aplica mediante un hook `PreToolUse` que intercepta la primera escritura y devuelve la lista de hechos exigidos.

---

## Ejemplo de uso

**Flow:** `doctech-flow` — documentar un sistema técnico existente.

El problema real: `03-detalle/` documenta módulo a módulo. Sin control, sale documentación que describe lo que el módulo *parece* hacer por su nombre y su interfaz pública: correcta en la forma, inútil en el fondo. Nadie detecta el problema en el gate de salida porque el documento tiene todas sus secciones.

**La declaración**

```yaml
---
name: documentar-modulo
description: "Escribe la documentación técnica de un módulo del sistema"
requires:
  - signed: 02-estructura/arquitectura.md
requires_facts:
  - "Lista los ficheros o servicios que consumen este módulo (usa búsqueda, no supongas)"
  - "Nombra las funciones o endpoints públicos que expone, con su firma"
  - "Si lee o escribe datos, indica las entidades y el formato de fechas"
  - "Cita el componente de 02-estructura/arquitectura.md al que corresponde"
---
```

**Cómo transcurre**

| Paso | Qué ocurre |
|------|-----------|
| El agente intenta escribir `03-detalle/modulo-facturacion.md` | El hook deniega. Devuelve los cuatro hechos exigidos |
| El agente busca los consumidores | Descubre que lo consumen tres servicios, uno de ellos fuera del alcance documentado |
| El agente lista los endpoints | Descubre dos endpoints marcados como deprecados que la arquitectura no menciona |
| El agente presenta los hechos | El hook permite el reintento |
| El agente escribe | La documentación incluye los tres consumidores, señala los endpoints deprecados y abre una discrepancia con la arquitectura |

**El valor no está en el bloqueo, está en el paso 3.** La discrepancia con la arquitectura no la habría encontrado nadie: no es un fallo del documento que se estaba escribiendo, es un fallo del documento que ya estaba firmado. Y aparece porque alguien tuvo que ir a mirar.

**Dónde ponerlo en este flow**

| Skill | ¿Gate de entrada? | Por qué |
|-------|-------------------|---------|
| `documentar-modulo` | **Sí** | Es donde la IA generaliza |
| `escribir-guia-operacion` | **Sí** | Igual, y además cruza varios módulos |
| `generar-indice` | No | Mecánico. Deriva de lo que ya hay |
| `convertir-a-docx` | No | Transformación de formato |

Dos de cuatro. Aplicarlo a las cuatro convertiría cada paso en un interrogatorio y el equipo aprendería a responder por cumplir.

**Equivalentes en otros flows**

| Antes de… | Exigir |
|-----------|--------|
| Proponer una estimación | Qué proyecto comparable la respalda y en qué se diferencia |
| Cerrar una decisión de arquitectura | Qué alternativas se evaluaron y por qué se descartaron |
| Redactar un capítulo de propuesta | Qué requisito cubre, dónde está resuelto en diseño, qué otros capítulos lo referencian |
| Evaluar el riesgo de un caso de uso de IA | Qué incidentes documentados existen en casos análogos |

---

## Antipatrones

| Síntoma | Regla |
|---------|-------|
| Se pregunta «¿estás seguro?» o «¿has revisado X?» | La autoevaluación no funciona. Exigir hechos que obliguen a buscar |
| Gate de entrada en todas las skills | Se convierte en un trámite y se responde por cumplir. Dos o tres por flow |
| Los hechos exigidos se pueden responder de memoria | Si no obliga a abrir un fichero, no aporta nada |
| Solo deniega, no dice qué buscar | Enseña a insistir, no a investigar. La segunda etapa es la que funciona |
| Se aplica en un flow sin los demás controles | Se percibe como un obstáculo arbitrario. Va el último |
| El hecho exigido es una opinión | «Valora si es coherente» no es un hecho. «Lista los ficheros que lo referencian» sí |

---

## Origen

El patrón *fact-forcing* con las tres etapas denegar → exigir → permitir, y la evidencia A/B de que la autoevaluación no funciona mientras la investigación forzada sí, vienen de ECC, donde está implementado como hook `PreToolUse` sobre edición y escritura.

La adaptación a un flow de consultoría —qué hechos exigir en cada punto y en cuántos puntos aplicarlo— es propia. En el original el gate protege código; aquí protege el criterio.

---

Índice: [Patrones de Control](00-patrones-de-control.md)
