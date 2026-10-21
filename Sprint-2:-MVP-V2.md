# Sprint 2 — Entregables de Paralelo

> **Estado del documento:** versión consolidada para la Wiki. Las cifras financieras son estimaciones académicas; los casos de prueba y el protocolo de usabilidad están documentados, pero no se marcan como ejecutados sin evidencia. Las historias indicadas como completadas corresponden a lo reportado por el equipo: **US15, US16 y US21**.

## 1. Caso de negocio V2

### Sección 4. Finanzas

#### 4.1 Presupuesto de preoperación

Paralelo fue recibido con un desarrollo previo. Por ello, el presupuesto de preoperación de este sprint se enfoca en el esfuerzo estimado para **revisar, integrar y unificar dos programas existentes**, realizar ajustes y validar el funcionamiento conjunto; no representa el costo histórico de desarrollar toda la aplicación desde cero.

Se propone una tarifa académica de referencia de **$25.000 COP por hora** y una dedicación estimada de 76 horas.

| Actividad de integración | Horas estimadas | Tarifa de referencia | Subtotal estimado |
|---|---:|---:|---:|
| Revisión de los dos programas existentes | 6 | $25.000/h | $150.000 |
| Análisis de compatibilidad y planificación de la integración | 8 | $25.000/h | $200.000 |
| Unificación del backend y componentes compartidos | 20 | $25.000/h | $500.000 |
| Integración del frontend y conexión entre componentes | 16 | $25.000/h | $400.000 |
| Configuración y ajustes de integración | 8 | $25.000/h | $200.000 |
| Pruebas de funcionamiento y corrección de errores | 12 | $25.000/h | $300.000 |
| Documentación y preparación de la entrega | 6 | $25.000/h | $150.000 |
| **TOTAL DE PREOPERACIÓN ESTIMADO** | **76** |  | **$1.900.000 COP** |

**Supuestos y alcance:** las horas son una distribución de referencia para cuantificar el esfuerzo de integración. No son un registro de horas efectivamente trabajadas ni representan necesariamente pagos realizados. La tarifa se usa como supuesto académico y debe identificarse como tal. El valor no incluye el costo histórico del desarrollo previo de los programas ni desembolsos que no hayan sido confirmados.

#### 4.2 Presupuesto de operación — costos fijos

El repositorio describe una arquitectura con frontend React, backend FastAPI, PostgreSQL mediante Supabase, almacenamiento y proveedores de modelos de inteligencia artificial. No se dispone de información confirmada sobre despliegue productivo, planes contratados o pagos actuales. Por esta razón, se presenta un **escenario de operación académica de bajo costo**, suponiendo desarrollo y demostración local y uso de planes gratuitos cuando estén disponibles.

| Rubro | Supuesto del escenario | Costo mensual estimado |
|---|---|---:|
| Hosting del frontend y backend | Ejecución local para desarrollo/demostración | $0 |
| Base de datos | Plan gratuito de Supabase, dentro de sus límites | $0 |
| Almacenamiento de archivos | Uso dentro de las cuotas gratuitas disponibles | $0 |
| Dominio propio | No se incluye en el escenario | $0 |
| Monitoreo y copias de seguridad pagadas | No se incluyen servicios pagos en este escenario | $0 |
| **TOTAL MENSUAL FIJO DEL ESCENARIO** | **Solo si se cumplen los supuestos** | **$0 COP** |

Este total **no confirma que la operación real sea gratuita**. Si el equipo contrata alojamiento, dominio, almacenamiento, base de datos u otros servicios pagos, esos costos deben agregarse. El trabajo de mantenimiento puede representar un costo económico de tiempo, aunque no implique un desembolso monetario.

#### 4.3 Presupuesto de operación — costos variables

Los costos variables dependen principalmente del proveedor y modelo de IA seleccionado, el número de imágenes procesadas, las solicitudes de planificación y los mensajes enviados al chat. El repositorio contempla distintos proveedores y la posibilidad de utilizar modelos locales; no se cuenta con un volumen de consumo medido ni con un proveedor de pago confirmado.

