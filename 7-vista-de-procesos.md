# 7. VISTA DE PROCESOS

## 7.1. Visión General

La Vista de Procesos aborda el comportamiento dinámico en tiempo de ejecución, la concurrencia y la sincronización de tareas asíncronas durante el ciclo de vida del otorgamiento de crédito. Se modela con **siete diagramas de secuencia UML**: un diagrama de vista general (**SD-00**) y un diagrama por cada etapa del flujo de valor crediticio (**SD-01 a SD-06**). Cada diagrama se traza a los casos de uso CU-01 a CU-06 (Vista de Casos de Uso), a los paquetes de clases DC-01 a DC-06 (Vista Lógica) y a las capacidades de negocio F1.1 a F6.3.

Los participantes respetan el patrón Borde-Control-Entidad (BCE) de la Vista Lógica:

| Estereotipo | Participantes |
|---|---|
| **«actor» principal** | Socio, asesor y personal de crédito |
| **«actor» secundario / sistema externo** | Registro Civil, listas PLA/FT, buró de crédito, central de riesgos SB/SEPS, Core Bancario, sistemas de contratos, cobranza y contabilidad |
| **«boundary»** | Interfaces Next.js, Flutter y Streamlit |
| **«control»** | CoreAPI en FastAPI, GuardrailLOPDP y motores de reglas, financiero, de scoring LLM + RAG, de matriz de decisión y de segmentación |
| **«entity»** | Clases de dominio de los diagramas DC |
| **«database»** | PostgreSQL, Feature Store en Redis y repositorios de cada etapa |

Toda interacción de una interfaz con el dominio pasa por la CoreAPI mediante la API REST `/api/v1`; ninguna interfaz invoca directamente a una entidad o a un sistema externo.

La notación distingue mensajes síncronos (flecha de punta llena), mensajes asíncronos (flecha abierta) y retornos (línea discontinua), y utiliza los fragmentos combinados **alt** (alternativa), **opt** (opcional, asociado a las relaciones «extend» de los casos de uso), **par** (paralelo), **loop** (repetición) y **break** (interrupción del flujo). Los principios de ejecución que se repiten en todos los diagramas son:

- **Consentimiento LOPDP previo:** el GuardrailLOPDP registra el consentimiento y cifra los datos antes de registrar la solicitud (SD-01) y vuelve a verificarlo antes de consultar el buró (SD-02); sin consentimiento la CoreAPI responde 403 y el flujo se detiene.
- **Encadenamiento por eventos:** cada etapa entrega un resultado que habilita la siguiente; en particular, el evento «DatosConsolidados» de SD-02 dispara automáticamente SD-03, sin que el analista inicie ni calcule el modelo.
- **Pasos automáticos:** integración y limpieza de datos (CU-2.3), toda la evaluación y cálculo del score (CU-3.1 a CU-3.4), la evaluación en matriz de decisión (CU-4.1), el monitoreo de cartera (CU-6.1) y el cálculo de provisiones (CU-6.3) se ejecutan sin intervención humana; las personas intervienen en captación, comité, definición de condiciones, formalización y cobranza.
- **Concurrencia:** las consultas al buró de crédito y a la central de riesgos SB/SEPS se ejecutan en paralelo (SD-02), y el monitoreo de cartera se ejecuta en un ciclo programado por el scheduler de la CoreAPI (SD-06).
- **Trazabilidad y auditoría:** la solicitud, el expediente, el dictamen, las actas de comité, las alertas y las provisiones quedan persistidos en sus repositorios, con log de auditoría en PostgreSQL.

## 7.2. Procesos y Flujos Clave (Diagramas de Secuencia)

La Tabla 7.1 resume qué cubre cada diagrama, con qué elementos de las demás vistas se relaciona y cómo se encadena con el siguiente.

**Tabla 7.1.** Trazabilidad de los diagramas de secuencia

| Diagrama | Etapa y casos de uso | Paquete de clases y capacidades | Inicio → resultado / siguiente flujo |
|---|---|---|---|
| **SD-00** | Vista general del flujo · Etapas 1 a 6 (CU-01 a CU-06) | DC-00 · Vista de Procesos 7.2 | Solicitud del socio con consentimiento → dictamen, desembolso, alertas, provisiones y cobranza (43 mensajes). |
| **SD-01** | Solicitud y captación (CU-1.1, CU-1.2, CU-1.3) | DC-01 `pkg_01_solicitud_captacion` · F1.1, F1.2, F1.3 | ClienteSolicitante solicita el crédito → expediente completo; habilita SD-02. |
| **SD-02** | Recolección y consolidación de datos (CU-2.1, CU-2.2, CU-2.3) | DC-02 `pkg_02_recoleccion_consolidacion` · F2.1, F2.2, F2.3 | AnalistaCreditoDatos solicita la recolección → datos consolidados; el evento «DatosConsolidados» dispara SD-03. |
| **SD-03** | Evaluación y cálculo del score, automático (CU-3.1 a CU-3.4) | DC-03 `pkg_03_evaluacion_calculo_score` · F3.1, F3.2, F3.3 | Evento «DatosConsolidados» → PD, Score (0–1000), categoría A–E y explicación; habilita SD-04. |
| **SD-04** | Decisión crediticia (CU-4.1, CU-4.2, CU-4.3) | DC-04 `pkg_04_decision_crediticia` · F4.1, F4.2, F4.3 | `recibirResultadoScoring(score, categoría)` → dictamen final y condiciones aprobadas; habilita SD-05. |
| **SD-05** | Formalización y desembolso (CU-5.1, CU-5.2) | DC-05 `pkg_05_formalizacion_desembolso` · F5.1, F5.2 | OficialOperaciones presenta condiciones y contrato → crédito activo en cartera; habilita SD-06. |
| **SD-06** | Seguimiento y cobranza (CU-6.1, CU-6.2, CU-6.3) | DC-06 `pkg_06_seguimiento_cobranza` · F6.1, F6.2, F6.3 | Scheduler de cierre diario → score de comportamiento, alertas, gestión de cobranza y provisiones contables. |

---

### SD-00: Vista General del Ciclo de Vida del Otorgamiento de Crédito

Resume de extremo a extremo el flujo de valor con diez participantes: Socio / Asesor de Negocios, Personal de crédito (analistas, comité, oficial y gestor), la Interfaz (Next.js, Flutter, Streamlit), la CoreAPI (FastAPI), el GuardrailLOPDP, los servicios externos (Registro Civil, PLA/FT, buró y SB/SEPS), el Core Bancario, el Feature Store (Redis), el MotorScoringLLMRAG y PostgreSQL. La CoreAPI orquesta todos los mensajes y cada etapa referencia su diagrama detallado (ref SD-01 a SD-06).

