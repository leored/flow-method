---
aliases:
  - Gates
tags:
  - entity
---
Un Gate es un checkpoint del [[Flow]] donde el avance se detiene hasta verificar que se cumplen las condiciones para continuar. Los Gates protegen los Requisitos del Flow y las Condiciones de Calidad.

## Composición

Un Gate se compone de uno o más [[Check|Checks]]. El Gate pasa cuando todos sus Checks bloqueantes pasan; si alguno falla, el flow no avanza.

Un Gate puede combinar Checks automáticos y Checks con aprobación humana. La regla es firme: si al menos un Check exige aprobación, el Gate no se cierra sin firma humana.

## Resultado

Cuando un [[Activo]] atraviesa un Gate correctamente:

- Su estado pasa a `aprobado`.
- Se registra una [[Traza]] en el front-matter del Activo con `aprobado_por`, `aprobado_en` y el identificador del Gate.
- Si el Gate incluye un Check de integridad, se guarda también `aprobado_hash`.

## Ubicación en el flow

Los Gates se colocan típicamente al final de una [[Etapa]], antes de que el Activo pase a la siguiente. También pueden ubicarse dentro de una etapa cuando hay puntos intermedios que requieren validación.

## Relación con otros conceptos

| Concepto | Relación con el Gate |
|----------|-----------------------|
| [[Check]] | El Gate se compone de uno o más Checks |
| [[Etapa]] | Los Gates protegen las transiciones entre Etapas |
| [[Activo]] | El Activo es lo que un Gate valida |
| [[Traza]] | Un Gate atravesado genera Traza en el Activo |
