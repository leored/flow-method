---
aliases:
  - Activos
tags:
  - entity
---
Un Activo es el contenido que fluye a través de un [[Flow|Flujo]], transformándose y acumulando valor en cada [[Etapa]] hasta convertirse en un resultado accionable.

El nombre no es casual: como un activo financiero, **se aprecia con cada inversión de conocimiento, análisis o diseño** que el Flujo le aplica. El cliente no paga por un documento que pasó por etapas — paga por un activo que vale más de lo que costó producirlo.

## Características

Un Activo se distingue de un simple fichero por cuatro propiedades:

| Propiedad              | Significado                                       |
| ---------------------- | ------------------------------------------------- |
| **Fluye**              | Se mueve entre etapas, no es estático             |
| **Se transforma**      | Cambia de forma y contenido en cada etapa         |
| **Acumula valor**      | Cada etapa le añade algo concreto y medible       |
| **Mantiene identidad** | Es la misma pieza refinándose, no cosas distintas |

Un fichero que no cumple estas propiedades no es un Activo — es un recurso auxiliar del flujo (una referencia, un dato de entrada, un script de soporte).

## Ciclo de vida

Un Activo atraviesa tres estados a lo largo del flujo:

```
CRUDO ──────────▶ EN PROCESO ──────────▶ TERMINADO

  Input inicial       Se transforma          Resultado
  (brief, RFP,        etapa a etapa          accionable
   datos brutos)       (+valor)              (propuesta,
                                              plan, diseño)
```

### Crudo
El Activo entra al flujo como materia sin procesar: un brief del cliente, una RFP, datos sin analizar. Tiene potencial pero no valor consultivo todavía.

### En proceso
El Activo se transforma a medida que avanza por las etapas. Cada [[Etapa]] le aplica una operación de valor: análisis, estructuración, diseño, redacción, revisión. Es el mismo Activo con capas sucesivas de valor.

### Terminado
El Activo sale del flujo como resultado accionable. El cliente puede actuar inmediatamente con lo que recibe: una propuesta lista para presentar, un plan ejecutable, una arquitectura implementable.

## Activos encadenados

El output de una Etapa es el input de la siguiente. No hay saltos ni trabajo perdido.

```
RFP procesado (01) → Evaluación (02) → Plan (03) → Diseño (04) → Oferta (05)
```

Cada Activo tiene **trazabilidad** en dos direcciones:
- **Hacia atrás**: de dónde viene, qué input lo originó
- **Hacia adelante**: para qué sirve, qué etapa lo necesita

Cuando un Activo de una etapa alimenta a la siguiente, se crea una cadena de valor donde nada se produce sin propósito.

## Tipos de Activos

### Por formato

| Formato | Uso típico | Ventaja |
|---------|------------|---------|
| Markdown (.md) | Documentos narrativos, análisis, propuestas | Legible, versionable, procesable por agentes |
| YAML (.yml) | Configuración, metadatos estructurados | Estructurado, validable |
| JSON (.json) | Datos, matrices, estimaciones | Interoperable, procesable |
| Imágenes | Diagramas, capturas, evidencias | Complemento visual |
| PDF | Documentos de entrada del cliente | Fuente de referencia |

La regla general: **trabaja en Markdown, entrega en el formato del cliente**. Los Activos internos del flujo son siempre texto plano; el formato final (DOCX, PDF, PPT) se genera al compilar.

### Por rol en el flujo

| Rol | Descripción | Ejemplo |
|-----|-------------|---------|
| **Activo primario** | El que recorre todo el flujo de inicio a fin | La propuesta en un offer-flow |
| **Activo derivado** | Se genera en una etapa para alimentar otra | Una matriz de evaluación que alimenta el plan |
| **Activo de soporte** | Complementa al primario sin avanzar por el flujo | Un glosario, un checklist de validación |

## Estructura de un Activo

Los Activos en Markdown siguen una [[Plantilla]] que garantiza consistencia y facilita el trabajo de los agentes.

### Estructura base

```markdown
---
etapa: XX-nombre
estado: borrador | en-revision | aprobado | rechazado
autor: human:usuario           # o ai:modelo-version
co-autor: human:otro-usuario   # opcional
creado_en: YYYY-MM-DD
modificado_en: YYYY-MM-DD
# Si ha pasado un Gate:
aprobado_por: usuario
aprobado_en: YYYY-MM-DD
gate: NN-nombre-del-gate
---

# Título del Activo

> Propósito en una línea.

## Contenido
[Cuerpo principal del activo]

## Decisiones
[Decisiones tomadas y su justificación]

## Siguiente paso
[Qué etapa consume este activo y para qué]
```

### Metadatos (front-matter)

El front-matter del Activo permite rastrear su estado dentro del flujo. El campo `etapa` lo ubica en el proceso; el resto de campos son [[Traza|Trazas]] que registran quién ha hecho qué y cuándo.

| Campo | Propósito |
|-------|-----------|
| `etapa` | En qué etapa se encuentra actualmente |
| Campos de [[Traza]] | Estado, autoría, fechas y aprobación — ver la nota `Traza` para el detalle |

## Nomenclatura

Los Activos siguen la convención de nombres del proyecto:

```
[orden]-[nombre-descriptivo].[ext]
```

- Minúsculas con guiones (kebab-case)
- Prefijo numérico cuando el orden importa
- Nombre descriptivo que indique el contenido, no el formato
- `propuesta-tecnica.md` y no `documento.md`

