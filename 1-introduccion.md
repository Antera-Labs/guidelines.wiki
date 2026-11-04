# 1. INTRODUCCIÓN

## 1.1. Propósito
Este Documento de Arquitectura de Software define la estructura, componentes y reglas operativas del **Sistema de Scoring de Crédito Basado en Analítica Predictiva y Variables Alternativas**, desarrollado para la Cooperativa de Ahorro y Crédito Padre Julián Lorente. Su propósito es establecer una guía técnica y funcional formal para directivos, áreas de riesgo crediticio, operaciones y tecnología, fundamentando el diseño en estándares internacionales de arquitectura, calidad de datos e inteligencia artificial para garantizar un otorgamiento de crédito ágil, confiable y auditable.

## 1.2. Alcance y Objetivos de Negocio
El sistema abarca la modernización y automatización integral del proceso de evaluación crediticia para créditos de consumo y microcréditos de la cooperativa. Su implementación persigue el siguiente **Objetivo General**:

> **Objetivo General:**  
> Optimizar la evaluación de riesgo y reducir el tiempo de respuesta en la colocación de créditos en un **40 %**, manteniendo o mejorando la calidad de la cartera de la cooperativa.

Para alcanzar esta meta, el alcance de la solución se estructura en cinco líneas de acción operativas, justificadas bajo estándares internacionales:
* **Integración y calidad de datos (ISO/IEC 25012):** Combina la información histórica del buró de crédito tradicional con variables alternativas locales (comportamiento transaccional en la cooperativa, estabilidad de la actividad económica y patrones socioeconómicos regionales del sur del Ecuador), asegurando exactitud, consistencia y completitud en las fuentes de datos.
* **Clasificación y gobernanza del modelo analítico (ISO/IEC 42001):** Evalúa el perfil del solicitante y calcula su probabilidad de incumplimiento en tiempo real mediante modelos predictivos gobernados, transparentes y auditables, mitigando riesgos de sesgo o discriminación en la evaluación.
* **Emisión de dictamen automático:** Genera un veredicto estructurado e inmediato (**Aprobado**, **Rechazado** o **Sujeto a Verificación**) para agilizar la toma de decisiones en ventanilla y canales digitales.
* **Personalización de condiciones comerciales:** Recomienda cupos máximos, plazos sugeridos y tasas de interés ajustadas al perfil de riesgo específico de cada socio.
* **Cumplimiento legal y privacidad:** Garantiza la seguridad de la información, el registro del consentimiento informado y la custodia de datos bajo la Ley Orgánica de Protección de Datos Personales (LOPDP) del Ecuador.

## 1.3. Referencias Normativas y Estándares
| **#** | **Documento / Estándar** | **Resumen de Contenidos y Justificación en el Sistema de Scoring** |
| :--- | :--- | :--- |
| [REF1] | **ISO/IEC 42001:2023** *(Artificial Intelligence Management System - AIMS)* | **Estándar para el Modelo de Scoring e IA:** Establece los requisitos para el desarrollo, despliegue y monitoreo responsable de sistemas basados en IA y Machine Learning. Justifica la explicabilidad del score, la trazabilidad del cálculo predictivo (PD) y el control de sesgos algorítmicos en el otorgamiento de crédito. |
| [REF2] | **ISO/IEC 25012:2008** *(Software Engineering — Data Quality Model)* | **Estándar para la Calidad de Datos del Scoring:** Define las características de calidad de los datos (exactitud, completitud, credibilidad y consistencia). Justifica la limpieza, depuración e imputación en la consolidación de variables alternativas y fuentes de buró tradicional. |
| [REF3] | **Ley Orgánica de Protección de Datos Personales (LOPDP)** | Marco legal del Ecuador para la custodia, consentimiento previo y tratamiento lícito de los datos personales y crediticios de los socios. |
| [REF4] | **Normativa de Riesgo Crediticio (SEPS)** | Resoluciones de la Superintendencia de Economía Popular y Solidaria para la calificación de cartera, segmentación de riesgo (A–E) y cálculo de provisiones. |
| [REF5] | **ISO/IEC/IEEE 42010:2022** *(Systems and software engineering — Architecture description)* | Marco metodológico internacional para la especificación formal, rigor y trazabilidad de la descripción arquitectónica del software. |
| [REF6] | **ISO/IEC 25010:2011** *(Systems and software Quality Requirements and Evaluation - SQuaRE)* | Modelo de evaluación de calidad de producto de software, orientando las metas de eficiencia de desempeño, seguridad, mantenibilidad y fiabilidad. |
| [REF7] | **OWASP Top 10 Web (2021) / Mobile (2024)** | Directrices de ciberseguridad para la protección de interfaces web, apps móviles y APIs REST frente a vulnerabilidades e intercepciones. |

## 1.4. Visión General del Contenido del Documento
El documento detalla en primer lugar la organización en capas del sistema (presentación, negocio y datos), seguida de las metas arquitectónicas derivadas de las metas de la cooperativa y de los estándares **ISO/IEC 42001** e **ISO/IEC 25012**. Posteriormente, aborda la **Vista de Casos de Uso** estructurada en las 6 etapas reales del historial crediticio bancario (desde la captación hasta el seguimiento de cartera) y la **Vista Lógica**, que traduce estas capacidades en entidades, métodos de cálculo analítico y adaptadores de datos compatibles con el Core Bancario de la institución.


---

[← Inicio](Home) · [2. Representación Arquitectónica →](2-representacion-arquitectonica)
