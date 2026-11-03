# 6. VISTA LÓGICA

## 6.1. Visión General
La Vista Lógica representa la descomposición funcional del sistema en componentes de software y sus abstracciones de dominio. Aplica el patrón Borde-Control-Entidad (BCE) para garantizar que las responsabilidades de interfaz, lógica de cálculo e ingesta de datos permanezcan desacopladas.

## 6.2. Diagrama de Clases

**Figura 6.0.** DC-00: Diagrama de Clases General Integrado (6 Etapas)

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 40
    rankSpacing: 34
    padding: 12
    wrappingWidth: 700
---
flowchart TB
  classDef actor fill:#dbeafe,stroke:#1d4ed8,color:#111
  classDef ent fill:#fef3c7,stroke:#d97706,color:#111
  classDef aux fill:none,stroke:none
  %% R y los enlaces ~~~ son invisibles: solo mantienen alineados los seis carriles, como en la figura original.
  subgraph L6["<b>DC-06: 6. Seguimiento y cobranza</b>"]
    A6("<div style='text-align:left'><i>«Actor Principal»</i><br/><b>AnalistaCarteraRiesgos / GestorCobranza</b><hr/>+ supervisarMonitoreoCarteraActiva(): MonitoreoCarteraActiva<br/>+ recibirProvisionesContables(): CalculoProvisionesContables</div>"):::actor
    E61("<div style='text-align:left'><i>«Entity / CU-6.1 (Automático)»</i><br/><b>MonitoreoCarteraActiva</b><hr/>- idMonitoreoCartera: UUID «PK»<br/>- ejecucionScoreDeComportamiento: Integer<br/>- emisionAlertasTempranasDeDeterioro: String(50)<hr/>+ ejecutarScoreDeComportamiento(): Integer<br/>+ emitirAlertasTempranasDeDeterioro(): String</div>"):::ent
    E62("<div style='text-align:left'><i>«Entity / CU-6.2»</i><br/><b>EjecucionGestionCobranza</b><hr/>- idEjecucionCobranza: UUID «PK»<br/>- gestionDeCobranzaPreventiva: Boolean<br/>- gestionDeCobranzaTemprana: Boolean<br/>- gestionDeCobranzaJudicial: Boolean<hr/>+ ejecutarGestionDeCobranzaPreventiva(): Boolean<br/>+ ejecutarGestionDeCobranzaTemprana(): Boolean</div>"):::ent
    E63("<div style='text-align:left'><i>«Entity / CU-6.3 (Automático)»</i><br/><b>CalculoProvisionesContables</b><hr/>- idCalculoProvisiones: UUID «PK»<br/>- estimacionParametrosPD_LGD_EAD: String(100)<br/>- calculoPerdidaEsperada_PDxLGDxEAD: Decimal(12,2)<hr/>+ estimarParametrosPD_LGD_EAD(): String<br/>+ calcularPerdidaEsperada_PDxLGDxEAD(): Decimal</div>"):::ent
  end
  subgraph L5["<b>DC-05: 5. Formalización y desembolso</b>"]
    A5("<div style='text-align:left'><i>«Actor Principal»</i><br/><b>ClienteSolicitante / OficialOperaciones</b><hr/>+ gestionarAceptacionDelCliente(): GestionAceptacionCliente<br/>+ recibirFondosYTablaDeAmortizacion(): EjecucionDesembolsoCredito</div>"):::actor
    E51("<div style='text-align:left'><i>«Entity / CU-5.1»</i><br/><b>GestionAceptacionCliente</b><hr/>- idGestionAceptacion: UUID «PK»<br/>- firmaDeContratoYPagare: Boolean<br/>- constitucionFormalDeGarantias: Boolean<hr/>+ firmarContratoYPagare(): Boolean<br/>+ constituirFormalmenteGarantias(): Boolean</div>"):::ent
    E52("<div style='text-align:left'><i>«Entity / CU-5.2 (Automático)»</i><br/><b>EjecucionDesembolsoCredito</b><hr/>- idEjecucionDesembolso: UUID «PK»<br/>- acreditacionDeFondosEnCuenta: Boolean<br/>- generacionDeTablaDeAmortizacion: Boolean<hr/>+ acreditarFondosEnCuenta(): Boolean<br/>+ generarTablaDeAmortizacion(): Boolean</div>"):::ent
  end
  subgraph L4["<b>DC-04: 4. Decisión crediticia</b>"]
    A4("<div style='text-align:left'><i>«Actor Principal»</i><br/><b>AnalistaCredito / ComiteCredito</b><hr/>+ recibirDictamenMatriz(): EvaluacionMatrizDecision<br/>+ derivarARevisionManualComite(): RevisionManualComite</div>"):::actor
    E41("<div style='text-align:left'><i>«Entity / CU-4.1 (Automático)»</i><br/><b>EvaluacionMatrizDecision</b><hr/>- idEvaluacionMatriz: UUID «PK»<br/>- cruceScoreVsMontoSolicitado: String(100)<br/>- contrastacionContraPoliticaRiesgo: Boolean<br/>- generacionDictamenAutomatico: String(40)<hr/>+ cruzarScoreVsMontoSolicitado(): String<br/>+ contrastarContraPoliticaDeRiesgo(): Boolean</div>"):::ent
    E42("<div style='text-align:left'><i>«Entity / CU-4.2»</i><br/><b>RevisionManualComite</b><hr/>- idRevisionManualComite: UUID «PK»<br/>- analisisCasosEnZonaGris: String(150)<br/>- evaluacionYFalloParaMontosAltos: String(150)<hr/>+ analizarCasosEnZonaGris(): String<br/>+ evaluarYEmitirFalloParaMontosAltos(): String</div>"):::ent
    E43("<div style='text-align:left'><i>«Entity / CU-4.3»</i><br/><b>DefinicionCondicionesCrediticias</b><hr/>- idDefinicionCondiciones: UUID «PK»<br/>- asignacionTasaInteresSegunRiesgo: Decimal(5,2)<br/>- definicionPlazoYCupoAprobado: String(100)<br/>- establecimientoGarantiasRequeridas: String(150)<hr/>+ asignarTasaDeInteresSegunRiesgo(): Decimal<br/>+ definirPlazoYCupoAprobado(): String</div>"):::ent
  end
  subgraph L3["<b>DC-03: 3. Evaluación y cálculo del score</b>"]
    A3("<div style='text-align:left'><i>«Actor Principal»</i><br/><b>AnalistaRiesgoCrediticio</b><hr/>+ recibirCalificacionYScoreDelSistema(): SegmentacionRiesgoCrediticio</div>"):::actor
    E31("<div style='text-align:left'><i>«Entity / CU-3.1 (Automático)»</i><br/><b>FiltroPolitica</b><hr/>- idFiltroPolitica: UUID «PK»<br/>- validacionEdadYCapacidadMinima: Boolean<br/>- verificacionMoraVigente: Boolean<br/>- controlUmbralSobreendeudamiento: Boolean<hr/>+ validarEdadYCapacidadMinima(): Boolean<br/>+ verificarMoraVigente(): Boolean</div>"):::ent
    E32("<div style='text-align:left'><i>«Entity / CU-3.2 (Automático)»</i><br/><b>AnalisisCapacidadDePago</b><hr/>- idAnalisisCapacidadPago: UUID «PK»<br/>- calculoRatioCuotaIngreso: Decimal(5,4)<br/>- evaluacionNivelDeEndeudamiento: Decimal(5,4)<br/>- determinacionFlujoDeCajaDisponible: Decimal(12,2)<hr/>+ calcularRatioCuotaIngreso(): Decimal<br/>+ evaluarNivelDeEndeudamiento(): Decimal</div>"):::ent
    E33("<div style='text-align:left'><i>«Entity / CU-3.3 (Automático LLM y RAG)»</i><br/><b>AplicacionModeloScoring</b><hr/>- idAplicacionScoring: UUID «PK»<br/>- inferenciaAutomaticaLLMYRAG: String(100)<br/>- calculoProbabilidadDefaultPD: Decimal(6,5)<br/>- transformacionAPuntajeCrediticioScore: Integer<hr/>+ inferirAutomaticamenteConLLMYRAG(): String<br/>+ calcularProbabilidadDefaultPD(): Decimal</div>"):::ent
    E34("<div style='text-align:left'><i>«Entity / CU-3.4 (Automático)»</i><br/><b>SegmentacionRiesgoCrediticio</b><hr/>- idSegmentacionRiesgo: UUID «PK»<br/>- evaluacionPuntosDeCorteCutOffs: Integer<br/>- asignacionACategoriaDeRiesgoABCDE: String(5)<hr/>+ evaluarPuntosDeCorteCutOffs(): Integer<br/>+ asignarCategoriaDeRiesgoABCDE(): String</div>"):::ent
  end
  subgraph L2["<b>DC-02: 2. Recolección y consolidación de datos</b>"]
    A2("<div style='text-align:left'><i>«Actor Principal»</i><br/><b>AnalistaCreditoDatos</b><hr/>+ solicitarRecoleccionDatosInternos(): RecoleccionDatosInternos<br/>+ solicitarConsultaDatosExternos(): ConsultaDatosExternos</div>"):::actor
    E21("<div style='text-align:left'><i>«Entity / CU-2.1»</i><br/><b>RecoleccionDatosInternos</b><hr/>- idRecoleccionInterna: UUID «PK»<br/>- consultaHistorialConLaEntidad: String(150)<br/>- evaluacionSaldosYAhorros: Decimal(12,2)<br/>- analisisComportamientoPagoInterno: String(100)<hr/>+ consultarHistorialConLaEntidad(): String<br/>+ evaluarSaldosYAhorros(): Decimal</div>"):::ent
    E22("<div style='text-align:left'><i>«Entity / CU-2.2»</i><br/><b>ConsultaDatosExternos</b><hr/>- idConsultaExterna: UUID «PK»<br/>- consultaABuroDeCredito: String(150)<br/>- consultaACentralDeRiesgosSBSEPS: String(150)<hr/>+ consultarBuroDeCredito(): String<br/>+ consultarCentralDeRiesgosSBSEPS(): String</div>"):::ent
    E23("<div style='text-align:left'><i>«Entity / CU-2.3 (Automático)»</i><br/><b>IntegracionYLimpiezaDatos</b><hr/>- idIntegracionLimpieza: UUID «PK»<br/>- idRecoleccionInterna: UUID «FK»<br/>- idConsultaExterna: UUID «FK»<br/>- depuracionRegistrosEInconsistencias: Boolean<hr/>+ depurarRegistrosEInconsistencias(): Boolean<br/>+ imputarValoresFaltantes(): Boolean</div>"):::ent
  end
  subgraph L1["<b>DC-01: 1. Solicitud y captación</b>"]
    A1("<div style='text-align:left'><i>«Actor Principal»</i><br/><b>ClienteSolicitante / AsesorNegocios</b><hr/>+ iniciarRecepcionDeSolicitud(): RecepcionDeSolicitud<br/>+ realizarRecoleccionDocumental(): RecoleccionDocumental</div>"):::actor
    E11("<div style='text-align:left'><i>«Entity / CU-1.1»</i><br/><b>RecepcionDeSolicitud</b><hr/>- idRecepcionSolicitud: UUID «PK»<br/>- registroDatosDelCliente: String(150)<br/>- definicionMontoYPlazo: String(100)<br/>- registroDestinoDelCredito: String(120)<hr/>+ registrarDatosDelCliente(): Void<br/>+ definirMontoYPlazo(): Void</div>"):::ent
    E12("<div style='text-align:left'><i>«Entity / CU-1.2»</i><br/><b>ValidacionDeIdentidadKYC</b><hr/>- idValidacionKYC: UUID «PK»<br/>- idRecepcionSolicitud: UUID «FK»<br/>- verificacionCedulaDeIdentidad: Boolean<br/>- validacionBiometricaDelSolicitante: Boolean<hr/>+ verificarCedulaDeIdentidad(): Boolean<br/>+ validarBiometriaDelSolicitante(): Boolean</div>"):::ent
    E13("<div style='text-align:left'><i>«Entity / CU-1.3»</i><br/><b>RecoleccionDocumental</b><hr/>- idRecoleccionDocumental: UUID «PK»<br/>- idRecepcionSolicitud: UUID «FK»<br/>- recoleccionIngresosYRolesDePago: String(255)<br/>- recepcionDeclaracionesTributarias: String(255)<hr/>+ recolectarIngresosYRolesDePago(): Boolean<br/>+ recibirDeclaracionesTributarias(): Boolean</div>"):::ent
  end
  R((" ")):::aux
  R ~~~ A1
  R ~~~ A2
  R ~~~ A3
  R ~~~ A4
  R ~~~ A5
  R ~~~ A6
  A6 ~~~ E61
  E61 -->|"1..1"| E62
  E62 -->|"1..1"| E63
  A5 ~~~ E51
  E51 -->|"1..1"| E52
  A4 ~~~ E41
  E41 -->|"1..1"| E42
  E42 -->|"1..1"| E43
  A3 ~~~ E31
  E31 -->|"1..1"| E32
  E32 -->|"1..1"| E33
  E33 -->|"1..1"| E34
  A2 ~~~ E21
  E21 -->|"1..1"| E22
  E22 -->|"1..1"| E23
  A1 ~~~ E11
  E11 -->|"1..1"| E12
  E12 -->|"1..1"| E13
  E21 ~~~ E13
  E13 ==>|"<b>1 .. 1..*</b>"| E21
  E31 ~~~ E23
  E23 ==>|"<b>1 .. 1..*</b>"| E31
  E41 ~~~ E34
  E34 ==>|"<b>1 .. 1..*</b>"| E41
  E51 ~~~ E43
  E43 ==>|"<b>1 .. 1..*</b>"| E51
  E61 ~~~ E52
  E52 ==>|"<b>1 .. 1..*</b>"| E61
  E21 ~~~ E32
  E41 ~~~ E52
  E52 ~~~ E62
  linkStyle 7,8,10,12,13,15,16,17,19,20,22,23 stroke:#b45309,stroke-width:1.5px
  style L1 fill:transparent,stroke:#475569
  style L2 fill:transparent,stroke:#475569
  style L3 fill:transparent,stroke:#475569
  style L4 fill:transparent,stroke:#475569
  style L5 fill:transparent,stroke:#475569
  style L6 fill:transparent,stroke:#475569