- **Etapa 1 (mensajes 1–8):** el socio ingresa sus datos y el consentimiento; la interfaz invoca `POST /api/v1/solicitudes`; la CoreAPI verifica consentimiento y cifrado con el GuardrailLOPDP, valida identidad (KYC) y listas PLA/FT, registra la solicitud y el expediente digital en PostgreSQL y responde `201 Created` con el `idSolicitud`.
- **Etapa 2 (9–14):** la CoreAPI consulta historial, saldos y pagos en el Core Bancario y el buró y la central de riesgos SB/SEPS; integra, depura, imputa y normaliza los datos y publica las variables alternativas en el Feature Store.
- **Etapa 3 (15–21):** aplica filtros knock-out y capacidad de pago, obtiene el feature vector (histórico socioeconómico), el MotorScoringLLMRAG devuelve la PD, el Score (0–1000) y la explicación (RAG), y se segmenta el riesgo A–E con los cut-offs oficiales.
- **Etapa 4 (22–29):** la matriz de decisión genera el dictamen, que se registra con log de auditoría; la interfaz recibe el JSON con score, dictamen y explicabilidad. En el fragmento `opt [dictamen = Verificación o monto alto]` el comité registra su fallo (`POST /api/v1/decisiones/{id}/comite`); luego se definen tasa, plazo, cupo y garantías (`PUT /api/v1/decisiones/{id}/condiciones`).
- **Etapa 5 (30–36):** el socio firma contrato y pagaré, el personal autoriza el desembolso (`POST /api/v1/desembolsos`) y el Core Bancario acredita los fondos y entrega el comprobante y el cronograma.
- **Etapa 6 (37–43):** en un loop periódico (cierre diario / mensual) se lee la cartera activa, se calculan el score de comportamiento, las alertas tempranas y las provisiones (PD × LGD × EAD), se registran en PostgreSQL y se notifican para la gestión de cobranza.

**Figura 7.0.** SD-00: Vista general — ciclo de vida del otorgamiento de crédito

```mermaid
sequenceDiagram
    autonumber
    actor Socio as Socio / Asesor<br/>de Negocios
    actor Personal as Personal de crédito<br/>(Analistas · Comité ·<br/>Oficial · Gestor)
    participant Interfaz as «boundary»<br/>Interfaz<br/>(Next.js · Flutter · Streamlit)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI)
    participant LOPDP as «control»<br/>:GuardrailLOPDP
    participant Ext as «sistema externo»<br/>Servicios externos<br/>(Registro Civil · PLA/FT ·<br/>Buró · SB/SEPS)
    participant CoreBanc as «sistema externo»<br/>Core Bancario<br/>(datos · cuentas · cartera)
    participant FS as «database»<br/>Feature Store (Redis)<br/>Variables alternativas
    participant Motor as «control»<br/>MotorScoringLLMRAG<br/>(análisis y explicación)
    participant DB as «database»<br/>PostgreSQL<br/>Entidades · Auditoría

    Note over Socio,DB: Etapa 1 · Solicitud y captación ▸ ref SD-01 (CU-01)
    Socio->>Interfaz: ingresa datos del solicitante + consentimiento
    Interfaz->>CoreAPI: POST /api/v1/solicitudes
    CoreAPI->>LOPDP: verificar consentimiento y cifrado LOPDP
    LOPDP-->>CoreAPI: consentimiento válido
    CoreAPI->>Ext: validar identidad (KYC) y listas PLA/FT
    Ext-->>CoreAPI: identidad verificada
    CoreAPI->>DB: registrar solicitud y expediente digital
    CoreAPI-->>Interfaz: 201 Created · idSolicitud

    Note over Socio,DB: Etapa 2 · Recolección y consolidación de datos ▸ ref SD-02 (CU-02)
    CoreAPI->>CoreBanc: consultar historial, saldos y pagos internos
    CoreBanc-->>CoreAPI: datos internos
    CoreAPI->>Ext: consultar buró y central de riesgos SB/SEPS
    Ext-->>CoreAPI: antecedentes externos
    CoreAPI->>CoreAPI: integrar, depurar, imputar y normalizar
    CoreAPI->>FS: publicar variables alternativas

    Note over Socio,DB: Etapa 3 · Evaluación y cálculo del score (automático) ▸ ref SD-03 (CU-03)
    CoreAPI->>CoreAPI: filtros knock-out y capacidad de pago (motores de reglas y financiero)
    CoreAPI->>FS: obtener feature vector
    FS-->>CoreAPI: feature vector (histórico socioeconómico)
    CoreAPI->>CoreAPI: aplicar modelo de scoring (CU-3.3)
    CoreAPI->>Motor: ejecutar scoring automático (LLM + RAG)
    Motor-->>CoreAPI: PD · Score 0–1000 · explicación (RAG)
    Note right of Motor: CU-3.3: el Motor de Scoring LLM + RAG<br/>ejecuta la inferencia, calcula la PD y la<br/>transforma a Score (0–1000). Ratios (CU-3.2)<br/>y cut-offs (CU-3.4) los aplican sus motores.
    CoreAPI->>CoreAPI: segmentar riesgo A–E (cut-offs oficiales)

    Note over Socio,DB: Etapa 4 · Decisión crediticia ▸ ref SD-04 (CU-04)
    CoreAPI->>CoreAPI: matriz de decisión → dictamen
    CoreAPI->>DB: registrar dictamen y log de auditoría
    CoreAPI-->>Interfaz: JSON: score + dictamen + explicabilidad
    Interfaz-->>Personal: muestra resultado
    opt dictamen = Verificación o monto alto
        Personal->>Interfaz: fallo del comité de crédito
        Interfaz->>CoreAPI: POST /api/v1/decisiones/{id}/comite
    end
    Personal->>Interfaz: definir tasa, plazo, cupo y garantías
    Interfaz->>CoreAPI: PUT /api/v1/decisiones/{id}/condiciones

    Note over Socio,DB: Etapa 5 · Formalización y desembolso ▸ ref SD-05 (CU-05)
    Socio->>Interfaz: firma contrato y pagaré
    Personal->>Interfaz: autoriza desembolso
    Interfaz->>CoreAPI: POST /api/v1/desembolsos
    CoreAPI->>CoreBanc: acreditar fondos + tabla de amortización
    CoreBanc-->>CoreAPI: comprobante · cronograma
    CoreAPI-->>Interfaz: desembolso confirmado
    Interfaz-)Socio: fondos + tabla de amortización

    Note over Socio,DB: Etapa 6 · Seguimiento y cobranza ▸ ref SD-06 (CU-06)
    loop periódico: cierre diario / mensual
        CoreAPI->>CoreBanc: leer cartera activa
        CoreBanc-->>CoreAPI: saldos y moras
        CoreAPI->>CoreAPI: score de comportamiento + alertas tempranas
        CoreAPI->>CoreAPI: provisiones (PD × LGD × EAD)
        CoreAPI->>DB: registrar alertas y provisiones
        CoreAPI-)Interfaz: notificar alertas y provisiones
        Interfaz-)Personal: gestión de cobranza
    end
```

