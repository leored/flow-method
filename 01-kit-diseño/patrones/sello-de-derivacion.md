---
tags:
  - patron
estado: activo
---
# Sello de derivación

> El Activo derivado guarda la huella de sus fuentes. Si la fuente cambia, el derivado deja de ser válido y lo dice.

## Problema

Un [[Activo]] se produce a partir de otro. Mientras se trabaja aguas abajo, la fuente sigue moviéndose: se corrige un análisis, se amplía un inventario, se rehace una arquitectura.

Nadie se acuerda de regenerar lo que ya estaba escrito. El [[Activo]] derivado sigue con `estado: aprobado` y describiendo una realidad que ya no existe. No hay error, no hay aviso: hay un entregable falso que aparenta estar cerrado.

[[Check]] cubre el caso de que el propio Activo cambie tras aprobarse — la regla de invalidación por modificación, con `aprobado_hash`. Pero no cubre que cambie **aquello de lo que el Activo deriva**. Ahí el Activo no se ha tocado: sigue idéntico a como se firmó, y por eso ningún Check lo detecta.

## Solución

Al generar el Activo se guarda en su front-matter el hash del cuerpo de cada fuente. Comparar después es aritmética: si el hash actual de la fuente difiere del guardado, el derivado caducó.

Es el mismo cálculo que `aprobado_hash`, aplicado en la otra dirección del grafo:

| Sello | Guarda el hash de | Responde a | Dónde se define |
|-------|-------------------|------------|-----------------|
| **Propio** | El propio Activo al aprobarse | ¿Sigue siendo lo que se firmó? | `aprobado_hash`, ver [[Check]] |
| **De origen** | Cada fuente de la que deriva | ¿Las fuentes siguen vigentes? | Este patrón |
| **De proceso** | La [[Plantilla]] o skill que lo generó | ¿Se generó con el proceso actual? | Este patrón |

El sello de proceso es el menos evidente. Un Activo puede tener todas sus fuentes intactas y estar mal porque se generó con la versión anterior de la plantilla. Es lo que permite que una mejora del método alcance a las instancias ya en marcha, y no solo a las que empiecen de cero.

### Front-matter

```yaml
---
etapa: 03-detalle
estado: aprobado
autor: ai:claude-opus-5
aprobado_por: leopoldo.colorado
aprobado_en: 2026-08-13
aprobado_hash: sha256:8a4f2e0dc719
deriva_de:
  proceso:
    plantilla: modulo-tecnico@2.1.0
    hash: sha256:71b3ce09aa42
  fuentes:
    - ruta: 02-estructura/arquitectura.md
      hash: sha256:a3f10b92cc71
      al_cambiar: invalida
    - ruta: 01-discovery/inventario-sistema.md
      hash: sha256:c418ff7d0e93
      al_cambiar: avisa
---
```

### Política por arista

| `al_cambiar` | Efecto | Cuándo |
|--------------|--------|--------|
| `invalida` | El Activo pasa a `en-revision`. El Check bloquea | Trabajar sobre el Activo caducado produce algo **incorrecto** |
| `avisa` | Se registra la deriva sin bloquear | Produce algo **desactualizado**, pero no falso |
| `ignora` | Se deja constancia del linaje, no se vigila | El vínculo es de contexto, no de contenido |

Es la decisión más específica del dominio del patrón, y la única que no se deduce del código: se toma arista por arista al diseñar el flow.

### Ejemplo

En un flow de documentación técnica, la etapa `03-detalle/` documenta módulo a módulo a partir de la arquitectura levantada en `02-estructura/`. Mientras se documenta el módulo 7, alguien corrige la arquitectura porque dos componentes estaban mal conectados.

```
01-discovery/inventario-sistema.md
        │
        ▼
02-estructura/arquitectura.md ──────┬──▶ 03-detalle/modulo-*.md
02-estructura/componentes.md ───────┘            │
                                                 ▼
                                        04-guias/guia-operacion.md
```

| Acción | Efecto |
|--------|--------|
| Se corrige `arquitectura.md` | Los seis módulos ya aprobados vuelven a `en-revision`. El panel los lista |
| Se regenera el módulo 3 | Su sello se actualiza. Vuelve a `aprobado`. Los otros cinco siguen abiertos |
| Se amplía el inventario | Los módulos quedan a la deriva: aviso, no bloqueo |
| Se publica `modulo-tecnico@3.0.0` | Todos los módulos quedan obsoletos: se generaron con la plantilla anterior |
| El módulo 3 está caducado y la guía deriva de él | La guía sigue vigente hasta que el módulo 3 se regenere de verdad |

