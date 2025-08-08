# Chatbot Analizador de Resúmenes de Tarjeta

Este proyecto es un sistema de automatización construido con n8n que permite analizar, almacenar y consultar gastos de resúmenes de tarjeta de crédito a través de un simple chatbot de WhatsApp.

## Motivación

La idea nació para resolver un problema real: ayudar a mi padre a entender sus gastos mensuales de una forma sencilla e interactiva, sin tener que lidiar con archivos PDF confusos y cálculos manuales.

## 🛠️ Stack Tecnológico
* **n8n:** para toda la orquestación y lógica de los workflows.
* **WhatsApp:** como la interfaz de usuario final (frontend).
* **Google Drive**

## Arquitectura del Proyecto

El sistema está compuesto por dos workflows principales que trabajan en conjunto:

### 1. El Indexador (`indexador_workflow.json`)
Este workflow se encarga de la parte "pesada" del proceso (ETL - Extract, Transform, Load):
* Recibe los archivos PDF de los resúmenes.
* Extrae el texto y los datos relevantes (compras, fechas, montos).
* Limpia y estructura estos datos.
* Los almacena en [Google Sheets / Base de datos] para que puedan ser consultados fácilmente.

### 2. El Chatbot (`chatbot_workflow.json`)
Este es el workflow interactivo que se conecta a WhatsApp:
* Escucha los mensajes entrantes del usuario.
* Interpreta la pregunta (ej: "gastos en supermercado en mayo").
* Busca la información correspondiente en los datos ya procesados por "El Indexador".
* Devuelve una respuesta clara y concisa al usuario a través de WhatsApp.

## ¿Cómo usarlo?
Para replicar este proyecto, necesitarías:
1.  Una instancia de n8n.
2.  Importar los dos archivos `.json` de la carpeta `workflows/` de este repositorio.
3.  Configurar las credenciales para la API de WhatsApp, Google Drive y Gemini.

---
*Este es un proyecto personal creado para mi portfolio. ¡Cualquier feedback es bienvenido!*
