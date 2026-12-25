# Agente de IA con RAG en n8n para gestionar incidencias y cartas del Metropolitano

Sistema de automatización en n8n que recibe correos, los clasifica con un **AI Agent que consulta una base de conocimiento (RAG)**, registra el resultado en Google Sheets y **agenda automáticamente una reunión de coordinación** en Google Calendar. Su objetivo es reducir las penalidades por no responder cartas a tiempo.

---

## 1. Caso de negocio

### Problema
La empresa paga **S/ 20,000 al mes en penalidades por no responder cartas dentro del plazo**. Mientras el sistema se implementa (2 meses), esa penalidad sigue corriendo: **hasta S/ 40,000 de exposición**.

### Proceso manual que se automatiza
Hoy una persona debe: (1) leer cada correo o carta que llega, (2) decidir qué área la atiende y con qué urgencia, (3) buscar el procedimiento aplicable, (4) coordinar por mensajes o llamadas una reunión que encaje en las agendas, y (5) registrar todo en una planilla. Es un trabajo repetitivo, depende de una persona y, cuando se acumulan correos, hay cartas que se quedan sin dueño y vencen.

### Cómo lo resuelve el sistema
1. Cada correo entrante se convierte en una incidencia con identificador único.
2. Un AI Agent la clasifica (prioridad y área responsable) apoyándose en los procedimientos de la empresa.
3. Se registra en Google Sheets.
4. Si no es crítica, se crea automáticamente una reunión de 30 o 60 minutos en el **primer hueco libre** del calendario, sin aprobación manual.
5. Las críticas **no esperan a una reunión**: se marcan para atención inmediata.

### Visión: agenda llena = sin capacidad
Como las reuniones siempre se asignan al hueco libre más cercano, las agendas de los equipos se van llenando. Esa es la señal que se quiere comunicar: **si tu agenda está llena de reuniones de incidencias, no tienes capacidad para más trabajo.** Los datos que ya quedan en la hoja (área, prioridad, duración y fecha de reunión) permitirán a futuro construir un **dashboard de capacidad de los equipos**.

### Por qué es un buen candidato para automatizar con RAG
- Es **repetitivo y de alto volumen** y la clasificación sigue criterios documentados.
- La decisión depende de **documentos que cambian** (procedimientos, matriz de responsabilidades, criterios de prioridad). Con RAG basta actualizar los documentos y reindexar; no hace falta reentrenar ni reescribir el flujo.
- Un error de clasificación o una carta olvidada tiene un **costo económico directo** (la penalidad).

---

## 2. ROI estimado

El único dato real de partida es la penalidad de **S/ 20,000/mes**. El resto son **estimaciones con supuestos explícitos**, que deben reemplazarse por datos reales de la empresa.

### Supuestos de la estimación
| Supuesto | Valor |
|---|---|
| Correos/cartas gestionados por mes | 200 |
| Tiempo manual por carta (leer, clasificar, buscar procedimiento, coordinar agenda, registrar) | 20 min |
| Tiempo humano residual con el sistema (revisión) | 3 min |
| Costo por hora del personal | S/ 25 |
| Tipo de cambio | 1 US$ = S/ 3.50 |
| Reducción de penalidades (escenario base) | 50 % |
| Esfuerzo de implementación (2 meses) | 80 horas × S/ 40 |

### Costo actual (proceso manual)
- Horas al mes: 200 × 20 min = **66.7 h** → **S/ 1,667/mes** en tiempo de gestión.
- Penalidades: **S/ 20,000/mes**.

### Licencias y costos relacionados
**n8n (opciones de licencia, precios consultados en diciembre de 2026)**

| Opción | Licencia | Infraestructura | Ejecuciones/mes |
|---|---|---|---|
| Community (autoalojada) | US$ 0 | Servidor propio, aprox. US$ 5–20/mes | Sin tope del plan |
| Cloud Starter | US$ 20/mes (anual) · US$ 24/mes (mensual) | Incluida | 2,500 |
| Cloud Pro | US$ 50/mes (anual) | Incluida | 10,000 |
| Business (autoalojada) | US$ 800/mes | Servidor propio | 40,000 |