```

## 6.3. Diccionario de Clases
Modelo de dominio estandarizado en **5 columnas uniformes (`Entidad`, `Atributos`, `Operación`, `Tipo de relación`, `Entidad relacionada`)** para las **6 etapas del flujo de valor crediticio (`CU-01` a `CU-06`)**, reflejando en `DC-03` el cálculo automático de scoring con **LLM y RAG**.

### Etapa 1: Solicitud y Captación (`DC-01` / `CU-01`)

**Figura 6.1.** DC-01: 1. Solicitud y captación

```mermaid
---
title: "DIAGRAMA DE CLASES / MODELO DE DOMINIO (DC-01 / CU-01) — ETAPA 1. SOLICITUD Y CAPTACIÓN [PAQUETE: pkg_01_solicitud_captacion]"
config:
  layout: dagre
  look: classic
---
classDiagram
direction TB
  note "<b>Paquete UML:</b> pkg_01_solicitud_captacion<br/><b>Caso de Uso Origen:</b> CU-01 — 1. Solicitud y captación<br/><br/><b>Clases de Entidad (Casos de Uso Base):</b><br/>• <b>RecepcionDeSolicitud</b> (CU-1.1 Recepción de solicitud)<br/>• <b>ValidacionDeIdentidadKYC</b> (CU-1.2 Validación de identidad (KYC))<br/>• <b>RecoleccionDocumental</b> (CU-1.3 Recolección documental)<br/><br/><b>Motores y Bases de Datos Conectados:</b><br/>• <b>BDSolicitudes</b><br/>• <b>ServicioBiometricoRegCivil</b><br/>• <b>OficialCumplimientoPLAFT</b><br/>• <b>RepositorioExpedienteDigital</b>"
  namespace 1_ACTORES_PRINCIPALES_DEL_CASO_DE_USO_Actor_Principal {
    class ClienteSolicitante {
      <<Actor Principal>>
      - idClienteSolicitante: UUID «PK»
      - datosDelCliente: String#40;150#41;
      + iniciarRecepcionDeSolicitud() RecepcionDeSolicitud
      + realizarRecoleccionDocumental() RecoleccionDocumental
    }
    class AsesorNegocios {
      <<Actor Principal>>
      - idAsesorNegocios: UUID «PK»
      - areaCaptacion: String#40;80#41;
      + ejecutarRecepcionDeSolicitud() RecepcionDeSolicitud
      + iniciarValidacionIdentidadKYC() ValidacionDeIdentidadKYC
    }
  }
  namespace 2_ENTIDADES_DE_DOMINIO_CASOS_DE_USO_BASE_Entity {
    class RecepcionDeSolicitud {
      <<Entity / CU-1.1>>
      - idRecepcionSolicitud: UUID «PK»
      - registroDatosDelCliente: String#40;150#41;
      - definicionMontoYPlazo: String#40;100#41;
      - registroDestinoDelCredito: String#40;120#41;
      + registrarDatosDelCliente() Void
      + definirMontoYPlazo() Void
      + registrarDestinoDelCredito() Void
    }
    class ValidacionDeIdentidadKYC {
      <<Entity / CU-1.2>>
      - idValidacionKYC: UUID «PK»
      - idRecepcionSolicitud: UUID «FK»
      - verificacionCedulaDeIdentidad: Boolean
      - validacionBiometricaDelSolicitante: Boolean
      - consultaListasRestrictivasPLAFT: Boolean
      + verificarCedulaDeIdentidad() Boolean
      + validarBiometriaDelSolicitante() Boolean
      + consultarListasRestrictivasPLAFT() Boolean
    }
    class RecoleccionDocumental {
      <<Entity / CU-1.3>>
      - idRecoleccionDocumental: UUID «PK»
      - idRecepcionSolicitud: UUID «FK»
      - recoleccionIngresosYRolesDePago: String#40;255#41;
      - recepcionDeclaracionesTributarias: String#40;255#41;
      - registroRespaldosYGarantias: String#40;255#41;
      + recolectarIngresosYRolesDePago() Boolean
      + recibirDeclaracionesTributarias() Boolean
      + registrarRespaldosYGarantias() Boolean
    }
  }
  namespace 3_MOTORES_DEL_SISTEMA_Y_BASES_DE_DATOS_Actor_Secundario {
    class BDSolicitudes {
      <<Actor Secundario / BD Solicitudes>>
      - idBDSolicitudes: UUID «PK»
      - estadoBDSolicitudes: Boolean = true
      + almacenarRecepcionDeSolicitud() Boolean
    }
    class ServicioBiometricoRegCivil {
      <<Actor Secundario / Servicio KYC>>
      - idServicioBiometricoRegCivil: UUID «PK»
      - estadoServicioRegCivil: Boolean = true
      + procesarVerificacionCedulaYBiometria() Boolean
    }
    class OficialCumplimientoPLAFT {
      <<Actor Secundario / Listas PLA-FT>>
      - idOficialCumplimientoPLAFT: UUID «PK»
      - listasRestrictivasPLAFT: Boolean = true
      + ejecutarConsultaListasRestrictivasPLAFT() Boolean
    }
    class RepositorioExpedienteDigital {
      <<Actor Secundario / Repositorio Digital>>
      - idRepositorioExpedienteDigital: UUID «PK»
      - estadoRepositorioDigital: Boolean = true
      + almacenarRecoleccionDocumental() Boolean
    }
  }
  RecepcionDeSolicitud <.. ClienteSolicitante : 1..* inicia ▸
  ClienteSolicitante ..> RecoleccionDocumental : 1..* realiza ▸
  RecepcionDeSolicitud <.. AsesorNegocios : 1..* registra ▸
  ValidacionDeIdentidadKYC <.. AsesorNegocios : 1..* gestiona ▸
  RecepcionDeSolicitud *--> ValidacionDeIdentidadKYC : 1 .. 1 habilita KYC ▸
  RecepcionDeSolicitud *--> RecoleccionDocumental : 1 .. 1 conforma ▸
  BDSolicitudes <.. RecepcionDeSolicitud : 1..1 ejecuta en ▸
  ServicioBiometricoRegCivil <.. ValidacionDeIdentidadKYC : 1..1 ejecuta en ▸
  ValidacionDeIdentidadKYC ..> OficialCumplimientoPLAFT : 1..1 ejecuta en ▸
  RecoleccionDocumental ..> RepositorioExpedienteDigital : 1..1 ejecuta en ▸
  style ClienteSolicitante fill:#dbeafe,stroke:#1d4ed8,color:#111
  style AsesorNegocios fill:#dbeafe,stroke:#1d4ed8,color:#111
  style RecepcionDeSolicitud fill:#fef3c7,stroke:#d97706,color:#111
  style ValidacionDeIdentidadKYC fill:#fef3c7,stroke:#d97706,color:#111
  style RecoleccionDocumental fill:#fef3c7,stroke:#d97706,color:#111
  style BDSolicitudes fill:#dcfce7,stroke:#15803d,color:#111
  style ServicioBiometricoRegCivil fill:#dcfce7,stroke:#15803d,color:#111
  style OficialCumplimientoPLAFT fill:#dcfce7,stroke:#15803d,color:#111
  style RepositorioExpedienteDigital fill:#dcfce7,stroke:#15803d,color:#111
