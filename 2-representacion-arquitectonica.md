# 2. REPRESENTACIÓN ARQUITECTÓNICA

> **Ver también:** [Las 7 capas en detalle (sección 8.2)](8-vista-de-implementacion#82-análisis-de-las-7-capas-del-system-monorepo-componentes-artefactos-físicos-y-responsabilidades) · [Rutas del repositorio por capa (tabla 8.1b)](8-vista-de-implementacion#tabla-8-1b) · [Controles de seguridad (sección 12)](12-seguridad) · [Kubernetes (sección 9.4)](9-vista-de-despliegue#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat)

La arquitectura del sistema sigue un enfoque modular, multicapa y desacoplado, organizado como un System-Monorepo de 7 capas que se despliega en la Nube Privada IaaS de la cooperativa. Está diseñada para soportar analítica predictiva con explicabilidad (RAG) y una integración controlada con el Core Bancario. Se organiza bajo el patrón Borde-Control-Entidad (BCE) e integra los arquetipos de diseño del Microsoft Application Architecture Guide v2:

- **Capa de Presentación (Objetos Borde / Boundary):** Clientes independientes adaptados a su entorno: App del Socio en React PWA (con una app nativa React Native preparada y sin publicar) y Portal Web Trx en Angular, con módulos lazy-loaded por etapa ([CU-01 a CU-06](4-vista-de-casos-de-uso#41-especificación-de-casos-de-uso)). Ambos clientes usan Guards RBAC e Interceptores JWT y consumen únicamente Web Services en HTTPS/JSON, sin lógica transaccional crítica.
- **Capa de Negocio y Analítica (Objetos Control / Control):** Backend Principal en Groovy sobre JVM (controladores REST, servicios y DTOs) con las reglas crediticias, los filtros knock-out y el cálculo de capacidad de pago. Incluye un microservicio `scoring-ml` en Python (FastAPI, XGBoost y RAG sobre políticas crediticias basado en TF-IDF), que solo devuelve la PD de su modelo, los factores y la explicación. `core-api` combina la PD maestra híbrida cuando tiene ambas fuentes ([Sección 4.7](4-vista-de-casos-de-uso#47-variables-alternativas-y-socios-sin-historial-en-el-buró)) y calcula las 5 C's y el pricing; su motor KISS GLM v15 da la PD interna cuando `scoring-ml` no responde o su modelo no está aprobado. Completa la capa un Orquestador BPMN para las 6 etapas del flujo de valor.
- **Capa de Plataforma y Seguridad Transversal:** Reverse Proxy con WAF, Identity Server (SSO con SAML2/OAuth2/JWT e integración LDAP/AD), API Manager para el gobierno de los Web Services y Guardrail LOPDP. La completan un ESB y un Message Queue para la mediación hacia App Core, Buró AVAL, Registro Civil (validación de datos sin biometría) y PLA/FT. La [Tabla 2.1](#tabla-2-1) indica cuáles de estas piezas operan en el prototipo y cuáles no.
- **Capa de Persistencia y Datos (Objetos Entidad / Entity):** Oracle Database. Redis funciona como caché opcional, sin dependencia NoSQL, y existe un Repositorio BI / Reporting y Auditoría LOPDP (PD × LGD × EAD).
- **Capa de Componentes Compartidos:** Contratos OpenAPI, biblioteca JVM `shared-core-security.jar` y paquete interno `@pjl/shared-contracts`, generado desde el contrato OpenAPI. Esta capa centraliza los DTOs, las entidades de seguridad y los códigos de error.
- **Capa de Infraestructura y Despliegue:** Nube Privada IaaS aprovisionada con Terraform/Ansible y contenedores Docker orquestados con Docker Compose / Kubernetes para escalar horizontalmente. Cuenta con monitoreo APM y Log Storage, y con despliegue físico desacoplado para web y móvil.
- **Capa DevOps (CI/CD DevSecOps):** Siete flujos de GitHub Actions (`.github/workflows`) con análisis estático en CI (flujo `sonarqube.yml`; instancia SonarQube corporativa como Objetivo), pruebas SAST/DAST, pruebas unitarias y de integración, verificación de LOPDP y release/rollback automatizado hacia QA y producción.

<a id="figura-2-1"></a>

**Figura 2.1.** Arquitectura general del sistema: lo que opera en el prototipo, lo preparado y lo externo.

![Figura 2.1. Arquitectura general del sistema: lo que opera en el prototipo, lo preparado y lo externo.](img/fig-2.1-arquitectura-general.png)

<a id="estados"></a>

Esta versión usa tres estados. **Implementado:** opera en el prototipo. **Preparado:** está construido y probado en local, pero no opera en la cooperativa. **Objetivo:** depende de una plataforma, un contrato o una decisión institucional. «Preparado» no equivale a «Implementado» y no cuenta como cumplido.

<a id="tabla-2-1"></a>

**Tabla 2.1.** Estado de Implementación por Capa Arquitectónica (Implementado vs. Objetivo).

| Capa Arquitectónica | Componentes y Tecnologías | Estado |
| :--- | :--- | :--- |
| **1. Presentación (`/apps`)** | Web Trx (Angular 22), App del Socio (React 19 PWA) con Guards RBAC e Interceptores JWT. | Implementado (app nativa React Native: Preparado, sin compilar ni publicar) |
| **2. Negocio (`/services`)** | `core-api` (Groovy 5 / Spring Boot 4.1 con KISS GLM v15 y Nanocrédito v2) + `scoring-ml` (FastAPI, XGBoost, RAG TF-IDF). | Implementado: `core-api`, KISS GLM v15 (motor de decisión vigente) y servicio `scoring-ml` con explicación TF-IDF. Modelo XGBoost: candidato no aprobado para producción ([Sección 4.5](4-vista-de-casos-de-uso#45-gobierno-de-modelos-predictivos)). Modelo BPMN de las 6 etapas: Preparado; motor BPMN externo: Objetivo. Versiones pendientes de aprobación: [ADR 0007](5-decisiones-arquitectonicas#tabla-5-1) |
| **3. Plataforma (`/platform`)** | NGINX Ingress Controller / Reverse Proxy, JWT RS256, BCrypt, validación LOPDP en `core-api` / BD y NetworkPolicies K8s. | Parcial — Implementado (WAF, API Manager, validación OIDC y bandeja de eventos hacia el ESB: Preparado; plataformas institucionales y Message Queue: Objetivo) |
| **4. Infraestructura (`/infra`)** | Contenedores Docker multi-stage orquestados en Kubernetes (Deployments, Services ClusterIP, Ingress NGINX, ConfigMaps/Secrets, HPA y NetworkPolicies) + Docker Compose local. | Implementado — Kubernetes (Terraform/Ansible, métricas, trazas y logs centralizados: Preparado; operación en la IaaS: Objetivo) |
| **5. Datos (`/database`)** | Oracle Database esquema `SCORE_PJL` (29 tablas `tb_*` con claves NUMBER IDENTITY, 12 vistas `V_*`, `PKG_CREDITO` y tablas de apoyo). | Implementado (Cache Server Redis opcional: Objetivo — sin NoSQL activo) |
| **6. Compartidos (`/shared`)** | Contrato `openapi-v1.yaml`, `shared/contracts` (tipos TypeScript) y `shared/core-security` (roles, cédula y claves RSA). | Implementado |
| **7. DevOps (`/.github`)** | 7 flujos de GitHub Actions (`build`, `ci-cd`, `pr-policy`, `release`, `rollback`, `sast`, `sonarqube`) y 4 rulesets, con CodeQL, CodeNarc, SpotBugs, SonarQube y Trivy. | Implementado (Despliegue CD automático a IaaS producción: Objetivo) |

---

[← 1. Introducción](1-introduccion) · [Inicio](Home) · [3. Objetivos y Restricciones →](3-objetivos-y-restricciones)
