<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agent-sessions) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Con las sesiones de agente activadas, un agente puede pasar partes de su tarea
a otras sesiones del mismo relay. Las inicia, da a cada una un prompt, las
espera y lee lo que responden. Cada sesión que inicia es una conversación
normal de tu lista: puedes abrirla, seguirla, responder a sus preguntas y
detenerla.

Usos típicos:

- **Repartir un trabajo.** «Inicia una sesión por paquete que actualice sus
  dependencias y ejecute los tests, y luego dime cuáles fallaron».
- **Pedir una segunda opinión.** «Haz que una sesión con otro modelo revise
  este plan antes de empezar».
- **Usar otro proveedor.** «Deja que una sesión de Cursor escriba la
  migración y comprueba tú mismo su resultado».
- **Trabajar en otra carpeta.** «Inicia una sesión en el repositorio de la
  documentación y haz que actualice la página de instalación para que
  coincida».

Para esto no hace falta un segundo relay. Para sesiones en *otro* relay, los
relays tienen que estar [emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#pairing); consulta
[Nombrar un relay](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#relay).

<a id="setup"></a>

## Activarlo

Está desactivado de forma predeterminada.

1. Abre [**Settings → Relays** (Ajustes → Relays)](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays).
2. En **Agent sessions** (Sesiones de agentes), activa **Agents may start and use sessions on
   this relay** (Los agentes pueden iniciar y usar sesiones en este relay).

Para ello el relay necesita al menos un proveedor activado. A partir de ese
momento, los agentes de este relay pueden listar y leer todas sus sesiones,
enviar un prompt a una, iniciar una, esperarla, responder a su pregunta,
detener su turn y archivarla. Al desactivar el interruptor, el relay vuelve a
cerrarse para ellos.

> [!NOTE]
> **Una conversación que ya estaba abierta**
>
> <kbd>Nuevo en 0.9.44</kbd> `relay_tool` está en cada sesión, con cada proveedor excepto Claude Cloud (su sandbox no lo tiene, como antes),
> y el relay juzga cada llamada cuando llega. Una conversación que ya estaba en
> marcha antes de que activaras el interruptor puede iniciar sesiones sin
> reiniciar. Antes de 0.9.44, una sesión sabía si tenía la herramienta cuando
> arrancaba su proceso de agente, y una conversación así necesitaba que su
> agente volviera a arrancar: [**Kill session**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#kill) (Matar la sesión) en el menú `︙` de la
> conversación lo hacía, y también un reinicio del relay. Una sesión cuyo
> agente arrancó mientras el relay se reiniciaba o estaba ocupado también podía
> quedarse sin la herramienta hasta que su agente volviera a arrancar.

<a id="approval"></a>

## La tarjeta de aprobación

La primera vez que un agente de una conversación quiere iniciar una sesión,
tiene que preguntarte. En esa conversación aparece una [tarjeta de aprobación](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals) que indica el
proveedor, la carpeta o el repositorio y el prompt:

```text
This agent wants to start sessions on this relay (claude, the default folder).
Sessions it starts use this relay's accounts.
```

| Eliges | Qué pasa |
|---|---|
| **Allow** (Permitir) | La sesión se inicia. El agente de esta conversación puede iniciar más sesiones sin volver a preguntar, también tras un reinicio del relay. |
| **Deny** (Denegar) | Se rechaza esa única llamada. |

<kbd>Nuevo en 0.9.16</kbd> Cuando el agente indica un [grupo de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#agents) para la nueva sesión, la
línea de detalles de la tarjeta dice adónde va, por ejemplo `Group: Release 2.4 (grp_…)`.
El grupo se busca antes de que aparezca la tarjeta; uno que no existe se
rechaza sin tarjeta. <kbd>Nuevo en 0.9.34</kbd> Un nombre que aún no es un grupo solo crea
uno con tu permiso; consulta [Grupos de sesiones para agentes](#groups).

La aprobación pertenece a la conversación, no al relay: un agente de otra
conversación pide la suya.

En los [modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#agent-tools) *ask* y *plan* se te pregunta más a menudo. Allí,
cada acción que cambia algo pregunta primero: iniciar una sesión, enviarle un
prompt, responder a su pregunta, <kbd>Nuevo en 0.9.16</kbd> cambiar sus ajustes,
detenerla y archivarla.

<a id="rules"></a>

## Las reglas

| Regla | |
|---|---|
| Como máximo 4 trabajando | De las sesiones que inició el agente de una conversación, 4 pueden tener a la vez un turn en cola o en ejecución. Una quinta se rechaza hasta que una de ellas haya terminado. |
| Un solo nivel | Una sesión que inició un agente no puede iniciar sesiones por sí misma, <kbd>Nuevo en 0.9.16</kbd> salvo que se lo permitas para esa sesión ([más abajo](#may-create)). |
| No sobre sí mismo | Un agente no puede enviar prompts, detener, archivar, esperar ni responder a la conversación en la que corre, <kbd>Nuevo en 0.9.16</kbd> ni cambiar sus ajustes. |
| <kbd>Nuevo en 0.9.16</kbd> Cambiar ajustes | Un agente cambia libremente los ajustes de las sesiones que inició su propia conversación. Cualquier otra sesión, tuya o de otro agente, necesita tu **Allow** una vez por conversación. Consulta [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#update-session). |
| La protección contra bucles | Cuando un agente ha enviado 30 prompts a otros agentes sin un mensaje tuyo entremedias, el siguiente te pregunta en una tarjeta. <kbd>Nuevo en 0.9.28</kbd> El número es un ajuste. Consulta [La protección contra bucles](#loop-guard). |
| Tus cuentas | Las sesiones que inicia un agente corren con las cuentas de proveedor de este relay y cuentan para su [consumo](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29). |
| Nadie limpia por ti | El relay nunca archiva estas sesiones por su cuenta. Se quedan en tu lista hasta que las archivas o eliminas, o hasta que el agente archiva una. |

<a id="may-create"></a>

## Permitir que una sesión iniciada inicie sesiones <kbd>Nuevo en 0.9.16</kbd>

Una sesión que inició un agente no puede iniciar sesiones propias. Para
levantar esa restricción en una de ellas, abre su [cuadro de diálogo **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog) y activa **Agents in this
conversation may start sessions (even though an agent started it)** (Los agentes de esta conversación pueden iniciar sesiones, aunque la haya iniciado un agente). El
interruptor solo aparece en las sesiones que inició un agente.

Las demás reglas le siguen aplicando: como máximo 4 trabajando, tu **Allow**
para la primera sesión y **Agents may start and use sessions on this relay**.
Solo tú puedes cambiar el interruptor: un agente, de este relay o de uno
emparejado, recibe un rechazo. Los agentes lo ven como `"mayCreateSessions": true` en `list_sessions` y
`read_session`.

<a id="what"></a>

## Qué puede iniciar un agente

Una sesión con cualquier [proveedor](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29) activado en el relay: GitHub Copilot,
OpenAI, Claude, Claude API, Cursor, Grok, DeepSeek o Claude Cloud. <kbd>Nuevo en 0.9.25</kbd> También un chat de
OpenAI Image: consulta [Imágenes](#images). Antes de 0.9.25 un agente no podía iniciar uno.

- **En una carpeta.** El agente puede indicar la carpeta de trabajo. Si no
  indica ninguna, la sesión recibe la carpeta predeterminada del relay.
- **En un repositorio, para Claude Cloud.** Una sesión en la nube recibe un
  repositorio de GitHub y, opcionalmente, una rama en lugar de una carpeta.
  Trabaja sobre un clon nuevo en un sandbox de Anthropic, así que el agente
  tiene que decirle en qué rama trabajar y que haga push.

El agente también puede elegir el modelo, el modo del relay y el reasoning
effort. Lo que no indique sigue a la sesión en la que trabaja.

<kbd>Nuevo en 0.9.20</kbd> Cuando se lo pides, el agente puede iniciar una sesión como
[solo plan](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#plan-only), o bloquear una que ya
existe: entonces los agentes no pueden sacarla de *plan*, y a un agente que
indique otro modo para ella se le rechaza con `plan_only`. El agente de una
conversación de solo plan cuenta él mismo como en *plan*, así que sus
acciones de escritura te preguntan primero y una sesión que inicia sin indicar
modo empieza en *plan*. Los detalles están en
[la referencia](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#plan-only).

<kbd>Nuevo en 0.9.20</kbd> Un prompt a una sesión existente conserva el modo del relay de
esa sesión, salvo que el agente indique uno. Antes de 0.9.20 corría en el modo
del propio agente, así que un agente en *plan* ponía en *plan* las sesiones a
las que enviaba prompts.

Una sesión nueva no sabe nada de la conversación desde la que se inició. Solo
recibe el prompt que el agente escribe para ella. Si a una sesión iniciada
parece faltarle contexto, ahí es donde hay que mirar: ábrela y lee el primer
mensaje.

<a id="images"></a>

## Imágenes <kbd>Nuevo en 0.9.25</kbd>

Un agente puede iniciar un [chat de OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image),
en este relay o en uno emparejado, y darle prompts: «Haz que una sesión de
imágenes dibuje dos imágenes de portada para el sitio de documentación en
horizontal, y luego pon la mejor en `docs/assets/`.» Es el mismo chat que
iniciarías tú, así que puedes abrirlo y ver cómo llegan las imágenes, con sus
vistas previas y la línea de coste.

- **El chat.** El agente pide el proveedor `openai` y pasa `images` o `image`:
  basta un `image` con solo un ajuste predefinido, o incluso `{}`. Sin modelo,
  el chat funciona entonces con el modelo de imagen predeterminado del relay
  (consulta [Iniciar uno](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-start)). El proveedor
  `openai` solo inicia en cambio un chat de texto con el agente de OpenAI.
- **Las opciones.** Para cada prompt puede fijar el tamaño, la calidad, la
  cantidad (1 a 4), el formato y el fondo, o nombrar un [ajuste
  predefinido](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-presets), incluidos los tuyos.
  También puede fijar los valores predeterminados propios de un chat, de los que
  parte cada prompt posterior.
- **Imágenes de las que partir.** Puede adjuntar hasta 4 archivos PNG, JPEG o
  WebP de hasta 20 MB cada uno, como rutas en el relay donde funciona el chat de
  imágenes. Un archivo rechazado no envía nada; si el agente estaba iniciando un
  chat de imágenes nuevo, el chat queda creado sin su primer prompt, y el agente
  puede volver a enviarle. Solo se aceptan dos tipos de archivo: los que están
  dentro de la carpeta de trabajo del chat de imágenes y las imágenes que generó
  una sesión de ese relay. El relay sigue los enlaces hasta el archivo real y
  rechaza uno que lleve a otro sitio. Nunca lee su propia carpeta de datos, las
  subidas, su base de datos ni su archivo de configuración, rutas de red, ni un
  archivo cuyos primeros bytes no sean PNG, JPEG o WebP, diga lo que diga su
  nombre.
- **Lo que vuelve.** La respuesta lista las imágenes con sus rutas en ese relay,
  así que el agente puede adjuntar una a su siguiente prompt o copiarla en el
  proyecto. Cuando el modelo no escribió texto, la respuesta dice algo como
  `1 image · 1536x1024 · gpt-image-2`. Las vistas previas nunca llegan al
  agente.
- **Coste.** Los turns de imagen del agente cuentan para el [límite
  diario](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap) del relay. Una vez alcanzado, el
  prompt del agente se rechaza y no se envía nada; se le indica al agente que te
  pregunte, y solo tú puedes permitir más por ese día. Puede leer el gasto en
  imágenes de hoy con la acción `usage`.

Para esto, un relay emparejado debe tener 0.9.25 o posterior; uno más antiguo
se rechaza antes de crear o enviar nada. Los parámetros están en [la
referencia](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#images).

<a id="what-you-see"></a>

## Lo que ves

- **En la cabecera**, una sesión que inició un agente lleva **via agent ·
  "title"** (vía agente · «título») bajo su título, con el título de la
  conversación en la que corre el agente; al hacer clic en ella se abre esa
  conversación. <kbd>Nuevo en 0.9.21</kbd> **En la
  [lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#info)** su fila
  tiene un **ⓘ** cuyo menú dice *Started by an agent in “title”* (Iniciada por
  un agente en «título») y también abre esa conversación. Antes de la 0.9.21,
  la fila llevaba la línea **via agent**.
- <kbd>Nuevo en 0.9.11</kbd> **En un grupo.** La sesión aparece sangrada bajo la
  conversación que la inició, en un [grupo de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) cuya fila de cabecera resume
  lo que corre y lo que espera por ti. <kbd>Nuevo en 0.9.16</kbd> Cuando el agente indicó
  un grupo existente, la sesión aparece en ese grupo. <kbd>Nuevo en 0.9.34</kbd> Con tu
  permiso, un agente también puede [crear un grupo nuevo](#groups) para ella.
- **En los mensajes**, un prompt que envió el agente lleva una insignia con la
  misma marca y el modelo del agente, para que lo distingas de un mensaje tuyo.
- **En la respuesta del agente**, cada llamada aparece como una línea de
  actividad con un 🛰️: la acción y la sesión a la que fue.
- **Preguntas.** Si una sesión iniciada hace una pregunta, su tarjeta espera
  en esa sesión como de costumbre. Al agente que la inició se le avisa de la
  pregunta; tiene instrucciones de trasladártela en lugar de responderla, salvo
  que le hayas dicho que decida por sí mismo.

<a id="waiting"></a>

## Cuánto espera un agente

Cuando un agente envía un prompt a una sesión, espera la respuesta durante un
tiempo y recibe lo que haya cuando se acaba; luego puede volver a esperar. El
control deslizante **Longest wait per tool call** (Espera máxima por llamada a herramienta), bajo el interruptor, fija
la espera individual más larga: 10 minutos de forma predeterminada, de 2 a 60
minutos.

El límite también se aplica cuando los agentes de este relay esperan a una
sesión en un relay emparejado; por eso el control se puede mover tanto si el
interruptor está activado como si no.

Un turn que espera sigue contando para **Max turn duration** (Duración máxima del turn) en [**Settings →
General** (Ajustes → General)](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general). Para un trabajo que dura más de lo que debería durar un turn, un agente puede
[vigilar las sesiones](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#watching)
en su lugar y que lo despierten cuando terminen.

<kbd>Nuevo en 0.9.28</kbd> Una respuesta que el agente no esperó no se pierde. Cuando
envió el prompt sin esperar, o su espera se agotó, la respuesta llega más
tarde por sí sola a su conversación, como
[respuesta tardía](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#late-replies).

<a id="loop-guard"></a>

## La protección contra bucles

Los agentes que se envían prompts entre sí podrían seguir sin fin. La
protección contra bucles lo impide: en cuanto el agente de una conversación ha
enviado cierto número de prompts a otros agentes sin un mensaje tuyo
entremedias, el siguiente espera a que tú des el visto bueno. Cuenta los
prompts a sesiones de este relay y de relays emparejados, esté o no activado
**Agents may start and use sessions on this relay**. Cuenta cada prompt
enviado, cada sesión iniciada y cada [prompt
programado](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29#target) hacia otra
sesión. <kbd>Nuevo en 0.9.16</kbd> Solo cuenta como tuyo un mensaje que
escribiste tú: los eventos del relay, el seguimiento tras el límite de uso y
la nota tras un reinicio no reinician la cuenta.

<a id="loop-guard-setting"></a>

### El ajuste <kbd>Nuevo en 0.9.28</kbd>

<a href="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-loop-guard.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46" alt="Ajustes de OAR en la pestaña Relays, Agent sessions: el interruptor de las sesiones de agentes, Longest wait per tool call, el campo Loop guard con la pregunta tras 30 prompts, y una fila Loop guard off for con un botón Revoke"></picture></a>

**Loop guard** (Protección contra bucles), bajo **Agent sessions** en
[**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays), fija tras cuántos
prompts el siguiente te pregunta: 30 de forma predeterminada, de 10 a 500 en
pasos de 10, o 0 para no preguntar nunca. La etiqueta de al lado dice *Ask
after 30 prompts* (Preguntar tras 30 prompts), o *Never ask* (No preguntar
nunca) con 0. Un cambio se aplica al instante, también a una cuenta que ya
está en curso. La cuenta en sí se guarda en memoria: un reinicio del relay la
pone a 0 en todas las conversaciones. Antes de 0.9.28 el límite era 30 y no se
podía cambiar.

<a id="loop-guard-card"></a>

### La tarjeta

La tarjeta aparece en la conversación del agente que quiere seguir, en
cualquier [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#agent-tools):

```text
The agent has sent 30 prompts to other agents since your last message. Let it go on?
```

| Eliges | Qué pasa |
|---|---|
| **Allow** | Ese prompt pasa y la cuenta vuelve a empezar. |
| **Allow for this session** (Permitir en esta sesión) <kbd>Nuevo en 0.9.28</kbd> | Lo mismo, y la protección contra bucles deja de preguntar en esa conversación hasta que lo revoques. Se mantiene tras los reinicios del relay, pasa con la conversación cuando se [compacta](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) y termina cuando la conversación se archiva o se elimina. |
| **Deny** | Ese prompt se rechaza. |

<kbd>Nuevo en 0.9.28</kbd> Bajo el ajuste **Loop guard**, **Loop guard off for:**
(Protección contra bucles desactivada en) lista cada conversación para la que
respondiste **Allow for this session**, cada una con **Revoke** (Revocar).
**Revoke** hace que la protección contra bucles vuelva a contar y a preguntar
en ella.

<kbd>Nuevo en 0.9.28</kbd> Una tarjeta de la protección contra bucles siempre envía una
[notificación push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) desde el relay en el que
está, también mientras haya una pestaña de OAR abierta. Antes de 0.9.28, una
pestaña abierta en cualquier sesión contaba como que ya la habías visto, así
que ni ese relay ni uno emparejado la enviaban, y el agente podía quedarse
esperando en la tarjeta sin que nadie se diera cuenta.

<a id="loop-guard-reports"></a>

### Informes a la sesión que la inició <kbd>Nuevo en 0.9.28</kbd>

Una sesión que inició un agente puede informar de vuelta sin que cuente. Su
`send` a la sesión cuyo agente la inició no se cuenta mientras su turn
contenga al menos un prompt de esa sesión y nada más que esos prompts y tus
propios mensajes. Un turn que contiene un evento del relay, un prompt
programado o una continuación sigue contando, y también cuentan los prompts
que la propia sesión de origen le envía.

<a id="loop-guard-schedule"></a>

### Una programación retenida <kbd>Nuevo en 0.9.28</kbd>

Una [programación](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29) que se dispara
hacia otra sesión cuenta como un prompt. Cuando la protección contra bucles la
retiene, aparece una tarjeta en la conversación que fijó la programación. Es
una [pregunta](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) urgente, así que también está
en la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox) y envía una notificación
push:

```text
Schedule '<schedule>' into '<session>' is held by the loop guard (30 prompts since your last message).
```

| Eliges | Qué pasa |
|---|---|
| **Allow once** (Permitir una vez) | La cuenta vuelve a empezar, así que el disparo retenido puede salir. |
| **Allow for this session** | La protección contra bucles deja de preguntar en esa conversación, como arriba. |
| **Leave held** (Dejar retenido) | El disparo sigue retenido hasta que escribas en la conversación que lo fijó. |

La tarjeta no bloquea al agente de esa conversación. Se retira cuando un
disparo de esa conversación vuelve a salir; tras un `unschedule` se queda
hasta que la respondas o la descartes.

<a id="groups"></a>

## Grupos de sesiones para agentes <kbd>Nuevo en 0.9.34</kbd>

Un agente que inicia o mueve una sesión con `relay_tool` puede nombrar un
[grupo de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#agents) que aún no existe.
Unirse a un grupo que ya existe no necesita nada más. Un grupo nuevo solo se
crea con tu permiso, que das de una de estas tres formas:

- **Create session groups** (Crear grupos de sesiones) en **Always allow**
  (Permitir siempre) en
  [**Settings → Relays → Agent sessions**](#groups-setting);
- un **Allow for this session** anterior en esa conversación;
- una tarjeta en el turn en curso del agente.

Sin tu permiso no se crea, inicia ni cambia nada, y el agente sabe por qué.
Respondes en el relay donde corre el agente, también para un grupo en un relay
emparejado.

<a id="groups-card"></a>

### La tarjeta

Mientras **Create session groups** está en **Ask** (Preguntar), la tarjeta
aparece en la conversación del agente que quiere crear el grupo:

| Eliges | Qué pasa |
|---|---|
| **Allow once** | Se crea ese único grupo. |
| **Allow for this session** | Se crea ese grupo, y los agentes de esta conversación pueden crear grupos a partir de ahora sin preguntar. |
| **Always allow** | Se crea ese grupo, y cualquier agente de este relay puede crear grupos sin preguntar: **Create session groups** pasa a **Always allow**. |
| **No** | No se crea, inicia ni cambia nada. |

**Allow for this session** termina con su conversación, cuando la archivas o la
eliminas.

<a id="groups-setting"></a>

### El ajuste

En **Agent sessions** dentro de [**Settings →
Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays), **Agent rights** (Derechos de los
agentes) contiene este derecho:

- **Create session groups**: **Ask** (el valor por defecto) muestra la
  tarjeta de arriba; **Always allow** deja que cualquier agente de este relay
  cree grupos sin preguntar.
- Debajo, las sesiones para las que respondiste **Allow for this session**, la
  más reciente primero, cada una con **Revoke**. **Revoke** hace que la tarjeta
  vuelva a preguntar en esa sesión.

<a id="groups-rules"></a>

### Lo que no cambia

- Un id que no existe, o un nombre que comparten varios grupos, se rechaza, y
  no se crea nada.
- Un relay emparejado que ejecuta un OAR más antiguo no crea grupos para los
  agentes: una sesión iniciada allí queda sin grupo, y el agente lo sabe; mover
  allí una sesión a un grupo que ese relay no tiene se rechaza, y no cambia
  nada.
- Un grupo que creó un agente desaparece en cuanto su última sesión lo deja.
- Renombrar, disolver y reordenar grupos sigue siendo cosa tuya.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | Puede iniciar y usar otras sesiones | Un agente puede iniciarlo |
|---|---|---|
| Claude | sí | sí |
| GitHub Copilot y OpenAI | sí | sí |
| Cursor | sí | sí |
| Grok | sí | sí |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | sí | sí |
| Claude Cloud | no: las herramientas del relay no llegan al sandbox en la nube | sí, con un repositorio en lugar de una carpeta |
| OpenAI Image | no | <kbd>Nuevo en 0.9.25</kbd> sí, consulta [Imágenes](#images) |

Aparte de eso, las sesiones de agente funcionan igual con todos los
proveedores.

<a id="troubleshooting"></a>

## Si no funciona

| Qué pasa | Por qué, y qué hacer |
|---|---|
| El agente dice que no tiene herramienta para esto | El interruptor está desactivado, o el agente de la conversación arrancó antes de que lo activaras. Consulta [Activarlo](#setup). |
| El agente informa de `REMOTE_RELAY_SESSION_LIMIT` | Cuatro de sus sesiones siguen trabajando. Tiene que esperar a que termine una. |
| El agente informa de `REMOTE_RELAY_NESTED_SESSION` | El propio agente corre en una sesión que inició un agente. Solo los agentes de tus propias conversaciones pueden iniciar sesiones. |
| El agente informa de `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | El proveedor que pidió no está activado en este relay. <kbd>Nuevo en 0.9.18</kbd> En un [cambio de facturación](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#send-billing), además: Claude API o Claude no están configurados, o se alcanzó el [límite](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap) de este mes; `remoteCode` indica cuál. |
| <kbd>Nuevo en 0.9.34</kbd> El agente informa `AGENT_RIGHT_REQUIRED` | Nombró un grupo de sesiones que no existe, y no le permitiste crearlo. No se cambió nada. Consulta [Grupos de sesiones para agentes](#groups). |
| El turn del agente termina mientras espera | La espera chocó con **Max turn duration**. Pídele que use esperas más cortas o que vigile las sesiones en su lugar. |

Todos los códigos aparecen en
[Errores](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#errors).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/agent-sessions/">oar.sh/es/docs/agents-together/agent-sessions/</a>. Los cambios hechos aquí se sobrescriben.</sub>
