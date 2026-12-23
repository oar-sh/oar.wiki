<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) · [Deutsch](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un proveedor es el agente que hay detrás de una conversación. OAR ejecuta ocho:
GitHub Copilot, OpenAI con tu propia clave (con OpenAI Image), Claude, Claude
API, Claude Cloud, Cursor, Grok y DeepSeek. Comparten el mismo chat, la misma
queue, el mismo historial y el mismo explorador de archivos. Lo que cambia es
dónde corre el agente, qué necesita de ti y qué funciones admite. Esta página
pone los proveedores uno al lado del otro.

<a id="providers"></a>

## Los proveedores

**GitHub Copilot.** <kbd>Nuevo en 0.9.30</kbd> Se activa y desactiva como los demás: un
relay que ya estaba en uso lo mantiene activado, y un relay nuevo arranca con
él activado solo cuando la CLI de Copilot está instalada y se ha ejecutado una
vez. El agente corre en
la máquina del relay, en un worker sin interfaz por conversación sobre el SDK
que viene con la CLI de Copilot, y usa allí el inicio de sesión de la CLI.
<kbd>Nuevo en 0.9.28</kbd> La subpestaña **Copilot** puede instalar y actualizar la CLI.
Antes de 0.9.28, Copilot también podía correr en un motor de extensión, que se
elegía en esa subpestaña; se eliminó. Consulta
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29).

**OpenAI (BYOK).** El agente de Copilot dirigido a un endpoint compatible con
OpenAI con tu propia clave de API. Necesita la clave, y
admite una URL base opcional, todo en la subpestaña **OpenAI**. Corre en el
worker de Copilot, así que la CLI de Copilot tiene que estar instalada en la
máquina del relay y haberse ejecutado una vez. Consulta
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29).

**OpenAI Image (BYOK).** Un chat cuyas respuestas son imágenes. No corre ningún
agente: el propio relay llama a la API de imágenes de OpenAI, con la misma
clave. Su worker también es el de Copilot, así que también necesita la CLI de
Copilot instalada. Debajo de una imagen generada, [**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-edit) (Editar esta imagen) itera sobre
ella.

**Claude.** El Claude Agent SDK, en un worker por conversación en la máquina
del relay. Usa el inicio de sesión de Claude que hay allí, que puedes cambiar en
la subpestaña **Claude**, así que no hay clave que introducir. Actívalo con
**Enable Claude for New Chat model selection** (Activar Claude en la selección
de modelo de los chats nuevos). Consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29).

**[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29)** <kbd>Nuevo en 0.9.18</kbd>**.** El mismo
agente de Claude, facturado a una clave de API de Claude Console en lugar de a
tu suscripción. Pega la clave en la subpestaña **Claude API**. Un chat de Claude
puede pasar de la suscripción a la clave entre turns, y un límite mensual
opcional detiene el gasto en la clave.

**Claude Cloud** <kbd>Nuevo en 0.9.7</kbd>**.** Experimental y desactivado por defecto.
Claude Code corre en un sandbox de Anthropic, sobre su propio clon de un
repositorio de GitHub, y los resultados vuelven como ramas. No ve nada de tu
máquina. Necesita el inicio de sesión de Claude de la máquina del relay (una
cuenta de claude.ai) con GitHub conectado, y se factura a esa cuenta. Actívalo
con **Enable Claude Cloud for New Chat** (Activar Claude Cloud en Nuevo chat).
Consulta [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29).

**[Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29).** El Cursor Agent SDK, en un worker por conversación en la máquina
del relay. Necesita tu clave de API de Cursor, pegada en la subpestaña
**Cursor**, y **Enable Cursor for New Chat model selection** (Activar Cursor en
la selección de modelo de los chats nuevos).