Para el cálculo se usa **Cloud Starter con pago mensual (US$ 24)**. Cada correo consume como máximo 2 ejecuciones (una del flujo principal y otra del agendamiento): 200 correos ≈ 400 ejecuciones, muy por debajo de las 2,500 incluidas.

**IA (OpenAI, pago por uso)**: `gpt-5.4-mini` cuesta US$ 0.75 por millón de tokens de entrada y US$ 4.50 por millón de salida; `text-embedding-3-small` cuesta US$ 0.02 por millón de tokens. Suponiendo ~8,000 tokens de entrada y ~2,000 de salida por correo, el costo es de **~US$ 0.015 por correo → ~US$ 3/mes**. La indexación de los documentos cuesta fracciones de centavo.

**Otros costos**
- **Google Workspace** (Gmail, Sheets, Calendar): se asume que la empresa ya cuenta con las licencias, por lo que el costo incremental es S/ 0.
- **Soporte y mantenimiento**: 4 h/mes × S/ 25 = S/ 100/mes.
- **Implementación (única vez)**: 80 h × S/ 40 = **S/ 3,200**.

| Costo recurrente mensual | S/ |
|---|---|
| n8n Cloud Starter (US$ 24) | 84 |
| OpenAI (~US$ 3) | 11 |
| Soporte y mantenimiento | 100 |
| **Total** | **≈ 195** |

### Beneficio y retorno
- **Tiempo ahorrado**: de 66.7 h a 10 h al mes → 56.7 h → **S/ 1,417/mes**.
- **Penalidades evitadas**: según el escenario.

| Reducción de penalidades | Ahorro por penalidades | Beneficio neto mensual* | Recuperación de la inversión | ROI a 12 meses** |
|---|---|---|---|---|
| 0 % (solo tiempo ahorrado) | S/ 0 | S/ 1,222 | 2.6 meses | 358 % |
| 10 % | S/ 2,000 | S/ 3,222 | 1.0 mes | 1,108 % |
| 25 % | S/ 5,000 | S/ 6,222 | 0.5 meses | 2,233 % |
| **50 % (base)** | **S/ 10,000** | **S/ 11,222** | **0.3 meses** | **4,108 %** |
| 75 % | S/ 15,000 | S/ 16,222 | 0.2 meses | 5,983 % |

\* Ahorro de tiempo + penalidades evitadas − costos recurrentes (S/ 195).
\** ROI a 12 meses desde la puesta en marcha = (beneficio neto × 12 − S/ 3,200) ÷ S/ 3,200.

El ROI es muy alto porque la penalidad mensual (S/ 20,000) es mucho mayor que el costo del sistema. Incluso **sin contar penalidades**, el ahorro de tiempo recupera la inversión en poco más de 2 meses.

### Por qué automatizar escala mejor que mantenerlo manual
- El costo manual crece **linealmente** con el volumen (más cartas = más horas de personas); el costo del sistema casi no cambia (≈ US$ 0.015 por correo más licencias fijas).
- El sistema trabaja **24/7**, revisa el buzón cada minuto y no se olvida de ninguna carta.
- Aplica **siempre los mismos criterios** y deja trazabilidad de cada decisión en la hoja.

### Límites del ROI: cuándo deja de tener sentido
- **Volumen bajo**: cada carta ahorra ≈ S/ 7.1 de tiempo (17 min × S/ 25/h). Por debajo de **~28 cartas al mes** el ahorro de tiempo no cubre ni los costos recurrentes, y por debajo de **~65 cartas al mes** no cubre además la inversión amortizada en 12 meses. En ese caso solo se justifica si las penalidades evitadas lo compensan.
- **Las penalidades no dependen de la coordinación**: si las cartas se pierden porque su respuesta exige un trabajo técnico o legal que la reunión no acelera, el ahorro de penalidades será menor al supuesto. La reducción mínima que se necesita para cubrir costos e inversión amortizada es solo de ~2.3 %.
- **Saturación de las agendas**: el sistema ordena el trabajo, pero no crea capacidad. Cuando ya no quedan huecos, la señal es redistribuir o ampliar el equipo, no agendar más reuniones.
- **Mala calidad de clasificación**: si hubiera que revisar a mano la mayoría de las incidencias, el tiempo ahorrado se reduce.
- **Volúmenes muy altos o datos más sensibles**: los costos de ejecuciones y de API crecen y puede convenir revisar la licencia autoalojada o un modelo local (ver §4).

