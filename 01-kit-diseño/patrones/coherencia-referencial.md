---
tags:
  - patron
estado: activo
---
# Coherencia referencial

> Cuando un mismo identificador debe aparecer en varios documentos, comparar inventarios en lugar de contenidos.

## Problema

Un [[Flow]] suele tener una **fuente de verdad repartida** y una o varias **vistas consolidadas**: fichas individuales por un lado, catálogo o índice maestro por otro.

Nada garantiza que coincidan. Se crea un elemento en su ficha y nadie lo añade al índice. Se retira otro y queda huérfano en el catálogo. Se le asigna un precio a algo que se descartó semanas antes.

El [[sello-de-derivacion|Sello de derivación]] no lo detecta, y es importante entender por qué: los documentos **cambiaron legítimamente**, cada uno por su lado y en su momento. Ningún hash está descuadrado. La incoherencia no está en el contenido de ningún fichero, sino en el conjunto de piezas que cada uno declara.

## Solución

Extraer el inventario de identificadores de la fuente y de cada vista, y comparar los conjuntos. No compara contenidos: compara **qué piezas existen en cada sitio**.

| Desajuste | Significado | Acción |
|-----------|-------------|--------|
| Identificador en la fuente, ausente en una vista | Se creó y no se propagó | Añadirlo a la vista |
| Identificador en una vista, ausente en la fuente | Se retiró de la fuente | Marcarlo descartado — **no borrarlo** |

La segunda acción es la que distingue este patrón de una simple validación. Un elemento retirado no se elimina de la vista: se marca, con fecha, motivo y sustituto si lo hay. Borrar es la forma más fácil de ocultar una decisión, y para un cliente un elemento descartado con su motivo suele valer más que su ausencia silenciosa.

### Declaración

```yaml
coherencia:
  patron_id: 'SRV-[0-9]{3}'
  fuente: 03-diseño/servicios/*.md
  vistas:
    - 04-pricing/modelo-precios.md
    - 05-catalogo/catalogo.md
```

### Ejemplo

En un flow de diseño de catálogo de servicios, cada servicio nace como ficha en `03-diseño/`, recibe modelo de precio en `04-pricing/` y aparece en el catálogo publicable de `05-catalogo/`. Tres sitios, ninguna garantía.

| Acción | Detección | Efecto |
|--------|-----------|--------|
| Se crea la ficha de `SRV-014` | Presente en fuente, ausente en las dos vistas | Aviso al guardar: faltan dos sitios |
| Se le pone precio pero no se publica | Sigue ausente del catálogo | El aviso persiste, con un solo pendiente |
| Se retira la ficha de `SRV-007` | Presente en las dos vistas, ausente en fuente | Aviso: candidato a marcar descartado |
| Se corrige la descripción de `SRV-003` | Nada | El inventario no cambió. Ese caso lo cubre el sello, no este patrón |
| Se intenta publicar con `SRV-014` sin precio | Inventario descuadrado | El [[Gate]] de publicación no pasa |

Cómo queda el descarte en la vista:

```markdown
| SRV-007 | Migración a plataforma X | Descartado | 2026-08-13 |
```

> Descartado 2026-08-13 · motivo: el partner retira el soporte · sustituido por SRV-019

La fila no desaparece. Dentro de seis meses, cuando alguien pregunte por qué el catálogo no incluye ese servicio, la respuesta está escrita.

El ejemplo muestra las dos exigencias del mismo Check: **avisa** durante el diseño, para que nadie se olvide, y **bloquea** en el Gate de publicación, donde el error sale del equipo.

## Reparto de responsabilidades

| Va en el script | Va en el agente |
|-----------------|-----------------|
| Extraer los identificadores de fuente y vistas | Añadir el elemento que falta a la vista |
| Comparar conjuntos y listar huérfanos en ambos sentidos | Redactar el motivo del descarte |
| Contar pendientes y emitir veredicto | Decidir si un huérfano es un olvido o una retirada |
| Comprobar que ninguna fila preexistente desapareció | — |

## Convenciones

1. **El identificador es sintáctico y unívoco.** Un script tiene que encontrarlos todos con una expresión regular. Si la sintaxis admite variantes, el recuento miente.
2. **El patrón se acota a la zona que declara inventario.** Un identificador citado en un párrafo explicativo cuenta como presencia y enmascara el hueco.
3. **La detección es simétrica.** Faltar en la vista y sobrar en la vista son fallos distintos con acciones distintas. Comprobar solo un sentido deja huérfanos permanentes.
4. **Las vistas consolidadas son append-only.** Los estados se modifican in situ; las filas no se eliminan.
5. **No aplicar a vistas generadas.** Si la vista se produce automáticamente desde la fuente, es derivación: usar [[sello-de-derivacion|Sello de derivación]].

## Verificación

Norma obligatoria: **ningún [[Activo]] de vista consolidada con `estado: aprobado` tiene el inventario descuadrado respecto a su fuente.**

El [[Check]] es determinista porque pregunta por un recuento, no por la calidad de nada: cero huérfanos, pass. Corre en el [[Gate]] de la etapa que publica o consume la vista.

Durante el trabajo conviene además una comprobación no bloqueante que avise al editar el fichero, cuando quien lo tocó aún tiene el contexto en la cabeza. Es el mismo Check con distinta consecuencia.

## Ventajas

- **Cubre el hueco del hash** — detecta la incoherencia que ningún sello puede ver
- **Coste mínimo** — una expresión regular y una lista de rutas
- **Auditoría del descarte** — el append-only convierte una retirada en una decisión documentada
- **Aviso oportuno** — al editar, no en una revisión posterior

## Modos de fallo

- **Identificador ambiguo.** Si la sintaxis tiene variantes, el script pierde ocurrencias y da cero cuando quedan huecos. Es peor que no comprobar: produce falsa seguridad.
- **Borrado en lugar de descarte.** El huérfano desaparece de la vista y el Check pasa. Se ha cerrado la incoherencia perdiendo la decisión.
- **Bloqueo prematuro.** Un inventario descuadrado a mitad de trabajo casi nunca justifica frenar. Bloquear durante el diseño convierte el patrón en estorbo.
- **Aplicación a vistas generadas.** Comprobar coherencia contra algo que se regenera es redundante y esconde que falta un sello.

## Relación con otros conceptos

| Concepto | Relación |
|----------|----------|
| [[Check]] | El recuento de huérfanos es lo que hace determinista el veredicto |
| [[Gate]] | Es donde se exige el inventario cuadrado |
| [[Activo]] | Fuente y vistas son Activos; el patrón vigila la relación entre ellos |
| [[sello-de-derivacion\|Sello de derivación]] | Cubren derivas complementarias: contenido que cambia frente a piezas que faltan |
| [[resolucion-diferida\|Resolución diferida]] | Comparten la idea de convertir una propiedad difusa en un recuento verificable |
| [[normas-obligatorias\|Normas obligatorias]] | "Ninguna vista aprobada tiene el inventario descuadrado" es una de ellas |
