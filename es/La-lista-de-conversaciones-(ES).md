<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-conversation-list) · [Deutsch](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La barra lateral lista todas las conversaciones del relay, con la actividad más
reciente primero. Una fila te dice cómo se llama la conversación, qué proveedor
la ejecuta y si te necesita. Desde la fila abres una conversación, la detienes,
la guardas con **Archive** (Archivar) o la quitas con **Delete** (Eliminar).

<a id="row"></a>

## Qué muestra una fila

| Parte | Lo que te dice |
|---|---|
| Título | El título de la conversación. Su color es el estado de su sesión: consulta [Colores del título](#colours). |
| Fecha y número | Cuándo cambió la conversación por última vez (la hora si es hoy, la fecha y la hora si es un día anterior) y cuántos mensajes tiene (`1 msg`, `12 msgs`). |
| Proveedor | [Copilot, OpenAI, Claude, Cursor, Grok o DeepSeek](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29). Una conversación de Claude Cloud dice **☁ Claude Cloud**. Una conversación de OpenAI Image dice OpenAI. Una conversación cuyo proveedor aún no se conoce no lleva etiqueta. |
| **N open** (N abiertas) | La conversación tiene N [tarjetas de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) que esperan una respuesta. |
| **ⓘ** | <kbd>Nuevo en 0.9.21</kbd> Un agente inició esta conversación, otra conversación la vigila o una programación envía prompts a ella. Consulta [El botón ⓘ](#info). |
| **›** y una etiqueta como `3 · 1 running` | <kbd>Nuevo en 0.9.11</kbd> La fila encabeza un grupo de sesiones. Consulta [Grupos de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#look). |

La lista se ordena por la hora del último cambio, la más reciente primero.
Archivar y desarchivar cuentan como cambio. Las sesiones que inició un agente
aparecen sangradas bajo la sesión que las inició, en un
[grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) que se mueve como un todo. El
relay envía la lista en páginas de 40: la página siguiente se carga al
desplazarte hacia abajo. La conversación que tienes abierta aparece resaltada.

<a id="info"></a>

### El botón ⓘ <kbd>Nuevo en 0.9.21</kbd>

Una fila tiene un **ⓘ** en su segunda línea cuando un agente inició la
conversación, cuando otra conversación la vigila o cuando una programación
envía prompts a ella. Su tooltip dice cuál, por ejemplo *Details: started by an
agent, watched* (Detalles: iniciada por un agente, vigilada). Un clic abre un
menú con una línea para cada caso:

| Línea | Qué significa |
|---|---|
| *Started by an agent in “title”* (Iniciada por un agente en «título») | Un agente de la conversación `title` de este relay inició esta. La línea abre esa conversación mientras siga en tu lista. Consulta [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#what-you-see). |
| *Started by an agent on relay “name”* (Iniciada por un agente en el relay «nombre») | La inició un agente del relay emparejado `name`. La línea abre allí la sesión del agente. Consulta [Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#what-you-see). |
| *Watched by …* (Vigilada por …) | Otra conversación vigila esta, por su nombre. Consulta [Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#badge). |
| *Scheduled · next …* (Programada · próxima …) | Una programación envía prompts a esta conversación, con la próxima hora. Consulta [Prompts programados](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29#see). |

Un miembro de un [grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) que está bajo la
sesión que lo inició omite la primera línea: el grupo ya lo dice. Antes de la
0.9.21, la fila mostraba **via agent · "title"** (vía agente · «título»),
**↗ name**, **watched** (vigilado) y **scheduled** (programado) como etiquetas
separadas.

<a id="colours"></a>

### Colores del título

El color del título sigue a la sesión de la conversación:

| Color | Estado |
|---|---|
| Texto normal | *Offline* (Sin conexión): no hay ningún proceso de sesión en ejecución. La conversación está en reposo. |
| Verde brillante | *Ready* (Lista) y trabajando: el proceso de sesión ejecuta un turn o trabajo en segundo plano. |
| Verde más oscuro | *Ready* e inactiva: el proceso de sesión está en ejecución y espera un mensaje. En el tema claro, un verde apagado. |
| Rojo | *Question* (Pregunta): la sesión espera una entrada, como la respuesta a una tarjeta de pregunta. |
| Ámbar | *Error*: la sesión informó de un problema. |

<kbd>Nuevo en 0.9.12</kbd> El título de la conversación abierta en la cabecera sigue la misma regla. Antes de la 0.9.12, el título de toda sesión lista era del mismo verde y una que trabajaba llevaba puntos animados detrás.

<a id="find"></a>

## Encontrar una conversación

- **Filter conversations…** (Filtrar conversaciones…), encima de la lista,
  busca en los títulos sin distinguir mayúsculas y minúsculas. Mientras hay un
  filtro activo, la lista también carga las páginas anteriores, así que busca
  en todas las conversaciones, no solo en las ya cargadas. **×** o Escape lo
  borra.
- <kbd>Nuevo en 0.9.27</kbd> **🔥**, a la izquierda del filtro, muestra solo las sesiones
  activas: las que están trabajando (un turn en curso o en cola, o trabajo en
  segundo plano), las que estuvieron activas dentro de la ventana (un turn
  terminó o transmitió) y las que tienen una tarjeta esperándote (una pregunta,
  una Safety check, una tarjeta del plan, una petición de un relay).
  <kbd>Nuevo en 0.9.32</kbd> Mientras 🔥 está activado, un control deslizante bajo el
  filtro fija la ventana: 1, 2, 5, 10, 15 o 30 minutos, o 1, 2, 4, 8, 12 o 24
  horas. Empieza en 5 minutos, la ventana de antes de 0.9.32, y se guarda por
  navegador. Las sesiones que trabajan o esperan aparecen con cualquier valor.
  El botón cuenta las filas que muestra, y su tooltip indica la ventana. Se
  combina con el filtro de títulos y mantiene las sesiones que coinciden bajo
  la cabecera de su grupo, y si está activado o no se recuerda por navegador.
  La lista se va actualizando: las sesiones entran cuando empiezan o
  preguntan, y salen en cuanto su última actividad es más antigua que la
  ventana. Si no hay nada activo, la lista dice **Nothing active right now**
  (Nada activo ahora mismo), con **Show all sessions** (Mostrar todas las
  sesiones) para desactivar 🔥. Las páginas anteriores se cargan solo hasta
  donde hace falta para encontrar todas las sesiones activas; con una ventana
  amplia, pueden ser muchas páginas. Las sesiones archivadas nunca
  aparecen; en la vista de archivadas, 🔥 está desactivado.
- **🔍** en la cabecera de la conversación [busca](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#search) en el texto de los mensajes,
  <kbd>Nuevo en 0.9.44</kbd> en la conversación abierta, con **This conversation** (Esta
  conversación), o en todas las conversaciones, incluidas las archivadas, con
  **Whole relay** (Todo el relay). Antes de 0.9.44 siempre buscaba en todas
  las conversaciones. <kbd>Nuevo en 0.9.21</kbd> Cuando la cabecera
  no tiene sitio para él, es **🔍 Search messages** (Buscar mensajes) en el
  menú **︙**. Necesita al menos 2 caracteres.
  <kbd>Nuevo en 0.9.45</kbd> Una búsqueda que dura más de 20 segundos se detiene con
  *Search took longer than 20 s and was stopped. Try more specific words.*
  Las búsquedas se ejecutan de una en una, por orden.
- El botón **🗄️** junto al filtro cambia la lista a las conversaciones
  archivadas. Un banner, **Archived conversations** (Conversaciones
  archivadas), lo indica; **Back to the list** (Volver a la lista) vuelve. El
  filtro funciona en ambas vistas.
- <kbd>Nuevo en 0.9.21</kbd> Mientras la lista tiene [grupos](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29),
  la misma fila tiene un botón para plegarlos todos: **➖** pliega todos los
  grupos, **➕** los vuelve a abrir todos. Consulta [Plegar todos](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#fold-all).

<a id="menu"></a>

## El menú de la fila

Haz clic derecho en una fila, o mantenla pulsada en un teléfono, para abrir su
menú. Puedes usar estas entradas sin abrir antes la conversación.

<kbd>Nuevo en 0.9.11</kbd> En un teléfono, el menú se abre al levantar el dedo. Una pulsación
que se mueve arrastra la fila (consulta [Mover filas](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#moving)). Donde las filas no se pueden mover,
en la vista de archivadas, mientras hay un filtro activo y en la línea con el
nombre de un grupo, el menú se abre mientras aún mantienes pulsado.

| Entrada | Lo que hace |
|---|---|
| **Open** (Abrir) | Abre la conversación. |
| **Edit title** (Editar el título) | Abre la conversación y pone su título en modo de edición. |
| **Stop turn** (Detener el turn) | Detiene el turn en curso tras una confirmación. Aparece en gris cuando no hay ningún turn en curso. |
| **Kill session** (Matar la sesión) | Detiene el [proceso de sesión](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#kill) de la conversación tras una confirmación. Aparece en gris cuando no tiene ninguno. |
| **Add to group…** (Añadir al grupo…), o **Move to another group…** (Mover a otro grupo…) y **Remove from group** (Quitar del grupo) | Pone la sesión en un [grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#menu), la mueve o la saca. Un miembro también tiene **Move up** (Subir) y **Move down** (Bajar), y la fila de cabecera de un grupo tiene las [entradas propias del grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#head-menu). |
| **Link to bot** (Vincular al bot), **Make default for bot** (Hacer predeterminada para el bot), **Unlink from bot** (Desvincular del bot) | <kbd>Nuevo en 0.9.42</kbd> Vincula la sesión a un [bot de Telegram](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#sessions), la hace predeterminada del bot o la desvincula; el menú dice qué sesión es la predeterminada de un bot. Con varios bots, una sola entrada, **Telegram bots…** (Bots de Telegram…), los lista. |
| **Archive** o **Unarchive** (Desarchivar) | Consulta más abajo. |
| **Delete** | Consulta más abajo. Se muestra en rojo. |

Las teclas de flecha recorren el menú; Escape o un clic en otro lugar lo cierra.

<a id="archive"></a>

## Archivar y desarchivar

Archivar saca una conversación de la lista sin eliminar nada. Úsalo para las
conversaciones que ya terminaste pero que quizá quieras volver a leer.

Hazlo con el botón **🗄️** de la fila (aparece mientras el puntero está sobre la
fila), con **Archive** en el menú de la fila o con **🗄️ Archive conversation**
(Archivar la conversación) en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu) de la conversación. En la vista de archivadas, los mismos sitios dicen
**Unarchive**, con **📂** en la fila.

Lo que hace archivar:

- La conversación sale de la lista y aparece bajo **🗄️**. Su historial, su
  título y sus ajustes se conservan.
- Su proceso de sesión se detiene, y nada lo vuelve a iniciar mientras está
  archivada. Un proceso que otra conversación activa todavía usa se queda, y lo
  mismo el proceso de Copilot de una sesión importada que el relay nunca ejecutó.
- La vigilancia termina: las suscripciones de la conversación archivada, y las
  que la vigilan, terminan. Consulta [Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29).
- La sesión de una conversación de Claude Cloud en Anthropic se archiva con
  ella, y **Unarchive** la recupera.
- <kbd>Nuevo en 0.9.29</kbd> Sus mensajes en cola se cancelan: los prompts programados,
  los eventos y los mensajes de seguimiento que la esperaban, y también un
  mensaje de seguimiento retenido por el [límite de
  uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29), así que ninguno vuelve a iniciar la
  conversación archivada. Una sola nota en la transcripción dice qué se
  canceló. **Unarchive** no los recupera; vuelve a enviarlos.
- <kbd>Nuevo en 0.9.44</kbd> Sus preguntas sin responder se conservan, salvo que las
  retires cuando el archivado pregunta. Salen de la Inbox y de su recuento,
  todavía se pueden responder y vuelven a la Inbox con **Unarchive**.
  Consulta [Tarjetas de sesiones
  archivadas](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#archived). Antes de 0.9.44,
  archivar las terminaba.

Lo que no hace: no elimina historial ni archivos, y el registro de sesión
propio del proveedor se conserva.

Una conversación archivada se puede leer, pero su área de redacción está
desactivada: *This conversation is archived. Unarchive it to continue.* (Esta
conversación está archivada. Desarchívala para continuar.) Un mensaje que le
llega de todos modos, como uno de un agente de un relay emparejado, la
desarchiva.

<a id="archive-confirm"></a>

### La confirmación

<kbd>Nuevo en 0.9.10</kbd> Archivar una conversación cuyo proceso de sesión aún está en ejecución (verde en la
lista, inactiva o trabajando) pregunta primero, porque archivar detiene el proceso:

```text
Archive this session? Its process is still active.
```

**Archive** continúa; **Cancel** (Cancelar) o Escape conserva la conversación.
Una conversación sin proceso en ejecución se archiva al instante,
<kbd>Nuevo en 0.9.44</kbd> salvo que tenga preguntas sin responder.

<kbd>Nuevo en 0.9.44</kbd> Cuando la conversación tiene preguntas sin responder,
**Archive** pregunta antes qué será de ellas: conservarlas, retirarlas (se
cierran, y no se avisa a nadie) o cancelar, lo que no archiva nada. Consulta
[Tarjetas de sesiones
archivadas](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#archived).

Una conversación que todavía trabaja no se archiva. Si hay un turn en curso
(incluido un turn que espera una tarjeta de pregunta o una aprobación), la
pregunta dice *Archive this session? It is still working on a reply.* (¿Archivar
esta sesión? Todavía está trabajando en una respuesta.) Aunque confirmes, el
relay se niega con un aviso y no la archiva más tarde. Lo mismo ocurre mientras
se ejecutan tareas en segundo plano de la conversación. Detén antes el turn o las tareas, o usa
**Kill session**, y después archiva. Si el proceso de sesión no se puede
detener, no se archiva nada; consulta [Cuando la sesión no se detiene](#stop-failed).

<a id="delete"></a>

## Eliminar

**🗑** en la fila, o **Delete** en el menú de la fila, quita una conversación
para siempre. El navegador pregunta *Delete this conversation?* (¿Eliminar esta
conversación?) y no se quita nada antes de que confirmes.

Eliminar quita:

- la conversación, sus mensajes, sus tarjetas de pregunta y tableros del plan, y
  sus tarjetas de [vista previa](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29);
- los archivos que [adjuntaste](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#attachments) y que ninguna otra conversación usa, y las imágenes que
  el agente generó para ella;
- el proceso de sesión de la conversación, que se detiene primero;
- el registro de sesión propio del proveedor, cuando lo hay: consulta
  [Por proveedor](#by-provider).

Nada de esto se puede deshacer. Eliminar tampoco es archivar: usa
[Archivar](#archive) si quizá quieras recuperar la conversación.

Una conversación que todavía trabaja no se elimina, y un aviso dice por qué:
hay un turn en curso, o hay tareas en segundo plano. Detén el turn, detén las
tareas en el [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) o usa **Kill session** para una tarea sin botón **Stop** (Detener),
y después elimina. Si el proceso de sesión no se puede detener, no se elimina
nada y el aviso te pide que lo vuelvas a intentar; consulta [Cuando la sesión
no se detiene](#stop-failed).

Una conversación eliminada no vuelve desde las sesiones de Copilot del host
la próxima vez que arranca el relay.

<a id="stop-failed"></a>

### Cuando la sesión no se detiene

Archivar y eliminar detienen primero el proceso de sesión de la conversación.
Cuando uno de sus procesos sigue en marcha después de que el relay lo haya
detenido, no se cambia nada, y el aviso lo dice:

```text
Couldn't stop this conversation's session, so it was not archived. Try again in a moment.
Couldn't stop this conversation's session, so nothing was deleted. Try again in a moment.
```

En Linux y macOS, un proceso así es uno cuya línea de comandos nombra la
sesión, también uno de otro usuario, que el relay quizá no pueda detener.
Vuelve a intentarlo en un momento; si sigue fallando, termina tú ese proceso.

<kbd>Nuevo en 0.9.26</kbd> Un worker que ya terminó ya no bloquea archivar ni eliminar,
tampoco cuando su antiguo id de proceso pertenece ahora a otro programa, y
tampoco lo hacen los procesos que estaban terminando por sí solos. Un proceso
que el relay no puede detener ya no le impide detener los demás. Antes de
0.9.26 una conversación inactiva en Linux y macOS podía recibir este aviso una
y otra vez.

<a id="import"></a>

## Sesiones de Copilot importadas

Cuando el relay arranca, importa las sesiones de GitHub Copilot guardadas en el
host, a través de la runtime de Copilot instalada. Aparecen en la lista con su
historial, así que las sesiones que empezaste en la Copilot CLI se pueden
continuar aquí. La importación se ejecuta una vez, al arrancar: no hay ningún
botón para ella en la app. Si la runtime no está disponible, la importación
falla y el relay no deduce las sesiones a partir de archivos. Una sesión que
eliminas no se vuelve a importar.

Una sesión importada que el relay nunca ha ejecutado solo se oculta cuando la
eliminas: su sesión de Copilot se queda en el host y no se detiene ningún
proceso para ella. Una vez que el relay la ha ejecutado, eliminar la trata como
a cualquier otra conversación.

<a id="by-provider"></a>

## Por proveedor

La lista y el menú son iguales para todos los proveedores. Lo que cambia es lo
que **Delete** quita además de la copia propia del relay:

| Proveedor | Eliminar también quita |
|---|---|
| GitHub Copilot, OpenAI | La sesión de Copilot, a través de la runtime. Si la runtime no puede quitarla al instante, la solicitud se guarda y se vuelve a intentar. <kbd>Nuevo en 0.9.31</kbd> Mientras [Copilot está desactivado](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch), la sesión de un chat de Copilot se queda en la carpeta de sesiones de la CLI de Copilot, y Copilot no se arranca. |
| Claude | Los archivos de transcripción de la sesión bajo la carpeta de proyecto de Claude de su carpeta de trabajo. |
| DeepSeek | <kbd>Nuevo en 0.9.17</kbd> La sesión de Claude Code en la carpeta de DeepSeek propia del relay: su transcripción, sus carpetas de sesión, los archivos que dejó su Claude Code detenido y la carpeta del proyecto cuando ya no la usa ninguna otra sesión. El gasto que sumó se queda en los totales de la tarjeta de DeepSeek. Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session). |
| Claude Cloud | Nada: la sesión en Anthropic se archiva, no se elimina. Archivar una conversación de Claude Cloud también la archiva allí. |
| Cursor, Grok | Nada más que la copia propia del relay. |
| OpenAI Image | Las imágenes generadas de la conversación, que son archivos en la máquina del relay. |

Archivar y desarchivar funcionan igual para todos ellos, salvo la sesión de
Claude Cloud indicada arriba.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/sessions/conversation-list/">oar.sh/es/docs/sessions/conversation-list/</a>. Los cambios hechos aquí se sobrescriben.</sub>
