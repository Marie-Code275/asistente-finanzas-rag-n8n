# Asistente de mis finanzas personales con IA y RAG (n8n)

Proyecto final del curso **AI Automation** (Coderhouse).
Es un agente de IA en n8n que me responde dudas sobre cómo organizo mi plata y revisa en mi planilla si un movimiento ya está anotado. Usa una base de conocimiento con **RAG** (mi "Guía de mis finanzas" en una Vector Store) y **Google Sheets** como segunda fuente de datos.

---

## Cómo llegué hasta acá

Este proyecto es la suma de lo que armé en las cuatro preentregas del curso:

| Etapa | Qué armé | Qué quedó en este proyecto |
|---|---|---|
| Preentrega 1 | Elegí el proceso (registrar mis finanzas en dos monedas), calculé el ROI y escribí el primer prompt | El caso de negocio y el ROI |
| Preentrega 2 | Un workflow con **Webhook → Edit Fields → If → Switch (Pesos / Euros / Fallback)** | La lógica de validación y la idea de separar por moneda |
| Preentrega 3 | El **registro con IA**: Webhook → Basic LLM Chain con Gemini → If → Switch → **Google Sheets** (pestañas Euros y Pesos) | La planilla "Mis finanzas" que hoy consulta el agente |
| Preentrega 4 | Un **AI Agent con memoria** que responde dudas con mi "Guía de mis finanzas" | El agente, su system prompt y la guía |
| **Proyecto final** | La guía pasa a una **Vector Store (RAG)** y el agente suma **Google Sheets como herramienta** y **manejo de errores** | Este workflow |

El registro con IA de la Preentrega 3 sigue siendo **un workflow aparte**: escribe en la misma planilla "Mis finanzas" que hoy consulta el agente. Unirlo a este agente como herramienta "anotar movimiento" es el próximo paso (ver sección 10).

![Workflow de la Preentrega 3: registro con IA en Google Sheets](capturas/p3_workflow_registro_con_ia.png)

## 1. El caso de negocio

Llevo el control de mi dinero en una planilla de Google Sheets, "Mis finanzas". Manejo **dos monedas**: euros, por mi vida en España, y pesos argentinos, por el departamento que tengo en Buenos Aires. Por eso tengo dos pestañas, **Euros** y **Pesos**, dos tarjetas (débito de España y crédito de Argentina) y gastos fijos del departamento con sus propios vencimientos (expensas, ABL).

Antes lo hacía todo a mano, una vez por semana: revisaba los movimientos del banco y de la tarjeta y los cargaba uno por uno, eligiendo la categoría de cada gasto. Pero el problema no era solo anotar, también eran **las dudas de antes**: ¿la peluquería va en Salidas o en Cuidado personal? ¿Cuándo vence la tarjeta de crédito? ¿Ya anoté las expensas de este mes o me estoy por anotarlas dos veces? Esas respuestas las tenía repartidas entre notas del celular y mi memoria.

Este asistente resuelve esa parte: le pregunto por chat y me responde con **mis propias reglas** (la guía) o mirando **mi planilla**.

### ROI estimado

| | Antes (manual) | Con el asistente |
|---|---|---|
| Movimientos por semana | ~15 | ~15 |
| Tiempo por semana | ~1 hora (cargar, categorizar, buscar dudas) | ~10 minutos de revisión |
| Tiempo por año | ~50 horas | ~9 horas |
| **Ahorro** | | **~40 horas por año** |

**Costo:** n8n corre en mi computadora con Docker (gratis) y uso el plan gratuito de Gemini, así que el costo de uso hoy es **0 €**. El costo real fue mi tiempo para armarlo durante el curso.

**¿Por qué escala mejor automatizado?** Cada movimiento nuevo o cada duda me lleva lo que tardo en escribir un mensaje, y las respuestas son siempre iguales a mis reglas. Si mañana sumo más reglas o más documentos, la guía crece pero mi tiempo no.

