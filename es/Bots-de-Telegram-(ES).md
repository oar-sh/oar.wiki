<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Telegram-bots) · [Deutsch](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un bot de Telegram propio conecta tus sesiones con un chat de Telegram. Tus
sesiones envían allí sus respuestas, sus tarjetas de pregunta y sus errores, y
lo que escribes en ese chat va a una sesión. El relay habla con Telegram por
sí mismo, por long poll o, según el bot, por webhook. Los bots están en
**⚙️ Settings → Bots** (Ajustes → Bots).

El web push de las [notificaciones push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) sigue
como está, y un fallo de Telegram nunca lo retiene.

<a id="add"></a>

## Añadir un bot

1. Crea un bot con @BotFather en Telegram y copia su token. BotFather lo da
   como `<digits>:<secret>`.
2. Abre **⚙️ Settings → Bots** y pega el token en **Bot token** (Token del
   bot), el único campo necesario. <kbd>Nuevo en 0.9.43</kbd> **Name (optional)** (Nombre,
   opcional), debajo, fija un nombre propio; si se deja vacío, el bot toma el
   nombre que tiene en Telegram, el fijado en BotFather, o si no su nombre de
   usuario. Antes de 0.9.43 el formulario pedía primero un nombre.
3. Pulsa **Add bot** (Añadir bot). El campo se vacía en el acto. El relay
   comprueba el token con Telegram y lo guarda en su archivo de secretos,
   `relay-secrets.json`, bajo el bot. Nunca vuelve a mostrarse.

<a id="link"></a>

## Vincular tu chat

**Make a start code** (Crear un código de inicio) da un código que sirve una
vez, durante 10 minutos, con su enlace `t.me`. Abre el enlace en el móvil con
Telegram y pulsa «Start», o envía al bot `/start CODE`. Ese chat queda
vinculado, y cualquier otro chat se ignora.

Un bot vinculado tiene en su lugar **Unlink chat** (Desvincular el chat).
Para vincular otro chat, desvincula primero.

<a id="polling"></a>

## El sondeo y su estado

Cada bot muestra si sondea Telegram, como "Running: listening to Telegram."
justo después de **Add bot**, **Restart polling** (Reiniciar el sondeo) o
**Replace token** (Reemplazar el token). Si una primera ronda falla, pasa a su
línea de detenido o de reintento.

Un sondeo detenido dice por qué y desde cuándo: otro sondeador o un webhook
usa el bot, o Telegram rechaza su token. **Restart polling** lo vuelve a
iniciar.

<a id="notices"></a>

## Lo que envía el bot

- **Una sesión vinculada al bot** envía al chat del bot su respuesta final de
  cada turno, sus tarjetas de pregunta y sus errores. Un enlace puesto en
  **Agent decides** (Decide el agente) <kbd>Nuevo en 0.9.47</kbd> envía menos; consulta
  [Modo de enlace](#link-mode).
- **Las demás sesiones** envían según los interruptores del bot en **Send to
  Telegram** (Enviar a Telegram):

| Interruptor | Por defecto | Lo que envía |
|---|---|---|
| **Forward urgent cards** (Reenviar las tarjetas urgentes) | Activado | Las preguntas que un agente marcó como urgentes. |
| **Forward all ask cards** (Reenviar todas las tarjetas de pregunta) | Desactivado | Cada pregunta que un agente te hace. |
| **Forward errors** (Reenviar los errores) | Desactivado | Turnos fallidos y workers detenidos. |
| **Skip while the app is open** (Omitir mientras la app está abierta) | Desactivado | No se envía nada mientras OAR está abierto en un navegador. |

Cómo se ve una tarjeta en Telegram:

- **La tarjeta de pregunta de `relay_tool` de un agente** llega con su texto
  y un botón por opción.
- **La propia pregunta de un agente** llega con su texto y una nota para
  responderla en OAR.
- **Aprobaciones, comprobaciones de seguridad, permisos de herramientas y
  cualquier otra tarjeta** llegan sin botones y sin su texto, solo con una
  nota para abrir OAR y responderlas.

Los mensajes se parten en los 4096 caracteres de Telegram. <kbd>Nuevo en 0.9.47</kbd> Las
respuestas finales, los errores y los textos de `notify` conservan su Markdown
como formato de Telegram: negrita, cursiva, tachado, código, bloques de código,
enlaces y citas. Un encabezado pasa a ser una línea en negrita, una tabla una
línea de texto plano por fila. Un fragmento que Telegram rechaza se envía de
nuevo como texto plano, con un enlace como *etiqueta (url)*. Los textos y
botones de las tarjetas se quedan como están.

<kbd>Nuevo en 0.9.47</kbd> **Una tarjeta cerrada en OAR** actualiza su mensaje de Telegram
una vez: cuando la respondes o la descartas en OAR, o su agente la retira, se
añade la línea *Answered in OAR: …*, *Dismissed in OAR* o *Withdrawn by the
agent* y los botones desaparecen. Solo se editan los mensajes del chat
vinculado del bot.

<a id="link-mode"></a>

### Modo de enlace <kbd>Nuevo en 0.9.47</kbd>

Cada enlace de una sesión con un bot tiene un modo. **Every reply** (Cada
respuesta), el modo con el que empieza todo enlace, envía como se describe
arriba. **Agent decides** (Decide el agente) envía:

- la respuesta final y el error de un turno que iniciaste desde Telegram, o
  al que se dirigió un mensaje de Telegram;
- las tarjetas urgentes siempre, incluso con **Forward urgent cards**
  desactivado;
- las demás tarjetas de pregunta y los errores según los interruptores
  **Send to Telegram** del bot;
- lo que el propio agente envía con [`notify`](#notify).

Cámbialo en **Linked sessions** (Sesiones vinculadas) en la tarjeta del bot en
Settings → **Bots**, o en el menú de la fila de la sesión: **Let the agent
decide for bot** (Dejar decidir al agente para el bot) y **Send every reply to
bot** (Enviar cada respuesta al bot). Solo tú puedes cambiarlo; un agente no.

<a id="notify"></a>

### Agentes que escriben en Telegram <kbd>Nuevo en 0.9.47</kbd>

En un relay con un bot vinculado a un chat, los agentes tienen `relay_tool`
`notify`, en cualquiera de los dos modos de enlace:

- `{text}` envía un mensaje a través de los bots vinculados a la propia sesión
  del agente, encabezado con el título de la sesión, con *Urgent ·* delante
  para `urgency: "now"`. Una respuesta a él en Telegram vuelve a esa sesión
  como prompt.
- `{forward_reply: true}` envía la respuesta final del turno en curso cuando
  el turno termina, una vez.

Como mucho 10 textos por sesión en una hora; un envío que falló no cuenta.
Rechazos: `NO_BOT_LINKED`, `SESSION_ARCHIVED`, `NO_RUNNING_TURN`,
`NOTIFY_RATE_LIMITED`, `BOT_SEND_FAILED`. Sin un bot vinculado a un chat, a
los agentes no se les muestra `notify`. Una sesión cuyo worker arrancó antes de
que se vinculara un bot lo ve a partir de su siguiente arranque. Cuándo usarlo
te toca decírselo a tus agentes, por ejemplo en tus propias instrucciones.

<a id="sessions"></a>

## Sesiones y bots

El [menú de la fila](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#menu) de una sesión
(clic derecho, o una pulsación larga en el móvil) tiene **Link to bot**
(Vincular al bot), luego **Make default for bot** (Hacer predeterminada para
el bot) y **Unlink from bot** (Desvincular del bot), y dice qué sesión es la
predeterminada del bot. Con varios bots tiene una sola entrada, **Telegram
bots…** (Bots de Telegram…), que lista cada bot con lo que es para la sesión.
El [menú **︙**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu) de la cabecera también tiene
**Telegram bots…**, para la sesión abierta, mientras el relay tenga un bot.

- **La sesión predeterminada.** La primera sesión de un bot es su
  predeterminada. Cuando se desvincula la predeterminada, toma el relevo la
  sesión más antigua que queda, una activa antes que una archivada.
- **Una sesión compactada** <kbd>Nuevo en 0.9.43</kbd> conserva sus bots: sus vínculos, y
  su lugar como predeterminada de un bot, pasan a la sesión nueva. Antes de
  0.9.43 los conservaba la sesión antigua, archivada, y el bot se quedaba
  callado.
- **Una sesión archivada** no se ofrece para vincular ni como predeterminada,
  y conserva los vínculos que tiene. Mientras está archivada, los bots a los
  que está vinculada la saltan: sin avisos, y un mensaje a ella recibe una
  respuesta breve de que está archivada, y nada se pone en cola. El menú dice
  *skipped while archived*. Al desarchivarla vuelve a funcionar. Un vínculo
  que tenga se puede deshacer. Los demás bots mantienen sus avisos habituales.

<a id="chat"></a>

## Lo que escribes en el chat

- **Un mensaje** en el chat vinculado es un prompt para la sesión
  predeterminada del bot.
- **Una respuesta a uno de los mensajes del bot** es un prompt para la sesión
  de ese mensaje; en el mensaje de una tarjeta de pregunta, es una respuesta
  escrita a la tarjeta.
- Un prompt entra como el envío de un agente y dirige un turno en curso. Un
  fallo se cuenta en el chat.
- <kbd>Nuevo en 0.9.47</kbd> Cuando un mensaje normal fue a la sesión predeterminada
  mientras otra sesión vinculada escribió la última, el bot responde con una
  línea que nombra la predeterminada y cómo llegar a la otra sesión:
  responder a su mensaje, o `/use`.
- **Pulsar un botón** responde una tarjeta de pregunta de `relay_tool`
  mientras sigue abierta. Cualquier otra tarjeta queda abierta, y la
  pulsación dice que se responda en OAR.
- Solo se aceptan mensajes de texto.

| Comando | Lo que hace |
|---|---|
| `/sessions` | Lista las sesiones vinculadas. |
| `/use` | Con un número o un nombre, elige la sesión predeterminada. |
| `/status` | Dice qué está haciendo la sesión predeterminada. |
| `/help` | Lista los comandos. |

Una sesión archivada recibe una respuesta breve de «archivada» y nada se pone
en cola: un mensaje normal a una predeterminada archivada, una respuesta a su
mensaje, o `/use` sobre ella por número o por un nombre con el que solo ella
coincide. Gana una sesión activa con la que coincida el nombre. `/sessions` y
`/status` la marcan.

<a id="webhook"></a>

## Modo webhook

**Switch to webhook** (Cambiar a webhook) hace que Telegram envíe las
novedades del bot a la dirección https pública del relay en lugar de ser
sondeado. **Switch to polling** (Cambiar a sondeo) quita el webhook en
Telegram y vuelve a sondear. Un bot nunca sondea y recibe webhooks a la vez.

- **Necesita la dirección https pública del relay**: la que está en
  **Settings → Remote relays** (Ajustes → Relays remotos), u OAR abierto por
  https.
- **La ruta** `POST /api/telegram/:botId/webhook` es pública. Acepta una
  novedad solo para un bot en modo webhook cuya cabecera secreta coincide,
  comprobada en tiempo constante contra un hash; el secreto en sí no se
  guarda en ningún sitio. Todo lo demás, también un bot en modo de sondeo,
  recibe el mismo 401 vacío, así que en modo de sondeo la ruta no acepta
  nada. Consulta [Qué necesita el token](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#table).
- **Una novedad que Telegram entrega dos veces** se trata una vez.
- **Un token nuevo** en modo webhook quita el webhook y vuelve a sondear.

<a id="manage"></a>

## Reemplazar el token, quitar el bot

- **Replace token** acepta el token nuevo del bot tras revocarlo en BotFather
  y mantiene el chat vinculado. Se rechaza el token de otro bot.
- **Remove bot** (Quitar el bot) borra el bot, su token y sus vínculos.

Volver a 0.9.41 puede perder los tokens de los bots; consulta
[Volver a 0.9.41](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-41).

<a id="routes"></a>

## Rutas

| Ruta | Lo que hace |
|---|---|
| `GET /api/bots` | Lista los bots, cada uno con sus sesiones y si cada una está archivada. |
| `PATCH /api/bots/:id` | Cambia los ajustes de un bot. |
| `POST /api/bots/:id/token` | Reemplaza el token de un bot. |
| `POST /api/bots/:id/mode` | Cambia un bot entre sondeo y webhook. |
| `POST` y `DELETE /api/bots/:id/sessions/:conversationId` | Vincula una sesión a un bot, o la desvincula. |
| `POST /api/bots/:id/sessions/:conversationId/default` | Hace de una sesión la predeterminada del bot. |
| `POST /api/bots/:id/sessions/:conversationId/mode` | <kbd>Nuevo en 0.9.47</kbd> Fija el modo de un enlace, `all` o `agent`. |
| `POST /api/telegram/:botId/webhook` | Las novedades de Telegram en modo webhook. La única que no necesita token. |

Todas menos la última son rutas del propietario.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/devices/telegram-bots/">oar.sh/es/docs/devices/telegram-bots/</a>. Los cambios hechos aquí se sobrescriben.</sub>
