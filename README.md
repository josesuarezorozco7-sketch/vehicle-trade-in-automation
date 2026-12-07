# vehicle-trade-in-automation

Automatización conversacional construida en **n8n**, integrada con **Telegram**, que evalúa el valor comercial de un vehículo y dirige al usuario hacia un catálogo de segunda mano cuando aplica. Incluye un filtro basado en **LLM** para analizar la intención de compra del usuario dentro de la conversación.

## 📋 Descripción

Este proyecto resuelve un caso de uso de venta y seguimiento vehicular: el usuario interactúa vía Telegram, responde un cuestionario inicial, y el sistema consulta el valor comercial real del vehículo a través de una API externa. Si el vehículo no supera el **50% de su valor comercial**, el flujo redirige automáticamente al usuario hacia un catálogo de vehículos de segunda mano.

> ⚠️ **Nota:** Este proyecto es una prueba de concepto en desarrollo. Al no contar con acceso a la base de datos ni a los endpoints reales de un concesionario, se utilizan **datos simulados** para representar el catálogo e inventario.

## 🧩 Flujo general

1. **Entrada conversacional** — El usuario inicia la conversación a través de un bot de Telegram.
2. **Cuestionario inicial** — Se recopila la información básica del vehículo (marca, modelo, año, estado, etc.).
3. **Consulta de valor comercial** — El flujo consulta una API externa gratuita para obtener el valor comercial estimado del vehículo.
4. **Filtro de intención (LLM)** — Un modelo de lenguaje analiza la conversación para determinar si la intención del usuario es realmente de compra o venta.
5. **Lógica de decisión** — Si el vehículo no alcanza el 50% de su valor comercial esperado, se redirige al usuario al catálogo de segunda mano; de lo contrario, continúa el flujo de seguimiento de venta.
6. **Respuesta al usuario** — El bot responde con la recomendación correspondiente dentro de la misma conversación de Telegram.

## 🛠️ Stack técnico

- **n8n** — Orquestación del flujo de automatización.
- **Telegram Bot API** — Canal conversacional con el usuario.
- **API externa gratuita** — Consulta de valor comercial de vehículos.
- **LLM** — Análisis de intención de compra dentro de la conversación.

## 📂 Contenido del repositorio

- `workflow.json` — Exportación del flujo completo de n8n, listo para importar.
- `README.md` — Este archivo.

## ▶️ Cómo usarlo

1. Importa el archivo `workflow.json` en tu instancia de n8n (`Workflows → Import from File`).
2. Configura las credenciales del bot de Telegram (token) en el nodo correspondiente.
3. Configura el acceso a la API de consulta de valor comercial que estés utilizando.
4. Configura las credenciales del proveedor del LLM utilizado para el análisis de intención.
5. Activa el workflow y comienza a interactuar con el bot desde Telegram.

## 👥 Autoría

Desarrollado por **Jose Alexander Orozco Suarez**, con colaboración puntual de un compañero en la verificación de mensajes a través de la API de Telegram.

## 🚧 Estado del proyecto

En desarrollo / prueba de concepto. Próximos pasos incluyen la integración con una base de datos y endpoints reales de inventario vehicular.
