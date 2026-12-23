<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-conversation-menu) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La cabecera de una conversación te dice en qué conversación estás y cómo va.
Sus botones de icono abren lo que necesitas a menudo, y el menú `︙` a su
derecha contiene todo lo demás que haces con la conversación o con el relay que
no forma parte de escribir un mensaje. Esta página los lista todos, una fila
por elemento, con las etiquetas exactamente como las muestra la app.

<a id="header"></a>

## La cabecera

De izquierda a derecha:

| Elemento | Lo que muestra |
|---|---|
| **☰** | Abre y cierra la lista de conversaciones. En un teléfono, la lista se desliza sobre la conversación y esta es la forma de abrirla. Mientras la lista está cerrada, las barras llevan el color del relay (consulta [el punto de estado](#dot)); en una pantalla más grande se quedan sin color. |
| Título | El título de la conversación. Antes de abrir una, dice *Select or start a conversation* (Selecciona o inicia una conversación). Cámbialo con **✍️ Edit conversation title** (Editar el título de la conversación) en el menú. |
| **👁** antes del título | Aparece mientras al menos una persona tiene abierto el enlace compartido de la conversación. Pasa el puntero por encima para ver el número de espectadores. Consulta [Espectadores](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#watchers). |
| Los botones de icono | <kbd>Nuevo en 0.9.21</kbd> **📍**, **🙈**, **🔍**, **🧠**, **📊**, <kbd>Nuevo en 0.9.42</kbd> **📁**, **☀️** o **🌙** y **⛶**; consulta [más abajo](#icons). |
| **✕** | <kbd>Nuevo en 0.9.42</kbd> Aparece antes de **︙** mientras Projects, la Inbox, Status o Media ocupan el lugar de la transcripción. Cierra la vista como Atrás, de vuelta a la conversación desde la que se abrió. |
| **︙** | El menú; consulta [más abajo](#menu). Antes de 0.9.21 era **⋯**. |

Bajo el título, unas líneas dicen más sobre la conversación. Cada una se oculta
cuando no tiene nada que mostrar:

| Línea | Lo que muestra |
|---|---|
| **via agent · "title"** (vía agente · «título») | Aparece cuando un agente de otra conversación de este relay inició esta. Abre esa conversación mientras siga en tu lista; si no, es texto sin formato. Consulta [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#what-you-see). |
| **👁 watching N sessions** (vigila N sesiones) | Un chip que aparece mientras esta conversación tiene suscripciones a otras sesiones; dice *watching all sessions* (vigila todas las sesiones) para una suscripción a todas. Haz clic en él para ver la lista. Consulta [Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#chip). Una conversación que otras vigilan muestra **watched** (vigilado). |
| **⏰ N scheduled** (N programados) | Las programaciones de la conversación, con la próxima hora. Consulta [Prompts programados](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29#see). |
| Carpeta de trabajo | La carpeta en la que trabaja la conversación, en todos los proveedores salvo Claude Cloud. En un chat de Claude Cloud, la línea nombra en su lugar el repositorio y la rama, escritos como `☁ example-org/sample-repo · main`. |
| Consumo de la sesión | Una línea de GitHub Copilot como `Session: 0.42 AIC used`, unida con ` · ` a la fracción del plan mensual y a las solicitudes premium cuando se conocen. Los demás proveedores no tienen ninguna. Consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29). |

<kbd>Nuevo en 0.9.42</kbd> Estos chips forman una sola fila. Se coloca junto al título
cuando hay espacio y, si no, en una segunda fila; solo la carpeta se encoge.
La cabecera nunca ocupa más de dos filas.

<kbd>Nuevo en 0.9.21</kbd> En un teléfono (una ventana de hasta 680 px de ancho) la cabecera
tiene dos filas. **☰**, el título, los botones de icono y **︙** comparten la
primera. Las líneas bajo el título comparten la segunda, como una sola fila que
se desplaza de lado, con etiquetas cortas: `↗ title` para el agente que inició
la conversación, `👁 7` para las sesiones que vigila, **watched**, `⏰ 04:15`
para la próxima programación, y el nombre propio de la carpeta. Toca la carpeta
para ver su ruta completa. Una cabecera sin nada para la segunda fila se queda
en una fila. Un teléfono en horizontal tiene una cabecera de una sola línea;
consulta [Un teléfono en horizontal](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#phone-landscape).

El modelo, el reasoning effort y el modo no están en la cabecera. Están en los
ajustes del área de redacción; consulta [El área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings).

<a id="icons"></a>

### Los botones de icono <kbd>Nuevo en 0.9.21</kbd>

Cada botón de icono se queda en la cabecera mientras tiene sitio. Cuando la
cabecera se estrecha, los botones pasan al menú **︙** con su nombre completo,
los últimos primero, así que **⛶** se va antes que **📍**.

| Botón | En el menú | Qué hace |
|---|---|---|
| **📍** | **📍 Pinned messages** (Mensajes fijados) | Mensajes fijados. Aparece solo cuando la conversación tiene mensajes fijados, con su número. Consulta [Mensajes fijados](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#pins). |
| **🙈** | **🙈 Hidden from shared viewers** (Oculto para quienes ven el enlace compartido) | <kbd>Nuevo en 0.9.11</kbd> Mensajes ocultos a los espectadores del enlace compartido. Aparece solo mientras la conversación oculta alguno, con su número. Consulta [La lista 🙈](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#hidden-list). |
| **🔍** | **🔍 Search messages** (Buscar mensajes) | Busca en el texto de los mensajes: <kbd>Nuevo en 0.9.44</kbd> en la conversación abierta con **This conversation** (Esta conversación), o en todas, incluidas las archivadas, con **Whole relay** (Todo el relay). Antes de 0.9.44 siempre buscaba en todas las conversaciones. Consulta [Búsqueda](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#search). |
| **🧠** | **🧠 Context usage** (Uso del contexto) | **Check current context** (Comprobar el contexto actual): abre una ventana [*Context usage*](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog) para esta conversación. Sin una conversación abierta, la ventana solo te dice que abras una. |
| **📊** | **📊 Check Usage** (Ver consumo) | Abre una ventana [*Plan usage*](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#open) (Consumo del plan) con una pestaña y una tarjeta por proveedor, empezando por la pestaña del proveedor con el que trabajas. |
| **📁** | **📁 Projects** (Proyectos) | <kbd>Nuevo en 0.9.42</kbd> Abre [Projects](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#view) en el lugar de la transcripción, con o sin una conversación abierta. Mientras se ve Projects, la cabecera solo tiene **📁**, su **✕** y **︙**. Antes de 0.9.42 estaba en la cabecera de la lista de conversaciones. |
| **☀️** o **🌙** | **☀️ Day mode** o **🌙 Night mode** (Modo Día / Modo Noche) | Cambia entre el tema claro y el oscuro. La descripción emergente y la entrada del menú nombran el modo al que cambias. Fija el mismo valor que **Theme** (Tema) en [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#theme) (Ajustes → Apariencia). Está siempre que has iniciado sesión, con o sin una conversación abierta, y es el único elemento de la [vista compartida de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer). |
| **⛶** | **⛶ Fullscreen** (Pantalla completa) | Activa y desactiva la pantalla completa. Aparece solo en un teléfono, y no en la app instalada. |

<a id="dot"></a>

### El punto de estado

El [punto de estado](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#status-dot) del relay está arriba de la lista de conversaciones, junto a **+ New
Chat** (Nuevo chat). Pasa el puntero por encima para ver una frase que dice más
que el color.

| Color | Significado |
|---|---|
| Gris | El navegador no llega al relay web. Información emergente: *Web relay unreachable* (Relay web inaccesible). |
| Verde | El relay responde. Información emergente: *Web relay reachable* (Relay web accesible). Añade cuántos workers de sesión están procesando, degradados o esperando una pregunta, o *CLI offline* (CLI sin conexión) cuando no hay ningún worker conectado. |
| Ámbar | El relay responde y además es accesible por un [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29) conectado. Información emergente: *Web relay reachable via Cloudflare Tunnel* (Relay web accesible mediante Cloudflare Tunnel). |

Un túnel configurado pero no conectado deja el punto en verde y lo indica en la
información emergente, por ejemplo *Web relay reachable; Cloudflare tunnel
disconnected* (Relay web accesible; túnel de Cloudflare desconectado).

<a id="menu"></a>

## El menú `︙`

El menú tiene el mismo orden en todas partes. Algunas entradas necesitan una
conversación abierta y se omiten, no se atenúan, cuando no hay ninguna abierta;
las demás están siempre que hayas iniciado sesión, así que **⚙️ Settings**
(Ajustes) es accesible en una instalación nueva. Las dos primeras líneas son
información; solo **🚮 Empty queue** (Vaciar la cola), en la segunda, es un control.
<kbd>Nuevo en 0.9.21</kbd> Bajo **✍️ Edit conversation title** vienen los [botones de icono](#icons)
que no caben en la cabecera, en este orden: **📍 Pinned messages**,
**🙈 Hidden from shared viewers**, **🔍 Search messages**, **🧠 Context usage**,
**☀️ Day mode** o **🌙 Night mode**, **📊 Check Usage**, <kbd>Nuevo en 0.9.42</kbd>
**📁 Projects** y **⛶ Fullscreen**.

> [!NOTE]
> **Este no es el menú de la fila**
>
> Hacer clic derecho en una fila de la lista de conversaciones abre un menú
> distinto y más corto. Consulta [La lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#menu).

| Entrada | Aparece | Qué hace |
|---|---|---|
| Versión del shell de la PWA | Siempre | Nombra la versión del shell de la app que ha cargado tu navegador, por ejemplo `v0.9.19`. |
| Queue, **🚮 Empty queue** | Siempre | La queue cuenta como `pending=0, processing=0, parked=0`. **🚮 Empty queue** pregunta *Drop all queue rows in pending, processing, and parked states?* (¿Descartar todas las filas de la queue en los estados pending, processing y parked?) y después descarta todos los mensajes pendientes, en proceso y aparcados de todas las conversaciones. No se puede deshacer. Consulta [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29). |
| La línea de coste `OpenAI images: …` | Hay un [chat de OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image) abierto | <kbd>Nuevo en 0.9.25</kbd> Lo que han costado hasta ahora las imágenes del chat, por ejemplo `OpenAI images: USD 0.84 in this chat (4 images)`, y cuánto de ello es estimado. Consulta [Lo que cuestan los turns de imagen](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-costs). |
| **✍️ Edit conversation title** | Hay una conversación abierta | Convierte el título en un campo (de hasta 120 caracteres) con **Save** (Guardar) y **Cancel** (Cancelar). El botón del menú queda bloqueado mientras editas. Consulta [El título](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#title). |
| Las entradas de los botones de icono | Mientras la cabecera no tiene sitio para el botón | Como el [botón](#icons). **☀️ Day mode** o **🌙 Night mode** es la única entrada en la [vista compartida de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer). |
| **➡️ Share conversation** (Compartir la conversación) | Hay una conversación abierta | Crea el enlace público de solo lectura y lo copia. Consulta [Compartir](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#create). |
| **⛔ Stop sharing** (Dejar de compartir) | La conversación abierta tiene un enlace | <kbd>Nuevo en 0.9.11</kbd> Termina el enlace tras una confirmación y elimina su registro de accesos. Consulta [Tus enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#manage). |
| **🔍 Preview as shared** (Vista como compartida) | Hay una conversación abierta | <kbd>Nuevo en 0.9.11</kbd> Muestra la conversación como la mostraría su enlace, con las rutas sustituidas en verde y lo que aún parece una ruta en ámbar. No crea ningún enlace. Consulta [Vista como compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#preview). |
| **🗄️ Archive conversation** (Archivar la conversación) | Hay una conversación abierta | Archiva la conversación. Pregunta antes cuando el worker de la conversación sigue en ejecución o un turn está trabajando, y <kbd>Nuevo en 0.9.44</kbd> cuando tiene preguntas sin responder: conservarlas, retirarlas o cancelar (consulta [Tarjetas de sesiones archivadas](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#archived)). Una conversación sin conexión y sin preguntas sin responder se archiva de inmediato. En una conversación archivada, la entrada dice **📂 Unarchive conversation** (Desarchivar la conversación). Consulta [Archivar y desarchivar](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive). |
| **🧩 Session group…** (Grupo de sesiones…) | Hay una conversación abierta | <kbd>Nuevo en 0.9.11</kbd> Abre el selector de grupos de la conversación: añadirla a un grupo, crear uno nuevo, moverla o sacarla. Consulta [Grupos de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#menu). |
| **🤖 Telegram bots…** (Bots de Telegram…) | Hay una conversación abierta y el relay tiene un bot | <kbd>Nuevo en 0.9.42</kbd> Vincula la sesión abierta a un [bot de Telegram](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#sessions), la hace predeterminada del bot o la desvincula. |
| **📜 Worker log** (Registro del worker) | Hay una conversación abierta | <kbd>Nuevo en 0.9.30</kbd> Muestra lo que el proceso worker de la conversación ha escrito en su registro, en vivo y con las credenciales ocultas. Consulta [más abajo](#worker-log). |
| **🤗 Select Models** (Seleccionar modelos) | Siempre | Elige qué modelos detectados aparecen en los selectores. Se guarda para todo el relay. Consulta [Seleccionar modelos](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models). |
| **🗂️ Change CWD** (Cambiar la carpeta de trabajo) | Hay una conversación abierta y no es un chat de Claude Cloud | Fija la carpeta para el próximo inicio, o vuelve a iniciar el agente en una carpeta nueva. Consulta [Cambiarla más tarde](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#change-cwd). |
| **🌿 Git changes** (Cambios de Git) | Hay una conversación abierta | Abre una ventana con la rama y los archivos modificados del repositorio git de la carpeta de trabajo de la conversación, un diff de cada archivo y un botón **⬇ Pull**. Consulta [Cambios de Git](https://github.com/oar-sh/oar/wiki/Cambios-de-Git-%28ES%29). |
| **☁️ Open on claude.ai** (Abrir en claude.ai) | Un chat de Claude Cloud cuya sesión en la nube existe | Abre la sesión en claude.ai. Consulta [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#working). |
| **🖼️ Media** (Multimedia) | Siempre | <kbd>Nuevo en 0.9.25</kbd> Muestra las imágenes, los vídeos y los archivos de todas las conversaciones del relay, en lugar de la conversación; elígelo otra vez para volver. Consulta [La galería multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery). |
| **⚙️ Settings** | Siempre | Abre el cuadro de diálogo de ajustes, con o sin una conversación. Consulta [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#opening). |
| **ℹ️ About OAR · *version*** (Acerca de OAR · *versión*) | Siempre, pero no en la vista compartida | <kbd>Nuevo en 0.9.11</kbd> Abre qué es este relay y qué ha hecho. Consulta [About OAR](#about). |
| **🌄 Restart web relay** (Reiniciar el relay web) | Siempre | Pone en cola un reinicio del relay. Mientras hay uno en cola, la etiqueta dice **🌄 Restart pending…** (Reinicio pendiente…). Consulta [más abajo](#restart). |
| **💤 Suspend host** (Suspender el host) | Salvo que se desactive en Settings | Pone en suspensión la máquina del relay cuando los agentes terminan. Mientras hay una en cola, la etiqueta dice **💤 Suspend pending…** (Suspensión pendiente…). Consulta [más abajo](#suspend). |
| **☠️ Kill session** (Matar la sesión) | Hay una conversación abierta; atenuada mientras no tiene sesión de worker | Detiene el worker de la conversación. Consulta [más abajo](#kill). |

Dos acciones que tenían versiones anteriores, **🗜️ Compact** (Compactar) y
**🔄️ Refresh history** (Actualizar el historial), ya no están en el menú.
Compactar es el comando `/compact` en el área de redacción; consulta
[Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29).

En la vista compartida solo queda Día o Noche, como botón de la cabecera o como
la única entrada del menú, y el botón del menú sigue funcionando aunque no se haya podido cargar la conversación compartida.

<a id="about"></a>

## About OAR (Acerca de OAR) <kbd>Nuevo en 0.9.11</kbd>

**ℹ️ About OAR** nombra la versión del relay en el menú, por ejemplo
`ℹ️ About OAR · 0.9.20`, y abre una ventana con qué es este relay y qué ha
hecho:

- la versión, el commit (en un checkout de git) y cuándo arrancó el relay;
- cada proveedor activado, con su versión de CLI y de SDK y si está en línea.
  DeepSeek no está en esta lista, aunque esté activado;
- conversaciones, turns y mensajes desde la primera conversación, turns por
  proveedor, y el consumo que informan los proveedores: solicitudes premium de
  Copilot, tokens y coste de Cursor y Grok, coste de Claude Cloud. Los turns de
  DeepSeek se cuentan, pero su gasto está en la [tarjeta de consumo](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#usage-card) de DeepSeek, no aquí;
- <kbd>Nuevo en 0.9.20</kbd> los tokens de siempre de cada proveedor, incluidos Claude,
  Claude API y DeepSeek, en una fila **Tokens (all time)** (Tokens, desde
  siempre): el total y, por separado, la entrada nueva, la salida, las
  escrituras en caché y las lecturas de caché, con `—` donde ningún turn
  informó del dato. Los turns de Copilot con tu propia clave tienen una fila
  propia, como **Tokens (all time), own OpenAI key** (Tokens, desde siempre,
  clave de OpenAI propia). En Claude API y DeepSeek, la fila dice hasta cuándo
  los días copiados de antes de la actualización llevan las escrituras en
  caché dentro de la entrada. [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#tokens)
  muestra los mismos tokens por día y por modelo;
- <kbd>Nuevo en 0.9.20</kbd> el archivo de base de datos con el que corre el relay, con su
  ruta y su tamaño, y una fila **Backups** (Copias de seguridad): la última
  copia con su hora y su tamaño, o por qué no hubo ninguna, cuántas se
  conservan de cuántas, y la carpeta;
- el tiempo en marcha y los workers que corren. <kbd>Nuevo en 0.9.21</kbd> Bajo la versión
  indica si todos ejecutan el build de este relay, por ejemplo *Workers: 14,
  all on this build* o *Workers: 14, 3 on an older build*; consulta
  [Los workers tras una actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle).

Con [**Check for updates automatically**](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#check) (Buscar actualizaciones automáticamente) activado, nombra la última
versión; con la comprobación desactivada, dice dónde activarla. No envía nada a
oar.sh por sí misma. Los espectadores de un enlace compartido no tienen la entrada.

La ventana lee `GET /api/about`, que necesita haber iniciado sesión. El relay
cuenta una base de datos grande en pasos pequeños y guarda los totales durante
un minuto, así que reabrir la ventana enseguida muestra los mismos números.

<a id="tmux"></a>

## La consola de tmux

Antes de 0.9.28 el menú tenía **🖥️ Inspect tmux console** (Inspeccionar la
consola de tmux), una vista de solo lectura del worker de la conversación
dibujada con xterm.js. Se eliminó en 0.9.28.
<kbd>Nuevo en 0.9.30</kbd> **📜 Worker log** muestra la salida del worker en la página;
consulta [más abajo](#worker-log). El archivo en sí es el
`worker-<session>.log` del worker; consulta [Registros](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs).
Los workers de sesión siguen ejecutándose bajo tmux donde está instalado.

<a id="worker-log"></a>

## Worker log (Registro del worker) <kbd>Nuevo en 0.9.30</kbd>

**📜 Worker log** muestra lo que el proceso worker de la conversación ha
escrito en su registro: sus líneas de depuración, sus errores y la salida del
proveedor. Está disponible en cualquier chat con worker, también en Claude
Cloud.

- **Dónde se abre.** Como la [consola](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#console)
  de una tarea en segundo plano: encima del área de redacción en una pantalla
  ancha, a pantalla completa en un teléfono. **×**, Escape, un clic fuera,
  el botón Atrás o abrir otra conversación lo cierran.
- **Qué muestra.** Las últimas 2.000 líneas, y las líneas nuevas en vivo
  mientras está abierto; **Jump to end ↓** (Ir al final) te lleva de vuelta
  después de desplazarte hacia arriba. **Load earlier** (Cargar anteriores)
  recorre hacia atrás, hasta 5 MB.
- **La cabecera** nombra el proveedor, la sesión, el tamaño del archivo y su
  última escritura, su ruta en el host del relay, y el archivo anterior
  (`.1`) al que pasó el registro previo cuando el worker se volvió a iniciar.
- **Las credenciales se ocultan** en el relay antes de que nada llegue a la
  página; el archivo del host no cambia. El filtro conoce las formas de las
  claves, los tokens, las cabeceras, las cookies y los pares `key=value`, así
  que un secreto con una forma poco habitual todavía puede verse. No hay
  descarga.
- **Quién puede leerlo.** Tú, en la página del relay, y el propio agente de la
  conversación, con [`read_worker_log`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#read-worker-log).
  Ninguna otra sesión ni ningún relay emparejado.

Un chat cuyo worker todavía no ha escrito nada dice *No worker log yet*
(Todavía no hay registro del worker) y nombra la carpeta de registros.

<a id="restart"></a>

## Restart web relay (Reiniciar el relay web)

**🌄 Restart web relay** pregunta antes y después pone en cola un reinicio del
relay. El reinicio espera hasta que no haya ningún turn en curso, así que nunca
interrumpe uno; un banner en todos los dispositivos muestra la espera. El relay
vuelve en unos instantes y la página abierta se reconecta. Cuánto espera, qué
sobrevive y qué se pierde se explica en
[Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart).

<kbd>Nuevo en 0.9.13</kbd> La ventana lista primero los turns de qué sesiones esperaría el
reinicio, cuántos mensajes retendría y qué tareas en segundo plano siguen en
ejecución. **🌄 Restart when idle** (Reiniciar cuando esté inactivo) pone en cola
el reinicio; **Restart now** (Reiniciar ahora) no espera. El banner nombra las
sesiones como enlaces, muestra cuánto lleva esperando y tiene **Restart now** y
**Cancel restart** (Cancelar el reinicio). Tras [**Ask after a queued relay
restart has waited**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays) (Preguntar cuando un reinicio del relay en cola lleve esperando) (30 minutos de forma
predeterminada) pregunta si reiniciar ahora, seguir esperando o cancelar. Elegir
la entrada del menú mientras hay un reinicio en cola muestra las mismas opciones.

Cualquier navegador con sesión iniciada puede poner en cola el reinicio: necesita
haber iniciado sesión y nada más. <kbd>Nuevo en 0.9.11</kbd> Antes de 0.9.11, el relay lo
rechazaba por la red local y desde un proxy en otra máquina, y aun así la página
informaba de que había funcionado. Cuando el relay rechaza ahora la solicitud,
la página muestra el motivo del relay, y una solicitud que no obtuvo respuesta
lo indica. Desde un terminal en la máquina del relay, `oar restart` hace lo mismo.

<a id="suspend"></a>

## Suspend host (Suspender el host)

**💤 Suspend host** (consulta también [Suspender el host](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29)) abre una ventana titulada *Suspend host* que lista lo que
sigue en ejecución (turns, agentes en segundo plano, ejecuciones de CI abiertas).
Si no hay nada en ejecución, pregunta *Put this PC to sleep?* (¿Poner este PC en
suspensión?) y la máquina se suspende 30 segundos después de que confirmes, con
un banner de cuenta atrás en todos los dispositivos que tiene un botón **Cancel**.
Con agentes aún activos, ofrece **💤 Suspend when idle** (Suspender cuando esté
inactivo): la máquina se suspende cuando han terminado y todo lleva 2 minutos en
calma. Vuelve a abrir la entrada (ahora **💤 Suspend pending…**) o usa el banner
para cancelar.

Solo funciona cuando el relay se ejecuta en Windows. En otro sistema, la ventana
dice *Host suspend is only available when the relay runs on Windows.* (La
suspensión del host solo está disponible cuando el relay se ejecuta en Windows.)
La entrada aparece de forma predeterminada en todos los sistemas. **Show Suspend
host action** (Mostrar la acción «Suspender el host») en **Settings →
Appearance** la muestra u oculta en tu navegador; consulta
[Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance).

<a id="kill"></a>

## Kill session (Matar la sesión)

**☠️ Kill session** pide confirmación y después detiene el worker de la
conversación y los procesos que inició. Un turn que estaba en curso termina y
necesita un reintento o un mensaje nuevo; la conversación, su historial y los
mensajes en cola se quedan, y el siguiente mensaje inicia un worker nuevo que
reanuda la sesión del proveedor. Úsalo cuando una conversación está atascada,
cuando **Stop** (Detener) no funciona, o cuando el agente debe empezar de nuevo
para tomar herramientas o ajustes nuevos. La entrada está atenuada mientras la
conversación no tiene sesión de worker. Los detalles están en
[Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#kill).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/menu/">oar.sh/es/docs/conversation/menu/</a>. Los cambios hechos aquí se sobrescriben.</sub>
