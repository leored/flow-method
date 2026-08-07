---
aliases:
  - Firmas
  - Firmado
tags:
  - entity
---

Una Firma es la marca de que **una persona ha dado por bueno** un [[Activo]]. Vive en el frontmatter del propio documento, no en un registro aparte.

## El bloque de firma

Cuatro claves, iguales en todo [[Flow]] y en todo documento firmable:

```yaml
---
status: approved
reviewed_by: leopoldo.colorado@babelgroup.com
reviewed_at: 2026-08-06
note: "Gaps R-14 y R-22 aceptados con disclaimer"
---
```

| Clave | Obligatoria | Significado |
|-------|-------------|-------------|
| `status` | Sí | Estado del ciclo de vida del documento |
| `reviewed_by` | Al firmar | Email de quien lo revisó. Su **presencia** es la marca de que hubo persona |
| `reviewed_at` | Al firmar | Fecha ISO de la revisión |
| `note` | No | Motivo. Especialmente en `rejected` |

### Valores de `status`

| Valor | Significado |
|-------|-------------|
| `draft` | En elaboración. Nadie lo ha propuesto para revisión |
| `in_review` | Propuesto; pendiente de revisión |
| `approved` | Dado por bueno |
| `rejected` | Revisado y devuelto. `note` explica por qué |
| `superseded` | Reemplazado por una decisión posterior |

## La herramienta propone, la persona firma

Es la distinción que hace útil el mecanismo:

- **`status` lo mueve quien sea.** Una skill puede escribir `status: rejected` porque la aritmética no cuadra.
- **`reviewed_by` solo lo pone una persona.** Su presencia, y solo su presencia, significa firma humana.

Así un mismo documento distingue *"el validador dice que está bien"* de *"además alguien lo ha asumido"*, sin campos extra ni registro paralelo.

## Firma anclada: la firma se rompe si el documento cambia

Al firmar se guarda también el [[Sello]] propio del documento. A partir de ahí:

| Situación | Estado |
|-----------|--------|
| `approved` + `reviewed_by` + sello propio coincide | Firmado |
| `approved` + `reviewed_by` + sello propio difiere | **Firma rota** |

Una firma rota significa que el documento se editó después de firmarse. El [[Gate]] que dependía de esa firma vuelve a rojo automáticamente.

Esto resuelve el "bloquear un fichero y detectar cuando cambia" sin ningún mecanismo de lock: **firmar es bloquear**.

## El ledger es git

`reviewed_by` es la marca legible en el documento. La **prueba** es el commit que la introdujo: tiene autor, fecha, diff y admite firma GPG.

```bash
git log -p 06-review/coverage-report.md
```

Muestra la secuencia completa `draft → rejected → approved` con quién y cuándo. Un `rejected` corregido no se pierde. Es más defendible ante un cliente —o en una licitación pública— que un campo `actor` autodeclarado en un registro que el propio proceso escribe.

## Decisiones sin documento

Cuando una decisión no tiene ningún activo al que engancharse, se registra en `00-meta/ledger.jsonl`, append-only, una línea JSON por decisión.

Regla de diseño: **un gate que necesita el ledger es la señal de que falta un activo**. Antes de añadir una línea al registro, preguntarse qué documento debería existir y firmarse en su lugar.

## El append-only se verifica, no se confía

Declarar un registro append-only no basta. `agentic-framework` lo hace cumplir rechazando el diff:

- No se pueden **eliminar** entradas existentes.
- No se puede **reordenar** el histórico.
- No se puede mover un [[Gate]] a verde **sin entrada nueva** que lo justifique.

La tercera regla es la que cierra el agujero: sin ella, alguien puede poner un control en verde sin dejar rastro de quién lo hizo.

## Relación con el método

Ver [[Gate]] para cómo la firma se convierte en control de paso y [[Sello]] para el anclaje criptográfico. Hojas operativas: `01-kit-diseño/patrones-control/03-firma-anclada.md` y `04-ledger-append-only.md`.
