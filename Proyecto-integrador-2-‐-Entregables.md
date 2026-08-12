<details>
<summary><strong>Entrega sprint 0 </strong></summary>

# Sección 1 - Generalidades del proyecto
## 1.1 Descripción del problema y su solución software

Muchas personas afirman efectos positivos de la IA generativa sobre su proceso de aprendizaje y pensamiento independiente, por eso nuestra solución es unificar 2 software que convierte imágenes de esquemáticos eléctricos en instrucciones paso a paso para armar circuitos en una protoboard física en una plataforma educativa que conecte la comprensión del circuito con su implementación física mediante la interacción humano-IA. El sistema unificado permitirá a estudiantes y profesores de electrónica subir una imagen de cualquier diagrama eléctrico, recibir instrucciones visuales detalladas paso a paso, ver en tiempo real cómo se va armando el circuito en una protoboard virtual, acceder a renders 3D que faciliten la comprensión espacial, colaborar en tiempo real, validar que sus montajes sean correctos antes de armar físicamente

---
 
## 1.2 Personas y roles del proyecto
 
| Nombre Completo | Correo Institucional | Foto | Rol | Responsabilidades |
|---|---|---|---|---|
| [Nombre Miembro 1] | correo1@eafit.edu.co | [Foto] | Líder Técnico / Arquitecto | Diseño de arquitectura, decisiones de tecnología, integración de módulos |
| [Nombre Miembro 2] | correo2@eafit.edu.co | [Foto] | Desarrollador Backend | Desarrollo de agentes, FastAPI, APIs REST, procesamiento de imágenes |
| Samuel Orozco Valencia | sorozcov@eafit.edu.co | [Foto] | Desarrollador Frontend | UI/UX, React, canvas interactivo, render 3D |
| [Nombre Miembro 4] | correo4@eafit.edu.co | [Foto] | QA / Validación | Pruebas de funcionalidad, casos de prueba, validación con usuarios |
| [Nombre Miembro 5] | correo5@eafit.edu.co | [Foto] | Product Owner | Requisitos, priorización, comunicación con stakeholders |
 
---

## 1.3 Público Objetivo y Contexto
 
### Público Objetivo
 
#### 1. Estudiantes de Ingeniería Electrónica
- **Perfil**: Estudiantes de pregrado en cursos de electrónica analógica y digital
- **Nivel de experiencia**: Novatos a intermedios
- **Dolor**: Dificultad para interpretar esquemáticos y entender la correspondencia entre plano teórico y montaje físico
- **Beneficio**: Aprendizaje guiado, visual y paso a paso
#### 2. Profesores de Electrónica
- **Perfil**: Docentes de cátedras de circuitos, electrónica y laboratorios
- **Nivel de experiencia**: Avanzado
- **Dolor**: Tiempo dedicado a explicar montajes repetitivamente; dificultad para estandarizar instrucciones
- **Beneficio**: Herramienta didáctica escalable, consistente y con evidencia de aprendizaje
#### 3. Profesionales y Técnicos
- **Perfil**: Ingenieros, técnicos de campo, makers y hobbyistas
- **Nivel de experiencia**: Intermedio a avanzado
- **Dolor**: Falta de documentación visual para prototipos rápidos
- **Beneficio**: Generación automática de documentación de montaje
### Contexto del Sistema
 
#### Sistemas que Interactúan
 
```
┌─────────────────────────────────────────────────────────────┐
│                   USUARIOS FINALES                           │
│  (Estudiantes, Profesores, Técnicos)                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
┌──────────────────┐        ┌──────────────────┐
│  APLICACIÓN WEB  │        │  NAVEGADOR WEB   │
│    Frontend      │◄──────►│  (Chrome, Safari,│
│   (React + Vite)│        │   Firefox, Edge) │
└────────┬─────────┘        └──────────────────┘
         │
         │ (HTTP/WebSocket)
         ▼
┌──────────────────────────────────────────┐
│          BACKEND (FastAPI)               │
│  ┌──────────────┐   ┌──────────────────┐ │
│  │ Extractor    │   │ Planner Agent    │ │
│  │ Agent        │   │ (LangGraph)      │ │
│  └──────┬───────┘   └────────┬─────────┘ │
└─────────┼────────────────────┼───────────┘
          │                    │
    ┌─────▼─────┐        ┌─────▼──────┐
    │ Gemini 2.0│        │ Librería   │
    │ Flash API │        │ de Comp.   │
    └───────────┘        └────────────┘
```
 
