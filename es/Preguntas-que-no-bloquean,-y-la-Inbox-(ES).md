<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La propia herramienta de preguntas de un agente (`ask_user`, o una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29)) detiene
su trabajo hasta que respondes. Con [`ask`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#ask) de la herramienta `relay_tool`, un
agente te pregunta y sigue con todo lo que no depende de la respuesta. La
pregunta aparece como una tarjeta en su sesión y en la [Inbox](#inbox), pero
la sesión no espera. <kbd>Nuevo en 0.9.22</kbd> En la sesión, la tarjeta está en la
[lista 📓](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#notebook) de la cabecera, y el
turn que preguntó muestra una línea para ella: **📓 Question for you** (Una pregunta para ti).

<a id="card"></a>

## Cómo es una pregunta

Una pregunta tiene:

- la pregunta, de 500 caracteres como máximo;
- hasta ocho opciones, que se muestran como botones;
- la recomendación del agente: una de las opciones, que aparece marcada, o una
  línea propia: **Recommended: …** (Recomendado: …);
- un detalle, que se muestra plegado, de 2000 caracteres como máximo;
- una urgencia: `now` también te envía una [notificación push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29), `normal` (el
  valor predeterminado) no.

Siempre puedes escribir una respuesta propia en lugar de elegir una opción, o
descartar la pregunta con **Dismiss** (Descartar). Todo lo que muestra una
pregunta lo escribió un agente, quizá en otro relay: OAR lo muestra como texto
sin formato, nunca como formato ni como enlaces.

<a id="answer"></a>

## Cómo recibe el agente tu respuesta

`ask` vuelve de inmediato con el id de la pregunta. Cuando la respondes o la
descartas, el agente se entera enseguida, como un [evento del relay](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) llamado
`question_answered`: tu respuesta, la opción que elegiste o que la
descartaste, y el relay en el que respondiste. El agente no necesita ninguna
suscripción para esto.

Ese evento es automático, como todo evento del relay, y no aprueba nada más.
Su respuesta es tu propia respuesta a esa única pregunta, pero nunca cuenta
como un mensaje tuyo para la [protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard), el número de prompts que los agentes pueden
enviarse entre sí antes de que escribas. Responder a una pregunta no permite a
los agentes seguir más tiempo sin ti.

**Solo tú respondes a una pregunta.** Ningún agente puede hacerlo, tampoco con
`answer_question`. La respondes en su sesión o en la Inbox de este relay.
<kbd>Nuevo en 0.9.27</kbd> Una pregunta de un relay emparejado se responde en ese relay,
con la sesión iniciada allí; la Inbox de un relay emparejado con él la muestra
con **Open there** (Abrir allí) (consulta [La Inbox](#inbox)).
<kbd>Nuevo en 0.9.44</kbd> Cuando ese relay deja que el tuyo la responda, también la
respondes en tu Inbox; consulta [Tarjetas de un relay emparejado](#paired-answers).

Las preguntas no caducan: una se queda hasta que la respondes o descartas, el
agente la retira, o su sesión se elimina. <kbd>Nuevo en 0.9.44</kbd> Archivar la sesión la
conserva salvo que la retires; consulta [Tarjetas de sesiones archivadas](#archived). Una conversación puede
tener como máximo 20 preguntas pendientes, y una sesión como máximo 20
esperándote.

<a id="behalf"></a>

## En nombre de otra sesión

Un agente principal puede preguntarte por una sesión con la que trabaja, por
ejemplo una sesión implementadora que inició:

- en este relay, con las [sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#setup) activadas;
- en un [relay emparejado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29), donde su nivel **Agents may** (Los agentes pueden) debe ser al menos
  **Read and prompt** (Leer y enviar prompts).

Como un prompt a esa sesión, necesita primero tu **Allow** (Permitir) cuando
el agente principal corre en el [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) *ask* o *plan*. La tarjeta
aparece entonces en esa sesión, y tanto esa sesión como el agente principal
reciben la respuesta. Una pregunta sobre una sesión de un relay emparejado se
guarda en ese relay, donde vive la sesión; este relay consulta allí la
respuesta cada pocos segundos mientras la pregunta sigue abierta.

La pregunta de un agente sobre su propia sesión no necesita ningún ajuste ni
ninguna mención.

<a id="stubs"></a>

## Esbozos de plan <kbd>Nuevo en 0.9.40</kbd>

Un agente puede archivar su propia pregunta como esbozo de plan de un
[proyecto](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29) de este relay, con el derecho a
planificar hitos y tramos. La pregunta se muestra como tarjeta, como siempre,
y a la vez se convierte en un tramo planificado del primer hito aparcado del
proyecto: la pregunta es su título y el detalle sus notas.

- **Su clave** es `ps-NNNN`, el siguiente número de esbozo del relay: un solo
  contador para todos los proyectos del relay, por encima de cada clave `ps-`
  con número (`ps-0001`) que tiene. Si antes se dieron números fuera de OAR, el
  mínimo de stubs del proyecto (`stubFloor`, 0 por defecto) guarda el último de
  ellos, y el siguiente esbozo se numera por encima. Solo tú lo pones, con
  `PATCH /api/projects/:id`; la página no tiene campo para ello.
- **Tu respuesta** a la tarjeta, o que la descartaste, se escribe en el tramo.
- <kbd>Nuevo en 0.9.41</kbd> **Mientras el proyecto del esbozo está archivado o en
  traslado**, una respuesta se rechaza y la tarjeta sigue abierta: un aviso da
  el motivo, `PROJECT_ARCHIVED` (desarchiva el proyecto para responder, o
  descarta la tarjeta) o `PROJECT_MOVING` (inténtalo de nuevo en breve). Lo
  mismo vale en la Inbox de un relay emparejado. Descartarla siempre funciona;
  en un proyecto así, el tramo no guarda entonces ninguna nota de ello. Antes
  de 0.9.41 la tarjeta se cerraba y la respuesta nunca llegaba al tramo.
- **Un proyecto sin hito aparcado** lo rechaza, y no se pregunta nada: aparca
  uno primero.

<a id="inbox"></a>

## La Inbox

**📥 Inbox** (Bandeja de entrada), arriba en la barra lateral, junto a **📋 Status** (Estado), muestra
cuántas preguntas te esperan y las abre todas en una lista, en lugar de la
transcripción. <kbd>Nuevo en 0.9.22</kbd> Mientras espera una pregunta urgente, una hecha
con la urgencia `now`, la insignia se pone roja y muestra el número de
preguntas urgentes; el título de la lista dice algo como **Inbox · 1 urgent ·
4 waiting** (Bandeja de entrada · 1 urgente · 4 en espera). La lista tiene:

- las preguntas, y las tarjetas en las que esperan las sesiones: preguntas,
  con el título **Question · the session waits** (Pregunta · la sesión espera), y tarjetas de aprobación, con el título **Approval · the session waits** (Aprobación · la sesión espera);
- <kbd>Nuevo en 0.9.20</kbd> tarjetas del plan, con el título **Plan · ready for review**
  (Plan · listo para revisar); consulta
  [Tarjetas del plan en la Inbox](#plan-cards);
- <kbd>Nuevo en 0.9.28</kbd> la tarjeta de una programación que retiene la protección
  contra bucles, una pregunta urgente en la conversación que la fijó; consulta
  [Una programación
  retenida](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard-schedule);
- de este relay y de cada relay emparejado que responde. Un relay que no
  responde aparece como **Not reachable** (No accesible);
- <kbd>Nuevo en 0.9.22</kbd> un [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check)
  (Comprobación de seguridad) como **Question · the session waits** con la
  línea **Safety check** y solo sus botones **Allow once** (Permitir una vez) y
  **Deny** (Denegar);
- <kbd>Nuevo en 0.9.36</kbd> las tarjetas de los [proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29)
  de este relay: la tarjeta de una importación con **Confirm** (Confirmar) y
  **Discard** (Descartar), un proyecto que se muda aquí como
  **Move · waits on you** (Mudanza · te espera) con **Accept** (Aceptar) y
  **Refuse** (Rechazar), y una regla que propone un agente como
  **Rule · waits on you** (Regla · te espera) con **Add** (Añadir),
  **Edit and add** (Editar y añadir) y **Dismiss** (Descartar);
- <kbd>Nuevo en 0.9.44</kbd> con **Show cards from archived sessions** (Mostrar las
  tarjetas de sesiones archivadas) activado, las tarjetas de las sesiones
  archivadas; consulta [Tarjetas de sesiones archivadas](#archived);
- agrupadas por relay, las más recientes primero, cada una con su sesión (un
  enlace que la abre), su antigüedad y su relay. <kbd>Nuevo en 0.9.32</kbd> Dentro de un
  relay, los elementos se reparten según el
  [grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) de su sesión; consulta [Filtros,
  grupos y plegado](#filters). <kbd>Nuevo en 0.9.22</kbd> Para una
  pregunta de este relay, el enlace abre la sesión con su
  [lista 📓](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#notebook) abierta en esa
  pregunta;
- **All** (Todas), **Mine** (Mías; las sesiones que iniciaste tú) y **Agents** (Agentes; las sesiones que
  inició un agente) para filtrar, <kbd>Nuevo en 0.9.32</kbd> con **Unanswered** (Sin
  responder), **This relay** (Este relay) y **Groups ▾** (Grupos) al lado;
- lo que respondiste o descartaste en el último día, en **Answered in the last
  day** (Respondidas en el último día).

**Qué respondes y dónde:**

| Elemento | En la Inbox |
|---|---|
| Una pregunta en este relay | Elige una opción, escribe una respuesta o pulsa **Dismiss** |
| Una tarjeta en la que espera una sesión de este relay | Se responde aquí como en su sesión; una tarjeta con varios campos o varias selecciones tiene **Open the session to answer** (Abrir la sesión para responder) |
| Una pregunta, una tarjeta de pregunta, una tarjeta del plan, una mudanza de proyecto o una tarjeta de aprobación en un relay emparejado que deja que este relay la responda | <kbd>Nuevo en 0.9.44</kbd> Los botones propios de la tarjeta, con **Open there** al lado; consulta [Tarjetas de un relay emparejado](#paired-answers) |
| Un Safety check en un relay emparejado, una tarjeta de allí con varios campos o varias selecciones, y toda tarjeta de un relay emparejado que ejecuta un OAR más antiguo o no deja que este relay la responda | <kbd>Nuevo en 0.9.27</kbd> Se muestra solo para leer, con la pregunta y sus detalles, y **Open there**, que abre la interfaz web de ese relay en la sesión. Solo se responde en ese relay, por ti con la sesión iniciada allí. Si ese relay ejecuta 0.9.27 o posterior, una pregunta, una tarjeta de pregunta normal o una aprobación también recibe botones de opción (una aprobación: **Answer there**, Responder allí); consulta [Responder en una ventana emergente](#popup) |
| Una tarjeta del plan en este relay | Los botones propios de la tarjeta, como en su sesión |

<kbd>Nuevo en 0.9.27</kbd> De 0.9.27 a 0.9.43, el emparejamiento no transportaba ninguna
respuesta. Antes de 0.9.27, la Inbox respondía las preguntas de un relay
emparejado a través del emparejamiento.

<a id="paired-answers"></a>

### Tarjetas de un relay emparejado <kbd>Nuevo en 0.9.44</kbd>

Las tarjetas de un relay emparejado también se responden aquí, sin salir de
la página, cuando ese relay ejecuta 0.9.44 o posterior y deja que este relay
las responda. En sus **Settings → Relays** (Ajustes → Relays), su entrada para
este relay necesita:

- **prompt** (Leer y enviar prompts) para preguntas, tarjetas de pregunta,
  tarjetas del plan y mudanzas de proyectos;
- **full** (Acceso total) para tarjetas de aprobación y permisos de Claude
  Cloud.

Un relay con **read** (Solo lectura) no acepta ninguna respuesta desde aquí.
Las aprobaciones y los permisos de Claude Cloud necesitan **full** fijado por
el propietario de ese relay: si este relay añadió aquel en un solo sentido, su
nivel allí es el predeterminado, así que esas tarjetas se responden allí, y
aquí dicen por qué y conservan **Open there**.

La respuesta va por el emparejamiento. Ese relay mantiene la comprobación de
respuesta única, así que una tarjeta respondida allí entretanto lo indica, y
la Inbox la muestra tal como está ahora. **Open there** sigue al lado de los
botones. Un Safety check solo se responde en su propio relay. Ningún agente
responde a través del emparejamiento.

El encabezado y las tarjetas de cada relay emparejado indican si está
**online** (En línea) u **offline** (Sin conexión): si respondió o no a la
última lectura de la Inbox.

**Respuestas retenidas.** Una respuesta a un relay que no la acepta en 15
segundos, por ejemplo uno sin conexión, se guarda aquí:

- la tarjeta dice **Waiting for <relay>, held since …** con **Withdraw**
  (Retirar), y ya no cuenta como pendiente;
- este relay envía las respuestas retenidas en orden en cuanto ese relay
  vuelve;
- hasta entonces, **Withdraw** retira una, y nunca se envía; una que ya va de
  camino dice **Sending to <relay> now**;
- una respuesta retenida que ese relay rechaza después, por ejemplo porque se
  respondió allí entretanto, queda **Lost**: su tarjeta dice por qué durante un
  día, y la Inbox te avisa una vez <kbd>Nuevo en 0.9.47</kbd> en el primer navegador que
  la ve;
- una respuesta cuya tarjeta no aparece en la lista, porque su relay está sin
  conexión, se muestra bajo el encabezado de ese relay.

La sesión que preguntó sigue esperando hasta que llega la respuesta.

Solo respondes tú. Ningún agente responde ni descarta una tarjeta o una
pregunta, ni de su propia conversación ni de otra: `answer_question` de
`relay_tool` se rechaza con *Only the person can answer questions; ask them in
the relay UI*. Consulta [Lo que pueden hacer los
agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens).

<a id="popup"></a>

### Responder en una ventana emergente <kbd>Nuevo en 0.9.27</kbd>

<kbd>Nuevo en 0.9.44</kbd> Esto es para las tarjetas de un relay emparejado que no deja que
este relay las responda aquí; consulta [Tarjetas de un relay
emparejado](#paired-answers). Un botón de opción en uno de esos elementos abre
la página de ese relay en una ventana pequeña, con la tarjeta completa, tu
opción elegida y **Confirm** (Confirmar). El enlace por sí solo no responde nada:

- **Confirm** se activa un momento después de que aparezca la ventana y de que
  muevas el puntero o pulses una tecla en ella, para que un doble clic en otra
  página no pueda caer sobre él. Envía el texto de la opción de ese relay.
- Si allí no tienes la sesión iniciada, la ventana muestra primero el cuadro de
  inicio de sesión, *Sign in to <relay> to answer*, y después la pregunta.
- La ventana se cierra sola tras la respuesta, y la Inbox se actualiza cuando
  vuelves.
- Las tarjetas del plan, las tarjetas con campos y las de selección múltiple
  conservan **Open there**.
- En un iPhone o iPad, un OAR instalado en la pantalla de inicio abre la
  ventana en Safari, que guarda su propio inicio de sesión: inicia sesión una
  vez en el otro relay en Safari.

Para iniciar sesión en tus relays emparejados y activar sus notificaciones
push, usa **Settings → Relays → This browser on your paired relays** (Ajustes →
Relays → Este navegador en tus relays emparejados).

En un teléfono, la Inbox es una sola columna con botones de ancho completo.

<kbd>Nuevo en 0.9.20</kbd> Un bloque plegable que abres en la Inbox, un plan o los
**Details** (Detalles) de una pregunta, sigue abierto mientras la lista se
actualiza en segundo plano, hasta que lo cierras o su elemento sale de la
lista. Lo mismo vale para los **Details** de una pregunta en su tarjeta dentro
de la sesión. Antes, cada actualización los cerraba.

<kbd>Nuevo en 0.9.32</kbd> Esas actualizaciones también dejan en su sitio la tarjeta que
estás leyendo: una pregunta nueva que se lista encima, o una de encima que se
responde y pasa bajo el separador, ya no mueve la lista bajo tus ojos. Una
pregunta nueva por encima de ti sigue contando en el título y en la insignia;
desplázate hacia arriba para verla. En un teléfono, abrir un cuadro de
respuesta (se abre el teclado) ya no lanza la Inbox a otro sitio ni a su
final.

<a id="filters"></a>

### Filtros, grupos y plegado <kbd>Nuevo en 0.9.32</kbd>

La barra sobre la lista reúne los filtros y los botones de plegado:

- **All**, **Mine** y **Agents**: de quién son las sesiones que se muestran.
- **Unanswered** oculta lo que se respondió o se descartó en el último día.
- **This relay** oculta los relays emparejados.
- Dentro de cada relay, los elementos se reparten según el
  [grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) de su sesión: un subtítulo por
  grupo, por nombre, con **No group** (Sin grupo) al final, cada uno con sus
  propias partes en espera y respondidas. Un relay cuyos elementos están todos
  en el mismo grupo no tiene subtítulo.
- **Groups ▾** lista los grupos que tienen elementos; los de un relay
  emparejado llevan el nombre de ese relay. Marca algunos para ver solo esos;
  si no hay ninguno marcado, se muestran todos.
- **➖**, a la derecha de la barra, pliega cada tarjeta a una sola línea: su
  tipo, **urgent** (urgente), su antigüedad, la primera línea de la pregunta y
  la sesión. Un clic en esa línea vuelve a abrir la tarjeta, y **➕** las abre
  todas.
- El **›** junto al tipo de una tarjeta pliega solo esa tarjeta. El **›** de
  un encabezado de relay o de grupo pliega toda la sección hasta dejar solo su
  nombre y sus recuentos, como *3 waiting · 2 answered*.

Una pregunta nueva llega desplegada. Los filtros y las tarjetas plegadas se
guardan en este navegador entre recargas; un **Mine** o **Agents** que hubieras elegido
antes de 0.9.32 se conserva. La
[lista 📓](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#notebook-list) de una sesión
también tiene **Unanswered** y **➖**, compartidos con la Inbox.

Los elementos de un relay emparejado se reparten por grupo en cuanto ese relay
ejecuta 0.9.32 o posterior; uno más antiguo lista sus elementos sin grupos.

<a id="plan-cards"></a>

### Tarjetas del plan en la Inbox <kbd>Nuevo en 0.9.20</kbd>

Para cada sesión que no está eliminada ni archivada, la Inbox lista su
[tarjeta del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) más reciente que te espera.
El plan está plegado bajo **The plan** (El plan), y la tarjeta tiene sus
propios botones, que funcionan como en la sesión. En una
[sesión de solo plan](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#plan-only) hacen la misma
pregunta antes de un botón que sale del modo plan. Las tarjetas del plan
cuentan en la insignia de **Inbox**.

Las tarjetas del plan que resolviste en el último día se quedan bajo el
separador y dicen qué elegiste, por ejemplo **Chosen: Approve plan** (Elegido:
Aprobar el plan).

<kbd>Nuevo en 0.9.44</kbd> La tarjeta del plan de un relay emparejado muestra su plan y sus
botones cuando ese relay deja que este la responda (consulta [Tarjetas de un
relay emparejado](#paired-answers)); si no, solo su título y su estado, con
**Open there**.

<a id="archived"></a>

### Tarjetas de sesiones archivadas <kbd>Nuevo en 0.9.44</kbd>

Archivar una sesión conserva sus preguntas sin responder. Cuando la sesión
tiene alguna, **Archive** (Archivar) pregunta antes:

- conservarlas;
- retirarlas: se cierran, y no se avisa a nadie;
- o cancelar.

Un agente que archiva una sesión con `relay_tool` las conserva y se le dice
cuántas, por ejemplo `2 unanswered cards kept`.

Una tarjeta conservada sale de la Inbox y de su recuento. **Show cards from
archived sessions**, desactivado por defecto, vuelve a listar esas tarjetas,
marcadas como **archived session** (sesión archivada), junto con:

- las tarjetas que retiró un archivado, en solo lectura, durante una semana
  más o menos;
- las tarjetas de sesiones archivadas en relays emparejados que ejecutan
  0.9.44 o posterior.

Respondes a una pregunta conservada como a cualquier otra. La sesión
archivada no se despierta, y la sesión que preguntó se entera en cuanto está
activa. Desarchivar la sesión devuelve a la Inbox sus tarjetas conservadas.

Antes de 0.9.44, archivar cancelaba las preguntas de una sesión. Solo los
archivados desde 0.9.44 las conservan: las tarjetas que canceló un archivado
anterior siguen canceladas.

<a id="paired-approvals"></a>

### Tarjetas de aprobación en un relay emparejado <kbd>Nuevo en 0.9.20</kbd>

La tarjeta de aprobación de un relay emparejado dice de qué se trata, nunca lo
que enviaría el agente. Su primera línea indica el tipo, y después una línea
indica el relay y la solicitud:

```text
New session · the session waits
build-box · New session requested by 'Release lead': Review server, claude-sonnet-5-5
```

Los otros tipos son **Loop guard** (Protección contra bucles), por ejemplo
`build-box · Loop guard: 30
prompts by 'Release lead'`, **Write** (Escritura), **Session settings**
(Ajustes de la sesión), **Watch** (Vigilancia) y **Start sessions** (Iniciar
sesiones). El nombre entre comillas es la sesión que pregunta. El prompt, la
respuesta o la pregunta del agente nunca salen de su relay, y la tarjeta tiene
**Open there**. <kbd>Nuevo en 0.9.44</kbd> También tiene sus botones cuando ese relay deja
que este responda aprobaciones; consulta [Tarjetas de un relay
emparejado](#paired-answers). Un relay anterior a 0.9.20 muestra en su lugar
«An Allow / Deny card on that relay.». <kbd>Nuevo en 0.9.28</kbd> Una tarjeta de la
protección contra bucles se responde en su propio relay, con sus tres
opciones allí, y ese relay siempre envía él mismo la notificación push.

Este relay consulta cada relay emparejado más o menos cada 20 segundos, aunque
no haya ningún navegador abierto, así que la insignia de **Inbox** se pone al
día en unos 20 segundos. Una tarjeta a la que espera un turn de allí también
puede [avisarte](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#paired-relays).

<kbd>Nuevo en 0.9.17</kbd> La Inbox se abre arriba del todo la primera vez tras cargar la
página. Después se abre donde la tenías desplazada cuando la dejaste por
última vez. Antes se abría a la altura de desplazamiento de la transcripción
a la que sustituía.

<a id="lifetime"></a>

## Cuándo termina una pregunta

- La respondes o la descartas.
- El agente que preguntó la retira con `withdraw`.
- Su sesión se elimina: sus preguntas pendientes terminan sin avisar a nadie.
  <kbd>Nuevo en 0.9.44</kbd> Cuando se archiva, se quedan salvo que las retires; consulta
  [Tarjetas de sesiones archivadas](#archived). Antes de 0.9.44 archivar
  también las terminaba. La [compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) las traslada a la nueva conversación.
- Se quita el emparejamiento con el relay en el que se hizo.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/questions/">oar.sh/es/docs/agents-together/questions/</a>. Los cambios hechos aquí se sobrescriben.</sub>
