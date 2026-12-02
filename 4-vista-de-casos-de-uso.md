# 4. VISTA DE CASOS DE USO

Los casos de uso del sistema se derivan directamente del Mapa de Capacidades y Flujo de Valor del proceso crediticio de la Cooperativa (Consulta AVAL), modelado en ArchiMate 3.2 (Value Stream + Capability) en `modelo_score_crediticio_v4.archimate`: 6 etapas de negocio (CU-01 a CU-06), 18 subfases (tres por etapa) y sus capacidades asociadas. Cada subfase del modelo se corresponde con un caso de uso base (CU-X.Y) y sus actividades con los subcasos «include» o «extend» de los diagramas. El Score crediticio no se calcula con un modelo propio: se obtiene del Buró AVAL en la validación de datos externos (CU-02) y se utiliza en la segmentación automática de riesgo (CU-03) y en la matriz de decisión (CU-04).

**Figura 4.0.** Vista General: Value Stream (Fases y Subfases) + Capability (Funcionalidades) — `modelo_score_crediticio_v4.archimate`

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
    P3>"<div style='min-width:1059px'>&nbsp;<br/>3. Evaluación y cálculo del score (AVAL)<br/>&nbsp;</div>"]:::fase
    P4>"<div style='min-width:1059px'>&nbsp;<br/>4. Decisión crediticia<br/>&nbsp;</div>"]:::fase
    P5>"<div style='min-width:1059px'>&nbsp;<br/>5. Formalización y desembolso<br/>&nbsp;</div>"]:::fase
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
    S22>"<div style='min-width:295px'>&nbsp;<br/>2.2 Validación de Datos externos (AVAL)<br/>&nbsp;</div>"]:::sub
    S23>"<div style='min-width:295px'>&nbsp;<br/>2.3 Centralización y limpieza<br/>&nbsp;</div>"]:::sub
    S31>"<div style='min-width:295px'>&nbsp;<br/>3.1 Filtros de política (knock-out)<br/>&nbsp;</div>"]:::sub
    S32>"<div style='min-width:295px'>&nbsp;<br/>3.2 Análisis de capacidad de pago<br/>&nbsp;</div>"]:::sub
    S33>"<div style='min-width:295px'>&nbsp;<br/>3.3 Segmentación de riesgo (AVAL)<br/>&nbsp;</div>"]:::sub
    S41>"<div style='min-width:295px'>&nbsp;<br/>4.1 Matriz de decisión automatizada<br/>&nbsp;</div>"]:::sub
    S42>"<div style='min-width:295px'>&nbsp;<br/>4.2 Revisión manual / comité<br/>&nbsp;</div>"]:::sub
    S43>"<div style='min-width:295px'>&nbsp;<br/>4.3 Definición de condiciones por línea<br/>&nbsp;</div>"]:::sub
    S51>"<div style='min-width:295px'>&nbsp;<br/>5.1 Validación del expediente<br/>&nbsp;</div>"]:::sub
    S52>"<div style='min-width:295px'>&nbsp;<br/>5.2 Instrumentación y firma<br/>&nbsp;</div>"]:::sub
    S53>"<div style='min-width:295px'>&nbsp;<br/>5.3 Desembolso y legalización<br/>&nbsp;</div>"]:::sub
    S61>"<div style='min-width:295px'>&nbsp;<br/>6.1 Descarga y monitoreo de cartera<br/>&nbsp;</div>"]:::sub
    S62>"<div style='min-width:295px'>&nbsp;<br/>6.2 Gestión de cobranza y visitas<br/>&nbsp;</div>"]:::sub
    S63>"<div style='min-width:295px'>&nbsp;<br/>6.3 Previsiones y reportes diarios<br/>&nbsp;</div>"]:::sub
    S11 --> S12
    S12 --> S13
    S13 --> S21
    S21 --> S22
    S22 --> S23
    S23 --> S31
    S31 --> S32
    S32 --> S33
    S33 --> S41
    S41 --> S42
    S42 --> S43
    S43 --> S51
    S51 --> S52
    S52 --> S53
    S53 --> S61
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
    C41["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C42["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C43["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C51["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C52["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
    C53["<div style='min-width:291px'><span style='font-size:40px'>↓ &nbsp; ⇡</span></div>"]:::aux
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
    C33 ~~~ C41
    C41 ~~~ C42
    C42 ~~~ C43
    C43 ~~~ C51
    C51 ~~~ C52
    C52 ~~~ C53
    C53 ~~~ C61
    C61 ~~~ C62
    C62 ~~~ C63
  end
  subgraph R4[" "]
    direction LR
    subgraph F11["F1.1 Recepción y Registro ▟<br/>Centralizado de Solicitud"]
      direction TB
      I111["<div style='min-width:257px'>✓ Registro centralizado del ▟<br/>socio (atención simultánea)<br/>&nbsp;</div>"]:::item
      I112["<div style='min-width:257px'>✓ Selección de línea (consumo ▟<br/>/ vivienda), monto y plazo<br/>&nbsp;</div>"]:::item
      I113["<div style='min-width:257px'>✓ Validación de presupuesto de ▟<br/>línea y destino del crédito<br/>&nbsp;</div>"]:::item
      I111 --> I112
      I112 --> I113
    end
    subgraph F12["F1.2 Validación de Identidad y ▟<br/>Autorización AVAL"]
      direction TB
      I121["<div style='min-width:257px'>✓ Verificación de cédula de ▟<br/>identidad del socio<br/>&nbsp;</div>"]:::item
      I122["<div style='min-width:257px'>✓ Validación biométrica y ▟<br/>autorización de consulta AVAL<br/>&nbsp;</div>"]:::item
      I123["<div style='min-width:257px'>✓ Consulta en listas ▟<br/>restrictivas y control<br/>(PLA/FT)</div>"]:::item
      I121 --> I122
      I122 --> I123
    end
    subgraph F13["F1.3 Simplificación y ▟<br/>Digitalización Documental"]
      direction TB
      I131["<div style='min-width:257px'>✓ Recolección de justificación ▟<br/>de ingresos y roles de pago<br/>&nbsp;</div>"]:::item
      I132["<div style='min-width:257px'>✓ Unificación de declaraciones ▟<br/>y seguros (reducción de 14<br/>docs)</div>"]:::item
      I133["<div style='min-width:257px'>✓ Registro digital de ▟<br/>respaldos y garantías<br/>&nbsp;</div>"]:::item
      I131 --> I132
      I132 --> I133
    end
    subgraph F21["F2.1 Extracción de Datos Internos ▟<br/>de la Cooperativa"]
      direction TB
      I211["<div style='min-width:257px'>✓ Consulta de historial ▟<br/>crediticio con la entidad<br/>&nbsp;</div>"]:::item
      I212["<div style='min-width:257px'>✓ Evaluación de saldos, encaje ▟<br/>y ahorros del socio<br/>&nbsp;</div>"]:::item
      I213["<div style='min-width:257px'>✓ Análisis de comportamiento ▟<br/>de pago y días de vencimiento<br/>&nbsp;</div>"]:::item
      I211 --> I212
      I212 --> I213
    end
    subgraph F22["F2.2 Consulta a Buró AVAL y ▟<br/>Central de Riesgos"]
      direction TB
      I221["<div style='min-width:257px'>✓ Consulta de score y reporte ▟<br/>crediticio en Buró AVAL<br/>&nbsp;</div>"]:::item
      I222["<div style='min-width:257px'>✓ Consulta de endeudamiento y ▟<br/>central de riesgos (SB/SEPS)<br/>&nbsp;</div>"]:::item
      I223["<div style='min-width:257px'>&nbsp;<br/>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I221 --> I222
      I222 ~~~ I223
    end
    subgraph F23["F2.3 Centralización, Limpieza y ▟<br/>Estandarización"]
      direction TB
      I231["<div style='min-width:257px'>✓ Depuración de registros e ▟<br/>inconsistencias (Interno +<br/>AVAL)</div>"]:::item
      I232["<div style='min-width:257px'>✓ Prevención de pérdida de ▟<br/>datos en solicitudes<br/>simultáneas</div>"]:::item
      I233["<div style='min-width:257px'>✓ Normalización de variables ▟<br/>para matrices automatizadas<br/>&nbsp;</div>"]:::item
      I231 --> I232
      I232 --> I233
    end
    subgraph F31["F3.1 Motor de Reglas y Políticas ▟<br/>de Negocio"]
      direction TB
      I311["<div style='min-width:257px'>✓ Validación de edad, ▟<br/>capacidad y vigencia de línea<br/>&nbsp;</div>"]:::item
      I312["<div style='min-width:257px'>✓ Verificación de mora vigente ▟<br/>y vencimientos en AVAL<br/>&nbsp;</div>"]:::item
      I313["<div style='min-width:257px'>✓ Control de umbral de ▟<br/>sobreendeudamiento del socio<br/>&nbsp;</div>"]:::item
      I311 --> I312
      I312 --> I313
    end
    subgraph F32["F3.2 Cálculo Automatizado de ▟<br/>Indicadores Financieros"]
      direction TB
      I321["<div style='min-width:257px'>✓ Cálculo automatizado de ▟<br/>ratio cuota / ingreso neto<br/>&nbsp;</div>"]:::item
      I322["<div style='min-width:257px'>✓ Evaluación de endeudamiento ▟<br/>consolidado (Cooperativa +<br/>AVAL)</div>"]:::item
      I323["<div style='min-width:257px'>✓ Determinación de flujo de ▟<br/>caja y liquidez disponible<br/>&nbsp;</div>"]:::item
      I321 --> I322
      I322 --> I323
    end
    subgraph F33["F3.3 Clasificación y Rating de ▟<br/>Riesgo (AVAL)"]
      direction TB
      I331["<div style='min-width:257px'>✓ Evaluación de puntos de ▟<br/>corte según Score AVAL<br/>&nbsp;</div>"]:::item
      I332["<div style='min-width:257px'>✓ Asignación de categoría de ▟<br/>riesgo (A, B, C, D, E)<br/>&nbsp;</div>"]:::item
      I333["<div style='min-width:257px'>&nbsp;<br/>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I331 --> I332
      I332 ~~~ I333
    end
    subgraph F41["F4.1 Evaluación en Matriz de ▟<br/>Decisión Automatizada"]
      direction TB
      I411["<div style='min-width:257px'>✓ Acceso directo de asesores a ▟<br/>matriz automatizada (Score<br/>AVAL)</div>"]:::item
      I412["<div style='min-width:257px'>✓ Contrastación contra ▟<br/>política de riesgo y<br/>presupuesto de línea</div>"]:::item
      I413["<div style='min-width:257px'>✓ Generación de dictamen ▟<br/>automático sin dependencia<br/>externa</div>"]:::item
      I411 --> I412
      I412 --> I413
    end
    subgraph F42["F4.2 Gestión de Comité y Revisión ▟<br/>de Crédito"]
      direction TB
      I421["<div style='min-width:257px'>✓ Análisis de casos en zona ▟<br/>gris o excepción de política<br/>&nbsp;</div>"]:::item
      I422["<div style='min-width:257px'>✓ Evaluación y fallo de ▟<br/>aprobación para montos altos<br/>&nbsp;</div>"]:::item
      I423["<div style='min-width:257px'>&nbsp;<br/>&nbsp;<br/>&nbsp;</div>"]:::vacio
      I421 --> I422
      I422 ~~~ I423
    end
    subgraph F43["F4.3 Estructuración de Condiciones ▟<br/>por Línea de Crédito"]
      direction TB
      I431["<div style='min-width:257px'>✓ Diferenciación de tasa de ▟<br/>interés (consumo vs. vivienda)<br/>&nbsp;</div>"]:::item
      I432["<div style='min-width:257px'>✓ Definición de plazo y cupo ▟<br/>aprobado según perfil AVAL<br/>&nbsp;</div>"]:::item
      I433["<div style='min-width:257px'>✓ Establecimiento de garantías ▟<br/>y seguros requeridos<br/>&nbsp;</div>"]:::item
      I431 --> I432
      I432 --> I433
    end
    subgraph F51["F5.1 Control Operativo del ▟<br/>Expediente Aprobado"]
      direction TB
      I511["<div style='min-width:257px'>✓ Verificación de aprobación ▟<br/>(fábrica / comité)<br/>&nbsp;</div>"]:::item
      I512["<div style='min-width:257px'>✓ Revisión de la ficha del ▟<br/>socio (datos, trabajo,<br/>referencias)</div>"]:::item
      I513["<div style='min-width:257px'>✓ Control de situación ▟<br/>económica y declaraciones<br/>(PEPS)</div>"]:::item
      I511 --> I512
      I512 --> I513
    end
    subgraph F52["F5.2 Instrumentación y Firma de la ▟<br/>Operación"]
      direction TB
      I521["<div style='min-width:257px'>✓ Registro de la operación ▟<br/>según tipo (original /<br/>renovación)</div>"]:::item
      I522["<div style='min-width:257px'>✓ Emisión de contrato, pagaré, ▟<br/>garantías y tabla de<br/>amortización</div>"]:::item
      I523["<div style='min-width:257px'>✓ Firma del socio y validación ▟<br/>de firmas con cédula<br/>&nbsp;</div>"]:::item
      I521 --> I522
      I522 --> I523
    end
    subgraph F53["F5.3 Desembolso y ▟<br/>Legalización"]
      direction TB
      I531["<div style='min-width:257px'>✓ Acreditación en cuenta y ▟<br/>débito de valores<br/>(desgravamen)</div>"]:::item
      I532["<div style='min-width:257px'>✓ Verificación del crédito ▟<br/>desembolsado<br/>&nbsp;</div>"]:::item
      I533["<div style='min-width:257px'>✓ Legalización y carga de ▟<br/>pagarés al sistema<br/>&nbsp;</div>"]:::item
      I531 --> I532
      I532 --> I533
    end
    subgraph F61["F6.1 Descarga, Filtrado y ▟<br/>Notificación de Cartera"]
      direction TB
      I611["<div style='min-width:257px'>✓ Automatización de descarga ▟<br/>diaria de cartera (4 asesores)<br/>&nbsp;</div>"]:::item
      I612["<div style='min-width:257px'>✓ Filtrado automático por ▟<br/>asesor, calificación de riesgo<br/>y días de vencimiento</div>"]:::item
      I613["<div style='min-width:257px'>✓ Emisión de alertas y ▟<br/>notificaciones de cobranza<br/>(sinergia proyecto externo)</div>"]:::item
      I611 --> I612
      I612 --> I613
    end
    subgraph F62["F6.2 Notificación en Territorio, ▟<br/>Renovaciones y Recuperación"]
      direction TB
      I621["<div style='min-width:257px'>✓ Notificación de cobranza en ▟<br/>domicilio y seguimiento de<br/>mora (~2 meses)</div>"]:::item
      I622["<div style='min-width:257px'>✓ Gestión de renovaciones y ▟<br/>acuerdos para socios sin<br/>capacidad de pago</div>"]:::item
      I623["<div style='min-width:257px'>✓ Facilitación de recaudo en ▟<br/>notificación y cobranza<br/>extrajudicial / judicial</div>"]:::item
      I621 --> I622
      I622 --> I623
    end
    subgraph F63["F6.3 Automatización de Previsiones ▟<br/>y Retroalimentación al Score"]
      direction TB
      I631["<div style='min-width:257px'>✓ Cálculo automatizado de ▟<br/>previsiones (sin hojas de<br/>cálculo)</div>"]:::item
      I632["<div style='min-width:257px'>✓ Generación automática de ▟<br/>reportes diarios de gestión y<br/>pérdida esperada</div>"]:::item
      I633["<div style='min-width:257px'>✓ Retroalimentación de mora, ▟<br/>notificaciones y renovaciones<br/>al score crediticio</div>"]:::item
      I631 --> I632
      I632 --> I633
    end
    F11 ~~~ F12
    F12 ~~~ F13
    F13 ~~~ F21
    F21 ~~~ F22
    F22 ~~~ F23
    F23 ~~~ F31
    F31 ~~~ F32
    F32 ~~~ F33
    F33 ~~~ F41
    F41 ~~~ F42
    F42 ~~~ F43
    F43 ~~~ F51
    F51 ~~~ F52
    F52 ~~~ F53
    F53 ~~~ F61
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
  style F41 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F42 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F43 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F51 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F52 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F53 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F61 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F62 fill:#f5dca8,stroke:#a08a5a,color:#111
  style F63 fill:#f5dca8,stroke:#a08a5a,color:#111
```



## 4.1. Especificación de Casos de Uso
| **Código** | **Caso de Uso Clave** | **Actor Principal** | **Impacto y Requisito Arquitectónico** |
| :--- | :--- | :--- | :--- |
| CU-01 | Solicitud y Captación | SocioSolicitante (Socio Solicitante), AsesorNegocios (Asesor de Negocios - Captación) | Casos base: CU-1.1 Recepción de solicitud, CU-1.2 Validación de identidad (KYC), CU-1.3 Recolección documental. Actores secundarios / motores: BDSolicitudes (Base de Datos de Solicitudes — registro centralizado del socio), ServicioBiometricoRegCivil (Servicio Biométrico y Registro Civil), OficialCumplimientoPLAFT (Oficial de Cumplimiento / Listas PLA-FT), RepositorioExpedienteDigital (Repositorio de Expediente Digital). |
| CU-02 | Recolección y Consolidación de Datos | AnalistaCreditoDatos (Analista de Crédito / Datos) | Casos base: CU-2.1 Validar datos internos, CU-2.2 Validar datos externos (AVAL), CU-2.3 Centralizar y limpiar datos. Actores secundarios / motores: CoreCooperativaDatosInternos (Core de la Cooperativa — BD de Datos Internos), BuroAVALCentralRiesgos (Buró AVAL y Central de Riesgos (SB/SEPS)), MotorIntegracionDatosConsolidados (Motor de Integración y BD de Datos Consolidados). |
| CU-03 | Evaluación y Cálculo del Score (AVAL) | AnalistaRiesgoCrediticio (Analista de Riesgo Crediticio — recibe y supervisa la calificación de riesgo calculada automáticamente por el sistema) | Casos base: CU-3.1 Aplicar filtros de política (Automático por el Sistema), CU-3.2 Analizar capacidad de pago (Automático por el Sistema), CU-3.3 Segmentar riesgo (AVAL) (Automático por el Sistema). Actores secundarios / motores: MotorReglasPoliticas (Motor de Reglas y BD de Políticas), MotorFinancieroCapacidad (Motor Financiero y BD de Capacidad de Pago), MotorSegmentacionRiesgo (Motor de Segmentación y BD de Calificaciones de Riesgo (AVAL)). |
| CU-04 | Decisión Crediticia | AsesorNegocios (Asesor de Negocios — acceso directo a la matriz automatizada), ComiteCreditoJefeCredito (Comité de Crédito / Jefe de Crédito) | Casos base: CU-4.1 Evaluar en matriz de decisión automatizada, CU-4.2 Realizar revisión manual / comité, CU-4.3 Definir condiciones por línea. Actores secundarios / motores: MotorMatrizDecision (Motor de Matriz de Decisión (BD Dictámenes)), BDResolucionesActasComite (BD de Resoluciones y Actas de Comité), BDTarifarioCondiciones (BD de Tarifario y Condiciones por Línea de Crédito). |
| CU-05 | Formalización y Desembolso | OficialOperaciones (Oficial de Operaciones), SocioSolicitante (Socio Solicitante), JefeAgencia (Jefe de Agencia) | Casos base: CU-5.1 Validar expediente, CU-5.2 Instrumentar y firmar operación, CU-5.3 Desembolsar y legalizar crédito. Actores secundarios / motores: CoreCooperativa (Core de la Cooperativa — Ficha del Socio, Cuentas y Cartera), SistemaContratosBDGarantias (Sistema de Contratos y BD de Garantías). |
| CU-06 | Seguimiento y Cobranza | AnalistaCarteraRiesgos (Analista de Cartera y Riesgos — asesores de cartera), GestorCobranza (Gestor de Cobranza / Personal de Campo) | Casos base: CU-6.1 Descargar y monitorear cartera, CU-6.2 Gestionar cobranza y visitas, CU-6.3 Calcular previsiones y reportes diarios (Automático por el Sistema). Actores secundarios / motores: BDMonitoreoCarteraMotorAlertas (BD de Monitoreo de Cartera y Motor de Alertas), SocioDeudorSistemaCobranza (Socio Deudor y Sistema de Cobranza), SistemaContableProvisionesScore (Sistema Contable, BD de Provisiones y Score Crediticio). |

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
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Socio<br/>Solicitante</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Asesor de Negocios</b>"]:::actor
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
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Base de Datos de<br/>Solicitudes (centralizada)</b>"]:::actor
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
| **Actor Principal** | SocioSolicitante (Socio Solicitante), AsesorNegocios (Asesor de Negocios - Captación) |
| **Actor Secundario / Motores del Sistema** | BDSolicitudes (Base de Datos de Solicitudes — registro centralizado del socio), ServicioBiometricoRegCivil (Servicio Biométrico y Registro Civil), OficialCumplimientoPLAFT (Oficial de Cumplimiento / Listas PLA-FT), RepositorioExpedienteDigital (Repositorio de Expediente Digital) |
| **Casos de Uso Base y Subcasos** | • CU-1.1 Recepción de solicitud: «include» Registro de datos del cliente, «include» Definición de monto y plazo, «include» Registro de destino del crédito<br> • CU-1.2 Validación de identidad (KYC): «include» Verificación de cédula de identidad, «include» Validación biométrica del solicitante, «include» Consulta en listas restrictivas (PLA/FT)<br> • CU-1.3 Recolección documental: «include» Recolección de ingresos y roles de pago, «include» Recepción de declaraciones tributarias, «extend» Registro de respaldos y garantías |
| **Prioridad** | Alta (Must) |

**Descripción**

Primera etapa del flujo de valor del proceso crediticio de la Cooperativa, en la que el SocioSolicitante y el AsesorNegocios realizan el caso de uso CU-1.1 Recepción de solicitud (registro de datos del cliente, definición de monto y plazo con selección de línea de consumo o vivienda, y registro de destino del crédito con validación del presupuesto de línea) registrando la información de forma centralizada en la BDSolicitudes, lo que permite la atención simultánea del socio. A continuación, se ejecuta el caso de uso CU-1.2 Validación de identidad (KYC) mediante la verificación de cédula de identidad y la validación biométrica del solicitante en el ServicioBiometricoRegCivil, que incluye la autorización de la consulta al Buró AVAL, junto con la consulta en listas restrictivas (PLA/FT) por el OficialCumplimientoPLAFT. Finalmente, se ejecuta el caso de uso CU-1.3 Recolección documental mediante la recolección de ingresos y roles de pago, la recepción de declaraciones tributarias (con declaraciones y seguros unificados para reducir la cantidad de documentos solicitados) y el registro de respaldos y garantías en el RepositorioExpedienteDigital. Entregables de la etapa: solicitud registrada, cliente validado y expediente digital.

**Precondiciones**

- El SocioSolicitante acude o ingresa al canal de atención de la Cooperativa para presentar su solicitud junto al AsesorNegocios.

- La BDSolicitudes, el ServicioBiometricoRegCivil, el OficialCumplimientoPLAFT y el RepositorioExpedienteDigital deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                      |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El SocioSolicitante inicia el caso de uso recepción de solicitud proporcionando la información para el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito ante el AsesorNegocios.                                 |
| **2**    | El AsesorNegocios ejecuta la recepción de solicitud completando el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito en la BDSolicitudes.                                                                        |
| **3**    | La BDSolicitudes almacena el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito y habilita el caso de uso validación de identidad (KYC) al AsesorNegocios.                                                        |
| **4**    | El AsesorNegocios inicia el caso de uso validación de identidad (KYC) solicitando la verificación de cédula de identidad y la validación biométrica del solicitante en el ServicioBiometricoRegCivil.                                                             |
| **5**    | El ServicioBiometricoRegCivil procesa automáticamente la verificación de cédula de identidad y la validación biométrica del solicitante, registra la autorización de consulta al Buró AVAL y remite la validación de identidad (KYC) al OficialCumplimientoPLAFT. |
| **6**    | El OficialCumplimientoPLAFT completa la validación de identidad (KYC) realizando la consulta en listas restrictivas (PLA/FT) y habilita el caso de uso recolección documental al SocioSolicitante.                                                                |
| **7**    | El SocioSolicitante realiza el caso de uso recolección documental entregando la recolección de ingresos y roles de pago, la recepción de declaraciones tributarias y el registro de respaldos y garantías en el RepositorioExpedienteDigital.                     |

**Postcondiciones**

- Queda registrada la recepción de solicitud con el registro de datos del cliente, la definición de monto y plazo y el registro de destino del crédito en la BDSolicitudes (CU-1.1).

- Queda completada la validación de identidad (KYC) mediante la verificación de cédula de identidad, la validación biométrica del solicitante y la consulta en listas restrictivas (PLA/FT) (CU-1.2).

- Queda almacenado el expediente digital con la recolección de ingresos y roles de pago, declaraciones tributarias y respaldos y garantías en el RepositorioExpedienteDigital (CU-1.3).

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
  subgraph SYS["<b>CU-02 — Sistema de Recolección y Consolidación de Datos — Etapa 2: Recolección y Consolidación de Datos</b>"]
    %% J*: puntos de paso invisibles para que los <<include>> entre casos base queden en la misma columna
    J1((" ")):::aux
    U1(["<b>CU-2.1 Validar datos internos</b>"]):::base
    U2(["<b>CU-2.2 Validar datos externos (AVAL)</b>"]):::base
    U3(["<b>CU-2.3 Centralizar y limpiar datos</b>"]):::base
    U1S1(["Consulta de historial con la entidad"]):::inc
    U1S2(["Evaluación de saldos y ahorros"]):::inc
    U1S3(["Análisis de comportamiento de pago interno"]):::inc
    U2S1(["Consulta a buró de crédito (AVAL)"]):::inc
    U2S2(["Consulta a central de riesgos (SB/SEPS)"]):::inc
    U3S1(["Depuración de registros e inconsistencias"]):::inc
    U3S2(["Imputación de valores faltantes"]):::ext
    U3S3(["Normalización y estandarización de variables"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Core de la Cooperativa<br/>(BD Datos Internos)</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Buró AVAL y Central de<br/>Riesgos (SB/SEPS)</b>"]:::actor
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
| **Límite del Sistema** | CU-02 — Sistema de Recolección y Consolidación de Datos — Etapa 2: Recolección y Consolidación de Datos |
| **Actor Principal** | AnalistaCreditoDatos (Analista de Crédito / Datos) |
| **Actor Secundario / Motores del Sistema** | CoreCooperativaDatosInternos (Core de la Cooperativa — BD de Datos Internos), BuroAVALCentralRiesgos (Buró AVAL y Central de Riesgos (SB/SEPS)), MotorIntegracionDatosConsolidados (Motor de Integración y BD de Datos Consolidados) |
| **Casos de Uso Base y Subcasos** | • CU-2.1 Validar datos internos: «include» Consulta de historial con la entidad, «include» Evaluación de saldos y ahorros, «include» Análisis de comportamiento de pago interno<br> • CU-2.2 Validar datos externos (AVAL): «include» Consulta a buró de crédito (AVAL), «include» Consulta a central de riesgos (SB/SEPS)<br> • CU-2.3 Centralizar y limpiar datos: «include» Depuración de registros e inconsistencias, «extend» Imputación de valores faltantes, «include» Normalización y estandarización de variables |
| **Prioridad** | Alta (Must) |

**Descripción**

Segunda etapa del flujo de valor en la que el AnalistaCreditoDatos ejecuta el caso de uso CU-2.1 Validar datos internos consultando en el CoreCooperativaDatosInternos el historial crediticio del socio con la entidad, la evaluación de saldos, encaje y ahorros, y el análisis de comportamiento de pago y días de vencimiento, obteniendo el perfil interno. Seguidamente ejecuta el caso de uso CU-2.2 Validar datos externos (AVAL) mediante la consulta al buró de crédito (score y reporte crediticio del Buró AVAL) y la consulta de endeudamiento en la central de riesgos (SB/SEPS), obteniendo el reporte y Score AVAL. Finalmente, el MotorIntegracionDatosConsolidados ejecuta el caso de uso CU-2.3 Centralizar y limpiar datos, realizando la depuración de registros e inconsistencias (interno y AVAL), la imputación de valores faltantes y la normalización y estandarización de variables para las matrices automatizadas, previniendo la pérdida de datos cuando existen solicitudes simultáneas. Entregable de la etapa: dataset consolidado.

**Precondiciones**

- Deben haberse completado la recepción de solicitud, la validación de identidad (KYC), con la autorización de consulta AVAL, y la recolección documental del CU-01.

- El CoreCooperativaDatosInternos, el BuroAVALCentralRiesgos y el MotorIntegracionDatosConsolidados deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                                                    |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El AnalistaCreditoDatos inicia el caso de uso validar datos internos solicitando la consulta de historial con la entidad, la evaluación de saldos y ahorros y el análisis de comportamiento de pago interno en el CoreCooperativaDatosInternos.                                                                 |
| **2**    | El CoreCooperativaDatosInternos procesa la consulta de historial con la entidad, la evaluación de saldos y ahorros y el análisis de comportamiento de pago interno y entrega el perfil interno al AnalistaCreditoDatos.                                                                                         |
| **3**    | El AnalistaCreditoDatos inicia el caso de uso validar datos externos (AVAL) solicitando la consulta a buró de crédito y la consulta a central de riesgos (SB/SEPS) al BuroAVALCentralRiesgos.                                                                                                                   |
| **4**    | El BuroAVALCentralRiesgos procesa la consulta a buró de crédito y la consulta a central de riesgos (SB/SEPS) y remite el reporte y Score AVAL al MotorIntegracionDatosConsolidados.                                                                                                                             |
| **5**    | El MotorIntegracionDatosConsolidados ejecuta automáticamente el caso de uso centralizar y limpiar datos realizando la depuración de registros e inconsistencias, la imputación de valores faltantes y la normalización y estandarización de variables y entrega el dataset consolidado al AnalistaCreditoDatos. |

**Postcondiciones**

- Queda validado el perfil interno con el historial con la entidad, los saldos y ahorros y el comportamiento de pago interno en el CoreCooperativaDatosInternos (CU-2.1).

- Queda validado el reporte y Score AVAL con la consulta a buró de crédito y a central de riesgos (SB/SEPS) en el BuroAVALCentralRiesgos (CU-2.2).

- Queda almacenado el dataset consolidado, depurado, imputado y normalizado, en el MotorIntegracionDatosConsolidados (CU-2.3).

### CU-03: Evaluación y Cálculo del Score (AVAL)

**Figura 4.3.** CU-03: Evaluación y Cálculo del Score (AVAL)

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
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Analista de<br/>Riesgo Crediticio</b>"]:::actor
  subgraph SYS["<b>CU-03 — Sistema de Evaluación y Cálculo del Score (AVAL) — Etapa 3: Evaluación y Cálculo del Score</b>"]
    %% J*: puntos de paso invisibles para que los <<include>> entre casos base queden en la misma columna
    J1((" ")):::aux
    J2((" ")):::aux
    U1(["<b>CU-3.1 Aplicar filtros de política</b>"]):::base
    U2(["<b>CU-3.2 Analizar capacidad de pago</b>"]):::base
    U3(["<b>CU-3.3 Segmentar riesgo (AVAL)</b>"]):::base
    U1S1(["Validación de edad y capacidad mínima"]):::inc
    U1S2(["Verificación de mora vigente"]):::inc
    U1S3(["Control de umbral de sobreendeudamiento"]):::inc
    U2S1(["Cálculo de ratio cuota / ingreso"]):::inc
    U2S2(["Evaluación de nivel de endeudamiento"]):::inc
    U2S3(["Determinación de flujo de caja disponible"]):::inc
    U3S1(["Evaluación de puntos de corte (cut-offs)"]):::inc
    U3S2(["Asignación a categoría de riesgo (A, B, C, D, E)"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Reglas y<br/>BD de Políticas</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor Financiero y BD<br/>de Capacidad de Pago</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Motor de Segmentación y<br/>BD de Calificaciones (AVAL)</b>"]:::actor
  A1 ---- U3
  J1 -.-|"<i>&lt;&lt;include&gt;&gt;</i>"| U1
  J1 -.-> U2
  J2 -.-|"<i>&lt;&lt;include&gt;&gt;</i>"| U2
  J2 -.-> U3
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S3
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U2S3 --- M2
  U3S1 --- M3
  U3S2 --- M3
  linkStyle 0 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 1,2,3,4 stroke:#b45309,stroke-width:1.5px
  linkStyle 5,6,7,8,9,10,11,12 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 13,14,15,16,17,18,19,20 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-03 |
| **Límite del Sistema** | CU-03 — Sistema de Evaluación y Cálculo del Score (AVAL) — Etapa 3: Evaluación y Cálculo del Score |
| **Actor Principal** | AnalistaRiesgoCrediticio (Analista de Riesgo Crediticio — recibe y supervisa la calificación de riesgo calculada automáticamente por el sistema) |
| **Actor Secundario / Motores del Sistema** | MotorReglasPoliticas (Motor de Reglas y BD de Políticas), MotorFinancieroCapacidad (Motor Financiero y BD de Capacidad de Pago), MotorSegmentacionRiesgo (Motor de Segmentación y BD de Calificaciones de Riesgo (AVAL)) |
| **Casos de Uso Base y Subcasos** | • CU-3.1 Aplicar filtros de política (Automático por el Sistema): «include» Validación de edad y capacidad mínima, «include» Verificación de mora vigente, «include» Control de umbral de sobreendeudamiento<br> • CU-3.2 Analizar capacidad de pago (Automático por el Sistema): «include» Cálculo de ratio cuota / ingreso, «include» Evaluación de nivel de endeudamiento, «include» Determinación de flujo de caja disponible<br> • CU-3.3 Segmentar riesgo (AVAL) (Automático por el Sistema): «include» Evaluación de puntos de corte (cut-offs), «include» Asignación a categoría de riesgo (A, B, C, D, E) |
| **Prioridad** | Alta (Must) |

**Descripción**

Tercera etapa del flujo de valor en la cual la evaluación se ejecuta de manera completamente automática por el sistema, sin que el AnalistaRiesgoCrediticio inicie ni calcule manualmente ninguna de sus actividades. El MotorReglasPoliticas inicia automáticamente el caso de uso CU-3.1 Aplicar filtros de política (validación de edad, capacidad mínima y vigencia de línea, verificación de mora vigente y vencimientos en AVAL y control del umbral de sobreendeudamiento), obteniendo el resultado aprobado / rechazado previo, y encadena el expediente hacia el MotorFinancieroCapacidad para ejecutar el caso de uso CU-3.2 Analizar capacidad de pago (cálculo del ratio cuota / ingreso neto, evaluación del endeudamiento consolidado Cooperativa + AVAL y determinación del flujo de caja y la liquidez disponible), obteniendo los indicadores financieros. Seguidamente, el MotorSegmentacionRiesgo ejecuta el caso de uso CU-3.3 Segmentar riesgo (AVAL), evaluando los puntos de corte (cut-offs) sobre el Score AVAL obtenido en la etapa 2 y asignando la categoría de riesgo (A, B, C, D, E). El Score no se calcula con un modelo propio de la Cooperativa: se toma el Score AVAL del buró. Entregable de la etapa: calificación de riesgo AVAL.

**Precondiciones**

- El dataset consolidado, con el perfil interno y el reporte y Score AVAL, debe encontrarse integrado y limpio tras el CU-02.

- El MotorReglasPoliticas, el MotorFinancieroCapacidad y el MotorSegmentacionRiesgo deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                                                                                              |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El MotorReglasPoliticas inicia y ejecuta automáticamente por el sistema el caso de uso aplicar filtros de política realizando la validación de edad y capacidad mínima, la verificación de mora vigente y el control de umbral de sobreendeudamiento y transfiere el expediente con el resultado aprobado / rechazado previo al MotorFinancieroCapacidad. |
| **2**    | El MotorFinancieroCapacidad ejecuta automáticamente por el sistema el caso de uso analizar capacidad de pago realizando el cálculo de ratio cuota / ingreso, la evaluación de nivel de endeudamiento y la determinación de flujo de caja disponible y envía los indicadores financieros al MotorSegmentacionRiesgo.                                       |
| **3**    | El MotorSegmentacionRiesgo ejecuta automáticamente por el sistema el caso de uso segmentar riesgo (AVAL) mediante la evaluación de puntos de corte (cut-offs) según el Score AVAL y la asignación a categoría de riesgo (A, B, C, D, E) y entrega la calificación de riesgo al AnalistaRiesgoCrediticio.                                                  |

**Postcondiciones**

- El MotorReglasPoliticas deja ejecutado automáticamente el caso de uso CU-3.1 Aplicar filtros de política (validación de edad y capacidad mínima, verificación de mora vigente y control de umbral de sobreendeudamiento) con el resultado aprobado / rechazado previo.

- El MotorFinancieroCapacidad deja calculado automáticamente el caso de uso CU-3.2 Analizar capacidad de pago (ratio cuota / ingreso, nivel de endeudamiento y flujo de caja disponible).

- El MotorSegmentacionRiesgo deja ejecutado automáticamente el caso de uso CU-3.3 Segmentar riesgo (AVAL) y entrega la categoría de riesgo (A, B, C, D, E) al AnalistaRiesgoCrediticio.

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
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Asesor de Negocios</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Comité de Crédito /<br/>Jefe de Crédito</b>"]:::actor
  X1(("<span style='font-size:1px'>&nbsp;</span>")):::aux
  subgraph SYS["<b>CU-04 — Sistema de Dictamen y Comité de Crédito — Etapa 4: Decisión Crediticia</b>"]
    U1(["<b>CU-4.1 Evaluar en matriz de decisión<br/>automatizada</b>"]):::base
    U2(["<b>CU-4.2 Realizar revisión manual /<br/>comité</b>"]):::base
    U3(["<b>CU-4.3 Definir condiciones por línea</b>"]):::base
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
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>BD de Resoluciones<br/>y Actas de Comité</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>BD de Tarifario y<br/>Condiciones por Línea</b>"]:::actor
  A1 --- U1
  A2 --- U2
  A1 --- X1
  X1 --- U3
  A2 ~~~ X1
  A2 ~~~ X1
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
  A1 ~~~ U2
  A2 ~~~ U3
  A2 ~~~ U3
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U3S1 --- M3
  U3S2 --- M3
  U3S3 --- M3
  linkStyle 0,1,2,3 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 6,7,8,13,14,15 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 10,12 stroke:#c2185b,stroke-width:1.5px
  linkStyle 19,20,21,22,23,24,25,26 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
  style X1 fill:#1d4ed8,stroke:#1d4ed8
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-04 |
| **Límite del Sistema** | CU-04 — Sistema de Dictamen y Comité de Crédito — Etapa 4: Decisión Crediticia |
| **Actor Principal** | AsesorNegocios (Asesor de Negocios — acceso directo a la matriz automatizada), ComiteCreditoJefeCredito (Comité de Crédito / Jefe de Crédito) |
| **Actor Secundario / Motores del Sistema** | MotorMatrizDecision (Motor de Matriz de Decisión (BD Dictámenes)), BDResolucionesActasComite (BD de Resoluciones y Actas de Comité), BDTarifarioCondiciones (BD de Tarifario y Condiciones por Línea de Crédito) |
| **Casos de Uso Base y Subcasos** | • CU-4.1 Evaluar en matriz de decisión automatizada: «include» Cruce de score vs. monto solicitado, «include» Contrastación contra política de riesgo, «include» Generación de dictamen automático<br> • CU-4.2 Realizar revisión manual / comité: «extend» Análisis de casos en zona gris, «extend» Evaluación y fallo para montos altos<br> • CU-4.3 Definir condiciones por línea: «include» Asignación de tasa de interés según riesgo, «include» Definición de plazo y cupo aprobado, «include» Establecimiento de garantías requeridas |
| **Prioridad** | Alta (Must) |

**Descripción**

Cuarta etapa del flujo de valor en la que el AsesorNegocios accede directamente a la matriz automatizada y ejecuta el caso de uso CU-4.1 Evaluar en matriz de decisión automatizada en el MotorMatrizDecision, realizando el cruce del Score AVAL contra el monto solicitado, la contrastación contra la política de riesgo y el presupuesto de línea y la generación del dictamen automático sin dependencia externa, obteniendo la recomendación. Cuando el caso se encuentra en zona gris, constituye una excepción de política o corresponde a un monto alto, el ComiteCreditoJefeCredito ejecuta el caso de uso CU-4.2 Realizar revisión manual / comité (análisis de casos en zona gris y evaluación y fallo para montos altos), registrando la resolución en la BDResolucionesActasComite. Finalmente, el AsesorNegocios ejecuta el caso de uso CU-4.3 Definir condiciones por línea en la BDTarifarioCondiciones, realizando la asignación de la tasa de interés según el riesgo (diferenciada entre consumo y vivienda), la definición del plazo y cupo aprobado según el perfil AVAL y el establecimiento de garantías y seguros requeridos. Entregable de la etapa: oferta crediticia por línea.

**Precondiciones**

- Debe haberse obtenido la calificación de riesgo AVAL (categoría A, B, C, D, E) y el resultado aprobado / rechazado previo de los filtros de política del CU-03.

- El MotorMatrizDecision, la BDResolucionesActasComite y la BDTarifarioCondiciones deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                      |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El AsesorNegocios inicia el caso de uso evaluar en matriz de decisión automatizada accediendo directamente al MotorMatrizDecision para el cruce de score vs. monto solicitado, la contrastación contra política de riesgo y la generación de dictamen automático.                 |
| **2**    | El MotorMatrizDecision ejecuta automáticamente el cruce de score vs. monto solicitado, la contrastación contra política de riesgo y la generación de dictamen automático y deriva los casos en zona gris, de excepción de política o de montos altos al ComiteCreditoJefeCredito. |
| **3**    | El ComiteCreditoJefeCredito realiza el caso de uso revisión manual / comité mediante el análisis de casos en zona gris y la evaluación y fallo para montos altos y registra la resolución en la BDResolucionesActasComite.                                                        |
| **4**    | La BDResolucionesActasComite almacena la resolución del comité y habilita el caso de uso definir condiciones por línea al AsesorNegocios.                                                                                                                                         |
| **5**    | El AsesorNegocios inicia el caso de uso definir condiciones por línea realizando la asignación de tasa de interés según riesgo, la definición de plazo y cupo aprobado y el establecimiento de garantías requeridas en la BDTarifarioCondiciones.                                 |
| **6**    | La BDTarifarioCondiciones almacena la tasa de interés, el plazo y cupo aprobado y las garantías requeridas y entrega la oferta crediticia por línea al AsesorNegocios.                                                                                                            |

**Postcondiciones**

- Queda registrada la evaluación en matriz de decisión automatizada con el cruce de score vs. monto solicitado, la contrastación contra política de riesgo y el dictamen automático en el MotorMatrizDecision (CU-4.1).

- Queda registrada, cuando aplique, la resolución del comité con el análisis de casos en zona gris y el fallo para montos altos en la BDResolucionesActasComite (CU-4.2).

- Queda definida la oferta crediticia por línea con la tasa de interés según riesgo, el plazo y cupo aprobado y las garantías requeridas en la BDTarifarioCondiciones (CU-4.3).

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
  A1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Oficial de<br/>Operaciones</b>"]:::actor
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Socio<br/>Solicitante</b>"]:::actor
  A3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Jefe de<br/>Agencia</b>"]:::actor
  subgraph SYS["<b>CU-05 — Sistema de Formalización y Desembolso — Etapa 5: Formalización y Desembolso</b>"]
    U1(["<b>CU-5.1 Validar expediente</b>"]):::base
    U2(["<b>CU-5.2 Instrumentar y firmar operación</b>"]):::base
    U3(["<b>CU-5.3 Desembolsar y legalizar crédito</b>"]):::base
    U1S1(["Verificación de aprobación (fábrica / comité)"]):::inc
    U1S2(["Revisión de la ficha del socio"]):::inc
    U1S3(["Control de situación económica y<br/>declaraciones (PEPS)"]):::inc
    U2S1(["Registro de la operación según tipo"]):::inc
    U2S2(["Emisión de contrato, pagaré, garantías y<br/>tabla de amortización"]):::inc
    U2S3(["Firma del socio y validación de firmas"]):::inc
    U3S1(["Acreditación en cuenta y débito de valores"]):::inc
    U3S2(["Verificación del crédito desembolsado"]):::inc
    U3S3(["Legalización y carga de pagarés"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>Core de la Cooperativa<br/>(Ficha, Cuentas y Cartera)</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Sistema de Contratos<br/>y BD de Garantías</b>"]:::actor
  A1 --- U1
  A1 --- U2
  A2 --- U2
  A1 --- U3
  A3 --- U3
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S2
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S3
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S3
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U2S3 --- M2
  U3S1 --- M1
  U3S2 --- M1
  U3S3 --- M2
  %% Enlaces invisibles largos: fijan el orden vertical de los casos base como en el draw.io
  U3 ~~~~ M2
  U3 ~~~~ M2
  U3 ~~~~ M2
  U3 ~~~~ M2
  U1 ~~~~ M1
  U1 ~~~~ M1
  linkStyle 0,1,2,3,4 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 5,6,7,8,9,10,11,12,13 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 14,15,16,17,18,19,20,21,22 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-05 |
| **Límite del Sistema** | CU-05 — Sistema de Formalización y Desembolso — Etapa 5: Formalización y Desembolso |
| **Actor Principal** | OficialOperaciones (Oficial de Operaciones), SocioSolicitante (Socio Solicitante), JefeAgencia (Jefe de Agencia) |
| **Actor Secundario / Motores del Sistema** | CoreCooperativa (Core de la Cooperativa — Ficha del Socio, Cuentas y Cartera), SistemaContratosBDGarantias (Sistema de Contratos y BD de Garantías) |
| **Casos de Uso Base y Subcasos** | • CU-5.1 Validar expediente: «include» Verificación de aprobación (fábrica / comité), «include» Revisión de la ficha del socio, «include» Control de situación económica y declaraciones (PEPS)<br> • CU-5.2 Instrumentar y firmar operación: «include» Registro de la operación según tipo, «include» Emisión de contrato, pagaré, garantías y tabla de amortización, «include» Firma del socio y validación de firmas<br> • CU-5.3 Desembolsar y legalizar crédito: «include» Acreditación en cuenta y débito de valores, «include» Verificación del crédito desembolsado, «include» Legalización y carga de pagarés |
| **Prioridad** | Alta (Must) |

**Descripción**

Quinta etapa del flujo de valor donde el OficialOperaciones ejecuta el caso de uso CU-5.1 Validar expediente, revisando sin modificar la ficha del socio en el CoreCooperativa (identificación y contacto, laboral, situación económica, obligaciones y referencias, cumplimiento PEPS y soporte), verificando la aprobación de fábrica o comité y controlando la situación económica y las declaraciones; no rehace el análisis de capacidad de pago de la etapa 3 y, si hay inconsistencias, devuelve el expediente al asesor antes del desembolso. Posteriormente, ejecuta el caso de uso CU-5.2 Instrumentar y firmar operación en el SistemaContratosBDGarantias, registrando la operación según su tipo (original, novación, refinanciamiento o reestructuración), emitiendo el contrato, el pagaré, las garantías y la tabla de amortización y obteniendo la firma del SocioSolicitante con validación de firmas contra la cédula. Finalmente, ejecuta el caso de uso CU-5.3 Desembolsar y legalizar crédito en el CoreCooperativa, realizando la acreditación en la cuenta del socio con débito automático de valores (desgravamen), la verificación del estado desembolsado y, con el JefeAgencia, la legalización y carga de pagarés al sistema al cierre del día. Después del desembolso no se revisa nada en esta etapa; los errores se corrigen o se reingresan solo antes del desembolso. Pendientes de confirmación según el modelo: (a) si los créditos con garantía real (hipotecaria / prendaria) requieren un paso de constitución o inscripción antes del desembolso; (b) el alcance del campo Monto Esperado (posible perfil transaccional PLA/FT). Entregable de la etapa: crédito desembolsado.

**Precondiciones**

- Deben haberse completado la evaluación en matriz de decisión automatizada, la revisión manual / comité (cuando aplique) y la definición de condiciones por línea (oferta crediticia) del CU-04.

- El CoreCooperativa y el SistemaContratosBDGarantias deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                              |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El OficialOperaciones inicia el caso de uso validar expediente verificando la aprobación (fábrica / comité), revisando la ficha del socio y controlando la situación económica y declaraciones (PEPS) en el CoreCooperativa sin modificar su información. |
| **2**    | El CoreCooperativa presenta la ficha del socio y confirma el expediente validado al OficialOperaciones, quien habilita el caso de uso instrumentar y firmar operación o, si hay inconsistencias, devuelve el expediente al asesor antes del desembolso.   |
| **3**    | El OficialOperaciones inicia el caso de uso instrumentar y firmar operación registrando la operación según tipo y emitiendo el contrato, el pagaré, las garantías y la tabla de amortización en el SistemaContratosBDGarantias.                           |
| **4**    | El SistemaContratosBDGarantias genera el contrato, el pagaré, las garantías y la tabla de amortización y los entrega al SocioSolicitante para su firma.                                                                                                   |
| **5**    | El SocioSolicitante firma los documentos de la operación y el OficialOperaciones valida las firmas con la cédula, dejando la operación firmada.                                                                                                           |
| **6**    | El OficialOperaciones inicia el caso de uso desembolsar y legalizar crédito autorizando en el CoreCooperativa la acreditación en cuenta y el débito de valores y verificando el crédito desembolsado.                                                     |
| **7**    | El CoreCooperativa ejecuta automáticamente por el sistema la acreditación en la cuenta del socio y el débito de valores (desgravamen) y entrega el crédito desembolsado y los pagarés al JefeAgencia para su legalización.                                |
| **8**    | El JefeAgencia realiza la legalización de los pagarés y su carga al sistema, con escaneo al cierre del día, en el SistemaContratosBDGarantias.                                                                                                            |

**Postcondiciones**

- Queda validado el expediente con la verificación de aprobación, la revisión de la ficha del socio y el control de situación económica y declaraciones (PEPS) en el CoreCooperativa (CU-5.1).

- Queda registrada la operación firmada con el contrato, el pagaré, las garantías y la tabla de amortización en el SistemaContratosBDGarantias (CU-5.2).

- Queda acreditado el crédito en la cuenta del socio con el débito de valores, verificado el estado desembolsado y cargados al sistema los pagarés legalizados (CU-5.3).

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
  A2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Gestor de Cobranza /<br/>Personal de Campo</b>"]:::actor
  X1(("<span style='font-size:1px'>&nbsp;</span>")):::aux
  subgraph SYS["<b>CU-06 — Sistema de Seguimiento, Cobranza y Previsiones — Etapa 6: Seguimiento y Cobranza</b>"]
    U1(["<b>CU-6.1 Descargar y monitorear cartera</b>"]):::base
    U2(["<b>CU-6.2 Gestionar cobranza y visitas</b>"]):::base
    U3(["<b>CU-6.3 Calcular previsiones y<br/>reportes diarios</b>"]):::base
    U1S1(["Descarga diaria de cartera"]):::inc
    U1S2(["Filtrado por asesor, riesgo y días de mora"]):::inc
    U1S3(["Emisión de alertas y notificaciones de cobranza"]):::inc
    U2S1(["Notificación presencial en domicilio<br/>(mora ~4 meses)"]):::inc
    U2S2(["Evaluación de renovaciones / reestructuración<br/>por incapacidad de pago"]):::ext
    U2S3(["Gestión de recaudo y cobranza<br/>extrajudicial / judicial"]):::ext
    U3S1(["Cálculo automatizado de previsiones"]):::inc
    U3S2(["Reportes diarios de gestión y pérdida esperada"]):::inc
    U3S3(["Retroalimentación de mora y renovaciones al score"]):::inc
  end
  M1["◯<br/>╱│╲<br/>╱ ╲<br/><b>BD de Monitoreo de Cartera<br/>y Motor de Alertas</b>"]:::actor
  M2["◯<br/>╱│╲<br/>╱ ╲<br/><b>Socio Deudor y<br/>Sistema de Cobranza</b>"]:::actor
  M3["◯<br/>╱│╲<br/>╱ ╲<br/><b>Sistema Contable, BD de<br/>Provisiones y Score</b>"]:::actor
  A1 --- U1
  A2 --- U2
  A1 --- X1
  X1 --- U3
  A2 ~~~ X1
  A2 ~~~ X1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S1
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S2
  U1 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U1S3
  U2 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U2S1
  U2 ~~~ U2S2
  U2S2 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U2
  U2 ~~~ U2S3
  U2S3 -.->|"<i>&lt;&lt;extend&gt;&gt;</i>"| U2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S1
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S2
  U3 -.->|"<i>&lt;&lt;include&gt;&gt;</i>"| U3S3
  A1 ~~~ U2
  A2 ~~~ U3
  A2 ~~~ U3
  U1S1 --- M1
  U1S2 --- M1
  U1S3 --- M1
  U2S1 --- M2
  U2S2 --- M2
  U2S3 --- M2
  U3S1 --- M3
  U3S2 --- M3
  U3S3 --- M3
  linkStyle 0,1,2,3 stroke:#1d4ed8,stroke-width:1.5px
  linkStyle 6,7,8,9,14,15,16 stroke:#2e7d32,stroke-width:1.5px
  linkStyle 11,13 stroke:#c2185b,stroke-width:1.5px
  linkStyle 20,21,22,23,24,25,26,27,28 stroke:#b45309,stroke-width:1.5px
  style SYS fill:transparent,stroke:#64748b
  style X1 fill:#1d4ed8,stroke:#1d4ed8
```

| **Campo** | **Contenido** |
| :--- | :--- |
| **ID del Caso de Uso** | CU-06 |
| **Límite del Sistema** | CU-06 — Sistema de Seguimiento, Cobranza y Previsiones — Etapa 6: Seguimiento y Cobranza |
| **Actor Principal** | AnalistaCarteraRiesgos (Analista de Cartera y Riesgos (asesores de cartera)), GestorCobranza (Gestor de Cobranza / Personal de Campo) |
| **Actor Secundario / Motores del Sistema** | BDMonitoreoCarteraMotorAlertas (BD de Monitoreo de Cartera y Motor de Alertas), SocioDeudorSistemaCobranza (Socio Deudor y Sistema de Cobranza), SistemaContableProvisionesScore (Sistema Contable, BD de Provisiones y Score Crediticio) |
| **Casos de Uso Base y Subcasos** | • CU-6.1 Descargar y monitorear cartera: «include» Descarga diaria de cartera, «include» Filtrado por asesor, riesgo y días de mora, «include» Emisión de alertas y notificaciones de cobranza<br> • CU-6.2 Gestionar cobranza y visitas: «include» Notificación presencial en domicilio (mora ~4 meses), «extend» Evaluación de renovaciones / reestructuración por incapacidad de pago, «extend» Gestión de recaudo y cobranza extrajudicial / judicial<br> • CU-6.3 Calcular previsiones y reportes diarios (Automático por el Sistema): «include» Cálculo automatizado de previsiones, «include» Reportes diarios de gestión y pérdida esperada, «include» Retroalimentación de mora y renovaciones al score |
| **Prioridad** | Alta (Must) |

**Descripción**

Sexta etapa del flujo de valor en la que el AnalistaCarteraRiesgos ejecuta el caso de uso CU-6.1 Descargar y monitorear cartera mediante la descarga diaria de cartera para los asesores, el filtrado automático por asesor, calificación de riesgo y días de mora (identificando atrasos críticos de hasta ~4 meses) y la emisión de alertas y notificaciones de cobranza y recordatorios preventivos, en articulación con la iniciativa Chatbot PJL de la Cooperativa sin atar el caso de uso a una implementación tecnológica específica. Seguidamente, el GestorCobranza ejecuta el caso de uso CU-6.2 Gestionar cobranza y visitas con la notificación presencial en el domicilio del deudor cuando acumula alrededor de 4 meses sin pagar, la evaluación de renovaciones (novación, refinanciamiento o reestructuración, conectadas con la subfase 5.2) para socios sin capacidad de pago y la gestión de recaudo y cobranza extrajudicial / judicial. Finalmente, el sistema ejecuta automáticamente el caso de uso CU-6.3 Calcular previsiones y reportes diarios, realizando el cálculo automatizado de previsiones contables sin hojas de cálculo manuales, la generación de reportes diarios de gestión y pérdida esperada y la retroalimentación de los días de mora acumulados, las notificaciones entregadas y las renovaciones al score crediticio para futuras evaluaciones. Entregable de la etapa: previsión y score actualizado.

**Precondiciones**

- Debe haberse completado el desembolso y la legalización del crédito (carga de pagarés) del CU-05, quedando la operación en la cartera activa.

- La BDMonitoreoCarteraMotorAlertas, el SocioDeudorSistemaCobranza y el SistemaContableProvisionesScore deben encontrarse operativos.

**Flujo Principal (Escenario de Éxito)**

| **Paso** | **Flujo de Interacción (Cadena de Entidades y Subcasos del Flujo de Valor)**                                                                                                                                                                                                                          |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1**    | El AnalistaCarteraRiesgos inicia el caso de uso descargar y monitorear cartera solicitando la descarga diaria de cartera, el filtrado por asesor, riesgo y días de mora y la emisión de alertas y notificaciones de cobranza en la BDMonitoreoCarteraMotorAlertas.                                    |
| **2**    | La BDMonitoreoCarteraMotorAlertas ejecuta automáticamente la descarga diaria, el filtrado y la emisión de alertas y notificaciones y entrega la cartera filtrada, con los atrasos críticos identificados, al GestorCobranza.                                                                          |
| **3**    | El GestorCobranza inicia el caso de uso gestionar cobranza y visitas realizando la notificación presencial en domicilio, la evaluación de renovaciones o reestructuración por incapacidad de pago y la gestión de recaudo y cobranza extrajudicial / judicial con el SocioDeudorSistemaCobranza.      |
| **4**    | El SocioDeudorSistemaCobranza registra la notificación entregada, la renovación o el acuerdo de pago y el recaudo realizado y devuelve el resultado de recuperación o renovación al AnalistaCarteraRiesgos.                                                                                           |
| **5**    | El AnalistaCarteraRiesgos inicia el caso de uso calcular previsiones y reportes diarios y el SistemaContableProvisionesScore ejecuta automáticamente el cálculo de previsiones, los reportes diarios de gestión y pérdida esperada y la retroalimentación de mora y renovaciones al score crediticio. |

**Postcondiciones**

- Queda descargada y filtrada la cartera activa y emitidas las alertas y notificaciones de cobranza en la BDMonitoreoCarteraMotorAlertas (CU-6.1).

- Quedan registradas la notificación en domicilio, la evaluación de renovaciones y la gestión de recaudo y cobranza extrajudicial / judicial, con el resultado de recuperación o renovación (CU-6.2).

- Quedan calculadas las previsiones, generados los reportes diarios de gestión y pérdida esperada y retroalimentado el score crediticio con la mora, las notificaciones y las renovaciones (CU-6.3).


---

[← 3. Objetivos y Restricciones](3-objetivos-y-restricciones) · [Inicio](Home) · [6. Vista Lógica →](6-vista-logica)
