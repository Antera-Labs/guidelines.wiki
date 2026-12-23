# 3. OBJETIVOS Y RESTRICCIONES ARQUITECTÓNICAS

> **Ver también:** [Fuentes financieras (sección 4.6)](4-vista-de-casos-de-uso#46-fuentes-y-trazabilidad-financiera) · [ADR 0007: soporte de Spring (tabla 5.1)](5-decisiones-arquitectonicas#tabla-5-1) · [Kubernetes (sección 9.4)](9-vista-de-despliegue#94-topología-de-despliegue-en-kubernetes-clúster-prototipo--uat) · [Protección de datos personales (sección 12.4)](12-seguridad#124-protección-de-datos-personales)

| Atributo de Calidad | Meta Arquitectónica (ASR) | Mecanismo / Táctica de Diseño |
| :--- | :--- | :--- |
| **Eficiencia en Tiempo** | Inferencia de scoring predictivo en \< 300 ms. | Motor híbrido en `core-api` (KISS GLM v15) y microservicio `scoring-ml` (FastAPI/XGBoost/TF-IDF) leyendo `tb_feature_vector_local` y vistas `V_*` en Oracle. |
| **Reducción de Tiempo** | Reducir tiempo de colocación de crédito en un 40%. | Dictamen automático y veredicto maestro en tiempo real para el 80% de solicitudes viables (incluyendo [Nanocrédito Digital v2](4-vista-de-casos-de-uso#44-producto-especial-nanocrédito-digital-v2-producto-25)). |
| **Seguridad / LOPDP** | Cumplimiento estricto de la LOPDP Ecuador. | Verificación obligatoria de consentimiento informado persistido en Oracle (`tb_consentimiento_lopdp`), autenticación JWT RS256, BCrypt y bitácora de auditoría. |
| **Disponibilidad** | Disponibilidad del 99.9% en operación. | Orquestación en Kubernetes mediante Deployments con múltiples réplicas, liveness/readiness probes, self-healing, rolling updates sin caída, Ingress NGINX y fallback de `scoring-ml` hacia KISS GLM v15. |
| **Mantenibilidad** | Modificación y reentrenamiento del modelo ML sin alterar APIs. | Modelo XGBoost (candidato, sin aprobar para producción: [Sección 4.5](4-vista-de-casos-de-uso#45-gobierno-de-modelos-predictivos)) versionado e independiente en `scoring-ml` consumido por contrato REST (`openapi-v1.yaml`) sin acoplar `core-api` ni los clientes. |
| **Portabilidad** | Ejecución idéntica en desarrollo, UAT y producción. | Imágenes Docker inmutables (multi-stage) desplegadas declarativamente mediante manifiestos YAML de Kubernetes (entornos UAT/IaaS) y Docker Compose en desarrollo local. |

Las metas de esta tabla son las mismas de la versión 2.1.0. La [Sección 11.3](11-calidad#113-estrategia-de-verificación-y-conformidad) define cómo se mide cada una.

- **Restricción de seguridad de la plataforma:** la línea de Spring Framework en uso debe tener soporte público de seguridad. Una vulnerabilidad crítica o alta con corrección disponible bloquea la publicación, sin listas de exclusión.
- **Restricción de parámetros financieros:** en producción el sistema solo usa valores aprobados por la cooperativa. Si falta uno obligatorio, no hay aprobación automática: el caso pasa a verificación.

---

[← 2. Representación Arquitectónica](2-representacion-arquitectonica) · [Inicio](Home) · [4. Vista de Casos de Uso →](4-vista-de-casos-de-uso)
