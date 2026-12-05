# PARCIAL PRÁCTICO: SELECCIÓN DE MODELO DE DESARROLLO Y ESPECIFICACIÓN DE REQUERIMIENTOS

---

## 1. ENCABEZADO Y DATOS GENERALES

| Campo                        | Detalle                                                                                                                                 |
| :--------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Asignatura**         | Ingeniería de Software / Análisis y Desarrollo de Software (ADSO)                                                                     |
| **Referencias base**   | Sommerville, I. *Software Engineering* (9ª ed.), Pressman, R. S. *Ingeniería de Software: Un Enfoque Práctico* (7ª/8ª/9ª ed.) |
| **Modalidad**          | Individual o parejas                                                                                                                    |
| **Duración estimada** | 2 horas                                                                                                                                 |
| **Peso evaluativo**    | Según criterio del docente                                                                                                             |
| **Marco de IA**        | Escala Nivel 0–100 (según tabla adjunta al final)                                                                                     |

---

## 2. OBJETIVOS ESPECÍFICOS DEL PARCIAL

Al finalizar esta evaluación, el estudiante será capaz de:

1. **Identificar y clasificar** los requerimientos funcionales (RF) y no funcionales (RNF) críticos de un sistema de software a partir de un enunciado de negocio con restricciones reales.
2. **Analizar** el contexto del proyecto (volatilidad de requisitos, riesgos técnicos, urgencia de entrega, criticidad normativa) para fundamentar la selección metodológica.
3. **Seleccionar y justificar** el modelo de proceso de software más adecuado (puro, híbrido o personalizado) según los riesgos y restricciones identificados.
4. **Desglosar** el modelo elegido en sus fases, actividades estructurales, actividades sombrilla, roles, artefactos y hitos de control, demostrando coherencia entre la teoría y el problema propuesto.
5. **Validar** la propuesta mediante criterios técnicos verificables (trazabilidad RF/RNF → modelo → entregables).
6. **Presentar tres (3) propuestas alternativas** de solución metodológica, compararlas y recomendar una con argumentación técnica.

---

## 3. ENUNCIADO DEL PROBLEMA (CASO DE ESTUDIO)

### **Sistema Integrado de Gestión para una Red de Farmacias "FarmaSalud"**

La cadena de farmacias **FarmaSalud** opera 12 sedes en tres ciudades y necesita modernizar su operación. Actualmente gestiona inventarios en hojas de cálculo, las ventas se registran en un sistema POS de hace 15 años (sin conexión a internet) y los pedidos a proveedores se hacen por teléfono.

**Situación y restricciones del proyecto:**

1. **Requisitos del cliente:** La gerencia tiene una idea general de lo que necesita: *"Queremos que las farmacias vendan en línea, que el inventario se actualice solo y que los clientes reciban sus medicamentos a domicilio"*. Sin embargo, **no hay claridad** sobre el flujo exacto de pedidos, las integraciones con droguerías, ni las reglas de negocio para medicamentos controlados.
2. **Regulación:** La venta de medicamentos está regulada por el **INVIMA** (autoridad sanitaria). Se exige trazabilidad completa de lotes, control de medicamentos de control especial, y **firma electrónica** del químico farmacéutico en cada despacho. **Estos requisitos no son negociables y deben cumplirse desde la primera versión operativa.**
3. **Riesgo técnico:** El sistema POS antiguo (legacy) **no tiene API ni documentación**. Nadie sabe si será posible extraer el histórico de ventas ni sincronizar el inventario en tiempo real. Esto **solo se sabrá probando**.
4. **Urgencia del negocio:** La gerencia necesita una **versión mínima operativa en 4 meses** para una sede piloto, antes de la temporada de alta demanda (diciembre). No pueden esperar 12 meses a un sistema completo.
5. **Equipo:** 4 desarrolladores con experiencia en aplicaciones web, **poca experiencia en integraciones legacy e IoT**, y sin especialista en seguridad informática.
6. **Infraestructura:** Conectividad a internet **inestable** en 4 de las 12 sedes (zonas rurales). El sistema debe operar **offline** en esos casos y sincronizar cuando recupere conexión.