```

| Entidad | Atributos | Operación | Tipo de relación | Entidad relacionada |
| :--- | :--- | :--- | :--- | :--- |
| **ClienteSolicitante**<br>`«Actor Principal»` | `- idClienteSolicitante: UUID «PK»`<br>`- datosDelCliente: String(150)` | `+ iniciarRecepcionDeSolicitud(): RecepcionDeSolicitud`<br>`+ realizarRecoleccionDocumental(): RecoleccionDocumental` | • Asociación (`1 .. 1..* inicia ▸`)<br>• Asociación (`1 .. 1..* realiza ▸`) | • `RecepcionDeSolicitud`<br>• `RecoleccionDocumental` |
| **AsesorNegocios**<br>`«Actor Principal»` | `- idAsesorNegocios: UUID «PK»`<br>`- areaCaptacion: String(80)` | `+ ejecutarRecepcionDeSolicitud(): RecepcionDeSolicitud`<br>`+ iniciarValidacionIdentidadKYC(): ValidacionDeIdentidadKYC` | • Asociación (`1 .. 1..* registra ▸`)<br>• Asociación (`1 .. 1..* gestiona ▸`) | • `RecepcionDeSolicitud`<br>• `ValidacionDeIdentidadKYC` |
| **RecepcionDeSolicitud**<br>`«Entity / CU-1.1»` | `- idRecepcionSolicitud: UUID «PK»`<br>`- registroDatosDelCliente: String(150)`<br>`- definicionMontoYPlazo: String(100)`<br>`- registroDestinoDelCredito: String(120)` | `+ registrarDatosDelCliente(): Void`<br>`+ definirMontoYPlazo(): Void`<br>`+ registrarDestinoDelCredito(): Void` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Composición (`1 .. 1 habilita KYC ▸`)<br>• Composición (`1 .. 1 conforma ▸`) | • `BDSolicitudes`<br>• `ValidacionDeIdentidadKYC`<br>• `RecoleccionDocumental` |
| **ValidacionDeIdentidadKYC**<br>`«Entity / CU-1.2»` | `- idValidacionKYC: UUID «PK»`<br>`- idRecepcionSolicitud: UUID «FK»`<br>`- verificacionCedulaDeIdentidad: Boolean`<br>`- validacionBiometricaDelSolicitante: Boolean`<br>`- consultaListasRestrictivasPLAFT: Boolean` | `+ verificarCedulaDeIdentidad(): Boolean`<br>`+ validarBiometriaDelSolicitante(): Boolean`<br>`+ consultarListasRestrictivasPLAFT(): Boolean` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`1 .. 1 ejecuta en ▸`) | • `ServicioBiometricoRegCivil`<br>• `OficialCumplimientoPLAFT` |
| **RecoleccionDocumental**<br>`«Entity / CU-1.3»` | `- idRecoleccionDocumental: UUID «PK»`<br>`- idRecepcionSolicitud: UUID «FK»`<br>`- recoleccionIngresosYRolesDePago: String(255)`<br>`- recepcionDeclaracionesTributarias: String(255)`<br>`- registroRespaldosYGarantias: String(255)` | `+ recolectarIngresosYRolesDePago(): Boolean`<br>`+ recibirDeclaracionesTributarias(): Boolean`<br>`+ registrarRespaldosYGarantias(): Boolean` | • Asociación (`1 .. 1 ejecuta en ▸`) | • `RepositorioExpedienteDigital` |
| **BDSolicitudes**<br>`«Actor Secundario / BD Solicitudes»` | `- idBDSolicitudes: UUID «PK»`<br>`- estadoBDSolicitudes: Boolean = true` | `+ almacenarRecepcionDeSolicitud(): Boolean` | • Asociación entrante (`1 .. 1..* custodia`) | • `RecepcionDeSolicitud` |
| **ServicioBiometricoRegCivil**<br>`«Actor Secundario / Servicio KYC»` | `- idServicioBiometricoRegCivil: UUID «PK»`<br>`- estadoServicioRegCivil: Boolean = true` | `+ procesarVerificacionCedulaYBiometria(): Boolean` | • Asociación entrante (`1 .. 1..* valida`) | • `ValidacionDeIdentidadKYC` |
| **OficialCumplimientoPLAFT**<br>`«Actor Secundario / Listas PLA-FT»` | `- idOficialCumplimientoPLAFT: UUID «PK»`<br>`- listasRestrictivasPLAFT: Boolean = true` | `+ ejecutarConsultaListasRestrictivasPLAFT(): Boolean` | • Asociación entrante (`1 .. 1..* controla`) | • `ValidacionDeIdentidadKYC` |
| **RepositorioExpedienteDigital**<br>`«Actor Secundario / Repositorio Digital»` | `- idRepositorioExpedienteDigital: UUID «PK»`<br>`- estadoRepositorioDigital: Boolean = true` | `+ almacenarRecoleccionDocumental(): Boolean` | • Asociación entrante (`1 .. 1..* almacena`) | • `RecoleccionDocumental` |

### Etapa 2: Recolección y Consolidación de Datos (`DC-02` / `CU-02`)

**Figura 6.2.** DC-02: 2. Recolección y consolidación de datos

```mermaid
---
title: "DIAGRAMA DE CLASES / MODELO DE DOMINIO (DC-02 / CU-02) — ETAPA 2. RECOLECCIÓN Y CONSOLIDACIÓN DE DATOS [PAQUETE: pkg_02_recoleccion_consolidacion]"
config:
  layout: dagre
  look: classic
