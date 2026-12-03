<html>
<body>
<!--StartFragment--><html><head></head><body><h1>8. VISTA DE IMPLEMENTACIÓN</h1>
<h2>8.1. Visión General y Organización en System-Monorepo Estratificado</h2>
<p>Para garantizar cohesión funcional, gobernabilidad técnica y despliegues seguros sin acoplamiento indebido con el núcleo bancario, el software se organiza mediante una estrategia de <strong>System-Monorepo estratificado en 7 capas</strong>:</p>
<ol>
<li>Presentación</li>
<li>Negocio</li>
<li>Plataforma</li>
<li>Infraestructura</li>
<li>Datos</li>
<li>Compartidos</li>
<li>DevOps</li>
</ol>
<p>Esta estructura articula los canales móviles (<strong>React Native</strong>) y web (<strong>Angular</strong>), el backend corporativo (<strong>Groovy</strong>), el consumo de APIs del Core Bancario (<strong>App Core</strong>) alojado en la Nube Privada de la cooperativa, el acceso desacoplado a la <strong>Base de Datos Oracle de Listas</strong> y la gestión centralizada de Web Services (WS) sobre la <strong>Nube Privada IaaS</strong> bajo el patrón <strong>Enterprise Application Integration (EAI)</strong>.</p>
<blockquote>
<p><strong>Nota:</strong> dado que la cooperativa opera exclusivamente con persistencia relacional (Oracle) y no maneja una base de datos no relacional (NoSQL), el componente de caché en memoria (<strong>Redis</strong>) se contempla estrictamente como un <strong>módulo opcional de evolución</strong>.</p>
</blockquote>
<h2>8.2. Análisis de las 7 Capas del System-Monorepo: Componentes, Artefactos Físicos y Responsabilidades</h2>
<p>Cada capa del System-Monorepo agrupa componentes con responsabilidades arquitectónicas específicas y produce artefactos físicos independientes que se ensamblan y despliegan de forma controlada dentro de la Nube Privada IaaS de la cooperativa.</p>
<p><strong>Tabla 8.1.</strong> Capas del System-Monorepo</p>