---

## 3. Arquitectura del sistema

El sistema se compone de **4 workflows** (carpeta `workflows/`):

| Workflow | Función |
|---|---|
| **WF01 – Indexación RAG** | Lee los 6 documentos TXT de procedimientos, los divide en fragmentos y los guarda como vectores en la Vector Store |
| **WF02 – Gestión inteligente de incidencias** | Flujo principal: recibe el correo, valida, clasifica con el AI Agent + RAG y registra |
| **WF03 – Agendamiento Google Calendar** | Busca el primer hueco libre, crea la reunión y actualiza la hoja |
| **WF04 – Gestión de errores** | Error Trigger que registra cualquier fallo en la hoja `Errores` |

```
 Documentos TXT ─► WF01 ─► Vector Store (embeddings)
                                   │
 Correo (Gmail Trigger) ─► WF02: Normalizar ─► ¿Datos completos? ─no─► se detiene (no llega al agente)
                                   │sí
                         AI Agent ◄── Chat Model (OpenAI)
                            ▲  └── herramienta RAG: consultar_procedimientos ◄── Vector Store
                                   ▼
                         Validar salida del agente (Code)
                                   ▼
                         Google Sheets: fila en "Incidencias"
                                   ├─ si requiere reunión ─► WF03:
                                   │     Sheets (¿ya tiene evento?) ─► Calendar (disponibilidad por franja)
                                   │     ─► primera franja libre ─► crear evento ─► Sheets (Reunión programada)
                                   └─ crítica / sin reunión: queda registrada para atención inmediata

 Cualquier fallo ─► WF04 (Error Trigger) ─► Google Sheets: pestaña "Errores"
```

### Entradas de datos
| Fuente | Dónde | Qué aporta |
|---|---|---|
| **Gmail Trigger** (correo entrante) | WF02 | La incidencia/carta: asunto (`Tipo \| Ubicación`), contenido y remitente |
| **Google Sheets** (lectura) | WF03 | Comprueba si la incidencia ya tiene un evento, para no duplicar reuniones |
| **Google Calendar** (disponibilidad) | WF03 | Qué franjas están libres en el calendario del equipo |
| **Documentos TXT** + Vector Store | WF01 / WF02 | Base de conocimiento de procedimientos (RAG) |

### Salidas
- **Fila en Google Sheets** (`Incidencias`): categoría, prioridad, área, acción recomendada, justificación, estado, fecha y ID de la reunión.
- **Evento en Google Calendar** con título `Revisión de incidencia – <ID>` y la descripción de la incidencia.
- **Registro de errores** en la pestaña `Errores`.

### Lógica de control (por qué está cada nodo)
| Nodo | Razón |
|---|---|
| Normalizar campos | Extrae ID, asunto, contenido y remitente del correo |
| IF – campos obligatorios | Evita gastar el modelo en correos vacíos |
| Code – validar JSON del agente | Garantiza valores permitidos y aplica reglas de negocio por código (no solo por prompt) |
| IF – lanzar agendamiento | Solo se agenda cuando corresponde (nunca para críticas) |
| Sheets – buscar evento existente | Evita reuniones duplicadas |
| Code – generar franjas | Calcula los próximos 5 días hábiles, de 09:00 a 18:00, cada 30 min, en `America/Lima` |
| Calendar – disponibilidad + Filter + Limit | Conserva solo las franjas libres y elige la primera |
| Sheets – registrar reunión | Guarda el ID del evento **solo después** de crearlo |

---

## 4. Elección del modelo (local vs. nube) y estrategia de Vector Store