---
classDiagram
direction TB
  note "<b>Paquete UML:</b> pkg_02_recoleccion_consolidacion<br/><b>Caso de Uso Origen:</b> CU-02 — 2. Recolección y consolidación de datos<br/><br/><b>Clases de Entidad (Casos de Uso Base):</b><br/>• <b>RecoleccionDatosInternos</b> (CU-2.1 Recolectar datos internos)<br/>• <b>ConsultaDatosExternos</b> (CU-2.2 Consultar datos externos)<br/>• <b>IntegracionYLimpiezaDatos</b> (CU-2.3 Integrar y limpiar datos)<br/><br/><b>Motores y Bases de Datos Conectados:</b><br/>• <b>CoreBancarioDatosInternos</b><br/>• <b>BuroCentralRiesgosSBSEPS</b><br/>• <b>MotorIntegracionDatos</b>"
  namespace 1_ACTORES_PRINCIPALES_DEL_CASO_DE_USO_Actor_Principal {
    class AnalistaCreditoDatos {
      <<Actor Principal>>
      - idAnalistaCreditoDatos: UUID «PK»
      - areaCreditoDatos: String#40;80#41;
      + solicitarRecoleccionDatosInternos() RecoleccionDatosInternos
      + solicitarConsultaDatosExternos() ConsultaDatosExternos
      + recibirDatosConsolidados() IntegracionYLimpiezaDatos
    }
  }
  namespace 2_ENTIDADES_DE_DOMINIO_CASOS_DE_USO_BASE_Entity {
    class RecoleccionDatosInternos {
      <<Entity / CU-2.1>>
      - idRecoleccionInterna: UUID «PK»
      - consultaHistorialConLaEntidad: String#40;150#41;
      - evaluacionSaldosYAhorros: Decimal#40;12,2#41;
      - analisisComportamientoPagoInterno: String#40;100#41;
      + consultarHistorialConLaEntidad() String
      + evaluarSaldosYAhorros() Decimal
      + analizarComportamientoPagoInterno() String
    }
    class ConsultaDatosExternos {
      <<Entity / CU-2.2>>
      - idConsultaExterna: UUID «PK»
      - consultaABuroDeCredito: String#40;150#41;
      - consultaACentralDeRiesgosSBSEPS: String#40;150#41;
      + consultarBuroDeCredito() String
      + consultarCentralDeRiesgosSBSEPS() String
    }
    class IntegracionYLimpiezaDatos {
      <<Entity / CU-2.3 (Automático)>>
      - idIntegracionLimpieza: UUID «PK»
      - idRecoleccionInterna: UUID «FK»
      - idConsultaExterna: UUID «FK»
      - depuracionRegistrosEInconsistencias: Boolean
      - imputacionValoresFaltantes: Boolean
      - normalizacionYEstandarizacionVariables: Boolean
      + depurarRegistrosEInconsistencias() Boolean
      + imputarValoresFaltantes() Boolean
      + normalizarYEstandarizarVariables() Boolean
    }
  }
  namespace 3_MOTORES_DEL_SISTEMA_Y_BASES_DE_DATOS_Actor_Secundario {
    class CoreBancarioDatosInternos {
      <<Actor Secundario / BD Datos Internos>>
      - idCoreBancarioDatosInternos: UUID «PK»
      - estadoBDDatosInternos: Boolean = true
      + procesarConsultaHistorialSaldosYComportamiento() RecoleccionDatosInternos
    }
    class BuroCentralRiesgosSBSEPS {
      <<Actor Secundario / Buró y SB-SEPS>>
      - idBuroCentralRiesgosSBSEPS: UUID «PK»
      - estadoBuroCentralRiesgos: Boolean = true
      + procesarConsultaBuroYCentralDeRiesgosSBSEPS() ConsultaDatosExternos
    }
    class MotorIntegracionDatos {
      <<Motor del Sistema / BD Consolidada>>
      - idMotorIntegracionDatos: UUID «PK»
      - estadoBDConsolidada: Boolean = true
      + ejecutarDepuracionImputacionYNormalizacion() IntegracionYLimpiezaDatos
    }
  }
  RecoleccionDatosInternos <.. AnalistaCreditoDatos : 1..* solicita ▸
  AnalistaCreditoDatos ..> ConsultaDatosExternos : 1..* solicita ▸
  AnalistaCreditoDatos ..> IntegracionYLimpiezaDatos : 1..* recibe resultado ◂
  RecoleccionDatosInternos o--> IntegracionYLimpiezaDatos : 1 .. 1 alimenta ▸
  ConsultaDatosExternos o--> IntegracionYLimpiezaDatos : 1 .. 1 integra automático ▸
  CoreBancarioDatosInternos <.. RecoleccionDatosInternos : 1..1 ejecuta en ▸
  ConsultaDatosExternos ..> BuroCentralRiesgosSBSEPS : 1..1 ejecuta en ▸
  IntegracionYLimpiezaDatos ..> MotorIntegracionDatos : 1..1 ejecuta en ▸
  style AnalistaCreditoDatos fill:#dbeafe,stroke:#1d4ed8,color:#111
  style RecoleccionDatosInternos fill:#fef3c7,stroke:#d97706,color:#111
  style ConsultaDatosExternos fill:#fef3c7,stroke:#d97706,color:#111
  style IntegracionYLimpiezaDatos fill:#fef3c7,stroke:#d97706,color:#111
  style CoreBancarioDatosInternos fill:#dcfce7,stroke:#15803d,color:#111
  style BuroCentralRiesgosSBSEPS fill:#dcfce7,stroke:#15803d,color:#111
  style MotorIntegracionDatos fill:#dcfce7,stroke:#15803d,color:#111
```

| Entidad | Atributos | Operación | Tipo de relación | Entidad relacionada |
| :--- | :--- | :--- | :--- | :--- |
| **AnalistaCreditoDatos**<br>`«Actor Principal»` | `- idAnalistaCreditoDatos: UUID «PK»`<br>`- areaCreditoDatos: String(80)` | `+ solicitarRecoleccionDatosInternos(): RecoleccionDatosInternos`<br>`+ solicitarConsultaDatosExternos(): ConsultaDatosExternos`<br>`+ recibirDatosConsolidados(): IntegracionYLimpiezaDatos` | • Asociación (`1 .. 1..* solicita ▸`)<br>• Asociación (`1 .. 1..* solicita ▸`)<br>• Asociación (`1 .. 1..* recibe resultado ◂`) | • `RecoleccionDatosInternos`<br>• `ConsultaDatosExternos`<br>• `IntegracionYLimpiezaDatos` |
| **RecoleccionDatosInternos**<br>`«Entity / CU-2.1»` | `- idRecoleccionInterna: UUID «PK»`<br>`- consultaHistorialConLaEntidad: String(150)`<br>`- evaluacionSaldosYAhorros: Decimal(12,2)`<br>`- analisisComportamientoPagoInterno: String(100)` | `+ consultarHistorialConLaEntidad(): String`<br>`+ evaluarSaldosYAhorros(): Decimal`<br>`+ analizarComportamientoPagoInterno(): String` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Agregación (`1 .. 1 alimenta ▸`) | • `CoreBancarioDatosInternos`<br>• `IntegracionYLimpiezaDatos` |
| **ConsultaDatosExternos**<br>`«Entity / CU-2.2»` | `- idConsultaExterna: UUID «PK»`<br>`- consultaABuroDeCredito: String(150)`<br>`- consultaACentralDeRiesgosSBSEPS: String(150)` | `+ consultarBuroDeCredito(): String`<br>`+ consultarCentralDeRiesgosSBSEPS(): String` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Agregación (`1 .. 1 integra automático ▸`) | • `BuroCentralRiesgosSBSEPS`<br>• `IntegracionYLimpiezaDatos` |
| **IntegracionYLimpiezaDatos**<br>`«Entity / CU-2.3 (Automático)»` | `- idIntegracionLimpieza: UUID «PK»`<br>`- idRecoleccionInterna: UUID «FK»`<br>`- idConsultaExterna: UUID «FK»`<br>`- depuracionRegistrosEInconsistencias: Boolean`<br>`- imputacionValoresFaltantes: Boolean`<br>`- normalizacionYEstandarizacionVariables: Boolean` | `+ depurarRegistrosEInconsistencias(): Boolean`<br>`+ imputarValoresFaltantes(): Boolean`<br>`+ normalizarYEstandarizarVariables(): Boolean` | • Agregación entrante (`1 .. 1 integra`)<br>• Asociación (`1 .. 1 ejecuta en ▸`) | • `RecoleccionDatosInternos` / `ConsultaDatosExternos`<br>• `MotorIntegracionDatos` |
| **CoreBancarioDatosInternos**<br>`«Actor Secundario / BD Datos Internos»` | `- idCoreBancarioDatosInternos: UUID «PK»`<br>`- estadoBDDatosInternos: Boolean = true` | `+ procesarConsultaHistorialSaldosYComportamiento(): RecoleccionDatosInternos` | • Asociación entrante (`1 .. 1..* provee`) | • `RecoleccionDatosInternos` |
| **BuroCentralRiesgosSBSEPS**<br>`«Actor Secundario / Buró y SB-SEPS»` | `- idBuroCentralRiesgosSBSEPS: UUID «PK»`<br>`- estadoBuroCentralRiesgos: Boolean = true` | `+ procesarConsultaBuroYCentralDeRiesgosSBSEPS(): ConsultaDatosExternos` | • Asociación entrante (`1 .. 1..* provee`) | • `ConsultaDatosExternos` |
| **MotorIntegracionDatos**<br>`«Motor del Sistema / BD Consolidada»` | `- idMotorIntegracionDatos: UUID «PK»`<br>`- estadoBDConsolidada: Boolean = true` | `+ ejecutarDepuracionImputacionYNormalizacion(): IntegracionYLimpiezaDatos` | • Asociación entrante (`1 .. 1..* consolida`) | • `IntegracionYLimpiezaDatos` |

### Etapa 3: Evaluación y Cálculo del Score (`DC-03` / `CU-03`)

**Figura 6.3.** DC-03: 3. Evaluación y cálculo del score

```mermaid
---
title: "DIAGRAMA DE CLASES / MODELO DE DOMINIO (DC-03 / CU-03) — ETAPA 3. EVALUACIÓN Y CÁLCULO DEL SCORE [PAQUETE: pkg_03_evaluacion_calculo_score]"
config:
  layout: dagre
  look: classic
