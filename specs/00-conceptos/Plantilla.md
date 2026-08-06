---
aliases:
  - Plantillas
  - Templates
  - Template
tags:
  - entity
---

Cuando se define un [[Flujo]] y sus [[Etapa|Etapas]] se generan en muchas ocasiones nuevos [[Activo|Activos]] que siguen un esquema o Plantilla.

Una Plantilla define lo que se espera de un Activo antes de que exista: su estructura, sus reglas de contenido y las marcas de lo que falta por completar. Es la referencia compartida entre el humano y el Agente: ambos generan el Activo leyendo la misma Plantilla.

## Plantilla Markdown

Este tipo de plantillas para [[Activos]] en Markdown se compone de:

- **Metainformación (front-matter)**. Cabecera con los campos que describen el Activo: identificador, estado, fechas, responsables. Es la parte que consumen los [[Check|Checks]] y las [[Traza|Trazas]].
- **Estructura de secciones**. El esqueleto de encabezados que todo Activo generado debe respetar. Refleja el orden en que el contenido adquiere valor.
- **Instrucciones embebidas**. Reglas de contenido de cada sección (tono, qué incluye, criterios de calidad) declaradas como comentarios dentro de la propia Plantilla. Solo entran en contexto cuando se genera el Activo. Ver el patrón [[plantilla-autoinstruida|Plantilla autoinstruida]].
- **Placeholders**. Marcadores explícitos (`{{cliente}}`, `{{fecha}}`) que señalan el contenido pendiente de sustituir. Un Activo con placeholders sin resolver no está terminado.
- **Ejemplos**. Opcionalmente, muestras de secciones bien resueltas que anclan el nivel de calidad esperado.

## Nomenclatura

Las Plantillas se nombran con el sufijo `*.template.md` para distinguirlas de los Activos generados a partir de ellas.

## Validaciones

Para cada Plantilla se generarán validaciones que garantizan la adherencia al Flujo:

- La estructura de secciones del Activo coincide con la de la Plantilla
- El front-matter contiene todos los campos obligatorios
- No quedan placeholders sin resolver
- No quedan comentarios de instrucción en el Activo generado

Estas validaciones se implementan como [[Check|Checks]] que corren en el [[Gate]] correspondiente.