---

## 4. ACTIVIDADES A DESARROLLAR

### **FASE 1: Especificación de Requerimientos** *(Nivel de IA permitido: Nivel 2 — Co-creación 40%)*

> **Instrucción:** Puede usar IA para generar ideas iniciales o validar redacción, pero debe **auditar, corregir y priorizar** los resultados. El output final es responsabilidad del estudiante.

**1.1. Requerimientos Funcionales (RF):** Complete la siguiente matriz con **mínimo 8 RF**, clasificados por módulo, con criterio de aceptación verificable.

| ID    | Módulo | Descripción del Requerimiento | Prioridad (Alta/Media/Baja) | Criterio de Aceptación |
| :---- | :------ | :----------------------------- | :-------------------------- | :---------------------- |
| RF-01 |         |                                |                             |                         |
| RF-02 |         |                                |                             |                         |
| ...   |         |                                |                             |                         |

**1.2. Requerimientos No Funcionales (RNF):** Complete la matriz con **mínimo 6 RNF**, clasificándolos según la taxonomía de Sommerville/Pressman (rendimiento, seguridad, disponibilidad, usabilidad, mantenibilidad, portabilidad, etc.).

| ID     | Categoría (RNF) | Descripción del Requerimiento | Métrica / Criterio Verificable | Criticidad (Alta/Media/Baja) |
| :----- | :--------------- | :----------------------------- | :------------------------------ | :--------------------------- |
| RNF-01 |                  |                                |                                 |                              |
| RNF-02 |                  |                                |                                 |                              |
| ...    |                  |                                |                                 |                              |

---

### **FASE 2: Selección y Justificación del Modelo** *(Nivel de IA permitido: Nivel 1 — Asistencia Básica 20%)*

> **Instrucción:** La elección y argumentación es **100% del estudiante**. La IA solo puede usarse para corrección ortográfica o para aclarar terminología teórica puntual.

**2.1. Análisis del contexto:** Responda brevemente (máx. 3 líneas cada una):

| Pregunta de análisis                                          | Respuesta |
| :------------------------------------------------------------- | :-------- |
| ¿Qué tan claros están los requisitos desde el día 1?       |           |
| ¿Cuál es el riesgo técnico más alto?                       |           |
| ¿Qué restricción es innegociable desde la primera versión? |           |
| ¿Qué tan urgente es la entrega al negocio?                   |           |
| ¿Qué limitación tiene el equipo?                            |           |

**2.2. Selección del modelo:** Indique el modelo elegido (Cascada, V, Incremental, Prototipos, Espiral, Concurrente, UP/RUP, Scrum/XP, DevOps, o **híbrido**).

> **Modelo seleccionado:** _______________________________________________

**2.3. Justificación técnica:** Explique por qué ese modelo responde mejor a los riesgos y restricciones del caso. Debe citar al menos **un concepto de Sommerville o Pressman** (ej. análisis de riesgos, flujo de proceso, actividades sombrilla, curva del costo del cambio). *(Máx. 200 palabras)*

---

### **FASE 3: Aplicación del Modelo Elegido (Ejemplo de Pasos)** *(Nivel de IA permitido: Nivel 3 — Sugerencia y Esbozo 60%)*

> **Instrucción:** La IA puede sugerir estructuras, pero el estudiante debe **auditar, corregir y adaptar** cada elemento al caso. Se evaluará la coherencia con la Fase 2.

**3.1. Diagrama o descripción del ciclo de vida adoptado:** Represente gráficamente (o describa secuencialmente) las fases del modelo aplicado al caso, indicando dónde se ubican los **puntos de control (stage-gates)** o **hitos de decisión**.

**3.2. Desglose de fases:** Complete la siguiente tabla según el modelo elegido:

| Fase / Iteración / Sprint | Actividades estructurales (Comunicación, Planeación, Modelado, Construcción, Despliegue) | Actividades sombrilla (SQA, SCM, Riesgos, etc.) | Artefacto entregable | Hito de control / Criterio de salida |
| :------------------------- | :------------------------------------------------------------------------------------------ | :---------------------------------------------- | :------------------- | :----------------------------------- |
| Fase 1                     |                                                                                             |                                                 |                      |                                      |
| Fase 2                     |                                                                                             |                                                 |                      |                                      |
| Fase 3                     |                                                                                             |                                                 |                      |                                      |

**3.3. Roles y responsabilidades:** Defina los roles del equipo (mínimo 3) y sus responsabilidades dentro del modelo elegido.

| Rol | Responsabilidad principal | Interacción con el cliente |
| :-- | :------------------------ | :-------------------------- |
|     |                           |                             |

---

### **FASE 4: Validación de la Propuesta** *(Nivel de IA permitido: Nivel 0 — Sin IA)*

> **Instrucción:** Reflexión técnica **obligatoria en equipo, sin asistencia de IA**. Se evalúa el criterio propio del estudiante.

Responda:

1. **Trazabilidad:** ¿Cómo garantiza que los RNF críticos (regulación INVIMA, operación offline, seguridad) se cumplan desde la primera entrega con el modelo elegido? *(Máx. 4 líneas)*
2. **Gestión del cambio:** Si a mitad del proyecto el cliente solicita un cambio drástico (ej. incluir telemedicina), ¿cómo responde su modelo? *(Máx. 4 líneas)*
3. **Mitigación del riesgo legacy:** ¿En qué punto exacto del ciclo de vida su modelo detecta si la integración con el POS antiguo es viable o no? *(Máx. 3 líneas)*
4. **Declaración de transparencia:** Indique qué herramientas de IA utilizó en las Fases 1, 2 y 3, con qué prompts, y qué porcentaje del output fue modificado por usted. *(Obligatorio)*

---

### **FASE 5: Presentación de las Tres Propuestas** *(Nivel de IA permitido: Nivel 2 — Co-creación 40%)*

> **Instrucción:** El estudiante debe presentar **tres (3) propuestas alternativas** de solución metodológica, compararlas y recomendar una. Las tres propuestas deben ser **técnicamente defendibles**, no una "correcta" y dos "de relleno".

**5.1. Complete la matriz comparativa de las tres propuestas:**

| Criterio de comparación                                                  | **Propuesta A** | **Propuesta B** | **Propuesta C** |
| :------------------------------------------------------------------------ | :-------------------- | :-------------------- | :-------------------- |
| **Nombre del modelo / combinación**                                |                       |                       |                       |
| **Enfoque principal** (prescriptivo / evolutivo / ágil / híbrido) |                       |                       |                       |
| **¿Cómo cumple la regulación INVIMA desde la 1ª entrega?**      |                       |                       |                       |
| **¿Cómo mitiga el riesgo del sistema legacy?**                    |                       |                       |                       |
| **¿Cómo entrega valor en 4 meses?**                               |                       |                       |                       |
| **¿Cómo soporta la operación offline?**                          |                       |                       |                       |
| **Rol del cliente**                                                 |                       |                       |                       |
| **Principal ventaja**                                               |                       |                       |                       |
| **Principal limitación**                                           |                       |                       |                       |
| **Veredicto** (Apto / Parcialmente Apto / No Apto)                  |                       |                       |                       |

**5.2. Recomendación final:** Indique cuál de las tres propuestas recomienda y **por qué** (argumente con base en los riesgos y RNF del caso). *(Máx. 150 palabras)*

> **Propuesta recomendada:** _______________________________________________

---

## 5. CRITERIOS DE EVALUACIÓN (RÚBRICA)