Capa del System-Monorepo | Componentes lógicos y tecnológicos | Artefactos físicos generados | Responsabilidad arquitectónica
-- | -- | -- | --
1. Presentación (/apps) | • App Móvil Socios (React Native)• Portal Web SPA (Angular)• Guards RBAC e Interceptores JWT | • Paquetes nativos .apk (Android) y .ipa (iOS)• Bundle estático SPA Angular (dist/: HTML, JS, CSS)• Módulos lazy-loaded por etapa (CU-01..CU-06) | Capturar solicitudes, presentar resultados de score/dictamen, gestionar bandeja de comité y cobranza, y consumir exclusivamente WS estandarizados en HTTPS/JSON sin contener lógica transaccional crítica.
2. Negocio (/services) | • Backend Principal en Groovy (Controladores REST, Servicios, DTOs)• Motor ML Scoring & RAG (Python: XGBoost / Scikit-Learn)• Orquestador BPMN (6 Etapas) | • Artefactos ejecutables .jar / .war (JVM Groovy)• Imágenes OCI/Docker del motor ML Scoring• Definiciones .bpmn de flujos de aprobación y cobranza | Implementar las reglas crediticias, filtros knock-out, capacidad de pago, validación de DTOs, cálculo de PD/Score (0–1000) con explicabilidad RAG, y orquestar las 6 etapas del flujo de valor.
3. Plataforma (/platform) | • Reverse Proxy / Balanceador (WAF)• Identity Server (SSO, SAML2/OAuth2/JWT + LDAP/AD en Nube Privada)• API Manager (WS IaaS) y Guardrail LOPDP• ESB (App Core, Buró AVAL, Reg. Civil, PLA/FT) y Message Queue | • Políticas XML/YAML de API Manager y WAF• Configuraciones de Realms/Roles SSO e integración LDAP• Flujos de mediación ESB y tópicos/colas de mensajería | Proveer seguridad transversal (autenticación, RBAC, cifrado y consentimiento LOPDP), gobierno de Web Services (WS), mediación de protocolos hacia las APIs del Core Bancario (App Core) y desacoplamiento asíncrono.
4. Infraestructura (/infra) | • Nube Privada IaaS (Nodos, Subredes y Servicios Cooperativa)• Orquestación de Contenedores• Agentes de Monitoreo (Monitoring System) y Log Storage | • Manifiestos Dockerfiles, Docker Compose / Kubernetes YAML• Plantillas IaC (Terraform/Ansible para Nube Privada IaaS)• Configuraciones de agentes APM y recolectores de logs | Aprovisionar, aislar y escalar horizontalmente los entornos de ejecución de los WS en la Nube Privada IaaS, asegurando alta disponibilidad, segmentación de red privada y trazabilidad operativa.
5. Datos (/database) | • Base de Datos Oracle de Listas (Persistencia Relacional Principal)• Cache Server Redis [Opcional — sin BD NoSQL actual en PJL]• Repositorio BI / Reporting y Auditoría LOPDP | • Scripts DDL/DML .sql de Listas Oracle (LST_SOCIOS, LST_CARTERA_ACTIVA, LST_MORA_4M)• Modelos de reportes diarios y previsiones (PD × LGD × EAD)• Esquemas opcionales de caché Redis | Garantizar persistencia relacional íntegra y acceso desacoplado de Web y Móvil a Oracle mediante Listas SQL controladas (protegiendo el Core Bancario) y cumplimiento auditable de la LOPDP. Redis queda opcional sin imponer dependencia NoSQL.
6. Compartidos (/shared) | • Contratos OpenAPI / WS• DTOs Transversales y Entidades de Seguridad• Utilidades de Cifrado, Validación y Manejo de Errores | • Biblioteca JVM shared-core-security.jar (Groovy/Java)• Paquete NPM interno @pjl/shared-contracts (TypeScript para Angular y React Native)• Especificaciones openapi-v1.yaml | Evitar duplicación de código y divergencia de contratos entre Presentación, Negocio y Plataforma, centralizando DTOs, entidades de seguridad (Usuario, Rol, ConsentimientoLOPDP) y códigos de error.
7. DevOps (/.github y /devops) | • Pipelines CI/CD DevSecOps• Análisis Estático (SonarQube) y Pruebas Automatizadas• Registro de Artefactos y Despliegue en Nube Privada IaaS | • Workflows YAML (.github/workflows/ci-cd.yml)• Reportes de calidad/seguridad (SAST/DAST, cobertura)• Scripts de release y rollback automatizado a IaaS | Automatizar compilación, pruebas unitarias/integración, verificación de reglas de seguridad/LOPDP y promoción controlada de artefactos físicos hacia los entornos de QA y producción en la Nube Privada IaaS.


<hr>
<p><a href="https://github.com/Antera-Labs/guidelines/wiki/7-vista-de-procesos">← 7. Vista de Procesos</a> · <a href="https://github.com/Antera-Labs/guidelines/wiki">Inicio</a> · <a href="https://github.com/Antera-Labs/guidelines/wiki/9-vista-de-despliegue">9. Vista de Despliegue →</a></p></body></html><!--EndFragment-->
</body>
</html># 8. VISTA DE IMPLEMENTACIÓN

## 8.1. Visión General y Organización en System-Monorepo Estratificado

Para garantizar cohesión funcional, gobernabilidad técnica y despliegues seguros sin acoplamiento indebido con el núcleo bancario, el software se organiza mediante una estrategia de **System-Monorepo estratificado en 7 capas**:

1. Presentación
2. Negocio
3. Plataforma
4. Infraestructura
5. Datos
6. Compartidos
7. DevOps

Esta estructura articula los canales móviles (**React Native**) y web (**Angular**), el backend corporativo (**Groovy**), el consumo de APIs del Core Bancario (**App Core**) alojado en la Nube Privada de la cooperativa, el acceso desacoplado a la **Base de Datos Oracle de Listas** y la gestión centralizada de Web Services (WS) sobre la **Nube Privada IaaS** bajo el patrón **Enterprise Application Integration (EAI)**.

