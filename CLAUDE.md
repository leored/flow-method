# CLAUDE.md — Flow Method

## Qué es este proyecto

Flow Method es el diseño de un **modelo de consultoría amplificada por IA**. No es software: es una metodología documentada en Markdown dentro de un vault de Obsidian.

### Tesis central

La consultoría tradicional (grandes firmas, proyectos millonarios, entregables en PowerPoint donde el 85% lo genera una IA) ha perdido credibilidad. Flow propone una alternativa:

- **Consultoras pequeñas** que producen como equipos grandes
- **Precios asequibles** porque la IA elimina el trabajo mecánico
- **Resultados accionables** en lugar de presentaciones decorativas — la PPT ha muerto
- **El consultor piensa, la IA ejecuta** — no al revés

> Un consultor con las herramientas adecuadas puede hacer el trabajo de diez. No porque la IA piense por él, sino porque elimina la fricción entre su conocimiento y la ejecución.

### Conceptos fundamentales

| Concepto | Definición |
|----------|-----------|
| **Flow** | Secuencia de Etapas donde un contenido adquiere valor progresivamente |
| **Etapa** | Paso que añade valor concreto a un Activo (análisis, diseño, validación...) |
| **Activo** | Artefacto que se transforma a lo largo del Flow (documento, plan, propuesta) |
| **Agente** | Rol especializado (humano o IA) con instrucciones para un contexto |
| **Skill** | Tarea ejecutable con pasos definidos y output concreto |
| **Gate** | Checkpoint del Flow que detiene el avance hasta verificar condiciones |
| **Check** | Verificación ejecutable con veredicto determinista (pass/fail) que corre en un Gate |
| **Traza** | Registro de una acción sobre un Activo: quién, cuándo y en qué estado quedó |
| **Agent Harness** | Conjunto de elementos (agentes, contexto, skills...) que implementan un Flow |

### Las tres A del Flow

1. **Alinear** (Método) — Estructura y proceso claro
2. **Acelerar** (Herramientas & IA) — Eliminar fricción en la ejecución
3. **Amplificar** (Plataforma) — Escalar capacidad sin escalar equipo

---

## Estructura del proyecto

```
flow-method/                    ← Vault de Obsidian
├── 00-intro/                   ← Introducción al método
│   ├── Manifesto.md            ← Principios fundacionales (leer PRIMERO)
│   ├── Introducción.md         ← Visión general y estados de madurez
│   └── Servicios Comunes.md    ← Servicios reutilizables en FlowApps
├── 01-kit-diseño/              ← Artefactos operativos para diseñar flows
│   ├── guia-diseño-flow.md     ← Decisiones arquitectónicas (5 pasos)
│   ├── plantilla-flow.md       ← Template para crear un nuevo *-flow
│   ├── checklist-flowificacion.md ← ¿Es un proceso candidato a flow?
│   ├── Elementos del Flow.md   ← Plantillas, directorios, nomenclatura
│   └── patrones/               ← Patrones de implementación del Agent Harness
│       ├── README.md           ← Índice y catálogo de patrones
│       ├── plantilla-patron.md ← Estructura común de todo patrón
│       ├── reparto-codigo-juicio.md   ← El agente juzga, el script calcula y verifica
│       ├── resolucion-diferida.md     ← Marcar ahora, resolver en una pasada posterior
│       ├── plantilla-autoinstruida.md ← Instrucciones embebidas en la Plantilla
│       └── normas-obligatorias.md     ← (stub) norma + Gate que la comprueba
├── 02-catalogo/
│   └── catalogo-flows.md       ← Directorio de flows (activos, en diseño, concepto)
├── 03-flow-app/                ← Arquitectura de la FlowApp (en construcción)
│   ├── Stack Framework.md      ← Stack tecnológico (Temporal.ai, Agno, KDD-Engine)
│   └── Patrones de Diseño.md   ← Patrones compartidos entre FlowApps
├── specs/                      ← Especificaciones del método
│   └── 00-conceptos/           ← Definiciones canónicas (notas Obsidian con aliases)
│       ├── Flow.md             ← Concepto Flow / Flujo
│       ├── Etapa.md            ← Concepto Etapa
│       ├── Activo.md           ← Concepto Activo
│       ├── Plantilla.md        ← Concepto Plantilla / Template
│       ├── FlowApp.md          ← Implementación del Flujo como aplicación
│       ├── Agent Harness.md    ← Elementos que implementan un Flow (agentes, contexto, skills)
│       ├── Gate.md             ← Checkpoint que detiene el avance hasta verificar condiciones
│       ├── Check.md            ← Verificación ejecutable (pass/fail) que corre en un Gate
│       ├── Traza.md            ← Registro de una acción sobre un Activo
│       └── Gestor de Prompts.md ← (stub) gestión de prompts
├── Temas pendientes.md         ← Backlog de dudas y decisiones abiertas
├── AGENTS.md                   ← Guía para agentes CLI (Codex, Claude Code)
└── CLAUDE.md                   ← Este archivo
```

---

## Reglas para trabajar en este proyecto

### Idioma y tono

