<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documento de Arquitectura de Software (SAD)<h1>
<p><strong>Proyecto</strong>: Sistema de Scoring de Crédito Basado en Analítica Predictiva y Variables Alternativas<br>
<strong>Cliente / Empresa</strong>: Cooperativa de Ahorro y Crédito Padre Julián Lorente<br>
<strong>Docente Responsable</strong>: Armando Augusto Cabrera Silva<br>
<strong>Marco de Trabajo</strong>: Aprendizaje Basado en Retos (CBL) - Proyecto Bimestral Ascendere<br>
<strong>Estándar de Documentación</strong>: ISO/IEC/IEEE 42010:2022 | Modelo 4+1 Vistas de Philippe Kruchten<br>
<strong>Organización / Repositorio</strong>: Antera Labs / UTPL (<code>Antera Labs / Proyecto-Ascendere</code>)<br>
<strong>Versión</strong>: 1.5.0 (Oficial)<br>
<strong>Estado</strong>: Aprobado para Desarrollo y Prototipado UAT</p>
<hr>
<h2>Control y Metadatos del Documento</h2>
<h3>Aprobador(es) del Documento:</h3>

Nombre del Aprobador | Rol
-- | --
Armando Augusto Cabrera Silva | Docente Responsable & Evaluador del Reto (UTPL)
Andrés | Arquitecto de Software Principal & Líder Técnico (Antera Labs)


<hr>
<p><a href="https://claude.ai/chat/1-introduccion">1. Introducción →</a></p></body></html><!--EndFragment-->
</body>
</html><h1>Documento de Arquitectura de Software (SAD)</h1>

**Proyecto**: Sistema de Scoring de Crédito Basado en Analítica Predictiva y Variables Alternativas  
**Cliente / Empresa**: Cooperativa de Ahorro y Crédito Padre Julián Lorente  
**Docente Responsable**: Armando Augusto Cabrera Silva  
**Marco de Trabajo**: Aprendizaje Basado en Retos (CBL) - Proyecto Bimestral Ascendere  
**Estándar de Documentación**: ISO/IEC/IEEE 42010:2022 | Modelo 4+1 Vistas de Philippe Kruchten  
**Organización / Repositorio**: Antera Labs / UTPL (`Antera Labs / Proyecto-Ascendere`)  
**Versión**: 1.5.0 (Oficial)  
**Estado**: Aprobado para Desarrollo y Prototipado UAT  

---

## Control y Metadatos del Documento

### Aprobador(es) del Documento:
| **Nombre del Aprobador** | **Rol** |
| :--- | :--- |
| Armando Augusto Cabrera Silva | Docente Responsable & Evaluador del Reto (UTPL) |
| Andrés | Arquitecto de Software Principal & Líder Técnico (Antera Labs) |

### Revisores del Documento:
| **Nombre del Revisor** | **Rol** |
| :--- | :--- |
| Andrés | Arquitecto de Software & Gobernanza Cloud |
| Anthony | Desarrollador BackEnd Lead & Malla Agéntica MCP |
| Martín | Administrador de Base de Datos Lead (DBA & Feature Store) |
| Alberto | Oficial de Seguridad & DevSecOps Lead (LOPDP Guardrails) |
| Josué | Desarrollador FrontEnd Lead (Next.js, Flutter, Streamlit) |
| Ronald | Diseñador UX/UI Lead (Figma & Sistema de Diseño) |

