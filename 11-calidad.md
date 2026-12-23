# 11. CALIDAD

**En esta página**

- [11.1. Visión General](#111-visión-general)
- [11.2. Atributos de Calidad y Principios CNCF](#112-atributos-de-calidad-y-principios-cncf)
- [11.3. Estrategia de Verificación y Conformidad](#113-estrategia-de-verificación-y-conformidad)

## 11.1. Visión General

El producto de software se evalúa formalmente bajo el estándar ISO/IEC 25010 (SQuaRE) e incorpora los principios de diseño de aplicaciones nativas en nube recomendados por la Cloud Native Computing Foundation (CNCF).

## 11.2. Atributos de Calidad y Principios CNCF

> **Ver también:** [Metas y tácticas de diseño (sección 3)](3-objetivos-y-restricciones) · [Despliegue en Kubernetes (sección 9.4)](9-vista-de-despliegue#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat) · [Motor de scoring (figura 4.7)](4-vista-de-casos-de-uso#figura-4-7)

- **Inmutabilidad, Auto-recuperación y Escalado (Kubernetes):** Cada microservicio se empaqueta en una imagen Docker inmutable desplegada en Kubernetes con liveness/readiness probes (self-healing automático de Pods), rolling updates sin caída (zero-downtime) y escalado horizontal independiente (HPA) para `scoring-ml` y `core-api`.
- **Desacoplamiento y Resiliencia:** La caída del cliente Web Trx (Angular) o de App del Socio (React PWA) no afecta la operación de `core-api` ni de `scoring-ml`, y ante indisponibilidad de `scoring-ml` el sistema conmuta automáticamente al respaldo KISS GLM v15.
- **Explicabilidad y Transparencia:** Los dictámenes emitidos combinan los factores de contribución de cada variable (KISS GLM v15, o XGBoost donde el modelo puede intervenir: [Sección 4.5](4-vista-de-casos-de-uso#45-gobierno-de-modelos-predictivos)) con la explicación textual basada en políticas crediticias generada por el módulo RAG (TF-IDF) de `scoring-ml`, eliminando el sesgo de "caja negra".

## 11.3. Estrategia de Verificación y Conformidad

> **Ver también:** [Reglas del Nanocrédito (sección 4.4)](4-vista-de-casos-de-uso#44-producto-especial-nanocrédito-digital-v2-producto-25) · [Aprobación de modelos (tabla 4.1)](4-vista-de-casos-de-uso#tabla-4-1) · [Entregas pendientes de la cooperativa (tabla 9.3)](9-vista-de-despliegue#tabla-9-3)

La [Sección 3](3-objetivos-y-restricciones) fija las metas. La [Tabla 11.1](#tabla-11-1) define cómo se mide cada una, para que el resultado no dependa de quien mide. Una medición local no acredita una meta que exige operación real.

<a id="tabla-11-1"></a>

**Tabla 11.1.** Método de medición de las metas (ASR).

| Meta (sin cambios) | Cómo se mide | Situación al 15/12/2026 |
| :--- | :--- | :--- |
| **Inferencia \< 300 ms** | Percentil 95 del tiempo de inferencia de `scoring-ml`, sin la red. | Verificada en local: 8,0 ms en Docker y 12,4 ms en Kubernetes. |
| **−40 % en el tiempo de colocación** | Mediana de horas entre solicitud y desembolso, frente a la línea base de la cooperativa, con período y fuente. | Pendiente: no hay línea base. |
| **Dictamen automático en el 80 % de las solicitudes viables** | Dictámenes sin comité / solicitudes que superan los filtros de política, por mes y por producto. | Pendiente. 33,3 % en 240 solicitudes sintéticas; la causa principal es la antigüedad mínima del Nanocrédito, sin definir. Con el GLM v15 como único motor, 35,0 %. No representa la demanda real. |
| **Disponibilidad del 99,9 %** | Disponibilidad de `/api/**` en ventanas de 30 días. | Pendiente: exige operación. En Kubernetes, quitar una réplica no produjo cortes. |

<a id="tabla-11-2"></a>

**Tabla 11.2.** Niveles de verificación.

| Nivel | Qué comprueba | Con qué |
| :--- | :--- | :--- |
| **Unidad y contrato** | Fórmulas contra los libros de la cooperativa, reglas, contratos OpenAPI y eventos | JUnit, pytest, pruebas de las interfaces y generador de contratos |
| **Base de datos** | Esquema de la [Sección 10](10-vista-de-datos), migraciones, reversión y auditoría inmutable | Scripts de validación en una base desechable |
| **Extremo a extremo** | [CU-01](4-vista-de-casos-de-uso#cu-01-solicitud-y-captación) a [CU-06](4-vista-de-casos-de-uso#cu-06-seguimiento-y-cobranza), roles, caídas, concurrencia e interfaz real | Pruebas contra la pila en contenedores y Playwright |
| **Seguridad** | Código, dependencias, secretos, imágenes y aplicación en marcha | CodeQL, SpotBugs, Trivy sin exclusiones, gitleaks, OWASP ZAP y WAF |
| **Plataforma** | Manifiestos, réplicas, recuperación, IaC y observabilidad | Kubernetes local (kind), Terraform, Ansible y promtool |

Las metas anteriores miden rapidez y continuidad, no si el sistema rechaza menos a buenos pagadores ni si la cartera conserva su calidad. La [Tabla 11.3](#tabla-11-3) propone esos indicadores; las consultas están en `iac/observabilidad/inclusion-y-cartera.sql`. No fijan una meta: la línea base y los umbrales los aprueba Riesgos.

<a id="tabla-11-3"></a>

**Tabla 11.3.** Indicadores de inclusión y calidad de cartera, sin meta aprobada.

| Indicador | Cómo se mide | Qué falta |
| :--- | :--- | :--- |
| **INC-01 · Aprobación por segmento** | Aprobadas entre resueltas por tipo de socio e historial. Prima la fuente explícita. En históricos, una consulta previa o simultánea con 0 o `NULL` indica ausencia de historial. Sin consulta o con consulta posterior se informa por separado. | Tasa de aprobación anterior al sistema. |
| **INC-01b · Llamadas fallidas** | Conteo de filas de `tb_auditoria` por mes y acción para `INTEGRACION`, rutas `/buro` o `/central-riesgos`. Acciones `INTEGRACION_FALLA`, `INTEGRACION_CIRCUITO_ABIERTO` e `INTEGRACION_RESPUESTA_INVALIDA`. | Sin denominador ni meta. Cuenta llamadas, no socios. Un fallo impide evaluar. Un éxito sin historial pertenece a INC-01 si se resuelve. |
| **INC-02 · Rechazos automáticos por causa** | Por elegibilidad, política, capacidad o riesgo, cada mes. Un rechazo automático cierra la solicitud, así que el comité no lo revierte: para detectar errores, Riesgos revisa una muestra. | Tamaño y frecuencia de la muestra. |
| **Mora por cosecha** | Créditos que superaron 30 y 90 días de atraso, por trimestre de desembolso. | Mora histórica por cosecha y segmento. |
| **Calibración en operación** | PD estimada frente al impago observado, por modelo y categoría A–E, excluyendo el modelo sin PD. | Al menos un año de operación. |
| **Evaluación retrospectiva** | Aplicar el motor a solicitudes históricas aprobadas y rechazadas. De las rechazadas se sabe cuántas cambiarían de dictamen, no cuántas habrían pagado. | Solicitudes históricas con sus datos, incluidas las rechazadas. |

La conformidad se informa con dos indicadores que no se mezclan. El primero es la conformidad con la versión oficial 2.1.0: requisitos verificados sobre el total de requisitos. El segundo es la coherencia de esta propuesta con el código. Proponer un cambio en este documento no convierte un requisito en cumplido. Al 15/12/2026 están verificados 82 de los 103 requisitos de la 2.1.0 (79,6 %); los otros 21 dependen de entregas, decisiones u operación de la cooperativa y, en dos casos, de ejecutar los flujos en GitHub. El detalle está en `dev/pjl-credito/docs/compliance`.

---

[← 10. Vista de Datos](10-vista-de-datos) · [Inicio](Home) · [12. Seguridad →](12-seguridad)
