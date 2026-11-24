PROYECTO INTEGRADOR 2
DOCUMENTACIÓN SPRINT 3 – SHARED-REASONING

1. OBJETIVO DEL SPRINT 3

El objetivo del Sprint 3 fue concluir y pulir la implementación del producto Shared-Reasoning, integrando sus funcionalidades principales y preparando una versión funcional para su presentación y evaluación.

Shared-Reasoning es una aplicación educativa que utiliza inteligencia artificial para apoyar el aprendizaje de electrónica mediante el análisis de esquemas de circuitos, la generación de instrucciones y el acompañamiento durante su construcción.

2. PRODUCTO SOFTWARE – MVP

El producto Shared-Reasoning integra diferentes tecnologías para ofrecer una solución educativa basada en inteligencia artificial.

Tecnologías utilizadas:

Frontend: React, TypeScript y Vite.
Backend: Python y FastAPI.
Base de datos: Supabase con PostgreSQL.
Inteligencia artificial: Google Gemini.
Despliegue: Amazon Web Services (AWS), mediante EC2.
Control de versiones: Git y GitHub.

Funcionalidades implementadas:

- Autenticación de usuarios.
- Inicio de sesión.
- Recuperación de contraseña mediante correo electrónico.
- Solicitud de un código temporal de recuperación.
- Restablecimiento de contraseña mediante un código válido.
- Integración del frontend con el backend.
- Integración de servicios de inteligencia artificial para apoyar el análisis de circuitos electrónicos.

Repositorio del proyecto:
https://github.com/slafontd/Shared-Reasoning

Aplicación desplegada:
https://shared-reasoning.duckdns.org


3. CASO DE NEGOCIO – VERSIÓN FINAL

3.1. Sección 6. Viabilidad del proyecto

Análisis de viabilidad técnica

Shared-Reasoning utiliza tecnologías compatibles y ampliamente utilizadas para desarrollar aplicaciones web e integrar servicios de inteligencia artificial.

La arquitectura separa el frontend, el backend y la base de datos, permitiendo mantener y actualizar sus componentes de manera independiente.

El uso de React, FastAPI, PostgreSQL y Google Gemini permite desarrollar las funcionalidades principales de la solución. Además, el despliegue mediante Amazon EC2 permite que la aplicación esté disponible a través de internet.

Análisis de viabilidad operativa

La aplicación está dirigida a estudiantes que necesitan comprender y construir circuitos electrónicos.

Su propósito es complementar el aprendizaje mediante instrucciones, análisis de esquemas y asistencia proporcionada por inteligencia artificial.

La viabilidad operativa se relaciona con la facilidad de navegación, la comprensión de las instrucciones y la capacidad de los usuarios para completar las actividades propuestas.

Conclusión

El proyecto presenta viabilidad técnica y operativa, ya que cuenta con una arquitectura implementada, tecnologías disponibles y un despliegue en una nube pública.

Su utilidad educativa se fundamenta en la integración de inteligencia artificial y actividades prácticas relacionadas con la electrónica.

El análisis final debe complementarse con los costos de operación y el análisis costo-beneficio del proyecto.


4. RESULTADOS DE LAS PRUEBAS DE USABILIDAD

Objetivo

Evaluar si los usuarios pueden utilizar Shared-Reasoning, comprender sus funcionalidades principales y completar las actividades propuestas durante las pruebas.

Participantes

Se realizaron pruebas considerando tres perfiles de usuario:

- Usuario con experiencia avanzada.
- Usuario con conocimientos intermedios.
- Usuario principiante.

Actividades evaluadas

1. Ingresar a la aplicación.
2. Cargar o seleccionar un circuito electrónico.
3. Revisar el análisis generado por la aplicación.
4. Seguir las instrucciones para comprender la construcción del circuito.
5. Utilizar el asistente de inteligencia artificial cuando fuera necesario.

Resultados observados

Usuario avanzado:
Tiempo aproximado: menos de un minuto.
Completó la actividad sin necesitar el chatbot.

Usuario intermedio:
Tiempo aproximado: entre uno y dos minutos.
Completó la actividad y utilizó asistencia en algunos momentos.

Usuario principiante:
Tiempo aproximado: tres minutos.
Necesitó mayor orientación y realizó varias consultas al asistente.

En las pruebas descritas, los tres participantes completaron las actividades sin errores. Se observó que el nivel de experiencia influye en el tiempo requerido y en la necesidad de utilizar el asistente.

Conclusión

Los resultados sugieren que la aplicación permite completar las tareas evaluadas y que el asistente puede servir de apoyo a usuarios con menos experiencia.

Se recomienda continuar mejorando la claridad de las instrucciones técnicas para facilitar el uso de la aplicación por parte de principiantes.


