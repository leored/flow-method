# Catálogo de Flows

> Directorio de *-flows diseñados o planificados bajo el Método Flow.

---

## Flows Activos

### offer-flow ✅
**Estado:** Producción
**Repositorio:** Este repositorio

| Aspecto | Descripción |
|---------|-------------|
| **Propósito** | Transformar un RFP en una propuesta ganadora |
| **Input** | RFP, documentación del cliente |
| **Output** | Propuesta comercial lista para entregar |
| **Patrón** | Instance-oriented (cada propuesta = instancia) |
| **Etapas** | meta → rfp → eval → plan → design → offer → review |

**Agentes principales:**
- `offer-orchestrator` — Coordinación general
- `solution-architect` — Diseño técnico
- `offer-writer` — Redacción final

---

## Flows en Diseño

### strategy-flow 🔧
**Estado:** Diseño inicial

| Aspecto | Descripción |
|---------|-------------|
| **Propósito** | Resolver problemas de negocio complejos |
| **Input** | Problema/reto de negocio del cliente |
| **Output** | Plan de acción estratégico con recomendaciones |
| **Patrón** | Por definir |

**Etapas propuestas:**
```
00-meta/      → Estado y contexto
01-problema/  → Definición del problema
02-contexto/  → Análisis del entorno
03-opciones/  → Alternativas estratégicas
04-decision/  → Evaluación y recomendación
05-plan/      → Plan de implementación
```

---

### doctech-flow 🔧
**Estado:** Concepto

| Aspecto | Descripción |
|---------|-------------|
| **Propósito** | Documentar sistemas técnicos existentes |
| **Input** | Sistema/código fuente sin documentar |
| **Output** | Documentación técnica completa |
| **Patrón** | Stage-oriented (documentación evoluciona) |

**Etapas propuestas:**
```
00-meta/        → Estado del proyecto
01-discovery/   → Exploración del sistema
02-estructura/  → Arquitectura y componentes
03-detalle/     → Documentación por módulo
04-guias/       → Guías de uso y operación
```

---

### offering-flow 🔧
**Estado:** Concepto

| Aspecto | Descripción |
|---------|-------------|
| **Propósito** | Diseñar catálogos de productos/servicios |
| **Input** | Ideas de productos/servicios |
| **Output** | Catálogo estructurado listo para comercializar |
| **Patrón** | Stage-oriented (catálogo es continuo) |

**Etapas propuestas:**
```
00-meta/        → Estado del catálogo
01-ideacion/    → Captura de ideas
02-validacion/  → Análisis de viabilidad
03-diseño/      → Definición detallada
04-pricing/     → Modelo de precios
05-catalogo/    → Catálogo publicable
```

---

### ai-governance-flow 🔧
**Estado:** Concepto

| Aspecto | Descripción |
|---------|-------------|
| **Propósito** | Gobernar casos de uso de IA antes de implementarlos |
| **Input** | Idea de caso de uso de IA |
| **Output** | Proyecto aprobado (o rechazado) con análisis completo |
| **Patrón** | Instance-oriented (cada caso de uso = instancia) |

**Etapas propuestas:**
```
00-meta/        → Estado del análisis
01-caso/        → Descripción del caso de uso
02-etica/       → Análisis ético (sesgo, transparencia, impacto)
03-legal/       → Análisis legal (RGPD, responsabilidad, IP)
04-riesgos/     → Evaluación de riesgos técnicos y de negocio
05-economico/   → Viabilidad económica y ROI
06-decision/    → Resolución: aprobar / rechazar / modificar
```

**Agentes propuestos:**
- `ethics-analyst` — Evaluación ética
- `legal-expert` — Análisis legal (reutilizable de offer-flow)
- `risk-assessor` — Evaluación de riesgos
- `business-analyst` — Viabilidad económica

---

## Flows Identificados (Sin Diseñar)

| Flow | Dominio | Prioridad |
|------|---------|-----------|
| audit-flow | Auditorías técnicas | Media |
| hiring-flow | Procesos de selección | Baja |
| training-flow | Diseño de formaciones | Media |
| incident-flow | Gestión de incidentes | Alta |
| research-flow | Investigación estructurada | Media |

---

## Cómo Añadir un Flow al Catálogo

1. Usar el **Checklist de Flowificación** para validar candidatura
2. Usar la **Plantilla de Diseño** para definir el flow
3. Añadir entrada en este catálogo con estado "Diseño"
4. Implementar estructura, agentes y reglas
5. Probar con caso real
6. Cambiar estado a "Producción"

---

## Leyenda de Estados

| Estado | Icono | Significado |
|--------|-------|-------------|
| Producción | ✅ | Flow operativo y probado |
| Diseño | 🔧 | En proceso de diseño/implementación |
| Concepto | 💡 | Identificado pero sin diseño formal |
| Pausado | ⏸️ | Diseño iniciado pero detenido |
| Deprecado | ❌ | Ya no se usa |

---

*Catálogo v1.0 — Método Flow*
