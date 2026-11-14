Especificación de Requerimientos de Software (SRS) — OrigenTours
> **Proyecto:** Asistente GenAI para análisis de solicitudes de cotización de viajes personalizados  
> **Alcance:** MVP / actividad A02 y decisión D1  
> **Versión documental:** 1.0 · **Fecha:** 2026-11-13  
> **Estado:** Especificación y planificación; implementación no verificada  
> **Fuente:** Documento de especificación, historias de usuario y tickets suministrado para esta entrega.
Navegación
1. Resumen y alcance
2. Especificación de requerimientos
3. Historias de usuario
4. Detalle de HU-01 y aceptación
5. Tickets técnicos
6. Matriz de trazabilidad
7. Plan de pruebas
8. Evidencia de uso de GenAI
9. Control de calidad y pendientes
Anexo: contenido original suministrado
1. Resumen y alcance
El MVP automatiza la revisión inicial de solicitudes de cotización (A02): captura manual de texto, interpretación mediante LLM o proveedor mock, validación contra el contrato JSON A02, decisión determinista D1 y generación de preguntas de aclaración con supervisión humana. No incluye integración real con correo, WhatsApp o CRM, ni actividades A03–A15, ni datos personales reales.
Resultado esperado: solicitud identificada, análisis estructurado validado, faltantes detectados y siguiente paso A03 o A05 propuesto. El asesor conserva la decisión operativa final.
Flujo funcional
```mermaid
flowchart TD
    A[Asesor registra solicitud] --> B[Validación de entrada]
    B --> C[Asignar ID y estado RECIBIDA]
    C --> D[Proveedor LLM o mock]
    D --> E{JSON A02 válido?}
    E -->|No| F[Reintentar una vez con errores]
    F --> G{JSON válido?}
    E -->|Sí| H[Calcular faltantes y D1]
    G -->|Sí| H
    G -->|No| X[Registrar fallo de análisis]
    H --> I{Información suficiente?}
    I -->|No| J[A03: preguntas adicionales]
    I -->|Sí| K[A05: consolidar requerimientos]
    J --> L[Revisión del asesor]
    K --> L
```
2. Especificación de requerimientos
Las tablas oficiales de RF-01 a RF-12, RNF-01 a RNF-08, RN-01 a RN-06, actores, definiciones y rutas API están reproducidas íntegramente en el anexo. Esta sección ofrece un índice operativo.
Grupo	Identificadores	Total	Evidencia de verificación esperada
Funcionales	RF-01–RF-12	12	Pruebas API, UI e integración
No funcionales	RNF-01–RNF-08	8	Métricas, revisión de seguridad y pruebas automatizadas
Negocio	RN-01–RN-06	6	Pruebas unitarias de reglas y versionamiento
Contrato externo: JSON A02 v1.1, referido en la fuente como Anexo B. El esquema completo no fue suministrado; debe adjuntarse o enlazarse antes de afirmar conformidad del contrato.
3. Historias de usuario
ID	Historia resumida	Prioridad	Puntos
HU-01	Registrar solicitud y recibir análisis estructurado	Alta	8
HU-02	Visualizar faltantes y preguntas sugeridas	Alta	3
HU-03	Corregir campos de baja confianza	Alta	5
HU-04	Aprobar traspaso o marcar aclaración	Media	2
HU-05	Reanalizar y comparar modelos	Media	5
HU-06	Consultar métricas de exactitud, latencia y costo	Media	5
HU-07	Enviar solicitud por formulario web	Baja	3
HU-08	Iniciar sesión como asesor	Baja	3
Total estimado: 34 puntos de historia. Las narrativas originales se preservan en el anexo. HU-07 se interpreta como formulario del MVP sin integración real con canales externos.
4. Detalle de HU-01 y aceptación
Como asesor de atención, quiero registrar una solicitud recibida por cualquier canal y obtener automáticamente su análisis estructurado, para reducir el tiempo de revisión y saber si la información es suficiente.
Prioridad: Alta · Estimación: 8 puntos · Dependencias: JSON A02 v1.1 y proveedor LLM o mock.
Criterios de aceptación — Gherkin
```gherkin
Característica: Registro y análisis de solicitudes A02

  Escenario: Solicitud completa
    Dado que una solicitud contiene destino, ciudad de salida, fecha de inicio, duración, viajeros y presupuesto por persona
    Cuando el asesor registra la solicitud por WHATSAPP
    Entonces la API responde 201 con un JSON A02 válido
    Y informacion_suficiente es true
    Y siguiente_paso es "A05_CONSOLIDAR_REQUERIMIENTOS"

  Escenario: Solicitud incompleta
    Dado que una solicitud no contiene presupuesto por persona ni ciudad de salida
    Cuando el asesor registra la solicitud
    Entonces campos_faltantes incluye "presupuesto_por_persona_cop" y "ciudad_de_salida"
    Y se generan preguntas únicamente para los campos faltantes
    Y siguiente_paso es "A03_PREGUNTAS_ADICIONALES"

  Escenario: Entrada inválida
    Dado que el texto tiene menos de 15 caracteres o el canal no está permitido
    Cuando el asesor envía la solicitud
    Entonces la API responde 400 con el detalle de errores

  Escenario: Baja confianza
    Dado que el análisis tiene confianza inferior a 0.8
    Cuando se calcula la revisión requerida
    Entonces requiere_revision_humana es true

  Escenario: Trazabilidad
    Dado que un análisis termina correctamente
    Entonces se registran modelo, latencia_ms, tokens, costo_usd y esquema_valido
```
Definición de terminado: código revisado en repositorio, pruebas automatizadas aprobadas, endpoint documentado, JSON validado contra el esquema y demostración funcional en la consola. Estos son criterios pendientes de verificación, no resultados certificados.
5. Tickets técnicos
Ticket	Entregable	Prioridad	Horas	Dependencias principales
OT-101	POST /api/solicitudes	Alta	10	OT-102, OT-103, OT-104
OT-102	Esquema y validador A02	Alta	4	Contrato JSON A02
OT-103	Proveedores LLM intercambiables	Alta	8	Configuración y credenciales seguras
OT-104	Verificador D1	Alta	3	RN-01 a RN-04
OT-105	Consola React	Media	10	OT-101
OT-106	Dataset sintético y métricas	Media	8	Contrato A02 y evaluador
Esfuerzo técnico estimado: 43 horas (suma simple de estimaciones; no es un cronograma). Las fichas completas con descripción, criterios, tareas y notas se encuentran en el anexo.
6. Matriz de trazabilidad
> Asociación propuesta para facilitar auditoría; no implica que las funcionalidades estén implementadas.
Requerimiento / regla	Historia(s)	Ticket(s)	Prueba sugerida
RF-01, RF-02	HU-01	OT-101	CP-01, CP-03
RF-03, RF-04	HU-01, HU-05	OT-101, OT-102, OT-103	CP-01, CP-06
RF-05, RN-01, RN-04	HU-01, HU-02, HU-04	OT-104	CP-01, CP-02
RF-06, RN-02	HU-02	OT-104, OT-105	CP-02
RF-07, RN-03	HU-03	OT-101, OT-105	CP-04, CP-05
RF-08, RNF-07	HU-06	OT-103, OT-106	CP-07
RF-09, RN-06	HU-05	OT-103, OT-105	CP-08
RF-10, RF-11	HU-04, HU-05	OT-105	CP-09
RF-12	HU-01	OT-102	CP-10
RN-05	HU-01	OT-104	CP-11
RNF-01, RNF-02, RNF-03	HU-06	OT-106	CP-12
RNF-04, RNF-05	HU-05, HU-08	OT-103	CP-13
RNF-06, RNF-08	HU-01, HU-06	OT-101, OT-106	CP-14
HU-07, HU-08	HU-07, HU-08	Por desglosar	CP-15
7. Plan de pruebas
Estado de los casos: diseñados, no ejecutados. Preparar fixtures sintéticos y guardar evidencia de ejecución (comando, fecha, resultado y captura o log).
ID	Caso	Entrada o condición	Resultado esperado
CP-01	Solicitud completa	Seis campos presentes, canal WHATSAPP	HTTP 201; D1 Sí; siguiente A05
CP-02	Solicitud incompleta	Faltan ciudad de salida y presupuesto	D1 No; lista de faltantes y preguntas; A03
CP-03	Validación de entrada	Texto menor a 15 caracteres o canal inválido	HTTP 400 y detalle
CP-04	Confianza baja	Confianza 0.79	Revisión humana requerida
CP-05	Cliente organización	Tipo ORGANIZACION, confianza alta	Revisión humana requerida
CP-06	JSON inválido	Primera respuesta no cumple esquema	Un reintento; validación posterior
CP-07	Metadatos	Análisis exitoso	Modelo, tokens, latencia, costo y validez registrados
CP-08	Reanálisis	Mismo ID, distinto proveedor	Nueva versión sin sobrescribir la anterior
CP-09	Estados e historial	Actualizar estado y consultar solicitud	Estado e historial consistentes
CP-10	Publicación de esquema	GET /api/esquema/a02	Esquema vigente disponible
CP-11	Prioridad de grupo	15 viajeros	Prioridad ALTA
CP-12	Evaluación de calidad	Dataset sintético de 30–40 casos	Medir p95 < 10 s, JSON válido ≥ 95 %, costo < USD 0.02
CP-13	Configuración y secretos	Cambiar proveedor; revisar repositorio	Proveedor intercambiable; sin secretos versionados
CP-14	Privacidad y automatización	Fixtures sintéticos y suite de pruebas	Sin datos reales; pruebas de D1 y esquema
CP-15	Acceso/formulario	Flujo web y usuario no autorizado	Comportamiento según HU-07 y HU-08, por detallar
Plantilla para evidencia de ejecución
Campo	Valor a completar
Caso	CP-XX
Fecha y responsable	Pendiente
Ambiente / versión	Pendiente
Datos de prueba	Pendiente
Resultado esperado / obtenido	Pendiente
Estado (aprobado / fallido / bloqueado)	No ejecutado
Enlace a evidencia (commit, PR, CI o captura)	Pendiente
8. Evidencia de uso de GenAI
Paso	Rol solicitado	Entrada	Resultado documentado
Prompt 1	Comprensión de especificación	SRS sección 5.1	Respuesta «Entiendo el documento»
Prompt 2	Analista de Software	Crear historias para MVP A02	HU-01 a HU-08
Prompt 3	Product Owner	Detallar HU-01	Narrativa, contexto, DoD y cinco escenarios
Prompt 4	Software Architect / Tech Lead	Crear tickets Jira para HU-01	OT-101 a OT-106
Los textos originales de prompts y sus salidas figuran en el anexo. No se dispone de evidencia de ejecución de los tickets ni de resultados de pruebas automatizadas en el material recibido.
9. Control de calidad y pendientes
[x] Propósito y límites del MVP definidos.
[x] Actores, RF, RNF y reglas de negocio documentados.
[x] Historias priorizadas y estimadas.
[x] HU-01 con criterios Gherkin.
[x] Tickets técnicos con horas y criterios de aceptación.
[x] Matriz de trazabilidad y plan de pruebas propuestos.
[ ] Adjuntar Anexo B: JSON Schema A02 v1.1 completo.
[ ] Aportar enlace al repositorio, commits y pull requests.
[ ] Ejecutar pruebas y anexar resultados verificables.
[ ] Precisar errores de proveedor tras reintento fallido.
[ ] Completar criterios de aceptación de HU-02 a HU-08 y desglosar tickets pendientes.
[ ] Adjuntar la rúbrica académica original y verificar correspondencia criterio por criterio.
Nota de alcance: el material fuente contiene una especificación y planificación, pero no la rúbrica de evaluación. Esta página facilita su revisión sin afirmar cumplimiento de criterios que no han sido suministrados.
---
Anexo: contenido original suministrado
A continuación se preserva el contenido fuente, incluyendo las tablas de requerimientos, las historias completas y las fichas de tickets.
5. Parte II – Actividad 3: Trabajando como Tech Lead con GenAI
5.1 Documento de especificación de requerimientos (SRS)
5.1.1 Propósito y alcance
Especificar los requerimientos del MVP del Asistente GenAI de Análisis de Solicitudes de OrigenTours, cuyo alcance es la actividad A02 del proceso de cotización: registrar solicitudes en lenguaje natural, analizarlas con un LLM, validar la salida contra el contrato JSON A02, resolver la decisión D1 y proponer preguntas de aclaración con revisión humana. Quedan fuera del alcance las actividades A03 a A15, la integración real con canales y CRM y el uso de datos personales reales.
5.1.2 Definiciones
Término	Definición
A02	Actividad «Recibir y revisar solicitud» del proceso AS-IS.
D1	Decisión «¿La información es suficiente?». Si no, la ruta es A03; si sí, A05.
JSON A02	Contrato estructurado de salida del análisis (Anexo B).
Lista mínima	Campos obligatorios para cotizar: destino, ciudad de salida, fecha de inicio, duración, número de viajeros y presupuesto por persona.
Proveedor LLM	Modelo que ejecuta el análisis: Claude (Anthropic), GPT (OpenAI) o línea base por reglas (mock).

