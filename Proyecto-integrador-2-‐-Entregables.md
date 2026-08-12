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