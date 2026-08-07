# Patrones de Control

Catálogo de patrones para que un [[Flow]] no dependa de que nadie se despiste: qué debe estar en verde para avanzar, cómo se detecta que un [[Activo]] dejó de ser válido, y cómo queda trazada una decisión humana.

Conceptos asociados: [[Gate]] · [[Sello]] · [[Firma]]

---

## El catálogo

| # | Patrón | Responde a | Ejemplo |
|---|--------|-----------|---------|
| 1 | [Gate de paso](01-gate-de-paso.md) | ¿Qué debe estar en verde para avanzar de [[Etapa]]? | ai-governance-flow |
| 2 | [Sello de derivación](02-sello-de-derivacion.md) | Si cambió el origen, ¿hay que regenerar lo derivado? | doctech-flow |
| 3 | [Firma anclada](03-firma-anclada.md) | ¿Quién lo dio por bueno, y sigue siendo lo que aprobó? | strategy-flow |
| 4 | [Ledger append-only](04-ledger-append-only.md) | ¿Cómo se traza una decisión que no tiene documento? | ai-governance-flow |
| 5 | [Coherencia referencial](05-coherencia-referencial.md) | ¿Están las mismas piezas declaradas en todos los sitios? | offering-flow |
| 6 | [Gate de entrada](06-gate-de-entrada.md) | ¿Cómo se sube la calidad de lo que aún no se ha escrito? | doctech-flow |

---

## Un solo substrato

Los seis patrones no son mecanismos independientes. Todos se reducen a lo mismo: **evidencia que ya está en el repositorio, evaluada por predicados**.

```
                     ┌──────────────────────────────┐
                     │  GATE (1, 6)                 │  ← declara qué debe estar verde
                     │  compone predicados          │
                     └──────────────┬───────────────┘
                                    │ evalúa
    ┌──────────┬──────────┬─────────┴────┬────────────┬──────────┐
    │          │          │              │            │          │
PRESENCIA   FIRMA (3)  SELLO (2)   COHERENCIA (5)  MÉTRICA    SCRIPT
exists      status+    hash        inventario      umbral     válvula
glob        reviewed   comparado   de IDs          medido     de escape
frontmatter _by
    │          │          │              │            │
    └──────────┴──────────┴──────────────┴────────────┘
                          │
                 EVIDENCIA EN EL REPO
                 (git es el ledger — patrón 4)
```

Tres consecuencias que conviene entender antes de leer las hojas:

1. **Un gate no ejecuta trabajo.** Lee evidencia que ya existe.
2. **Firmar es bloquear.** La firma guarda el hash de lo firmado; si el fichero cambia, la firma se rompe y el gate vuelve a rojo. No hace falta un mecanismo de *lock* aparte.
3. **La deriva de contenido y la referencial son distintas.** El hash detecta que algo cambió; no detecta que algo falta en un sitio. Se necesitan los dos.

---

## Cómo se combinan

Orden de adopción recomendado. Cada patrón se apoya en los anteriores.

```
  3. Firma anclada  ──┐
                      ├──▶  1. Gate de paso  ──▶  6. Gate de entrada
  2. Sello           ──┤                          (cuando el resto ya funciona)
                      │
  5. Coherencia      ──┘

  4. Ledger  ──────────── solo para lo que no tiene documento
```

**Empieza por 3 (Firma anclada).** Es el que más valor da por sí solo y no depende de nada. Sin firma no hay gate que valga: un control sin nadie que responda por él es un adorno.

**El 4 (Ledger) es el último recurso, no el primero.** Un gate que necesita ledger es la señal de que falta un activo que firmar.

**El 6 (Gate de entrada) va al final.** Es el que más sube la calidad y el que más fricción introduce. Sin el resto en marcha, se percibe como un obstáculo arbitrario.

---

## Dimensionamiento

| Regla | Valor |
|-------|-------|
| Gates de paso por flow | 3-5 |
| Gates de entrada por flow | 2-3, en los puntos donde la IA tiende a generalizar |
| Patrones activos en un flow nuevo | 1 o 2. Añadir cuando duela la ausencia |

Más gates que etapas significa que los gates están haciendo el trabajo de las etapas.

Un flow no necesita los seis patrones. Necesita los que resuelven un fallo que ya ha ocurrido.

---

## Estructura de una hoja de patrón

Todas las hojas siguen el mismo esqueleto. Al añadir un patrón nuevo, respetarlo.