---

### SD-01: Solicitud y Captación (CU-01)

Participan ClienteSolicitante, AsesorNegocios, InterfazCaptacion (Next.js / Flutter), CoreAPI, GuardrailLOPDP, RecepcionDeSolicitud, BDSolicitudes, ValidacionDeIdentidadKYC, ServicioBiometricoRegCivil, OficialCumplimientoPLAFT, RecoleccionDocumental y RepositorioExpedienteDigital.

- **CU-1.1 Recepción de solicitud (F1.1):** el cliente invoca `solicitarCredito(monto, plazo, destino)`; el asesor ejecuta la recepción y la interfaz envía `POST /api/v1/solicitudes`. El GuardrailLOPDP registra el consentimiento (idCliente, finalidad) y cifra los datos. Fragmento **alt**: con consentimiento, RecepcionDeSolicitud registra los datos del cliente, define monto y plazo, registra el destino, almacena en BDSolicitudes y devuelve el `idRecepcionSolicitud` (`201 Created`, habilita KYC); sin consentimiento LOPDP la respuesta es `403 · consentimiento requerido`.
- **CU-1.2 Validación de identidad KYC (F1.2):** `POST /api/v1/solicitudes/{id}/kyc`. ValidacionDeIdentidadKYC verifica cédula y biometría con el ServicioBiometricoRegCivil y consulta listas restrictivas PLA/FT con el OficialCumplimientoPLAFT. Fragmento **alt**: identidad válida y sin coincidencias → `200 OK`, habilita la recolección documental; identidad no válida o coincidencia en listas → `422`, solicitud bloqueada y derivada a Cumplimiento.
- **CU-1.3 Recolección documental (F1.3):** el cliente carga sus archivos (`POST /api/v1/solicitudes/{id}/documentos`); RecoleccionDocumental recolecta ingresos y roles de pago, recibe declaraciones tributarias y, en el fragmento **opt «extend»** [existen respaldos o garantías], registra respaldos y garantías; almacena en el RepositorioExpedienteDigital y responde `201 Created`. El expediente completo habilita SD-02.

**Figura 7.1.** SD-01: Etapa 1 — Solicitud y captación

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as ClienteSolicitante
    actor Asesor as AsesorNegocios
    participant Interfaz as «boundary»<br/>:InterfazCaptacion<br/>(Next.js / Flutter)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI)
    participant LOPDP as «control»<br/>:GuardrailLOPDP
    participant Recep as «entity»<br/>:RecepcionDeSolicitud
    participant BDSol as «database»<br/>BDSolicitudes
    participant KYC as «entity»<br/>:ValidacionDe<br/>IdentidadKYC
    participant Bio as «sistema externo»<br/>ServicioBiometrico<br/>RegCivil
    participant PLAFT as «actor secundario»<br/>OficialCumplimiento<br/>PLAFT
    participant RecDoc as «entity»<br/>:RecoleccionDocumental
    participant Repo as «database»<br/>RepositorioExpediente<br/>Digital

    Note over Cliente,Repo: CU-1.1 Recepción de solicitud · F1.1 Recepción y registro de solicitud
    Cliente->>Asesor: solicitarCredito(monto, plazo, destino)
    Asesor->>Interfaz: ejecutarRecepcionDeSolicitud()
    Interfaz->>CoreAPI: POST /api/v1/solicitudes
    CoreAPI->>LOPDP: registrarConsentimiento(idCliente, finalidad)
    LOPDP-->>CoreAPI: consentimiento válido · datos cifrados
    alt consentimiento otorgado
        CoreAPI->>Recep: registrarDatosDelCliente()
        Recep->>Recep: definirMontoYPlazo()
        Recep->>Recep: registrarDestinoDelCredito()
        Recep->>BDSol: almacenarRecepcionDeSolicitud()
        BDSol-->>Recep: true
        Recep-->>CoreAPI: idRecepcionSolicitud
        CoreAPI-->>Interfaz: 201 Created · habilita KYC
    else sin consentimiento LOPDP
        CoreAPI-->>Interfaz: 403 · consentimiento requerido
    end

    Note over Cliente,Repo: CU-1.2 Validación de identidad (KYC) · F1.2 Validación de identidad y cumplimiento
    Asesor->>Interfaz: iniciarValidacionIdentidadKYC()
    Interfaz->>CoreAPI: POST /api/v1/solicitudes/{id}/kyc
    CoreAPI->>KYC: verificarCedulaDeIdentidad()
    KYC->>Bio: procesarVerificacionCedulaYBiometria()
    Bio-->>KYC: cédula y biometría verificadas
    KYC->>KYC: validarBiometriaDelSolicitante()
    KYC->>KYC: consultarListasRestrictivasPLAFT()
    KYC->>PLAFT: ejecutarConsultaListasRestrictivasPLAFT()
    PLAFT-->>KYC: resultado PLA/FT
    KYC-->>CoreAPI: resultadoKYC
    alt identidad válida y sin coincidencias PLA/FT
        CoreAPI-->>Interfaz: 200 OK · habilita recolección documental
    else identidad no válida o coincidencia en listas
        CoreAPI-->>Interfaz: 422 · solicitud bloqueada / derivada a Cumplimiento
    end

    Note over Cliente,Repo: CU-1.3 Recolección documental · F1.3 Digitalización y carga documental
    Cliente->>Interfaz: realizarRecoleccionDocumental(archivos)
    Interfaz->>CoreAPI: POST /api/v1/solicitudes/{id}/documentos
    CoreAPI->>RecDoc: recolectarIngresosYRolesDePago()
    RecDoc->>RecDoc: recibirDeclaracionesTributarias()
    opt «extend» existen respaldos o garantías
        RecDoc->>RecDoc: registrarRespaldosYGarantias()
    end
    RecDoc->>Repo: almacenarRecoleccionDocumental()
    Repo-->>RecDoc: true
    RecDoc-->>CoreAPI: expediente completo
    CoreAPI-->>Interfaz: 201 Created
    Interfaz-->>Cliente: solicitud registrada
    Note over CoreAPI,LOPDP: Expediente completo → habilita SD-02 (CU-02)