| Rubro variable | Forma de cálculo |
|---|---|
| Análisis de esquemáticos con IA | Número de solicitudes × tarifa del modelo de visión |
| Planificación de montaje con IA | Número de solicitudes × tarifa del modelo de razonamiento |
| Consultas de chat | Número de mensajes × tarifa del modelo utilizado |
| Almacenamiento adicional | Consumo que exceda la cuota gratuita × tarifa del proveedor |

**Fórmula general:**

`Costo variable mensual = costo de análisis de imágenes + costo de planificación + costo de chat + costo de almacenamiento adicional`

No se asigna una cifra mensual definitiva a los costos variables porque faltan el modelo/proveedor seleccionado, las tarifas aplicables y el consumo esperado. Si se usa un modelo local o un nivel gratuito de API, el costo monetario podría ser de $0 dentro de sus límites; eso no debe confundirse con una garantía de gratuidad ni con el costo del equipo y del trabajo realizado.

#### 4.4 Resumen financiero

| Concepto | Valor |
|---|---:|
| Preoperación estimada para integración | $1.900.000 COP |
| Costos fijos mensuales del escenario local/gratuito | $0 COP, sujeto a supuestos |
| Costos variables mensuales | Pendientes de proveedor y consumo |
| **Costo mensual total** | **No determinado; depende del escenario real** |

**Limitación financiera:** este presupuesto es una estimación académica de referencia, no una declaración de gastos reales. Antes de establecer un presupuesto definitivo deben verificarse las horas del equipo, los servicios efectivamente contratados, el método de despliegue, las cuotas disponibles y el consumo de modelos de IA.

### Sección 5. Riesgos

#### 5.1 Inventario de riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Interpretación incorrecta del esquemático | El procesamiento de imágenes puede identificar componentes o conexiones incorrectos. |
| R2 | Plan de montaje inválido | La distribución propuesta puede incumplir restricciones eléctricas o físicas. |
| R3 | Indisponibilidad de servicios de IA | Una interrupción del proveedor puede impedir el análisis o la generación de instrucciones. |
| R4 | Consumo excesivo de recursos | Consultas, reintentos o imágenes pueden incrementar los costos. |
| R5 | Pérdida o exposición de información | Sesiones, archivos o credenciales pueden verse afectados por problemas de seguridad o disponibilidad. |
| R6 | Fallos de autenticación o autorización | Una configuración incorrecta puede permitir accesos no autorizados. |
| R7 | Modificaciones incorrectas mediante IA | El sistema puede interpretar incorrectamente una solicitud de cambio. |
| R8 | Dificultades de usabilidad | Los usuarios pueden no comprender instrucciones o mensajes de validación. |
| R9 | Cobertura insuficiente de pruebas | Los defectos pueden pasar inadvertidos si las funciones críticas no tienen pruebas adecuadas. |
| R10 | Dependencia de servicios externos | Cambios de tarifas, límites o interfaces pueden afectar el funcionamiento. |
| R11 | Problemas de integración entre los programas | Diferencias de estructura, dependencias o contratos de datos pueden generar incompatibilidades. |

#### 5.2 Matriz de probabilidad e impacto

Los valores siguientes son una propuesta preliminar para la entrega académica. La probabilidad y el impacto deben revisarse con el equipo y ajustarse con evidencia del proyecto. Los niveles se interpretan con la matriz institucional del Sprint 2.

| Código | Riesgo | Probabilidad propuesta | Impacto propuesto | Nivel resultante |
|---|---|---|---|---|
| R1 | Interpretación incorrecta del esquemático | Posible | Crítico | Moderado |
| R2 | Plan de montaje inválido | Posible | Crítico | Moderado |
| R3 | Indisponibilidad de servicios de IA | Poco probable | Moderado | Bajo |
| R4 | Consumo excesivo de recursos | Posible | Moderado | Moderado |
| R5 | Pérdida o exposición de información | Poco probable | Catastrófico | Alto |
| R6 | Fallos de autenticación o autorización | Poco probable | Crítico | Moderado |
| R7 | Modificaciones incorrectas mediante IA | Posible | Moderado | Moderado |
| R8 | Dificultades de usabilidad | Muy probable | Moderado | Moderado |
| R9 | Cobertura insuficiente de pruebas | Muy probable | Crítico | Moderado |
| R10 | Dependencia de servicios externos | Posible | Moderado | Moderado |
| R11 | Problemas de integración entre programas | Posible | Crítico | Moderado |

