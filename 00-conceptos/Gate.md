---
aliases:
  - Gates
  - Control de paso
tags:
  - entity
---

Un Gate es un control que debe estar en verde para que el trabajo siga adelante. Es la forma que tiene un [[Flow]] de decir *"aquí no se pasa hasta que esto se cumpla"*.

Un Gate no ejecuta trabajo ni produce activos. **Evalúa evidencia** y emite un veredicto con su justificación.

## Dos gates que no se parecen en nada

| | Gate de salida | Gate de entrada |
|---|---|---|
| **Cuándo** | Antes de avanzar de [[Etapa]] | Antes de producir un [[Activo]] |
| **Qué vigila** | El estado del repositorio | Lo que el agente sabe |
| **Pregunta** | ¿Está esto en verde? | ¿Has investigado antes de escribir? |
| **Mecanismo** | Predicados sobre ficheros | Denegar → exigir hechos → permitir |

El **gate de salida** es el clásico: cobertura de requisitos firmada antes de compilar el entregable.

El **gate de entrada** es menos obvio y viene del patrón *fact-forcing* de ECC. Su hallazgo experimental: pedirle a un modelo que se autoevalúe no funciona —a *"¿estás seguro?"* la respuesta siempre es sí—, pero exigirle hechos concretos sí, porque **el acto de investigar cambia el resultado**. En sus pruebas A/B, la calidad sube 2,25 puntos sobre 10.

Traducido al método: antes de escribir un capítulo de oferta, exigir que se cite el requisito del pliego que cubre, dónde está resuelto en el diseño y qué otros capítulos lo referencian. No es burocracia: es lo que evita el capítulo genérico.

## Anatomía de un gate de salida

```yaml
- id: cobertura_requisitos
  name: Cobertura de requisitos
  phase: 06-review
  owner: Responsable de Oferta
  blocks: soft
  passed_if:
    - fresh: 06-review/coverage-report.md
    - signed: 06-review/coverage-report.md
  evidence: 06-review/evidencias/cobertura-{fecha}.md
```

| Campo | Para qué |
|-------|----------|
| `id` | Identificador estable. Lo referencian skills y comandos |
| `name` | Etiqueta legible, en el idioma del flow |
| `phase` | [[Etapa]] cuyo avance condiciona |
| `owner` | Rol responsable de ponerlo en verde |
| `blocks` | Qué pasa si está en rojo |
| `passed_if` | Predicados. Verde si **todos** se cumplen |
| `applies_when` | Condición para que el gate cuente |
| `evidence` | Dónde deja el informe que justifica el veredicto |

## Los predicados son el lenguaje

Un Gate no contiene lógica: compone predicados. Nueve, y con eso basta.

| Predicado | Verde cuando | Responde a |
|-----------|--------------|------------|
| `exists` | El fichero existe y tiene contenido real | ¿está? |
| `glob` | Al menos un fichero casa el patrón | ¿hay alguno? |
| `frontmatter` | Un campo vale lo esperado | ¿está configurado? |
| `approved` | El documento tiene `status: approved` | ¿lo da por bueno alguien o algo? |
| `signed` | Además tiene [[Firma]] humana íntegra | ¿lo firmó una persona, y sigue siendo lo firmado? |
| `fresh` | Ningún [[Sello]] bloqueante difiere | ¿deriva de fuentes vigentes? |
| `consistent` | Los inventarios de IDs coinciden entre documentos | ¿falta algo en algún sitio? |
| `metric` | Un valor medido está bajo umbral | ¿se ha desbordado? |
| `script` | Un comando devuelve código de salida 0 | todo lo demás |

`script` es la válvula de escape deliberada: mantiene el lenguaje pequeño sin limitar lo que se puede expresar.

## Cuatro modos de bloqueo

| `blocks` | Efecto |
|----------|--------|
| `hard` | El comando se niega a ejecutarse |
| `soft` | El comando muestra los bloqueos y **pregunta**. Valor por defecto |
| `warn` | Informa y sigue |
| `nudge` | No interrumpe. Inyecta el aviso en el contexto del agente para el siguiente turno |

**Por qué `soft` por defecto.** Un bloqueo duro invita a saltarse el mecanismo entero. En consultoría es legítimo adelantarse a los propios controles —compilar un borrador para revisión interna antes de cerrar la cobertura—. El trabajo del gate es **hacer visible la deuda**, no vigilar. `hard` se reserva para lo que tiene consecuencia fuera del equipo: enviar, facturar, publicar.

**`nudge`** es el modo más barato y el más infrautilizado: un hook detecta el desajuste y lo deja escrito en el contexto, sin cortar nada. El agente lo lee y actúa. Es lo que hace `dc-sync-check.sh` en la oferta de EMSA.

## Un gate puede devolverte atrás

El veredicto no es binario. Tomando el vocabulario de escalado de `agentic-framework`:

| Escalado | Significado |
|----------|-------------|
| `ninguno` | Verde, sigue |
| `preguntas_al_humano` | Falta información que solo una persona tiene |
| `decision_requerida` | Hay que decidir algo antes de continuar |
| `regresion_de_fase` | El trabajo debe volver a una etapa anterior |

`regresion_de_fase` es la que se olvida al diseñar. Si al validar la oferta económica descubres que el plan de facturación estaba mal, el gate no bloquea: te devuelve a `04-design`.

## El gate produce evidencia, no solo veredicto

Un gate que solo dice PASS/FAIL no es defendible ante un cliente. Cada ejecución deja un **informe de evidencia**: qué se comprobó, con qué comando, qué salió, y qué falta. Es lo que convierte un control interno en un argumento de calidad frente al cliente.

`agentic-framework` lo formaliza con una plantilla de Evidence Report por gate. En un flow de consultoría el informe **es** parte del valor entregado.

## Determinista abajo, legible arriba

La comprobación se parte en dos capas:

- **Capa A** — código puro, sin IA. Presencia, hashes, coherencia de inventarios, umbrales. Mismo input, mismo veredicto en cualquier entorno.
- **Capa B** — la IA. No decide el veredicto: redacta la remediación legible y sugiere qué hacer.

Confundir las capas es el error de diseño más caro: un gate cuyo veredicto depende del criterio del modelo da resultados distintos en ejecuciones distintas, y deja de servir como control.

## Cuántos gates

**3 a 5 por flow**, por el mismo razonamiento que las 5-7 [[Etapa|Etapas]]. Si un flow tiene más gates que etapas, los gates están haciendo el trabajo de las etapas.

Un gate se justifica cuando hay una **decisión irreversible o de coste alto**: seguir o no seguir, comprometer un precio, entregar al cliente.

## Una sola fuente de verdad por gate

Si el mismo gate se puede resolver por firma en el documento **y** por entrada en el ledger, los dos divergen y el panel acaba contradiciéndose. Si hay documento, se firma el documento.

## Dónde se declara

En `00-meta/gates.yml` de cada instancia del flow, copiado de un `gates.default.yml` versionado con el flow. El fichero **declara**; el motor que lo lee es genérico y compartido.

Hojas operativas: `01-kit-diseño/patrones-control/01-gate-de-paso.md` y `06-gate-de-entrada.md`. Índice del catálogo en `00-patrones-de-control.md`.