5.1.3 Actores
Actor	Tipo	Responsabilidad
Cliente potencial	Visitante	Envía la solicitud por formulario, correo o WhatsApp.
Asesor de atención	Usuario logueado	Registra, revisa, corrige y aprueba el análisis.
Administrador / líder	Usuario logueado	Compara modelos y consulta métricas de la PoC.
Proveedor LLM	Sistema externo	Interpreta el texto y devuelve la estructura solicitada.

5.1.4 Requerimientos funcionales
ID	Requerimiento	Prioridad
RF-01	El sistema debe permitir registrar una solicitud con texto (15-5000 caracteres), canal (CORREO, WHATSAPP, FORMULARIO) y datos básicos del cliente.	Alta
RF-02	El sistema debe asignar un identificador único con formato COT-AAAA-NNNN y estado inicial RECIBIDA.	Alta
RF-03	El sistema debe enviar la solicitud a un proveedor LLM con un prompt de sistema único y obtener los requerimientos estructurados.	Alta
RF-04	El sistema debe validar la respuesta contra el esquema JSON A02 y reintentar una vez enviando los errores al modelo si es inválida.	Alta
RF-05	El sistema debe calcular los campos faltantes y la decisión D1 con la lista mínima, sin depender del LLM.	Alta
RF-06	El sistema debe proponer preguntas de aclaración solo para los campos faltantes.	Alta
RF-07	El sistema debe marcar «requiere_revision_humana» cuando la confianza sea menor al umbral o el cliente sea una organización.	Alta
RF-08	El sistema debe registrar por análisis: modelo, latencia, tokens de entrada y salida, costo estimado, validez del esquema y reintentos.	Media
RF-09	El asesor debe poder re-analizar una solicitud con otro proveedor para comparar resultados.	Media
RF-10	El asesor debe poder cambiar el estado a VALIDADA o EN_ACLARACION.	Media
RF-11	El sistema debe mostrar el historial de solicitudes con su estado y resultado D1.	Media
RF-12	El sistema debe exponer el esquema A02 vigente por API.	Baja