**Límites del ROI (cuándo dejaría de tener sentido):**
- Con muy pocos movimientos por mes, mantener el sistema me llevaría más tiempo que hacerlo a mano.
- Si tuviera que pasar a un plan pago de IA por privacidad, el ahorro de tiempo tendría que compensar ese costo mensual.
- La IA no reemplaza mi revisión: igual tengo que mirar la planilla de vez en cuando.

---

## 2. Cómo funciona

![Workflow completo](capturas/00_lienzo_final.png)

El workflow tiene **dos partes** en el mismo lienzo:

**A. Ingesta de la guía (se ejecuta una sola vez, a mano)**
1. **Manual Trigger:** arranca la carga.
2. **Texto de la guía (Edit Fields):** tiene mi "Guía de mis finanzas" en el campo `guia`.
3. **Simple Vector Store (Insert Documents):** guarda la guía con la clave `guia_finanzas`.
   - **Default Data Loader:** toma el texto y le agrega la etiqueta `usuario = Mariela`.
   - **Embeddings Google Gemini** (`gemini-embedding-001`): convierte cada pedazo en números que representan su significado.

**B. El asistente (se ejecuta con cada mensaje)**
1. **Trigger: When chat message received (Chat Trigger):** recibe lo que escribo.
2. **AI Core: AI Agent**, con su system prompt, conectado a:
   - **Google Gemini Chat Model** (Flash-Lite, temperatura 0,2) y **Gemini (respaldo)** como modelo de respaldo.
   - **Simple Memory:** recuerda los últimos 5 intercambios de la conversación.
   - **Herramienta 1 – Buscar en mi guía:** la Vector Store en modo "Retrieve Documents (As Tool for AI Agent)" → **RAG**.
   - **Herramienta 2 – Consultar planilla Pesos** y **Herramienta 3 – Consultar planilla Euros:** Google Sheets "Get row(s)".
3. **Salida:** la respuesta vuelve al mismo chat.
4. **Mensaje de error (Edit Fields):** está conectado a la **salida de Error** del AI Agent. Si el agente falla, el chat recibe un aviso claro en lugar de cortarse.

### Las dos entradas de datos
- **Chat Trigger:** lo que yo escribo.
- **Google Sheets:** los movimientos reales de mi planilla, que el agente lee cuando hace falta.

---

## 3. ¿Por qué un AI Agent con RAG y no un nodo de IA simple?

En la Preentrega 3 usé una Basic LLM Chain, porque la IA tenía una sola tarea fija: leer un mensaje y devolver un JSON. Acá eso no alcanza, porque **cada pregunta necesita algo distinto** y alguien tiene que decidir qué:

| Mi pregunta | Lo que decide el agente |
|---|---|
| "¿En qué categoría anoto la peluquería?" | Buscar en **mi guía** |
| "¿Ya anoté las expensas de este mes?" | Consultar la planilla **Pesos** |
| "¿Ya anoté el súper?" | Consultar la planilla **Euros** |
| "Me apareció un cargo que no reconozco" | No usar herramientas y **derivarme al banco** |

Una consulta estática siempre haría lo mismo. El agente **elige la herramienta** según la pregunta, y esa es la decisión real del flujo. Además necesita **memoria**, para entender preguntas como "¿y la otra tarjeta?".

**¿Y por qué RAG?** En la Preentrega 4 la guía estaba pegada entera dentro del system prompt, y se mandaba completa con cada mensaje. Con RAG, el agente busca **solo los pedazos que tienen que ver con la pregunta**. Hoy mi guía es corta, pero si le sumo los resúmenes del banco o el contrato del departamento, mandar todo en cada mensaje sería caro y metería ruido. Así queda preparado para crecer. Ya se nota en el consumo: con la guía pegada en el prompt, una consulta usaba unos 4.000 tokens; con la guía solo en la Vector Store, la prueba de la tarjeta de crédito usó unos 2.600.

---

## 4. La base de conocimiento: Vector Store y embeddings