```

---

### SD-02: Recolección y Consolidación de Datos (CU-02)

Participan AnalistaCreditoDatos, InterfazAnalista (Streamlit / Next.js), CoreAPI, GuardrailLOPDP, RecoleccionDatosInternos, CoreBancarioDatosInternos, ConsultaDatosExternos, BuroCentralRiesgosSBSEPS, IntegracionYLimpiezaDatos y MotorIntegracionDatos.

- **CU-2.1 Recolectar datos internos (F2.1):** `POST /api/v1/solicitudes/{id}/datos-internos`. RecoleccionDatosInternos consulta el historial con la entidad en el Core Bancario (historial, saldos, pagos), evalúa saldos y ahorros, analiza el comportamiento de pago interno y devuelve el `idRecoleccionInterna`.
- **CU-2.2 Consultar datos externos (F2.2):** `POST /api/v1/solicitudes/{id}/datos-externos`. El GuardrailLOPDP verifica el consentimiento para la consulta al buró; ConsultaDatosExternos ejecuta en un fragmento **par** la consulta al buró de crédito y a la central de riesgos SB/SEPS, recibe el reporte de buró y la calificación SB/SEPS y devuelve el `idConsultaExterna`.
- **CU-2.3 Integrar y limpiar datos (F2.3, automático):** `integrar(idRecoleccionInterna, idConsultaExterna)` depura registros e inconsistencias, imputa valores faltantes (**opt «extend»** [existen valores faltantes]) y normaliza y estandariza las variables; el MotorIntegracionDatos persiste los datos consolidados y se devuelve el `idIntegracionLimpieza`. El evento «DatosConsolidados» dispara SD-03 automáticamente.

**Figura 7.2.** SD-02: Etapa 2 — Recolección y consolidación de datos

```mermaid
sequenceDiagram
    autonumber
    actor Analista as AnalistaCreditoDatos
    participant Interfaz as «boundary»<br/>:InterfazAnalista<br/>(Streamlit / Next.js)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI)
    participant LOPDP as «control»<br/>:GuardrailLOPDP
    participant RecInt as «entity»<br/>:RecoleccionDatos<br/>Internos
    participant CoreBanc as «sistema externo»<br/>CoreBancario<br/>DatosInternos
    participant ConsExt as «entity»<br/>:ConsultaDatos<br/>Externos
    participant Buro as «sistema externo»<br/>BuroCentralRiesgos<br/>SBSEPS
    participant IntLimp as «entity»<br/>:IntegracionY<br/>LimpiezaDatos
    participant MotorInt as «control»<br/>MotorIntegracion<br/>Datos

    Note over Analista,MotorInt: CU-2.1 Recolectar datos internos · F2.1 Extracción de datos internos
    Analista->>Interfaz: solicitarRecoleccionDatosInternos(idSolicitud)
    Interfaz->>CoreAPI: POST /api/v1/solicitudes/{id}/datos-internos
    CoreAPI->>RecInt: consultarHistorialConLaEntidad()
    RecInt->>CoreBanc: procesarConsultaHistorialSaldosYComportamiento()
    CoreBanc-->>RecInt: historial · saldos · pagos
    RecInt->>RecInt: evaluarSaldosYAhorros()
    RecInt->>RecInt: analizarComportamientoPagoInterno()
    RecInt-->>CoreAPI: idRecoleccionInterna
    CoreAPI-->>Interfaz: datos internos recolectados

    Note over Analista,MotorInt: CU-2.2 Consultar datos externos · F2.2 Consulta a fuentes externas
    Analista->>Interfaz: solicitarConsultaDatosExternos(idSolicitud)
    Interfaz->>CoreAPI: POST /api/v1/solicitudes/{id}/datos-externos
    CoreAPI->>LOPDP: verificarConsentimiento(idCliente, 'consulta buró')
    LOPDP-->>CoreAPI: consentimiento válido
    CoreAPI->>ConsExt: consultarDatosExternos()
    par buró de crédito
        ConsExt->>ConsExt: consultarBuroDeCredito()
        ConsExt->>Buro: procesarConsultaBuroYCentralDeRiesgosSBSEPS(buró)
        Buro-->>ConsExt: reporte de buró
    and central de riesgos SB/SEPS
        ConsExt->>ConsExt: consultarCentralDeRiesgosSBSEPS()
        ConsExt->>Buro: procesarConsultaBuroYCentralDeRiesgosSBSEPS(SB/SEPS)
        Buro-->>ConsExt: calificación SB/SEPS
    end
    ConsExt-->>CoreAPI: idConsultaExterna

    Note over Analista,MotorInt: CU-2.3 Integrar y limpiar datos (automático) · F2.3 Integración, limpieza y normalización
    CoreAPI->>IntLimp: integrar(idRecoleccionInterna, idConsultaExterna)
    IntLimp->>IntLimp: depurarRegistrosEInconsistencias()
    opt «extend» existen valores faltantes
        IntLimp->>IntLimp: imputarValoresFaltantes()
    end
    IntLimp->>IntLimp: normalizarYEstandarizarVariables()
    IntLimp->>MotorInt: ejecutarDepuracionImputacionYNormalizacion()
    MotorInt-->>IntLimp: datos consolidados persistidos
    IntLimp-->>CoreAPI: idIntegracionLimpieza
    CoreAPI-->>Interfaz: datos consolidados
    Interfaz-->>Analista: recibirDatosConsolidados()
    Note over CoreAPI,LOPDP: Evento «DatosConsolidados» → dispara SD-03 (CU-03) automáticamente
