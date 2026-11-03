# 4. VISTA DE CASOS DE USO

Los casos de uso del sistema se derivan directamente del Mapa de Capacidades y Flujo de Valor del proceso de evaluación e historial crediticio bancario, modelado en ArchiMate 3.2 (Value Stream + Capability) en 6 etapas de negocio (CU-01 a CU-06).

**Figura 4.0.** Vista General: Value Stream (Fases y Subfases) + Capability (Funcionalidades) — `modelo_score_crediticio_v2.archimate`

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 14
    rankSpacing: 34
    padding: 8
    wrappingWidth: 2000
    subGraphTitleMargin:
      top: 4
      bottom: 34
---
flowchart TB
  %% Cuatro filas independientes con columnas del mismo ancho: fases, subfases, relación subfase-capacidad y capacidades.
  %% Mermaid no fija coordenadas: así las columnas quedan alineadas como en la figura original.
  classDef fase fill:#f4d08c,stroke:#a08a5a,color:#111
  classDef sub fill:#f5dca8,stroke:#a08a5a,color:#111
  classDef item fill:#f9ead6,stroke:#a08a5a,color:#111
  classDef aux fill:none,stroke:none
  classDef vacio fill:none,stroke:none,color:transparent
  subgraph R1[" "]
    direction LR
    P1>"<div style='min-width:1059px'>&nbsp;<br/>1. Solicitud y captación<br/>&nbsp;</div>"]:::fase
    P2>"<div style='min-width:1059px'>&nbsp;<br/>2. Recolección y consolidación de datos<br/>&nbsp;</div>"]:::fase
    P3>"<div style='min-width:1441px'>&nbsp;<br/>3. Evaluación y cálculo del score<br/>&nbsp;</div>"]:::fase
    P4>"<div style='min-width:1059px'>&nbsp;<br/>4. Decisión crediticia<br/>&nbsp;</div>"]:::fase
    P5>"<div style='min-width:677px'>&nbsp;<br/>5. Formalización y desembolso<br/>&nbsp;</div>"]:::fase
    P6>"<div style='min-width:1059px'>&nbsp;<br/>6. Seguimiento y cobranza<br/>&nbsp;</div>"]:::fase
    P1 --> P2
    P2 --> P3
    P3 --> P4
    P4 --> P5
    P5 --> P6
  end
  subgraph R2[" "]
    direction LR
    S11>"<div style='min-width:295px'>&nbsp;<br/>1.1 Recepción de solicitud<br/>&nbsp;</div>"]:::sub
    S12>"<div style='min-width:295px'>&nbsp;<br/>1.2 Validación de identidad (KYC)<br/>&nbsp;</div>"]:::sub
    S13>"<div style='min-width:295px'>&nbsp;<br/>1.3 Recolección documental<br/>&nbsp;</div>"]:::sub
    S21>"<div style='min-width:295px'>&nbsp;<br/>2.1 Validación de Datos internos<br/>&nbsp;</div>"]:::sub
    S22>"<div style='min-width:295px'>&nbsp;<br/>2.2 Vaidación de Datos externos<br/>&nbsp;</div>"]:::sub
    S23>"<div style='min-width:295px'>&nbsp;<br/>2.3 Integración y limpieza<br/>&nbsp;</div>"]:::sub
    S31>"<div style='min-width:295px'>&nbsp;<br/>3.1 Filtros de política (knock-out)<br/>&nbsp;</div>"]:::sub
    S32>"<div style='min-width:295px'>&nbsp;<br/>3.2 Análisis de capacidad de pago<br/>&nbsp;</div>"]:::sub
    S33>"<div style='min-width:295px'>&nbsp;<br/>3.3 Aplicación del modelo<br/>&nbsp;</div>"]:::sub
    S34>"<div style='min-width:295px'>&nbsp;<br/>3.4 Segmentación de riesgo<br/>&nbsp;</div>"]:::sub
    S41>"<div style='min-width:295px'>&nbsp;<br/>4.1 Matriz de decisión<br/>&nbsp;</div>"]:::sub
    S42>"<div style='min-width:295px'>&nbsp;<br/>4.2 Revisión manual / comité<br/>&nbsp;</div>"]:::sub
    S43>"<div style='min-width:295px'>&nbsp;<br/>4.3 Definición de condiciones<br/>&nbsp;</div>"]:::sub
    S51>"<div style='min-width:295px'>&nbsp;<br/>5.1 Aceptación del cliente<br/>&nbsp;</div>"]:::sub
    S52>"<div style='min-width:295px'>&nbsp;<br/>5.2 Desembolso<br/>&nbsp;</div>"]:::sub
    S61>"<div style='min-width:295px'>&nbsp;<br/>6.1 Monitoreo de cartera<br/>&nbsp;</div>"]:::sub
    S62>"<div style='min-width:295px'>&nbsp;<br/>6.2 Gestión de cobranza<br/>&nbsp;</div>"]:::sub
    S63>"<div style='min-width:295px'>&nbsp;<br/>6.3 Provisiones<br/>&nbsp;</div>"]:::sub
    S11 --> S12
    S12 --> S13
    S13 --> S21
    S21 --> S22
    S22 --> S23
    S23 --> S31
    S31 --> S32
    S32 --> S33
    S33 --> S34
    S34 --> S41
    S41 --> S42
    S42 --> S43
    S43 --> S51
    S51 --> S52
    S52 --> S61
    S61 --> S62
    S62 --> S63
  end
  subgraph R3[" "]
    direction LR
    C11["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C12["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C13["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C21["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C22["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C23["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C31["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C32["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C33["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C34["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C41["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C42["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C43["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C51["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C52["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C61["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C62["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C63["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C11 ~~~ C12
    C12 ~~~ C13
    C13 ~~~ C21
    C21 ~~~ C22
    C22 ~~~ C23
    C23 ~~~ C31
    C31 ~~~ C32
    C32 ~~~ C33
    C33 ~~~ C34
    C34 ~~~ C41
    C41 ~~~ C42
    C42 ~~~ C43
    C43 ~~~ C51
    C51 ~~~ C52
    C52 ~~~ C61
    C61 ~~~ C62
    C62 ~~~ C63
  end
  subgraph R4[" "]
    direction LR
    subgraph F11["F1.1 Recepción y Registro de ▟<br/>Solicitud"]
      direction TB
      I111["<div style='min-width:257px'>✓ Registro de datos del ▟<br/>cliente</div>"]:::item
      I112["<div style='min-width:257px'>✓ Definición de monto y plazo ▟<br/>&nbsp;</div>"]:::item
      I113["<div style='min-width:257px'>✓ Registro de destino del ▟<br/>crédito</div>"]:::item
      I111 --> I112
      I112 --> I113
    end
    subgraph F12["F1.2 Validación de Identidad y ▟<br/>Cumplimiento"]
      direction TB
      I121["<div style='min-width:257px'>✓ Verificación de cédula de ▟<br/>identidad</div>"]:::item
      I122["<div style='min-width:257px'>✓ Validación biométrica del ▟<br/>solicitante</div>"]:::item
      I123["<div style='min-width:257px'>✓ Consulta en listas ▟<br/>restrictivas (PLA/FT)</div>"]:::item
      I121 --> I122
      I122 --> I123
    end
    subgraph F13["F1.3 Digitalización y Carga ▟<br/>Documental"]
      direction TB
      I131["<div style='min-width:257px'>✓ Recolección de ingresos y ▟<br/>roles de pago</div>"]:::item
      I132["<div style='min-width:257px'>✓ Recepción de declaraciones ▟<br/>tributarias</div>"]:::item
      I133["<div style='min-width:257px'>✓ Registro de respaldos y ▟<br/>garantías</div>"]:::item
      I131 --> I132
      I132 --> I133
    end
    subgraph F21["F2.1 Extracción de Datos ▟<br/>Internos"]
      direction TB
      I211["<div style='min-width:257px'>✓ Consulta de historial con la ▟<br/>entidad</div>"]:::item
      I212["<div style='min-width:257px'>✓ Evaluación de saldos y ▟<br/>ahorros</div>"]:::item
      I213["<div style='min-width:257px'>✓ Análisis de comportamiento ▟<br/>de pago interno</div>"]:::item
      I211 --> I212
      I212 --> I213
    end
    subgraph F22["F2.2 Consulta a Fuentes ▟<br/>Externas"]
      direction TB
      I221["<div style='min-width:257px'>✓ Consulta a buró de crédito ▟<br/>&nbsp;</div>"]:::item
      I222["<div style='min-width:257px'>✓ Consulta a central de ▟<br/>riesgos (SB/SEPS)</div>"]:::item
      I223["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I221 --> I222
      I222 ~~~ I223
    end
    subgraph F23["F2.3 Integración, Limpieza y ▟<br/>Normalización"]
      direction TB
      I231["<div style='min-width:257px'>✓ Depuración de registros e ▟<br/>inconsistencias</div>"]:::item
      I232["<div style='min-width:257px'>✓ Imputación de valores ▟<br/>faltantes</div>"]:::item
      I233["<div style='min-width:257px'>✓ Normalización y ▟<br/>estandarización de variables</div>"]:::item
      I231 --> I232
      I232 --> I233
    end
    subgraph F31["F3.1 Motor de Reglas y Filtros ▟<br/>Knock-Out"]
      direction TB
      I311["<div style='min-width:257px'>✓ Validación de edad y ▟<br/>capacidad mínima</div>"]:::item
      I312["<div style='min-width:257px'>✓ Verificación de mora vigente ▟<br/>&nbsp;</div>"]:::item
      I313["<div style='min-width:257px'>✓ Control de umbral de ▟<br/>sobreendeudamiento</div>"]:::item
      I311 --> I312
      I312 --> I313
    end
    subgraph F32["F3.2 Cálculo de Indicadores ▟<br/>Financieros"]
      direction TB
      I321["<div style='min-width:257px'>✓ Cálculo de ratio cuota / ▟<br/>ingreso</div>"]:::item
      I322["<div style='min-width:257px'>✓ Evaluación de nivel de ▟<br/>endeudamiento</div>"]:::item
      I323["<div style='min-width:257px'>✓ Determinación de flujo de ▟<br/>caja disponible</div>"]:::item
      I321 --> I322
      I322 --> I323
    end
    subgraph F33["F3.3 Ejecución del Modelo de ▟<br/>Scoring"]
      direction TB
      I331["<div style='min-width:257px'>✓ Inferencia por regresión ▟<br/>logística / ML</div>"]:::item
      I332["<div style='min-width:257px'>✓ Cálculo de probabilidad de ▟<br/>default (PD)</div>"]:::item
      I333["<div style='min-width:257px'>✓ Transformación a puntaje ▟<br/>crediticio (Score)</div>"]:::item
      I331 --> I332
      I332 --> I333
    end
    subgraph F34["F3.4 Clasificación y Rating de ▟<br/>Riesgo"]
      direction TB
      I341["<div style='min-width:257px'>✓ Evaluación de puntos de ▟<br/>corte (cut-offs)</div>"]:::item
      I342["<div style='min-width:257px'>✓ Asignación a categoría de ▟<br/>riesgo (A, B, C, D, E)</div>"]:::item
      I343["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I341 --> I342
      I342 ~~~ I343
    end
    subgraph F41["F4.1 Evaluación en Matriz de ▟<br/>Decisión"]
      direction TB
      I411["<div style='min-width:257px'>✓ Cruce de score vs. monto ▟<br/>solicitado</div>"]:::item
      I412["<div style='min-width:257px'>✓ Contrastación contra ▟<br/>política de riesgo</div>"]:::item
      I413["<div style='min-width:257px'>✓ Generación de dictamen ▟<br/>automático</div>"]:::item
      I411 --> I412
      I412 --> I413
    end
    subgraph F42["F4.2 Gestión de Comité de ▟<br/>Crédito"]
      direction TB
      I421["<div style='min-width:257px'>✓ Análisis de casos en zona ▟<br/>gris</div>"]:::item
      I422["<div style='min-width:257px'>✓ Evaluación y fallo para ▟<br/>montos altos</div>"]:::item
      I423["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I421 --> I422
      I422 ~~~ I423
    end
    subgraph F43["F4.3 Estructuración de ▟<br/>Condiciones Comerciales"]
      direction TB
      I431["<div style='min-width:257px'>✓ Asignación de tasa de ▟<br/>interés según riesgo</div>"]:::item
      I432["<div style='min-width:257px'>✓ Definición de plazo y cupo ▟<br/>aprobado</div>"]:::item
      I433["<div style='min-width:257px'>✓ Establecimiento de garantías ▟<br/>requeridas</div>"]:::item
      I431 --> I432
      I432 --> I433
    end
    subgraph F51["F5.1 Instrumentación y ▟<br/>Formalización Legal"]
      direction TB
      I511["<div style='min-width:257px'>✓ Firma de contrato y pagaré ▟<br/>&nbsp;</div>"]:::item
      I512["<div style='min-width:257px'>✓ Constitución formal de ▟<br/>garantías</div>"]:::item
      I513["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I511 --> I512
      I512 ~~~ I513
    end
    subgraph F52["F5.2 Liquidación y Activación ▟<br/>del Crédito"]
      direction TB
      I521["<div style='min-width:257px'>✓ Acreditación de fondos en ▟<br/>cuenta</div>"]:::item
      I522["<div style='min-width:257px'>✓ Generación de tabla de ▟<br/>amortización</div>"]:::item
      I523["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I521 --> I522
      I522 ~~~ I523
    end
    subgraph F61["F6.1 Seguimiento ▟<br/>Comportamental de Cartera"]
      direction TB
      I611["<div style='min-width:257px'>✓ Ejecución de score de ▟<br/>comportamiento</div>"]:::item
      I612["<div style='min-width:257px'>✓ Emisión de alertas tempranas ▟<br/>de deterioro</div>"]:::item
      I613["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I611 --> I612
      I612 ~~~ I613
    end
    subgraph F62["F6.2 Estrategia de Cobranza ▟<br/>Escalonada"]
      direction TB
      I621["<div style='min-width:257px'>✓ Gestión de cobranza ▟<br/>preventiva</div>"]:::item
      I622["<div style='min-width:257px'>✓ Gestión de cobranza temprana ▟<br/>&nbsp;</div>"]:::item
      I623["<div style='min-width:257px'>✓ Gestión de cobranza judicial ▟<br/>&nbsp;</div>"]:::item
      I621 --> I622
      I622 --> I623
    end
    subgraph F63["F6.3 Motor de Cálculo de ▟<br/>Provisiones"]
      direction TB
      I631["<div style='min-width:257px'>✓ Estimación de parámetros PD, ▟<br/>LGD y EAD</div>"]:::item
      I632["<div style='min-width:257px'>✓ Cálculo de pérdida esperada ▟<br/>(PD × LGD × EAD)</div>"]:::item
      I633["<div style='min-width:257px'>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I631 --> I632
      I632 ~~~ I633
    end
    F11 ~~~ F12
    F12 ~~~ F13
    F13 ~~~ F21
    F21 ~~~ F22
    F22 ~~~ F23
    F23 ~~~ F31
    F31 ~~~ F32
    F32 ~~~ F33
    F33 ~~~ F34
    F34 ~~~ F41
    F41 ~~~ F42
    F42 ~~~ F43
    F43 ~~~ F51
    F51 ~~~ F52
    F52 ~~~ F61
    F61 ~~~ F62
    F62 ~~~ F63
  end
  R1 ~~~ R2
  R2 ~~~ R3
  R3 ~~~ R4
  style R1 fill:transparent,stroke:transparent
  style R2 fill:transparent,stroke:transparent
  style R3 fill:transparent,stroke:transparent
  style R4 fill:transparent,stroke:transparent
  style F11 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F12 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F13 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F21 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F22 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F23 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F31 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F32 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F33 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F34 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F41 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F42 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F43 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F51 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F52 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F61 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F62 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F63 fill:#f5dca8,stroke:#a08a5a,color:#111
  linkStyle 39,40,41,42,43,44,45,46,47,49,50,51,52,53,54,55,56,57,59,60,61,63,64,65,67,69,71,72,73 stroke:#5b4a1f,stroke-width:1.2px
```

## 4.1. Especificación de Casos de Uso
| **Código** | **Caso de Uso Clave** | **Actor Principal** | **Impacto y Requisito Arquitectónico** |
| :--- | :--- | :--- | :--- |
| CU-01 | Solicitud y Captación | ClienteSolicitante (Cliente / Socio Solicitante), AsesorNegocios (Asesor de Negocios - Captación) | Casos base: CU-1.1 Recepción de solicitud, CU-1.2 Validación de identidad (KYC), CU-1.3 Recolección documental. Actores secundarios / motores: BDSolicitudes (Base de Datos de Solicitudes), ServicioBiometricoRegCivil (Servicio Biométrico y Registro Civil), OficialCumplimientoPLAFT (Oficial de Cumplimiento / Listas PLA-FT), RepositorioExpedienteDigital (Repositorio de Expediente Digital). |
| CU-02 | Recolección y Consolidación de Datos | AnalistaCreditoDatos (Analista de Crédito / Datos) | Casos base: CU-2.1 Recolectar datos internos, CU-2.2 Consultar datos externos, CU-2.3 Integrar y limpiar datos (Automático por el Sistema). Actores secundarios / motores: CoreBancarioDatosInternos (Core Bancario - BD Datos Internos), BuroCentralRiesgosSBSEPS (Buró de Crédito y Central de Riesgos SB/SEPS), MotorIntegracionDatos (Motor de Integración y BD de Datos Consolidados). |
| CU-03 | Evaluación y Cálculo del Score | AnalistaRiesgoCrediticio (Analista de Riesgo Crediticio — recibe y supervisa el resultado final calculado automáticamente por el sistema) | Casos base: CU-3.1 Aplicar filtros de política (Automático por el Sistema), CU-3.2 Analizar capacidad de pago (Automático por el Sistema), CU-3.3 Aplicar modelo de scoring (Automático por el Sistema con LLM y RAG), CU-3.4 Segmentar riesgo crediticio (Automático por el Sistema). Actores secundarios / motores: MotorReglasPoliticas (Motor de Reglas y BD de Políticas), MotorFinancieroCapacidad (Motor Financiero y BD de Capacidad de Pago), MotorScoringLLMRAG (Motor de Scoring Automático con LLM y RAG), MotorSegmentacionRiesgo (Motor de Segmentación y BD de Calificaciones de Riesgo). |
| CU-04 | Decisión Crediticia | AnalistaCredito (Analista de Crédito), ComiteCredito (Comité de Crédito / Jefe de Crédito) | Casos base: CU-4.1 Evaluar en matriz de decisión (Automático por el Sistema), CU-4.2 Realizar revisión manual / comité, CU-4.3 Definir condiciones crediticias. Actores secundarios / motores: MotorMatrizDecisionBDDictamenes (Motor de Matriz de Decisión - BD Dictámenes), BDResolucionesActasComite (BD de Resoluciones y Actas de Comité), BDTarifarioCondiciones (BD de Tarifario y Condiciones Crediticias). |
| CU-05 | Formalización y Desembolso | ClienteSolicitante (Cliente / Socio Solicitante), OficialOperaciones (Oficial de Operaciones / Tesorería) | Casos base: CU-5.1 Gestionar aceptación del cliente, CU-5.2 Ejecutar desembolso del crédito. Actores secundarios / motores: SistemaContratosBDGarantias (Sistema de Contratos y BD de Garantías Legales), CoreBancarioCuentasCartera (Core Bancario - BD Cuentas y Cartera Activa). |
| CU-06 | Seguimiento y Cobranza | AnalistaCarteraRiesgos (Analista de Cartera y Riesgos), GestorCobranza (Gestor de Cobranza) | Casos base: CU-6.1 Monitorear cartera activa (Automático por el Sistema), CU-6.2 Ejecutar gestión de cobranza, CU-6.3 Calcular provisiones contables (Automático por el Sistema). Actores secundarios / motores: BDMonitoreoCarteraAlertas (BD de Monitoreo de Cartera y Motor de Alertas), SistemaCobranzaClienteDeudor (Cliente / Socio Deudor y Sistema de Cobranza), SistemaContableBDProvisiones (Sistema Contable y BD de Provisiones). |

### CU-01: Solicitud y Captación

**Figura 4.1.** CU-01: Solicitud y Captación

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 18
    rankSpacing: 60
    padding: 10
    wrappingWidth: 500
---
flowchart LR
  classDef base fill:#fff2cc,stroke:#d6b656,color:#111
  classDef inc fill:#d5e8d4,stroke:#82b366,color:#111
  classDef ext fill:#fce4ec,stroke:#c2185b,color:#111
  classDef actor fill:none,stroke:none
  classDef aux fill:none,stroke:none
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Cliente / Socio<br/>Solicitante</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Asesor de Negocios<br/>(Captación)</b>"]:::actor
  subgraph SYS["<b>CU-01 — Sistema de Originación y Captación Crediticia — Etapa 1: Solicitud y Captación</b>"]
    U1(["<b>CU-1.1 Recepción de solicitud</b>"]):::base
    U2(["<b>CU-1.2 Validación de identidad (KYC)</b>"]):::base
    U3(["<b>CU-1.3 Recolección documental</b>"]):::base
    U1S1(["Registro de datos del cliente"]):::inc
    U1S2(["Definición de monto y plazo"]):::inc
    U1S3(["Registro de destino del crédito"]):::inc
    U2S1(["Verificación de cédula de identidad"]):::inc
    U2S2(["Validación biométrica del solicitante"]):::inc
    U2S3(["Consulta en listas restrictivas (PLA/FT)"]):::inc
    U3S1(["Recolección de ingresos y roles de pago"]):::inc
    U3S2(["Recepción de declaraciones tributarias"]):::inc
    U3S3(["Registro de respaldos y garantías"]):::ext
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Base de Datos de<br/>Solicitudes</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Servicio Biométrico y<br/>Registro Civil</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Oficial de Cumplimiento<br/>/ Listas PLA-FT</b>"]:::actor
  M4["◯<br/>╱│╲<br/>╱ ╲<br/><b>Repositorio de<br/>Expediente Digital</b>"]:::actor
  A1 --- U1
  A2 --- U1
  A1 --- U2
  A2 --- U2
  A1 --- U3
  A2 --- U3
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S3
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  U3 ~~~ U3S3
  U3S3 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U3
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U2S3 --- M3
  U3S1 --- M4
  U3S2 --- M4
  U3S3 --- M4
  linkStyle 0,1,2,3,4,5 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 6,7,8,9,10,11,12,13 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 15 stroke:#c2185b,stroke-width:1.5px
  linkStyle 16,17,18,19,20,21,22,23,24 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-01 |
| **Límite del Sistema** | CU-01 — Sistema de Originación y Captación Crediticia — Etapa 1: Solicitud y Captación |
| **Actor Principal** | ClienteSolicitante (Cliente / Socio Solicitante), AsesorNegocios (Asesor de Negocios - Captación) |
| **Actor Secundario / Motores del Sistema** | BDSolicitudes (Base de Datos de Solicitudes), ServicioBiometricoRegCivil (Servicio Biométrico y Registro Civil), OficialCumplimientoPLAFT (Oficial de Cumplimiento / Listas PLA-FT), RepositorioExpedienteDigital (Repositorio de Expediente Digital) |
| **Casos de Uso Base y Subcasos** | • CU-1.1 Recepción de solicitud: «include» Registro de datos del cliente, «include» Definición de monto y plazo, «include» Registro de destino del crédito<br> • CU-1.2 Validación de identidad (KYC): «include» Verificación de cédula de identidad, «include» Validación biométrica del solicitante, «include» Consulta en listas restrictivas (PLA/FT)<br> • CU-1.3 Recolección documental: «include» Recolección de ingresos y roles de pago, «include» Recepción de declaraciones tributarias, «extend» Registro de respaldos y garantías |
| **Prioridad** | Alta (Must) |

**Descripción**

Primera etapa del flujo de valor de evaluación crediticia bancaria en la que el ClienteSolicitante y el AsesorNegocios realizan el caso de uso CU-1.1 Recepción de solicitud (registro de datos del cliente, definición de monto y plazo y registro de destino del crédito) registrando la información en la BDSolicitudes. A continuación, se ejecuta el caso de uso CU-1.2 Validación de identidad (KYC) mediante la verificación de cédula de identidad y la validación biométrica del solicitante en el ServicioBiometricoRegCivil, junto con la consulta en listas restrictivas (PLA/FT) por el OficialCumplimientoPLAFT. Finalmente, se ejecuta el caso de uso CU-1.3 Recolección documental realizando la recolección de ingresos y roles de pago, la recepción de declaraciones tributarias y el registro de respaldos y garantías en el RepositorioExpedienteDigital.

**Precondiciones**

- El ClienteSolicitante acude o ingresa al canal de atención bancaria para presentar su solicitud junto al AsesorNegocios.

- La BDSolicitudes, el ServicioBiometricoRegCivil, el OficialCumplimientoPLAFT y el RepositorioExpedienteDigital deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                    |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El ClienteSolicitante inicia el caso de uso recepción de solicitud proporcionando la información para el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito ante el AsesorNegocios.             |
| **2**    | El AsesorNegocios ejecuta la recepción de solicitud completando el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito en la BDSolicitudes.                                                      |
| **3**    | La BDSolicitudes almacena el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito y habilita el caso de uso validación de identidad (KYC) al AsesorNegocios.                                      |
| **4**    | El AsesorNegocios inicia el caso de uso validación de identidad (KYC) solicitando la verificación de cédula de identidad y la validación biométrica del solicitante en el ServicioBiometricoRegCivil.                                           |
| **5**    | El ServicioBiometricoRegCivil procesa automáticamente la verificación de cédula de identidad y la validación biométrica del solicitante y remite la validación de identidad (KYC) al OficialCumplimientoPLAFT.                                  |
| **6**    | El OficialCumplimientoPLAFT completa la validación de identidad (KYC) realizando la consulta en listas restrictivas (PLA/FT) y habilita el caso de uso recolección documental al ClienteSolicitante.                                            |
| **7**    | El ClienteSolicitante realiza el caso de uso recolección documental entregando la recolección de ingresos y roles de pago, la recepción de declaraciones tributarias y el registro de respaldos y garantías en el RepositorioExpedienteDigital. |

**Postcondiciones**

- Queda registrada la recepción de solicitud con el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito en la BDSolicitudes (CU-1.1).

- Queda completada la validación de identidad (KYC) mediante la verificación de cédula de identidad, la validación biométrica del solicitante y la consulta en listas restrictivas (PLA/FT) (CU-1.2).

- Queda almacenada la recolección documental con ingresos y roles de pago, declaraciones tributarias y respaldos y garantías en el RepositorioExpedienteDigital (CU-1.3).

### CU-02: Recolección y Consolidación de Datos

**Figura 4.2.** CU-02: Recolección y Consolidación de Datos

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 18
    rankSpacing: 60
    padding: 10
    wrappingWidth: 500
---
flowchart LR
  classDef base fill:#fff2cc,stroke:#d6b656,color:#111
  classDef inc fill:#d5e8d4,stroke:#82b366,color:#111
  classDef ext fill:#fce4ec,stroke:#c2185b,color:#111
  classDef actor fill:none,stroke:none
  classDef aux fill:none,stroke:none
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Analista de Crédito /<br/>Datos</b>"]:::actor
  subgraph SYS["<b>CU-02 — Sistema de Recolección y Consolidación de Datos — Etapa 2: Recolección y Consolidación</b>"]
    %% J*: puntos de paso invisibles para que los <<include>> entre casos base queden en la misma columna
    J1((" ")):::aux
    U1(["<b>CU-2.1 Recolectar datos internos</b>"]):::base
    U2(["<b>CU-2.2 Consultar datos externos</b>"]):::base
    U3(["<b>CU-2.3 Integrar y limpiar datos</b>"]):::base
    U1S1(["Consulta de historial con la entidad"]):::inc
    U1S2(["Evaluación de saldos y ahorros"]):::inc
    U1S3(["Análisis de comportamiento de pago interno"]):::inc
    U2S1(["Consulta a buró de crédito"]):::inc
    U2S2(["Consulta a central de riesgos (SB/SEPS)"]):::inc
    U3S1(["Depuración de registros e inconsistencias"]):::inc
    U3S2(["Imputación de valores faltantes"]):::ext
    U3S3(["Normalización y estandarización de variables"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Core Bancario<br/>(BD Datos Internos)</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Buró de Crédito y<br/>Central de Riesgos (SB/SEPS)</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Integración y<br/>BD de Datos Consolidados</b>"]:::actor
  A1 ---- U1
  A1 ---- U2
  J1 -.-|"<i>&lt;&lt;include&gt;&gt;</i>"| U2
  J1 -.-> U3
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 ~~~ U3S2
  U3S2 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U3
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S3
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U3S1 --- M3
  U3S2 --- M3
  U3S3 --- M3
  linkStyle 0,1 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 2,3 stroke:#b45309,stroke-width:1.5px
  linkStyle 4,5,6,7,8,9,12 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 11 stroke:#c2185b,stroke-width:1.5px
  linkStyle 13,14,15,16,17,18,19,20 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-02 |
| **Límite del Sistema** | CU-02 — Sistema de Recolección y Consolidación de Datos — Etapa 2: Recolección y Consolidación |
| **Actor Principal** | AnalistaCreditoDatos (Analista de Crédito / Datos) |
| **Actor Secundario / Motores del Sistema** | CoreBancarioDatosInternos (Core Bancario - BD Datos Internos), BuroCentralRiesgosSBSEPS (Buró de Crédito y Central de Riesgos SB/SEPS), MotorIntegracionDatos (Motor de Integración y BD de Datos Consolidados) |
| **Casos de Uso Base y Subcasos** | • CU-2.1 Recolectar datos internos: «include» Consulta de historial con la entidad, «include» Evaluación de saldos y ahorros, «include» Análisis de comportamiento de pago interno<br> • CU-2.2 Consultar datos externos: «include» Consulta a buró de crédito, «include» Consulta a central de riesgos (SB/SEPS)<br> • CU-2.3 Integrar y limpiar datos (Automático por el Sistema): «include» Depuración de registros e inconsistencias, «extend» Imputación de valores faltantes, «include» Normalización y estandarización de variables |
| **Prioridad** | Alta (Must) |

**Descripción**

Segunda etapa del flujo de valor del historial crediticio bancario en la cual el AnalistaCreditoDatos solicita el caso de uso CU-2.1 Recolectar datos internos (consulta de historial con la entidad, evaluación de saldos y ahorros y análisis de comportamiento de pago interno) en el CoreBancarioDatosInternos, y el caso de uso CU-2.2 Consultar datos externos (consulta a buró de crédito y consulta a central de riesgos SB/SEPS) en el BuroCentralRiesgosSBSEPS. Con ambas fuentes históricas del solicitante, el MotorIntegracionDatos ejecuta automáticamente por el sistema el caso de uso CU-2.3 Integrar y limpiar datos realizando la depuración de registros e inconsistencias, la imputación de valores faltantes y la normalización y estandarización de variables.

**Precondiciones**

- Deben haberse completado la recepción de solicitud, la validación de identidad (KYC) y la recolección documental del CU-01.

- El CoreBancarioDatosInternos, el BuroCentralRiesgosSBSEPS y el MotorIntegracionDatos deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                                                    |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El AnalistaCreditoDatos inicia el caso de uso recolectar datos internos solicitando la consulta de historial con la entidad, la evaluación de saldos y ahorros y el análisis de comportamiento de pago interno en el CoreBancarioDatosInternos.                                                                 |
| **2**    | El CoreBancarioDatosInternos procesa automáticamente la consulta de historial con la entidad, la evaluación de saldos y ahorros y el análisis de comportamiento de pago interno y entrega los datos internos recolectados al AnalistaCreditoDatos.                                                              |
| **3**    | El AnalistaCreditoDatos inicia el caso de uso consultar datos externos ejecutando la consulta a buró de crédito y la consulta a central de riesgos (SB/SEPS) en el BuroCentralRiesgosSBSEPS.                                                                                                                    |
| **4**    | El BuroCentralRiesgosSBSEPS procesa la consulta a buró de crédito y la consulta a central de riesgos (SB/SEPS) y transfiere los antecedentes externos junto con los datos internos al MotorIntegracionDatos.                                                                                                    |
| **5**    | El MotorIntegracionDatos ejecuta automáticamente por el sistema el caso de uso integrar y limpiar datos realizando la depuración de registros e inconsistencias, la imputación de valores faltantes y la normalización y estandarización de variables y entrega los datos consolidados al AnalistaCreditoDatos. |

**Postcondiciones**

- Queda completado el caso de uso CU-2.1 Recolectar datos internos (consulta de historial con la entidad, evaluación de saldos y ahorros y análisis de comportamiento de pago interno) en el CoreBancarioDatosInternos.

- Queda completado el caso de uso CU-2.2 Consultar datos externos (consulta a buró de crédito y consulta a central de riesgos SB/SEPS) en el BuroCentralRiesgosSBSEPS.

- El sistema deja ejecutado automáticamente el caso de uso CU-2.3 Integrar y limpiar datos (depuración de registros e inconsistencias, imputación de valores faltantes y normalización y estandarización de variables) en el MotorIntegracionDatos.

### CU-03: Evaluación y Cálculo del Score

**Figura 4.3.** CU-03: Evaluación y Cálculo del Score

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 18
    rankSpacing: 60
    padding: 10
    wrappingWidth: 500
---
flowchart LR
  classDef base fill:#fff2cc,stroke:#d6b656,color:#111
  classDef inc fill:#d5e8d4,stroke:#82b366,color:#111
  classDef ext fill:#fce4ec,stroke:#c2185b,color:#111
  classDef actor fill:none,stroke:none
  classDef aux fill:none,stroke:none
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Analista de Riesgo<br/>Crediticio</b>"]:::actor
  subgraph SYS["<b>CU-03 — Sistema de Evaluación y Cálculo del Score — Etapa 3: Evaluación y Cálculo del Score</b>"]
    %% J*: puntos de paso invisibles para que los <<include>> entre casos base queden en la misma columna
    J1((" ")):::aux
    J2((" ")):::aux
    J3((" ")):::aux
    U1(["<b>CU-3.1 Aplicar filtros de política</b>"]):::base
    U2(["<b>CU-3.2 Analizar capacidad de pago</b>"]):::base
    U3(["<b>CU-3.3 Aplicar modelo de scoring</b>"]):::base
    U4(["<b>CU-3.4 Segmentar riesgo crediticio</b>"]):::base
    U1S1(["Validación de edad y capacidad mínima"]):::inc
    U1S2(["Verificación de mora vigente"]):::inc
    U1S3(["Control de umbral de sobreendeudamiento"]):::inc
    U2S1(["Cálculo de ratio cuota / ingreso"]):::inc
    U2S2(["Evaluación de nivel de endeudamiento"]):::inc
    U2S3(["Determinación de flujo de caja disponible"]):::inc
    U3S1(["Inferencia automática mediante LLM y RAG"]):::inc
    U3S2(["Cálculo de probabilidad de default (PD)"]):::inc
    U3S3(["Transformación a puntaje crediticio (Score)"]):::inc
    U4S1(["Evaluación de puntos de corte (cut-offs)"]):::inc
    U4S2(["Asignación a categoría de riesgo (A, B, C, D, E)"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Reglas y<br/>BD de Políticas</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor Financiero y<br/>BD de Capacidad de Pago</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Scoring Automático<br/>(Modelo LLM y RAG)</b>"]:::actor
  M4["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Segmentación y<br/>BD de Calificaciones de Riesgo</b>"]:::actor
  A1 ---- U4
  J1 -.-|"<i>&lt;&lt;include&gt;&gt;</i>"| U1
  J1 -.-> U2
  J2 -.-|"<i>&lt;&lt;include&gt;&gt;</i>"| U2
  J2 -.-> U3
  J3 -.-|"<i>&lt;&lt;include&gt;&gt;</i>"| U3
  J3 -.-> U4
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S3
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S3
  U4 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U4S1
  U4 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U4S2
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U2S3 --- M2
  U3S1 --- M3
  U3S2 --- M3
  U3S3 --- M3
  U4S1 --- M4
  U4S2 --- M4
  linkStyle 0 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 1,2,3,4,5,6 stroke:#b45309,stroke-width:1.5px
  linkStyle 7,8,9,10,11,12,13,14,15,16,17 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 18,19,20,21,22,23,24,25,26,27,28 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-03 |
| **Límite del Sistema** | CU-03 — Sistema de Evaluación y Cálculo del Score — Etapa 3: Evaluación y Cálculo del Score |
| **Actor Principal** | AnalistaRiesgoCrediticio (Analista de Riesgo Crediticio — recibe y supervisa el resultado final calculado automáticamente por el sistema) |
| **Actor Secundario / Motores del Sistema** | MotorReglasPoliticas (Motor de Reglas y BD de Políticas), MotorFinancieroCapacidad (Motor Financiero y BD de Capacidad de Pago), MotorScoringLLMRAG (Motor de Scoring Automático con LLM y RAG), MotorSegmentacionRiesgo (Motor de Segmentación y BD de Calificaciones de Riesgo) |
| **Casos de Uso Base y Subcasos** | • CU-3.1 Aplicar filtros de política (Automático por el Sistema): «include» Validación de edad y capacidad mínima, «include» Verificación de mora vigente, «include» Control de umbral de sobreendeudamiento<br> • CU-3.2 Analizar capacidad de pago (Automático por el Sistema): «include» Cálculo de ratio cuota / ingreso, «include» Evaluación de nivel de endeudamiento, «include» Determinación de flujo de caja disponible<br> • CU-3.3 Aplicar modelo de scoring (Automático por el Sistema con LLM y RAG): «include» Inferencia automática mediante LLM y RAG, «include» Cálculo de probabilidad de default (PD), «include» Transformación a puntaje crediticio (Score)<br> • CU-3.4 Segmentar riesgo crediticio (Automático por el Sistema): «include» Evaluación de puntos de corte (cut-offs), «include» Asignación a categoría de riesgo (A, B, C, D, E) |
| **Prioridad** | Alta (Must) |

**Descripción**

Tercera etapa del flujo de valor en la cual el inicio y cálculo de toda la evaluación y del modelo de scoring es realizado de manera completamente automática por el sistema, sin que el AnalistaRiesgoCrediticio inicie ni calcule manualmente el modelo. El MotorReglasPoliticas inicia automáticamente el caso de uso CU-3.1 Aplicar filtros de política (validación de edad y capacidad mínima, verificación de mora vigente y control de umbral de sobreendeudamiento) y encadena el expediente hacia el MotorFinancieroCapacidad para ejecutar automáticamente el caso de uso CU-3.2 Analizar capacidad de pago (cálculo de ratio cuota / ingreso, evaluación de nivel de endeudamiento y determinación de flujo de caja disponible). Seguidamente, el MotorScoringLLMRAG ejecuta automáticamente el caso de uso CU-3.3 Aplicar modelo de scoring mediante el modelo LLM y RAG (inferencia automática mediante LLM y RAG, cálculo de probabilidad de default PD y transformación a puntaje crediticio Score) y transfiere el puntaje al MotorSegmentacionRiesgo, el cual ejecuta automáticamente el caso de uso CU-3.4 Segmentar riesgo crediticio (evaluación de puntos de corte cut-offs y asignación a categoría de riesgo A, B, C, D, E) y entrega el resultado final calculado al AnalistaRiesgoCrediticio.

**Precondiciones**

- Los datos internos y externos del solicitante deben encontrarse integrados y limpios tras el CU-02.

- El MotorReglasPoliticas, el MotorFinancieroCapacidad, el MotorScoringLLMRAG y el MotorSegmentacionRiesgo deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                                                           |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El MotorReglasPoliticas inicia y ejecuta automáticamente por el sistema el caso de uso aplicar filtros de política realizando la validación de edad y capacidad mínima, la verificación de mora vigente y el control de umbral de sobreendeudamiento y transfiere el expediente aprobado al MotorFinancieroCapacidad.  |
| **2**    | El MotorFinancieroCapacidad ejecuta automáticamente por el sistema el caso de uso analizar capacidad de pago realizando el cálculo de ratio cuota / ingreso, la evaluación de nivel de endeudamiento y la determinación de flujo de caja disponible y envía los indicadores calculados al MotorScoringLLMRAG.          |
| **3**    | El MotorScoringLLMRAG ejecuta automáticamente por el sistema el caso de uso aplicar modelo de scoring realizando la inferencia automática mediante LLM y RAG, el cálculo de probabilidad de default (PD) y la transformación a puntaje crediticio (Score) y transfiere el puntaje obtenido al MotorSegmentacionRiesgo. |
| **4**    | El MotorSegmentacionRiesgo ejecuta automáticamente por el sistema el caso de uso segmentar riesgo crediticio mediante la evaluación de puntos de corte (cut-offs) y la asignación a categoría de riesgo (A, B, C, D, E) y entrega el puntaje y la calificación calculados al AnalistaRiesgoCrediticio.                 |

**Postcondiciones**

- El MotorReglasPoliticas deja ejecutado automáticamente el caso de uso CU-3.1 Aplicar filtros de política (validación de edad y capacidad mínima, verificación de mora vigente y control de umbral de sobreendeudamiento).

- El MotorFinancieroCapacidad deja calculado automáticamente el caso de uso CU-3.2 Analizar capacidad de pago (ratio cuota / ingreso, nivel de endeudamiento y flujo de caja disponible).

- El MotorScoringLLMRAG deja calculado automáticamente con el modelo LLM y RAG el caso de uso CU-3.3 Aplicar modelo de scoring (PD y Score) y el MotorSegmentacionRiesgo entrega la categoría de riesgo (A, B, C, D, E) al AnalistaRiesgoCrediticio (CU-3.4).

### CU-04: Decisión Crediticia

**Figura 4.4.** CU-04: Decisión Crediticia

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 18
    rankSpacing: 60
    padding: 10
    wrappingWidth: 500
---
flowchart LR
  classDef base fill:#fff2cc,stroke:#d6b656,color:#111
  classDef inc fill:#d5e8d4,stroke:#82b366,color:#111
  classDef ext fill:#fce4ec,stroke:#c2185b,color:#111
  classDef actor fill:none,stroke:none
  classDef aux fill:none,stroke:none
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Analista de Crédito</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Comité de Crédito /<br/>Jefe de Crédito</b>"]:::actor
  subgraph SYS["<b>CU-04 — Sistema de Dictamen y Comité de Crédito — Etapa 4: Decisión Crediticia</b>"]
    U1(["<b>CU-4.1 Evaluar en matriz de decisión</b>"]):::base
    U2(["<b>CU-4.2 Realizar revisión manual /<br/>comité</b>"]):::base
    U3(["<b>CU-4.3 Definir condiciones crediticias</b>"]):::base
    U1S1(["Cruce de score vs. monto solicitado"]):::inc
    U1S2(["Contrastación contra política de riesgo"]):::inc
    U1S3(["Generación de dictamen automático"]):::inc
    U2S1(["Análisis de casos en zona gris"]):::ext
    U2S2(["Evaluación y fallo para montos altos"]):::ext
    U3S1(["Asignación de tasa de interés según riesgo"]):::inc
    U3S2(["Definición de plazo y cupo aprobado"]):::inc
    U3S3(["Establecimiento de garantías requeridas"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Matriz de<br/>Decisión (BD Dictámenes)</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>BD de Resoluciones y<br/>Actas de Comité</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>BD de Tarifario y<br/>Condiciones Crediticias</b>"]:::actor
  A1 --- U1
  A1 --- U2
  A2 --- U2
  A1 --- U3
  A2 --- U3
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 ~~~ U2S1
  U2S1 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U2
  U2 ~~~ U2S2
  U2S2 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S3
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U3S1 --- M3
  U3S2 --- M3
  U3S3 --- M3
  linkStyle 0,1,2,3,4 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 5,6,7,12,13,14 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 9,11 stroke:#c2185b,stroke-width:1.5px
  linkStyle 15,16,17,18,19,20,21,22 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-04 |
| **Límite del Sistema** | CU-04 — Sistema de Dictamen y Comité de Crédito — Etapa 4: Decisión Crediticia |
| **Actor Principal** | AnalistaCredito (Analista de Crédito), ComiteCredito (Comité de Crédito / Jefe de Crédito) |
| **Actor Secundario / Motores del Sistema** | MotorMatrizDecisionBDDictamenes (Motor de Matriz de Decisión - BD Dictámenes), BDResolucionesActasComite (BD de Resoluciones y Actas de Comité), BDTarifarioCondiciones (BD de Tarifario y Condiciones Crediticias) |
| **Casos de Uso Base y Subcasos** | • CU-4.1 Evaluar en matriz de decisión (Automático por el Sistema): «include» Cruce de score vs. monto solicitado, «include» Contrastación contra política de riesgo, «include» Generación de dictamen automático<br> • CU-4.2 Realizar revisión manual / comité: «extend» Análisis de casos en zona gris, «extend» Evaluación y fallo para montos altos<br> • CU-4.3 Definir condiciones crediticias: «include» Asignación de tasa de interés según riesgo, «include» Definición de plazo y cupo aprobado, «include» Establecimiento de garantías requeridas |
| **Prioridad** | Alta (Must) |

**Descripción**

Cuarta etapa del flujo de valor en la que el MotorMatrizDecisionBDDictamenes ejecuta automáticamente por el sistema el caso de uso CU-4.1 Evaluar en matriz de decisión (cruce de score vs. monto solicitado, contrastación contra política de riesgo y generación de dictamen automático) y entrega el resultado al AnalistaCredito. Cuando la solicitud se ubica en zona gris o corresponde a un monto alto, el AnalistaCredito la deriva al ComiteCredito para ejecutar el caso de uso CU-4.2 Realizar revisión manual / comité (análisis de casos en zona gris y evaluación y fallo para montos altos), registrándose el fallo en la BDResolucionesActasComite. Finalmente, se ejecuta el caso de uso CU-4.3 Definir condiciones crediticias (asignación de tasa de interés según riesgo, definición de plazo y cupo aprobado y establecimiento de garantías requeridas) en la BDTarifarioCondiciones.

**Precondiciones**

- El sistema debe haber calculado automáticamente el puntaje crediticio y la segmentación de riesgo (A, B, C, D, E) en el CU-03.

- El MotorMatrizDecisionBDDictamenes, la BDResolucionesActasComite y la BDTarifarioCondiciones deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                                           |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El MotorMatrizDecisionBDDictamenes ejecuta automáticamente por el sistema el caso de uso evaluar en matriz de decisión realizando el cruce de score vs. monto solicitado, la contrastación contra política de riesgo y la generación de dictamen automático y entrega el resultado al AnalistaCredito. |
| **2**    | El AnalistaCredito revisa el dictamen emitido por la matriz y, en operaciones de zona gris o montos altos, inicia el caso de uso realizar revisión manual / comité solicitando el análisis de casos en zona gris y la evaluación y fallo para montos altos al ComiteCredito.                           |
| **3**    | El ComiteCredito ejecuta el caso de uso realizar revisión manual / comité completando el análisis de casos en zona gris y la evaluación y fallo para montos altos en la BDResolucionesActasComite.                                                                                                     |
| **4**    | La BDResolucionesActasComite almacena el análisis de casos en zona gris y la evaluación y fallo para montos altos y confirma la autorización al AnalistaCredito.                                                                                                                                       |
| **5**    | El AnalistaCredito inicia el caso de uso definir condiciones crediticias ejecutando la asignación de tasa de interés según riesgo, la definición de plazo y cupo aprobado y el establecimiento de garantías requeridas en la BDTarifarioCondiciones.                                                   |
| **6**    | La BDTarifarioCondiciones procesa la asignación de tasa de interés según riesgo, la definición de plazo y cupo aprobado y el establecimiento de garantías requeridas y confirma las condiciones crediticias al AnalistaCredito.                                                                        |

**Postcondiciones**

- El MotorMatrizDecisionBDDictamenes deja ejecutado automáticamente el caso de uso CU-4.1 Evaluar en matriz de decisión (cruce de score vs. monto solicitado, contrastación contra política de riesgo y generación de dictamen automático).

- Para casos en zona gris o montos altos, queda registrado el caso de uso CU-4.2 Realizar revisión manual / comité en la BDResolucionesActasComite.

- Queda completado el caso de uso CU-4.3 Definir condiciones crediticias (asignación de tasa de interés según riesgo, definición de plazo y cupo aprobado y establecimiento de garantías requeridas) en la BDTarifarioCondiciones.

### CU-05: Formalización y Desembolso

**Figura 4.5.** CU-05: Formalización y Desembolso

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 18
    rankSpacing: 60
    padding: 10
    wrappingWidth: 500
---
flowchart LR
  classDef base fill:#fff2cc,stroke:#d6b656,color:#111
  classDef inc fill:#d5e8d4,stroke:#82b366,color:#111
  classDef ext fill:#fce4ec,stroke:#c2185b,color:#111
  classDef actor fill:none,stroke:none
  classDef aux fill:none,stroke:none
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Cliente / Socio<br/>Solicitante</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Oficial de Operaciones<br/>/ Tesorería</b>"]:::actor
  subgraph SYS["<b>CU-05 — Sistema de Formalización y Desembolso — Etapa 5: Formalización y Desembolso</b>"]
    U1(["<b>CU-5.1 Gestionar aceptación del<br/>cliente</b>"]):::base
    U2(["<b>CU-5.2 Ejecutar desembolso del<br/>crédito</b>"]):::base
    U1S1(["Firma de contrato y pagaré"]):::inc
    U1S2(["Constitución formal de garantías"]):::inc
    U2S1(["Acreditación de fondos en cuenta"]):::inc
    U2S2(["Generación de tabla de amortización"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Sistema de Contratos y<br/>BD de Garantías Legales</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Core Bancario (BD Cuentas<br/>y Cartera Activa)</b>"]:::actor
  A1 --- U1
  A2 --- U1
  A2 --- U2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U1S1 --- M1
  U1S2 --- M1
  U2S1 --- M2
  U2S2 --- M2
  linkStyle 0,1,2 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 3,4,5,6 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 7,8,9,10 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-05 |
| **Límite del Sistema** | CU-05 — Sistema de Formalización y Desembolso — Etapa 5: Formalización y Desembolso |
| **Actor Principal** | ClienteSolicitante (Cliente / Socio Solicitante), OficialOperaciones (Oficial de Operaciones / Tesorería) |
| **Actor Secundario / Motores del Sistema** | SistemaContratosBDGarantias (Sistema de Contratos y BD de Garantías Legales), CoreBancarioCuentasCartera (Core Bancario - BD Cuentas y Cartera Activa) |
| **Casos de Uso Base y Subcasos** | • CU-5.1 Gestionar aceptación del cliente: «include» Firma de contrato y pagaré, «include» Constitución formal de garantías<br> • CU-5.2 Ejecutar desembolso del crédito: «include» Acreditación de fondos en cuenta, «include» Generación de tabla de amortización |
| **Prioridad** | Alta (Must) |

**Descripción**

Quinta etapa del flujo de valor donde el ClienteSolicitante y el OficialOperaciones ejecutan el caso de uso CU-5.1 Gestionar aceptación del cliente realizando la firma de contrato y pagaré y la constitución formal de garantías en el SistemaContratosBDGarantias. Posteriormente, el OficialOperaciones autoriza el caso de uso CU-5.2 Ejecutar desembolso del crédito en el CoreBancarioCuentasCartera, el cual realiza automáticamente la acreditación de fondos en cuenta y la generación de tabla de amortización.

**Precondiciones**

- Deben haberse completado la evaluación en matriz de decisión, la revisión manual / comité (cuando aplique) y la definición de condiciones crediticias del CU-04.

- El SistemaContratosBDGarantias y el CoreBancarioCuentasCartera deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                              |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El ClienteSolicitante inicia el caso de uso gestionar aceptación del cliente realizando la firma de contrato y pagaré y la constitución formal de garantías junto al OficialOperaciones.                                  |
| **2**    | El OficialOperaciones procesa el caso de uso gestionar aceptación del cliente registrando la firma de contrato y pagaré y la constitución formal de garantías en el SistemaContratosBDGarantias.                          |
| **3**    | El SistemaContratosBDGarantias confirma el registro de la firma de contrato y pagaré y la constitución formal de garantías y habilita el caso de uso ejecutar desembolso del crédito al OficialOperaciones.               |
| **4**    | El OficialOperaciones inicia el caso de uso ejecutar desembolso del crédito autorizando la operación en el CoreBancarioCuentasCartera.                                                                                    |
| **5**    | El CoreBancarioCuentasCartera ejecuta automáticamente por el sistema la acreditación de fondos en cuenta y la generación de tabla de amortización y entrega el desembolso y el cronograma de pagos al ClienteSolicitante. |

**Postcondiciones**

- Queda registrado el caso de uso CU-5.1 Gestionar aceptación del cliente (firma de contrato y pagaré y constitución formal de garantías) en el SistemaContratosBDGarantias.

- El CoreBancarioCuentasCartera deja ejecutado automáticamente el caso de uso CU-5.2 Ejecutar desembolso del crédito (acreditación de fondos en cuenta y generación de tabla de amortización).

### CU-06: Seguimiento y Cobranza

**Figura 4.6.** CU-06: Seguimiento y Cobranza

```mermaid
---
config:
  layout: dagre
  look: classic
  flowchart:
    curve: linear
    nodeSpacing: 18
    rankSpacing: 60
    padding: 10
    wrappingWidth: 500
---
flowchart LR
  classDef base fill:#fff2cc,stroke:#d6b656,color:#111
  classDef inc fill:#d5e8d4,stroke:#82b366,color:#111
  classDef ext fill:#fce4ec,stroke:#c2185b,color:#111
  classDef actor fill:none,stroke:none
  classDef aux fill:none,stroke:none
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Analista de Cartera<br/>y Riesgos</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Gestor de Cobranza</b>"]:::actor
  X1(("<span style='font-size:1px'>&nbsp;</span>")):::aux
  subgraph SYS["<b>CU-06 — Sistema de Seguimiento, Cobranza y Provisiones — Etapa 6: Seguimiento y Cobranza</b>"]
    U1(["<b>CU-6.1 Monitorear cartera activa</b>"]):::base
    U2(["<b>CU-6.2 Ejecutar gestión de cobranza</b>"]):::base
    U3(["<b>CU-6.3 Calcular provisiones contables</b>"]):::base
    U1S1(["Ejecución de score de comportamiento"]):::inc
    U1S2(["Emisión de alertas tempranas de deterioro"]):::inc
    U2S1(["Gestión de cobranza preventiva"]):::inc
    U2S2(["Gestión de cobranza temprana"]):::inc
    U2S3(["Gestión de cobranza judicial"]):::ext
    U3S1(["Estimación de parámetros PD, LGD y EAD"]):::inc
    U3S2(["Cálculo de pérdida esperada (PD × LGD × EAD)"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>BD de Monitoreo de Cartera<br/>y Motor de Alertas</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Cliente / Socio Deudor y<br/>Sistema de Cobranza</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Sistema Contable y<br/>BD de Provisiones</b>"]:::actor
  A1 --- U1
  A2 --- U2
  A1 --- X1
  X1 --- U3
  A2 ~~~ X1
  A2 ~~~ X1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U2 ~~~ U2S3
  U2S3 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  A1 ~~~ U2
  A2 ~~~ U3
  A2 ~~~ U3
  U1S1 --- M1
  U1S2 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U2S3 --- M2
  U3S1 --- M3
  U3S2 --- M3
  linkStyle 0,1,2,3 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 6,7,8,9,12,13 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 11 stroke:#c2185b,stroke-width:1.5px
  linkStyle 17,18,19,20,21,22,23 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
  style X1 fill:#1d4ed8,stroke:#1d4ed8
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-06 |
| **Límite del Sistema** | CU-06 — Sistema de Seguimiento, Cobranza y Provisiones — Etapa 6: Seguimiento y Cobranza |
| **Actor Principal** | AnalistaCarteraRiesgos (Analista de Cartera y Riesgos), GestorCobranza (Gestor de Cobranza) |
| **Actor Secundario / Motores del Sistema** | BDMonitoreoCarteraAlertas (BD de Monitoreo de Cartera y Motor de Alertas), SistemaCobranzaClienteDeudor (Cliente / Socio Deudor y Sistema de Cobranza), SistemaContableBDProvisiones (Sistema Contable y BD de Provisiones) |
| **Casos de Uso Base y Subcasos** | • CU-6.1 Monitorear cartera activa (Automático por el Sistema): «include» Ejecución de score de comportamiento, «include» Emisión de alertas tempranas de deterioro<br> • CU-6.2 Ejecutar gestión de cobranza: «include» Gestión de cobranza preventiva, «include» Gestión de cobranza temprana, «extend» Gestión de cobranza judicial<br> • CU-6.3 Calcular provisiones contables (Automático por el Sistema): «include» Estimación de parámetros PD, LGD y EAD, «include» Cálculo de pérdida esperada (PD × LGD × EAD) |
| **Prioridad** | Alta (Must) |

**Descripción**

Sexta etapa del flujo de valor en la cual la BDMonitoreoCarteraAlertas ejecuta automáticamente por el sistema el caso de uso CU-6.1 Monitorear cartera activa (ejecución de score de comportamiento y emisión de alertas tempranas de deterioro) y reporta las alertas al AnalistaCarteraRiesgos. Con base en dicho monitoreo, el AnalistaCarteraRiesgos deriva los casos al GestorCobranza, quien ejecuta el caso de uso CU-6.2 Ejecutar gestión de cobranza aplicando la gestión de cobranza preventiva, la gestión de cobranza temprana y la gestión de cobranza judicial en el SistemaCobranzaClienteDeudor. Finalmente, el SistemaContableBDProvisiones ejecuta automáticamente por el sistema el caso de uso CU-6.3 Calcular provisiones contables realizando la estimación de parámetros PD, LGD y EAD y el cálculo de pérdida esperada (PD × LGD × EAD) y entrega el reporte contable al AnalistaCarteraRiesgos.

**Precondiciones**

- El crédito debe haber sido desembolsado y encontrarse activo en cartera tras el CU-05.

- La BDMonitoreoCarteraAlertas, el SistemaCobranzaClienteDeudor y el SistemaContableBDProvisiones deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                  |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | La BDMonitoreoCarteraAlertas ejecuta automáticamente por el sistema el caso de uso monitorear cartera activa realizando la ejecución de score de comportamiento y la emisión de alertas tempranas de deterioro y entrega los resultados al AnalistaCarteraRiesgos.            |
| **2**    | El AnalistaCarteraRiesgos revisa las alertas emitidas por el sistema en el monitoreo de cartera activa y asigna los casos identificados al GestorCobranza.                                                                                                                    |
| **3**    | El GestorCobranza ejecuta el caso de uso ejecutar gestión de cobranza aplicando la gestión de cobranza preventiva, la gestión de cobranza temprana y la gestión de cobranza judicial en el SistemaCobranzaClienteDeudor.                                                      |
| **4**    | El SistemaCobranzaClienteDeudor procesa el resultado de la gestión de cobranza preventiva, la gestión de cobranza temprana y la gestión de cobranza judicial y transfiere el estado actualizado de la cartera al SistemaContableBDProvisiones.                                |
| **5**    | El SistemaContableBDProvisiones ejecuta automáticamente por el sistema el caso de uso calcular provisiones contables realizando la estimación de parámetros PD, LGD y EAD y el cálculo de pérdida esperada (PD × LGD × EAD) y entrega el resultado al AnalistaCarteraRiesgos. |

**Postcondiciones**

- La BDMonitoreoCarteraAlertas deja ejecutado automáticamente el caso de uso CU-6.1 Monitorear cartera activa (ejecución de score de comportamiento y emisión de alertas tempranas de deterioro).

- Queda ejecutado el caso de uso CU-6.2 Ejecutar gestión de cobranza (gestión de cobranza preventiva, gestión de cobranza temprana y gestión de cobranza judicial) en el SistemaCobranzaClienteDeudor.

- El SistemaContableBDProvisiones deja ejecutado automáticamente el caso de uso CU-6.3 Calcular provisiones contables (estimación de parámetros PD, LGD y EAD y cálculo de pérdida esperada PD × LGD × EAD).


---

[← 3. Objetivos y Restricciones](3-objetivos-y-restricciones) · [Inicio](Home) · [6. Vista Lógica →](6-vista-logica)
