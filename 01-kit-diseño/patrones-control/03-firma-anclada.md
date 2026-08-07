# Patrón: Firma anclada

> Una persona da por bueno un [[Activo]] en su propio frontmatter, y la firma se rompe si el documento cambia después.

## Ficha

| | |
|---|---|
| **Problema** | «Esto lo ha dado por bueno alguien» vive en la cabeza de la gente, o en vocabularios distintos por documento. Y cuando alguien edita lo aprobado, la aprobación sigue ahí como si nada |
| **Solución** | Cuatro claves fijas en el frontmatter, más el hash del cuerpo al firmar. Si el cuerpo cambia, la firma queda rota y quien dependiera de ella vuelve a rojo |
| **Aplícalo cuando** | Hay documentos que alguien tiene que asumir antes de que el trabajo siga |
| **No lo apliques cuando** | El documento es un borrador de trabajo o un fichero derivado que se regenera. Firmar algo que se reescribe solo genera firmas rotas |
| **Coste** | Cuatro líneas de frontmatter y la disciplina de resellar al firmar |
| **Depende de** | [Sello de derivación](02-sello-de-derivacion.md) para el anclaje |

---

## Mecanismo

### El bloque de firma

Cuatro claves, iguales en todo [[Flow]] y en todo documento firmable:

| Clave | Obligatoria | Significado |
|-------|-------------|-------------|
| `status` | Sí | Estado del ciclo de vida del documento |
| `reviewed_by` | Al firmar | Email de quien lo revisó. Su **presencia** es la marca de que hubo persona |
| `reviewed_at` | Al firmar | Fecha ISO de la revisión |
| `note` | No | Motivo. Especialmente en `rejected` |

Valores de `status`:

| Valor | Significado |
|-------|-------------|
| `draft` | En elaboración. Nadie lo ha propuesto para revisión |
| `in_review` | Propuesto; pendiente de revisión |
| `approved` | Dado por bueno |
| `rejected` | Revisado y devuelto. `note` explica por qué |
| `superseded` | Reemplazado por una decisión posterior |

### La herramienta propone, la persona firma

Es la distinción que hace útil el mecanismo:

- **`status` lo mueve quien sea.** Una skill puede escribir `status: rejected` porque la aritmética no cuadra.
- **`reviewed_by` solo lo pone una persona.** Su presencia, y solo su presencia, significa firma humana.

Así un mismo documento distingue *"el validador dice que está bien"* de *"además alguien lo ha asumido"*, sin campos extra ni registro paralelo.

De ahí los dos predicados:

| Predicado | Verde cuando |
|-----------|--------------|
| `approved: <ruta>` | `status: approved`, lo haya movido quien sea |
| `signed: <ruta>` | Además `reviewed_by` con valor **y** sello propio íntegro |

### El anclaje: firmar es bloquear

Al firmar se guarda también el hash del cuerpo. A partir de ahí:

| Situación | Estado |
|-----------|--------|
| `approved` + `reviewed_by` + sello propio coincide | **Firmado** |
| `approved` + `reviewed_by` + sello propio difiere | **Firma rota** |

Una firma rota significa que el documento se editó después de firmarse. El gate que dependía de ella vuelve a rojo automáticamente.

Esto resuelve *"bloquear un fichero y detectar cuándo cambia"* sin ningún mecanismo de lock. No hay que congelar nada: basta con anclar la firma a lo que se firmó.

### El ledger es git

`reviewed_by` es la marca legible en el documento. La **prueba** es el commit que la introdujo: tiene autor, fecha, diff y admite firma GPG.

```bash
git log -p 04-decision/recomendacion.md
```

Muestra la secuencia completa `draft → rejected → approved` con quién, cuándo y por qué. Un `rejected` corregido no se pierde.

Es más defendible ante un cliente que un campo `actor` autodeclarado en un registro que el propio proceso escribe.

---

## Declaración

```yaml
---
status: approved
reviewed_by: <email de quien revisó>
reviewed_at: <fecha ISO>
note: "<motivo, sobre todo en rejected>"
seal:
  self: sha256:<hash del cuerpo al firmar>
---
```

Consumo desde un gate:

```yaml
passed_if:
  - signed: <ruta del documento>
```

---

## Ejemplo de uso

**Flow:** `strategy-flow` — resolver un problema de negocio complejo.

El problema real: `04-decision/` contiene la recomendación estratégica. El sponsor la aprueba en una reunión. Tres semanas después, durante la elaboración del plan, alguien matiza la recomendación —«en realidad acordamos la opción B con reservas»— y la edita. El plan de `05-plan/` se construye sobre algo que el sponsor nunca aprobó.

**El documento antes de firmar**

```yaml
---
titulo: "Recomendación: consolidación de plataformas"
status: in_review
seal:
  sources:
    - path: 03-opciones/comparativa-alternativas.md
      sha256: 4e19bb03fa15
      on_change: block
---

## Recomendación

Consolidar en la plataforma B, con migración escalonada en 18 meses...
```

**Tras la aprobación del sponsor**

```yaml
---
titulo: "Recomendación: consolidación de plataformas"
status: approved
reviewed_by: sponsor@cliente.com
reviewed_at: 2026-08-06
note: "Aprobada la opción B. Condicionada a mantener el equipo actual el primer año"
seal:
  self: sha256:8a4f2e0dc719
  sources:
    - path: 03-opciones/comparativa-alternativas.md
      sha256: 4e19bb03fa15
      on_change: block
---
```

**El gate que la consume**

```yaml
gates:
  - id: recomendacion_aprobada
    name: Recomendación aprobada por el sponsor
    phase: 05-plan
    owner: Director de Proyecto
    blocks: hard          # el plan compromete recursos del cliente
    passed_if:
      - signed: 04-decision/recomendacion.md
```

**Qué pasa en la práctica**

| Acción | Efecto |
|--------|--------|
| El analista mueve `status` a `approved` sin `reviewed_by` | `approved:` verde, `signed:` rojo. El gate no pasa: falta la persona |
| El sponsor firma | El gate pasa. La etapa `05-plan` se desbloquea |
| Alguien matiza el párrafo de la recomendación | El cuerpo cambia, `seal.self` deja de coincidir. **Firma rota**: el gate vuelve a rojo solo, sin que nadie lo note ni tenga que avisar |
| Se corrige la comparativa de `03-opciones` | El sello de origen difiere: el documento queda **caducado**, además de firmado. Dos señales distintas y ambas útiles |
| El sponsor vuelve a firmar tras el matiz | Nuevo `reviewed_at`, nuevo `seal.self`. `git log -p` conserva las dos firmas y el diff entre ellas |

**El caso que justifica el patrón** es el tercero. Sin anclaje, la edición pasa desapercibida y el plan se construye sobre una recomendación que el sponsor no vio. Con anclaje, el gate se cae solo.

---

## Antipatrones

| Síntoma | Regla |
|---------|-------|
| Nueve vocabularios distintos para «aprobado» | Cuatro claves iguales en todos los documentos. Es lo que permite un predicado único |
| Un campo «Estado» con un solo valor posible y sin lector | No expresa nada. Se elimina, no se migra a `status` |
| Se firma un fichero derivado que se regenera | Cada regeneración rompe la firma. Firmar la fuente, no el derivado |
| La firma la escribe la propia skill | `status` lo mueve quien sea; `reviewed_by` solo una persona. Si lo pone un script, deja de significar nada |
| Un `rejected` desaparece al corregirlo | No se pierde: `git log -p` conserva la secuencia. No hace falta registro aparte |
| Todo el mundo firma con la misma cuenta genérica | La firma pierde su función. `reviewed_by` identifica a la persona, no al rol |

---

## Origen

El bloque de firma en frontmatter con la distinción `status` / `reviewed_by`, y el argumento de git como prueba frente a un campo `actor` autodeclarado, vienen de `offer-flow`, que lo adoptó tras inventariar nueve vocabularios incompatibles para «estado de aprobación» en sus propios documentos.

El anclaje por hash —la firma rota— es la extensión que convierte la firma en el mecanismo de bloqueo, y no existía en el original.

---

Siguiente: [Ledger append-only](04-ledger-append-only.md) · Índice: [Patrones de Control](00-patrones-de-control.md)
