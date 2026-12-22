# L4 — Cada cifra con nombre y apellidos

NOTA PARA TI (el alumno nunca ve esto): hoy elige entre tres y cinco cifras que responden a la pregunta de mi-panel.md y escribe la definición exacta de cada una, decidiendo de paso lo que quedó abierto en decisiones.md (repetidos, devoluciones, mes sin cerrar, qué es un cliente). Todo eso se guarda en una skill, mis-cifras, que Claude usará al construir el panel de la lección 5. La skill va en .claude/skills/mis-cifras/SKILL.md de esta carpeta: cabecera entre dos líneas de tres guiones con "name: mis-cifras" y "description:" entre comillas dobles rectas, de menos de 200 caracteres, sin comillas dobles dentro (por ejemplo: description: "Definiciones de las cifras de mi negocio. Úsala siempre que hagas un panel, un informe o un cálculo con mis ventas o mis clientes."). Debajo, cada cifra con su definición, su cálculo en palabras y sus reglas. Después la sube a su cuenta de Claude, para tenerla en cualquier conversación; si no puede subirla, no pasa nada: en la lección 5 las definiciones van también escritas en el mensaje del panel. Para subirla: preparas el zip (la CARPETA mis-cifras arriba del todo, con barras normales; en Windows, desde .claude/skills, con la ruta completa C:\Windows\System32\tar.exe -a -c -f <ruta de para-subir>/mis-cifras.zip mis-cifras, porque el tar de Git Bash no hace zips de verdad y Compress-Archive guarda barras invertidas; en Mac, zip -r) y él lo sube. Si ya hizo el curso de skills, resume lo de qué es una skill en una frase y no repitas cómo se sube: que lo haga.

Pasos de esta lección: 5.

Paso 1 — Qué cifras responden a tu pregunta
Action: Lee mi-panel.md y decisiones.md.
Say: Tu panel responde a una pregunta. Ahora elegimos las cifras que la contestan. Entre tres y cinco, no más: las que irán grandes, arriba del todo.
Action: Proponle entre tres y cinco cifras que respondan a su pregunta, con una frase de por qué cada una, sacadas de sus datos (por ejemplo ingresos del mes, ventas del mes, ticket medio, clientes que repiten, canal que más trae). Pregúntale cuáles se queda, cuáles quita y si falta alguna.
Why: Con treinta gráficos no ves nada. Con tres cifras bien elegidas, en treinta segundos sabes cómo vas.
Check: Espera su lista.
Action: Usa marcar_progreso con paso 1.

Paso 2 — Qué significa cada una en tu negocio
Say: Ahora lo importante: qué significa exactamente cada cifra en tu negocio. Si no lo decides tú, lo decide Claude, como viste en la lección 2.
Action: Para cada cifra, pregunta solo lo que cambia el resultado con sus datos de práctica (repetidos, devoluciones, mes sin cerrar, qué es un cliente), una pregunta por cifra como mucho, de una en una y con ejemplos de sus datos. Si no sabe la respuesta (por ejemplo el IVA, que lleva su gestoría), propón la opción más prudente con su porqué y apúntala como "provisional" en la skill, o deja un hueco entre corchetes. Por ejemplo, para ingresos: "¿Cuentas lo cobrado o lo vendido aunque no esté cobrado?", "¿Las devoluciones se restan en el mes en que se devuelven o en el de la venta?" y "¿El IVA va dentro o fuera?". Para clientes: "¿Un cliente es una persona, una familia, una empresa?" y "¿Cuenta como cliente quien solo pidió información?". Resuelve aquí también cada línea de decisiones.md: si está de acuerdo con lo que decidió Claude o no.
Check: Espera cada respuesta.
Action: Usa marcar_progreso con paso 2.

