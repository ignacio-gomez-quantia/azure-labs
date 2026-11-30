# Lab 11 · Get started with speech in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `rg-ignacio.gomez-0287` (compartido con el Lab 12) |
| Recurso Foundry | `lab11-12-resource` |
| Proyecto | `Lab11-12` |
| Región | Poland Central |

La suscripción solo permite desplegar en Spain Central, Poland Central, Norway East, Belgium Central y Austria East. Poland Central es la única de ellas con cuota para `gpt-5-mini` y para los modelos de generación de imágenes del Lab 12.

## Pasos

### 1. Proyecto de Microsoft Foundry

![Proyecto](../assets/AI-901/lab11-01-project.png)

### 2. Agente speech-agent

Agente con el modelo `gpt-5-mini` y las instrucciones `You are an AI agent that provides information about AI and related topics. You answer questions concisely and precisely.` Prueba por texto: `What can you help me with?`

![Agente speech-agent](../assets/AI-901/lab11-02-agent.png)

### 3. Voice mode (Azure Speech Voice Live)

El modo de voz no se puede activar: Voice Live no está disponible en Poland Central, y ninguna de las regiones permitidas por la suscripción ofrece a la vez Voice Live y cuota para el modelo. La conversación por voz con reconocimiento y síntesis se hizo en el [Lab 4](./Lab4.md) con la aplicación del navegador.

![Voice Live no disponible](../assets/AI-901/lab11-03-voice-unavailable.png)

### 4. Limpieza

Los recursos se comparten con el [Lab 12](./Lab12.md) y se eliminan al terminarlo.
