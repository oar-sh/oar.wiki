<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming) · [Deutsch](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cada conversación tiene su propio agente, que se ejecuta en un proceso en
segundo plano en la máquina del relay. La conversación en sí, con su historial,
su queue y su borrador, vive en el relay. Esta página explica cómo encajan ambas
cosas, para que sepas qué te cuesta un **Kill session** (Matar la sesión), un
reinicio del relay o un reinicio de la máquina, y qué vuelve por sí solo.

La versión corta: no se pierde nada de lo que escribiste. El siguiente mensaje a
una conversación vuelve a iniciar su agente si no está en ejecución, y el agente
continúa la sesión propia del proveedor, no una en blanco.

<a id="worker"></a>

## El proceso del agente de una conversación

OAR llama a este proceso el worker de sesión. No lo inicias tú. El relay lo
inicia cuando una conversación lo necesita, normalmente con tu primer mensaje, y
el worker se conecta de vuelta al relay para recibir mensajes e informar de la
respuesta. En Linux y macOS con `tmux` instalado, los workers se ejecutan en
sesiones de tmux desacopladas; sin tmux se ejecutan como procesos en segundo
plano normales. Cada worker escribe su salida en su propio [archivo de
registro](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs), `worker-<session>.log`.

<kbd>Nuevo en 0.9.11</kbd> Los workers se ejecutan con el Node.js propio del relay, por su
ruta completa, en todas las plataformas, así que arrancan aunque el `PATH` del
relay no tenga `node`, como en un relay iniciado por la tarea de inicio de
Windows antes de que nadie haya iniciado sesión. `COPILOT_WEB_RELAY_NODE` fija
otro ([Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#relay)). Cuando el
`PATH` de un worker no tiene `node`, esa carpeta de Node.js se añade al final,
para que las CLI y los comandos que inicia un worker también encuentren uno.

Si el worker no se puede iniciar, la conversación muestra una nota:

```text
The worker for this conversation could not be started (2 tries). Cause: <reason>. Your message stays queued; the relay tries again every 1 minute until 14:20 UTC.
```

El relay lo reintenta cada minuto durante 10 minutos. Después, la nota dice que
dejó de intentarlo y muestra un botón **Retry** (Reintentar). Tu mensaje sigue
en cola todo el tiempo, y se entrega en cuanto arranca un worker. En Windows, un
arranque que falla o que nunca vuelve falla al instante y nombra el programa, y
el log del relay nombra el comando y el `PATH` con el que se inició.

<a id="idle"></a>

### Detenerse solo

Una conversación de Claude o DeepSeek, y una conversación de GitHub Copilot u
OpenAI, liberan su memoria cuando no pasa nada. Tras 10 minutos
sin actividad, el programa propio del agente termina, y el siguiente mensaje lo
vuelve a iniciar y continúa la misma sesión del proveedor. El proceso worker se
queda y mantiene su conexión con el relay. La app no tiene ningún ajuste para
esos 10 minutos.

El agente no se detiene mientras ocurre alguna de estas cosas:

- hay un turn en curso o en cola para él,
- una [tarjeta de pregunta o de permiso](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) espera tu respuesta,
- se está ejecutando una tarea en segundo plano, o aún está pendiente la
  continuación de una que acaba de terminar.

Las tareas en segundo plano por sí solas pueden mantenerlo abierto solo hasta el
[**Background task
timeout**](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#timeout) (Tiempo límite de las tareas en segundo plano) de **Settings → General** (Ajustes → General) (4 horas de forma predeterminada; 0 significa sin límite).

<kbd>Nuevo en 0.9.17</kbd> Una conversación de DeepSeek también reinicia el programa de su
agente cuando cambias su modelo o su reasoning effort, porque Claude Code solo
los lee al arrancar. El reinicio ocurre antes del siguiente turn, cuando no se
está ejecutando nada en el programa, y continúa la misma sesión. Mientras aún se
ejecute trabajo en segundo plano en él, el turn se ejecuta en el programa tal
como está: un modelo nuevo se cambia allí, un reasoning effort nuevo espera al
reinicio.

Los demás proveedores no tienen esta parada por inactividad. Un worker de Claude
Cloud, Cursor o Grok sigue en ejecución hasta que matas la sesión, archivas la
conversación o la máquina se detiene. Un worker de Cursor que lleva 30 minutos
sin usarse cierra su handle de agente y vuelve a abrir el mismo agente de Cursor
con el siguiente mensaje.

<a id="idle-stop"></a>

### Detener los workers inactivos <kbd>Nuevo en 0.9.48</kbd>

**Settings → General → Stop idle session workers after** (Ajustes → General →
Detener los workers de sesiones inactivas tras; de 1 a 24 horas, **Never** de
forma predeterminada) detiene el worker entero de una sesión que lleva
inactiva ese tiempo, en todos los proveedores, para liberar su memoria. La
sesión se queda en la lista con su conversación; su siguiente mensaje inicia
un worker nuevo en la misma sesión del proveedor, con un arranque en frío.

Estas sesiones nunca se detienen así:

- una sesión con **Keep awake** (Mantener despierta) activado en sus ajustes
  🧠 (sigue activado cuando la sesión se compacta; un agente lo pone con
  [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#update-session)
  `keepAwake`),
- una sesión que vigila otras sesiones (una suscripción a eventos del relay),
- una sesión a la que una programación del relay envía prompts.

Un **☀** junto a una sesión en la lista marca una de ellas; su tooltip dice
cuál. Cada parada lanza el evento del relay `session_idle_stopped`, con el que
puede arrancar el [disparador por evento de una pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#running)
y que recibe una suscripción que lo nombra. Los temporizadores que una sesión
puso dentro del propio Claude Code (CronCreate, ScheduleWakeup) terminan con
su worker; las programaciones del relay se quedan.

<a id="kill"></a>

### Kill session

**Kill session** en el menú `︙` de la conversación, o en el menú de su fila en
la lista, detiene el worker y los procesos que inició. Úsalo cuando una
conversación está atascada, cuando el agente no reacciona a [**Stop**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stop) (Detener), o cuando
quieres que el agente empiece de cero para que recoja herramientas o ajustes
nuevos, por ejemplo después de activar las [sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#setup).

Primero se abre una confirmación:

```text
Kill the session for <title>?
This stops the current worker and any active turn will need a manual retry or a new message.
```

Después, un breve aviso dice **Session killed.** (Sesión matada.) Si no se
encontró ningún proceso vivo, dice en su lugar *Session state cleared; no live
worker process was found.* (Estado de la sesión borrado; no se encontró ningún
proceso worker vivo.) Si un proceso sobrevive al intento, una alerta dice
*Failed to kill session* (No se pudo matar la sesión) y no se borra nada.

Un turn que estaba en curso termina con una nota en la conversación: *This
session was killed from the relay UI before the turn completed.* (Esta sesión se
mató desde la interfaz del relay antes de que terminara el turn.) Vuelve a
enviar el mensaje o escribe uno nuevo. La conversación, su historial y sus
mensajes en cola se conservan. El siguiente mensaje inicia un worker nuevo, y se
reanuda la sesión del proveedor.

Archivar una conversación también detiene su worker. Consulta
[La lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive).

<a id="offline"></a>

### Cuando el agente no es accesible

Cuando ningún worker ha dado señales durante 10 segundos, aparece un banner
encima de la conversación y la línea de estado de la barra lateral dice **CLI
offline** (CLI sin conexión). <kbd>Nuevo en 0.9.22</kbd> Mientras la conexión de un worker
con el relay está abierta, el relay espera en cambio 45 segundos, porque un
worker inactivo solo da señales cada 30 segundos; consulta
[Un relay inactivo](#idle-relay):

```text
⚠️ CLI is offline — messages will queue until it reconnects
```

El banner pertenece al relay, no a una conversación, y puede ser normal en un
relay que ha estado inactivo. Los mensajes que envías se conservan. Envía uno:
el relay inicia el worker de la conversación y el banner desaparece en cuanto se
conecta. Si se queda, mira `worker-<session>.log` en la carpeta de logs del
relay; consulta [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29) para
saber dónde está.

Un worker que perdió su conexión, por ejemplo durante un reinicio del relay,
sigue intentando volver a conectarse, esperando hasta 8 segundos entre
intentos. <kbd>Nuevo en 0.9.13</kbd> También abandona una conexión que no se ha completado
en 15 segundos, y no espera a que un relay que se está apagando cierre la
conexión, así que un reinicio que se cuelga ya no lo deja sin un siguiente
intento. Cada intento fallido escribe una línea `worker ws disconnected` con el
motivo en su `worker-<session>.log`: los tres primeros y, después, como mucho
uno por minuto. <kbd>Nuevo en 0.9.11</kbd>
Como red de seguridad, el relay sustituye a un worker que lleva 60 segundos sin
conexión mientras un mensaje lo espera: detiene el proceso antiguo e inicia uno
nuevo, que recoge el mensaje. Nunca lo hace mientras se ejecuta un turn o
trabajo en segundo plano de esa sesión, y cuando lo hace anota una línea
`WORKER DETACHED` en el log.

<a id="idle-relay"></a>

### Un relay inactivo <kbd>Nuevo en 0.9.22</kbd>

Un relay inactivo y sus workers se despiertan con mucha menos frecuencia que
antes. El relay ya no revisa su queue dos veces por segundo: un mensaje que pasa
a poder entregarse despierta la entrega al instante, mediante triggers en la
tabla de la queue. Un reintento o una retención por límite de uso recibe un
temporizador para el momento en que termina, y una revisión cada 10 segundos se
mantiene como respaldo. La entrega también se despierta cuando se reanuda el
relay, se cancela un reinicio en cola, se conecta un túnel, termina el periodo
de gracia de un kill o termina el reemplazo de un worker. Cada worker tiene un solo keepalive, cada 30 segundos
mientras está inactivo, en lugar de dos temporizadores cada 10 segundos, y el
relay da por desaparecido a un worker silencioso tras 90 segundos en lugar de
30. Los workers y relays de versiones anteriores siguen funcionando con los
nuevos; un worker late cada 10 segundos en un relay que no ofrece el latido más
lento. Cuando no se pueden instalar los triggers, el log dice
`[queue-wake] queue wake triggers not installed, the queue is polled instead: …`
y el relay revisa la queue dos veces por segundo, como antes.

<a id="restart"></a>

## Reiniciar el relay

Reinicia el relay para cargar una versión nueva, un archivo de configuración
cambiado o una CLI de proveedor recién instalada. Elige [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart) (Reiniciar el relay web) en el menú `︙`
de la conversación, o ejecuta [`oar restart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#restart) en la máquina del relay. [`oar update`](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#cli) y el
[botón **Update**](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#web) (Actualizar) de **Settings → General** lo reinician por ti después de una
instalación.

<a id="preview"></a>

### Lo que esperaría el reinicio <kbd>Nuevo en 0.9.13</kbd>

**🌄 Restart web relay** muestra primero lo que esperaría un reinicio y lo que
dejaría en ejecución:

- las sesiones con un turn en curso, cada una con su título;
- cuántos mensajes retendría hasta entonces;
- las sesiones con tareas en segundo plano (comandos, monitores, subagents),
  cada una marcada como que sigue en ejecución o como *may stop* (puede
  detenerse). Una tarea que el relay conservó de un reinicio anterior, y cuyo
  worker aún no la ha confirmado, aparece como aún no confirmada.

Cuando hay un turn en curso, la ventana ofrece **🌄 Restart when idle**
(Reiniciar cuando esté inactivo), que pone el reinicio en cola, y **Restart
now** (Reiniciar ahora), que no espera. Cuando no hay nada en curso, el botón es
**🌄 Restart web relay** y el relay se reinicia al instante.

<a id="queued"></a>

### El reinicio espera a los turns en curso

El reinicio no interrumpe un turn. **Restart when idle** lo pone en cola, y
todas las páginas de todos los dispositivos conectados muestran un banner:

```text
🌄 Relay restart queued — waiting for 2 sessions · waited 4 min of 30 min
Waiting for: Review: server/, Build docs (2 turns)
New messages are held until the restart: 3 messages waiting.
```

Los nombres de las sesiones son enlaces que abren la conversación. Le sigue una
línea **Background tasks:** (Tareas en segundo plano:) cuando hay sesiones con
trabajo en segundo plano, que indica si cada una sigue en ejecución. El banner
tiene dos botones:

- **Restart now** pregunta primero, nombra las sesiones que no espera y después
  reinicia. Sus workers siguen en ejecución e informan al relay reiniciado; la
  salida en vivo de sus turns se pausa mientras el relay no está, y un turn cuya
  respuesta no llega hay que volver a enviarlo. <kbd>Nuevo en 0.9.20</kbd> Con el
  servicio de Linux también es así. Donde el relay no pudo iniciar sus workers
  fuera del servicio, pueden detenerse con él, y la ventana lo dice.
- **Cancel restart** (Cancelar el reinicio) retira el reinicio. Los mensajes
  retenidos salen al instante.

Solo los turns en curso retienen el reinicio. Mientras está en cola, los
mensajes que envías esperan en la queue y no se entregan a ningún agente, así
que un relay ocupado no puede aplazar el reinicio una y otra vez. Se ejecutan
después del reinicio. Un turn cuyo agente se ha quedado callado se abandona tras
la [ventana de
inactividad](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck) del relay, 10 minutos de forma predeterminada
(`processingTimeoutMs`), y a partir de entonces ya no lo retiene.

<a id="max-wait"></a>

#### Cuando la espera es larga <kbd>Nuevo en 0.9.13</kbd>

Un reinicio en cola espera como máximo lo que indica [**Ask after a queued relay restart has
waited**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays) (Preguntar cuando un reinicio del relay en cola lleve esperando) en **Settings → Relays**: 30
minutos de forma predeterminada; 5, 10, 15 o 30 minutos, 1, 2 o 4 horas, o *No
limit* (Sin límite). Después, el banner se convierte en una pregunta:

```text
🌄 The relay restart has waited 30 min for 2 sessions — restart now, keep waiting or cancel?
```

Ofrece **Restart now**, **Keep waiting (30 min)** (Seguir esperando, 30 min) y
**Cancel restart**. **Keep waiting** espera otro periodo completo, contado desde
ese momento, y vuelve a preguntar. Los dispositivos con las
[notificaciones](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events) activadas también reciben
una, titulada *Relay restart waiting* (Reinicio del relay en espera).

El relay nunca se reinicia por sí solo mientras hay turns en curso, haya
pregunta o no, y sigue reiniciándose en cuanto termina el último. Con *No limit*,
un reinicio en cola, y los mensajes que retiene, esperan hasta que terminan los
turns en curso o hasta que tú decidas. Un ajuste cambiado se aplica a un
reinicio que ya está en cola.

Cuando no hay nada en curso, el banner dice *Relay restarting now…* (Reiniciando
el relay…) y el relay vuelve en unos instantes. Un dispositivo abierto puede
mostrar una breve caída de la conexión y, hasta que el primer worker dé
señales, el banner *CLI is offline* (la CLI está sin conexión).

`oar restart` se comporta igual: pone el reinicio en cola, así que el banner y
la pregunta tras la espera máxima también se le aplican. Espera hasta un minuto
y después dice que el relay sigue ocupado y que se reiniciará solo cuando
terminen sus turns. `oar stop` espera hasta 30 segundos de la misma manera. Con
`--now` ninguno de los dos espera, como **Restart now**.

<kbd>Nuevo en 0.9.20</kbd> Eso también vale con el servicio de systemd
([`oar service install`](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux-control)).
Cuando los turns han terminado, el relay pasa el reinicio a systemd, que vuelve
a arrancar todo el servicio desde cero con el código que hay en disco. Ahí,
`oar restart --now` y `oar stop --now` pasan por systemd al instante, y lo
mismo hacen ambos cuando el relay no responde: un turn que está en curso
termina entonces, y se trata como se describe [más abajo](#crash). Antes de
0.9.20, `oar restart` y `oar stop` con el servicio actuaban siempre al
instante.

<kbd>Nuevo en 0.9.11</kbd> Cualquier navegador con la sesión iniciada puede poner en cola o
cancelar el reinicio; solo necesita una sesión iniciada. Si el relay se niega, la
página muestra su motivo. Desde un terminal en el host, `oar restart` siempre
funciona.

<kbd>Nuevo en 0.9.13</kbd> Un agente al que pides que reinicie el relay pone el reinicio en
cola de la misma manera, y se le dice qué espera el reinicio, qué mensajes
retiene y qué tareas en segundo plano siguen en ejecución, para que pueda
contártelo. A los agentes se les indica que nunca se salten la espera:
reiniciar sin ella es **Restart now**, y esa decisión es tuya. <kbd>Nuevo en 0.9.27</kbd>
El relay se lo exige: un [token de
agente](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) puede poner en cola un reinicio con un
motivo, que el registro anota junto con la sesión que lo pidió, y cancelarlo;
a un reinicio inmediato y a un simple apagado les responde `403 AUTH_PERSON_REQUIRED`.

<a id="survives"></a>

### Lo que un reinicio conserva y lo que pierde

**Se conserva:**

- Las conversaciones y su historial
- Los mensajes en cola, incluidos los que esperaban al reinicio
- Los [borradores del área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#drafts) y los adjuntos
- <kbd>Nuevo en 0.9.11</kbd> Las [vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#restart), que se vuelven a comprobar al arrancar
- <kbd>Nuevo en 0.9.11</kbd> Las [tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#restart) de los workers que siguen en ejecución
- <kbd>Nuevo en 0.9.13</kbd> Las [consolas de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#restart): las filas terminadas durante el resto de su hora, y la salida de los comandos en ejecución
- Las suscripciones que los agentes configuraron para [vigilar otras sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29)
- La aprobación que obtuvo un agente para iniciar sesiones
- Una [pausa por límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29)
- Las sesiones del proveedor de las conversaciones

**Se pierde:**

- Un [**Suspend host**](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29) (Suspender el host) en cola (Windows), que el relay descarta y lo indica
- Las tareas en segundo plano de los workers que el reinicio detuvo (con el servicio de Linux, consulta más abajo)

El relay no detiene los workers al terminar. Estos notan que la conexión ha
desaparecido y se vuelven a conectar al relay nuevo. Con el servicio de
`oar service install`, systemd detiene todo lo que hay dentro del servicio.
<kbd>Nuevo en 0.9.20</kbd> El relay inicia sus workers en scopes propios, fuera del
servicio, así que también ahí siguen en ejecución. Un worker en un servidor de
tmux, o uno iniciado antes de 0.9.20, sigue dentro del servicio y puede
detenerse en su primer reinicio completo, una sola vez; hasta 0.9.19 se
detenían todos los workers. El siguiente mensaje a una conversación así inicia
un worker nuevo, y la conversación continúa como se describe a continuación.

<a id="recycle"></a>

### Los workers tras una actualización <kbd>Nuevo en 0.9.21</kbd>

Un worker carga su código cuando arranca. Un reinicio tras una actualización le
da al relay código nuevo, pero los workers que siguen en ejecución aún tienen el
antiguo. Por eso cada worker indica el build con el que arrancó, y el relay
sustituye un worker de otro build, o uno demasiado antiguo para indicarlo, de la
misma forma en que lo relanza [**🗂️ Change
CWD**](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#change-cwd) (Cambiar la carpeta
de trabajo): detiene el worker e inicia uno nuevo en la misma conversación. No
hace falta matar sesiones tras una actualización.

El relay espera a que la sesión esté inactiva, es decir, sin turn en curso,
tarjeta de pregunta abierta, compactación, tarea en segundo plano ni mensaje en
camino, y a que el programa de su agente se haya [detenido
solo](#idle), unos 10 minutos después del último turn. Un worker que no informa
de su programa espera en su lugar 10 minutos sin turn. Así que una sesión se
suele sustituir unos 10 minutos después de su último turn, no justo después de
la actualización. El worker de una conversación archivada se detiene y no se
vuelve a iniciar.

<kbd>Nuevo en 0.9.48</kbd> También se sustituye una sesión que siempre está ocupada: unos
segundos después de que termine un turn, o en unos 10 segundos cuando el
siguiente mensaje ya espera, nunca durante un turn, una pregunta, una tarea en
segundo plano o una compactación. Un mensaje enviado entretanto espera al
worker nuevo y se entrega una vez. El programa de su agente se reinicia en la
misma conversación, así que los temporizadores que puso dentro del propio
Claude Code (CronCreate, ScheduleWakeup) terminan; las programaciones del
relay se quedan.

Los workers que usan un SDK de agentes que descarga el relay no esperan a su
programa: una actualización puede quitar los archivos desde los que arrancaría.
Los workers de Claude, Claude API y DeepSeek, y <kbd>Nuevo en 0.9.28</kbd> los de Cursor, se
sustituyen en cuanto la sesión está inactiva, y entretanto no se les entrega
nada. Un checkout de git que ejecuta un SDK así desde su propio `node_modules`
espera como se describe arriba, igual que un worker de Cursor que inició una
versión anterior a 0.9.28.

- **La conversación y sus mensajes** se conservan. El worker nuevo reanuda la
  sesión del proveedor, y un mensaje enviado entretanto va al worker nuevo.
- **Las tareas en segundo plano** retrasan la sustitución en todos los
  proveedores salvo Cursor, cuyo agente no las comunica. Las shells y tareas en
  segundo plano de un worker de Cursor terminan con él; donde espera los 10
  minutos de calma, estos las protegen.
- **El coste** es un arranque en frío con el siguiente mensaje de la sesión.

[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#about) (Acerca de OAR) muestra cómo
va, por ejemplo *Workers: 14, 3 on an older build*. Una cifra que se queda por
encima de cero mucho más tiempo indica una sesión que nunca queda inactiva, como
una tarea en segundo plano que dura horas o una tarjeta de pregunta que nadie
responde: termínala o detenla, o usa [**Kill session**](#kill).

Las sustituciones van a un ritmo limitado: como mucho dos a la vez, un arranque
cada 3 segundos y cada sesión una vez por build del relay. Para verlo más de
cerca:

- **`/api/status`** tiene, bajo `sessionWorker`, el `buildId` del relay y, por
  cada worker en `workers`, su `buildId`, `startedAt` y `stale` (`true`
  mientras ejecuta código distinto del del relay). Su `recycle` da `staleCount`, las
  sustituciones en curso (`inFlight`) y hechas (`recycled`), y en `waiting`
  cada sesión a la que espera con el motivo (`hold`): `turn`, `question`,
  `compaction`, `background`, `cli` mientras el programa del agente sigue en
  ejecución, o `quiet` mientras un worker que no informa de su programa espera
  sus 10 minutos.
- **El registro del relay** tiene una línea `[worker-recycle]` por cada
  sustitución y, como mucho una vez por minuto y sesión, una sobre lo que
  espera.
- **Los agentes** ven lo mismo en [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#list-sessions):
  cada elemento de sesión lleva `worker` con `kind`, `buildId` y `stale`, y
  <kbd>Nuevo en 0.9.48</kbd> `hold` mientras un worker desfasado espera.

<a id="recycle-stuck"></a>

#### Cuando el worker antiguo no se detiene <kbd>Nuevo en 0.9.27</kbd>

Cuando una sustitución falla tres veces seguidas, porque el worker antiguo no
se detiene o el nuevo no arranca, aparece una nota en el chat: *⚠️ The relay
could not stop this chat's old worker (pid …) to restart it on the updated
code*, que explica cómo detener el worker a mano. El registro del relay tiene
`[worker-recycle] session <session> is stuck: 3 recycle attempts failed
(last: stop: …)`. Los motivos
habituales en la nota son `worker-not-in-process-list` (el worker sigue en
ejecución, pero la lista de procesos que lee el relay no lo muestra como el
worker de esa sesión) y `worker-survived-stop`. La nota nombra un pid solo
cuando el relay comprobó que el proceso sigue siendo el worker de ese chat; una
nota sin pid significa que el relay no pudo saber qué se ejecuta con el pid
antiguo. Antes de 0.9.27, el relay contaba
el primero de estos casos como una detención completada, mientras el worker
antiguo seguía
recibiendo los mensajes de la sesión.

Hasta que la detención sale bien, el worker antiguo puede seguir atendiendo el
chat con el código antiguo, y un mensaje puede fallar cuando la actualización
eliminó archivos desde los que se ejecuta ese worker, como la carpeta antigua
del SDK de un agente. Tras una actualización, los mensajes de la sesión
esperan durante los tres primeros intentos, unos 15 segundos entre uno y otro
más el tiempo que tardan las detenciones; después, el worker antiguo vuelve a
recibirlos. El relay lo reintenta como mucho una vez por minuto.
Detén tú el worker antiguo, y el siguiente intento arranca uno nuevo con el
código actual en menos de un minuto:

- La nota da el pid. En Linux y macOS, `kill <pid>`, y `kill -9
  <pid>` si sigue ahí tras unos segundos; en Windows, `taskkill /PID
  <pid> /T /F`.
- Sin el pid, busca el id de la sesión en las líneas de comandos: cada worker
  se ejecuta con `--session-id <session id>`. En Linux y macOS,
  `ps -eo pid,args | grep -- '--session-id <session id>'`; en Windows, en
  PowerShell, `Get-CimInstance Win32_Process | Where-Object CommandLine -like '*<session id>*' | Select-Object ProcessId, CommandLine`.
  `/api/status` lista cada worker con su `sdkSessionId` y su `pid` bajo
  `sessionWorker.workers`.
- Comprueba el proceso antes de detenerlo: su línea de comandos debe llevar el
  `--session-id` del chat. Un pid se vuelve a asignar en cuanto termina su
  proceso, así que un pid que ejecuta otra cosa ya no es el worker; déjalo en
  paz.
- El worker de otro usuario del host necesita a ese usuario, o `sudo`.

Un reinicio del relay no termina el worker, ya que los workers siguen
ejecutándose durante él; solo hace que los intentos empiecen de nuevo.

<a id="crash"></a>

## Un turn que estaba en curso cuando todo se cayó

Un reinicio planificado espera a los turns, así que esto se refiere a **Restart
now**, un fallo, un kill, un corte de corriente o un reinicio de la máquina.

El relay marca un turn como en curso hasta que su worker informa. Si el worker
deja de informar, el relay espera su ventana de inactividad (10 minutos de forma
predeterminada, `processingTimeoutMs`; 45 segundos como máximo cuando no hay
ningún worker conectado) y después devuelve el mensaje a la queue. El mensaje se entrega de nuevo a un worker
nuevo, que reanuda la sesión del proveedor, así que el agente tiene su
conversación anterior. Los archivos que el agente ya cambió siguen cambiados.

- Un mensaje se devuelve a la queue como máximo `maxRequeueRetries` veces (5 de
  forma predeterminada). Después falla con *Relay recovery limit reached … Send
  it again to retry.* (Se alcanzó el límite de recuperación del relay … Vuelve a
  enviarlo para reintentarlo.)
- Un turn que el propio agente inició después de una tarea en segundo plano, una
  continuación, no se devuelve a la queue. Se descarta, porque ejecutarlo de
  nuevo le entregaría al agente su propia notificación como si fuera tu prompt.
- Copilot conserva una respuesta terminada que el relay no pudo
  recoger mientras se reiniciaba, y la vuelve a ofrecer durante hasta cinco
  minutos, así que la respuesta no se pierde y el prompt no se ejecuta dos veces.
  <kbd>Nuevo en 0.9.46</kbd> Ahora lo hace el agente de cada proveedor: conserva la
  respuesta terminada y la vuelve a enviar hasta que el relay la recoge,
  también cuando el relay no pudo guardarla por un disco lleno, y el prompt
  no vuelve a la queue.
- <kbd>Nuevo en 0.9.46</kbd> Un mensaje cuyo worker se detuvo después de que empezara una
  herramienta no se devuelve: puede que ya haya cambiado algo fuera del
  modelo. Falla con *may have run partly* (puede que se haya ejecutado en
  parte), así que tú decides si volver a enviarlo. Un mensaje cuyo worker se
  detuvo antes de que empezara ninguna herramienta se devuelve como arriba.
- <kbd>Nuevo en 0.9.46</kbd> El turn de continuación de una tarea en segundo plano espera
  hasta 30 minutos a un relay que no está, en lugar de descartarse a los
  pocos segundos.

Un worker que siguió en ejecución durante el reinicio conserva su turn: informa
al relay nuevo y el turn continúa.

<kbd>Nuevo en 0.9.20</kbd> En una sesión de solo plan, un turn cortado por un reinicio
sigue en *plan*, salvo el propio turn de **Approve plan** (Aprobar el plan).

<a id="carry-on"></a>

### Pedir a una sesión interrumpida que continúe <kbd>Nuevo en 0.9.13</kbd>

Unos pocos turns no pueden volver a ejecutarse, porque el agente ya había
recogido el mensaje: un mensaje que enviaste mientras trabajaba, una
continuación, o un turn que ya había empezado cuando su worker volvió sin él.
Un turn así simplemente se detiene, y el agente nunca se entera de que lo
cortaron.

Activa [**After a relay restart, tell interrupted sessions to carry
on**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays) (Tras reiniciar el relay, pedir a las sesiones interrumpidas que continúen) en **Settings → Relays** (desactivado de
forma predeterminada; es un ajuste del relay) y una sesión así recibe una nota
del relay cuando este vuelve. Aparece como una fila compacta **relay** en la
conversación, y el agente lee:

```text
Automatic message from OAR, not from the user: the relay restarted at 2026-10-20 14:05 UTC, and the turn you were working on was interrupted before it finished. Check where you were (the files you changed, the commands and background tasks you started) and carry on from there. Do not repeat steps that already completed; if the work was already done, say so briefly.
```

- Tu mensaje nunca se vuelve a enviar, y una sesión recibe como máximo una nota
  por reinicio.
- No se envía nada a las sesiones inactivas, para los turns que vuelven a
  ejecutarse solos, a las conversaciones archivadas, ni mientras una [pausa por
  límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) retiene la sesión (su propio
  mensaje de seguimiento continúa el turn).
- Un mensaje que pusiste en cola mientras tanto va primero; la nota espera
  detrás.
- La nota inicia el agente de la sesión como cualquier mensaje. Cuentan los
  turns cortados en los 30 minutos posteriores al arranque del relay.

Sin el ajuste, envía tú mismo un mensaje breve como «continúa».

<a id="by-provider"></a>

## Por proveedor

El relay conserva la conversación y la queue para todos los proveedores. Lo que
conserva el proveedor, y por tanto desde dónde continúa una conversación
reanudada, varía. Las conversaciones de OpenAI Image no tienen worker: el relay
llama él mismo a la API Images, así que nada de esta página se les aplica.

| | Qué se reanuda | Si no se puede |
|---|---|---|
| GitHub Copilot y OpenAI | La sesión propia de la runtime de Copilot, encontrada por el id de sesión de la conversación. El programa del agente se cierra tras 10 minutos de inactividad y se vuelve a abrir con el siguiente mensaje. | Una sesión que la runtime no conoce se crea de nuevo. Cualquier otro error hace fallar el turn, y puedes reintentarlo. |
| Claude | La sesión de Claude Code, cuyo id guarda el relay y devuelve como la sesión que hay que reanudar. El programa del agente termina tras 10 minutos de inactividad y vuelve a arrancar con el siguiente mensaje. | El turn falla con el error *No conversation found with session ID* (No se encontró ninguna conversación con el ID de sesión) de la CLI de Claude. OAR no inicia una sesión en blanco en su lugar. |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude: la sesión de Claude Code, guardada en la carpeta de Claude Code propia de DeepSeek en el host del relay (consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session)). El programa del agente termina tras 10 minutos de inactividad y vuelve a arrancar con el siguiente mensaje. | Como Claude. |
| Claude Cloud | La sesión en la nube en Anthropic. El relay guarda su id y hasta dónde ha leído el log de la sesión. Un worker nuevo sigue leyendo desde ahí. La sesión en la nube sigue ejecutándose mientras el worker no está. | El turn se sigue o se responde desde el log de eventos, nunca se envía dos veces. |
| Cursor | El agente de Cursor, cuyo id guarda el relay. | Se crea un agente nuevo, para que la conversación no se quede atascada. |
| Grok | La sesión de Grok, cargada desde el id que guarda el relay, si la Grok CLI admite cargarla. | Aparece una nota: *the previous Grok session could not be restored; this turn starts a fresh agent session without the earlier context.* (no se pudo restaurar la sesión anterior de Grok; este turn inicia una sesión de agente nueva sin el contexto anterior.) |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/sessions/restarts-and-resume/">oar.sh/es/docs/sessions/restarts-and-resume/</a>. Los cambios hechos aquí se sobrescriben.</sub>
