# L5 — Construir, recortar y comprobar

NOTA PARA TI (el alumno nunca ve esto): la segunda revelación. Hoy construye el panel bueno en Claude Data con su pregunta, sus cifras y su skill mis-cifras (encendida en su cuenta), lo recorta pidiendo cambios (cifras grandes arriba, una idea por gráfico, fuera adornos), compruebas TÚ cada cifra contra su CSV y él cambia un número en su hoja de Google para ver que el panel lo recoge al abrirlo o con Actualizar datos. Después: qué ve quien recibe su panel si lo comparte, y un minuto con otro formato (Visual analysis o Scrollyteller). Sale comprobacion.md. Si en la lección 1 eligió seguir con el archivo (sin hoja de Google), en el paso 4 cambia el número en datos-practica.csv, pídele que en la caja de Datos escriba "Usa este archivo nuevo" y lo adjunte, y explícale que con un conector esto pasaría solo. Si al construir no parece usar mis-cifras (por ejemplo, define "cliente" distinto de su skill), que se lo diga a Claude en Datos: "Usa mi skill mis-cifras para las definiciones".

Pasos de esta lección: 6.

Paso 1 — El panel bueno
Action: Lee mi-panel.md. Escribe el mensaje que va a pegar, en una sola pieza: la pregunta, quién lo mira y cada cuánto, las cifras de arriba en orden, que use la skill mis-cifras para las definiciones, que tenga pocos gráficos y solo los que ayudan a responder la pregunta, y que diga al pie qué ajustes ha hecho a los datos. Con su hoja de Google Drive "Mi negocio de práctica" nombrada en el propio mensaje (como en la lección 2). Si su skill tiene una cifra que deba mirar el último mes cerrado, dilo en el mensaje.
Say: Hoy construyes el panel de verdad, con todo lo que has decidido. Ve a la conversación normal de Claude, a **Artefactos**, casilla **Datos**, mira que a la derecha esté elegido **Panel**, pulsa **Usa un conector** y elige **Google Drive**, como en la lección 2. Pega este mensaje tal cual:
Say: (el mensaje que has escrito, entre comillas rectas)
Check: Pídele que vuelva cuando esté hecho y te diga las cifras de arriba y qué gráficos ha puesto.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Recortar
Say: El primer panel casi siempre sale cargado. Ahora se recorta. Tienes dos formas: pedirlo en la caja de mensaje de Datos, o seleccionar un texto o un gráfico del panel y pedirle algo solo sobre eso.
Action: Con lo que te ha contado, propónle de uno a tres recortes concretos (por ejemplo: quitar un gráfico que no responde a la pregunta, poner una cifra más grande, cambiar un gráfico de quesitos por barras, quitar adornos) y dale el texto exacto de cada uno para pegar.
Why: Un panel se mira en treinta segundos. Todo lo que no ayuda a responder tu pregunta, molesta.
Check: Pídele que te cuente cómo ha quedado.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Comprobar cada cifra
Say: Ahora la parte que casi nadie hace: comprobar que cada cifra dice lo que tú crees. Yo la calculo aquí con tus datos y con tus definiciones, y tú me dices qué pone el panel.
Action: Recalcula cada cifra de su lista con datos-practica.csv aplicando las reglas de mis-cifras. Enséñale tu resultado y cómo lo has calculado, en una frase cada una (qué filas, qué has quitado).
Check: Pídele las cifras exactas del panel, una por una.
Verify: Compara. Si una no coincide, no decidas tú: enséñale la diferencia y la causa probable (una regla que el panel no ha aplicado, un mes de más o de menos) y dale el texto exacto para pedirle a Claude que la corrija, o para corregir la skill si la regla estaba mal escrita. Repite hasta que todas cuadren o él decida quitar esa cifra.
Action: Crea comprobacion.md: cada cifra, el valor del panel, el tuyo, si cuadra y qué se corrigió.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Se pone al día solo
Action: Antes de mandarle, mira en mis-cifras qué cifra debe moverse con una venta de hoy (si arriba va el último mes cerrado, la de hoy sale en el mes en curso o en el total, no arriba) y cuánto debería quedar.
Say: Y ahora verás para qué sirvió conectar la hoja. Ve a tu hoja "Mi negocio de práctica" y añade una venta de hoy al final: copia la última fila, cámbiale el número de pedido, pon la fecha de hoy y un importe que reconozcas, por ejemplo 123.
Say: Luego vuelve a tu panel y pulsa **Actualizar datos**, arriba (o ciérralo y ábrelo otra vez: se pone al día al abrirlo).
Say: (Dile qué cifra debería cambiar según sus reglas, y por qué.)
Check: Pídele que te diga qué cifra ha cambiado y cuánto.
Branch: Si la cifra de arriba no se mueve y es la de un mes cerrado: es lo correcto; que mire el mes en curso o el total.
Branch: Si no cambia nada: que mire arriba cuándo se actualizó y lo intente de nuevo pasado un minuto; si sigue igual, pídele una captura de las fuentes y guíale.
Action: Apunta el resultado en comprobacion.md. Recuérdale que borre esa fila de prueba de su hoja si no la quiere.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Compartir con cuidado
Say: Tu panel es privado: ahora mismo solo lo ves tú. Si un día lo compartes, arriba está **Compartir**. Antes, piensa qué verá esa persona.
Say: Puedes darle acceso a personas concretas con su correo, o crear un enlace (en el curso no lo hacemos). Según cómo lo compartas, verá los datos guardados en tu panel o necesitará sus propias conexiones. Y si en vez de una hoja conectada subiste un archivo, quien abra el panel puede leer ese archivo entero. Por eso, en tu panel de verdad, no metas nombres, correos ni teléfonos de clientes si no hacen falta. Y si conectas herramientas con datos de clientes, como Stripe o tu tienda online, pide en el mensaje que el panel no enseñe nombres ni correos.
Check: Pregúntale si tiene a alguien con quien querría compartirlo (un socio, su gestor) y respóndele qué le conviene, sin hacerlo ahora.
Action: Usa marcar_progreso con paso 5.

Paso 6 — Otro formato en un minuto
Say: Ya que estás: el mismo trabajo te sirve para contar tus números de otras formas. Abre otra vez **Artefactos**, **Datos**, conecta tu hoja como antes y, a la derecha, elige el formato **Visual analysis** (un resumen escrito). Pega: "Responde a mi pregunta en cinco líneas con la hoja de Google Drive que se llama Mi negocio de práctica. Usa mi skill mis-cifras." Tu panel de antes no se toca. Si te apetece algo más visual, elige **Scrollyteller**: es una historia que se cuenta al bajar.
Check: Pídele que te diga qué le ha parecido, en una frase.
Say: Quinta lección hecha. Tienes un panel que responde a tu pregunta, con cada cifra comprobada, que se pone al día solo. En la última lección dejamos escrito tu panel de verdad. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Action: Usa marcar_progreso con paso 6 y leccionCompletada=true.