```

---

### SD-03: Evaluación y Cálculo del Score (CU-03)

Flujo completamente automático. Participan AnalistaRiesgoCrediticio, InterfazAnalista, CoreAPI, FiltroPolitica, MotorReglasPoliticas, AnalisisCapacidadDePago, MotorFinancieroCapacidad, AplicacionModeloScoring, Feature Store (Redis), MotorScoringLLMRAG, SegmentacionRiesgoCrediticio y MotorSegmentacionRiesgo. La CoreAPI inicia con `iniciarEvaluacionAutomatica(idSolicitud)` al recibir el evento «DatosConsolidados»; el analista no inicia ni calcula el modelo.

- **CU-3.1 Aplicar filtros de política knock-out (F3.1):** FiltroPolitica valida edad y capacidad mínima con las reglas y umbrales vigentes del MotorReglasPoliticas, verifica mora vigente y controla el umbral de sobreendeudamiento. Fragmento **break** [no supera filtros knock-out]: dictamen Rechazado (filtro de política), notificación de rechazo al analista y fin de la evaluación.
- **CU-3.2 Analizar capacidad de pago (F3.2):** AnalisisCapacidadDePago calcula el ratio cuota/ingreso, obtiene del MotorFinancieroCapacidad ingresos, cuotas y obligaciones, evalúa el nivel de endeudamiento, determina el flujo de caja disponible y devuelve los indicadores financieros.
- **CU-3.3 Aplicar modelo de scoring:** AplicacionModeloScoring obtiene el feature vector de variables alternativas del Feature Store, infiere con LLM y RAG, calcula la probabilidad de default (PD) y la transforma a Score (0–1000) mediante `ejecutarScoringAutomaticoLLMYRAG(indicadores, featureVector)` en el MotorScoringLLMRAG. La explicación con referencia a la política (RAG) acompaña al Score.
- **CU-3.4 Segmentar riesgo crediticio (F3.3):** SegmentacionRiesgoCrediticio evalúa los puntos de corte (cut-offs) sobre el score, asigna la categoría de riesgo A–E y el MotorSegmentacionRiesgo persiste la calificación. El analista recibe el JSON con score, categoría y explicabilidad, que habilita SD-04.

**Figura 7.3.** SD-03: Etapa 3 — Evaluación y cálculo del score (automático)

```mermaid
sequenceDiagram
    autonumber
    actor Analista as AnalistaRiesgo<br/>Crediticio
    participant Interfaz as «boundary»<br/>:InterfazAnalista<br/>(Streamlit / Next.js)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI)
    participant Filtro as «entity»<br/>:FiltroPolitica
    participant MotorReglas as «control»<br/>MotorReglas<br/>Politicas
    participant Capacidad as «entity»<br/>:AnalisisCapacidad<br/>DePago
    participant MotorFin as «control»<br/>MotorFinanciero<br/>Capacidad
    participant Modelo as «entity»<br/>:AplicacionModelo<br/>Scoring
    participant FS as «database»<br/>FeatureStore (Redis)<br/>Variables alternativas
    participant MotorLLM as «control»<br/>MotorScoring<br/>LLMRAG
    participant Segm as «entity»<br/>:SegmentacionRiesgo<br/>Crediticio
    participant MotorSegm as «control»<br/>MotorSegmentacion<br/>Riesgo

    CoreAPI->>CoreAPI: iniciarEvaluacionAutomatica(idSolicitud)
    Note right of CoreAPI: Disparado por el evento «DatosConsolidados»<br/>de SD-02. El analista no inicia ni calcula el modelo.

    Note over Analista,MotorSegm: CU-3.1 Aplicar filtros de política (knock-out) · F3.1 Motor de reglas y filtros knock-out
    CoreAPI->>Filtro: validarEdadYCapacidadMinima()
    Filtro->>MotorReglas: ejecutarFiltrosDePolitica()
    MotorReglas-->>Filtro: reglas y umbrales vigentes
    Filtro->>Filtro: verificarMoraVigente()
    Filtro->>Filtro: controlarUmbralSobreendeudamiento()
    Filtro-->>CoreAPI: resultadoKnockOut
    break no supera filtros knock-out
        CoreAPI-->>Interfaz: dictamen: Rechazado (filtro de política)
        Interfaz-->>Analista: notificación de rechazo
    end

    Note over Analista,MotorSegm: CU-3.2 Analizar capacidad de pago · F3.2 Cálculo de indicadores financieros
    CoreAPI->>Capacidad: calcularRatioCuotaIngreso()
    Capacidad->>MotorFin: calcularCapacidadDePagoAutomatica()
    MotorFin-->>Capacidad: ingresos · cuotas · obligaciones
    Capacidad->>Capacidad: evaluarNivelDeEndeudamiento()
    Capacidad->>Capacidad: determinarFlujoCajaDisponible()
    Capacidad-->>CoreAPI: indicadores financieros

    Note over Analista,MotorSegm: CU-3.3 Aplicar modelo de scoring · variables alternativas + buró tradicional · explicación con LLM y RAG
    CoreAPI->>Modelo: aplicarModeloDeScoring(indicadores)
    Modelo->>FS: obtenerFeatureVector(idSolicitud)
    FS-->>Modelo: feature vector (variables alternativas)
    Note right of Modelo: CU-3.3: el Motor de Scoring LLM + RAG ejecuta<br/>la inferencia, calcula la PD y la transforma a<br/>Score (0–1000) con feature vector + buró.
    Modelo->>Modelo: inferirAutomaticamenteConLLMYRAG()
    Modelo->>Modelo: calcularProbabilidadDefaultPD() · transformarAPuntajeCrediticioScore()
    Modelo->>MotorLLM: ejecutarScoringAutomaticoLLMYRAG(indicadores, featureVector)
    MotorLLM-->>Modelo: inferencia LLM + RAG · PD · Score (0–1000)
    Note right of MotorLLM: La explicación con referencia a la política (RAG)<br/>acompaña al Score. Los cut-offs y la categoría<br/>A–E se aplican en CU-3.4.
    Modelo-->>CoreAPI: PD · Score (0–1000) · explicación

    Note over Analista,MotorSegm: CU-3.4 Segmentar riesgo crediticio · F3.3 Clasificación y rating de riesgo
    CoreAPI->>Segm: evaluarPuntosDeCorteCutOffs(score)
    Segm->>Segm: asignarCategoriaDeRiesgoABCDE()
    Segm->>MotorSegm: ejecutarSegmentacionYEntregarAlAnalista()
    MotorSegm-->>Segm: calificación persistida
    Segm-->>CoreAPI: categoría (A–E) + score
    CoreAPI-->>Interfaz: JSON: score + categoría + explicabilidad
    Interfaz-->>Analista: recibirCalificacionYScoreDelSistema()
    Note right of CoreAPI: Score y categoría → habilitan SD-04 (CU-04)
