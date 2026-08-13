# Guía de Diseño de un *-flow

> Guía paso a paso para tomar las decisiones arquitectónicas al diseñar un flow.

---

## Visión General

Diseñar un flow implica tomar decisiones en 5 áreas:

```
┌─────────────────────────────────────────────────────────────┐
│  1. ESTRUCTURA         ¿Cómo se organiza el trabajo?        │
├─────────────────────────────────────────────────────────────┤
│  2. COMPONENTES        ¿Qué piezas necesito crear?          │
├─────────────────────────────────────────────────────────────┤
│  3. INFORMACIÓN        ¿Cómo fluyen los datos?              │
├─────────────────────────────────────────────────────────────┤
│  4. AUTOMATIZACIÓN     ¿Qué se automatiza y cómo?           │
├─────────────────────────────────────────────────────────────┤
│  5. GOBIERNO           ¿Cómo se controla y evoluciona?      │
└─────────────────────────────────────────────────────────────┘
```

---

# PASO 1: Decisiones de Estructura

## 1.1 ¿Instance-oriented o Stage-oriented?

Esta es la primera y más importante decisión. Define cómo se organiza el repositorio.

### Instance-oriented (Orientado a Instancia)

```
/cliente-acme/           ← Cada instancia es la raíz
  ├── 00-meta/
  ├── 01-rfp/
  ├── 02-eval/
  └── ...

/cliente-beta/           ← Otra instancia, mismo flow
  ├── 00-meta/
  ├── 01-rfp/
  └── ...
```

**Características:**
- Cada ejecución del flow es un repositorio/carpeta independiente
- Las etapas son subcarpetas dentro de la instancia
- Alto aislamiento entre instancias
- Fácil de clonar como template

**Usar cuando:**
- ✅ Tienes muchas instancias paralelas (10+ ofertas activas)
- ✅ Cada instancia es confidencial/aislada (clientes diferentes)
- ✅ El ciclo de vida es corto (semanas, no años)
- ✅ Quieres clonar el repositorio para cada nueva ejecución
- ✅ El output final "se entrega" y el repositorio se archiva

**Ejemplos:**
- offer-flow (cada propuesta = instancia)
- audit-flow (cada auditoría = instancia)
- ai-governance-flow (cada caso de uso = instancia)

---

### Stage-oriented (Orientado a Etapa)

```
/offering-flow/          ← El flow es la raíz
  ├── 00-meta/
  ├── 01-ideacion/
  │     ├── idea-crm.md
  │     ├── idea-analytics.md
  │     └── idea-automation.md
  ├── 02-validacion/
  │     ├── idea-crm.md      ← Mismo activo, etapa diferente
  │     └── idea-analytics.md
  └── 03-catalogo/
        └── catalogo.md
```

**Características:**
- El flow completo es un único repositorio
- Las etapas son carpetas de primer nivel
- Los activos se mueven/evolucionan entre etapas
- El repositorio es permanente y evoluciona

**Usar cuando:**
- ✅ Hay pocas instancias o una sola (un catálogo de productos)
- ✅ El ciclo es largo o continuo (meses, años)
- ✅ Los activos están relacionados entre sí (un catálogo coherente)
- ✅ Necesitas ver el estado global de todas las instancias
- ✅ El repositorio "vive" indefinidamente

**Ejemplos:**
- offering-flow (un catálogo evoluciona continuamente)
- strategy-flow (proyectos estratégicos de larga duración)
- doctech-flow (documentación que crece con el sistema)

---

### Árbol de Decisión

```
¿Cuántas instancias paralelas tendrás?
│
├─▶ Muchas (5+) ──────────────────────▶ INSTANCE-ORIENTED
│
└─▶ Pocas (1-4)
      │
      ├─▶ ¿Cada instancia es confidencial/aislada?
      │     │
      │     ├─▶ Sí ────────────────────▶ INSTANCE-ORIENTED
      │     │
      │     └─▶ No
      │           │
      │           └─▶ ¿El ciclo es largo (meses+)?
      │                 │
      │                 ├─▶ Sí ────────▶ STAGE-ORIENTED
      │                 │
      │                 └─▶ No ────────▶ INSTANCE-ORIENTED
      │
      └─▶ ¿Los activos están muy relacionados entre sí?
            │
            ├─▶ Sí ────────────────────▶ STAGE-ORIENTED
            │
            └─▶ No ────────────────────▶ INSTANCE-ORIENTED
```

