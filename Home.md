# Documento de Arquitectura de Software (SAD)

**Proyecto**: Sistema de Scoring de Crédito Basado en Analítica Predictiva y Variables Alternativas<br>
**Cliente / Empresa**: Cooperativa de Ahorro y Crédito Padre Julián Lorente<br>
**Docente Responsable**: Armando Augusto Cabrera Silva<br>
**Marco de Trabajo**: Aprendizaje Basado en Retos (CBL) - Proyecto Bimestral Ascendere<br>
**Estándar de Documentación**: ISO/IEC/IEEE 42010:2022 | Modelo 4+1 Vistas de Philippe Kruchten<br>
**Organización / Repositorio**: Antera Labs / UTPL (`Antera Labs / Proyecto-Ascendere`)<br>
**Versión: 2.2.0 (Propuesta)**<br>
**Estado**: Propuesta pendiente de aprobación institucional. La versión oficial vigente es la 2.1.0.

## Contenido de la wiki

| Sección | Contenido | Figuras |
| :--- | :--- | :--- |
| [1. Introducción](1-introduccion) | Propósito, alcance y referencias | — |
| [2. Representación Arquitectónica](2-representacion-arquitectonica) | Las 7 capas del System-Monorepo y su estado de implementación | 2.1 |
| [3. Objetivos y Restricciones](3-objetivos-y-restricciones) | Metas de calidad, tácticas y restricciones | — |
| [4. Vista de Casos de Uso](4-vista-de-casos-de-uso) | CU-01 a CU-06 y sus diagramas, metodología KISS GLM v15, Nanocrédito, gobierno de modelos, fuentes financieras y socios sin historial | 4.0 a 4.8 |
| [5. Decisiones Arquitectónicas](5-decisiones-arquitectonicas) | Registro de decisiones (ADR) y su estado | — |
| [6. Vista Lógica](6-vista-logica) | Diagramas de clases DC-00 a DC-06 y diccionario de clases | 6.0 a 6.6 |
| [7. Vista de Procesos](7-vista-de-procesos) | Diagramas de secuencia SD-00 a SD-06, concurrencia y endpoints de la CoreAPI | 7.0 a 7.6 |
| [8. Vista de Implementación](8-vista-de-implementacion) | Capas, rutas del repositorio, componentes EAI con su estado y trazabilidad 4+1 | 8.1 |
| [9. Vista de Despliegue](9-vista-de-despliegue) | Nodos, topologías web y móvil, Kubernetes y entregas institucionales | 9.1 y 9.2 |
| [10. Vista de Datos](10-vista-de-datos) | Modelo de datos en Oracle, diccionarios y variables que usa cada motor | 10.1 a 10.3 |
| [11. Calidad](11-calidad) | Atributos de calidad, medición de metas, niveles de verificación e indicadores de cartera | — |
| [12. Seguridad](12-seguridad) | Controles OWASP Web y Mobile con su estado (WAF, TLS, cifrado) y protección de datos personales | 12.1 |
| [13. Información de Contacto](13-informacion-de-contacto) | Equipo y responsables | — |

## Control y Metadatos del Documento

### Aprobador(es) del Documento:

| Nombre del Aprobador | Rol |
| :--- | :--- |
| Armando Augusto Cabrera Silva | Docente Responsable & Evaluador del Reto (UTPL) |
| Andrés | Arquitecto de Software Principal & Líder Técnico (Antera Labs) |

La versión 2.2.0 todavía no tiene la aprobación de estas personas. Hasta que la firmen, rige la versión 2.1.0.

### Revisores del Documento:

| Nombre del Revisor | Rol |
| :--- | :--- |
| Andrés | Arquitecto de Software & Gobernanza Cloud |
| Anthony | Desarrollador BackEnd Lead (`core-api` Groovy / Spring Boot) |
| Martín | Administrador de Base de Datos Lead (DBA Oracle) |
| Alberto | Oficial de Seguridad & DevSecOps Lead (LOPDP Guardrails) |
| Josué | Desarrollador FrontEnd Lead (Angular / React PWA) |
| Ronald | Diseñador UX/UI Lead (Figma & Sistema de Diseño) |

### Resumen de Cambios:

| Versión | Fecha | Creado por | Descripción Corta de los Cambios |
| :--- | :--- | :--- | :--- |
| 0.1 | 12/10/2026 | Andrés | Borrador inicial del DAS bajo modelo 4+1 vistas. |
| 0.5 | 15/10/2026 | Equipo Antera | Separación de arquetipos de infraestructura Web y Móvil. |
| 1.0.0 | 19/10/2026 | Andrés | Versión oficial adaptada a la Plantilla SAD ISO/IEC/IEEE 42010. |
| 1.1.0 | 02/11/2026 | Anthony | Actualización de la Vista de Casos de Uso (CU-01 a CU-06, mapa de capacidades ArchiMate) y de la Vista Lógica (diagramas de clases DC-00 a DC-06 y diccionario de clases). |
| 1.2.0 | 25/11/2026 | Ronald | Actualización de la vista de implementación y diagrama de componentes de desarrollo e interpretación (Arquitectura EAI) |
| 1.3.0 | 25/11/2026 | Josué | Actualización de la Vista de Casos de Uso (CU-01 a CU-06) según el modelo ArchiMate v4 (Consulta AVAL), los diagramas de casos de uso corregidos V2 y la Especificación de Casos de Uso v4.0.0: el Score se obtiene del Buró AVAL (se elimina el scoring con LLM y RAG), CU-04 pasa al Asesor de Negocios y CU-05 y CU-06 se reestructuran en tres subcasos alineados a las subfases del modelo. |
| 1.4.0 | 25/11/2026 | Alberto | Actualización de la Vista de Procesos (sección 7) según el Diagrama de Secuencia v2: siete diagramas SD-00 a SD-06 trazados a CU-01…CU-06 y DC-01…DC-06, con tabla de trazabilidad, fragmentos de concurrencia y control (alt, opt, par, loop, break) y endpoints de la CoreAPI. Reemplaza el diagrama único de evaluación con XGBoost. |
| 1.5.0 | 01/12/2026 | Andrés | Actualización integral de la Vista de Despliegue Física (Sección 9) alineada a la Nube Privada IaaS y stack adaptado de la cooperativa (Angular SPA, React Native/PWA, NGINX/WAF, API Manager + LOPDP, Groovy/JVM, Oracle BD de Listas, Core Bancario App Core, Buró AVAL y Redis opcional). |
| **2.0.0** | 14/12/2026 | Andrés | Alineación integral del SAD (v8 / 2.0.0) con el sistema real: score híbrido 60/40 (KISS GLM v15 + `scoring-ml` XGBoost/TF-IDF + Buró AVAL, 5 C's y pricing RAROC), 4 subcasos CU-03, 3 subcasos CU-05 en las Secciones 6 y 7, eliminación de biometría (validación Registro Civil), actualización a Oracle `SCORE_PJL` (29 tablas, 12 vistas, `PKG_CREDITO`, claves NUMBER IDENTITY), inclusión de Metodología KISS GLM v15 (Sección 4.3) y Nanocrédito Digital v2 (Sección 4.4), tablas de estado Implementado/Objetivo (Secciones 2, 8 y 12), Sección 9.4 Topología Prototipo Docker Compose y corrección de erratas. |
| **2.1.0** | 14/12/2026 | Andrés | Incorporación de Kubernetes como requerimiento de orquestación en las Secciones 2 (Tabla 2.1), 3 (ASR), 8 (Tabla 8.1b y 8.4), 9 (Figura 9.1, Tabla 9.1 y nueva Sección 9.4 Topología en Kubernetes con Deployments, Services ClusterIP, Ingress NGINX, ConfigMaps/Secrets, HPA y NetworkPolicies), 11 (Calidad: self-healing, rolling updates y HPA) y 12 (Seguridad: NetworkPolicies, Secrets y contenedores non-root). |
| **2.2.0** | 16/12/2026 | Equipo Antera (propuesta) | Propuesta sin aprobar. Actualiza el documento con el sistema construido: `core-api` en Spring Boot 4.1 / Groovy 5 por seguridad (Sección 5, ADR 0007); estado «Preparado» para los componentes objetivo probados en local; separación entre pricing y RAROC; garantía con respaldo validado; diagramas regenerados desde el código; variables que usa cada motor (Tabla 10.2); verificación manual del socio sin historial en el buró. Secciones nuevas: 4.5 Gobierno de modelos, 4.6 Fuentes financieras, 4.7 Variables alternativas y socios sin historial, 5 Decisiones de arquitectura, 9.5 Preparación institucional, 11.3 Verificación y conformidad, y 12.4 Protección de datos. Conserva las metas y aclara las excepciones al 60/40. Aclara la fila 1.3.0: se eliminó el LLM, no el RAG (TF-IDF) que explica el dictamen. |

---

[1. Introducción →](1-introduccion)
