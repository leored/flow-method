


## Trabajo en equipo
Cómo sincronizar el trabajo con Git,
Cómo separar el trabajo para no pisarse y aprovechar las suscripciones (worktrees ?)


## GitOps

Desde la fase de Desarrollo del Flujo 


# Gestión de plantillas y Prompts

In the Dev Phase, we define assest such as:
- Agents 
- Skills
- Templates


## Patrones de control

Catálogo en `01-kit-diseño/patrones-control/`. Decisiones abiertas del método:

- **Granularidad del sello.** Hoy es a nivel de fichero: un cambio en cualquier
  sección de la fuente caduca todo lo que deriva de ella, aunque derive de otra
  sección. El sello por sección reduciría los falsos positivos a costa de
  complicar el cálculo. ¿Merece la pena, o el ruido es tolerable con `warn`?
- **Datos relevantes en el frontmatter.** El hash cubre solo el cuerpo, así que un
  campo de configuración en la cabecera no caduca nada. Alternativas: vigilarlo
  con predicado `frontmatter:` explícito, o bajar esos campos al cuerpo.
- **Sello de proceso y versionado del método.** Si una plantilla nueva vuelve
  obsoleto todo lo generado con la anterior, hace falta decidir qué cambio de
  versión lo justifica. ¿Solo MAJOR? Sin criterio, cada retoque menor marca en
  rojo todas las instancias vivas de todos los flows.
- **Umbrales de `metric:`.** No hay historia suficiente en ningún flow para
  calibrar. Empezar sin umbrales y acumular casos cerrados antes de fijar
  ninguno.
- **Implementación de referencia.** Falta decidir dónde vive el motor `flow-gates`:
  script por flow, paquete compartido, o [[FlowApp]] desde el principio.
- **Predicado `passed_if_any`.** Aparece en el ejemplo del ledger como vía
  alternativa a `passed_if`. No está en el catálogo de nueve predicados: hay que
  decidir si es un décimo, un modificador del gate, o se elimina.

Al aplicar el catálogo a un flow concreto, dos trabajos por instancia:

- **Grafo de derivación con su política `on_change`.** Es conocimiento de dominio,
  no deducible del código. Se decide arista por arista.
- **Dónde poner gates de entrada.** Dos o tres puntos por flow, en lo que la IA
  tiende a generalizar. Aplicarlo en todas las skills lo convierte en trámite.