---

## 1.2 ¿Cuántas etapas?

### Regla del 5-7

Un flow debería tener entre 5 y 7 etapas principales:

- **< 5 etapas**: Probablemente estás agrupando demasiado. Cada etapa hace muchas cosas.
- **5-7 etapas**: Óptimo. Cada etapa tiene un propósito claro.
- **> 7 etapas**: Probablemente estás fragmentando demasiado. Considera agrupar.

### Etapa 00-meta (obligatoria)

Todo flow debe tener una etapa `00-meta/` que contenga:

```
00-meta/
  ├── estado.md          ← Estado actual del trabajo
  ├── decisiones.md      ← Registro de decisiones tomadas
  └── contexto.md        ← Información de contexto persistente
```

Esta etapa permite:
- Retomar el trabajo después de una pausa
- Entender dónde estamos sin leer todo
- Mantener contexto entre sesiones de IA

### Diseño de Etapas

Para cada etapa, define:

| Pregunta | Respuesta |
|----------|-----------|
| ¿Qué entra? | Input de la etapa anterior |
| ¿Qué sale? | Output para la etapa siguiente |
| ¿Qué decisiones se toman? | Qué juicio se aplica |
| ¿Quién lo hace? | Humano, IA, o ambos |
| ¿Cuánto dura típicamente? | Horas, días, semanas |

### Ejemplo: Diseño de etapas de offer-flow

| # | Etapa | Input | Output | Decisión clave |
|---|-------|-------|--------|----------------|
| 00 | meta | — | Estado | ¿Dónde estamos? |
| 01 | rfp | RFP cliente | RFP procesado | ¿Está completo? |
| 02 | eval | RFP procesado | Go/No-Go | ¿Competimos? |
| 03 | plan | Decisión Go | Plan de trabajo | ¿Cómo nos organizamos? |
| 04 | design | Plan | Solución técnica | ¿Qué proponemos? |
| 05 | offer | Solución | Oferta escrita | ¿Cómo lo contamos? |
| 06 | review | Oferta | Oferta final | ¿Está lista? |

---

## 1.3 Nomenclatura de Carpetas

### Convención recomendada

```
XX-nombre/
│   │
│   └── Nombre descriptivo en minúsculas, sin espacios
│
└── Número de 2 dígitos que indica orden
```

**Ejemplos:**
- `01-rfp/` (no `1-rfp/` ni `01-RFP/`)
- `02-evaluacion/` (no `02-eval/` si quieres claridad)
- `03-diseño/` (tildes permitidas)

### Por qué números

Los números garantizan:
- Orden visual correcto en el explorador de archivos
- Claridad sobre la secuencia del proceso
- Facilidad para referenciar ("estamos en etapa 03")

---

# PASO 2: Decisiones de Componentes

## 2.1 ¿Qué componentes existen?

En el ecosistema Claude Code / Flow, hay varios tipos de componentes:

| Componente | Qué es | Dónde vive |
|------------|--------|------------|
| **Agente** | Rol especializado con instrucciones | `.claude/agents/` |
| **Skill** | Tarea ejecutable con pasos definidos | `.claude/skills/` |
| **Comando** | Alias para invocar skills | `.claude/commands/` |
| **Regla** | Instrucciones de contexto | `.claude/rules/` |
| **Template** | Plantilla de documento | Dentro de skills o en `/templates/` |

---

## 2.2 ¿Cuándo crear un Agente?

Un **agente** es un rol especializado que tiene:
- Una personalidad/perspectiva definida
- Conocimiento específico de un dominio
- Responsabilidades claras

### Crear un agente cuando:

✅ **Hay un rol humano equivalente**
> "Si contratara a alguien para esto, ¿qué título tendría?"
> - Arquitecto de soluciones → `solution-architect`
> - Analista de requisitos → `requirements-analyst`
> - Redactor comercial → `offer-writer`

✅ **Se invoca múltiples veces en diferentes contextos**
> El agente se usa en varias etapas o para diferentes tareas

✅ **Requiere un "modo de pensar" diferente**
> Analizar ≠ Diseñar ≠ Escribir ≠ Revisar

✅ **Necesita instrucciones específicas persistentes**
> Reglas que siempre aplican cuando actúa ese rol

### NO crear un agente cuando:

❌ **Es una tarea puntual sin reutilización**
> Mejor usar un skill o hacerlo directamente

❌ **No tiene "personalidad" diferenciada**
> Si las instrucciones son genéricas, no necesita ser agente

