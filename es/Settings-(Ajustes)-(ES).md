<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Settings) · [Deutsch](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Settings** (Ajustes) es el cuadro de diálogo en el que activas proveedores,
fijas los límites con los que trabaja un relay, emparejas relays y eliges cómo
te avisa un dispositivo. Esta página es la tabla de consulta: una fila por
control. Cómo funciona una función se explica en la página a la que enlaza
cada fila.

<a id="opening"></a>

## Abrirlo

Abre el menú `︙` de la cabecera del chat y elige **⚙️ Settings** (Ajustes). No
necesitas una conversación abierta. En una instalación nueva, la pantalla vacía
tiene un botón **Open Settings** (Abrir Ajustes), y **New Chat** (Nuevo chat)
muestra **Open Settings → Providers** (Abrir Ajustes → Proveedores) mientras
ningún proveedor esté listo, así que puedes activar un proveedor antes del
primer chat.

El cuadro de diálogo tiene once pestañas, en este orden: **General**,
**Appearance** (Apariencia) <kbd>Nuevo en 0.9.26</kbd>, **Providers** (Proveedores),
**Tools** (Herramientas) <kbd>Nuevo en 0.9.46</kbd>, **Relays**, **Security** (Seguridad) <kbd>Nuevo en 0.9.27</kbd>, **Browser link** (Vínculo con el navegador) <kbd>Nuevo en 0.9.39</kbd>, **Previews** (Vistas previas), **Sharing** (Compartir)
<kbd>Nuevo en 0.9.11</kbd>, **Notifications** (Notificaciones) y **Bots** <kbd>Nuevo en 0.9.42</kbd>.
<kbd>Nuevo en 0.9.42</kbd> Las tiras de pestañas se desplazan de lado, con un degradado en
el borde, con cualquier ancho de ventana, así que en una ventana estrecha o con
un texto más grande la última pestaña ya no queda cortada. Antes de 0.9.28 había una
novena, [**Features**](#features) (Funciones).
Se vuelve a abrir en la pestaña que usaste por última vez, y **Providers** en
la subpestaña que usaste por última vez. El navegador recuerda ambas. La vista
de solo lectura de una conversación compartida no tiene Settings.

<kbd>Nuevo en 0.9.26</kbd> El aspecto de la interfaz web tiene una pestaña propia,
[Appearance](#appearance), y el nombre del relay y sus dos ajustes de reinicio
están arriba del todo en [Relays](#relays). Antes de 0.9.26 todos ellos
estaban en **General**. Cada ajuste conservó su valor y su valor
predeterminado.

<a id="stored"></a>

## Dónde se guarda un ajuste

| Se guarda | Significado |
|---|---|
| **Relay** | En la base de datos del relay. Se aplica a todos los navegadores que se conectan a este relay. |
| **Este navegador** | En el navegador que estás usando. Otro navegador u otro dispositivo conserva su propio valor. |
| **Relay, por dispositivo** | En el relay, pero por separado para cada dispositivo que se suscribió a las notificaciones. |

Solo ocho controles se guardan en el navegador: **Theme** (Tema), **Text
scaling** (Escala del texto), <kbd>Nuevo en 0.9.22</kbd> **Expand thoughts while an agent
works** (Expandir el razonamiento mientras un agente trabaja), **Tool lines
shown while an agent works** (Líneas de herramientas mostradas mientras un
agente trabaja), **Stream view: thoughts, tool calls and the reply in order**
(Vista de flujo: razonamiento, llamadas a herramientas y la respuesta en
orden), **Show Suspend host action** (Mostrar la acción
«Suspender el host»), **Jump to the end when I send a message** (Ir al final
al enviar un mensaje) y **Messages kept per conversation for switching back**
(Mensajes guardados por conversación para volver). Los seis primeros forman
la pestaña [Appearance](#appearance), los dos últimos están en **General**.
Todo lo demás es un ajuste del relay.

<a id="saving"></a>

## Cómo se guarda un cambio

- Los interruptores, controles deslizantes, selectores y opciones de
  **General**, **Appearance**, **Relays**, **Sharing** y **Notifications** se
  guardan en el momento en que los cambias. Un aviso breve o
  una línea bajo el control lo confirma.
- Los campos de texto se guardan cuando sales del campo: **Default CWD for new
  sessions** (Carpeta de trabajo predeterminada de las sesiones nuevas) en
  **General**, **Relay name** (Nombre del relay) y **Public address**
  (Dirección pública) en **Relays**.
- En las subpestañas de **Providers**, los campos de texto y los selectores
  necesitan el botón **Save …** (Guardar …) propio de la subpestaña. Los
  interruptores de activación de allí se guardan al instante.

<a id="general"></a>

## General

<kbd>Nuevo en 0.9.22</kbd> La pestaña está dividida en secciones con título:
**Reading** (Lectura), **Turns and tasks** (Turns y tareas), <kbd>Nuevo en 0.9.24</kbd>
**Models** (Modelos), <kbd>Nuevo en 0.9.26</kbd> **This computer** (Este equipo) y
**Updates** (Actualizaciones). La mayoría de las filas dicen dónde se guardan:
la línea de ayuda de un ajuste del relay termina en «A setting of this
relay.», la de un ajuste del navegador en «Saved in this browser.».

<kbd>Nuevo en 0.9.26</kbd> La sección **Appearance** pasó a ser una pestaña propia,
[Appearance](#appearance). **Relay name**, **After a relay restart, tell
interrupted sessions to carry on** (Tras reiniciar el relay, pedir a las
sesiones interrumpidas que continúen) y **Ask after a queued relay restart
has waited** (Preguntar cuando un reinicio del relay en cola lleve esperando)
pasaron a [Relays](#relays), y lo que quedó de la sección **This relay** (Este
relay) lleva el título **This computer**.

<a id="general-reading"></a>

### Reading (Lectura)

| Control | Tipo, dónde se guarda | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Jump to the end when I send a message** | Interruptor, este navegador | On | | <kbd>Nuevo en 0.9.11</kbd> Al enviar un mensaje vas al final de la conversación. Desactivado, te quedas donde estás leyendo. La transcripción nunca se mueve sola mientras lees más arriba; consulta [Desplazamiento](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#scrolling). |
| **Messages kept per conversation for switching back** | Control deslizante, este navegador | 200 mensajes | De 100 a 1.000 en pasos de 100, después *No limit* | <kbd>Nuevo en 0.9.12</kbd> Cuántos mensajes cargados conserva cada una de las ocho últimas conversaciones alrededor del punto en el que leías, para que [volver a ella](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#position) te lleve allí con los mensajes anteriores que habías cargado. *No limit* los conserva todos, a costa de la memoria de la página. |

<a id="general-turns"></a>

### Turns and tasks (Turns y tareas)

| Control | Tipo, dónde se guarda | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Max turn duration** (Duración máxima del turn) | Control deslizante, relay | 60 min | De 0 a 600 min, en pasos de 5; 0 muestra *No limit* | Lo máximo que puede durar un turn antes de que el relay lo devuelva a la queue. Consulta [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck). |
| **Background task timeout** (Tiempo límite de las tareas en segundo plano) | Control deslizante, relay | 4 h | De 0 a 600 min, en pasos de 5; 0 muestra *No limit* | Cuánto tiempo puede el [trabajo en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#timeout) por sí solo mantener viva una sesión después de su respuesta. Después se detienen las tareas. Consulta [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck). |
| **Mark a background task as quiet after** (Marcar una tarea en segundo plano como silenciosa tras) | Control deslizante, relay | 10 min | De 1 a 120 min, en pasos de 1 | <kbd>Nuevo en 0.9.12</kbd> Un comando de shell o un monitor en ejecución que no ha escrito nada durante este tiempo recibe un `no output for N min` en ámbar en su fila y en su consola. Consulta [Tareas silenciosas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#quiet). |
| **Stop idle session workers after** (Detener los workers de sesiones inactivas tras) | Control deslizante, relay | Never (Nunca) | De 1 a 24 h, en pasos de 1 h; un paso más allá de 24 h es *Never* | <kbd>Nuevo en 0.9.48</kbd> Detiene el worker de una sesión que lleva inactiva este tiempo, para liberar memoria; la sesión se queda y despierta con su siguiente mensaje. Las sesiones con **Keep awake** en sus ajustes 🧠, y las sesiones que vigilan a otras o reciben programaciones del relay, nunca se detienen. Consulta [Detener los workers inactivos](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#idle-stop). |
| **Keep sub-agent tool output** (Conservar la salida de herramientas de los subagents) | Selector, relay | 90 días | 7 días, 14 días, 30 días, 90 días, Always (Siempre) | Pasados estos días, el relay elimina, una vez al día, las entradas y resultados de herramientas de los registros de los [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#retention) terminados. Los pensamientos, respuestas, notas y el resumen de una línea de cada llamada se quedan. |

<a id="general-models"></a>

### Models (Modelos) <kbd>Nuevo en 0.9.24</kbd>

| Control | Tipo, dónde se guarda | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Check for new models** (Buscar modelos nuevos) | Interruptor, relay | On | | El relay pide por sí solo a cada proveedor activado su lista de modelos. Consulta [Buscar modelos nuevos](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#model-refresh). |
| **How often** (Con qué frecuencia) | Selector, relay | Cada 24 h | Cada 6 h, Cada 12 h, Cada 24 h, Cada 3 días, Cada 7 días | Cuánto tiempo puede quedarse sin cambios la lista de un proveedor antes de que el relay vuelva a preguntar. Desactivado mientras el interruptor está apagado. |
| **Check …** (Comprobar …) | Una casilla por proveedor activado, relay | On | | Sin marcar, deja a un proveedor fuera de la comprobación. Junto a cada una: `Last checked …`, como `Last checked 3 h ago`, `Last check failed …: <error>`, `Not checked yet`, o `Not set up` para un proveedor sin su clave o su CLI, que no se comprueba hasta que los tiene. |

Que un modelo nuevo empiece activado o no se ajusta por proveedor en
[**Select Models**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#new-models) (Seleccionar modelos).

<a id="general-projects"></a>

### Projects (Proyectos) <kbd>Nuevo en 0.9.46</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="Los ajustes de OAR en la pestaña General, en Projects: New milestones en Top, New slices en Bottom y, debajo, el texto de ayuda sobre dónde va un hito o un tramo nuevo"></picture></a>

| Control | Tipo, dónde se guarda | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **New milestones** (Hitos nuevos) | Selector, relay | Bottom (Abajo) | Bottom, Top (Arriba) | Dónde va un hito en la lista del proyecto cuando se añade sin un lugar: desde la página de un proyecto, por un agente o por una pipeline. |
| **New slices** (Tramos nuevos) | Selector, relay | Bottom | Bottom, Top | Lo mismo para un tramo nuevo en su hito. |

Un lugar que nombra un agente (`after`) siempre gana; un tramo movido a otro
hito sigue yendo al final, y una importación conserva el orden que leyó. El
hito actual y el siguiente tramo que recibe un agente siguen la lista, así
que con Top un hito nuevo pasa a ser el actual. Para un proyecto guardado en
otro relay, cuenta el ajuste de ese relay. Consulta
[Cambiar un proyecto en su página](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#edit).

<a id="general-computer"></a>

### This computer (Este equipo)

| Control | Tipo, dónde se guarda | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Default CWD for new sessions** | Texto, relay | vacío (la raíz del workspace del relay) | una ruta de carpeta en la máquina del relay | La carpeta de trabajo en la que arrancan las sesiones nuevas cuando no eliges ninguna. Consulta [Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29). |
| **Autostart (Windows)** (Inicio automático, Windows) | Tres opciones, relay | Off | Off; At sign-in (Al iniciar sesión) — terminal visible después de que inicies sesión; At system startup (Al encender) — sin interfaz, sin necesidad de iniciar sesión | Inicia el relay por sí solo. Solo se muestra cuando el relay se ejecuta en Windows (un grupo de botones de opción; en otros sistemas está oculto). Cambiar a *At system startup* o desde esa opción pide una confirmación de administrador en el propio PC; si se rechaza, no cambia nada. <kbd>Nuevo en 0.9.15</kbd> Las mismas reglas que [`oar autostart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#autostart): una entrada que no creó OAR (una tarea de arranque o un lanzador editados a mano, una tarea que creó otra persona, una entrada de Inicio hecha a mano) nunca se elimina ni se reemplaza, y un cambio que bloquea se rechaza indicando el motivo; `oar autostart <mode> --replace` la reemplaza y guarda una copia. Consulta [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows). |
| **Windows helper (koffi)** (Auxiliar de Windows, koffi) | Fila de estado | | | <kbd>Nuevo en 0.9.24</kbd> Solo en Windows: el estado de koffi, que la [comprobación del bloqueo](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock) del relay descarga bajo demanda, con **Retry** (Reintentar) tras una instalación fallida. Consulta [Filas de los SDK de agentes](#agent-sdk-rows). |

<a id="general-updates"></a>

### Updates (Actualizaciones)

| Control | Tipo, dónde se guarda | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Check for updates automatically** (Buscar actualizaciones automáticamente) | Interruptor, relay | Off | | Activado, el relay [pregunta a oar.sh](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#check) por la última versión unas dos veces al día. Desactivado, OAR no envía nada. Bloqueado cuando `OAR_NO_UPDATE_CHECK` está definida en el entorno del relay. |
| **Check for updates** (Buscar actualizaciones) | Botón | | | Comprueba ahora, diga lo que diga el interruptor. La línea de al lado muestra cuándo se hizo la última comprobación. Desactivado cuando `OAR_NO_UPDATE_CHECK` está definida. |
| **Update** (Actualizar) | Botón | | | Aparece cuando se encuentra una versión más reciente, con un enlace **release notes** (notas de la versión). La instala con npm y reinicia el relay cuando no hay ningún turn en curso ([Actualizar OAR](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#web)). Solo se muestra en una instalación global de npm; un checkout de git muestra en su lugar una indicación para hacer pull y reiniciar. |
| **Dismiss** (Descartar) | Botón | | | Oculta la versión encontrada hasta que aparezca una más reciente. No se ofrece para una actualización crítica. |
| **Cancel update** (Cancelar la actualización) | Botón | | | Aparece mientras se instala una actualización. La detiene. Debajo se despliega un **Update log** (Registro de actualización). |

Tras una actualización, una línea dice `Updated to <version>.` o que la
actualización no se aplicó; **Dismiss** la quita. El equivalente en la terminal
de los botones de actualización es
[`oar update`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#update).

La ventana de compactación automática no está aquí. Pertenece a cada
conversación; consulta [Compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#window).

<a id="appearance"></a>

## Appearance (Apariencia) <kbd>Nuevo en 0.9.26</kbd>

Cómo se ve la interfaz web en este dispositivo, y cómo se muestra un turn en
curso. La pestaña empieza con la línea *These settings are kept in this
browser; other devices keep their own.* (Estos ajustes se guardan en este
navegador; los demás dispositivos guardan los suyos.)

<a href="https://oar.sh/assets/shots/settings-appearance.es.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.es.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.es.light.png?v=0.9.46" alt="Ajustes de OAR en la pestaña Appearance: Theme en Dark, Text scaling al 100 %, Expand thoughts while an agent works activado, Tool lines shown while an agent works en 50 líneas, Stream view desactivado y Show Suspend host action activado"></picture></a>

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Theme** | Selector | Dark (Oscuro) | Dark, Light (Claro) | Los colores de la interfaz web ([Apariencia](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#theme)). También fija el icono y el color de la barra de herramientas de la app instalada. |
| **Text scaling** | Selector | 100 % | Del 50 % al 150 % en pasos del 10 % | <kbd>Nuevo en 0.9.21</kbd> [Hace zoom sobre toda la interfaz](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#text-size): el texto, los botones, los espacios, los menús y los cuadros de diálogo. Ctrl (o Cmd) con la rueda del ratón, o pellizcar con dos dedos, también lo cambian, en el mismo rango del 50 % al 150 %; entonces el selector muestra el valor intermedio. |
| **Expand thoughts while an agent works** | Interruptor | On (Activado) | | <kbd>Nuevo en 0.9.22</kbd> Abre el razonamiento en el turn en vivo, en las burbujas de subagents y en el visor de subagents. Desactivado, empieza plegado. Un pensamiento que pliegues o abras a mano se queda así. El cuadro de diálogo **🧠** tiene la misma opción como **💭 Thoughts** (Pensamientos). Consulta [El razonamiento mientras el agente trabaja](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#thoughts). |
| **Tool lines shown while an agent works** | Control deslizante | 50 líneas | De 10 a 500 líneas en pasos de 10, después *No limit* (Sin límite) | <kbd>Nuevo en 0.9.22</kbd> Por agente: el agente principal y cada subagent conservan esta cantidad de sus líneas de herramientas más recientes en la burbuja en vivo. El relay conserva hasta 500 por agente. Consulta [Líneas de herramientas](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#tool-lines). |
| **Stream view: thoughts, tool calls and the reply in order** | Interruptor | Off (Desactivado) | | <kbd>Nuevo en 0.9.22</kbd> Muestra el razonamiento y las llamadas a herramientas de un turn como una sola lista en el orden en que ocurrieron, con la respuesta al final. Los turns registrados antes de 0.9.22 conservan la disposición agrupada. El cuadro de diálogo **🧠** tiene la misma opción como **🧵 Stream view** (Vista de flujo). Consulta [Vista de flujo](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stream-view). |
| **Show Suspend host action** | Interruptor | On | | Muestra u oculta **💤 Suspend host** (Suspender el host) ([Suspender el host](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29#entry)) en el menú `︙`. La entrada se muestra de forma predeterminada, se ejecute el relay donde se ejecute, y nada la oculta por ti: la acción solo funciona cuando el relay se ejecuta en Windows, y en otro sistema su ventana dice «Host suspend is only available when the relay runs on Windows.» (La suspensión del host solo está disponible cuando el relay se ejecuta en Windows.) con un único botón **Close** (Cerrar). Desactívalo en un relay así. |

<a id="providers"></a>

## Providers (Proveedores)

Una subpestaña por proveedor, en este orden: **Copilot**, **OpenAI**, **Claude**,
**Claude API** <kbd>Nuevo en 0.9.18</kbd>, **Claude Cloud**, **Grok**, **Cursor**, **DeepSeek** <kbd>Nuevo en 0.9.17</kbd>. La página de cada proveedor explica
sus controles en detalle. [Proveedores](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#switching-on) muestra cómo
activarlos.

Todos los controles de estas subpestañas se guardan en el relay.

<a id="agent-sdk-rows"></a>

### Filas de los SDK de agentes <kbd>Nuevo en 0.9.24</kbd>

Las subpestañas **Claude**, **Claude API** y **DeepSeek** tienen una fila
**Claude Agent SDK**, y la subpestaña **Cursor** una fila **Cursor SDK**.
Muestran el SDK que el relay descarga para el proveedor; consulta
[SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks). Las tres filas de
Claude muestran un mismo SDK.

| Estado | Botón | Nota |
|---|---|---|
| **Not installed** (No instalado) | **Install** (Instalar) | El relay también lo instala cuando configuras el proveedor, o en su primer chat |
| **Installing…** (Instalando…) | **Cancel** (Cancelar) | **Installing by another OAR process (pid …)…** (Instalación por otro proceso de OAR, pid …) cuando otro relay u `oar sdk install` lo instala en la misma carpeta de SDK |
| **Installed** (Instalado) | **Reinstall** (Reinstalar) | |
| **Install failed** (Falló la instalación) | **Retry** | El error, y `Next automatic retry at <time>.` tras un fallo de red |
| **Not available on this platform** (No disponible en esta plataforma) | ninguno | No hay compilación del fabricante para el host del relay; nunca se reintenta |

Tras el estado, la línea nombra la versión que fija esta versión y la
instalada, por ejemplo `Installed · pinned 1.3.1 · installed 1.3.1`. Debajo se
despliega un **Install log** (Registro de instalación) con la salida de npm.
<kbd>Nuevo en 0.9.27</kbd> Un **Reinstall** que falla lo dice debajo de la fila,
`Reinstall failed: <reason>.
<folder> stays in use.`, mantiene la fila en **Installed** y abre el registro de
instalación. La fila **Windows helper (koffi)** de **General** funciona igual, pero no tiene
**Reinstall**.

<a id="copilot"></a>

### Copilot

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Enable GitHub Copilot** (Activar GitHub Copilot) <kbd>Nuevo en 0.9.30</kbd> | Interruptor | On (Activado); en un relay nuevo: activado cuando la CLI de Copilot está instalada y se ha ejecutado una vez en su primer arranque | | Ofrece Copilot en **New Chat**, en las listas de modelos y en **Check Usage**. Desactivado, los chats de Copilot conservan su historial pero no aceptan mensajes. Consulta [Activar y desactivar Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch). |
| **GitHub Copilot CLI** | Fila de estado con botones | | **Install**, **Update**, **Cancel**, **Dismiss** | Muestra si se [encuentra](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#finding) la CLI, su versión y dónde está. <kbd>Nuevo en 0.9.28</kbd> **Install** cuando falta, **Update** cuando está, cada uno tras una confirmación que nombra el comando; la salida se despliega como **Install log**. Consulta [Instalar y actualizar la CLI desde Ajustes](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install). |

Antes de 0.9.28, la subpestaña también tenía **Copilot engine** (Motor de
Copilot) y **Save Copilot settings** (Guardar los ajustes de Copilot); ahora
Copilot se ejecuta en un solo worker. Consulta [GitHub
Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#removed).

<a id="openai"></a>

### OpenAI

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI* (Necesita la CLI de GitHub Copilot) <kbd>Nuevo en 0.9.30</kbd> | Fila de estado con **Install** | | se muestra mientras falta la CLI de Copilot | Los chats de OpenAI se ejecutan en el worker de la CLI de Copilot, así que necesitan la CLI, pero no el inicio de sesión de Copilot ni el interruptor de Copilot. **Install** funciona como en la [subpestaña Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install). |
| **OpenAI API key** (Clave de API de OpenAI) | Campo de contraseña | vacío | | Tu clave. Déjalo vacío para conservar la clave guardada. |
| **Enable OpenAI API key for New Chat model selection** (Activar la clave de API de OpenAI en la selección de modelo de los chats nuevos) | Interruptor | activado tras el primer guardado | no disponible hasta que se guarda una clave | Ofrece OpenAI y [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image) en [**New Chat**](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider). |
| **Base URL** (URL base) | Texto | `https://api.openai.com/v1` | opcional | [Otro](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#base-url) endpoint compatible con OpenAI. |
| **Save OpenAI settings** (Guardar los ajustes de OpenAI) | Botón | | | Guarda los campos y lee la lista de modelos del endpoint. |
| Estado de la clave <kbd>Nuevo en 0.9.46</kbd> | Línea de estado | | | Si la clave funciona: *saved, not tested yet* (guardada, aún sin probar) hasta que se hace una llamada con ella, y después el resultado de la última llamada real (la lista de modelos, un turn de imagen o el paso de audio de una pipeline), con el error de OpenAI cuando falló, nunca ninguna parte de la clave. Una clave o una URL base nuevas vuelven a quedar sin probar. |
| **Remove saved key** (Quitar la clave guardada) | Botón | | | Tras una confirmación, elimina la clave y desactiva OpenAI. Se rechaza mientras una conversación de OpenAI tenga un mensaje. <kbd>Nuevo en 0.9.24</kbd> Qué modelos estaban activados se conserva para una clave que se añada más tarde. |
| **Daily image cap (USD)** (Límite diario de imágenes, USD) <kbd>Nuevo en 0.9.25</kbd> | Número | 5 | 0, o <kbd>Nuevo en 0.9.46</kbd> de 0,01 a 10.000, como máximo dos decimales; 0 es sin límite | Lo que pueden costar a este relay los turns de imagen por día, hora del relay, estimaciones incluidas. Cuando el gasto de hoy lo alcanza, los turns de imagen nuevos se rechazan. Consulta [El límite diario](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap). |
| **Save cap** (Guardar límite) <kbd>Nuevo en 0.9.25</kbd> | Botón | | | Guarda el límite: `Daily image cap saved: USD 5.00.`, o `Daily image cap off: image turns are not stopped by spend.` para 0. |
| Gasto de hoy <kbd>Nuevo en 0.9.25</kbd> | Línea de estado | | | Hoy frente al límite y este mes, por ejemplo `Today USD 1.20 of 5.00 · this month USD 7.80`; en ámbar desde el 80 %, en rojo en el límite. |
| **Allow past the cap for today** (Permitir hoy por encima del límite) <kbd>Nuevo en 0.9.25</kbd> | Botón | | se muestra mientras hay un límite y hoy no está permitido; **Allow for today** (Permitir por hoy) una vez alcanzado | Deja que los turns de imagen pasen del límite hasta medianoche, hora del relay. |
| **Stop allowing** (Dejar de permitir) <kbd>Nuevo en 0.9.25</kbd> | Botón | | se muestra solo, mientras hoy está permitido | Los turns de imagen vuelven a pararse en el límite. Mientras hoy está permitido, la línea de gasto sigue en ámbar, también por encima del límite. |
| **Daily audio cap (USD)** (Límite diario de audio, USD) <kbd>Nuevo en 0.9.46</kbd> | Número con **Save cap** | 2 | 0, o de 0,01 a 10.000, como máximo dos decimales; 0 es sin límite | Lo que pueden costar a este relay por día los [pasos de audio](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#audio) de las pipelines, hora del relay, estimaciones incluidas. Por encima, los pasos de audio fallan hasta medianoche o hasta que permitas más por hoy. Tiene su propia línea *Today USD x of y* y su **Allow past the cap for today**, como el límite de imágenes. |
| **Image presets** (Ajustes predefinidos de imagen) <kbd>Nuevo en 0.9.25</kbd> | Lista | los cinco integrados | propios: como máximo 30 | Los [ajustes predefinidos](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-presets) que pueden nombrar los chats de imágenes y los agentes. Los tuyos tienen **Delete** (Eliminar); los guardas desde los ajustes ⚙ de un chat de imágenes con **Save as preset…**. |

Antes de 0.9.43 la subpestaña también tenía **OpenAI model ID** (ID de modelo de
OpenAI), el modelo predeterminado. <kbd>Nuevo en 0.9.43</kbd> Ningún proveedor tiene modelo
predeterminado: un chat empieza con el
[modelo](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#sources) que nombra.

Consulta [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#setup).

<a id="claude"></a>

### Claude

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Claude Code CLI** | Fila de estado | | | Muestra el estado de la CLI. Los botones **Install**, **Update**, **Switch to native installer** (Cambiar al instalador nativo), **Cancel** y **Dismiss** aparecen según lo requiera el estado; se despliega un **Install log**. |
| **Claude Agent SDK** | Fila de estado | | | <kbd>Nuevo en 0.9.24</kbd> El SDK en el que se ejecutan los chats de Claude. Consulta [Filas de los SDK de agentes](#agent-sdk-rows). |
| **Relogin** (Volver a iniciar sesión) | Botón | | | Inicia desde el navegador un [inicio de sesión](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#relogin) en una cuenta de Claude: abre la página de inicio de sesión, pega el código en el campo **Paste the code from claude.ai** (Pega el código de claude.ai), **Submit code** (Enviar el código). **Copy link** (Copiar enlace) y **Cancel** están en la misma zona. |
| **Logout** (Cerrar sesión) | Botón | | | Tras una confirmación, [cierra la sesión](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#logout) de Claude en el host del relay. |
| **Enable Claude for New Chat model selection** (Activar Claude en la selección de modelo de los chats nuevos) | Interruptor | Off | | Ofrece Claude en **New Chat**. Se aplica al instante. |
| **Commit attribution** (Atribución de commits) | Selector | OAR | OAR — Co-authored-by: Open Agent Relay (model); Vanilla (Original) — la atribución propia de Claude Code; Off — sin atribución | Qué dicen sobre su autor los [commits y pull requests](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#attribution) que hace Claude. |
| **Claude background command limit** (Límite de comandos en segundo plano de Claude) <kbd>Nuevo en 0.9.12</kbd> | Control deslizante | 2 h | De 30 min a 8 h, en pasos de 30 minutos | Cuánto puede tardar un comando que Claude ejecuta en segundo plano antes de que Claude Code lo detenga, cuando Claude no le da un tiempo límite propio. <kbd>Nuevo en 0.9.17</kbd> También se aplica a los chats de DeepSeek, que también ejecutan Claude Code, y <kbd>Nuevo en 0.9.18</kbd> a los chats de Claude API. Consulta [Límite de comandos en segundo plano](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#background-limit). |
| **Save Claude settings** (Guardar los ajustes de Claude) | Botón | | | Guarda la atribución y el límite de comandos en segundo plano. |

Antes de 0.9.43 la subpestaña también tenía **Claude model ID** (ID de modelo de Claude).

Consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#setup) y su
[fila de la CLI](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#cli).

<a id="claude-api"></a>

### Claude API <kbd>Nuevo en 0.9.18</kbd>

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Claude Agent SDK** | Fila de estado | | | <kbd>Nuevo en 0.9.24</kbd> El SDK en el que se ejecutan los chats de Claude API, el mismo que en la subpestaña **Claude**. Consulta [Filas de los SDK de agentes](#agent-sdk-rows). |
| **Enable Claude API for New Chat and the billing switch** (Activar Claude API en Nuevo chat y el selector de facturación) | Interruptor | activado tras el primer guardado | no disponible hasta que se guarda una clave | Ofrece Claude API en [**New Chat**](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider) y el [selector de facturación](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing) en los chats de Claude. Se aplica al instante. |
| El campo de la clave bajo **Claude API**, *Claude Console API key…* (Clave de API de Claude Console…) | Campo de contraseña | vacío | | Tu clave. Se guarda en el relay y nunca se envía a los navegadores. Una vez guardada una clave, el campo dice *Saved API key (enter to replace)* (Clave de API guardada, escribe para reemplazarla); déjalo vacío para conservar la clave guardada. |
| **Monthly cap in US dollars (optional)** (Límite mensual en dólares estadounidenses, opcional) | Número | vacío: *No cap* (Sin límite) | De 0,01 a 1.000.000 | Rechaza turns nuevos con la clave cuando el gasto estimado de este mes lo alcanza. Consulta [Límite mensual](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap). |
| **Save Claude API settings** (Guardar los ajustes de Claude API) | Botón | | | Guarda los campos. Con una clave nueva lee los modelos que puede usar la clave. |
| **Refresh models** (Actualizar modelos) | Botón | | | Vuelve a preguntar a Anthropic qué modelos puede usar la clave. |
| **Remove saved key** | Botón | | | Tras una confirmación, elimina la clave y desactiva Claude API. Se rechaza mientras una conversación de Claude API tenga un mensaje o uno en cola. <kbd>Nuevo en 0.9.24</kbd> Qué modelos estaban activados se conserva para una clave que se añada más tarde. |
| **Claude tab** (Pestaña Claude) | Botón | | | Abre la subpestaña **Claude**. La atribución de commits, el límite de comandos en segundo plano, los niveles de effort y la ventana de compactación se comparten con Claude y se fijan allí. |

Antes de 0.9.43 la subpestaña también tenía **Default model** (Modelo predeterminado).

Consulta [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#api-key).

<a id="claude-cloud"></a>

### Claude Cloud

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat** (Activar Claude Cloud en Nuevo chat) | Interruptor | Off | se rechaza mientras el host no tenga inicio de sesión de Claude | Ofrece Claude Cloud en **New Chat** y activa las cifras de la cuenta en vivo en [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#claude-cloud) (Ver consumo). |
| **Claude login** (Inicio de sesión de Claude) | Botón | | | Salta a la subpestaña **Claude**, donde se cambia el inicio de sesión. Se muestra, junto con la línea de la cuenta, una vez cargados los ajustes. |
| **Cloud environment** (Entorno en la nube) | Selector | el primer entorno activo de la cuenta, guardado cuando activas Claude Cloud | los entornos de la cuenta, mostrados con nombre e id | El entorno en el que se [ejecutan](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#start) las sesiones en la nube nuevas. |
| **Save Claude Cloud settings** (Guardar los ajustes de Claude Cloud) | Botón | | | Guarda el entorno. |
| **Open claude.ai/code** (Abrir claude.ai/code) | Enlace | | | Abre claude.ai/code en una pestaña nueva. |

Antes de 0.9.43 la subpestaña también tenía **Default model** (Modelo predeterminado).

Consulta [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#setup).

<a id="grok"></a>

### Grok

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Grok CLI** | Fila de estado | | | Muestra el estado de la CLI, con **Install**, **Update**, **Switch to native installer**, **Cancel** y **Dismiss** según lo requiera el estado. |
| **Sign in** (Iniciar sesión) | Botón | | | Inicia un [inicio de sesión con código de dispositivo](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#login) en el host del relay. La zona muestra un enlace, **Copy link**, el código que hay que confirmar y **Cancel**. |
| **Sign out** (Cerrar sesión) | Botón | | | Tras una confirmación, [cierra la sesión](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#logout) de Grok en el host del relay. |
| **xAI API key** (Clave de API de xAI) | Campo de contraseña | vacío | de 8 a 512 caracteres ASCII imprimibles, sin espacios | <kbd>Nuevo en 0.9.41</kbd> Una [clave de API de xAI](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#api-key) para los chats de Grok, usada antes que `XAI_API_KEY` y el `grok login`. **Save key** (Guardar clave) la guarda; **Remove saved key** (Quitar la clave guardada), visible cuando hay una clave guardada, pregunta antes. La clave se queda en el relay y nunca se vuelve a mostrar; la línea bajo el campo dice si hay una guardada y qué credencial se usa. Guardar otra clave o quitarla reinicia los chats de Grok en curso con su siguiente mensaje. |
| **Enable Grok for New Chat model selection** (Activar Grok en la selección de modelo de los chats nuevos) | Interruptor | Off | | Ofrece Grok en **New Chat**. Se aplica al instante. |
| **Monthly allowance (USD)** (Asignación mensual, USD) | Número | vacío | 0 o más, con céntimos | Tu presupuesto mensual, para el medidor de lo que queda estimado en [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#grok). |
| **Billing resets on day of month** (Día del mes en que se reinicia la facturación) | Número | 1 | De 1 a 31 | El día en que empieza el ciclo de facturación. |
| **Save allowances** (Guardar asignaciones) | Botón | | | Guarda ambos campos. |
| **Reset tracked spend** (Restablecer el gasto registrado) | Botón | | | Tras una confirmación, borra el gasto contado en el ciclo. Úsalo tras un cambio de plan o de cuenta. |

Antes de 0.9.43 la subpestaña también tenía **Grok model ID** (ID de modelo de
Grok) y **Save Grok settings** (Guardar los ajustes de Grok).

Consulta [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#setup) y su
[asignación](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#allowance).

<a id="cursor"></a>

### Cursor

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Cursor SDK** | Fila de estado | | | <kbd>Nuevo en 0.9.24</kbd> El SDK en el que se ejecutan los chats de Cursor. Consulta [Filas de los SDK de agentes](#agent-sdk-rows). |
| **Cursor API key** (Clave de API de Cursor) | Campo de contraseña | vacío | | Tu clave. Se guarda en el relay y nunca se envía a los navegadores. Déjalo vacío para conservar la clave guardada. |
| **Enable Cursor for New Chat model selection** (Activar Cursor en la selección de modelo de los chats nuevos) | Interruptor | activado tras el primer guardado | no disponible hasta que se guarda una clave | Ofrece Cursor en **New Chat**. |
| **Save Cursor settings** (Guardar los ajustes de Cursor) | Botón | | | Guarda la clave y lee los modelos que puede usar la clave. |
| **Remove saved key** | Botón | | | Tras una confirmación, elimina la clave y desactiva Cursor. Se rechaza mientras una conversación de Cursor tenga un mensaje. <kbd>Nuevo en 0.9.24</kbd> Qué modelos estaban activados se conserva para una clave que se añada más tarde. |
| **Cursor Models pool (USD)** (Bolsa Cursor Models, USD) | Número | vacío | 0 o más, con céntimos | La asignación mensual de la bolsa Cursor Models. |
| **Other Models pool (USD)** (Bolsa Other Models, USD) | Número | vacío | 0 o más, con céntimos | La asignación mensual de la bolsa Other Models. |
| **Billing resets on day of month** | Número | 1 | De 1 a 31 | El día en que empieza el ciclo de facturación. |
| **Save allowances** | Botón | | | Guarda los tres campos. |
| **Reset tracked spend** | Botón | | | Tras una confirmación, vuelve a fijar la base del seguimiento. Úsalo tras un cambio de plan o de cuenta. |
| **Dashboard session token (live plan bars)** (Token de sesión del panel, barras del plan en vivo) | Campo de contraseña | vacío, o encontrado en el host | | El valor de la cookie `WorkosCursorSessionToken`. Desbloquea las barras *Included in plan* (Incluido en el plan) en vivo de [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#cursor). |
| **Save token** (Guardar token) / **Remove** (Quitar) | Botones | | | Guardan el token, o lo eliminan tras una confirmación. |

Antes de 0.9.43 la subpestaña también tenía **Cursor model ID** (ID de modelo de Cursor).

Consulta [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29#setup) y su
[consumo](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29#usage).

<a id="deepseek"></a>

### DeepSeek <kbd>Nuevo en 0.9.17</kbd>

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Claude Agent SDK** | Fila de estado | | | <kbd>Nuevo en 0.9.24</kbd> El SDK en el que se ejecutan los chats de DeepSeek, el mismo que en la subpestaña **Claude**. Consulta [Filas de los SDK de agentes](#agent-sdk-rows). |
| **Enable DeepSeek for New Chat model selection** (Activar DeepSeek en la selección de modelo de los chats nuevos) | Interruptor | activado tras el primer guardado | no disponible hasta que se guarda una clave | Ofrece DeepSeek en [**New Chat**](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider). Se aplica al instante. |
| El campo de la clave bajo **DeepSeek**, *DeepSeek API key…* (Clave de API de DeepSeek…) | Campo de contraseña | vacío | | Tu clave. Se guarda en el relay y nunca se envía a los navegadores. Una vez guardada una clave, el campo dice *Saved API key (enter to replace)*; déjalo vacío para conservar esa clave. Consulta [Clave de API](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#api-key). |
| **Commit attribution** | Selector | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)*; *Off: no attribution* (Desactivado: sin atribución) | Qué dicen sobre su autor los commits hechos en los chats de DeepSeek. |
| **Monthly budget (optional)** (Presupuesto mensual, opcional) | Número | vacío | 0 o más, con céntimos; vacío o 0 para no tener presupuesto | El presupuesto con el que la tarjeta de [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#deepseek) compara el gasto estimado de este mes natural (UTC). Consulta [Presupuesto mensual](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#monthly-budget). |
| **Budget currency** (Moneda del presupuesto) | Selector | USD ($) para un presupuesto nuevo | USD ($); CNY (¥); The balance's currency (may change) (Moneda del saldo, puede cambiar) | La moneda del presupuesto mensual. |
| **Starting balance (optional)** (Saldo inicial, opcional) | Número | vacío | 0 o más, con céntimos; vacío o 0 para medir desde el saldo tras la última recarga que ha visto el relay | El importe, en la moneda del saldo, desde el que mide la barra de saldo de la tarjeta, por ejemplo tu primera recarga. Al guardarlo se lee el saldo. Una recarga posterior lo reemplaza; la pestaña dice entonces que ya no se usa hasta que vuelvas a escribir un importe. Consulta [Saldo inicial](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#starting-balance). |
| **Advanced → Base URL** (Avanzado → URL base) | URL | vacío: `https://api.deepseek.com` | `https://`, o `http://` solo en esta máquina; sin nombre de usuario, contraseña, query ni fragmento | Otra dirección para la API de DeepSeek, por ejemplo un proxy. La clave se envía allí y a ningún otro sitio. |
| **Save DeepSeek settings** (Guardar los ajustes de DeepSeek) | Botón | | | Guarda los campos. Con una clave o una URL base nuevas lee los modelos que lista DeepSeek. |
| **Remove saved key** | Botón | | | Tras una confirmación, elimina la clave y desactiva DeepSeek. Se rechaza mientras una conversación de DeepSeek tenga un mensaje o uno en cola. <kbd>Nuevo en 0.9.24</kbd> Qué modelos estaban activados se conserva para una clave que se añada más tarde. |
| **Import usage export** (Importar exportación de consumo) | Dos campos de archivo, **Amount file** (Archivo de importes) y **Cost file** (Archivo de costes), y un botón | | los dos archivos CSV de la exportación de consumo de DeepSeek | Importa las cifras propias de DeepSeek para los días de la tarjeta de consumo que abarcan. La línea de debajo dice qué se importó. Consulta [Importar exportación de consumo](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#import-usage-export). |

Antes de 0.9.43 la subpestaña también tenía **Default model** (Modelo predeterminado).

Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29).

<a id="tools"></a>

## Tools (Herramientas) <kbd>Nuevo en 0.9.46</kbd>

Qué herramientas reciben las sesiones nuevas: las herramientas propias de OAR
(`relay_tool` y `preview`) y los tipos de herramientas integradas de la CLI:
**Shell**, **Edit files** (Editar archivos), **Read files** (Leer archivos),
**Web**, **Sub-agents** (Subagents) y **Skills**. Una tabla tiene
una fila por herramienta y una columna para **Global** y para cada proveedor
configurado (Claude, Claude API, DeepSeek, Copilot, Cursor, Grok); la celda
de un proveedor es **On** (Activado), **Off** (Desactivado) o **Global**
(sigue la columna global), y **—** donde las herramientas integradas de ese
proveedor no se pueden cambiar. Las sesiones de Claude Cloud y de OpenAI
Image no tienen herramientas de OAR y por eso no tienen selección de
herramientas. Se guarda en el relay.

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="Los ajustes de OAR en la pestaña Tools: una tabla con las filas relay_tool, preview, Shell, Edit files, Read files, Web, Sub-agents y Skills y las columnas Global, Claude, Claude API, DeepSeek, Copilot, Cursor y Grok; DeepSeek tiene Shell en Off, Grok muestra un guion en sus herramientas integradas y Cursor en Skills, un botón Apply bajo cada proveedor y Set all sessions to default debajo"></picture></a>

- **Los cambios valen para las sesiones nuevas.** Una sesión conserva las
  herramientas con las que se creó. **Set all sessions to default** (Poner
  todas las sesiones en los valores predeterminados), y también
  **Apply to <provider> sessions** (Aplicar a las sesiones de <provider>),
  da a las sesiones abiertas estos valores predeterminados, tras una
  confirmación que dice cuántas cambian; los turns en curso conservan sus
  herramientas hasta que terminan.
- La subpestaña de cada proveedor en [Providers](#providers) dice qué recibe
  una sesión nueva, por ejemplo *Tools for new sessions: built-in tools on*.
- Las herramientas de una sola sesión se cambian en la pestaña **🧰 Tools**
  de su modal 🧠; consulta
  [Ventana de contexto](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#tools).
- El relay rechaza las llamadas a `relay_tool` y `preview` de una sesión que
  las tiene desactivadas (403 `TOOL_DISABLED`); las llamadas del propietario
  no se ven afectadas. Las sesiones de Claude, Claude API y DeepSeek también
  ocultan al agente las herramientas desactivadas; su CLI se reinicia una
  vez, reanudando, cuando cambia la selección.
- **Copilot, Cursor y Grok** también dejan fuera lo desactivado, a partir del
  siguiente turn de la misma sesión. Copilot deja fuera las herramientas
  integradas de los tipos desactivados y rechaza sus llamadas. Cursor las
  quita del conjunto de herramientas del agente; sus subagents conservan sus
  propias herramientas salvo que **Sub-agents** también esté desactivado, y
  **Skills** no se puede cambiar allí; su generación de imágenes cuenta como
  **Edit files**, porque escribe la imagen en el workspace. Las herramientas
  integradas propias de Grok no se pueden cambiar; su `relay_tool` y su
  `preview` sí.
- **Los agentes** pueden fijar las herramientas de una sesión con
  `relay_tool`, nunca por encima de estos valores predeterminados; consulta
  [Las herramientas de una sesión](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#session-tools).
- **Una selección, no un sandbox.** El relay hace cumplir los interruptores
  de arriba; una sesión con **Shell** activado puede seguir haciendo buena
  parte del mismo trabajo con comandos. Consulta
  [Límites de esta protección](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#not-closed).

<a id="relays"></a>

## Relays

Los ajustes propios de este relay, el emparejamiento con otros relays de OAR,
y lo que pueden hacer los agentes entre relays. Todos los controles se guardan
en el relay. <kbd>Nuevo en 0.9.26</kbd> La pestaña empieza con el nombre y la dirección de
este relay y los dos ajustes de reinicio.

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Relay name** | Texto | vacío | hasta 60 caracteres | El nombre de la [app instalada](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#name) en todos los dispositivos, y el nombre con el que los [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#identity) conocen a este relay. Mientras esté vacío, la app se llama `OAR` y los relays emparejados ven el nombre de host de la máquina. <kbd>Nuevo en 0.9.26</kbd> El campo vacío muestra ese nombre de host como texto de ejemplo, donde antes mostraba `OAR`, y un cambio de nombre hecho en otro dispositivo aparece en un Settings abierto sin volver a abrirlo. Se guarda cuando sales del campo; vaciarlo lo restablece. |
| **Public address** | Texto | vacío; el texto de ejemplo del campo muestra la dirección de la página que tienes abierta, salvo que sea `localhost` | una dirección `https://` (`http://` sin cifrar solo en loopback y redes privadas) | Cómo llegan otros relays a este. Se guarda cuando sales del campo. Necesario para **Also add this relay there** (Añadir también este relay allí); si sigue vacío cuando añades un relay, se guarda la dirección de la página desde la que emparejas. Consulta [Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#identity). |
| **After a relay restart, tell interrupted sessions to carry on** | Interruptor | Off | | <kbd>Nuevo en 0.9.13</kbd> Una sesión cuyo turn cortó definitivamente un reinicio del relay recibe una nota del relay cuando vuelve, que pide al agente que compruebe qué estaba haciendo y continúe. Tu mensaje nunca se vuelve a enviar; las sesiones inactivas, archivadas y en pausa no reciben nada. Consulta [Pedir a una sesión interrumpida que continúe](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#carry-on). |
| **Ask after a queued relay restart has waited** | Selector | 30 min | 5 min, 10 min, 15 min, 30 min, 1 h, 2 h, 4 h, No limit | <kbd>Nuevo en 0.9.13</kbd> Un reinicio del relay en cola espera a los turns en curso y mientras tanto retiene los mensajes nuevos. Pasado este tiempo, el banner pregunta si reiniciar ahora, seguir esperando o cancelar; nunca reinicia mientras haya turns en curso, y sigue reiniciando en cuanto terminan. *No limit* espera hasta que terminan los turns. Consulta [Cuando la espera es larga](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#max-wait). |
| **Accept prompts from other relays' agents** (Aceptar prompts de agentes de otros relays) | Interruptor | On | | Desactivado, los agentes de los relays emparejados pueden seguir leyendo las sesiones de aquí, pero no pueden enviar prompts, iniciar sesiones, responder preguntas ni detener turns. Consulta [Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#inbound). |
| **Agents may start and use sessions on this relay** (Los agentes pueden iniciar y usar sesiones en este relay) | Interruptor | Off | | Permite a los agentes iniciar y usar otras sesiones en este relay con la herramienta `relay_tool`. La primera vez en una conversación pide tu [aprobación](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#approval). Se muestra cuando el relay responde con sus ajustes. Consulta [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#setup). |
| **Longest wait per tool call** (Espera máxima por llamada a herramienta) | Control deslizante | 10 min | De 2 a 60 min, en pasos de 1 min | Cuánto puede un agente [esperar a una sesión](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#waiting) en una llamada, en este relay o en uno emparejado. Funciona tanto si el interruptor de arriba está activado como si no. Una nota junto al interruptor indica cuántas sesiones pueden trabajar a la vez por conversación. |
| **Loop guard** (Protección contra bucles) | Número | 30, *Ask after 30 prompts* (Preguntar tras 30 prompts) | 0, o de 10 a 500 en pasos de 10; 0 es *Never ask* (No preguntar nunca) | <kbd>Nuevo en 0.9.28</kbd> Cuántos prompts puede enviar el agente de una conversación a otros agentes, aquí o en un relay emparejado, sin un mensaje tuyo antes de que el siguiente te pregunte. Un cambio se aplica al instante. Funciona tanto si el interruptor de arriba está activado como si no. Consulta [La protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard-setting). |
| **Loop guard off for:** (Protección contra bucles desactivada en) | Lista | vacía | | <kbd>Nuevo en 0.9.28</kbd> Las conversaciones para las que respondiste **Allow for this session** (Permitir en esta sesión) en una tarjeta de la protección contra bucles, cada una con **Revoke** (Revocar), que hace que la protección contra bucles vuelva a preguntar allí. |
| **Agent rights: Create session groups** (Derechos de los agentes: Crear grupos de sesiones) | Dos opciones | Ask (Preguntar) | Ask, Always allow (Permitir siempre) | <kbd>Nuevo en 0.9.34</kbd> Si un agente puede crear un grupo de sesiones que aún no existe cuando inicia o mueve una sesión. **Ask** muestra una tarjeta en el turn del agente (**Allow once**, **Allow for this session**, **Always allow**, **No**); **Always allow** deja que cualquier agente de este relay lo haga sin preguntar. Consulta [Grupos de sesiones para agentes](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups). |
| **Create session groups allowed for:** (Crear grupos de sesiones permitido en) | Lista | vacía | | <kbd>Nuevo en 0.9.34</kbd> Las sesiones para las que respondiste **Allow for this session** en esa tarjeta, la más reciente primero, cada una con **Revoke**, que hace que la tarjeta vuelva a preguntar allí. Una sesión así termina con su conversación, cuando se archiva o se elimina. |
| **Agent rights: Create projects** (Derechos de los agentes: Crear proyectos) | Dos opciones | Ask | Ask, Always allow | <kbd>Nuevo en 0.9.35</kbd> Si un agente puede crear un proyecto en este relay. **Ask** muestra una tarjeta en el turn del agente; **Always allow** deja que cualquier agente de este relay lo haga sin preguntar. Debajo, las sesiones para las que respondiste **Allow for this session**, la más reciente primero, cada una con **Revoke**. Consulta [Lo que necesita tu permiso](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#rights). |
| **Agent rights: Plan milestones and slices** (Derechos de los agentes: Planificar hitos y tramos) | Dos opciones | Ask | Ask, Always allow | <kbd>Nuevo en 0.9.35</kbd> Si un agente puede planificar un proyecto: cambiar su nombre u objetivo, añadir, reordenar y descartar sus hitos y tramos, recuperar un tramo descartado y cambiar las notas de un tramo; <kbd>Nuevo en 0.9.45</kbd> y vincular una pipeline a un proyecto con `project:` en su cabecera; consulta [Reflejar las ejecuciones en un proyecto](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#project). **Ask** y **Always allow** funcionan como arriba. Debajo, las sesiones para las que respondiste **Allow for this session**, la más reciente primero, cada una con **Revoke**. Consulta [Lo que necesita tu permiso](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#rights). |
| **Agent rights: Close, park and unpark milestones** (Derechos de los agentes: Cerrar, aparcar y reanudar hitos) | Dos opciones | Ask | Ask, Always allow | <kbd>Nuevo en 0.9.35</kbd> Si un agente puede cerrar un hito, y <kbd>Nuevo en 0.9.36</kbd> aparcarlo y reanudarlo. Antes de 0.9.36 se llamaba **Close milestones** (Cerrar hitos). **Ask** y **Always allow** funcionan como arriba. Debajo, las sesiones para las que respondiste **Allow for this session**, la más reciente primero, cada una con **Revoke**. Consulta [Lo que necesita tu permiso](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#rights). |
| **Agent rights: Create pipelines** (Derechos de los agentes: Crear pipelines) | Dos opciones | Ask | Ask, Always allow | <kbd>Nuevo en 0.9.45</kbd> Si un agente puede crear una pipeline en este relay. **Ask** (Preguntar) muestra una tarjeta en el turn del agente (**Allow once**, **Allow for this session**, **Always allow**, **No**); **Always allow** (Permitir siempre) deja que cualquier agente de este relay lo haga sin preguntar. Cambiar, ejecutar o controlar una pipeline existente pregunta en una tarjeta propia. Ver [El permiso de ejecución](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#grant). |
| **Remote relays** (Relays remotos) | Lista | vacía | | Los relays emparejados. Cada fila tiene un menú **Agents may** (Los agentes pueden), con *Read only* (Solo lectura), *Read and prompt* (Leer y enviar prompts) o *Full* (Acceso total), y los botones **Check** (Comprobar) y **Remove**, además de un enlace **Open** (Abrir) cuando el relay tiene una dirección utilizable. Consulta [Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#agents-may). <kbd>Nuevo en 0.9.27</kbd> Una etiqueta dice cómo inicia sesión el relay: **Keyed** (Emparejado con claves), **Legacy token** (Token heredado), **Old version** (Versión antigua), **One way** (En un solo sentido), **Inbound only** (Solo entrante) o **Re-add from link** (Volver a añadir desde el enlace), con *N refused claims since start* si hubo alguna; los botones **Re-pair** (Volver a emparejar), **Renew key** (Renovar la clave) y **Revoke key** (Revocar la clave) actúan sobre sus claves, y **Confirm** (Confirmar) acepta una dirección o un id de relay cambiados. Consulta [Claves y nuevo emparejamiento](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#keys). <kbd>Nuevo en 0.9.39</kbd> Cada fila, también las de solo entrante, tiene **may use my linked browsers** (puede usar mis navegadores vinculados), desactivado por defecto: los agentes de ese relay pueden usar los navegadores vinculados a este relay, y su propio usuario sigue permitiendo cada conversación en una tarjeta allí. Consulta [Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#paired). <kbd>Nuevo en 0.9.45</kbd> Cada fila tiene además **run pipeline scripts for it** (ejecutar scripts de pipelines para él; desactivado por defecto): las pipelines de ese relay pueden ejecutar aquí sus pasos de script, y llamar a las pipelines de este relay, como el usuario de este relay; necesita *Full* en ambos sentidos: el permiso *Full* para ese relay aquí, y el permiso de ese relay para este también *Full*. Ver [Pasos en un relay emparejado](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#paired). |
| **This browser on your paired relays** (Este navegador en tus relays emparejados) | Lista | | | <kbd>Nuevo en 0.9.27</kbd> Por cada relay emparejado, **Sign in there** (Iniciar sesión allí) y **Turn on push there** (Activar las notificaciones push allí), cada uno en una ventana nueva: cada relay tiene su propio inicio de sesión y sus propios dispositivos push. Un relay en el host de esta página con otro puerto se marca: los dos comparten una cookie de inicio de sesión y se cierran la sesión el uno al otro. |
| **Add a relay** (Añadir un relay) | Texto | vacío | | La dirección web del otro relay. Pulsa Enter o **Add** (Añadir). |
| **Token of the other relay** (Token del otro relay) | Campo de contraseña | oculto | | Se muestra tras **Use a different token** (Usar otro token), o cuando el otro relay no aceptó lo que envió este relay. <kbd>Nuevo en 0.9.27</kbd> Hace falta cuando la dirección pegada no lleva `?token=`: este relay nunca envía su propio token. Se usa una vez y nunca se guarda. |
| **Use a different token** | Botón | | | Muestra el campo del token. |
| **Also add this relay there** | Casilla | Marcada | | Empareja en ambos sentidos: el otro relay recibe la dirección pública de este relay. <kbd>Nuevo en 0.9.27</kbd> Con 0.9.27 o posterior en ambos, cada relay inicia sesión después en el otro con una clave propia. Sin marcar, el emparejamiento es en un solo sentido: el otro relay le da a este una clave y lo muestra como **Inbound only**. |
| **Add** | Botón | | | Empareja el relay. |

<a id="security"></a>

## Security (Seguridad) <kbd>Nuevo en 0.9.27</kbd>

Quién puede usar este relay: los navegadores con sesión iniciada, un enlace de
inicio de sesión para un dispositivo más y el token del relay. Ni los agentes ni
los relays emparejados pueden abrir esta pestaña. Cómo funciona se explica en
[Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29). <kbd>Nuevo en 0.9.45</kbd> También los secretos de las pipelines y la carpeta de pipelines.

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Browsers signed in** (Navegadores con sesión iniciada) | Lista | | | Cada navegador con una sesión aquí, este primero, con la etiqueta *this browser*: nombre, cuándo y cómo inició sesión, cuándo se vio por última vez, última dirección, o *this host (forwarded for …)* (este host, reenviado para …) para uno que llegó a través de un proxy o un túnel en el host del relay. Por fila: **Rename** (Renombrar) y **Sign out**. Consulta [Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#settings). |
| **Sign out all other browsers** (Cerrar sesión en todos los demás navegadores) | Botón | | | Termina todas las sesiones salvo la de este navegador, tras una confirmación. |
| **Sign out this browser** (Cerrar sesión en este navegador) | Botón | | | Termina la sesión de este navegador y muestra el cuadro de inicio de sesión, tras una confirmación. |
| **Make a sign-in link** (Crear un enlace de inicio de sesión) | Botón | | | Crea un enlace que inicia sesión en un navegador más, una sola vez, en un plazo de 10 minutos, con **Copy** (Copiar) y **Show QR code** (Mostrar el código QR). Un enlace nuevo anula el anterior. Consulta [Iniciar sesión en otro dispositivo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device). |
| **Generate new relay token** (Generar un nuevo token del relay) | Botón | | | Pregunta antes y luego muestra una vez un token del relay nuevo, con **Show** (Mostrar), **Save in password manager** (Guardar en el gestor de contraseñas), **Copy** y **Copy pairing link** (Copiar el enlace de emparejamiento), y los relays emparejados que todavía lo necesitan. El token anterior deja de funcionar al instante. Mientras se recomienda un token nuevo, a su lado hay una etiqueta *Recommended* (Recomendado). Consulta [Generar un nuevo token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#rotate). |
| **Secrets** (Secretos) | Lista y formulario | vacía | **Name** (Nombre): una letra mayúscula, luego hasta 63 mayúsculas, dígitos o `_`; **Value** (Valor): hasta 8.192 caracteres; 200 secretos | <kbd>Nuevo en 0.9.45</kbd> Valores que los pasos http de una pipeline usan como `{{ secret.NAME }}`. **Save** (Guardar) guarda un nombre y su valor, y guardar un nombre existente sustituye su valor. La lista solo muestra los nombres y cuándo se fijó, cambió y usó por última vez cada uno; un valor no vuelve a mostrarse nunca. <kbd>Nuevo en 0.9.47</kbd> Bajo cada nombre, una descripción tuya (qué bot, qué plataforma), texto plano de hasta 200 caracteres: haz clic en ella para editarla; Intro o salir del campo la guarda, Escape conserva lo que había, y una vacía la borra. Ver [Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#file). |
| **Safe folders** (Carpetas seguras) <kbd>Nuevo en 0.9.46</kbd> | Lista y formulario: **Folder** (Carpeta), **Label** (Etiqueta), **Add** (Añadir) | vacía | rutas completas (en Windows con la unidad); ninguna ruta de red ni de dispositivo, ningún segmento `.git`, ni una raíz, ni tu carpeta personal o una carpeta que la contenga, ni la carpeta de datos o de configuración del relay | Carpetas en las que un borrado que Claude Code te pide aprobar (`rm`, `rmdir`, `Remove-Item`) se ejecuta sin la tarjeta Safety check, cuando cada ruta que nombra es una ruta completa estrictamente por debajo de una de ellas. Cualquier otro Safety check conserva su tarjeta. Solo sesiones de Claude, Claude API y DeepSeek. Consulta [Carpetas seguras](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#safe-folders). |
| **Pipeline folder** (Carpeta de pipelines) | Texto | vacío: la raíz del workspace | la ruta absoluta de una carpeta existente; en Windows con letra de unidad o recurso compartido de red | <kbd>Nuevo en 0.9.45</kbd> La carpeta a la que se limita el trabajo de las pipelines: los pasos de script, las carpetas de trabajo de los ejecutores con marcadores y los archivos espejo deben estar dentro de ella, en lugar de la raíz del workspace. **Save** la aplica a los pasos que empiezan desde entonces; vaciarla vuelve a la raíz del workspace. De solo lectura cuando la fija `COPILOT_PIPELINE_ROOT`. Se guarda en `config.json` como `pipelineRoot`. Ver [La carpeta de pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#folder). |
| **Direct prompts from host scripts** (Prompts directos desde scripts del host) <kbd>Nuevo en 0.9.47</kbd> | Interruptor | Desactivado | | Permite que un script de esta máquina que usa el token de la CLI (`oar agent-token`) envíe un prompt a una sesión con `POST /api/message`, sin `relay_tool`. Esos prompts se saltan la protección contra bucles, los límites de saltos y de frecuencia, la tarjeta del modo ask y la comprobación del modelo, y se ponen en cola tal como está la sesión. El propio token de agente de una sesión sigue rechazado. Un agente con un shell en esta máquina también puede imprimir un token de la CLI. Consulta [Prompts de agentes y scripts](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#prompts). |

<a id="browser-link"></a>

## Browser link (Vínculo con el navegador) <kbd>Nuevo en 0.9.39</kbd>

Vincula la extensión de navegador de OAR de esta máquina con el relay, para
que los agentes puedan ver las pestañas que compartes en ella. Cómo funciona
está en [Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29).

| Control | Tipo | Por defecto | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Agents may use linked browsers** (Los agentes pueden usar los navegadores vinculados) | Interruptor | Desactivado | | Se guarda en el relay. Activado, la primera llamada `browser` de un agente en una conversación te pregunta igualmente en una tarjeta: **Allow once** (Permitir una vez), **Allow for this session** (Permitir en esta sesión) o **No**. Desactivado, se rechaza toda llamada. <kbd>Nuevo en 0.9.41</kbd> Los eventos de pestañas (`browser_tab_shared`, `browser_tab_unshared`) también lo siguen: mientras está desactivado, ningún agente se suscribe a ellos, y desactivarlo descarta los que aún esperan en este relay. Consulta [El ajuste y la tarjeta](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#allow). |
| **Make a pairing code** (Crear un código de emparejamiento) | Botón | | | Bajo **Link a browser** (Vincular un navegador). Crea un código para la extensión, con **Copy** (Copiar); vale una vez, durante 10 minutos, y uno nuevo sustituye al anterior. |
| **Relay URL for the extension** (URL del relay para la extensión) | Texto | | | La dirección que introduces en la extensión, en `127.0.0.1`: la extensión se vincula solo por loopback. |
| **Linked browsers** (Navegadores vinculados) | Lista | vacía | | Cada navegador vinculado: su etiqueta, *Connected* o *Not connected* (conectado o no conectado), cuándo se vinculó y cuándo se vio por última vez, su id de extensión y, mientras está conectado, las pestañas que comparte con su sitio, título y modo: *look* o *debug*, *paused*. **Revoke** (Revocar) quita el vínculo y cierra su conexión. <kbd>Nuevo en 0.9.44</kbd> Una entrada que no está conectada, con un emparejamiento posterior del mismo nombre de navegador, muestra *replaced* (reemplazado) con la hora de ese emparejamiento. Cada una de las demás entradas dice *Share from the copy with this ID. Another copy of the extension cannot reach agents.* Dos navegadores conectados con el mismo nombre funcionan los dos, y ninguno se marca. Consulta [Vincular un navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#linking). |

<a id="previews"></a>

## Previews (Vistas previas)

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Maximum live previews** (Máximo de vistas previas en vivo) <kbd>Nuevo en 0.9.32</kbd> | Control deslizante | 8, o `previews.maxLive` | De 0 a 128 | Cuántas [vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#manage) pueden estar activas a la vez, para todo el relay. Se aplica al instante, sin reiniciar. Bajarlo no cierra ninguna: las nuevas se rechazan hasta que haya menos activas. Con 0 no se publica ninguna vista previa nueva. Una vez guardado, manda sobre `previews.maxLive` de `config.json`. Solo tú puedes cambiarlo. |
| **Live previews** (Vistas previas en vivo) | Lista | vacía | | Cada [vista previa](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#manage) publicada en este relay, de todas las conversaciones. Cada fila tiene **Open**, **Copy link** y **Close**, y <kbd>Nuevo en 0.9.11</kbd> dice cuándo se publicó la vista previa y cuándo se abrió por última vez. Una vista previa que el relay no pudo comprobar al arrancar aparece como no servida. Las vistas previas no caducan solas y sobreviven a un reinicio del relay; duran hasta que las cierras o eliminas su conversación. Todos los enlaces son públicos. |

<a id="sharing"></a>

## Sharing (Compartir) <kbd>Nuevo en 0.9.11</kbd>

Tus [conversaciones compartidas](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) y lo que muestran sus enlaces. Todos los controles
se guardan en el relay y se aplican a todos los enlaces.

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Shared conversations** (Conversaciones compartidas) | Lista | vacía | | Cada conversación que tiene un enlace, con cuándo se compartió y se abrió por última vez, cuántas veces y por cuántos espectadores. Por fila: **Copy link**, **Renew link** (Renovar el enlace), **Stop sharing** (Dejar de compartir) y **Access log** (Registro de accesos). Consulta [Tus enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#manage). |
| **Store viewer IP addresses** (Guardar las direcciones IP de los espectadores) | Interruptor | On | | Si las entradas nuevas del [registro de accesos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#access-log) guardan la dirección IP del espectador. Al desactivarlo se ofrece eliminar las direcciones ya guardadas. |
| **Paths and file names** (Rutas y nombres de archivo) | Tres opciones | Hide the path, show the file name (Ocultar la ruta, mostrar el nombre del archivo) | Show every path and file name (Mostrar todas las rutas y nombres de archivo); Hide the path, show the file name; Hide paths and file names (Ocultar rutas y nombres de archivo) | Qué muestran los enlaces compartidos de las rutas del host del relay. Consulta [Rutas y nombres de archivo](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#paths). |

Las vistas previas necesitan antes una configuración en el relay; consulta
[preview](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#setup).

<a id="notifications"></a>

## Notifications (Notificaciones)

Las [notificaciones push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) se configuran por dispositivo. La página debe abrirse por HTTPS (o
`localhost`) y el navegador debe admitir Web Push; si no, la sección dice por
qué no se puede usar. Las notificaciones solo se envían mientras ningún
dispositivo tenga la app en primer plano. Todos los controles se guardan en el
relay, por separado para cada dispositivo.

| Control | Tipo | Predeterminado | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Enable push notifications on this device** (Activar las notificaciones push en este dispositivo) | Interruptor | Off | | Pide permiso al navegador y suscribe este dispositivo. Al desactivarlo se conserva la suscripción y se deja de enviar. |
| **Include conversation title** (Incluir el título de la conversación) | Interruptor | Off | | Añade el título de la conversación a la notificación. |
| **Message preview** (Vista previa del mensaje) | Selector | None (generic text) (Ninguna, texto genérico) | None (generic text); Truncated (Truncado); Full text (Texto completo) | Cuánto del mensaje muestra la notificación. |
| **Preview length (characters)** (Longitud de la vista previa, caracteres) | Número | 80 | De 20 a 500 | La longitud de una vista previa truncada. Solo activo con **Truncated**. |
| **Questions from the agent** (Preguntas del agente) | Interruptor | On | | Avisa cuando un agente te hace una [pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29). Las opciones cortas (hasta tres) se convierten en botones de la notificación. |
| **Turn completed** (Turn completado) | Interruptor | On | | Avisa cuando termina un turn. No se envía para un turn que inició el agente de otro relay, ni para un turn que responde a un evento del relay. |
| **Turn failed** (Turn fallido) | Interruptor | On | | Avisa cuando falla un turn. Las mismas excepciones que **Turn completed**. |
| **Boards (plan reviews)** (Tableros, revisiones de plan) | Interruptor | On | | Avisa cuando un [tablero del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29#notifications) espera revisión. |
| **CLI went offline** (La CLI se desconectó) | Interruptor | Off | | Avisa cuando el relay pierde la conexión con el host de la CLI. Siempre con texto genérico. |
| **Host suspend fired or was dropped** (Suspensión del host ejecutada o descartada) | Interruptor | On | | Avisa cuando una [suspensión del host](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29#notification) en cola se ejecuta o se descarta. Su texto se muestra diga lo que diga **Message preview**. |
| **A new browser signed in (sent even while the app is open)** (Un navegador nuevo inició sesión, se envía aunque la app esté abierta) | Interruptor | On | | <kbd>Nuevo en 0.9.27</kbd> Avisa cuando otro navegador inicia sesión en este relay, aunque un dispositivo tenga la app abierta, nunca al navegador nuevo. Tiene una acción **Sign it out** (Cerrar su sesión). Consulta [Avisos de nuevos inicios de sesión](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** (Relay en pausa, su disco no admite escrituras, y reanudado) | Interruptor | On | | <kbd>Nuevo en 0.9.46</kbd> Avisa cuando el relay entra en pausa (como mucho una vez cada 15 minutos) y cuando se reanuda. Consulta [Relay en pausa](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#storage-hold). |
| **Queued relay restart waited its maximum time** (El reinicio del relay en cola esperó el tiempo máximo) | Interruptor | On | | <kbd>Nuevo en 0.9.13</kbd> Avisa cuando un reinicio del relay en cola ha esperado lo fijado en [**Ask after a queued relay restart has waited**](#relays) y pregunta qué hacer. Su texto se muestra diga lo que diga **Message preview**. |
| **Devices** (Dispositivos) | Lista | vacía | | Cada dispositivo suscrito con su última entrega. Por fila: **Rename** y **Revoke**. |

Los interruptores de eventos y los controles de contenido están desactivados
hasta que se activa este dispositivo.

<a id="bots"></a>

## Bots <kbd>Nuevo en 0.9.42</kbd>

Los [bots de Telegram](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) de este relay, una tarjeta por bot. Todo lo de
aquí se guarda en el relay; el token de un bot se guarda en su archivo de
secretos.

| Control | Tipo | Valor por defecto | Rango u opciones | Qué hace |
|---|---|---|---|---|
| **Bot token** (Token del bot), **Add bot** (Añadir bot) | Campo de contraseña, botón | vacío | `<digits>:<secret>` | Añade un bot con su token. El relay comprueba el token con Telegram; no se vuelve a mostrar, y el campo se vacía al momento. |
| **Name (optional)** (Nombre, opcional) <kbd>Nuevo en 0.9.43</kbd> | Texto | vacío: el nombre del bot en Telegram | 60 caracteres como máximo | Un nombre propio para el bot, bajo **Bot token**. Si se deja vacío, el bot toma el nombre fijado en BotFather, o si no su nombre de usuario. Antes de 0.9.43 el formulario tenía primero **Name**. |
| **Make a start code** (Crear un código de inicio) | Botón | | | Un código que vale una vez, durante 10 minutos, con su enlace `t.me`, para [vincular tu chat](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#link). Un bot vinculado tiene **Unlink chat** (Desvincular el chat) en su lugar. |
| Estado del sondeo, **Restart polling** (Reiniciar el sondeo) | Línea de estado, botón | | | Si el bot sondea Telegram; un sondeo detenido dice por qué y desde cuándo. |
| **Forward urgent cards** (Reenviar las tarjetas urgentes) | Interruptor | Activado | | Preguntas que un agente marcó como urgentes. Consulta [Lo que envía el bot](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#notices). |
| **Forward all ask cards** (Reenviar todas las tarjetas de pregunta) | Interruptor | Desactivado | | Cada pregunta que te hace un agente. |
| **Forward errors** (Reenviar los errores) | Interruptor | Desactivado | | Turnos fallidos y workers detenidos. |
| **Skip while the app is open** (Omitir mientras la app está abierta) | Interruptor | Desactivado | | No se envía nada mientras OAR está abierto en un navegador. |
| **Linked sessions** (Sesiones vinculadas) <kbd>Nuevo en 0.9.47</kbd> | Lista de opciones | **Every reply** (Cada respuesta) | **Every reply**, **Agent decides** (Decide el agente) | Una fila por sesión vinculada al bot: lo que envía esa sesión. Consulta [Modo de enlace](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#link-mode). |
| **Switch to webhook** (Cambiar a webhook), **Switch to polling** (Cambiar a sondeo) | Botón | sondeo | | Consulta [Modo webhook](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#webhook). |
| **Replace token** (Reemplazar el token) | Botón | | | El token nuevo del bot tras revocarlo en BotFather; el chat sigue vinculado. |
| **Remove bot** (Quitar el bot) | Botón | | | Borra el bot, su token y sus vínculos, tras una pregunta. |

<a id="features"></a>

## Features (Funciones)

La pestaña **Features** se eliminó en 0.9.28. Sus interruptores, **Session
worker routing** (Enrutado de workers de sesión), **Continuation answer
routing** (Enrutado de respuestas de continuación) y **Generated-image
continuity** (Continuidad de imágenes generadas), están siempre activados: cada
conversación tiene su propio [proceso
worker](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#worker), una respuesta a una
pregunta se comprueba contra la conversación, la continuación y el worker de la
pregunta, y [**Edit this
image**](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-edit) (Editar esta imagen) está siempre
ahí. El reservado **Worker fallback restart** (Reinicio de reserva del worker)
no tenía ningún efecto y también ha desaparecido.

Un valor que tuvieras guardado, una variable `COPILOT_REMOTE_…` y una clave
`features` en `config.json` se ignoran. Un relay que tenía un interruptor
desactivado funciona con él activado y lo indica una vez en su registro al
arrancar. Una página cargada antes de la actualización muestra *Failed to load
feature flags from the relay.* en su pestaña Features hasta que la recargas.
Consulta [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#flags).

<a id="restart"></a>

## Qué necesita un reinicio

| Cambio | Surte efecto |
|---|---|
| **Loop guard** <kbd>Nuevo en 0.9.28</kbd> | Al instante, también para una cuenta que ya está en curso. |
| **Relogin**, **Logout**, **Sign in**, **Sign out** | En las sesiones nuevas. Las sesiones de Claude o Grok en curso conservan la cuenta anterior hasta que se reinician sus workers. |
| **Max turn duration**, **Background task timeout** | Al instante, sin reinicio. Un worker en ejecución aplica el nuevo tiempo límite con su siguiente mensaje. |
| **Commit attribution** | Con el siguiente mensaje de una sesión de Claude, Claude API o DeepSeek en curso. |
| Una **DeepSeek API key** (Clave de API de DeepSeek) nueva <kbd>Nuevo en 0.9.17</kbd> | Los workers de DeepSeek en ejecución se detienen, también en mitad de un turn, y su siguiente mensaje los inicia con la clave nueva. |
| Una **Claude API key** (Clave de API de Claude) nueva <kbd>Nuevo en 0.9.18</kbd> | Los workers de Claude API en ejecución se detienen, también en mitad de un turn, y su siguiente mensaje los inicia con la clave nueva. |
| **Enable … for New Chat** (Activar … para los chats nuevos), las claves | En las conversaciones nuevas. Lo que pasa con las conversaciones que aún no han enviado ningún mensaje está en la página de cada proveedor. |
| **Update** | El relay se reinicia solo cuando no hay ningún turn en curso. |
| Todo lo demás | Al instante. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/settings/">oar.sh/es/docs/reference/settings/</a>. Los cambios hechos aquí se sobrescriben.</sub>