5.1.5 Requerimientos no funcionales
ID	Categoría	Requerimiento
RNF-01	Desempeño	Latencia p95 menor a 10 s por análisis con LLM.
RNF-02	Calidad	≥ 95 % de respuestas válidas frente al esquema A02 en el conjunto de prueba.
RNF-03	Costo	Costo estimado menor a USD 0,02 por solicitud.
RNF-04	Portabilidad	Proveedores LLM intercambiables por configuración, sin cambios de código en el orquestador.
RNF-05	Seguridad	Credenciales solo en variables de entorno / Secrets Manager; nunca en el repositorio.
RNF-06	Privacidad	La PoC usa exclusivamente datos sintéticos.
RNF-07	Trazabilidad	Registro de prompt, respuesta y metadatos de cada análisis.
RNF-08	Mantenibilidad	Pruebas automatizadas para validación, D1 y casos sintéticos.

5.1.6 Reglas de negocio
ID	Regla
RN-01	La información es suficiente (D1 = Sí) solo si los seis campos de la lista mínima tienen valor.
RN-02	El LLM no debe inventar datos: un dato no mencionado se registra como null.
RN-03	Requiere revisión humana si confianza < 0,8 o tipo_cliente = ORGANIZACION.
RN-04	Si D1 = No, siguiente_paso = A03_PREGUNTAS_ADICIONALES; si D1 = Sí, A05_CONSOLIDAR_REQUERIMIENTOS.
RN-05	Prioridad ALTA para grupos de 15 o más viajeros.
RN-06	Cada re-análisis crea una nueva versión; no se sobrescriben análisis anteriores.