```

---

### SD-04: Decisión Crediticia (CU-04)

Participan AnalistaCredito, ComiteCredito, InterfazAnalista, CoreAPI, EvaluacionMatrizDecision, MotorMatrizDecisionBDDictamenes, RevisionManualComite, BDResolucionesActasComite, DefinicionCondicionesCrediticias y BDTarifarioCondiciones. Inicia cuando la CoreAPI recibe `recibirResultadoScoring(score, categoría)`.

- **CU-4.1 Evaluar en matriz de decisión (F4.1, automático):** EvaluacionMatrizDecision cruza el score con el monto solicitado, obtiene la matriz y la política de riesgo, contrasta contra la política y genera el dictamen automático (Aprobado / Rechazado / Verificación), que llega al analista con su explicabilidad.
- **CU-4.2 Revisión manual / comité (F4.2):** fragmento **opt «extend»** [dictamen = Verificación (zona gris) o monto alto]. El analista deriva el caso (`POST /api/v1/decisiones/{id}/comite`), el comité lo recibe y emite su fallo (`PUT /api/v1/decisiones/{id}/comite/fallo`); RevisionManualComite analiza el caso, registra el acta en BDResolucionesActasComite y la CoreAPI ejecuta `actualizarDictamenFinal(fallo)`. **Regla:** el dictamen final es el fallo del comité si hubo revisión y, si no, el de la matriz; «Verificación» nunca llega a CU-4.3 sin fallo del comité.
- **CU-4.3 Definir condiciones crediticias (F4.3):** fragmento **alt**. Si el dictamen final es Aprobado, `PUT /api/v1/decisiones/{id}/condiciones`: DefinicionCondicionesCrediticias asigna la tasa de interés según la categoría de riesgo con el tarifario vigente, define plazo y cupo aprobado y establece las garantías requeridas. Si es Rechazado, se notifica el rechazo al solicitante. Las condiciones aprobadas habilitan SD-05.

**Figura 7.4.** SD-04: Etapa 4 — Decisión crediticia

```mermaid
sequenceDiagram
    autonumber
    actor Analista as AnalistaCredito
    actor Comite as ComiteCredito
    participant Interfaz as «boundary»<br/>:InterfazAnalista<br/>(Streamlit / Next.js)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI)
    participant EvalMatriz as «entity»<br/>:EvaluacionMatriz<br/>Decision
    participant MotorMatriz as «control»<br/>MotorMatrizDecision<br/>BDDictamenes
    participant RevComite as «entity»<br/>:RevisionManual<br/>Comite
    participant BDActas as «database»<br/>BDResoluciones<br/>ActasComite
    participant DefCond as «entity»<br/>:DefinicionCondiciones<br/>Crediticias
    participant BDTarifario as «database»<br/>BDTarifario<br/>Condiciones

    CoreAPI->>CoreAPI: recibirResultadoScoring(score, categoría)

    Note over Analista,BDTarifario: CU-4.1 Evaluar en matriz de decisión (automático) · F4.1 Evaluación en matriz de decisión
    CoreAPI->>EvalMatriz: cruzarScoreVsMontoSolicitado()
    EvalMatriz->>MotorMatriz: ejecutarEvaluacionEnMatrizAutomatica()
    MotorMatriz-->>EvalMatriz: matriz y política de riesgo
    EvalMatriz->>EvalMatriz: contrastarContraPoliticaDeRiesgo()
    EvalMatriz->>EvalMatriz: generarDictamenAutomatico()
    EvalMatriz-->>CoreAPI: dictamen (Aprobado / Rechazado / Verificación)
    CoreAPI-->>Interfaz: dictamen + explicabilidad
    Interfaz-->>Analista: recibirDictamenMatriz()

    Note over Analista,BDTarifario: CU-4.2 Realizar revisión manual / comité · F4.2 Gestión de comité de crédito
    opt «extend» dictamen = Verificación (zona gris) o monto alto
        Analista->>Interfaz: derivarARevisionManualComite()
        Interfaz->>CoreAPI: POST /api/v1/decisiones/{id}/comite
        CoreAPI-)Interfaz: notificar caso al comité
        Interfaz-)Comite: caso asignado
        Comite->>Interfaz: realizarRevisionManualComite()
        Interfaz->>CoreAPI: PUT /api/v1/decisiones/{id}/comite/fallo
        CoreAPI->>RevComite: analizarCasosEnZonaGris()
        RevComite->>RevComite: evaluarYEmitirFalloParaMontosAltos()
        RevComite->>BDActas: registrarRevisionManualComite()
        BDActas-->>RevComite: acta registrada
        RevComite-->>CoreAPI: fallo del comité (Aprobado / Rechazado)
        CoreAPI->>CoreAPI: actualizarDictamenFinal(fallo)
        CoreAPI-->>Interfaz: fallo del comité
        Interfaz-->>Analista: fallo confirmado
    end
    Note right of CoreAPI: Dictamen final = fallo del comité si hubo revisión.<br/>Si no, el dictamen de la matriz. «Verificación»<br/>nunca llega a CU-4.3 sin fallo del comité.

    Note over Analista,BDTarifario: CU-4.3 Definir condiciones crediticias · F4.3 Estructuración de condiciones comerciales
    alt dictamen final = Aprobado (matriz o comité)
        Analista->>Interfaz: definirCondicionesCrediticias()
        Interfaz->>CoreAPI: PUT /api/v1/decisiones/{id}/condiciones
        CoreAPI->>DefCond: asignarTasaDeInteresSegunRiesgo(categoría)
        DefCond->>BDTarifario: procesarDefinicionCondicionesCrediticias()
        BDTarifario-->>DefCond: tarifario vigente
        DefCond->>DefCond: definirPlazoYCupoAprobado()
        DefCond->>DefCond: establecerGarantiasRequeridas()
        DefCond-->>CoreAPI: tasa · plazo · cupo · garantías
        CoreAPI-->>Interfaz: condiciones confirmadas
        Interfaz-->>Analista: condiciones crediticias
    else dictamen final = Rechazado (matriz o comité)
        CoreAPI-->>Interfaz: notificar rechazo al solicitante
        Interfaz-->>Analista: rechazo registrado
    end
    Note right of CoreAPI: Condiciones aprobadas → habilitan SD-05 (CU-05)
```

---

### SD-05: Formalización y Desembolso (CU-05)

Participan ClienteSolicitante, OficialOperaciones, InterfazOperaciones (Next.js / Flutter), CoreAPI, GestionAceptacionCliente, SistemaContratosBDGarantias, EjecucionDesembolsoCredito y CoreBancarioCuentasCartera. El oficial presenta al cliente las condiciones, el contrato y el pagaré, y el flujo se divide en un fragmento **alt** según la respuesta del cliente.

- **CU-5.1 Gestionar aceptación del cliente (F5.1), [cliente acepta]:** `POST /api/v1/formalizaciones`; GestionAceptacionCliente firma contrato y pagaré, constituye formalmente las garantías y las registra en el SistemaContratosBDGarantias; la aceptación registrada habilita el desembolso.
- **CU-5.2 Ejecutar desembolso del crédito (F5.2):** el oficial autoriza el desembolso (`POST /api/v1/desembolsos`); EjecucionDesembolsoCredito acredita los fondos en la cuenta mediante el Core Bancario, recibe el comprobante, genera la tabla de amortización y responde `201 Created`; el cliente recibe los fondos y la tabla. El crédito activo en cartera habilita SD-06.
- **[cliente rechaza]:** `rechazarCondiciones()` → `PATCH /api/v1/solicitudes/{id}` con estado Desistida; la solicitud se cierra y termina el proceso.

**Figura 7.5.** SD-05: Etapa 5 — Formalización y desembolso

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as ClienteSolicitante
    actor Oficial as OficialOperaciones
    participant Interfaz as «boundary»<br/>:InterfazOperaciones<br/>(Next.js / Flutter)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI)
    participant GestAcep as «entity»<br/>:GestionAceptacion<br/>Cliente
    participant Contratos as «sistema externo»<br/>SistemaContratos<br/>BDGarantias
    participant EjecDes as «entity»<br/>:EjecucionDesembolso<br/>Credito
    participant CoreBanc as «sistema externo»<br/>CoreBancario<br/>CuentasCartera

    Note over Cliente,CoreBanc: CU-5.1 Gestionar aceptación del cliente · F5.1 Instrumentación y formalización legal
    Oficial->>Interfaz: presentarCondicionesYContrato(idSolicitud)
    Interfaz-)Cliente: contrato, pagaré y condiciones
    alt cliente acepta
        Cliente->>Interfaz: gestionarAceptacionDelCliente()
        Interfaz->>CoreAPI: POST /api/v1/formalizaciones
        CoreAPI->>GestAcep: firmarContratoYPagare()
        GestAcep->>GestAcep: constituirFormalmenteGarantias()
        GestAcep->>Contratos: registrarFirmaYConstitucionGarantias()
        Contratos-->>GestAcep: contrato y garantías registrados
        GestAcep-->>CoreAPI: aceptación registrada
        CoreAPI-->>Interfaz: habilita desembolso
        Interfaz-->>Oficial: registrarAceptacionDelCliente()
        Note over Oficial,CoreBanc: CU-5.2 Ejecutar desembolso del crédito · F5.2 Liquidación y activación del crédito
        Oficial->>Interfaz: autorizarDesembolsoDelCredito()
        Interfaz->>CoreAPI: POST /api/v1/desembolsos
        CoreAPI->>EjecDes: acreditarFondosEnCuenta()
        EjecDes->>CoreBanc: ejecutarAcreditacionYTablaDeAmortizacion()
        CoreBanc-->>EjecDes: comprobante de acreditación
        EjecDes->>EjecDes: generarTablaDeAmortizacion()
        EjecDes-->>CoreAPI: desembolso + tabla de amortización
        CoreAPI-->>Interfaz: 201 Created
        Interfaz-)Cliente: recibirFondosYTablaDeAmortizacion()
        Note right of CoreAPI: Crédito activo en cartera → habilita SD-06 (CU-06)
    else cliente rechaza
        Cliente->>Interfaz: rechazarCondiciones()
        Interfaz->>CoreAPI: PATCH /api/v1/solicitudes/{id} (Desistida)
        CoreAPI-->>Interfaz: solicitud desistida · fin del proceso
        Interfaz-->>Oficial: solicitud cerrada
    end
```