> **Nota:** dado que la cooperativa opera exclusivamente con persistencia relacional (Oracle) y no maneja una base de datos no relacional (NoSQL), el componente de caché en memoria (**Redis**) se contempla estrictamente como un **módulo opcional de evolución**.

## 8.2. Análisis de las 7 Capas del System-Monorepo: Componentes, Artefactos Físicos y Responsabilidades

Cada capa del System-Monorepo agrupa componentes con responsabilidades arquitectónicas específicas y produce artefactos físicos independientes que se ensamblan y despliegan de forma controlada dentro de la Nube Privada IaaS de la cooperativa.

**Tabla 8.1.** Capas del System-Monorepo

| Capa del System-Monorepo | Componentes lógicos y tecnológicos | Artefactos físicos generados | Responsabilidad arquitectónica |
|---|---|---|---|
| **1. Presentación** (`/apps`) | • App Móvil Socios (React Native)<br>• Portal Web SPA (Angular)<br>• Guards RBAC e Interceptores JWT | • Paquetes nativos `.apk` (Android) y `.ipa` (iOS)<br>• Bundle estático SPA Angular (`dist/`: HTML, JS, CSS)<br>• Módulos lazy-loaded por etapa (CU-01..CU-06) | Capturar solicitudes, presentar resultados de score/dictamen, gestionar bandeja de comité y cobranza, y consumir exclusivamente WS estandarizados en HTTPS/JSON sin contener lógica transaccional crítica. |
| **2. Negocio** (`/services`) | • Backend Principal en Groovy (Controladores REST, Servicios, DTOs)<br>• Motor ML Scoring & RAG (Python: XGBoost / Scikit-Learn)<br>• Orquestador BPMN (6 Etapas) | • Artefactos ejecutables `.jar` / `.war` (JVM Groovy)<br>• Imágenes OCI/Docker del motor ML Scoring<br>• Definiciones `.bpmn` de flujos de aprobación y cobranza | Implementar las reglas crediticias, filtros knock-out, capacidad de pago, validación de DTOs, cálculo de PD/Score (0–1000) con explicabilidad RAG, y orquestar las 6 etapas del flujo de valor. |
| **3. Plataforma** (`/platform`) | • Reverse Proxy / Balanceador (WAF)<br>• Identity Server (SSO, SAML2/OAuth2/JWT + LDAP/AD en Nube Privada)<br>• API Manager (WS IaaS) y Guardrail LOPDP<br>• ESB (App Core, Buró AVAL, Reg. Civil, PLA/FT) y Message Queue | • Políticas XML/YAML de API Manager y WAF<br>• Configuraciones de Realms/Roles SSO e integración LDAP<br>• Flujos de mediación ESB y tópicos/colas de mensajería | Proveer seguridad transversal (autenticación, RBAC, cifrado y consentimiento LOPDP), gobierno de Web Services (WS), mediación de protocolos hacia las APIs del Core Bancario (App Core) y desacoplamiento asíncrono. |
| **4. Infraestructura** (`/infra`) | • Nube Privada IaaS (Nodos, Subredes y Servicios Cooperativa)<br>• Orquestación de Contenedores<br>• Agentes de Monitoreo (Monitoring System) y Log Storage | • Manifiestos Dockerfiles, Docker Compose / Kubernetes YAML<br>• Plantillas IaC (Terraform/Ansible para Nube Privada IaaS)<br>• Configuraciones de agentes APM y recolectores de logs | Aprovisionar, aislar y escalar horizontalmente los entornos de ejecución de los WS en la Nube Privada IaaS, asegurando alta disponibilidad, segmentación de red privada y trazabilidad operativa. |
| **5. Datos** (`/database`) | • Base de Datos Oracle de Listas (Persistencia Relacional Principal)<br>• Cache Server Redis [Opcional — sin BD NoSQL actual en PJL]<br>• Repositorio BI / Reporting y Auditoría LOPDP | • Scripts DDL/DML `.sql` de Listas Oracle (`LST_SOCIOS`, `LST_CARTERA_ACTIVA`, `LST_MORA_4M`)<br>• Modelos de reportes diarios y previsiones (PD × LGD × EAD)<br>• Esquemas opcionales de caché Redis | Garantizar persistencia relacional íntegra y acceso desacoplado de Web y Móvil a Oracle mediante Listas SQL controladas (protegiendo el Core Bancario) y cumplimiento auditable de la LOPDP. Redis queda opcional sin imponer dependencia NoSQL. |
| **6. Compartidos** (`/shared`) | • Contratos OpenAPI / WS<br>• DTOs Transversales y Entidades de Seguridad<br>• Utilidades de Cifrado, Validación y Manejo de Errores | • Biblioteca JVM `shared-core-security.jar` (Groovy/Java)<br>• Paquete NPM interno `@pjl/shared-contracts` (TypeScript para Angular y React Native)<br>• Especificaciones `openapi-v1.yaml` | Evitar duplicación de código y divergencia de contratos entre Presentación, Negocio y Plataforma, centralizando DTOs, entidades de seguridad (Usuario, Rol, ConsentimientoLOPDP) y códigos de error. |
| **7. DevOps** (`/.github` y `/devops`) | • Pipelines CI/CD DevSecOps<br>• Análisis Estático (SonarQube) y Pruebas Automatizadas<br>• Registro de Artefactos y Despliegue en Nube Privada IaaS | • Workflows YAML (`.github/workflows/ci-cd.yml`)<br>• Reportes de calidad/seguridad (SAST/DAST, cobertura)<br>• Scripts de release y rollback automatizado a IaaS | Automatizar compilación, pruebas unitarias/integración, verificación de reglas de seguridad/LOPDP y promoción controlada de artefactos físicos hacia los entornos de QA y producción en la Nube Privada IaaS. |