```markdown
# Patrón: <Nombre>

> Una frase: qué resuelve.

## Ficha
Tabla de seis filas: Problema · Solución · Aplícalo cuando ·
No lo apliques cuando · Coste · Depende de

## Mecanismo
Cómo funciona por dentro. Diagrama si ayuda a entenderlo.

## Declaración
El esquema que escribe quien diseña el flow. YAML o frontmatter.

## Ejemplo de uso
Un caso completo de principio a fin, sobre un flow del catálogo.

## Antipatrones
Tabla síntoma → regla.

## Origen
De dónde sale, si sale de algún mecanismo real.
```

Dos reglas de la propia estructura:

- **El ejemplo es obligatorio y completo.** Un patrón sin ejemplo se interpreta mal.
- **"No lo apliques cuando" es obligatorio.** Un patrón sin contraindicación se aplica en todas partes y deja de discriminar.

---

## Vocabulario compartido

Estas convenciones son transversales a todas las hojas.

### Predicados

Nueve, y no crece. Lo que no encaje va por `script:`.

| Predicado | Sintaxis | Verde cuando | Patrón |
|-----------|----------|--------------|--------|
| `exists` | `exists: <ruta>` | El fichero existe y no está vacío | 1 |
| `glob` | `glob: <patrón>` | Al menos un fichero casa el patrón | 1 |
| `frontmatter` | `frontmatter: {file, field, equals}` | `frontmatter[field] == equals` | 1 |
| `approved` | `approved: <ruta>` | `status: approved`, lo haya movido quien sea | 3 |
| `signed` | `signed: <ruta>` | Además, firma humana con sello íntegro | 3 |
| `fresh` | `fresh: <ruta>` | Ningún sello bloqueante difiere | 2 |
| `consistent` | `consistent: {id_pattern, source, mirrors}` | Los inventarios de IDs coinciden | 5 |
| `metric` | `metric: {name, max}` | El valor medido está bajo umbral | 1 |
| `script` | `script: <comando>` | Código de salida 0 | 1 |

**"Y no está vacío"** en `exists` es intencionado: una plantilla sembrada al crear la instancia no debe contar como trabajo hecho.

### Modos de bloqueo

| `blocks` | Efecto |
|----------|--------|
| `hard` | El comando se niega. Solo para consecuencias fuera del equipo: enviar, facturar, publicar |
| `soft` | Muestra los bloqueos y **pregunta**. Valor por defecto |
| `warn` | Informa y sigue |
| `nudge` | No interrumpe. Inyecta el aviso en el contexto del agente para el siguiente turno |

**Por qué `soft` por defecto.** Un bloqueo duro invita a saltarse el mecanismo entero. En consultoría es legítimo adelantarse a los propios controles. El trabajo del control es **hacer visible la deuda**, no vigilar.

### Códigos de salida

| Código | Significado |
|--------|-------------|
| `0` | Todo en verde |
| `1` | Hay bloqueos. Caso normal y esperado |
| `2` | Error de configuración o del propio motor |

Convención única para todos los verificadores. Sin ella conviven `0/1`, `0/2` y `5` en scripts distintos y nadie sabe interpretarlos.

### Capa A determinista, Capa B legible

| | Capa A | Capa B |
|---|---|---|
| **Quién** | Código puro, sin IA | El agente |
| **Qué hace** | Presencia, hashes, inventarios, umbrales | Redacta la remediación, sugiere el arreglo |
| **Decide el veredicto** | Sí | No |
| **Determinismo** | Mismo input → mismo veredicto | No aplica |

Un control cuyo veredicto depende del criterio del modelo da resultados distintos en ejecuciones distintas, y deja de ser un control.

Corolario: **no forzar determinismo a algo que no lo es.** Un check heurístico —detectar por palabras clave que un requisito parece tocar datos personales— se emite como aviso, nunca como bloqueo.

### Contrato de la herramienta

Un solo ejecutable por flow. JSON por `stdout`, resumen legible por `stderr`.

| Verbo | Qué hace |
|-------|----------|
| `flow-gates status` | Panel completo: etapas, gates, sellos, salud |
| `flow-gates check --for <ruta>` | Precondiciones de una skill o comando |
| `flow-gates seal <ruta>` | Recalcula sellos |
| `flow-gates evidence <gate-id>` | Genera el informe de evidencia |

El mismo script lo invocan el agente, los hooks y el CI. Mismo input, mismo veredicto.

---

*Patrones de Control v1.0 — Método Flow*
