
Se conoce como Harness al conjunto de elementos que juntos implementan un [[Flow]]. Actualmente, utilizamos entornos de trabajo basados en [[CLAUDE CODE]] o similar, y estos combinan los siguientes tipos de recursos:

- **Agente de IA**. Es el motor del flujo, CLAUDE, CODEX o similar. Llamaremos Agente a la experiencia de Usuario que combina la interfaz de usuario (Web, App o Terminal) y los Modelos de Lenguaje ([[LLM]]). Estos Agentes están pensados para consumir ciertas herramientas o recursos, incluyendo el LLM. Vamos a distinguir dos tipos de Agentes:
	- Agente Principal. El Agente que inicia la conversación por defecto. Puede utilizar distintos tipos de Modelos del Lenguaje.
	- Subagente. Un agente especializado. Generalmente funciona como el Agente Principal, pero tiene una configuración diferente. Estos Subagentes suelen ser orquestados por el Agente Principal, sobre todo cuando se diseña un Plan de trabajo que luego ejecutan subagentes (secuencial o en paralelo)
- **Ficheros de Configuración o Contexto**. Se trata de ficheros de texto, generalmente en MARKDOWN, que contienen información útil para los Agentes. Para un Agente, el Contexto es la combinación de todos los ficheros que va leyendo. La forma en la que conseguimos que los Agentes carguen su Contexto es parte del éxito de la ejecución.
- **Skill**. Herramienta encapsulada que proporciona a los Agentes una nueva capacidad y/o conocimiento.
- MCP. 