5. PRUEBAS DE SOFTWARE

En este apartado se documentan los casos de prueba diseñados y ejecutados durante el Sprint 3, así como las pruebas automáticas del software.

Casos de prueba funcionales

Autenticación:
Verificar el registro y el inicio de sesión de los usuarios.

Recuperación de contraseña:
Verificar la solicitud de un código de recuperación por correo electrónico.

Restablecimiento de contraseña:
Verificar que el usuario pueda establecer una nueva contraseña utilizando un código válido.

Backend:
Verificar la validación de solicitudes, respuestas y manejo de errores.

Inteligencia artificial:
Verificar el envío de solicitudes y la recepción de respuestas del servicio de inteligencia artificial.

Análisis de circuitos:
Verificar la carga y el análisis de los esquemas electrónicos.




6. MANUAL DE USUARIO

El manual de usuario tiene como finalidad explicar cómo utilizar las funcionalidades principales de Shared-Reasoning mediante instrucciones claras y elementos gráficos.

Guía general de uso

Paso 1. Acceso a la aplicación

Ingresar a la aplicación mediante el siguiente enlace:
https://shared-reasoning.duckdns.org

Paso 2. Autenticación

Iniciar sesión utilizando las credenciales del usuario.

Paso 3. Recuperación de contraseña

Si el usuario no recuerda su contraseña, puede solicitar un código de recuperación a través del correo electrónico registrado.

Posteriormente, debe introducir el código recibido y establecer una nueva contraseña.

Paso 4. Uso de la aplicación

Acceder a las funcionalidades disponibles para trabajar con circuitos electrónicos.

Paso 5. Análisis del circuito

Cargar el esquema electrónico y consultar el análisis generado por la inteligencia artificial.

Paso 6. Orientación para la construcción

Revisar las instrucciones proporcionadas por la aplicación para apoyar la construcción del circuito.

Paso 7. Asistente de inteligencia artificial

Realizar consultas al asistente cuando se necesite aclarar algún paso o concepto relacionado con el circuito.

Evidencias por adjuntar:

<img width="886" height="537" alt="image" src="https://github.com/user-attachments/assets/0daa8915-01d8-4588-9312-c2c2f1086d02" />

<img width="1872" height="817" alt="image" src="https://github.com/user-attachments/assets/f1c29ad2-5a0d-422b-9ba8-b203894e94b6" />

- Imágenes de las funcionalidades principales.
- Video demostrativo, si está disponible.


7. DESPLIEGUE DE LA APLICACIÓN

Shared-Reasoning se encuentra desplegada en una instancia de Amazon EC2 y puede consultarse desde internet mediante el dominio configurado.

Información del despliegue:

Proveedor de nube: Amazon Web Services (AWS).
Servicio utilizado: Amazon EC2.
Backend: Python y FastAPI.
Frontend: React compilado mediante Vite.
Dominio: https://shared-reasoning.duckdns.org
Repositorio: https://github.com/slafontd/Shared-Reasoning

Proceso general de despliegue

1. Preparación del entorno de ejecución en la instancia EC2.
2. Obtención del código fuente desde GitHub.
3. Instalación de las dependencias del frontend y backend.
4. Construcción del frontend para generar los archivos de producción.
5. Ejecución del backend como servicio.
6. Configuración del acceso mediante el dominio.
7. Verificación de la disponibilidad de la aplicación desde internet.

Despliegue:

<img width="1907" height="848" alt="image" src="https://github.com/user-attachments/assets/69ee5c61-7a92-450f-aa17-8083f4549537" />


8. GESTIÓN DEL SPRINT Y EVIDENCIAS DE CEREMONIAS

Sprint Review:
Se hizo durante sustentación

Sprint Retrospective:
Registro de los aspectos positivos, dificultades encontradas y oportunidades de mejora.

Backlog: https://github.com/users/slafontd/projects/8

10. CONCLUSIÓN GENERAL DEL SPRINT 3

Durante el Sprint 3 se trabajó en la consolidación del producto Shared-Reasoning, con el propósito de contar con una versión funcional que integre sus principales componentes tecnológicos y funcionalidades educativas.

El proyecto cuenta con una arquitectura basada en React, FastAPI, Supabase y Google Gemini, además de un despliegue en AWS EC2 que permite acceder a la aplicación desde internet.

También se incorporó la funcionalidad de recuperación de contraseña mediante correo electrónico y se realizaron pruebas de usabilidad con participantes de diferentes niveles de experiencia.

Como resultado, se dispone de una base funcional para continuar mejorando la experiencia de usuario, la claridad de las instrucciones y la confiabilidad de las funcionalidades del sistema.
