# Patrón: Gate de paso

> Un control declarado que debe estar en verde para que el trabajo avance de [[Etapa]].

## Ficha

| | |
|---|---|
| **Problema** | El trabajo avanza sin que nadie compruebe que lo anterior está cerrado. Los fallos se descubren en la etapa final, cuando corregirlos cuesta diez veces más |
| **Solución** | Declarar en un fichero qué predicados deben cumplirse para pasar de etapa, y evaluarlos automáticamente contra el estado del repositorio |
| **Aplícalo cuando** | Hay una decisión irreversible o de coste alto: seguir o no seguir, comprometer un precio, entregar al cliente |
| **No lo apliques cuando** | El paso es reversible y barato. Un gate por etapa convierte el flow en un formulario |
| **Coste** | Un fichero `gates.yml` por instancia y un motor que lo lea. El motor se escribe una vez para todos los flows |
| **Depende de** | [Firma anclada](03-firma-anclada.md) para los gates que requieren decisión humana |

---

## Mecanismo

Un gate **no ejecuta trabajo**. Lee evidencia que ya está en el repositorio y emite un veredicto con su justificación.

```
gates.yml  ──▶  motor  ──▶  evalúa predicados  ──▶  veredicto
(declara)      (genérico)   contra el repo         + escalado
                                                   + informe de evidencia
```

### Veredicto y escalado

El resultado no es binario:

| `escalado` | Significado |
|------------|-------------|
| `ninguno` | Verde, sigue |
| `preguntas_al_humano` | Falta información que solo una persona tiene |
| `decision_requerida` | Hay que decidir algo antes de continuar |
| `regresion_de_fase` | El trabajo debe volver a una etapa anterior |

`regresion_de_fase` es la que se olvida al diseñar. Si al validar la viabilidad económica descubres que el análisis de riesgos estaba incompleto, el gate no bloquea: te devuelve a la etapa de riesgos.

Dos reglas del escalado:

- Si `escalado` no es `ninguno`, debe incluir al menos un **pendiente concreto**.
- **No se permite ocultar el escalado en texto libre.** El resumen al humano empieza por el escalado activo, no lo entierra al final.

### La ausencia también frena

Un gate con `blocks: hard` o `soft` bloquea tanto si está **rechazado** como si está **pendiente**. Un gate pendiente que no frena nada no es un gate: es un recordatorio.

Matiz: mientras su etapa está a medias no hay nada que firmar todavía. El bloqueo por pendiente se activa cuando la etapa ya está completa por evidencia y nadie la ha firmado.

### El informe de evidencia

Un gate que solo dice PASS/FAIL no es defendible ante un cliente. Cada ejecución deja un fichero:

| Sección | Contenido |
|---------|-----------|
| Cabecera | Gate, etapa, fecha, iteración, veredicto |
| Comprobaciones | Tabla predicado → resultado → salida relevante |
| Bloqueos | Qué falta, quién es responsable, acción concreta |
| Escalado | Ninguno / preguntas / decisión / regresión de fase |

Dos reglas que evitan que degenere:

- **Eliminar las secciones que no apliquen.** No dejar secciones vacías con "N/A".
- **Verde no sustituye a trazabilidad.** Que todo pase no cuenta como aprobado si un punto crítico sigue sin evidencia.

En un flow de consultoría el informe no es papeleo interno: es parte del valor entregado. Es lo que permite responder *"¿cómo sabéis que esto cubre lo pedido?"* con algo más que una afirmación.

### Umbrales: medir antes de decidir

El predicado `metric:` compara un valor medido contra un umbral. Sirve para lo que es magnitud y no presencia: número de puntos abiertos, desviación respecto a un comparable, páginas por encima de un límite.

**El error habitual es inventarse el umbral.** Se calibra contra el histórico: se recorren los casos ya cerrados, se calculan los percentiles P50/P80/P95 y se propone el umbral en P80 más un margen.

- **`INSUFFICIENT_DATA` es un estado válido.** Con menos de N casos cerrados, el calibrador lo documenta y mantiene los valores por defecto. No inventa un umbral con tres muestras.
- **El umbral es un valor declarado**, no una constante en el código. Vive en la configuración de la instancia y se puede sobrescribir con justificación.

Para un flow nuevo: **empieza sin umbrales**. Mide, acumula casos, calibra cuando tengas historia. Unos pocos falsos positivos entrenan al equipo a ignorar el semáforo entero.

---

## Declaración

`00-meta/gates.yml`, copiado de un `gates.default.yml` versionado con el flow. **Declara**; no programa.

