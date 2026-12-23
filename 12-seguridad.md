# 12. SEGURIDAD

**En esta página**

- [12.1. Visión General](#121-visión-general)
- [12.2. Seguridad de Aplicaciones Web OWASP (OWASP Top 10 Web 2021)](#122-seguridad-de-aplicaciones-web-owasp-owasp-top-10-web-2021)
- [12.3. Seguridad de Aplicaciones Móviles OWASP (OWASP Mobile Top 10 2024)](#123-seguridad-de-aplicaciones-móviles-owasp-owasp-mobile-top-10-2024)
- [12.4. Protección de Datos Personales](#124-protección-de-datos-personales)

## 12.1. Visión General

> **Ver también:** [Despliegue físico (figura 9.1)](9-vista-de-despliegue#figura-9-1) · [Despliegue en Kubernetes (sección 9.4)](9-vista-de-despliegue#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat) · [Entregas pendientes de la cooperativa (tabla 9.3)](9-vista-de-despliegue#tabla-9-3) · [Qué significa cada estado (sección 2)](2-representacion-arquitectonica#estados)

La arquitectura aplica principios de Seguridad por Diseño (Security by Design) distinguiendo claramente los controles implementados actualmente en el sistema (JWT RS256, hashing BCrypt, consultas SQL parametrizadas en Oracle, cabeceras CSP en NGINX, auditoría LOPDP en base de datos y controles de clúster Kubernetes: NetworkPolicies, Kubernetes Secrets y contenedores non-root) de los controles previstos para el despliegue productivo en la Nube Privada IaaS (marcados como [Objetivo]).

En producción, la aplicación no arranca con simuladores y bloquea la aprobación automática si falta un parámetro oficial. La [Figura 12.1](#figura-12-1) muestra los controles en cada tramo.

<a id="figura-12-1"></a>

**Figura 12.1.** Seguridad e integraciones: controles por tramo y estado de cada uno.

![Figura 12.1. Seguridad e integraciones: controles por tramo y estado de cada uno.](img/fig-12.1-seguridad-integraciones.png)

## 12.2. Seguridad de Aplicaciones Web OWASP (OWASP Top 10 Web 2021)

> **Ver también:** [Pruebas de seguridad (tabla 11.2)](11-calidad#tabla-11-2) · [Conexiones entre nodos (tabla 9.2)](9-vista-de-despliegue#tabla-9-2)

| Riesgo OWASP Web | Descripción del Riesgo | Medida de Mitigación en la Arquitectura |
| :--- | :--- | :--- |
| **A01: Broken Access Control** | Accesos no autorizados a datos o trámites de otros socios. | **[Implementado]** Autenticación JWT RS256, validación RBAC en `core-api` y Guards en Web Trx/App Socio y aislamiento de red entre Pods con NetworkPolicies en Kubernetes. La App del Socio filtra cada consulta por el socio del token.<br>**[Preparado]** Validación OIDC.<br>**[Objetivo]** Federación SSO con LDAP/AD corporativo. |
| **A02: Cryptographic Failures** | Exposición de contraseñas o datos sensibles en tránsito o reposo. | **[Implementado]** Contraseñas protegidas con BCrypt y firma asimétrica JWT RS256 y gestión de credenciales mediante Kubernetes Secrets (sin secretos en imágenes). TLS 1.3 en el Ingress, con certificado de prueba.<br>**[Preparado]** Procedimiento de TDE y conexión JDBC sobre TLS, probados en bases desechables.<br>**[Objetivo]** Certificado institucional, TLS entre todos los nodos y TDE AES-256 activo en Oracle. |
| **A03: Injection (SQL / XSS)** | Inyección de código SQL o scripts maliciosos en cliente. | **[Implementado]** Consultas SQL estrictamente parametrizadas (JDBC/Oracle), validación de DTOs y cabeceras CSP (Content Security Policy) en NGINX.<br>**[Preparado]** WAF ModSecurity con reglas OWASP CRS.<br>**[Objetivo]** WAF perimetral institucional. |
| **A05 / A09: Misconfiguration & Logging** | Configuraciones inseguras o falta de trazabilidad normativa. | **[Implementado]** Auditoría de accesos y consentimientos en Oracle (`tb_consentimiento_lopdp`) y análisis SAST en CI (CodeQL, CodeNarc, SpotBugs, flujo `sonarqube.yml`, Trivy) junto con ejecución de contenedores en modo non-root dentro del clúster Kubernetes. Bitácora de auditoría de solo inserción.<br>**[Preparado]** Recolección central de logs.<br>**[Objetivo]** Almacén inmutable con retención legal y SonarQube corporativo. |

## 12.3. Seguridad de Aplicaciones Móviles OWASP (OWASP Mobile Top 10 2024)

> **Ver también:** [Topologías web y móvil (figura 9.2)](9-vista-de-despliegue#figura-9-2)

| Riesgo OWASP Mobile | Descripción del Riesgo | Medida de Mitigación en la Arquitectura |
| :--- | :--- | :--- |
| **M01: Improper Credential Usage** | Almacenamiento inseguro de tokens de sesión en dispositivos. | **[Implementado]** Tokens JWT RS256 de vida corta y sin persistencia de credenciales en App del Socio (React PWA).<br>**[Preparado]** Keychain y Keystore en el código de la app React Native.<br>**[Objetivo]** App compilada, firmada y publicada. |
| **M02: Insecure Communication** | Intercepción de tráfico de red móvil. | **[Implementado]** Consumo exclusivo sobre HTTPS detrás de NGINX Reverse Proxy y cabeceras CSP.<br>**[Preparado]** TLS 1.3 y Certificate Pinning en el código de la app nativa.<br>**[Objetivo]** Huellas del certificado institucional. |
| **M04: Insecure Authentication** | Autenticación débil o suplantación de identidad. | **[Implementado]** Autenticación con BCrypt + JWT RS256 y validación de identidad contra Registro Civil (sin biometría).<br>**[Preparado]** Exigencia de MFA en la validación OIDC.<br>**[Objetivo]** MFA / OTP institucional integrado con Identity Server. |

## 12.4. Protección de Datos Personales

> **Ver también:** [Consentimiento en CU-01](4-vista-de-casos-de-uso#cu-01-solicitud-y-captación) · [Variables que usa cada motor (tabla 10.2)](10-vista-de-datos#tabla-10-2) · [Tabla de auditoría (tabla 10.1)](10-vista-de-datos#tabla-10-1) · [Gobierno de modelos (sección 4.5)](4-vista-de-casos-de-uso#45-gobierno-de-modelos-predictivos)

La LOPDP obliga a tratar solo los datos necesarios, con una base legal y con trazabilidad. La [Tabla 12.1](#tabla-12-1) resume los controles y lo que falta.

<a id="tabla-12-1"></a>

**Tabla 12.1.** Controles de protección de datos.

| Principio | Control en el sistema | Estado |
| :--- | :--- | :--- |
| **Consentimiento** | Sin consentimiento vigente, la solicitud responde 403. Se guarda el tipo, la versión del texto, la vigencia y la huella de la firma. El socio puede revocarlo desde la app. | Implementado. El texto legal lo aprueba la cooperativa |
| **Minimización** | `scoring-ml` recibe variables financieras, edad, estado civil y provincia; nunca nombres, cédula ni contactos. El GLM v15 usa edad y estado civil, y el Nanocrédito, también sexo y cargas familiares. | Identificadores: Implementado. Variables sensibles: pendiente de ratificación de Riesgos y Legal |
| **Confidencialidad** | Roles por endpoint y filtro por socio. Los identificadores se enmascaran en los registros de integración. Claves en BCrypt. | Implementado. Cifrado en reposo (TDE): Objetivo |
| **Integridad y trazabilidad** | Auditoría de solo inserción y huella SHA-256 de cada documento. | Implementado. Almacén inmutable: Objetivo |
| **Datos para modelos** | La cartera histórica se procesa en local, sin identificadores y sin guardarla en Git ni en las imágenes. Los informes solo llevan cifras agregadas. | Implementado |
| **Decisión automatizada** | Cada dictamen guarda sus factores y su explicación, y los casos dudosos los resuelve el comité. | Implementado. Canal de impugnación: lo define la cooperativa |
| **Conservación y derechos del titular** | El socio consulta sus solicitudes y consentimientos. El plazo de conservación y el trámite de eliminación no están definidos. | Pendiente de la cooperativa |

---

[← 11. Calidad](11-calidad) · [Inicio](Home) · [13. Información de Contacto →](13-informacion-de-contacto)
