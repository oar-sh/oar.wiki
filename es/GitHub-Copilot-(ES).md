<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/GitHub-Copilot) · [Deutsch](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

GitHub Copilot usa la CLI de Copilot que tiene la sesión iniciada en el host
del relay. <kbd>Nuevo en 0.9.30</kbd> Tiene un interruptor como los demás proveedores: un
relay que ya estaba en uso lo mantiene activado, y un relay nuevo arranca con
él activado solo cuando la CLI de Copilot está instalada y se ha ejecutado
una vez (consulta
[Activar y desactivar Copilot](#switch)). Cada conversación se ejecuta en un worker sin interfaz sobre el SDK que viene con la
CLI de Copilot. Te da la corrección del rumbo, un
[panel para las tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel)
y [preguntas de selección múltiple](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#several).

OpenAI con tu propia clave, y OpenAI Image, corren en el mismo worker, así que
las partes de esta página sobre la CLI y el worker también se les aplican. Su
clave y sus modelos están en la página de [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29).

<a id="needs"></a>

## Lo que necesitas

- **La CLI de Copilot**, con la sesión iniciada, en el host del relay.
  Instálala desde [**Settings → Providers → Copilot**](#install) (Ajustes →
  Proveedores → Copilot), o con `npm install -g @github/copilot`, y luego
  ejecuta `copilot` una vez en una terminal del host del relay e inicia sesión.
  Tu cuenta de GitHub necesita un plan de Copilot que incluya Copilot CLI. Los
  chats de OpenAI y OpenAI Image necesitan la CLI instalada y ejecutada una
  vez, pero no con la sesión iniciada.
- **Copilot CLI 1.0.113 o posterior.** <kbd>Nuevo en 0.9.33</kbd> El SDK de Copilot cambió en
  1.0.113 la forma de preparar una sesión, y OAR solo maneja esa. Con una CLI
  más antigua, un turn de Copilot, OpenAI u OpenAI Image falla con *The
  installed Copilot SDK … is older than 1.0.113, which this OAR needs. Update the
  Copilot CLI …*, y la lista de modelos y la importación de sesiones se detienen
  con el mismo mensaje. Actualiza con **Update** (Actualizar) en
  [**Settings → Providers → Copilot**](#install), o con `copilot update` en el
  host del relay, y vuelve a enviar; el relay no necesita reiniciarse.
- **Sin reiniciar el relay.** <kbd>Nuevo en 0.9.28</kbd> El relay busca la runtime de la
  CLI cada vez que arranca el worker de una conversación de Copilot, OpenAI u
  OpenAI Image, así que una CLI instalada o actualizada mientras el relay corre
  la usa el siguiente chat.
- **La CLI de GitHub (`gh`), con la sesión iniciada** (opcional), solo para la
  tarjeta de Copilot en [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#copilot) (Ver
  consumo). Un token en `GH_TOKEN` o `GITHUB_TOKEN` sirve en su lugar.

<a id="install"></a>

### Instalar y actualizar la CLI desde los ajustes <kbd>Nuevo en 0.9.28</kbd>

Arriba del todo en [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#copilot),
la fila **GitHub Copilot CLI** muestra si la CLI está instalada, su versión y
dónde está. Sus botones dependen del estado:

| Botón | Cuándo | Qué hace |
|---|---|---|
| **Install** (Instalar) | No se encontró ninguna CLI | Te pide confirmación, con el comando y la carpeta en la que escribe. En Linux y macOS ejecuta el script de instalación de GitHub (`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`) y pone `copilot` en `~/.local/bin`. En Windows ejecuta `npm install -g @github/copilot`. |
| **Update** (Actualizar) | Se encontró la CLI | Te pide confirmación y luego ejecuta `copilot update`. |
| **Cancel** (Cancelar) / **Dismiss** (Descartar) | Mientras corre una ejecución / después de que terminó | Detiene la ejecución / borra el resultado. |

- **Solo descargas comprobadas.** En Linux y macOS no se instala nada salvo que
  el script haya comprobado la descarga con el archivo de sumas de comprobación
  de la versión. Para eso, el host del relay necesita `sha256sum` o `shasum`.
  Si la comprobación no se ejecutó, la instalación falla y un `copilot`
  anterior se queda como estaba. En Windows, npm comprueba el paquete con el
  hash de integridad del registro.
- **Sin terminal, sin editar el perfil.** El script corre sin terminal, así que
  nunca pide editar el perfil de tu shell. El relay encuentra `copilot` en
  `~/.local/bin` aunque esa carpeta no esté en tu `PATH`.
- **La primera ejecución.** El SDK solo existe después de la primera ejecución
  de la CLI. Tras una instalación o una actualización, el relay ejecuta
  `copilot --version` una vez, lo que desempaqueta la CLI y puede tardar varios
  segundos, y solo da la ejecución por terminada cuando luego encuentra el SDK.
  Un chat de Copilot iniciado después lo usa.
- **Una copia instalada de otra forma.** `copilot update` escribe en tu caché
  de usuario, nunca en la carpeta en la que está instalada la CLI, así que
  **Update** también funciona con una CLI instalada con npm, con Homebrew o en
  una carpeta del sistema. Una copia así no se reinstala ni se quita desde el
  panel; la fila lo indica. Un `copilot` que no está en el `PATH` del relay, en
  `~/.local/bin`, en `/usr/local/bin` ni, en Windows, en `%APPDATA%\npm`
  aparece como no instalado, e **Install** añade una segunda copia que
  comparte su inicio de sesión y su caché.
- **Inicia sesión en una terminal.** El panel no inicia tu sesión. Ejecuta
  `copilot` una vez en una terminal del host del relay y sigue su inicio de
  sesión.

La salida se transmite al panel como **Install log** (Registro de
instalación), también en otros dispositivos. Consulta también [Instalar o
actualizar la CLI de un proveedor](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#cli).

<a id="finding"></a>

### Cómo encuentra OAR la CLI

El worker controla la runtime que viene con la CLI de Copilot: la carpeta
`copilot-sdk` dentro de una de las carpetas de versión de la CLI. El relay no
descarga nada para Copilot. Busca en estas carpetas y toma la versión más
reciente que encuentra:

| Sistema | Carpetas |
|---|---|
| Linux | `~/.cache/copilot/pkg`, `~/.copilot/pkg` y luego `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`, `~/.copilot/pkg` y luego `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg` y luego `~/.copilot/pkg` |

En Linux, las carpetas siguen `XDG_CACHE_HOME` y `XDG_DATA_HOME` cuando las
defines. Define `COPILOT_PKG_DIR` para añadir una carpeta de búsqueda, o
`COPILOT_SDK_PATH` para indicar directamente el directorio `copilot-sdk` de la
runtime. Antes de 0.9.28, en macOS el relay buscaba en
`~/Library/Application Support/copilot/pkg`, donde la CLI no pone sus
versiones.

Si no se encuentra nada, el worker no arranca y el turn falla con un mensaje
que nombra las carpetas en las que buscó:

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## Activar y desactivar Copilot <kbd>Nuevo en 0.9.30</kbd>

**Enable GitHub Copilot** (Activar GitHub Copilot), arriba del todo en
[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#copilot),
activa y desactiva el proveedor como los interruptores de los demás
proveedores. La línea de debajo dice en qué estado está:

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **Tras la actualización a 0.9.30**, un relay que ya estaba en uso (tiene una
  conversación, o un ajuste que hiciste tú) mantiene Copilot activado. No
  cambia nada.
- **Un relay nuevo** lo decide una sola vez, en su primer arranque: activado
  si la CLI de Copilot está instalada y se ha ejecutado una vez, de modo que
  su carpeta de versión está desempaquetada en la [caché de paquetes](#finding)
  de la CLI (`copilot --version` lo hace), desactivado si no.
  `COPILOT_SDK_PATH` no cuenta. Instalar la CLI más tarde no lo activa; la fila
  de la CLI dice entonces *Switch Copilot on above to use it.* (Activa Copilot
  arriba para usarla.) Basta con activarlo aquí.
- <kbd>Nuevo en 0.9.31</kbd> **Si falla la actualización de la base de datos** que
  mantiene Copilot activado en un relay que ya estaba en uso, en un arranque
  de 0.9.31 o posterior, Copilot sigue desactivado hasta que un
  arranque posterior la aplique o lo actives aquí; el registro del relay dice
  *migration 0043 failed*. Mientras tanto no se decide nada a partir de la CLI.
- **Activarlo** vuelve a leer la lista de modelos de Copilot.

Mientras Copilot está desactivado:

- No aparece en [**New Chat**](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider) (Nuevo chat),
  sus modelos salen de las listas de modelos y de
  [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models) (Seleccionar modelos),
  y [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#copilot) no tiene pestaña de
  Copilot.
- El relay no [importa sesiones de Copilot](#import) ni lee la lista de
  modelos de Copilot, ni al arrancar ni tras instalar la CLI.
- Un chat de Copilot conserva su historial, pero no acepta mensajes. El área de
  redacción queda bloqueada con *Copilot is switched off on this relay. Switch
  it on in Settings → Providers → Copilot to continue this chat.* (Copilot está
  desactivado en este relay. Actívalo en Settings → Providers → Copilot para
  continuar este chat.), y su botón dice **Copilot settings** (Ajustes de
  Copilot). El `send` de un agente se
  rechaza con `409 COPILOT_SWITCHED_OFF`. Un mensaje puesto en cola de otra
  manera (una programación, un evento del relay, la acción de una tarjeta del
  plan, un turn reanudado), o uno que ya estaba en cola, falla con el mismo
  consejo y un botón **Copilot settings**. Activa Copilot y vuelve a enviar el mensaje; no
  se pasa nada a otro proveedor.
- Mientras está desactivado no arranca ningún worker de Copilot: ni al
  arrancar el relay, ni al desarchivar un chat de Copilot, ni en un arranque a
  mano, que se rechaza con `409 COPILOT_SWITCHED_OFF`. En su lugar, los
  mensajes en espera del chat fallan con la nota del interruptor. <kbd>Nuevo en 0.9.31</kbd>
  Eso vale también para un mensaje aceptado justo antes de que se desactivara
  el interruptor, y un worker de Copilot que el relay sustituye tras una
  actualización se detiene y no se vuelve a arrancar.
- <kbd>Nuevo en 0.9.31</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#delete)
  (Eliminar) quita un chat de Copilot sin arrancar Copilot: su sesión se queda
  en la carpeta de sesiones de la CLI de Copilot. Volver a cargar el historial
  de un chat desde Copilot se rechaza indicando el motivo.
- <kbd>Nuevo en 0.9.31</kbd> [`/compact`](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#refused) en un chat de
  Copilot se rechaza indicando el motivo; no se crea ni se archiva nada.
  Compactar un chat con otro proveedor no se ve afectado.
- Sin ningún chat abierto, el área de redacción no inicia ningún chat por sí
  sola: su botón dice **New chat** y abre New Chat, donde eliges
  el proveedor.
- Los [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) con 0.9.30 o
  posterior y sus agentes ven Copilot como no configurado. Uno que sigue en
  0.9.29 lo lista como configurado, pero un
  [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#create-session)
  para Copilot se rechaza igualmente, y no se crea nada.

[OpenAI y OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) mantienen su propio
interruptor. Necesitan la CLI de Copilot instalada, pero no el interruptor de
Copilot ni su inicio de sesión. Mientras falta la CLI, la subpestaña
**OpenAI** dice *Needs the GitHub Copilot CLI: OpenAI chats run in its worker.
No Copilot login is needed.* (Necesita la CLI de GitHub Copilot: los chats de
OpenAI se ejecutan en su worker. No hace falta iniciar sesión en Copilot.) con
un botón **Install**.

<a id="worker"></a>

## Cómo se ejecuta Copilot

Cada conversación de Copilot tiene su propio proceso worker en el host del
relay, que controla la runtime de la CLI de Copilot sin terminal. Con él
tienes:

- <kbd>Nuevo en 0.9.3</kbd> [**Steer**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#sending)
  (Corregir el rumbo): un mensaje que envías durante un turn entra en el turn en
  curso. El botón dice **Queue** (Poner en cola) mientras hay abierta una
  tarjeta de pregunta o una aprobación, el turn está compactando o se está
  ejecutando una llamada a herramienta.
- <kbd>Nuevo en 0.9.3</kbd> Agentes en segundo plano y shells desacopladas en el
  [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) del área de
  redacción, cada uno con un **Stop** (Detener) que funciona. **Stop** en la
  respuesta termina solo la respuesta; los agentes en segundo plano siguen
  corriendo, cada uno con su propio **Stop**.
- <kbd>Nuevo en 0.9.3</kbd> Preguntas de selección múltiple: el modelo puede marcar una
  pregunta como de selección múltiple, y las tarjetas de opciones tienen un
  interruptor **Select several** (Seleccionar varias). Una tarjeta espera una
  respuesta 8 horas.
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) como herramienta.
  Para [`preview`](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) se le indica al agente
  cómo llamar a la API de vistas previas del relay.
- Modos plan y autopilot nativos: *plan* rechaza todo lo que no sea de solo
  lectura, *ask* pregunta antes de cada acción de ese tipo. Consulta
  [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29).
- Compactación en segundo plano al 80 % de la ventana de contexto, y una
  compactación que bloquea al 95 %. Consulta
  [Compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29).
- Una vigilancia de silencio que da por fallido un turn tras 120 s de
  silencio, 300 s durante una petición al modelo y 30 minutos durante una
  herramienta. Consulta
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).
- **Last SDK worker turn** (Último turn del worker SDK) en la tarjeta de
  Copilot en **Check Usage**.

El worker no tiene vista de terminal (TUI) ni los comandos de barra
integrados de la CLI de Copilot. Su salida va a su `worker-<session>.log` en la
[carpeta de registros](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs).

<a id="settings"></a>

## Ajustes

**Settings → Providers → Copilot** contiene <kbd>Nuevo en 0.9.30</kbd> **Enable GitHub
Copilot** (consulta [Activar y desactivar Copilot](#switch)) y la fila
**GitHub Copilot CLI**; consulta [Instalar y actualizar la CLI desde los ajustes](#install). Antes de
0.9.28 también tenía el selector **Copilot engine** (Motor de Copilot) y
**Save Copilot settings** (Guardar los ajustes de Copilot); consulta
[Eliminado en 0.9.28](#removed).

Otros ajustes que afectan a las sesiones de Copilot están en otros lugares:

| Ajuste | Predeterminado | Efecto en Copilot |
|---|---|---|
| [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#timeout) (Ajustes → General → Tiempo límite de las tareas en segundo plano) | 4 h | Cuánto tiempo pueden mantener en marcha una sesión, después de su respuesta, los agentes en segundo plano y las shells desacopladas por sí solos. Después se detienen. 0 significa sin límite; el valor máximo es 10 h. |
| [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General → Duración máxima del turn) | 60 min | Lo máximo que puede correr un turn antes de que el relay lo vuelva a poner en cola. |

<a id="models"></a>

## Modelos

El relay lee la lista de modelos de la runtime de la CLI de Copilot instalada
unos segundos después de arrancar. Cada modelo muestra los reasoning efforts y
la ventana de contexto que informa la runtime. La lista empieza por `auto` y
luego agrupa los modelos por fabricante (OpenAI, Anthropic, Google, xAI,
Microsoft, Azure OpenAI, Moonshot AI y después los demás por orden
alfabético), con la versión más reciente primero.

Hasta la primera detección, un relay nuevo ofrece `gpt-5.4`, `gpt-5.4-mini` (el
predeterminado), `gpt-5.3-codex`, `claude-sonnet-4.6` y `claude-haiku-4.5`.

<kbd>Nuevo en 0.9.25</kbd> La runtime también lista modelos de imagen, `gpt-image-*` y
`dall-e-*`, que no puede ejecutar. Quedan fuera de la lista de Copilot, y un
chat de Copilot iniciado con uno de ellos, o cambiado a uno, se rechaza con
`"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for
it.` Las imágenes se crean en un [chat de OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image).

Usa [**🤗 Select Models → Copilot**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models) (Seleccionar modelos → Copilot) en el menú `︙` de una conversación para elegir qué
modelos aparecen en el área de redacción, y luego **💾 Save enabled models**
(Guardar los modelos activados). **Refresh** (Actualizar) vuelve a leer la
lista. Si la lista parece antigua, pulsa **Refresh**.

<a id="usage"></a>

## Consumo

- **Debajo de una respuesta**, un turn de Copilot muestra lo que ha usado: `+N`
  para los créditos, con la parte de tu plan mensual entre paréntesis, y
  `month N% left`. Una etiqueta `stale` significa que los números no se
  pudieron actualizar en ese turn. Solo los turns de Copilot tienen esta línea;
  los demás proveedores, OpenAI incluido, no usan créditos de Copilot.
- **En la cabecera**, una línea de sesión suma la conversación, por ejemplo
  `Session: 1.25 AIC used`.
- **En Check Usage**, abre [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#copilot) en el menú `︙` y elige la
  pestaña de Copilot para ver la cuota en vivo (créditos de IA o solicitudes
  premium, chat y plan). Añade **Last SDK worker turn**: los
  créditos que gastó realmente ese turn, sus tokens y sus llamadas al modelo.
  Son los números de un solo turn, no un total acumulado, y la sección
  desaparece al cabo de siete días.
- <kbd>Nuevo en 0.9.20</kbd> **Tokens.** La pestaña de Copilot también tiene las [secciones de Tokens](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#tokens)
  que tiene cada pestaña: los turns de Copilot de este relay de hoy, de este
  mes y de siempre, y por modelo, con las escrituras en caché y las lecturas de
  caché por separado. Los turns con tu propia clave de OpenAI forman un grupo
  propio, **Tokens — own OpenAI key** (Tokens, clave de OpenAI propia).
- <kbd>Nuevo en 0.9.28</kbd> **Gráficos.** Copilot no informa de ningún coste por turn, así
  que los [gráficos](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#charts) de la pestaña muestran
  **Daily tokens** (Tokens diarios) y **Where the tokens go** (Adónde van los
  tokens), con un segundo par para tu propia clave de OpenAI.

La tarjeta de Copilot lee tu cuenta a través de `gh`. Si no usas `gh`, define
`GH_TOKEN` o `GITHUB_TOKEN` en el entorno del relay.

<a id="import"></a>

## Importar las sesiones que ya tienes

Cuando el relay arranca, importa las sesiones de Copilot guardadas en el host,
para que aparezcan en [tu lista](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#import) con su historial. Las lee a través de la
runtime de Copilot instalada. Si la runtime no está disponible, la importación
se informa como fallida. El relay no intenta adivinar a partir de los archivos.
<kbd>Nuevo en 0.9.30</kbd> Mientras Copilot está desactivado, no se importa nada.

Eliminar una sesión así solo la oculta: la sesión propia de la CLI de Copilot
se queda, porque el relay nunca la ejecutó.

<kbd>Nuevo en 0.9.28</kbd> Eliminar una conversación de Copilot, OpenAI u OpenAI Image que
ejecutó el relay también elimina su sesión de la CLI de Copilot, una vez.
Cuando eso falla, la conversación se elimina de todos modos, el registro del
relay dice *[delete] Copilot session … was not deleted: …*, y el estado de la
sesión se queda en `~/.copilot/session-state/`. Nada lo vuelve a intentar.

<a id="environment"></a>

## Variables de entorno

Defínelas en el entorno del proceso del relay y luego reinicia el relay.

| Variable | Qué hace |
|---|---|
| `COPILOT_SDK_PATH` | El directorio `copilot-sdk` de la runtime de la CLI de Copilot, en lugar del más reciente de la caché de paquetes |
| `COPILOT_PKG_DIR` | Una caché de paquetes adicional en la que buscar la runtime |
| `GH_TOKEN`, `GITHUB_TOKEN` | Un token de GitHub para la tarjeta de Copilot en **Check Usage**, en lugar de `gh auth token` |

<a id="limits"></a>

## Límites

- No hay ninguna terminal a la que conectarse.
- El relay da a un turn 2 minutos de silencio sin nada en
  marcha, 5 minutos durante una petición al modelo y 30 minutos mientras corre
  una herramienta antes de darlo por fallido. Un turn que espera en una tarjeta
  de pregunta nunca se considera atascado. Las ventanas están en
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).
- Una conversación de OpenAI con tu propia clave corre en el mismo worker,
  pero gasta tu clave, así que sus turns no llevan línea de consumo de Copilot.

<a id="removed"></a>

## Eliminado en 0.9.28

- **El motor de extensión** y el selector **Copilot engine** con **Save
  Copilot settings**. Copilot solo corre en el worker descrito arriba. Un relay
  que tenía elegido Extension corre en él y lo dice una vez en su
  registro al arrancar. Una sesión de la CLI de Copilot del motor antiguo que
  sigue corriendo tras la actualización ya no recibe más turns; se detiene
  cuando su conversación recibe su siguiente turn. Una página cargada antes de
  la actualización sigue mostrando el selector hasta que se recarga, y
  cambiarlo muestra *Failed to update Copilot settings*.
- **El recurso al motor de extensión** cuando no se encuentra el SDK. Un relay
  así no tiene Copilot hasta que la CLI se instala y se ejecuta una vez.
- **`oar copilot`**, la sesión de terminal de Copilot con el relay conectado.
  Arranca el relay con `oar start` o con el servicio; consulta
  [`oar copilot`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#copilot).
- **La vista de terminal de una sesión de Copilot** y **🖥️ Inspect tmux
  console** (Inspeccionar la consola de tmux); consulta [La consola de
  tmux](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#tmux).
- **Los comandos de barra de la CLI de Copilot** en el área de redacción, y
  conectar a una conversación una sesión propia de la CLI de Copilot.

<a id="troubleshooting"></a>

## Si no funciona

| Qué pasa | Por qué, y qué hacer |
|---|---|
| Un chat de Copilot, OpenAI u OpenAI Image falla con *Copilot SDK not found* | El relay no encontró ninguna runtime de la CLI de Copilot en las carpetas que lista el mensaje. **Install** o **Update** en [**Settings → Providers → Copilot**](#install), que también ejecuta la CLI una vez, o instálala con npm y ejecuta `copilot --version`. Luego vuelve a enviar; no hace falta reiniciar el relay. |
| <kbd>Nuevo en 0.9.33</kbd> Un turn falla con *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* | La CLI de Copilot en el host del relay es anterior a 1.0.113. Actualízala ([**Update**](#install) en los ajustes, o `copilot update`) y vuelve a enviar. Consulta [Lo que necesitas](#needs). |
| Los chats fallan justo después de una actualización de la CLI de Copilot | El SDK ejecuta la runtime de la CLI con el propio Node.js del relay. Comprueba que sea tan reciente como lo necesita esa versión de la CLI. |
| **Install** falla con *did not check the download against its checksum file* o *neither sha256sum nor shasum is installed* | El relay solo instala una descarga que el script comprobó. Instala `sha256sum` (coreutils) o `shasum` en el host del relay, o vuelve a intentarlo cuando GitHub responda. Un `copilot` anterior se queda como estaba. |
| La respuesta dice que la runtime de Copilot no pudo autenticarse | Ejecuta `copilot` en el host del relay, inicia sesión y vuelve a enviar el mensaje. |
| La respuesta dice que GitHub Copilot no tiene créditos de IA para este periodo de facturación | El plan está agotado. Abre **Check Usage** para ver la hora de reinicio y reintenta después, o pasa la conversación a otro proveedor. El relay no lo reintenta. |
| <kbd>Nuevo en 0.9.30</kbd> Un chat de Copilot dice *Copilot is switched off on this relay* | El interruptor de Copilot está desactivado. Actívalo en [**Settings → Providers → Copilot**](#switch) y vuelve a enviar el mensaje. En un relay nuevo, Copilot arranca desactivado cuando la CLI no estaba instalada, o nunca se había ejecutado, en el primer arranque. |
| <kbd>Nuevo en 0.9.30</kbd> Copilot no aparece en **New Chat** | Copilot está desactivado; consulta [Activar y desactivar Copilot](#switch). |
| `oar copilot` dice que el comando se eliminó | Copilot corre en la página web del relay. Arranca el relay con `oar start`. |
| La lista de modelos es antigua o incorrecta | **🤗 Select Models → Refresh**. |
| No hay línea de consumo bajo una respuesta | Solo la registran los turns de Copilot. |

Las sesiones de agente, los modos del relay y el resto del comportamiento que
no depende del proveedor funcionan como se describe en las páginas de
[sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-%28ES%29) y de [agentes que trabajan juntos](https://github.com/oar-sh/oar/wiki/Agentes-que-trabajan-juntos-%28ES%29).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/providers/github-copilot/">oar.sh/es/docs/providers/github-copilot/</a>. Los cambios hechos aquí se sobrescriben.</sub>