❌ **Solo ejecuta pasos mecánicos**
> Eso es un skill, no un agente

### Estructura de un Agente

```markdown
# Nombre del Agente

## Rol
[Descripción breve del rol]

## Responsabilidades
- Responsabilidad 1
- Responsabilidad 2

## Conocimiento
- Área de expertise 1
- Área de expertise 2

## Comportamiento
- Cómo debe actuar
- Qué debe priorizar
- Qué debe evitar

## Interacción con otros agentes
- Con quién colabora
- Qué recibe de quién
- Qué entrega a quién
```

### Tipos de Agentes

| Tipo | Función | Ejemplo |
|------|---------|---------|
| **Orquestador** | Coordina a otros agentes | `offer-orchestrator` |
| **Especialista** | Expertise en un dominio | `solution-architect` |
| **Ejecutor** | Produce entregables | `offer-writer` |
| **Revisor** | Valida y corrige | `quality-reviewer` |

---

## 2.3 ¿Cuándo crear un Skill?

Un **skill** es una tarea ejecutable que:
- Tiene pasos definidos
- Produce un output concreto
- Es reutilizable

### Crear un skill cuando:

✅ **Es una tarea repetitiva con pasos claros**
> "Cada vez que hago X, sigo estos pasos..."

✅ **Tiene un input y output bien definidos**
> Entrada clara → Proceso → Salida clara

✅ **Puede ser invocado como un comando**
> El usuario quiere decir "/hacer-esto"

✅ **Combina múltiples herramientas**
> Lee archivos, procesa, escribe resultado

### Ejemplos de skills:

| Skill | Input | Output |
|-------|-------|--------|
| `document-to-md-converter` | Documento (DOCX, PDF) | Markdown limpio |
| `estimation-calculator` | Matriz de estimación | Costes calculados |
| `md-to-docx-compiler` | Archivos MD + TOC | Documento Word |

### NO crear un skill cuando:

❌ **Es una sola acción simple**
> Mejor hacerlo directamente

❌ **Los pasos cambian cada vez**
> Entonces no es un skill, es trabajo ad-hoc

❌ **No tiene output tangible**
> Un skill debe producir algo

### Estructura de un Skill

```
.claude/skills/nombre-skill/
  ├── skill.md           ← Instrucciones
  ├── scripts/           ← Scripts auxiliares (opcional)
  └── templates/         ← Plantillas de output (opcional)
```

---

## 2.4 ¿Cuándo crear un Comando?

Un **comando** es un alias corto para invocar un skill.

### Crear un comando cuando:

✅ **El skill se usa frecuentemente**
> Si lo invocas >5 veces por semana

✅ **Quieres un nombre más corto o memorable**
> `/gen-doc` en lugar de `/document-to-md-converter`

✅ **Quieres pasar argumentos de forma simple**
> `/archive fichero1.md fichero2.md`

### Estructura de un Comando

```markdown
# /nombre-comando

Descripción breve de lo que hace.

$ARGUMENTS: descripción de los argumentos

[Instrucciones para ejecutar el skill correspondiente]
```

---

## 2.5 ¿Cuándo crear una Regla?

Una **regla** es una instrucción de contexto que se aplica automáticamente.

### Crear una regla cuando:

✅ **Aplica siempre en un contexto dado**
> "Cuando trabajes en esta carpeta, siempre..."

✅ **Es una restricción o convención**
> "Nunca hagas X", "Siempre formatea Y así"

✅ **Quieres que se aplique sin invocarla explícitamente**
> Las reglas se cargan automáticamente

### Tipos de reglas:

| Tipo | Scope | Ubicación |
|------|-------|-----------|
| **Globales** | Todo el proyecto | `.claude/rules/general.md` |
| **Por fase** | Una etapa específica | `.claude/rules/02-eval.md` |
| **Por tipo** | Un tipo de archivo | `.claude/rules/yaml-style.md` |

### Estructura de una Regla

```markdown
# Regla: [Nombre]

## Aplica cuando
[Contexto en que aplica]

## Instrucciones
- Hacer X
- No hacer Y
- Formato Z
```

---

## 2.6 Matriz de Decisión: ¿Qué componente crear?