## 8.3. Diagrama de Componentes de Desarrollo e Interpretación (Arquitectura EAI)

El siguiente diagrama representa la interacción estática y de integración entre los componentes del System-Monorepo bajo el patrón Enterprise Application Integration (EAI). Ubica tanto los servicios base de la cooperativa (LDAP/AD, Core Bancario App Core y Fuentes Externas) como la gestión de Web Services (WS) dentro de la Nube Privada IaaS, conecta la persistencia principal a la Base de Datos Oracle de Listas y delimita con borde punteado el componente opcional de caché (Redis).

**Figura 8.1.** Diagrama de Componentes de Desarrollo bajo Arquitectura EAI y System-Monorepo (Nube Privada IaaS Cooperativa PJL, Oracle DB de Listas y Cache Redis Opcional)

<img width="3840" height="600" alt="diagrama_vista_implementacion_EAI_PJL_4K" src="https://github.com/user-attachments/assets/02dd1567-0e5f-4163-b3c6-9d5b80200ce0" />
<br>
<br>
<br>

**Interpretación del flujo de interacción en el diagrama de componentes**

1. **Perímetro, seguridad y acceso de clientes (rojo y amarillo):** toda solicitud proveniente de Usuarios Web (Angular), App Móvil (React Native) o socios externos (Buró AVAL, Registro Civil, SB/SEPS) atraviesa el Reverse Proxy / Balanceador. Las sesiones humanas se autentican vía SSO/JWT en el Identity Server (respaldado por el directorio LDAP/AD en la Nube Privada de la cooperativa) y cada llamada a Web Services (WS) es validada, autorizada y auditada en el API Manager.
2. **Procesamiento de negocio, integración App Core y desacoplamiento (verde y azul):** desde el API Manager, el tráfico ingresa a la capa de servicios donde el Backend Groovy ejecuta controladores, validaciones de DTOs y lógica crediticia; el ESB media hacia las APIs del Core Bancario (App Core) en la Nube Privada de la cooperativa y hacia servicios externos; el Business Process Server coordina las 6 etapas; el microservicio Python calcula el score y la explicación RAG; y el Message Queue absorbe picos de carga mediante eventos asíncronos (notificaciones de cobranza y disparo automático de evaluación).
3. **Persistencia relacional en Oracle de Listas, caché opcional y observabilidad (azul y zona derecha):** los servicios Web y Móvil consultan la Base de Datos Oracle de Listas (alimentada mediante flujos ETL y el Core) y nutren el módulo de BI/Reporting (previsiones PD × LGD × EAD). El Cache Server (Redis) aparece con línea discontinua como componente opcional, dado que la cooperativa no gestiona actualmente bases de datos NoSQL. En paralelo, agentes APM reportan métricas al Monitoring System y los eventos críticos se registran en Log Storage para auditoría LOPDP.

