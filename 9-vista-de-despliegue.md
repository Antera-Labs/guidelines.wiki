<html>
<body>
<!--StartFragment--><html><head></head><body><h1>9. VISTA DE DESPLIEGUE</h1>
<h2>9.1. Visión General</h2>
<p>La Vista de Despliegue (Física) describe la distribución de los artefactos de software definidos en la Vista de Implementación (<a href="https://claude.ai/chat/8-vista-de-implementacion">Sección 8</a>) sobre los nodos físicos, entornos virtualizados y contenedores de la <strong>Nube Privada IaaS</strong> de la Cooperativa de Ahorro y Crédito Padre Julián Lorente Ltda. Esta topología consolida el stack tecnológico oficialmente adaptado con la cooperativa, priorizando el aislamiento de red, el cumplimiento de la Ley Orgánica de Protección de Datos Personales (LOPDP) y la protección operativa del Core Bancario.</p>
<ul>
<li><strong>Segmentación de red en tres zonas:</strong> Subred DMZ (NGINX Reverse Proxy/WAF, API Manager y servicio de identidad), Subred Privada de Aplicación (contenedores Docker para el backend Groovy/JVM, Motor de Scoring ML, Orquestador BPMN, ESB y Message Queue) y Subred Privada de Datos (Oracle Database y sistemas existentes de la cooperativa).</li>
<li><strong>Despliegue contenerizado e Infraestructura como Código:</strong> Los servicios de negocio y plataforma se empaquetan como imágenes OCI/Docker orquestadas mediante Docker Compose / Kubernetes sobre máquinas virtuales de la Nube Privada IaaS, aprovisionadas con Terraform y Ansible.</li>
<li><strong>Persistencia relacional Oracle sin NoSQL obligatorio:</strong> Toda la operación transaccional, auditoría LOPDP y analítica diaria se centraliza en la Base de Datos Oracle de Listas (tablas <code>LST_SOCIOS</code>, <code>LST_CARTERA_ACTIVA</code>, <code>LST_MORA_4M</code> y paquete PL/SQL <code>PKG_CREDITO</code>), evitando consultas directas sobre el Core Bancario. El nodo Cache Server (Redis) se representa con borde punteado como evolución opcional, dado que la cooperativa no maneja bases de datos NoSQL actualmente.</li>
<li><strong>Integración externa segura:</strong> Las consultas hacia el Buró AVAL, Central de Riesgos (SB/SEPS), Registro Civil / Biometría y Listas UAFE / PLA-FT se canalizan exclusivamente a través del ESB mediante túneles VPN cifrados con TLS 1.3.</li>
</ul>
<h2>9.2. Diagrama de Despliegue Físico (Nodos y Nube Privada IaaS)</h2>
<p>La Figura 9.1 ilustra el diagrama UML de despliegue físico del sistema, detallando los dispositivos cliente, los nodos de ejecución en la Nube Privada IaaS, los artefactos desplegados en cada nodo, los sistemas heredados de la cooperativa (Core Bancario App Core y LDAP/Active Directory), la capa de observabilidad y los enlaces seguros hacia servicios externos.</p>
<p><strong>Figura 9.1.</strong> Diagrama UML de Despliegue Físico del Sistema de Evaluación y Scoring Crediticio sobre la Nube Privada IaaS de la Cooperativa Padre Julián Lorente Ltda.</p>
&lt;!-- Reemplazar URL_FIGURA_9_1 por el enlace generado al subir figura-9.1-despliegue-fisico.png a la wiki --&gt;
&lt;img width="2046" alt="figura_9_1_despliegue_fisico_PJL" src="URL_FIGURA_9_1" /&gt;
<p><strong>Tabla 9.1.</strong> Catálogo de Nodos Físicos/Virtuales, Entornos de Ejecución y Artefactos Desplegados</p>

