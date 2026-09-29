<details>
<summary><strong>Entrega sprint 1 </strong></summary>

# Sección 1 - Descripción del negocio
## 1.1 Descripción

Plataforma orientada a facilitar y estudiar la interacción de estudiantes con inteligencia artificial durante procesos de aprendizaje, razonamiento y resolución de problemas, con un enfoque en la electrónica. Permite al usuario interactuar con un sistema a través del aprendizaje de la electrónica, mediante análisis de circuitos y uso de IA como herramienta de apoyo. También, busca recopilar datos sobre el uso del sistema.

---
 
## 1.2 Misión y Visión.
 
Misión: Facilitar el uso de IA como herramienta de apoyo, mientras se generan datos que permitan estudiar estas interacciones.

Visión: Usar la plataforma como recurso para el aprendizaje, así como dotar un entorno controlado para estudiar la forma en que los estudiantes se desenvuelven con sistemas inteligentes en un contexto educativo.

---

# Sección 2 - Análisis del mercado
## 2.1 Investigación de mercado

El mercado de la plataforma converge en 3 áreas:
- Inteligencia artificial generativa.
- Educación.
- Paradigma de interación Humano - IA.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/26b5f735-6ebd-4c6f-b3d8-15e2261d47ae" />


## 2.2 Análisis de la competencia
- Tinkercad circuits: esta aplicación ofrece circuitos virtuales, Arduino, simulaciones, tutoriales. El precio de está es gratis. La principal diferencia con nosotros es que no parte necesariamente de un esquemático para generar automáticamente un montaje físico guiado.

-CircuitLab: es un editor de simulación de circuitos. El precio de la app está desde US$24/año Micro licencias académicas disponibles. Se diferencia de nosotros en que ellos tienen un enfoque más fuerte en esquemas/simulación no en guía educativa de montaje físico generada por IA.

-Multisin Live: Ofrece esquemáticos y simulación SPICE online. El precio es gratis. Se diferencia a nosotros por que esta orientado principalmente a simulación, no a transformar automáticamente un esquema en una guía de protoboard mediante interacción Humano-IA.

---

# Sección 3 - User story mapping y Backlog del producto

## 3.1 Story mapping
<img width="1497" height="545" alt="image" src="https://github.com/user-attachments/assets/fbce7a35-883f-4764-a7b6-8829e85cb9b3" />


## 3.2 Backlog
Link del backlog: https://github.com/users/slafontd/projects/8/views/1?layout=board

## 3.3 Sprint 1 planning
Las historias de usuario ya están en el backlog con todo lo pedido en la entrega como los detalles de las historias de usuario con sus respectivos criterios de aceptación

# Diseño de arquitectura

## 4.1 Alcance
El MVP cubre el flujo completo de una plataforma educativa asistida por IA: acceso diferenciado para estudiantes y profesores/admin desde una interfaz web (React, Vite, TypeScript), gestión de cursos y progreso, un canvas interactivo (Konva) para visualizar esquemas, un backend en FastAPI que centraliza autenticación, lógica de dominio y procesamiento, y una capa de IA (LangChain/LangGraph) que ofrece tutoría personalizada mediante RAG sobre contenido embebido en PostgreSQL.
No incluye, en esta primera versión, módulos externos a lo representado en el diagrama (pagos, apps móviles nativas u otras integraciones fuera de Google GenAI/OpenAI).


## 4.2 Dimensiones del sistema y Requisitos no funcionales
Usuarios: dos roles principales, Estudiante y Profesor/Admin, con permisos diferenciados gestionados por Auth & Roles.
Tiempos esperados: respuestas de API REST en el orden de cientos de milisegundos; las peticiones que involucran IA (Tutor IA, RAG, modelos multimodales) pueden tomar más tiempo por depender de servicios externos (Google GenAI/OpenAI).
Carga: el sistema debe soportar múltiples sesiones concurrentes de estudiantes trabajando sobre cursos y canvas al mismo tiempo, con picos en horarios de clase.
Seguridad: autenticación basada en JWT y Supabase Auth; validación de roles antes de acceder a la lógica de dominio.
Escalabilidad: arquitectura contenedorizada (Docker/Compose) que permite escalar de forma independiente el frontend, el backend+IA y la base de datos.
Usabilidad: interfaz educativa unificada (cursos, progreso, chat) más un canvas visual para esquemas.
Disponibilidad/Observabilidad: contenedor dedicado de logs y monitoreo para trazabilidad del sistema


## 4.3 Modelado del dominio
Entidades principales del negocio: Usuario (con rol Estudiante o Profesor/Admin), Curso, Progreso (asociado a Usuario y Curso), Esquema (representación visual gestionada por el Canvas Konva), Tarea (generada en el módulo de Procesamiento), Sesión de Chat/Tutoría IA (interacción entre Usuario y Tutor IA), y Documento/Embedding (contenido indexado vía pgvector para el RAG).
Relaciones clave: un Usuario tiene un rol y accede a varios Cursos; cada Curso agrupa Progreso y Esquemas; el Tutor IA consume el histórico de Progreso y los Embeddings relacionados al Curso para dar feedback contextualizado.

## 4.4 Descripción de los componentes
Frontend (React, Vite, TS): Interfaz educativa (cursos, progreso, chat) y Canvas Konva (React-Konva) para esquemas.
Backend (Python, FastAPI): API Gateway REST (routers/Pydantic) → Auth & Roles (JWT, Supabase Auth) → Dominio educativo (usuarios, cursos, progreso) → Procesamiento (esquemas, render, tareas).
Capa de IA (LangChain, LangGraph): Orquestador LangGraph (agentes, estado, tools) → Tutor IA (orientación y feedback); en paralelo, RAG & Embeddings (pgvector, chunking) → Modelos multimodales (Google GenAI/OpenAI).
Capa de Datos (PostgreSQL, Supabase): SQLAlchemy ORM (modelos, Alembic) → PostgreSQL (usuarios, progreso) y Supabase (storage, auth).
Despliegue (Docker/Compose): contenedor de Frontend, contenedor de API+IA, contenedor de PostgreSQL y contenedor de Logs & Monitoreo.


## 4.5 Diagrama de componentes del sistema

<img width="833" height="751" alt="image" src="https://github.com/user-attachments/assets/12972998-31f7-409a-97db-fcfd881a9170" />


se optó por una arquitectura en capas con procesamiento en paralelo desde el backend hacia IA y Datos, evitando que las consultas de dominio dependan directamente de la disponibilidad de los modelos de IA.
La conexión cruzada vía pgvector entre RAG y PostgreSQL permite reutilizar la misma base de datos relacional para búsquedas vectoriales, reduciendo la complejidad operativa (no se requiere una base de datos vectorial separada).
La contenedorización (Frontend, API+IA, PostgreSQL, Logs) responde al requisito no funcional de escalabilidad y disponibilidad, permitiendo reiniciar o escalar cada pieza sin afectar a las demás.




Evidencias de reuniones: https://drive.google.com/drive/folders/1S8vFvi_wfydEsojPVhImXIMYrPHnCMHJ?usp=sharing

