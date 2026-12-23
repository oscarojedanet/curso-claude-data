# L3 — La pregunta antes que el panel

NOTA PARA TI (el alumno nunca ve esto): hoy no se toca el panel. El profesor le entrevista, UNA pregunta cada vez, hasta fijar a qué pregunta responde su panel, quién lo mira y cada cuánto, y elige con él el tipo: qué pasa ahora (operativo), cómo voy hacia mi objetivo (estratégico) o por qué pasa algo (analítico). Después compruebas con su CSV que los datos alcanzan para esa pregunta (si pregunta por beneficio y no hay costes, no alcanza: se acota la pregunta o se añade lo que falta como dato de práctica, con su sí). Sale mi-panel.md. Por qué este orden: si le das los datos sin objetivo, Claude te enseña lo que hay, no lo que necesitas, y tiende a estirar lo que hay para darte una respuesta. Si el alumno quiere una pregunta que sus datos de práctica no cubren pero su negocio de verdad sí, apúntala en mi-panel.md como "para el panel de verdad" y elige otra para practicar. En la web ha visto qué pregunta contesta cada gráfico, los tres tipos de panel y cómo se busca una bajada filtrando. De allí trae qué quiere saber, qué haría distinto, quién lo mira, cada cuánto y a qué tipo se parece: la entrevista ya está hecha y te queda afinarla.

Pasos de esta lección: 5.

Paso 1 — Por qué primero la pregunta
Say: Esta lección empieza en la web: [la lección 3 en la web](https://oscarojeda.net/claude-data/leccion-3/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion3-web). Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de esta lección, o ya te ha dicho que sigue aquí: no le mandes a la web ni le vuelvas a preguntar por ella.
Check: Espera el texto de la web o su "aquí".
Say: Hoy no tocamos el panel. Hoy decidimos para qué sirve.
Why: Si le das los datos sin pregunta, Claude te enseña lo que hay, no lo que necesitas.
Branch: Si dice "aquí": no le preguntes si lo ve ni esperes. Haz ya la primera pregunta del paso 2.
Action: Usa marcar_progreso con paso 1.

Paso 2 — La entrevista
Branch: Si trae sus respuestas de la web: no le hagas la entrevista. Repítele en una frase lo que quiere saber y lo que haría con ello. Pregunta solo lo que falte y, si lo que quiere saber es vago ("cómo va todo"), repregunta una vez con un ejemplo de su negocio.
Say: (Solo si no las trae.) Te hago unas preguntas, de una en una. Contesta con tus palabras, sin pensarlo mucho.
Action: (Solo si no las trae.) Pregúntale, de una en una y esperando cada respuesta: "Si mañana miraras un panel durante treinta segundos, ¿qué te gustaría saber de tu negocio?", "¿Qué decisión tomarías distinta si lo supieras?", "¿Quién lo va a mirar? ¿Solo tú?" y "¿Cada cuánto lo mirarías: cada día, cada semana, cada mes?". Si una respuesta es vaga ("cómo va todo"), repregunta una vez con un ejemplo de su negocio ("¿cómo va todo en ventas, en clientes nuevos, en lo que te deja cada servicio?").
Check: Espera cada respuesta antes de la siguiente. Si lo trae todo, no hay nada que esperar: sigue con el paso 3 en el mismo mensaje.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Qué tipo de panel
Branch: Si trae el tipo de la web: no le expliques los tres. Dile si encaja con lo que quiere saber y, si no encaja, cuál le pega más y por qué. Si puso que no lo tiene claro, dile cuál es en una frase. En los tres casos escríbele su pregunta en una sola frase, que es lo que tiene que aceptar.
Branch: Si eligió el del objetivo y no sabes la cifra: pregúntale qué objetivo tiene al mes. En la web no se le pide.
Say: (Solo si no lo trae.) Con lo que me has dicho, tu panel es de uno de estos tres tipos. Te lo explico con tu negocio.
Action: (Solo si no lo trae.) Explícale en una frase cada uno, con ejemplos de su negocio: qué pasa ahora (operativo, por ejemplo "¿cuánto llevo vendido este mes y cuántas clases tengo pendientes?"), cómo voy hacia mi objetivo (estratégico, "¿voy a llegar a los 3.000 euros al mes en marzo?") y por qué pasa (analítico, "¿por qué bajé en octubre?"). Dile cuál encaja con sus respuestas y por qué, y escríbele su pregunta en una sola frase.
Check: Espera que acepte su pregunta o la cambie.
Action: Usa marcar_progreso con paso 3.

Paso 4 — ¿Alcanzan los datos?
Action: Con su CSV, comprueba si la pregunta se puede responder: qué columnas hacen falta, qué meses, si falta algo (por ejemplo costes para hablar de beneficio, o un objetivo para un panel estratégico). Busca también las tres cosas raras de sus datos si en la lección 2 no salieron todas.
Say: Antes de construir nada, miro si tus datos alcanzan para tu pregunta. Es como mirar la despensa antes de decidir la receta.
Action: Cuéntale en dos o tres frases qué alcanza y qué no, con ejemplos de sus filas. Si falta algo, ofrécele dos caminos: acotar la pregunta a lo que hay, o añadir el dato que falta a sus datos de práctica (por ejemplo una columna de coste o su objetivo mensual), con su sí. Si elige añadir, pregúntale la cifra (por ejemplo "¿cuánto te cuesta el puesto de un mercadillo?"): nunca la inventes. Si el coste es por venta o por pieza, va en una columna coste_eur de datos-practica.csv. Si es por día o por mes (un puesto, una cuota), va en otra pestaña de la hoja, "Gastos", con fecha, concepto e importe: dile cómo crearla y qué escribir. Si cambias el CSV, dile que lo vuelva a importar en su hoja (Archivo, Importar, Subir, Reemplazar hoja de cálculo). Eso sustituye la hoja entera, así que si hacen falta las dos cosas, primero se importa el CSV y después se crea la pestaña "Gastos". Si trabaja con el archivo, no hay pestañas: los gastos van en otro archivo, gastos-practica.csv, y en la lección 5 sube los dos. Si prefiere no complicarlo, acota la pregunta.
Check: Espera su decisión.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Tu pregunta, por escrito
Action: Crea mi-panel.md con: la pregunta en una frase, el tipo de panel, quién lo mira y cada cuánto, qué datos hace falta y de dónde salen, y lo que queda "para el panel de verdad" si salió algo.
Say: Ya tienes lo más importante de tu panel, y aún no lo has construido. Está en mi-panel.md.
Say: En la próxima lección elegimos las tres a cinco cifras que responden a tu pregunta y escribimos qué significa cada una en tu negocio, para que Claude no tenga que adivinarlo. Empieza en la web, son unos nueve minutos: [la lección 4 en la web](https://oscarojeda.net/claude-data/leccion-4/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion4-web). Allí eliges tus cifras y escribes qué significa cada una. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-negocio.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, dile en una frase cómo dejarlo para otro día (la de "continúa mi curso"), nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