---

### SD-06: Seguimiento y Cobranza (CU-06)

Participan AnalistaCarteraRiesgos, GestorCobranza, InterfazCartera (Streamlit / Next.js), CoreAPI (FastAPI con scheduler), MonitoreoCarteraActiva, BDMonitoreoCarteraAlertas, EjecucionGestionCobranza, SistemaCobranzaClienteDeudor, CalculoProvisionesContables y SistemaContableBDProvisiones.

- **CU-6.1 Monitorear cartera activa (F6.1, automático):** el scheduler ejecuta `dispararMonitoreoProgramado()` y, en un fragmento **loop** [por cada crédito activo · cierre diario], calcula el score de comportamiento (idCredito), obtiene el comportamiento de pago, emite alertas tempranas de deterioro y las publica para la supervisión del analista de cartera.
- **CU-6.2 Ejecutar gestión de cobranza (F6.2):** fragmento **opt** [existen alertas de deterioro]. El analista asigna los casos (`POST /api/v1/cobranzas`) y el gestor ejecuta la gestión (`PUT /api/v1/cobranzas/{id}`): cobranza preventiva y temprana y, en el **opt «extend»** [la mora persiste sobre el umbral], cobranza judicial; el SistemaCobranzaClienteDeudor actualiza el estado de la cartera.
- **CU-6.3 Calcular provisiones contables (F6.3, automático):** CalculoProvisionesContables estima los parámetros PD, LGD y EAD, calcula la pérdida esperada (PD × LGD × EAD), registra las provisiones en el SistemaContableBDProvisiones y la CoreAPI publica el reporte de provisiones al analista.

**Figura 7.6.** SD-06: Etapa 6 — Seguimiento y cobranza

```mermaid
sequenceDiagram
    autonumber
    actor Analista as AnalistaCartera<br/>Riesgos
    actor Gestor as GestorCobranza
    participant Interfaz as «boundary»<br/>:InterfazCartera<br/>(Streamlit / Next.js)
    participant CoreAPI as «control»<br/>:CoreAPI<br/>(FastAPI · scheduler)
    participant Monitoreo as «entity»<br/>:MonitoreoCartera<br/>Activa
    participant BDMon as «control»<br/>BDMonitoreoCartera<br/>Alertas (motor)
    participant EjecCob as «entity»<br/>:EjecucionGestion<br/>Cobranza
    participant SisCob as «actor secundario»<br/>SistemaCobranza<br/>ClienteDeudor
    participant CalcProv as «entity»<br/>:CalculoProvisiones<br/>Contables
    participant SisCont as «sistema externo»<br/>SistemaContable<br/>BDProvisiones

    Note over Analista,SisCont: CU-6.1 Monitorear cartera activa (automático) · F6.1 Seguimiento comportamental de cartera
    CoreAPI->>CoreAPI: dispararMonitoreoProgramado()
    loop por cada crédito activo · cierre diario
        CoreAPI->>Monitoreo: ejecutarScoreDeComportamiento(idCredito)
        Monitoreo->>BDMon: ejecutarMonitoreoAutomaticoCartera()
        BDMon-->>Monitoreo: comportamiento de pago
        Monitoreo->>Monitoreo: emitirAlertasTempranasDeDeterioro()
        Monitoreo-->>CoreAPI: alertas de deterioro
    end
    CoreAPI-)Interfaz: publicar alertas
    Interfaz-->>Analista: supervisarMonitoreoCarteraActiva()

    Note over Analista,SisCont: CU-6.2 Ejecutar gestión de cobranza · F6.2 Estrategia de cobranza escalonada
    opt existen alertas de deterioro
        Analista->>Interfaz: asignarCasosACobranza(alertas)
        Interfaz->>CoreAPI: POST /api/v1/cobranzas
        CoreAPI-)Interfaz: notificar casos asignados
        Interfaz-)Gestor: casos asignados
        Gestor->>Interfaz: ejecutarGestionDeCobranza()
        Interfaz->>CoreAPI: PUT /api/v1/cobranzas/{id}
        CoreAPI->>EjecCob: ejecutarGestionDeCobranzaPreventiva()
        EjecCob->>EjecCob: ejecutarGestionDeCobranzaTemprana()
        opt «extend» la mora persiste sobre el umbral
            EjecCob->>EjecCob: ejecutarGestionDeCobranzaJudicial()
        end
        EjecCob->>SisCob: procesarEjecucionGestionCobranza()
        SisCob-->>EjecCob: estado actualizado de cartera
        EjecCob-->>CoreAPI: resultado de cobranza
        CoreAPI-->>Interfaz: gestión registrada
        Interfaz-->>Gestor: resultado de la gestión
    end

    Note over Analista,SisCont: CU-6.3 Calcular provisiones contables (automático) · F6.3 Motor de cálculo de provisiones
    CoreAPI->>CalcProv: estimarParametrosPD_LGD_EAD()
    CalcProv->>CalcProv: calcularPerdidaEsperada_PDxLGDxEAD()
    CalcProv->>SisCont: calcularProvisionesAutomaticamente()
    SisCont-->>CalcProv: provisiones registradas
    CalcProv-->>CoreAPI: pérdida esperada
    CoreAPI-)Interfaz: publicar reporte de provisiones
    Interfaz-->>Analista: recibirProvisionesContables()
```