---
classDiagram
direction TB
  note "<b>Paquete UML:</b> pkg_03_evaluacion_calculo_score<br/><b>Caso de Uso Origen:</b> CU-03 — 3. Evaluación y cálculo del score<br/><br/><b>Clases de Entidad (Casos de Uso Base):</b><br/>• <b>FiltroPolitica</b> (CU-3.1 Aplicar filtros de política)<br/>• <b>AnalisisCapacidadDePago</b> (CU-3.2 Analizar capacidad de pago)<br/>• <b>AplicacionModeloScoring</b> (CU-3.3 Aplicar modelo de scoring)<br/>• <b>SegmentacionRiesgoCrediticio</b> (CU-3.4 Segmentar riesgo crediticio)<br/><br/><b>Motores y Bases de Datos Conectados:</b><br/>• <b>MotorReglasPoliticas</b><br/>• <b>MotorFinancieroCapacidad</b><br/>• <b>MotorScoringLLMRAG</b><br/>• <b>MotorSegmentacionRiesgo</b>"
  namespace 1_ACTORES_PRINCIPALES_DEL_CASO_DE_USO_Actor_Principal {
    class AnalistaRiesgoCrediticio {
      <<Actor Principal>>
      - idAnalistaRiesgoCrediticio: UUID «PK»
      - areaRiesgoCrediticio: String#40;80#41;
      + recibirCalificacionYScoreDelSistema() SegmentacionRiesgoCrediticio
    }
  }
  namespace 2_ENTIDADES_DE_DOMINIO_CASOS_DE_USO_BASE_Entity {
    class FiltroPolitica {
      <<Entity / CU-3.1 (Automático)>>
      - idFiltroPolitica: UUID «PK»
      - validacionEdadYCapacidadMinima: Boolean
      - verificacionMoraVigente: Boolean
      - controlUmbralSobreendeudamiento: Boolean
      + validarEdadYCapacidadMinima() Boolean
      + verificarMoraVigente() Boolean
      + controlarUmbralSobreendeudamiento() Boolean
    }
    class AnalisisCapacidadDePago {
      <<Entity / CU-3.2 (Automático)>>
      - idAnalisisCapacidadPago: UUID «PK»
      - calculoRatioCuotaIngreso: Decimal#40;5,4#41;
      - evaluacionNivelDeEndeudamiento: Decimal#40;5,4#41;
      - determinacionFlujoDeCajaDisponible: Decimal#40;12,2#41;
      + calcularRatioCuotaIngreso() Decimal
      + evaluarNivelDeEndeudamiento() Decimal
      + determinarFlujoCajaDisponible() Decimal
    }
    class AplicacionModeloScoring {
      <<Entity / CU-3.3 (Automático LLM y RAG)>>
      - idAplicacionScoring: UUID «PK»
      - inferenciaAutomaticaLLMYRAG: String#40;100#41;
      - calculoProbabilidadDefaultPD: Decimal#40;6,5#41;
      - transformacionAPuntajeCrediticioScore: Integer
      + inferirAutomaticamenteConLLMYRAG() String
      + calcularProbabilidadDefaultPD() Decimal
      + transformarAPuntajeCrediticioScore() Integer
    }
    class SegmentacionRiesgoCrediticio {
      <<Entity / CU-3.4 (Automático)>>
      - idSegmentacionRiesgo: UUID «PK»
      - evaluacionPuntosDeCorteCutOffs: Integer
      - asignacionACategoriaDeRiesgoABCDE: String#40;5#41;
      + evaluarPuntosDeCorteCutOffs() Integer
      + asignarCategoriaDeRiesgoABCDE() String
    }
  }
  namespace 3_MOTORES_DEL_SISTEMA_Y_BASES_DE_DATOS_Actor_Secundario {
    class MotorReglasPoliticas {
      <<Motor del Sistema / BD Políticas>>
      - idMotorReglasPoliticas: UUID «PK»
      - estadoBDPoliticas: Boolean = true
      + ejecutarFiltrosDePolitica() FiltroPolitica
    }
    class MotorFinancieroCapacidad {
      <<Motor del Sistema / BD Capacidad>>
      - idMotorFinancieroCapacidad: UUID «PK»
      - estadoBDCapacidadPago: Boolean = true
      + calcularCapacidadDePagoAutomatica() AnalisisCapacidadDePago
    }
    class MotorScoringLLMRAG {
      <<Motor Automático / Modelo LLM y RAG>>
      - idMotorScoringLLMRAG: UUID «PK»
      - modeloLLMYRAGActivo: Boolean = true
      + ejecutarScoringAutomaticoLLMYRAG() AplicacionModeloScoring
    }
    class MotorSegmentacionRiesgo {
      <<Motor del Sistema / BD Riesgo>>
      - idMotorSegmentacionRiesgo: UUID «PK»
      - estadoBDCalificacionesRiesgo: Boolean = true
      + ejecutarSegmentacionYEntregarAlAnalista() SegmentacionRiesgoCrediticio
    }
  }
  FiltroPolitica --> AnalisisCapacidadDePago : 1 .. 0..1 encadena automático ▸
  AnalisisCapacidadDePago --> AplicacionModeloScoring : 1 .. 1 encadena automático ▸
  AplicacionModeloScoring *--> SegmentacionRiesgoCrediticio : 1 .. 1 segmenta automático ▸
  AnalistaRiesgoCrediticio ..> SegmentacionRiesgoCrediticio : 1..* recibe resultado calculado ◂
  MotorReglasPoliticas <.. FiltroPolitica : 1..1 ejecuta en ▸
  AnalisisCapacidadDePago ..> MotorFinancieroCapacidad : 1..1 ejecuta en ▸
  AplicacionModeloScoring ..> MotorScoringLLMRAG : 1..1 ejecuta en ▸
  SegmentacionRiesgoCrediticio ..> MotorSegmentacionRiesgo : 1..1 ejecuta en ▸
  style AnalistaRiesgoCrediticio fill:#dbeafe,stroke:#1d4ed8,color:#111
  style FiltroPolitica fill:#fef3c7,stroke:#d97706,color:#111
  style AnalisisCapacidadDePago fill:#fef3c7,stroke:#d97706,color:#111
  style AplicacionModeloScoring fill:#fef3c7,stroke:#d97706,color:#111
  style SegmentacionRiesgoCrediticio fill:#fef3c7,stroke:#d97706,color:#111
  style MotorReglasPoliticas fill:#dcfce7,stroke:#15803d,color:#111
  style MotorFinancieroCapacidad fill:#dcfce7,stroke:#15803d,color:#111
  style MotorScoringLLMRAG fill:#dcfce7,stroke:#15803d,color:#111
  style MotorSegmentacionRiesgo fill:#dcfce7,stroke:#15803d,color:#111
```

| Entidad | Atributos | Operación | Tipo de relación | Entidad relacionada |
| :--- | :--- | :--- | :--- | :--- |
| **AnalistaRiesgoCrediticio**<br>`«Actor Principal»` | `- idAnalistaRiesgoCrediticio: UUID «PK»`<br>`- areaRiesgoCrediticio: String(80)` | `+ recibirCalificacionYScoreDelSistema(): SegmentacionRiesgoCrediticio` | • Asociación (`1 .. 1..* recibe resultado calculado ◂`) | • `SegmentacionRiesgoCrediticio` |
| **FiltroPolitica**<br>`«Entity / CU-3.1 (Automático)»` | `- idFiltroPolitica: UUID «PK»`<br>`- validacionEdadYCapacidadMinima: Boolean`<br>`- verificacionMoraVigente: Boolean`<br>`- controlUmbralSobreendeudamiento: Boolean` | `+ validarEdadYCapacidadMinima(): Boolean`<br>`+ verificarMoraVigente(): Boolean`<br>`+ controlarUmbralSobreendeudamiento(): Boolean` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`1 .. 0..1 encadena automático ▸`) | • `MotorReglasPoliticas`<br>• `AnalisisCapacidadDePago` |
| **AnalisisCapacidadDePago**<br>`«Entity / CU-3.2 (Automático)»` | `- idAnalisisCapacidadPago: UUID «PK»`<br>`- calculoRatioCuotaIngreso: Decimal(5,4)`<br>`- evaluacionNivelDeEndeudamiento: Decimal(5,4)`<br>`- determinacionFlujoDeCajaDisponible: Decimal(12,2)` | `+ calcularRatioCuotaIngreso(): Decimal`<br>`+ evaluarNivelDeEndeudamiento(): Decimal`<br>`+ determinarFlujoCajaDisponible(): Decimal` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`1 .. 1 encadena automático ▸`) | • `MotorFinancieroCapacidad`<br>• `AplicacionModeloScoring` |
| **AplicacionModeloScoring**<br>`«Entity / CU-3.3 (Automático LLM y RAG)»` | `- idAplicacionScoring: UUID «PK»`<br>`- inferenciaAutomaticaLLMYRAG: String(100)`<br>`- calculoProbabilidadDefaultPD: Decimal(6,5)`<br>`- transformacionAPuntajeCrediticioScore: Integer` | `+ inferirAutomaticamenteConLLMYRAG(): String`<br>`+ calcularProbabilidadDefaultPD(): Decimal`<br>`+ transformarAPuntajeCrediticioScore(): Integer` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Composición (`1 .. 1 segmenta automático ▸`) | • `MotorScoringLLMRAG`<br>• `SegmentacionRiesgoCrediticio` |
| **SegmentacionRiesgoCrediticio**<br>`«Entity / CU-3.4 (Automático)»` | `- idSegmentacionRiesgo: UUID «PK»`<br>`- evaluacionPuntosDeCorteCutOffs: Integer`<br>`- asignacionACategoriaDeRiesgoABCDE: String(5)` | `+ evaluarPuntosDeCorteCutOffs(): Integer`<br>`+ asignarCategoriaDeRiesgoABCDE(): String` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`1 .. 1..* entrega resultado a ▸`) | • `MotorSegmentacionRiesgo`<br>• `AnalistaRiesgoCrediticio` |
| **MotorReglasPoliticas**<br>`«Motor del Sistema / BD Políticas»` | `- idMotorReglasPoliticas: UUID «PK»`<br>`- estadoBDPoliticas: Boolean = true` | `+ ejecutarFiltrosDePolitica(): FiltroPolitica` | • Asociación entrante (`1 .. 1..* evalúa`) | • `FiltroPolitica` |
| **MotorFinancieroCapacidad**<br>`«Motor del Sistema / BD Capacidad»` | `- idMotorFinancieroCapacidad: UUID «PK»`<br>`- estadoBDCapacidadPago: Boolean = true` | `+ calcularCapacidadDePagoAutomatica(): AnalisisCapacidadDePago` | • Asociación entrante (`1 .. 1..* calcula`) | • `AnalisisCapacidadDePago` |
| **MotorScoringLLMRAG**<br>`«Motor Automático / Modelo LLM y RAG»` | `- idMotorScoringLLMRAG: UUID «PK»`<br>`- modeloLLMYRAGActivo: Boolean = true` | `+ ejecutarScoringAutomaticoLLMYRAG(): AplicacionModeloScoring` | • Asociación entrante (`1 .. 1..* calcula`) | • `AplicacionModeloScoring` |
| **MotorSegmentacionRiesgo**<br>`«Motor del Sistema / BD Riesgo»` | `- idMotorSegmentacionRiesgo: UUID «PK»`<br>`- estadoBDCalificacionesRiesgo: Boolean = true` | `+ ejecutarSegmentacionYEntregarAlAnalista(): SegmentacionRiesgoCrediticio` | • Asociación entrante (`1 .. 1..* clasifica`) | • `SegmentacionRiesgoCrediticio` |

### Etapa 4: Decisión Crediticia (`DC-04` / `CU-04`)

**Figura 6.4.** DC-04: 4. Decisión crediticia

```mermaid
---
title: "DIAGRAMA DE CLASES / MODELO DE DOMINIO (DC-04 / CU-04) — ETAPA 4. DECISIÓN CREDITICIA [PAQUETE: pkg_04_decision_crediticia]"
config:
  layout: dagre
  look: classic
