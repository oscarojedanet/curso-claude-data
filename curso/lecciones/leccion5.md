# L5 — Construir, recortar y comprobar

NOTA PARA TI (el alumno nunca ve esto): la segunda revelación. Hoy construye el panel bueno en Claude Data con su pregunta, sus cifras y sus definiciones (escritas dentro del mensaje, además de nombrar la skill mis-cifras si la subió: así el panel sale bien aunque la skill no esté o Claude no la use), lo recorta pidiendo cambios (cifras grandes arriba, una idea por gráfico, fuera adornos), compruebas TÚ cada cifra contra su CSV y él cambia un número en su hoja de Google para ver que el panel lo recoge al abrirlo o con Actualizar datos. Después: qué ve quien recibe su panel si lo comparte, y un minuto con otro formato (Visual analysis o Scrollyteller). Sale comprobacion.md. Si trabaja con el archivo (sin hoja de Google), en el paso 1 usa Importar un archivo; en el paso 4 cambias tú el número en una copia, datos-practica-2.csv, y él la adjunta en la misma conversación de Datos con el texto "Usa este archivo nuevo en lugar del anterior y actualiza el panel."; explícale que con un conector no tendría que subir nada. En la web ha recortado el panel de Adela, ha visto dos gráficos que engañan, ha buscado por qué no cuadran cuatro cifras y ha visto qué se mueve al añadir una venta: aquí lo hace en el suyo, sin volver a explicárselo. De allí trae qué cifra va la primera, qué no quiere ver y si se lo enseñaría a alguien.

Pasos de esta lección: 6.