##### Matriz institucional

| Probabilidad ↓ / Impacto → | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Bajo | Moderado | Alto | Extremo | Extremo |
| **Muy probable** | Mínimo | Bajo | Moderado | Moderado | Extremo |
| **Posible** | Mínimo | Bajo | Moderado | Moderado | Alto |
| **Poco probable** | Mínimo | Bajo | Bajo | Moderado | Alto |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado | Alto |

La clasificación de los riesgos es una estimación inicial, no el resultado de mediciones históricas. Se debe revisar periódicamente y después de cambios importantes en la integración.

#### 5.3 Matriz RACI

R = Responsable; A = Aprobador/responsable último; C = Consultado; I = Informado. Los roles son propuestos y deben confirmarse con la organización real del equipo.

| Actividad de gestión de riesgos | Product Owner | Scrum Master | Tech Lead | Equipo de desarrollo |
|---|---|---|---|---|
| Identificar riesgos | A | R | C | C |
| Analizar probabilidad e impacto | A | C | R | C |
| Aprobar mitigaciones | A | C | R | C |
| Implementar controles técnicos | I | I | A | R |
| Revisar resultados de pruebas | C | I | A | R |
| Actualizar el inventario de riesgos | A | R | C | C |

#### 5.4 Estrategias de mitigación

| Código | Estrategia | Responsable sugerido |
|---|---|---|
| R1 | Probar esquemáticos de referencia, entradas ambiguas e imágenes inválidas. | Tech Lead / desarrollo |
| R2 | Validar conexiones, posiciones y restricciones antes de aceptar el plan. | Equipo de desarrollo |
| R3 | Gestionar errores, tiempos de espera y respuestas no disponibles. | Tech Lead |
| R4 | Controlar límites de solicitudes, reintentos y consumo por operación. | Backend |
| R5 | Verificar permisos, copias de seguridad y protección de credenciales. | Responsable técnico |
| R6 | Probar autenticación, autorización y acceso a recursos. | Backend |
| R7 | Verificar que los cambios solicitados se reflejen en circuito e instrucciones. | Equipo de desarrollo |
| R8 | Ejecutar pruebas de usabilidad con usuarios representativos. | Product Owner / UX |
| R9 | Mantener casos de prueba por cada historia entregada y registrar su ejecución. | Equipo de desarrollo |
| R10 | Documentar proveedores, tarifas, límites y alternativas. | Tech Lead |
| R11 | Verificar contratos de datos, dependencias, configuración y flujos de extremo a extremo entre los programas integrados. | Tech Lead / desarrollo |

Las mitigaciones son propuestas hasta que exista evidencia de implementación.

---

## 2. Estrategia y casos de pruebas automáticas

### 2.1 Estrategia de pruebas

En el Sprint 2 se limita el alcance documentado a las historias que el equipo reportó como completadas: **US15 Consultar ejercicios, US16 Actualizar ejercicio y US21 Recibir orientación sobre el montaje**. Se definen al menos dos escenarios por historia: un camino esperado y un camino alternativo. Los casos descritos son la especificación para automatizar; no se consideran ejecutados ni aprobados hasta que se implementen y corran en el entorno de pruebas.

| Funcionalidad | Tipo de prueba sugerido | Justificación |
|---|---|---|
| US15 — Consultar ejercicios | Integración y E2E | Comprobar que la interfaz recupera y muestra ejercicios disponibles, y maneja correctamente una lista vacía o ausencia de resultados. |
| US16 — Actualizar ejercicio | Unitarias, integración y E2E | Verificar persistencia de cambios válidos y manejo de datos inválidos o de un ejercicio no disponible/no autorizado. |
| US21 — Recibir orientación sobre el montaje | Integración y escenarios | Comprobar que la orientación utiliza el contexto del montaje y que una consulta sin contexto suficiente produce un manejo controlado. |

Para las funciones que dependen de modelos de IA, conviene usar respuestas simuladas en pruebas automatizadas repetibles y realizar verificaciones con el proveedor real de manera controlada. Las pruebas deben adaptarse a los criterios de aceptación y al comportamiento existente del MVP.

### 2.2 Casos de prueba

#### US15 — Consultar ejercicios

