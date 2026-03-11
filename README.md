# 🤖 EduFlow AI: Ecosistema de Tutoría Inteligente (RAG) con n8n

![Arquitectura](assets/screenshot_workflow.png) ## 📌 Visión General
**EduFlow AI** es una solución avanzada de Inteligencia Artificial diseñada para la gestión educativa. El sistema utiliza una arquitectura de **Generación Aumentada por Recuperación (RAG)** para ofrecer respuestas precisas y contextualizadas sobre la unidad curricular **"Internet y la Web"**, eliminando las alucinaciones de la IA al basarse exclusivamente en documentación oficial.

> **Impacto:** Automatización total de la atención al estudiante y democratización del acceso a la información académica 24/7.

## 🚀 Arquitectura del Sistema
El proyecto integra dos flujos críticos (ubicados en `/workflows`):

1. **Flujo Almacenador de Conocimiento:** - Sincroniza y procesa documentación técnica desde **Google Drive**.
   - Segmenta la información y genera vectores utilizando **Cohere Embeddings**.
   - Almacena el conocimiento en la base de datos vectorial **Pinecone** para una recuperación eficiente.

2. **Agente de Consulta EduFlow AI:** - Orquestador de respuestas en lenguaje natural basado en **Google Gemini**.
   - Implementa **Memoria Simple nativa de n8n** para mantener el hilo de la conversación.
   - Consulta dinámicamente la base de vectores para responder dudas específicas sobre la materia "Internet y la Web".

## 🛠️ Stack Tecnológico
* **Orquestador:** n8n (Advanced Workflow Automation).
* **LLM:** Google Gemini.
* **Vector Database:** Pinecone.
* **Embeddings:** Cohere API.
* **Fuentes de Datos:** Google Drive API.
* **Gestión de Contexto:** Memoria nativa de n8n.
* **Prompt Engineering:** Técnicas avanzadas de Few-Shot y Role-Prompting (ver detalles en `/prompts`).

## 📦 Instalación
1. Importa los JSONs de la carpeta `/workflows` en tu instancia de n8n.
2. Configura las variables de entorno para las APIs de Google, Cohere y Pinecone.
3. Indexa tus archivos en la carpeta de Google Drive vinculada.

## 👨‍🏫 Sobre el Autor
**Jesus Alvarez** *Licenciado en Informática para la Gestión Social | Especialista en Automatización de Procesos con IA.* Mi objetivo es aplicar la tecnología para resolver problemas estructurales en entornos sociales y educativos, transformando la burocracia académica en flujos de trabajo eficientes.