```
¿Es un ROL con personalidad y expertise?
│
├─▶ Sí ──────────────────────────────────▶ AGENTE
│
└─▶ No
      │
      ├─▶ ¿Es una TAREA con pasos definidos?
      │     │
      │     ├─▶ Sí ──────────────────────▶ SKILL
      │     │     │
      │     │     └─▶ ¿Se usa frecuentemente?
      │     │           │
      │     │           └─▶ Sí ──────────▶ + COMANDO
      │     │
      │     └─▶ No
      │           │
      │           └─▶ ¿Es una INSTRUCCIÓN persistente?
      │                 │
      │                 ├─▶ Sí ──────────▶ REGLA
      │                 │
      │                 └─▶ No ──────────▶ No crear componente
```

---

# PASO 3: Decisiones de Información

## 3.1 ¿Qué formato usar para cada activo?

| Tipo de activo | Formato recomendado | Por qué |
|----------------|---------------------|---------|
| Documentos narrativos | Markdown (.md) | Legible, versionable, convertible |
| Configuración | YAML (.yml) | Estructurado, legible |
| Datos estructurados | JSON (.json) | Interoperable, procesable |
| Presentaciones | Markdown + Mermaid | Versionable, convertible a PPT |
| Entregables finales | DOCX/PDF (generado) | Compilado desde MD |

### Regla general

> **Trabaja en Markdown, entrega en el formato del cliente.**

El flow debe trabajar internamente en formatos de texto plano (MD, YAML, JSON) que son:
- Versionables con Git
- Procesables por IA
- Convertibles a cualquier formato final

---

## 3.2 ¿Cómo nombrar los archivos?

### Convención recomendada

```
[orden]-[nombre-descriptivo].[ext]
```

**Ejemplos:**
- `01-analisis-requisitos.md`
- `02-matriz-evaluacion.yml`
- `solucion-arquitectura.md` (sin orden si no es secuencial)

### Evitar:
- Espacios en nombres → usar guiones
- Mayúsculas → todo minúsculas
- Caracteres especiales → solo letras, números, guiones
- Nombres genéricos → `documento.md` ❌ → `propuesta-tecnica.md` ✅

---

## 3.3 ¿Cómo estructurar un documento?

### Plantilla base para documentos de etapa

```markdown
# [Título del Documento]

> [Propósito en una línea]

## Contexto
[De dónde viene este documento, qué input usó]

## Contenido Principal
[El contenido específico de este documento]

## Decisiones
[Decisiones tomadas y su justificación]

## Siguiente Paso
[Qué se hará con este documento]

---
*Generado: [fecha] | Etapa: [XX-nombre]*
```

---

## 3.4 ¿Cómo gestionar el estado?

El estado del flow vive en `00-meta/`:

### estado.md

```markdown
# Estado del Proyecto

## Información General
- **Cliente**: [nombre]
- **Inicio**: [fecha]
- **Etapa actual**: [XX-nombre]

## Progreso por Etapa
| Etapa | Estado | Fecha inicio | Fecha fin |
|-------|--------|--------------|-----------|
| 01-xxx | ✅ Completado | 2024-01-01 | 2024-01-03 |
| 02-xxx | 🔄 En curso | 2024-01-04 | — |
| 03-xxx | ⏳ Pendiente | — | — |

## Bloqueos Actuales
- [Descripción del bloqueo y acción necesaria]

## Próximas Acciones
1. [Acción inmediata]
2. [Siguiente acción]
```

### decisiones.md

```markdown
# Registro de Decisiones

## DEC-001: [Título de la decisión]
- **Fecha**: [fecha]
- **Contexto**: [Por qué surgió esta decisión]
- **Opciones consideradas**:
  1. Opción A: [descripción]
  2. Opción B: [descripción]
- **Decisión**: [Qué se decidió]
- **Justificación**: [Por qué]
- **Consecuencias**: [Qué implica]
```

---

## 3.5 ¿Cuándo usar carpetas vs archivos?

### Usar carpeta cuando:
- Hay múltiples archivos relacionados
- Los archivos pueden crecer independientemente
- Necesitas organización jerárquica

### Usar archivo único cuando:
- El contenido es cohesivo
- No superará 500 líneas
- No necesita subdivisión

### Ejemplo

```
❌ Demasiadas carpetas
04-design/
  ├── arquitectura/
  │     └── diagrama.md
  ├── componentes/
  │     └── lista.md
  └── decisiones/
        └── adr-001.md

✅ Balance adecuado
04-design/
  ├── arquitectura.md
  ├── componentes.md
  └── decisiones.md
```

---

# PASO 4: Decisiones de Automatización

