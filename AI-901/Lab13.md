# Lab 13 · Get started with information extraction in Microsoft Foundry

## Entorno

| Parámetro | Valor |
|-----------|-------|
| Suscripción | Azure for Students |
| Grupo de recursos | `Lab13` |
| Recurso Foundry | `lab13-resource` (Spain Central), proyecto `lab13` |
| Recurso Document Intelligence | `lab13-cu-norwayeast` (Norway East) |
| Herramienta | Document Intelligence Studio, API `2024-11-30` |
| Ficheros | [`files/pcbs`](./files/pcbs/) y [`files/receipts`](./files/receipts/) |

Content Understanding no está disponible en ninguna de las regiones permitidas por la suscripción. Se probó en Spain Central, Poland Central y Norway East, y en todas devuelve *GA API is not supported in this region*. Los mismos analizadores (Read, Layout y Receipts) se ejecutan con Document Intelligence, que sí funciona en Norway East.

## Pasos

### 1. Content Understanding en Foundry

![Región no soportada](../assets/AI-901/lab13-01-region-error.png)

### 2. OCR/Read

Documento de ejemplo:

![Read sobre ejemplo](../assets/AI-901/lab13-02-read-sample.png)

Imagen de una placa (`pcb-1.png`):

![Read sobre PCB](../assets/AI-901/lab13-03-read-pcb.png)

### 3. Layout

![Layout](../assets/AI-901/lab13-04-layout.png)

Tabla detectada:

![Tabla](../assets/AI-901/lab13-05-layout-table.png)

### 4. Receipts

Recibo de ejemplo:

![Recibo de ejemplo](../assets/AI-901/lab13-06-receipt-sample.png)

Recibo `receipt-1.png`:

![receipt-1](../assets/AI-901/lab13-07-receipt-1.png)

### 5. Código

![Código](../assets/AI-901/lab13-08-code.png)

### 6. Limpieza

Se elimina el grupo de recursos `Lab13` y se purgan los recursos.
