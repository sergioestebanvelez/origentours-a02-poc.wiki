
## 4. Detalle de HU-01 y aceptación

**Como** asesor de atención, **quiero** registrar una solicitud recibida por cualquier canal y obtener automáticamente su análisis estructurado, **para** reducir el tiempo de revisión y saber si la información es suficiente.

**Prioridad:** Alta · **Estimación:** 8 puntos · **Dependencias:** JSON A02 v1.1 y proveedor LLM o mock.

### Criterios de aceptación — Gherkin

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

**Definición de terminado:** código revisado en repositorio, pruebas automatizadas aprobadas, endpoint documentado, JSON validado contra el esquema y demostración funcional en la consola. Estos son criterios pendientes de verificación, no resultados certificados.

## 5. Tickets técnicos

| Ticket | Entregable | Prioridad | Horas | Dependencias principales |
|---|---|---|---:|---|
| OT-101 | POST /api/solicitudes | Alta | 10 | OT-102, OT-103, OT-104 |
| OT-102 | Esquema y validador A02 | Alta | 4 | Contrato JSON A02 |
| OT-103 | Proveedores LLM intercambiables | Alta | 8 | Configuración y credenciales seguras |
| OT-104 | Verificador D1 | Alta | 3 | RN-01 a RN-04 |
| OT-105 | Consola React | Media | 10 | OT-101 |
| OT-106 | Dataset sintético y métricas | Media | 8 | Contrato A02 y evaluador |

**Esfuerzo técnico estimado:** 43 horas (suma simple de estimaciones; no es un cronograma). Las fichas completas con descripción, criterios, tareas y notas se encuentran en el anexo.

## 6. Matriz de trazabilidad

> Asociación propuesta para facilitar auditoría; no implica que las funcionalidades estén implementadas.

| Requerimiento / regla | Historia(s) | Ticket(s) | Prueba sugerida |
|---|---|---|---|
| RF-01, RF-02 | HU-01 | OT-101 | CP-01, CP-03 |
| RF-03, RF-04 | HU-01, HU-05 | OT-101, OT-102, OT-103 | CP-01, CP-06 |
| RF-05, RN-01, RN-04 | HU-01, HU-02, HU-04 | OT-104 | CP-01, CP-02 |
| RF-06, RN-02 | HU-02 | OT-104, OT-105 | CP-02 |
| RF-07, RN-03 | HU-03 | OT-101, OT-105 | CP-04, CP-05 |
| RF-08, RNF-07 | HU-06 | OT-103, OT-106 | CP-07 |
| RF-09, RN-06 | HU-05 | OT-103, OT-105 | CP-08 |
| RF-10, RF-11 | HU-04, HU-05 | OT-105 | CP-09 |
| RF-12 | HU-01 | OT-102 | CP-10 |
| RN-05 | HU-01 | OT-104 | CP-11 |
| RNF-01, RNF-02, RNF-03 | HU-06 | OT-106 | CP-12 |
| RNF-04, RNF-05 | HU-05, HU-08 | OT-103 | CP-13 |
| RNF-06, RNF-08 | HU-01, HU-06 | OT-101, OT-106 | CP-14 |
| HU-07, HU-08 | HU-07, HU-08 | Por desglosar | CP-15 |

## 7. Plan de pruebas

**Estado de los casos:** diseñados, no ejecutados. Preparar fixtures sintéticos y guardar evidencia de ejecución (comando, fecha, resultado y captura o log).

