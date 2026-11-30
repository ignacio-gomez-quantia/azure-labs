# Lab 12 · Get started with computer vision in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `Lab12` |
| Recurso Foundry | `lab12-resource` |
| Proyecto | `lab12` |
| Región | Poland Central |
| Modelos | `gpt-5-mini` (análisis de imágenes) y `gpt-image-1-mini` (generación de imágenes), Global Standard |
| Imágenes | [`files/images`](./files/images/) |

De las regiones permitidas por la suscripción, Poland Central es la única con cuota para los modelos de generación de imágenes del enunciado. Se usa `gpt-5-mini` en lugar de `gpt-5.4-mini` por la cuota (ver Lab 8).

## Pasos

### 1. Despliegue del modelo

![Despliegue gpt-5-mini](../assets/AI-901/lab12-01-deployment.png)

### 2. Análisis de imágenes con un modelo multimodal

Instrucciones: `You are an AI assistant that helps people identify vintage computer hardware.` Se sube una imagen junto con el prompt `What can you tell me about this?`

![Análisis de image_01](../assets/AI-901/lab12-02-image-01.png)

Segunda imagen con el prompt `What is this?`

![Análisis de image_02](../assets/AI-901/lab12-03-image-02.png)

### 3. Código para llamar al modelo

![Código del modelo](../assets/AI-901/lab12-04-code.png)

### 4. Generación de imágenes

Modelo de texto a imagen `gpt-image-1-mini` con el prompt `A vintage PC with a CRT monitor.`

![Imagen generada](../assets/AI-901/lab12-05-image-generation.png)

Código de ejemplo para generar imágenes con el SDK de OpenAI:

![Código de generación](../assets/AI-901/lab12-06-image-code.png)

### 5. Limpieza

Se elimina el grupo de recursos `Lab12` y se purga el recurso de Foundry.