5.1.7 Interfaces (API REST)
Método	Ruta	Descripción
GET	/api/health	Estado de la API y proveedores disponibles.
GET	/api/esquema/a02	Esquema JSON A02 vigente.
POST	/api/solicitudes	Registra y analiza una solicitud: { texto, canal, cliente?, proveedor? }.
POST	/api/solicitudes/{id}/analisis	Re-analiza con otro proveedor.
GET	/api/solicitudes	Historial de solicitudes.
GET	/api/solicitudes/{id}	Detalle con todas las versiones de análisis.
PATCH	/api/solicitudes/{id}/estado	Cambio de estado.

5.2 Prompt 1 – Carga del documento
Ten en cuenta el siguiente documento de especificación de requerimientos. (Se adjunta la sección 5.1 en PDF).
Responde: "entiendo el documento", pero no lo expliques.

Respuesta del modelo: «Entiendo el documento».
5.3 Prompt 2 – User stories del MVP
Actuando como un Analista de Software, construye un listado de las principales User Stories para completar el MVP de
análisis automático de solicitudes de cotización con GenAI (A02) del sistema inteligente de recepción y análisis de
solicitudes de cotización de viajes personalizados

ID	User story	Prioridad	Puntos
HU-01	Como asesor de atención, quiero registrar una solicitud recibida por cualquier canal y obtener automáticamente su análisis estructurado, para reducir el tiempo de revisión y saber de inmediato si la información es suficiente.	Alta	8
HU-02	Como asesor, quiero ver resaltados los campos faltantes y las preguntas sugeridas, para enviar en un solo mensaje todo lo que falta.	Alta	3
HU-03	Como asesor, quiero corregir los campos extraídos con baja confianza, para asegurar la calidad antes del traspaso.	Alta	5
HU-04	Como asesor, quiero aprobar el traspaso a diseño o marcar la solicitud en aclaración, para avanzar el proceso según D1.	Media	2
HU-05	Como líder comercial, quiero re-analizar una solicitud con otro modelo y comparar resultados, para elegir el LLM más conveniente.	Media	5
HU-06	Como líder comercial, quiero ver métricas de exactitud, latencia y costo por modelo, para evaluar la hipótesis de la PoC.	Media	5
HU-07	Como cliente potencial, quiero enviar mi solicitud desde un formulario web, para pedir una experiencia sin llamar.	Baja	3
HU-08	Como asesor, quiero iniciar sesión, para que solo personal autorizado acceda a las solicitudes.	Baja	3

