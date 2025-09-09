# Plantilla de RAG Empresarial con AI Foundry y Seguridad a Nivel de Documento

Este proyecto es una solución completa y de nivel empresarial para implementar un asistente de **Búsqueda y Generación Aumentada (RAG)** en Microsoft Azure. La arquitectura está diseñada para ser segura, escalable, de alto rendimiento y totalmente automatizada mediante **Infraestructura como Código (IaC)**.

La solución permite a los usuarios hacer preguntas en lenguaje natural sobre una base de conocimiento interna alojada en **SharePoint y Microsoft Teams**. Las respuestas generadas por la IA no solo son precisas, sino que también **respetan los permisos a nivel de documento** heredados de la fuente original, garantizando que los usuarios solo vean información a la que tienen acceso.

graph TD
    subgraph "Interfaz de Usuario y Acceso"
## 🏛️ Arquitectura

El sistema sigue un flujo de datos moderno y desacoplado. El Caché Semántico se sitúa estratégicamente en la entrada para optimizar las consultas.

```mermaid
graph TD
    subgraph "Interfaz de Usuario y Acceso"
        U[fa:fa-user Usuario] --> FE[Frontend (Gradio en Container Apps)]
        FE --> APIM[fa:fa-shield-alt Azure API Management]
    end
    subgraph "Capa de API y Caché de Alto Rendimiento"
        APIM -- "Pregunta del usuario" --> Cache{fa:fa-bolt Caché Semántico?}
        Cache -- "Cache Hit (Respuesta Rápida)" --> APIM
        Cache -- "Cache Miss (Continuar)" --> BE[Backend (FastAPI en Container Apps)]
        APIM <--> Redis[fa:fa-database Azure Managed Redis]
    end
    subgraph "Núcleo de IA y Lógica de Negocio"
        BE -- "1. Obtiene Identidad y Grupos del Usuario" --> Auth(fa:fa-id-card Middleware de Autenticación)
        Auth --> BE
        BE -- "2. Orquesta Agentes de IA" --> Orchestrator(fa:fa-cogs Agente Orquestador)
        Orchestrator -- "3. Consulta con Filtro de Seguridad" --> Search[fa:fa-search Azure AI Search]
        Orchestrator -- "4. Genera Respuesta" --> AI_Project[fa:fa-brain AI Project (AI Foundry)]
        AI_Project -- "Usa Conexiones a" --> AI_Hub[fa:fa-building AI Hub]
        AI_Hub -- "Gestiona Conexión a" --> OpenAI[fa:fa-robot Azure OpenAI]
        Search -- "Resultados Seguros" --> Orchestrator
        AI_Project -- "Respuesta Generada" --> Orchestrator
        Orchestrator -- "5. Respuesta Final" --> BE
        BE -- "6. Almacena en Caché y Responde" --> APIM
        APIM -- "Respuesta Final con Citas" --> FE
    end
    subgraph "Pipeline de Ingesta de Datos Automatizado (Asíncrono)"
        SP[fa:fa-share-square SharePoint / Teams] -- "1. Usuario añade/modifica fichero" --> GraphWebhook[fa:fa-bell Microsoft Graph Webhook]
        GraphWebhook -- "2. Notificación" --> IngestionFn[fa:fa-bolt Azure Function]
        IngestionFn -- "3. Delta Query" --> MSGraph[fa:fa-cogs Microsoft Graph API]
        MSGraph -- "4. Ficheros y Permisos" --> IngestionFn
        IngestionFn -- "5. Guarda Fichero y Metadatos (.json)" --> ADLS[fa:fa-database Azure Data Lake Storage Gen2]
        ADLS -- "6. Activa por Evento" --> ADF[fa:fa-industry Azure Data Factory]
        ADF -- "7. Orquesta Indexación" --> Search
    end
    style FE fill:#D6EAF8,stroke:#3498DB
    style BE fill:#D1F2EB,stroke:#1ABC9C
    style APIM fill:#FAD7A0,stroke:#F39C12
    style IngestionFn fill:#FCF3CF,stroke:#F1C40F
    style SP fill:#E8DAEF,stroke:#8E44AD
```

### Flujo resumido

1. **Entrada a través de APIM**: El **frontend** envía las preguntas del usuario a **Azure API Management (APIM)**.
2. **Caché Semántico**: APIM, mediante una política personalizada, comprueba si una pregunta semánticamente similar ya ha sido respondida.
    - **Cache Hit**: Si encuentra una respuesta válida en la caché de **Azure Managed Redis**, la devuelve inmediatamente, evitando costes y latencia.
    - **Cache Miss**: Si no, la petición continúa hacia el backend.
