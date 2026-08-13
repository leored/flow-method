---
aliases:
  - Trazas
tags:
  - entity
---
Una Traza es el registro de una acción sobre un [[Activo]]: quién la hizo, cuándo, y en qué estado quedó el Activo tras ella.

Las Trazas no son un artefacto separado. Viven en el **front-matter** del propio Activo. El historial completo lo aporta git — el front-matter refleja únicamente el estado actual.

## Propósito

Saber en cualquier momento quién ha tocado cada Activo, en qué estado está, y quién lo ha aprobado si ha pasado por un [[Gate]]. Es el nivel mínimo de trazabilidad y auditabilidad que un Flow necesita.

No pretende ser un sistema de evidencias inmutable. Confía en git como log firmado.

## Campos

El front-matter de un Activo se enriquece con los siguientes campos de traza:

| Campo | Propósito | Ejemplo |
|-------|-----------|---------|
| `estado` | Estado actual del Activo | `borrador`, `en-revision`, `aprobado`, `rechazado` |
| `autor` | Quien ha producido la versión actual | `human:leopoldo.colorado` o `ai:claude-opus-4-8` |
| `co-autor` | Segunda contribución relevante (opcional) | Mismo formato que `autor` |
| `creado_en` | Fecha de creación del Activo | `2026-07-15` |
| `modificado_en` | Fecha de última modificación sustantiva | `2026-07-16` |
| `aprobado_por` | Humano que firmó el Gate | `leopoldo.colorado` |
| `aprobado_en` | Fecha de aprobación | `2026-07-16` |
| `gate` | Gate concreto que validó el Activo | `03-revision-cliente` |

Los campos de aprobación solo aparecen cuando el Activo ha atravesado un [[Gate]].

## Autor humano y autor IA

El prefijo distingue el tipo de actor:

- `human:<usuario>` para personas
- `ai:<modelo-version>` para agentes de IA

Esto permite responder a preguntas como *¿qué Activos han sido tocados por IA sin revisión humana posterior?* con un simple grep.

Regla firme: **una IA nunca firma un Gate**. El campo `aprobado_por` es siempre humano.

## Estados canónicos

| Estado | Significado |
|--------|-------------|
| `borrador` | En elaboración, no listo para revisión |
| `en-revision` | Terminado, esperando validación |
| `aprobado` | Firmado en un Gate, listo para consumir |
| `rechazado` | Rechazado en un Gate, requiere iteración |

## Ejemplo

```yaml
---
etapa: 03-analisis
estado: aprobado
autor: ai:claude-opus-4-8
co-autor: human:leopoldo.colorado
creado_en: 2026-07-15
modificado_en: 2026-07-16
aprobado_por: leopoldo.colorado
aprobado_en: 2026-07-16
gate: 03-revision-cliente
---
```

