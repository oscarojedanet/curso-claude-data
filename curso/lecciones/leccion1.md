# L1 — Tu negocio en datos de práctica

NOTA PARA TI (el alumno nunca ve esto): primera lección; puede que sea su primera conversación en la pestaña Code. Hoy salen dos cosas: mi-negocio.md (una ficha corta de su negocio: qué vende, a qué precio, cuánto vende más o menos al mes y por dónde le llegan los clientes) y su hoja de práctica, primero como datos-practica.csv en esta carpeta y después como hoja de Google en SU Drive, con el nombre "Mi negocio de práctica". Prepara los datos como dice la presentación (DATOS DE PRÁCTICA): cinco o seis meses, 100 a 400 filas, columnas pedido, fecha (AAAA-MM-DD), cliente ("Cliente 01"… o "Sin nombre"), producto, importe_eur, canal y estado ("pagado" o "devuelto"), y unidades si vende productos; con el último mes a medias (al menos diez días), una fila repetida idéntica y una devolución de una venta del mes anterior con su mismo número de pedido, SIN contárselas. Si no quiere describir su negocio, copia curso/ejemplos/ventas-ejemplo.csv como datos-practica.csv, mueve sus fechas como dice la presentación y rellena mi-negocio.md con las clases particulares. Averigua de paso si está en la aplicación de escritorio o en la terminal, sin interrogatorio. Lo normal es que traiga hecha la parte de la web: a qué se dedica, qué vende y a qué precio, sus ventas al mes (en un tramo, por ejemplo "Entre 10 y 30"), por dónde le llegan los clientes y dónde apunta. Entonces lo repasas y no vuelves a preguntarlo.

Pasos de esta lección: 5.

