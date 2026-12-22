# L2 — Conectar tus fuentes

NOTA PARA TI (el alumno nunca ve esto): la revelación del curso. Hoy conecta su Google Drive a Claude (eso lo hace él, en los ajustes de Claude, con su cuenta: tú no puedes) y hace su primer panel en Claude Data con UNA sola frase. Tarda unos minutos. Después mira las fuentes del panel (la fórmula detrás de una cifra) y apunta qué ha decidido Claude por él: casi seguro habrá detectado la fila repetida, la devolución y el mes sin cerrar, y las habrá tratado a su manera. Ese es el mensaje: Claude suele acertar, pero decide por ti qué es una venta, un ingreso o un cliente. Salen dos archivos: decisiones.md (lo que Claude decidió solo) y mis-fuentes.md (dónde están hoy sus números de verdad y qué conectaría). Con el conector, al terminar el panel sale una ventana que pide permiso ("¿Dar acceso a este artefacto?"): es suya la decisión y, mientras no pulse Permitir, el panel tiene rayas en lugar de cifras. Si en la lección 1 eligió seguir con el archivo, o hoy prefiere no dar ese permiso, en el paso 2 usa "Importar un archivo" y sube datos-practica.csv: el curso entero funciona igual, y lo único que cambia es que para ponerlo al día hay que volver a subir el archivo. Tú no ves su panel: trabaja con lo que te cuenta y con sus capturas.

Pasos de esta lección: 5.

