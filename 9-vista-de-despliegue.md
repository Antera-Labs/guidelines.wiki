# 9. VISTA DE DESPLIEGUE

**En esta página**

- [9.1. Visión General](#91-visión-general)
- [9.2. Diagrama de Despliegue Físico (Nodos y Nube Privada IaaS)](#92-diagrama-de-despliegue-físico-nodos-y-nube-privada-iaas)
- [9.3. Topologías de Despliegue por Canal (Web y Móvil)](#93-topologías-de-despliegue-por-canal-web-y-móvil)
- [9.4. Topología de Despliegue en Kubernetes (Clúster Prototipo / UAT)](#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat)
- [9.5. Preparación Institucional y Puesta en Producción](#95-preparación-institucional-y-puesta-en-producción)

## 9.1. Visión General

La Vista de Despliegue (Física) describe la distribución de los artefactos de software definidos en la Vista de Implementación ([Sección 8](8-vista-de-implementacion)) sobre los nodos físicos, entornos virtualizados y contenedores de la Nube Privada IaaS de la Cooperativa de Ahorro y Crédito Padre Julián Lorente Ltda. Esta topología consolida el stack tecnológico oficialmente adaptado con la cooperativa, priorizando el aislamiento de red, el cumplimiento de la Ley Orgánica de Protección de Datos Personales (LOPDP) y la protección operativa del Core Bancario.

- **Segmentación de red en tres zonas:** Subred DMZ (NGINX Ingress Controller con TLS 1.3, WAF ModSecurity [Preparado] e Identity Server SSO [Objetivo]), Subred Privada de Aplicación (clúster Kubernetes en el namespace `pjl-credito` con los servicios stateless `web-trx`, `app-socio`, `core-api` y `scoring-ml`, sin ESB ni servidores locales de BI/Observabilidad) y Subred Privada de Datos (Oracle Database 23 `SCORE_PJL` y sistemas institucionales App Core y LDAP/AD).
- **Despliegue contenerizado e Infraestructura como Código:** Los servicios de negocio y plataforma se empaquetan como imágenes OCI/Docker orquestadas mediante Docker Compose / Kubernetes sobre máquinas virtuales de la Nube Privada IaaS, aprovisionadas con Terraform y Ansible.
- **Persistencia relacional Oracle sin NoSQL ni BI local:** Toda la operación transaccional, auditoría LOPDP (`tb_auditoria` de solo inserción), bandeja de eventos (`INT_MENSAJE_SALIDA`) y analítica diaria (12 vistas `V_*` y `rep_diario`) se centraliza en Oracle Database 23 (esquema `SCORE_PJL` y paquete PL/SQL `PKG_CREDITO`), protegiendo al Core Bancario. Los reportes gerenciales y BI se consumen desde ambientes externos en modo solo lectura sobre las vistas `V_*`, sin desplegar servidores BI ni bases NoSQL locales.
- **Integración directa y segura:** Las consultas hacia el Core Bancario (App Core) se realizan por red privada y las integraciones externas hacia Buró AVAL, Central de Riesgos (SB/SEPS), Registro Civil (validación de datos, sin biometría) y Listas UAFE / PLA-FT se canalizan directamente desde los adaptadores de `core-api` (con timeout, circuit breaker y auditoría) mediante túneles VPN Site-to-Site cifrados con HTTPS/TLS 1.3, evitando la sobrecarga de un ESB intermedio.

## 9.2. Diagrama de Despliegue Físico (Nodos y Nube Privada IaaS)

> **Ver también:** [Componentes de desarrollo (figura 8.1)](8-vista-de-implementacion#figura-8-1) · [Protocolos y puertos (tabla 9.2)](#tabla-9-2) · [Objetos de Kubernetes (sección 9.4)](#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat)

La [Figura 9.1](#figura-9-1) presenta el diagrama UML 2.5 de despliegue físico definitivo del sistema, distinguiendo mediante código de colores lo implementado en Docker Compose y Kubernetes (kind), lo preparado en local y lo institucional/externo. Se prescinde de un ESB intermedio y de nodos locales de observabilidad/BI: `core-api` integra directamente mediante sus adaptadores (`ServiciosExternosCliente` y `CoreBancarioCliente`) y los reportes se consumen desde ambientes externos sobre las vistas analíticas `V_*` de Oracle. Dentro del clúster Kubernetes operan exactamente cuatro Deployments (`web-trx`, `app-socio`, el monolito modular `core-api` y el microservicio independiente `scoring-ml`) balanceados en dos Worker Nodes en alta disponibilidad; dentro de `core-api` se trazan conectados los servicios reales de la [Tabla 6.1](6-vista-logica#tabla-6-1) (`SolicitudServicio`, `ConsentimientoServicio`, `EvaluacionServicio`, `MotorScoring`, `MotorNanocredito`, `ContabilidadServicio`, `CarteraServicio` y `Programador`). Siguiendo UML 2.5, cada unidad desplegada expone puertos explícitos (□) enlazados mediante interfaces provistas/requeridas (ball-and-socket HTTP/REST) o conectores «protocol».

<a id="figura-9-1"></a>

**Figura 9.1.** Diagrama UML de Despliegue Físico del Sistema de Evaluación y Scoring Crediticio sobre la Nube Privada IaaS de la Cooperativa Padre Julián Lorente Ltda.

![Figura 9.1. Diagrama UML de Despliegue Físico del Sistema de Evaluación y Scoring Crediticio sobre la Nube Privada IaaS de la Cooperativa Padre Julián Lorente Ltda.](img/fig-9.1-despliegue-fisico.png)

<a id="tabla-9-1"></a>

**Tabla 9.1.** Catálogo de Nodos Físicos/Virtuales, Entornos de Ejecución y Artefactos Desplegados.

| Zona / Red | Nodo / Entorno de Ejecución | Artefactos Desplegados | Responsabilidad Principal |
| :--- | :--- | :--- | :--- |
| **Clientes (Intranet / Internet)** | Estaciones de Trabajo y Dispositivos Móviles | `dist/` Angular SPA (HTML5/TS/CSS);<br>React PWA;<br>`.apk` e `.ipa` [Objetivo] | Interfaz operativa (CU-01 a CU-06) para personal interno y autoservicio para socios sin lógica crítica local. |
| **Subred DMZ (Nube Privada IaaS)** | NGINX Ingress Controller + WAF ModSecurity | `pjl-ingress.yaml`, certificados TLS 1.3, cabeceras CSP y reglas OWASP CRS (WAF Preparado) | Puerta única de entrada al clúster: terminación TLS 1.3, protección perimetral OWASP y enrutamiento de `/` hacia frontends y `/api/*` hacia `core-api`. |
| **Subred DMZ (Nube Privada IaaS)** | Identity Server — SSO [Objetivo] | Emisor OIDC / SAML2 + MFA (federación LDAP/AD) | Autenticación corporativa federada en producción. En el prototipo actual, la autenticación JWT RS256, BCrypt y RBAC operan directamente en `core-api`. |
| **Subred Privada Aplicación (Docker)** | Clúster Kubernetes — Deployment `core-api` (×2–4 HPA) | `credit-scoring-core.jar` (Groovy 5 / Spring Boot 4.1), `hpa-core-api.yaml`, ConfigMap y Secrets | Orquestación de las 6 etapas, motor KISS GLM v15 (vigente/fallback), guardrails LOPDP, adaptadores directos a Core Bancario y fuentes externas, y bandeja `INT_MENSAJE_SALIDA`. |
| **Subred Privada Aplicación (Docker)** | Clúster Kubernetes — Deployment `scoring-ml` (×2–6 HPA) | `scoring-ml:oci` (Python FastAPI / XGBoost / RAG TF-IDF), `hpa-scoring.yaml` | Scoring predictivo candidato y explicabilidad RAG TF-IDF con auto-escalado independiente (CPU 70 %) y fallback automático a KISS GLM v15 ante timeout de 3 s. |
| **Subred Privada de Datos** | Servidor Oracle Database 23 (`SCORE_PJL`) | Esquema `SCORE_PJL` (29 tablas `tb_*`, 12 vistas `V_*`, `PKG_CREDITO`, `tb_auditoria`, `rep_diario`) | Persistencia relacional principal fuera del clúster (`ExternalName` en prod; StatefulSet solo en pruebas/UAT), auditoría inmutable LOPDP y vistas analíticas. |
| **Subred Privada de Datos** | Core Bancario (App Core) & LDAP/AD | APIs Core Bancario, Directorio Activo corporativo | Registro oficial de socios y desembolsos (consumido por adaptadores de `core-api` en red privada) y directorio maestro de usuarios internos (LDAPS). |
| **Ambientes Externos (BI / Reportes)** | Herramientas BI / Reportes Corporativos [Externo] | Conexión JDBC de solo lectura sobre vistas `V_*` y tabla `rep_diario` | Generación de tableros gerenciales y reportes en otros ambientes sin desplegar servidores BI ni pila local de observabilidad dentro del clúster Kubernetes (los pods emiten logs estándar a `stdout/stderr`). |

## 9.3. Topologías de Despliegue por Canal (Web y Móvil)

> **Ver también:** [Controles de seguridad por tramo (figura 12.1)](12-seguridad#figura-12-1) · [Endpoints de la CoreAPI (tabla 7.3)](7-vista-de-procesos#tabla-7-3)

Ambos canales de atención —Portal Web interno en Angular y App del Socio en React PWA (con una app React Native preparada)— convergen sobre la misma arquitectura física de cuatro niveles en la Nube Privada IaaS. Esto garantiza coherencia en las reglas de negocio, reutilización de los servicios Groovy/JVM y aislamiento estricto de la Base de Datos Oracle y el Core Bancario ([Figura 9.2](#figura-9-2)).

<a id="figura-9-2"></a>

**Figura 9.2.** Topologías Físicas de Cuatro Niveles para el Canal Web (Angular SPA) y Canal Móvil (React Native / PWA) sobre la infraestructura de la Cooperativa.

![Figura 9.2. Topologías Físicas de Cuatro Niveles para el Canal Web (Angular SPA) y Canal Móvil (React Native / PWA) sobre la infraestructura de la Cooperativa.](img/fig-9.2-topologias-canal.png)

<a id="tabla-9-2"></a>

**Tabla 9.2.** Matriz de Comunicación, Protocolos, Puertos y Controles de Seguridad entre Nodos.

| Origen | Destino | Protocolo / Puerto | Control de Seguridad y Cumplimiento |
| :--- | :--- | :--- | :--- |
| **Portal Web (Angular) / App Móvil (RN/PWA)** | NGINX Ingress Controller + WAF (DMZ) | HTTPS / TLS 1.3 (`443`) | Cifrado extremo a extremo, reglas OWASP WAF y Certificate Pinning en canal móvil. |
| **NGINX Ingress / WAF (DMZ)** | `core-api` y Frontends (Clúster Kubernetes) | HTTP interno `ClusterIP:80` / `:8080` (K8s) | Enrutamiento `/` y `/api/*`, validación JWT RS256, RBAC, consentimiento LOPDP en `core-api` y aislamiento con 6 NetworkPolicies. |
| **Identity Server [Objetivo] (DMZ)** | LDAP / Active Directory Cooperativa | LDAPS / TLS (`636`) | Federación de credenciales corporativas y asignación de roles RBAC sin exposición a Internet. |
| **`core-api` (Clúster Kubernetes)** | `scoring-ml` (Clúster Kubernetes) | HTTP REST interno `ClusterIP:8000` | Comunicación restringida por NetworkPolicy exclusiva desde `core-api`; timeout de 3 s con fallback determinístico a KISS GLM v15. |
| **`core-api` (Groovy 5 / JVM)** | Oracle Database 23 (`SCORE_PJL`) | JDBC sobre SSL/TLS (`1521` / `2484`) | Credenciales en Kubernetes Secret (bóveda/Vault en producción), mínimo privilegio sobre `PKG_CREDITO` y vistas `V_*`. |
| **`core-api` (Adaptadores)** | Core Bancario (App Core) | REST / SOAP interno (Red Privada) | Aislamiento total del Core frente a Web/Móvil; reintentos controlados mediante bandeja transaccional `INT_MENSAJE_SALIDA` (sin ESB). |
| **`core-api` (Adaptadores)** | Buró AVAL, SB/SEPS, Reg. Civil, UAFE | VPN Site-to-Site / HTTPS TLS 1.3 | Autenticación mutua (mTLS / API Key), timeout y circuit breaker en adaptadores, con auditoría inmutable en `tb_auditoria`. |
| **BI / Reportes (Ambiente Externo)** | Oracle Database 23 (`SCORE_PJL`) | JDBC Solo Lectura (`1521` / `2484`) | Consumo externo de solo lectura sobre vistas analíticas `V_*` y `rep_diario`, sin requerir servidor BI local en Kubernetes. |

La [Tabla 9.2](#tabla-9-2) consolida los flujos definitivos sin ESB ni servidor BI local. En el prototipo operan HTTPS con TLS 1.3 en el Ingress, HTTP interno ClusterIP entre Pods y JDBC en el puerto `1521`; en producción se activan el certificado institucional, la VPN Site-to-Site, el Identity Server corporativo y JDBC sobre TLS (puerto `2484`, ya probado en base desechable).

## 9.4. Topología de Despliegue en Kubernetes (Clúster Prototipo / UAT)

> **Ver también:** [Rutas del repositorio (tabla 8.1b)](8-vista-de-implementacion#tabla-8-1b) · [Concurrencia entre réplicas (tabla 7.2)](7-vista-de-procesos#tabla-7-2) · [Kubernetes y programador (ADR 0006)](5-decisiones-arquitectonicas#tabla-5-1)

En cumplimiento del requerimiento de orquestación en Kubernetes, los servicios stateless del sistema (`web-trx`, `app-socio`, `core-api` y `scoring-ml`) se despliegan en el namespace `pjl-credito` mediante manifiestos declarativos YAML (Deployments, Services ClusterIP, Ingress NGINX, ConfigMaps, Secrets, HPA y NetworkPolicies), manteniendo Docker Compose como alternativa ágil de desarrollo local. En producción/IaaS, Oracle `SCORE_PJL` y el Core Bancario permanecen fuera del clúster en la Subred Privada de Datos y se consumen mediante Service `ExternalName` / endpoint privado:

| Objeto / Servicio K8s | Imagen / Tecnología | Réplicas / Puerto | Configuración K8s y Responsabilidad |
| :--- | :--- | :--- | :--- |
| **Ingress (`pjl-ingress`)** | NGINX Ingress Controller | Puertos `80` / `443` (TLS 1.3) | Único punto de entrada al clúster: enruta `/` hacia `web-trx` y `app-socio`, `/api/*` hacia `core-api` e inyecta cabeceras CSP. |
| **Deployment + Service `web-trx`** | Angular 22 (NGINX non-root) | 2 réplicas \| `ClusterIP:80` | Portal operativo interno con rolling updates sin caída y readiness/liveness probes HTTP. |
| **Deployment + Service `app-socio`** | React 19 PWA (NGINX non-root) | 2 réplicas \| `ClusterIP:80` | Canal digital de autoservicio para socios y Nanocrédito Digital v2 aislado mediante NetworkPolicy. |
| **Deployment + Service `core-api`** | Groovy 5 / Spring Boot 4.1 | 2–4 réplicas (HPA) \| `ClusterIP:8080` | API REST (`openapi-v1.yaml`), JWT RS256 (Secret), KISS GLM v15 (fallback) y acceso exclusivo a `scoring-ml` y Oracle. |
| **Deployment + Service + HPA `scoring-ml`** | Python FastAPI + XGBoost + TF-IDF | 2–6 réplicas (HPA CPU 70%) \| `ClusterIP:8000` | Motor ML Scoring & RAG desacoplado con auto-escalado independiente ante picos de solicitudes. |
| **Service `oracle-db` (Externo / UAT)** | Oracle Database 23 (`SCORE_PJL`) | Puerto `1521` (Subred Datos) | Fuera del clúster en IaaS productivo (`ExternalName`/Endpoint); en pruebas locales/UAT puede desplegarse como StatefulSet con PVC. |
| **ConfigMaps, Secrets y NetworkPolicies** | Recursos nativos Kubernetes | Namespace `pjl-credito` | Parámetros en ConfigMap, credenciales Oracle y llave JWT RS256 en Secret, y firewall interno entre Pods vía NetworkPolicies. Cuatro PodDisruptionBudget mantienen réplicas durante el mantenimiento. |

Los instantes de la bandeja de eventos y del reporte diario se guardan en UTC, para que el reenvío no dependa de la zona horaria del servidor.

## 9.5. Preparación Institucional y Puesta en Producción

> **Ver también:** [Estado de cada componente (tabla 8.4)](8-vista-de-implementacion#tabla-8-4) · [Variables alternativas (tabla 4.3)](4-vista-de-casos-de-uso#tabla-4-3) · [Protección de datos (tabla 12.1)](12-seguridad#tabla-12-1)

El prototipo opera en local con integraciones simuladas. La [Tabla 9.3](#tabla-9-3) lista lo que debe entregar la cooperativa para operar en producción. Cada requisito sigue pendiente y conserva su clasificación original: tener la preparación lista no lo cumple.

<a id="tabla-9-3"></a>

**Tabla 9.3.** Entregas institucionales necesarias.

| Tema | Preparado en el repositorio | Entrega de la cooperativa | Cómo se verifica el cierre |
| :--- | :--- | :--- | :--- |
| **Parámetros financieros** | Registro versionado con doble control | Antigüedad mínima del Nanocrédito, tasa de desgravamen, capital económico y su costo, con acta | Valor `OFICIAL` vigente y sin bloqueo en producción |
| **Core bancario, AVAL, Registro Civil, SB/SEPS y PLA/FT** | Adaptadores, contratos, reintentos de consultas y auditoría enmascarada | URL de UAT, credenciales por bóveda, contrato y caso de prueba | Prueba de contrato contra el sistema real |
| **Contabilidad** | Movimiento contable del desembolso y la provisión en la bandeja de eventos | Plan de cuentas y formato del asiento | Asiento registrado y conciliado |
| **Identidad (SSO, LDAP, MFA)** | Validación OIDC con MFA y mapa de grupos a roles | IdP, emisor, grupos y cuentas de prueba | Inicio de sesión con una cuenta institucional |
| **Seguridad de la plataforma** | WAF, procedimiento TDE y auditoría de solo inserción | WAF, licencia y activación de TDE, almacén inmutable y plazo de retención | Veredicto de TDE activo y logs retenidos |
| **Infraestructura Kubernetes (IaaS)** | Terraform, Ansible y manifiestos Kubernetes (`dev/pjl-credito/k8s/`); logs estándar `stdout/stderr` | Nube Privada IaaS, clúster Kubernetes y certificado TLS institucional | Despliegue aplicado con Pods saludables (probes, HPA y PDB activos) |
| **App nativa** | Código React Native con almacén seguro y Certificate Pinning | Cuentas de tienda, firma y huellas del certificado | Paquete publicado |
| **Base histórica** | Inspección, respaldo, migración y conciliación de `tb_dictamen_scoring` | Estructura y extracto reales | Conciliación firmada por el DBA |
| **Variables alternativas** | Campos del negocio y de la vivienda en el formulario, y métricas de aprobación y mora por segmento | Historial con ingresos, antigüedad y ventas del negocio, movimientos de cuenta y solicitudes rechazadas | Comparación del modelo con y sin estas variables |
| **Política de riesgo** | Verificación manual del socio sin historial ([ADR 0008](5-decisiones-arquitectonicas#tabla-5-1)) | Regla para el socio sin historial o con historial corto, y PD del Nanocrédito sin buró; ratificación del 60/40, del buró en el Nanocrédito y de las variables sensibles | Acta de Riesgos y Legal |
| **Decisiones** | [ADR 0007 y 0008](5-decisiones-arquitectonicas#tabla-5-1), y esta propuesta | Aprobación de arquitectura; alcance de CU-5.1 (a) y (b) | Acta y versión oficial del SAD |

- **Orden sugerido:** aprobar la arquitectura y los parámetros; conectar las integraciones en UAT; migrar los datos históricos; hacer un piloto con personal autorizado; pasar a producción; y medir durante 30 días.
- **Protección de arranque:** en producción, la aplicación no arranca con simuladores ni datos de prueba, y sin parámetros oficiales no aprueba de forma automática.
- **Reversión:** cada migración de base tiene su reversión y su validación, y el flujo `rollback` vuelve a publicar la versión anterior.

---

[← 8. Vista de Implementación](8-vista-de-implementacion) · [Inicio](Home) · [10. Vista de Datos →](10-vista-de-datos)