---
classDiagram
direction TB
  note "<b>Paquete UML:</b> pkg_04_decision_crediticia<br/><b>Caso de Uso Origen:</b> CU-04 — 4. Decisión crediticia<br/><br/><b>Clases de Entidad (Casos de Uso Base):</b><br/>• <b>EvaluacionMatrizDecision</b> (CU-4.1 Evaluar en matriz de decisión)<br/>• <b>RevisionManualComite</b> (CU-4.2 Realizar revisión manual / comité)<br/>• <b>DefinicionCondicionesCrediticias</b> (CU-4.3 Definir condiciones crediticias)<br/><br/><b>Motores y Bases de Datos Conectados:</b><br/>• <b>MotorMatrizDecisionBDDictamenes</b><br/>• <b>BDResolucionesActasComite</b><br/>• <b>BDTarifarioCondiciones</b>"
  namespace 1_ACTORES_PRINCIPALES_DEL_CASO_DE_USO_Actor_Principal {
    class AnalistaCredito {
      <<Actor Principal>>
      - idAnalistaCredito: UUID «PK»
      - areaCredito: String#40;80#41;
      + recibirDictamenMatriz() EvaluacionMatrizDecision
      + derivarARevisionManualComite() RevisionManualComite
      + definirCondicionesCrediticias() DefinicionCondicionesCrediticias
    }
    class ComiteCredito {
      <<Actor Principal>>
      - idComiteCredito: UUID «PK»
      - integrantesComiteJefeCredito: String#40;120#41;
      + realizarRevisionManualComite() RevisionManualComite
    }
  }
  namespace 2_ENTIDADES_DE_DOMINIO_CASOS_DE_USO_BASE_Entity {
    class EvaluacionMatrizDecision {
      <<Entity / CU-4.1 (Automático)>>
      - idEvaluacionMatriz: UUID «PK»
      - cruceScoreVsMontoSolicitado: String#40;100#41;
      - contrastacionContraPoliticaRiesgo: Boolean
      - generacionDictamenAutomatico: String#40;40#41;
      + cruzarScoreVsMontoSolicitado() String
      + contrastarContraPoliticaDeRiesgo() Boolean
      + generarDictamenAutomatico() String
    }
    class RevisionManualComite {
      <<Entity / CU-4.2>>
      - idRevisionManualComite: UUID «PK»
      - analisisCasosEnZonaGris: String#40;150#41;
      - evaluacionYFalloParaMontosAltos: String#40;150#41;
      + analizarCasosEnZonaGris() String
      + evaluarYEmitirFalloParaMontosAltos() String
    }
    class DefinicionCondicionesCrediticias {
      <<Entity / CU-4.3>>
      - idDefinicionCondiciones: UUID «PK»
      - asignacionTasaInteresSegunRiesgo: Decimal#40;5,2#41;
      - definicionPlazoYCupoAprobado: String#40;100#41;
      - establecimientoGarantiasRequeridas: String#40;150#41;
      + asignarTasaDeInteresSegunRiesgo() Decimal
      + definirPlazoYCupoAprobado() String
      + establecerGarantiasRequeridas() String
    }
  }
  namespace 3_MOTORES_DEL_SISTEMA_Y_BASES_DE_DATOS_Actor_Secundario {
    class MotorMatrizDecisionBDDictamenes {
      <<Motor del Sistema / BD Dictámenes>>
      - idMotorMatrizDecision: UUID «PK»
      - estadoBDDictamenes: Boolean = true
      + ejecutarEvaluacionEnMatrizAutomatica() EvaluacionMatrizDecision
    }
    class BDResolucionesActasComite {
      <<Actor Secundario / BD Comité>>
      - idBDResolucionesComite: UUID «PK»
      - estadoBDActasComite: Boolean = true
      + registrarRevisionManualComite() RevisionManualComite
    }
    class BDTarifarioCondiciones {
      <<Actor Secundario / BD Tarifario>>
      - idBDTarifarioCondiciones: UUID «PK»
      - estadoBDTarifario: Boolean = true
      + procesarDefinicionCondicionesCrediticias() DefinicionCondicionesCrediticias
    }
  }
  EvaluacionMatrizDecision --> RevisionManualComite : 1 .. 0..1 deriva a comité ▸
  ComiteCredito ..> DefinicionCondicionesCrediticias : 1..* aprueba ▸
  DefinicionCondicionesCrediticias ..> BDTarifarioCondiciones : 1..1 ejecuta en ▸
  MotorMatrizDecisionBDDictamenes <.. EvaluacionMatrizDecision : 1..1 ejecuta en ▸
  RevisionManualComite <.. ComiteCredito : 1..* delibera en ▸
  RevisionManualComite --> DefinicionCondicionesCrediticias : 0..1 .. 1 habilita ▸
  AnalistaCredito ..> RevisionManualComite : 1..* escala a comité ▸
  RevisionManualComite ..> BDResolucionesActasComite : 1..1 ejecuta en ▸
  AnalistaCredito ..> EvaluacionMatrizDecision : 1..* recibe dictamen ◂
  AnalistaCredito ..> DefinicionCondicionesCrediticias : 1..* define ▸
  EvaluacionMatrizDecision --> DefinicionCondicionesCrediticias : 1 .. 0..1 habilita ▸
  style AnalistaCredito fill:#dbeafe,stroke:#1d4ed8,color:#111
  style ComiteCredito fill:#dbeafe,stroke:#1d4ed8,color:#111
  style EvaluacionMatrizDecision fill:#fef3c7,stroke:#d97706,color:#111
  style RevisionManualComite fill:#fef3c7,stroke:#d97706,color:#111
  style DefinicionCondicionesCrediticias fill:#fef3c7,stroke:#d97706,color:#111
  style MotorMatrizDecisionBDDictamenes fill:#dcfce7,stroke:#15803d,color:#111
  style BDResolucionesActasComite fill:#dcfce7,stroke:#15803d,color:#111
  style BDTarifarioCondiciones fill:#dcfce7,stroke:#15803d,color:#111