## 8.4. Principales Componentes de la Arquitectura EAI y sus Funciones

En correspondencia con el modelo de referencia Enterprise Application Integration (EAI) y el stack real de la Cooperativa Padre Julián Lorente, la siguiente tabla resume los componentes principales y su función específica.

**Tabla 8.2.** Componentes de la arquitectura EAI

| Componente principal | Capa del monorepo | Función en la arquitectura de la Cooperativa (PJL) |
|---|---|---|
| **Reverse Proxy / Balancer** | 4. Infraestructura / 3. Plataforma (Firewall) | Actúa como firewall perimetral primario que restringe el acceso desde Internet e intranet hacia la subred privada IaaS donde reside el middleware. Provee balanceo de carga entre instancias de Web Services (WS) y componentes legados no contenerizados. |
| **Identity Server** | 3. Plataforma (Seguridad) | Implementa el inicio de sesión único (SSO / SAML2 / OAuth2 / JWT). Gestiona políticas de acceso, integra el directorio de usuarios (LDAP / Active Directory en la Nube Privada de la cooperativa) y aplica control de acceso basado en roles (RBAC). |
| **Front-end / Single Page App (Angular y React Native)** | 1. Presentación | Ofrece las interfaces desacopladas para la cooperativa: Portal Web SPA en Angular (gestión interna, comité y cobranza) y App Móvil en React Native (socios). Consumen únicamente APIs/WS estandarizados en HTTPS/JSON. |
| **API Manager (WS en Nube Privada IaaS)** | 3. Plataforma (Seguridad / Gobierno WS) | Autentica y autoriza cada solicitud de API desde cualquier cliente o dispositivo. Centraliza el registro de auditoría (LOPDP), el ciclo de vida, documentación y *mocking* de los Web Services (WS), caché de nivel API y estandarización de protocolos a HTTPS/JSON. |
| **Services / Microservices (Backend Groovy + ML Scoring)** | 2. Negocio | Alojados en contenedores aislados sobre la Nube Privada IaaS con escalamiento horizontal independiente. Incluye el Backend en Groovy (controladores, servicios, DTOs y entidades de seguridad) y el motor Python de scoring XGBoost y explicabilidad RAG. |
| **ESB & Conectores App Core** | 3. Plataforma / 2. Negocio | Bus de servicios empresariales que integra y transforma protocolos entre los microservicios de la nube IaaS, las APIs del Core Bancario (App Core en Nube Privada) y servicios externos (Buró AVAL, Registro Civil, listas PLA/FT y SB/SEPS). |
| **Business Process Server (BPMN)** | 2. Negocio (Orquestación) | Orquesta de extremo a extremo las 6 etapas del flujo de valor crediticio (Solicitud, Consolidación, Score, Decisión/Comité, Formalización/Desembolso y Seguimiento/Cobranza), coordinando pasos automáticos y tareas humanas. |
| **Message Queue** | 3. Plataforma (Mensajería) | Provee transporte asíncrono con entrega garantizada de mensajes (eventos «DatosConsolidados», notificaciones de cobranza y sinergia con el proyecto Chatbot PJL), protegiendo al Core Bancario y a los servicios externos frente a sobrecargas. |
| **Data Stores (Base de Datos Oracle de Listas)** | 5. Datos (Persistencia Relacional) | Persistencia corporativa principal sobre Base de Datos Oracle de Listas conectada a Web (Angular) y Móvil (React Native), aislando las tablas transaccionales del Core Bancario y soportando flujos ETL. |
| **Cache Server (Redis — Opcional)** | 5. Datos (Opcional / Sin NoSQL) | Componente opcional propuesto para aceleración de lecturas frecuentes o Feature Store en memoria. No es obligatorio para el despliegue inicial, ya que la cooperativa no opera actualmente una base de datos no relacional (NoSQL) y resuelve las consultas sobre Oracle de Listas. |
| **BI / Reporting, Monitoring & Log Storage** | 5. Datos / 4. Infraestructura | Genera reportes diarios de cartera y previsiones (PD × LGD × EAD), supervisa la salud de los WS en la Nube Privada IaaS mediante agentes (Monitoring System) y preserva trazabilidad auditable y consentimientos LOPDP (Log Storage). |