## 4.1 ¿Qué automatizar?

### Matriz de Automatización

```
                    ALTO VALOR
                        │
    ┌───────────────────┼───────────────────┐
    │                   │                   │
    │   AMPLIFICAR      │    PRIORIZAR      │
    │   (IA + Humano)   │    (Automatizar)  │
    │                   │                   │
BAJA├───────────────────┼───────────────────┤ALTA
FREQ│                   │                   │FREQ
    │   IGNORAR         │    AUTOMATIZAR    │
    │   (Manual ok)     │    (Scripts)      │
    │                   │                   │
    └───────────────────┼───────────────────┘
                        │
                    BAJO VALOR
```

| Cuadrante | Estrategia |
|-----------|------------|
| **Alta freq + Alto valor** | Prioridad máxima. Crear skill + comando |
| **Alta freq + Bajo valor** | Automatizar con scripts simples |
| **Baja freq + Alto valor** | Amplificar con IA (agente asistido) |
| **Baja freq + Bajo valor** | No automatizar, hacer manual |

---

## 4.2 ¿Qué puede hacer la IA vs qué debe hacer el humano?

| Tarea | IA | Humano | Ambos |
|-------|:--:|:------:|:-----:|
| Buscar información | ✅ | | |
| Analizar documentos | ✅ | | |
| Generar borradores | ✅ | | |
| Tomar decisiones estratégicas | | ✅ | |
| Validar con el cliente | | ✅ | |
| Revisar y corregir | | | ✅ |
| Diseñar arquitectura | | | ✅ |
| Redactar versión final | | | ✅ |
| Aprobar entregables | | ✅ | |

### Regla general

> **La IA amplifica, el humano decide.**

La IA puede:
- Explorar más opciones
- Generar más iteraciones
- Mantener más contexto
- Producir borradores rápidos

El humano debe:
- Tomar decisiones críticas
- Validar la calidad
- Aprobar entregables
- Gestionar relaciones

---

## 4.3 ¿Script, IA, o las dos?

La pregunta no siempre tiene respuesta única. Hay tres casos, y tratar el tercero como si fuera uno de los dos primeros es el origen habitual de activos que no se pueden reproducir ni auditar.

### Usar script cuando:
- La tarea es determinista (misma entrada → misma salida)
- No requiere juicio
- La velocidad es crítica
- Necesitas reproducibilidad exacta

### Usar IA cuando:
- La tarea requiere comprensión
- El output puede variar
- Necesitas adaptación al contexto
- La creatividad añade valor

### Repartir entre las dos cuando:
- La tarea tiene una parte de criterio y una parte de cálculo o comprobación
- El resultado debe ser reproducible pero depende de entradas cualitativas
- Hay que verificar que lo que produjo la IA es real, no solo plausible

Este tercer caso es el más frecuente en flows con entregables numéricos o referenciados, y tiene su propio patrón: [[reparto-codigo-juicio|Reparto código/juicio]] — el agente juzga, la herramienta calcula y verifica. Cuando las dos partes no ocurren en la misma acción sino en momentos distintos, aplica [[resolucion-diferida|Resolución diferida]].

### Ejemplo

| Tarea | Script | IA | Reparto |
|-------|:------:|:--:|:-------:|
| Convertir MD a DOCX | ✅ | | |
| Calcular costes desde matriz | ✅ | | |
| Extraer texto de PDF | ✅ | | |
| Analizar requisitos de RFP | | ✅ | |
| Redactar propuesta técnica | | ✅ | |
| Diseñar arquitectura | | ✅ | |
| Estimar el esfuerzo y calcular su coste | | | ✅ |
| Valorar el encaje de una oportunidad | | | ✅ |
| Respaldar afirmaciones con sus fuentes | | | ✅ |

Fíjate en la diferencia entre la segunda fila y la séptima: con la matriz ya rellena, calcular costes es aritmética; estimar el esfuerzo que va en la matriz es criterio. La misma tarea cambia de columna según dónde pongas la frontera, y elegir bien esa frontera es de lo que trata el patrón.

---

# PASO 5: Decisiones de Gobierno

## 5.1 ¿Cómo versionar un flow?

### Versionado semántico

```
v[MAJOR].[MINOR].[PATCH]

MAJOR: Cambios que rompen compatibilidad (nuevas etapas, restructuración)
MINOR: Nuevas funcionalidades compatibles (nuevo agente, nuevo skill)
PATCH: Correcciones y mejoras menores
```

