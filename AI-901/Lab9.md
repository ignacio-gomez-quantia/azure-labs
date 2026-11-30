# Lab 9 · Get started with generative AI and agents in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `Lab9-10` (compartido con el Lab 10) |
| Recurso Foundry | `ignaciogomez-5396-resource` |
| Región | Spain Central |
| Modelo | `gpt-5-mini`, Global Standard |

La suscripción no tiene cuota para `gpt-5.4-mini`, el modelo del enunciado, por lo que se usa `gpt-5-mini` (ver Lab 8).

## Pasos

### 1. Proyecto y despliegue del modelo

![Despliegue gpt-5-mini](../assets/AI-901/lab9-01-deployment.png)

### 2. Chat con el modelo

`Who was Ada Lovelace?` y la pregunta de seguimiento `Tell me more about her work with Charles Babbage.`

![Ada Lovelace](../assets/AI-901/lab9-02-ada.png)

![Charles Babbage](../assets/AI-901/lab9-03-babbage.png)

Nueva conversación: `List three facts about Ada Lovelace.`

![Tres datos](../assets/AI-901/lab9-04-three-facts.png)

### 3. Instrucciones del sistema

Instrucciones: `You are an expert in the history of computing and AI. You only answer questions about significant people and events in the development of computing, and about notable vintage computers. Do not engage in conversations on any topic that is unrelated to computing history.`

![ELIZA](../assets/AI-901/lab9-05-eliza.png)

![ELIZA frente a LLMs](../assets/AI-901/lab9-06-eliza-llm.png)

Una pregunta fuera del tema (`What's the capital of Spain?`) se rechaza siguiendo las instrucciones:

![Pregunta fuera de tema](../assets/AI-901/lab9-07-off-topic.png)

### 4. Herramienta de búsqueda web

Se activa *Web search* en las herramientas y se pregunta `Find a vintage computer store near Seattle`. La respuesta incluye resultados actuales con sus fuentes.

![Activar web search](../assets/AI-901/lab9-08-web-search-tool.png)

![Búsqueda web](../assets/AI-901/lab9-09-web-search.png)

### 5. Guardar la configuración como agente

Se guarda como el agente `computing-historian`. Su definición YAML incluye el modelo, las instrucciones y las herramientas.

![Agente computing-historian](../assets/AI-901/lab9-10-agent.png)

![YAML del agente](../assets/AI-901/lab9-11-agent-yaml.png)

`Who are you?`

![Who are you](../assets/AI-901/lab9-12-who-are-you.png)

### 6. Vista previa del agente como aplicación web

`What can you tell me about the Altair 8800?` El agente muestra su razonamiento antes de responder.

![Web app del agente](../assets/AI-901/lab9-13-web-app.png)

### 7. Código cliente para llamar al agente

Ejemplo en Python con el SDK `azure-ai-projects`, el endpoint del proyecto y el nombre del agente.

![Código del agente](../assets/AI-901/lab9-14-code.png)

### 8. Monitorización de la actividad y el coste

Métricas del agente: uso de tokens y coste estimado.

![Monitor del agente](../assets/AI-901/lab9-15-agent-monitor.png)

![Coste del agente](../assets/AI-901/lab9-16-agent-cost.png)

Coste del proyecto y políticas de control de gasto:

![Coste del proyecto](../assets/AI-901/lab9-17-project-cost.png)

![Cost control](../assets/AI-901/lab9-18-cost-control.png)

### 9. Limpieza

Los recursos se comparten con el [Lab 10](./Lab10.md) y se eliminan al terminarlo.
