<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Grok) · [Deutsch](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

El proveedor Grok controla la CLI de Grok en la máquina del relay. Grok usa la
cuenta con la que la CLI ha iniciado sesión, y puedes instalar la CLI e iniciar
sesión desde el navegador. <kbd>Nuevo en 0.9.41</kbd> También puedes guardar en OAR una clave
de API de xAI (consulta [La clave de API de xAI](#api-key)).

Grok no tiene [tarjetas de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29), ni [corrección del rumbo](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#sending), ni un modo plan que OAR pueda hacer cumplir.
La tabla de todos los proveedores está en
[Los proveedores de un vistazo](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#matrix).

<a id="need"></a>

## Lo que necesitas

- La CLI de Grok (`grok`) en la máquina en la que corre el relay. OAR puede
  instalarla por ti (consulta [La fila Grok CLI](#cli)).
- Una cuenta de Grok, con la sesión iniciada en esa máquina. Puedes iniciar
  sesión desde el navegador (consulta [Iniciar sesión](#sign-in)) o ejecutando
  `grok login` en la máquina. La CLI guarda el inicio de sesión en
  `~/.grok/auth.json`. <kbd>Nuevo en 0.9.41</kbd> O una clave de API de xAI, guardada en la
  misma pestaña (consulta [La clave de API de xAI](#api-key)) o puesta como
  `XAI_API_KEY` en el entorno del relay.

La fila **Grok CLI** busca `grok` en el `PATH` del relay y después en
`~/.grok/bin`, `~/.local/bin` y `/usr/local/bin`. Las sesiones, el inicio de
sesión y la detección de modelos arrancan `grok` desde el `PATH`, o el binario
indicado en `GROK_CLI_COMMAND` (consulta [Variables de entorno](#environment)).

<a id="cli"></a>

### La fila Grok CLI

Arriba del todo en [**Settings → Providers → Grok**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#grok) (Ajustes → Proveedores → Grok), una fila **Grok CLI** muestra si
la CLI está instalada. Cuando lo está, la fila muestra la versión, dónde está,
cómo se instaló y si está al día, por ejemplo
`1.0.13 · ~/.grok/bin/grok · native · up to date`, o `update available (…)`
cuando hay una versión más nueva. Sus botones dependen del estado:

| Botón | Cuándo | Qué hace |
|---|---|---|
| **Install** (Instalar) | No se encuentra ninguna CLI | Pide confirmación, indicando el comando y la carpeta en la que escribe, y luego ejecuta el instalador propio de xAI como el usuario del relay. En Linux y macOS es `curl -fsSL https://x.ai/cli/install.sh \| bash`, en `~/.grok/bin`; en Windows, `irm https://x.ai/cli/install.ps1 \| iex`. |
| **Update** (Actualizar) | Se encuentra la CLI | Pide confirmación y luego ejecuta `grok update`. No vuelve a ejecutar el instalador. |
| **Cancel** (Cancelar) / **Dismiss** (Descartar) | Mientras corre una ejecución / después de que termine | Detiene la ejecución / borra el resultado. |

La salida aparece en el panel como **Install log** (Registro de instalación),
también en otros dispositivos. En el relay solo se ejecuta una instalación a la
vez, y una que dura más de 10 minutos se detiene. Los comandos están fijados en
el relay y nunca se ejecutan con `sudo`. Después de una instalación o
actualización, las sesiones nuevas usan el binario nuevo de inmediato, y el
relay lo recuerda entre reinicios; las sesiones en curso conservan el binario
con el que empezaron. Consulta también
[Instalar o actualizar la CLI de un proveedor](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#cli).

<a id="setup"></a>

## Activarlo

Grok está desactivado por defecto. Abre **Settings → Providers → Grok**. En
**Grok**:

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Enable Grok for New Chat model selection** (Activar Grok en la selección de modelo de los chats nuevos) | Desactivado | Hace de Grok una opción en **New Chat** (Nuevo chat) y ejecuta la detección de modelos. Se aplica en cuanto lo cambias. |

<kbd>Nuevo en 0.9.43</kbd> Ya no hay **Grok model ID** (ID de modelo de Grok) ni **Save
Grok settings** (Guardar los ajustes de Grok): un chat empieza con el modelo
que nombra. Antes de 0.9.43 el ID de modelo fijaba el modelo predeterminado,
`grok-4.5`.

Una línea bajo los controles dice en qué estado está Grok. Desactivar Grok
lo quita de **New Chat**. <kbd>Nuevo en 0.9.30</kbd> No mueve ninguna conversación: una que
aún no ha enviado ningún mensaje también conserva Grok. Antes de 0.9.30 esas
pasaban a Copilot, y activar Grok pasaba a Grok los chats vacíos de Copilot.
Consulta
[Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#switched-off).

Más abajo en el mismo panel está **Grok monthly plan allowance** (Asignación
mensual del plan de Grok) (consulta [Consumo](#usage)).

<a id="sign-in"></a>

## Iniciar sesión

Debajo de la fila de la CLI, la fila de la cuenta indica el estado de la
cuenta. Con la sesión iniciada, muestra lo que da la información de facturación
de la CLI, por ejemplo `70% of weekly quota used`, con un nombre de producto
delante cuando hay exactamente uno. Sin sesión, dice `Not signed in`. Un token
caducado muestra `token expired, may need a new sign-in`; la CLI normalmente lo
renueva por su cuenta. La fila solo reconoce un inicio de sesión hecho con la
CLI.

<a id="credential"></a>

### Qué credencial se usa

<kbd>Nuevo en 0.9.41</kbd> Un chat de Grok inicia sesión con la primera de estas que exista:

1. la clave **xAI API key** (Clave de API de xAI) guardada en **Settings → Providers →
   Grok** (consulta [La clave de API de xAI](#api-key));
2. `XAI_API_KEY` en el entorno del relay;
3. el `grok login` del host.

Con tmux (Linux, macOS), si no hay ninguna de las dos claves, un `XAI_API_KEY` en tu
`~/.profile` o en el entorno del servidor de tmux va antes que el inicio de sesión. La
pestaña no ve esa clave y sigue nombrando el inicio de sesión.

La línea bajo el campo de la clave dice si hay una clave guardada y qué credencial se
usa: `In use: the saved xAI API key.`, `In use: XAI_API_KEY in the relay's environment.`
o `In use: the host's grok login.` Sin ninguna, dice
`No Grok credential found on the relay: …`.

<a id="api-key"></a>

### La clave de API de xAI

<kbd>Nuevo en 0.9.41</kbd> Bajo la fila de la cuenta, el campo **xAI API key** acepta una clave de la
consola de xAI. Pégala y pulsa **Save key** (Guardar clave). Una clave debe tener de 8 a
512 caracteres ASCII imprimibles, sin espacios; cualquier otra se rechaza con
`The xAI API key has an invalid format`. Con una clave guardada, el campo muestra
`Key saved — paste a new one to replace it` y aparece **Remove saved key** (Quitar la
clave guardada), que pregunta antes.

- **La clave se queda en el relay.** La página solo sabe si hay una guardada; la clave
  nunca se vuelve a mostrar. Lo que imprime el agente de un chat de Grok la pierde, como
  con las claves de DeepSeek y de Claude API, y un descubrimiento de modelos fallido
  tampoco la cita.
- **Solo llega a los chats de Grok.** Como `XAI_API_KEY` en el entorno del relay, va solo
  a los workers de Grok, con tmux mediante un archivo que solo puede leer el usuario del
  relay (consulta [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#workers)).
- **Guardar otra clave o quitarla** reinicia los chats de Grok en curso con su siguiente
  mensaje.
- **En un contenedor**, la clave guardada puede sustituir a `XAI_API_KEY` en el entorno
  del contenedor.

La fila de la cuenta y la barra semanal de Check Usage siguen leyendo solo el inicio de
sesión de la CLI.

<a id="login"></a>

### Iniciar sesión

1. Pulsa **Sign in** (Iniciar sesión). El relay ejecuta
   `grok login --device-auth` en su máquina.
2. El panel dice `Starting the Grok sign-in on the relay host…` y luego muestra
   el enlace de inicio de sesión de x.ai con un botón **Copy link** (Copiar
   enlace), y a su lado el código con la forma `XXXX-XXXX`.
3. Abre el enlace en cualquier dispositivo, por ejemplo un teléfono, y confirma
   en el navegador. Comprueba que el código que muestra el navegador es el del
   panel. El código ya forma parte del enlace, así que no escribes nada.
4. El panel cambia por sí solo a `Signed in to Grok.` y, un momento después, la
   zona de inicio de sesión se pliega. No se pega nada de vuelta en OAR: la CLI
   espera a x.ai y termina por su cuenta. Se ejecuta una nueva detección de
   modelos, así que no hace falta reiniciar el relay.

**Cancel** abandona el inicio de sesión. Un inicio de sesión sin terminar acaba
a los 10 minutos con `Grok login timed out after 600s`. En un relay solo se
ejecuta uno a la vez, y todos los navegadores abiertos lo ven, así que puedes
empezarlo en un dispositivo y terminarlo en otro. Si falla, el panel muestra el
error y un botón **Dismiss**.

<a id="logout"></a>

### Cerrar sesión

**Sign out** (Cerrar sesión) abre una confirmación que nombra la cuenta y dice
cuántos workers de Grok están en marcha. Confirma con **Sign out**. A partir de
ahí, los turns nuevos de Grok fallan hasta que vuelvas a iniciar sesión. El
botón está desactivado mientras hay un inicio de sesión en curso o cuando no
hay ninguna cuenta con la sesión iniciada.

Las sesiones de Grok en curso conservan la cuenta anterior hasta que termina el
proceso de su worker. Las sesiones nuevas usan la cuenta nueva.

<a id="failure-buttons"></a>

### En una respuesta de error

Cuando un turn falla porque falta la CLI o no ha iniciado sesión, la respuesta
de error lleva botones que llevan a la solución:

| La respuesta dice | Botones |
|---|---|
| `Grok CLI was not found on PATH. Install it from Settings → Providers → Grok.` | **Install Grok CLI** (Instalar Grok CLI) (abre la misma confirmación que el botón **Install**), **Grok settings** (Ajustes de Grok) |
| `Grok authentication failed. Sign in from Settings → Providers → Grok, or run `grok login` on the relay host / set XAI_API_KEY.` | **Sign in to Grok** (Iniciar sesión en Grok) (abre los ajustes e inicia el inicio de sesión), **Grok settings** |

Vuelve a enviar el mensaje cuando haya terminado la instalación o el inicio de
sesión.

<a id="models"></a>

## Modelos

Al activar Grok se detectan los modelos que ofrece la CLI y se añaden a los
selectores. El relay pregunta a la CLI cuando activas Grok, después de un
inicio de sesión y después de una instalación desde el panel. <kbd>Nuevo en 0.9.43</kbd>
Si la CLI no informa de ninguno, se queda la lista que tenía el relay; antes de
0.9.43 solo se ofrecían entonces `grok-4.5` y tu ID de modelo. En [**Select Models**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models) (Seleccionar modelos),
la pestaña **Grok** elige cuáles de ellos aparecen en el área de redacción;
luego pulsa **💾 Save enabled models** (Guardar los modelos activados). Antes de
0.9.43 el modelo predeterminado siempre quedaba activado.

<a id="fixed"></a>

### El modelo es fijo

Una conversación de Grok conserva un solo modelo. El modelo que eliges en
**New Chat** se pasa a la CLI cuando arranca la sesión, y la CLI no puede
cambiar de modelo dentro de una sesión. Una vez enviado el primer mensaje, el
área de redacción fija el campo **Model** (Modelo), y el relay rechaza otro modelo con *Grok
model switching requires creating a new Grok conversation*. Para usar otro
modelo, inicia otra conversación. Consulta
[Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider).

<a id="effort"></a>

### Reasoning effort

El campo de [reasoning effort](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#effort) ofrece `none`, `low`, `medium` y `high`, más
cualquier otro nivel que la CLI informe para el modelo. OAR envía el nivel
elegido (salvo `none`) con cada mensaje como sugerencia. Una compilación de la
CLI que no lo admite lo ignora, así que no cuentes con él para cambiar la
respuesta.

<a id="features"></a>

## Qué funciona y qué no

- **Streaming, pensamientos y Stop.** La respuesta y los pensamientos del
  agente se transmiten en vivo. [**Stop**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stop) (Detener) cancela el turn.
- **Permisos.** OAR responde a todas las solicitudes de permiso del agente con
  *allow once* (permitir una vez), en todos los modos. No se te pregunta.
- **Tarjetas de pregunta.** No hay: el protocolo de Grok no tiene forma de
  preguntarte. El agente solo puede preguntar en el texto de su respuesta y
  esperar tu siguiente mensaje. Consulta
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29).
- **Modos del relay.** *ask*, *autopilot* y *plan* llegan al agente como una
  línea `[Relay mode: ...]` delante de tu mensaje, añadida cuando cambia el
  modo. Nada los hace cumplir. Consulta [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#grok).
- **Tablero del plan.** En el modo *plan*, un tablero [**Plan ready for review**](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) (Plan listo para revisar) aparece cuando
  la respuesta final tiene al menos dos líneas que parecen pasos de un plan. No
  hay herramienta de plan a la que esperar.
- **Sin corrección del rumbo.** Un mensaje enviado durante un turn espera
  detrás de él, y el botón de enviar dice **Queue** (Poner en cola). Consulta
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29).
- **Las herramientas de agente de OAR.** Grok recibe `preview` y, cuando hay un
  relay emparejado o las sesiones de agente están activadas, `relay_tool`, de un
  pequeño servidor MCP que OAR conecta a cada sesión de Grok. La CLI de Grok las
  llama `oar__preview` y `oar__relay_tool`. <kbd>Nuevo en 0.9.32</kbd> El primer prompt de
  un chat nuevo espera a que ese servidor esté conectado, 10 segundos como
  máximo, así que la primera llamada ya no falla, y la CLI pasa enteros los
  resultados de herramientas de hasta 65.536 bytes, donde antes los cortaba en
  20.000 y guardaba el resto en un archivo. Con
  `OAR_MCP_SERVER=0` el servidor no se conecta: no hay `relay_tool`, y en su
  lugar se le indica al agente cómo llamar a la API de vistas previas. Consulta
  [Herramientas de agente → Por proveedor](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29#by-provider). Otro
  agente también puede
  [vigilar](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) una conversación de Grok.
- **Adjuntos.** Los archivos llegan al agente como una línea
  `[Attached file: <path>]` después de tu texto, no como contenido. El agente
  tiene que leer el archivo por su cuenta.
- **Subagents.** Una llamada a la herramienta task o agent de Grok aparece como
  un chip de [subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) con su estado. <kbd>Nuevo en 0.9.46</kbd> Los subagents que Grok inicia por su cuenta
  aparecen como ejecuciones de subagent en la burbuja del turn y como filas en
  el [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel). La fila de
  un subagent en segundo plano se queda después de que acabe el turn, hasta
  que el subagent termina; su consola y su ejecución en el visor de subagents
  guardan entonces la salida final, y su final llega como aviso, igual que con
  otras tareas en segundo plano. La espera a los subagents se lee como
  *Waiting for N sub-agents* en la actividad. Sus filas en el panel de tareas
  no tienen **Stop**: Grok no ofrece forma de detener un solo subagent. Sus
  ejecuciones en la burbuja del turn muestran **Stop**, como todo subagent en
  marcha; si lo pulsas mientras corre el turn, el worker de Grok lo rechaza, el
  botón cambia a **Stop unavailable** (Detener no disponible) y el subagent
  sigue (consulta [Detener un subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#stopping)). Cerrar el
  agente de Grok termina los subagents que sigan abiertos.

- **Tareas en segundo plano.** <kbd>Nuevo en 0.9.12</kbd> El [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) lista todas las terminales
  que abre el agente y que corren más de dos segundos, como una fila **Bash** con
  **Stop** y una [consola](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#console) con su salida. Sale del panel cuando el
  agente termina con la terminal o el comando acaba. [**Background task
  timeout**](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#timeout) (Tiempo límite de las tareas en segundo plano) no se aplica a Grok.
- **Contexto.** El [botón **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog) muestra los tokens del último turn (entrada,
  caché, salida). Añade un porcentaje de la ventana cuando se conoce el tamaño
  de la ventana del modelo. No hay categorías.
- **Compactación.** OAR no fija ni muestra ninguna compactación automática y no
  tiene ajuste de ventana para Grok. Consulta
  [Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#by-provider).
- **El silencio y el tope por turn.** Un turn que pasa demasiado tiempo en
  silencio falla: 120 s sin nada en curso, 300 s durante una petición al modelo,
  30 min mientras corre una herramienta. El silencio no cuenta mientras el
  agente espera una llamada a `relay_tool`, ni un comando que el relay ejecuta
  por él y que ha impreso algo en los últimos 5 minutos. El turn también está
  limitado por [**Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Duración máxima del turn), contada desde el
  inicio del prompt, y un turn de Grok que la alcanza falla en lugar de volver
  a la queue. Las ventanas, cómo cambiarlas y el tope están en
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).
- **Tras un reinicio.** El relay guarda el id de sesión de Grok y carga esa
  sesión cuando el worker vuelve a arrancar. Si la CLI no puede cargarla, una
  nota lo dice y el turn empieza una sesión nueva sin el contexto anterior.
  Consulta
  [Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#by-provider).
- **Consumo.** Las respuestas de Grok no tienen línea de consumo; consulta
  [Consumo](#usage).

<a href="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/grok-subagents.png?v=0.9.46"><img src="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46" alt="Una conversación de Grok en OAR con un turn en curso: dos líneas de la herramienta spawn_subagent, Waiting for 2 sub-agents y las dos ejecuciones de subagents en la burbuja del turn; debajo, el panel de tareas en segundo plano abierto con los dos subagents como filas, grok-4.5, Subagent y su tiempo de ejecución, sin Stop"></picture></a>

<a id="usage"></a>

## Consumo

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#grok) (Ver consumo) tiene una tarjeta **Grok** mientras Grok está activado. Muestra:

- **Weekly plan usage** (Consumo semanal del plan), una barra de porcentaje en
  vivo con la fecha de reinicio, leída con el inicio de sesión de la CLI. Sin
  inicio de sesión de la CLI, la barra no aparece y la tarjeta muestra las
  estimaciones de abajo.
- **Latest turn** (Último turn): el coste (una estimación), el modelo, los
  tokens de entrada, de salida, en caché y de razonamiento, el tiempo pasado en
  la API y el número de turns del agente, y un desglose **By model (last turn)**
  (Por modelo, último turn).
- **Current cycle (local)** (Ciclo actual, local): el gasto estimado, los turns
  registrados y los tokens desde el último reinicio de la facturación, sumados a
  partir de los turns de Grok de este relay.

La tarjeta enlaza a la consola de xAI. Los costes salen del propio informe del
agente y se indican como estimaciones.

<kbd>Nuevo en 0.9.20</kbd> La tarjeta también tiene las [secciones de Tokens](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#tokens) que tiene cada pestaña: los turns de Grok de este relay de hoy, de este mes y de siempre, y por modelo, con las escrituras en caché y las lecturas de caché por separado.

<a id="allowance"></a>

### Asignación mensual

Grok no informa a OAR de los créditos que quedan, así que OAR puede comparar su
propia estimación con un presupuesto que tú le das. En **Grok monthly plan
allowance**:

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Monthly allowance (USD)** (Asignación mensual, USD) | vacío | Tu presupuesto mensual. Con él, la tarjeta añade un medidor **Estimated monthly spend** (Gasto mensual estimado). Vacío o `0` significa sin asignación. |
| **Billing resets on day of month** (Día del mes en que se reinicia la facturación) | `1` | El día en que empieza el ciclo, de 1 a 31. |
| **Save allowances** (Guardar asignaciones) | | Guarda los dos campos. |
| **Reset tracked spend** (Restablecer el gasto registrado) | | Tras una confirmación, borra el gasto contado en el ciclo actual. Úsalo después de cambiar de plan o de cuenta. |

<a id="environment"></a>

## Variables de entorno

Defínelas en el entorno en el que arranca el relay.

| Variable | Qué hace |
|---|---|
| `GROK_CLI_COMMAND` | El binario de Grok que se usa en lugar de `grok` del `PATH`. Una instalación o actualización desde el panel lo define por ti. Si no está definido, se lee `GROK_COMMAND`. Lo usan las sesiones, el inicio de sesión y la detección de modelos; la fila **Grok CLI** no. |
| `OAR_MCP_SERVER` | `0` impide que OAR conecte su servidor MCP, así que Grok no tiene `relay_tool` y recibe las instrucciones de vista previa como texto. |
| `GROK_MAX_MCP_OUTPUT_BYTES` | <kbd>Nuevo en 0.9.32</kbd> Los bytes de un resultado de herramienta que la CLI pasa enteros. OAR fija `65536` salvo que el entorno del worker ya tenga esa variable, o `MAX_MCP_OUTPUT_BYTES`. |

Las ventanas de silencio tienen sus propias variables, que se listan en
[Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).

La CLI de Grok lee `XAI_API_KEY`. <kbd>Nuevo en 0.9.41</kbd> El relay lo pasa solo a los
workers de Grok, también con tmux; los demás workers ya no lo reciben. Una clave
guardada en la pestaña va primero (consulta [Qué credencial se usa](#credential)).
La fila de la cuenta y la barra semanal lo ignoran. Antes de 0.9.41 el relay no
lo pasaba a ningún worker con tmux, y sin tmux a todos.

<a id="limits"></a>

## Límites

- El modelo es fijo por conversación, y una cuenta distinta solo se aplica a
  las sesiones nuevas.
- El inicio de sesión solo usa el flujo de código de dispositivo; no se ofrecen
  el inicio de sesión con retorno al navegador ni el empresarial de la CLI.
- No hay botón de desinstalar ni forma de fijar una versión de la CLI.

<a id="troubleshooting"></a>

## Solución de problemas

Una respuesta de error termina con `Error code: relay.<code>.`; los códigos de
abajo son la parte estable.

| Problema | Qué hacer |
|---|---|
| Grok no aparece en **New Chat** | Activa **Enable Grok for New Chat model selection** en **Settings → Providers → Grok**. |
| La fila de la CLI dice **Not installed** (No instalado) | Pulsa **Install**, o pon `grok` en el `PATH` del relay, y vuelve a abrir los ajustes. `GROK_CLI_COMMAND` por sí solo no cambia la fila. |
| `Grok CLI was not found on PATH` (`relay.grok-cli-missing`) | Pulsa **Install Grok CLI** en la respuesta de error. No hace falta reiniciar el relay. Cualquier otro fallo cuyo texto contenga "not found" o "spawn" también se muestra así, de modo que, si la CLI está instalada, lee en su lugar el error propio de la CLI. |
| `Grok authentication failed` (`relay.grok-authentication-failed`) | Pulsa **Sign in to Grok** en la respuesta de error y confirma el código en un navegador. Una sesión en curso conserva su token antiguo hasta que termina su worker; vuelve a enviar el mensaje después de iniciar sesión. |
| La fila de la cuenta dice `Not signed in` | Pulsa **Sign in**. |
| `Grok login timed out after 600s` | Nadie confirmó el código en 10 minutos. Vuelve a pulsar **Sign in**. |
| `Grok login exited with code …` | La CLI se negó o falló; el texto que sigue es la última salida de la CLI. Pulsa **Dismiss** y luego **Sign in** de nuevo. |
| `Grok model discovery failed. Cached Grok models were kept: …` | Un aviso después de **Refresh** (Actualizar) en **Select Models**. La CLI no respondió en 20 segundos, o no tiene la sesión iniciada. Inicia sesión y luego desactiva y vuelve a activar Grok, o pulsa **Refresh** otra vez. |
| `Grok model switching requires creating a new Grok conversation` | El modelo es fijo. Inicia una conversación nueva de Grok con el modelo que quieras. |
| `the Grok runtime sent nothing for 120s…` (`relay.grok-turn-stalled`) | Se agotó la ventana de silencio. Vuelve a enviar el mensaje. |
| `grok turn exceeded the 60-minute turn ceiling` (`relay.grok-turn-stalled`) | Se alcanzó **Max turn duration**. Envía un mensaje nuevo o aumenta el ajuste. |
| `System note: the previous Grok session could not be restored…` | La CLI no pudo cargar la sesión guardada. El turn empezó de cero sin el contexto anterior. |
| El agente hace una pregunta y no pasa nada | En Grok no hay tarjetas. Responde en el área de redacción. |
| `Error code: relay.grok-turn-error` | Cualquier otro error de la CLI, con su propio texto antes del código. Vuelve a enviar el mensaje; si se repite, revisa la CLI en la máquina del relay. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/providers/grok/">oar.sh/es/docs/providers/grok/</a>. Los cambios hechos aquí se sobrescriben.</sub>