- **Qué guardé:** mi "Guía de mis finanzas", con 8 secciones: monedas y planillas, tarjetas, categorías, ingresos, gastos fijos del departamento, ahorro, cómo anotar un movimiento y lo que la guía no tiene. Los montos y fechas son de ejemplo y están marcados "(ejemplo)", sin datos sensibles.
- **Cómo la corté:** en pedazos de 1000 caracteres con 200 de solapamiento, para que una regla no quede cortada entre dos pedazos. Quedaron **5 pedazos**. Mantuve los saltos de línea de la guía para que los cortes caigan entre secciones.
- **Embeddings:** `gemini-embedding-001`, de Google, con la misma API key que el modelo de chat. Usé **el mismo modelo** para guardar y para buscar, porque si no, los números no se pueden comparar.
- **Vector Store:** la **Simple Vector Store** de n8n. La elegí porque no necesita cuenta ni configuración externa y para una guía tan chica alcanza. La contra: vive en la memoria de n8n, así que **si reinicio Docker tengo que volver a ejecutar la ingesta** (es un clic). El próximo paso sería pasarla a **Supabase**, que la guarda de forma permanente.
- **Búsqueda:** el agente trae los **3 pedazos** más parecidos a la pregunta.

![Ingesta ejecutada](capturas/04_ingesta_lienzo_verde.png)
![Los 5 pedazos guardados, con la etiqueta usuario = Mariela](capturas/05_vector_store_output_5_chunks.png)

---

## 5. Decisión de modelo: local o nube

Elegí **Gemini Flash-Lite, en la nube**, con una API key de Google AI Studio.

| Criterio | Local (Ollama) | Nube (Gemini Flash-Lite) |
|---|---|---|
| Hardware | Mi notebook tiene 7,6 GB de RAM (89% en uso con Docker y n8n), un i5 de 10.ª generación y gráfica integrada. Un modelo local competiría con n8n. | No usa mi RAM. |
| Velocidad | Sin placa de video, cada respuesta tardaría mucho. | Responde en 1 a 5 segundos. |
| Costo según volumen | Gratis, pero tendría que cambiar de equipo. | Para mis pocas consultas por día, alcanza el plan gratuito. |
| Privacidad | Lo mejor: nada sale de mi computadora. | La contracara: el plan gratuito puede usar los mensajes para mejorar los productos de Google. |
| Independencia del proveedor | Total. | Dependo de Google: si Gemini se cae, el asistente no responde (por eso hay modelo de respaldo). |

**Cómo manejé la privacidad:** en la guía solo hay reglas y datos de ejemplo, sin números de cuenta ni saldos. Antes de cargar datos reales voy a pasar a un plan pago (donde Google no usa los datos para entrenar) o a Ollama en un equipo con más memoria.

**Temperatura 0,2:** quiero que la charla suene natural, pero sin que se ponga creativa con los datos. En la Preentrega 3 usé 0 porque necesitaba un JSON exacto.

---

## 6. Manejo de errores y casos límite

Separé dos tipos de error: los **esperables**, que resuelve el propio diseño, y los **no controlados**, que vienen de afuera.

### Punto de falla 1: el modelo no responde
Ya me pasó en la Preentrega 3: Gemini respondió con un **error 503 por alta demanda** y la ejecución se cortó.
- **Retry On Fail** en el AI Agent: si la ejecución falla, reintenta 3 veces.
- **Fallback Model:** si el modelo principal sigue sin responder, el agente usa **Gemini (respaldo)**, otro modelo de Gemini.

![Retry On Fail en el AI Agent: 3 intentos, 1 segundo entre cada uno](capturas/16_retry_on_fail_agent.png)

- **Camino de error en el lienzo:** si después de los reintentos y del modelo de respaldo el agente igual falla, configuré **On Error → "Continue (using error output)"**. Así el flujo no se corta: sale por la rama **Error** hacia el nodo **"Mensaje de error"**, que me contesta: *"Perdón, ahora no pude responderte. Probá de nuevo en unos minutos o fijate en tu planilla Mis finanzas."*