| ID | Escenario | Precondiciones | Pasos | Resultado esperado | Tipo | Estado |
|---|---|---|---|---|---|---|
| TC-US15-01 | Consultar ejercicios disponibles | Hay ejercicios de prueba disponibles y el usuario tiene acceso. | 1. Abrir la sección de ejercicios. 2. Solicitar o cargar el listado. | La aplicación muestra los ejercicios disponibles con la información definida por la interfaz, sin duplicados inesperados ni error. | Camino feliz | Pendiente |
| TC-US15-02 | Consultar cuando no hay ejercicios disponibles | El usuario tiene acceso, pero el conjunto de prueba no contiene ejercicios. | 1. Abrir la sección de ejercicios. 2. Cargar el listado vacío. | La aplicación presenta un estado vacío comprensible y no falla ni muestra datos ficticios. | Camino alternativo | Pendiente |

#### US16 — Actualizar ejercicio

| ID | Escenario | Precondiciones | Pasos | Resultado esperado | Tipo | Estado |
|---|---|---|---|---|---|---|
| TC-US16-01 | Actualizar un ejercicio con datos válidos | Existe un ejercicio editable y el usuario tiene permiso. | 1. Abrir el ejercicio. 2. Modificar uno o más campos permitidos. 3. Guardar. 4. Volver a consultar el ejercicio. | Los cambios válidos se guardan y se muestran al consultar de nuevo el ejercicio. | Camino feliz | Pendiente |
| TC-US16-02 | Intentar actualizar con datos inválidos o ejercicio no disponible | Se prepara un dato inválido según las reglas del formulario o un identificador inexistente/no autorizado. | 1. Abrir la edición. 2. Introducir el dato inválido o usar el registro no disponible. 3. Intentar guardar. | El sistema rechaza la actualización o informa que el registro no está disponible, conserva la integridad de los datos y no comunica éxito falsamente. | Camino alternativo | Pendiente |

> Ajustar TC-US16-02 al comportamiento realmente implementado: si la aplicación no tiene validaciones específicas para ciertos campos, documentar solo las reglas que sí existan.

#### US21 — Recibir orientación sobre el montaje

| ID | Escenario | Precondiciones | Pasos | Resultado esperado | Tipo | Estado |
|---|---|---|---|---|---|---|
| TC-US21-01 | Solicitar orientación con contexto suficiente | Hay un circuito, esquema o guía de montaje cargada; el servicio de orientación está disponible o se usa una respuesta simulada. | 1. Abrir la función de orientación/chat. 2. Formular una pregunta concreta sobre un paso o conexión del montaje. 3. Enviar la consulta. | La aplicación devuelve orientación relacionada con el contexto disponible y presenta la respuesta sin errores inesperados. | Camino feliz | Pendiente |
| TC-US21-02 | Solicitar orientación sin contexto suficiente o ante un error controlado | No hay montaje cargado o se configura una respuesta simulada de error/insuficiencia de contexto. | 1. Abrir la función de orientación. 2. Enviar una pregunta sin contexto suficiente o activar el escenario de error. | El sistema solicita información adicional o informa la limitación de forma controlada; no presenta una respuesta como validada si no tiene contexto suficiente. | Camino alternativo | Pendiente |

### 2.3 Registro de ejecución

| Caso | Estado | Resultado obtenido | Evidencia |
|---|---|---|---|
| TC-US15-01 | Pendiente de ejecución | No registrado | Agregar enlace a ejecución/log |
| TC-US15-02 | Pendiente de ejecución | No registrado | Agregar enlace a ejecución/log |
| TC-US16-01 | Pendiente de ejecución | No registrado | Agregar enlace a ejecución/log |
| TC-US16-02 | Pendiente de ejecución | No registrado | Agregar enlace a ejecución/log |
| TC-US21-01 | Pendiente de ejecución | No registrado | Agregar enlace a ejecución/log |
| TC-US21-02 | Pendiente de ejecución | No registrado | Agregar enlace a ejecución/log |

**Criterio de cierre:** un caso solo se marca como aprobado cuando se automatiza o ejecuta según la estrategia acordada, pasa en el entorno definido y cuenta con evidencia. No se deben registrar pruebas como aprobadas solo por haberlas documentado.

---

## 3. Protocolo de pruebas de usabilidad