### Qué versionar

- ✅ Estructura de carpetas
- ✅ Agentes y sus instrucciones
- ✅ Skills y comandos
- ✅ Reglas
- ✅ Templates
- ❌ Contenido de instancias (eso es datos, no el flow)

---

## 5.2 ¿Cómo documentar un flow?

### Documentación mínima

Cada flow debe tener:

1. **README.md** (raíz)
   - Qué es el flow
   - Cómo empezar
   - Estructura de carpetas

2. **[nombre]-flow.md** (raíz)
   - Descripción detallada del proceso
   - Etapas y su propósito
   - Agentes y cuándo usarlos

3. **CLAUDE.md** (raíz)
   - Instrucciones para la IA
   - Contexto del proyecto
   - Reglas críticas

---

## 5.3 ¿Cómo evoluciona un flow?

### Ciclo de mejora

```
EJECUTAR → OBSERVAR → AJUSTAR → DOCUMENTAR
    ↑                               │
    └───────────────────────────────┘
```

1. **Ejecutar**: Usar el flow en casos reales
2. **Observar**: Identificar fricciones, errores, mejoras
3. **Ajustar**: Modificar componentes según aprendizaje
4. **Documentar**: Registrar cambios y por qué

### Registro de cambios

Mantener un `CHANGELOG.md`:

```markdown
# Changelog

## [1.1.0] - 2024-02-15
### Añadido
- Nuevo agente: quality-reviewer
- Skill para validación automática

### Cambiado
- Etapa 05-offer dividida en dos sub-etapas

### Corregido
- Regla de formato en documentos técnicos
```

---

## 5.4 ¿Qué debe estar en verde para avanzar?

Un flow sin controles depende de que nadie se despiste. Cuatro preguntas mínimas:

1. **¿Qué decisiones irreversibles hay?** Cada una es un [[Gate]], y cada Gate se compone de [[Check|Checks]]. Los que exigen aprobación necesitan un [[Activo]] que firmar.
2. **¿Qué Activo deriva de qué?** Ese grafo es el que permite detectar que un entregable quedó caducado porque cambió su fuente, o porque cambió la [[Plantilla]] con la que se generó. Ver [[sello-de-derivacion|Sello de derivación]].
3. **¿Hay un mismo identificador declarado en varios documentos?** Nada garantiza que coincidan, y el hash no lo detecta. Ver [[coherencia-referencial|Coherencia referencial]].
4. **¿Dónde tiende el agente a generalizar?** Ahí se exigen hechos antes de dejar producir. Ver [[exigencia-de-hechos|Exigencia de hechos]].

Dimensionamiento: **3-5 Gates por flow**. Más Gates que etapas significa que los Gates están haciendo el trabajo de las etapas.

La trazabilidad de quién aprobó qué no necesita mecanismo aparte: vive en la [[Traza]] del propio Activo, y la prueba la da el commit.

Empieza por uno o dos patrones. Un flow no necesita todos: necesita los que resuelven un fallo que ya ha ocurrido. Catálogo completo en [[README|patrones/]].

---

# Resumen: Checklist de Diseño

Antes de implementar un flow, verifica:

## Estructura
```
[ ] Elegido patrón: Instance / Stage oriented
[ ] Definidas 5-7 etapas principales
[ ] Etapa 00-meta incluida
[ ] Nomenclatura de carpetas correcta
```

## Componentes
```
[ ] Identificados agentes necesarios (roles)
[ ] Identificados skills necesarios (tareas)
[ ] Decidido qué comandos crear
[ ] Definidas reglas de contexto
```

## Información
```
[ ] Formatos de archivo definidos
[ ] Convención de nombres establecida
[ ] Plantillas de documentos creadas
[ ] Gestión de estado diseñada
```

## Automatización
```
[ ] Identificado qué automatizar
[ ] Decidido para cada tarea: script, IA, reparto de las dos, o manual
[ ] Skills priorizados por valor/frecuencia
```

## Gobierno
```
[ ] Estrategia de versionado definida
[ ] Documentación mínima creada
[ ] Proceso de mejora establecido
[ ] Patrones elegidos (empezar por 1 o 2)
[ ] Gates identificados (3-5), con sus Checks y quién firma los de aprobación
[ ] Grafo de derivación entre Activos dibujado
[ ] Cada norma declarada obligatoria tiene su Check asignado a un Gate
```

---

*Guía de Diseño v1.0 — Método Flow*
