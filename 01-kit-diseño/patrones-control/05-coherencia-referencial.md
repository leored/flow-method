# Patrón: Coherencia referencial

> Comparar inventarios de identificadores entre documentos, para detectar lo que el hash no ve.

## Ficha

| | |
|---|---|
| **Problema** | Un flow tiene una fuente de verdad repartida en varios ficheros y una o varias vistas consolidadas. Se crea un elemento y nadie lo añade al índice; se retira otro y queda huérfano. Los ficheros cambiaron *legítimamente*, cada uno por su lado |
| **Solución** | Extraer el inventario de identificadores de la fuente y de cada vista, y comparar los conjuntos. No compara contenidos: compara qué piezas existen en cada sitio |
| **Aplícalo cuando** | Un mismo identificador debe aparecer en más de un documento y nada lo garantiza |
| **No lo apliques cuando** | Solo hay un documento, o la vista consolidada se genera automáticamente desde la fuente. Si se genera, es derivación (patrón 2), no coherencia |
| **Coste** | Un patrón de identificador y una lista de rutas. Es el patrón más barato del catálogo |
| **Depende de** | Nada |

---

## Mecanismo

### Por qué el hash no sirve aquí

| | [Sello de derivación](02-sello-de-derivacion.md) | Coherencia referencial |
|---|---|---|
| **Detecta** | Que el contenido de una fuente cambió | Que un identificador está en un sitio y falta en otro |
| **Compara** | Hashes | Conjuntos de IDs |
| **Falla ante** | Documentos que cambian legítimamente por separado | Cambios de contenido sin cambio de inventario |

Los dos son necesarios y ninguno sustituye al otro.

### El mecanismo

```
fuente de verdad  ──▶  extraer IDs  ─┐
(varios ficheros)                     ├──▶  comparar conjuntos  ──▶  huérfanos
vista consolidada ──▶  extraer IDs  ─┘
```

Detecta dos desajustes simétricos, con acciones distintas:

| Desajuste | Significado | Acción |
|-----------|-------------|--------|
| ID en la fuente, ausente en una vista | Se creó y no se propagó | Añadirlo a la vista |
| ID en una vista, ausente en la fuente | Se retiró de la fuente | Marcar descartado — **no borrar** |

### El vehículo natural es `nudge`

Un hook `PostToolUse` detecta el desajuste tras la edición y lo deja escrito en el contexto del agente para el siguiente turno. No corta nada.

Es el modo de bloqueo más barato del catálogo y el más infrautilizado: el aviso llega exactamente cuando se puede actuar —acabas de tocar el fichero— y no interrumpe nada. Un desajuste de inventario casi nunca justifica frenar el trabajo; sí justifica que nadie se olvide.

### Las vistas consolidadas son append-only

Regla que acompaña al patrón:

> **Prohibido eliminar filas, bloques o secciones preexistentes de una vista consolidada.**

Un elemento retirado no se borra: se marca como descartado, con fecha, motivo y sustituto si lo hay. Los estados se modifican in-place; el histórico se acumula.

El motivo es el mismo que en el [ledger](04-ledger-append-only.md): **borrar es la forma más fácil de ocultar una decisión.** Y para un cliente, un elemento descartado con su motivo suele valer más que su ausencia silenciosa — es la respuesta a «¿por qué no se hizo de esta otra manera?».

---

## Declaración

```yaml
- consistent:
    id_pattern: '<expresión regular del identificador>'
    source: <glob de la fuente de verdad>
    mirrors:
      - <ruta de la vista consolidada>
      - <ruta de la vista consolidada>
```

Dentro de un gate:

```yaml
gates:
  - id: <identificador>
    name: <etiqueta legible>
    phase: <etapa>
    blocks: nudge
    passed_if:
      - consistent: {id_pattern: '...', source: '...', mirrors: [...]}
```

---

## Ejemplo de uso

**Flow:** `offering-flow` — diseñar un catálogo de productos y servicios.

El problema real: cada servicio nace como ficha en `03-diseño/`, recibe un modelo de precio en `04-pricing/` y aparece en el catálogo publicable de `05-catalogo/`. Tres sitios, ninguna garantía.

Los fallos que ocurren de verdad:

- Se diseña `SRV-014` y se publica en el catálogo. Nadie le puso precio. El comercial lo ofrece sin tarifa.
- Se retira `SRV-007` porque el partner ya no lo soporta. Sigue en el catálogo publicable.
- Se le pone precio a `SRV-021`, que se descartó en validación. Trabajo tirado.

