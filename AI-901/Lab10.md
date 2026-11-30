# Lab 10 · Get started with text analysis in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `Lab9-10` (compartido con el [Lab 9](./Lab9.md)) |
| Recurso Foundry | `ignaciogomez-5396-resource` |
| Región | Spain Central |
| Modelo | `gpt-5-mini` (despliegue `gpt-5-mini-2`), Global Standard |

## Pasos

### 1. Despliegue del modelo

![Despliegue gpt-5-mini-2](../assets/AI-901/lab10-01-deployment.png)

### 2. Resumen de texto con el modelo

Instrucciones: `You are an AI assistant that analyzes and summarizes text.` Prompt: `Summarize this review as a single short paragraph:` seguido de la review del Commodore 64.

![Resumen](../assets/AI-901/lab10-02-summary.png)

### 3. Servicio Azure Language (detección de idioma y PII)

Los playgrounds de *Language detection* y *Text PII Redaction* fallan con este recurso. Probando la API directamente con todas las versiones disponibles, el servicio responde `RegionNotSupported`: Azure Language no está disponible en Spain Central, la única región en la que la suscripción tenía cuota para el modelo.

![Error en Language detection](../assets/AI-901/lab10-03-api-version-error.png)

Esta parte del lab ya se hizo con la herramienta equivalente del navegador en el [Lab 3](./Lab3.md): detección de idioma de la etiqueta del CPC 464 (alemán) y extracción de PII de la factura de Tailspin Toys.

### 4. Limpieza

Se elimina el proyecto de Foundry y el grupo de recursos `Lab9-10`, compartido con el Lab 9.

![Eliminación del proyecto](../assets/AI-901/lab10-04-delete-project.png)