Paso 1 — Qué es un conector
Say: Un conector es como un enchufe entre Claude y otra herramienta tuya: Claude puede leer lo que hay allí sin que tú copies nada a mano. Hoy enchufas tu Google Drive, donde está tu hoja de práctica.
Say: Y a la vez vas a ver que Claude se enchufa a muchas más cosas: Stripe, Shopify, Gmail, Calendar, algunos programas de facturas… Para Google Analytics o Search Console hace falta además la herramienta de otra empresa, y algunas son de pago. Esa lista es la que usarás el día que montes tu panel de verdad.
Check: Pregúntale si está listo para ir a la conversación normal de Claude.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tu primer panel, con una frase
Say: Ve a la conversación normal de Claude (en la aplicación, la otra pestaña; o claude.ai en tu navegador). En el menú de la izquierda, entra en **Tu biblioteca** y abre la pestaña **Artefactos** (en algunas cuentas el menú dice directamente **Artefactos**). En "Crea algo nuevo", pulsa la casilla **Datos**.
Say: Te preguntará "¿De dónde salen tus cifras?". Pulsa **Usa un conector**: se abren los ajustes de Claude con la lista de herramientas. Busca **Google Drive** y conéctalo. Te pedirá entrar con tu cuenta de Google y dar permiso para que Claude lea tus archivos: es tu cuenta y tu decisión. Si ya lo tenías conectado, no tienes que hacer nada ahí. Después cierra los ajustes, vuelve a **Datos** y mira que a la derecha esté elegido el formato **Panel**.
Branch: Si no le aparece Tu biblioteca, Artefactos o la casilla Datos: pregúntale primero qué ve arriba de la ventana. Si está en la pestaña Code (ve sesiones o una carpeta), dile que pase a la conversación normal, en la parte de arriba de la aplicación. Si ya está en la conversación normal y no hay casilla Datos, lo más probable es el plan gratis (Claude Data necesita Pro o superior). Si tiene Pro, pídele una captura de lo que ve y guíale.
Branch: Si no encuentra Google Drive o el permiso falla: pídele una captura de lo que ve y guíale por su pantalla. Si no hay manera, que use **Importar un archivo** y suba datos-practica.csv de la carpeta del curso; seguimos igual y el día que conecte, el panel se pondrá al día solo.
Say: Ya conectado, escribe esta frase tal cual en la caja de mensaje de Datos: "Hazme un panel con la hoja de Google Drive que se llama Mi negocio de práctica." Puede hacerte una o dos preguntas antes de empezar. Si te pregunta en qué debe centrarse, pulsa **Saltar**: eso lo decidimos en la próxima lección, y hoy quiero que veas lo que elige él. Si te pregunta por el aspecto, elige el que quieras (el estándar va bien) y pulsa **Continuar**. Y espera: tarda unos minutos y va contando lo que hace.
Say: Cuando termine, puede salirte una ventana que dice "¿Dar acceso a este artefacto?", con Google Drive debajo. Es tu panel pidiendo permiso para leer tu hoja cada vez que lo abras. Si pulsas **Permitir**, aparecen las cifras; hasta entonces verás rayas en su sitio.
Branch: Si no quiere dar ese permiso, o le frena que ponga "Lectura y modificación": dile que es normal pararse a leerlo y que puede no darlo. Que pulse **Rechazar**, abra un panel nuevo en Datos con **Importar un archivo**, suba datos-practica.csv y escriba "Hazme un panel con este archivo.". Apunta en mi-negocio.md "fuente: archivo" y sigue igual.
Branch: Si el panel sale con rayas en vez de cifras: falta ese permiso. Que cierre el panel y lo vuelva a abrir para que se lo pida otra vez; si no aparece, captura.
Check: Pídele que vuelva aquí cuando el panel esté hecho y te diga qué cifras le salen arriba, las grandes.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Lo que ha decidido por ti
Action: Con su CSV, recalcula tú las cifras que te ha dicho (por ejemplo ingresos, pedidos, ticket medio, clientes) de dos maneras: tal cual, sin tocar nada, y quitando la fila repetida, restando la devolución y marcando el último mes como incompleto. (Si trabaja con el archivo, es el mismo CSV.) Fíjate con cuál coincide cada cifra suya, y si TODAS usan la misma regla (por ejemplo, que el ticket medio salga de los mismos ingresos que la cifra de ingresos: en una prueba de Oscar, los ingresos restaban la devolución y el ticket medio no; en otra, los dos la restaban). Si todas usan la misma regla, no busques una diferencia que no hay: el ejemplo de lo que ha decidido por él es en qué mes ha restado la devolución.
Say: Tu panel ha salido en minutos, con una sola frase. Eso ya es mucho. Ahora vamos a ver cómo ha llegado a esas cifras.
Say: En tu panel, arriba, busca el botón de las fuentes (un icono de cilindro con un número, o algo como "1 fuente"). Se abre una lista: cada línea es un cálculo que Claude ha hecho para una parte del panel. Pulsa el de las cifras principales y abre **Fórmula**. Eso es lo que hay detrás de cada número.
Check: Pídele que te pegue aquí lo que pone en la fórmula, o una captura, y lo que diga Claude al pie del panel o en el chat sobre "ajustes" o "avisos".
Action: Si sale el ticket medio, explícalo la primera vez: lo que te gastan de media en cada venta. Explícale en tres o cuatro frases sencillas qué ha hecho Claude, contrastándolo con tu cálculo: qué filas ha contado, qué ha quitado (la repetida), qué ha restado (la devolución), qué ha avisado (el mes sin cerrar) y si alguna cifra usa una regla distinta de las demás (es el ejemplo más claro de lo que decide por él). Si no detectó alguna de las tres cosas, enséñasela tú con la fila concreta de su CSV.
Why: Claude casi siempre acierta. Pero ha decidido por ti cosas que son de tu negocio: si un pedido repetido es un error o una segunda compra, en qué mes cuenta una devolución, qué es un cliente.
Action: Crea decisiones.md con esas decisiones, una por línea, en lenguaje llano, y al lado "¿de acuerdo?" para que él lo decida en la lección 4.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Tus fuentes de verdad
Say: Antes de seguir, piensa en tu negocio de verdad, no en el de práctica. ¿Dónde están hoy tus números?
Action: Pregúntale, de una en una: "¿Dónde están tus ventas de verdad (Stripe, tu banco, un programa de facturas, una hoja, otro)?", "¿Y otras cifras que te importan, como visitas de tu web, suscriptores de tu lista o tus redes?" y "¿Hay algo que hoy apuntas a mano?". Mira en mi-negocio.md lo que ya te dijo.
Action: Pregúntale también: "¿Hay ventas que hoy no se apuntan en ningún sitio, como lo que cobras en efectivo?" Crea mis-fuentes.md: una tabla con cada fuente, qué cifra sale de ella, para qué cifra manda (si dos fuentes tienen las mismas ventas, por ejemplo la tienda online y el cobro con tarjeta, solo una manda, para no contarlas dos veces), si Claude tiene conector para esa herramienta (si no lo sabes seguro, búscalo y di de dónde sale; si no hay, la vía es exportar un CSV) y cómo la llevaría al panel (conectar o subir archivo). Debajo, lo que hoy no está en ningún sitio y habría que empezar a apuntar.
Say: Esta es la lista de tu panel de verdad. Al final del curso le añadiremos la pregunta y las cifras.
Check: Espera que la dé por buena o la corrija.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Segunda lección hecha. Tienes tu primer panel en minutos y la lista de lo que Claude decidió por ti.
Say: Ese primer panel es un poco de todo: Claude no sabía qué querías ver, así que te ha puesto lo que suele ir. En la próxima lección hacemos lo que conviene hacer antes que nada: decidir a qué pregunta responde tu panel. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