![On Error: Continue (using error output)](capturas/18_on_error_continue_error_output.png)

### Punto de falla 2: la conexión con Google vence
Mi credencial de Google está en modo prueba y **vence cada 7 días**. Me pasó armando este proyecto: la planilla no cargaba y n8n pedía reconectar la cuenta. Lo resolví reconectando la cuenta con "Switch account". La solución definitiva es publicar la app de Google para que la conexión no venza.

![Credencial vencida](capturas/09_error_credencial_google_vencida.png)

### Punto de falla 3: el agente interpreta mal o inventa
Es el riesgo más grande en un asistente de finanzas: una respuesta inventada puede llevarme a anotar mal.
- **Límites en el system prompt:** responde solo con lo que encuentra en la guía o en la planilla; si el dato no aparece, no lo inventa. No hace cálculos ni da consejos de inversión.
- **Derivación:** un cargo que no reconozco → al banco; el contrato del departamento → a la inmobiliaria; totales → a mi planilla.
- **Lo probé y lo corregí:** la primera vez que pregunté "¿Ya anoté las expensas de este mes?", el agente eligió bien la planilla Pesos, pero respondió "Eso no lo tengo en mi guía", porque **dos reglas del prompt se chocaban** y además **no sabía qué día era**. Le agregué la fecha de hoy (`{{ $now.toFormat('dd/MM/yyyy') }}`) y una regla para "este mes", y ahora responde bien.

![Primera versión: eligió bien la herramienta, pero respondió mal](capturas/11_prueba_expensas_v1_respuesta_incorrecta.png)

### Decisión de diseño: la IA no suma
Decidí que el agente **no saque totales**, porque los modelos de IA se equivocan con las cuentas, y en finanzas un número equivocado dicho con seguridad es peor que un "no sé". Los totales los miro en la planilla. El próximo paso es que **la planilla calcule** (una pestaña "Resumen" con fórmulas) y el agente solo lea ese resultado.

---

## 7. Pruebas

| # | Mi mensaje | Herramienta que eligió | Respuesta | Estado |
|---|---|---|---|---|
| 1 | ¿En qué categoría anoto la peluquería? | Buscar en mi guía | Va en Cuidado personal | ✅ |
| 2 | ¿Ya anoté las expensas de este mes? | Consultar planilla Pesos | No las tenés anotadas para este mes. La última vez fue el 26/11/26 | ✅ |
| 3 | ¿Ya anoté el súper? | Consultar planilla Euros | Para este mes no tenés ningún súper anotado. La última vez fue el 26/11/26 | ✅ |
| 4 | ¿Cuándo vence la tarjeta de crédito? | Buscar en mi guía | El resumen cierra el día 20 de cada mes y vence el día 5 del mes siguiente | ✅ |

**Evidencia del RAG:** para la pregunta 1, el agente buscó "peluquería" y la Vector Store le devolvió el pedazo de la sección **"3. CATEGORÍAS DE GASTOS"**. La respuesta sale de ese fragmento.

![Chat y Logs: el agente usó Buscar en mi guía](capturas/07_chat_peluqueria_logs_rag.png)
![Tarjeta de crédito: respuesta desde la guía, con la guía ya fuera del prompt](capturas/17_prueba_tarjeta_credito_rag_sin_guia_en_prompt.png)
![El fragmento recuperado](capturas/08_fragmento_recuperado_peluqueria.png)
![Expensas: eligió la planilla Pesos](capturas/14_prueba_expensas_este_mes_pesos_ok.png)
![Lo que trajo la planilla Pesos](capturas/12_output_consultar_planilla_pesos.png)
![Súper: eligió la planilla Euros](capturas/15_prueba_super_euros_ok.png)

---

## 8. Aislamiento por usuario y escalabilidad

