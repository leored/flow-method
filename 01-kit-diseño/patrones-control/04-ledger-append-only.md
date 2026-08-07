# Patrón: Ledger append-only

> Registro incremental para las decisiones que no tienen ningún documento al que engancharse.

## Ficha

| | |
|---|---|
| **Problema** | Hay decisiones que condicionan el avance y no viven en ningún [[Activo]]: una excepción concedida en comité, un veto verbal, una autorización temporal. Se pierden o se cuentan de memoria |
| **Solución** | Un fichero de líneas JSON al que solo se añade. El estado de una decisión es la entrada más reciente. Nunca se edita ni se borra |
| **Aplícalo cuando** | Ya has comprobado que la decisión **no puede** vivir en un documento firmado |
| **No lo apliques cuando** | Existe o puede existir un documento. Un gate que necesita ledger es la señal de que falta un activo |
| **Coste** | Bajo en escritura, alto en gobierno: exige configuración de merge y un validador que verifique el append-only |
| **Depende de** | [Firma anclada](03-firma-anclada.md), que es la alternativa preferente |

---

## Mecanismo

Una línea JSON por decisión. El estado actual es el *fold* quedándose con la entrada más reciente **por `ts`** de cada `decision` — no la última del fichero.

```
línea 1  ─┐
línea 2  ─┼─▶  fold por ts, last-write-wins  ─▶  estado actual
línea 3  ─┘
```

Para «cambiar» un veredicto se **añade** una entrada nueva. Nunca se editan ni se borran líneas previas.

### JSONL, no JSON

El formato es **JSON Lines**: un objeto completo y autónomo por línea, sin array que los envuelva y sin comas entre registros.

```
{"ts":"2026-08-06T11:20","decision":"excepcion_UC047","verdict":"approved"}
{"ts":"2026-09-14T09:05","decision":"excepcion_UC047","verdict":"rejected"}
```

La distinción no es cosmética. Un fichero JSON convencional sería un array:

```json
[{"ts":"..."},{"ts":"..."}]
```

Y ese formato es **inservible** para un registro append-only, por dos razones:

| Problema | Con array JSON | Con JSONL |
|----------|----------------|-----------|
| **Añadir** | Hay que borrar el `]`, poner una coma, escribir el objeto y volver a cerrar. Es reescribir el final, no añadir | `>> fichero`. Una línea nueva y ya |
| **Fusionar ramas** | `union` produce `[…]` + `[…]`: dos aperturas, dos cierres, JSON inválido | Concatena líneas. Cada una sigue siendo válida por separado |

El `}` de cada línea cierra **su registro**, no el fichero. Eso es lo que hace el formato apto para concatenación ciega.

### Los tres detalles que fallan en silencio

Ninguno da error. Los tres producen pérdida de decisiones o estado equivocado.

**1. `merge=union` en `.gitattributes`.**

```
00-meta/ledger.jsonl merge=union text eol=lf
```

Sin esto, dos ramas que añaden líneas al final desde el mismo ancestro **conflictan** —comportamiento normal de git— y quien resuelve a mano puede descartar la decisión del otro. `union` concatena las líneas de ambos lados: nadie pierde la suya.

`text eol=lf` evita que un equipo mixto Windows/Unix meta `\r` al final de cada línea y descuadre el parseo.

**2. Toda línea termina en salto de línea, incluida la última.**

Es el detalle que parece trivial y no lo es. Si el fichero no acaba en `\n`:

- El siguiente append escribe `}{"ts":…` pegado en la misma línea y **corrompe dos registros de una vez**.
- En un `merge=union`, la última línea de una rama puede fundirse con la primera de la otra. Se pierden las dos decisiones y el fichero **sigue pareciendo correcto**: el resto de líneas están bien y nadie revisa la del medio.

Quien escribe en el ledger termina siempre con `\n`. El validador comprueba que el fichero acaba en salto de línea y que **cada línea parsea por separado** — es una comprobación de dos líneas de código que cierra la clase entera de fallos.

**3. El fold ordena por `ts`, no por posición en el fichero.**

`merge=union` concatena *ours-then-theirs*, que no es orden cronológico. Fiarse del orden físico hace que, tras un merge, el fold devuelva la decisión *antigua* cuando la reciente venía de la rama local.

### El append-only se verifica, no se confía

Declararlo no basta. El validador **rechaza el diff** en pre-commit y en CI:

| Regla | Qué impide |
|-------|-----------|
| No se pueden eliminar entradas existentes | Borrar el histórico para ocultar un rechazo |
| No se puede reordenar el histórico | Debe ser monotónico creciente en `ts` |
| No se puede mover un control a verde sin entrada nueva | Poner algo en verde sin dejar rastro de quién lo hizo |

La tercera es la importante y la que se olvida.

### Resolución del actor

`actor` no se pide por consola: se resuelve en cascada para reducir fricción y mantener coherencia con `git log`. Orden: variable de entorno del flow → `git config user.email` → preguntar.

---

## Declaración

`00-meta/ledger.jsonl` — una línea por decisión, cada una terminada en `\n`:

```json
{"ts":"<ISO 8601>","actor":"<email>","decision":"<id estable>","verdict":"approved|rejected|pending","note":"<motivo>"}
```

`.gitattributes`:

```
00-meta/ledger.jsonl merge=union text eol=lf
```

Validación mínima en pre-commit y CI:

| Comprobación | Por qué |
|--------------|---------|
| Cada línea parsea como JSON independiente | Detecta registros fundidos por un `\n` ausente |
| El fichero termina en `\n` | Evita que el siguiente append los funda |
| Ninguna línea preexistente desapareció ni cambió | Es lo que hace real el append-only |

Consumo desde un gate:

```yaml
passed_if:
  - decision: <id estable>
```

---

## Ejemplo de uso

**Flow:** `ai-governance-flow` — gobernar un caso de uso de IA.

El problema real: el comité de gobierno concede a veces **excepciones temporales** — «adelante con el piloto sin la DPIA cerrada, pero solo con datos sintéticos y hasta el 30 de septiembre». Esa decisión no cabe en ningún documento del flow: no es el dictamen legal, no es la resolución, y crear un documento por cada excepción sería peor que el problema.

**Las entradas**

```json
{"ts":"2026-08-06T11:20","actor":"dpo@babelgroup.com","decision":"dpia_excepcion_UC047","verdict":"approved","note":"Piloto solo con datos sintéticos. Caduca 2026-09-30"}
{"ts":"2026-09-14T09:05","actor":"dpo@babelgroup.com","decision":"dpia_excepcion_UC047","verdict":"rejected","note":"El piloto ha empezado a usar datos reales. Excepción retirada"}
```

**El gate que la consume**

```yaml
gates:
  - id: dpia_realizada
    name: Evaluación de impacto en protección de datos
    phase: 03-legal
    owner: DPO
    blocks: hard
    passed_if:
      - signed: 03-legal/dpia.md
    # Vía alternativa: excepción expresa del comité mientras no haya DPIA.
    passed_if_any:
      - decision: dpia_excepcion_UC047
```

**Qué pasa en la práctica**

| Momento | Estado del gate | Por qué |
|---------|-----------------|---------|
| Antes del comité | Rojo | Ni DPIA firmada ni excepción |
| Tras la primera entrada | Verde | El fold devuelve `approved` |
| Tras la segunda entrada | Rojo | El fold devuelve la más reciente por `ts`: `rejected` |
| Cuando se firma la DPIA | Verde | Por la vía principal. La excepción deja de importar |

Las dos entradas **siguen en el fichero**. Cuando el regulador pregunte por qué el piloto corrió tres semanas sin DPIA, la respuesta está ahí con fecha, autor y motivo.

### Cómo se aplica la regla de diseño

Antes de crear `dpia_excepcion_UC047` en el ledger, la pregunta obligada es: *¿qué documento debería firmarse en su lugar?*

| Decisión | ¿Documento? | Dónde va |
|----------|-------------|----------|
| Aprobar el caso de uso | Sí: `06-decision/resolucion.md` | Firma anclada |
| Aceptar el dictamen legal | Sí: `03-legal/dictamen-rgpd.md` | Firma anclada |
| Excepción temporal del comité | No, y crear uno por excepción sería peor | **Ledger** |

Dos de tres se resuelven firmando. Solo la tercera justifica el registro.

---

## Antipatrones

| Síntoma | Regla |
|---------|-------|
| El registro es un array JSON | Añadir exige reescribir el cierre y `union` lo deja inválido. Una línea por registro, sin array |
| Dos decisiones aparecen fundidas en una línea ilegible | Faltó el `\n` final. El validador debe comprobarlo: es el fallo más barato de prevenir y el más difícil de ver después |
| El ledger crece con decisiones que tienen documento | Un gate que necesita ledger es la señal de que falta un activo. Crear el documento |
| Un gate se puede resolver por firma **y** por ledger | Dos fuentes de verdad divergen. El panel acaba contradiciéndose |
| Tras un merge, el panel muestra la decisión antigua | El fold ordena por posición en vez de por `ts` |
| Una decisión desaparece tras resolver un conflicto | Falta `merge=union` en `.gitattributes` |
| Alguien corrige una línea del ledger | Nunca se edita. Se añade una entrada nueva que la sustituye |
| Todas las entradas con el mismo `actor` genérico | El registro pierde su función. La cascada de resolución debe llegar a la persona |

---

## Origen

El registro append-only con fold por `ts`, la necesidad de `merge=union` y la cascada de resolución del actor vienen de `offer-flow`. El aviso de que el append-only por sí solo no evita el conflicto de git —y de que resolverlo a mano puede borrar una decisión auditable— está documentado allí tras haberlo sufrido.

La verificación del append-only rechazando el diff, incluida la regla de «ningún control a verde sin entrada nueva», viene de `agentic-framework`.

---

Siguiente: [Coherencia referencial](05-coherencia-referencial.md) · Índice: [Patrones de Control](00-patrones-de-control.md)