```yaml
version: 1

phases:
  - id: 04-riesgos
    name: Evaluación de riesgos
    complete_if:
      - exists: 04-riesgos/matriz-riesgos.md

gates:
  - id: <identificador estable>
    name: <etiqueta legible>
    phase: <etapa cuyo avance condiciona>
    owner: <rol responsable de ponerlo en verde>
    blocks: hard | soft | warn | nudge
    applies_when: {field: <campo>, equals: <valor>}   # opcional
    passed_if:
      - <predicado>
      - <predicado>
    evidence: <ruta del informe>                       # opcional
```

Predicados disponibles y modos de bloqueo: ver [vocabulario compartido](00-patrones-de-control.md#vocabulario-compartido).

---

## Ejemplo de uso

**Flow:** `ai-governance-flow` — gobernar un caso de uso de IA antes de implementarlo.

El problema real: la etapa `06-decision/` resuelve aprobar o rechazar. Sin control, se llega a esa reunión con el análisis ético a medias y la decisión se toma igual, porque la reunión ya está convocada.

```yaml
version: 1

phases:
  - id: 02-etica
    name: Análisis ético
    complete_if:
      - exists: 02-etica/evaluacion-sesgo.md
      - exists: 02-etica/analisis-transparencia.md

  - id: 06-decision
    name: Resolución
    complete_if:
      - exists: 06-decision/resolucion.md

gates:
  # Puerta única a la etapa de decisión: los tres análisis firmados.
  - id: expediente_completo
    name: Expediente completo para resolución
    phase: 06-decision
    owner: Responsable de Gobierno IA
    blocks: hard          # la resolución compromete a la organización
    passed_if:
      - signed: 02-etica/evaluacion-sesgo.md
      - signed: 03-legal/dictamen-rgpd.md
      - signed: 04-riesgos/matriz-riesgos.md
    evidence: 00-meta/evidencias/expediente-{fecha}.md

  # Solo aplica si el caso trata datos personales.
  - id: dpia_realizada
    name: Evaluación de impacto en protección de datos
    phase: 03-legal
    owner: DPO
    blocks: hard
    applies_when: {field: trata_datos_personales, equals: true}
    passed_if:
      - signed: 03-legal/dpia.md

  # Cuantitativo, sin umbral todavía: se mide y se avisa.
  - id: riesgos_altos_abiertos
    name: Riesgos altos sin mitigación
    phase: 05-economico
    blocks: warn
    passed_if:
      - metric: {name: riesgos_altos_sin_mitigar, max: 0}
```

**Qué pasa en la práctica**

| Situación | Resultado |
|-----------|-----------|
| El dictamen legal existe pero sin `reviewed_by` | `expediente_completo` en rojo. El comando de resolución se niega |
| El caso no trata datos personales | `dpia_realizada` sale "no aplica". No estorba |
| Hay 2 riesgos altos sin mitigar | Aviso en el panel. No bloquea: puede ser una decisión consciente que la resolución documenta |
| Alguien edita la matriz de riesgos tras firmarla | La firma se rompe (patrón 3) y `expediente_completo` vuelve a rojo solo |

**Por qué `hard` aquí.** Es la excepción justificada: una resolución de gobierno de IA compromete a la organización frente a un regulador. La consecuencia sale del equipo.

---

## Antipatrones

| Síntoma | Regla |
|---------|-------|
| El panel dice pendiente y el comando dice aprobado | Un gate, una fuente de verdad. Si hay documento, se firma el documento |
| Un gate sale siempre "no aplica" | Todo campo referenciado en `applies_when` debe existir en la plantilla del documento que lo escribe |
| El gate se salta en silencio cuando falta un campo | Campo ausente es error, no aprobado. El fail-open es el fallo más caro y el más difícil de ver |
| Una tabla titulada "validaciones automáticas" que ningún script ejecuta | Si no está en `gates.yml` o en un `script:`, no es una validación: es un deseo |
| Gate en rojo con la etapa en verde | La ausencia de firma bloquea igual que el rechazo |
| El mismo input da veredictos distintos | La Capa A decide; la IA solo redacta la remediación |
| Falsos positivos desde el primer día | Umbral inventado. Calibrar contra historia, o no poner umbral |

---

## Origen

El modelo declarativo `gates.yml` con predicados de evidencia y el bloqueo blando por defecto vienen de `offer-flow`, donde llevan tiempo en producción. Los cuatro primeros antipatrones se detectaron auditándolo: tres estaban activos sin que nadie lo notara.

El informe de evidencia, el vocabulario de escalado con regresión de fase, la calibración P80 con `INSUFFICIENT_DATA` y la separación Capa A / Capa B vienen de `agentic-framework`.

---

Siguiente: [Sello de derivación](02-sello-de-derivacion.md) · Índice: [Patrones de Control](00-patrones-de-control.md)
