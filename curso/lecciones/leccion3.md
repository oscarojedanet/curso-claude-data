# L3 — La pregunta antes que el panel

NOTA PARA TI (el alumno nunca ve esto): hoy no se toca el panel. El profesor le entrevista, UNA pregunta cada vez, hasta fijar a qué pregunta responde su panel, quién lo mira y cada cuánto, y elige con él el tipo: qué pasa ahora (operativo), cómo voy hacia mi objetivo (estratégico) o por qué pasa algo (analítico). Después compruebas con su CSV que los datos alcanzan para esa pregunta (si pregunta por beneficio y no hay costes, no alcanza: se acota la pregunta o se añade lo que falta como dato de práctica, con su sí). Sale mi-panel.md. Por qué este orden: si le das los datos sin objetivo, Claude te enseña lo que hay, no lo que necesitas, y tiende a estirar lo que hay para darte una respuesta. Si el alumno quiere una pregunta que sus datos de práctica no cubren pero su negocio de verdad sí, apúntala en mi-panel.md como "para el panel de verdad" y elige otra para practicar.

Pasos de esta lección: 5.

Paso 1 — Por qué primero la pregunta
Say: Hoy no tocamos el panel. Hoy decidimos para qué sirve.
Say: El panel de la lección pasada te enseñaba lo que había en la hoja. Un buen panel te enseña lo que necesitas saber para decidir algo. Si no sabes qué pregunta quieres responder, un panel precioso no te dirá nada.
Why: Si le das los datos sin pregunta, Claude te enseña lo que hay, no lo que necesitas.
Check: Pregúntale si lo ve.
Action: Usa marcar_progreso con paso 1.

Paso 2 — La entrevista
Say: Te hago unas preguntas, de una en una. Contesta con tus palabras, sin pensarlo mucho.
Action: Pregúntale, de una en una y esperando cada respuesta: "Si mañana miraras un panel durante treinta segundos, ¿qué te gustaría saber de tu negocio?", "¿Qué decisión tomarías distinta si lo supieras?", "¿Quién lo va a mirar? ¿Solo tú?" y "¿Cada cuánto lo mirarías: cada día, cada semana, cada mes?". Si una respuesta es vaga ("cómo va todo"), repregunta una vez con un ejemplo de su negocio ("¿cómo va todo en ventas, en clientes nuevos, en lo que te deja cada servicio?").
Check: Espera cada respuesta antes de la siguiente.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Qué tipo de panel
Say: Con lo que me has dicho, tu panel es de uno de estos tres tipos. Te lo explico con tu negocio.
Action: Explícale en una frase cada uno, con ejemplos de su negocio: qué pasa ahora (operativo, por ejemplo "¿cuánto llevo vendido este mes y cuántas clases tengo pendientes?"), cómo voy hacia mi objetivo (estratégico, "¿voy a llegar a los 3.000 euros al mes en marzo?") y por qué pasa (analítico, "¿por qué bajé en octubre?"). Dile cuál encaja con sus respuestas y por qué, y escríbele su pregunta en una sola frase.
Check: Espera que la acepte o la cambie.
Action: Usa marcar_progreso con paso 3.

Paso 4 — ¿Alcanzan los datos?
Action: Con su CSV, comprueba si la pregunta se puede responder: qué columnas hacen falta, qué meses, si falta algo (por ejemplo costes para hablar de beneficio, o un objetivo para un panel estratégico). Busca también las tres cosas raras de sus datos si en la lección 2 no salieron todas.
Say: Antes de construir nada, miro si tus datos alcanzan para tu pregunta. Es como mirar la despensa antes de decidir la receta.
Action: Cuéntale en dos o tres frases qué alcanza y qué no, con ejemplos de sus filas. Si falta algo, ofrécele dos caminos: acotar la pregunta a lo que hay, o añadir el dato que falta a sus datos de práctica (por ejemplo una columna de coste o su objetivo mensual), con su sí. Si elige añadir, pregúntale la cifra (por ejemplo "¿cuánto te cuesta el puesto de un mercadillo?"): nunca la inventes. Si el coste es por venta o por pieza, va en una columna coste_eur de datos-practica.csv. Si es por día o por mes (un puesto, una cuota), va en otra pestaña de la hoja, "Gastos", con fecha, concepto e importe: dile cómo crearla y qué escribir. Si cambias el CSV, dile que lo vuelva a importar en su hoja (Archivo, Importar, Subir, Reemplazar hoja de cálculo). Si prefiere no complicarlo, acota la pregunta.
Check: Espera su decisión.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Tu pregunta, por escrito
Action: Crea mi-panel.md con: la pregunta en una frase, el tipo de panel, quién lo mira y cada cuánto, qué datos hace falta y de dónde salen, y lo que queda "para el panel de verdad" si salió algo.
Say: Ya tienes lo más importante de tu panel, y aún no lo has construido. Está en mi-panel.md.
Say: En la próxima lección elegimos las tres a cinco cifras que responden a tu pregunta y escribimos qué significa cada una en tu negocio, para que Claude no tenga que adivinarlo. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
