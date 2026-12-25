<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/relay_tool) · [Deutsch](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/relay_tool-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Con `relay_tool` un agente trabaja con [*otras sesiones*](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29): las lista y las lee,
le envía un prompt a una, inicia una nueva, espera la respuesta, responde a una
pregunta que hizo el otro agente, detiene o archiva una sesión, y puede pedir
que lo despierten cuando ocurre algo en las sesiones que vigila. <kbd>Nuevo en 0.9.39</kbd> También trabaja en las pestañas que compartes desde
tu propio Chrome ([`browser`](#browser)).

Llega a dos tipos de relay:

- **Este relay**, aquel en el que se ejecuta el propio agente. Un agente puede
  pasar partes de su tarea a otras sesiones de aquí. Desactivado hasta que lo
  activas. <kbd>Nuevo en 0.9.7</kbd>
- **Relays emparejados**, otros relays de OAR que has [emparejado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#pairing) con este, por
  ejemplo el relay de tu estación de trabajo y el de un servidor. Bloqueados en
  cada conversación hasta que mencionas el relay.

La herramienta es la misma para todos los proveedores que la tienen; consulta
[Por proveedor](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29#by-provider) para saber cuáles la
tienen y con qué nombre.

<a id="name"></a>

## El nombre <kbd>Nuevo en 0.9.18</kbd>

Hasta 0.9.17 la herramienta se llamaba `remote_relay`. Ahora aparece como
`relay_tool` en todos los proveedores (el agente de Claude ve
`mcp__relay__relay_tool`), con las mismas acciones y campos. Las líneas de
herramienta escritas con el nombre antiguo se siguen mostrando como esta
herramienta.

- **Sesiones que estaban en marcha cuando actualizaste.** El agente de una
  sesión recibe su lista de herramientas cuando arranca su worker, y los workers
  siguen ejecutándose durante el reinicio del relay. El agente de una sesión así
  sigue teniendo la herramienta como `remote_relay` hasta que su worker vuelve a
  arrancar, por ejemplo tras
  [**Kill session**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#kill) (Matar la sesión). Sus
  llamadas siguen funcionando: llegan al relay de la misma forma con cualquiera
  de los dos nombres. Donde el relay se ejecuta como servicio de Linux, los
  workers pueden detenerse con el relay y volver luego con el nombre nuevo.
- **El propio servidor MCP de OAR**, que usa Grok, sigue ejecutando una llamada
  a `remote_relay`, pero ya no la lista.
- **Tus propias instrucciones.** Si tus instrucciones, reglas de permisos o
  hooks nombran `remote_relay` o `mcp__relay__remote_relay`, cámbialos a
  `relay_tool` o `mcp__relay__relay_tool`: fuera del servidor MCP de OAR el
  nombre antiguo se rechaza.

<a id="what-you-see"></a>

## Lo que ves

- **Tarjetas de aprobación.** Una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals) te consulta antes de la primera sesión que un agente
  inicia en una conversación, antes de que vigile sesiones por primera vez, y antes de cada acción de escritura mientras la
  conversación está en el [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#agent-tools) *ask* o *plan*.
- **La llamada a herramienta en la respuesta.** La actividad del agente muestra
  cada llamada con un 🛰️, la acción, el relay y la sesión.
- **«via agent»** (vía agente). Una sesión que inició un agente lleva
  **via agent · "title"** en la [lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#row) y bajo su título, con el nombre de la conversación
  en la que se ejecuta el agente. <kbd>Nuevo en 0.9.11</kbd> Queda en un [grupo de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) bajo esa
  conversación, <kbd>Nuevo en 0.9.16</kbd> o en el grupo que el agente nombró.
- **«↗ from …»** (de …). Un prompt que envió un agente lleva, en el lado que lo
  recibe, una insignia con el relay, la sesión y el modelo que lo enviaron.
- **Vigilancia.** Una conversación que vigila a otras muestra **watching N
  sessions** (vigila N sesiones) en su cabecera; el [chip](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#chip) lista sus suscripciones, cada una con un
  botón **Unsubscribe** (Cancelar la suscripción). Una sesión vigilada muestra una [insignia **watched**](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#badge) (vigilado).

<a id="setup"></a>

## Activarlo

<kbd>Nuevo en 0.9.44</kbd> `relay_tool` está en cada sesión, con cada proveedor excepto Claude Cloud (su sandbox no lo tiene, como antes),
y el relay juzga cada llamada. Lo que el agente puede alcanzar con ella depende de
esto:

| Para que los agentes trabajen en | Haz esto |
|---|---|
| este relay | Activa **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay** (Ajustes → Relays → Sesiones de agentes → Los agentes pueden iniciar y usar sesiones en este relay). Desactivado de forma predeterminada. |
| otro relay | [Empareja el relay](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#pairing) en **Settings → Relays** y luego [menciónalo](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#unlock) en la conversación (`@name`). |
| <kbd>Nuevo en 0.9.39</kbd> tu propio Chrome | Activa **Settings → Browser link → Agents may use linked browsers** (Ajustes → Vínculo con el navegador → Los agentes pueden usar los navegadores vinculados) y vincula un navegador. `relay_tool` lo alcanza entonces aunque no haya ningún relay emparejado y las sesiones de agente estén desactivadas. Consulta [Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29). |

Sin nada emparejado y con las sesiones de agente desactivadas,
[`list_relays`](#list-relays) lo dice.

Antes de 0.9.44, la CLI de una sesión preguntaba al relay al arrancar si debía
listar la herramienta, y solo la listaba cuando se cumplía una de las filas de
arriba. Una conversación que ya estaba en marcha cuando la activabas solo la
tenía cuando su agente volvía a arrancar, y una CLI que arrancaba mientras el
relay se reiniciaba o estaba ocupado se quedaba sin ella hasta que se
reiniciaba la CLI.

<a id="relay"></a>

## Nombrar un relay

Todas las acciones salvo `list_relays` trabajan sobre un relay, nombrado en
`relay`:

- `"this"`, o el nombre propio de este relay, es el relay en el que se ejecuta
  el agente. No necesita mención.
- Un relay emparejado se nombra por su nombre de relay o por su host, tal como
  lo muestra `list_relays`.

En las cuatro acciones de suscripción, <kbd>Nuevo en 0.9.16</kbd> las tres acciones de
programación y las tres acciones de preguntas, `relay` se puede omitir y
significa `"this"`. Las programaciones solo funcionan en este relay.

<a id="locked"></a>

### Bloqueado y desbloqueado

Un [relay emparejado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#unlock) queda **bloqueado** en una conversación hasta que ocurre una de estas cosas:

- Lo mencionas en uno de tus mensajes: escribe `@` y elígelo, o escribe su
  nombre o su nombre de host. Un relay cuyo nombre es una dirección IP o
  `localhost` solo cuenta con una `@` delante.
- Un agente de ese relay escribe en la conversación. El relay queda entonces
  abierto para que el agente de aquí pueda responder.

Una vez desbloqueado, queda abierto durante el resto de la conversación. Un relay
bloqueado rechaza todas las acciones salvo `list_relays`; al agente se le indica
que te pida que menciones el relay.

<a id="permissions"></a>

## Permisos y aprobaciones

<a id="agents-may"></a>

### Lo que permite un relay emparejado

Cada relay emparejado tiene un nivel [**Agents may**](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#agents-may) (Los agentes pueden) en **Settings → Relays**. Los
emparejamientos nuevos empiezan en **Full** (Acceso total).

| Nivel | Acciones |
|---|---|
| **Read only** (Solo lectura, `read`) | `relay_info`, `usage`, `list_sessions`, `read_session`, `read_task_output`, `wait`, `subscribe`, `unsubscribe`, `list_subscriptions`, `transfer_subscriptions` |
| **Read and prompt** (Leer y enviar prompts, `prompt`) | lo anterior, y `send` |
| **Full** (`full`) | lo anterior, y `create_session`, <kbd>Nuevo en 0.9.16</kbd> `update_session`, `stop`, `archive`, <kbd>Nuevo en 0.9.39</kbd> `browser`; también `answer_question`, pero <kbd>Nuevo en 0.9.27</kbd> se rechaza para cualquier pregunta ([más abajo](#answer-question)) |

`list_relays` no necesita nivel. Este propio relay cuenta siempre como **Full**.

Al otro lado, [**Accept prompts from other relays' agents**](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#inbound) (Aceptar prompts de agentes de otros relays; **Settings →
Relays** en el relay emparejado) desactiva todo lo que los agentes de otro relay
podrían cambiar o vigilar allí: enviar prompts, iniciar, responder, detener y
archivar sesiones, y suscribirse a ellas. Listar y leer sesiones, leer la salida
de tareas, esperar, `relay_info` y `usage` siguen funcionando.

<a id="approvals"></a>

### Cuándo se te pregunta

| Situación | Qué ocurre |
|---|---|
| La conversación está en el [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#agent-tools) *ask* o *plan* y el agente llama a una acción de escritura (`send`, `create_session`, `update_session`, `answer_question`, `stop`, `archive`) | Una tarjeta de pregunta te pregunta cada vez. |
| <kbd>Nuevo en 0.9.16</kbd> Primer `update_session` de una conversación sobre una sesión de un relay que esta conversación no inició (tuya, de otro agente o la que inició al agente) | Una tarjeta nombra la sesión y lo que cambiaría. **Allow** (Permitir) cubre los cambios posteriores de esa conversación en sesiones así de ese relay. **Deny** (Denegar) rechaza la llamada. Consulta [`update_session`](#update-session). |
| Primer `create_session` en este relay dentro de una conversación | Una [tarjeta de aprobación](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#approval) muestra el proveedor, la carpeta o el repositorio, <kbd>Nuevo en 0.9.16</kbd> el grupo que nombra y el prompt. **Allow** cubre todas las sesiones que el agente de esa conversación inicie después, también tras un reinicio del relay. **Deny** rechaza esa única llamada. |
| <kbd>Nuevo en 0.9.34</kbd> `create_session` o `update_session` nombra un grupo de sesiones que aún no existe, mientras **Create session groups** (Crear grupos de sesiones) está en **Ask** (Preguntar) y la conversación no tiene un **Allow for this session** (Permitir en esta sesión) para ello | Una tarjeta en el turn del agente: **Allow once** (Permitir una vez), **Allow for this session**, **Always allow** (Permitir siempre) o **No**. Consulta [Crear un grupo](#create-group-new). |
| Primer `subscribe` de una conversación en un relay, y cada `subscribe` a `all` | Una [tarjeta de aprobación](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#approval) nombra las sesiones y el relay. |
| `transfer_subscriptions` | Pregunta siempre. |
| El agente ha enviado 30 prompts a otros agentes sin un mensaje tuyo: la [protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard) | El siguiente pregunta antes, en cualquier modo. **Allow** reinicia la cuenta. <kbd>Nuevo en 0.9.28</kbd> **Allow for this session** (Permitir en esta sesión) además deja de preguntar en esa conversación hasta que lo revoques en **Settings → Relays**; el número es el ajuste **Loop guard** (Protección contra bucles) de allí, y con 0 no pregunta nunca. <kbd>Nuevo en 0.9.16</kbd> Solo un mensaje que escribiste tú reinicia la cuenta; los eventos del relay, el seguimiento del límite de uso y la nota tras un reinicio no. Las programaciones en otras sesiones también cuentan ([Programaciones](#schedules)). <kbd>Nuevo en 0.9.28</kbd> Un `send` a la sesión cuyo agente inició al que llama no se cuenta mientras el turn del que llama contenga solo prompts de esa sesión y tus propios mensajes. |
| <kbd>Nuevo en 0.9.16</kbd> `schedule` para otra sesión en el modo *ask* o *plan* | Una tarjeta de pregunta nombra la hora y el prompt. Una programación para la propia conversación del agente no pregunta nada. |

<kbd>Nuevo en 0.9.20</kbd> El agente de una conversación de [solo plan](#plan-only) cuenta
como en *plan* para estas reglas, también durante el único turn en *agent*
después de **Approve plan** (Aprobar el plan). Su `create_session` también
usa *plan* de forma predeterminada. Una tarjeta para un `send` muestra un modo
solo cuando el agente nombró uno.

<a id="local-rules"></a>

### Reglas para las sesiones de este relay

- **Como mucho 4 trabajando.** De las sesiones que inició el agente de una
  conversación, 4 pueden tener un [turn en cola o en curso](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#queue) a la vez. Una quinta se rechaza hasta
  que una haya terminado.
- **Un solo nivel.** Una sesión que creó un agente no puede crear sesiones ella
  misma, <kbd>Nuevo en 0.9.16</kbd> salvo que hayas activado para ella [**Agents in this conversation
  may start sessions**](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#may-create) (Los agentes de esta conversación pueden iniciar sesiones). `list_sessions` y `read_session` muestran entonces
  `"mayCreateSessions": true`. Ningún agente puede cambiar ese interruptor.
- **No sobre sí mismo.** Un agente no puede hacer `send`, `wait`, `stop` ni
  `archive` sobre la conversación en la que se ejecuta, ni responder a su propia
  pregunta, <kbd>Nuevo en 0.9.16</kbd> ni cambiar sus ajustes.
- **Tus cuentas.** Las sesiones que inicia un agente usan las cuentas de
  proveedor de este relay y cuentan para su [consumo](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29).
- El relay nunca archiva estas sesiones por sí solo. Se quedan en tu lista hasta
  que las archivas o eliminas, o el agente archiva una.

<a id="across-relays"></a>

### Entre relays

- Un prompt que ya ha cruzado dos relays no se pasa a un tercero salvo que
  hayas desbloqueado ese relay tú mismo. Leer y esperar nunca están limitados
  por esto.
- <kbd>Nuevo en 0.9.26</kbd> Una sesión que inició un agente de un relay emparejado
  siempre puede usar `send` con la sesión que la inició, también cuando su
  turn atiende además prompts de sesiones de su propio relay. Otra sesión de
  ese relay, un tercer relay y `create_session` siguen sujetos al límite.
- El prompt que recibe el otro agente empieza con una línea que dice que otro
  agente le está hablando:
  `[Remote prompt from an agent on relay "…" · session "…" · model · acting for the user]`.
- Los turns iniciados así no envían ninguna [notificación](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events) «reply ready» en el otro
  relay. Las tarjetas de pregunta siguen notificando.
- Las [direcciones](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#addresses) remotas tienen que usar `https://`. `http://` sin cifrar solo se acepta
  para loopback y rangos de red privada.

<a id="actions"></a>

## Acciones

Cada llamada nombra una `action`. La tabla muestra lo que necesita cada una; el
nivel es el ajuste **Agents may** más bajo que la permite en un relay emparejado.

| Acción | Qué hace | Necesita | Nivel |
|---|---|---|---|
| [`list_relays`](#list-relays) | los relays y si cada uno está desbloqueado | | ninguno |
| [`relay_info`](#relay-info) | proveedores, modelos y carpetas de un relay, como resumen o completos | `relay` | read |
| [`usage`](#usage) | lo que le queda al plan de cada proveedor | `relay` | read |
| [`list_sessions`](#list-sessions) | encontrar sesiones | `relay` | read |
| [`read_session`](#read-session) | leer los mensajes recientes de una sesión | `relay`, `session` | read |
| [`read_task_output`](#read-task-output) | leer el final de la salida de un comando en segundo plano | `relay`, `session`, `task_id` | read |
| [`read_worker_log`](#read-worker-log) | <kbd>Nuevo en 0.9.30</kbd> leer el final del registro del worker de la propia sesión que llama | `relay` `"this"` | solo este relay |
| [`send`](#send) | enviar un prompt a una sesión existente | `relay`, `session`, `text` | prompt |
| [`create_session`](#create-session) | iniciar una sesión con un primer prompt | `relay`, `text` | full |
| [`update_session`](#update-session) | <kbd>Nuevo en 0.9.16</kbd> cambiar los ajustes de una sesión para sus próximos turns | `relay`, `session`, un ajuste | full |
| [`wait`](#wait) | seguir esperando una respuesta | `relay`, `session`, `message_id` | read |
| [`answer_question`](#answer-question) | responder a una pregunta que hizo el otro agente | `relay`, `question_id`, `answer` o `choices` | full |
| [`stop`](#stop) | detener el turn en curso | `relay`, `session` | full |
| [`archive`](#archive) | archivar una sesión | `relay`, `session` | full |
| [`subscribe`](#subscribe) | que te despierten los eventos de unas sesiones | `sessions` | read |
| [`unsubscribe`](#unsubscribe) | terminar una suscripción | `subscription_id` | read |
| [`list_subscriptions`](#list-subscriptions) | mostrar las suscripciones | | read |
| [`transfer_subscriptions`](#transfer-subscriptions) | asumir las suscripciones de otra conversación | `from` | read |
| [`schedule`](#schedule) | <kbd>Nuevo en 0.9.16</kbd> hacer que este relay ponga en cola un prompt más tarde, una vez o de forma repetida | `text`, `at` o `every_minutes` | solo este relay |
| [`list_schedules`](#list-schedules) | <kbd>Nuevo en 0.9.16</kbd> mostrar las programaciones de una conversación | | solo este relay |
| [`unschedule`](#unschedule) | <kbd>Nuevo en 0.9.16</kbd> terminar una programación | `schedule_id` | solo este relay |
| [`ask`](#ask) | <kbd>Nuevo en 0.9.16</kbd> hacerte una pregunta sin esperar la respuesta | `question` | ninguno para su propia sesión; prompt para otra |
| [`list_questions`](#list-questions) | <kbd>Nuevo en 0.9.16</kbd> mostrar las preguntas de la conversación | | read |
| [`withdraw`](#withdraw) | <kbd>Nuevo en 0.9.16</kbd> retirar una pregunta | `question_id` | read |
| [`list_projects`](#projects) | <kbd>Nuevo en 0.9.35</kbd> listar los proyectos | | read |
| [`read_project`](#projects) | <kbd>Nuevo en 0.9.35</kbd> leer los hitos, tramos, enlaces e historial reciente de un proyecto | `project` | read |
| [`next_slice`](#projects) | <kbd>Nuevo en 0.9.35</kbd> nombrar el primer tramo listo cuyas dependencias están verificadas | `project` | read |
| [`update_slice`](#projects) | <kbd>Nuevo en 0.9.35</kbd> mover un tramo, cambiar sus notas o añadir un enlace | `project`, `slice` | prompt |
| [`update_project`](#projects) | <kbd>Nuevo en 0.9.35</kbd> crear un proyecto, cambiarlo, planificar sus hitos y tramos, cerrar un hito | `project` | full |
| [`browser`](#browser) | <kbd>Nuevo en 0.9.39</kbd> trabajar en una pestaña que compartiste desde tu propio Chrome | `relay`, `op` | full |
| [`list_pipelines`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> listar las pipelines, cada una con su línea `use` | | read |
| [`read_pipeline`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> leer una pipeline: su texto, problemas, revisiones, interruptores y llamadas | `pipeline` | read |
| [`update_pipeline`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> crear, cambiar, activar, eliminar o revertir una pipeline | `pipeline`, `version` (no con `create`) | full |
| [`run_pipeline`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> iniciar una ejecución, y esperarla con `wait_seconds` | `pipeline` | prompt |
| [`read_run`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> leer una ejecución y sus pasos, o listar las ejecuciones de una pipeline | `run` o `pipeline` | read |
| [`control_run`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> pausar, reanudar, cancelar, detener o reintentar una ejecución, devolver trabajo y fijar los interruptores de una pipeline | `run` y `control`, o `pipeline` y `controls` | prompt |
| [`step_result`](#pipelines) | <kbd>Nuevo en 0.9.45</kbd> entregar el resultado del propio paso de pipeline de la sesión; solo puede hacerlo la sesión de ese paso | `run`, `step` | read |

<kbd>Nuevo en 0.9.45</kbd> Para proyectos y pipelines, el relay que los guarda también
comprueba el nivel: limita las llamadas de un relay emparejado a su propio
nivel de **Agents may** para ese relay, permita lo que permita el relay que
llama, según los niveles de esta tabla; el resultado de una comprobación de
commit necesita *prompt*, y mudar un proyecto, liberar reservas y adjuntar un
grupo no necesitan ninguno. Por debajo del nivel, la respuesta es
`REMOTE_RELAY_FORBIDDEN`, que nombra el permiso y el nivel necesario, y no se
lee ni se cambia nada; el agente que llama lo ve como prohibido por ese
relay. Un emparejamiento guardado sin permiso conserva *full*; uno
desconocido cuenta como *read*.

Un resultado es JSON, <kbd>Nuevo en 0.9.32</kbd> sin sangría. Una llamada que funcionó tiene `"ok": true`, el `relay`
sobre el que trabajó y un `summary` de una línea; una llamada que falló tiene
`"ok": false`, un `code` y un texto en `error` ([Errores](#errors)). Los
ejemplos de abajo muestran los campos principales, con nombres e ids
inventados.

<kbd>Nuevo en 0.9.16</kbd> Un argumento que una acción no admite nunca se descarta sin
avisar. `create_session` y `update_session` rechazan la llamada con
`REMOTE_RELAY_INVALID_INPUT`, nombran sus propios argumentos y no cambian nada:
`create_session does not take: session. Its arguments: relay, text, provider, model, cwd, repo, branch, mode, effort, title, group, wait_seconds, planOnly. Nothing was created.`
Todas las demás acciones se ejecutan igualmente y listan en `ignored`, en su
resultado, los argumentos que no admitieron, hasta 20. Un valor vacío (`null`,
`""`, `false` o una lista vacía) cuenta como ningún argumento, porque algunos
proveedores envían todos los campos.

<a id="finding"></a>

### Encontrar relays y sesiones

<a id="list-relays"></a>

#### `list_relays`

Lista los relays emparejados con `name`, `url`, `online`, `version`,
`permission` y `unlocked`. Cuando las sesiones de agentes están activadas, este
relay va primero, marcado con `"self": true`. También devuelve el límite de
espera de este relay. Es la única acción que funciona sin mención y sin `relay`.
<kbd>Nuevo en 0.9.44</kbd> En un relay sin nada emparejado y con las sesiones de agente
desactivadas, lo dice.
<kbd>Nuevo en 0.9.46</kbd> `list_relays` y `relay_info` muestran también `storageHold`
para un relay: `null`, o la [pausa](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#storage-hold) con
su causa, el espacio libre y desde cuándo.

```json
{ "action": "list_relays" }
```

```json
{
  "ok": true,
  "summary": "list_relays: 2 relays, 1 unlocked",
  "self": { "name": "desk" },
  "relays": [
    { "name": "desk", "self": true, "online": true, "version": "0.9.19", "permission": "full", "unlocked": true },
    { "name": "build-box", "url": "https://build-box.example.com", "online": true, "version": "0.9.19", "permission": "full", "unlocked": false }
  ],
  "limits": { "maxWaitSeconds": 600, "maxActiveSessions": 4 }
}
```

<a id="relay-info"></a>

#### `relay_info`

Lo que ofrece un relay, para que el agente pueda elegir proveedor, modelo y
carpeta para una sesión nueva: su nombre, versión y plataforma, si acepta
prompts de agentes, cada proveedor con sus modelos y
sus valores de reasoning effort, las carpetas de trabajo predeterminada y
recientes, y los [modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#modes).
<kbd>Nuevo en 0.9.30</kbd> Un relay en el que Copilot está [desactivado](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch)
lista Copilot (`github`) como no configurado. Visto desde un relay que sigue en
0.9.29 aparece como configurado, pero un `create_session` para él se rechaza
allí igualmente, y no se crea nada.
<kbd>Nuevo en 0.9.46</kbd> Lista `toolKeys`, las claves que pueden nombrar las
[`tools`](#session-tools) de una sesión.

```json
{ "action": "relay_info", "relay": "build-box" }
```

<kbd>Nuevo en 0.9.32</kbd> Sin más argumentos responde con un resumen: por proveedor,
`modelCount` y los `efforts` que admiten sus modelos, pero sin lista de modelos
(<kbd>Nuevo en 0.9.43</kbd> y sin `defaultModel`: ningún proveedor tiene uno; antes de
0.9.43 el resumen lo nombraba, con los efforts que admitía ese modelo); los 15 grupos de sesiones con la
actividad más reciente, con `moreGroups` contando el resto; ocho carpetas
recientes; y un `hint` sobre cómo obtener más. `provider` lista los modelos de
ese proveedor y los valores de reasoning effort que admite cada uno, y `verbose: true` devuelve
todas las listas completas, como antes de 0.9.32. Un proveedor desconocido se
rechaza con la lista de nombres. La respuesta la construye el relay en el que
corre el agente, así que es la misma frente a un relay emparejado con 0.9.31.

```json
{ "action": "relay_info", "relay": "build-box", "provider": "claude" }
```

<kbd>Nuevo en 0.9.16</kbd> También lista en `groups` los [grupos de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) del relay, los que puede nombrar un
[`create_session`](#create-session) allí: cada uno con `id`, `name` (lo que muestra la barra lateral; el
título de la sesión de cabecera en un grupo sin nombre) y `memberCount`, primero
el grupo con la actividad más reciente. Solo se listan los grupos con al menos
una sesión no eliminada, como mucho 50; `groupsTotal` dice cuántos hay cuando
hay más. <kbd>Nuevo en 0.9.32</kbd> El resumen lista 15; `verbose: true` los lista todos.
No incluye los ids ni los títulos de los miembros. Cuando no se pueden
leer los grupos del relay, por ejemplo porque ejecuta un OAR más antiguo,
`groups` es `null` y `groupsNote` dice por qué y que `create_session` no puede
admitir `group` allí.

```json
"groups": [
  { "id": "grp_…", "name": "Release 2.4", "memberCount": 3 },
  { "id": "grp_…", "name": "Review: server/", "memberCount": 2 }
]
```

<kbd>Nuevo en 0.9.25</kbd> Para los [chats de imágenes](#images) también dice si el relay
acepta imágenes en un prompt (`imageInputs`), y lista en `imagePresets` los
ajustes predefinidos que puede nombrar un prompt: los cinco integrados y los
propios del dueño.

<a id="usage"></a>

#### `usage` <kbd>Nuevo en 0.9.10</kbd>

Lo que le queda al plan de cada proveedor en un relay, como en [Check Usage (Ver consumo)](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29), para que un agente pueda comprobarlo antes de
empezar un trabajo que cuesta: por proveedor, un estado y sus medidores (usado,
asignación, restante, utilización, hora de reinicio), y si un [límite de uso de
Claude ha pausado los turns](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) allí. Los proveedores que no están configurados o no se siguen
lo indican.
<kbd>Nuevo en 0.9.30</kbd> Mientras Copilot está [desactivado](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch)
en el relay, la respuesta no tiene ninguna entrada de Copilot.
<kbd>Nuevo en 0.9.25</kbd> `openaiImages` da el gasto en imágenes de OpenAI del relay hoy, su
[límite diario](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap) y lo que queda, por ejemplo
`today USD 1.20 of the daily cap of USD 5.00 (24 %), USD 3.80 left`.
Nunca se incluyen nombres de cuenta, direcciones ni tokens.

```json
{ "action": "usage", "relay": "this" }
```

<a id="list-sessions"></a>

#### `list_sessions`

Lista sesiones con `id`, `title`, `provider`, `model`, `state`, `cwd`, la hora
de la última actividad y un recuento de mensajes. `state` es `running_turn`,
`background_only` (el agente ha respondido y sigue en marcha [trabajo en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29)) o
`idle`; `tasks` lista los agentes en segundo plano y las tareas de shell.

<kbd>Nuevo en 0.9.11</kbd> Una sesión de un [grupo de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) también tiene `group`: su `id`, su `name`
y el `role` de la sesión en él, `head` o `member`. <kbd>Nuevo en 0.9.16</kbd>
`create_session` puede poner la sesión que crea en un grupo existente, y
[`update_session`](#update-session) puede mover una sesión a un grupo o sacarla
de él. <kbd>Nuevo en 0.9.34</kbd> Ambos crean un grupo nuevo solo con tu
[permiso](#create-group-new). Renombrar, disolver y reorganizar grupos sigue siendo cosa tuya.

<kbd>Nuevo en 0.9.20</kbd> Una sesión de [solo plan](#plan-only) tiene `"planOnly": true`,
aquí y en `read_session`.

<kbd>Nuevo en 0.9.21</kbd> Una sesión que tiene un proceso worker tiene `worker`, aquí y en
`read_session`: su `kind`, el `buildId` con el que arrancó y `stale`, `true`
mientras ejecuta código distinto del de ese relay. El relay sustituye un worker
así en cuanto la sesión está inactiva; consulta [Los workers tras una
actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle). Un relay
emparejado anterior a 0.9.21 da `buildId` como `null` y nunca `stale`. <kbd>Nuevo en 0.9.48</kbd> Mientras
un worker desfasado espera, `worker.hold` dice a qué: `turn`, `question`,
`compaction`, `background`, `settle` (los pocos segundos tras un turn) o
`quiet`.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `scope` | `active` \| `recent` \| `all` | `recent` | `active`: trabajando ahora. `recent`: las más recientes primero. `all`: recorrer todo por páginas. |
| `query` | texto | | solo las sesiones cuyo título contiene esto |
| `limit` | 1–100 | 20 | tamaño de página. <kbd>Nuevo en 0.9.43</kbd> Con `scope` `all`, una página llega hasta el final del grupo en el que está su última sesión, aunque pase de `limit`, para que no se salte ninguna sesión de un grupo grande |
| `cursor` | texto | | el `nextCursor` de la página anterior |

```json
{ "action": "list_sessions", "relay": "build-box", "scope": "active" }
```

<a id="read-session"></a>

#### `read_session`

Lee los mensajes más recientes de una sesión, junto con lo que está pasando
allí: su `state`, una respuesta que aún se está escribiendo (`inFlight`), y
cualquier `pendingQuestions` que espere respuesta (<kbd>Nuevo en 0.9.16</kbd> cada una con
`kind`: `ask` para una [pregunta que no bloquea](#asks), `ask_user` para una tarjeta en la que espera la sesión). <kbd>Nuevo en 0.9.11</kbd> Para una sesión de un grupo, `group`
añade los demás miembros, hasta 50, cada uno con `id`, `title`, `role`, `state` y
`archived` cuando está archivado.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `session` | id | obligatorio | de `list_sessions` o `create_session` |
| `last` | 1–50 | 10 | cuántos mensajes recientes |
| `before` | texto | | el `olderCursor` de la lectura anterior, para retroceder por páginas |
| `include_activity` | true \| false | false | incluir las líneas de actividad de herramientas de cada respuesta |
| `max_chars` | 500–50000 | 12000 | presupuesto de texto para todo el resultado; los mensajes largos se recortan y se marcan con `truncated` |

```json
{ "action": "read_session", "relay": "build-box", "session": "3f9c…", "last": 5 }
```

<kbd>Nuevo en 0.9.12</kbd> Cada una de las `tasks` de la sesión tiene también su `taskId`,
`output` (si hay salida que leer con [`read_task_output`](#read-task-output))
y, para un comando cuya salida está en un archivo, `health`:
`minutesSinceOutput`, `quiet` y `quietAfterMinutes` (el [ajuste de tarea
silenciosa](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#quiet) del relay) mientras se
ejecuta, y los `counts` de la ejecución de tests cuando los hay.

<a id="read-task-output"></a>

#### `read_task_output` <kbd>Nuevo en 0.9.12</kbd>

Lee el final de la salida de un comando de shell o de un monitor en segundo
plano, la misma salida que muestra la [consola de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#console):
mientras la tarea se ejecuta y durante una hora después de que termine. Un
agente puede comprobar si una compilación en otro relay sigue ocupada, se ha
quedado en silencio o tiene tests fallidos, sin preguntar al agente que la
inició.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `session` | id | obligatorio | la sesión que ejecuta la tarea |
| `task_id` | id | obligatorio | el `taskId` de las `tasks` de `read_session` |
| `lines` | 1–500 | 200 | cuántas de las últimas líneas |

El resultado tiene `task` (descripción, tipo, inicio, `status` y `exitCode`),
`tail` (las líneas, como texto sin formato y sin colores, con una línea repetida
marcada como `[×N]`), `truncated` cuando hay más antes de ellas, `stall`
(minutos desde la última salida, y `quiet` según el ajuste del relay) mientras
la tarea se ejecuta, y `counts` con el runner y sus tests superados, fallidos y
omitidos cuando la salida es una [ejecución de tests](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#test-runs).
Las credenciales se ocultan como en la consola. Una `note` indica cuándo solo
existe el final de la salida, cuándo la salida ya no está, o cuándo se le ha
pedido al proceso del agente y hay que repetir la llamada en unos segundos.

```json
{ "action": "read_task_output", "relay": "build-box", "session": "3f9c…", "task_id": "b7k2…", "lines": 50 }
```

```json
{
  "ok": true,
  "summary": "read_task_output → build-box session 3f9c2a1e task b7k2m9q4: 50 lines, running, last output 14 min ago, 412 passed, 2 failed",
  "task": { "id": "b7k2…", "description": "npm test", "type": "local_bash", "status": "running", "exitCode": null },
  "stall": { "minutes": 14, "since": "2026-10-18T09:12:00.000Z", "quiet": true, "quietAfterMinutes": 10 },
  "counts": { "runner": "vitest", "passed": 412, "failed": 2, "skipped": 0, "final": false },
  "tail": ["…"],
  "truncated": true
}
```

Una tarea que no se está ejecutando y no terminó en la última hora responde
`REMOTE_RELAY_NOT_FOUND`; un relay anterior a 0.9.12 responde
`REMOTE_RELAY_UNSUPPORTED`.

<a id="read-worker-log"></a>

#### `read_worker_log` <kbd>Nuevo en 0.9.30</kbd>

Lee el final del registro del worker de la propia sesión que llama, en el
relay en el que se ejecuta: el registro que te muestra
[**📜 Worker log**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#worker-log), con las credenciales
ocultas. Un agente puede averiguar por qué su propio worker informó de un
error sin pedirte que abras el registro.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `relay` | `"this"` | obligatorio | solo el relay en el que se ejecuta la sesión |
| `lines` | 1–500 | 200 | cuántas de las últimas líneas |

El resultado tiene `tail` (las líneas, como texto sin formato y sin colores,
con una línea repetida marcada como `[×N]`), `truncated` cuando hay más antes
de ellas, y `log` con el proveedor, la sesión, la `path` del archivo, `size` y
`lastWriteAt`, y en `previous` el archivo anterior (`.1`) al que pasó el registro
previo cuando el worker se volvió a iniciar. Un worker que todavía no ha escrito nada
da un `tail` vacío, la carpeta de registros y una `note`.

No admite `session`: un registro del worker solo lo lee su propia
conversación, así que nombrar una se rechaza con `REMOTE_RELAY_INVALID_INPUT`,
y otro relay con `REMOTE_RELAY_UNSUPPORTED`. A una sesión de otro relay se le
puede pedir que lea y cite el suyo. No necesita ningún ajuste de **Agent
sessions**.

```json
{ "action": "read_worker_log", "relay": "this", "lines": 100 }
```

<a id="prompting"></a>

### Enviar prompts

<a id="send"></a>

#### `send`

Pone un prompt en la queue de una sesión existente y espera la respuesta.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `session` | id | obligatorio | |
| `text` | texto, hasta 100.000 caracteres | obligatorio | el prompt |
| `wait_seconds` | 0–3600 | 120 | cuánto esperar la respuesta; `0` vuelve enseguida. Consulta [Esperar](#waiting). |
| `if_busy` | `queue` \| `fail` | `queue` | `queue` añade el prompt detrás del turn en curso, o corrige el rumbo de ese turn donde el proveedor lo admite. `fail` lo rechaza cuando la sesión está ocupada. |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | el modo propio de la sesión | [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) para ese turn. <kbd>Nuevo en 0.9.20</kbd> Sin él, el modo de la sesión no se toca; antes, el turn corría en el modo de la sesión que llama. Se rechaza en una sesión de [solo plan](#plan-only) salvo que sea `plan` |
| `model` | texto | la sesión conserva el suyo | cambia la sesión a este [modelo](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29). <kbd>Nuevo en 0.9.13</kbd> Se comprueba primero: consulta [Qué modelos se aceptan](#models). <kbd>Nuevo en 0.9.43</kbd> Una sesión sin modelo propio toma el modelo que nombraron por última vez sus mensajes; si no hay ninguno, un envío a una sesión de Copilot se rechaza (409 `CONVERSATION_MODEL_REQUIRED`, «Choose a model in ⚙ and send again. Nothing was sent.») <kbd>Nuevo en 0.9.45</kbd> Una sesión de Claude, Claude API o DeepSeek sin modelo propio corre con su modelo fijado, si no con su preferencia de modelo guardada, y lo fija; si no tiene ninguno de los dos, el envío se rechaza con 409 `CONVERSATION_MODEL_REQUIRED` y los modelos de ese proveedor. Un `auto` guardado o fijado cuenta allí como ningún modelo |
| `effort` | texto | la sesión conserva el suyo | [reasoning effort](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#effort), por ejemplo `low`, `medium`, `high`; el otro relay decide si su modelo lo admite. Una sesión de DeepSeek usa `low`, `high` o `max` y asigna los demás nombres a esos, por ejemplo `medium` a `high` ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#reasoning-effort)) |
| `images` | hasta 4 rutas absolutas | ninguna | <kbd>Nuevo en 0.9.25</kbd> solo para una [sesión de imágenes](#images): archivos PNG, JPEG o WebP del relay de destino que el modelo edita o de los que parte, el primero como base |
| `image` | objeto | los valores predeterminados de la sesión | <kbd>Nuevo en 0.9.25</kbd> solo para una [sesión de imágenes](#images): `size`, `quality`, `count`, `output_format`, `background` y `preset` para ese turn |
| `provider` | `claude` \| `claude-api` | la sesión conserva su facturación | <kbd>Nuevo en 0.9.18</kbd> solo para una sesión de Claude: `claude` (la suscripción) o `claude-api` (la clave de API). Nombrar la otra facturación [cambia la sesión](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing) a partir de su próximo turn, junto con este mensaje. Consulta [Cambiar la facturación](#send-billing) |

```json
{ "action": "send", "relay": "build-box", "session": "3f9c…", "text": "Did last night's deploy go through? Answer in two lines." }
```

```json
{
  "ok": true,
  "relay": "build-box",
  "status": "done",
  "session": "3f9c…",
  "message_id": "b41e…",
  "reply": { "text": "Yes. The deploy finished at 02:14 and the health check is green.", "model": "…" }
}
```

<a id="send-billing"></a>

#### Cambiar la facturación de una sesión de Claude <kbd>Nuevo en 0.9.18</kbd>

`send` con `provider` pasa una sesión de Claude entre la suscripción y la clave
de Claude API y envía el mensaje, en una sola llamada: un cambio rechazado no
envía nada, y un mensaje rechazado no cambia nada. La otra facturación tiene que
estar configurada en el relay de destino. La tarjeta de aprobación, cuando se
pide una, dice `Switches billing to API key` o `Switches billing to subscription`.

- Un cambio que el relay de destino rechaza vuelve con
  `REMOTE_RELAY_PROVIDER_UNAVAILABLE` cuando Claude API o Claude no están
  configurados allí o se ha alcanzado el [límite mensual](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap),
  y con `REMOTE_RELAY_UNKNOWN_MODEL` cuando el modelo de la sesión no está en la
  lista del otro lado. `remoteCode` lleva el código propio del relay, por
  ejemplo `CLAUDE_API_CAP_REACHED`.
- Un relay anterior a 0.9.18 no puede cambiar: la llamada se rechaza con
  `REMOTE_RELAY_UNSUPPORTED` y no se envía nada.
- Sin `provider`, la sesión conserva su facturación. Un `send` a una sesión que
  usa la clave mientras se ha alcanzado el límite se rechaza y no se pone nada en
  cola: envía con `provider: "claude"` para pasarla a la suscripción, o pide al
  usuario que suba el límite.

<a id="create-session"></a>

#### `create_session`

Inicia una sesión nueva y le da su primer prompt. La sesión nueva no sabe nada
de la conversación desde la que se inició, así que el prompt tiene que
entenderse por sí solo.

Admite `text`, `wait_seconds`, `mode`, `model` y `effort` como `send`, y
además los parámetros de abajo. A diferencia de `send`, un `mode` omitido es
el modo de la sesión que llama.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `provider` | `github` \| `openai` \| `claude` \| `cursor` \| `grok` \| `claude-cloud` \| `deepseek` <kbd>Nuevo en 0.9.17</kbd> \| `claude-api` <kbd>Nuevo en 0.9.18</kbd> | el proveedor de quien llama | tiene que estar [activado](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#switching-on) en el relay de destino. <kbd>Nuevo en 0.9.19</kbd> La herramienta acepta cualquier id de proveedor; el relay en el que se ejecuta la sesión que llama lo comprueba con los proveedores que tiene ahora, tal como los lista [`relay_info`](#relay-info), y los nombra cuando rechaza uno. El proveedor tiene que seguir activado en el relay de destino. Por eso, una sesión iniciada con 0.9.19 o posterior puede usar los proveedores que añada una actualización posterior, sin reiniciarse. <kbd>Nuevo en 0.9.30</kbd> Donde Copilot está [desactivado](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch), un `create_session` que llega a él, nombrado o como proveedor de quien llama, se rechaza con `REMOTE_RELAY_PROVIDER_UNAVAILABLE`, `remoteCode` `COPILOT_NOT_ENABLED` y los proveedores que hay disponibles. No se elige ningún otro en lugar del agente, así que el agente nombra uno de esos |
| `model` | texto | el modelo de quien llama si el destino lo ofrece para ese proveedor, también en Claude Cloud y en las sesiones de imágenes | <kbd>Nuevo en 0.9.13</kbd> se comprueba primero: consulta [Qué modelos se aceptan](#models). <kbd>Nuevo en 0.9.43</kbd> Si el destino no ofrece el modelo de quien llama, un `create_session` sin `model` se rechaza con `REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode` `MODEL_REQUIRED` y los modelos disponibles: `Name a model: <the ids on offer>. No session was created.` No se elige ningún modelo predeterminado; antes de 0.9.43 lo sustituía el modelo predeterminado del destino |
| `cwd` | ruta | la carpeta predeterminada del destino | carpeta de trabajo. No con `claude-cloud`. |
| `repo` | `owner/repo` o una URL de GitHub | | solo con `claude-cloud`, y obligatorio allí: el repositorio que [clona](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#start) la sesión en la nube |
| `branch` | nombre de rama | la rama predeterminada del repositorio | solo con `claude-cloud` |
| `title` | texto | la primera línea del prompt | título de la sesión |
| `group` | un id de grupo (`grp_…`) o un nombre, hasta 200 caracteres | ver abajo | <kbd>Nuevo en 0.9.16</kbd> un [grupo de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) en el relay de destino en el que poner la sesión nueva; <kbd>Nuevo en 0.9.34</kbd> un nombre nuevo solo crea uno con tu permiso. Consulta [Ponerla en un grupo](#create-group) |
| `planOnly` | true \| false | false | <kbd>Nuevo en 0.9.20</kbd> inicia una sesión de [solo plan](#plan-only). Sin `mode` empieza en *plan*; otro modo se rechaza y no se crea nada |

Lo que el agente omite sigue a la sesión en la que trabaja, en la medida en que
el relay de destino lo ofrezca. <kbd>Nuevo en 0.9.25</kbd> `images` e `image` funcionan como en
`send` e inician una [sesión de imágenes](#images); antes de 0.9.25 un [chat de
OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image) no se podía iniciar así.

```json
{
  "action": "create_session",
  "relay": "this",
  "title": "Review: server/",
  "cwd": "/home/dev/projects/shop",
  "text": "Review the code under server/ for missing input checks. List findings with file and line. Change nothing."
}
```

Una sesión de Claude Cloud admite un repositorio en lugar de una carpeta:

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "claude-cloud",
  "repo": "example-org/sample-repo",
  "branch": "feature/banner",
  "text": "On branch feature/banner, change the sample banner text to \"Hello\" and push. Report what changed.",
  "wait_seconds": 60
}
```

El resultado es el mismo que en `send`, más aquello con lo que se inició la
sesión: `provider`, `model`, `mode`, `effort`, `title`, y `repo` / `branch` en
una sesión en la nube. <kbd>Nuevo en 0.9.16</kbd> También tiene `group`, el grupo de
sesiones en el que entró la sesión nueva, tal como lo muestra [`list_sessions`](#list-sessions) (`id`, `name`, `role`), o `null`.

<a id="create-group"></a>

#### Ponerla en un grupo <kbd>Nuevo en 0.9.16</kbd>

Sin `group`, una sesión iniciada en este relay se une al grupo de la sesión que
la inició, o abre un grupo con esa sesión como cabecera. Una sesión iniciada en
un relay emparejado no entra en ningún grupo.

Con `group`, la sesión nueva entra en ese grupo existente, en este relay o en
uno emparejado. El agente nombra el grupo por su `id`, o por su nombre tal como
lo lista [`relay_info`](#relay-info), sin distinguir mayúsculas. Un `group` vacío cuenta como ninguno.

```json
{
  "action": "create_session",
  "relay": "build-box",
  "group": "Release 2.4",
  "text": "Run the release checklist in docs/RELEASE.md up to the tag. Report each step."
}
```

El relay busca el grupo en el destino antes de mostrar cualquier tarjeta de
aprobación, igual que hace con el modelo, y la tarjeta lo nombra
(`Group: Release 2.4 (grp_…)`). No se crea nada cuando:

- el nombre encaja con más de un grupo. La llamada se rechaza con
  `REMOTE_RELAY_UNKNOWN_GROUP`, y `error` y `groups` listan los grupos de ese
  nombre: `… Pass the id.`
- el grupo se disolvió entre la búsqueda y el inicio. El mismo código.
- no se pueden leer los grupos del destino. Un relay demasiado antiguo para
  `group` responde `REMOTE_RELAY_UNSUPPORTED` (`The target relay doesn't support groups on
  create_session yet: …`); uno que no responde o rechaza el token responde con
  su código habitual.

<kbd>Nuevo en 0.9.27</kbd> De 0.9.27 a 0.9.33, un grupo que el destino no tenía no
detenía la llamada: los grupos solo los creabas tú, así que la sesión empezaba
sin grupo, y el resultado tenía `groupWarning`: `The session was created in no group: … has no session group
"Relase", and only the owner makes groups. Tell the user; name an existing
group next time (relay_info with verbose true lists them all).`
Antes de 0.9.27, una llamada así se rechazaba con
`REMOTE_RELAY_UNKNOWN_GROUP`.

Cuando la sesión se creó pero no acabó en el grupo pedido, el resultado tiene
`groupWarning`, su `summary` termina en `(no group: …)`, y la `note` le pide al
agente que te lo diga. Entonces puedes mover la sesión a mano.

<a id="create-group-new"></a>

#### Crear un grupo <kbd>Nuevo en 0.9.34</kbd>

Unirse a un grupo que existe no necesita nada más. Un nombre que allí no es un
grupo solo crea uno si permites a los agentes crear grupos de sesiones:

- **Create session groups** está en **Always allow** en
  [**Settings → Relays → Agent sessions**](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups-setting);
- respondiste **Allow for this session** antes en esa conversación;
- o una tarjeta en el turn en curso del agente te pregunta: **Allow once**,
  **Allow for this session**, **Always allow** o **No**. Consulta
  [la tarjeta](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups-card).

Respondes en el relay donde corre el agente, también para un grupo en un relay
emparejado. Sin tu permiso no se crea ni se inicia nada: la llamada se rechaza
con `403 AGENT_RIGHT_REQUIRED`, o con `REMOTE_RELAY_NO_ACTIVE_TURN` cuando no
había ningún turn en curso donde preguntar. Un id que no existe, o un nombre
que comparten varios grupos, se rechaza, y no se crea nada.

Un relay emparejado que ejecuta un OAR más antiguo no crea grupos para los
agentes: la sesión empieza allí sin grupo, y `groupWarning` lo dice.

Un grupo que creó un agente desaparece en cuanto su última sesión lo deja.
Renombrar, disolver y reorganizar grupos sigue siendo cosa tuya.

<a id="update-session"></a>

#### `update_session` <kbd>Nuevo en 0.9.16</kbd>

Cambia los ajustes de otra sesión para sus próximos turns, sin enviarle un
prompt, y responde con los ajustes que tiene ahora y lo que cambió. Funciona en
este relay y en uno emparejado.

| Parámetro | Tipo | |
|---|---|---|
| `session` | id, obligatorio | la sesión que se cambia |
| `model` | texto | el modelo de la sesión a partir de ahora. Se comprueba como en `send`: consulta [Qué modelos se aceptan](#models). Una sesión de Grok conserva el modelo con el que se inició |
| `effort` | texto | el [reasoning effort](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#effort) a partir de ahora; uno que su modelo admita. No para Claude Cloud |
| `mode` | `plan` \| `ask` \| `agent` \| `autopilot` | el [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) de la sesión |
| `auto_compact_window` | tokens, o `0` | la [ventana de compactación automática](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#slider): 100.000, 150.000, 200.000, 300.000, 500.000 o 1.000.000; otro número va al más cercano, y `0` es el predeterminado del modelo |
| `title` | texto | el título nuevo |
| `group` | id o nombre de grupo, o `"none"` | mueve la sesión a ese [grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29); <kbd>Nuevo en 0.9.34</kbd> un nombre que el relay no tiene solo crea un grupo con tu permiso, como en [`create_session`](#create-group-new); `"none"` (o `null`) saca la sesión de su grupo |
| `thinking_enabled` | true \| false | si una sesión de Claude razona en sus próximos turns ([thinking](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#thinking-control)) |
| `thinking_display` | `summarized` \| `omitted` | si el texto de razonamiento de una sesión de Claude se muestra en su transcripción |
| `cwd` | ruta | la carpeta de trabajo de la sesión. Su CLI se reinicia allí |
| `planOnly` | true \| false | <kbd>Nuevo en 0.9.20</kbd> `true` hace que la sesión sea de [solo plan](#plan-only), con `mode: "plan"` salvo que ya esté en *plan*. `false` solo cuenta junto con otro modo |
| `keepAwake` | true \| false | <kbd>Nuevo en 0.9.48</kbd> `true` mantiene en ejecución el worker de la sesión cuando el relay [detiene los workers inactivos](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#idle-stop); `false` deja que la parada por inactividad vuelva a aplicarse. Ponlo solo cuando el usuario lo pida, o en una sesión que iniciaste y que debe seguir en ejecución. `list_sessions` y `read_session` muestran `"keepAwake": true` |
| `image` | objeto | <kbd>Nuevo en 0.9.25</kbd> los valores predeterminados propios de una [sesión de imágenes](#images): `size`, `quality`, `count`, `output_format`, `background`. Los campos nombrados sustituyen a los predeterminados; `auto`, `1` y `png` restablecen uno. Sin `preset`: un ajuste predefinido es por turn |

Se necesita al menos un ajuste. Cualquier otro argumento se rechaza y no se
cambia nada. `mayCreateSessions` no está entre los ajustes: `Whether a session may
start sessions is the owner's setting alone.`

<kbd>Nuevo en 0.9.46</kbd> `update_session` es la única forma en que un agente cambia el
modo, el modelo, el effort, la ventana de compactación automática o el
thinking de una sesión: la ruta que usa el área de redacción del navegador
(`PATCH /api/conversation/:id/preferences`) responde al token de un agente
con 403 `AUTH_RELAY_TOOL_REQUIRED`.

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "model": "claude-sonnet-5-5", "effort": "low", "group": "Release 2.4" }
```

```json
{
  "ok": true,
  "summary": "update_session → desk session 3f9c2a1e: model, effort, group",
  "session": "3f9c…",
  "settings": {
    "model": "claude-sonnet-5-5", "effort": "low", "mode": "agent", "auto_compact_window": "auto",
    "title": "Review: server/", "group": { "id": "grp_…", "name": "Release 2.4", "role": "member" },
    "thinking_enabled": true, "thinking_display": "summarized", "cwd": "/home/dev/projects/shop"
  },
  "changed": ["model", "effort", "group"]
}
```

Un cambio a una carpeta nueva indica además si se reinició la CLI
(`relaunched`). Una llamada que no
cambiaría nada responde `changed: []` y no pregunta a nadie. `note` lleva lo que
el agente debe saber, por ejemplo una ventana tomada como la más cercana, o que
la ventana y el razonamiento solo se aplican a sesiones de Claude (<kbd>Nuevo en 0.9.18</kbd>
incluidas las sesiones de Claude API) y no cambian nada en otro proveedor. <kbd>Nuevo en 0.9.17</kbd> Una sesión de DeepSeek también recibe esa nota, pero
allí la ventana sí tiene efecto, y `0` significa 400.000 tokens;
`thinking_enabled` no, porque una sesión de DeepSeek siempre razona.

**Quién puede cambiar qué.** Un agente solo cambia libremente una sesión que
inició su propia conversación: en este relay, o en un relay emparejado cuando
ese relay registró esta conversación como la que la inició. Cualquier otra
sesión, tuya, de otro agente o la que inició al agente, necesita antes tu
**Allow**. Una tarjeta de pregunta te consulta una vez por conversación y relay,
nombra la sesión y lista el cambio (`Model: … · Effort: … · Group: …`);
**Allow** cubre los cambios posteriores de esa conversación en sesiones así de
allí. **Deny** rechaza la llamada con `REMOTE_RELAY_PERMISSION`; una
conversación sin un turn en curso en el que preguntar recibe
`REMOTE_RELAY_NO_ACTIVE_TURN`. El otro relay aplica él mismo la misma regla. Un
agente nunca cambia la conversación en la que se ejecuta. En los modos *ask* y
*plan* se aplica además la tarjeta habitual de una acción de escritura.

**Antes de que cambie nada**, el relay comprueba toda la llamada en el destino:
el modelo y el reasoning effort, el grupo, la carpeta y si hay que preguntarte.
Un modelo desconocido, un id de grupo desconocido, un nombre de grupo que encaja
con dos grupos, una carpeta que el relay no puede usar o una carpeta nueva para
una sesión ocupada rechazan la llamada antes de cualquier tarjeta, y no se
cambia nada.

**Grupos.**

- <kbd>Nuevo en 0.9.34</kbd> A un grupo existente se une sin más. Un nombre nuevo solo
  crea un grupo con tu permiso, como en [`create_session`](#create-group-new);
  sin él no cambia nada: `403 AGENT_RIGHT_REQUIRED`. De 0.9.27 a 0.9.33 un
  nombre nuevo se rechazaba con `403 AUTH_PERSON_REQUIRED`, y antes de 0.9.27
  creaba un grupo nuevo. Un id de grupo desconocido se rechaza con
  `REMOTE_RELAY_UNKNOWN_GROUP`.
- <kbd>Nuevo en 0.9.34</kbd> Un relay emparejado que ejecuta un OAR más antiguo no crea
  grupos para los agentes: mover allí una sesión a un grupo que ese relay no
  tiene se rechaza, y no cambia nada.
- Un grupo que creaste tú nunca se elimina así. Cuando un agente saca su última
  sesión, el grupo se queda y aparece en tu barra lateral como **group · empty**
  (grupo · vacío): renómbralo o disuélvelo desde su menú, o deja que un agente
  vuelva a nombrarlo. Nada lo elimina por sí solo.
- Un grupo que se formó cuando un agente inició sesiones desaparece en cuanto
  queda vacío.

**La carpeta.** Un `cwd` nuevo reinicia la CLI de la sesión en esa carpeta. Se
rechaza con `REMOTE_RELAY_BUSY` mientras haya un turn en cola o en curso allí, o
se ejecute una tarea en segundo plano: `The session cannot move to another folder now: …`.
La carpeta tiene que ser una que el relay pueda usar. Una sesión que aún no ha
arrancado conserva la carpeta para su primer arranque. Si la CLI no se reinicia,
la carpeta se guarda igualmente para su próximo arranque, y la respuesta lo
dice. No para Claude Cloud, que trabaja sobre un clon de su repositorio.

**El modo** fijado así dura hasta el siguiente `update_session` que nombre
otro modo. <kbd>Nuevo en 0.9.20</kbd> Un `send` que nombra un modo solo ejecuta ese turn en
él, y uno sin `mode` deja el modo de la sesión como está. Antes de 0.9.20, un
`send` sin `mode` transmitía el modo propio de quien llama.

<a id="session-tools"></a>

#### Las herramientas de una sesión <kbd>Nuevo en 0.9.46</kbd>

`create_session` y `update_session` aceptan `tools`: un mapa de `relay_tool`,
`preview` y los tipos integrados (`builtin.shell`, `builtin.edit`,
`builtin.read`, `builtin.web`, `builtin.subagents`, `builtin.skills`), cada
uno `true` o `false` (`null`: como lo den los valores predeterminados), o
`"default"` para todos. Es la misma selección que la
[pestaña 🧰 Tools](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#tools) de la sesión.

```json
{ "action": "update_session", "relay": "this", "session": "3f9c…", "tools": { "builtin.web": false } }
```

- **Nunca por encima de los valores predeterminados.** Los valores
  predeterminados del relay de destino (los del proveedor, si no los
  globales, si no activado; consulta
  [Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#tools)) son el techo: `true`
  para una herramienta que tienen desactivada se rechaza con 403
  `TOOL_ABOVE_DEFAULT`, y nada cambia. `false` y `"default"` siempre pasan.
- **Claves que un proveedor no puede cambiar** (`builtin.skills` de Cursor,
  los tipos integrados de Grok) se guardan pero no cambian nada; la respuesta
  las nombra en `toolsIgnored`.
- **Relays más antiguos.** Hacia un relay emparejado sin `toolKeys` en
  [`relay_info`](#relay-info) (un OAR más antiguo) la llamada sigue sin
  `tools` y responde `toolsWarning`.
- **Leerlo.** `list_sessions` y `read_session` muestran `tools` cuando alguna
  está desactivada, y `toolsSetBy`, la sesión del agente que lo fijó.

<a id="plan-only"></a>

#### Sesiones de solo plan <kbd>Nuevo en 0.9.20</kbd>

`planOnly: true` bloquea una sesión en *plan* frente a los agentes. Los agentes
solo lo activan cuando se lo pides; el modo *plan* por sí solo nunca lo activa.
Lo ves como **Plan 🔒** en la etiqueta del área de redacción y en su campo **Mode** (Modo), y puedes quitarlo en cualquier
momento en el cuadro de diálogo de la sesión
([Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#plan-only)).

- **Activarlo.** `create_session` con `planOnly: true` y sin `mode` empieza en
  *plan*; con otro modo se rechaza antes de crear nada. `update_session` con
  `planOnly: true` lo activa en una sesión existente, junto con
  `mode: "plan"` salvo que la sesión ya esté en *plan*.
- **Mientras está activo**, un `send` o un `update_session` que nombra otro
  modo se rechaza con el código `plan_only` (HTTP 409), y no se pone nada en
  cola ni se cambia nada. El rechazo llega antes de cualquier tarjeta de
  aprobación. Para `update_session`, el motivo dice:

  ```text
  This session is plan-only; agents can't change its mode. Clear planOnly first, or ask the user. Nothing was changed.
  ```

  Para `send`, el error nombra la sesión y su relay y dice que se envíe sin
  `mode`, que se quite antes `planOnly` con `update_session`, o que se
  pregunte al usuario.

  Un `send` sin `mode` corre en el modo guardado de la sesión.
- **Quitarlo.** `planOnly: false` solo cuenta en el mismo `update_session`
  que nombra un modo distinto de *plan*:

  ```json
  { "action": "update_session", "relay": "this", "session": "3f9c…", "planOnly": false, "mode": "agent" }
  ```

  Solo, o con `mode: "plan"`, se ignora. En una sesión de solo plan, la
  respuesta dice entonces `planOnly unchanged: clear it in the same call as the new
  mode.` Así, un cliente que envía todas las propiedades como `false` no puede
  quitar el bloqueo.
- **Relays más antiguos.** Un `create_session` con `planOnly` a un relay
  anterior a 0.9.20 crea la sesión sin el bloqueo y lo dice en
  `planOnlyWarning`. Un relay con 0.9.19 sigue enviando el modo de quien llama
  con cada `send`, así que se rechaza un `send` de alguien que llama desde
  0.9.19, y que no está en *plan*, a una sesión de solo plan.

Si un paso falla después de que otros se hayan escrito, la respuesta sigue
listando en `changed` lo que se escribió. Una página abierta muestra cada cambio
al instante. Un relay que ejecuta un OAR más antiguo responde
`REMOTE_RELAY_UNSUPPORTED`.

<a id="models"></a>

#### Qué modelos se aceptan <kbd>Nuevo en 0.9.13</kbd>

Un `model` en `send` o `create_session` se comprueba contra la lista que ofrece
**New Chat** (Nuevo chat) para el proveedor en el relay de destino, la misma lista
que muestra [`relay_info`](#relay-info) con `provider`, antes de cualquier tarjeta de
aprobación. Un modelo que no está en ella se rechaza con
`REMOTE_RELAY_UNKNOWN_MODEL`, y no se crea ni se envía nada:

```text
Unknown model 'gpt-5-4' for Copilot on relay "build-box"; did you mean 'gpt-5.4'? Valid ids: … Nothing was sent.
```

El resultado lleva también `suggestions`, las coincidencias cercanas, y
`models`, los ids válidos. Antes de 0.9.13 un id así creaba una sesión con otro
modelo, a la que las llamadas `send` posteriores con ese id no podían llegar.

<kbd>Nuevo en 0.9.19</kbd> Los ids de modelo de Copilot llevan puntos: `claude-opus-5.5`, no el `claude-opus-5-5` de Claude. Copilot rechaza el id de otro proveedor antes de crear nada: con `COPILOT_MODEL_UNAVAILABLE` y la coincidencia más cercana o, en `create_session`, con el código del único otro proveedor que lista ese id, como `CLAUDE_PROVIDER_REQUIRED`. Una sesión de Copilot nunca pasa a otro proveedor por el nombre de su modelo.

| El agente pasa | Lo que se ejecuta |
|---|---|
| Un id de la lista, con cualquier combinación de mayúsculas y minúsculas | Ese modelo, con las mayúsculas de la lista |
| `opus`, `sonnet` o `haiku` (Claude) | El modelo de Claude más reciente de la lista con ese nombre. Con `[1m]`, su variante de contexto largo cuando está en la lista |
| Un id de Copilot con su reasoning effort, como `gpt-5.4-high` | `gpt-5.4` con reasoning effort `high`, cuando la lista ofrece ese valor para el modelo. Un `effort` pasado además tiene prioridad |
| `auto` | Se transmite tal cual |

Cuando el modelo que se ejecuta difiere del que se pidió, el `modelNote` del
resultado lo dice. Cuando el relay de destino aún no tiene lista para el
proveedor (su detección de modelos no se ha ejecutado o ha fallado), el modelo
sigue adelante sin comprobar y `modelNote` también lo dice. Un relay también
rechaza un modelo de Copilot desconocido cuando el agente de otro relay inicia
una sesión en él.

<a id="images"></a>

#### Sesiones de imágenes <kbd>Nuevo en 0.9.25</kbd>

Una sesión de imágenes es un [chat de OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image):
proveedor `openai` con un modelo `gpt-image-*` o `dall-e-*`. `create_session`
con proveedor `openai`, `images` o `image` y sin `model` <kbd>Nuevo en 0.9.43</kbd> toma el
modelo de la sesión que llama solo si ese modelo genera imágenes; si no, se
rechaza con `REMOTE_RELAY_UNKNOWN_MODEL`, `remoteCode: "MODEL_REQUIRED"` y los
modelos de imagen disponibles, y no se crea ninguna sesión. Antes de 0.9.43
arrancaba con el modelo de imagen predeterminado del relay (consulta [Iniciar
uno](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-start)), y un relay sin modelo
`gpt-image-*` lo rechazaba con `remoteCode: "OPENAI_IMAGE_NO_MODEL"`.

```json
{
  "action": "create_session",
  "relay": "this",
  "provider": "openai",
  "title": "Hero art for the docs",
  "image": { "preset": "Photo landscape", "quality": "high", "count": 2 },
  "text": "A paper boat on a sea of printed pages at dawn, flat illustration, calm colours."
}
```

**`image`**, para un turn, sobre los valores predeterminados de la sesión:

| Campo | Valores |
|---|---|
| `size` | `auto`, o `WIDTHxHEIGHT` como `1536x1024`, dentro de lo que acepta el modelo: consulta [la tabla](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-composer) |
| `quality` | `auto`, `low`, `medium`, `high`; `xhigh` y `max` en los modelos `gpt-image-2.5` y `2.6`; `standard` o `hd` en `dall-e-3` |
| `count` | 1 a 4 (`dall-e-3`: 1). Predeterminado 1 |
| `output_format` | `png` (predeterminado), `webp` o `jpeg`; solo `gpt-image-*` |
| `background` | `auto` (predeterminado), `transparent` (con `png` o `webp`) u `opaque`; solo `gpt-image-*` |
| `preset` | un nombre de `imagePresets` en [`relay_info`](#relay-info). Los valores predeterminados de la sesión quedan debajo, y los campos nombrados junto a él prevalecen. Un nombre desconocido se rechaza con la lista, y no se envía nada |

Cada campo se comprueba con el modelo de la sesión antes de enviar nada.
`update_session` con `image` fija los valores de los que parten los turns de la
sesión.

**`images`**, las imágenes de las que partir: hasta 4 rutas absolutas en el
relay de destino, como lista o una ruta como texto, cada una un archivo PNG,
JPEG o WebP de 20 MB, 16.384 píxeles por lado y 64 megapíxeles como máximo. El
relay de destino las lee él mismo y solo acepta:

- archivos dentro de la carpeta de trabajo de la sesión, tal como era antes del
  mensaje: un `cd` en el mismo mensaje no cuenta;
- imágenes que generó cualquier sesión de ese relay, incluidas las archivadas.

Sigue los enlaces hasta el archivo real y rechaza uno que lleve a otro sitio.
Nunca lee su propia carpeta de datos, las subidas, su base de datos ni su
archivo de configuración, rutas de red (`\\host\share`), ni un archivo cuyos
primeros bytes no sean PNG, JPEG o WebP, diga lo que diga su nombre (tampoco un
PNG o WebP animado). Una ruta dada dos veces, o dos copias de un archivo,
cuentan una vez. Un rechazo nombra el motivo y no envía nada:
`REMOTE_RELAY_INVALID_INPUT` con `remoteCode: "IMAGE_INPUT_REFUSED"`.

- `images` o `image` con otro proveedor, o para un modelo que no crea
  imágenes, se rechaza antes de crear nada.
- Las rutas se comprueban con la carpeta de la nueva sesión, así que con
  `create_session` la sesión ya existe para entonces: una ruta rechazada, un ajuste
  predefinido o una opción que el modelo no admite la deja sin su primer prompt, la respuesta la nombra, y un `send` a
  ella sigue desde ahí. Las opciones con forma incorrecta, como un `count` de
  5, un formato desconocido o un tamaño mal escrito, se rechazan antes de crear
  nada.

**La respuesta** (`send`, `create_session`, `wait`, `read_session`) lista las
imágenes del turn como `images: [{ path, width, height, mime }]`, con las rutas
de los archivos en ese relay, que un `send` posterior puede adjuntar para
seguir iterando. Cuando el modelo no escribió texto, el texto de la respuesta
es una línea como `1 image · 1536x1024 · gpt-image-2`, con el coste al final
cuando el relay lo conoce. Las vistas previas nunca llegan a los agentes.

**Fallos.** Una llamada de imagen fallida se intenta como máximo dos veces, y
la nota dice si puede haberse facturado, así que el agente solo lo reintenta
cuando quieres asumir el coste; consulta [Cuando una solicitud
falla](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-failures).

**El límite diario.** Los turns de imagen cuentan para el [límite
diario](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap) del relay. Una vez alcanzado, `send`
se rechaza (`Nothing was sent.`), y `create_session` para una sesión de imágenes
normalmente antes de crear la sesión (`No session was created.`), con
`REMOTE_RELAY_PROVIDER_UNAVAILABLE` y `remoteCode:
"OPENAI_IMAGE_DAILY_CAP_REACHED"`; un turn que ya estaba en la cola termina con
esa nota. Si el relay no puede leer el gasto, o tarda más de 5 s, la sesión
se crea primero y el rechazo llega con el envío. Se le indica al agente que te pida permitir más por ese día, algo que
no puede hacer él mismo. [`usage`](#usage) muestra el gasto.

**Relays emparejados.** El relay de destino debe tener 0.9.25 o posterior
(`imageInputs: true` en `relay_info`); con uno más antiguo, `images` e `image`
se rechazan antes de crear, enviar o cambiar nada, con
`REMOTE_RELAY_UNSUPPORTED`.

<a id="wait"></a>

#### `wait`

Sigue esperando una respuesta que `send` o `create_session` no recibieron a
tiempo.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `session` | id | obligatorio | |
| `message_id` | id | obligatorio | el `message_id` que devolvió `send` o `create_session` |
| `wait_seconds` | 0–3600 | 120 | |

```json
{ "action": "wait", "relay": "build-box", "session": "3f9c…", "message_id": "b41e…", "wait_seconds": 300 }
```

<a id="waiting"></a>

#### Esperar y lo que vuelve

`send`, `create_session` y `wait` esperan la respuesta todo el tiempo que el
agente pida en `wait_seconds`, hasta **Longest wait per tool call** (Espera
máxima por llamada a herramienta) en el relay en el que se ejecuta el agente
(**Settings → Relays → Agent sessions**): 10 minutos de forma predeterminada,
ajustable de 2 a 60 minutos. Cuando una llamada pidió más de lo que permite el
relay, el resultado lo dice en una `note`. Cuando se acaba el tiempo, el agente
recibe lo que haya hasta entonces y puede volver a llamar a `wait`. <kbd>Nuevo en 0.9.28</kbd>
Una respuesta que el agente no esperó no se pierde: llega más tarde por sí sola
a la conversación del agente, como una [respuesta tardía](#late-replies).

Un turn que espera sigue contando para **Max turn duration** (Duración máxima
del turn) en **Settings → General** (Ajustes → General).

El `status` del resultado dice en qué punto está la otra sesión:

| `status` | Significado |
|---|---|
| `queued` | El prompt se ha aceptado, aún no se ejecuta nada. También es lo que devuelve `wait_seconds: 0`. |
| `running` | Se acabó el tiempo mientras el turn seguía en curso (`progress` contiene la respuesta hasta ese momento y su actividad), o el agente ha respondido pero sigue trabajando en segundo plano (`reply` contiene su última respuesta). |
| `waiting_for_answer` | El otro agente hizo una pregunta. `pendingQuestions` la lista con su `id`, su texto y sus opciones. |
| `done` | Terminado. `reply` contiene la respuesta. |
| `failed` | El turn falló; la respuesta es el texto de error del relay. |
| `stopped` | El turn se detuvo antes de responder. |
| `cancelled` | No hay nada en cola ni en curso y no hay respuesta. |
| `duplicate` | El otro relay tomó el mensaje como repetición de uno que ya tiene. |

Cada uno de estos resultados lleva `session` y `message_id`, y `openUrl`, un
enlace que abre la sesión, cuando el relay tiene uno.

<a id="late-replies"></a>

#### Respuestas tardías <kbd>Nuevo en 0.9.28</kbd>

Un prompt enviado con `send` o `create_session` queda abierto hasta que una
espera le entrega al agente su final: `done`, `failed`, `stopped` o `cancelled`.
Cuando ninguna lo hace, porque el agente envió con `wait_seconds: 0`, su espera
se agotó o su llamada a herramienta se abandonó, el relay en el que se ejecuta
el agente busca la respuesta por su cuenta, con las mismas lecturas que usa un
`wait`. Entrega la respuesta en la conversación del agente como el evento del
relay `late_reply`, igual que [llegan los eventos](#delivery): un turn nuevo si
el agente está inactivo, dentro del turn en curso donde el proveedor lo permite,
y si no, el siguiente turn. No necesita ninguna suscripción y no se puede
suscribir a él.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **La respuesta** es lo que habría devuelto un `wait`: la de un prompt que
  corrigió el rumbo, el último seguimiento de un agente en segundo plano una vez
  que su trabajo se ha asentado, hasta 8.000 caracteres, y las rutas de las
  imágenes que creó. Un turn que se detuvo o falló lo dice en la primera línea
  en lugar de «its reply follows». Un `wait` llamado después de que saliera la
  respuesta tardía sigue respondiendo, con la `note` *Also delivered to your
  conversation as a late reply at HH:MMZ.*
- **Los acuses de recibo no despiertan a nadie.** Una respuesta de 80 caracteres
  como máximo que empieza por `[ack]`, o que solo contiene palabras como «ok»,
  «received», «noted», «thanks», «got it», «erhalten», «danke», «verstanden» o
  «alles klar», llega como una sola línea `ack` con el siguiente mensaje de
  evento del relay del agente, o se descarta al cabo de un día. Lo mismo ocurre
  con un prompt que allí no obtuvo respuesta (cancelado) o cuya sesión ya no
  existe. Una respuesta más larga es una respuesta tardía como cualquier otra,
  lleve `[ack]` o no.
- **Un solo salto.** La respuesta tardía no es un prompt. Lo que el agente
  responda a ella no llega a ninguna parte, y el turn que inicia no avisa a
  ningún agente que vigile. Para responder, el agente vuelve a llamar a `send`,
  que cuenta para la protección contra bucles como cualquier prompt.
- **Con qué rapidez.** Desde una sesión de este relay llega en cuanto termina
  ese turn. En un relay emparejado, este relay pregunta en 15 segundos mientras
  el prompt es reciente, luego cada minuto hasta 2 horas, cada 5 minutos hasta
  un día y cada 30 minutos hasta 7 días, y después se rinde. Solo actúa el
  relay del remitente, así que el otro relay puede tener cualquier versión.
- **Sin `turn_end` para ella.** Un agente suscrito a la sesión a la que envió el
  prompt no recibe el `turn_end` de ese turn: la respuesta tardía lleva la
  respuesta completa.
- **Nadie a quien entregarla.** Una respuesta tardía para una conversación que
  se compactó va a la conversación que la siguió. Cuando la conversación del
  remitente se archivó o se eliminó, una sesión de este relay que respondió
  recibe una vez el evento del relay `reply_undelivered`, una línea que termina
  en *reached nobody: that session was archived.* (o *deleted.*). A la sesión de
  un relay emparejado no se le avisa; este relay lo anota en su registro.

<a id="steering"></a>

### Dirigir otra sesión

<a id="answer-question"></a>

#### `answer_question`

Responde a una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) que espera en otra sesión. A los agentes se les indica
que te pregunten primero, salvo que les hayas dicho que decidan ellos.

| Parámetro | Tipo | |
|---|---|---|
| `question_id` | id, obligatorio | el `id` de `pendingQuestions` |
| `choices` | lista de etiquetas de opción, hasta 50 | para una pregunta con opciones |
| `answer` | texto | una respuesta de texto libre |

<kbd>Nuevo en 0.9.27</kbd> **Se rechaza para cualquier pregunta.** Solo tú respondes
tarjetas de pregunta, preguntas que no bloquean, tarjetas de aprobación,
Safety checks y tarjetas del plan, en este relay y en uno emparejado. La
llamada responde *Only the person can answer questions; ask them in the relay
UI* (`403 AUTH_PERSON_REQUIRED`); un relay emparejado también la rechaza. El
agente debe decirte qué pregunta espera, para que la respondas en su sesión o
en la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox). Lo que sigue describe
la acción tal como era antes de 0.9.27, y cómo la sigue tratando un relay de
una versión anterior.

Se necesita `choices` o `answer`. Un agente no puede responder a su propia
pregunta, ni a una tarjeta de aprobación de un relay: esas son tuyas.
<kbd>Nuevo en 0.9.16</kbd> Tampoco puede responder a una [pregunta que no bloquea](#asks): `answer_question` la
rechaza con `REMOTE_RELAY_FORBIDDEN` antes de llamar a nadie.
<kbd>Nuevo en 0.9.22</kbd> Tampoco un [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check):
no aparece en `pendingQuestions`, y `answer_question` lo rechaza porque le toca
responderlo al usuario.

```json
{ "action": "answer_question", "relay": "build-box", "question_id": "q_7d2…", "choices": ["Merge"] }
```

<a id="stop"></a>

#### `stop`

Detiene el turn que está en curso en una sesión, como hace [**Stop**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stop) (Detener) en la interfaz. El
resultado dice si se pidió una detención o si no había nada en curso.

```json
{ "action": "stop", "relay": "this", "session": "3f9c…" }
```

<a id="archive"></a>

#### `archive`

[Archiva](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive) una sesión.

```json
{ "action": "archive", "relay": "this", "session": "3f9c…" }
```

<kbd>Nuevo en 0.9.44</kbd> Las tarjetas sin responder de la sesión se conservan, y la
respuesta dice cuántas («2 unanswered cards kept»). Una tarjeta conservada sale
de la Inbox, aún se puede responder, y la sesión archivada no se despierta. Las
reservas de la sesión sobre tramos de proyectos terminan; en un relay
emparejado, en cuanto ese relay responde. Consulta
[Liberar una reserva](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#release-claim).

<a id="watching"></a>

### Vigilar sesiones

<kbd>Nuevo en 0.9.10</kbd> En lugar de preguntar una y otra vez, un agente puede [suscribirse
a sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) y que lo despierten cuando ocurre algo en ellas. Funciona en este relay
(con las sesiones de agentes activadas) y en un relay emparejado.

Una suscripción solo notifica. No aprueba nada ni responde nada; lo que pide un
evento se decide como antes, por ti o por el agente dentro de lo que puede hacer
de todos modos.

<a id="subscribe"></a>

#### `subscribe`

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `sessions` | hasta 50 ids de sesión, o `["all"]` | obligatorio | `all` son todas las sesiones del relay, incluidas las posteriores |
| `events` | lista de [nombres de evento](#events) | todos salvo `task_started` y `task_finished`, con `subagent_finished` | <kbd>Nuevo en 0.9.13</kbd> consulta [Los eventos predeterminados](#default-events) |
| `once` | true \| false | false | terminar la suscripción después de que se dispare. Con `match`: tras la primera coincidencia. |
| `match` | expresión regular, hasta 200 caracteres, sin distinguir mayúsculas | | una respuesta de `turn_end` o la descripción y el resumen de una tarea tienen que coincidir, y la acción, la etiqueta o el título de la tarjeta de un evento `board_settled`; los demás eventos pasan |
| `stalled_minutes` | 1–1440 | 15 | minutos de silencio mientras hay trabajo en marcha antes de `stalled` |
| `heartbeat_minutes` | 1–1440 | ninguno | añade un latido con esta frecuencia mientras se ejecuta un turn o una tarea vigilados, para que el agente que vigila sepa que su vigilancia funciona |
| `digest_minutes` | 1–1440 | ninguno | <kbd>Nuevo en 0.9.16</kbd> reúne los eventos de la suscripción en un mensaje cada N minutos. Consulta [Menos despertares](#subscribe-options) |
| `quiet_hours` | `{"from":"HH:MM","to":"HH:MM","tz":"<IANA zone>"}` | ninguno | <kbd>Nuevo en 0.9.16</kbd> retiene los eventos de la suscripción dentro de esta ventana diaria y los entrega cuando termina |
| `exclude` | hasta 50 ids de sesión | ninguno | <kbd>Nuevo en 0.9.16</kbd> solo con `sessions: ["all"]`: sesiones que la suscripción deja fuera. También vale un texto separado por comas |
| `relay` | nombre de relay | `this` | |

Una conversación puede tener 20 suscripciones a la vez. La propia conversación
del agente nunca se vigila.

```json
{ "action": "subscribe", "sessions": ["3f9c…", "a12b…"], "events": ["question_asked", "error", "all_idle"] }
```

```json
{
  "ok": true,
  "summary": "subscribe → desk: 2 sessions (sub_ab12cd34ef)",
  "subscription": {
    "id": "sub_ab12cd34ef",
    "sessions": [ { "id": "3f9c…", "title": "Review: server/" }, { "id": "a12b…", "title": "Review: web/" } ],
    "events": ["question_asked", "error", "all_idle"],
    "once": false,
    "stalledMinutes": 15
  }
}
```

<a id="subscribe-options"></a>

#### Menos despertares <kbd>Nuevo en 0.9.16</kbd>

Cada despertar es un turn completo del agente que vigila. Tres opciones de
`subscribe` piden menos. `question_asked`, `question_answered` y `error` nunca
quedan retenidos por ninguna de ellas; todos los demás eventos, incluidos
`task_failed`, `stalled` y `all_idle`, sí.

```json
{
  "action": "subscribe",
  "sessions": ["all"],
  "exclude": ["77aa…"],
  "digest_minutes": 30,
  "quiet_hours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" }
}
```

- **`digest_minutes`.** Los eventos de la suscripción se reúnen y llegan como un
  mensaje cada N minutos: como pronto N minutos después de crear la suscripción,
  y cada uno de los siguientes N minutos después del anterior. El mensaje dice
  `Digest of 4 events (subscription sub_… every 30 min; questions and errors
  come at once):`. Un resumen de un único evento se lee como ese evento.
- **`quiet_hours`.** Una ventana diaria de hora local en una zona horaria IANA.
  `from` y `to` son horas del día (`HH:MM`, de `00:00` a `23:59`) y tienen que
  ser distintas; la ventana puede pasar de la medianoche. Lo que ocurre dentro
  espera y llega como un mensaje cuando termina la ventana, con la línea `Held during quiet hours
  (23:00–06:00 Europe/Berlin): 3 events, delivered now that the window has
  ended; questions and errors came at once.` Dentro no se genera ningún latido.
  Un evento que un resumen entregaría dentro de la ventana se mueve a su final.
- **`exclude`.** Una suscripción a todas las sesiones (`all`) ignora estas,
  también para `all_idle`, `stalled` y el latido. Con una lista de sesiones se
  rechaza: `exclude goes with sessions ["all"] only; a list of sessions names
  what it watches`.

**Cambios de hora.** La ventana sigue el reloj de la zona horaria. La noche en
que se atrasan los relojes y `to` llega dos veces, la ventana termina la primera
vez y no se vuelve a entrar en ella en la hora repetida. La noche en que se
adelantan y se saltan `to`, termina en el momento del salto. Un límite conocido:
un `from` dentro de la hora repetida abre la ventana en la primera pasada, y en
la segunda pasada los minutos anteriores a `from` cuentan como fuera de ella.

Un valor incorrecto se rechaza diciendo qué está mal, por ejemplo `quiet_hours from and
to must be times of day as "HH:MM" (00:00 to 23:59)`, `quiet_hours from and to
must differ`, o `quiet_hours tz "Berlin" is not an IANA time zone (for example
"Europe/Berlin", "America/New_York", "UTC")`. Un `quiet_hours` con todos los
campos vacíos cuenta como ninguno.

- **Con `once`.** El evento que termina una suscripción de un solo disparo sigue
  respetando su resumen y sus horas de silencio: la suscripción termina al
  momento, y el evento llega cuando estos lo permiten.
- **Varias suscripciones.** Un evento que recogieron varias suscripciones del
  agente que vigila sale cuando la primera de ellas lo deja salir; una
  suscripción sin opciones lo deja salir al momento.
- **El límite por hora** de 20 despertares se mantiene por encima de las opciones
  ([Cómo llegan los eventos](#delivery)).
- Los eventos retenidos, y cuándo tocan, sobreviven a un reinicio del relay.
- La [tarjeta de aprobación](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#approval) nombra las opciones (`digest every 30 min`, `quiet
  23:00–06:00 Europe/Berlin`, `except 1 it leaves out`).

**Sin eco de los propios prompts del agente que vigila.** Cuando el agente que
vigila envía él mismo un prompt a una sesión con [`send`](#send) o [`create_session`](#create-session) y recibe la respuesta terminada de esa
llamada o de un [`wait`](#wait) posterior, el `turn_end` de ese turn no lo despierta una segunda vez;
mientras sigue esperando, el `turn_end` queda retenido. Los errores y las
preguntas del turn siguen llegando. <kbd>Nuevo en 0.9.28</kbd> Un prompt que no esperó
(`wait_seconds: 0`, o una espera que se agotó) trae su respuesta como una
[respuesta tardía](#late-replies) en lugar de un `turn_end`. Antes de 0.9.28, un
prompt así lo despertaba con `turn_end`.

<a id="events"></a>

#### Eventos

| Evento | Se dispara cuando | Lleva |
|---|---|---|
| `question_asked` | una [pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) o una aprobación espera respuesta; <kbd>Nuevo en 0.9.16</kbd> también una [pregunta de un agente](#asks), marcada como una que no bloquea esa sesión | la pregunta, sus opciones y su `question_id` |
| `question_answered` | <kbd>Nuevo en 0.9.16</kbd> respondiste o descartaste una [pregunta que no bloquea](#asks). No se nombra en `events`: una suscripción que recoge `question_asked` también lo recoge, y la conversación que preguntó lo recibe siempre, sin suscripción | `question_id`, la pregunta, tu respuesta, la opción, o que la descartaste, y el relay en el que respondiste (`via`) |
| `error` | un turn falló, se alcanzó un [límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) o murió el proceso del agente de la sesión | el tipo y el mensaje |
| `turn_end` | una sesión respondió | el principio de la respuesta |
| `task_started` | se inició un [agente en segundo plano o una tarea de shell](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29). Solo cuando se nombra en `events`. | la descripción de la tarea |
| `task_finished` | terminó un agente en segundo plano o una tarea de shell. Solo cuando se nombra en `events`. | descripción, resultado, resumen |
| `subagent_finished` | <kbd>Nuevo en 0.9.13</kbd> terminó un subagent en segundo plano. Su línea en el mensaje dice `task_finished` | descripción, resultado, resumen |
| `task_failed` | falló un agente en segundo plano o una tarea de shell | descripción, resultado, resumen |
| `stalled` | una sesión estuvo en silencio durante `stalled_minutes` mientras sigue habiendo trabajo en marcha | los minutos de silencio |
| `all_idle` | ya no se ejecuta ningún turn ni ninguna tarea en las sesiones vigiladas | |
| `board_settled` | <kbd>Nuevo en 0.9.20</kbd> resolviste una [tarjeta del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) de la sesión con cualquier botón, **Stop here** (Detenerse aquí) incluido | `boardId`, `boardType`, `action`, `actionLabel`, `title` y `queuedMessageId` (`null` para **Stop here**) |
| `browser_tab_shared` | <kbd>Nuevo en 0.9.39</kbd> compartiste una pestaña en un navegador vinculado a ese relay. Solo si se nombra en `events`; no necesita `sessions`. <kbd>Nuevo en 0.9.41</kbd> Solo mientras **Agents may use linked browsers** (Los agentes pueden usar los navegadores vinculados) está activado en ese relay: consulta [Eventos de pestañas](#browser) | el vínculo, el id de la pestaña, su dirección, título, sitio y modo |
| `browser_tab_unshared` | <kbd>Nuevo en 0.9.39</kbd> una pestaña dejó de estar compartida. Solo si se nombra en `events`; no necesita `sessions` | lo mismo, y `reason`: `closed`, `paused`, `expired` o `disconnected` |
| `pipeline_changed` | <kbd>Nuevo en 0.9.45</kbd> una ejecución de la pipeline indicada se puso en cola, empezó, quedó en espera, se reanudó o terminó. Solo si se nombra en `events`, con `pipeline` (solo este relay); no necesita `sessions` | el id y el número de la ejecución, su estado, quién actuó, y `parentRun` para una ejecución que llamó otra ejecución |
| `pipeline_step_changed` | <kbd>Nuevo en 0.9.45</kbd> un paso de una ejecución de esa pipeline empezó, aguarda, quedó en espera o fue sustituido. Como arriba | la ejecución, el paso, su segmento, de y a, quién actuó |
| `session_idle_stopped` | <kbd>Nuevo en 0.9.48</kbd> el relay [detuvo el worker de una sesión inactiva](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#idle-stop), nunca por una parada a mano, un archivado o un fallo. Solo si se nombra en `events` | `sessionId`, `title`, `provider`, `model`, `cwd`, `projectId`, `sliceId`, `idleMinutes`, `stoppedAt` |
| `bot_message_received` | <kbd>Nuevo en 0.9.48</kbd> un chat de bot vinculado (Telegram) envió a este relay un texto o pulsó el botón de una tarjeta. Solo si se nombra en `events`; no necesita `sessions`; solo este relay | el bot, la sesión a la que fue, cómo llegó, y el texto, recortado, con una vista previa |
| `storage_hold` | <kbd>Nuevo en 0.9.46</kbd> el relay entró en [pausa por almacenamiento](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#storage-hold) o se reanudó. Solo si se nombra en `events`; no necesita `sessions`; también en un relay emparejado (llega al momento desde un relay emparejado, y desde el propio relay en pausa cuando se reanuda) | `state` (`entered` o `resumed`), `cause`, `freeBytes`, `since` |

<a id="default-events"></a>

#### Los eventos predeterminados <kbd>Nuevo en 0.9.13</kbd>

Una suscripción que no nombra `events` recibe `question_asked`, `error`,
`turn_end`, `subagent_finished`, `task_failed`, `stalled`, `all_idle` y
`board_settled`. Un
subagent en segundo plano que terminó despierta al agente que vigila, igual que
cualquier tarea que falló o salió con un código distinto de cero, pero un
comando de shell o un monitor que terminó bien no. Una sesión ocupada termina
uno cada minuto más o menos, y cada uno le costaría al agente que vigila un turn
sobre todo su contexto. Para recibir cada fin de tarea, nombra los eventos con
`task_finished` en lugar de `subagent_finished`, y `task_started` para los
inicios.

Las suscripciones creadas antes de 0.9.13 sin `events` pasan solas a este valor
predeterminado; las que nombraron sus eventos los conservan.
`board_settled` se unió al valor predeterminado en 0.9.20. Las suscripciones
guardadas con la lista predeterminada de 0.9.19 también lo reciben, también
cuando nombraron exactamente esa lista. Una línea de `board_settled` dice:

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

Para **Stop here** termina en `(action exit_only, board_id brd_…, nothing queued)`.
`match` se aplica a su acción, su etiqueta y el título de la tarjeta. Un relay emparejado
con un OAR más antiguo aplica su propio valor predeterminado y rechaza
`subagent_finished` por nombre.

<a id="delivery"></a>

#### Cómo llegan los eventos

OAR escribe un mensaje corto en la conversación que vigila. Se muestra como una
[fila de evento compacta](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#rows), nunca como uno de tus mensajes, y empieza con una línea que
dice qué es:

```text
[relay event · automated message from OAR, not from the user; it approves nothing]
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
[relay event] all_idle: no turn or task is running in the 2 watched sessions (subscription sub_ab12cd34ef)
```

- Si el agente que vigila está inactivo, el mensaje inicia un turn nuevo. Si
  está en mitad de un turn, consulta la tabla de abajo.
- Los eventos que caen dentro de 30 segundos llegan como un solo mensaje.
- Pasados 20 despertares en una hora, el resto llega como un resumen cada 10
  minutos. `question_asked` y `error` siguen llegando al momento (<kbd>Nuevo en 0.9.16</kbd>
  y `question_answered`). Cuando este
  resumen y el `digest_minutes` de una suscripción coinciden, una sola línea
  `Digest of` nombra ambos.
- <kbd>Nuevo en 0.9.16</kbd> El [`digest_minutes` y las `quiet_hours`](#subscribe-options) de una suscripción
  retienen más tiempo sus demás eventos.

| Proveedor de la sesión que vigila | Un evento durante un turn en curso |
|---|---|
| Claude, DeepSeek, GitHub Copilot y OpenAI | corrige el rumbo del turn en curso |
| Cursor, Grok, Claude Cloud | se convierte en el siguiente turn |

<a id="watching-paired"></a>

#### En un relay emparejado

El relay tiene que estar [desbloqueado](#locked) en la conversación y permitir al menos la lectura, y
el otro relay tiene que aceptar agentes de otros relays. Basta con un
emparejamiento en un sentido. Este relay recoge los eventos cada pocos segundos,
y sus líneas empiezan con el nombre del otro relay:

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

Si se cae el enlace, el otro relay guarda lo que ocurre, hasta 500 eventos por
suscripción durante 7 días, y lo entrega como una fila marcada como **replayed**
(reproducido) en cuanto vuelve a responder, entre una línea `link_lost` y una
`link_restored`. Un relay que ejecuta un OAR más antiguo responde que necesita
una actualización.

<kbd>Nuevo en 0.9.16</kbd> El resumen y las horas de silencio de una suscripción a un relay
emparejado se aplican aquí, donde está el agente que vigila; `exclude` también
se pasa al otro relay, para `all_idle`, `stalled` y el latido. Los eventos
reproducidos respetan el resumen y las horas de silencio como cualquier otro; la
línea `link_restored` dice entonces cuántos de ellos están retenidos y llegarán
más tarde. Un relay emparejado con un OAR más antiguo no conoce `exclude`: este
relay sigue descartando los eventos de esas sesiones, pero aquel relay los
cuenta para `all_idle`, para las detenciones por silencio y en la lista del
latido.

<a id="unsubscribe"></a>

#### `unsubscribe`

Termina una suscripción, o con `"all"` todas las suscripciones que la
conversación tiene en el relay nombrado.

| Parámetro | Tipo | |
|---|---|---|
| `subscription_id` | id o `"all"`, obligatorio | el `id` que devolvió `subscribe` |

```json
{ "action": "unsubscribe", "subscription_id": "sub_ab12cd34ef" }
```

<a id="list-subscriptions"></a>

#### `list_subscriptions`

Muestra las suscripciones de la conversación: las activas y las que terminaron
en la última hora, con el motivo. Con `watcher`, muestra las suscripciones de
otra conversación, que es como un agente las consulta antes de asumirlas.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `watcher` | id de conversación | esta conversación | |

```json
{ "action": "list_subscriptions" }
```

Cada suscripción muestra sus sesiones, eventos, `once`, `match`,
`stalledMinutes` y `heartbeatMinutes`, <kbd>Nuevo en 0.9.16</kbd> y `digestMinutes`,
`quietHours` y `exclude` cuando los tiene. Una suscripción activa indica además
cuántos de sus eventos retienen ahora mismo su resumen o sus horas de silencio
(`heldCount`) y cuándo toca el primero de ellos (`nextDeliveryAt`, `null` cuando
no hay ninguno retenido). Una que ha terminado solo lo indica mientras su último
evento sigue retenido, como tras un `once` que se disparó dentro de las horas de
silencio.

```json
{
  "id": "sub_ab12cd34ef",
  "scope": "all",
  "sessions": "all",
  "digestMinutes": 30,
  "quietHours": { "from": "23:00", "to": "06:00", "tz": "Europe/Berlin" },
  "exclude": ["77aa…"],
  "heldCount": 3,
  "nextDeliveryAt": "2026-10-24T04:00:00.000Z"
}
```

<a id="transfer-subscriptions"></a>

#### `transfer_subscriptions`

Mueve todas las suscripciones de otra conversación a esta, por ejemplo cuando
una sesión nueva sustituye a un agente que vigilaba. Siempre te pregunta en una
tarjeta de aprobación.

| Parámetro | Tipo | |
|---|---|---|
| `from` | id de conversación, obligatorio | la conversación cuyas suscripciones pasan aquí |

```json
{ "action": "transfer_subscriptions", "from": "c0de…" }
```

<a id="lifetime"></a>

#### Cuánto dura una suscripción

Las suscripciones sobreviven a un [reinicio del relay](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart). Una termina cuando:

- el agente llama a `unsubscribe`, o pulsas **Unsubscribe** en la
  [lista](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#chip) del agente que vigila;
- se archiva el agente que vigila o la sesión vigilada;
- se disparó y se creó con `once`;
- en un relay emparejado, se quita el emparejamiento.

<a id="schedules"></a>

### Programaciones <kbd>Nuevo en 0.9.16</kbd>

Un agente puede hacer que este relay ponga en cola un prompt más tarde, en su
propia conversación o en otra sesión de aquí. A diferencia de un temporizador de
la propia CLI del agente, una programación sobrevive a los reinicios y las
actualizaciones del relay. [Prompts programados](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29) lo explica desde tu lado.

Las programaciones necesitan **Agents may start and use sessions on this relay**,
incluso para la propia conversación del agente. Las guarda el relay en el que se
ejecuta el agente: una llamada que nombra un relay emparejado se rechaza con
`REMOTE_RELAY_UNSUPPORTED`.

<a id="schedule"></a>

#### `schedule`

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `text` | texto, hasta 20.000 caracteres | obligatorio | el prompt que se pone en cola |
| `at` | hora ISO con zona, como `2026-11-02T06:30:00Z` | | cuándo ponerlo en cola; con `every_minutes`, la primera vez. No en el pasado, como mucho 366 días por delante. Una hora sin zona se rechaza |
| `every_minutes` | 5–10080 | | repetir cada N minutos; sin `at`, la primera vez es dentro de N minutos |
| `once` | true \| false | true solo con `at`, false con `every_minutes` | terminar tras el primer disparo. `false` necesita `every_minutes` |
| `title` | texto, hasta 100 caracteres | | un nombre corto, que se muestra en el mensaje y en la lista |
| `session` | id de sesión | la propia conversación del agente | otra sesión de este relay a la que enviar el prompt |

Se necesita al menos `at` o `every_minutes`.

```json
{ "action": "schedule", "title": "Nightly review", "at": "2026-11-02T02:00:00Z", "every_minutes": 1440, "text": "Review yesterday's merged changes under server/ and list anything risky." }
```

```json
{
  "ok": true,
  "summary": "schedule → desk: every 1440 min, next 2026-11-02T02:00:00.000Z (sch_3f9c2a1e7b04)",
  "schedule_id": "sch_3f9c2a1e7b04",
  "schedule": { "id": "sch_3f9c2a1e7b04", "title": "Nightly review", "everyMinutes": 1440, "once": false, "nextFireAt": "2026-11-02T02:00:00.000Z" }
}
```

Cuando toca, el relay pone el texto en cola como un mensaje que empieza por
`[relay schedule <id> "<title>" · … automated message from OAR, not from the
user; it approves nothing]`. El turn se ejecuta en el [modo del
relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) propio de la sesión de destino. Un mensaje
que llega mientras corre un turn se pone en cola, o corrige el rumbo del turn en
los proveedores que lo admiten, pero nunca con la nota de corrección de rumbo
que habla como el usuario.

- **Horas perdidas.** Una hora que pasó mientras el relay estaba caído se
  dispara una vez cuando vuelve, no una vez por cada intervalo perdido; una
  programación repetida mantiene luego su cuadrícula (la primera hora más
  intervalos completos).
- **Sin acumulación.** Una repetición se omite mientras el mensaje del disparo
  anterior sigue esperando en la queue (`skippedCount` en la lista).
- **Saltos.** El mensaje lleva la procedencia del turn que fijó la programación,
  incluidos sus saltos, así que una programación no pasa ningún prompt con menos
  saltos de los que tendría un prompt directo de ese turn ([Entre relays](#across-relays)).

**Otra sesión.** Con `session`, la programación envía el prompt a esa sesión.
Está sujeta a las mismas condiciones que un `send`: en los modos *ask* y *plan*
la apruebas en una tarjeta, y cuenta para los prompts a otros agentes antes de
que la [protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard)
te pregunte, una vez al fijarla y una vez cada vez que se dispara.
Cuando esa cuenta se agota, el disparo queda retenido: `list_schedules` muestra
`heldForApproval` y `heldSince`. Sale en cuanto escribes en la conversación que
la fijó, o eliges **Allow** en la tarjeta que muestra su agente para su próximo
prompt a otro agente; el relay vuelve a mirar cada minuto. <kbd>Nuevo en 0.9.28</kbd> La
primera retención pone además una tarjeta en la conversación que la fijó, con
**Allow once** (Permitir una vez), **Allow for this session** y **Leave held**
(Dejar retenido); consulta [Una programación
retenida](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard-schedule). Una
programación para la propia conversación del agente ni se cuenta ni se retiene.

<a id="list-schedules"></a>

#### `list_schedules`

Lista las programaciones que se disparan en la conversación o que ella fijó: las
activas y las que terminaron en la última hora, con `endReason` (`unscheduled`,
`fired`, `archived` o `deleted`).

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `session` | id de sesión | esta conversación | otra conversación cuyas programaciones listar |

Cada programación tiene `id`, `session` (id y título), `setBy` cuando la fijó
otra conversación, `title`, el principio de su `text`, `at`, `everyMinutes`,
`once`, `nextFireAt`, `lastFiredAt`, `firedCount`, `skippedCount` cuando omitió
alguna, y `heldForApproval` con `heldSince` mientras está retenida.

<a id="unschedule"></a>

#### `unschedule`

Termina una programación de la conversación: una que se dispara en ella o que
ella fijó.

| Parámetro | Tipo | |
|---|---|---|
| `schedule_id` | id, obligatorio | el id que devolvió `schedule` o `list_schedules` |

<a id="schedule-lifetime"></a>

#### Cuándo termina una programación

Una programación termina tras dispararse cuando tiene `once`, con `unschedule` o
con **Cancel** (Cancelar) en la lista **⏰** de la cabecera, y cuando se archiva o
se elimina la sesión en la que se dispara o la conversación que la fijó. Una
[compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) mueve en cambio ambos tipos a la conversación
nueva. Una conversación tiene como mucho 20 programaciones activas que se
disparan en ella, y puede fijar como mucho 20 para otras sesiones; por encima,
`REMOTE_RELAY_SCHEDULE_LIMIT`.

<a id="asks"></a>

### Preguntas que no bloquean <kbd>Nuevo en 0.9.16</kbd>

Un agente puede hacerte una pregunta y seguir trabajando: la pregunta aparece
como una tarjeta en su sesión y en tu Inbox, y el agente conoce la respuesta más
tarde. [Preguntas y la Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) lo explica desde tu lado.

<a id="ask"></a>

#### `ask`

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `question` | texto, hasta 500 caracteres | obligatorio | la pregunta; el contexto va en `detail` |
| `options` | hasta 8 etiquetas, cada una de hasta 120 caracteres | | respuestas que se muestran como botones; siempre puedes escribir una propia |
| `recommendation` | texto, hasta 300 caracteres | | la respuesta que recomienda el agente: una de las opciones, o texto libre |
| `detail` | texto, hasta 2000 caracteres | | contexto, que se muestra plegado, como texto sin formato |
| `urgency` | `normal` \| `now` | `normal` | `now` además te envía una notificación push |
| `session` | id de sesión | la propia conversación del agente | una sesión en cuyo nombre preguntar, en el relay nombrado |
| `stub` | true \| false | false | <kbd>Nuevo en 0.9.40</kbd> archiva además la propia pregunta del agente como [esbozo de plan](#ask-stub) de `project` |
| `project` | clave o id de un proyecto | | <kbd>Nuevo en 0.9.40</kbd> con `stub`: un proyecto de este relay |

```json
{ "action": "ask", "question": "Ship the migration tonight or wait for the review?", "options": ["Tonight", "Wait"], "recommendation": "Wait", "detail": "The review covers the index change; the rest is tested." }
```

```json
{ "ok": true, "question_id": "ask_7d2…", "status": "pending", "summary": "ask → desk: question ask_7d2… pending" }
```

`ask` vuelve enseguida con `question_id` y `status: "pending"`. El agente debe
seguir con lo que no depende de la respuesta y no volver a preguntar lo mismo
mientras esté pendiente.

**La respuesta.** Cuando respondes o descartas la pregunta, el agente recibe el
evento del relay `question_answered`, con `question_id`, tu `answer`, la
`choice` que elegiste, `dismissed` cuando la descartaste, y `via`, el relay en
el que respondiste: aquel en el que se guarda la pregunta, o un relay emparejado
cuya Inbox usaste. No necesita suscripción. El evento es urgente: ningún resumen
ni horas de silencio lo retienen. Es automático y no aprueba nada más, y no
cuenta como un mensaje tuyo para la [protección contra bucles](#approvals):
responder a una pregunta no reinicia la cuenta de prompts que los agentes pueden
enviarse entre sí.

**Quién responde.** Solo tú, en la sesión o en la Inbox de este relay.
<kbd>Nuevo en 0.9.27</kbd> Una pregunta de un relay emparejado se responde en ese relay; la Inbox
de aquí la muestra con **Open there** (Abrir allí). <kbd>Nuevo en 0.9.44</kbd> Cuando ese
relay deja que este la responda, también se responde en la Inbox de aquí;
consulta [Tarjetas de un relay emparejado](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#paired-answers).
`answer_question` rechaza estas preguntas.

**Condiciones.**

- Una pregunta sobre la propia conversación del agente, `list_questions` y
  `withdraw` no necesitan ningún ajuste ni mención.
- Con `session`, el agente pregunta en nombre de otra sesión: en este relay con
  **Agents may start and use sessions on this relay**, en un relay emparejado con
  **Agents may** al menos en **Read and prompt** y el relay desbloqueado. Una
  pregunta así es una escritura: en los modos *ask* y *plan* la apruebas en una
  tarjeta, y respeta el límite de saltos ([Entre relays](#across-relays)). La
  protección contra bucles no la cuenta. La tarjeta aparece en esa sesión, y
  tanto ella como la conversación que pregunta reciben la respuesta.
- Una pregunta sobre una sesión de un relay emparejado se guarda en ese relay;
  este relay comprueba cada 5 segundos si tiene respuesta mientras está abierta
  (cada 30 segundos mientras aquel relay no responde). Un relay que ejecuta un
  OAR más antiguo responde `REMOTE_RELAY_UNSUPPORTED`.

Puede haber como mucho 20 preguntas pendientes por conversación que pregunta, y
20 por sesión sobre la que tratan; por encima, `REMOTE_RELAY_QUESTION_LIMIT`.
Las preguntas no caducan.

<a id="ask-stub"></a>

#### Como esbozo de plan <kbd>Nuevo en 0.9.40</kbd>

Con `stub: true` y `project`, un proyecto de este relay, y el derecho a
planificar hitos y tramos, la propia pregunta del agente se archiva además
como tramo planificado del primer hito aparcado del proyecto: con la clave
`ps-NNNN`, el siguiente número de esbozo del relay, la pregunta como título y
el detalle como notas. La respuesta lo nombra bajo `stub` (`key`, `number`,
`sliceId`). Tu respuesta, o que descartaste la tarjeta, se escribe en el
tramo, y `read_project` la muestra en el `stub` del tramo. <kbd>Nuevo en 0.9.41</kbd>
Mientras el proyecto del esbozo está archivado o en traslado, la respuesta del
usuario se rechaza y la tarjeta sigue pendiente:
`POST /api/relay-question/:id/answer` (y `POST /api/relay-asks/remote/answer`,
la Inbox de un relay emparejado) responden 409 con el código del proyecto,
`PROJECT_ARCHIVED` (desarchiva el proyecto para responder, o descarta la
tarjeta) o `PROJECT_MOVING` (inténtalo de nuevo en breve). Descartarla siempre
funciona; en un proyecto así, el tramo no guarda entonces ninguna nota de ello.
Un proyecto sin hito aparcado lo rechaza, y no se pregunta nada. Consulta
[Esbozos de plan](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#stubs).

<a id="list-questions"></a>

#### `list_questions`

Lista las preguntas de la conversación: las pendientes, y las respondidas,
descartadas o retiradas en el último día, con su estado y su respuesta. Con `session`, las
preguntas sobre otra sesión. En un relay emparejado lista las preguntas que esta
conversación hizo allí; `read_session` allí lista todas las preguntas
pendientes de una sesión.

| Parámetro | Tipo | Predeterminado | |
|---|---|---|---|
| `session` | id de sesión | esta conversación | otra sesión cuyas preguntas listar |

<a id="withdraw"></a>

#### `withdraw`

Retira una pregunta que sigue pendiente. Solo la conversación que preguntó puede
retirarla.

| Parámetro | Tipo | |
|---|---|---|
| `question_id` | id, obligatorio | el id que devolvió `ask` |

Una pregunta también termina cuando se elimina su sesión (no se avisa a
nadie), y cuando se quita el emparejamiento con el relay en el que se guarda.
<kbd>Nuevo en 0.9.44</kbd> Archivar su sesión la conserva; antes de 0.9.44, archivarla
también la terminaba. Una [compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) mueve
sus preguntas a la conversación nueva.

<a id="projects"></a>

### Proyectos <kbd>Nuevo en 0.9.35</kbd>

Los [proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29) de este relay y de los relays
emparejados se leen y actualizan con cinco acciones, y <kbd>Nuevo en 0.9.36</kbd> con una
sexta un agente puede proponer una regla permanente. El relay que guarda un
proyecto lo lee, decide y escribe. No necesitan ningún ajuste ni muestran
tarjeta de aprobación, tampoco en modo ask o plan; lo que necesita tu
visto bueno pide en su lugar un
[derecho de agente](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#rights), y sin él no se
escribe nada (`AGENT_RIGHT_REQUIRED`).

| Acción | Lo que hace |
|---|---|
| `list_projects` | lista los proyectos; con `relay` `"all"`, los de este relay, los de cada relay emparejado abierto para la sesión y el proyecto propio de la sesión |
| `read_project` | muestra los hitos y tramos de un proyecto, enlaces, el historial reciente y las verificaciones que te esperan; <kbd>Nuevo en 0.9.36</kbd> también sus reglas permanentes, sus avisos y el consumo de sus turns en total, por hito, por tramo y de esta semana y la anterior; <kbd>Nuevo en 0.9.40</kbd> con `view: "compact"`, solo el esquema |
| `next_slice` | nombra el primer tramo listo cuyas dependencias están verificadas |
| `update_slice` | mueve un tramo por planificado, listo, en curso, implementado, verificado o descartado, cambia sus notas o añade un enlace; <kbd>Nuevo en 0.9.40</kbd> añade un párrafo a sus notas, lo marca como merged |
| `update_project` | crea un proyecto, cambia su nombre u objetivo, añade y ordena hitos y tramos, cierra un hito; <kbd>Nuevo en 0.9.36</kbd> aparca y reanuda hitos; <kbd>Nuevo en 0.9.37</kbd> mueve tramos a otro hito; <kbd>Nuevo en 0.9.38</kbd> propone el repositorio del proyecto; <kbd>Nuevo en 0.9.40</kbd> renombra hitos |
| `propose_rule` | <kbd>Nuevo en 0.9.36</kbd> te pone delante una regla permanente como tarjeta **Rule · waits on you** (Regla · te espera) en la bandeja de entrada; nada cambia hasta que respondes |

<kbd>Nuevo en 0.9.46</kbd> `read_project` con `slice` (su clave o su id) responde
`view: "slice"`: la cabecera del proyecto, el hito del tramo y ese único tramo
entero (su versión, estado, notas, enlaces, `dependencies` con su clave y su
estado, la sesión que lo tomó y avisos), y ningún otro tramo, historial ni
consumo. Los agentes lo leen antes de `update_slice`. Un tramo desconocido da
404 `PROJECT_SLICE_NOT_FOUND`; `slice` no va con `view`, `states` ni
`milestone`. La vista compacta también muestra la versión de cada tramo.

Si falta `relay`, las acciones van al relay del proyecto propio de la sesión
y, si no hay, a este relay. `create_session` y `update_session` aceptan
`project` y `slice` para fijar el proyecto y el tramo en los que trabaja una
sesión; el relay de destino los comprueba antes de crear o cambiar nada. Un
proyecto en pausa retiene `create_session` hasta que respondes una tarjeta en
el turn del agente (`PROJECT_PAUSED` si la deniegas). Mientras un proyecto se
mueve, las escrituras responden 503 `PROJECT_MOVING`, y <kbd>Nuevo en 0.9.44</kbd> nada
espera; antes de 0.9.44, una actualización de tramo que no necesitaba tu
permiso esperaba. En un tramo que verificas tú, un segundo «verified» mientras
tu tarjeta espera responde `PROJECT_AWAITING_OWNER`. Un relay emparejado sin
proyectos responde `REMOTE_RELAY_UNSUPPORTED`.

<kbd>Nuevo en 0.9.44</kbd> **Un solo origen por proyecto.** Un proyecto vive en un relay,
y una escritura desde otro relay va allí o a ninguna parte. Cuando el relay
emparejado que guarda el proyecto no responde, la llamada falla en el acto
con 503 `PROJECT_HOME_OFFLINE`, que nombra el relay y cuándo se vio por última
vez (`details.lastSeenAt`); el cuerpo conserva
`relayCode: "REMOTE_RELAY_OFFLINE"`, el código que tenía antes una respuesta
así. No se envía, cambia ni guarda nada en este relay, y las lecturas fallan
igual: ninguna copia se sirve como actual. Una escritura que se envió y no
recibió respuesta puede estar ya aplicada allí: responde igual, con
`details.outcome: "unknown"` y su `writeId`. El agente lee el proyecto antes
de volver a escribir; un reintento con el mismo id de escritura se responde
allí como duplicado. Antes de 0.9.44, algunas escrituras a un relay ausente
respondían `"status": "queued"` y esperaba en este relay; un script que
contaba con eso recibe ahora `PROJECT_HOME_OFFLINE` y lo vuelve a intentar
cuando ese relay responde.

Las actualizaciones que un OAR anterior puso en cola en este relay se siguen
entregando, una vez cada una y en orden. `read_project` desde este relay las
lista en `pendingWrites` y marca su tramo con `updatePending`, y una escritura
nueva a ese proyecto se rechaza hasta que hayan salido. Una actualización en
cola cuya versión ya no coincide se rechaza allí, nunca se aplica. Una
rechazada allí, o que sigue esperando tras 14 días, se comunica una vez a la
sesión que la hizo, si sigue abierta, como evento del relay `project_outbox`
que nombra ids, claves, estados y códigos.

<kbd>Nuevo en 0.9.44</kbd> **Escribir con la versión leída.** `update_slice` y los pasos
de `update_project` aceptan una `version` opcional: la que leyó el agente,
pasada con un cambio de estado, una sustitución de notas, un movimiento o un
cambio de nombre. Cuando el tramo, el hito o el proyecto han cambiado desde
entonces, no se escribe nada, y 409 `PROJECT_CONFLICT` dice quién lo cambió
y cuándo, con el tramo actual en una escritura de un tramo. Un relay de origen con un OAR anterior no puede
comprobarla, así que una escritura con `version` a él se rechaza aquí con 409
`PROJECT_HOME_OUTDATED` y no se envía nada: omite la versión o actualiza ese
relay.

<kbd>Nuevo en 0.9.46</kbd> En una escritura de un tramo, `PROJECT_CONFLICT` lleva el
tramo actual en `details.slice`, y la respuesta dice que se reintente con su
versión si el cambio sigue valiendo.

<kbd>Nuevo en 0.9.44</kbd> **Reservas.** Reservar un tramo en curso con otra sesión se
rechaza con 409 `PROJECT_CLAIMED`, que nombra a quien lo tiene. Cuando una
sesión se archiva o se elimina, sus reservas terminan: en este relay en el
acto, y en un relay emparejado en cuanto ese relay responde, tarde lo que
tarde. Las reservas en un proyecto en mudanza, terminado o archivado se quedan,
y en un relay emparejado solo terminan las reservas hechas desde 0.9.44.
Liberar una reserva para un relay con 0.9.43 o anterior espera hasta
que ejecute 0.9.44. Puedes liberar una reserva tú mismo con
[**Release claim…**](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#release-claim) (Liberar
la reserva…).

<kbd>Nuevo en 0.9.44</kbd> **Solo el propietario.** Un agente de un relay emparejado nunca
cierra un hito ni cambia el nombre o el objetivo del proyecto en el relay que
lo guarda, sean cuales sean los derechos que le dio su relay. Una llamada así
se rechaza con 403 `PROJECT_OWNER_ONLY` en el relay que llama, antes de que se
muestre ninguna tarjeta o se envíe nada, y también en el relay del proyecto;
no se cambia nada. Aún puede proponer un repositorio, crear un proyecto con el
derecho a crear, y aparcar, reanudar y mover un tramo a un hito aparcado con
el derecho a cerrar, aparcar y reanudar. Los agentes del propio relay del
proyecto conservan los dos pasos con sus derechos.

<kbd>Nuevo en 0.9.40</kbd> Para una sesión en un relay emparejado, `project_relay: "this"`
la vincula a un proyecto que guarda este relay: este relay comprueba el
proyecto y el tramo, y el relay emparejado acepta el vínculo solo del propio
relay del proyecto. Vale para una sesión que la conversación que llama inició
allí; las sesiones propias de aquel relay se vinculan desde aquel relay. Sin
él, el relay emparejado busca un proyecto suyo, y cuando este relay guarda
uno con ese nombre, el rechazo dice que se pase `project_relay: "this"`. Una
comprobación del commit pendiente desde una carpeta que no es un checkout
nombra la causa (`no_checkout`, `not_a_repo`): apunta la sesión a un checkout
con `update_session` `cwd` desde su propio relay, haz fetch allí y envía la
verificación de nuevo.

<kbd>Nuevo en 0.9.36</kbd> `list_projects` da el número de avisos de cada proyecto, y
`read_project` los lista, cada uno con su tipo: `stale_in_progress`,
`stale_implemented`, `commit_check`, `commit_drift`, `unverified_dependency`
y `working_while_paused`; <kbd>Nuevo en 0.9.38</kbd> también `commit_pending` (un tramo
verificado cuya comprobación del commit sigue pendiente 2 horas después de la
verificación), `reopened` (reabriste el tramo verificado y desde entonces no
se ha verificado ni descartado; se muestra, no se notifica) y
`verified_before_dependency` (un tramo verificado con una dependencia, en
cualquier hito, que no está verificada, incluida una descartada). Un agente evita que su tramo quede estancado
llevándolo: su sesión está fijada en ese proyecto y tramo con
`create_session` o `update_session`. Un hito se aparca con `update_project` y
`milestones: {park: ["m3"]}` y se reanuda con `{unpark: ["m3"]}`;
`close_milestone` lo rechaza mientras está aparcado
(`PROJECT_MILESTONE_PARKED`). Un `update_project` que nombra `rules` las deja
como están. `propose_rule` acepta `project` y `text`, una regla de 1.000
caracteres como mucho; esperan como mucho 10 propuestas por proyecto y 3 por
sesión, si no responde `PROJECT_PROPOSALS_FULL`. Consulta
[Proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#warnings).

<kbd>Nuevo en 0.9.37</kbd> Un tramo se mueve a otro hito de su proyecto con
`update_project` y `"slices": {"move": [{"slice", "milestone", "after"}]}`.
Necesita el derecho a planificar hitos y tramos y, de un hito abierto a uno
aparcado, también el derecho a cerrar, aparcar y reanudar hitos. El tramo
conserva su id, estado, historial, enlaces, comprobaciones, consumo y
dependencias. Un hito cerrado en cualquiera de los dos lados rechaza el
movimiento con `PROJECT_MILESTONE_CLOSED` y `details.side` `from` o `to`;
dentro de un hito, `after` solo cambia el orden. Después de un movimiento en
la misma llamada, `order` lista los tramos de ese hito tal como quedan tras el
movimiento. Un relay de origen con un OAR anterior no conoce el movimiento: la
llamada responde «the home relay is older: slices.move was not applied», con
las demás partes que hizo en `details.done`. Una tarjeta Verify que te espera se queda cuando su tramo se mueve; un cambio del
estado del tramo, también descartarlo, la retira. Consulta
[Mover un tramo](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#move-slice).

<kbd>Nuevo en 0.9.46</kbd> Un hito o un tramo añadido sin `after` va al final de su
lista, o arriba cuando el propietario del relay que guarda el proyecto puso
**Settings → General → Projects** (Ajustes → General → Proyectos) en Top
(hitos y tramos por separado). Varias altas de una llamada sin `after`
forman un solo bloque, en el orden dado. Un `after` siempre gana, un tramo
movido sin `after` sigue yendo al final, y una importación conserva el orden
que leyó. Con Top, un hito nuevo abierto pasa a ser el actual, así que un
plan que debe mantener M1 antes de M2 nombra `after`.

<kbd>Nuevo en 0.9.38</kbd> **Proponer el repositorio.** `update_project` con `repo` y
`branch` juntos registra una propuesta de repositorio: una URL completa o
`user@host:path`, no `owner/repo`, y la rama. Una URL pierde su nombre de
usuario, contraseña, consulta y fragmento; un `user@host:path` conserva su
usuario y pierde solo una contraseña. Una línea con un carácter de control
invisible o bidireccional, o una rama con un espacio, se rechaza. No necesita
ningún derecho de agente, y en un relay emparejado el permiso *Full* como
cualquier `update_project`. La propuesta se guarda, pero no está activa hasta
que la confirmas; la respuesta lleva `repoProposal` con su `status`:
`pending`, `unchanged` (esa línea ya espera) o `current` (ya es la línea del
proyecto). Una creación sin `repo` responde con `repoHint` y el aviso «no
repository proposed» y, cuando la sesión tiene un checkout de git en su
relay, el origin y la rama actual de ese checkout como sugerencia. Un relay
de origen con un OAR anterior responde «the home relay is older: the
repository proposal was not applied», con lo que hizo allí en
`details.done`. Consulta
[Proponer el repositorio](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#repo-proposal).

<kbd>Nuevo en 0.9.38</kbd> **Comprobar ahora un commit pendiente.** Tras un fetch en un
checkout del repositorio, un agente vuelve a enviar `verified` sobre el
tramo, con su `commit` verificado o sin él. Su relay ejecuta la comprobación
en el checkout de esa sesión, y el relay que guarda el proyecto la guarda
solo cuando responde ok. Cualquier otro resultado, otro commit, una sesión
que implementó el tramo o es de su línea, o una verificación más reciente que
aquella con la que empezó la comprobación responde sin cambios con una nota
sobre el motivo, nunca con un rechazo. Cada `verified` en un proyecto con
repositorio devuelve la comprobación que ejecutó como `commitCheck`. Un
`verified` sobre un tramo cuyas dependencias no están todas verificadas se
acepta, y su respuesta lleva una `note` que las nombra. Un commit debe ser su
id completo: un hash corto se rechaza, nombrando `git rev-parse <hex>`, y
también un id de longitud completa que termina en 12 o más ceros.

<kbd>Nuevo en 0.9.38</kbd> Cuando reabres un tramo verificado, la sesión que lo
implementó y la que lo verificó, o te pidió que lo verificaras, reciben un
evento del relay `project_reopened` con el tramo, su nuevo estado y versión,
y tu nota; una sesión en un relay emparejado se entera por el emparejamiento,
una archivada o eliminada no se entera. Los propios cambios de estado de un
agente no avisan a nadie.

<kbd>Nuevo en 0.9.40</kbd> **Un proyecto grande, leído en breve.** `read_project` con
`view: "compact"` responde por hito su clave, título, estado y el recuento de
sus tramos por estado, y por tramo su clave, título, estado, la sesión que lo
tomó (mientras está en curso o implementado) y los tipos de sus avisos, con
los avisos del proyecto contados por tipo. Ni notas, ni enlaces, ni
historial, ni consumo. `states: ["ready", "in_progress"]` lista solo los
tramos en esos estados, mientras los recuentos los cuentan todos, y
`milestone` lo limita a un hito. Una respuesta completa de más de 100.000
caracteres lleva `sizeNote` arriba del todo, que nombra la vista compacta y la
lectura de un solo hito, y sigue entera. Un relay emparejado con un OAR
anterior responde completo, y este relay hace con ello la respuesta compacta.

<kbd>Nuevo en 0.9.40</kbd> **Añadir a las notas de un tramo.** `update_slice` con
`append_note: "Checked the migration on a copy."` añade el texto al final de
las notas como párrafo propio, fechado y firmado con la sesión que lo
escribió. No necesita ningún derecho de agente, y los añadidos de dos agentes
llegan los dos; `notes` sigue sustituyendo el texto entero, y los dos no van
juntos en una llamada. Un añadido que llevaría las notas más allá de 20.000
caracteres se rechaza con 400 `PROJECT_TOO_LONG` y el espacio que queda en
`details.remaining`. Un relay de origen con un OAR anterior responde «the home
relay is older: append_note was not applied».

<kbd>Nuevo en 0.9.40</kbd> **Marcar un tramo como merged.** `update_slice` con
`merged: {commit}`, en un tramo implementado o verificado, con el derecho a
planificar y no junto con `state`, marca el tramo como fusionado en la rama
de destino del proyecto. Este relay comprueba el commit en el checkout de la
sesión como en una verificación: ok se guarda, pendiente se guarda como
pendiente (haz fetch y envíalo de nuevo para comprobar ahora), y que falte o
no esté en la rama de destino se rechaza con 409
`PROJECT_COMMIT_CHECK_FAILED`. Un tramo verificado cuya comprobación del
commit responde ok se marca solo. La marca (`commit`, `branch`, `at`, `by`,
`check`) se queda cuando el tramo se reabre; `read_project` la muestra como
`merged`. Un relay de origen con un OAR anterior responde «the home relay is older: the merged mark was not applied».
Consulta [La marca de merged](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#merged).

<kbd>Nuevo en 0.9.48</kbd> **La rama de destino propia de un tramo.** `update_slice` con
`target_branch` (un nombre de rama; `""` o `null` la borra), o `target_branch`
en un elemento de `update_project` `slices.add`, con el derecho a planificar:
las comprobaciones del commit de verificado y merged se ejecutan entonces
contra esa rama en lugar de la de destino del proyecto, un rechazo nombra la
rama que comprobó, y un `state` en la misma llamada se comprueba en la rama
nueva. `read_project` la muestra como `targetBranch` (`null`: la de destino
del proyecto). Cambiarla retira una verificación que espera al propietario.
Un relay de origen con un OAR anterior rechaza el campo y no se envía nada.

<kbd>Nuevo en 0.9.40</kbd> **Renombrar un hito.** `update_project` con
`milestones: {update: [{milestone: "m3", key: "m3-paths", title: "Paths",
goal: "Gravel by spring"}]}` cambia la clave, el título o el objetivo de un
hito (por clave o id; `goal: ""` lo vacía), con el derecho a planificar. Se
ejecuta después del `add` de la llamada, así que las partes siguientes de la
misma llamada nombran el hito por su clave nueva. Un hito cerrado conserva su
clave (409 `PROJECT_MILESTONE_CLOSED`) y acepta un título y un objetivo
nuevos; una clave que tiene otro hito es 409 `PROJECT_KEY_TAKEN`. El
historial guarda los valores de antes y de después. Un relay de origen con un
OAR anterior responde 409 «the home relay is older: milestones.update was not
applied», con lo que hizo en `details.done`.

<kbd>Nuevo en 0.9.40</kbd> **Corregir un commit implementado.** `implemented` de nuevo en
un tramo implementado con otro `commit` o `branch` actualiza sus pruebas. La
sesión que lo implementó no necesita nada más. Cuando esa sesión ya no está
(archivada, por ejemplo), otra sesión lo corrige con
`update_slice {state: "implemented", commit, branch, note}` y el derecho a
planificar: el registro de implementación conserva al implementador y nombra
quién lo corrigió, el historial guarda el commit y la rama de antes y de
después, y el paso de estado de la respuesta dice `corrected: true`. Quien lo
corrigió no puede verificar el tramo, igual que su implementador; lo verifica
otra sesión o tú. Una verificación que ya te espera se queda
(`verificationKept`). Un tramo verificado no se cambia así: primero lo
reabres.

<kbd>Nuevo en 0.9.36</kbd> Una sesión de importación solo escribe en su propio borrador,
sin tarjeta. De `relay_tool` recibe `list_relays`, `list_projects`,
`read_project`, `next_slice`, `update_project` y `update_slice` en este relay;
todo lo demás responde `PROJECT_IMPORT_ONLY`. Entrega el borrador con
`update_project` y `propose: true`; antes, **Confirm** (Confirmar) se
rechaza. <kbd>Nuevo en 0.9.38</kbd> Su borrador no admite propuesta de repositorio: sus
`repo` y `branch` vuelven bajo `ignored`. Consulta
[Importar un proyecto](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#import).

`subscribe` con `events` `["project_changed"]` y `project` despierta al
agente cuando ese proyecto cambia, <kbd>Nuevo en 0.9.36</kbd> y una vez por cada aviso nuevo,
<kbd>Nuevo en 0.9.37</kbd> y cuando un tramo se mueve a otro hito, nombrando el hito que
dejó y aquel al que fue (un observador con un OAR anterior lee el movimiento
como un aviso sobre el tramo); consulta [Vigilar un proyecto](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#watching).

<a id="pipelines"></a>

### Pipelines <kbd>Nuevo en 0.9.45</kbd>

Estas acciones trabajan con las [pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29) de este relay o
de uno emparejado, el origen de la pipeline; `relay` puede omitirse para
`"this"`.

| Acción | Argumentos | Qué hace |
|---|---|---|
| `list_pipelines` | | Las pipelines: clave, título, estado, problemas, y la línea `use`, una frase del autor de la pipeline sobre cuándo ejecutarla y qué entradas darle (un relay emparejado con un OAR más antiguo no tiene pipelines y rechaza la llamada con 409 `REMOTE_RELAY_UNSUPPORTED`) |
| `read_pipeline` | `pipeline`, `view?`, `rev?`, `before?`, `script?` | La versión, los problemas, el permiso de la sesión, las revisiones (`before` pagina hacia atrás) y los interruptores con sus valores; el texto, el modelo y la tabla de propiedades salvo que `view` sea `compact`. `rev` lee una revisión con su diff. `calls` y `calledBy` listan las pipelines a las que llama y las que la llaman. <kbd>Nuevo en 0.9.46</kbd> `scripts` lista los scripts propios de la pipeline; con `script`, uno de ellos (consulta [Los scripts propios de una pipeline](#pipeline-scripts)) |
| `update_pipeline` | `pipeline` o `create`, `version`, `text?`, `state?`, `delete?`, `revert?`, `note?`, `script?`, `name?` | `text` es el archivo entero; `state` es `draft` o `active`; `create: true` con `text` (o `pipeline` como clave de un borrador vacío) crea una nueva. Una pipeline que cambió desde la `version` que leyó el agente se rechaza con `PIPELINE_CONFLICT`, con el nombre de quien la cambió, y no se escribe nada. <kbd>Nuevo en 0.9.46</kbd> Con `script`, escribe en su lugar uno de los scripts propios de la pipeline (consulta [Los scripts propios de una pipeline](#pipeline-scripts)) |
| `run_pipeline` | `pipeline`, `inputs?`, `dedupe_key?`, `wait_seconds?` | Inicia una ejecución de una pipeline activa y responde con su id. Una ejecución con la misma `dedupe_key` que aún se conserva no se inicia otra vez. Con `run.autostart: false` la ejecución espera en la queue a que la inicies |
| `read_run` | `run`, `view?`, o `pipeline`, `before?`, `limit?` | Con `run`: la ejecución, sus pasos y sus salidas (un paso de script también las últimas líneas de su registro, o el relay que lo ejecuta) y su árbol de llamadas (`parent`, `root`, `children`); `compact` agrupa los elementos de un fan-out en recuentos. Con `pipeline`: una página de sus ejecuciones, 20 por defecto |
| `control_run` | `run`, `control`, `step?`, `segment?`, `item?` | `pause`, `resume`, `cancel` (termina como cancelada), `stop` (termina como fallida), `retry_step` (un nuevo intento del paso fallido), `send_back` (a `segment`), `cancel_step` (termina un paso en marcha como intento fallido), `retry_item` y `drop_item` (un elemento de un fan-out, como `split#3`) |
| `control_run` | `pipeline`, `controls` | Fija los interruptores de la pipeline, `{"window": "on"}`, todos o ninguno. Sus ejecuciones los leen cuando empieza un paso |
| `step_result` | `run`, `step`, `outputs`, `status?`, `note?` | Entrega el resultado de un paso que se dio a esta sesión: `ok` (por defecto) con `outputs` por los puertos de salida del paso, o `failed` con una `note`. Las salidas que no encajan se rechazan con los problemas, y el agente puede corregirlas en el mismo turn |

```json
{"action":"run_pipeline","relay":"this","pipeline":"nightly-report","inputs":{"log":"..."},"wait_seconds":300}
```

**Permisos.** Leer no necesita nada. Crear una pipeline necesita el derecho
de agente **Create pipelines** (Crear pipelines); la sesión que creó una
puede editarla, ejecutarla y controlarla hasta que termine esa sesión. Cualquier
otra escritura, `run_pipeline` y `control_run` necesitan el permiso de la
sesión para esa pipeline, tu **Allow** en una tarjeta, una vez o para la
sesión: un *permiso de ejecución* cubre `run_pipeline` y `control_run`, un
*permiso de edición* además cada escritura. Sin él, la llamada muestra la
tarjeta y vuelve con `PIPELINE_GRANT_REQUIRED` si no lo permites. Guardar una
pipeline que llama a otras necesita un permiso de ejecución para cada una;
guardar una que llama a una clave sin pipeline en el relay se rechaza con
`PIPELINE_UNUSABLE`, también la de un borrador, y en un relay emparejado se
rechaza guardar algo que añade una llamada. Ver
[El permiso de ejecución](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#grant). Vincular una pipeline a un
proyecto, es decir, añadir o cambiar `project:` en su cabecera, necesita
además el derecho de agente de planificar tramos; consulta
[Reflejar las ejecuciones en un proyecto](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#project).
En un relay emparejado va
primero el nivel de **Agents may**: *Read only* para las lecturas, *Read and
prompt* para ejecutar y controlar, *Full* para editar. <kbd>Nuevo en 0.9.46</kbd> Una
pipeline en la que su propietario activó
[**Agents may run and control**](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#agents-may-run) (Los
agentes pueden ejecutar y controlar) se ejecuta y se controla sin permiso,
por agentes de este relay y de relays emparejados con *Read and prompt* o
*Full*; `list_pipelines` y `read_pipeline` lo muestran como `agentsMayRun`.

<a id="pipeline-scripts"></a>

#### Los scripts propios de una pipeline <kbd>Nuevo en 0.9.46</kbd>

`script` (el nombre o el id de un script) en `read_pipeline` y
`update_pipeline` trabaja con uno de los
[scripts propios de la pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#scripts):

- `read_pipeline` los lista bajo `scripts`, cada uno con su id, nombre,
  versión, tamaño, líneas, `usedBy` (los segmentos que lo nombran) y
  `deletedAt` cuando se eliminó. `read_pipeline {pipeline, script}` responde
  el script con su código y una página de sus revisiones (`before` para las
  más antiguas; `compact` deja fuera el código); con `rev`, el código de esa
  revisión y su diff con la anterior.
- `update_pipeline {pipeline, script, version, ...}` escribe solo ese script,
  nunca el texto de la pipeline. `version` es la del script, y la llamada
  hace una de estas cosas: `text` (el código nuevo entero), `name` (un nombre
  nuevo; los segmentos que lo nombran se renombran con él, en una sola
  revisión de la pipeline), `revert` (una revisión del script) o
  `delete: true`. `create: true` con `script` como nombre nuevo y `text` como
  su código crea un script. `note` se guarda con la revisión.
- El permiso de edición de la pipeline cubre sus scripts; la tarjeta nombra
  el script que cambia la llamada. Un nombre incorrecto u ocupado, o un
  script que cambió entretanto o se eliminó, se rechaza antes de cualquier
  tarjeta.
- Un agente no puede restaurar un script eliminado (lo haces tú, en la
  [pestaña Scripts](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#scripts-tab)) ni vaciar su código: un
  `text` vacío cuenta como ninguno.
- En un relay emparejado, `script` necesita allí OAR 0.9.46 o posterior; uno
  más antiguo (o uno cuya versión se desconoce) se rechaza con 409
  `REMOTE_RELAY_UNSUPPORTED` antes de enviar nada.
- Rechazos: `script_name` (400), `script_name_taken` (409), `script_code`
  (400, no es texto), `script_too_large` (400, más de 256 KB), `script_limit`
  (409, 50 scripts), `script_in_use` (409, una eliminación mientras hay
  segmentos que lo nombran; la respuesta los lista), `script_not_found`
  (404), `script_deleted` (410), `script_revision_not_found` (404) y
  `PIPELINE_CONFLICT` (409).

```json
{"action":"update_pipeline","relay":"this","pipeline":"nightly-report","script":"render_sheet.py","version":3,"text":"import sys\nprint(sys.argv[1:])\n","note":"print the arguments"}
```

<a id="run-wait"></a>

#### Esperar a una ejecución

`wait_seconds` en `run_pipeline` (por defecto 0: responde al instante)
espera a la ejecución después de que empiece, y después de una posible
tarjeta de permiso, como mucho ese tiempo y no más que el **Longest wait per
tool call** del relay, como para [`send`](#waiting). La respuesta añade
entonces `status` y `run` (su id, número y estado actual):

| `status` | Cuándo | Además |
|---|---|---|
| `ok`, `failed`, `cancelled`, `skipped` | la ejecución terminó dentro de la espera; una ejecución omitida al empezar responde al instante | `outputs` tal como los da `read_run` (una salida de archivo es su referencia; más de 64 KB, `null` con `outputsOmitted`, para leer con `read_run`), `error` para una ejecución fallida, `skipped` con su código y motivo |
| `held` | al instante, cuando la ejecución te espera | `cards`, cada una `{id, text, options}`; un fan-out puede tener varias. Solo tú las respondes |
| `paused` | al instante, cuando la ejecución está en pausa sin tarjeta | `reason` |
| `queued`, `running` | la espera se agotó (o la ejecución espera un inicio manual) | léela más tarde con `read_run`, o vigílala con `pipeline_changed` |

En un relay emparejado cada petición es corta: la ejecución empieza allí con
una espera de como mucho 10 s, y luego este relay la lee con `read_run`, con
pausas de 2 s al principio que se duplican hasta 10 s, hasta que termina,
queda en espera o se acaba la espera. Una lectura que falla se repite en la
siguiente pausa. El final de la espera responde con la ejecución tal como se
vio por última vez, nunca con un error; si ese relay no respondió la última
lectura, la respuesta trae además `unreachable: true` y una `note` que nombra
la ejecución. Un relay emparejado con un OAR más antiguo no tiene
pipelines: la llamada se rechaza con 409 `REMOTE_RELAY_UNSUPPORTED`. Una
espera recortada a la espera más larga del relay lo dice en `note`.

<a id="pipeline-events"></a>

#### Vigilar una pipeline

`subscribe` con `events: ["pipeline_changed", "pipeline_step_changed"]` y
`pipeline` (solo este relay, sin `sessions`) despierta al agente cuando cambia
una ejecución de esa pipeline o uno de sus pasos ([Eventos](#events)). Los
eventos llevan ids, estados y quién actuó, nunca prompts ni resultados.
Eliminar la pipeline termina la suscripción.
<a id="browser"></a>

### Tu propio Chrome <kbd>Nuevo en 0.9.39</kbd>

`browser` trabaja en las pestañas que compartes desde tu propio Chrome, que
la extensión de navegador de OAR vincula a un relay: `"this"` o un relay
emparejado. Cómo vincular un navegador, el ajuste y la tarjeta están en
[Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29).

```json
{"action":"browser","relay":"this","op":"dom","tab":12,"args":{"selector":"main"},"timeout_ms":60000,"browser_link":"bl_example1"}
```

| Parámetro | Tipo | |
|---|---|---|
| `relay` | `"this"` o el nombre de este relay, o un relay emparejado | dónde está vinculado el navegador |
| `op` | obligatorio | `status`, `tabs` y `open` no necesitan pestaña; `dom`, `styles`, `layout`, `scroll`, `screenshot`, `console` y `network` necesitan una pestaña compartida en modo look o debug; `eval`, `cdp`, `emulate`, `navigate` y `reload`, una compartida en modo debug. Consulta [Pestañas y modos](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#modes) |
| `tab` | número | un `tabId` de `tabs` |
| `args` | objeto | va tal cual a la extensión; su propia documentación lista lo que acepta cada op |
| `timeout_ms` | de 1000 a 300000, por defecto 60000 | cuánto puede durar la op |
| `browser_link` | `bl_…` | qué navegador vinculado, cuando hay varios conectados. Sin él, el relay toma el navegador que comparte `tab` y, si no, el único conectado |

La respuesta es `{ ok: true, result }` o `{ ok: false, code, error }`. Un
`screenshot` vuelve como `image: { path, width, height, mime, bytes }`: un
archivo en el relay donde corre el agente, guardado 14 días, que una imagen
Markdown con esa ruta muestra.

- **Lo permites tú.** Necesita **Agents may use linked browsers** (Los
  agentes pueden usar los navegadores vinculados) en el relay que tiene el
  navegador; si no, `REMOTE_RELAY_BROWSER_DISABLED`. La primera llamada de una
  conversación te muestra una tarjeta en cualquier modo del relay: **Allow
  once** (Permitir una vez), **Allow for this session** (Permitir en esta
  sesión) o **No**, que da `REMOTE_RELAY_BROWSER_DECLINED`.
- **Tiempos de espera.** La extensión lee su propio límite de
  `args.timeout_ms` (el del agente cuando puso ahí un número, dentro de 1000 a
  300000; si no, `timeout_ms`) y se rinde 10 s después. El relay espera 15 s
  más que el mayor de los dos, y quien llama desde un relay emparejado, 20 s
  más; `open` espera al menos 135 s (140 s entre relays). Un stop del agente o
  un turn que termina cancela la llamada, y la respuesta es `CANCELLED`.
- **Los navegadores de un relay emparejado** necesitan ese relay desbloqueado
  aquí con el permiso *Full*, y que su propietario haya marcado allí, en la
  fila de este relay, **may use my linked browsers** (puede usar mis
  navegadores vinculados); si no, `REMOTE_RELAY_FORBIDDEN`. Un relay con un OAR
  más antiguo responde `REMOTE_RELAY_UNSUPPORTED`.
- **Recuentos.** `list_relays` muestra los navegadores de este relay como
  `browser: { linked, connected, tabs }`, solo cifras, y `relay_info` lo
  mismo. Cada llamada cuenta para las 60 llamadas por minuto.
- **Eventos de pestañas.** `subscribe` con `events: ["browser_tab_shared",
  "browser_tab_unshared"]`, sin necesitar `sessions`, despierta al agente
  cuando compartes una pestaña o dejas de compartirla ([Eventos](#events)). En
  un relay emparejado necesitan que ese relay permita usar sus navegadores.
  <kbd>Nuevo en 0.9.41</kbd> Siguen a **Agents may use linked browsers**, como `browser`:
  mientras está desactivado, un `subscribe` que nombra cualquiera de los dos se
  rechaza con 403 `REMOTE_RELAY_BROWSER_DISABLED` antes de cualquier tarjeta, y
  no se guarda nada. Desactivar el ajuste detiene los nuevos eventos de pestañas
  y descarta los que el relay aún guarda (agrupación, resumen, horas de silencio
  o la espera de la consulta de un relay emparejado), así que al reactivarlo no
  llega ninguno; la suscripción se mantiene. Uno ya escrito en un mensaje de
  eventos que espera en la cola del agente aún puede llegar. En un relay
  emparejado necesitan también el ajuste de ese relay activado (sin su permiso
  de navegadores, `REMOTE_RELAY_FORBIDDEN`), comprobado en cada evento y antes de
  cada consulta; un evento que este relay ya ha recogido aún puede entregarse.
  Consulta [Browser link](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#events).

<a id="limits"></a>

## Límites

| Límite | Valor |
|---|---|
| Llamadas por conversación | 60 por minuto |
| Acciones de escritura por conversación | 10 por minuto |
| Sesiones trabajando que inició en este relay el agente de una conversación | 4 |
| Espera por llamada | 120 s de forma predeterminada; hasta el **Longest wait per tool call** del relay (10 min de forma predeterminada, 2–60 min) |
| Longitud del prompt (`text`) | 100.000 caracteres |
| Imágenes por `send` o `create_session` (`images`) | <kbd>Nuevo en 0.9.25</kbd> 4, cada una un archivo PNG, JPEG o WebP de 20 MB como máximo |
| Prompts de agente a agente sin un mensaje tuyo | 30, luego se te pregunta; <kbd>Nuevo en 0.9.28</kbd> de 10 a 500 en pasos de 10, o 0 para no preguntar nunca, con el ajuste **Loop guard** |
| Relays que puede cruzar un prompt | 2, salvo que hayas desbloqueado tú mismo el siguiente relay |
| Página de `list_sessions` | 20 de forma predeterminada, 100 como mucho |
| Mensajes de `read_session` | 10 de forma predeterminada, 50 como mucho |
| Texto de `read_session` | 12.000 caracteres de forma predeterminada, 50.000 como mucho |
| `read_task_output` | 200 líneas de forma predeterminada, 500 como mucho, y 32 KB de texto |
| Suscripciones por conversación | 20 |
| Sesiones por suscripción | 50, o `all` |
| Eventos que guarda un relay emparejado mientras el enlace está caído | 500 por suscripción, durante 7 días |
| Espera de `browser` (`timeout_ms`) | <kbd>Nuevo en 0.9.39</kbd> 60.000 ms por defecto, de 1.000 a 300.000 |
| Capturas de `browser` que se guardan | <kbd>Nuevo en 0.9.39</kbd> 14 días, 1 GB en total |

<a id="errors"></a>

## Errores

Una llamada rechazada vuelve con un `code` con el que el agente puede actuar.

| Código | Significado |
|---|---|
| `REMOTE_RELAY_INVALID_INPUT` | falta un parámetro o es incorrecto; `error` dice cuál |
| `REMOTE_RELAY_UNKNOWN` | no hay ningún relay con ese nombre, o el nombre encaja con más de uno |
| `REMOTE_RELAY_LOCKED` | el relay emparejado no está desbloqueado en esta conversación: menciónalo |
| `REMOTE_RELAY_LOCAL_DISABLED` | las sesiones de agentes están desactivadas en este relay |
| `REMOTE_RELAY_FORBIDDEN` | el nivel **Agents may** del relay no permite esta acción |
| `REMOTE_INBOUND_DISABLED` | el otro relay no acepta prompts de agentes de otros relays |
| `AGENT_RIGHT_REQUIRED` | <kbd>Nuevo en 0.9.34</kbd> 403: `create_session` o `update_session` nombró un grupo de sesiones que no existe, y no permitiste al agente crearlo ([Crear un grupo](#create-group-new)), o <kbd>Nuevo en 0.9.35</kbd> `update_project` o `update_slice` necesitaba el [derecho](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#rights) de crear proyectos, planificar hitos y tramos o cerrar hitos. No se creó ni cambió nada |
| `REMOTE_RELAY_APPROVAL_DENIED` | elegiste **Deny** en la tarjeta de aprobación |
| `REMOTE_RELAY_NO_ACTIVE_TURN` | hacía falta una aprobación, pero la sesión que llamaba no tenía ningún turn en curso en el que pedirla |
| `REMOTE_RELAY_NESTED_SESSION` | una sesión que creó un agente intentó crear una sesión, <kbd>Nuevo en 0.9.16</kbd> y no lo has permitido para esa sesión |
| `REMOTE_RELAY_PERMISSION` | <kbd>Nuevo en 0.9.16</kbd> `update_session` sobre una sesión que la conversación no inició, y elegiste **Deny** ([`update_session`](#update-session)) |
| `REMOTE_RELAY_SESSION_LIMIT` | ya hay 4 sesiones iniciadas por el agente de esta conversación trabajando |
| `REMOTE_RELAY_OWN_SESSION` | el agente dirigió la acción a su propia conversación |
| `REMOTE_RELAY_HOP_LIMIT` | el prompt ha cruzado dos relays y el siguiente no lo has desbloqueado tú |
| `REMOTE_RELAY_RATE_LIMITED` | demasiadas llamadas; el resultado dice cuándo volver a intentarlo |
| `REMOTE_RELAY_BUSY` | `send` con `if_busy: "fail"` y la sesión está ocupada |
| `plan_only` | <kbd>Nuevo en 0.9.20</kbd> `send` o `update_session` nombró otro modo para una sesión de [solo plan](#plan-only). No se envió ni se cambió nada |
| `REMOTE_RELAY_NOT_FOUND` | no existe esa sesión, ese mensaje o esa pregunta |
| `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | el proveedor no está activado en el relay de destino; <kbd>Nuevo en 0.9.18</kbd> también un [cambio de facturación](#send-billing) que el destino rechaza porque Claude API o Claude no están configurados allí o se ha alcanzado el [límite mensual](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap), con el código propio del relay en `remoteCode` |
| `REMOTE_RELAY_UNKNOWN_GROUP` | <kbd>Nuevo en 0.9.16</kbd> `create_session` nombró un grupo de sesiones que el relay de destino no tiene, o un nombre que encaja con más de uno; `groups` lista los grupos de allí ([Ponerla en un grupo](#create-group)) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | <kbd>Nuevo en 0.9.13</kbd> el relay de destino no lista ese modelo para el proveedor; `suggestions` y `models` dicen lo que ofrece ([Qué modelos se aceptan](#models)) |
| `REMOTE_RELAY_QUESTION_LIMIT` | <kbd>Nuevo en 0.9.16</kbd> ya hay 20 preguntas pendientes para esta conversación, o para esa sesión ([Preguntas que no bloquean](#asks)) |
| `REMOTE_RELAY_SCHEDULE_LIMIT` | <kbd>Nuevo en 0.9.16</kbd> la sesión ya tiene 20 programaciones que se disparan en ella, o la conversación ha fijado 20 ([Programaciones](#schedule-lifetime)) |
| `REMOTE_RELAY_SUBSCRIPTION_LIMIT` | la conversación ya tiene todas las suscripciones que puede tener |
| `REMOTE_RELAY_OFFLINE` | el otro relay no responde |
| `REMOTE_RELAY_UNAUTHORIZED` | el otro relay rechazó el token guardado |
| `REMOTE_RELAY_UNSUPPORTED` | el otro relay ejecuta un OAR más antiguo que no tiene esta acción |
| `REMOTE_RELAY_HTTP_<status>` | el otro relay respondió con este estado HTTP |
| `REMOTE_RELAY_BROWSER_OFFLINE` | <kbd>Nuevo en 0.9.39</kbd> no hay ningún navegador vinculado conectado, o no lo está el nombrado ([`browser`](#browser)) |
| `REMOTE_RELAY_BROWSER_DISABLED` | <kbd>Nuevo en 0.9.39</kbd> **Agents may use linked browsers** (Los agentes pueden usar los navegadores vinculados) está desactivado |
| `REMOTE_RELAY_BROWSER_DECLINED` | <kbd>Nuevo en 0.9.39</kbd> elegiste **No** en la tarjeta del navegador |
| `REMOTE_RELAY_BROWSER_AMBIGUOUS` | <kbd>Nuevo en 0.9.39</kbd> varios navegadores podrían atender la llamada; `links` los lista y `browser_link` nombra uno |
| `REMOTE_RELAY_BROWSER_TIMEOUT` | <kbd>Nuevo en 0.9.39</kbd> el navegador no respondió a tiempo |
| `NO_TAB`, `TAB_NOT_SHARED`, `DEBUG_MODE_REQUIRED`, … | <kbd>Nuevo en 0.9.39</kbd> los códigos propios de la extensión del navegador, que se pasan tal cual |
| `PIPELINE_CONFLICT` | <kbd>Nuevo en 0.9.45</kbd> la pipeline cambió desde la `version` que leyó el agente; vuelve a leerla ([Pipelines](#pipelines)) |
| `PIPELINE_GRANT_REQUIRED` | <kbd>Nuevo en 0.9.45</kbd> la llamada necesitaba un permiso para esa pipeline y no lo diste, o lo que guardó un relay emparejado añadía una llamada |
| `PIPELINE_UNUSABLE` | <kbd>Nuevo en 0.9.45</kbd> lo guardado llama a una clave de pipeline que este relay no tiene (problema `call_missing`) |
| `RELAY_STORAGE_HOLD` | <kbd>Nuevo en 0.9.46</kbd> 503: el relay está en [pausa por almacenamiento](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#storage-hold) y no acepta nada nuevo (`send`, `create_session`, programaciones, ejecuciones, preguntas, suscripciones); leer funciona. Espera a `storage_hold` con `state: resumed` |
| `TOOL_DISABLED` | <kbd>Nuevo en 0.9.46</kbd> 403: el `relay_tool` de la sesión que llama está desactivado en su [selección de herramientas](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#tools) |
| `REMOTE_RELAY_INTERNAL` | algo falló dentro del relay |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/agent-tools/remote-relay/">oar.sh/es/docs/reference/agent-tools/remote-relay/</a>. Los cambios hechos aquí se sobrescriben.</sub>
