<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Background-tasks) · [Deutsch](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%BF%E3%82%B9%E3%82%AF-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%83%8C%E6%99%AF%E4%BB%BB%E5%8B%99-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un agente puede dejar trabajo corriendo después de responder: un servidor de
desarrollo, una compilación larga o un subagent que trabaja por su cuenta. OAR
lo llama tarea en segundo plano. El panel de tareas, encima del área de
redacción, lista estas tareas, te deja detener cada una y abrir la salida de
un comando, y el informe del agente sobre una tarea terminada llega como una
respuesta propia.

<a id="what"></a>

## Qué cuenta como tarea en segundo plano

- **Un comando de shell** que el agente dejó corriendo, como un servidor de
  desarrollo o una compilación larga. <kbd>Nuevo en 0.9.12</kbd> En Grok, todo comando que
  corre más de dos segundos.
- **Un subagent** que trabaja en segundo plano. Los [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) tienen su propia
  página; aquí son una fila más del panel.
- **Un monitor** y, en Claude, un flujo de trabajo **Ultracode** (consulta
  [Flujos de trabajo de Ultracode](#workflows)).

Cuando el agente ha respondido y solo quedan tareas así, la conversación ya no
está ejecutando un turn, pero tampoco está inactiva. Los otros agentes lo ven
como el estado `background_only` (consulta [Cómo lo ven otros agentes](#agents)). Tú lo ves
como el panel de tareas, que sigue visible mientras corra una tarea. La lista
de conversaciones lo muestra con el color del título: una sesión con un turn o trabajo en segundo plano en marcha mantiene el título en verde brillante (consulta [Qué muestra una fila](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#row)).

<a id="panel"></a>

## El panel de tareas

El panel está justo encima del cuadro de mensaje. <kbd>Nuevo en 0.9.42</kbd> Su resumen
es un chip en la [fila de la etiqueta](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#controls) del área de redacción, como
**2 finished**, y un toque en el chip abre el panel. Antes de 0.9.42 el panel
estaba plegado en una línea encima del cuadro de mensaje, como
**2 background tasks running** (2 tareas en segundo plano en ejecución), con
`· 1 finished` cuando había [comandos terminados](#finished) en la lista. El panel se oculta cuando no
hay nada que mostrar, y la lista se desplaza cuando tiene más filas de las que
caben.

Cada fila muestra:

| Parte | Qué es |
|---|---|
| Icono e insignia de tipo | **Bash** para un comando de shell, **Subagent** (o el tipo propio del agente, como `Explore`) para un subagent, **Workflow** (Flujo de trabajo), **Monitor** |
| Descripción | Cómo llamó el agente a la tarea. En Claude y DeepSeek, la descripción de un subagent abre su registro. <kbd>Nuevo en 0.9.12</kbd> La de un comando de shell o un monitor abre su [consola](#console) |
| Línea de actividad | La llamada a herramienta que la tarea está ejecutando en este momento o, si no, su resumen de progreso |
| Modelo y tokens | Cuando el proveedor los informa |
| Pasos | <kbd>Nuevo en 0.9.12</kbd> Para un subagent, cuántas llamadas a herramientas ha hecho, como `22 steps`, cuando el proveedor lo informa |
| Chip de tests | <kbd>Nuevo en 0.9.12</kbd> `✓ 412 ✘ 2` cuando la salida de un comando es una [ejecución de tests](#test-runs) |
| Indicación de silencio | <kbd>Nuevo en 0.9.12</kbd> `no output for 12 min` cuando un comando [se ha quedado en silencio](#quiet). <kbd>Nuevo en 0.9.13</kbd> En un comando canalizado a `tail`, al pasar el puntero se explica por qué ([Comandos canalizados a tail](#tail)) |
| Tiempo transcurrido | Avanza mientras el panel está abierto, como `42s`, `4m 20s` o `1h 5m` |
| **Stop** (Detener) | Detiene solo esta tarea |

Una fila en ejecución no tiene una etiqueta de estado aparte: una tarea que
está en el panel está corriendo. Un subagent sale del panel cuando termina; un
comando de shell o un monitor puede quedarse una hora como [fila terminada](#finished).
Tras **Stop**, el botón dice **Stopping…** (Deteniendo…) hasta la siguiente actualización
del panel, durante hasta 15 segundos.

En Copilot, una shell no tiene botón **Stop** cuando la
runtime de Copilot no puede listar sus tareas en segundo plano. Una shell así
solo la puedes terminar con [**Kill session**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#kill) (Matar la sesión) (consulta [Qué termina una tarea](#ends)).

Las tarjetas de vista previa están en el mismo panel, encima de las tareas.
Consulta [Lo que ves](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#what-you-see). Una
vista previa mantiene abierto el panel después de que haya terminado la tarea
que arrancó su servidor.

<a id="console"></a>

## La consola de tareas <kbd>Nuevo en 0.9.12</kbd>

Haz clic en la descripción de un comando de shell o de un monitor en el panel
y se abre su consola: la salida del comando, para que veas qué está haciendo
una compilación, un servidor de desarrollo o una ejecución de tests sin
preguntar al agente. En un teléfono ocupa la pantalla. <kbd>Nuevo en 0.9.13</kbd> En una
pantalla más ancha termina encima de la fila de la tarea en el panel, para que
el chip de tests, el reloj y **Stop** de la fila sigan a la vista y se
actualicen a su lado. Escape, **×**, un clic fuera de ella o el botón Atrás la
cierran.

- **Las últimas 2.000 líneas** se muestran al abrirla, y la salida nueva
  aparece en vivo. Si te desplazas hacia arriba, te quedas donde estás, y
  **Jump to end ↓** (Ir al final) te lleva de vuelta.
- **Load earlier** (Cargar anteriores), arriba, recorre hacia atrás todo el registro, hasta 2.000
  líneas cada vez, hasta cargar unos 5 MB. A partir de ahí el botón dice
  *older output not loaded* (salida anterior no cargada). <kbd>Nuevo en 0.9.13</kbd> La cabecera de la consola tiene el
  mismo botón siempre que hay salida anterior, para que esté a mano mientras
  sigues el final de un registro largo.
- **Las barras de progreso** que redibujan una línea solo muestran su último
  estado, y una línea repetida varias veces seguidas aparece una vez con `×N`.
- **Los colores se mantienen**, así que un fallo en rojo sigue en rojo.
  <kbd>Nuevo en 0.9.13</kbd> El texto invertido intercambia sus colores, así que las
  insignias RUN, PASS y FAIL de vitest aparecen rellenas. Los demás códigos de
  control se descartan, y una línea se corta a los 4.000 caracteres.
- **Las credenciales se ocultan**: los tokens y las claves con las formas
  habituales, las cabeceras `Bearer` y `Basic`, una contraseña en una
  dirección y un valor después de un nombre como `API_TOKEN=` o `password:`
  aparecen como `[redacted]`. <kbd>Nuevo en 0.9.13</kbd> Lo mismo ocurre con la contraseña
  de `curl -u name:password`, los valores de `--password`, `--token` y
  `--secret`, `mysql -p…`, `docker login -p`, `sshpass -p`, `redis-cli -a`,
  una clave de acceso secreta de AWS, la ruta de un webhook de Slack, los
  valores `?key=`, `&sig=` y `&token=` de una dirección, y una cabecera
  `Authorization` con cualquier esquema. Una referencia como `$API_TOKEN` o
  `$(cat ~/.token)` se deja tal cual. Las filas de tareas del panel se limpian
  de la misma forma: la descripción, el resumen y la línea de actividad de una
  tarea.

La cabecera nombra la tarea, su tipo (**Shell** o **Monitor**), el tiempo que
lleva corriendo y si está `running`, `completed`, `stopped` o `failed, exit
code 1`, o <kbd>Nuevo en 0.9.13</kbd> `waiting for its worker after the relay restart`
(consulta [Tras un reinicio del relay](#restart)). También lleva la [indicación de silencio](#quiet) y el [chip de tests](#test-runs),
y su propio **Stop** mientras la tarea corre.

Los agentes de este relay o de otro pueden leer la misma salida con
[`read_task_output`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#read-task-output).
Lo que ofrece cada proveedor está en [Por proveedor](#by-provider).

| La consola dice | Por qué |
|---|---|
| *No output yet. Lines appear as the task writes them.* | La tarea todavía no ha escrito nada |
| *This task wrote no output.* | Terminó sin salida |
| *This session did not report an output file for this task. Sessions started before the task console need a restart to show output.* | Una sesión de Claude, DeepSeek, Copilot o Grok no indicó ningún archivo para la tarea: su agente arrancó antes de la actualización a 0.9.12, o es una shell de Copilot sin **Stop** |
| *Output is not available for this provider.* | El proveedor no da al relay ninguna salida para esta tarea. <kbd>Nuevo en 0.9.13</kbd> Al pasar el puntero sobre la fila se indica lo mismo |
| *Output is not available for this task.* | El relay conoce la tarea, pero no tiene ningún archivo del que leer su salida |
| *Sub-agents have no shell output; open the sub-agent view.* | La tarea es un subagent: su título abre [su registro](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) |
| *Waiting for the worker to send the output…* | La salida viene del proceso del agente, que todavía no ha respondido |
| *The session's worker is not connected, so the output cannot be read now.* | El proceso del agente no está en marcha |
| *This task's output is no longer available.* | La tarea terminó hace más de una hora, o corrió antes de la actualización a 0.9.13 y el relay se ha reiniciado desde entonces |

<a id="quiet"></a>

### Tareas silenciosas

Un comando de shell o un monitor en marcha que no ha escrito nada durante un
minuto o más lo indica en su fila y en la cabecera de su consola:
`no output for 12 min`. A partir de [**Settings → General → Mark a background task as quiet
after**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General → Marcar una tarea en segundo plano como silenciosa tras), la indicación se vuelve ámbar. Son 10 minutos de forma
predeterminada, de 1 a 120 minutos, y se aplica a todos los navegadores del
relay.

Silencioso no es atascado: algunos pasos no imprimen nada durante mucho
tiempo. Abre la consola para ver las últimas líneas y luego espera, sube el
ajuste o detén la tarea con **Stop**. El relay mira la salida cada 10
segundos, así que la indicación puede ir con ese retraso.

<a id="tail"></a>

### Comandos canalizados a tail <kbd>Nuevo en 0.9.13</kbd>

Un comando canalizado a `tail`, como `npm test 2>&1 | tail -40`, no escribe
nada hasta que termina: `tail` retiene las últimas líneas hasta entonces. Su
consola parecería atascada. Cuando la línea de comandos de la tarea muestra
una canalización así, la consola marca dónde se detiene la salida, hasta que
llega más salida o la tarea termina:

```text
Output stops here: this command pipes into tail, so the rest arrives when it ends.
Logging to a file instead (> run.log 2>&1) and following that file shows it live.
```

La indicación `no output for N min` de la fila dice lo mismo al pasar el
puntero. `tail -f` y `head` pasan las líneas según llegan y no se marcan. Para
seguir una ejecución en vivo, pide al agente que escriba el registro en un
archivo (`> run.log 2>&1`) y sigue ese archivo.

Claude, DeepSeek, Copilot y Grok informan para esto de la línea de comandos de
una tarea de shell. El relay oculta las credenciales en ella, como en la
salida, y conserva sus primeros 2.000 caracteres. Una sesión cuyo agente
arrancó antes de la actualización a 0.9.13 no informa de ninguna.

<a id="test-runs"></a>

### Ejecuciones de tests

Cuando la salida de un comando parece una ejecución de tests de vitest,
Playwright, node:test, jest, pytest o turbo (también si se inició a través de
pnpm), su fila y la cabecera de su consola muestran un chip con los
recuentos: `✓ 412 ✘ 2` en rojo cuando fallaron tests, o `✓ 38` cuando no
falló ninguno. Pasa el puntero sobre el chip para ver el ejecutor y los
recuentos de tests superados, fallidos y omitidos. Los recuentos siguen la
ejecución mientras avanza. <kbd>Nuevo en 0.9.13</kbd> Una ejecución en curso se cuenta
sobre todo su registro, por largo que sea, leyéndolo a medida que crece, así
que el chip conserva todos los tests aunque la salida supere lo que muestra la
consola. En cuanto el ejecutor imprime su resumen final, ese resumen manda.

En la consola, el chip y el botón **first failure** (primer fallo) que hay a su lado, que
aparece cuando fallaron tests, saltan al primer test fallido de la salida
cargada. Si está en salida anterior, la consola lo indica; **Load earlier** la
trae.

<a id="finished"></a>

### Comandos terminados

Un comando de shell o un monitor cuya salida lee el relay de un archivo se
queda en el panel durante una hora después de terminar, como fila atenuada:
`✓` si se completó, `✘` si falló, `■` si se detuvo, <kbd>Nuevo en 0.9.13</kbd> `?` si el
relay no puede saber cómo terminó ([Tras un reinicio del relay](#restart)), con cuánto tiempo corrió y su chip de
tests. Su consola se sigue abriendo, así que puedes leer por qué falló una
ejecución cuando el agente ya ha pasado a otra cosa. **×** oculta la fila
hasta que recargas la página. Se conservan como máximo 20 filas así por
conversación. <kbd>Nuevo en 0.9.13</kbd> Sobreviven a un reinicio del relay (consulta
[Tras un reinicio del relay](#restart)).

<a id="finish"></a>

## Cuando termina una tarea

Cuando una tarea termina, sale del panel, o un comando se queda como
[fila terminada](#finished). El agente se despierta, mira el resultado y
responde. Esa respuesta es una **respuesta de continuación**: no es una
respuesta a un mensaje tuyo, y su cabecera lleva una insignia **background continuation** (continuación en segundo plano).
Puedes leerla como cualquier otra respuesta.

Para las notificaciones, una continuación es una respuesta como cualquier
otra, así que un dispositivo que te avisa cuando termina un turn también lo
hace aquí: [**Turn completed**](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events) (Turn completado) en
**Settings → Notifications** (Ajustes → Notificaciones). Un agente que vigila la sesión recibe en su lugar un
evento `task_finished` o `task_failed` (consulta
[Cómo lo ven otros agentes](#agents)).

Si entre el final de una tarea y su continuación se produce un reinicio del
relay, la continuación se descarta, no se vuelve a ejecutar. Consulta
[Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29).

<a id="workflows"></a>

## Flujos de trabajo de Ultracode

Los flujos de trabajo de Ultracode son una función de Claude. El panel muestra
uno como una fila **Workflow** con un chevrón. Abre el chevrón para ver el
árbol de progreso.

- **Las fases** son cabeceras, y los agentes del flujo de trabajo están
  debajo de ellas.
- **Cada agente** muestra un icono de estado (`○` en cola, `◐` en ejecución,
  `✓` hecho, `✗` fallido o matado), su etiqueta y una línea con el modelo, los
  tokens, el número de llamadas a herramientas, el tiempo y, tras un
  reintento, `attempt 2`. Un agente en ejecución añade la herramienta que está
  usando.
- **Las líneas de registro**, las cinco últimas, están encima de las fases.
- Un árbol de más de 100 agentes termina con **+N more agents** (+N agentes más).

El árbol está abierto mientras el flujo de trabajo corre y se pliega cuando ha
terminado. Lo que elijas con el chevrón se conserva mientras la fila esté en
el panel. Mientras el flujo de trabajo corre, puede que al árbol le falten
títulos de fase y líneas de registro; el árbol final los tiene.

Cuando el flujo de trabajo termina, la respuesta que lo resume conserva una
tarjeta plegada en la transcripción:

```text
🧩 Finished background task — review-shared-modules · 20 agents · 1.2M tok · 28m
```

Ábrela para ver el árbol final. Los campos que no se conocen se omiten, y un
flujo de trabajo que no se completó indica cómo entre paréntesis, como en
`Finished background task (failed)`, o `(unconfirmed)` cuando el resultado
nunca llegó. La tarjeta se guarda con la respuesta y sigue ahí tras recargar.

<a id="timeout"></a>

## Tiempo límite de las tareas en segundo plano

[**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General → Tiempo límite de las tareas en segundo plano) fija cuánto tiempo pueden
mantener en marcha una sesión las tareas en segundo plano por sí solas
después de su respuesta. Es un control deslizante de 0 a 10 horas en pasos de
5 minutos. El valor predeterminado es 4 horas. 0 significa sin límite: las
tareas corren entonces hasta que terminan o las detienes.

Cuando se acaba el tiempo, el relay detiene las tareas, y el agente informa
de ello en una respuesta de continuación, como con cualquier tarea que
termina. En Claude y DeepSeek el reloj solo cuenta mientras nada más que las
tareas mantiene la sesión en marcha, y vuelve a empezar de cero cada vez que
corre un turn entremedias. En Copilot cada tarea tiene su
propio reloj, que empieza cuando empieza esa tarea. Cómo encaja entre los
demás temporizadores se explica en
[Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).

| Proveedor | Cuando se acaba el tiempo |
|---|---|
| Claude, DeepSeek | Se detienen todas las tareas activas. Si una sigue en la lista un minuto después, el relay la quita de su lista y deja que la sesión se cierre |
| GitHub Copilot y OpenAI | El relay cancela cada tarea que ha superado el tiempo. Una tarea que la runtime se niega a cancelar varias veces se quita del panel. Una shell sin botón **Stop** no se puede cancelar: el relay deja de esperarla, y 0 cuenta entonces como 30 minutos |
| Claude Cloud | El ajuste solo decide cuánto espera el turn al trabajo, 60 minutos si es 0. Después, el turn termina con una nota para que envíes un mensaje y veas cómo fue |

<a id="ends"></a>

## Qué termina una tarea

| Haces | Qué pasa con las tareas |
|---|---|
| **Stop** en la respuesta en curso | La respuesta termina. En Copilot, las tareas que inició normalmente siguen corriendo, cada una con su propio **Stop**; si la runtime no puede interrumpir solo la respuesta, Stop también cancela los agentes en segundo plano. En Claude y DeepSeek el relay interrumpe la respuesta y el proceso del agente sigue con sus tareas; solo cuando la interrupción falla termina el relay el proceso, y con él las tareas |
| **Stop** en una fila | Esa tarea termina |
| [Archivar o eliminar](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive) la conversación | Se rechaza mientras corren tareas, con un aviso. Detén primero las tareas en el panel, o usa **Kill session** para una tarea sin botón **Stop** |
| **Kill session** | Detiene el worker de la sesión y, con él, todas sus tareas. El panel se vacía. El siguiente mensaje vuelve a arrancar el agente |
| El tiempo límite | Consulta [más arriba](#timeout) |
| Un reinicio del relay | Nada, mientras el worker siga en marcha. Consulta [más abajo](#restart) |

<a id="restart"></a>

### Tras un reinicio del relay <kbd>Nuevo en 0.9.11</kbd>

Un worker que sigue en marcha durante un reinicio del relay conserva sus
tareas, y el relay se las vuelve a pedir en el siguiente latido del worker.
Vuelven al panel con su hora de inicio original, así que la sesión sigue
constando como en marcha: **Suspend host** (Suspender el host) las espera, y a una sesión que
vigila no se le comunica `all_idle`. Una tarea que terminó mientras el relay
no estaba sigue informando de su final.

Una sesión cuyo worker se arrancó antes de la actualización a 0.9.11 todavía
no puede responder a esa pregunta. Muestra una fila, *background work, details not reported
since the relay restarted (Kill session in its ︙ menu ends it)*, hasta que
informa de un cambio. Durante los primeros 45 segundos tras arrancar el relay,
una suspensión también espera a las sesiones que todavía no han informado.

<kbd>Nuevo en 0.9.12</kbd> Las consolas de las tareas que vuelven se abren de nuevo, con
todo el registro, y la indicación de silencio vuelve a aparecer en cuanto el
relay ha mirado la salida.

<kbd>Nuevo en 0.9.13</kbd> El relay guarda las filas de consola en su base de datos, así
que las consolas también sobreviven al reinicio:

- Las [filas terminadas](#finished) vuelven con su ✓ o ✘ durante el resto de
  su hora.
- La consola de un comando en ejecución lee su salida en el acto, antes de que
  su worker haya informado. Hasta que el worker dice que el comando sigue
  corriendo, la consola indica que espera a su worker y no tiene **Stop**.
- Un comando cuyo worker no volvió (cayó con el relay, por ejemplo en un
  reinicio de la máquina) se marca como terminado al cabo de un minuto y
  medio aproximadamente, nunca como de nuevo en ejecución. El relay no puede
  saber cómo terminó, así que su fila muestra un `?` neutro en lugar de ✓ o ✘, con el título *ended, result unknown* (terminado, resultado desconocido). Su salida
  sigue legible durante el resto de la hora.

Los comandos que corrieron antes de la actualización a 0.9.13 no tienen fila
guardada; vuelven cuando su worker informa, como arriba.

Con el servicio de Linux, un reinicio detiene los workers, y con ellos sus
tareas; consulta [Qué conserva un reinicio](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#survives).

<a id="agents"></a>

## Cómo lo ven otros agentes

[`list_sessions` y `read_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#list-sessions)
dan a cada sesión un `state`: `running_turn`, `background_only` (el agente ha
respondido, sigue corriendo trabajo en segundo plano) o `idle`. También listan
sus `tasks`, los agentes en segundo plano y las tareas de shell, con cuándo
empezó cada una, cuándo hizo algo por última vez, cómo terminó y el código de
salida cuando se conoce. Por eso, una sesión con solo tareas en segundo plano
no consta como inactiva.
<kbd>Nuevo en 0.9.12</kbd> En Copilot, una tarea terminada informa de
`completed`, `failed` o `stopped`, una shell de su código de salida, y un
subagent de su resultado (o su error) como resumen; antes, esas tareas
terminaban como `unknown`.

Un agente que [vigila la sesión](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29)
puede despertarse con los
[eventos](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#events) `task_finished` y
`task_failed`, cada uno con la descripción, el resultado y el resumen de la
tarea. Una tarea que se detuvo, o que salió con un código distinto de cero,
cuenta como fallida. También puede pedir `task_started`. <kbd>Nuevo en 0.9.13</kbd> De
forma predeterminada, un agente que vigila se entera de un subagent que
terminó y de cada tarea que falló, pero no de un comando de shell o un
monitor que terminó bien; para recibirlos indica `task_finished`.

<kbd>Nuevo en 0.9.12</kbd> `read_session` también da a cada tarea su `taskId`, si tiene
salida que leer y, para un comando, su tiempo en silencio y sus recuentos de
tests. <kbd>Nuevo en 0.9.13</kbd> También da la línea de comandos de una tarea de shell,
cuando el proveedor la informa. La descripción, el resumen, la última llamada
a herramienta y la línea de comandos de una tarea tienen las credenciales
ocultas, como en la consola.
[`read_task_output`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#read-task-output)
lee luego el final de esa salida, limpiado como el de la consola.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | Panel de tareas y **Stop** por tarea | Consola <kbd>Nuevo en 0.9.12</kbd> |
|---|---|---|
| Claude | Sí: comandos de shell, subagents, monitores y flujos de trabajo de Ultracode | El archivo que escribe la CLI de Claude para el comando. Hasta que se conoce ese archivo, los últimos 8 KB, leídos de nuevo cada 3 segundos |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude, sin flujos de trabajo de Ultracode: DeepSeek no tiene el effort Ultracode | Como Claude |
| GitHub Copilot y OpenAI | Sí: agentes en segundo plano y shells. Algunas shells no tienen **Stop** | El registro propio de una shell desacoplada. Para otra shell, la salida reciente tal como la informa la runtime, copiada a medida que cambia; la cabecera dice *output mirrored from the runtime's recent window*. Una shell sin **Stop** no tiene salida que mostrar |
| Claude Cloud | Sin panel. El turn sigue abierto durante **Background task timeout** mientras corre el trabajo, y el resultado llega como respuesta de continuación | |
| Cursor | Sin panel | |
| Grok | <kbd>Nuevo en 0.9.12</kbd> Sí: cada terminal que abre el agente y que corre más de dos segundos, como una fila **Bash** con **Stop**. Sale del panel cuando el agente termina con el terminal o el comando sale | La salida del terminal, conservada desde su primer byte, hasta 50 MB |
| OpenAI Image | No se aplica | |

El árbol de Ultracode y la tarjeta **Finished background task** (Tarea en segundo plano terminada) solo existen en
Claude. La tabla completa de capacidades está en
[Los proveedores de un vistazo](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#matrix).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/background-tasks/">oar.sh/es/docs/conversation/background-tasks/</a>. Los cambios hechos aquí se sobrescriben.</sub>