5.4 Prompt 3 – Detalle de la primera user story (Product Owner)
Actuando como un Product Owner, describeme la User Story HU-01 de forma detallada.

ID / Título	HU-01 – Analizar automáticamente una solicitud de cotización
Narrativa	Como asesor de atención, quiero registrar una solicitud recibida por cualquier canal y obtener automáticamente su análisis estructurado, para reducir el tiempo de revisión y saber de inmediato si la información es suficiente.
Contexto de negocio	Hoy el asesor lee cada solicitud y decide manualmente si puede pasarla a diseño. La HU-01 automatiza la interpretación (A02) y la decisión D1 manteniendo la revisión humana.
Valor	Menos ciclos de aclaración, traspasos completos a diseño y datos estructurados desde el primer contacto.
Prioridad / estimación	Alta · 8 puntos
Dependencias	Contrato JSON A02 v1.1; acceso a al menos un proveedor LLM (o línea base por reglas).
Supuestos	Datos sintéticos; registro manual del texto (sin integración con canales en el MVP).
Definición de terminado	Código en repositorio con revisión; pruebas automatizadas en verde; endpoint documentado en el README; JSON válido frente al esquema; demo funcional en la consola del asesor.

Criterios de aceptación (formato Gherkin):
Escenario 1: Solicitud completa
  Dado una solicitud con destino, ciudad de salida, fecha, duración, viajeros y presupuesto
  Cuando el asesor la registra con canal WHATSAPP
  Entonces el sistema responde 201 con un JSON A02 válido
  Y informacion_suficiente = true y siguiente_paso = "A05_CONSOLIDAR_REQUERIMIENTOS"

Escenario 2: Solicitud incompleta
  Dado una solicitud sin presupuesto ni ciudad de salida
  Cuando el asesor la registra
  Entonces campos_faltantes contiene "presupuesto_por_persona_cop" y "ciudad_de_salida"
  Y se proponen preguntas solo para esos campos
  Y siguiente_paso = "A03_PREGUNTAS_ADICIONALES"

Escenario 3: Entrada inválida
  Dado un texto de menos de 15 caracteres o un canal no permitido
  Cuando se envía la solicitud
  Entonces el sistema responde 400 con el detalle de cada error

Escenario 4: Baja confianza
  Dado un análisis con confianza menor a 0,8
  Entonces requiere_revision_humana = true

Escenario 5: Trazabilidad
  Dado cualquier análisis exitoso
  Entonces la respuesta incluye modelo, latencia_ms, tokens, costo_usd y esquema_valido

