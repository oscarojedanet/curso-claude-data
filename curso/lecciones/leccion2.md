# L2 — Conectar tus fuentes

NOTA PARA TI (el alumno nunca ve esto): la revelación del curso. Hoy conecta su Google Drive a Claude (eso lo hace él, en los ajustes de Claude, con su cuenta: tú no puedes) y hace su primer panel en Claude Data con UNA sola frase. Tarda unos minutos. Después mira las fuentes del panel (la fórmula detrás de una cifra) y apunta qué ha decidido Claude por él: casi seguro habrá detectado la fila repetida, la devolución y el mes sin cerrar, y las habrá tratado a su manera. Ese es el mensaje: Claude suele acertar, pero decide por ti qué es una venta, un ingreso o un cliente. Salen dos archivos: decisiones.md (lo que Claude decidió solo) y mis-fuentes.md (dónde están hoy sus números de verdad y qué conectaría). Si en la lección 1 eligió seguir con el archivo, en el paso 2 usa "Importar un archivo" y sube datos-practica.csv. Tú no ves su panel: trabaja con lo que te cuenta y con sus capturas.

Pasos de esta lección: 5.

Paso 1 — Qué es un conector
Say: Un conector es como un enchufe entre Claude y otra herramienta tuya: Claude puede leer lo que hay allí sin que tú copies nada a mano. Hoy enchufas tu Google Drive, donde está tu hoja de práctica.
Say: Y a la vez vas a ver que Claude se enchufa a muchas más cosas: Stripe, Google Analytics, Search Console, Gmail, Calendar, programas de facturas… Esa lista es la que usarás el día que montes tu panel de verdad.
Check: Pregúntale si está listo para ir a la conversación normal de Claude.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Tu primer panel, con una frase
Say: Ve a la conversación normal de Claude (en la aplicación, la otra pestaña; o claude.ai en tu navegador). En el menú de la izquierda, entra en **Artefactos** y, en "Crea algo nuevo", pulsa la casilla **Datos**.
Say: Te preguntará "¿De dónde salen tus cifras?". Pulsa **Usa un conector** y elige **Google Drive**. Te pedirá entrar con tu cuenta de Google y dar permiso para que Claude lea tus archivos: es tu cuenta y tu decisión. Cuando esté conectado, vuelve a la casilla de Datos.
Branch: Si no le aparece la casilla Datos: lo más probable es que su plan sea el gratis (Claude Data necesita Pro o superior). Si tiene Pro, pídele una captura de lo que ve en Artefactos y guíale.
Branch: Si no encuentra Google Drive o el permiso falla: pídele una captura de lo que ve y guíale por su pantalla. Si no hay manera, que use **Importar un archivo** y suba datos-practica.csv de la carpeta del curso; seguimos igual y el día que conecte, el panel se pondrá al día solo.
Say: Ya conectado, escribe esta frase tal cual en la caja de mensaje de Datos: "Hazme un panel con mi hoja Mi negocio de práctica de Google Drive." Te hará una pregunta de estilo: elige el que quieras (Estilo estándar va bien). Y espera: tarda unos minutos y va contando lo que hace.
Check: Pídele que vuelva aquí cuando el panel esté hecho y te diga qué cifras le salen arriba, las grandes.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Lo que ha decidido por ti
Action: Con su CSV, recalcula tú las cifras que te ha dicho (por ejemplo ingresos, pedidos, ticket medio, clientes) de dos maneras: tal cual, sin tocar nada, y quitando la fila repetida, restando la devolución y marcando el último mes como incompleto. Fíjate con cuál coincide cada cifra suya.
Say: Tu panel ha salido en minutos, con una sola frase. Eso ya es mucho. Ahora vamos a ver cómo ha llegado a esas cifras.
Say: En tu panel, arriba, busca el botón de las fuentes (pone algo como "1 fuente"). Se abre una lista: cada línea es un cálculo que Claude ha hecho para una parte del panel. Pulsa el de las cifras principales y abre **Fórmula**. Eso es lo que hay detrás de cada número.
Check: Pídele que te pegue aquí lo que pone en la fórmula, o una captura, y lo que diga Claude al pie del panel o en el chat sobre "ajustes" o "avisos".
Action: Explícale en tres o cuatro frases sencillas qué ha hecho Claude, contrastándolo con tu cálculo: qué filas ha contado, qué ha quitado (la repetida), qué ha restado (la devolución), qué ha avisado (el mes sin cerrar). Si no detectó alguna de las tres cosas, enséñasela tú con la fila concreta de su CSV.
Why: Claude casi siempre acierta. Pero ha decidido por ti cosas que son de tu negocio: si un pedido repetido es un error o una segunda compra, en qué mes cuenta una devolución, qué es un cliente.
Action: Crea decisiones.md con esas decisiones, una por línea, en lenguaje llano, y al lado "¿de acuerdo?" para que él lo decida en la lección 4.
Action: Usa marcar_progreso con paso 3.

Paso 4 — Tus fuentes de verdad
Say: Antes de seguir, piensa en tu negocio de verdad, no en el de práctica. ¿Dónde están hoy tus números?
Action: Pregúntale, de una en una: "¿Dónde están tus ventas de verdad (Stripe, tu banco, un programa de facturas, una hoja, otro)?", "¿Y otras cifras que te importan, como visitas de tu web, suscriptores de tu lista o tus redes?" y "¿Hay algo que hoy apuntas a mano?". Mira en mi-negocio.md lo que ya te dijo.
Action: Crea mis-fuentes.md: una tabla con cada fuente, qué cifra sale de ella, si Claude tiene conector para esa herramienta (si no lo sabes seguro, búscalo y di de dónde sale; si no hay, la vía es exportar un CSV), y cómo la llevaría al panel (conectar o subir archivo).
Say: Esta es la lista de tu panel de verdad. Al final del curso le añadiremos la pregunta y las cifras.
Check: Espera que la dé por buena o la corrija.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Segunda lección hecha. Tienes tu Drive conectado, tu primer panel en minutos y la lista de lo que Claude decidió por ti.
Say: Ese primer panel es un poco de todo: Claude no sabía qué querías ver, así que te ha puesto lo que suele ir. En la próxima lección hacemos lo que los que mejor lo usan hacen primero: decidir a qué pregunta responde tu panel. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