Zona / Red | Nodo / Entorno de Ejecución | Artefactos Desplegados | Responsabilidad Principal
-- | -- | -- | --
Clientes (Intranet / Internet) | Estaciones de Trabajo y Dispositivos Móviles | dist/ Angular SPA (HTML5/TS/CSS); app-socios.apk / .ipa / React PWA | Interfaz operativa (CU-01 a CU-06) para personal interno y autoservicio para socios sin lógica crítica local.
Subred DMZ (Nube Privada IaaS) | Nodo Perimetral NGINX Reverse Proxy / WAF | nginx.conf, certificados TLS 1.3, reglas OWASP WAF, estáticos Angular | Terminación TLS 1.3, balanceo de carga, protección perimetral y entrega del portal SPA.
Subred DMZ (Nube Privada IaaS) | API Manager (WS) + Identity Server (Docker) | gateway-policies.yaml, emisor JWT/SAML2/OAuth2 | Autenticación SSO federada con LDAP/AD, RBAC, rate-limiting y validación obligatoria de consentimiento LOPDP.
Subred Privada Aplicación (Docker) | Backend Principal (Groovy / Spring Boot JVM) | credit-scoring-core.jar (.war), controladores REST, servicios BCE | Reglas crediticias, filtros knock-out, capacidad de pago, cálculo de provisiones y orquestación de Buró AVAL.
Subred Privada Aplicación (Docker) | Motor Scoring ML & Orquestador BPMN (OCI) | scoring-engine:oci, workflow-credito.bpmn (6 etapas) | Scoring predictivo explicable (integrado con Score Buró AVAL) y control de estados de la cadena de valor.
Subred Privada Aplicación (Docker) | ESB / Integración & Message Queue (EAI) | esb-mediador:oci, message-broker:oci | Mediación hacia Core Bancario y servicios externos (AVAL, SB/SEPS, Reg. Civil, UAFE); eventos «DatosConsolidados».
Subred Privada de Datos | Servidor Oracle Database (BD de Listas) | Esquema SCORE_PJL, PKG_CREDITO (PL/SQL), tablas LST_* y vistas V_* | Persistencia relacional principal, auditoría LOPDP y cálculo PD×LGD×EAD aislando al Core Bancario.
Subred Privada de Datos | Core Bancario (App Core) & LDAP/AD | APIs Core Bancario, Directorio Activo corporativo | Registro oficial de socios/desembolsos (vía ESB) y directorio maestro de usuarios internos (LDAPS).
Subred Privada de Datos (Opcional) | Cache Server — Redis (Evolución Futura) | redis-cache:oci (deshabilitado en v1.5) | Componente opcional reservado para caché de alta demanda; la cooperativa no opera bases NoSQL actualmente.
Observabilidad y Analítica | Monitoring APM, Log Storage & Motor BI | Agentes APM, repositorio inmutable de logs LOPDP, vistas BI | Telemetría de nodos JVM/Oracle, trazabilidad normativa de decisiones y reportes ejecutivos de cartera.


<hr>
<p><a href="https://claude.ai/chat/8-vista-de-implementacion">← 8. Vista de Implementación</a> · <a href="https://claude.ai/chat/Home">Inicio</a> · <a href="https://claude.ai/chat/10-vista-de-datos">10. Vista de Datos →</a></p></body></html><!--EndFragment-->
</body>
</html># 9. VISTA DE DESPLIEGUE

## 9.1. Visión General

