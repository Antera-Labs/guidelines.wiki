# 4. VISTA DE CASOS DE USO

**En esta página**

- [4.1. Especificación de Casos de Uso](#41-especificación-de-casos-de-uso)
  - [CU-01: Solicitud y Captación](#cu-01-solicitud-y-captación)
  - [CU-02: Recolección y Consolidación de Datos](#cu-02-recolección-y-consolidación-de-datos)
  - [CU-03: Evaluación y Cálculo del Score Híbrido](#cu-03-evaluación-y-cálculo-del-score-híbrido)
  - [CU-04: Decisión Crediticia](#cu-04-decisión-crediticia)
  - [CU-05: Formalización y Desembolso](#cu-05-formalización-y-desembolso)
  - [CU-06: Seguimiento y Cobranza](#cu-06-seguimiento-y-cobranza)
- [4.2. Diagramas de Casos de Uso](#42-diagramas-de-casos-de-uso)
- [4.3. Metodología de Evaluación KISS GLM v15 de la Cooperativa](#43-metodología-de-evaluación-kiss-glm-v15-de-la-cooperativa)
- [4.4. Producto Especial: Nanocrédito Digital v2 (Producto 25)](#44-producto-especial-nanocrédito-digital-v2-producto-25)
- [4.5. Gobierno de Modelos Predictivos](#45-gobierno-de-modelos-predictivos)
- [4.6. Fuentes y Trazabilidad Financiera](#46-fuentes-y-trazabilidad-financiera)
- [4.7. Variables Alternativas y Socios sin Historial en el Buró](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)

El mapa de capacidades de la cooperativa (`modelo_score_crediticio_v4.archimate`) organiza el proceso en seis etapas (CU-01 a CU-06). Con dos PD válidas se combina 60 % de la interna y 40 % de la del buró. La [Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró) explica las excepciones.

<a id="figura-4-0"></a>

**Figura 4.0.** Vista General: Value Stream (Fases y Subfases) + Capability (Funcionalidades) — basada en `modelo_score_crediticio_v4.archimate` y actualizada al score híbrido

![Figura 4.0. Vista General: Value Stream (Fases y Subfases) + Capability (Funcionalidades) — basada en modelo_score_crediticio_v4.archimate y actualizada al score híbrido](img/fig-4.0-value-stream.png)

## 4.1. Especificación de Casos de Uso

| Código | Caso de Uso Clave | Actor Principal | Impacto y Requisito Arquitectónico |
| :--- | :--- | :--- | :--- |
| **CU-01** | Solicitud y Captación | **SocioSolicitante** (Socio Solicitante),<br>**AsesorNegocios** (Asesor de Negocios - Captación) | **Casos base:**<br>CU-1.1 Recepción de solicitud,<br>CU-1.2 Validación de identidad (KYC),<br>CU-1.3 Recolección documental.<br>**Actores secundarios / motores:**<br>**BDSolicitudes** (Base de Datos de Solicitudes — registro centralizado del socio),<br>**ServicioRegistroCivil** (Validación de Datos — Registro Civil, sin biometría),<br>**OficialCumplimientoPLAFT** (Oficial de Cumplimiento / Listas PLA-FT),<br>**RepositorioExpedienteDigital** (Repositorio de Expediente Digital). |
| **CU-02** | Recolección y Consolidación de Datos | **AnalistaCreditoDatos** (Analista de Crédito / Datos) | **Casos base:**<br>CU-2.1 Validar datos internos,<br>CU-2.2 Validar datos externos (Buró AVAL y SB/SEPS),<br>CU-2.3 Centralizar y limpiar datos en `tb_feature_vector_local` (Oracle).<br>Aporta el vector de variables internas y los datos disponibles del buró ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)). |
| **CU-03** | Evaluación y Cálculo del Score Híbrido (KISS GLM v15 / `scoring-ml` + AVAL) | **AnalistaRiesgoCrediticio** (Analista de Riesgo Crediticio — recibe y supervisa la evaluación generada automáticamente por el sistema) | **Casos base (4 subcasos automáticos):**<br>CU-3.1 Aplicar filtros de política (knock-out),<br>CU-3.2 Analizar capacidad de pago (piso INEC),<br>CU-3.3 Aplicar modelo de scoring híbrido (según producto y disponibilidad de datos, [Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)),<br>CU-3.4 Segmentar riesgo crediticio (categoría A–E si hay PD y veredicto maestro). |
| **CU-04** | Decisión Crediticia | **AnalistaCredito** (Analista de Crédito — acceso directo a la matriz automatizada),<br>**ComiteCreditoJefeCredito** (Comité de Crédito / Jefe de Crédito) | **Casos base:**<br>CU-4.1 Evaluar en matriz de decisión automatizada,<br>CU-4.2 Realizar revisión manual / comité,<br>CU-4.3 Definir condiciones por línea.<br>**Actores secundarios / motores:**<br>**MotorMatrizDecision** (Motor de Matriz de Decisión (BD Dictámenes)),<br>**BDResolucionesActasComite** (BD de Resoluciones y Actas de Comité),<br>**BDTarifarioCondiciones** (BD de Tarifario y Condiciones por Línea de Crédito). |
| **CU-05** | Formalización y Desembolso | **OficialOperaciones** (Oficial de Operaciones),<br>**SocioSolicitante** (Socio Solicitante),<br>**JefeAgencia** (Jefe de Agencia) | **Casos base:**<br>CU-5.1 Validar expediente,<br>CU-5.2 Instrumentar y firmar operación,<br>CU-5.3 Desembolsar y legalizar crédito.<br>**Actores secundarios / motores:**<br>**CoreCooperativa** (Core de la Cooperativa — Ficha del Socio, Cuentas y Cartera),<br>**SistemaContratosBDGarantias** (Sistema de Contratos y BD de Garantías). |
| **CU-06** | Seguimiento y Cobranza | **AnalistaCarteraRiesgos** (Analista de Cartera y Riesgos — asesores de cartera),<br>**GestorCobranza** (Gestor de Cobranza / Personal de Campo) | **Casos base:**<br>CU-6.1 Descargar y monitorear cartera,<br>CU-6.2 Gestionar cobranza y visitas,<br>CU-6.3 Calcular previsiones y reportes diarios (Automático por el Sistema).<br>**Actores secundarios / motores:**<br>**BDMonitoreoCarteraMotorAlertas** (BD de Monitoreo de Cartera y Motor de Alertas),<br>**SocioDeudorSistemaCobranza** (Socio Deudor y Sistema de Cobranza),<br>**SistemaContableProvisionesScore** (Sistema Contable, BD de Provisiones y Score Crediticio). |

### CU-01: Solicitud y Captación

> **Ver también:** [Figura 4.1 (caso de uso)](#figura-4-1) · [Figura 6.1 (clases)](6-vista-logica#figura-6-1) · [Diccionario de la etapa 1](6-vista-logica#etapa-1-solicitud-y-captación-dc-01--cu-01) · [SD-01 (secuencia)](7-vista-de-procesos#sd-01-solicitud-y-captación-cu-01)

| Campo | Contenido |
| :--- | :--- |
| **ID del Caso de Uso** | CU-01 |
| **Límite del Sistema** | CU-01 — Sistema de Originación y Captación Crediticia — Etapa 1: Solicitud y Captación |
| **Actor Principal** | **SocioSolicitante** (Socio Solicitante),<br>**AsesorNegocios** (Asesor de Negocios - Captación) |
| **Actor Secundario / Motores del Sistema** | **BDSolicitudes** (Base de Datos de Solicitudes — registro centralizado del socio),<br>**ServicioRegistroCivil** (Validación de Datos — Registro Civil, sin biometría),<br>**OficialCumplimientoPLAFT** (Oficial de Cumplimiento / Listas PLA-FT),<br>**RepositorioExpedienteDigital** (Repositorio de Expediente Digital) |
| **Casos de Uso Base y Subcasos** | • **CU-1.1 Recepción de solicitud:** «include» Registro de datos del cliente, «include» Definición de monto y plazo, «include» Registro de destino del crédito<br>• **CU-1.2 Validación de identidad (KYC):** «include» Verificación de cédula de identidad, «include» Consulta en listas restrictivas (PLA/FT)<br>• **CU-1.3 Recolección documental:** «include» Recolección de ingresos y roles de pago, «include» Recepción de declaraciones tributarias, «extend» Registro de respaldos y garantías |
| **Prioridad** | Alta (Must) |

**Descripción**

Primera etapa del flujo de valor del proceso crediticio de la Cooperativa, en la que el SocioSolicitante y el AsesorNegocios realizan el caso de uso CU-1.1 Recepción de solicitud (registro de datos del cliente, definición de monto y plazo con selección de línea de consumo o vivienda, y registro de destino del crédito con validación del presupuesto de línea) registrando la información de forma centralizada en la BDSolicitudes, lo que permite la atención simultánea del socio. A continuación, se ejecuta el caso de uso CU-1.2 Validación de identidad (KYC) mediante la verificación de cédula de identidad en el ServicioRegistroCivil, que incluye la autorización de la consulta al Buró AVAL, junto con la consulta en listas restrictivas (PLA/FT) por el OficialCumplimientoPLAFT. Finalmente, se ejecuta el caso de uso CU-1.3 Recolección documental mediante la recolección de ingresos y roles de pago, la recepción de declaraciones tributarias (con declaraciones y seguros unificados para reducir la cantidad de documentos solicitados) y el registro de respaldos y garantías en el RepositorioExpedienteDigital. Una garantía solo aporta cobertura al score cuando su documento de respaldo, con el tipo y el valor, está validado; el valor declarado sin respaldo no puntúa. Entregables de la etapa: solicitud registrada, cliente validado y expediente digital.

**Precondiciones**

- El SocioSolicitante acude o ingresa al canal de atención de la Cooperativa para presentar su solicitud junto al AsesorNegocios.
- La BDSolicitudes, el ServicioRegistroCivil, el OficialCumplimientoPLAFT y el RepositorioExpedienteDigital deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| Paso | Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor) |
| :--- | :--- |
| **1** | El SocioSolicitante inicia el caso de uso recepción de solicitud proporcionando la información para el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito ante el AsesorNegocios. |
| **2** | El AsesorNegocios ejecuta la recepción de solicitud completando el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito en la BDSolicitudes. |
| **3** | La BDSolicitudes almacena el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito y habilita el caso de uso validación de identidad (KYC) al AsesorNegocios. |
| **4** | El AsesorNegocios inicia el caso de uso validación de identidad (KYC) solicitando la verificación de cédula de identidad en el ServicioRegistroCivil. |
| **5** | El ServicioRegistroCivil procesa automáticamente la verificación de cédula de identidad , registra la autorización de consulta al Buró AVAL y remite la validación de identidad (KYC) al OficialCumplimientoPLAFT. |
| **6** | El OficialCumplimientoPLAFT completa la validación de identidad (KYC) realizando la consulta en listas restrictivas (PLA/FT) y habilita el caso de uso recolección documental al SocioSolicitante. |
| **7** | El SocioSolicitante realiza el caso de uso recolección documental entregando la recolección de ingresos y roles de pago, la recepción de declaraciones tributarias y el registro de respaldos y garantías en el RepositorioExpedienteDigital. |

**Postcondiciones**

- Queda registrada la recepción de solicitud con el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito en la BDSolicitudes (CU-1.1).
- Queda completada la validación de identidad (KYC) mediante la verificación de cédula y datos civiles en el Registro Civil (sin biometría) y la consulta en listas restrictivas (PLA/FT) (CU-1.2).
- Queda almacenado el expediente digital con la recolección de ingresos y roles de pago, declaraciones tributarias y respaldos y garantías en el RepositorioExpedienteDigital (CU-1.3).

### CU-02: Recolección y Consolidación de Datos

> **Ver también:** [Figura 4.2 (caso de uso)](#figura-4-2) · [Figura 6.2 (clases)](6-vista-logica#figura-6-2) · [Diccionario de la etapa 2](6-vista-logica#etapa-2-recolección-y-consolidación-de-datos-dc-02--cu-02) · [SD-02 (secuencia)](7-vista-de-procesos#sd-02-recolección-y-consolidación-de-datos-cu-02)

| Campo | Contenido |
| :--- | :--- |
| **ID del Caso de Uso** | CU-02 |
| **Límite del Sistema** | CU-02 — Sistema de Recolección y Consolidación de Datos — Etapa 2: Recolección y Consolidación de Datos |
| **Actor Principal** | **AnalistaCreditoDatos** (Analista de Crédito / Datos) |
| **Actor Secundario / Motores del Sistema** | **CoreCooperativaDatosInternos** (Core de la Cooperativa — BD de Datos Internos),<br>**BuroAVALCentralRiesgos** (Buró AVAL y Central de Riesgos (SB/SEPS)),<br>**MotorIntegracionDatosConsolidados** (Motor de Integración y BD de Datos Consolidados) |
| **Casos de Uso Base y Subcasos** | • **CU-2.1 Validar datos internos:** «include» Consulta de historial con la entidad, «include» Evaluación de saldos y ahorros, «include» Análisis de comportamiento de pago interno<br>• **CU-2.2 Validar datos externos (AVAL):** «include» Consulta a buró de crédito (AVAL), «include» Consulta a central de riesgos (SB/SEPS)<br>• **CU-2.3 Centralizar y limpiar datos:** «include» Depuración de registros e inconsistencias, «extend» Imputación de valores faltantes, «include» Normalización y estandarización de variables |
| **Prioridad** | Alta (Must) |

**Descripción**

Segunda etapa del flujo de valor en la que el AnalistaCreditoDatos ejecuta el caso de uso CU-2.1 Validar datos internos consultando en el CoreCooperativaDatosInternos el historial crediticio del socio con la entidad, la evaluación de saldos, encaje y ahorros, y el análisis de comportamiento de pago y días de vencimiento, obteniendo el perfil interno. Seguidamente ejecuta el caso de uso CU-2.2 Validar datos externos (AVAL) mediante la consulta al buró de crédito (score y reporte crediticio del Buró AVAL) y la consulta de endeudamiento en la central de riesgos (SB/SEPS), obteniendo el reporte de AVAL con score si existe. Finalmente, el MotorIntegracionDatosConsolidados ejecuta el caso de uso CU-2.3 Centralizar y limpiar datos, realizando la depuración de registros e inconsistencias (interno y AVAL), la imputación de valores faltantes y la normalización y estandarización de variables para las matrices automatizadas, previniendo la pérdida de datos cuando existen solicitudes simultáneas. Entregable de la etapa: dataset consolidado.

**Precondiciones**

- Deben haberse completado la recepción de solicitud, la validación de identidad (KYC), con la autorización de consulta AVAL, y la recolección documental del CU-01.
- El CoreCooperativaDatosInternos, el BuroAVALCentralRiesgos y el MotorIntegracionDatosConsolidados deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| Paso | Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor) |
| :--- | :--- |
| **1** | El AnalistaCreditoDatos inicia el caso de uso validar datos internos solicitando la consulta de historial con la entidad, la evaluación de saldos y ahorros y el análisis de comportamiento de pago interno en el CoreCooperativaDatosInternos. |
| **2** | El CoreCooperativaDatosInternos procesa la consulta de historial con la entidad, la evaluación de saldos y ahorros y el análisis de comportamiento de pago interno y entrega el perfil interno al AnalistaCreditoDatos. |
| **3** | El AnalistaCreditoDatos inicia el caso de uso validar datos externos (AVAL) solicitando la consulta a buró de crédito y la consulta a central de riesgos (SB/SEPS) al BuroAVALCentralRiesgos. |
| **4** | El BuroAVALCentralRiesgos procesa la consulta a buró de crédito y la consulta a central de riesgos (SB/SEPS) y remite el reporte de AVAL con score si existe al MotorIntegracionDatosConsolidados. |
| **5** | El MotorIntegracionDatosConsolidados ejecuta automáticamente el caso de uso centralizar y limpiar datos realizando la depuración de registros e inconsistencias, la imputación de valores faltantes y la normalización y estandarización de variables y entrega el dataset consolidado al AnalistaCreditoDatos. |

**Postcondiciones**

- Queda validado el perfil interno con el historial con la entidad, los saldos y ahorros y el comportamiento de pago interno en el CoreCooperativaDatosInternos (CU-2.1).
- Queda validado el reporte de AVAL con score si existe con la consulta a buró de crédito y a central de riesgos (SB/SEPS) en el BuroAVALCentralRiesgos (CU-2.2).
- Queda almacenado el dataset consolidado, depurado, imputado y normalizado, en el MotorIntegracionDatosConsolidados (CU-2.3).

### CU-03: Evaluación y Cálculo del Score Híbrido

> **Ver también:** [Figura 4.3 (caso de uso)](#figura-4-3) · [Figura 4.7 (flujo del scoring)](#figura-4-7) · [Figura 6.3 (clases)](6-vista-logica#figura-6-3) · [Diccionario de la etapa 3](6-vista-logica#etapa-3-evaluación-y-cálculo-del-score-dc-03--cu-03) · [SD-03 (secuencia)](7-vista-de-procesos#sd-03-evaluación-y-cálculo-del-score-cu-03)

| Campo | Contenido |
| :--- | :--- |
| **ID del Caso de Uso** | CU-03 |
| **Límite del Sistema** | CU-03 — Sistema de Evaluación y Cálculo del Score Híbrido — Etapa 3: Evaluación y Cálculo del Score |
| **Actor Principal** | **AnalistaRiesgoCrediticio** (Analista de Riesgo Crediticio — recibe y supervisa la evaluación generada automáticamente por el sistema) |
| **Actor Secundario / Motores del Sistema** | **MotorReglasPoliticas** (`core-api` / BD Políticas Oracle),<br>**MotorFinancieroCapacidad** (piso INEC),<br>**MotorScoring** (KISS GLM v15 en `core-api`) + `scoring-ml` (FastAPI / XGBoost + RAG TF-IDF),<br>**MotorSegmentacionRiesgo** (categorías A–E y pricing RAROC) |
| **Casos de Uso Base y Subcasos** | • **CU-3.1 Aplicar filtros de política (Automático):** «include» Validación de edad y capacidad mínima, «include» Verificación de mora vigente, «include» Control de umbral de sobreendeudamiento<br>• **CU-3.2 Analizar capacidad de pago (Automático):** «include» Cálculo de ratio cuota/ingreso con piso de gasto INEC, «include» Evaluación de endeudamiento, «include» Determinación de flujo de caja disponible<br>• **CU-3.3 Aplicar modelo de scoring híbrido (Automático):** «include» PD interna según producto y datos disponibles, «include» Combinación 60/40 si existen ambas PD ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)), «include» Evaluación 5 C's y cálculo de pricing RAROC<br>• **CU-3.4 Segmentar riesgo crediticio (Automático):** «include» Evaluación de puntos de corte (cut-offs), «include» Asignación de categoría A–E si hay PD y veredicto maestro |
| **Prioridad** | Alta (Must) |

**Descripción**

La evaluación automática aplica filtros (CU-3.1) y calcula la capacidad según el producto (CU-3.2). CU-3.3 determina la PD cuando dispone de datos suficientes ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)). CU-3.4 registra el veredicto, su fundamento y los indicadores disponibles.

**Precondiciones**

- El dataset consolidado, con el perfil interno y el reporte de AVAL con score si existe, debe encontrarse integrado y limpio tras el CU-02.
- El MotorReglasPoliticas, el MotorFinancieroCapacidad y el MotorSegmentacionRiesgo deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| Paso | Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor) |
| :--- | :--- |
| **1** | **CU-3.1 (Filtros knock-out):** `core-api` evalúa automáticamente edad, mora vigente (la de la cooperativa y la del sistema financiero), sobreendeudamiento, listas restrictivas y, en el Nanocrédito, la antigüedad; si falla alguna regla dura, el dictamen es Rechazado y la solicitud se cierra. |
| **2** | **CU-3.2 (Capacidad de pago):** `core-api` calcula cuota francesa, ratio cuota/ingreso aplicando el piso de gasto INEC y flujo de caja disponible. |
| **3** | **CU-3.3.** KISS usa XGBoost o GLM v15, las cinco C y el pricing. El Nanocrédito usa el puntaje del producto. Con ambas PD se aplica 60/40 ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)). |
| **4** | **CU-3.4.** El analista recibe el dictamen y su fundamento. Solo con PD válida se asignan score, corte y categoría A–E. |

**Postcondiciones**

- El MotorReglasPoliticas deja ejecutado automáticamente el caso de uso CU-3.1 Aplicar filtros de política (validación de edad y capacidad mínima, verificación de mora vigente y control de umbral de sobreendeudamiento) con el resultado aprobado / rechazado previo.
- El MotorFinancieroCapacidad deja calculado automáticamente el caso de uso CU-3.2 Analizar capacidad de pago (ratio cuota / ingreso, nivel de endeudamiento y flujo de caja disponible).
- Queda registrada la evaluación en `tb_evaluacion` (CU-3.3) y el veredicto en `tb_decision` (CU-3.4 y CU-4.1). Score y categoría requieren PD válida ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)).

### CU-04: Decisión Crediticia

> **Ver también:** [Figura 4.4 (caso de uso)](#figura-4-4) · [Figura 6.4 (clases)](6-vista-logica#figura-6-4) · [Diccionario de la etapa 4](6-vista-logica#etapa-4-decisión-crediticia-dc-04--cu-04) · [SD-04 (secuencia)](7-vista-de-procesos#sd-04-decisión-crediticia-cu-04)

| Campo | Contenido |
| :--- | :--- |
| **ID del Caso de Uso** | CU-04 |
| **Límite del Sistema** | CU-04 — Sistema de Dictamen y Comité de Crédito — Etapa 4: Decisión Crediticia |
| **Actor Principal** | **AnalistaCredito** (Analista de Crédito — acceso directo a la matriz automatizada),<br>**ComiteCreditoJefeCredito** (Comité de Crédito / Jefe de Crédito) |
| **Actor Secundario / Motores del Sistema** | **MotorMatrizDecision** (Motor de Matriz de Decisión (BD Dictámenes)),<br>**BDResolucionesActasComite** (BD de Resoluciones y Actas de Comité),<br>**BDTarifarioCondiciones** (BD de Tarifario y Condiciones por Línea de Crédito) |
| **Casos de Uso Base y Subcasos** | • **CU-4.1 Evaluar en matriz de decisión automatizada:** «include» Cruce de monto y score disponible, «include» Contrastación contra política de riesgo, «include» Generación de dictamen automático<br>• **CU-4.2 Realizar revisión manual / comité:** «extend» Análisis de casos en zona gris, «extend» Evaluación y fallo para montos altos<br>• **CU-4.3 Definir condiciones por línea:** «include» Asignación de tasa según producto y pricing (SD-04), «include» Definición de plazo y cupo aprobado, «include» Establecimiento de garantías requeridas |
| **Prioridad** | Alta (Must) |

**Descripción**

Cuarta etapa del flujo de valor en la que el AnalistaCredito accede directamente a la matriz automatizada y ejecuta el caso de uso CU-4.1 Evaluar en matriz de decisión automatizada en el MotorMatrizDecision, contrastando el monto con el score cuando existe, la contrastación contra la política de riesgo y el presupuesto de línea y la generación del dictamen automático a partir de los resultados consolidados en CU-03 (sin nuevas llamadas externas en esta etapa), obteniendo la recomendación. Cuando el caso se encuentra en zona gris, constituye una excepción de política o corresponde a un monto alto, el ComiteCreditoJefeCredito ejecuta el caso de uso CU-4.2 Realizar revisión manual / comité (análisis de casos en zona gris y evaluación y fallo para montos altos), registrando la resolución en la BDResolucionesActasComite. Finalmente, el AnalistaCredito ejecuta el caso de uso CU-4.3 Definir condiciones por línea en la BDTarifarioCondiciones, realizando la asignación de la tasa de interés según producto y pricing (SD-04), la definición del plazo y cupo aprobado según la capacidad y la decisión y el establecimiento de garantías y seguros requeridos. Entregable de la etapa: oferta crediticia por línea.

**Confirmación de rol:** el actor de CU-04 (incluyendo CU-4.3) queda unificado en AnalistaCredito, alineando la Vista de Casos de Uso con [DC-04](6-vista-logica#figura-6-4), [SD-04](7-vista-de-procesos#figura-7-4), la [Tabla 7.3](7-vista-de-procesos#tabla-7-3) y el prototipo implementado.

**Precondiciones**

- Deben constar la evaluación del CU-03 y sus filtros. En el caso sin PD de la [Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró) no se exige categoría.
- El MotorMatrizDecision, la BDResolucionesActasComite y la BDTarifarioCondiciones deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| Paso | Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor) |
| :--- | :--- |
| **1** | El AnalistaCredito inicia el caso de uso evaluar en matriz de decisión automatizada accediendo directamente al MotorMatrizDecision para el análisis del monto y del score disponible, la contrastación contra política de riesgo y la generación de dictamen automático. |
| **2** | El MotorMatrizDecision ejecuta automáticamente el análisis del monto y del score disponible, la contrastación contra política de riesgo y la generación de dictamen automático y deriva los casos en zona gris, de excepción de política o de montos altos al ComiteCreditoJefeCredito. |
| **3** | El ComiteCreditoJefeCredito realiza el caso de uso revisión manual / comité mediante el análisis de casos en zona gris y la evaluación y fallo para montos altos y registra la resolución en la BDResolucionesActasComite. |
| **4** | La BDResolucionesActasComite almacena la resolución del comité y habilita el caso de uso definir condiciones por línea al AnalistaCredito. |
| **5** | El AnalistaCredito inicia el caso de uso definir condiciones por línea realizando la asignación de tasa según producto y pricing (SD-04), la definición de plazo y cupo aprobado y el establecimiento de garantías requeridas en la BDTarifarioCondiciones. |
| **6** | La BDTarifarioCondiciones almacena la tasa de interés, el plazo y cupo aprobado y las garantías requeridas y entrega la oferta crediticia por línea al AnalistaCredito. |

**Postcondiciones**

- Queda registrada la evaluación en matriz de decisión automatizada con el cruce de monto y score disponible, la contrastación contra política de riesgo y el dictamen automático en el MotorMatrizDecision (CU-4.1).
- Queda registrada, cuando aplique, la resolución del comité con el análisis de casos en zona gris y el fallo para montos altos en la BDResolucionesActasComite (CU-4.2).
- Queda definida la oferta crediticia por línea con la tasa según producto y pricing (SD-04), el plazo y cupo aprobado y las garantías requeridas en la BDTarifarioCondiciones (CU-4.3).

### CU-05: Formalización y Desembolso

> **Ver también:** [Figura 4.5 (caso de uso)](#figura-4-5) · [Figura 6.5 (clases)](6-vista-logica#figura-6-5) · [Diccionario de la etapa 5](6-vista-logica#etapa-5-formalización-y-desembolso-dc-05--cu-05) · [SD-05 (secuencia)](7-vista-de-procesos#sd-05-formalización-y-desembolso-cu-05)

| Campo | Contenido |
| :--- | :--- |
| **ID del Caso de Uso** | CU-05 |
| **Límite del Sistema** | CU-05 — Sistema de Formalización y Desembolso — Etapa 5: Formalización y Desembolso |
| **Actor Principal** | **OficialOperaciones** (Oficial de Operaciones),<br>**SocioSolicitante** (Socio Solicitante),<br>**JefeAgencia** (Jefe de Agencia) |
| **Actor Secundario / Motores del Sistema** | **CoreCooperativa** (Core de la Cooperativa — Ficha del Socio, Cuentas y Cartera),<br>**SistemaContratosBDGarantias** (Sistema de Contratos y BD de Garantías) |
| **Casos de Uso Base y Subcasos** | • **CU-5.1 Validar expediente:** «include» Verificación de aprobación (fábrica / comité), «include» Revisión de la ficha del socio, «include» Control de situación económica y declaraciones (PEPS)<br>• **CU-5.2 Instrumentar y firmar operación:** «include» Registro de la operación según tipo, «include» Emisión de contrato, pagaré, garantías y tabla de amortización, «include» Firma del socio y validación de firmas<br>• **CU-5.3 Desembolsar y legalizar crédito:** «include» Acreditación en cuenta y débito de valores, «include» Verificación del crédito desembolsado, «include» Legalización y carga de pagarés |
| **Prioridad** | Alta (Must) |

**Descripción**

Quinta etapa del flujo de valor donde el OficialOperaciones ejecuta el caso de uso CU-5.1 Validar expediente, revisando sin modificar la ficha del socio en el CoreCooperativa (identificación y contacto, laboral, situación económica, obligaciones y referencias, cumplimiento PEPS y soporte), verificando la aprobación de fábrica o comité y controlando la situación económica y las declaraciones; no rehace el análisis de capacidad de pago de la etapa 3 y, si hay inconsistencias, devuelve el expediente al asesor antes del desembolso. Posteriormente, ejecuta el caso de uso CU-5.2 Instrumentar y firmar operación en el SistemaContratosBDGarantias, registrando la operación según su tipo (original, novación, refinanciamiento o reestructuración), emitiendo el contrato, el pagaré, las garantías y la tabla de amortización y obteniendo la firma del SocioSolicitante con validación de firmas contra la cédula. Finalmente, ejecuta el caso de uso CU-5.3 Desembolsar y legalizar crédito en el CoreCooperativa, realizando la acreditación en la cuenta del socio con débito automático de valores (desgravamen), la verificación del estado desembolsado y, con el JefeAgencia, la legalización y carga de pagarés al sistema al cierre del día. Después del desembolso no se revisa nada en esta etapa; los errores se corrigen o se reingresan solo antes del desembolso. Pendientes de confirmación según el modelo: (a) si los créditos con garantía real (hipotecaria / prendaria) requieren un paso de constitución o inscripción antes del desembolso; (b) el alcance del campo Monto Esperado (posible perfil transaccional PLA/FT). Entregable de la etapa: crédito desembolsado.

**Comportamiento del prototipo mientras se confirman los puntos (a) y (b):** si la garantía real no está constituida, el desembolso se bloquea salvo que el Oficial de Operaciones registre el pendiente. El Monto Esperado se calcula como el monto aprobado menos el desgravamen y, en una operación que sustituye a otra, menos el saldo del crédito de origen; el valor registrado no puede superar ese neto. Ambas reglas son provisionales.

**Precondiciones**

- Deben haberse completado la evaluación en matriz de decisión automatizada, la revisión manual / comité (cuando aplique) y la definición de condiciones por línea (oferta crediticia) del CU-04.
- El CoreCooperativa y el SistemaContratosBDGarantias deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| Paso | Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor) |
| :--- | :--- |
| **1** | El OficialOperaciones inicia el caso de uso validar expediente verificando la aprobación (fábrica / comité), revisando la ficha del socio y controlando la situación económica y declaraciones (PEPS) en el CoreCooperativa sin modificar su información. |
| **2** | El CoreCooperativa presenta la ficha del socio y confirma el expediente validado al OficialOperaciones, quien habilita el caso de uso instrumentar y firmar operación o, si hay inconsistencias, devuelve el expediente al asesor antes del desembolso. |
| **3** | El OficialOperaciones inicia el caso de uso instrumentar y firmar operación registrando la operación según tipo y emitiendo el contrato, el pagaré, las garantías y la tabla de amortización en el SistemaContratosBDGarantias. |
| **4** | El SistemaContratosBDGarantias genera el contrato, el pagaré, las garantías y la tabla de amortización y los entrega al SocioSolicitante para su firma. |
| **5** | El SocioSolicitante firma los documentos de la operación y el OficialOperaciones valida las firmas con la cédula, dejando la operación firmada. |
| **6** | El OficialOperaciones inicia el caso de uso desembolsar y legalizar crédito autorizando en el CoreCooperativa la acreditación en cuenta y el débito de valores y verificando el crédito desembolsado. |
| **7** | El CoreCooperativa ejecuta automáticamente por el sistema la acreditación en la cuenta del socio y el débito de valores (desgravamen) y entrega el crédito desembolsado y los pagarés al JefeAgencia para su legalización. |
| **8** | El JefeAgencia realiza la legalización de los pagarés y su carga al sistema, con escaneo al cierre del día, en el SistemaContratosBDGarantias. |

**Postcondiciones**

- Queda validado el expediente con la verificación de aprobación, la revisión de la ficha del socio y el control de situación económica y declaraciones (PEPS) en el CoreCooperativa (CU-5.1).
- Queda registrada la operación firmada con el contrato, el pagaré, las garantías y la tabla de amortización en el SistemaContratosBDGarantias (CU-5.2).
- Queda acreditado el crédito en la cuenta del socio con el débito de valores, verificado el estado desembolsado y cargados al sistema los pagarés legalizados (CU-5.3).

### CU-06: Seguimiento y Cobranza

> **Ver también:** [Figura 4.6 (caso de uso)](#figura-4-6) · [Figura 6.6 (clases)](6-vista-logica#figura-6-6) · [Diccionario de la etapa 6](6-vista-logica#etapa-6-seguimiento-y-cobranza-dc-06--cu-06) · [SD-06 (secuencia)](7-vista-de-procesos#sd-06-seguimiento-y-cobranza-cu-06)

| Campo | Contenido |
| :--- | :--- |
| **ID del Caso de Uso** | CU-06 |
| **Límite del Sistema** | CU-06 — Sistema de Seguimiento, Cobranza y Previsiones — Etapa 6: Seguimiento y Cobranza |
| **Actor Principal** | **AnalistaCarteraRiesgos** (Analista de Cartera y Riesgos (asesores de cartera)),<br>**GestorCobranza** (Gestor de Cobranza / Personal de Campo) |
| **Actor Secundario / Motores del Sistema** | **BDMonitoreoCarteraMotorAlertas** (BD de Monitoreo de Cartera y Motor de Alertas),<br>**SocioDeudorSistemaCobranza** (Socio Deudor y Sistema de Cobranza),<br>**SistemaContableProvisionesScore** (Sistema Contable, BD de Provisiones y Score Crediticio) |
| **Casos de Uso Base y Subcasos** | • **CU-6.1 Descargar y monitorear cartera:** «include» Descarga diaria de cartera, «include» Filtrado por asesor, riesgo y días de mora, «include» Emisión de alertas y notificaciones de cobranza<br>• **CU-6.2 Gestionar cobranza y visitas:** «include» Notificación presencial en domicilio (mora \~4 meses), «extend» Evaluación de renovaciones / reestructuración por incapacidad de pago, «extend» Gestión de recaudo y cobranza extrajudicial / judicial<br>• **CU-6.3 Calcular previsiones y reportes diarios (Automático por el Sistema):** «include» Cálculo automatizado de previsiones, «include» Reportes diarios de gestión y pérdida esperada, «include» Retroalimentación de mora y renovaciones al score |
| **Prioridad** | Alta (Must) |

**Descripción**

Sexta etapa del flujo de valor en la que el AnalistaCarteraRiesgos ejecuta el caso de uso CU-6.1 Descargar y monitorear cartera mediante la descarga diaria de cartera para los asesores, el filtrado automático por asesor, calificación de riesgo y días de mora (identificando atrasos críticos de hasta \~4 meses) y la emisión de alertas y notificaciones de cobranza y recordatorios preventivos, en articulación con la iniciativa Chatbot PJL de la Cooperativa sin atar el caso de uso a una implementación tecnológica específica. Seguidamente, el GestorCobranza ejecuta el caso de uso CU-6.2 Gestionar cobranza y visitas con la notificación presencial en el domicilio del deudor cuando acumula alrededor de 4 meses sin pagar, la evaluación de renovaciones (novación, refinanciamiento o reestructuración, conectadas con la subfase 5.2) para socios sin capacidad de pago y la gestión de recaudo y cobranza extrajudicial / judicial. Finalmente, el sistema ejecuta automáticamente el caso de uso CU-6.3 Calcular previsiones y reportes diarios, realizando el cálculo automatizado de previsiones contables sin hojas de cálculo manuales, la generación de reportes diarios de gestión y pérdida esperada y la retroalimentación de los días de mora acumulados, las notificaciones entregadas y las renovaciones al score crediticio para futuras evaluaciones. Entregable de la etapa: previsión y score actualizado.

**Reportes:** el programador genera cada día el reporte de gestión y pérdida esperada, y la CoreAPI lo publica al analista. También publica el contraste entre la PD estimada y la mora real del Nanocrédito. En este documento, «previsión» (CU-06) y «provisión» ([DC-06](6-vista-logica#figura-6-6) y [SD-06](7-vista-de-procesos#figura-7-6)) designan el mismo valor: `PD × LGD × EAD`.

**Precondiciones**

- Debe haberse completado el desembolso y la legalización del crédito (carga de pagarés) del CU-05, quedando la operación en la cartera activa.
- La BDMonitoreoCarteraMotorAlertas, el SocioDeudorSistemaCobranza y el SistemaContableProvisionesScore deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| Paso | Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor) |
| :--- | :--- |
| **1** | El AnalistaCarteraRiesgos inicia el caso de uso descargar y monitorear cartera solicitando la descarga diaria de cartera, el filtrado por asesor, riesgo y días de mora y la emisión de alertas y notificaciones de cobranza en la BDMonitoreoCarteraMotorAlertas. |
| **2** | La BDMonitoreoCarteraMotorAlertas ejecuta automáticamente la descarga diaria, el filtrado y la emisión de alertas y notificaciones y entrega la cartera filtrada, con los atrasos críticos identificados, al GestorCobranza. |
| **3** | El GestorCobranza inicia el caso de uso gestionar cobranza y visitas realizando la notificación presencial en domicilio, la evaluación de renovaciones o reestructuración por incapacidad de pago y la gestión de recaudo y cobranza extrajudicial / judicial con el SocioDeudorSistemaCobranza. |
| **4** | El SocioDeudorSistemaCobranza registra la notificación entregada, la renovación o el acuerdo de pago y el recaudo realizado y devuelve el resultado de recuperación o renovación al AnalistaCarteraRiesgos. |
| **5** | El AnalistaCarteraRiesgos inicia el caso de uso calcular previsiones y reportes diarios y el SistemaContableProvisionesScore ejecuta automáticamente el cálculo de previsiones, los reportes diarios de gestión y pérdida esperada y la retroalimentación de mora y renovaciones al score crediticio. |

**Postcondiciones**

- Queda descargada y filtrada la cartera activa y emitidas las alertas y notificaciones de cobranza en la BDMonitoreoCarteraMotorAlertas (CU-6.1).
- Quedan registradas la notificación en domicilio, la evaluación de renovaciones y la gestión de recaudo y cobranza extrajudicial / judicial, con el resultado de recuperación o renovación (CU-6.2).
- Quedan calculadas las previsiones, generados los reportes diarios de gestión y pérdida esperada y retroalimentado el score crediticio con la mora, las notificaciones y las renovaciones (CU-6.3).

## 4.2. Diagramas de Casos de Uso

> **Ver también:** [CU-01](#cu-01-solicitud-y-captación) · [CU-02](#cu-02-recolección-y-consolidación-de-datos) · [CU-03](#cu-03-evaluación-y-cálculo-del-score-híbrido) · [CU-04](#cu-04-decisión-crediticia) · [CU-05](#cu-05-formalización-y-desembolso) · [CU-06](#cu-06-seguimiento-y-cobranza)

<a id="figura-4-1"></a>

**Figura 4.1.** CU-01: Solicitud y Captación

![Figura 4.1. CU-01: Solicitud y Captación](img/fig-4.1-cu-01.png)

<a id="figura-4-2"></a>

**Figura 4.2.** CU-02: Recolección y Consolidación de Datos

![Figura 4.2. CU-02: Recolección y Consolidación de Datos](img/fig-4.2-cu-02.png)

<a id="figura-4-3"></a>

**Figura 4.3.** CU-03: Evaluación y Cálculo del Score Híbrido (Sección 4.7)

![Figura 4.3. CU-03: Evaluación y Cálculo del Score Híbrido (Sección 4.7)](img/fig-4.3-cu-03.png)

<a id="figura-4-4"></a>

**Figura 4.4.** CU-04: Decisión Crediticia

![Figura 4.4. CU-04: Decisión Crediticia](img/fig-4.4-cu-04.png)

<a id="figura-4-5"></a>

**Figura 4.5.** CU-05: Formalización y Desembolso

![Figura 4.5. CU-05: Formalización y Desembolso](img/fig-4.5-cu-05.png)

<a id="figura-4-6"></a>

**Figura 4.6.** CU-06: Seguimiento y Cobranza

![Figura 4.6. CU-06: Seguimiento y Cobranza](img/fig-4.6-cu-06.png)

## 4.3. Metodología de Evaluación KISS GLM v15 de la Cooperativa

Como núcleo metodológico auditable y respaldo determinístico (fallback) del microservicio `scoring-ml`, el sistema implementa en `core-api` la metodología institucional KISS GLM v15 de la Cooperativa Padre Julián Lorente, estructurada en cinco componentes secuenciales:

- **Capacidad de Pago con Piso de Gasto INEC:** Ajusta los gastos declarados por el socio tomando el máximo entre el gasto reportado y el piso de subsistencia familiar INEC vigente, garantizando un excedente neto real y un ratio cuota/ingreso sostenible bajo amortización francesa.
- **Evaluación de las 5 C's del Crédito:** Pondera integralmente Carácter (historial interno y buró), Capacidad (flujo de caja disponible post-INEC), Capital (patrimonio y encaje/ahorros), Colateral (garantías con respaldo validado) y Condiciones (destino, plazo y estabilidad económica).
- **Cálculo de la PD Maestra:** Con ambas PD válidas, `PD maestra = 60 % PD interna + 40 % PD buró`. Sin historial, KISS conserva la interna y el Nanocrédito queda sin PD ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)).
- **Pricing Ajustado por Riesgo (RAROC):** Son dos cálculos distintos. **Pricing:** `TNA objetivo = costo de fondeo + gasto operativo + PD maestra × LGD + margen`; en KISS la tasa de evaluación es `máx(tarifario, mín(TNA objetivo, techo))`. Si el tarifario supera el techo, el motor lo señala con `tarifaSuperaTecho` y conserva el piso. Esto requiere revisión institucional. Los techos se convierten de TEA a TNA con `12 × ((1 + TEA)^(1/12) − 1)`. **RAROC:** `(tasa − fondeo − gasto operativo − PD × LGD) / capital económico`, y se compara con el costo del capital. Solo se calcula con capital económico y costo del capital oficiales; sin ellos queda sin valor.
- **Veredicto Maestro y Explicabilidad:** Con PD válida, transforma la PD maestra en puntaje (0–1000) y categoría (A–E), emitiendo un veredicto maestro trazable (Aprobado Automático, Zona Gris / Revisión de Comité o Rechazado por Política/Riesgo) acompañado de los factores de contribución por variable y la explicación RAG de políticas.

El modelo de `scoring-ml` interviene en producción solo si tiene acta de aprobación ([Sección 4.5](#45-gobierno-de-modelos-predictivos)). Si no la tiene, si el servicio no responde en 3 segundos o si está caído, la PD interna es la del KISS GLM v15. La [figura 4.7](#figura-4-7) muestra el recorrido completo. Ningún LLM participa en la decisión.

<a id="figura-4-7"></a>

**Figura 4.7.** Motor de scoring híbrido: entradas, filtros, PD según disponibilidad, 5 C's, pricing y veredicto.

![Figura 4.7. Motor de scoring híbrido: entradas, filtros, PD según disponibilidad, 5 C's, pricing y veredicto.](img/fig-4.7-scoring-hibrido.png)

- **PD del buró:** con score positivo y sin PD directa, se deriva de ese score con la curva del libro v15: `PD = 1 / (1 + e^−(5,907 − 0,010455 × score))`. Un score de 710 equivale a 18 % y uno de 820, a 6,5 %.
- **Peso 60/40:** lo fija la versión 2.1.0. Los libros de la cooperativa no traen un estudio que lo respalde, y el del Nanocrédito usaba 50/50. Riesgos debe ratificarlo con datos.
- **Uso de las 5 C's:** forman un índice de 0 a 100 (Carácter 25 %, Capacidad 30 %, Capital 20 %, Colateral 15 %, Condiciones 10 %). No cambian la PD ni la tasa: solo intervienen en el veredicto. En la vía ordinaria con historial y sin garantía autoliquidable, la aprobación automática exige 65 puntos o más; con menos, el caso va al comité si la tasa compensa el riesgo y se rechaza si no.
- **Buró en una sola parte:** ni el GLM v15 ni `scoring-ml` usan datos del buró para la PD interna, así que en estos productos el buró no se cuenta dos veces. En el Nanocrédito sí ocurre ([Sección 4.4](#44-producto-especial-nanocrédito-digital-v2-producto-25)).

## 4.4. Producto Especial: Nanocrédito Digital v2 (Producto 25)

Para atender originación ágil 100 % digital desde la App del Socio (React PWA) y Web Trx (Angular), el motor implementa las reglas diferenciadas del Producto 25 — Nanocrédito Digital v2, con aprobación automatizada en segundos:

| Componente Nanocrédito v2 (Prod. 25) | Reglas y Comportamiento en el Sistema |
| :--- | :--- |
| **Filtros de Elegibilidad (Knock-Out)** | Socio activo con cédula validada en Registro Civil (sin biometría), sin mora vigente ni alertas PLA/FT, consentimiento LOPDP firmado y antigüedad mínima cumplida. Sin antigüedad parametrizada solo se deriva si supera los demás filtros. |
| **Puntaje y Clasificación por Niveles** | Con buró, el puntaje sobre 100 (más de 3 consultas en 30 días restan 5 puntos) permite alcanzar uno de tres niveles: Oro (riesgo mínimo / mejor historial), Plata (riesgo controlado) y Bronce (acceso inicial / cupo conservador). |
| **Condiciones Automáticas por Nivel** | El nivel limita monto y plazo. La tasa depende del perfil laboral. Solo la aprobación automática genera la oferta sin intervención manual. Si el plazo del nivel acorta el pedido y la cuota no cabe en los límites de cuota y carga, el monto baja hasta que quepa. Bajo el mínimo del producto se rechaza por capacidad. |

**PD interna del Nanocrédito:** `MotorNanocredito` no llama a `scoring-ml` ni al GLM v15. Con buró usa la PD del nivel o, si no lo alcanza, la de rechazo sin nivel. Solo con ambas PD se aplica el 60/40. Sin historial no se usa la PD de rechazo ([Sección 4.7](#47-variables-alternativas-y-socios-sin-historial-en-el-buró)).

**Punto por resolver:** el buró da hasta 40 de los 100 puntos que fijan el nivel y vuelve a pesar 40 % en la PD maestra, de modo que se cuenta dos veces. La regla viene del libro de la cooperativa combinado con el 60/40 de la versión 2.1.0. El sistema la aplica tal cual; cambiarla corresponde a Riesgos.

## 4.5. Gobierno de Modelos Predictivos

Esta sección fija quién puede poner un modelo en producción y con qué pruebas. El motor de decisión vigente es el KISS GLM v15; el modelo XGBoost es un candidato que puede reemplazar su PD interna cuando cumpla lo siguiente.

- **Separación de funciones:** quien entrena el modelo no lo aprueba. Riesgos valida y la cooperativa firma el acta.
- **Separación de datos:** entrenamiento, calibración y prueba usan tramos temporales distintos y socios distintos. La muestra de prueba se usa una sola vez.
- **Aprobación técnica en el sistema:** cada modelo declara su versión y la marca `apto_produccion`. En producción, `core-api` ignora la PD de un modelo sin esa marca.
- **Seguimiento:** se vigilan la calibración, el contraste entre PD estimada y mora real, y las diferencias entre grupos. Si un criterio deja de cumplirse, el modelo se retira.
- **Reversión:** retirar el modelo devuelve el KISS GLM v15 sin cambiar contratos ni código.

<a id="tabla-4-1"></a>

**Tabla 4.1.** Criterios para aprobar un modelo y resultado del candidato.

| Criterio | Exigido | Candidato XGBoost (muestra de prueba de la cartera histórica) |
| :--- | :--- | :--- |
| **Discriminación (AUC)** | ≥ 0,70 | 0,740. Cumple. |
| **Mejora sobre el GLM v15** | Límite inferior del intervalo > 0 | 0,038. Cumple. |
| **AUC mínima por grupo** | ≥ 0,60 | 0,667. Cumple. |
| **Pendiente de calibración** | 0,8 a 1,2 | 0,82. Cumple, en el límite. |
| **Error de calibración** | ≤ 0,02 | 0,047. No cumple. Ningún método de recalibración probado cumplió todos los criterios en las dos ventanas temporales. |

**Resultado:** el candidato no se aprueba y el GLM v15 sigue decidiendo. La causa es que la tasa de impago baja entre el tramo de entrenamiento y el de prueba, y el modelo sobrestima la PD. Los umbrales son criterios técnicos del equipo, fijados antes de medir; Riesgos debe ratificarlos.

- **El GLM v15 con la misma vara:** en la misma muestra obtuvo AUC 0,681, error de calibración 0,016 y pendiente 2,52: tampoco alcanzaría todos los criterios. Se midió sin ingresos, deuda ni antigüedad, que la cartera histórica no registra. Decide porque es la metodología vigente de la cooperativa, no porque haya superado esta validación.
- **Fuera de producción:** en desarrollo y UAT sí interviene un modelo sin aprobar, entrenado con datos sintéticos, para poder probarlo. `tb_evaluacion.modelo` guarda el motor de cada evaluación, y las métricas se informan por motor: en la medición de UAT, el dictamen automático fue 33,3 % con XGBoost y 35,0 % solo con el GLM v15.
- **Variables sensibles:** el GLM v15 y el candidato usan edad y estado civil; el candidato usa además la provincia, y el Nanocrédito suma puntos a la mujer cabeza de hogar (sexo, estado civil y cargas). Sin edad ni estado civil, la AUC del candidato baja de 0,740 a 0,735. Falta medirlo sin provincia. Riesgos y Legal deben ratificar o retirar estas variables.

<a id="figura-4-8"></a>

**Figura 4.8.** Ciclo de vida de un modelo predictivo, del entrenamiento al retiro.

![Figura 4.8. Ciclo de vida de un modelo predictivo, del entrenamiento al retiro.](img/fig-4.8-ciclo-vida-modelo.png)

## 4.6. Fuentes y Trazabilidad Financiera

Las fórmulas y los parámetros del motor provienen de los libros de cálculo de la cooperativa. Este documento prevalece cuando un libro lo contradice.

<a id="tabla-4-2"></a>

**Tabla 4.2.** Fuentes financieras y su uso en el sistema.

| Fuente | Qué aporta | Cómo se usa | Diferencias con el sistema |
| :--- | :--- | :--- | :--- |
| **Módulo Scoring, Pricing y RAROC v15.0** | Coeficientes del GLM, piso INEC, 5 C's, LGD, pricing y conversión TEA a TNA. | `MotorScoring`. Las pruebas comparan los resultados con las celdas del libro. | El libro llama «prima RAROC» a un margen fijo. El sistema separa margen y RAROC ([Sección 4.3](#43-metodología-de-evaluación-kiss-glm-v15-de-la-cooperativa)). |
| **Módulo Nanocrédito Digital v2** | Filtros, puntaje, niveles Oro, Plata y Bronce, y backtesting. | `MotorNanocredito` y `BacktestingNano`. Los parámetros están en Oracle (producto 25). | El libro mezcla la PD 50/50 y puntúa biometría. El sistema usa 60/40 con ambas PD y prescinde de biometría. |
| **Consolidado de préstamos** | Historial de operaciones de crédito. | Solo para validar modelos, en local y sin identificadores. | Contiene datos personales: no se guarda en el repositorio ni en las imágenes. |

Los libros no traen tres parámetros: la tasa del seguro de desgravamen, el capital económico con su costo, y la antigüedad mínima para el Nanocrédito. Cada valor se registra con versión, vigencia, documento de respaldo y doble control. Su origen es `OFICIAL` o `SINTETICO_UAT`, y el segundo nunca se usa en producción.

## 4.7. Variables Alternativas y Socios sin Historial en el Buró

> **Ver también:** [Motor de scoring (figura 4.7)](#figura-4-7) · [SD-03 (secuencia)](7-vista-de-procesos#sd-03-evaluación-y-cálculo-del-score-cu-03) · [Variables que usa cada motor (tabla 10.2)](10-vista-de-datos#tabla-10-2)

El proyecto busca evaluar mejor a microempresarios y comerciantes que el buró refleja mal. Hoy el sistema automatiza y ordena la metodología vigente de la cooperativa, pero todavía no demuestra que reduzca los rechazos innecesarios: usa pocas variables alternativas y su aporte no está medido.

<a id="tabla-4-3"></a>

**Tabla 4.3.** Variables alternativas: qué hay, qué se usa y qué falta.

| Categoría | Datos que ya se guardan | Uso actual en el score | Qué falta |
| :--- | :--- | :--- | :--- |
| **Comportamiento transaccional** | Saldos, créditos anteriores y cancelados, mora histórica y comportamiento de pago (`tb_datos_internos`). | Créditos cancelados. La mora propia vigente es un filtro. La mora histórica y los saldos no puntúan. | Movimientos de cuenta: frecuencia de depósitos, variación del saldo y estacionalidad. |
| **Estabilidad de la actividad** | Tiempo en la actividad y en el mercado, ventas anuales, local propio, trabajadores y afiliación (`tb_actividad_economica`). | Tiempo en la actividad, perfil laboral e ingresos diversificados. | Historial con estos campos y su resultado de pago, para estimar el peso de los que no puntúan. |
| **Patrones regionales** | Provincia, cantón y parroquia del socio y del negocio. | Solo la provincia, en el candidato no aprobado. | Indicadores económicos por cantón o parroquia, con análisis de equidad. La provincia sola no los sustituye. |

Los pesos de las variables nuevas no se inventan: se estiman con datos históricos de la cooperativa. El camino previsto es ampliar el GLM v15, que es explicable, y comparar AUC y calibración con y sin las variables alternativas, en general y en el segmento de negocio propio.

- **Respuesta de AVAL:** un score positivo permite derivar la PD del buró. Un 404 de socio desconocido o un score `null` indican ausencia de historial. El vector también normaliza el 0 numérico a `null` hasta que AVAL confirme su significado. La consulta conserva el dato recibido ([Tabla 10.2](10-vista-de-datos#tabla-10-2)).
- **Socio sin historial en el buró:** si AVAL no tiene score del socio, el sistema no supone uno. Primero se aplican los filtros objetivos (edad, mora, listas, capacidad, endeudamiento y elegibilidad), que siguen rechazando aunque una póliza cubra el monto. Si los pasa, el dictamen es Sujeto a Verificación: nunca se aprueba de forma automática ni se rechaza por riesgo. En el KISS la PD maestra usa solo la PD interna. Decisión: [ADR 0008](5-decisiones-arquitectonicas#tabla-5-1).
- **Nanocrédito sin historial:** su PD sale de un puntaje en el que el buró vale 40 de 100, así que sin buró la PD, el score, la categoría y la TNA óptima quedan no determinados. La capacidad se valida con el flujo. El comité ve el puntaje parcial sobre 60. El límite de capital en USD (`cupo.flujo`) es el mayor valor presente entre niveles, sin asignar uno. Se usa la cuota de cada nivel (ingreso por factor de flujo), la tasa del perfil y el menor plazo entre el pedido y el máximo del nivel, con redondeo al dólar. Usar otra PD exige una calibración aprobada por Riesgos.
- **Póliza autoliquidable:** en KISS con historial, la cobertura back-to-back permite aprobar aunque falle la capacidad. Sin historial esta excepción no opera. Riesgos debe ratificar la diferencia.
- **Buró sin respuesta:** no equivale a no tener historial. La consulta falla con un error, la solicitud conserva su etapa y el analista la repite.
- **Decisión pendiente de Riesgos:** reducir el peso del buró cuando el historial es corto, o dar al socio sin historial un cupo inicial automático, cambia la fórmula 60/40. Requiere una política y parámetros aprobados; el sistema no lo aplica.

---

[← 3. Objetivos y Restricciones](3-objetivos-y-restricciones) · [Inicio](Home) · [5. Decisiones Arquitectónicas →](5-decisiones-arquitectonicas)
