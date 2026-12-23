<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Question-cards) · [Deutsch](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cuando un agente necesita que tomes una decisión, pregunta con una tarjeta de
pregunta en la conversación en lugar de adivinar. Respondes en la tarjeta, desde
cualquier dispositivo, y el agente sigue con tu respuesta. La tarjeta es igual
en todos los proveedores; esta página trata de cómo responderla. Qué herramienta
llama un agente para preguntar, y sus parámetros, están en la página
[ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29).

<a id="where"></a>

## Dónde ves una tarjeta

- **En la conversación.** La tarjeta está al final de la transcripción. Su línea
  superior nombra el proveedor que pregunta, el modo del relay de la
  conversación y la hora; el proveedor aparece como *Claude question* (Pregunta de
  Claude), *Cursor question* (Pregunta de Cursor), etc. Bajo la pregunta va una nota breve sobre por qué se
  hizo, y abajo la línea *Waiting for your answer* (Esperando tu respuesta), con
  la hora a la que caduca la tarjeta.
- **En la lista de conversaciones.** La fila muestra **N open** (N abiertas), y
  el título se pone en rojo mientras la sesión te espera. Consulta
  [La lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#row).
- **En la cabecera.** Un botón dice **❓ 1 open question** (1 pregunta abierta)
  (o el número que sea). Cuando las tarjetas abiertas están en otra conversación,
  añade *latest in* (la más reciente en) y el título de esa conversación. Hacer
  clic en él abre la conversación con la tarjeta más reciente. <kbd>Nuevo en 0.9.21</kbd>
  El botón se sitúa entre el título y los botones de la cabecera, así que **︙**
  se queda en el borde derecho. Donde falta sitio, como en un teléfono en
  horizontal o una ventana estrecha, se encoge a un chip **❓ N**; en una
  cabecera más ancha ocupa como mucho el 40 % de la fila y termina en «…».
  Cuando ni siquiera el chip cabe junto al título, ocupa una fila propia, y en
  un teléfono en vertical siempre lo hace. <kbd>Nuevo en 0.9.22</kbd> Las preguntas que un
  agente hace sin esperar no se cuentan ahí: están detrás de
  [📓](#notebook).
- **Como [notificación push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events)**, si activaste **Questions from the agent** (Preguntas del agente)
  en **Settings → Notifications** (Ajustes → Notificaciones). Las notificaciones
  solo se envían mientras ningún dispositivo tiene OAR en primer plano. Una
  notificación puede llevar hasta tres de las opciones como botones, tantas como
  muestre tu dispositivo, para que puedas responder sin abrir OAR. Una opción de
  más de 120 caracteres no recibe botón. Si la respuesta no llega (la tarjeta se
  respondió en otro sitio, ha caducado o estás sin conexión), tocar abre la
  conversación en su lugar. Consulta
  [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#notifications).

<a id="answering"></a>

## Responder a una tarjeta

<a id="choices"></a>

### Opciones

Una pregunta con opciones muestra un botón por opción. Un clic es la respuesta;
no hay un segundo paso.

Si una opción necesita más explicación, el agente puede describirla. Las
descripciones aparecen como líneas bajo la pregunta.

<a id="several"></a>

### Varias respuestas

Algunas preguntas admiten más de una respuesta. La tarjeta muestra entonces una
casilla por opción y un botón **Reply with selection** (Responder con la
selección). Marcar no responde nada. **Reply with selection** envía todas las
opciones marcadas, en el orden en que las lista la tarjeta, y lo que hayas
escrito en el cuadro como un elemento más, separados por `, `:

```text
PostgreSQL, SQLite, needs a read replica
```

Si no hay nada marcado ni escrito, el botón no hace nada.

Claude, DeepSeek, Claude Cloud y Cursor indican por sí mismos cuándo se admiten
varias respuestas. En Copilot, la tarjeta muestra las casillas cuando el agente
lo indicó o formuló la pregunta como «select all that apply» <kbd>Nuevo en 0.9.3</kbd>.
Cualquier tarjeta de Copilot con dos o más opciones tiene además un interruptor
**Select several** (Seleccionar varias) bajo las opciones, para que puedas dar
varias respuestas cuando el agente no lo ofreció. Activarlo o desactivarlo
conserva lo que hayas marcado. Una solicitud de Copilot que exige exactamente una
de las opciones ofrecidas no tiene interruptor. Las tarjetas de Claude y DeepSeek
nunca tienen el interruptor: siguen lo que pidió el agente.

<a id="free-text"></a>

### Texto libre

Todas las tarjetas salvo un formulario y una [tarjeta de aprobación](#approvals)
tienen un cuadro *Type a reply…* (Escribe una respuesta…), para que puedas responder con tus propias palabras en lugar de
elegir. Escribe y pulsa **Reply** (Responder), o pulsa Ctrl+Enter
(Cmd+Enter en un Mac).
En una tarjeta con casillas, el cuadro dice *Add another answer or a note
(optional)…* (Añade otra respuesta o una nota, opcional…), y Ctrl/Cmd+Enter
envía las opciones marcadas con tu texto, como hace **Reply with selection**.

Una pregunta sin opciones es solo de texto libre. Las tarjetas de aprobación no
tienen cuadro, salvo la tarjeta de permiso de Copilot; consulta [Tarjetas de aprobación](#approvals).

<a id="forms"></a>

### Formularios

Cuando un agente necesita varios valores a la vez, la tarjeta es un formulario
con un campo por valor y un botón **Submit** (Enviar). Un campo marcado con `*`
es obligatorio. Un campo puede llevar una descripción bajo su nombre y un valor
predeterminado ya rellenado.

| Campo | Lo que ves |
|---|---|
| Texto | Un cuadro de texto. Un campo que el agente marcó como dirección de correo o enlace recibe un cuadro para eso. |
| Número | Un cuadro numérico. Para un número entero, un decimal se recorta a su parte entera. |
| Sí o no | Una casilla con la etiqueta **Yes** (Sí). Sin marcar envía *no*. |
| Una de varias | Una lista desplegable. Su primera línea es *Select…* (Selecciona…) para un campo obligatorio y *(none)* (ninguno) para uno opcional. |
| Una lista | Una casilla por cada valor permitido. Sin lista de valores, un cuadro de texto en el que separas las entradas con comas. |

**Submit** envía el formulario al relay, que lo comprueba. Un problema aparece
encima del botón y no se envía nada: por ejemplo *Port is required* (Port es
obligatorio) o *Environment: value not allowed* (Environment: valor no
permitido). Un campo que dejas vacío toma su valor predeterminado, si lo tiene.
El agente recibe tus valores por campo. Lo que escribes se queda en el
formulario mientras la tarjeta está abierta.

<a id="questions"></a>

### Varias preguntas

Claude, DeepSeek, Claude Cloud y Cursor pueden hacer varias preguntas en una
sola llamada a herramienta (hasta cuatro en Cursor). No llegan como una tarjeta
con varias partes. Recibes una tarjeta cada vez: la siguiente pregunta aparece
cuando has respondido la anterior, y cada tarjeta se responde como cualquier otra
y tiene su propio límite de tiempo. Cuando un agente necesita varios valores
juntos, usa un [formulario](#forms).

<a id="approvals"></a>

## Tarjetas de aprobación

El propio OAR, y algunos proveedores, te piden que apruebes una acción. Estas
tarjetas ofrecen dos botones, y las propias de OAR solo las puedes responder tú:
otro agente, en este relay o en otro, no puede responderlas.

| Tarjeta | Se pide cuando | Botones |
|---|---|---|
| Iniciar sesiones | Un agente quiere iniciar su primera sesión en este relay. Consulta [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#approval). | **Allow** (Permitir), **Deny** (Denegar) |
| Vigilar sesiones | Un agente quiere suscribirse a lo que pasa en otras sesiones. Consulta [Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29). | **Allow**, **Deny** |
| Acción de escritura | En modo *ask* o *plan*, un agente quiere enviar, iniciar, responder, detener o archivar en otra sesión o en un relay emparejado. | **Allow**, **Deny** |
| Protección contra bucles | Un agente ha enviado 30 prompts a otros agentes sin un mensaje tuyo, o <kbd>Nuevo en 0.9.28</kbd> el número fijado en **Loop guard** (Protección contra bucles). Consulta [La protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard). | **Allow**, <kbd>Nuevo en 0.9.28</kbd> **Allow for this session** (Permitir en esta sesión), **Deny** |
| Permiso de herramienta en Claude Cloud | El agente en la nube pide usar una herramienta. | **Allow**, **Deny** |
| Permiso de herramienta en Copilot en modo *ask* | Copilot quiere ejecutar una herramienta que cambia algo. La lectura no se pregunta. La tarjeta describe la acción. | **Approve** (Aprobar), **Deny** |
| **Safety check** (Comprobación de seguridad) <kbd>Nuevo en 0.9.22</kbd> | Claude Code marca una llamada a herramienta de una sesión de Claude, Claude API o DeepSeek como reservada a una persona, o <kbd>Nuevo en 0.9.27</kbd> una edición de un archivo que marca como sensible. Consulta [Safety check](#safety-check). | **Allow once** (Permitir una vez), **Deny** |

> [!WARNING]
> **Las tarjetas de aprobación solo admiten sus botones**
>
> Las tarjetas de aprobación propias de OAR, la tarjeta de permiso de herramienta
> de Claude Cloud y el [Safety check](#safety-check) no tienen cuadro de
> respuesta. Se responden solo con sus botones, y el relay rechaza el texto
> escrito para ellas; la tarjeta sigue abierta. Haz clic en **Allow** o **Deny**,
> y en un Safety check en **Allow once** o **Deny**.

La tarjeta de permiso de Copilot es la única que conserva su cuadro de
respuesta. Cualquier cosa que escribas ahí que no sea *Approve* deniega la
acción, y tu texto llega al agente como motivo. Un simple **Deny** solo le dice
que lo has rechazado.

Cuándo aparece cada una de las tarjetas del relay, y qué cubre **Allow**, está
en la página [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#approvals). Un
plan que el agente quiere que revises no es una tarjeta de pregunta; consulta el
[tablero del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29).

<a id="safety-check"></a>

### Safety check (Comprobación de seguridad) <kbd>Nuevo en 0.9.22</kbd>

Las sesiones de [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29), [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29)
y [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29) se ejecutan sobre Claude Code, y el
relay permite las llamadas a herramientas por las que pregunta Claude Code. Hay
un tipo que ya no permite: una llamada que Claude Code marca como reservada a
una persona, que ninguna regla ni aprobación automática puede permitir. Un
`rm -rf` de la carpeta de trabajo o de una carpeta del sistema es una de ellas.
Una llamada así espera ahora en una tarjeta **Safety check**, en su sesión y en
la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox), hasta que decidas.

La tarjeta muestra, de arriba abajo:

- la línea fija *Claude Code marks this as person-only: no rule or automatic
  approval may allow it. Allow it once?*;
- `Reason:` y el motivo que da Claude Code, en una línea;
- la herramienta y lo que ejecutaría, y luego el comando entero, cada línea
  detrás de `│`, con los saltos de línea marcados como `⏎`. Los caracteres que
  no podrías ver o que reordenan el texto, como caracteres de control, espacios
  de ancho cero y marcas de dirección, aparecen como `\u{…}` con su código, por
  ejemplo `\u{200B}`, en el comando y en el motivo. <kbd>Nuevo en 0.9.27</kbd> Lo mismo
  vale para los guiones suaves, los operadores invisibles (U+2060 a U+2064),
  los caracteres de etiqueta (U+E0000 a U+E007F), los selectores de variación
  (U+FE00 a U+FE0F, U+E0100 a U+E01EF), el combinador de grafemas, el
  separador de vocales mongol, los rellenos del hangul y el patrón braille en
  blanco;
- la nota *Claude Code needs a person to approve this before it runs. Nothing
  runs until you choose.*

```text
Claude Code marks this as person-only: no rule or automatic approval may allow it. Allow it once?

Reason: Dangerous rm operation on working directory or its ancestor: /home/dev/projects/shop

Bash command:
│ rm -rf /home/dev/projects/shop
```

Lo que hace:

- **Allow once** deja que se ejecute esa única llamada. No
  añade ninguna regla, así que la siguiente llamada de ese tipo vuelve a
  preguntar.
- **Deny** deja el comando sin ejecutar. La tarjeta no tiene cuadro de
  respuesta, y una respuesta escrita se rechaza.
- Solo tú puedes responderla. Ningún agente, de este relay ni de otro, la ve
  entre las preguntas de una sesión, y `answer_question` se rechaza para ella.
  Un agente que [vigila](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) la sesión
  recibe aun así un evento `question_asked` por ella, marcado *(a Safety check:
  the user's to answer)* y sin su id de pregunta. <kbd>Nuevo en 0.9.27</kbd> El evento solo
  lleva la primera línea fija de la tarjeta y, para un archivo sensible, la
  línea `File:`: nunca el comando ni el cambio.
- El comando tampoco se ejecuta cuando no llega respuesta dentro del
  [tiempo límite](#waiting) de la pregunta, cuando se detiene el turn y cuando
  el relay no puede mostrar la tarjeta. Un comando de más de 8.000 caracteres se
  rechaza sin tarjeta.
- Al agente se le dice que el comando no se ejecutó y por qué, y que no lo
  esquive dividiéndolo, metiéndolo en un script o ejecutándolo con otra
  herramienta.

Lo que no hace: <kbd>Nuevo en 0.9.27</kbd> aparte de las ediciones de archivos sensibles
(abajo), no pregunta por nada más. Todas las demás llamadas a
herramientas de estas sesiones se siguen permitiendo como antes. Claude Cloud
tiene sus propias tarjetas de permiso de herramienta y no tiene Safety check.
Una sesión funciona con el Safety check en cuanto su worker ejecuta 0.9.22;
consulta las [notas de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-22).

<a id="sensitive-files"></a>

#### Ediciones de archivos sensibles <kbd>Nuevo en 0.9.27</kbd>

La misma tarjeta pregunta antes de una edición (Write, Edit, MultiEdit,
NotebookEdit) de un archivo que Claude Code marca como sensible, porque un
cambio ahí puede alterar cómo se comporta git, una shell o una herramienta.
Aparece en todos los modos del relay: *plan*, *ask*, *agent* y *autopilot*.
Antes de 0.9.27 una edición así se permitía. La tarjeta muestra:

- la línea fija *Claude Code marks this file as sensitive: a change here can
  alter how git, your shell or your tools behave. Allow this edit once?*;
- `Reason:` y el motivo de Claude Code;
- `File:` y la ruta del archivo;
- todo el texto nuevo del cambio, cada línea detrás de `│`, con los caracteres
  ocultos o que reordenan el texto como `\u{…}` (`Change, 3 lines:`; un
  MultiEdit muestra `Change 1 of 2`, `Change 2 of 2`);
- la nota *Claude Code needs a person to approve a change to a sensitive
  file. Nothing changes until you choose.*

```text
Claude Code marks this file as sensitive: a change here can alter how git, your shell or your tools behave. Allow this edit once?

Reason: …

File: /home/dev/projects/shop/.git/hooks/pre-commit

Change, 2 lines:
│ #!/bin/sh ⏎
│ npm test
```

**Allow once** permite esa única edición y nada más: no añade ninguna regla
ni activa ningún modo, y las ofertas propias de Claude Code, como aceptar
ediciones durante la sesión, se ignoran. La siguiente edición así vuelve a
preguntar; no hay «permitir siempre». **Deny**, la falta de respuesta dentro
del tiempo límite, un turn detenido o un relay que no puede mostrar la tarjeta
dejan el archivo sin cambios, y al agente se le dice que no lo esquive. Un
cambio de más de 8.000 caracteres se rechaza sin tarjeta, `Not changed: too
large to show for approval; make the change in smaller edits.` Un comando de
shell que el propio Claude Code marca para un archivo así recibe la misma
tarjeta, que muestra el comando.

El relay no tiene una lista propia: sigue la de Claude Code, en el Claude
Agent SDK que fija el relay. Esa lista incluye, entre otros:

- cualquier ruta que contenga una de estas carpetas, con cualquier combinación
  de mayúsculas y minúsculas: `.git`, `.vscode`, `.idea`, `.claude`, `.husky`,
  `.cargo`, `.devcontainer`, `.yarn`, `.mvn` o `.config/git`. Dentro de
  `.claude` no se pregunta por `skills/`, `agents/`, `commands/`, `worktrees/`
  ni por un `scheduled_tasks.json` en el nivel superior, ni por el archivo del
  plan de la sesión en `~/.claude/plans`;
- archivos de inicio de la shell como `.bashrc`, `.bash_profile`, `.zshrc`,
  `.profile` y `.envrc`; `.gitconfig` y `.gitmodules`; ajustes de gestores de
  paquetes como `.npmrc`, `.yarnrc` y `bunfig.toml`; `.mcp.json` y
  `.claude.json`; ajustes de hooks y de herramientas de compilación como
  `.pre-commit-config.yaml`, `lefthook.yml` y `.bazelrc`;
- los archivos de ajustes de Claude Code.

No incluido: leer un archivo así, o enviarlo a través del relay como adjunto,
archivo de una unidad o vista previa, no pregunta nada. Un comando de shell que escribe un archivo así de una forma que
Claude Code no marca, a través de un script u otro programa, se ejecuta como
cualquier otro comando. La tarjeta revisa las ediciones del agente; no es un
sandbox.

<a id="waiting"></a>

## Mientras una tarjeta está abierta

- **El turn espera.** El agente no hace nada hasta que respondes. Un turn que
  espera una tarjeta nunca se considera atascado, por mucho que tarde.
- **El botón de enviar.** En Claude, DeepSeek y Copilot, un
  mensaje que envías durante un turn normalmente corrige su rumbo. Con una
  tarjeta abierta, el botón dice en cambio **Queue** (Poner en cola), y su
  información emergente dice *Will steer in after you answer the question*
  (Corregirá el rumbo cuando respondas la pregunta). El mensaje se retiene y
  entra en el turn en cuanto has respondido. En los demás proveedores, el botón
  dice **Queue** de todos modos. Consulta
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29).
- **Cuánto espera.** 8 horas;
  consulta [Cuánto espera una tarjeta](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29#timeout).
  La tarjeta muestra cuándo caduca. Después desaparece, y al agente se le dice:

  ```text
  [No user response before timeout — continue according to the current relay mode.]
  ```

  Lo que hace entonces depende del agente y del
  [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#agent-tools).
- **Detener.** Detener el turn termina la espera del agente. La tarjeta
  desaparece y ya no se puede responder. Un turn que se cancela o falla cierra
  sus tarjetas de la misma forma. <kbd>Nuevo en 0.9.29</kbd> Lo mismo ocurre al cancelar
  un mensaje en cola o de corrección de rumbo: una tarjeta planteada por un
  intento anterior de ese mensaje aparece como cancelada al instante.
- **Un reinicio del relay.** El relay conserva sus tarjetas abiertas durante un
  reinicio, y la espera del agente lo supera. Una tarjeta no se responde sola
  porque el relay haya estado inaccesible un momento.

<a id="elsewhere"></a>

## Responder desde otro sitio

<kbd>Nuevo en 0.9.16</kbd> La [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox) de la barra lateral lista todas las tarjetas que espera una sesión, en
este relay y en los relays emparejados, junto con las preguntas que los agentes
hicieron sin esperar. Una tarjeta de este relay se responde ahí como en su
sesión; la tarjeta de un relay emparejado se abre allí.

- **Otro dispositivo.** Las tarjetas son del relay, no del navegador. Una
  respuesta en tu teléfono cierra la tarjeta en tu portátil. Una segunda
  respuesta a una tarjeta ya respondida se rechaza.
- **Sin conexión.** Si tu dispositivo no tiene conexión cuando respondes, la
  respuesta se pone en cola con el aviso *You are offline. Answer queued — it
  will send when the connection returns.* (Estás sin conexión. Respuesta en cola:
  se enviará cuando vuelva la conexión.)
- **claude.ai.** Una tarjeta de una conversación de [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29), sea una pregunta o un
  permiso de herramienta, también se puede responder en claude.ai. La tarjeta
  desaparece en OAR.
- **Ningún otro agente.** <kbd>Nuevo en 0.9.27</kbd> Ningún agente responde ni descarta
  una tarjeta, de su propia sesión o de otra, en este relay o en uno
  emparejado: [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#answer-question)
  se rechaza con *Only the person can answer questions; ask them in the relay
  UI*. Antes de 0.9.27, un agente podía responder una tarjeta de pregunta
  normal de otra sesión. Consulta [Lo que pueden hacer los agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens).
- **La tarjeta de un relay emparejado** se responde en ese relay, con la sesión
  iniciada allí. La Inbox de aquí la muestra con **Open there** (Abrir allí),
  y, para un relay con 0.9.27, con botones de opción que la abren allí en una
  ventana pequeña; consulta
  [Responder en una ventana emergente](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#popup).
  <kbd>Nuevo en 0.9.44</kbd> Cuando ese relay deja que este la responda, también se
  responde en la Inbox de aquí; consulta
  [Tarjetas de un relay emparejado](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#paired-answers).

<a id="after"></a>

## Después de responder

La tarjeta desaparece de la conversación en todos los dispositivos. En el
dispositivo en el que respondiste, aparece un aviso breve durante unos segundos:
*Answer received: …* (Respuesta recibida: …) con tu respuesta, y después *Agent
continuing…* (El agente continúa…). El agente recibe tu respuesta: el texto de la
opción, las opciones unidas, tus palabras o los valores del formulario. El turn
sigue.

OAR no guarda la tarjeta, la pregunta ni tu respuesta como mensaje en la
conversación, y al recargar no aparece ninguna. Lo que el agente escribe sobre tu
respuesta forma parte de su respuesta. Las tarjetas que caducaron o se cerraron
al detener el turn desaparecen de la misma forma.

Una respuesta es definitiva. Una tarjeta no se puede reabrir ni cambiar. Si
elegiste mal, envía un mensaje al agente y díselo; es un mensaje normal en la
conversación.

<a id="notebook"></a>

## 📓 Preguntas que no bloquean <kbd>Nuevo en 0.9.22</kbd>

Una pregunta que un agente hace con [`ask`](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29)
de `relay_tool` no detiene su turn, así que no es una tarjeta al final de la
conversación. La conversación la guarda detrás de **📓** en la cabecera, y el
turn que preguntó muestra una línea para ella.

<a id="notebook-button"></a>

### 📓 en la cabecera

- **📓** aparece mientras la conversación abierta tiene una pregunta en espera,
  con el número al lado. Es el primero de los botones de iconos de la cabecera.
  Cuando la cabecera no tiene sitio para él, es **📓 Questions (2 open)**
  (Preguntas, 2 abiertas) en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons). Su
  información emergente dice algo como *Questions (2 open)*.
- Mientras espera una pregunta urgente, una que el agente hizo con la urgencia
  `now`, el número es el de las urgentes, en rojo, y la información emergente
  dice algo como *Questions (1 urgent of 3 open)*. La entrada del menú `︙` dice
  entonces **📓 Questions (1 urgent)** (Preguntas, 1 urgente). La insignia de
  **Inbox** (Bandeja de entrada) en la barra lateral se pone roja igual y
  muestra el número de urgentes.
- Solo cuentan las preguntas que no bloquean de esta conversación. Las tarjetas
  en las que espera un turn conservan el botón **❓** [de arriba](#where). Una
  vista compartida de solo lectura no tiene 📓.

<a id="notebook-list"></a>

### La lista

Un clic en 📓 abre la lista debajo, con un título como **📓 Questions · 1 urgent
· 3 open** (Preguntas · 1 urgente · 3 abiertas):

- las preguntas en espera, las urgentes primero, cada grupo con la más reciente
  primero. Cada una es la tarjeta entera: la pregunta, la recomendación del
  agente, sus **Details** (Detalles) ya abiertos, las opciones, un cuadro *Or
  type an answer…* (O escribe una respuesta…), o *Your answer…* (Tu respuesta…)
  cuando la pregunta no tiene opciones, **Answer** (Responder) y
  **Dismiss** (Descartar);
- en **Answered in the last day** (Respondidas en el último día), las preguntas
  respondidas, descartadas, retiradas o canceladas en las últimas 24 horas, cada
  una con su resultado, como *Answered: Option B* (Respondida: Option B).

Responder deja la lista abierta, así que puedes repasar varias preguntas
seguidas. Un pliegue **Details** que cierres sigue cerrado mientras la lista
esté abierta. **✕**, Esc, un clic fuera de la lista o abrir otra conversación la
cierran.

<kbd>Nuevo en 0.9.32</kbd> La parte superior de la lista tiene **Unanswered** (Sin
responder), que oculta lo respondido en el último día, y **➖** / **➕**, que
pliegan cada pregunta a una sola línea y las vuelven a abrir. Ambos se
comparten con la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#filters): una
tarjeta plegada aquí también queda plegada allí. Mientras el puntero o el foco
están en la lista, esta ya no se mueve cuando cambia la cabecera de arriba; se
vuelve a colocar en cuanto sales de ella.

En un teléfono, de 680 píxeles de ancho o menos o en horizontal, la lista ocupa
todo el ancho bajo la cabecera, sobre la página oscurecida, y un toque en la
parte oscurecida la cierra. Los botones de opción, **Answer** y **Dismiss**
ocupan la mitad del ancho, así que la otra mitad queda libre para desplazarse.

<a id="notebook-line"></a>

### Una línea en el turn que preguntó

La pregunta aparece como una línea en la burbuja del turn que la hizo: en vivo
mientras ese turn corre, y luego en su respuesta. Mientras espera, la línea
dice **📓 Question for you** (Una pregunta para ti), con **· urgent** (urgente)
si es urgente. Después dice **📓 Answered: …** (Respondida: …) con la opción o
el comienzo de tu respuesta, **📓 Dismissed** (Descartada) o **📓 Withdrawn**
(Retirada). Un toque en la línea abre 📓 en esa pregunta. Antes de 0.9.22, las
tarjetas enteras estaban al final de la conversación. <kbd>Nuevo en 0.9.32</kbd> Cuando
una de esas líneas por encima de ti cambia, de en espera a *Answered: …*, el
texto que estás leyendo ya no se mueve.

Una pregunta en espera cuyo turn no está en la página aparece en su lugar como
una línea al final de la conversación: una hecha para otra sesión, una que se
conservó tras una [compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) y una hecha antes
de 0.9.22.

<a id="notebook-inbox"></a>

### Desde la Inbox

En la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox), el enlace a la sesión de
una pregunta de este relay abre esa sesión con 📓 abierto en la pregunta.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | Tarjetas |
|---|---|
| Claude, Claude Cloud | Opciones, varias respuestas y varias preguntas, una tarjeta tras otra. Claude Cloud también pide permiso de herramienta con **Allow** y **Deny**. <kbd>Nuevo en 0.9.22</kbd> Claude y Claude API preguntan por una llamada reservada a una persona con un [Safety check](#safety-check). |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude, Safety check incluido. |
| GitHub Copilot y OpenAI | Opciones y varias respuestas, con el interruptor **Select several**; una pregunta cada vez. Un formulario, cuando un servidor de herramientas conectado pide datos estructurados. Copilot en modo *ask* pide permiso de herramienta con **Approve** y **Deny**. |
| Cursor | Opciones, varias respuestas y hasta cuatro preguntas, una tarjeta tras otra. |
| Grok | Sin tarjetas. Su protocolo de agente no tiene forma de preguntar, así que un agente de Grok pregunta en el texto de su respuesta y espera tu siguiente mensaje. |

Qué herramienta usa cada proveedor para preguntar, y sus parámetros, están en la
[tabla de la página ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29#by-provider).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/question-cards/">oar.sh/es/docs/conversation/question-cards/</a>. Los cambios hechos aquí se sobrescriben.</sub>
