<html><head></head><body><h1>Documento de Arquitectura de Software (SAD)</h1>
<p><strong>Proyecto</strong>: Sistema de Scoring de Crédito Basado en Analítica Predictiva y Variables Alternativas<br>
<strong>Cliente / Empresa</strong>: Cooperativa de Ahorro y Crédito Padre Julián Lorente<br>
<strong>Docente Responsable</strong>: Armando Augusto Cabrera Silva<br>
<strong>Marco de Trabajo</strong>: Aprendizaje Basado en Retos (CBL) - Proyecto Bimestral Ascendere<br>
<strong>Estándar de Documentación</strong>: ISO/IEC/IEEE 42010:2022 | Modelo 4+1 Vistas de Philippe Kruchten<br>
<strong>Organización / Repositorio</strong>: Antera Labs / UTPL (<code>Antera Labs / Proyecto-Ascendere</code>)<br>
<strong>Versión</strong>: 1.1.0 (Oficial)<br>
<strong>Estado</strong>: Aprobado para Desarrollo y Prototipado UAT</p>
<hr>
<h2>Control y Metadatos del Documento</h2>
<h3>Aprobador(es) del Documento:</h3>

Nombre del Aprobador | Rol
-- | --
Armando Augusto Cabrera Silva | Docente Responsable & Evaluador del Reto (UTPL)
Andrés | Arquitecto de Software Principal & Líder Técnico (Antera Labs)


<hr>
<p><a href="https://claude.ai/chat/1-Introduccion">1. Introducción →</a></p></body></html># Documento de Arquitectura de Software (SAD)

**Proyecto**: Sistema de Scoring de Crédito Basado en Analítica Predictiva y Variables Alternativas  
**Cliente / Empresa**: Cooperativa de Ahorro y Crédito Padre Julián Lorente  
**Docente Responsable**: Armando Augusto Cabrera Silva  
**Marco de Trabajo**: Aprendizaje Basado en Retos (CBL) - Proyecto Bimestral Ascendere  
**Estándar de Documentación**: ISO/IEC/IEEE 42010:2022 | Modelo 4+1 Vistas de Philippe Kruchten  
**Organización / Repositorio**: Antera Labs / UTPL (`Antera Labs / Proyecto-Ascendere`)  
**Versión**: 1.1.0 (Oficial)  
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

---

## Contenido de la wiki

| Sección | Contenido | Diagramas |
| :--- | :--- | :--- |
| [[1. Introducción](https://claude.ai/chat/1-Introduccion)](1-Introduccion) | Propósito, alcance y referencias | — |
| [[2. Representación Arquitectónica](https://claude.ai/chat/2-Representacion-Arquitectonica)](2-Representacion-Arquitectonica) | Capas y patrón Borde-Control-Entidad | — |
| [[3. Objetivos y Restricciones](https://claude.ai/chat/3-Objetivos-y-Restricciones)](3-Objetivos-y-Restricciones) | Atributos de calidad y tácticas | — |
| [[4. Vista de Casos de Uso](https://claude.ai/chat/4-Vista-de-Casos-de-Uso)](4-Vista-de-Casos-de-Uso) | Flujo de valor y casos CU-01 a CU-06 | ARCH-01, CU-01 a CU-06 |
| [[6. Vista Lógica](https://claude.ai/chat/6-Vista-Logica)](6-Vista-Logica) | Modelo de dominio y diccionario de clases | DC-00 a DC-06 |
| [[7. Vista de Procesos](https://claude.ai/chat/7-Vista-de-Procesos)](7-Vista-de-Procesos) | Flujo de evaluación en tiempo de ejecución | Diagrama de secuencia |
| [[8. Vista de Implementación](https://claude.ai/chat/8-Vista-de-Implementacion)](8-Vista-de-Implementacion) | Componentes y estructura del repositorio | — |
| [[9. Vista de Despliegue](https://claude.ai/chat/9-Vista-de-Despliegue)](9-Vista-de-Despliegue) | Topologías web y móvil | — |
| [[10. Vista de Datos](https://claude.ai/chat/10-Vista-de-Datos)](10-Vista-de-Datos) | Persistencia y diccionarios de datos | — |
| [[11. Calidad](https://claude.ai/chat/11-Calidad)](11-Calidad) | ISO/IEC 25010 y principios CNCF | — |
| [[12. Seguridad](https://claude.ai/chat/12-Seguridad)](12-Seguridad) | OWASP Web y Mobile | — |
| [[13. Información de Contacto](https://claude.ai/chat/13-Informacion-de-Contacto)](13-Informacion-de-Contacto) | Equipo y responsables | — |


---

[[1. Introducción →](https://claude.ai/chat/1-Introduccion)](1-Introduccion)