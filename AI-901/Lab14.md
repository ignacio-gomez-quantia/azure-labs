# Lab 14 · Get started with Foundry IQ in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `Lab14` |
| Recurso Foundry | `lab14-resource` |
| Proyecto | `lab14` |
| Región | Spain Central |
| Modelos | `gpt-5-mini` y `text-embedding-3-small`, Global Standard |
| Foundry IQ (Azure AI Search) | `lab14-search`, plan Basic |
| Documento | [`files/expenses_policy.docx`](./files/expenses_policy.docx) |

Se usa `gpt-5-mini` en lugar de `gpt-5.4-mini` por la cuota (ver Lab 8).

## Pasos

### 1. Agente sin conocimiento

Agente `expenses-agent` con las instrucciones `You are an AI agent that advises employees on expenses policies and expense claim processes.` Ante `How much can I claim for a taxi?` responde de forma genérica.

![Agente sin conocimiento](../assets/AI-901/lab14-01-agent-no-knowledge.png)

### 2. Base de conocimiento

Base `expenses-documentation` con el documento `expenses_policy.docx` como origen `expenses-policy`.

![Base de conocimiento](../assets/AI-901/lab14-02-knowledge-base.png)

### 3. Permisos

Rol `Search Index Data Reader` sobre `lab14-search` para la identidad administrada del proyecto:

```bash
az role assignment create --assignee-object-id <principalId del proyecto> \
  --assignee-principal-type ServicePrincipal \
  --role "Search Index Data Reader" --scope <id de lab14-search>
```

### 4. Agente con conocimiento

Con la base de conocimiento añadida, el agente responde con la política de la empresa (75 $ por trayecto) y cita el documento.

![Agente con conocimiento](../assets/AI-901/lab14-03-agent-with-knowledge.png)

### 5. Limpieza

Se elimina el grupo de recursos `Lab14` y se purga el recurso de Foundry.