| ID | Caso | Entrada o condición | Resultado esperado |
|---|---|---|---|
| CP-01 | Solicitud completa | Seis campos presentes, canal WHATSAPP | HTTP 201; D1 Sí; siguiente A05 |
| CP-02 | Solicitud incompleta | Faltan ciudad de salida y presupuesto | D1 No; lista de faltantes y preguntas; A03 |
| CP-03 | Validación de entrada | Texto menor a 15 caracteres o canal inválido | HTTP 400 y detalle |
| CP-04 | Confianza baja | Confianza 0.79 | Revisión humana requerida |
| CP-05 | Cliente organización | Tipo ORGANIZACION, confianza alta | Revisión humana requerida |
| CP-06 | JSON inválido | Primera respuesta no cumple esquema | Un reintento; validación posterior |
| CP-07 | Metadatos | Análisis exitoso | Modelo, tokens, latencia, costo y validez registrados |
| CP-08 | Reanálisis | Mismo ID, distinto proveedor | Nueva versión sin sobrescribir la anterior |
| CP-09 | Estados e historial | Actualizar estado y consultar solicitud | Estado e historial consistentes |
| CP-10 | Publicación de esquema | GET /api/esquema/a02 | Esquema vigente disponible |
| CP-11 | Prioridad de grupo | 15 viajeros | Prioridad ALTA |
| CP-12 | Evaluación de calidad | Dataset sintético de 30–40 casos | Medir p95 < 10 s, JSON válido ≥ 95 %, costo < USD 0.02 |
| CP-13 | Configuración y secretos | Cambiar proveedor; revisar repositorio | Proveedor intercambiable; sin secretos versionados |
| CP-14 | Privacidad y automatización | Fixtures sintéticos y suite de pruebas | Sin datos reales; pruebas de D1 y esquema |
| CP-15 | Acceso/formulario | Flujo web y usuario no autorizado | Comportamiento según HU-07 y HU-08, por detallar |

### Plantilla para evidencia de ejecución

| Campo | Valor a completar |
|---|---|
| Caso | CP-XX |
| Fecha y responsable | Pendiente |
| Ambiente / versión | Pendiente |
| Datos de prueba | Pendiente |
| Resultado esperado / obtenido | Pendiente |
| Estado (aprobado / fallido / bloqueado) | No ejecutado |
| Enlace a evidencia (commit, PR, CI o captura) | Pendiente |

## 8. Evidencia de uso de GenAI

| Paso | Rol solicitado | Entrada | Resultado documentado |
|---|---|---|---|
| Prompt 1 | Comprensión de especificación | SRS sección 5.1 | Respuesta «Entiendo el documento» |
| Prompt 2 | Analista de Software | Crear historias para MVP A02 | HU-01 a HU-08 |
| Prompt 3 | Product Owner | Detallar HU-01 | Narrativa, contexto, DoD y cinco escenarios |
| Prompt 4 | Software Architect / Tech Lead | Crear tickets Jira para HU-01 | OT-101 a OT-106 |

Los textos originales de prompts y sus salidas figuran en el anexo. **No se dispone de evidencia de ejecución de los tickets ni de resultados de pruebas automatizadas** en el material recibido.

## 9. Control de calidad y pendientes

- [x] Propósito y límites del MVP definidos.
- [x] Actores, RF, RNF y reglas de negocio documentados.
- [x] Historias priorizadas y estimadas.
- [x] HU-01 con criterios Gherkin.
- [x] Tickets técnicos con horas y criterios de aceptación.
- [x] Matriz de trazabilidad y plan de pruebas propuestos.
- [ ] Adjuntar Anexo B: JSON Schema A02 v1.1 completo.
- [ ] Aportar enlace al repositorio, commits y pull requests.
- [ ] Ejecutar pruebas y anexar resultados verificables.
- [ ] Precisar errores de proveedor tras reintento fallido.
- [ ] Completar criterios de aceptación de HU-02 a HU-08 y desglosar tickets pendientes.
- [ ] Adjuntar la rúbrica académica original y verificar correspondencia criterio por criterio.

**Nota de alcance:** el material fuente contiene una especificación y planificación, pero no la rúbrica de evaluación. Esta página facilita su revisión sin afirmar cumplimiento de criterios que no han sido suministrados.

---

## Anexo: contenido original suministrado

A continuación se preserva el contenido fuente, incluyendo las tablas de requerimientos, las historias completas y las fichas de tickets.