5.5 Prompt #4 – Tickets de trabajo (Jira) para HU-01
Actuando como un Software Architect y un Tech Lead, genérame los tickets de trabajo (tasks) de Jira para realizar la
user story HU-01. Quiero que los tickets tengan: ID del Ticket, Título del Ticket, Descripción, Criterios de aceptación,
Prioridad, Estimación de esfuerzo (en horas), Tareas Técnicas, Notas

OT-101 – Endpoint POST /api/solicitudes con análisis A02 validado
ID del ticket	OT-101
Título	Endpoint POST /api/solicitudes con análisis A02 validado
Descripción	Crear el endpoint que recibe la solicitud, valida la entrada, genera el id, invoca el orquestador A02 y responde con el JSON validado.
Criterios de aceptación	Responde 201 con JSON A02 válido; 400 con detalle ante entrada inválida; D1 y siguiente_paso coherentes; pruebas automatizadas en verde.
Prioridad	Alta
Estimación (horas)	10
Tareas técnicas	Configurar Express, CORS y JSON.<br>Validar texto (15-5000) y canal.<br>Generar id COT-AAAA-NNNN.<br>Orquestador: LLM → armado → validación AJV → reintento.<br>D1 determinista.<br>Pruebas con node:test y supertest.
Notas	Primera tarea implementada en el repositorio (sección 6).

OT-102 – Esquema JSON A02 y validador
ID del ticket	OT-102
Título	Esquema JSON A02 y validador
Descripción	Publicar el contrato A02 v1.1 como JSON Schema draft-07 y un servicio de validación reutilizable.
Criterios de aceptación	Rechaza tipos, enumeraciones y formatos inválidos; expone GET /api/esquema/a02.
Prioridad	Alta
Estimación (horas)	4
Tareas técnicas	Definir esquema (Anexo B).<br>Integrar AJV + ajv-formats.<br>Mensajes de error legibles.
Notas	Requisito de OT-101.

OT-103 – Capa de proveedores LLM intercambiables
ID del ticket	OT-103
Título	Capa de proveedores LLM intercambiables
Descripción	Implementar proveedores mock, Anthropic y OpenAI con la misma interfaz analizar(entrada).
Criterios de aceptación	Se cambia de proveedor por variable de entorno o parámetro; mismo prompt para todos; retorna tokens y modelo.
Prioridad	Alta
Estimación (horas)	8
Tareas técnicas	Prompt de sistema único.<br>Llamadas HTTP a Messages API y Chat Completions.<br>Extracción robusta de JSON.<br>Estimación de costo.
Notas	Claves solo en .env.

OT-104 – Verificador de completitud (D1)
ID del ticket	OT-104
Título	Verificador de completitud (D1)
Descripción	Calcular campos faltantes y suficiencia con la lista mínima (RN-01) y preguntas por plantilla.
Criterios de aceptación	Casos completos e incompletos producen los faltantes esperados.
Prioridad	Alta
Estimación (horas)	3
Tareas técnicas	Lista mínima configurable.<br>Plantillas de preguntas.<br>Pruebas unitarias.
Notas	Regla de negocio fuera del LLM.

OT-105 – Consola del asesor (React)
ID del ticket	OT-105
Título	Consola del asesor (React)
Descripción	Pantalla para registrar la solicitud, ver el resultado A02, re-analizar con otro modelo y aprobar.
Criterios de aceptación	Muestra D1, faltantes resaltados, preguntas, métricas y JSON; maneja errores de la API.
Prioridad	Media
Estimación (horas)	10
Tareas técnicas	Proyecto Vite + React.<br>Cliente API.<br>Componentes de formulario, resultado e historial.<br>Estilos responsivos.
Notas	Habilita la demo ante la junta.

OT-106 – Conjunto de datos sintéticos y métricas
ID del ticket	OT-106
Título	Conjunto de datos sintéticos y métricas
Descripción	Construir 30-40 solicitudes sintéticas con valores esperados y script de evaluación por modelo.
Criterios de aceptación	Reporte con % JSON válidos, exactitud por campo, recall de faltantes, latencia y costo.
Prioridad	Media
Estimación (horas)	8
Tareas técnicas	Casos por canal y completitud.<br>Script de evaluación.<br>Tabla comparativa.
Notas	Se inicia con 3 casos en data/solicitudes_sinteticas.json.