```

| Entidad | Atributos | Operación | Tipo de relación | Entidad relacionada |
| :--- | :--- | :--- | :--- | :--- |
| **AnalistaCredito**<br>`«Actor Principal»` | `- idAnalistaCredito: UUID «PK»`<br>`- areaCredito: String(80)` | `+ recibirDictamenMatriz(): EvaluacionMatrizDecision`<br>`+ derivarARevisionManualComite(): RevisionManualComite`<br>`+ definirCondicionesCrediticias(): DefinicionCondicionesCrediticias` | • Asociación (`1 .. 1..* recibe dictamen ◂`)<br>• Asociación (`1 .. 1..* escala a comité ▸`)<br>• Asociación (`1 .. 1..* define ▸`) | • `EvaluacionMatrizDecision`<br>• `RevisionManualComite`<br>• `DefinicionCondicionesCrediticias` |
| **ComiteCredito**<br>`«Actor Principal»` | `- idComiteCredito: UUID «PK»`<br>`- integrantesComiteJefeCredito: String(120)` | `+ realizarRevisionManualComite(): RevisionManualComite` | • Asociación (`1 .. 1..* delibera en ▸`)<br>• Asociación (`1 .. 1..* aprueba ▸`) | • `RevisionManualComite`<br>• `DefinicionCondicionesCrediticias` |
| **EvaluacionMatrizDecision**<br>`«Entity / CU-4.1 (Automático)»` | `- idEvaluacionMatriz: UUID «PK»`<br>`- cruceScoreVsMontoSolicitado: String(100)`<br>`- contrastacionContraPoliticaRiesgo: Boolean`<br>`- generacionDictamenAutomatico: String(40)` | `+ cruzarScoreVsMontoSolicitado(): String`<br>`+ contrastarContraPoliticaDeRiesgo(): Boolean`<br>`+ generarDictamenAutomatico(): String` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`1 .. 0..1 deriva a comité ▸`)<br>• Asociación (`1 .. 0..1 habilita ▸`) | • `MotorMatrizDecisionBDDictamenes`<br>• `RevisionManualComite`<br>• `DefinicionCondicionesCrediticias` |
| **RevisionManualComite**<br>`«Entity / CU-4.2»` | `- idRevisionManualComite: UUID «PK»`<br>`- analisisCasosEnZonaGris: String(150)`<br>`- evaluacionYFalloParaMontosAltos: String(150)` | `+ analizarCasosEnZonaGris(): String`<br>`+ evaluarYEmitirFalloParaMontosAltos(): String` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`0..1 .. 1 habilita ▸`) | • `BDResolucionesActasComite`<br>• `DefinicionCondicionesCrediticias` |
| **DefinicionCondicionesCrediticias**<br>`«Entity / CU-4.3»` | `- idDefinicionCondiciones: UUID «PK»`<br>`- asignacionTasaInteresSegunRiesgo: Decimal(5,2)`<br>`- definicionPlazoYCupoAprobado: String(100)`<br>`- establecimientoGarantiasRequeridas: String(150)` | `+ asignarTasaDeInteresSegunRiesgo(): Decimal`<br>`+ definirPlazoYCupoAprobado(): String`<br>`+ establecerGarantiasRequeridas(): String` | • Asociación (`1 .. 1 ejecuta en ▸`) | • `BDTarifarioCondiciones` |

### Etapa 5: Formalización y Desembolso (`DC-05` / `CU-05`)

**Figura 6.5.** DC-05: 5. Formalización y desembolso

```mermaid
---
title: "DIAGRAMA DE CLASES / MODELO DE DOMINIO (DC-05 / CU-05) — ETAPA 5. FORMALIZACIÓN Y DESEMBOLSO [PAQUETE: pkg_05_formalizacion_desembolso]"
config:
  layout: dagre
  look: classic
---
classDiagram
direction TB
  note "<b>Paquete UML:</b> pkg_05_formalizacion_desembolso<br/><b>Caso de Uso Origen:</b> CU-05 — 5. Formalización y desembolso<br/><br/><b>Clases de Entidad (Casos de Uso Base):</b><br/>• <b>GestionAceptacionCliente</b> (CU-5.1 Gestionar aceptación del cliente)<br/>• <b>EjecucionDesembolsoCredito</b> (CU-5.2 Ejecutar desembolso del crédito)<br/><br/><b>Motores y Bases de Datos Conectados:</b><br/>• <b>SistemaContratosBDGarantias</b><br/>• <b>CoreBancarioCuentasCartera</b>"
  namespace 1_ACTORES_PRINCIPALES_DEL_CASO_DE_USO_Actor_Principal {
    class ClienteSolicitante {
      <<Actor Principal>>
      - idClienteSolicitante: UUID «PK»
      - datosClienteSolicitante: String#40;150#41;
      + gestionarAceptacionDelCliente() GestionAceptacionCliente
      + recibirFondosYTablaDeAmortizacion() EjecucionDesembolsoCredito
    }
    class OficialOperaciones {
      <<Actor Principal>>
      - idOficialOperaciones: UUID «PK»
      - areaOperacionesTesoreria: String#40;80#41;
      + registrarAceptacionDelCliente() GestionAceptacionCliente
      + autorizarDesembolsoDelCredito() EjecucionDesembolsoCredito
    }
  }
  namespace 2_ENTIDADES_DE_DOMINIO_CASOS_DE_USO_BASE_Entity {
    class GestionAceptacionCliente {
      <<Entity / CU-5.1>>
      - idGestionAceptacion: UUID «PK»
      - firmaDeContratoYPagare: Boolean
      - constitucionFormalDeGarantias: Boolean
      + firmarContratoYPagare() Boolean
      + constituirFormalmenteGarantias() Boolean
    }
    class EjecucionDesembolsoCredito {
      <<Entity / CU-5.2 (Automático)>>
      - idEjecucionDesembolso: UUID «PK»
      - acreditacionDeFondosEnCuenta: Boolean
      - generacionDeTablaDeAmortizacion: Boolean
      + acreditarFondosEnCuenta() Boolean
      + generarTablaDeAmortizacion() Boolean
    }
  }
  namespace 3_MOTORES_DEL_SISTEMA_Y_BASES_DE_DATOS_Actor_Secundario {
    class SistemaContratosBDGarantias {
      <<Actor Secundario / BD Garantías>>
      - idSistemaContratosGarantias: UUID «PK»
      - estadoBDGarantiasLegales: Boolean = true
      + registrarFirmaYConstitucionGarantias() GestionAceptacionCliente
    }
    class CoreBancarioCuentasCartera {
      <<Motor del Sistema / Core Bancario>>
      - idCoreBancarioCuentasCartera: UUID «PK»
      - estadoBDCuentasCartera: Boolean = true
      + ejecutarAcreditacionYTablaDeAmortizacion() EjecucionDesembolsoCredito
    }
  }
  SistemaContratosBDGarantias <.. GestionAceptacionCliente : 1..1 ejecuta en ▸
  OficialOperaciones ..> EjecucionDesembolsoCredito : 1..* autoriza ▸
  ClienteSolicitante ..> GestionAceptacionCliente : 1..1 participa en ▸
  EjecucionDesembolsoCredito ..> CoreBancarioCuentasCartera : 1..1 ejecuta en ▸
  GestionAceptacionCliente *--> EjecucionDesembolsoCredito : 1 .. 1 habilita desembolso ▸
  GestionAceptacionCliente <.. OficialOperaciones : 1..* registra ▸
  ClienteSolicitante ..> EjecucionDesembolsoCredito : 1..1 recibe desembolso ◂
  style ClienteSolicitante fill:#dbeafe,stroke:#1d4ed8,color:#111
  style OficialOperaciones fill:#dbeafe,stroke:#1d4ed8,color:#111
  style GestionAceptacionCliente fill:#fef3c7,stroke:#d97706,color:#111
  style EjecucionDesembolsoCredito fill:#fef3c7,stroke:#d97706,color:#111
  style SistemaContratosBDGarantias fill:#dcfce7,stroke:#15803d,color:#111
  style CoreBancarioCuentasCartera fill:#dcfce7,stroke:#15803d,color:#111
```

| Entidad | Atributos | Operación | Tipo de relación | Entidad relacionada |
| :--- | :--- | :--- | :--- | :--- |
| **ClienteSolicitante**<br>`«Actor Principal»` | `- idClienteSolicitante: UUID «PK»`<br>`- datosClienteSolicitante: String(150)` | `+ gestionarAceptacionDelCliente(): GestionAceptacionCliente`<br>`+ recibirFondosYTablaDeAmortizacion(): EjecucionDesembolsoCredito` | • Asociación (`1 .. 1 participa en ▸`)<br>• Asociación (`1 .. 1 recibe desembolso ◂`) | • `GestionAceptacionCliente`<br>• `EjecucionDesembolsoCredito` |
| **OficialOperaciones**<br>`«Actor Principal»` | `- idOficialOperaciones: UUID «PK»`<br>`- areaOperacionesTesoreria: String(80)` | `+ registrarAceptacionDelCliente(): GestionAceptacionCliente`<br>`+ autorizarDesembolsoDelCredito(): EjecucionDesembolsoCredito` | • Asociación (`1 .. 1..* registra ▸`)<br>• Asociación (`1 .. 1..* autoriza ▸`) | • `GestionAceptacionCliente`<br>• `EjecucionDesembolsoCredito` |
| **GestionAceptacionCliente**<br>`«Entity / CU-5.1»` | `- idGestionAceptacion: UUID «PK»`<br>`- firmaDeContratoYPagare: Boolean`<br>`- constitucionFormalDeGarantias: Boolean` | `+ firmarContratoYPagare(): Boolean`<br>`+ constituirFormalmenteGarantias(): Boolean` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Composición (`1 .. 1 habilita desembolso ▸`) | • `SistemaContratosBDGarantias`<br>• `EjecucionDesembolsoCredito` |
| **EjecucionDesembolsoCredito**<br>`«Entity / CU-5.2 (Automático)»` | `- idEjecucionDesembolso: UUID «PK»`<br>`- acreditacionDeFondosEnCuenta: Boolean`<br>`- generacionDeTablaDeAmortizacion: Boolean` | `+ acreditarFondosEnCuenta(): Boolean`<br>`+ generarTablaDeAmortizacion(): Boolean` | • Asociación (`1 .. 1 ejecuta en ▸`) | • `CoreBancarioCuentasCartera` |

### Etapa 6: Seguimiento y Cobranza (`DC-06` / `CU-06`)

**Figura 6.6.** DC-06: 6. Seguimiento y cobranza

```mermaid
---
title: "DIAGRAMA DE CLASES / MODELO DE DOMINIO (DC-06 / CU-06) — ETAPA 6. SEGUIMIENTO Y COBRANZA [PAQUETE: pkg_06_seguimiento_cobranza]"
config:
  layout: dagre
  look: classic