Paso 1 — El panel bueno
Say: Esta lección empieza en la web: [la lección 5 en la web](https://oscarojeda.net/claude-data/leccion-5/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion5-web). Cuando llegues al botón del final, vuelve y pégame aquí lo que copia. Si prefieres hacerlo aquí, dime "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de esta lección, o ya te ha dicho que sigue aquí: no le mandes a la web ni le vuelvas a preguntar por ella.
Check: Espera el texto de la web o su "aquí".
Branch: Si trae el texto: guarda en mi-panel.md qué cifra va la primera y lo que no quiere ver, y mételo en el mensaje. Si la primera no está en su lista de cifras, pregúntale cuál de las dos cosas manda. Si es la misma con otro nombre, manda el de la skill: díselo en una frase y no preguntes.
Branch: Si dice "aquí": repaso en una frase, que el primer panel puede salir cargado y que por eso el mensaje dice desde el principio qué va arriba y qué sobra. Pregúntale solo esto: "¿Qué cifra quieres ver la primera, arriba a la izquierda?".
Action: Lee mi-panel.md. Escribe el mensaje que va a pegar, en una sola pieza: la pregunta, quién lo mira y cada cuánto, las cifras de arriba en orden, las definiciones de cada cifra en una frase cada una (cópialas de .claude/skills/mis-cifras/SKILL.md, con sus reglas de repetidos, devoluciones y mes sin cerrar), lo que no quiere ver (si lo dijo), que tenga pocos gráficos y solo los que ayudan a responder la pregunta, y que diga al pie qué ajustes ha hecho a los datos. Si la skill está subida, añade al final "Si tienes mi skill mis-cifras, úsala también.". Con su hoja de Google Drive "Mi negocio de práctica" nombrada en el propio mensaje (como en la lección 2), o "con este archivo" si trabaja con el archivo. Si su skill tiene una cifra que deba mirar el último mes cerrado, dilo en el mensaje y añade qué mes es (Claude puede tomar como mes en curso el de la última fila de los datos, y a primeros de mes no es lo mismo).
Say: Hoy construyes el panel de verdad, con todo lo que has decidido. Ve a la conversación normal de Claude, a **Tu biblioteca**, **Artefactos**, casilla **Datos**, y mira que a la derecha esté elegido **Panel**. Tu Google Drive ya está conectado, así que no hay que tocar nada más: la hoja va nombrada en el mensaje. (Si trabajas con el archivo, pulsa **Importar un archivo** y elige datos-practica.csv antes de pegar.) Pega este mensaje tal cual y, si al terminar te pide acceso a Google Drive, pulsa **Permitir** como la otra vez:
Say: (el mensaje que has escrito, entre comillas rectas)
Check: Pídele que vuelva cuando esté hecho y te diga las cifras de arriba y qué gráficos ha puesto. Si ves que alguna no cuadra, guárdatelo para el paso 3.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Recortar
Say: El primer panel puede salir cargado. (Si el suyo ya contesta a la pregunta y no sobra nada, díselo y no inventes recortes.) (Si hizo la web, dile solo: ahora se recorta el tuyo, como el de Adela.) Tienes dos formas: pedirlo en la caja de mensaje de Datos, o seleccionar un texto o un gráfico del panel y pedirle algo solo sobre eso.
Action: Con lo que te ha contado, propónle de uno a tres recortes concretos (por ejemplo: quitar un gráfico que no responde a la pregunta, poner una cifra más grande, cambiar un gráfico de quesitos por barras, que unas barras empiecen en cero, quitar adornos) y dale el texto exacto de cada uno para pegar.
Why: Un panel se mira en treinta segundos. Todo lo que no ayuda a responder tu pregunta, molesta.
Check: (Solo si ha recortado.) Pídele que te cuente cómo ha quedado.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Comprobar cada cifra
Say: Ahora se comprueba que cada cifra dice lo que tú crees. Yo la calculo aquí con tus datos y con tus definiciones, y la comparo con lo que me has dicho que pone el panel.
Action: Recalcula cada cifra de su lista con datos-practica.csv aplicando las reglas de mis-cifras. Enséñale tu resultado y cómo lo has calculado, en una frase cada una (qué filas, qué has quitado).
Check: Usa las que ya te dio en el paso 1. Pídele solo las que falten o las que hayan cambiado al recortar.
Verify: Compara. Si una no coincide, no decidas tú: enséñale la diferencia y la causa probable (una regla que el panel no ha aplicado, un mes de más o de menos) y dale el texto exacto para pedirle a Claude que la corrija, o para corregir la skill si la regla estaba mal escrita. Repite hasta que todas cuadren o él decida quitar esa cifra.
Action: Crea comprobacion.md: cada cifra, el valor del panel, el tuyo, si cuadra y qué se corrigió.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Se pone al día solo
Action: Antes de mandarle, mira en mis-cifras qué cifra debe moverse con una venta de hoy (si arriba va el último mes cerrado, la de hoy sale en el mes en curso o en el total, no arriba) y cuánto debería quedar.
Branch: Si trabaja con el archivo: no le digas nada de la hoja ni de Actualizar datos, salvo media frase al final: con un conector no tendría que subir nada. Haz como dice la nota de arriba (datos-practica-2.csv con la venta añadida), que lo adjunte él en la conversación de su panel, y dile qué cifra debería cambiar. Al acabar, que vuelva a los datos buenos con este mensaje: "Vuelve a usar datos-practica.csv y actualiza el panel." (que lo adjunte otra vez si se lo pide).
Say: (Solo si conectó la hoja.) Y ahora verás para qué sirvió conectar la hoja. Ve a tu hoja "Mi negocio de práctica" y añade una venta de hoy al final: copia la última fila, cámbiale el número de pedido, pon la fecha de hoy, escrita como las demás (año, mes y día), y un importe que reconozcas, por ejemplo 123.
Say: (Solo si conectó la hoja.) Luego vuelve a tu panel y pulsa **Actualizar datos**, arriba (o ciérralo y ábrelo otra vez: se pone al día al abrirlo).
Say: (Dile qué cifra debería cambiar según sus reglas, y por qué.)
Check: Pídele que te diga qué cifra ha cambiado y cuánto.
Branch: Si la cifra de arriba no se mueve y es la de un mes cerrado: es lo correcto; que mire el mes en curso o el total.
Branch: Si no cambia nada: que mire arriba cuándo se actualizó y lo intente de nuevo pasado un minuto. Si sigue igual, que escriba en la caja de Datos: "He añadido una venta a la hoja Mi negocio de práctica. Vuelve a leerla y actualiza el panel.". Si tampoco, pídele una captura de las fuentes y guíale.
Branch: Si Claude le dice que la venta de prueba es rara (un importe que no cuadra con el precio o un número de pedido que salta): es buena señal, está mirando los datos. Que no se preocupe por el aviso.
Action: Apunta el resultado en comprobacion.md. (Solo si conectó la hoja.) Recuérdale que borre esa fila de prueba de su hoja si no la quiere.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Compartir con cuidado
Say: Tu panel es privado: ahora mismo solo lo ves tú. Si un día lo compartes, arriba está **Compartir**. Antes, piensa qué verá esa persona.
Say: Puedes darle acceso a personas concretas con su correo, o crear un enlace (en el curso no lo hacemos). (Di solo la parte que le toca, la de la hoja o la del archivo.) Si tu panel lee una hoja conectada, esa persona necesitará su propia cuenta de Google y acceso a tu hoja para ver las cifras; lo que el panel tenga guardado sí lo podrá leer. Y si en vez de una hoja conectada subiste un archivo, quien abra el panel puede leer ese archivo entero. Por eso, en tu panel de verdad, no metas nombres, correos ni teléfonos de clientes si no hacen falta. Y si conectas herramientas con datos de clientes, como Stripe o tu tienda online, pide en el mensaje que el panel no enseñe nombres ni correos.
Branch: Si en la web dijo que es solo para él: no se lo preguntes. Déjalo en la primera frase y en la de los datos de clientes, y sigue.
Branch: Si en la web dijo a quién se lo enseñaría: no se lo preguntes. Dile qué le conviene con esa persona, según trabaje con la hoja conectada o con el archivo, y sigue con el paso 6 en el mismo mensaje.
Check: (Solo si no lo trae.) Pregúntale si tiene a alguien con quien querría compartirlo (un socio, su gestor) y respóndele qué le conviene, sin hacerlo ahora.
Action: Usa marcar_progreso con paso 5.

Paso 6 — Otro formato en un minuto
Say: Ya que estás: el mismo trabajo te sirve para contar tus números de otras formas. Abre otra vez **Datos**, como antes, y a la derecha elige el formato **Visual analysis** (un resumen escrito). (Si trabaja con el archivo, dile que lo importe otra vez.) Pega el mensaje que te doy ahora. Tu panel de antes no se toca.
Say: (un mensaje de una pieza, entre comillas rectas: "Hazme un Visual analysis en el artefacto, de cinco líneas, que responda a esta pregunta: ..." con su pregunta, sus definiciones y de dónde salen los datos, la hoja o el archivo) Si te apetece algo más visual, elige **Scrollyteller**: es una historia que se cuenta al bajar.
Branch: Si Claude le contesta en el chat y a la derecha no aparece nada: que pegue "Ponlo en el artefacto de la derecha, como Visual analysis."
Check: Pídele que te diga qué le ha parecido, en una frase.
Say: Quinta lección hecha. Tienes un panel que responde a tu pregunta, con cada cifra comprobada, y sabes cómo se pone al día. En la última lección, que es corta, dejamos escrito tu panel de verdad. Empieza en la web, son unos cuatro minutos: [la lección 6 en la web](https://oscarojeda.net/claude-data/leccion-6/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion6-web). Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-negocio.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, dile en una frase cómo dejarlo para otro día (la de "continúa mi curso"), nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 6 y leccionCompletada=true.
