# 1. INTRODUCCIÓN

**En esta página**

- [1.1. Propósito](#11-propósito)
- [1.2. Alcance](#12-alcance)
- [1.3. Referencias](#13-referencias)
- [1.4. Visión General del Contenido del Documento](#14-visión-general-del-contenido-del-documento)

## 1.1. Propósito

Este Documento de Arquitectura de Software (SAD) proporciona una visión integral, rigurosa y formal de la estructura del sistema de Scoring de Crédito para la Cooperativa de Ahorro y Crédito Padre Julián Lorente. Utiliza el Modelo de 4+1 Vistas de Philippe Kruchten y cumple estrictamente con el estándar internacional ISO/IEC/IEEE 42010:2022. Su objetivo es transmitir las decisiones arquitectónicas significativas a las partes interesadas (directivos de la cooperativa, analistas de crédito y equipo de desarrollo), garantizando la trazabilidad entre los requisitos de negocio y la implementación en software.

## 1.2. Alcance

El sistema abarca la automatización inteligente del proceso de evaluación de riesgo crediticio para créditos de consumo y microcréditos. Integra la ingesta de información proveniente de burós tradicionales con variables alternativas locales (comportamiento transaccional, estabilidad de actividad comercial y patrones socioeconómicos; la [Sección 4.7](4-vista-de-casos-de-uso#47-variables-alternativas-y-socios-sin-historial-en-el-buró) indica cuáles usa hoy el sistema y cuáles faltan). Incluye la clasificación de riesgo en tiempo real, la emisión de dictámenes automáticos (Aprobado, Rechazado o Sujeto a Verificación), la recomendación de límites crediticios y una explicación de cada dictamen para el analista humano, con los factores del modelo y las políticas aplicadas, todo operando bajo el estricto cumplimiento de la Ley Orgánica de Protección de Datos Personales (LOPDP) del Ecuador.

## 1.3. Referencias

| # | Documento / Estándar | Resumen de Contenidos y Relevancia |
| :--- | :--- | :--- |
| [REF1] | ISO/IEC/IEEE 42010:2022 | Estándar internacional para la especificación y organización de Descripciones Arquitectónicas. |
| [REF2] | ISO/IEC 25010:2011 (SQuaRE) | Modelo de calidad del producto de software (Seguridad, Eficiencia, Mantenibilidad, Usabilidad). |
| [REF3] | Ley Orgánica de Protección de Datos Personales (LOPDP) | Marco legal del Ecuador para la custodia, consentimiento y tratamiento de datos personales. |
| [REF4] | Microsoft Application Architecture Guide v2 | Directrices para la separación estricta entre capas lógicas (Layers) y físicas (Tiers). |
| [REF5] | Ulrich Business Capability Method | Metodología ágil para la elicitación de requisitos basada en el mapa de capacidades del negocio. |
| [REF6] | OWASP Top 10 Web (2021) / Mobile (2024) | Estándar de seguridad para la mitigación de riesgos en aplicaciones web y móviles. |

## 1.4. Visión General del Contenido del Documento

A continuación, el documento detalla la [representación arquitectónica](2-representacion-arquitectonica), los [objetivos y restricciones](3-objetivos-y-restricciones), la [especificación de casos de uso significativos](4-vista-de-casos-de-uso#41-especificación-de-casos-de-uso) y la descomposición del sistema a través de las 4+1 Vistas de Kruchten ([Lógica](6-vista-logica), [Procesos](7-vista-de-procesos), [Implementación](8-vista-de-implementacion), [Despliegue](9-vista-de-despliegue) y [Casos de Uso](4-vista-de-casos-de-uso)). La [Sección 5](5-decisiones-arquitectonicas) registra las decisiones de arquitectura. Posteriormente, aborda la [Vista de Datos](10-vista-de-datos), la evaluación de [atributos de calidad](11-calidad) basados en el estándar ISO 25010 y las [medidas de seguridad transversales](12-seguridad) bajo las directrices OWASP Web y Mobile.

---

[Inicio](Home) · [2. Representación Arquitectónica →](2-representacion-arquitectonica)