## 8.5. Relación de la Vista de Implementación con las Demás Vistas del Modelo 4+1 (Trazabilidad)

Dentro del modelo 4+1 de Kruchten, la Vista de Implementación (Desarrollo) materializa en módulos, paquetes y artefactos físicos las decisiones definidas en las vistas de Escenarios, Lógica y Procesos, y entrega los componentes desplegables que consume la Vista Física sobre la Nube Privada de la cooperativa.

**Tabla 8.3.** Trazabilidad de la Vista de Implementación con el modelo 4+1

| Vista del Modelo 4+1 | Elementos y Decisiones que Aporta | Materialización en la Vista de Implementación (System-Monorepo) |
|---|---|---|
| **Vista de Escenarios (+1)**<br>Casos de Uso (CU-01 a CU-06) y Mapa de Capacidades | Define las 6 etapas del flujo de valor crediticio (Solicitud, Consolidación, Score AVAL/ML, Decisión, Formalización y Seguimiento/Cobranza con notificaciones y renovaciones). | Cada caso de uso se implementa como un módulo funcional dedicado en `/apps/web` (Angular), pantallas en `/apps/mobile` (React Native) y servicios/controladores en `/services/backend-groovy`, orquestados en `/services/orchestration-bpmn`. |
| **Vista Lógica**<br>Diagrama de Clases (DC-01..06) y Robustez (DR/ECB-01..06) | Establece los objetos Borde («boundary»), Control («control»), Entidad («entity»), Interfaces («interface») y Adaptadores del dominio crediticio. | Los «boundary» se materializan en `/apps` (Angular/React) y `/platform/api-manager-ws`; los «control» en controladores/servicios de `/services/backend-groovy` y `/services/ml-scoring-engine`; las «entity» en `/shared/common-dtos-utils` y `/database/oracle-listas`; y los adaptadores en `/platform/esb-integrations`. |
| **Vista de Procesos**<br>Diagramas de Secuencia (SD-00 a SD-06) | Describe la interacción temporal, llamadas REST/WS (POST/PUT/PATCH), validaciones LOPDP, consultas paralelas (`par`), cortes knock-out (`break`) y cierres periódicos (`loop`). | Las llamadas síncronas se implementan mediante endpoints REST en `/services/backend-groovy` gobernados por `/platform/api-manager-ws`; las validaciones de privacidad en Guardrail LOPDP (`/platform` y `/shared/security-entities`); y los eventos asíncronos/cierres diarios en `/platform/message-queue` y schedulers del backend. |
| **Vista Física (Despliegue)**<br>Topología en Nube Privada IaaS | Determina los nodos virtuales y segmentos de red dentro de la Nube Privada de la cooperativa donde se ejecutan App Core, LDAP/AD, Base de Datos Oracle de Listas y los Web Services (WS). | Los artefactos físicos construidos en `/devops` (`.jar` Groovy, contenedores ML, bundles SPA Angular, `.apk`/`.ipa` React Native, manifiestos `/infra/containers` y scripts `/database/oracle-listas`) se despliegan en los segmentos de la Nube Privada IaaS (manteniendo Redis como opción no obligatoria). |


---

[[← 7. Vista de Procesos](https://claude.ai/chat/7-vista-de-procesos)](7-vista-de-procesos) · [[Inicio](https://claude.ai/chat/Home)](Home) · [[9. Vista de Despliegue →](https://claude.ai/chat/9-vista-de-despliegue)](9-vista-de-despliegue)