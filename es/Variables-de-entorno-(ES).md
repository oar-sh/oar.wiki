<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Environment-variables) · [Deutsch](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La mayor parte de OAR se configura en la interfaz web o en `config.json`. Las
variables de entorno son para lo que hay que saber antes de que el relay esté en
marcha, o para lo que quieres fijar desde fuera: dónde guarda el relay sus
archivos, si puede [contactar con
oar.sh](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#check), dónde está el programa de un proveedor. Esta página enumera las variables que
un usuario puede definir, agrupadas por área.

<a id="where"></a>

## Dónde definirlas

El relay lee sus variables una sola vez, al arrancar. Defínelas en el entorno
del proceso que inicia el relay, y vuelve a iniciar el relay después de un
cambio.

- **`oar start` sin servicio:** el relay se inicia en segundo plano con el
  entorno de la shell en la que ejecutaste `oar start`. Define la variable en
  esa shell, o en el perfil que lee esa shell.
- **El servicio de usuario de systemd** (`oar service install`, y el instalador
  en Linux cuando existe una sesión de usuario) no lee tu shell. El archivo de
  unidad que escribe define `COPILOT_WEB_RELAY_CONFIG`, `COPILOT_WEB_RELAY_DATA_DIR`
  (siempre el `data/` propio de la instalación, aunque tu shell defina otro),
  `COPILOT_WEB_RELAY_LOG_DIR` y el `PATH` de la shell que ejecutó el comando,
  con `~/.local/bin` y la carpeta de Node.js añadidas, y nada más. `oar start` usa este servicio siempre que la unidad
  existe y responde una sesión de usuario de systemd, así que una variable
  exportada en tu shell no llega al relay. OAR no tiene ningún ajuste para añadir
  más variables a la unidad, y `oar service install` y `oar setup --start`
  vuelven a escribir el archivo de unidad, así que una línea que le añadas no
  dura. Consulta
  [Inicio automático y el servicio](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux).
- **El inicio automático de Windows** se configura en **Settings → General → Autostart (Windows)** (Ajustes → General → Inicio automático, Windows), al
  iniciar sesión o al encender. Ejecuta un pequeño script que define
  `COPILOT_WEB_RELAY_CONFIG`, `COPILOT_WEB_RELAY_DATA_DIR` y
  `COPILOT_WEB_RELAY_LOG_DIR` (el del encendido añade además la carpeta de
  Node.js al `PATH`) e inicia el relay. Tampoco copia variables de ninguna
  shell, y OAR no tiene ningún ajuste para añadir más.
- **Un reinicio** con `oar restart` de un relay que no se ejecuta como servicio
  inicia el proceso nuevo con el mismo entorno que el antiguo. Para cambiar ahí
  una variable, ejecuta `oar stop` y luego `oar start` desde una shell que la
  tenga.

Las variables del instalador las lee el script de instalación, en la línea de
comandos que lo ejecuta, y no el relay. Consulta [Instalar OAR](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29).

<a id="agent-token"></a>

### El token de agente en cada sesión <kbd>Nuevo en 0.9.27</kbd>

El relay establece `OAR_AGENT_TOKEN` en el entorno de cada sesión, en todas las
plataformas: el [token de agente](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) de la sesión.
Los scripts que un agente ejecuta en el host del relay llaman a la API del relay
con `Authorization:
Bearer $OAR_AGENT_TOKEN`. Abre las rutas que pueden usar los agentes, como
mover una sesión a un grupo existente o poner en cola un reinicio, y ninguna de
las tuyas. Fuera de una sesión,
[`oar agent-token`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#agent-token) imprime uno. El
relay no la lee de su propio entorno, y si está establecida,
`oar url --sign-in` se niega a ejecutarse.

<kbd>Nuevo en 0.9.39</kbd> Los chats de Claude API y de DeepSeek también lo tienen, como
lo hereda el Claude Code de un chat de Claude. Antes de 0.9.39 el entorno de su
Claude Code dejaba fuera toda variable `OAR_*`; tras cambiar un chat de Claude
a Claude API, un comando de shell que llamaba a la API del relay con
`$OAR_AGENT_TOKEN` no tenía token hasta volver a cambiar el chat.

<a id="workers"></a>

### Qué variables llegan a los workers de los agentes

Cada conversación se ejecuta en un [proceso worker](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#worker) que inicia el relay. La mayoría
de las variables de esta página las lee el propio relay. Unas pocas las lee el
worker, y que el valor del relay le llegue depende de cómo se inicie el worker:

- **Sin tmux** (Windows, y Linux o macOS donde `tmux` no está instalado), el
  worker se inicia con el entorno del relay, menos lo que el relay quita para
  todos los workers (ver abajo). Basta con definir la variable para el relay.
- **Con tmux** (Linux y macOS con `tmux` instalado), el relay pasa al worker una
  lista fija de variables y nada más. Ninguna otra variable le llega. Si todavía
  no hay ningún servidor tmux en marcha, el que inicia un lanzamiento puede
  conservar el resto del entorno del relay, pero no cuentes con ello.

La lista fija, en lo que cubre esta página: `COPILOT_WEB_RELAY_CONFIG`,
`COPILOT_WEB_RELAY_LOG_DIR`, `COPILOT_WEB_RELAY_DATA_DIR`, `COPILOT_SDK_PATH`, `COPILOT_PROVIDER_MAX_PROMPT_TOKENS`,
`COPILOT_PROVIDER_MAX_OUTPUT_TOKENS`, `CLAUDE_CONFIG_DIR`,
`CLAUDE_CODE_EXECUTABLE`, `CURSOR_AGENT_STORE_DIR`, `GROK_CLI_COMMAND`,
`GROK_ALWAYS_APPROVE` y `OAR_MCP_SERVER`. <kbd>Nuevo en 0.9.17</kbd> Estas, y los valores
de un lanzamiento (el tipo de worker, su modelo, su carpeta), van solo al
comando propio de ese worker, ya no al entorno que un servidor tmux conserva
para todas las sesiones posteriores. El comando de cada worker empieza
eliminando las variables de la sesión de Claude Code del host (ver abajo) y cada
variable de la lista, y cada clave de proveedor, para la que este lanzamiento no
tiene valor. Un valor que haya dejado allí un lanzamiento anterior, un relay
más antiguo o la shell que inició el servidor tmux no llega al worker.

<kbd>Nuevo en 0.9.17</kbd> `CLAUDE_CODE_OAUTH_TOKEN` va solo a los workers de Claude y
Claude Cloud, en todas las plataformas, y con tmux mediante un archivo que solo
puede leer el usuario del relay. Consulta [Claude Cloud](#claude-cloud).
<kbd>Nuevo en 0.9.18</kbd> La clave guardada para Claude API va solo a los workers de Claude
API, de la misma manera. Consulta [Claude API](#claude-api).
<kbd>Nuevo en 0.9.41</kbd> `XAI_API_KEY` va solo a los workers de Grok, de la misma
manera: la clave de API de xAI guardada en **Settings → Providers → Grok**
(Ajustes → Proveedores → Grok) o, si no hay, la del propio relay. Sin ninguna
de las dos, un worker de Grok con tmux conserva la que tenga el servidor de
tmux o tu perfil de inicio de sesión. Consulta [Grok](#grok).
`ANTHROPIC_API_KEY` y `ANTHROPIC_AUTH_TOKEN` no van a ningún worker, en ninguna
plataforma; con tmux, el comando del worker además las elimina, tenga lo que
tenga el servidor tmux o tu perfil de inicio de sesión. Consulta [Claude](#claude).

| Lo lee el worker | Con tmux |
|---|---|
| `OAR_TURN_STALL_IDLE_MS`, `OAR_TURN_STALL_MODEL_MS`, `OAR_TURN_STALL_TOOL_MS` | **No se pasan.** No tienen efecto en un worker que se ejecuta con tmux. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (lo lee Claude Code, que ejecuta el worker de Claude; el Claude Code de un chat de DeepSeek o <kbd>Nuevo en 0.9.18</kbd> de Claude API nunca la recibe) | **No se pasa.** |
| `OAR_MCP_SERVER`, `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_EXECUTABLE`, `CURSOR_AGENT_STORE_DIR`, `GROK_CLI_COMMAND`, `COPILOT_PROVIDER_MAX_*` | Se pasan. El relay entrega `GROK_CLI_COMMAND`, o `GROK_COMMAND` cuando aquella no está definida, a cada worker de Grok como `GROK_CLI_COMMAND`. |
| `XAI_API_KEY` (la lee la CLI de Grok) | <kbd>Nuevo en 0.9.41</kbd> Se pasa solo a los workers de Grok, mediante el archivo que solo puede leer el propietario: la clave guardada en los ajustes o, si no hay, la del relay. Antes de 0.9.41: **no se pasa**. |
| `COPILOT_SDK_PATH` | Se pasa: tu valor, o la carpeta que resolvió el relay. `COPILOT_PKG_DIR` solo la lee el relay. |

<a id="host-session"></a>

#### Un relay iniciado desde dentro de Claude Code

<kbd>Nuevo en 0.9.17</kbd> Un relay que inicias desde una shell de una sesión de Claude Code
(la shell de un agente, por ejemplo) tiene las variables de esa sesión en su
entorno. El relay las quita para todos los workers, con y sin tmux, para que el
Claude Code de ningún worker se crea parte de esa sesión:

- por nombre: `CLAUDECODE`, `CLAUDE_CODE_ENTRYPOINT`, `CLAUDE_CODE_EXECPATH`,
  `CLAUDE_CODE_CHILD_SESSION`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`,
  `CLAUDE_AGENT_SDK_VERSION`, `CLAUDE_AGENT_SDK_CLIENT_APP`, `CLAUDE_PID`,
  `CLAUDE_EFFORT`, `CLAUDE_PROJECT_DIR` y `CLAUDE_ENV_FILE`;
- por familia: cada `CLAUDE_CODE_SESSION_*` (entre ellas el id de sesión), cada
  `CLAUDE_CODE_*_SESSION_ID` y cada `CLAUDE_CODE_MESSAGING_*`.

Tus propios ajustes se mantienen: cualquier otra variable `CLAUDE_CODE_*` (como
`CLAUDE_CODE_USE_BEDROCK` o `CLAUDE_CODE_GIT_BASH_PATH`), cualquier otra
variable `CLAUDE_AGENT_SDK_*`, `CLAUDE_CONFIG_DIR`, y los dos ajustes que hay
dentro de una familia, `CLAUDE_CODE_SESSION_START_ANNOUNCEMENTS_BEFORE_PROMPT` y
`CLAUDE_CODE_SESSION_LOG`. El Claude Code de un chat de DeepSeek recibe todavía
menos: consulta [DeepSeek](#deepseek).

<a id="precedence"></a>

## Qué gana

Depende de la variable, y las tablas dicen cuál. En resumen:

- **Una variable gana a `config.json`** para la carpeta de datos (`dataDir`), la
  lista de carpetas permitidas del workspace, los ajustes de vistas previas y el
  token, el binario y el modo del túnel. Las cabeceras marcadoras de túnel de
  ambos se combinan. No hay ninguna clave de carpeta de registros en
  `config.json`. <kbd>Nuevo en 0.9.45</kbd> Lo mismo vale para la carpeta de pipelines.
- **Un programa instalado desde el panel gana a la variable** para
  `CLAUDE_CODE_EXECUTABLE` y `GROK_CLI_COMMAND`: el panel lo guarda en
  `config.json` y lo vuelve a fijar en cada arranque del relay.
- **Un valor guardado en la interfaz web gana a la variable** para el token de
  sesión de Cursor.
- **No hay ninguna variable para el puerto ni el token del relay.** Están en
  `config.json` (consulta [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29));
  `oar setup --port` cambia el puerto.

<a id="installer"></a>

## El instalador

Las leen `oar.sh/install` (macOS y Linux) y `oar.sh/install.ps1` (Windows).
Ponlas delante de la shell que ejecuta el script:

```bash
curl -fsSL oar.sh/install | OAR_VERSION=0.9.19 OAR_PORT=3400 sh
```

```powershell
$env:OAR_VERSION = '0.9.19'; irm oar.sh/install.ps1 | iex
```

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `OAR_VERSION` | `x.y.z`; sin definir instala la más reciente | Instala esa versión. Gana a `OAR_CHANNEL`. macOS, Linux y Windows. |
| `OAR_CHANNEL` | `beta` (en Windows también `BETA`; allí no importan mayúsculas ni minúsculas); cualquier otro valor, o sin definir, es el canal estable | Sigue el canal beta. macOS, Linux y Windows. |
| `OAR_PORT` | un número de puerto; sin definir conserva el puerto de la configuración, o 3333 (el siguiente libre si ese está ocupado) | Escribe este puerto en la configuración, también encima del puerto de una existente. Un puerto en uso detiene la instalación. Solo macOS y Linux: el instalador de Windows no la tiene, y `oar setup` pregunta. |
| `OAR_NODE` | `private` | Usa el Node.js propio de OAR en `~/.oar/runtime/node` aunque el tuyo sirva. Solo macOS y Linux. |
| `OAR_DRY_RUN` | cualquier valor no vacío, por ejemplo `1` | Imprime el plan y no instala nada. Incluso `0` cuenta como definida. macOS, Linux y Windows. |
| `OAR_YES` | cualquier valor no vacío | Lo mismo que `--yes`: ninguna pregunta antes de instalar. Solo macOS y Linux. |
| `OAR_STATE_ROOT` | una carpeta; por defecto `~/.oar` | Dónde pone el instalador la configuración, los datos y sus propias carpetas ([Dónde guarda OAR sus archivos](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#files)). El relay y el comando `oar` también la leen: consulta [más abajo](#relay). El instalador de macOS y Linux la lee; en Windows el script en sí la ignora, pero el `oar setup` que ejecuta al final sí la lee. |

<a id="relay"></a>

## El relay

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `OAR_STATE_ROOT` | una carpeta; por defecto `~/.oar`, `%APPDATA%\oar` en Windows | Traslada el estado de una instalación global: `config.json`, `data/` y `logs/`. Defínela en cada shell en la que ejecutes `oar`, o el comando buscará en el sitio predeterminado. Un checkout de git mantiene su propia estructura y la ignora. |
| `COPILOT_WEB_RELAY_CONFIG` | una ruta de archivo; por defecto `server/config.json` en el paquete | El archivo de configuración que lee el relay, cuando lo inicias tú (`node server/server.js`). `oar start` y el servicio usan el `config.json` propio de la instalación. Consulta [Comando `oar`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29). |
| `COPILOT_WEB_RELAY_DATA_DIR` | una carpeta; por defecto `dataDir` de `config.json`, si no `server/data` | La carpeta de datos (base de datos, archivos subidos, almacenes de agentes de Cursor y, <kbd>Nuevo en 0.9.17</kbd> en `deepseek-claude`, el estado de Claude Code de los chats de DeepSeek). Gana a `dataDir`. `oar start` se la pasa al relay; el servicio systemd y `oar status` usan el `data/` propio de la instalación. |
| `COPILOT_WEB_RELAY_LOG_DIR` | una carpeta | La carpeta de registros; por defecto `logs` en la carpeta de estado de una instalación global. Un relay que inicias tú guarda `relay-console.log` en `logs` dentro de `COPILOT_WEB_RELAY_DATA_DIR` cuando está definida, si no en `server/logs`, y los registros de sus workers en `server/logs`. |
| `COPILOT_WEB_RELAY_NODE` | una ruta a un programa `node`; por defecto el Node.js que ejecuta el relay | El Node.js con el que el relay inicia sus [workers](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#worker). <kbd>Nuevo en 0.9.11</kbd> Sin ella, los workers se ejecutan con el propio Node.js del relay por su ruta completa en todas las plataformas, así que arrancan aunque no haya ningún `node` en el `PATH` del relay. El worker de Grok también ejecuta con él el servidor MCP de OAR. |
| `OAR_SDK_DIR` | una carpeta; por defecto `sdks` en la carpeta de estado | <kbd>Nuevo en 0.9.24</kbd> Dónde guarda el relay los [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks) que descarga. Solo en Windows, debe ser una carpeta local, no una ruta de red, de como mucho 120 caracteres. `oar uninstall --purge` deja en su sitio una carpeta que esté fuera de la carpeta de estado. Fíjala también para `oar sdk` y `oar doctor`. Consulta [La carpeta de los SDK de agentes](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#sdks). |
| `OAR_AGENT_SDK_SOURCE` | `store`; otros valores no hacen nada | <kbd>Nuevo en 0.9.24</kbd> Un checkout de git usa la carpeta de los SDK como una instalación global. <kbd>Nuevo en 0.9.42</kbd> Ignora los paquetes de SDK de agentes que alguien instaló a mano en su `node_modules` y, fuera del relay, su carpeta de SDK de pruebas. El `package.json` de un checkout no nombra ningún SDK, así que sin esos paquetes su relay usa el almacén de todos modos. Antes de 0.9.42 un checkout ejecutaba los SDK de sus devDependencies, salvo que esta variable estuviera puesta o faltaran, por ejemplo tras `npm install --omit=dev`. |
| `OAR_NO_CONSOLE_LOG` | `1` la desactiva; otros valores no hacen nada | Hace que el relay deje de guardar una copia de su consola en `relay-console.log` en la carpeta de registros. |
| `OAR_NO_UPDATE_CHECK` | `1` | No contacta nunca con oar.sh, ni siquiera para una comprobación manual ([Actualizar OAR](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#kill)): las comprobaciones de actualizaciones de **Settings → General** responden que están desactivadas, y `oar update` sin `--to` se niega. `oar update --to X.Y.Z` sigue funcionando. Otros valores no hacen nada. |
| `OAR_UPDATE_MANIFEST_URL` | una URL; por defecto `https://oar.sh/latest.json` | El [manifiesto de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#channels) que leen el relay y `oar update`. |
| `OAR_MCP_SERVER` | `0`, `false`, `off` o `no` lo desactiva | Mantiene el servidor MCP de OAR fuera de las sesiones de Grok. Estas reciben entonces las instrucciones de [vista previa](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) como texto y no tienen la herramienta `relay_tool`. Los demás proveedores llevan sus herramientas dentro del proceso y no se ven afectados. Consulta [Herramientas de agente](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29#availability). |
| `OAR_TURN_STALL_IDLE_MS`, `OAR_TURN_STALL_MODEL_MS`, `OAR_TURN_STALL_TOOL_MS` | milisegundos; predeterminados 120000, 300000 y 1800000 | Cuánto tiempo puede estar en silencio un turn antes de fallar: sin nada en curso, durante una petición al modelo y durante una llamada a herramienta. `0` significa sin límite para esa fase. Las leen los workers, y no se pasan a un worker con tmux: consulta [Qué variables llegan a los workers de los agentes](#workers) y [más abajo](#stall). |
| `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` | carpetas separadas por `:` (`;` en Windows); sin definir permite cualquiera | Las carpetas en las que puede iniciarse una conversación, y sus subcarpetas. Gana a `workspaceRootAllowList`. Las carpetas que no existen se descartan con una advertencia; si no queda ninguna, se permite cualquier carpeta. Una variable vacía deja al mando la clave de la configuración. Consulta [Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#allow-list). |
| `COPILOT_PIPELINE_ROOT` | la ruta absoluta de una carpeta existente; en Windows con letra de unidad o recurso compartido de red | <kbd>Nuevo en 0.9.45</kbd> La [carpeta de pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#folder): los pasos de script de las pipelines, las carpetas de trabajo de los ejecutores con marcadores y los archivos espejo deben estar dentro de ella, en lugar de la raíz del workspace. Gana sobre `pipelineRoot`; **Settings → Security → Pipeline folder** (Ajustes → Seguridad → Carpeta de pipelines) la muestra entonces como solo lectura. Un valor que no es una carpeta existente (o, en Windows, no tiene letra de unidad ni recurso compartido de red) no detiene el relay: Settings muestra el problema, los pasos de script fallan con `cwd_refused`, y los pasos de agente o de revisión cuya carpeta de trabajo del ejecutor tiene marcadores fallan con `executor_cwd_refused`. |
| `COPILOT_REMOTE_<FLAG>` | se ignora | Fijaba un flag de función antes de 0.9.28; ya no se lee. Consulta [más abajo](#flags). |
| `OAR_HOST_SUSPEND_DRY_RUN` | `1`, `true`, `yes` u `on` | [**Suspend host**](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29) (Suspender el host) (Windows) escribe la suspensión en el registro y no pone la máquina en suspensión. Para probar el flujo. |

<a id="stall"></a>

### Temporizadores de inactividad del turn

Las tres variables `OAR_TURN_STALL_*` las leen los workers de GitHub Copilot y
OpenAI, de Cursor y de Grok; <kbd>Nuevo en 0.9.32</kbd> los workers de Claude también
leen las ventanas del modelo y de las herramientas. Un turn que pasa más tiempo en
silencio que la ventana de su fase actual falla con una nota del sistema; la
tabla de [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck)
muestra lo que ves.

- Un valor tiene que ser un número de 0 o más. Cualquier otra cosa se ignora y
  se aplica el valor predeterminado.
- Si defines solo `OAR_TURN_STALL_IDLE_MS`, las ventanas del modelo y de las
  herramientas mantienen su proporción con ella: fijarla en `240000` duplica
  ambos valores predeterminados. Defínelas también para fijarlas. Una ventana de
  inactividad de `0` lleva las otras dos a `0` salvo que las definas, lo que
  significa sin límite en las tres fases.
- Claude, Claude API y <kbd>Nuevo en 0.9.17</kbd> DeepSeek, que se ejecutan en el worker
  de Claude, no tienen fase de inactividad. <kbd>Nuevo en 0.9.32</kbd> Terminan un turn en
  silencio: piden a Claude Code que lo interrumpa y detienen Claude Code si el
  turn no ha terminado un minuto después (antes de 0.9.32 solo lo
  registraban). Para ellos,
  `OAR_TURN_STALL_MODEL_MS` tiene un valor predeterminado de 600000, y su
  ventana de herramientas escala con `OAR_TURN_STALL_IDLE_MS` de la misma
  manera. Un valor ahí que esté definido pero vacío o que no sea un número da
  300000 (escalado por la ventana de inactividad), no 600000.
- Claude Cloud no lee estas variables.
- En Grok, una ventana de inactividad de `0` no desactiva la vigilancia: las
  tres ventanas vuelven a sus valores predeterminados, y `OAR_TURN_STALL_MODEL_MS`
  y `OAR_TURN_STALL_TOOL_MS` se ignoran.
- Las variables las leen los workers, así que con tmux no tienen efecto
  (consulta [más arriba](#workers)).

<a id="flags"></a>

### Flags de funciones

Se eliminaron en 0.9.28. Las cuatro variables `COPILOT_REMOTE_*`
(`COPILOT_REMOTE_SESSION_WORKER_ROUTING_ENABLED`,
`COPILOT_REMOTE_SESSION_WORKER_CONTINUATION_ROUTING_ENABLED`,
`COPILOT_REMOTE_SESSION_WORKER_FALLBACK_RESTART_ENABLED` y
`COPILOT_REMOTE_IMAGE_CONVERSATION_CONTINUITY_ENABLED`) ya no cambian nada: lo
que activaban o desactivaban está siempre activado. Un relay que tenía una de
ellas en desactivado funciona con ella activada y lo indica una vez en su
registro al arrancar. Puedes quitarlas. Consulta
[Features](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#features).

<a id="previews"></a>

## Vistas previas

Las [vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) necesitan además un bloque `previews` y un nombre de host propio: consulta
[preview](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#setup). Cada variable gana a la
clave correspondiente de ese bloque.

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `COPILOT_PREVIEWS_ENABLED` | `1`/`true` o `0`/`false` | Activa o desactiva las vistas previas. Cualquier otro valor deja al mando `previews.enabled`. |
| `COPILOT_PREVIEWS_PORT` | un número de puerto | El puerto del listener de vistas previas. `0` toma un puerto libre; si no, 1024 o más, y no un puerto del relay. Un valor inutilizable deja al mando la clave `port`. Sin variable ni clave `port`, es el puerto del relay más uno. |
| `COPILOT_PREVIEWS_BIND_HOST` | una dirección; por defecto `127.0.0.1` | La dirección a la que se vincula el listener de vistas previas. Una dirección que no sea de loopback necesita además `previews.allowPublicBind: true` en `config.json`; si no, las vistas previas siguen desactivadas. |
| `COPILOT_PREVIEWS_PUBLIC_BASE_URL` | una URL `http(s)` | La dirección pública de las vistas previas. Obligatoria cuando las vistas previas están activadas, y su nombre de host debe ser distinto del del relay. Un valor que no sea una URL `http(s)` cuenta como ausente; no se usa la clave en su lugar. |
| `COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` | nombres de host separados por comas | Los hosts, además de la propia máquina del relay, a los que puede apuntar una vista previa de puerto. Una variable definida pero vacía significa una lista vacía e ignora `allowedTargetHosts`. |

<a id="tunnel"></a>

## El túnel de Cloudflare

Para el bloque `cloudflaredTunnel` de `config.json`, y las cabeceras marcadoras
de cualquier túnel. Cada variable `COPILOT_CLOUDFLARED_*` gana a su clave; las
cabeceras marcadoras se combinan.

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `COPILOT_CLOUDFLARED_MODE` | `managed` o `disabled` | Anula `cloudflaredTunnel.mode` ([Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29)). Cualquier otro valor se ignora. `managed` necesita un token. |
| `COPILOT_CLOUDFLARED_TOKEN` | un token de túnel | Anula `cloudflaredTunnel.token`. |
| `COPILOT_CLOUDFLARED_BINARY` | un nombre o una ruta; por defecto `cloudflared` del `PATH` | Anula `cloudflaredTunnel.binary`. |
| `COPILOT_TUNNEL_MARKER_HEADERS` | nombres de cabecera separados por comas | Más cabeceras marcadoras, además de `cf-ray`, que hacen que una petición cuente como llegada a través de un túnel: la [protección de rutas de los workers de sesión](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#path-guard) la rechaza, y sus tokens erróneos cuentan para el bloqueo de inicio de sesión. <kbd>Nuevo en 0.9.11</kbd> Se suman a `tunnelMarkerHeaders` de `config.json`, no se sustituyen por ellas: `tunnelMarkerHeaders: []` ya no desactiva esta variable. |

<a id="providers"></a>

## Proveedores

<a id="copilot"></a>

### GitHub Copilot

Consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#finding) para saber
cómo se encuentra la CLI.

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `COPILOT_SDK_PATH` | una carpeta | La carpeta `copilot-sdk` que cargan los workers de los chats de Copilot, OpenAI y OpenAI Image, en lugar de la que está junto a la CLI más reciente en la caché de paquetes. La lista de modelos propia del relay y la importación de sesiones no la leen. |
| `COPILOT_CONFIG_HOME` | una carpeta; por defecto `~/.copilot` | Dónde buscan el relay al arrancar y `oar update` el envoltorio de la extensión que escribió `oar copilot` de una versión anterior, para eliminarlo. |
| `COPILOT_PKG_DIR` | una carpeta | Una caché de paquetes adicional en la que buscar. |
| `XDG_CACHE_HOME`, `XDG_DATA_HOME` | carpetas | En Linux, dónde están las dos cachés de paquetes predeterminadas (`copilot/pkg` dentro de cada una). |
| `GH_TOKEN`, `GITHUB_TOKEN` | un token de GitHub | Se usa para la tarjeta de Copilot de [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#copilot) (Ver consumo), en lugar del resultado de `gh auth token`. `GH_TOKEN` se lee primero. |
| `COPILOT_SESSION_STATE_DIR` | una carpeta; por defecto `~/.copilot/session-state` | La carpeta de estado de sesión de la CLI de Copilot, si está en otro sitio. Solo se usa si esa carpeta existe. |

`COPILOT_WEB_RELAY_CLI_EXECUTABLE`, `COPILOT_CLI_EXECUTABLE` y
`COPILOT_CLI_PATH` elegían la CLI de Copilot del motor de extensión, que se
eliminó en 0.9.28; ya no se leen.

<a id="openai"></a>

### OpenAI

La clave de API y la URL base se fijan en **Settings → Providers → OpenAI**
(Ajustes → Proveedores → OpenAI) y no tienen variable. Dos variables ajustan los
topes de tokens de OpenAI; consulta [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29).

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `COPILOT_PROVIDER_MAX_PROMPT_TOKENS` | un número entero positivo | El tope del prompt para el modelo, en lugar de la tabla de OAR. Un valor inutilizable se registra y se ignora. |
| `COPILOT_PROVIDER_MAX_OUTPUT_TOKENS` | un número entero positivo | Lo mismo para la salida. |

La carpeta de las [imágenes generadas](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#generated-images) sigue a `COPILOT_SESSION_STATE_DIR`.

<a id="claude"></a>

### Claude

Consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#environment).

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `CLAUDE_CONFIG_DIR` | una carpeta; por defecto `~/.claude` | La carpeta de configuración de Claude: el inicio de sesión, y dónde se buscan las carpetas de sesión. <kbd>Nuevo en 0.9.17</kbd> No para los chats de DeepSeek: su Claude Code guarda su estado en `deepseek-claude` en la carpeta de datos ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session)). <kbd>Nuevo en 0.9.18</kbd> Los chats de Claude API la usan como los chats de Claude. |
| `CLAUDE_CODE_EXECUTABLE` | una ruta de archivo | El programa Claude Code que usan los workers, en lugar de la compilación incluida con el Agent SDK. Una instalación o actualización desde el panel la fija, guarda el programa en `config.json`, y a partir de entonces ese programa gana a tu variable en cada arranque. El inicio de sesión ejecuta `claude` desde el `PATH`. |
| `CLAUDE_CODE_OAUTH_TOKEN` | un token de inicio de sesión de Claude | Claude Code lo lee en lugar del inicio de sesión de `CLAUDE_CONFIG_DIR`. <kbd>Nuevo en 0.9.17</kbd> Los workers de Claude lo reciben también con tmux. Qué workers lo reciben: consulta [Claude Cloud](#claude-cloud). |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` | una clave o un token de Anthropic | <kbd>Nuevo en 0.9.17</kbd> No se pasan a ningún worker. Un chat de Claude funciona con el inicio de sesión de Claude del host (el archivo de inicio de sesión de la CLI, o `CLAUDE_CODE_OAUTH_TOKEN`), nunca con una clave del entorno del relay. Antes de 0.9.17 todos los workers las recibían, y Claude Code prefería cualquiera de ellas al inicio de sesión de Claude. <kbd>Nuevo en 0.9.18</kbd> Un chat de Claude API funciona con la clave guardada en **Settings → Providers → Claude API**, no con estas. |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | las fija OAR | <kbd>Nuevo en 0.9.12</kbd> No se leen del entorno del relay: OAR las fija para cada sesión de Claude que inicia, y <kbd>Nuevo en 0.9.17</kbd> para cada una de DeepSeek, a partir de **Claude background command limit** (Límite de comandos en segundo plano de Claude) (el límite, 8 h y 2 min). Consulta [Límite de comandos en segundo plano](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#background-limit). |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | un número de tokens | La lee Claude Code, no OAR: fija la ventana de compactación automática. Cuando Claude Code informa de que tomó la ventana de ahí, la línea bajo el [control deslizante](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#slider) dice *from CLAUDE_CODE_AUTO_COMPACT_WINDOW* (de CLAUDE_CODE_AUTO_COMPACT_WINDOW). No se pasa a un worker con tmux. <kbd>Nuevo en 0.9.17</kbd> Un chat de DeepSeek la ignora ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session)). Consulta [Compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29). |

<a id="claude-api"></a>

### Claude API <kbd>Nuevo en 0.9.18</kbd>

Claude API no tiene ninguna variable propia. La clave se fija en **Settings →
Providers → Claude API**; no se usa un `ANTHROPIC_API_KEY` del entorno del
relay. El relay da la clave guardada solo a los workers de Claude API, y su
Claude Code la recibe como su `ANTHROPIC_API_KEY`, en su propio entorno.
Consulta [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#security).

Un chat de Claude API ejecuta Claude Code en el host del relay, así que las
variables de Claude se le aplican, con estas diferencias:

| Variable | En un chat de Claude API |
|---|---|
| `CLAUDE_CONFIG_DIR` | Se usa, como en Claude: los chats comparten la carpeta de configuración de Claude. |
| `CLAUDE_CODE_EXECUTABLE` | Se usa, como en Claude. |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | Las fija OAR a partir de **Claude background command limit**, como en Claude. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Se ignora. |
| `CLAUDE_CODE_OAUTH_TOKEN`, `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, `CLAUDE_CODE_USE_FOUNDRY`, cada `ANTHROPIC_*` | Se ignoran: OAR dirige Claude Code a `https://api.anthropic.com` con la clave guardada. |
| `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | Se ignoran: OAR fija el effort y los modelos a partir del chat. |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | Se ignora: haría que Claude Code saliera del modo *plan* y ejecutara cada comando de shell en un sandbox. |

<a id="claude-cloud"></a>

### Claude Cloud

Consulta [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#environment).

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | un token de inicio de sesión de Claude | Lo usan para Claude Cloud, en lugar del archivo de credenciales de la CLI, el relay y sus workers en la nube. <kbd>Nuevo en 0.9.17</kbd> Solo llega a los workers de Claude Cloud y de Claude, en todas las plataformas: con tmux mediante un archivo que solo puede leer el usuario del relay, sin tmux en el entorno que heredan. Los workers de GitHub Copilot, OpenAI, Cursor, Grok y DeepSeek, y <kbd>Nuevo en 0.9.18</kbd> los de Claude API, se inician sin él. Antes de 0.9.17 lo recibía cada worker iniciado sin tmux, y con tmux un servidor tmux que iniciaba un lanzamiento lo conservaba para todas las sesiones posteriores. Un chat de Claude en un host que inicia sesión solo con el token lo recibe ahora también con tmux. |
| `CLAUDE_CONFIG_DIR` | una carpeta; por defecto `~/.claude` | De dónde se lee el inicio de sesión de la CLI (`.credentials.json`). |
| `OAR_CLAUDE_CLOUD_BRANCH_LOOKUP` | `off`, `0`, `false` o `no` (en mayúsculas o minúsculas) | Impide que la [lista de ramas](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#start) de **New Chat** (Nuevo chat) consulte a git. Cualquier otro valor la deja activada. |

<a id="deepseek"></a>

### DeepSeek

<kbd>Nuevo en 0.9.17</kbd> DeepSeek no tiene ninguna variable propia. La clave de API y la
URL base se fijan en **Settings → Providers → DeepSeek**; la URL base, en
**Advanced** (Avanzado). No se usa un `DEEPSEEK_API_KEY` ni un
`DEEPSEEK_BASE_URL` del entorno del relay: el relay da a los workers de DeepSeek
los valores guardados, y ningún otro worker recibe ninguno de los dos. Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#api-key).

Un chat de DeepSeek ejecuta Claude Code en el host del relay, así que las
variables de Claude de más arriba importan, pero no todas:

| Variable | En un chat de DeepSeek |
|---|---|
| `CLAUDE_CODE_EXECUTABLE` | Se usa, como en Claude. |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | Las fija OAR a partir de **Claude background command limit**, como en Claude. |
| `CLAUDE_CONFIG_DIR` | Se ignora. Claude Code guarda su estado en `deepseek-claude` en la carpeta de datos ([Carpeta y sesión](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session)). |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Se ignora. |
| `CLAUDE_CODE_OAUTH_TOKEN`, `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, `CLAUDE_CODE_USE_FOUNDRY`, cada `ANTHROPIC_*` | Se ignoran: OAR dirige Claude Code al endpoint de DeepSeek con la clave guardada. |
| `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | Se ignoran: OAR fija el effort y los modelos a partir del chat ([Reasoning effort](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#reasoning-effort), [Modelos](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#models)). |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | Se ignora: haría que Claude Code saliera del modo *plan* hacia su modo predeterminado, de modo que el agente podría editar archivos, y ejecutara cada comando de shell en un sandbox. |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | OAR la fija en `1`, diga lo que diga la tuya: el tráfico propio de Claude Code hacia Anthropic (actualizaciones, telemetría) queda desactivado. |

Los ajustes del relay para su worker (el tipo de worker, las carpetas y el
archivo de herramientas del relay, `SESSION_ID`, y cada variable
`COPILOT_WEB_RELAY_*`, `COPILOT_PROVIDER_*`, `DEEPSEEK_*` y `OAR_*`) se quedan
en el worker: ni Claude Code ni los comandos que ejecuta su agente los ven,
<kbd>Nuevo en 0.9.39</kbd> salvo el [token de agente](#agent-token) de la sesión,
`OAR_AGENT_TOKEN`, que se devuelve a Claude Code. La
clave en sí llega a Claude Code como su token para el endpoint de DeepSeek, así
que los comandos del agente pueden leerla; consulta [Dónde se guarda la
clave](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#key-storage). Tus demás variables le llegan
igual que a un chat de Claude.

<a id="cursor"></a>

### Cursor

La clave de API de Cursor se guarda en **Settings → Providers → Cursor**. No se
usa un `CURSOR_API_KEY` del entorno del relay: el relay da a sus workers la
clave guardada. Consulta [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29).

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `CURSOR_SESSION_TOKEN` | un token de sesión del panel | Para las barras del plan en vivo ([Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#cursor)). Un token guardado en el panel gana a esta variable, y esta gana al inicio de sesión de la app de Cursor. |
| `CURSOR_AGENT_STORE_DIR` | una carpeta; por defecto `cursor-agents` en la carpeta de datos del relay (<kbd>Nuevo en 0.9.14</kbd>; antes, `data/cursor-agents` en la carpeta del servidor del relay) | Dónde se guarda el estado del agente de cada conversación. |

<a id="grok"></a>

### Grok

Consulta [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29).

| Variable | Valor / por defecto | Qué hace |
|---|---|---|
| `GROK_CLI_COMMAND` | un nombre de programa o una ruta; por defecto `grok` | El programa Grok para el inicio de sesión, la detección de modelos y los workers. Se lee `GROK_COMMAND` cuando esta no está definida; el relay pasa cualquiera de las dos a los workers como `GROK_CLI_COMMAND`, también con tmux. Una instalación o actualización desde el panel guarda el programa en `config.json`, y a partir de entonces gana a la variable en cada arranque. |
| `GROK_ALWAYS_APPROVE` | `0`; por defecto `1` | `0` inicia Grok sin `--always-approve`; OAR responde entonces a cada solicitud de permiso con allow-once (permitir una vez). Se pasa a los workers con tmux. |
| `XAI_API_KEY` | una clave de xAI | La lee la CLI de Grok como alternativa a su inicio de sesión. <kbd>Nuevo en 0.9.41</kbd> Una clave de API de xAI guardada en **Settings → Providers → Grok** va primero. Solo la reciben los workers de Grok, también con tmux, mediante el archivo que solo puede leer el propietario; los demás workers ya no. Sin clave en el relay ni en los ajustes, un worker de Grok con tmux conserva la que tenga el servidor de tmux o tu perfil de inicio de sesión y la usa antes del `grok login`; los ajustes no la ven y nombran el inicio de sesión. Si el relay se ejecuta en un contenedor, la clave guardada puede sustituir a esta variable. Antes de 0.9.41 llegaba a todos los workers sin tmux y a ninguno con tmux. |
| `GROK_MAX_MCP_OUTPUT_BYTES`, `MAX_MCP_OUTPUT_BYTES` | bytes; OAR fija `GROK_MAX_MCP_OUTPUT_BYTES=65536` | <kbd>Nuevo en 0.9.32</kbd> La lee la CLI de Grok: los bytes de un resultado de herramienta MCP que pasa enteros antes de guardar el resto en un archivo. OAR fija 65.536 para cada worker de Grok salvo que el entorno del worker tenga una de las dos. No se pasa a un worker con tmux: fíjala en el entorno del servidor de tmux o en tu perfil de inicio de sesión. |

<a id="internal"></a>

## No es para ti

En el código fuente y en los registros aparecen otros nombres. No son ajustes:
los hooks de stubs y de pruebas (`*_STUB_*`, `*_ALLOW_STUB_SPAWN`,
`COPILOT_WEB_RELAY_DISABLE_CLI_SPAWN`, `OAR_PACKAGE_SPEC`,
`OAR_CLAUDE_CLOUD_API_BASE_URL`, <kbd>Nuevo en 0.9.18</kbd> `OAR_ANTHROPIC_API_BASE_URL`, `OAR_HYGIENE_DENYLIST`); las variables que
el relay define para sus propios procesos worker (`COPILOT_WEB_RELAY_WORKER_KIND`,
`*_RELAY_MODEL`, `SESSION_ID`, `COPILOT_WEB_RELAY_ROOT`,
`COPILOT_WEB_RELAY_SERVER_DIR`, `OAR_MCP_SERVER_ATTACHED`, <kbd>Nuevo en 0.9.24</kbd> `OAR_AGENT_SDK_DIR_CLAUDE` y `OAR_AGENT_SDK_DIR_CURSOR`, y los demás
`COPILOT_PROVIDER_*`, que el relay rellena a partir de los ajustes de OpenAI, y
<kbd>Nuevo en 0.9.17</kbd> `DEEPSEEK_API_KEY`, `DEEPSEEK_BASE_URL` y
`DEEPSEEK_CLAUDE_CONFIG_DIR`, que rellena a partir de los ajustes de DeepSeek, y
<kbd>Nuevo en 0.9.18</kbd> `OAR_CLAUDE_API_KEY` y `CLAUDE_API_RELAY_MODEL`, que rellena a
partir de los ajustes de Claude API; las claves llegan a un worker con tmux
mediante el archivo que solo puede leer el propietario); y los
parámetros de ajuste fino para desarrolladores (`COPILOT_SDK_RELAY_*`, `CLAUDE_RELAY_*`,
`OAR_BOOT_REPORTING_WINDOW_MS`, `OAR_RELAY_RESTART_MAX_WAIT_MS`,
`COPILOT_WEB_RELAY_CLAUDE_AUTH_BIN`, `COPILOT_WEB_RELAY_CLI_BIN_DIR`,
`COPILOT_WEB_RELAY_*_WORKER_PATH`); `GROK_DISABLE_AUTOUPDATER`, que OAR fija en
`1` para Grok; y `COPILOT_WORKSPACE_ROOT`, que fijan los lanzadores. El menú de
`oar` respeta `NO_COLOR`. Deja el resto como está.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/environment-variables/">oar.sh/es/docs/reference/environment-variables/</a>. Los cambios hechos aquí se sobrescriben.</sub>