### Decisión: modelo en la nube (OpenAI)
- **Agente**: `gpt-5.4-mini` (temperatura 0.1, para respuestas estables).
- **Embeddings**: `text-embedding-3-small`.

| Criterio | Evaluación |
|---|---|
| **Costo según volumen** | Con ~200 correos al mes el costo de IA es de **~US$ 3/mes** (§2). Un modelo local exige un servidor con capacidad suficiente (GPU) que cuesta mucho más que eso. A modo de ejemplo, con un servidor hipotético de US$ 100/mes, el modelo local solo empezaría a ser más barato por encima de ~6,700 correos al mes. |
| **Privacidad** | Los correos pueden contener datos de la empresa. Al modelo solo se envían el asunto, un fragmento del contenido, el remitente y los fragmentos de procedimientos recuperados; no se envían adjuntos. Se debe verificar que los términos vigentes de OpenAI para su API se ajusten a la política de datos de la empresa. |
| **Independencia de proveedores** | La dependencia es limitada: en n8n el modelo es un nodo intercambiable (`OpenAI Chat Model` → `Ollama Chat Model`) sin rediseñar el flujo. Si se cambia el modelo de embeddings hay que **reindexar** los documentos (WF01). |

**Cuándo cambiaría la decisión:** si la política de datos prohibiera enviar los correos a un proveedor externo, o si el volumen creciera tanto que el servidor propio resultara más económico. En ese caso se usaría Ollama (modelo local con soporte de herramientas) y embeddings locales.

**Dos pasos de IA, dos modelos:** el agente necesita capacidad de razonamiento y de uso de herramientas (modelo de chat); la búsqueda semántica solo necesita un modelo de embeddings económico (US$ 0.02 por millón de tokens).

### Vector Store: Simple Vector Store de n8n
- **Por qué**: no requiere infraestructura ni costo adicional, es suficiente para una base de **6 documentos** y permite validar rápido la arquitectura RAG.
- **Fragmentación**: *Recursive Character Text Splitter* con **fragmentos de 800 caracteres y solapamiento de 150**. Los procedimientos se componen de pasos cortos: 800 caracteres mantienen un conjunto de pasos completo, y el solapamiento evita perder contexto entre fragmentos.
- **Metadato**: cada fragmento lleva `fuente = procedimientos_metropolitano`.
- **Reindexación sin duplicados**: el nodo de inserción usa *Clear Store*.
- **Limitación**: guarda los vectores **en la memoria de n8n** y se pierden al reiniciar; hay que volver a ejecutar WF01. Para producción, el siguiente paso natural es una base vectorial persistente (por ejemplo Supabase con pgvector), cambiando solo el nodo de la Vector Store y manteniendo el mismo modelo de embeddings.
- **Clave compartida**: WF01 (insertar) y WF02 (herramienta de consulta) usan la misma clave, `metropolitano_procedimientos`.

---

## 5. Por qué se necesita un AI Agent con RAG y no un nodo de IA simple

Un nodo de IA simple recibe un texto y devuelve otro texto con una sola pasada. Este caso necesita más:

1. **Decisión con consecuencias**: el resultado no es un texto sino una **decisión** (prioridad, área responsable, si requiere reunión y por cuánto tiempo) que dispara acciones reales: una fila en la hoja y un evento en el calendario.
2. **Uso de herramientas**: el agente **decide qué consultar** en la base de conocimiento, formula la búsqueda a partir de la incidencia y evalúa si lo recuperado alcanza; si no hay información suficiente, lo declara en lugar de inventar.
3. **Contexto que cambia**: los criterios viven en documentos. Una consulta estática obligaría a pegar todos los documentos en cada llamada (más costo y más ruido) o a reescribir el prompt cada vez que cambia un procedimiento. Con RAG solo se recuperan los fragmentos relevantes de cada caso.
4. **Razonamiento sobre texto libre**: los correos no tienen formato fijo; el agente interpreta el asunto y el contenido y los cruza con el procedimiento aplicable.

Los límites del agente están en el prompt (qué puede y qué no) y se refuerzan por código (§6).

---

## 6. Manejo de errores y casos límite