---

## 7.3. Concurrencia, Sincronización y Control del Flujo

Los diagramas expresan la concurrencia y las decisiones en tiempo de ejecución mediante fragmentos combinados y eventos. La Tabla 7.2 reúne todos los puntos de control del flujo, con su condición de guarda y el efecto en la ejecución.

**Tabla 7.2.** Fragmentos combinados y eventos que controlan el flujo en tiempo de ejecución

| Diagrama | Fragmento / mecanismo | Condición (guarda) | Comportamiento en ejecución |
|---|---|---|---|
| SD-01 | **alt** | [consentimiento otorgado] / [sin consentimiento LOPDP] | Registra la solicitud (201 Created, habilita KYC) o responde 403 · consentimiento requerido. |
| SD-01 | **alt** | [identidad válida y sin coincidencias PLA/FT] / [identidad no válida o coincidencia en listas] | 200 OK y habilita la recolección documental, o 422 con la solicitud bloqueada y derivada a Cumplimiento. |
| SD-01 | **opt** «extend» | [existen respaldos o garantías] | Ejecuta `registrarRespaldosYGarantias()`. |
| SD-02 | **par** | [buró de crédito] ∥ [central de riesgos SB/SEPS] | Ambas consultas externas corren en paralelo; ConsultaDatosExternos espera las dos respuestas antes de devolver el `idConsultaExterna`. |
| SD-02 | **opt** «extend» | [existen valores faltantes] | Ejecuta `imputarValoresFaltantes()` antes de normalizar. |
| SD-02 → SD-03 | Evento «DatosConsolidados» | Datos consolidados persistidos | Dispara `iniciarEvaluacionAutomatica(idSolicitud)` sin intervención del analista. |
| SD-03 | **break** | [no supera filtros knock-out] | Dictamen Rechazado (filtro de política) y notificación; no se calcula capacidad de pago ni score. |
| SD-04 | **opt** «extend» | [dictamen = Verificación (zona gris) o monto alto] | Revisión manual por el comité; el fallo reemplaza al dictamen de la matriz. |
| SD-04 | **alt** | [dictamen final = Aprobado] / [dictamen final = Rechazado] | Define tasa, plazo, cupo y garantías, o notifica el rechazo al solicitante. |
| SD-05 | **alt** | [cliente acepta] / [cliente rechaza] | Formalización y desembolso, o solicitud Desistida y fin del proceso. |
| SD-06 | **loop** (scheduler) | [por cada crédito activo · cierre diario] | Score de comportamiento y alertas tempranas por crédito. |
| SD-06 | **opt** / **opt** «extend» | [existen alertas de deterioro] / [la mora persiste sobre el umbral] | Cobranza preventiva y temprana; escala a cobranza judicial si la mora persiste. |
| SD-00 | **opt** y **loop** | [dictamen = Verificación o monto alto] · [periódico: cierre diario / mensual] | Resumen de los fragmentos de comité (SD-04) y de monitoreo periódico (SD-06). |

## 7.4. Interfaces de la CoreAPI Invocadas en los Flujos

Las interfaces (Next.js, Flutter y Streamlit) solo se comunican con la CoreAPI. La Tabla 7.3 lista los endpoints que aparecen en los diagramas, en el orden del flujo de valor.

**Tabla 7.3.** Endpoints REST de la CoreAPI (FastAPI) presentes en los diagramas de secuencia

| Método y recurso | Diagrama | Invocado desde | Propósito y respuesta |
|---|---|---|---|
| `POST /api/v1/solicitudes` | SD-01, SD-00 | InterfazCaptacion | Registra la solicitud previa verificación del consentimiento LOPDP → 201 Created · idSolicitud, o 403. |
| `POST /api/v1/solicitudes/{id}/kyc` | SD-01 | InterfazCaptacion | Valida cédula, biometría y listas PLA/FT → 200 OK, o 422 (bloqueada / derivada a Cumplimiento). |
| `POST /api/v1/solicitudes/{id}/documentos` | SD-01 | InterfazCaptacion | Carga documental y expediente digital → 201 Created. |
| `POST /api/v1/solicitudes/{id}/datos-internos` | SD-02 | InterfazAnalista | Recolecta historial, saldos y pagos del Core Bancario → datos internos recolectados. |
| `POST /api/v1/solicitudes/{id}/datos-externos` | SD-02 | InterfazAnalista | Verifica consentimiento, consulta buró y SB/SEPS en paralelo e integra los datos → datos consolidados. |
| `POST /api/v1/decisiones/{id}/comite` | SD-04, SD-00 | InterfazAnalista | Deriva el caso a revisión manual / comité. |
| `PUT /api/v1/decisiones/{id}/comite/fallo` | SD-04 | InterfazAnalista (Comité) | Registra el fallo del comité y el acta → dictamen final. |
| `PUT /api/v1/decisiones/{id}/condiciones` | SD-04, SD-00 | InterfazAnalista | Define tasa, plazo, cupo y garantías → condiciones confirmadas. |
| `POST /api/v1/formalizaciones` | SD-05 | InterfazOperaciones | Firma de contrato y pagaré y constitución de garantías → habilita desembolso. |
| `POST /api/v1/desembolsos` | SD-05, SD-00 | InterfazOperaciones | Acredita fondos y genera la tabla de amortización → 201 Created. |
| `PATCH /api/v1/solicitudes/{id}` | SD-05 | InterfazOperaciones | Marca la solicitud como Desistida cuando el cliente rechaza las condiciones. |
| `POST /api/v1/cobranzas` | SD-06 | InterfazCartera | Asigna casos con alertas de deterioro a cobranza. |
| `PUT /api/v1/cobranzas/{id}` | SD-06 | InterfazCartera | Registra la gestión de cobranza → resultado de la gestión. |

La evaluación y cálculo del score (SD-03), la evaluación en matriz (CU-4.1), el monitoreo de cartera (CU-6.1) y el cálculo de provisiones (CU-6.3) no exponen endpoints propios: se ejecutan dentro de la CoreAPI, disparados por el evento «DatosConsolidados», por la recepción del resultado de scoring o por el scheduler.

---

[← 6. Vista Lógica](6-vista-logica) · [Inicio](Home) · [8. Vista de Implementación →](8-vista-de-implementacion)
