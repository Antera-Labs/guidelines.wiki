# 5. DECISIONES ARQUITECTÓNICAS (ADR)

> **Ver también:** [ADR completos en GitHub](https://github.com/Antera-Labs/guidelines/tree/staging/dev/pjl-credito/docs/adr) · [Socios sin historial (sección 4.7)](4-vista-de-casos-de-uso#47-variables-alternativas-y-socios-sin-historial-en-el-buró) · [Concurrencia y control del flujo (sección 7.3)](7-vista-de-procesos#73-concurrencia-sincronización-y-control-del-flujo) · [Kubernetes (sección 9.4)](9-vista-de-despliegue#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat)

La versión 2.1.0 pasa de la [Sección 4](4-vista-de-casos-de-uso) a la [6](6-vista-logica). Esta versión usa el número libre para reunir las decisiones de arquitectura. El texto completo de cada una, con su contexto, sus alternativas y su reversión, está en `dev/pjl-credito/docs/adr`.

<a id="tabla-5-1"></a>

**Tabla 5.1.** Registro de decisiones de arquitectura.

| ADR | Decisión | Motivo y consecuencia | Estado |
| :--- | :--- | :--- | :--- |
| **0001** | Oracle 23, esquema `SCORE_PJL`, como única base transaccional. | Claves IDENTITY, sin PostgreSQL ni NoSQL. Los cambios van por migraciones con reversión y validación. | Aceptada |
| **0002** | PD maestra 60/40 con ambas fuentes y ningún LLM en la decisión. | Se aplica también al Nanocrédito. El RAG (TF-IDF) solo explica. | Aceptada |
| **0003** | Consolidación en paralelo y evaluación por evento, después del commit. | CU-03 y CU-4.1 no tienen endpoint público. Si `core-api` cae, el programador retoma la solicitud. | Aceptada |
| **0004** | Integraciones por adaptador; simuladores solo en desarrollo y UAT. | En producción la aplicación no arranca con simuladores. | Aceptada |
| **0005** | Redis opcional y deshabilitado. | Ningún componente depende de él. | Aceptada |
| **0006** | Kubernetes y programador con candado en Oracle. | Con varias réplicas, cada tarea diaria la ejecuta una sola. | Aceptada |
| **0007** | `core-api` en Spring Boot 4.1.3 y Groovy 5, en lugar de 3.5 y 4. | Cierra CVE-2026-47884 y CVE-2026-47890, que no tienen corrección pública en la línea 3.5. | Aceptada técnicamente. Pendiente de aprobación arquitectónica |
| **0008** | Sin historial, solo se deriva si se superan los filtros. | No se imputa un score. En KISS la PD maestra es la PD interna. En el Nanocrédito queda no determinada. Sustituye un valor supuesto de 600 que permitía decidir sin una persona. | Aceptada técnicamente. Pendiente de ratificación de Riesgos |

Sobre el ADR 0007: si se rechaza, `core-api` vuelve a Spring Boot 3.5 y quedan abiertas las dos vulnerabilidades críticas, porque su corrección en esa línea solo existe con soporte comercial. La migración no cambió ningún endpoint ni regla de negocio.

---

[← 4. Vista de Casos de Uso](4-vista-de-casos-de-uso) · [Inicio](Home) · [6. Vista Lógica →](6-vista-logica)