3. **Orquestación de IA**: El **backend (FastAPI)**, basado en un framework de agentes, recibe la pregunta.
4. **Consulta Segura**: El backend obtiene la identidad del usuario, consulta **Azure AI Search** con un **filtro de seguridad dinámico** y recupera solo los trozos de información permitidos.
5. **Generación y Trazabilidad**: **Azure AI Studio (AI Foundry)** genera la respuesta a partir del contexto seguro y el backend la enriquece con **enlaces directos a los documentos originales**.
6. **Almacenamiento en Caché y Respuesta**: La respuesta final se envía de vuelta a APIM, que la **almacena en la caché de Redis** para futuras consultas y la entrega al usuario en el frontend.
7. **(Proceso Asíncrono) Ingesta Automática**: Un **Webhook de Microsoft Graph** detecta cambios en SharePoint, activa una **Azure Function** que procesa y guarda los documentos y sus permisos en **Azure Data Lake**, listos para ser indexados por AI Search.

## ✨ Características Principales

* **⚡ Caché Semántico de Alto Rendimiento**: Utiliza **Azure API Management** y **Azure Managed Redis** para cachear respuestas a preguntas similares, reduciendo drásticamente la latencia y los costes de tokens de LLM.
* **Ingesta Continua desde SharePoint/Teams**: Sincronización automática de documentos sin intervención manual.
* **Seguridad a Nivel de Documento (Security Trimming)**: Las respuestas de la IA respetan 100% los permisos originales de los ficheros.
* **Motor de RAG con Agentes de IA**: Utiliza un backend sofisticado para un razonamiento y generación de respuestas más avanzados.
* **Trazabilidad Completa**: Cada respuesta incluye citas y enlaces directos a las fuentes originales.
* **Infraestructura como Código (IaC)**: Todo el entorno de Azure se define con **Bicep** para despliegues repetibles y seguros.
* **Automatización con `azd`**: Optimizado para la **Azure Developer CLI (`azd`)**, permitiendo aprovisionar y desplegar toda la solución con un solo comando (`azd up`).
* **Entorno de Desarrollo Local**: Incluye un `Makefile` para facilitar la instalación de dependencias y la ejecución local de los servicios.

## 📁 Estructura del Proyecto

* **`/infra`**: Contiene toda la definición de la infraestructura en Azure mediante ficheros Bicep, incluyendo los módulos para **APIM** y **Redis**.
* **`/ingestion-fn`**: El código de la Azure Function para la ingesta de datos desde SharePoint.
* **`/backend`**: La API de FastAPI con la lógica de agentes de IA para el RAG y el filtrado de seguridad.
* **`/frontend`**: La aplicación de interfaz de usuario construida con Gradio.
* **`azure.yaml`**: Fichero de configuración principal para la Azure Developer CLI (`azd`).

## 🛠️ Prerrequisitos

Antes de comenzar, asegúrate de tener instaladas las siguientes herramientas:
* [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
* [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
* [Python 3.11+](https://www.python.org/downloads/)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Make](https://community.chocolatey.org/packages/make) (para usuarios de Windows, se recomienda instalar vía Chocolatey)

## 🚀 Despliegue en Azure

### Paso 1: Clonar y Preparar el Entorno

```bash
git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DEL_REPOSITORIO>
```

### Paso 2: Iniciar Sesión en Azure
Asegúrate de estar autenticado en ambas CLIs:

```bash
az login
azd auth login
```

### Paso 3: Desplegar la Infraestructura (Primer Despliegue)
El primer despliegue aprovisionará los recursos iniciales, pero fallará intencionadamente en un paso que requiere una acción manual.

```bash
azd up
```
Espera a que el proceso falle. Esto es necesario para crear la identidad administrada que usaremos en el siguiente paso.

### Paso 4: Asignar Permisos de Administrador (Tarea Manual Única)
Un Administrador de Entra ID debe realizar esta acción una sola vez para permitir que nuestro script de despliegue pueda asignar permisos de la API de Graph.

Ve al Portal de Azure -> Managed Identities.

Busca la identidad llamada id-deployscript-arag-<hash>.

Copia su Client ID.

Ve a Microsoft Entra ID -> Roles and administrators.

Busca y selecciona el rol "Application Administrator".

Haz clic en Add assignments y busca la identidad por su Client ID para asignarle el rol.

### Paso 5: Despliegue Final
Ahora que la identidad tiene los permisos correctos, vuelve a ejecutar azd up. Esta vez, el proceso se completará con éxito.

```bash
azd up
```

Al finalizar, azd te mostrará las URLs de los servicios. Importante: Para interactuar con la aplicación, deberás usar la URL del endpoint de API Management, no la URL directa del backend.

## 💻 Desarrollo Local

Para ejecutar los servicios en tu máquina local:

### Crear y activar un entorno virtual de Python

```bash
python -m venv .venv
source .venv/bin/activate  # En Linux/macOS
.\.venv\Scripts\activate    # En Windows
```

### Instalar todas las dependencias

```bash
make install
```

### Ejecutar los servidores de desarrollo

```bash
make dev
```

El backend estará disponible en http://localhost:8000.
El frontend estará disponible en http://localhost:7860.

## 🗑️ Limpieza de Recursos

Para eliminar todos los recursos de Azure creados por este proyecto y evitar costes, ejecuta:

```bash
azd down --purge
```