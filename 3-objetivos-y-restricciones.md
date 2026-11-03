<html><head></head><body><h1>3. OBJETIVOS Y RESTRICCIONES ARQUITECTÓNICAS</h1>

Atributo de Calidad | Meta Arquitectónica (ASR) | Mecanismo / Táctica de Diseño
-- | -- | --
Eficiencia en Tiempo | Inferencia de scoring predictivo en < 300 ms. | Lectura de variables desde Redis Feature Store y ejecución asíncrona en FastAPI.
Reducción de Tiempo | Reducir tiempo de colocación de crédito en un 40%. | Dictamen automático en tiempo real para el 80% de solicitudes viables.
Seguridad / LOPDP | Cumplimiento estricto de la LOPDP Ecuador. | Guardrail Agents que verifican el consentimiento informado previo a la consulta.
Disponibilidad | Disponibilidad del 99.9% en operación. | Despliegue de contenedores Docker con balanceo NGINX y reinicio automático.
Mantenibilidad | Modificación del modelo ML sin alterar APIs. | Desacoplamiento del motor predictivo mediante protocolo abierto MCP.
Portabilidad | Ejecución idéntica en desarrollo y producción. | Contenedores Docker inmutables y scripts declarativos de Terraform.


<hr>
<p><a href="https://claude.ai/chat/2-Representacion-Arquitectonica">← 2. Representación Arquitectónica</a> · <a href="https://claude.ai/chat/Home">Inicio</a> · <a href="https://claude.ai/chat/4-Vista-de-Casos-de-Uso">4. Vista de Casos de Uso →</a></p></body></html># 3. OBJETIVOS Y RESTRICCIONES ARQUITECTÓNICAS
| **Atributo de Calidad** | **Meta Arquitectónica (ASR)** | **Mecanismo / Táctica de Diseño** |
| :--- | :--- | :--- |
| Eficiencia en Tiempo | Inferencia de scoring predictivo en < 300 ms. | Lectura de variables desde Redis Feature Store y ejecución asíncrona en FastAPI. |
| Reducción de Tiempo | Reducir tiempo de colocación de crédito en un 40%. | Dictamen automático en tiempo real para el 80% de solicitudes viables. |
| Seguridad / LOPDP | Cumplimiento estricto de la LOPDP Ecuador. | Guardrail Agents que verifican el consentimiento informado previo a la consulta. |
| Disponibilidad | Disponibilidad del 99.9% en operación. | Despliegue de contenedores Docker con balanceo NGINX y reinicio automático. |
| Mantenibilidad | Modificación del modelo ML sin alterar APIs. | Desacoplamiento del motor predictivo mediante protocolo abierto MCP. |
| Portabilidad | Ejecución idéntica en desarrollo y producción. | Contenedores Docker inmutables y scripts declarativos de Terraform. |


---

[[← 2. Representación Arquitectónica](https://claude.ai/chat/2-Representacion-Arquitectonica)](2-Representacion-Arquitectonica) · [[Inicio](https://claude.ai/chat/Home)](Home) · [[4. Vista de Casos de Uso →](https://claude.ai/chat/4-Vista-de-Casos-de-Uso)](4-Vista-de-Casos-de-Uso)