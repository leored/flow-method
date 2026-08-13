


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


## Categorías de Normas

El patrón [[normas-obligatorias|Normas obligatorias]] arrancó anunciando varias categorías de norma dentro de un Flujo, pero solo quedó definida la de obligatorias. Falta cerrar el resto: ¿qué otras categorías hay, y qué implica cada una en cuanto a verificación?


## Sello de derivación

Del patrón [[sello-de-derivacion|Sello de derivación]]:

- **Granularidad.** Hoy el sello es de fichero completo: un cambio en cualquier
  sección de la fuente caduca todo lo que deriva de ella, aunque derive de otra
  sección. El sello por sección reduciría los falsos positivos a costa de
  complicar el cálculo. ¿Merece la pena, o el ruido es tolerable declarando la
  arista como aviso?
- **Qué se sella.** El hash cubre el cuerpo, no el front-matter, así que un campo
  de configuración en la cabecera no caduca nada. Alternativas: vigilarlo con un
  Check aparte, o bajar esos campos al cuerpo.
- **Sello de proceso y versionado del método.** Si una [[Plantilla]] nueva vuelve
  obsoleto todo lo generado con la anterior, falta decidir qué cambio de versión
  lo justifica. ¿Solo MAJOR? Sin criterio, cada retoque menor marca en rojo todas
  las instancias vivas de todos los flows.


## Checks cuantitativos

Un [[Check]] que compara una magnitud contra un umbral —puntos abiertos,
desviación respecto a un comparable, páginas sobre el límite— necesita que el
umbral venga de algún sitio. Calibrarlo contra el histórico (percentil de los
casos ya cerrados) exige historia que ningún flow tiene todavía.

Decisión: empezar sin umbrales y acumular casos cerrados antes de fijar ninguno.
Un umbral inventado produce falsos positivos, y unos pocos falsos positivos
entrenan al equipo a ignorar el Gate entero.


## Decisiones sin Activo

[[Traza]] resuelve la trazabilidad de lo que vive en un Activo, y renuncia
expresamente a ser un sistema de evidencias inmutable. Queda fuera el caso de la
decisión que no tiene Activo al que engancharse: una excepción concedida en
comité, una autorización temporal.

Opciones: crear el Activo que falta (preferible, y suele ser la señal de que el
flow no lo tiene previsto), o un registro incremental aparte. Lo segundo abre una
segunda fuente de verdad, con el riesgo de que discrepe del front-matter.


## Ejecutor de los Checks

Falta decidir dónde vive el código que ejecuta los Checks: un script por flow, un
paquete compartido entre flows, o directamente la [[FlowApp]]. Condiciona si un
flow nuevo hereda los Checks o los reimplementa.


## Evidencia de un Check

Un [[Check]] produce veredicto y [[Traza]]. Abierto si además debe producir un
**informe** —qué se comprobó, con qué comando, qué salió— como Activo propio.
A favor: en consultoría el informe es parte del valor entregado, y responde a
«¿cómo sabéis que esto cumple?». En contra: un informe por Check y por ejecución
genera volumen que nadie lee.