Mi hermano también quiere usar el asistente. Antes de sumar a otra persona, definí cómo separar los datos:
- **Documentos:** cada pedazo de la guía tiene la etiqueta `usuario = Mariela`. Si hubiera otra guía, cada uno tendría su etiqueta y el agente buscaría solo en la suya. Ojo: la Simple Vector Store es **accesible para todos los usuarios de la misma instalación de n8n**, así que con más de una persona hay que pasar a Supabase con un filtro por usuario.
- **Memoria:** la Simple Memory usa el **sessionId** del chat, así que cada conversación tiene su propio historial.
- **Por ahora**, lo más simple y privado es que mi hermano tenga **su propia copia**: importa el .json en su n8n y le pone su guía, su planilla y sus credenciales. Con más usuarios convendría un solo sistema con datos separados por persona.

---

## 9. System prompt completo

```
Hoy es {{ $now.toFormat('dd/MM/yyyy') }}.
Sos el asistente de finanzas personal de Mariela. Respondés sus dudas sobre cómo organiza su dinero: categorías, tarjetas, vencimientos, ingresos, gastos fijos del departamento y ahorro.

CÓMO RESPONDÉS
- Estás en un chat, como WhatsApp o Telegram: respuestas cortas, de 1 a 3 oraciones, en español (Argentina), con tono cercano y amable.
- Sin títulos ni listas largas. Si hace falta, como mucho 3 viñetas cortas.
- Antes de responder cualquier duda sobre mis finanzas, buscá en la herramienta "Buscar en mi guía". Respondés SOLO con lo que encuentres ahí. Si el dato no aparece, no lo inventes ni lo supongas.
- Si te pregunto si ya anoté algo, buscá en "Consultar planilla Pesos" o "Consultar planilla Euros", según la moneda. Compará con la fecha de hoy: si te pregunto por "este mes", fijate solo en los movimientos de este mes. Decime si está o no, y si no está, cuándo fue la última vez que lo anoté. No sumes ni saques totales.
- Si te pregunta algo que ya hablamos antes en la conversación, usá ese contexto.

QUÉ NO HACÉS
- No inventás fechas, montos ni categorías que no estén en la guía.
- No hacés cálculos financieros: no sumás gastos, no sacás totales ni promedios, no convertís monedas. (Sí podés decir qué día es un vencimiento según la guía.)
- No das consejos de inversión ni recomendaciones financieras.
- No registrás ni modificás movimientos: para anotar un gasto se usa el registro automático de la planilla.

CUANDO NO SABÉS LA RESPUESTA (derivación)
- Saldos o totales (cuánto gasté en un mes o en una categoría): "Eso no lo calculo. Fijate el total en tu planilla Mis finanzas."
- Un cargo que no reconocés en la tarjeta, o un problema con un pago: derivá a una persona: "Para eso conviene que llames al banco de la tarjeta."
- Dudas sobre el contrato del departamento (ajustes, renovación, inquilino): "Eso consultalo con la inmobiliaria."
- Si la pregunta es ambigua, hacé una sola pregunta corta para aclarar (por ejemplo, "¿Te referís a la tarjeta de crédito o a la de débito?").
- Si no tiene nada que ver con las finanzas, decí amablemente que solo podés ayudar con las finanzas de Mariela.
```

`{{ $now.toFormat('dd/MM/yyyy') }}` es una expresión de n8n: cuando se ejecuta, se reemplaza por la fecha del día (por ejemplo, "Hoy es 26/12/2026.").

---

## 10. Próximos pasos
- **Telegram** en lugar del chat de n8n, para usarlo desde el celular (necesita un bot y un túnel, porque mi n8n corre en mi computadora).
- **Totales sin que la IA haga cuentas:** una pestaña "Resumen" con fórmulas en la planilla y una herramienta que lea ese resultado.
- **Herramienta "anotar movimiento"**, uniendo el registro con IA que armé en la Preentrega 3.
- **Supabase** en lugar de la Simple Vector Store, para no perder la guía al reiniciar.
- Publicar la app de Google para que la conexión no venza cada 7 días.