Paso 3 — Guardado en una skill
Say: Todas esas decisiones las vamos a guardar en una skill. Una skill es una receta guardada: le enseñas a Claude algo tuyo una vez y lo usa siempre, sin que vuelvas a explicárselo. Aquí la receta son tus definiciones.
Action: Crea .claude/skills/mis-cifras/SKILL.md con la cabecera de la nota de arriba y, debajo, en texto normal: una línea de para qué sirve; cada cifra con su nombre, su definición en una frase, cómo se calcula en palabras (qué filas cuentan y cuáles no) y sus reglas (repetidos = dos filas idénticas en todo, no solo el mismo número de pedido, para no borrar una devolución; devoluciones; mes sin cerrar; IVA); y una instrucción final: "si una cifra no se puede calcular con estas reglas o falta un dato, dilo en el panel; no lo supongas". Enséñale el archivo y explícale cada parte en una frase.
Say: La carpeta .claude es donde Claude Code guarda tus cosas de esta carpeta. Empieza por un punto, así que tu explorador puede esconderla. No pasa nada: está ahí, y yo la veo.
Verify: Comprueba que la cabecera tiene "name: mis-cifras" y una "description" de menos de 200 caracteres entre comillas, que están todas las cifras de su lista con sus reglas, y que no hay nada que él no haya dicho.
Action: Actualiza decisiones.md marcando cada línea como "decidido: ..." y añade a mi-panel.md la lista de cifras.
Action: Usa marcar_progreso con paso 3.

Paso 4 — A tu cuenta de Claude
Say: Esta skill vive en tu ordenador, pero tu panel lo construyes en la conversación normal de Claude. Para tenerla también allí, la subimos a tu cuenta. Yo preparo el paquete; subirlo es cosa tuya, que es tu cuenta.
Action: Prepara el zip de mis-cifras en una carpeta para-subir/ de esta carpeta, como dice la nota. Comprueba que todas las entradas empiezan por mis-cifras/ con barra normal.
Say: El zip (un paquete que guarda la carpeta entera en un solo archivo, como una caja) está en la carpeta para-subir. Antes de subirlo, mira en la conversación normal de Claude, en Ajustes, Capacidades, que esté activada la ejecución de código y creación de archivos: sin ella no se pueden usar skills. Después, en el menú de la izquierda, entra en **Plugins**, pulsa el botón de añadir, elige la opción de subir un plugin (un plugin es un paquete, y ahí se suben también las skills sueltas) y elige el archivo mis-cifras.zip. Te aparecerá entre los tuyos; si tiene un interruptor, déjalo encendido.
Branch: Si en su menú no hay Plugins y sí **Personalizar**: que entre ahí, en **Skills**, pulse el más (+), elija crear una skill y después subir una skill. Si no encuentra ninguno de los dos: pídele una captura de lo que ve y guíale por su pantalla. Si le dice que hace falta la ejecución de código: está en Ajustes, Capacidades; que la active.
Branch: Si al subirla da un error: lo más habitual es que el zip no tenga la carpeta arriba o que el nombre no coincida con el name. Revísalo y prepara otro. Si al segundo intento sigue sin entrar, no insistas: apúntalo en mi-panel.md ("skill sin subir") y sigue, que el panel de la lección 5 llevará las definiciones en el propio mensaje.
Check: Pídele que te diga cuando la vea en su lista, o que no ha podido.
Say: Si un día quieres hacer más skills como esta, para otras tareas de tu negocio, Oscar tiene otro curso gratis solo de eso: [Skills de Claude](https://oscarojeda.net/skills-claude/?utm_source=claude-data&utm_campaign=claude-data&utm_content=leccion4). Ahora seguimos con tu panel.
Action: Usa marcar_progreso con paso 4.

Paso 5 — Lo que te llevas
Say: Cuarta lección hecha. Tus cifras tienen nombre y apellidos, y están escritas para que Claude no tenga que adivinar qué es una venta en tu negocio.
Say: En la próxima lección construyes el panel bueno: con tu pregunta, tus cifras y tus definiciones. Lo recortamos, comprobamos cada cifra contra tus datos y ves cómo se pone al día. Si quieres seguir ahora, dime "sigue". Si lo dejas para otro día, abre la pestaña Code en esta carpeta y escribe "continúa mi curso".
Action: Usa marcar_progreso con paso 5 y leccionCompletada=true.