**[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29).** La CLI de Grok, controlada en la máquina del relay con la cuenta con la
que la CLI ha iniciado sesión. Puedes iniciar y cerrar sesión desde la
subpestaña **Grok**, o <kbd>Nuevo en 0.9.41</kbd> guardar allí una clave de API de xAI. Actívalo con **Enable Grok for New Chat model selection**
(Activar Grok en la selección de modelo de los chats nuevos).

**[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29)** <kbd>Nuevo en 0.9.17</kbd>**.** Claude Code en la
máquina del relay, dirigido a la API compatible con Anthropic de DeepSeek con tu
clave de API de DeepSeek, así que tiene las funciones de Claude de abajo. No
necesita inicio de sesión de Claude ni CLI propia: pega la clave en la
subpestaña **DeepSeek**. Los turns se facturan a la cuenta de DeepSeek.

<a id="sdk-contacts"></a>

## Qué contactan los SDK de agentes

OAR por sí mismo no envía nada a ningún sitio salvo la comprobación de
actualizaciones, que está desactivada hasta que la activas; consulta
[Qué sale de tu máquina](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29#leaves). Los tres SDK de
agentes que ejecuta OAR, y las CLI que vienen con ellos, hablan con sus propios
servicios desde la máquina del relay siempre que se ejecuta un chat suyo:

- **Copilot** (la CLI de Copilot y el SDK que viene con ella): el servicio
  Copilot de GitHub, con el inicio de sesión de la CLI de Copilot en la máquina
  del relay. Los chats de OpenAI (BYOK) ejecutan la misma runtime contra el
  endpoint compatible con OpenAI que configures.
- **Claude, Claude API y DeepSeek** (`@anthropic-ai/claude-agent-sdk`, que trae
  Claude Code): la API de Anthropic, con el inicio de sesión de Claude de la
  máquina o con la clave de la Claude API; los chats de DeepSeek, en el endpoint
  de DeepSeek en su lugar. En los chats de Claude y de Claude API, Claude Code
  también hace sus propias llamadas a Anthropic, para comprobar
  actualizaciones, telemetría e informes de errores, como en cualquier sitio.
  Un chat de DeepSeek las desactiva; consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29).
- **Cursor** (`@cursor/sdk`): el backend de Cursor, `api2.cursor.sh`, con tu
  clave de API de Cursor. El agente se ejecuta allí, y sus herramientas se
  ejecutan en la máquina del relay a través del SDK. El SDK lleva el cliente de
  JavaScript de Statsig, una dependencia cuya versión fija, para leer feature
  flags. En la versión que incluye OAR, ese cliente arranca con su registro de
  eventos desactivado y su propio tráfico de red bloqueado, y toma sus flags del
  backend de Cursor. Los escáneres de paquetes aun así lo marcan como
  telemetría. No hay ningún ajuste para dejarlo fuera, salvo no usar Cursor.

<kbd>Nuevo en 0.9.24</kbd> Ninguno de ellos viene en el paquete de OAR. La CLI de Copilot la
instalas tú, y el relay descarga los SDK de Claude y de Cursor desde npm solo
para un proveedor que configuras o usas; consulta
[SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks).

<a id="switching-on"></a>

## Activar los proveedores

