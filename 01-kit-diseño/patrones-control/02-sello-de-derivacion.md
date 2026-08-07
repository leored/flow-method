# Patrón: Sello de derivación

> Guardar en el activo derivado la huella de sus fuentes, para detectar cuándo hay que regenerarlo.

## Ficha

| | |
|---|---|
| **Problema** | Un [[Activo]] se genera a partir de otro. El origen cambia y nadie se acuerda de regenerar lo derivado. El entregable sale con datos de la versión anterior |
| **Solución** | Al generar, guardar el hash de cada fuente en el frontmatter del derivado. Comparar después: si el hash actual difiere del guardado, el activo caducó |
| **Aplícalo cuando** | Hay activos generados a partir de otros y el origen se sigue moviendo mientras se trabaja aguas abajo |
| **No lo apliques cuando** | El origen está congelado antes de derivar nada, o la cadena es tan corta que un vistazo basta |
| **Coste** | Recalcular hashes al escribir. Es barato, pero exige disciplina: un sello que no se actualiza al regenerar produce falsos rojos |
| **Depende de** | Nada. Es el patrón más autónomo |

---

## Mecanismo

Un sello guarda un par `(referencia, hash)`. Tres variantes, la misma aritmética:

| Tipo | Guarda el hash de | Responde a | Cuando difiere |
|------|-------------------|------------|----------------|
| **De origen** | Cada fuente de la que deriva | ¿Las fuentes siguen vigentes? | Activo **caducado** |
| **De proceso** | La [[Plantilla]] o skill que lo generó | ¿Se generó con el proceso actual? | Activo **obsoleto** |
| **Propio** | El propio documento al firmarlo | ¿Sigue siendo lo que se firmó? | Ver [Firma anclada](03-firma-anclada.md) |

### Qué se sella

El **cuerpo** del documento, no el frontmatter:

```
hash = sha256( cuerpo sin frontmatter,
               saltos de línea normalizados a \n,
               sin espacios al final de línea,
               sin línea en blanco final )
```

Se representa truncado a 12 caracteres: `sha256:3f9a1c7d2b04`.

Se excluye el frontmatter por dos motivos: el sello propio no puede incluirse a sí mismo, y los metadatos son volátiles —que alguien mueva `status: draft` a `in_review` no debe caducar todo lo que deriva del documento—.

> **Consecuencia a tener presente.** Si un dato relevante vive en el frontmatter, el sello no lo vigila. Para esos casos se usa el predicado `frontmatter:` de forma explícita, o se baja el dato al cuerpo.

**Ficheros no textuales** (`.docx`, `.xlsx`, `.png`): se sella el binario completo y el bloque vive en `<nombre>.seal.yml` adyacente.

### El sello de proceso

Un activo puede tener todas sus fuentes intactas y aun así estar mal: se generó con la versión anterior de la plantilla.

Es lo que permite que una mejora del método llegue a las instancias vivas. Publicas una plantilla nueva, y todo lo generado con la anterior aparece marcado como obsoleto en su panel. Sin esto, las mejoras del flow solo alcanzan a las instancias que empiecen desde cero.

> Decisión abierta: qué cambio de versión de plantilla justifica marcar obsoleto. Si lo hace cualquier cambio, cada retoque menor marca en rojo todas las instancias vivas.

### La deriva no se propaga sola

Si A está caducado y B deriva de A, B **no** está caducado mientras el contenido de A no cambie. B deriva del contenido de A, y ese contenido es el mismo. Cuando se regenere A, su cuerpo cambiará y B caducará entonces.

Es deliberado: evita cascadas de falsas alarmas que acaban entrenando al equipo a ignorar el semáforo.

### Lo que el sello no ve

El hash responde a *"¿cambió el contenido?"*. No responde a *"¿siguen estando las mismas piezas en todos los sitios?"*. Para eso hace falta [Coherencia referencial](05-coherencia-referencial.md).

---

## Declaración

En el frontmatter del activo derivado:

```yaml
---
seal:
  process:                            # con qué se generó
    template: <nombre-plantilla>@<versión>
    sha256: <hash>
  sources:                            # de qué deriva
    - path: <ruta de la fuente>
      sha256: <hash del cuerpo de la fuente al generar>
      on_change: block | warn | ignore
---
```

### Política por arista

| `on_change` | Efecto cuando la fuente cambia | Cuándo usarlo |
|-------------|-------------------------------|---------------|
| `block` | El activo queda **caducado**. `fresh:` en rojo | Trabajar sobre el activo caducado produce algo **incorrecto** |
| `warn` | El activo queda **a la deriva**. Aviso | Produce algo **desactualizado**, pero no falso |
| `ignore` | Se registra el linaje, no se vigila | El vínculo es de contexto, no de contenido |