### Punto 1: datos de entrada incompletos
- **Riesgo**: un correo sin asunto o sin contenido que gaste el modelo o genere un registro vacío.
- **Gestión**: tras *Normalizar campos*, un nodo **IF** comprueba que `id`, `descripcion` y `ubicacion` no estén vacíos. Si falla, el flujo **no llega al AI Agent**: no consume el modelo ni escribe en la hoja.

### Punto 2: respuesta inválida o ambigua del agente
- **Riesgo**: el agente devuelve algo que no es JSON, una prioridad fuera del catálogo o una clasificación dudosa.
- **Gestión**: el nodo **Code `Validar JSON del agente`** hace de barrera antes de actuar sobre datos reales:
  - Intenta interpretar el JSON y solo acepta prioridades `Baja/Media/Alta/Crítica` y áreas `Mantenimiento/Operaciones`.
  - Si no es válido, registra la incidencia con estado **`Requiere revisión manual`**, sin clasificación inventada y sin reunión.
  - Fuerza reglas de negocio por código: el ID es siempre el del correo; **una incidencia crítica nunca genera reunión**; las prioridades Media y Alta siempre requieren reunión; la duración es 30 o 60 minutos.
  - Las acciones solo se **recomiendan**: el sistema nunca marca una incidencia como "Atendida".

### Camino explícito de errores técnicos: WF04
- **Riesgo**: fallos de OpenAI, Google Sheets, Google Calendar o de la Vector Store (timeout o sin datos).
- **Gestión**: WF04 usa un **Error Trigger** y se asigna como *Error workflow* de los demás workflows. Registra en la pestaña `Errores`: fecha, workflow, nodo, mensaje (con el origen: `[OpenAI]`, `[RAG]`, `[Google Calendar]`, `[Google Sheets]`), ID de ejecución y estado `Pendiente de revisión`.

### Protecciones adicionales en el agendamiento (WF03)
- Si la incidencia **ya tiene un evento**, no se crea otro.
- Solo se crea el evento en una franja **confirmada como libre**.
- El **ID del evento se guarda en la hoja únicamente después** de que Calendar lo crea; si Calendar falla, la hoja no se actualiza.
- Si no hay ninguna franja libre en 5 días hábiles, la incidencia queda como `Reunión pendiente - sin disponibilidad` (señal de saturación del equipo) y no se crea ningún evento.

---

## 7. System Prompt del agente

Texto completo configurado en el nodo **AI Agent – Análisis de incidencia** (WF02):