| Criterio                                       | Peso | Excelente (5.0)                                                                                                                                                               | Satisfactorio (3.5–4.5)                                                                                                    | Necesita Mejorar (1.0–3.0)                                                                                 |
| :--------------------------------------------- | :--- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **Especificación de RF y RNF** (Fase 1) | 20%  | RF y RNF completos, priorizados, con criterios de aceptación verificables y métricas concretas. RNF clasificados correctamente según taxonomía.                           | RF y RNF claros pero con criterios ambiguos o falta de priorización. Clasificación correcta con omisiones menores.        | RF/RNF incompletos, sin criterios verificables, o RNF mal clasificados.                                     |
| **Justificación del modelo** (Fase 2)   | 20%  | Argumentación propia y sólida basada en Sommerville/Pressman, demostrando criterio humano frente al contexto. Cita conceptual correcta.                                     | Selección correcta del modelo pero justificación teórica superficial o sin citas.                                        | Selección inadecuada del modelo para el tipo de problema, o justificación sin fundamento teórico.        |
| **Aplicación del modelo** (Fase 3)      | 20%  | Fases, actividades sombrilla, hitos, roles y artefactos claramente acotados y coherentes con el modelo elegido y el caso.                                                     | Desglose funcional claro pero con límites ambiguos entre fases o dependencia excesiva del output directo de la IA.         | Desglose confuso, fases superpuestas, o modelo aplicado sin coherencia con el caso.                         |
| **Validación y reflexión** (Fase 4)    | 15%  | Identifica con precisión los riesgos arquitectónicos, regulatorios y técnicos; plantea medidas concretas sin asistencia de IA. Declara éticamente el uso de herramientas. | Identifica riesgos básicos sin proponer soluciones técnicas profundas. Declara el uso de IA.                              | No reconoce los riesgos ni el impacto de los cambios. Oculta el uso de IA.                                  |
| **Tres propuestas comparadas** (Fase 5)  | 15%  | Las tres propuestas son técnicamente defendibles, la matriz es completa y la recomendación está argumentada con base en riesgos y RNF.                                     | Las tres propuestas son válidas pero la comparación es superficial o la recomendación carece de argumentación profunda. | Solo presenta una propuesta real; las otras son "de relleno" o inviables. La recomendación no se sustenta. |
| **Calidad formal y claridad**            | 10%  | Documento bien estructurado, redacción técnica formal, tablas completas, sin errores ortográficos.                                                                         | Documento estructurado con detalles menores a pulir.                                                                        | Documento incompleto, desorganizado o con redacción informal.                                              |

**Total: 100%**

---

## 6. MARCO DE USO DE IA (RECORDATORIO)

| Nivel             | Porcentaje | Aplicación en este parcial                                                           |
| :---------------- | :--------- | :------------------------------------------------------------------------------------ |
| **Nivel 0** | 0%         | Fase 4 (Validación) — prohibido el uso de IA.                                       |
| **Nivel 1** | 20%        | Fase 2 (Justificación) — solo corrección ortográfica o aclaración de términos.  |
| **Nivel 2** | 40%        | Fases 1 y 5 (Requerimientos y propuestas) — co-creación con auditoría obligatoria. |
| **Nivel 3** | 60%        | Fase 3 (Aplicación del modelo) — IA sugiere estructura, estudiante audita y adapta. |

**Declaración obligatoria:** Al final del documento, el estudiante debe incluir la sección de transparencia (Fase 4, punto 4). La omisión de esta declaración o el ocultamiento del uso de IA se penalizará según la rúbrica.

---

## 7. ENTREGABLE

Un documento único (PDF o Word) con:

1. Portada (nombre, fecha, código).
2. Fase 1: Matrices de RF y RNF completas.
3. Fase 2: Análisis de contexto, modelo seleccionado y justificación.
4. Fase 3: Diagrama/descripción del ciclo de vida, tabla de fases, roles.
5. Fase 4: Respuestas de validación y declaración de transparencia.
6. Fase 5: Matriz comparativa de tres propuestas y recomendación final.
7. Referencias bibliográficas (IEEE o APA 7ª ed., citando Sommerville y Pressman).

> *"No existe un modelo de proceso único que sea el correcto para todos los proyectos. La habilidad clave no es memorizar los modelos, sino saber adaptar el flujo de trabajo a las restricciones del problema."* — Síntesis de Sommerville (2011) y Pressman (2010).