La Vista de Despliegue (Física) describe la distribución de los artefactos de software definidos en la Vista de Implementación ([[Sección 8](https://claude.ai/chat/8-vista-de-implementacion)](8-vista-de-implementacion)) sobre los nodos físicos, entornos virtualizados y contenedores de la **Nube Privada IaaS** de la Cooperativa de Ahorro y Crédito Padre Julián Lorente Ltda. Esta topología consolida el stack tecnológico oficialmente adaptado con la cooperativa, priorizando el aislamiento de red, el cumplimiento de la Ley Orgánica de Protección de Datos Personales (LOPDP) y la protección operativa del Core Bancario.

* **Segmentación de red en tres zonas:** Subred DMZ (NGINX Reverse Proxy/WAF, API Manager y servicio de identidad), Subred Privada de Aplicación (contenedores Docker para el backend Groovy/JVM, Motor de Scoring ML, Orquestador BPMN, ESB y Message Queue) y Subred Privada de Datos (Oracle Database y sistemas existentes de la cooperativa).
* **Despliegue contenerizado e Infraestructura como Código:** Los servicios de negocio y plataforma se empaquetan como imágenes OCI/Docker orquestadas mediante Docker Compose / Kubernetes sobre máquinas virtuales de la Nube Privada IaaS, aprovisionadas con Terraform y Ansible.
* **Persistencia relacional Oracle sin NoSQL obligatorio:** Toda la operación transaccional, auditoría LOPDP y analítica diaria se centraliza en la Base de Datos Oracle de Listas (tablas `LST_SOCIOS`, `LST_CARTERA_ACTIVA`, `LST_MORA_4M` y paquete PL/SQL `PKG_CREDITO`), evitando consultas directas sobre el Core Bancario. El nodo Cache Server (Redis) se representa con borde punteado como evolución opcional, dado que la cooperativa no maneja bases de datos NoSQL actualmente.
* **Integración externa segura:** Las consultas hacia el Buró AVAL, Central de Riesgos (SB/SEPS), Registro Civil / Biometría y Listas UAFE / PLA-FT se canalizan exclusivamente a través del ESB mediante túneles VPN cifrados con TLS 1.3.

## 9.2. Diagrama de Despliegue Físico (Nodos y Nube Privada IaaS)

La Figura 9.1 ilustra el diagrama UML de despliegue físico del sistema, detallando los dispositivos cliente, los nodos de ejecución en la Nube Privada IaaS, los artefactos desplegados en cada nodo, los sistemas heredados de la cooperativa (Core Bancario App Core y LDAP/Active Directory), la capa de observabilidad y los enlaces seguros hacia servicios externos.

**Figura 9.1.** Diagrama UML de Despliegue Físico del Sistema de Evaluación y Scoring Crediticio sobre la Nube Privada IaaS de la Cooperativa Padre Julián Lorente Ltda.

<!-- Reemplazar URL_FIGURA_9_1 por el enlace generado al subir figura-9.1-despliegue-fisico.png a la wiki -->
<img width="2046" alt="figura_9_1_despliegue_fisico_PJL" src="URL_FIGURA_9_1" />

**Tabla 9.1.** Catálogo de Nodos Físicos/Virtuales, Entornos de Ejecución y Artefactos Desplegados

| Zona / Red | Nodo / Entorno de Ejecución | Artefactos Desplegados | Responsabilidad Principal |
|---|---|---|---|
| **Clientes (Intranet / Internet)** | Estaciones de Trabajo y Dispositivos Móviles | `dist/` Angular SPA (HTML5/TS/CSS); `app-socios.apk` / `.ipa` / React PWA | Interfaz operativa (CU-01 a CU-06) para personal interno y autoservicio para socios sin lógica crítica local. |
| **Subred DMZ (Nube Privada IaaS)** | Nodo Perimetral NGINX Reverse Proxy / WAF | `nginx.conf`, certificados TLS 1.3, reglas OWASP WAF, estáticos Angular | Terminación TLS 1.3, balanceo de carga, protección perimetral y entrega del portal SPA. |
| **Subred DMZ (Nube Privada IaaS)** | API Manager (WS) + Identity Server (Docker) | `gateway-policies.yaml`, emisor JWT/SAML2/OAuth2 | Autenticación SSO federada con LDAP/AD, RBAC, *rate-limiting* y validación obligatoria de consentimiento LOPDP. |
| **Subred Privada Aplicación (Docker)** | Backend Principal (Groovy / Spring Boot JVM) | `credit-scoring-core.jar` (`.war`), controladores REST, servicios BCE | Reglas crediticias, filtros knock-out, capacidad de pago, cálculo de provisiones y orquestación de Buró AVAL. |
| **Subred Privada Aplicación (Docker)** | Motor Scoring ML & Orquestador BPMN (OCI) | `scoring-engine:oci`, `workflow-credito.bpmn` (6 etapas) | Scoring predictivo explicable (integrado con Score Buró AVAL) y control de estados de la cadena de valor. |
| **Subred Privada Aplicación (Docker)** | ESB / Integración & Message Queue (EAI) | `esb-mediador:oci`, `message-broker:oci` | Mediación hacia Core Bancario y servicios externos (AVAL, SB/SEPS, Reg. Civil, UAFE); eventos «DatosConsolidados». |
| **Subred Privada de Datos** | Servidor Oracle Database (BD de Listas) | Esquema `SCORE_PJL`, `PKG_CREDITO` (PL/SQL), tablas `LST_*` y vistas `V_*` | Persistencia relacional principal, auditoría LOPDP y cálculo PD×LGD×EAD aislando al Core Bancario. |
| **Subred Privada de Datos** | Core Bancario (App Core) & LDAP/AD | APIs Core Bancario, Directorio Activo corporativo | Registro oficial de socios/desembolsos (vía ESB) y directorio maestro de usuarios internos (LDAPS). |
| **Subred Privada de Datos (Opcional)** | Cache Server — Redis (Evolución Futura) | `redis-cache:oci` (deshabilitado en v1.5) | Componente opcional reservado para caché de alta demanda; la cooperativa no opera bases NoSQL actualmente. |
| **Observabilidad y Analítica** | Monitoring APM, Log Storage & Motor BI | Agentes APM, repositorio inmutable de logs LOPDP, vistas BI | Telemetría de nodos JVM/Oracle, trazabilidad normativa de decisiones y reportes ejecutivos de cartera. |

## 9.3. Topologías de Despliegue por Canal (Web y Móvil)

Ambos canales de atención —Portal Web interno en **Angular** y App Móvil para socios en **React Native / PWA**— convergen sobre la misma arquitectura física de cuatro niveles en la Nube Privada IaaS. Esto garantiza coherencia en las reglas de negocio, reutilización de los servicios Groovy/JVM y aislamiento estricto de la Base de Datos Oracle y el Core Bancario (Figura 9.2).

**Figura 9.2.** Topologías Físicas de Cuatro Niveles para el Canal Web (Angular SPA) y Canal Móvil (React Native / PWA) sobre la infraestructura de la Cooperativa.

<!-- Reemplazar URL_FIGURA_9_2 por el enlace generado al subir figura-9.2-topologias-web-movil.png a la wiki -->
<img width="2046" alt="figura_9_2_topologias_web_movil_PJL" src="URL_FIGURA_9_2" />

**Tabla 9.2.** Matriz de Comunicación, Protocolos, Puertos y Controles de Seguridad entre Nodos

| Origen | Destino | Protocolo / Puerto | Control de Seguridad y Cumplimiento |
|---|---|---|---|
| **Portal Web (Angular) / App Móvil (RN/PWA)** | NGINX Reverse Proxy / WAF (DMZ) | HTTPS / TLS 1.3 (443) | Cifrado extremo a extremo, reglas OWASP WAF y *Certificate Pinning* en canal móvil. |
| **NGINX / WAF (DMZ)** | API Manager (WS) + Guardrail LOPDP | HTTP/2 interno (8443) | Validación de firma JWT, *throttling* por usuario/dispositivo y verificación de consentimiento LOPDP. |
| **Identity Server (DMZ)** | LDAP / Active Directory Cooperativa | LDAPS / TLS (636) | Federación de credenciales corporativas y asignación de roles RBAC sin exposición a Internet. |
| **API Manager (DMZ)** | Backend Groovy (JVM) & Scoring/BPMN | REST / JSON interno (8080/8443) | Segmentación por firewall de subred; propagación de contexto de usuario y trazabilidad de sesión. |
| **Backend Groovy (JVM)** | Oracle Database (BD de Listas) | JDBC sobre SSL/TLS (1521/2484) | Credenciales rotadas en bóveda segura, mínimo privilegio sobre `PKG_CREDITO` y vistas `V_*`. |
| **ESB / Integración** | Core Bancario (App Core) | REST / SOAP interno (Red Privada) | Aislamiento total del Core frente a Web/Móvil; reintentos controlados mediante Message Queue. |
| **ESB / Integración** | Buró AVAL, SB/SEPS, Reg. Civil, UAFE | VPN Site-to-Site / HTTPS TLS 1.3 | Autenticación mutua (mTLS / API Key), auditoría inmutable en Log Storage por cada consulta externa. |
| **Motor BI / Reporting** | Oracle Database (BD de Listas) | JDBC Solo Lectura (1521/2484) | Acceso exclusivo a vistas analíticas `V_*` y reportes diarios de cartera, mora y provisiones. |


---

[[← 8. Vista de Implementación](https://claude.ai/chat/8-vista-de-implementacion)](8-vista-de-implementacion) · [[Inicio](https://claude.ai/chat/Home)](Home) · [[10. Vista de Datos →](https://claude.ai/chat/10-vista-de-datos)](10-vista-de-datos)