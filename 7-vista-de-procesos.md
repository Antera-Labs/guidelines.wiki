# 7. VISTA DE PROCESOS

## 7.1. Visión General
La Vista de Procesos aborda el comportamiento dinámico en tiempo de ejecución, la concurrencia y la sincronización de tareas asíncronas durante el ciclo de vida del otorgamiento de crédito.

## 7.2. Procesos y Flujos Clave (Diagramas de Secuencia)
```mermaid
sequenceDiagram
    autonumber
    actor Analista as Analista / Socio
    participant Interface as Interface (Streamlit / Flutter / Next)
    participant CoreAPI as Core API (FastAPI)
    participant LOPDP as Guardrail LOPDP
    participant FeatureStore as Redis (Variables Alternativas)
    participant ModelML as Modelo XGBoost (Scoring)
    participant DB as PostgreSQL (Entidad)

    Analista->>Interface: Ingresa datos del solicitante + Consentimiento
    Interface->>CoreAPI: POST /api/v1/scoring/evaluate
    CoreAPI->>LOPDP: Verificar consentimiento y cifrado LOPDP
    LOPDP-->>CoreAPI: Consentimiento Válido
    CoreAPI->>FeatureStore: Obtener variables alternativas (Transacciones locales)
    FeatureStore-->>CoreAPI: Feature Vector (Histórico socioeconómico)
    CoreAPI->>ModelML: Inferencia de Riesgo (Feature Vector + Buró Tradicional)
    ModelML-->>CoreAPI: Score (0-1000) + Dictamen (Aprobado/Rechazado/Verificación) + Límite
    CoreAPI->>DB: Registrar Solicitud, Dictamen y Log de Auditoría
    CoreAPI-->>Interface: Respuesta JSON (Score + Dictamen + Explicabilidad)
    Interface-->>Analista: Muestra resultado en pantalla
```


---

[← 6. Vista Lógica](6-vista-logica) · [Inicio](Home) · [8. Vista de Implementación →](8-vista-de-implementacion)
