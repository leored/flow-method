# Plantilla para Diseñar un *-flow

> Usa esta plantilla para diseñar un nuevo flow. Completa cada sección antes de implementar.

---

## 1. Identidad del Flow

### Nombre
```
[nombre]-flow
```

### Propósito (1 frase)
```
Transformar [INPUT] en [OUTPUT] de forma [ADJETIVO: estructurada/rápida/consistente].
```

### Ejemplo concreto
```
offer-flow: Transformar un RFP en una propuesta ganadora de forma estructurada y colaborativa.
```

---

## 2. Input y Output

### ¿Qué entra?
| Input | Formato | Origen |
|-------|---------|--------|
| | | |

### ¿Qué sale?
| Output | Formato | Destino |
|--------|---------|---------|
| | | |

### Criterio de éxito
> ¿Cómo sabemos que el flow ha funcionado?

```
[ ] Criterio 1
[ ] Criterio 2
[ ] Criterio 3
```

---

## 3. Etapas del Proceso

Define las etapas principales. Cada etapa debe:
- Tener un input claro (de la etapa anterior)
- Producir un output tangible (para la etapa siguiente)
- Añadir valor identificable

| # | Carpeta | Nombre etapa | Input | Output | Valor que añade |
|---|---------|--------------|-------|--------|-----------------|
| 0 | 00-meta | Estado | — | Estado del trabajo | Coordinación |
| 1 | 01-xxx | | | | |
| 2 | 02-xxx | | | | |
| 3 | 03-xxx | | | | |
| 4 | 04-xxx | | | | |
| 5 | 05-xxx | | | | |

---

## 4. Patrón de Organización

Elige el patrón que mejor se adapte:

### Opción A: Instance-oriented
```
/[nombre-instancia]/
  ├── 00-meta/
  ├── 01-xxx/
  └── ...
```
- Usar cuando: Muchas instancias paralelas, ciclo corto, alto aislamiento
- Ejemplo: offer-flow (cada propuesta es un repositorio)

### Opción B: Stage-oriented
```
/[nombre]-flow/
  ├── 01-xxx/
  │     ├── activo-a.md
  │     └── activo-b.md
  └── ...
```
- Usar cuando: Pocas instancias, ciclo largo, activos compartidos
- Ejemplo: offering-flow (un catálogo evoluciona continuamente)

**Patrón elegido:** [ A / B ]

**Justificación:**
```

```

---

## 5. Agentes Necesarios

Define los roles que participan en el flow:

| Agente | Responsabilidad | Etapas donde actúa | ¿IA asistida? |
|--------|-----------------|-------------------|---------------|
| | | | |

### Agentes orquestadores
> Coordinan el trabajo de otros agentes

| Agente | Rol |
|--------|-----|
| | |

### Agentes especialistas
> Ejecutan tareas específicas

| Agente | Especialidad |
|--------|-------------|
| | |

---

## 6. Activos y Plantillas

Para cada output importante, define una plantilla:

### Activo: [nombre]
- **Etapa:** XX-xxx
- **Formato:** Markdown / YAML / JSON / DOCX
- **Plantilla:**

```markdown
# [Título]

## Sección 1
[Contenido esperado]

## Sección 2
[Contenido esperado]
```

---

## 7. Reglas de Contexto

Define reglas que los agentes deben seguir:

### Reglas globales (aplican a todo el flow)
```markdown
-
-
-
```

### Reglas por etapa
| Etapa | Reglas específicas |
|-------|-------------------|
| 01-xxx | |
| 02-xxx | |

---

## 8. Skills y Herramientas

¿Qué skills o herramientas necesita este flow?

| Skill | Propósito | ¿Existe? | ¿Crear? |
|-------|-----------|----------|---------|
| | | | |

---

## 9. Métricas de Impacto

Define cómo medir el valor del flow:

| Métrica | Antes del flow | Objetivo con flow |
|---------|----------------|-------------------|
| Tiempo total | | |
| Iteraciones necesarias | | |
| Calidad percibida | | |
| Personas involucradas | | |

---

## 10. Checklist de Validación

Antes de implementar, verifica:

```
[ ] El propósito está claro en 1 frase
[ ] Input y output están bien definidos
[ ] Cada etapa añade valor identificable
[ ] Los agentes tienen responsabilidades claras
[ ] Existe al menos una plantilla por output crítico
[ ] Las reglas de contexto son suficientes pero no excesivas
[ ] El patrón de organización está justificado
[ ] Las métricas permiten medir el impacto
```

---

## Implementación

Una vez validado:

1. Crear la estructura de carpetas
2. Escribir los agentes (`.claude/agents/`)
3. Escribir las reglas (`.claude/rules/`)
4. Crear las plantillas de activos
5. Documentar el flow principal (`[nombre]-flow.md`)
6. Probar con un caso real
7. Iterar según feedback

---

*Plantilla v1.0 — Método Flow*