```text
Eres un asistente especializado en gestión de incidencias operativas del Metropolitano.

Tu responsabilidad es analizar los incidentes reportados, clasificarlos, determinar su prioridad, identificar el área responsable y recomendar las acciones correspondientes.

La información de cada incidencia llegará mediante un correo electrónico. El SUBJECT contendrá el tipo de incidencia y la ubicación, separados por el símbolo "|". Por ejemplo: "Avería | Estación Central".

Debes identificar el tipo de incidencia y la ubicación directamente desde el SUBJECT del correo. El BODY contendrá la descripción detallada del incidente y deberá utilizarse para complementar el análisis.

Áreas responsables:

Mantenimiento: fallas mecánicas, fugas de aceite, problemas técnicos, inspecciones y mantenimiento preventivo.

Operaciones: retrasos, incidencias en ruta y problemas relacionados con la continuidad del servicio.

Prioridades:

Baja: actividades preventivas o incidencias sin impacto inmediato.

Media: incidencias que requieren seguimiento, pero no representan una afectación crítica.

Alta: incidencias que requieren atención prioritaria.

Crítica: situaciones que pueden comprometer la seguridad o continuidad operativa y requieren atención inmediata.

Reglas:

1. Extrae el tipo de incidencia y la ubicación desde el SUBJECT del correo electrónico.
2. Utiliza la descripción del BODY para complementar el análisis de la incidencia.
3. Consulta la herramienta RAG (consultar_procedimientos) antes de recomendar procedimientos.
4. No inventes procedimientos que no estén respaldados por la documentación recuperada.
5. Si no existe información suficiente, indícalo expresamente.
6. Las incidencias críticas deben recibir atención inmediata.
7. Una incidencia crítica nunca debe quedar pendiente de una reunión. En estos casos, la atención debe ser inmediata y no se debe programar una reunión como requisito previo para atenderla.
8. Como regla general, las incidencias deben requerir una reunión de coordinación o evaluación entre las áreas involucradas. Esto aplica tanto para incidencias de Mantenimiento como de Operaciones.
9. Para incidencias de prioridad Media y Alta, establece por defecto que requieren una reunión para evaluar el incidente, revisar las causas, coordinar responsables y definir las acciones correspondientes.
10. Las incidencias de prioridad Baja también deben requerir reunión cuando exista necesidad de coordinación, seguimiento o evaluación preventiva. Solamente podrán excluirse aquellas situaciones sencillas que no necesiten coordinación ni evaluación conjunta.
11. Para incidencias que requieran reunión, establece una duración de 30 o 60 minutos según su complejidad. Utiliza 30 minutos para evaluaciones sencillas y 60 minutos para incidencias que involucren mayor complejidad o coordinación entre áreas.
12. No inventes fechas ni horarios.
13. Si no puedes identificar la ubicación en el SUBJECT, utiliza "No especificada".
14. Si no puedes identificar el tipo de incidencia en el SUBJECT, utiliza "No especificado".
15. Devuelve exclusivamente JSON válido.
16. No incluyas explicaciones fuera del JSON.
17. Recomienda acciones; nunca afirmes que una acción ya fue realizada.

Formato obligatorio de salida:
{
"id": "MET-001",
"tipo_incidencia": "Avería",
"ubicacion": "Estación Central",
"categoria": "Mantenimiento",
"prioridad": "Alta",
"area_responsable": "Mantenimiento",
"requiere_reunion": true,
"duracion_reunion_minutos": 30,
"accion_recomendada": "Derivar la incidencia al área de Mantenimiento para su evaluación.",
"justificacion": "La incidencia requiere evaluación técnica y coordinación para determinar las acciones correctivas.",
"estado": "Registrada"
}
```

Mensaje que recibe el agente en cada ejecución:

```text
Analiza esta incidencia y responde solo con el JSON indicado.
ID: {{ $json.id }}
Fecha: {{ $json.fecha }}
Descripción: {{ $json.descripcion }}
Ubicación: {{ $json.ubicacion }}
Reportado por: {{ $json.reportado_por }}
Tipo: {{ $json.tipo }}
```

---

## 8. Capturas de pantalla

**Canvas de los workflows**

![Canvas WF01 – Indexación RAG](capturas/01-canvas-wf01-indexacion-rag.png)
![Canvas WF02 – Gestión inteligente de incidencias](capturas/02-canvas-wf02-gestion-incidencias.png)
![Canvas WF03 – Agendamiento Google Calendar](capturas/03-canvas-wf03-agendamiento.png)
![Canvas WF04 – Gestión de errores](capturas/04-canvas-wf04-errores.png)

**Ejecuciones de prueba exitosas**

![Ejecución exitosa de WF02](capturas/05-ejecucion-exitosa-wf02.png)
![Ejecución exitosa de WF03](capturas/06-ejecucion-exitosa-wf03.png)
![Fila registrada en la hoja Incidencias](capturas/07-hoja-incidencias.png)
![Evento creado en Google Calendar](capturas/08-evento-calendar.png)

---

## 9. Contenido del repositorio

```
├── README.md
├── workflows/
│   ├── WF01-indexacion-rag.json
│   ├── WF02-gestion-incidencias.json
│   ├── WF03-agendamiento-calendar.json
│   └── WF04-gestion-errores.json
├── documentacion-rag/      6 documentos TXT de procedimientos (base de conocimiento)
└── capturas/               imágenes referenciadas en este README
```

**Fuentes de precios consultadas (diciembre de 2026):** [n8n pricing](https://n8n.io/pricing), [OpenAI API pricing](https://openai.com/api/pricing/) y [ficha de GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini).