- Escribe en **español neutro**, frases cortas, tono consultivo
- Sin emojis en el contenido (salvo estados del catálogo: estados usan iconos estandarizados)
- Vocabulario preciso: "amplificar" no "automatizar", "activo" no "documento", "etapa" no "fase"

### Nomenclatura de archivos y carpetas

- Prefijo de dos dígitos: `NN-nombre/` (ej. `01-kit-diseño/`)
- Minúsculas con guiones: `guia-diseño-flow.md` (kebab-case)
- Tildes permitidas en nombres: `02-evaluación/`
- Sin espacios (excepto notas Obsidian existentes que ya los tienen)
- Sin mezcla de idiomas en un mismo nombre

### Formato Markdown

- Encabezados consecutivos (no saltar de `##` a `####`)
- Tablas para mapear relaciones: agentes/etapas, inputs/outputs
- Bloques de código con backticks para diagramas ASCII y estructuras de carpetas
- Checklists con `[ ]`/`[x]` para validaciones
- Wikilinks `[[Concepto]]` para referencias internas Obsidian

### Jerarquía documental

1. `00-intro/Manifesto.md` es la fuente de verdad de los principios — no contradecirlo
2. `specs/00-conceptos/` contiene las definiciones canónicas (Flow, Etapa, Activo, Gate, Check...) — referenciar con wikilinks `[[Concepto]]`
3. `01-kit-diseño/` contiene las herramientas operativas — nuevos recursos van aquí
4. `02-catalogo/catalogo-flows.md` es el registro maestro de flows — actualizar siempre que se defina un nuevo flow
5. `Temas pendientes.md` es el backlog — abrir ítems aquí cuando algo requiera intervención humana

### Qué NO hacer

- No crear archivos fuera de la estructura `NN-` o de `specs/` sin justificación
- No modificar `00-intro/Manifesto.md` sin revisión explícita del usuario
- No dejar archivos temporales en el vault
- No proponer cambios sin haber leído el manifiesto y la guía de diseño
- No mezclar contenido de instancias (datos de clientes) con el diseño del método

---

## Flows del catálogo

| Flow | Estado | Patrón |
|------|--------|--------|
| offer-flow | Producción | Instance-oriented |
| strategy-flow | Diseño | Por definir |
| doctech-flow | Concepto | Stage-oriented |
| offering-flow | Concepto | Stage-oriented |
| ai-governance-flow | Concepto | Instance-oriented |

Un flow nuevo pasa por: **Concepto → Diseño → Producción**. Usar la checklist de flowificación antes de añadir al catálogo.

---

## Arquitectura de componentes (en un *-flow implementado)

```
.claude/
├── agents/       ← Roles especializados (orquestador, arquitecto, escritor, revisor)
├── skills/       ← Tareas ejecutables con input/output definido
├── commands/     ← Alias cortos para skills frecuentes
└── rules/        ← Instrucciones de contexto automáticas
```

### Cuándo crear cada componente

| Pregunta | Componente |
|----------|-----------|
| ¿Es un ROL con perspectiva y expertise? | Agente |
| ¿Es una TAREA con pasos repetibles? | Skill |
| ¿Se invoca frecuentemente (>5/semana)? | Skill + Comando |
| ¿Es una restricción que aplica siempre? | Regla |

---

## Principios de diseño de un flow

1. **Estructura física = proceso mental** — las carpetas son el proceso hecho tangible
2. **Activos encadenados** — el output de una etapa es el input de la siguiente
3. **5-7 etapas** por flow, con etapa `00-meta/` obligatoria
4. **La IA amplifica, el humano decide** — la IA explora, genera, itera; el humano valida, aprueba, decide
5. **Valor por defecto** — si una etapa no añade valor, se elimina
6. **Trabaja en Markdown, entrega en el formato del cliente**

---

## Comandos útiles

```bash
# Abrir el vault en Obsidian
obsidian /mnt/c/workspaces_flows/flow-method

# Buscar referencias a un flow específico
rg -n "offer-flow" 02-catalogo/

# Validar formato Markdown
markdownlint '**/*.md'
```

---

## Commits y versionado

- Conventional Commits en español: `feat: documenta strategy-flow`, `fix: corrige etapas en catálogo`
- Mensajes en presente, describiendo el valor generado
- Versionado semántico para el método: MAJOR (restructuración), MINOR (nuevo flow/agente), PATCH (correcciones)

---

## Contexto estratégico

Este proyecto responde a una transformación del mercado de consultoría:

**Antes (consultoría tradicional):**
- Equipos de 20 personas durante 6 meses
- Entregable: PowerPoint de 200 slides
- Coste: cientos de miles de euros
- Resultado: recomendaciones genéricas que nadie implementa

**Ahora (consultoría amplificada con Flow):**
- Equipos de 2-3 personas con agentes IA especializados
- Entregable: activos accionables (planes, arquitecturas, documentación ejecutable)
- Coste: fracción del anterior
- Resultado: el cliente puede actuar inmediatamente

La ventaja competitiva no es "usar IA" (eso ya lo hacen todos). Es **estructurar el uso de IA en flows repetibles que acumulan conocimiento** y producen resultados consistentes y de alta calidad.