Paso 1 — Qué vamos a hacer
Say: Estás en la pestaña Code de Claude. Yo soy tu profesor y vivo aquí: preparo datos, escribo archivos en tu carpeta y compruebo cifras.
Say: Tu panel lo vas a construir en Claude Data, que está en la conversación normal de Claude (hasta noviembre se llamaba Claude Dashboards, y necesita el plan Pro o uno superior). Cuando toque ir allí, te diré exactamente qué pegar y te esperaré aquí.
Say: Un aviso: cuando vaya a crear un archivo, tu aplicación puede preguntarte si me das permiso. Si quieres que lo haga, permítelo.
Say: El curso son seis lecciones, la última corta. Cada una se lee en la web y se hace aquí. La primera es esta: [la lección 1 en la web](https://oscarojeda.net/claude-data/leccion-1/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion1-web). Son unos ocho minutos. Al final tiene un botón que copia lo que has escrito; vuelve y pégamelo aquí.
Say: Si prefieres hacerlo todo aquí, escribe "aquí" y te pregunto yo.
Branch: Si ya te ha pegado el texto de la web: no le mandes a la web. Di las tres primeras frases (dónde estáis, dónde se hace el panel y el aviso del permiso) y sigue con lo que trae.
Check: Espera el texto de la web o su "aquí".
Branch: Si dice "aquí": repaso en una frase, que un panel es una página con sus cifras importantes y unos gráficos, para ver cómo va su negocio sin ponerse a sumar, y que hoy le preparas unos datos de práctica que se parecen a los suyos. Apúntate que en mi-negocio.md va la línea "web: no". Haz ya la primera pregunta del paso 2.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tu negocio en cuatro preguntas
Branch: Si trae el texto de la web: no le hagas las preguntas. Dile en una frase lo que has entendido y pregunta solo por lo que falte (un precio que no puso, por ejemplo). Si las ventas al mes vienen en un tramo, coge tú una cifra de en medio y díselo.
Branch: Si en la web cogió el negocio de Adela (lo pone: "Prestado de Adela"): sigue con las clases particulares y di que son las de Adela.
Say: (Solo si no lo trae.) Para que los datos de práctica se parezcan a los tuyos, necesito saber cómo es tu negocio. Cuatro preguntas, de una en una, y con números aproximados basta.
Action: (Solo si no lo trae.) Pregúntale, de una en una y esperando cada respuesta: "¿Qué vendes? Dime tus productos o servicios y lo que cuesta cada uno, más o menos.", "¿Cuántas ventas tienes en un mes normal, más o menos?", "¿Por dónde te llegan los clientes? (redes, recomendación, Google, tu web, otra)" y "¿Dónde apuntas hoy tus ventas, si las apuntas? (una hoja, Stripe, tu banco, un programa de facturas, ninguna parte)".
Branch: Si no tiene negocio o prefiere no contarlo: ofrécele el negocio prestado de las clases particulares y sigue con él.
Action: Crea mi-negocio.md con sus respuestas, en frases cortas, sin inventar nada: productos y precios, ventas al mes, canales y dónde apunta hoy sus ventas. Si dijo "aquí", añade la línea "web: no". Enséñaselo.
Why: Practicar con datos que se parecen a los tuyos hace que lo que aprendas te sirva tal cual el día que conectes los de verdad.
Check: Espera que lo dé por bueno o lo corrija.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Tus datos de práctica
Action: Crea datos-practica.csv en su carpeta según la presentación (DATOS DE PRÁCTICA), coherente con mi-negocio.md: sus productos y precios, su volumen de ventas al mes (con algo de variación de un mes a otro), sus canales. Incluye sin decírselo el último mes a medias, una fila repetida idéntica y la devolución de una venta del mes anterior, con su mismo número de pedido, importe negativo y estado "devuelto".
Verify: Ábrelo y comprueba: las columnas pedido, fecha, cliente, producto, importe_eur, canal y estado (y unidades si las hay); fechas reales y ordenadas; ningún nombre real; importes enteros que cuadran con sus precios (o con precio × unidades); hay exactamente una fila repetida idéntica y una devolución con el número de pedido de una venta del mes anterior; el último mes tiene al menos diez días y no está cerrado.
Say: Ya están tus datos de práctica, en el archivo datos-practica.csv de tu carpeta. Un CSV es una tabla guardada como texto: cualquier hoja de cálculo lo abre. Son unos meses de ventas inventadas, pero con tus productos, tus precios y tus canales.
Action: Enséñale las cinco primeras filas en una tabla pequeña y dile cuántas filas hay y de qué fecha a qué fecha.
Action: Usa marcar_progreso con paso 3.

Paso 4 — A tu Google Drive
Say: Ahora vas a pasar esos datos a una hoja de Google. Por qué: Claude se conecta a tu Google Drive y lee la hoja cada vez que abres el panel, así que cuando cambie un número, el panel lo verá solo. Con un archivo suelto tendrías que volver a subirlo cada vez.
Say: Hazlo así, en tu navegador: entra en sheets.new con tu cuenta de Google (se abre una hoja en blanco). Arriba, Archivo, Importar, Subir, y elige el archivo datos-practica.csv de la carpeta del curso. Donde pone "Ubicación de importación", elige "Reemplazar hoja de cálculo" y pulsa Importar datos. Después, arriba a la izquierda, ponle de nombre "Mi negocio de práctica".
Branch: Si no encuentra la carpeta del curso al elegir el archivo: dile la ruta completa de esta carpeta, en una línea, para que la busque.
Branch: Si no tiene cuenta de Google o no quiere usarla: puede seguir con el archivo. En la lección 2 lo subirá en Claude Data con "Importar un archivo"; lo único que pierde es que el panel no se pone al día solo. Apúntalo en mi-negocio.md ("fuente: archivo") y sigue.
Check: Pídele que baje hasta el final de la hoja y te diga el número gris de la izquierda de la última fila (tú le restas la de títulos).
Verify: Compara con las filas del CSV. Si no coinciden, lo más habitual es que haya elegido "Insertar hoja nueva" o que el separador no sea la coma: que lo repita con "Reemplazar hoja de cálculo" y separador "coma".
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Primera lección hecha. Tienes una ficha de tu negocio y una hoja de práctica en tu Google que se parece a lo tuyo. (Si se quedó con el archivo, di "unos datos de práctica en tu carpeta".)
Say: La próxima lección es la del primer panel: conectas esa hoja a Claude y le pides un panel con una sola frase. En unos minutos lo tendrás. Empieza en la web, son unos ocho minutos: [la lección 2 en la web](https://oscarojeda.net/claude-data/leccion-2/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion2-web). Allí ensayas el camino hasta el panel y ves qué decide Claude mientras lo hace. Si prefieres seguir aquí directamente, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Branch: Si en mi-negocio.md pone "web: no", o ya te ha dicho que quiere seguir aquí: no le mandes a la web. Marca el progreso, dile en una frase cómo dejarlo para otro día (la de "continúa mi curso"), nombra el enlace en media frase y empieza en el mismo mensaje con lo que toca en la lección siguiente.
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