### 3.1 Objetivo

Planear una evaluación con usuarios para identificar si pueden comprender la interfaz de Paralelo, obtener instrucciones a partir de un esquemático, localizar componentes y conexiones, y utilizar la orientación conversacional. Este protocolo se prepara en el Sprint 2 y se propone ejecutar en el Sprint 3.

### 3.2 Tareas y criterios de éxito

| ID | Tarea del participante | Criterio de éxito |
|---|---|---|
| T1 | Analizar un esquemático de referencia para obtener una guía de montaje. | Obtiene la guía e identifica los componentes principales. |
| T2 | Consultar las instrucciones y localizar componentes y conexiones. | Identifica los elementos y explica el siguiente paso sin ayuda del moderador. |
| T3 | Formular una pregunta sobre un componente o conexión en el chat. | Obtiene una respuesta pertinente y explica cómo utilizarla. |
| T4 | Solicitar una modificación de conexión o posición. | Verifica que la respuesta y las instrucciones reflejen el cambio solicitado. Si la función no está disponible en la versión evaluada, se registra como no evaluable. |
| T5 | Interpretar un mensaje de validación en un escenario controlado. | Identifica el problema y una acción correctiva posible. Si no se puede reproducir el escenario, se registra como no evaluable. |

### 3.3 Hipótesis y preguntas de investigación

| Código | Hipótesis | Pregunta de investigación | Criterio de evaluación |
|---|---|---|---|
| H1 | Los usuarios podrán obtener una guía a partir de un esquemático. | ¿Puede el usuario completar el análisis del esquemático? | Tasa de éxito y tiempo de tarea. |
| H2 | Las instrucciones facilitarán la comprensión del montaje. | ¿Puede el usuario comprender los pasos y localizar los componentes? | Éxito sin ayuda y errores observados. |
| H3 | Los mensajes de validación ayudarán a reconocer problemas. | ¿Puede el usuario explicar el problema informado? | Interpretación correcta del mensaje. |
| H4 | El chat facilitará resolver dudas sobre el montaje. | ¿Puede el usuario completar una consulta sobre el circuito? | Éxito, errores y solicitudes de ayuda. |
| H5 | La interfaz será comprensible para personas con distintos niveles de experiencia. | ¿Cómo valoran los usuarios la claridad de las instrucciones? | Encuesta de claridad y satisfacción. |

### 3.4 Participantes

Se propone reclutar entre **5 y 8 participantes** con niveles de experiencia variados: principiantes, intermedios y personas con experiencia en electrónica. El tamaño es una propuesta de prueba formativa, no una muestra estadística. Antes de la ejecución se deben confirmar participantes, fechas, consentimiento y disponibilidad del entorno.

### 3.5 Procedimiento

1. Preparar el entorno, los esquemáticos y los escenarios de prueba.
2. Explicar el objetivo de la sesión, indicar que se evalúa la aplicación y solicitar consentimiento.
3. Registrar de forma no identificable el nivel de experiencia del participante.
4. Presentar las tareas sin revelar la solución; pedir al participante que verbalice lo que intenta hacer.
5. Registrar tiempo, finalización, errores, solicitudes de ayuda y observaciones.
6. Aplicar la encuesta posterior.
7. Consolidar resultados, identificar patrones y priorizar mejoras.

La ejecución corresponde al Sprint 3. En este documento se presenta el protocolo planeado; **no se afirma que las sesiones ya se hayan realizado**.

### 3.6 Métricas

| Métrica | Método de cálculo o registro |
|---|---|
| Tasa de éxito | Tareas completadas correctamente / tareas intentadas × 100 |
| Tiempo de tarea | Tiempo desde el inicio hasta la finalización de cada tarea |
| Errores | Cantidad y tipo de errores observados |
| Solicitudes de ayuda | Intervenciones solicitadas al moderador |
| Satisfacción | Valoración del participante en escala de 1 a 5 |
| Comprensión percibida | Valoración de claridad de instrucciones y mensajes |

Como objetivos iniciales de evaluación se propone lograr al menos 80 % de éxito en las tareas evaluables y una satisfacción media de 4/5. Son metas de referencia que deben confirmarse antes de la prueba; no son resultados obtenidos.

### 3.7 Encuesta posterior

