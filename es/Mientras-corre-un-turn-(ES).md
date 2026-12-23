<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/While-a-turn-runs) · [Deutsch](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Mientras el agente trabaja en un turn, su burbuja de respuesta muestra lo que
hace: el texto a medida que se escribe, sus pensamientos y una línea por cada
llamada a herramienta. Puedes leer a la vez, añadir un mensaje o detener el
turn. Esta página trata esas tres cosas y lo que ofrece la transcripción una
vez terminado el turn.

<a id="live"></a>

## La respuesta en vivo

El turn en curso tiene una burbuja al final de la transcripción. De arriba
abajo contiene:

- una cabecera con **Stop** (Detener) a la izquierda y tres botones de
  seguimiento a la derecha,
- **💭 Thoughts** (Pensamientos), una sección con el razonamiento del agente a
  medida que llega, abierta salvo que [elijas otra cosa](#thoughts),
- el texto de la respuesta, que crece mientras el agente lo escribe,
- tres puntos en movimiento mientras el turn trabaja,
- la actividad de herramientas: una línea por llamada a herramienta, como `Tool (Bash): npm test`,
  con un emoji según el tipo de herramienta (🛠️ para una herramienta sin emoji propio).
  <kbd>Nuevo en 0.9.22</kbd> Muestra por defecto las [50 líneas](#tool-lines) más recientes de cada agente,
- una burbuja anidada por cada [subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) que inicia el turn, con sus propios pensamientos,
  actividad y texto.

Una respuesta larga mantiene su cabecera, y con ella **Stop**, fija en la
parte superior del chat mientras se desplaza.

La transcripción sigue las filas nuevas mientras estás al final, y en ningún
otro sitio. Si te has desplazado hacia arriba, te quedas donde lees mientras
el turn continúa, y un botón redondo **⌄** encima del área de redacción
muestra lo que ha llegado debajo y te devuelve al final. Consulta [Desplazamiento](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#scrolling).
<kbd>Nuevo en 0.9.12</kbd> Si abriste la conversación muy arriba en el historial, en un
mensaje fijado o en un resultado de búsqueda, la respuesta espera debajo hasta
que bajes hasta ella; consulta
[Leer muy arriba](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#far-up).

Cuando el turn termina, la burbuja se convierte en la respuesta. Los
pensamientos se quedan en una sección plegada **💭 Thoughts (3)** encima, con
el número de bloques de pensamiento, y las líneas de herramientas se quedan en
una sección plegada **🔧 Tool activity (5)** (Actividad de herramientas, 5)
debajo. <kbd>Nuevo en 0.9.22</kbd> Una respuesta terminada muestra las 200 líneas de
herramientas más recientes del agente principal y las 50 más recientes de cada
subagent. Cuando el agente principal ejecutó más de 200, una línea como *… 120
earlier tool lines omitted* (… 120 líneas de herramientas anteriores omitidas)
dice cuántas dejó fuera; el número de **🔧 Tool activity** no cuenta esa línea.
Antes de 0.9.22, una respuesta terminada mostraba las 48 primeras líneas de
todo el turn.

<a id="thoughts"></a>

### El razonamiento mientras el agente trabaja <kbd>Nuevo en 0.9.22</kbd>

**Expand thoughts while an agent works** (Expandir el razonamiento mientras un
agente trabaja), en [**Settings →
Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance) (Ajustes → Apariencia),
decide si los pensamientos empiezan abiertos mientras un agente
trabaja: en el turn en vivo, en las burbujas en vivo de los
[subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) y en el visor de subagents, también
los pensamientos terminados que haya ahí. Está activado por defecto y se guarda
en este navegador. El [cuadro de diálogo **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog)
tiene la misma opción como **💭 Thoughts**, con **Expanded** (Expandido) y
**Collapsed** (Contraído); cambiar uno cambia el otro.

Un pensamiento en vivo abierto conserva una cabecera de una línea, 💭 y sus
primeras palabras, para plegarlo. Un pensamiento que pliegues o abras a mano se
queda así mientras sigue llegando texto. La sección **💭 Thoughts** de una
respuesta terminada sigue plegada, como antes.

<a id="tool-lines"></a>

### Líneas de herramientas <kbd>Nuevo en 0.9.22</kbd>

La burbuja en vivo cuenta las líneas de herramientas por agente: el agente
principal y cada subagent conservan sus propias líneas más recientes, así que un
subagent muy activo ya no desplaza las líneas del agente principal. **Tool lines
shown while an agent works** (Líneas de herramientas mostradas mientras un
agente trabaja), en [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance),
fija cuántas: 50 por defecto, de 10 a 500 en pasos de 10, o *No limit* (Sin
límite). Se guarda en este navegador. El relay envía como mucho 500 líneas por
agente de un turn en curso, sea cual sea el ajuste. Una burbuja de subagent que
contiene tantas líneas como permite el ajuste lo dice en su cabecera, como
**50+ steps** (50+ pasos). Antes de 0.9.22, la burbuja en vivo mostraba 24
líneas para todo el turn.

<a id="follow"></a>

### Seguir una sección

Un flujo largo de pensamientos aleja la respuesta y las líneas de
herramientas. Los tres botones de la cabecera de la burbuja mantienen a la
vista una sección mientras la respuesta crece:

| Botón | Información sobre herramientas | Mantiene a la vista |
|---|---|---|
| 💭 | Follow the thoughts | La lista de pensamientos |
| 📃 | Follow the streamed answer | El texto de la respuesta |
| 🛠️ | Follow the tool list | La actividad de herramientas |

El borde inferior de la sección seguida queda justo encima del área de
redacción. Pulsa de nuevo el botón iluminado para desactivar el seguimiento, o
pulsa otro para cambiar a él. Desplazar la transcripción a mano, con la
rueda, el tacto, las teclas o la barra de desplazamiento, también lo
desactiva; escribir en el área de redacción no.

La elección se recuerda por conversación, pero solo hasta que recargas la
página.

<a id="poll"></a>

### Cómo se mantiene al día la página <kbd>Nuevo en 0.9.22</kbd>

Mientras corre un turn, la página pide la conversación al relay más o menos una
vez por segundo. Ahora nombra las respuestas terminadas cuyas líneas de
herramientas y pensamientos ya tiene, y el relay las deja fuera salvo que hayan
cambiado desde entonces. En una conversación con mucha actividad, una consulta
pasa a ocupar unos 6 KB en lugar de más de 200 KB. Abrir una conversación,
retroceder páginas y cualquier otra carga siguen recibiendo todo. No hay nada
que configurar.

<a id="stream-view"></a>

## Vista de flujo <kbd>Nuevo en 0.9.22</kbd>

Por defecto, la burbuja de un turn agrupa lo que hizo el agente: los
pensamientos arriba, la respuesta y las líneas de herramientas debajo. **Stream
view: thoughts, tool calls and the reply in order** (Vista de flujo:
razonamiento, llamadas a herramientas y la respuesta en orden), en
[**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance),
los muestra en cambio como una sola lista en el orden en que ocurrieron, con la
respuesta al final: en vivo mientras corre el turn, y en el mensaje terminado.
Está desactivado por defecto y se guarda en este navegador. El
[cuadro de diálogo **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog) tiene la misma
opción como **🧵 Stream view** (Vista de flujo), con **On** (Activado) y **Off**
(Desactivado).

- Cada pensamiento es un pliegue que empieza con 💭 y su primera línea. En un
  turn terminado, los pliegues están cerrados.
- La lista contiene los pensamientos y las líneas de herramientas del agente
  principal. Los subagents conservan sus propias burbujas y el
  [visor de subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#viewer).
- En Copilot, Cursor y Grok, las llamadas a herramientas y los pensamientos
  llegan en el orden en que se reciben, y la respuesta viene después.
- Un turn terminado que [dejó fuera líneas de herramientas](#live) muestra la
  línea *… 120 earlier tool lines omitted* donde estuvo el corte.
- Desde 0.9.22, el relay numera los pensamientos y las líneas de herramientas
  de un turn en una sola secuencia. Los turns registrados antes conservan la
  disposición agrupada, también con la vista de flujo activada.

<a id="sending"></a>

## Enviar mientras el agente trabaja

Puedes escribir mientras corre un turn. Lo que dice el botón de enviar te
indica qué pasará con el mensaje:

| Botón | Qué pasa |
|---|---|
| **Steer** (Corregir el rumbo) | El mensaje entra en el turn en curso. El agente lo recoge en el mismo turn, en su siguiente paso. Información sobre herramientas: *Steer message into the running turn* (Corregir el rumbo del turn en curso con el mensaje). |
| **Queue** (Poner en cola) | El mensaje espera detrás del turn y empieza como el siguiente. Información sobre herramientas: *Queue message behind current turn* (Poner el mensaje en cola tras el turn actual). |

Con el área de redacción vacía, el botón dice **Send** (Enviar) y está
desactivado. El botón de enviar nunca se convierte en **Stop**; ese botón está
en la burbuja de la respuesta.

Qué proveedores admiten la corrección de rumbo se indica en [Por proveedor](#by-provider). Un mensaje en cola espera y se ejecuta a continuación; la queue se describe en [Enviar mientras corre un turn](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#queue). Un mensaje que corrige el rumbo
lleva una nota oculta que pide al modelo que lo atienda además de la petición
en la que ya trabaja; tú solo ves tu propio texto.

<a id="steered"></a>

### Cómo se ve un mensaje de corrección de rumbo

El agente decide cómo recoge un mensaje de corrección de rumbo, y la
transcripción muestra cuál de estas tres cosas ocurrió:

- **Integrado.** El agente lo respondió dentro del turn en curso. Tu mensaje
  se queda donde lo enviaste, y un marcador compacto debajo dice *Handled
  together with the previous reply — this message was steered into that turn.*
  La respuesta está en la respuesta del turn.
- **Respondido por separado.** El agente terminó primero la respuesta en curso
  y después respondió a tu mensaje. La respuesta se divide alrededor de tu
  mensaje, y el mensaje de corrección de rumbo y su respuesta se dibujan junto
  con la parte anterior.
- **Cortado.** Pulsaste **Stop**, o el turn falló, antes de que el agente
  llegara a él. El marcador dice *Stopped with the turn — not answered.* o
  *Steered into the turn above, which failed — not answered.* y ofrece
  [**Resend**](#resend) (Reenviar).

Puedes corregir el rumbo del mismo turn con más de un mensaje. Tras una
recarga, la transcripción los dibuja de la misma manera.

<a id="held"></a>

### Cuando el botón dice Queue

A veces un turn no puede recoger un mensaje en ese momento. El botón dice
entonces **Queue** y su información sobre herramientas explica por qué:

| Información sobre herramientas | El turn está |
|---|---|
| Will steer in after you answer the question | Esperando una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) o una [aprobación del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) |
| Will steer in once the conversation finishes compacting | [Compactando](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) su contexto |
| Will steer in once the compaction recovery finishes | Recuperándose tras una compactación |
| Will steer in once the running tool call finishes | Ejecutando una llamada a herramienta (solo en Copilot) |
| Will steer in once steering resumes | Sin recoger mensajes por otro motivo, por ejemplo mientras se está deteniendo |

El mensaje no se pierde ni se salta la tarjeta. Se queda en la transcripción
como un mensaje en cola normal con **Cancel** (Cancelar), y entra en el turn
por sí solo en cuanto termina la espera. Una tarjeta de pregunta nunca se
responde ni se descarta porque hayas enviado un mensaje; respóndela como
siempre.

El botón sigue al agente en aproximadamente un segundo.

<a id="unsteer"></a>

### Retirar una corrección de rumbo

Un mensaje que espera como mensaje en cola tiene **Cancel** hasta que el
agente lo recoge; consulta [Cancelar un mensaje en cola](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#cancel).

En Copilot, el mensaje más reciente con el que corregiste el
rumbo del turn conserva su **Cancel** hasta que la runtime lo recoge.
Cancelarlo lo retira, así que el agente nunca lo responde. Los mensajes de
corrección de rumbo anteriores pierden **Cancel** en cuanto se envían al turn.
En Claude y DeepSeek, un mensaje pierde **Cancel** en cuanto se envía al turn.
<kbd>Nuevo en 0.9.29</kbd> Cancelar un mensaje también cierra las tarjetas de pregunta
planteadas por un intento anterior de ese mensaje.

<a id="stop"></a>

## Detener un turn

**Stop** está en la burbuja de la respuesta en curso. El [menú contextual](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#menu) de una conversación en
la lista también tiene **Stop turn** (Detener el turn), así que puedes detener
una sin abrirla.

1. Pulsa **Stop**. Una ventana pregunta *Stop this turn?*, con la nota *The
   agent stops after its current step*, y explica: *Work already done stays;
   anything the agent was about to do is cut short.*
2. Pulsa **⏹ Stop turn**, o **Keep running** (Seguir ejecutando) para dejarlo
   todo como está.
3. El botón dice **Stopping…** (Deteniendo…) hasta que el agente se ha
   detenido.

El turn termina entonces con una breve nota del sistema como respuesta:

```text
System note: This turn was stopped from the relay UI before completion. Error code: relay.turn-aborted. Send a new message to continue when you are ready.
```

El texto que el agente había transmitido hasta entonces no se conserva: la
nota es toda la respuesta guardada. Los pensamientos y las líneas de
herramientas del turn se quedan, en sus secciones plegadas. Los archivos que
el agente cambió y los comandos que ejecutó antes de la detención se quedan
como están. La conversación sigue: un mensaje nuevo inicia un turn nuevo en la
misma sesión.

Lo que una detención deja en marcha depende del proveedor:

- **Trabajo en segundo plano.** En Claude, DeepSeek y Copilot, **Stop** termina
  solo la respuesta. Las tareas en segundo plano que inició el turn, como un
  comando que se ejecuta en segundo plano o un agente en segundo plano, siguen
  en marcha. Cada una tiene su propio **Stop** en el [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) del área de redacción. En Copilot, si la runtime no
  puede interrumpir la respuesta por sí sola, el mecanismo de reserva también
  cancela sus agentes en segundo plano.
- **Mensajes de corrección de rumbo.** Un mensaje con el que corregiste el
  rumbo del turn antes de la detención no se ejecuta después por sí solo.
  Queda como *Stopped with the turn — not answered.* con [**Resend**](#resend).

En un turn atascado, **Stop** sigue funcionando. En Copilot,
no se espera más a una runtime que no responde a la detención en 10 segundos:
el turn termina como detenido. <kbd>Nuevo en 0.9.32</kbd> En Claude, Claude API y
DeepSeek, Claude Code confirma la detención al instante, pero un turn atascado
puede no terminar nunca. Un minuto después de un **Stop** que no terminó el
turn, el relay detiene Claude Code, junto con las tareas en segundo plano de
la sesión, y el siguiente mensaje lo vuelve a iniciar en la misma sesión.
Antes, la respuesta aparecía como detenida mientras todos los mensajes
posteriores seguían en la queue detrás de ella.

<a id="after"></a>

## Después del turn

<a id="resend"></a>

### Reenviar

**Resend** aparece bajo un mensaje de corrección de rumbo que el agente nunca
respondió porque el turn se detuvo o falló. Una pulsación envía de nuevo el
texto original y los adjuntos como un mensaje nuevo, con el modelo, el
reasoning effort, el tamaño de contexto y el modo seleccionados ahora en el
área de redacción. Los adjuntos que ya no están disponibles se omiten, y un
aviso lo indica. Si hace unos minutos se envió otro mensaje con el mismo
texto, no se envía nada y el botón se queda. Después el botón dice **Resent**
(Reenviado), en todos los dispositivos y tras una recarga. Cada mensaje se
puede reenviar una vez; si ese reenvío se cancela o falla, el botón vuelve a
estar disponible.

Resend no se ofrece en un turn fallido normal. Ahí vuelves a enviar el
mensaje tú mismo. Consulta [Cuando falla un turn](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#failed).

<a id="failed-buttons"></a>

### Botones en una respuesta fallida

Cuando un fallo tiene arreglo en la interfaz de OAR, la respuesta fallida
lleva un botón para ello:

| Botón | Se muestra cuando |
|---|---|
| **Claude settings** (Ajustes de Claude) | La cuenta de Claude rechazó el turn: falló el inicio de sesión, hay un problema de facturación, la organización no está permitida, la cuenta está retenida, se requiere una verificación o no hay acceso. Consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29). |
| **Install Grok CLI** (Instalar Grok CLI), **Grok settings** (Ajustes de Grok) | Un turn de Grok no pudo empezar porque falta la CLI. |
| **Sign in to Grok** (Iniciar sesión en Grok), **Grok settings** | Un turn de Grok no pudo empezar porque no hay sesión iniciada. Consulta [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29). |
| **Top up DeepSeek** (Recargar DeepSeek), **DeepSeek settings** (Ajustes de DeepSeek) | <kbd>Nuevo en 0.9.17</kbd> DeepSeek rechazó un turn porque el saldo de la cuenta está agotado (`relay.deepseek-balance`). **Top up DeepSeek** abre la página de recarga de DeepSeek en una pestaña nueva. |
| **DeepSeek settings** | <kbd>Nuevo en 0.9.17</kbd> DeepSeek no aceptó la clave de API (`relay.deepseek-api-key`). Abre **Settings → Providers → DeepSeek** (Ajustes → Proveedores → DeepSeek). Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#errors). |
| **Retry** (Reintentar) | Una nota del relay dice que dejó de intentar iniciar el worker de sesión de la conversación. Vuelve a iniciar el worker. |

<a id="copy"></a>

### Copiar

Cada bloque de código de una respuesta o de los pensamientos tiene un botón
**Copy** (Copiar) en su esquina. Copia el texto del bloque y dice **✓ Copied**
(Copiado) durante un momento, o **Copy failed** (Error al copiar) cuando el
navegador lo rechaza. Para copiar una respuesta entera, selecciona su texto.

<a id="away"></a>

### Cuando un turn termina mientras no estás

Con las [notificaciones push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events) activadas en un dispositivo, en **Settings → Notifications** (Ajustes → Notificaciones), un
turn terminado envía una notificación *Turn completed* (Turn completado), y
uno fallido *Turn failed* (Turn fallido); un turn que detuviste cuenta como
fallido. Solo se envían mientras ningún dispositivo tiene OAR en primer plano,
y muestran un texto genérico salvo que permitas las vistas previas de los
mensajes en ese dispositivo.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | Mensaje durante un turn | Pensamientos | Stop |
|---|---|---|---|
| GitHub Copilot y OpenAI | **Steer**; **Queue** mientras lo retiene una tarjeta de pregunta, una aprobación, una compactación o una llamada a herramienta en curso | Se transmiten cuando el modelo envía un razonamiento legible; el razonamiento alojado de Copilot puede estar cifrado, y entonces no aparece ningún pensamiento | Termina solo la respuesta; los agentes en segundo plano siguen en marcha |
| Claude | **Steer**; **Queue** mientras lo retiene una tarjeta de pregunta, una aprobación del plan o una compactación | Se transmiten. **Thinking** (Razonamiento) y **Thinking text** (Texto del razonamiento) en el panel **🧠** pueden desactivarlos u ocultar el texto; consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#thinking-control) | Termina solo la respuesta; las tareas en segundo plano siguen en marcha |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude | Se transmiten. DeepSeek siempre piensa, y el panel **🧠** no tiene el control **Thinking** para él; consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#reasoning-effort) | Como Claude |
| Claude Cloud | **Queue** | Llegan como bloques enteros, no palabra a palabra | Interrumpe el turn en la nube. Si la nube no lo confirma en 30 segundos, el turn termina en OAR con una nota de que el agente puede seguir trabajando allí |
| Cursor | **Queue** | Se transmiten | Termina el turn, también mientras espera una tarjeta de pregunta |
| Grok | **Queue** | Se transmiten | Cancela el turn |

La corrección de rumbo es igual en Copilot y en OpenAI, porque OpenAI es el
agente de Copilot apuntado a tu propio endpoint. El texto de la respuesta de
Claude Cloud también llega bloque a bloque. Las demás diferencias en lo que
muestra la burbuja en vivo, como cuánto se registra de un subagent, están en
[Los proveedores de un vistazo](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#matrix).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/while-a-turn-runs/">oar.sh/es/docs/conversation/while-a-turn-runs/</a>. Los cambios hechos aquí se sobrescriben.</sub>
