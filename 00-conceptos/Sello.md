---
aliases:
  - Sellos
  - Sellado
tags:
  - entity
---

Un Sello es la huella criptográfica de un contenido guardada junto a él, para poder responder después a una sola pregunta: **¿esto sigue siendo lo que era?**

Es el primitivo sobre el que se construyen la [[Firma]] y la detección de deriva. No es un mecanismo de seguridad —quien edita un [[Activo]] puede recalcular su sello— sino un mecanismo de **coherencia**: evita que nadie trabaje sobre algo que dejó de ser válido sin darse cuenta.

## Tres sellos, la misma aritmética

Un sello guarda siempre un par `(referencia, hash)`. Lo que cambia es de quién se guarda el hash:

| Tipo | Guarda el hash de | Responde a | Cuando difiere |
|------|-------------------|------------|----------------|
| **Sello propio** | El propio documento, tal como estaba al firmarlo | ¿Sigue siendo lo que se firmó? | La [[Firma]] está rota |
| **Sello de origen** | Cada fuente de la que deriva | ¿Las fuentes siguen vigentes? | El activo está caducado |
| **Sello de proceso** | La [[Plantilla]], skill o prompt que lo generó | ¿Se generó con el proceso actual? | El activo está obsoleto |

Esta es la razón de que "bloquear un fichero" y "detectar que una derivación caducó" no sean dos mecanismos: son el mismo cálculo aplicado a distintas direcciones del grafo.

**El sello de proceso es el menos evidente.** Un activo puede tener todas sus fuentes intactas y aun así estar mal: se generó con la versión anterior de la plantilla. Es lo que permite que una mejora del método llegue a las instancias que ya están en marcha, y no solo a las que empiecen de cero.

## Qué se sella

El **cuerpo** del documento, no el frontmatter:

```
hash = sha256(cuerpo sin frontmatter, saltos normalizados a \n,
              sin espacios al final de línea, sin línea en blanco final)
```

Se excluye el frontmatter por dos motivos:

1. El sello propio no puede incluirse a sí mismo.
2. Los metadatos son volátiles. Que alguien mueva `status: draft` a `in_review` no debe caducar todo lo que deriva de ese documento.

**Consecuencia a tener presente:** si un dato relevante vive en el frontmatter, el sello no lo vigila. Para esos casos se usa el predicado `frontmatter:` de forma explícita, o se baja el dato al cuerpo.

Para ficheros no textuales (`.docx`, `.xlsx`, imágenes) se sella el binario completo y el sello vive en un fichero adyacente `<nombre>.seal.yml`.

## Estados derivados de un sello

| Estado | Condición |
|--------|-----------|
| Fresco | Todos los sellos coinciden |
| A la deriva | Difiere un origen declarado como aviso |
| Caducado | Difiere un origen declarado como bloqueante |
| Obsoleto | Difiere el sello de proceso |
| Sin sellar | El activo declara procedencia pero no tiene sellos |

## La deriva no se propaga sola

Si A está caducado y B deriva de A, B **no** está caducado mientras el contenido de A no cambie. B deriva del contenido de A, y ese contenido es el mismo. Cuando se regenere A, su cuerpo cambiará y B caducará entonces.

Es deliberado: evita cascadas de falsas alarmas que acaban entrenando al equipo a ignorar el semáforo.

## El sello no lo detecta todo

El hash responde a *"¿cambió el contenido?"*. No responde a *"¿siguen existiendo las mismas piezas?"*. Para eso hace falta el otro tipo de deriva:

| | Deriva de contenido | Deriva referencial |
|---|---|---|
| **Detecta** | Que una fuente cambió | Que un identificador aparece en un sitio y falta en otro |
| **Mecanismo** | Comparar hashes | Comparar inventarios de IDs |
| **Ejemplo** | El pliego cambió; el capítulo caducó | `DC-TA-004` está en el workstream y falta en el log de estado |

Las dos son necesarias y ninguna sustituye a la otra. Hojas operativas: `01-kit-diseño/patrones-control/02-sello-de-derivacion.md` y `05-coherencia-referencial.md`.

## Relación con el método

El sello es la forma ejecutable del segundo principio del [[Manifesto|Manifiesto]] —*activos encadenados, con trazabilidad hacia atrás*—. Sin sello, la trazabilidad es una declaración de intenciones; con sello, es verificable.

Ver [[Gate]] para cómo se consumen los sellos como controles de paso.