El último caso es deliberado: la deriva **no se propaga sola**. La guía deriva del *contenido* del módulo 3, y ese contenido no ha cambiado todavía. Propagar en cascada produciría rojos que nadie puede resolver y entrenaría al equipo a ignorar el semáforo.

## Reparto de responsabilidades

| Va en el script | Va en el agente |
|-----------------|-----------------|
| Calcular el hash del cuerpo de cada fuente | Declarar de qué deriva el Activo al crearlo |
| Comparar contra los sellos guardados | Decidir si una arista invalida, avisa o se ignora |
| Degradar el `estado` cuando un sello `invalida` difiere | Regenerar el contenido cuando el sello ha caducado |
| Reescribir los sellos al regenerar | — |
| Listar los Activos caducados u obsoletos | — |

## Convenciones

1. **Se sella el cuerpo, no el front-matter.** El sello propio no puede incluirse a sí mismo, y los campos de [[Traza]] son volátiles: mover `estado` no debe caducar todo lo que deriva del Activo.
2. **La normalización es parte del cálculo.** Saltos a `\n`, sin espacios al final de línea, sin línea en blanco final. Sin esto, dos entornos dan hashes distintos para el mismo contenido y el Check deja de ser determinista.
3. **Sellar es parte de generar.** Quien regenera el Activo reescribe sus sellos en la misma ejecución. Si es un paso aparte, se olvida y el Activo queda en rojo permanente.
4. **Un Activo sin `deriva_de` no participa.** El patrón no se aplica a Activos de entrada ni a los que nadie deriva.
5. **Para Activos no textuales**, se sella el binario completo y el bloque vive en un fichero adyacente `<nombre>.sello.yml`.

## Verificación

Norma obligatoria: **ningún [[Activo]] con `estado: aprobado` tiene un sello `invalida` que difiera.**

El [[Check]] es determinista: recalcula hashes y compara. No valora nada. Corre en el [[Gate]] de la etapa que consume el Activo derivado, y su fallo degrada el `estado` a `en-revision` — la misma consecuencia que la invalidación por modificación de [[Check]], por el mismo motivo.

Los sellos con `al_cambiar: avisa` no bloquean el Gate. Se reportan.

## Ventajas

- **Trazabilidad verificable** — el segundo principio del [[Manifesto|manifiesto]] deja de ser una declaración de intenciones
- **Detección sin vigilancia** — nadie tiene que acordarse de avisar; el Activo caduca solo
- **Propagación del método** — el sello de proceso lleva una mejora de plantilla a las instancias vivas
- **Coste marginal** — es un hash y una comparación, sobre un mecanismo (`aprobado_hash`) que ya existe

## Modos de fallo

- **Inflación de `invalida`.** Si todas las aristas bloquean, todo aparece caducado siempre y el equipo aprende a ignorarlo. Solo bloquea lo que produce algo *incorrecto*, no lo que produce algo *viejo*.
- **Sellado desacoplado de la generación.** Se regenera el Activo y sigue en rojo porque nadie resella. El patrón se percibe como estorbo y se abandona.
- **Cambio relevante en el front-matter.** El sello no lo ve. Si un dato que importa vive en la cabecera, hace falta un Check aparte o bajarlo al cuerpo.
- **Grafo sin dibujar.** Declarar `deriva_de` a ojo produce fuentes olvidadas. El patrón exige haber dibujado el grafo del flow antes.

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[Check]] | Aporta el sello propio (`aprobado_hash`) y la regla de invalidación que este patrón extiende a las fuentes |
| [[Gate]] | Es donde corre el Check que compara los sellos |
| [[Activo]] | Es lo que se sella, y lo que caduca |
| [[Traza]] | El sello vive junto a ella, en el front-matter |
| [[Plantilla]] | El sello de proceso apunta a su versión |
| [[coherencia-referencial\|Coherencia referencial]] | Detecta la deriva que el hash no ve: piezas que faltan, no contenido que cambió |
| [[normas-obligatorias\|Normas obligatorias]] | "Ningún Activo aprobado tiene sellos invalidados" es una de ellas |
