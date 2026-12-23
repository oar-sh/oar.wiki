<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Claude) · [Deutsch](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

El proveedor Claude ejecuta el agente Claude Code de Anthropic en la máquina del
relay, a través del Claude Agent SDK. OAR inicia un proceso worker por
conversación. No hay ninguna clave de API que introducir: Claude usa el inicio de
sesión de Claude de la máquina del relay, y puedes cambiar ese inicio de sesión
desde el navegador.

[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29) ejecuta Claude Code en un sandbox
de Anthropic en lugar de en tu máquina. Es un proveedor aparte con su propia
configuración. <kbd>Nuevo en 0.9.18</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) ejecuta
los mismos chats de Claude con una clave de API de Claude Console en lugar de tu
suscripción, y un chat de Claude puede pasar de una a otra.

<a id="need"></a>

## Lo que necesitas

- Un inicio de sesión de Claude en la máquina en la que se ejecuta el relay. El
  relay no guarda ninguna clave de Claude; la CLI de Claude guarda el inicio de
  sesión y OAR solo la maneja. Puedes iniciar sesión desde el navegador
  (consulta [La cuenta de Claude](#account)) o ejecutando `claude` una vez en la
  máquina.
- La CLI de Claude Code (`claude`) en esa máquina, para el inicio de sesión desde
  el navegador y la fila de la cuenta. Los turns de Claude no la necesitan: se
  ejecutan con la build de Claude Code que viene con el Agent SDK. OAR puede
  instalarte la CLI, y a partir de entonces las sesiones nuevas usan esa copia.
- <kbd>Nuevo en 0.9.24</kbd> El Claude Agent SDK, que el relay descarga de npm una vez por
  versión de OAR; consulta [El Claude Agent SDK](#agent-sdk).

<a id="cli"></a>

### La fila de la CLI de Claude Code

En la parte superior de [**Settings → Providers → Claude**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#claude) (Ajustes → Proveedores → Claude) una fila **Claude Code CLI**
muestra si la CLI está instalada, su versión, dónde está y si está al día. Sus
botones dependen del estado:

| Botón | Cuándo | Qué hace |
|---|---|---|
| **Install** (Instalar) | No se encontró ninguna CLI | Te pide confirmación, indicando el comando y la carpeta en la que escribe, y luego ejecuta el instalador propio de Anthropic como el usuario del relay. En Linux y macOS es `curl -fsSL https://claude.ai/install.sh \| bash`; en Windows, `irm https://claude.ai/install.ps1 \| iex`. |
| **Update** (Actualizar) | Se encontró la CLI | Ejecuta `claude update`. |
| **Switch to native installer** (Cambiar al instalador nativo) | La CLI se instaló con npm en una carpeta en la que el usuario del relay no puede escribir | Ejecuta `claude install`. La copia de npm se queda donde está; la build nativa tiene prioridad en el `PATH`. |
| **Cancel** / **Dismiss** (Cancelar / Descartar) | Mientras se ejecuta una instalación / después de que termine | Detiene la ejecución / borra el resultado. |

La salida de la instalación llega en streaming al panel como **Install log**
(Registro de instalación). Sobrevive al cierre de los ajustes y se puede seguir
desde otro dispositivo. Solo se ejecuta una instalación a la vez en el relay.
Nada de lo que escribes llega a una shell: los comandos están fijados en el
relay.

OAR busca `claude` en el `PATH` del relay, y después en `~/.local/bin` y
`/usr/local/bin`. Tras una instalación o actualización usa el binario nuevo de
inmediato, y lo recuerda entre reinicios, así que no tienes que reiniciar el
relay. Las sesiones que ya están en ejecución conservan el binario con el que
empezaron.

<a id="agent-sdk"></a>

### El Claude Agent SDK <kbd>Nuevo en 0.9.24</kbd>

El SDK no está en el paquete de OAR. El relay lo descarga, unos 360–370 MB
(345–350 MB en macOS arm64), cuando inicias sesión o activas Claude, en el
primer chat de Claude y en un arranque del relay mientras Claude está en uso. Un
primer chat se abre enseguida, muestra `⏳ Installing the Claude Agent SDK on the relay host,
once for this version.` y se ejecuta cuando termina la descarga. La fila
**Claude Agent SDK** bajo la fila de la CLI muestra su estado, con **Install**,
**Cancel**, **Retry** (Reintentar) o **Reinstall** (Reinstalar); los chats de
Claude API y DeepSeek usan el mismo SDK. En Android con Termux, ARM de 32 bits y
FreeBSD no hay compilación, y los chats de Claude no están disponibles. Consulta
[SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks).

<a id="setup"></a>

## Activarlo

Claude está desactivado por defecto. Abre **Settings → Providers → Claude**. En
**Claude SDK**:

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Enable Claude for New Chat model selection** (Activar Claude en la selección de modelo de los chats nuevos) | Desactivado | Hace de Claude una opción en **New Chat** (Nuevo chat) y ejecuta la detección de modelos. Se aplica en cuanto lo cambias, sin **Save Claude settings** (Guardar los ajustes de Claude). |
| **Commit attribution** (Atribución de commits) | **OAR** | Lo que dicen los commits y los pull requests. Consulta [Atribución de commits](#attribution). También necesita **Save Claude settings**. |

<kbd>Nuevo en 0.9.43</kbd> Ya no hay **Claude model ID** (ID de modelo de Claude): un chat
empieza con el modelo que nombra. Antes de 0.9.43 fijaba el modelo
predeterminado, `claude-sonnet-5`.

Una línea bajo los controles dice en qué estado está Claude. Desactivar Claude
lo quita de **New Chat**. <kbd>Nuevo en 0.9.30</kbd> No mueve ninguna conversación: una que
aún no ha enviado ningún mensaje también conserva Claude. Antes de 0.9.30 esas
pasaban a Copilot.

<a id="models"></a>

### Modelos

Activar Claude detecta los modelos que ofrece el Agent SDK y añade sus IDs
`claude-*` a los selectores. Usa [**Select Models → Claude SDK**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models) (Seleccionar modelos → Claude SDK) para elegir
cuáles de ellos se muestran en el área de redacción. Antes de 0.9.43 el modelo
predeterminado siempre permanecía activado.

Las variantes de contexto largo como `claude-opus-5[1m]` no aparecen como
modelos separados. Se muestran como una entrada de 1M en el [campo **Context window**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#context-size) (Ventana de contexto) del modelo
base, en **New Chat** y en los ajustes del área de redacción.

> [!NOTE]
> **Un modelo nuevo llega con una actualización de OAR**
>
> La detección consulta la build de Claude Code que viene incluida en el Agent SDK,
> así que `claude update` por sí solo no hace aparecer un modelo nuevo de Claude.
> Llega con una actualización de OAR.

<kbd>Nuevo en 0.9.46</kbd> OAR fija Claude Agent SDK 0.3.354, con Claude Code 2.1.354. La
detección encuentra Claude Opus 5.6 y Claude Sonnet 5.6, con los niveles de
effort que Claude Code indica para ellos; los modelos 5.5 se quedan. La
detección corre al arrancar, en la comprobación en segundo plano y con
**Refresh** (Actualizar) en **🤗 Select Models**.

<a id="account"></a>

## La cuenta de Claude

Bajo la fila de la CLI, la fila de la cuenta indica la cuenta con la sesión
iniciada y su plan, por ejemplo `Account: dev@example.com · Max plan`, o `Not logged in`.

<a id="relogin"></a>

### Relogin (Volver a iniciar sesión)

1. Pulsa **Relogin**. El relay ejecuta el inicio de sesión de la CLI de Claude en
   su máquina.
2. Aparece un enlace **Open the Claude login page** (Abrir la página de inicio de sesión de Claude), con un botón **Copy link**
   (Copiar enlace). Abre el enlace en cualquier dispositivo y autoriza en claude.ai.
3. Claude.ai muestra un código. Pégalo en el campo **Paste the code from
   claude.ai** (Pega el código de claude.ai) y pulsa **Submit code** (Enviar el código) (o Enter).
4. El panel dice `Logged in as …`. Se ejecuta una nueva detección de modelos, así
   que no tienes que reiniciar el relay.

**Cancel** abandona el inicio de sesión. Un inicio de sesión que nadie termina
acaba a los 10 minutos. Solo se ejecuta un inicio de sesión a la vez en un relay.
Se envía a todos los navegadores abiertos, así que puedes empezarlo en un
dispositivo y terminarlo en otro, y cerrar los ajustes no hace que se pierda.

El relay no guarda ningún secreto de Claude. La CLI escribe el nuevo inicio de
sesión en la carpeta de configuración de Claude de la máquina del relay
(`~/.claude`, o la carpeta de `CLAUDE_CONFIG_DIR`).

<a id="logout"></a>

### Logout (Cerrar sesión)

**Logout** abre **Log out of Claude** (Cerrar sesión en Claude), que indica la
cuenta y cuántos workers de Claude están en ejecución. Confirma con **Log out**.
Los turns nuevos de Claude fallan entonces hasta que vuelvas a iniciar sesión.

<a id="running"></a>

### Sesiones en ejecución

Las sesiones de Claude en ejecución conservan la cuenta anterior hasta que su
proceso worker termina. Las sesiones nuevas usan la cuenta nueva.

<a id="attribution"></a>

## Atribución de commits

Claude Code normalmente añade su propia línea `Co-Authored-By: Claude …` a los
commits que hace un agente, y una línea al cuerpo de los pull requests. OAR te
deja elegir:

| Opción | Commits | Pull requests |
|---|---|---|
| **OAR** (predeterminado) | Terminan con `Co-authored-by: Open Agent Relay (<model>) <no-reply@oar.sh>`, con el nombre del modelo entre paréntesis, por ejemplo `Claude Fable 5.1`. | Terminan con `🤖 Generated with [Open Agent Relay](https://oar.sh)`. |
| **Vanilla** (Original) | Las líneas propias de Claude Code. | La línea propia de Claude Code. |
| **Off** (Desactivado) | Ninguna línea de atribución. | Ninguna línea de atribución. |

OAR y Off también mantienen un enlace a la sesión fuera del texto de los commits
y los pull requests.

Fija la opción para todo el relay en **Settings → Providers → Claude →
Commit attribution** (Ajustes → Proveedores → Claude → Atribución de commits). Bajo el selector, una línea de ejemplo muestra lo
que dirán los commits.

<a id="folder"></a>

### Por carpeta

El [botón de contexto **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog) de una conversación de Claude muestra **Commit attribution**
para la carpeta de la conversación, con un selector: **Inherit (provider: …)** (Heredar, proveedor: …),
**OAR**, **Vanilla** u **Off**. Una opción elegida aquí vale para todas las
sesiones de Claude de esa carpeta. **Inherit** vuelve al ajuste de todo el relay.

Un cambio llega a una sesión en ejecución con su siguiente mensaje. Pasar a
vanilla reinicia la CLI de la sesión entre turns. Las conversaciones de Claude
Cloud también siguen el ajuste de todo el relay. <kbd>Nuevo en 0.9.18</kbd> Los chats de [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#shared)
son sesiones de Claude y siguen la opción de la carpeta como cualquier otra.
<kbd>Nuevo en 0.9.17</kbd> Las conversaciones de [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#attribution)
en la carpeta siguen la opción de la carpeta, con **Vanilla** interpretado como
**OAR**; su ajuste para todo el relay está en la subpestaña **DeepSeek**. Los
demás proveedores no se ven afectados.

<a id="background-limit"></a>

## Límite de comandos en segundo plano <kbd>Nuevo en 0.9.12</kbd>

**Settings → Providers → Claude → Claude background command limit** (Ajustes → Proveedores → Claude → Límite de comandos en segundo plano de Claude) fija cuánto
puede tardar un comando que Claude ejecuta en segundo plano antes de que Claude
Code lo detenga, cuando Claude no le da al comando un tiempo límite propio. El
control deslizante va de 30 minutos a 8 horas en pasos de 30 minutos; el valor
predeterminado es 2 horas. **Save Claude settings** lo guarda. Claude puede
seguir pidiendo hasta 8 horas para un solo comando.

- Un comando que Claude ejecuta en primer plano pasa a segundo plano tras 2
  minutos, así que el turn continúa mientras se ejecuta, y se muestra en el
  [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29) con su consola.
- Los comandos que empiezan por `sleep`, y los comandos de los subagents, se
  quedan en primer plano y pueden entonces retener el turn hasta el límite.
- A Claude se le comunica el límite, que escriba la salida completa de un comando
  largo en un archivo de registro en lugar de pasarla por `tail` o `head`, y que
  inicie desacoplada con `nohup` una ejecución que deba sobrevivir a un reinicio
  de la sesión.
- La CLI lee el límite al arrancar: un cambio se aplica a las sesiones de Claude
  iniciadas después de guardar; una sesión en ejecución conserva su límite hasta
  que se reinicia. Los chats de Claude Cloud no se ven afectados; los chats de <kbd>Nuevo en 0.9.17</kbd>
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session) y <kbd>Nuevo en 0.9.18</kbd>
  [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#shared), que también ejecutan Claude
  Code, usan el mismo límite.

OAR pasa el límite a Claude Code como `BASH_DEFAULT_TIMEOUT_MS`, con
`BASH_MAX_TIMEOUT_MS` a 8 horas y `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` a 2
minutos. Estas tres se fijan para cada sesión de Claude que inicia OAR, así que
las mismas variables en el entorno del relay no tienen efecto.

<a id="thinking"></a>

## Effort y razonamiento

<a id="effort"></a>

### Reasoning effort

El [reasoning effort](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#effort) se fija por mensaje: puedes cambiarlo entre turns.
El campo **Effort** (reasoning effort)
ofrece `none` y los niveles que informa el modelo (`low`, `medium`, `high`,
`xhigh`, `max`). **Ultracode** aparece en los modelos que admiten `xhigh`.
Significa effort `xhigh` junto con orquestación de flujos de trabajo con varios
agentes, y usa muchos más tokens.

<a id="context"></a>

### Ventana de contexto

Para los modelos que tienen una variante de 1M, el campo **Context window**
ofrece la ventana predeterminada del modelo (mostrada como `—`, ya que el
catálogo del SDK no incluye la cifra) y `1M`. Un modelo que solo existe como
variante de 1M ofrece solo esa.

<a id="thinking-control"></a>

### Razonamiento

El botón de contexto **🧠** también contiene dos controles exclusivos de Claude,
que se fijan por conversación:

| Control | Opciones | Predeterminado |
|---|---|---|
| **Thinking** (Razonamiento) | **On** (Activado), **Off** | On |
| **Thinking text** (Texto del razonamiento) | **Summarized** (Resumido), **Hidden** (Oculto) | Summarized |

Activar el razonamiento, y cambiar el texto, se aplican en el siguiente mensaje.
Desactivar el razonamiento se aplica a la siguiente sesión de la CLI. **Hidden**
solo oculta el texto; el modelo sigue razonando y los tokens siguen contando.
**Off** es el control que ahorra tokens.

<a id="features"></a>

## Lo que funciona especialmente bien en Claude

- **Corrección del rumbo.** Un mensaje que envías durante un turn en curso entra
  en ese turn; el botón de enviar dice **Steer** (Corregir el rumbo). Consulta
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29) y
  [Mientras corre un turn](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#sending).
- **Modos.** *plan* usa el propio modo plan del SDK y termina con un tablero
  **Plan ready** (Plan listo) de la herramienta de planes de Claude. Consulta [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#claude).
- **Tarjetas de pregunta.** El `AskUserQuestion` de Claude se convierte en una
  tarjeta, incluida la selección múltiple. Consulta [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29).
- **Safety check.** <kbd>Nuevo en 0.9.22</kbd> OAR permite las llamadas a herramientas de
  Claude, salvo una llamada que Claude Code marca como reservada a una persona,
  como un `rm -rf` de la carpeta de trabajo. Esa espera en una tarjeta
  **Safety check** (Comprobación de seguridad) con **Allow once** (Permitir una
  vez) y **Deny** (Denegar), que solo tú puedes responder. Consulta
  [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check).
- **Tareas en segundo plano y subagents.** Los comandos pasados a segundo plano,
  los subagents, los monitores y los flujos de trabajo sobreviven a la respuesta
  que los inició y se muestran en el [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) del área de redacción. El título de un subagent abre su [registro completo](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#viewer). Solo
  un subagent en segundo plano se puede detener por separado; uno que se ejecuta
  dentro del turn actual se detiene con el turn. [**Settings → General → Background task
  timeout**](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#timeout) (Ajustes → General → Tiempo límite de las tareas en segundo plano) (4 h por defecto) limita cuánto tiempo mantienen en
  ejecución una sesión las tareas en segundo plano por sí solas.
- **Desglose exacto del contexto.** El botón **🧠** muestra las categorías que
  informa el SDK.
- **Compactación automática.** Claude compacta por sí mismo una sesión larga. El
  modal **🧠** tiene un control deslizante **Auto-compact window** (Ventana de compactación automática): **Auto**, 100k, 150k,
  200k, 300k, 500k o 1M. Consulta
  [Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#window).
- **Pausa por límite de uso.** Un turn que alcanza el límite de uso de la
  suscripción se pone en pausa y continúa después del reinicio. Consulta
  [Cuando se alcanza un límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29).
- **Continuidad de la sesión.** Se guarda el id de sesión del SDK, así que una
  conversación se reanuda después de que su worker se reinicie.
- **Adjuntos.** Las imágenes de hasta 5 MB se envían en línea. Las imágenes más
  grandes y otros archivos se pasan como rutas para que Claude los lea.

Los turns de Claude no tienen línea de consumo bajo la respuesta. Los límites del
plan de Claude están en [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#claude) (Ver consumo).

<a id="session"></a>

## Dónde vive la sesión

En el [explorador de archivos](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#drives), el botón **Session root** (Raíz de la sesión) (🕵️) abre la carpeta
propia de la sesión en el área de proyectos del Agent SDK, dentro de
`~/.claude/projects` (o dentro de `CLAUDE_CONFIG_DIR`). La transcripción es el
archivo `.jsonl` junto a esa carpeta. La carpeta solo se crea cuando la sesión
tiene archivos de subagents o de resultados de herramientas, así que puede estar
vacía en una conversación reciente. Eliminar una conversación elimina su
transcripción.

<a id="environment"></a>

## Variables de entorno

Fíjalas en el entorno en el que arranca el relay.

| Variable | Qué hace |
|---|---|
| `CLAUDE_CONFIG_DIR` | La carpeta de configuración de Claude en lugar de `~/.claude`: el inicio de sesión, y dónde se buscan las carpetas de sesión. |
| `CLAUDE_CODE_EXECUTABLE` | El binario de Claude Code que usan los workers en lugar de la build incluida en el Agent SDK. Una instalación o actualización desde el panel la fija por ti. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Sustituye la ventana de compactación automática. La línea bajo el control deslizante la indica entonces como origen. La lee el propio Claude Code; cuando las sesiones se ejecutan bajo tmux, fijarla para el relay no llega hasta él (consulta [qué variables llegan a los agentes](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#workers)). |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | <kbd>Nuevo en 0.9.12</kbd> No se leen del entorno del relay: OAR las fija para cada sesión de Claude a partir del [límite de comandos en segundo plano](#background-limit). |
| `CLAUDE_CODE_OAUTH_TOKEN` | Un token de inicio de sesión en lugar del archivo de inicio de sesión de la CLI, para [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29) y para los chats locales de Claude, cuya CLI lo prefiere al archivo de inicio de sesión. <kbd>Nuevo en 0.9.17</kbd> Solo lo reciben los workers de Claude y de Claude Cloud, bajo tmux a través de un archivo que solo puede leer el usuario del relay; los workers de otros proveedores, incluidos los de DeepSeek, nunca lo reciben. |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` | <kbd>Nuevo en 0.9.17</kbd> No se pasan a los workers. Un chat de Claude se ejecuta con el inicio de sesión de Claude, nunca con una clave del entorno del relay; antes de 0.9.17, Claude Code prefería una clave así al inicio de sesión. Un chat de Claude API se ejecuta con la clave guardada en **Settings → Providers → Claude API** (Ajustes → Proveedores → Claude API), nunca con estas. |

<kbd>Nuevo en 0.9.18</kbd> **Un chat con suscripción nunca se ejecuta con una clave de API.**
Claude Code toma una clave de API antes que tu inicio de sesión de Claude cuando
uno de sus propios ajustes se la da: `env.ANTHROPIC_API_KEY` en
`~/.claude/settings.json` o en la `.claude/settings*.json` de la carpeta del
chat, un `apiKeyHelper` o un inicio de sesión de Console. Antes, un chat así se
ejecutaba con esa clave y se facturaba a su propietario. Ahora el turn se detiene
cuando Claude Code arranca, con una nota que indica el origen y el ajuste que hay
que quitar, y el código `relay.subscription-key-source`. Claude Code envía su
primera solicitud de modelo un momento después de ese arranque, así que como
mucho una solicitud de modelo puede salir antes con la clave. Para ejecutar un
chat con una clave de API, usa [Claude
API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) y su selector de facturación.

<a id="troubleshooting"></a>

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| Claude no aparece en **New Chat** | Activa **Enable Claude for New Chat model selection** en **Settings → Providers → Claude**. |
| La fila de la CLI dice **Not installed** (No instalado), o la fila de la cuenta no puede leer la cuenta | El inicio de sesión desde el navegador y la fila de la cuenta necesitan `claude` en la máquina del relay. Pulsa **Install**, o instálalo tú y vuelve a abrir los ajustes. |
| `Not logged in`, o una respuesta dice que Claude no puede autenticarse | Pulsa **Claude settings** (Ajustes de Claude) en la respuesta fallida y luego **Relogin** (o ejecuta `claude` en la máquina). Después vuelve a enviar el mensaje. |
| El inicio de sesión ha caducado | Igual que arriba. Una sesión en ejecución conserva su token antiguo hasta que su worker termina; vuelve a enviar el mensaje después de iniciar sesión. |
| La respuesta apunta a la facturación, la suscripción o la organización | Comprueba la cuenta que indica el panel: su suscripción, su método de pago y si la organización permite Claude Code. **Relogin** inicia sesión con otra cuenta. |
| Un turn en pausa por un límite de uso | Espera al reinicio, o usa **Resume now** (Reanudar ahora) o **Cancel** en el banner. Consulta [Cuando se alcanza un límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29). |
| Un modelo nuevo no está en la lista **Model** (Modelo) | Los modelos vienen de la build de Claude Code incluida en el SDK; llegan con una actualización de OAR, no con `claude update`. |
| Un chat espera con `Installing the Claude Agent SDK`, o la fila **Claude Agent SDK** dice *Install failed* (Falló la instalación) o *Not available on this platform* (No disponible en esta plataforma) | <kbd>Nuevo en 0.9.24</kbd> Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#agent-sdks) en Solución de problemas. |
| <kbd>Nuevo en 0.9.18</kbd> `Claude Code took an API key for this subscription turn (source "…"), so the turn was stopped` (`relay.subscription-key-source`) | Quita `ANTHROPIC_API_KEY` del `env` de los ajustes de Claude Code (`~/.claude/settings.json`, o la `.claude/settings*.json` de la carpeta), quita un `apiKeyHelper` o cierra la sesión de Console, y vuelve a enviar el mensaje. Para ejecutar el chat con la clave guardada en Settings, [pásalo a la clave de API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing). |
| **Relogin** falla en Windows | El flujo de inicio de sesión está hecho para Linux y macOS; en Windows funciona en la medida de lo posible. Ejecuta `claude` en una terminal en su lugar. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/providers/claude/">oar.sh/es/docs/providers/claude/</a>. Los cambios hechos aquí se sobrescriben.</sub>
