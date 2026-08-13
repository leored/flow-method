---
aliases:
  - Checks
tags:
  - entity
---
Un Check es una **verificación ejecutable** con veredicto determinista (pass/fail) que corre en un [[Gate]] para garantizar que el método del [[Flow]] se está ejecutando correctamente.

Los Checks son el mecanismo por el que el método pasa de ser una convención a ser algo verificable.

## Tipos

| Tipo | Ejecutor | Ejemplo |
|------|----------|---------|
| **Automático** | Una skill o agente IA | Validar el hash del contenido, comprobar campos obligatorios del front-matter, correr un linter |
| **Con aprobación** | Un humano | Revisión editorial, validación con cliente, firma de sign-off |

Un Gate puede combinar los dos tipos. Un Check automático nunca sustituye a uno con aprobación cuando el Gate la exige.

## Anatomía

Un Check especifica al menos:

| Campo | Propósito |
|-------|-----------|
| `nombre` | Identificador legible |
| `tipo` | `automatico` o `aprobacion` |
| `sobre` | Qué [[Activo]] verifica |
| `criterio` | Condición que debe cumplirse |
| `ejecutor` | Skill, agente o rol humano que lo corre |
| `bloqueante` | Si su fallo bloquea el [[Gate]] (por defecto: sí) |

## Qué produce un Check

Al ejecutarse, un Check produce:

- Un **veredicto**: pass o fail.
- Una entrada de [[Traza]] en el Activo verificado (autor del Check, fecha, resultado).
- Si el Check verifica integridad de contenido, el `aprobado_hash` correspondiente.

## Reglas operativas

Las siguientes reglas son invariantes del sistema. Si un flow rompe alguna, deja de ser verificable.

1. **Veredicto determinista.** Un Check ejecutado dos veces sobre el mismo contenido produce el mismo resultado. No hay "casi pasa".
2. **Composición estricta del Gate.** Un [[Gate]] solo pasa si todos sus Checks bloqueantes pasan.
3. **Aprobación humana intransferible.** Un Check automático nunca sustituye a uno con aprobación cuando el Gate la exige. La IA no firma Gates.
4. **Invalidación por modificación.** Modificar un [[Activo]] con `estado: aprobado` invalida sus Checks. El estado retorna a `en-revision` y los Checks deben re-ejecutarse.
5. **Autoría explícita en la Traza.** Un Check automático deja `autor: ai:...` en el Activo; uno de aprobación registra al humano en `aprobado_por`. No se ocultan roles.

## Aplicación del mecanismo

Las reglas describen el modelo. La aplicación efectiva se distribuye en tres niveles, y cada flow elige hasta dónde llegar según su exigencia:

| Nivel | Cómo se aplica | Alcance |
|-------|----------------|---------|
| **Local** | Hooks de git que degradan el estado al detectar modificaciones | Soft, evitable con `--no-verify` |
| **CI** | Pipelines que re-ejecutan Checks y verifican firmas en cada push | Hard, bloqueante en la rama principal |
| **Externo** | Notarios o servicios de timestamping | Opcional, para escenarios regulados |

