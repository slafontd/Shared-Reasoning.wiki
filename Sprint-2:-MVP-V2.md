# Sprint 2 — Entregables

## 1. Caso de negocio V2

### Sección 4. Finanzas

#### 4.1 Presupuesto de preoperación

**Nota:** los valores siguientes son estimaciones académicas preliminares en pesos colombianos (COP), no cotizaciones ni gastos reales verificados. Deben ajustarse según los recursos efectivamente utilizados por el equipo.

| Rubro | Unidad | Costo unitario estimado | Cantidad | Subtotal |
|---|---|---:|---:|---:|
| Personal de desarrollo | Hora de trabajo | $25.000 | 160 | $4.000.000 |
| Equipos | Uso de equipos | $300.000 | 1 | $300.000 |
| Licencias y activos digitales | Provisión inicial | $150.000 | 1 | $150.000 |
| Transporte | Desplazamiento | $25.000 | 4 | $100.000 |
| Registro de propiedad intelectual | Trámite no presupuestado en esta etapa | $0 | 1 | $0 |
| Publicidad | Actividad inicial | $100.000 | 1 | $100.000 |
| **TOTAL** |  |  |  | **$4.650.000** |

**Supuestos:** se valoran 160 horas acumuladas de trabajo a $25.000 por hora; equipos y servicios digitales se estiman como provisiones; transporte contempla cuatro desplazamientos; el registro de propiedad intelectual se deja en cero únicamente porque no se ha presupuestado un trámite pagado; publicidad corresponde a una actividad inicial de divulgación. Estos supuestos deben validarse antes de considerarse cifras definitivas.

#### 4.2 Presupuesto de operación — costos fijos

| Rubro | Descripción | Valor mensual estimado |
|---|---|---:|
| Alojamiento de la aplicación | Provisión para hosting | $80.000 |
| Base de datos y backend | Provisión para servicios de datos | $100.000 |
| Dominio | Provisión mensual | $5.000 |
| Mantenimiento técnico | 10 horas a $25.000 por hora | $250.000 |
| Copias de seguridad y monitoreo | Provisión para servicios de soporte | $30.000 |
| **TOTAL MENSUAL FIJO** |  | **$465.000** |

Los valores son ilustrativos y deben verificarse contra los servicios y planes que realmente utiliza el proyecto. El mantenimiento representa una valoración del esfuerzo técnico, no necesariamente un pago efectivo.

#### 4.3 Presupuesto de operación — costos variables

| Rubro | Unidad | Valor unitario estimado |
|---|---|---:|
| Consultas a modelos de IA | Consulta | $500 |
| Procesamiento adicional de imágenes | Imagen | $200 |
| Almacenamiento adicional | GB-mes | $500 |

Los valores son supuestos académicos, no tarifas verificadas de proveedores.

**Fórmula de cálculo:**

`Costo variable mensual = (consultas × costo por consulta) + (imágenes × costo por imagen) + (GB-mes × costo por GB-mes)`

Escenario ilustrativo: 100 consultas × $500 = $50.000; 50 imágenes × $200 = $10.000; 10 GB-mes × $500 = $5.000. Total variable ilustrativo: **$65.000 COP al mes**.

| Concepto | Valor estimado |
|---|---:|
| Preoperación | $4.650.000 |
| Costos fijos mensuales | $465.000 |
| Costos variables del escenario ilustrativo | $65.000 |
| **Costo operativo mensual del escenario ilustrativo** | **$530.000** |

Este escenario no representa consumo real ni una proyección financiera validada. La viabilidad económica queda pendiente hasta confirmar las horas de desarrollo, proveedores, tarifas, volumen de uso y modelo de financiación.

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

#### 5.2 Matriz de probabilidad e impacto

La siguiente clasificación es una propuesta preliminar para el proyecto Paralelo. La probabilidad y el impacto deben validarse con el equipo. Los niveles resultantes se asignan usando la matriz de probabilidad e impacto de la guía institucional del Sprint 2.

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

##### Matriz institucional

| Probabilidad ↓ / Impacto → | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Bajo | Moderado | Alto | Extremo | Extremo |
| **Muy probable** | Mínimo | Bajo | **R8 — Moderado** | **R9 — Moderado** | Extremo |
| **Posible** | Mínimo | Bajo | **R4, R7, R10 — Moderado** | **R1, R2 — Moderado** | Alto |
| **Poco probable** | Mínimo | Bajo | **R3 — Bajo** | **R6 — Moderado** | **R5 — Alto** |
| **Raro** | Mínimo | Mínimo | Bajo | Moderado | Alto |

La ubicación de los riesgos en la matriz es una propuesta para la entrega académica y debe revisarse en equipo. Los niveles se obtienen de la matriz institucional; no son resultados de mediciones históricas del proyecto.

#### 5.3 Matriz RACI

R = Responsable; A = Aprobador/responsable último; C = Consultado; I = Informado. Los roles deben reemplazarse o confirmarse con el equipo.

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
| R9 | Automatizar flujos críticos y revisar cobertura. | Equipo de desarrollo |
| R10 | Documentar proveedores, tarifas, límites y alternativas. | Tech Lead |

Las mitigaciones se consideran propuestas hasta que exista evidencia de implementación.

---