Escala de 1 a 5, donde 1 significa “muy difícil/muy baja” y 5 “muy fácil/muy alta”.

1. ¿Qué tan fácil fue obtener instrucciones a partir del esquemático?
2. ¿Qué tan claras fueron las instrucciones de montaje?
3. ¿Qué tan fácil fue localizar los componentes y sus conexiones?
4. ¿Qué tan fácil fue utilizar el chat para resolver una duda?
5. ¿Qué tan comprensibles fueron los mensajes de validación?
6. ¿Qué parte de la aplicación generó mayor confusión?
7. ¿Qué cambiaría para facilitar el uso de Paralelo?

### 3.8 Pendientes antes de ejecutar

- Confirmar los participantes y sus perfiles.
- Definir fechas, duración y entorno de prueba.
- Preparar esquemáticos y escenarios reproducibles.
- Confirmar qué tareas están disponibles en la versión del MVP evaluada.
- Establecer criterios de éxito antes de iniciar las sesiones.
- Preparar el formato de registro y la encuesta.
- Definir cómo se almacenarán y protegerán las respuestas.

---

## 4. Desarrollo del MVP V2

### 4.1 Historias de usuario completadas en el Sprint 2

Según lo reportado por el equipo, las historias completadas para este sprint son:

| Historia | Nombre | Estado reportado |
|---|---|---|
| US15 | Consultar ejercicios | Completada |
| US16 | Actualizar ejercicio | Completada |
| US21 | Recibir orientación sobre el montaje | Completada |

El estado “completada” corresponde al reporte del equipo y debe respaldarse con la evidencia de la herramienta de gestión, commits, pull requests o demostración. No implica que las pruebas automatizadas estén ejecutadas.

### 4.2 Evidencias del desarrollo

Agregar los enlaces reales disponibles antes de entregar:

- Repositorio: https://github.com/slafontd/Shared-Reasoning
- Commits relevantes: [agregar enlaces a los commits del Sprint 2].
- Pull requests relacionados con US15, US16 y US21: [agregar enlaces si existen].
- Capturas de pantalla o video de demostración: [agregar ubicación de las evidencias].
- Tablero/backlog del Sprint 2: [agregar enlace o captura].
- Evidencia de planificación, revisión y retrospectiva: [agregar actas, capturas o notas de las ceremonias realizadas].

No se deben dejar enlaces de evidencia inventados. Si no existe una evidencia, indicarlo como pendiente o adjuntar una captura real.

### 4.3 Estado de pruebas

La estrategia documenta seis casos asociados a US15, US16 y US21. En esta versión se encuentran **pendientes de ejecución**. Cuando se ejecuten, registrar para cada caso el resultado real, fecha, entorno, responsable y enlace a la evidencia.

### 4.4 Deuda técnica y pendientes

- Ejecutar y automatizar los seis casos de prueba definidos para US15, US16 y US21.
- Ajustar los casos de prueba a los criterios de aceptación y comportamiento real de la versión integrada.
- Ejecutar el protocolo de usabilidad en el Sprint 3 y documentar resultados.
- Confirmar costos reales o planes de infraestructura antes de convertir el presupuesto ilustrativo en presupuesto definitivo.
- Revisar la matriz de riesgos con el equipo y registrar responsables reales.
- Completar las evidencias de commits, pull requests, tablero y ceremonias.
- Registrar las funcionalidades no terminadas y tareas trasladadas al siguiente sprint, si aplica.

---

## 5. Checklist de entrega del Sprint 2

- [ ] Caso de negocio V2: finanzas y riesgos incluidos.
- [ ] Presupuesto de preoperación identificado como estimación del esfuerzo de integración.
- [ ] Costos operativos descritos como escenario sujeto a supuestos, no como gasto real confirmado.
- [ ] Matriz de probabilidad e impacto y matriz RACI revisadas por el equipo.
- [ ] Estrategia de pruebas y dos escenarios por cada historia completada documentados.
- [ ] Estado de ejecución de pruebas actualizado con resultados reales cuando estén disponibles.
- [ ] Protocolo de usabilidad preparado para ejecución en Sprint 3.
- [ ] Evidencias reales de desarrollo y ceremonias agregadas.
- [ ] Historias completadas y pendientes alineadas con el backlog del sprint.
---