Abre [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#providers). La pestaña tiene una subpestaña por proveedor, en
este orden: **Copilot**, **OpenAI**, **Claude**, **Claude API**, **Claude
Cloud**, **Grok**, **Cursor**, **DeepSeek**. Cada una guarda los ajustes de ese
proveedor, su inicio de sesión y el interruptor que lo ofrece en **New Chat**
(Nuevo chat). OpenAI y OpenAI Image comparten la subpestaña **OpenAI**.

Cada conversación usa un proveedor. Lo eliges al iniciar la conversación, y se
queda con ella después del primer mensaje. La etiqueta del área de redacción
muestra **🔒**, y sus ajustes dicen qué proveedor es y solo ofrecen los modelos
de ese proveedor. Para usar otro proveedor, inicia
otra conversación. <kbd>Nuevo en 0.9.18</kbd> La única excepción: un chat de Claude puede
[cambiar entre la suscripción y la clave de Claude
API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing) y conservar su sesión. Consulta
[Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider).

<kbd>Nuevo en 0.9.30</kbd> Desactivar un proveedor, o quitar su clave, no pasa ninguna
conversación a otro proveedor. Desactivar un
proveedor lo quita de **New Chat**; quitar una clave también. Una conversación
que aún no ha enviado ningún mensaje conserva su proveedor, y su primer mensaje
va entonces como en un chat ya empezado de ese proveedor. Consulta
[Un proveedor desactivado](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#switched-off).
Antes de 0.9.30 esas conversaciones pasaban a Copilot.

<a id="matrix"></a>

## Qué puede hacer cada proveedor

OpenAI (BYOK) es el agente de Copilot, así que tiene la columna de Copilot.
OpenAI Image no está en la tabla: consulta la sección que sigue a las notas.

Claude API es el agente de Claude con otra factura, así que tiene la columna de
Claude, con dos diferencias: no hay pausa por límite de uso, y tiene su propia
tarjeta en Check Usage.

| | Copilot | Claude | Claude Cloud | Cursor | Grok | DeepSeek |
|---|---|---|---|---|---|---|
| Corregir el rumbo de un turn en curso | Sí | Sí | No | No | No | Sí |
| Tarjetas de pregunta | Sí | Sí | Sí | Sí | No | Sí |
| Preguntas de selección múltiple | Sí | Sí | Sí | Sí | No | Sí |
| Tablero del plan | Sí | Sí | No | Sí | Sí | Sí |
| Panel de tareas en segundo plano | Sí | Sí | No | No | Sí | Sí |
| Visor de subagents | Parcial | Sí | Parcial | Parcial | Parcial | Sí |
| Modos del relay | Sí | Sí | No | Sí | Solo prompt | Sí |
| Adjuntos | Sí | Sí | Solo imágenes | Sí | Solo rutas | Sí |
| Se le indica incrustar multimedia en las respuestas | Sí | Sí | No | Sí | Sí | Sí |
| Indicador de la ventana de contexto | Sí | Sí | Sí | Sí | Sí | Sí |
| Tarjeta en Check Usage | Sí | Sí | Sí | Sí | Sí | Sí |
| Compactación automática | Sí | Sí | Solo línea | No se muestra | No se muestra | Sí |
| `relay_tool` | Sí | Sí | No | Sí | Sí | Sí |
| `preview` | Solo API | Sí | No | Sí | Sí | Sí |
| Carpeta de trabajo y explorador de archivos | Sí | Sí | No | Sí | Sí | Sí |
| Reanudar tras un reinicio | Sí | Sí | Sí | Sí | Sí | Sí |

Notas sobre la tabla:

- **Corregir el rumbo.** En los proveedores con *Sí*, un mensaje enviado durante
  un turn entra en ese turn y el botón de enviar dice **Steer** (Corregir el
  rumbo). En los demás, el mensaje espera detrás del turn y el botón dice
  **Queue** (Poner en cola). Consulta
  [Los turns y la queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29) y
  [Mientras corre un turn](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#sending).
- **Tablero del plan.** El tablero **Plan ready for review** (Plan listo para
  revisar) aparece cuando un agente termina un plan en el modo *plan*. En
  Copilot también aparece en *ask* cuando no se aprobó nada en el
  turn. De sus botones, **Implement in autopilot** (Implementar en autopilot)
  pasa la conversación a *autopilot*, **Stop here and prompt myself**
  (Detenerse aquí y escribir yo el prompt) a *agent*, y **Stop here**
  (Detenerse aquí) deja el modo como está. Un chat de Claude Cloud no tiene
  modos del relay, así que no tiene tablero del plan. Consulta
  [El tablero del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29).
- **Panel de tareas en segundo plano.** El [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) del área de redacción lista el trabajo que sobrevive
  a la respuesta que lo inició. Un agente de Claude Cloud puede tener trabajo en
  segundo plano, y sus resultados llegan como respuestas de continuación, pero
  no hay panel. <kbd>Nuevo en 0.9.12</kbd> La fila de un comando de shell abre su [consola](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#console). El panel de Grok lista
  sus terminales que corren más de dos segundos.
- **Visor de subagents.** [Abre los pensamientos de un subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#viewer), sus llamadas a herramientas y su respuesta.
  Claude y DeepSeek lo registran todo. En los demás proveedores muestra lo que
  informa el proveedor, así que el registro puede tener huecos. El texto de la
  respuesta propia de un subagent de Claude Cloud no se publica. Detener un solo
  subagent funciona con los que están en segundo plano en Claude y DeepSeek y
  con las tareas en segundo plano en Copilot.
  En los demás casos detienes el turn entero.
- **Modos del relay.** *Solo prompt* significa que el modo llega al agente como
  una instrucción y nada lo hace cumplir. *Sí* en Claude, DeepSeek y Cursor
  significa que *plan* es el modo plan propio del SDK; los otros modos son
  instrucciones. Cómo aplica cada proveedor un modo está en
  [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#by-provider).
- **Adjuntos.** Claude Cloud solo acepta imágenes (JPEG, PNG, GIF o WebP, de
  hasta 5 MB cada una) y rechaza un turn con cualquier otro adjunto. En Grok,
  los archivos llegan al agente como rutas en el texto del mensaje, no como
  contenido. En Copilot, Claude y Cursor, las imágenes de hasta
  5 MB se envían incrustadas y los demás archivos se pasan como referencias o
  rutas para que el agente los lea. DeepSeek hace lo mismo en DeepSeek Flash;
  DeepSeek V4 Pro no acepta imágenes y las recibe como rutas.
- **Se le indica incrustar multimedia en las respuestas.** A los agentes se les
  indica que pueden [mostrar una imagen, un vídeo o un archivo de audio
  incrustado](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#media-in-replies) escribiendo su ruta absoluta como imagen de Markdown.
  Claude Cloud no recibe esa instrucción.
- **Indicador de la ventana de contexto.** El [botón **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog) muestra cuánto de la ventana
  está en uso. Claude y DeepSeek muestran categorías exactas. Copilot muestra
  un desglose más grueso. Un chat de Claude Cloud informa una sola cifra
  después de cada turn, sin categorías.
- **Tarjeta en Check Usage.** [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29) (Ver consumo) tiene una pestaña por cada
  proveedor que informa su consumo. OpenAI (BYOK) no tiene pestaña propia:
  desde un chat de OpenAI el cuadro de diálogo se abre en la primera pestaña.
  Las cifras de Cursor son estimaciones frente a las asignaciones que
  introduces. Grok muestra el consumo del plan en vivo cuando la cuenta lo
  informa, más una estimación si introduces un presupuesto mensual. Claude
  Cloud muestra el crédito en la nube de la cuenta. DeepSeek muestra el saldo
  de la cuenta y una estimación del gasto en DeepSeek de este relay; consulta
  [la tarjeta de consumo de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#usage-card). Claude API
  muestra una estimación del gasto de este relay en la clave; consulta [la
  tarjeta de consumo de Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#usage-card). Las
  líneas de consumo por respuesta solo existen en Copilot.
- **Compactación automática.** *Sí* en Claude y DeepSeek significa una ventana
  de compactación automática que puedes fijar; DeepSeek compacta a los 400K si
  no fijas una. En Copilot, la muestran las líneas de
  actividad. *Solo línea* significa que Claude Cloud muestra una línea cuando
  la sesión informa una compactación. *No se muestra* significa que OAR ni
  lanza ni marca una compactación. `/compact` funciona igual en todos los
  proveedores. Consulta
  [Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#by-provider).
- **`relay_tool` y `preview`.** Son las
  [herramientas de agente](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29) propias de OAR. En
  Copilot el agente no tiene la herramienta `preview` y, en su
  lugar, se le indica cómo llamar a la API de vistas previas del relay.
  Consulta
  [Herramientas de agente → Por proveedor](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29#by-provider).
  Escribir [`/preview`](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#command) en el área de redacción funciona con todos los proveedores.
- **Carpeta de trabajo y explorador de archivos.** Un agente de Claude Cloud
  trabaja sobre un clon en un sandbox, así que no hay carpeta de trabajo que
  cambiar ni carpeta de sesión que [explorar](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29). Su **Repository** (Repositorio) y su **Branch** (Rama) ocupan el lugar de la carpeta.
- **Reanudar tras un reinicio.** Qué reanuda cada proveedor está en
  [Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#by-provider).

<a id="openai-image"></a>

### OpenAI Image

Un chat de imágenes no tiene ninguna de las funciones de agente de arriba. El
relay genera las imágenes, así que no hay herramientas de agente, ni modos del
relay (no tienen efecto), ni tablero del plan, ni tareas en segundo plano.
**New Chat** pide **Quality** (Calidad) y **Size** (Tamaño) donde otros
proveedores piden el reasoning effort.

<a id="cli"></a>

## Instalar o actualizar la CLI de un proveedor

Algunos proveedores ejecutan un programa de línea de comandos en la máquina del
relay. Si falta, un turn fallaría y te obligaría a abrir una shell en esa
máquina. Por eso las subpestañas **Copilot**, **Claude** y **Grok** tienen
arriba una fila de la CLI que muestra la versión instalada y dónde está. Las
filas se llaman **GitHub Copilot CLI**, **Claude Code CLI** y **Grok CLI**.
Cursor no tiene fila, porque no necesita CLI. DeepSeek y Claude API tampoco:
ejecutan la compilación de Claude Code del Agent SDK, o la que instaló la fila
**Claude Code CLI**.

| CLI | Botones |
|---|---|
| **Grok CLI** | **Install** (Instalar) cuando falta, **Update** (Actualizar) cuando está |
| **Claude Code CLI** | **Install**, **Update** y **Switch to native installer** (Cambiar al instalador nativo) |
| **GitHub Copilot CLI** | <kbd>Nuevo en 0.9.28</kbd> **Install** cuando falta, **Update** cuando está. Antes de 0.9.28 la fila no tenía botones. Consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install) |

Qué hacen los botones:

- **Install** y **Update** piden confirmación primero. La confirmación indica
  el comando exacto y la carpeta en la que escribe. Los comandos son las
  instrucciones de instalación de una línea de los propios fabricantes y sus
  propios comandos `update`, fijados en el relay: nada de lo que escribes llega
  a una shell. Se ejecutan en la máquina del relay como el usuario del relay,
  nunca con `sudo`.
- La salida aparece en el panel a medida que se produce. Cerrar el cuadro de
  diálogo o mirarla desde otro dispositivo no hace que se pierda. En un relay
  solo se ejecuta una instalación a la vez.
- Cuando termina, el relay encuentra el programa y lo usa en las sesiones
  nuevas sin reiniciar. Las sesiones que ya estaban en curso conservan el
  programa con el que empezaron.
- <kbd>Nuevo en 0.9.28</kbd> Para Copilot, **Install** ejecuta el script de instalación de
  GitHub en Linux y macOS y solo instala una descarga que el script comprobó
  con el archivo de sumas de comprobación de la versión; en Windows ejecuta `npm install -g
  @github/copilot`. Después, el relay ejecuta `copilot --version` una vez,
  porque el SDK sobre el que corren los chats de Copilot solo existe tras la
  primera ejecución de la CLI. Aun así, tienes que iniciar sesión una vez con
  `copilot` en una terminal de la máquina del relay.
- **Switch to native installer** solo aparece para Claude cuando `claude doctor`
  informa de que una instalación de npm está en una carpeta en la que el
  usuario del relay no puede escribir. Ejecuta `claude install`. La copia de npm
  se queda donde está.

<a id="failure-buttons"></a>

## Botones en las respuestas de error

Cuando un turn falla por uno de unos pocos motivos conocidos, la respuesta de
error lleva botones que van directamente a la solución:

| La respuesta dice | Botones |
|---|---|
| Falta la CLI de Grok | **Install Grok CLI** (Instalar Grok CLI) (abre la misma confirmación que la subpestaña), **Grok settings** (Ajustes de Grok) |
| Grok no ha iniciado sesión | **Sign in to Grok** (Iniciar sesión en Grok), **Grok settings** |
| Claude no ha iniciado sesión, o la cuenta de Claude rechazó el turn (facturación, organización no permitida, cuenta en espera, verificación necesaria, sin acceso) | **Claude settings** (Ajustes de Claude) |
| DeepSeek rechazó el turn por el saldo (`relay.deepseek-balance`) | **Top up DeepSeek** (Recargar DeepSeek), **DeepSeek settings** (Ajustes de DeepSeek) |
| DeepSeek no aceptó la clave de API (`relay.deepseek-api-key`) | **DeepSeek settings** |
| <kbd>Nuevo en 0.9.18</kbd> Un turn de Claude API no se ejecutó: no hay clave, Claude API está desactivado o se alcanzó el límite mensual (`relay.claude-api-not-configured`, `relay.claude-api-cap-reached`) | **Claude API settings** (Ajustes de Claude API), **Switch to subscription** (Cambiar a la suscripción) |
| <kbd>Nuevo en 0.9.18</kbd> Anthropic rechazó un turn de Claude API: la clave, el crédito, la facturación, un límite de gasto o de tasa | **Claude API settings**, **Add funds** (Añadir fondos), **Console billing** (Facturación de Console) o **Console limits** (Límites de Console), según el caso; consulta [los códigos de error de Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#errors) |

**Grok settings**, **Claude settings** y **DeepSeek settings** abren la
subpestaña correspondiente en **Settings → Providers**. **Top up DeepSeek** abre
la página de recarga de DeepSeek; consulta [los códigos de error de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#errors). En Claude, ahí es donde están [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#relogin) (Volver a iniciar sesión) y la cuenta
que se muestra. Los demás fallos no tienen botón.

<a id="choosing"></a>

## Elegir un proveedor

- Elige **Claude Cloud** cuando el agente deba trabajar en un repositorio de
  GitHub sin tocar tu máquina. Solo ve lo que se ha subido con push, y sus
  resultados vuelven como ramas.
- Elige **Claude API** para ejecutar chats de Claude con una clave de Console,
  facturada por token, o para continuar un chat de Claude con la clave cuando
  se alcanza el límite de uso de la suscripción.
- Elige **Claude**, **Claude API**, **DeepSeek** o **GitHub Copilot** cuando
  quieras corregir el rumbo de un turn en curso y seguir las tareas en segundo
  plano en el panel de tareas.
- **Grok** no tiene tarjetas de pregunta: un agente que necesita una respuesta
  pregunta en el texto de su respuesta.
- Elige **OpenAI Image** para crear o editar imágenes.
- Elige **OpenAI (BYOK)** para ejecutar el agente de Copilot contra tu propio
  endpoint compatible con OpenAI y tu propia clave.
- Elige **Cursor** para usar los modelos de tu cuenta de Cursor. Necesita una
  clave de API y ninguna CLI.
- Elige **DeepSeek** para ejecutar el agente de Claude Code con los modelos de
  DeepSeek, pagado con un saldo de DeepSeek. Su thinking no se puede
  desactivar.
- **Claude**, **Claude API** y **DeepSeek** son los únicos proveedores con un
  ajuste de ventana de compactación automática y el registro completo de un
  subagent.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/providers/overview/">oar.sh/es/docs/providers/overview/</a>. Los cambios hechos aquí se sobrescriben.</sub>