### Resumen de Cambios:
| **Versión** | **Fecha** | **Creado por** | **Descripción Corta de los Cambios** |
| :--- | :--- | :--- | :--- |
| 0.1 | 12/10/2026 | Andrés | Borrador inicial del DAS bajo modelo 4+1 vistas. |
| 0.5 | 15/10/2026 | Equipo Antera | Separación de arquetipos de infraestructura Web y Móvil. |
| 1.0.0 | 19/10/2026 | Andrés | Versión oficial adaptada a la Plantilla SAD ISO/IEC/IEEE 42010. |
| 1.1.0 | 02/11/2026 | Anthony | Actualización de la Vista de Casos de Uso (CU-01 a CU-06, mapa de capacidades ArchiMate) y de la Vista Lógica (diagramas de clases DC-00 a DC-06 y diccionario de clases). |
| 1.2.0 | 25/11/2026 | Ronald | Actualización de la vista de implementación y diagrama de componentes de desarrollo e interpretación (Arquitectura EAI). |
| 1.3.0 | 25/11/2026 | Josué | Actualización de la Vista de Casos de Uso (CU-01 a CU-06) según el modelo ArchiMate v4 (Consulta AVAL), los diagramas de casos de uso corregidos V2 y la Especificación de Casos de Uso v4.0.0: el Score se obtiene del Buró AVAL (se elimina el scoring con LLM y RAG), CU-04 pasa al Asesor de Negocios y CU-05 y CU-06 se reestructuran en tres subcasos alineados a las subfases del modelo. |
| 1.4.0 | 25/11/2026 | Alberto | Actualización de la Vista de Procesos (sección 7) según el Diagrama de Secuencia v2: siete diagramas SD-00 a SD-06 trazados a CU-01...CU-06 y DC-01...DC-06, con tabla de trazabilidad, fragmentos de concurrencia y control (alt, opt, par, loop, break) y endpoints de la CoreAPI. Reemplaza el diagrama único de evaluación con XGBoost. |
| 1.5.0 | 01/12/2026 | Andrés | Actualización integral de la Vista de Despliegue Física (Sección 9) alineada a la Nube Privada IaaS y stack adaptado de la cooperativa (Angular SPA, React Native/PWA, NGINX/WAF, API Manager + LOPDP, Groovy/JVM, Oracle BD de Listas, Core Bancario App Core, Buró AVAL y Redis opcional). |

---

## Contenido de la wiki

| Sección | Contenido | Diagramas |
| :--- | :--- | :--- |
| [[1. Introducción](https://claude.ai/chat/1-introduccion)](1-introduccion) | Propósito, alcance y referencias | — |
| [[2. Representación Arquitectónica](https://claude.ai/chat/2-representacion-arquitectonica)](2-representacion-arquitectonica) | System-Monorepo de 7 capas y patrón Borde-Control-Entidad | — |
| [[3. Objetivos y Restricciones](https://claude.ai/chat/3-objetivos-y-restricciones)](3-objetivos-y-restricciones) | Atributos de calidad y tácticas | — |
| [[4. Vista de Casos de Uso](https://claude.ai/chat/4-vista-de-casos-de-uso)](4-vista-de-casos-de-uso) | Flujo de valor y casos CU-01 a CU-06 | ARCH-01, CU-01 a CU-06 |
| [[6. Vista Lógica](https://claude.ai/chat/6-vista-logica)](6-vista-logica) | Modelo de dominio y diccionario de clases | DC-00 a DC-06 |
| [[7. Vista de Procesos](https://claude.ai/chat/7-vista-de-procesos)](7-vista-de-procesos) | Comportamiento en tiempo de ejecución, concurrencia y endpoints de la CoreAPI | SD-00 a SD-06 |
| [[8. Vista de Implementación](https://claude.ai/chat/8-vista-de-implementacion)](8-vista-de-implementacion) | System-Monorepo, componentes EAI y trazabilidad 4+1 | Figura 8.1 |
| [[9. Vista de Despliegue](https://claude.ai/chat/9-vista-de-despliegue)](9-vista-de-despliegue) | Nodos en la Nube Privada IaaS, topologías web y móvil y matriz de comunicación | Figuras 9.1 y 9.2 |
| [[10. Vista de Datos](https://claude.ai/chat/10-vista-de-datos)](10-vista-de-datos) | Persistencia y diccionarios de datos | — |
| [[11. Calidad](https://claude.ai/chat/11-calidad)](11-calidad) | ISO/IEC 25010 y principios CNCF | — |
| [[12. Seguridad](https://claude.ai/chat/12-seguridad)](12-seguridad) | OWASP Web y Mobile | — |
| [[13. Información de Contacto](https://claude.ai/chat/13-informacion-de-contacto)](13-informacion-de-contacto) | Equipo y responsables | — |

---

[[1. Introducción →](https://claude.ai/chat/1-introduccion)](1-introduccion)