---
classDiagram
direction TB
  note "<b>Paquete UML:</b> pkg_06_seguimiento_cobranza<br/><b>Caso de Uso Origen:</b> CU-06 — 6. Seguimiento y cobranza<br/><br/><b>Clases de Entidad (Casos de Uso Base):</b><br/>• <b>MonitoreoCarteraActiva</b> (CU-6.1 Monitorear cartera activa)<br/>• <b>EjecucionGestionCobranza</b> (CU-6.2 Ejecutar gestión de cobranza)<br/>• <b>CalculoProvisionesContables</b> (CU-6.3 Calcular provisiones contables)<br/><br/><b>Motores y Bases de Datos Conectados:</b><br/>• <b>BDMonitoreoCarteraAlertas</b><br/>• <b>SistemaCobranzaClienteDeudor</b><br/>• <b>SistemaContableBDProvisiones</b>"
  namespace 1_ACTORES_PRINCIPALES_DEL_CASO_DE_USO_Actor_Principal {
    class AnalistaCarteraRiesgos {
      <<Actor Principal>>
      - idAnalistaCarteraRiesgos: UUID «PK»
      - areaCarteraYRiesgos: String#40;80#41;
      + supervisarMonitoreoCarteraActiva() MonitoreoCarteraActiva
      + recibirProvisionesContables() CalculoProvisionesContables
    }
    class GestorCobranza {
      <<Actor Principal>>
      - idGestorCobranza: UUID «PK»
      - areaCobranza: String#40;80#41;
      + ejecutarGestionDeCobranza() EjecucionGestionCobranza
    }
  }
  namespace 2_ENTIDADES_DE_DOMINIO_CASOS_DE_USO_BASE_Entity {
    class MonitoreoCarteraActiva {
      <<Entity / CU-6.1 (Automático)>>
      - idMonitoreoCartera: UUID «PK»
      - ejecucionScoreDeComportamiento: Integer
      - emisionAlertasTempranasDeDeterioro: String#40;50#41;
      + ejecutarScoreDeComportamiento() Integer
      + emitirAlertasTempranasDeDeterioro() String
    }
    class EjecucionGestionCobranza {
      <<Entity / CU-6.2>>
      - idEjecucionCobranza: UUID «PK»
      - gestionDeCobranzaPreventiva: Boolean
      - gestionDeCobranzaTemprana: Boolean
      - gestionDeCobranzaJudicial: Boolean
      + ejecutarGestionDeCobranzaPreventiva() Boolean
      + ejecutarGestionDeCobranzaTemprana() Boolean
      + ejecutarGestionDeCobranzaJudicial() Boolean
    }
    class CalculoProvisionesContables {
      <<Entity / CU-6.3 (Automático)>>
      - idCalculoProvisiones: UUID «PK»
      - estimacionParametrosPD_LGD_EAD: String#40;100#41;
      - calculoPerdidaEsperada_PDxLGDxEAD: Decimal#40;12,2#41;
      + estimarParametrosPD_LGD_EAD() String
      + calcularPerdidaEsperada_PDxLGDxEAD() Decimal
    }
  }
  namespace 3_MOTORES_DEL_SISTEMA_Y_BASES_DE_DATOS_Actor_Secundario {
    class BDMonitoreoCarteraAlertas {
      <<Motor del Sistema / BD Monitoreo>>
      - idBDMonitoreoCarteraAlertas: UUID «PK»
      - estadoMotorAlertas: Boolean = true
      + ejecutarMonitoreoAutomaticoCartera() MonitoreoCarteraActiva
    }
    class SistemaCobranzaClienteDeudor {
      <<Actor Secundario / Sistema Cobranza>>
      - idSistemaCobranzaClienteDeudor: UUID «PK»
      - estadoSistemaCobranza: Boolean = true
      + procesarEjecucionGestionCobranza() EjecucionGestionCobranza
    }
    class SistemaContableBDProvisiones {
      <<Motor del Sistema / BD Provisiones>>
      - idSistemaContableBDProvisiones: UUID «PK»
      - estadoBDProvisiones: Boolean = true
      + calcularProvisionesAutomaticamente() CalculoProvisionesContables
    }
  }
  MonitoreoCarteraActiva <.. AnalistaCarteraRiesgos : 1..* recibe alertas ◂
  AnalistaCarteraRiesgos ..> CalculoProvisionesContables : 1..* recibe provisiones ◂
  EjecucionGestionCobranza <.. GestorCobranza : 1..* ejecuta ▸
  MonitoreoCarteraActiva --> EjecucionGestionCobranza : 1 .. 0..* activa cobranza ▸
  MonitoreoCarteraActiva --> CalculoProvisionesContables : 1 .. 1 alimenta provisión ▸
  BDMonitoreoCarteraAlertas <.. MonitoreoCarteraActiva : 1..1 ejecuta en ▸
  EjecucionGestionCobranza ..> SistemaCobranzaClienteDeudor : 1..1 ejecuta en ▸
  CalculoProvisionesContables ..> SistemaContableBDProvisiones : 1..1 ejecuta en ▸
  style AnalistaCarteraRiesgos fill:#dbeafe,stroke:#1d4ed8,color:#111
  style GestorCobranza fill:#dbeafe,stroke:#1d4ed8,color:#111
  style MonitoreoCarteraActiva fill:#fef3c7,stroke:#d97706,color:#111
  style EjecucionGestionCobranza fill:#fef3c7,stroke:#d97706,color:#111
  style CalculoProvisionesContables fill:#fef3c7,stroke:#d97706,color:#111
  style BDMonitoreoCarteraAlertas fill:#dcfce7,stroke:#15803d,color:#111
  style SistemaCobranzaClienteDeudor fill:#dcfce7,stroke:#15803d,color:#111
  style SistemaContableBDProvisiones fill:#dcfce7,stroke:#15803d,color:#111
```

| Entidad | Atributos | Operación | Tipo de relación | Entidad relacionada |
| :--- | :--- | :--- | :--- | :--- |
| **AnalistaCarteraRiesgos**<br>`«Actor Principal»` | `- idAnalistaCarteraRiesgos: UUID «PK»`<br>`- areaCarteraYRiesgos: String(80)` | `+ supervisarMonitoreoCarteraActiva(): MonitoreoCarteraActiva`<br>`+ recibirProvisionesContables(): CalculoProvisionesContables` | • Asociación (`1 .. 1..* recibe alertas ◂`)<br>• Asociación (`1 .. 1..* recibe provisiones ◂`) | • `MonitoreoCarteraActiva`<br>• `CalculoProvisionesContables` |
| **GestorCobranza**<br>`«Actor Principal»` | `- idGestorCobranza: UUID «PK»`<br>`- areaCobranza: String(80)` | `+ ejecutarGestionDeCobranza(): EjecucionGestionCobranza` | • Asociación (`1 .. 1..* ejecuta ▸`) | • `EjecucionGestionCobranza` |
| **MonitoreoCarteraActiva**<br>`«Entity / CU-6.1 (Automático)»` | `- idMonitoreoCartera: UUID «PK»`<br>`- ejecucionScoreDeComportamiento: Integer`<br>`- emisionAlertasTempranasDeDeterioro: String(50)` | `+ ejecutarScoreDeComportamiento(): Integer`<br>`+ emitirAlertasTempranasDeDeterioro(): String` | • Asociación (`1 .. 1 ejecuta en ▸`)<br>• Asociación (`1 .. 0..* activa cobranza ▸`)<br>• Asociación (`1 .. 1 alimenta provisión ▸`) | • `BDMonitoreoCarteraAlertas`<br>• `EjecucionGestionCobranza`<br>• `CalculoProvisionesContables` |
| **EjecucionGestionCobranza**<br>`«Entity / CU-6.2»` | `- idEjecucionCobranza: UUID «PK»`<br>`- gestionDeCobranzaPreventiva: Boolean`<br>`- gestionDeCobranzaTemprana: Boolean`<br>`- gestionDeCobranzaJudicial: Boolean` | `+ ejecutarGestionDeCobranzaPreventiva(): Boolean`<br>`+ ejecutarGestionDeCobranzaTemprana(): Boolean`<br>`+ ejecutarGestionDeCobranzaJudicial(): Boolean` | • Asociación (`1 .. 1 ejecuta en ▸`) | • `SistemaCobranzaClienteDeudor` |
| **CalculoProvisionesContables**<br>`«Entity / CU-6.3 (Automático)»` | `- idCalculoProvisiones: UUID «PK»`<br>`- estimacionParametrosPD_LGD_EAD: String(100)`<br>`- calculoPerdidaEsperada_PDxLGDxEAD: Decimal(12,2)` | `+ estimarParametrosPD_LGD_EAD(): String`<br>`+ calcularPerdidaEsperada_PDxLGDxEAD(): Decimal` | • Asociación (`1 .. 1 ejecuta en ▸`) | • `SistemaContableBDProvisiones` |


---

[← 4. Vista de Casos de Uso](4-vista-de-casos-de-uso) · [Inicio](Home) · [7. Vista de Procesos →](7-vista-de-procesos)