Ningún hash detecta nada de esto: los tres ficheros cambian legítimamente, cada uno cuando toca.

**La declaración**

```yaml
gates:
  - id: catalogo_coherente
    name: Coherencia del catálogo de servicios
    phase: 05-catalogo
    blocks: nudge
    passed_if:
      - consistent:
          id_pattern: 'SRV-[0-9]{3}'
          source: 03-diseño/servicios/*.md      # fuente de verdad
          mirrors:
            - 04-pricing/modelo-precios.md
            - 05-catalogo/catalogo.md

  # Antes de publicar sí bloquea: la consecuencia sale del equipo.
  - id: catalogo_publicable
    name: Catálogo listo para publicar
    phase: 05-catalogo
    owner: Responsable de Oferta de Servicios
    blocks: hard
    passed_if:
      - consistent:
          id_pattern: 'SRV-[0-9]{3}'
          source: 03-diseño/servicios/*.md
          mirrors:
            - 04-pricing/modelo-precios.md
            - 05-catalogo/catalogo.md
      - signed: 05-catalogo/catalogo.md
```

**Qué pasa en la práctica**

| Acción | Detección | Efecto |
|--------|-----------|--------|
| Se crea la ficha de `SRV-014` | `SRV-014` en fuente, ausente en pricing y catálogo | Aviso en el contexto tras guardar: faltan dos sitios |
| Se le pone precio pero no se publica | `SRV-014` sigue ausente del catálogo | El aviso persiste, ahora con un solo pendiente |
| Se retira la ficha de `SRV-007` | `SRV-007` en las dos vistas, ausente en fuente | Aviso: candidato a marcar descartado. **No** a borrar |
| Se corrige la descripción de `SRV-003` | Nada | El inventario no cambió. Este caso lo cubre el sello, no la coherencia |
| Se intenta publicar con `SRV-014` sin precio | `catalogo_publicable` en rojo | Bloqueo duro: publicar un servicio sin tarifa tiene consecuencia externa |

**Cómo queda el descarte en la vista**

```markdown
| SRV-007 | Migración a plataforma X | 🚫 Descartado | 2026-08-06 |
```

> ⚠️ **Descartado 2026-08-06** · motivo: el partner retira el soporte · sustituido por SRV-019

La fila no desaparece. Dentro de seis meses, cuando alguien pregunte por qué el catálogo no incluye migración a esa plataforma, la respuesta está escrita.

**Los dos modos combinados** es lo que hace útil el ejemplo: `nudge` durante el diseño para que nadie se olvide, `hard` en el momento de publicar. El mismo predicado, dos exigencias distintas según lo que cueste el error.

---

## Antipatrones

| Síntoma | Regla |
|---------|-------|
| Se borra el elemento retirado de la vista | Las vistas consolidadas son append-only: marcar descartado, con fecha y motivo |
| El aviso llega en el panel semanal, no al editar | El valor está en la inmediatez. Un hook `PostToolUse` avisa cuando aún tienes el contexto en la cabeza |
| El desajuste bloquea el trabajo | Un inventario descuadrado casi nunca justifica frenar. `nudge` durante el trabajo, `hard` solo al publicar |
| Se aplica a una vista que se genera automáticamente | Si se genera, es derivación. Usar [Sello de derivación](02-sello-de-derivacion.md) |
| El patrón de ID casa con menciones en prosa | Un ID citado en un párrafo explicativo cuenta como presencia y enmascara el hueco. Acotar el patrón o la zona del documento |

---

## Origen

Este patrón está tomado casi literalmente de una instancia real de `offer-flow` que lo inventó por necesidad: cinco documentos de workstream declaraban decisiones de diseño con identificador propio, y dos documentos maestros las consolidaban. Nada las mantenía sincronizadas.

De allí vienen el hook `PostToolUse` que emite el aviso por contexto inyectado, la detección simétrica de huérfanos en ambos sentidos, y el protocolo append-only para las vistas consolidadas —marcar descartado, nunca borrar—.

Es el único patrón del catálogo que no surgió del diseño del flow, sino de un caso concreto que se encontró con el problema.

---

Siguiente: [Gate de entrada](06-gate-de-entrada.md) · Índice: [Patrones de Control](00-patrones-de-control.md)
