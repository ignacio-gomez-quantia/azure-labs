# Lab 11 · Get started with speech in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `Lab11-voice` |
| Recurso Foundry | `lab11-voice-resource` |
| Proyecto | `lab11-voice` |
| Región | Norway East |
| Modelo | `gpt-5-mini`, Global Standard |

La suscripción solo permite desplegar en Spain Central, Poland Central, Norway East, Belgium Central y Austria East. De ellas, Norway East es la única con Azure Speech Voice Live y cuota para el modelo.

## Pasos

### 1. Agente speech-agent

Agente con el modelo `gpt-5-mini` y las instrucciones `You are an AI agent that provides information about AI and related topics. You answer questions concisely and precisely.`

![Agente speech-agent](../assets/AI-901/lab11-01-agent.png)

Prueba por texto: `What can you help me with?`

![Prueba del agente](../assets/AI-901/lab11-02-agent-chat.png)

### 2. Voice mode

Se activa el modo de voz (Azure Speech Voice Live) y se revisa la configuración de entrada y salida de voz. Al iniciar la sesión, el agente queda escuchando.

![Voice mode](../assets/AI-901/lab11-03-voice-listening.png)

### 3. Limpieza

Se elimina el grupo de recursos `Lab11-voice` y se purga el recurso de Foundry.