#### Hardware y Software Relacionados
 
| Sistema | Tipo | Descripción | Interacción |
|---|---|---|---|
| **Cámara/Teléfono** | Hardware | Dispositivo para capturar imagen del esquemático | Captura de entrada |
| **Protoboard física** | Hardware | Tablero de prototipado de circuitos | Referencia visual |
| **Gemini 2.0 Flash** | Software (IA) | Modelo multimodal para análisis de imágenes | Análisis de esquemáticos |
| **LangGraph** | Software | Framework de orquestación de agentes | Coordinación de agentes |
| **Konva.js** | Software | Librería de canvas para visualización interactiva | Render dinámico |
| **Base de datos** | Software | Almacenamiento de componentes, esquemáticos y sesiones | Persistencia |
 
---

### Interacción por Tipo de Usuario
 
#### A. Flujo del Estudiante
 
1. **Acceso**: Inicia sesión en la plataforma web
2. **Carga**: Sube una foto de un esquemático (asignado por profesor o autoexploración)
3. **Análisis**: Espera a que el sistema analice la imagen (2-5 segundos)
4. **Visualización**: Ve instrucciones paso a paso en la pantalla
5. **Seguimiento**: Arma el circuito siguiendo los pasos animados
6. **Validación**: Puede marcar como "completado" y ver retroalimentación
7. **Historial**: Guarda esquemáticos para revisar posteriormente
#### B. Flujo del Profesor
 
1. **Preparación**: Carga esquemáticos que desea usar en clase
2. **Configuración**: Define parámetros de la sesión (tiempo, dificultad, etc.)
3. **Asignación**: Comparte enlace de esquemáticos con estudiantes
4. **Monitoreo**: Ve en tiempo real el progreso de cada estudiante
5. **Intervención**: Puede enviar hints o correcciones si nota dificultades
6. **Evaluación**: Accede a reportes de desempeño y errores comunes
7. **Iteración**: Usa datos para mejorar futuras sesiones
#### C. Flujo del Técnico/Hobbyista
 
1. **Búsqueda**: Carga esquemático de un proyecto que quiere replicar
2. **Análisis**: Obtiene instrucciones automáticas para el montaje
3. **Documentación**: Descarga guía PDF con instrucciones para compartir
4. **Construcción**: Arma el circuito de manera independiente
5. **Referencia**: Usa la plataforma como documentación rápida

### Términos del Sistema
 
| Término | Definición | Relación con el Proyecto |
|---|---|---|
| **Extractor Agent** | Agente de IA especializado en analizar imágenes de esquemáticos y extraer información estructurada | Primera fase del pipeline: convierte imagen → netlist JSON |
| **Planner Agent** | Agente de IA que convierte la topología del circuito en instrucciones paso a paso y coordenadas físicas | Segunda fase del pipeline: convierte netlist → instrucciones ejecutables |
| **LangGraph** | Framework de orquestación que coordina múltiples agentes de IA en una secuencia | Tecnología base para coordinar los dos agentes |
| **Gemini 2.0 Flash** | Modelo multimodal de Google especializado en visión y análisis de imágenes | Motor de análisis de esquemáticos del Extractor Agent |
| **FastAPI** | Framework de desarrollo web moderno para APIs REST en Python | Backend del sistema |
| **React** | Librería JavaScript para construcción de interfaces de usuario interactivas | Frontend de la plataforma web |
| **Konva.js** | Librería para renderizado de gráficos 2D interactivos en canvas HTML | Tecnología del canvas interactivo |
| **Hints / Sugerencias** | Ayudas contextuales que el profesor o sistema pueden enviar durante el montaje | Mejora la experiencia de aprendizaje |
| **API REST** | Interfaz para comunicación entre frontend y backend usando protocolos HTTP estándares | Arquitectura de comunicación cliente-servidor |
| **WebSocket** | Protocolo de comunicación bidireccional en tiempo real | Para colaboración en vivo y monitoreo del profesor |
| **Base de Datos** | Sistema de almacenamiento persistente para usuarios, esquemáticos y sesiones | Infraestructura de datos |
| **MVP (Minimum Viable Product)** | Versión mínima del producto con funcionalidades esenciales | Alcance del Sprint 0, Unificación y análisis básico |