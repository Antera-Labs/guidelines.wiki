# 7. VISTA DE PROCESOS

**En esta página**

- [7.1. Visión General](#71-visión-general)
- [7.2. Procesos y Flujos Clave (Diagramas de Secuencia)](#72-procesos-y-flujos-clave-diagramas-de-secuencia)
  - [SD-00: Vista General del Ciclo de Vida del Otorgamiento de Crédito](#sd-00-vista-general-del-ciclo-de-vida-del-otorgamiento-de-crédito)
  - [SD-01: Solicitud y Captación (CU-01)](#sd-01-solicitud-y-captación-cu-01)
  - [SD-02: Recolección y Consolidación de Datos (CU-02)](#sd-02-recolección-y-consolidación-de-datos-cu-02)
  - [SD-03: Evaluación y Cálculo del Score (CU-03)](#sd-03-evaluación-y-cálculo-del-score-cu-03)
  - [SD-04: Decisión Crediticia (CU-04)](#sd-04-decisión-crediticia-cu-04)
  - [SD-05: Formalización y Desembolso (CU-05)](#sd-05-formalización-y-desembolso-cu-05)
  - [SD-06: Seguimiento y Cobranza (CU-06)](#sd-06-seguimiento-y-cobranza-cu-06)
- [7.3. Concurrencia, Sincronización y Control del Flujo](#73-concurrencia-sincronización-y-control-del-flujo)
- [7.4. Interfaces de la CoreAPI Invocadas en los Flujos](#74-interfaces-de-la-coreapi-invocadas-en-los-flujos)

## 7.1. Visión General

La Vista de Procesos aborda el comportamiento dinámico en tiempo de ejecución, la concurrencia y la sincronización de tareas asíncronas durante el ciclo de vida del otorgamiento de crédito. Se modela con **siete diagramas de secuencia UML**: un diagrama de vista general (**SD-00**) y un diagrama por cada etapa del flujo de valor crediticio (**SD-01 a SD-06**). Cada diagrama se traza a los casos de uso CU-01 a CU-06 ([Vista de Casos de Uso](4-vista-de-casos-de-uso)), a los paquetes de clases DC-01 a DC-06 ([Vista Lógica](6-vista-logica)) y a las capacidades de negocio F1.1 a F6.3.

Los participantes respetan el patrón Borde-Control-Entidad (BCE) de la Vista Lógica. Los diagramas usan los nombres del código: «actor» (socio, asesor y personal de crédito), «boundary» (`web-trx` en Angular, `app-socio` en React PWA, los controladores REST y los clientes de integración), «control» (`SolicitudServicio`, `ConsentimientoServicio`, `EvaluacionServicio`, `MotorScoring`, `MotorNanocredito`, `CarteraServicio`, `ReporteServicio`, `ContabilidadServicio` y `Programador`) y «database» (Oracle `SCORE_PJL`, con el paquete `PKG_CREDITO`). Los textos de esta sección citan también las clases de dominio; la [Tabla 6.1](6-vista-logica#tabla-6-1) da la equivalencia. El «`GuardrailLOPDP`» del dominio corresponde a `ConsentimientoServicio` y a la verificación que hace `SolicitudServicio`. Toda interacción de una interfaz con el dominio pasa por la CoreAPI (`/api/v1`); ninguna interfaz invoca directamente a un sistema externo.

La notación distingue mensajes síncronos (flecha de punta llena), mensajes asíncronos (flecha abierta) y retornos (línea discontinua), y utiliza los fragmentos combinados **alt** (alternativa), **opt** (opcional, asociado a las relaciones «extend» de los casos de uso), **par** (paralelo), **loop** (repetición) y **break** (interrupción del flujo). Los principios de ejecución que se repiten en todos los diagramas son:

- **Consentimiento LOPDP previo:** el `GuardrailLOPDP` registra el consentimiento y la huella SHA-256 de su firma antes de registrar la solicitud (SD-01). El tránsito va cifrado con TLS; el cifrado en reposo (TDE) es [Objetivo] ([Sección 12.2](12-seguridad#122-seguridad-de-aplicaciones-web-owasp-owasp-top-10-web-2021)). El consentimiento se vuelve a verificar antes de consultar el buró (SD-02); sin consentimiento la CoreAPI responde 403 y el flujo se detiene.
- **Encadenamiento por eventos:** cada etapa entrega un resultado que habilita la siguiente; en particular, el evento «`DatosConsolidados`» de SD-02 dispara automáticamente SD-03, sin que el analista inicie ni calcule el modelo.
- **Pasos automáticos:** integración y limpieza de datos (CU-2.3), toda la evaluación y cálculo del score (CU-3.1 a CU-3.4), la evaluación en matriz de decisión (CU-4.1), el monitoreo de cartera (CU-6.1) y el cálculo de provisiones (CU-6.3) se ejecutan sin intervención humana; las personas intervienen en captación, comité, definición de condiciones, formalización y cobranza.
- **Concurrencia:** las consultas al buró de crédito y a la central de riesgos SB/SEPS se ejecutan en paralelo (SD-02), y el monitoreo de cartera se ejecuta en un ciclo programado por el scheduler de la CoreAPI (SD-06).
- **Trazabilidad y auditoría:** la solicitud, el expediente, el dictamen, las actas de comité, las alertas y las provisiones quedan persistidos en sus repositorios, con log de auditoría en Oracle (`SCORE_PJL`).
- **Evento y dato en la misma transacción:** los eventos de negocio se guardan en la bandeja `INT_MENSAJE_SALIDA` junto con el dato que los origina y se envían después, con reintentos. Si el ESB no responde, el crédito no se pierde ni se duplica.
- **Recuperación:** si `core-api` cae entre la consolidación y la evaluación, el programador retoma la solicitud pendiente. La evaluación es idempotente. Un fallo no transitorio se intenta tres veces. Después espera a que el analista corrija la causa y repita la validación de datos externos.

## 7.2. Procesos y Flujos Clave (Diagramas de Secuencia)

La [Tabla 7.1](#tabla-7-1) resume qué cubre cada diagrama, con qué elementos de las demás vistas se relaciona y cómo se encadena con el siguiente. A continuación se describe cada diagrama y se presenta su figura.

<a id="tabla-7-1"></a>

**Tabla 7.1.** Trazabilidad de los diagramas de secuencia

| Diagrama | Etapa y casos de uso | Paquete de clases y capacidades | Inicio → resultado / siguiente flujo |
| :--- | :--- | :--- | :--- |
| **[SD-00](#sd-00-vista-general-del-ciclo-de-vida-del-otorgamiento-de-crédito)** | Vista general del flujo · Etapas 1 a 6 (CU-01 a CU-06) | DC-00 · Vista de Procesos 7.2 | Solicitud del socio con consentimiento → dictamen, desembolso, alertas, provisiones y cobranza. |
| **[SD-01](#sd-01-solicitud-y-captación-cu-01)** | Solicitud y captación (CU-1.1, CU-1.2, CU-1.3) | DC-01 `pkg_01_solicitud_captacion` · F1.1, F1.2, F1.3 | ClienteSolicitante solicita el crédito → expediente completo; habilita SD-02. |
| **[SD-02](#sd-02-recolección-y-consolidación-de-datos-cu-02)** | Recolección y consolidación de datos (CU-2.1, CU-2.2, CU-2.3) | DC-02 `pkg_02_recoleccion_consolidacion` · F2.1, F2.2, F2.3 | AnalistaCreditoDatos solicita la recolección → datos consolidados; el evento «`DatosConsolidados`» dispara SD-03. |
| **[SD-03](#sd-03-evaluación-y-cálculo-del-score-cu-03)** | Evaluación y cálculo del score, automático (CU-3.1 a CU-3.4) | DC-03 `pkg_03_evaluacion_calculo_score` · F3.1, F3.2, F3.3 | Evento «`DatosConsolidados`» → evaluación explicada, con score y categoría solo si hay PD; habilita SD-04. |
| **[SD-04](#sd-04-decisión-crediticia-cu-04)** | Decisión crediticia (CU-4.1, CU-4.2, CU-4.3) | DC-04 `pkg_04_decision_crediticia` · F4.1, F4.2, F4.3 | Resultado de SD-03 → dictamen final y condiciones aprobadas; habilita SD-05. |
| **[SD-05](#sd-05-formalización-y-desembolso-cu-05)** | Formalización y desembolso (CU-5.1, CU-5.2, CU-5.3) | DC-05 `pkg_05_formalizacion_desembolso` · F5.1, F5.2, F5.3 | OficialOperaciones valida expediente, instrumenta/firma con el socio y desembolsa; JefeAgencia legaliza pagarés → crédito activo en cartera; habilita SD-06. |
| **[SD-06](#sd-06-seguimiento-y-cobranza-cu-06)** | Seguimiento y cobranza (CU-6.1, CU-6.2, CU-6.3) | DC-06 `pkg_06_seguimiento_cobranza` · F6.1, F6.2, F6.3 | Scheduler de cierre diario → score de comportamiento, alertas, gestión de cobranza y provisiones contables. |

### SD-00: Vista General del Ciclo de Vida del Otorgamiento de Crédito

> **Ver también:** [Figura 7.0](#figura-7-0) · [Flujo de valor (figura 4.0)](4-vista-de-casos-de-uso#figura-4-0) · [Clases DC-00](6-vista-logica#figura-6-0)

Resume de extremo a extremo el flujo de valor: el socio o el asesor, el personal de crédito, las interfaces, los servicios de `core-api`, `scoring-ml`, los sistemas externos y Oracle (`SCORE_PJL`). La CoreAPI orquesta todos los mensajes y cada etapa referencia su diagrama detallado (SD-01 a SD-06).

- **Etapa 1:** el socio ingresa sus datos y el consentimiento; la interfaz invoca `POST /api/v1/solicitudes`; la CoreAPI verifica el consentimiento, valida identidad (KYC) y listas PLA/FT, registra la solicitud y el expediente digital en Oracle (`SCORE_PJL`) y responde 201 Created con el `idSolicitud`.
- **Etapa 2:** la CoreAPI consulta historial, saldos y pagos en el Core Bancario y el buró y la central de riesgos SB/SEPS; integra, depura, imputa y normaliza los datos y publica las variables alternativas en `tb_feature_vector_local` en Oracle.
- **Etapa 3.** Se aplican filtros y capacidad. Solo con PD válida se calculan el score y la categoría A–E ([Sección 4.7](4-vista-de-casos-de-uso#47-variables-alternativas-y-socios-sin-historial-en-el-buró)).
- **Etapa 4:** la matriz de decisión genera el dictamen, que se registra con log de auditoría; la interfaz recibe el JSON con score si existe, dictamen y explicabilidad. En el fragmento **opt** [dictamen = Verificación o monto alto] el comité registra su fallo (`PUT /api/v1/decisiones/{id}/comite/fallo`); luego se definen tasa, plazo, cupo y garantías (`PUT /api/v1/decisiones/{id}/condiciones`).
- **Etapa 5:** el socio firma contrato y pagaré, el personal autoriza el desembolso (`POST /api/v1/desembolsos`) y el Core Bancario acredita los fondos y entrega el comprobante y el cronograma.
- **Etapa 6:** en un **loop** periódico (cierre diario / mensual) se lee la cartera activa, se calculan el score de comportamiento, las alertas tempranas y las provisiones (PD × LGD × EAD), se registran en Oracle (`SCORE_PJL`) y se notifican para la gestión de cobranza.

<a id="figura-7-0"></a>

**Figura 7.0.** SD-00: Vista general — ciclo de vida del otorgamiento de crédito

![Figura 7.0. SD-00: Vista general — ciclo de vida del otorgamiento de crédito](img/fig-7.0-sd-00.png)

### SD-01: Solicitud y Captación (CU-01)

> **Ver también:** [Figura 7.1](#figura-7-1) · [Caso de uso CU-01](4-vista-de-casos-de-uso#cu-01-solicitud-y-captación) · [Clases DC-01](6-vista-logica#figura-6-1) · [Diccionario de la etapa 1](6-vista-logica#etapa-1-solicitud-y-captación-dc-01--cu-01)

Participan el socio o el asesor, la interfaz (`web-trx` o `app-socio`), `SolicitudController`, `SolicitudServicio`, `ConsentimientoServicio`, `ServiciosExternosCliente` (Registro Civil y listas PLA/FT), `NubePrivadaCliente` (expediente digital) y Oracle.

- **CU-1.1 Recepción de solicitud (F1.1):** el cliente invoca `solicitarCredito(monto, plazo, destino)`; el asesor ejecuta la recepción y la interfaz envía `POST /api/v1/solicitudes`. El `GuardrailLOPDP` registra el consentimiento, con su finalidad y la huella de la firma. Fragmento **alt**: con consentimiento, `RecepcionDeSolicitud` registra los datos del cliente, define monto y plazo, registra el destino, almacena en `BDSolicitudes` y devuelve el `idRecepcionSolicitud` (201 Created, habilita KYC); sin consentimiento LOPDP la respuesta es 403 · consentimiento requerido.
- **CU-1.2 Validación de identidad KYC (F1.2):** `POST /api/v1/solicitudes/{id}/kyc`. `ValidacionDeIdentidadKYC` verifica cédula y datos civiles con el `ServicioRegistroCivil` y consulta listas restrictivas PLA/FT con el OficialCumplimientoPLAFT. Fragmento **alt**: identidad válida y sin coincidencias → 200 OK, habilita la recolección documental; identidad no válida o coincidencia en listas → 422, solicitud bloqueada y derivada a Cumplimiento.
- **CU-1.3 Recolección documental (F1.3):** el cliente carga sus archivos (`POST /api/v1/solicitudes/{id}/documentos`); `RecoleccionDocumental` recolecta ingresos y roles de pago, recibe declaraciones tributarias y, en el fragmento **opt** «extend» [existen respaldos o garantías], registra respaldos y garantías con su tipo y su valor; almacena en el `RepositorioExpedienteDigital` y responde 201 Created. El expediente completo habilita SD-02.

<a id="figura-7-1"></a>

**Figura 7.1.** SD-01: Etapa 1 — Solicitud y captación

![Figura 7.1. SD-01: Etapa 1 — Solicitud y captación](img/fig-7.1-sd-01.png)

### SD-02: Recolección y Consolidación de Datos (CU-02)

> **Ver también:** [Figura 7.2](#figura-7-2) · [Caso de uso CU-02](4-vista-de-casos-de-uso#cu-02-recolección-y-consolidación-de-datos) · [Clases DC-02](6-vista-logica#figura-6-2) · [Diccionario de la etapa 2](6-vista-logica#etapa-2-recolección-y-consolidación-de-datos-dc-02--cu-02)

Participan AnalistaCreditoDatos, `SolicitudController`, `SolicitudServicio`, `EvaluacionServicio`, `CoreBancarioCliente`, `ServiciosExternosCliente`, `BandejaSalida` y Oracle.

- **CU-2.1 Recolectar datos internos (F2.1):** `POST /api/v1/solicitudes/{id}/datos-internos`. `RecoleccionDatosInternos` consulta el historial con la entidad en el Core Bancario (historial, saldos, pagos), evalúa saldos y ahorros, analiza el comportamiento de pago interno y devuelve el `idRecoleccionInterna`.
- **CU-2.2 Consultar datos externos (F2.2):** `POST /api/v1/solicitudes/{id}/datos-externos`. El `GuardrailLOPDP` verifica el consentimiento para la consulta al buró; `ConsultaDatosExternos` ejecuta en un fragmento **par** la consulta al buró de crédito y a la central de riesgos SB/SEPS, recibe el reporte de buró y la calificación SB/SEPS y devuelve el `idConsultaExterna`.
- **CU-2.3 Integrar y limpiar datos (F2.3, automático):** `integrar(idRecoleccionInterna, idConsultaExterna)` depura registros e inconsistencias, imputa valores faltantes (**opt** «extend» [existen valores faltantes]) y normaliza y estandariza las variables; el `MotorIntegracionDatos` persiste los datos consolidados y se devuelve el `idIntegracionLimpieza`. El evento «`DatosConsolidados`» dispara SD-03 automáticamente.

<a id="figura-7-2"></a>

**Figura 7.2.** SD-02: Etapa 2 — Recolección y consolidación de datos

![Figura 7.2. SD-02: Etapa 2 — Recolección y consolidación de datos](img/fig-7.2-sd-02.png)

### SD-03: Evaluación y Cálculo del Score (CU-03)

> **Ver también:** [Figura 7.3](#figura-7-3) · [Caso de uso CU-03](4-vista-de-casos-de-uso#cu-03-evaluación-y-cálculo-del-score-híbrido) · [Clases DC-03](6-vista-logica#figura-6-3) · [Diccionario de la etapa 3](6-vista-logica#etapa-3-evaluación-y-cálculo-del-score-dc-03--cu-03)

Flujo completamente automático. Participan `EvaluacionServicio`, `ParametroServicio`, `MotorScoring`, `MotorNanocredito`, `ScoringMlCliente`, `scoring-ml` y Oracle. `EvaluacionServicio` lo inicia en `alConsolidar`, al recibir el evento «`DatosConsolidados`» después del commit; el analista no inicia ni calcula el modelo.

- **CU-3.1 Aplicar filtros de política knock-out (F3.1):** `FiltroPolitica` valida edad y capacidad mínima con las reglas y umbrales vigentes del `MotorReglasPoliticas`, verifica mora vigente y controla el umbral de sobreendeudamiento. Fragmento **break** [no supera filtros knock-out]: dictamen Rechazado (filtro de política), notificación de rechazo al analista y cierre de la solicitud, sin pasar por el comité. El motor guarda los indicadores disponibles de CU-3.2 a CU-3.4. Los rellenos técnicos se identifican en la [Sección 10.3](10-vista-de-datos#103-diccionarios-de-datos).
- **CU-3.2 Analizar capacidad de pago (F3.2):** `AnalisisCapacidadDePago` calcula el ratio cuota/ingreso, obtiene del `MotorFinancieroCapacidad` ingresos, cuotas y obligaciones, evalúa el nivel de endeudamiento, determina el flujo de caja disponible y devuelve los indicadores financieros.
- **CU-3.3 Aplicar modelo de scoring:** Con ambas PD, `core-api` combina 60 % interna y 40 % del buró. En KISS usa XGBoost si responde y el modelo está habilitado, o GLM v15 como respaldo. El Nanocrédito usa su propio motor. Fragmento **alt** [sin historial] ([Sección 4.7](4-vista-de-casos-de-uso#47-variables-alternativas-y-socios-sin-historial-en-el-buró)). En KISS la PD maestra es la interna. En Nanocrédito (`nano-digital-v2-sin-pd`) queda sin determinar. Los filtros obligatorios tienen precedencia. Solo si los supera, incluida la capacidad, el socio sin historial pasa a Sujeto a Verificación.
- **CU-3.4 Segmentar riesgo crediticio:** Solo con PD válida se calculan el score (0–1000), el corte y la categoría A–E. Sin PD, el analista recibe el estado, el motivo, los filtros y los datos disponibles para SD-04. El puntaje parcial sobre 60 no sustituye al score crediticio.

<a id="figura-7-3"></a>

**Figura 7.3.** SD-03: Etapa 3 — Evaluación y cálculo del score (automático)

![Figura 7.3. SD-03: Etapa 3 — Evaluación y cálculo del score (automático)](img/fig-7.3-sd-03.png)

### SD-04: Decisión Crediticia (CU-04)

> **Ver también:** [Figura 7.4](#figura-7-4) · [Caso de uso CU-04](4-vista-de-casos-de-uso#cu-04-decisión-crediticia) · [Clases DC-04](6-vista-logica#figura-6-4) · [Diccionario de la etapa 4](6-vista-logica#etapa-4-decisión-crediticia-dc-04--cu-04)

Participan AnalistaCredito, ComiteCredito, `DecisionController`, `EvaluacionServicio` (matriz), `SolicitudServicio` (comité y condiciones), `MotorScoring` y Oracle. Inicia cuando `EvaluacionServicio` guarda la evaluación de SD-03.

- **CU-4.1 Evaluar en matriz de decisión (F4.1, automático):** `EvaluacionMatrizDecision` evalúa el monto y el score cuando existe, obtiene la matriz y la política de riesgo, contrasta contra la política y genera el dictamen automático (Aprobado / Rechazado / Verificación), que llega al analista con su explicabilidad.
- **CU-4.2 Revisión manual / comité (F4.2):** fragmento **opt** «extend» [dictamen = Verificación (zona gris) o monto alto]. El analista deriva el caso (`POST /api/v1/decisiones/{id}/comite`), el comité lo recibe y emite su fallo (`PUT /api/v1/decisiones/{id}/comite/fallo`); `RevisionManualComite` analiza el caso, registra el acta en `BDResolucionesActasComite` y la CoreAPI ejecuta `actualizarDictamenFinal(fallo)`. Regla: el dictamen final es el fallo del comité si hubo revisión y, si no, el de la matriz; «Verificación» nunca llega a CU-4.3 sin fallo del comité.

Al aprobar, el comité debe respetar el monto solicitado y la capacidad. En Nanocrédito el límite evaluado es `cupo.flujo` sin historial o `cupo.final` con nivel. Se verifica también el flujo al plazo propuesto, la cuota respecto del ingreso y la carga total. La API rechaza los excesos (422) antes de guardar el fallo o cambiar la oferta.

- **CU-4.3 Definir condiciones:** Con aprobación final, `PUT /api/v1/decisiones/{id}/condiciones` permite fijar y ajustar monto, plazo y garantías dentro del monto aprobado y la capacidad, antes de aceptar o firmar. El Nanocrédito aprobado automáticamente genera su oferta por nivel, con la cuota y la carga ya verificadas al plazo ofrecido. Una verificación requiere fallo favorable. El rechazo cierra la solicitud.

La categoría A–E no fija la tasa. `MotorScoring.condiciones` toma el máximo entre tasa del producto y `pricing.tasaAplicable` × 100, redondeado hacia arriba a dos decimales. KISS aplica la fórmula de la [Sección 4.3](4-vista-de-casos-de-uso#43-metodología-de-evaluación-kiss-glm-v15-de-la-cooperativa). En Nanocrédito ambas tasas corresponden al perfil del producto 25. Su TNA óptima es solo una referencia y sin PD queda indeterminada.

<a id="figura-7-4"></a>

**Figura 7.4.** SD-04: Etapa 4 — Decisión crediticia

![Figura 7.4. SD-04: Etapa 4 — Decisión crediticia](img/fig-7.4-sd-04.png)

### SD-05: Formalización y Desembolso (CU-05)

> **Ver también:** [Figura 7.5](#figura-7-5) · [Caso de uso CU-05](4-vista-de-casos-de-uso#cu-05-formalización-y-desembolso) · [Clases DC-05](6-vista-logica#figura-6-5) · [Diccionario de la etapa 5](6-vista-logica#etapa-5-formalización-y-desembolso-dc-05--cu-05)

Participan SocioSolicitante, OficialOperaciones, JefeAgencia, `FormalizacionController`, `SolicitudServicio`, `ContabilidadServicio`, `PKG_CREDITO`, `CoreBancarioCliente` y Oracle.

- **CU-5.1 Validar expediente (F5.1):** OficialOperaciones verifica aprobación de fábrica/comité y revisa sin modificar la ficha del socio y declaraciones PEPS en `CoreCooperativa` (`POST /api/v1/formalizaciones/validar`); si hay inconsistencias devuelve al asesor.
- **CU-5.2 Instrumentar y firmar operación (F5.2), [socio acepta]:** `POST /api/v1/formalizaciones` registra la operación según tipo, emite contrato, pagaré, garantías y tabla de amortización en `SistemaContratosBDGarantias` y valida firmas con cédula; si el socio rechaza, `PATCH /api/v1/solicitudes/{id}` marca Desistida.
- **CU-5.3 Desembolsar y legalizar crédito (F5.3):** OficialOperaciones autoriza el desembolso (`POST /api/v1/desembolsos`), `CoreCooperativa` acredita fondos y debita valores. El evento del desembolso y su movimiento contable se guardan en la bandeja de salida, en la misma transacción. JefeAgencia realiza la legalización y carga de pagarés al cierre del día, habilitando SD-06.

<a id="figura-7-5"></a>

**Figura 7.5.** SD-05: Etapa 5 — Formalización y desembolso

![Figura 7.5. SD-05: Etapa 5 — Formalización y desembolso](img/fig-7.5-sd-05.png)

### SD-06: Seguimiento y Cobranza (CU-06)

> **Ver también:** [Figura 7.6](#figura-7-6) · [Caso de uso CU-06](4-vista-de-casos-de-uso#cu-06-seguimiento-y-cobranza) · [Clases DC-06](6-vista-logica#figura-6-6) · [Diccionario de la etapa 6](6-vista-logica#etapa-6-seguimiento-y-cobranza-dc-06--cu-06)

Participan AnalistaCarteraRiesgos, GestorCobranza, `CarteraController`, `Programador`, `CandadoProgramador`, `CarteraServicio`, `ReporteServicio`, `PKG_CREDITO` y Oracle.

- **CU-6.1 Monitorear cartera activa (F6.1, automático):** el `Programador` ejecuta el monitoreo diario, con un candado en Oracle para que solo lo haga una réplica, y en un fragmento **loop** [por cada crédito activo · cierre diario], calcula el score de comportamiento (`idCredito`), obtiene el comportamiento de pago, emite alertas tempranas de deterioro y las publica para la supervisión del analista de cartera.
- **CU-6.2 Ejecutar gestión de cobranza (F6.2):** fragmento **opt** [existen alertas de deterioro]. El analista asigna los casos (`POST /api/v1/cobranzas`) y el gestor ejecuta la gestión (`PUT /api/v1/cobranzas/{id}`): cobranza preventiva y temprana y, en el **opt** «extend» [la mora persiste sobre el umbral], cobranza judicial; el `SistemaCobranzaClienteDeudor` actualiza el estado de la cartera.
- **CU-6.3 Calcular provisiones contables (F6.3, automático):** `CalculoProvisionesContables` estima los parámetros PD, LGD y EAD, calcula la pérdida esperada (PD × LGD × EAD), registra las provisiones en el `SistemaContableBDProvisiones` y la CoreAPI publica el reporte de provisiones al analista. Después, `ReporteServicio` genera el reporte diario (`rep_diario`), que el analista consulta en `GET /api/v1/reportes/diarios`.

<a id="figura-7-6"></a>

**Figura 7.6.** SD-06: Etapa 6 — Seguimiento y cobranza

![Figura 7.6. SD-06: Etapa 6 — Seguimiento y cobranza](img/fig-7.6-sd-06.png)

## 7.3. Concurrencia, Sincronización y Control del Flujo

Los diagramas expresan la concurrencia y las decisiones en tiempo de ejecución mediante fragmentos combinados y eventos. La [Tabla 7.2](#tabla-7-2) reúne todos los puntos de control del flujo, con su condición de guarda y el efecto en la ejecución.

<a id="tabla-7-2"></a>

**Tabla 7.2.** Fragmentos combinados y eventos que controlan el flujo en tiempo de ejecución

| Diagrama | Fragmento / mecanismo | Condición (guarda) | Comportamiento en ejecución |
| :--- | :--- | :--- | :--- |
| SD-01 | **alt** | [consentimiento otorgado] / [sin consentimiento LOPDP] | Registra la solicitud (201 Created, habilita KYC) o responde 403 · consentimiento requerido. |
| SD-01 | **alt** | [identidad válida y sin coincidencias PLA/FT] / [identidad no válida o coincidencia en listas] | 200 OK y habilita la recolección documental, o 422 con la solicitud bloqueada y derivada a Cumplimiento. |
| SD-01 | **opt** «extend» | [existen respaldos o garantías] | Ejecuta `registrarRespaldosYGarantias()`. |
| SD-02 | **par** | [buró de crédito] ∥ [central de riesgos SB/SEPS] | Ambas consultas externas corren en paralelo; `ConsultaDatosExternos` espera las dos respuestas antes de devolver el `idConsultaExterna`. |
| SD-02 | **opt** «extend» | [existen valores faltantes] | Ejecuta `imputarValoresFaltantes()` antes de normalizar. |
| SD-02 → SD-03 | Evento «`DatosConsolidados`» | Datos consolidados persistidos | Dispara `EvaluacionServicio.alConsolidar` sin intervención del analista. |
| SD-03 | **break** | [no supera filtros knock-out] | Dictamen Rechazado (filtro de política) y notificación; la solicitud se cierra sin comité. Se guardan los indicadores disponibles para explicar el rechazo. |
| SD-04 | **opt** «extend» | [dictamen = Verificación (zona gris) o monto alto] | Revisión manual por el comité; el fallo reemplaza al dictamen de la matriz. |
| SD-04 | **alt** | [dictamen final = Aprobado] / [dictamen final = Rechazado] | Define tasa, plazo, cupo y garantías, o notifica el rechazo al solicitante. |
| SD-05 | **alt** | [cliente acepta] / [cliente rechaza] | Formalización y desembolso, o solicitud Desistida y fin del proceso. |
| SD-06 | **loop** (scheduler) | [por cada crédito activo · cierre diario] | Score de comportamiento y alertas tempranas por crédito. |
| SD-06 | **opt** / **opt** «extend» | [existen alertas de deterioro] / [la mora persiste sobre el umbral] | Cobranza preventiva y temprana; escala a cobranza judicial si la mora persiste. |
| SD-00 | **opt** y **loop** | [dictamen = Verificación o monto alto] · [periódico: cierre diario / mensual] | Resumen de los fragmentos de comité (SD-04) y de monitoreo periódico (SD-06). |
| SD-03 | **alt** | [modelo disponible y aprobado] / [sin respuesta en 3 s o no aprobado en producción] | PD interna de `scoring-ml` (XGBoost) o del respaldo KISS GLM v15. |
| SD-03 | **alt** | [el buró no tiene historial del socio] | KISS usa la PD interna. Nanocrédito queda sin PD, score ni categoría. Solo se deriva a verificación si supera los filtros ([Sección 4.7](4-vista-de-casos-de-uso#47-variables-alternativas-y-socios-sin-historial-en-el-buró)). |
| SD-03 | **alt** | [la cuota al plazo del nivel no cabe en los límites] | `MotorNanocredito` reduce el monto de la contraoferta. Si queda bajo el mínimo del producto, dictamen Rechazado por capacidad. |
| SD-03 | **Recuperación** | [la evaluación falla y se revierte] | La solicitud queda en 3.1 y el programador la retoma. Un fallo no transitorio se audita y se intenta hasta tres veces. |
| SD-05 y SD-06 | **Bandeja de salida** | Evento pendiente en `INT_MENSAJE_SALIDA` | El dato y su evento se guardan en la misma transacción. El envío al ESB es posterior y se reintenta. |
| SD-06 | **Candado del programador** | [fila de la tarea libre] | Con varias réplicas de `core-api`, solo una ejecuta cada tarea diaria; las demás la omiten. |

## 7.4. Interfaces de la CoreAPI Invocadas en los Flujos

Las interfaces Web Trx (Angular) y App del Socio (React PWA) se comunican únicamente con `core-api` (Groovy / Spring Boot) bajo el contrato formal `openapi-v1.yaml`. La [Tabla 7.3](#tabla-7-3) lista los endpoints presentes en los diagramas de secuencia en el orden del flujo de valor.

<a id="tabla-7-3"></a>

**Tabla 7.3.** Endpoints REST de la `core-api` (Groovy/Spring Boot) presentes en los diagramas de secuencia

| Método y recurso | Diagrama | Invocado desde | Propósito y respuesta |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/solicitudes` | SD-01, SD-00 | `InterfazCaptacion` | Registra la solicitud previa verificación del consentimiento LOPDP → 201 Created · `idSolicitud`, o 403. |
| `POST /api/v1/solicitudes/{id}/kyc` | SD-01 | `InterfazCaptacion` | Valida cédula y datos civiles (Registro Civil, sin biometría) y listas PLA/FT → 200 OK, o 422 (bloqueada / derivada a Cumplimiento). |
| `POST /api/v1/solicitudes/{id}/documentos` | SD-01 | `InterfazCaptacion` | Carga documental y expediente digital → 201 Created. |
| `POST /api/v1/solicitudes/{id}/datos-internos` | SD-02 | `InterfazAnalista` | Recolecta historial, saldos y pagos del Core Bancario → datos internos recolectados. |
| `POST /api/v1/solicitudes/{id}/datos-externos` | SD-02 | `InterfazAnalista` | Verifica consentimiento, consulta buró y SB/SEPS en paralelo e integra los datos → datos consolidados. |
| `POST /api/v1/decisiones/{id}/comite` | SD-04, SD-00 | `InterfazAnalista` | Deriva el caso a revisión manual / comité. |
| `PUT /api/v1/decisiones/{id}/comite/fallo` | SD-04 | `InterfazAnalista` (Comité) | Registra el fallo del comité y el acta → dictamen final. |
| `PUT /api/v1/decisiones/{id}/condiciones` | SD-04, SD-00 | `InterfazAnalista` | Define tasa, plazo, cupo y garantías → condiciones confirmadas. |
| `POST /api/v1/formalizaciones` | SD-05 | `InterfazOperaciones` | Firma de contrato y pagaré y constitución de garantías → habilita desembolso. |
| `POST /api/v1/desembolsos` | SD-05, SD-00 | `InterfazOperaciones` | Acredita fondos y genera la tabla de amortización → 201 Created. |
| `PATCH /api/v1/solicitudes/{id}` | SD-05 | `InterfazOperaciones` | Marca la solicitud como Desistida cuando el cliente rechaza las condiciones. |
| `POST /api/v1/cobranzas` | SD-06 | `InterfazCartera` | Asigna casos con alertas de deterioro a cobranza. |
| `PUT /api/v1/cobranzas/{id}` | SD-06 | `InterfazCartera` | Registra la gestión de cobranza → resultado de la gestión. |
| `GET /api/v1/reportes/diarios` y `/reportes/nanocredito/backtesting` | SD-06 | `InterfazCartera` | Consulta de los reportes de CU-6.3 ya generados. No ejecuta ningún cálculo de provisiones. |

La evaluación y cálculo del score (SD-03), la evaluación en matriz (CU-4.1), el monitoreo de cartera (CU-6.1) y el cálculo de provisiones (CU-6.3) no exponen endpoints propios: se ejecutan dentro de la CoreAPI, disparados por el evento «`DatosConsolidados`», por la recepción del resultado de scoring o por el scheduler. Los GET de reportes solo consultan resultados guardados.

---

[← 6. Vista Lógica](6-vista-logica) · [Inicio](Home) · [8. Vista de Implementación →](8-vista-de-implementacion)