Esta es la decisión más específica del dominio y la única que no se puede deducir del código. Se toma arista por arista.

### Estados resultantes

| Estado | Condición |
|--------|-----------|
| Fresco | Todos los sellos coinciden |
| A la deriva | Difiere un origen con `on_change: warn` |
| Caducado | Difiere un origen con `on_change: block` |
| Obsoleto | Difiere el sello de proceso |
| Sin sellar | Declara procedencia pero no tiene sellos |

---

## Ejemplo de uso

**Flow:** `doctech-flow` — documentar un sistema técnico existente.

El problema real: `03-detalle/` documenta módulo a módulo a partir de la arquitectura levantada en `02-estructura/`. Mientras se documenta el módulo 7, alguien corrige la arquitectura porque descubrió que dos componentes estaban mal conectados. Los módulos 1 a 6 quedan describiendo una arquitectura que ya no es.

**Grafo de derivación**

```
01-discovery/inventario-sistema.md
        │
        ▼
02-estructura/arquitectura.md ──────┬──▶ 03-detalle/modulo-*.md
02-estructura/componentes.md ───────┘            │
                                                 ▼
                                        04-guias/guia-operacion.md
```

**Sellos en un documento de módulo**

```yaml
---
titulo: "Módulo de facturación"
seal:
  process:
    template: modulo-tecnico@2.1.0
    sha256: 71b3ce09aa42
  sources:
    - path: 02-estructura/arquitectura.md
      sha256: a3f10b92cc71
      on_change: block        # si cambia la arquitectura, esto es FALSO
    - path: 02-estructura/componentes.md
      sha256: 9c02ee41d7aa
      on_change: block
    - path: 01-discovery/inventario-sistema.md
      sha256: c418ff7d0e93
      on_change: warn         # cambia el inventario: queda viejo, no falso
---
```

**Y en la guía de operación**

```yaml
---
seal:
  sources:
    - path: 03-detalle/modulo-facturacion.md
      sha256: 5d81a0c4be27
      on_change: warn         # la guía sobrevive a un retoque del detalle
    - path: 02-estructura/arquitectura.md
      sha256: a3f10b92cc71
      on_change: block
---
```

**Qué pasa en la práctica**

| Acción | Efecto |
|--------|--------|
| Se corrige `arquitectura.md` | Los seis módulos ya escritos pasan a **caducado**. El panel los lista |
| Se regenera el módulo 3 | Su sello se actualiza. Vuelve a fresco. Los otros cinco siguen en rojo |
| Se amplía el inventario con dos servidores más | Los módulos pasan a **a la deriva**. Aviso, no bloqueo |
| Se publica `modulo-tecnico@3.0.0` | Todos los módulos pasan a **obsoleto**: se generaron con la plantilla vieja |
| El módulo 3 está caducado y la guía deriva de él | La guía sigue fresca hasta que el módulo 3 se regenere de verdad |

**Cómo se consume desde un gate**

```yaml
gates:
  - id: detalle_vigente
    name: Documentación de módulos vigente
    phase: 04-guias
    blocks: soft
    passed_if:
      - fresh: 03-detalle/*.md
```

---

## Antipatrones

| Síntoma | Regla |
|---------|-------|
| Todo aparece caducado siempre | Demasiadas aristas en `block`. Revisar cuáles producen algo *incorrecto* y cuáles solo *viejo* |
| El equipo ignora el semáforo | Consecuencia del anterior. Unos pocos falsos positivos y el mecanismo muere |
| Se regenera el activo y sigue en rojo | El proceso de generación no resella. El sellado tiene que ser parte de generar, no un paso aparte |
| Un cambio relevante no lo detecta el sello | El dato vive en el frontmatter. Bajarlo al cuerpo o vigilarlo con `frontmatter:` |
| Nadie sabe de qué deriva un activo | Falta el bloque `sources`. Sin él la trazabilidad hacia atrás es una declaración de intenciones |

---

## Origen

El sellado de binarios con hash de contexto y SHA-256 del fichero está en producción en `offer-flow` para las plantillas descargadas de repositorio externo.

El sello de proceso no viene de ningún mecanismo previo del catálogo: se propone aquí porque es la única forma de que una mejora de plantilla alcance a las instancias que ya están en marcha.

---

Siguiente: [Firma anclada](03-firma-anclada.md) · Índice: [Patrones de Control](00-patrones-de-control.md)
