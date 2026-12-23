<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) · [Deutsch](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Esta página reúne en un solo sitio lo que OAR expone y lo que no. Cada dato
tiene su sitio en otra página; cada sección termina con un enlace a ella. La
versión corta: un relay actúa como tú, el token del relay da el control total
sobre él, y algunos enlaces que creas son públicos a propósito. <kbd>Nuevo en 0.9.27</kbd>
Quién tiene qué credencial, y qué no pueden hacer los agentes, está en
[Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29).

<a id="trust"></a>

## El modelo de confianza

Un relay se ejecuta con un usuario del sistema operativo, y sus agentes se
ejecutan con ese usuario y con sus permisos. Cualquier cosa que puedas hacer en
la máquina se le puede pedir a un agente. Nada confina la shell de un agente. Un
agente puede leer la base de datos (con las claves de los proveedores y las
credenciales de los relays emparejados) y los archivos de inicio de sesión de
los proveedores. <kbd>Nuevo en 0.9.27</kbd> Ya no encuentra el token del relay: el relay
guarda solo su hash y da a cada sesión un [token de
agente](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) propio, que no puede responder a tus
tarjetas ni cambiar ajustes ni emparejamientos. El token del relay da el control
total del relay y, por tanto, de lo que pueden hacer sus agentes: quien lo tenga
puede hacer que un agente ejecute comandos en el host. OAR les da alcance a esos
agentes. No añade ningún sandbox; consulta [Límites de esta protección](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#not-closed).

La única excepción es Claude Cloud, cuyo agente trabaja sobre un clon de un
repositorio de GitHub en un sandbox de Anthropic, no en tu máquina (consulta
[Qué sale de tu máquina](#leaves)).

<a id="touch"></a>

### Qué puede tocar un agente

La carpeta de trabajo es donde trabaja un agente. No es un muro. Esto es lo que
OAR impone y lo que no:

| OAR impone | OAR no impone |
|---|---|
| `workspaceRootAllowList` limita en qué carpetas se puede iniciar una conversación y a cuáles se puede mover con [**Change CWD**](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#change-cwd) (Cambiar la carpeta de trabajo). Sin fijar, se permite cualquier carpeta existente. | Nada confina la shell de un agente a la carpeta de trabajo. Puede leer y escribir donde pueda el usuario del relay. |
| Los modos del relay le dicen al agente con cuánta libertad actuar. Algunos proveedores imponen parte de ello: GitHub Copilot y OpenAI rechazan todo lo que no sea de solo lectura en *plan* y te preguntan antes en *ask*. | Claude y <kbd>Nuevo en 0.9.17</kbd> DeepSeek ejecutan todas las herramientas sin preguntarte, en todos los modos, <kbd>Nuevo en 0.9.22</kbd> salvo una llamada que Claude Code marca como reservada a una persona y, <kbd>Nuevo en 0.9.27</kbd> en todos los modos, una edición de un archivo que marca como sensible, que esperan en un [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check). Todas las solicitudes de permiso de Grok se aprueban. |
| <kbd>Nuevo en 0.9.45</kbd> Con una [carpeta de pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#folder) fijada, los pasos de script de las pipelines, las carpetas de trabajo de los ejecutores con marcadores y los archivos espejo deben estar dentro de ella; sin ella, dentro de la raíz del workspace. Solo tú la fijas. | La carpeta de pipelines limita la carpeta de trabajo de un paso, no su programa ni lo que ese programa hace: un script se ejecuta como el usuario del relay. Las sesiones, el explorador de archivos y las vistas previas siguen con la raíz del workspace. |
| Una [vista previa estática](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#static) solo puede servir una carpeta dentro de la carpeta de trabajo. | La lista de permitidas no comprueba la carpeta **Default** (Predeterminado), y no limita lo que puedes explorar. |

Detalles: [Limitar dónde pueden empezar los chats](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#allow-list),
[Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#by-provider) y
[Los agentes y el token](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#agents).

<a id="public"></a>

## Accesible sin iniciar sesión

Todo lo que lee o cambia tus conversaciones, archivos, ajustes o agentes
necesita el token del relay o una credencial que el relay haya emitido. Estas
son las excepciones:

| Qué | Qué expone | Cómo desactivarlo |
|---|---|---|
| La página de inicio de sesión y la app estática | La app web y su cuadro de inicio de sesión. No contiene ninguno de tus datos. | No se puede desactivar. Mantén el relay fuera de internet (`localhostOnly`) o pon reglas de acceso delante. |
| Un enlace compartido (`/shared/…`) | La transcripción de la conversación, de solo lectura, con el modelo de cada mensaje. Las rutas del host del relay se [filtran](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#paths) (solo nombres de archivo, de forma predeterminada), y los mensajes que [ocultaste](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#hide) no se envían. Cada apertura se [registra](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#access-log). | **Stop sharing** (Dejar de compartir) o **Renew link** (Renovar el enlace) en **Settings → Sharing** (Ajustes → Compartir), o elimina la conversación. La dirección antigua responde entonces con un simple 404. Un enlace nunca caduca. |
| Un webhook de pipeline (`/api/pipelines/hooks/…`) | <kbd>Nuevo en 0.9.45</kbd> Inicia una ejecución de esa [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#running) con el cuerpo JSON como entradas, como mucho 256 KB y 30 llamadas por minuto por hook. Necesita el secreto del hook en la cabecera `X-OAR-Hook-Secret`; un secreto incorrecto o ausente, un hook desconocido y uno que el archivo de la pipeline no nombra reciben todos el mismo `401` vacío. | No hay ninguno hasta que creas un hook en la pestaña **Triggers** (Disparadores) de la pipeline. **New secret** (Nuevo secreto) sustituye el secreto, **Delete…** (Eliminar…) acaba con el hook. |
| Un enlace de vista previa | El servidor de desarrollo o la carpeta de la vista previa. El token aleatorio del enlace es su única protección. | Pulsa **Close** (Cerrar) en la vista previa, o `/preview close`. La lane está desactivada hasta que la configuras. Una vista previa sobrevive a un reinicio del relay y termina cuando la cierras o eliminas su conversación. |

Una aplicación de Cloudflare Access delante del relay también bloquea a los
espectadores de un enlace compartido salvo que se dejen pasar `/shared/*` y
`/api/shared/*`, lo que hace públicas esas dos rutas a propósito
([Cloudflare Access](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29#access)).

Detalles: [Tus enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#manage),
[lo que ve un espectador](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer),
[Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) y
[Qué necesita el token](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#table).

<a id="signed-in"></a>

## A qué llega un navegador con sesión iniciada

Un navegador con sesión iniciada puede abrir todas las conversaciones del
relay, y tiene el explorador de archivos. En Linux y macOS, la raíz de las unidades
sirve cualquier archivo que pueda leer el usuario del relay, esté o no dentro de
la carpeta de trabajo. Renombrar y eliminar actúan donde ese usuario pueda
escribir, y una eliminación no va a una papelera. En Windows el explorador se
limita a las unidades que lista el relay. La ruta multimedia que muestra las
imágenes de un agente funciona igual: sirve cualquier ruta absoluta que pueda
leer el usuario del relay, pero solo a una solicitud que lleve el token o la
cookie de sesión de un navegador.

Detalles: [El explorador de archivos](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#drives),
[Imágenes y multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#limits).

<a id="secrets"></a>

## Secretos

| Secreto | Dónde se guarda |
|---|---|
| El token del relay | <kbd>Nuevo en 0.9.27</kbd> Solo su hash, en `relay-secrets.json` en la carpeta de datos, accesible solo para el propietario. Guarda el token en tu gestor de contraseñas. Los navegadores tienen una sesión propia y los agentes un token de agente, nunca el token del relay. |
| Un token de túnel de Cloudflare | `config.json` (`cloudflaredTunnel.token`) o el entorno. |
| Las claves de API de OpenAI, Cursor, <kbd>Nuevo en 0.9.17</kbd> DeepSeek y <kbd>Nuevo en 0.9.18</kbd> Claude API | La base de datos. Nunca se envían a los navegadores. Cada una llega solo a los workers de su propio proveedor; la clave de DeepSeek sale de la máquina solo hacia la URL base de DeepSeek, la clave de Claude API solo hacia `https://api.anthropic.com`. |
| La clave de un relay emparejado, o el token de un relay anterior a 0.9.27 | La base de datos. Nunca se envía a los navegadores ni a los agentes. Una clave solo abre allí las rutas de relay. Un token que el relay guardó y luego descartó puede seguir legible en las páginas libres de la base de datos hasta que SQLite las reutilice. |
| Tokens de enlaces compartidos, claves push | La base de datos. |
| Secretos de las pipelines | <kbd>Nuevo en 0.9.45</kbd> La base de datos, tal cual, sin cifrar. Se fijan en **Settings → Security → Secrets** (Ajustes → Seguridad → Secretos) y no se vuelven a mostrar; solo los pasos http los rellenan, y nunca salen del relay. Los agentes y los relays emparejados no pueden fijarlos, leerlos ni listarlos, pero un agente puede leer la base de datos. Ver [Pipelines](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#pipelines). |
| Los inicios de sesión de Claude, Grok y GitHub Copilot | Las carpetas propias de los proveedores en la máquina (`~/.claude`, `~/.grok`, el inicio de sesión de la Copilot CLI). OAR no guarda ninguno. Los chats de DeepSeek no usan ninguno. <kbd>Nuevo en 0.9.18</kbd> Los chats de Claude API comparten la carpeta de Claude, pero se ejecutan con la clave guardada, no con el inicio de sesión. |
| Un token de inicio de sesión de Claude en el entorno del relay (`CLAUDE_CODE_OAUTH_TOKEN`) | <kbd>Nuevo en 0.9.17</kbd> Se entrega solo a los workers de Claude y Claude Cloud, en todas las plataformas. Antes, otros workers también podían recibirlo. |
| Una clave o un token de Anthropic en el entorno del relay (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`) | <kbd>Nuevo en 0.9.17</kbd> No se entrega a ningún worker. Antes, todos los workers lo recibían, y un chat de Claude se ejecutaba con él en lugar de con el inicio de sesión de Claude. <kbd>Nuevo en 0.9.18</kbd> También se detiene un chat de Claude con la suscripción que arranca con una clave de API sacada de los propios ajustes de Claude Code; consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#environment). |

Los agentes se ejecutan con el mismo usuario que el relay. Los modos de archivo
que dicen «solo el propietario» no dejan fuera a un agente: puede leer
`config.json`, la base de datos y las carpetas de los proveedores. Nada en OAR
se los oculta. <kbd>Nuevo en 0.9.27</kbd> Las rutas de archivos de OAR nunca sirven los
secretos, la base de datos ni la configuración del relay, así que ni un enlace a
un archivo ni un relay emparejado pueden obtenerlos; la shell de un agente sí
puede. Consulta [Archivos que el relay nunca sirve](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#protected-files).
Los propios workers del relay y las herramientas
que usan los agentes para llegar al relay lo llaman con el token de agente de la
sesión. `relay_tool` nunca le da a un agente la clave ni el token de otro relay:
la llamada pasa por tu relay, que los añade. Aun así, un agente podría leerlos
de la base de datos. Una copia de seguridad de la base de datos contiene las claves y
los tokens de arriba, así que guárdala con la misma privacidad que la carpeta de
estado.

<kbd>Nuevo en 0.9.17</kbd> El agente de un chat de DeepSeek puede leer la clave de DeepSeek
de su entorno. El relay sustituye la clave por `[redacted]` en todo lo que
publica un worker de sesión antes de guardarlo o mostrarlo, lo que la mantiene
fuera de la transcripción, pero eso no detiene a un agente que quiera la clave.
Consulta [Dónde se guarda
la clave](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#key-storage).

<kbd>Nuevo en 0.9.18</kbd> Lo mismo vale para la clave de Claude API en un chat de Claude
API. Ese chat comparte la carpeta de Claude donde vive tu inicio de sesión de
Claude, así que el relay impone la clave guardada sobre cualquier credencial de
sus ajustes y detiene un turn cuyo Claude Code informe de otra fuente para su
clave. Claude Code envía su primera solicitud al modelo un momento después de
ese informe, así que puede que una solicitud al modelo ya haya salido con la
otra credencial antes de la detención: la comprobación limita una credencial
incorrecta a esa única solicitud al modelo, no la impide. Consulta
[Claude API → Seguridad](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#security).

<kbd>Nuevo en 0.9.18</kbd> En los chats de DeepSeek y Claude API, que se ejecutan con una
clave que tiene el relay, Claude Code arranca con todos los hooks y la línea de
estado desactivados, los tuyos y los de la carpeta del chat, para que no puedan
ejecutarse con la clave en su entorno. Los hooks de los ajustes gestionados se
siguen ejecutando. Los chats con tu inicio de sesión de Claude conservan los
suyos.

<kbd>Nuevo en 0.9.17</kbd> Un relay arrancado desde dentro de una sesión de Claude Code (la
shell de un agente, por ejemplo) ya no pasa a sus workers las variables de esa
sesión, entre ellas su id de sesión y su socket y token de mensajería. Consulta
[Un relay arrancado desde dentro de Claude Code](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#host-session).

Detalles: [Dónde se guardan los secretos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#secrets),
[Qué variables llegan a los workers de los agentes](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#workers).

<a id="relays"></a>

## Entre relays

<kbd>Nuevo en 0.9.27</kbd> Los relays emparejados inician sesión unos en otros con claves
propias, que solo abren las rutas por las que los relays se llaman entre sí,
nunca ajustes, archivos, emparejamiento ni la respuesta a una tarjeta. El
emparejamiento no entrega ningún token, y el origen de un prompt es el relay
cuya clave inició la sesión; un relay sin clave aparece como *claimed*
(no verificado) y no abre nada. Consulta [Relays emparejados](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#paired-relays). El nivel [**Agents may**](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#agents-may) (Los agentes pueden) y [**Accept prompts from other
relays' agents**](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#inbound) (Aceptar prompts de agentes de otros relays) limitan lo que hacen los agentes a través de la herramienta, no lo que hace directamente quien tenga un token. Los niveles son **Read only** (Solo lectura), **Read and prompt** (Leer y enviar prompts) y
**Full** (Acceso total); los emparejamientos nuevos empiezan en **Full**. Un relay emparejado está [bloqueado en una conversación hasta que lo mencionas](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#unlock).
Un prompt que ha cruzado dos relays no se pasa a un tercero, y tras 30 prompts
sin un mensaje tuyo (la [protección contra
bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard)), el siguiente te
pregunta en una tarjeta.

<kbd>Nuevo en 0.9.45</kbd> Las pipelines de un relay emparejado solo ejecutan aquí
pasos de script, o llaman a las pipelines de este relay, cuando marcas **run
pipeline scripts for it** (ejecutar scripts de pipelines para él) en su fila,
con **Full** en ambos sentidos (**Full** para él aquí, y su permiso para este
relay también **Full**); ver [Pipelines](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#pipelines).

Detalles: [Relays remotos y emparejamiento](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29).

<a id="sessions"></a>

## Entre agentes en un mismo relay

Las [sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#setup) están desactivadas de forma predeterminada. Cuando las activas, un agente debe
preguntarte antes de iniciar su primera sesión en una conversación, como máximo
4 de sus sesiones pueden estar trabajando a la vez, y una sesión que inició un
agente no puede iniciar sesiones por sí misma. En los modos *ask* y *plan* cada
acción de escritura pregunta antes.

Responde a las tarjetas de aprobación con sus botones. Las propias tarjetas de
aprobación de OAR no tienen cuadro de respuesta, y el relay rechaza el texto
escrito para ellas.

Detalles: [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#rules) y
[Tarjetas de aprobación](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals).

<a id="network"></a>

## Red

- **Quién puede conectarse.** `localhostOnly` es `true` de forma predeterminada
  y enlaza el relay a `127.0.0.1`. Cualquier otro valor enlaza todas las
  interfaces, y el relay no comprueba de dónde viene una solicitud. El acceso
  LAN es `http` sin cifrar, así que el token cruza tu red sin cifrar
  ([Quién puede conectarse](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#network)).
- **Túneles.** Más allá de tu red, usa HTTPS a través de un túnel o un proxy:
  [Túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29),
  [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29),
  [Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29).
- **Inicio de sesión.** <kbd>Nuevo en 0.9.11</kbd> Diez tokens incorrectos desde una misma
  dirección en un minuto bloquean esa dirección durante el resto del minuto
  (`429`), y el rechazo se registra. Las solicitudes de la propia máquina del
  relay que nada ha reenviado nunca se bloquean. El bloqueo frena los intentos de
  adivinar; la protección sigue siendo un token largo y aleatorio
  ([Protecciones](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections)). <kbd>Nuevo en 0.9.27</kbd> La
  cookie contiene una sesión del navegador, no el token, y necesita la clave de
  comprobación de la sesión; una escritura con ella desde otro sitio recibe `403`
  ([Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions)).
- **Un token en una dirección.** `?token=` solo funciona en la dirección de la
  página; la página inicia sesión con una cabecera y lo quita. Esa primera
  dirección todavía puede acabar en el historial del navegador y en los
  registros de un proxy o un túnel
  ([Formas de presentarlo](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#present)).
- **La conexión en vivo.** <kbd>Nuevo en 0.9.11</kbd> Solo acepta un navegador desde el
  propio origen del relay, así que una página de otro sitio no puede colarse en
  ella con tu cookie de inicio de sesión. Detrás de un proxy que reescribe la
  cabecera `Host`, lista el origen público en [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#allowedorigins).
- **Cabeceras reenviadas.** <kbd>Nuevo en 0.9.11</kbd> `X-Forwarded-For`,
  `X-Forwarded-Host`, `X-Forwarded-Proto` y `X-Real-IP` solo cuentan si vienen
  de un proxy en el que el relay confía mediante [`trustProxy`](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#trustproxy), de forma predeterminada uno en loopback. La dirección del cliente
  (bloqueo, límites de frecuencia, el registro de accesos de los enlaces
  compartidos) y el host y el esquema de los enlaces compartidos nuevos se leen a
  través de él, así que un cliente directo no puede elegirlos.
- **Reinicio y vaciado de la queue.** El reinicio, la cancelación de un
  reinicio y [**Empty queue**](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#empty) (Vaciar la cola) solo necesitan el token, desde cualquier dispositivo. Si los usuarios
  remotos no deben usarlos, recházalos en el proxy
  ([Endpoints que solo puede usar la máquina del relay](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#localhost-only)).
- **La protección de rutas del worker de sesión.** La ruta que usan los workers
  de tus agentes, y la ejecución de operaciones de imagen, solo responden a un
  interlocutor loopback cuya solicitud no lleve ninguna marca de túnel
  (`cf-ray`, o una de `tunnelMarkerHeaders`) ni `X-Forwarded-For`, `Forwarded`
  o `X-Real-IP`. Un reenviador que no añade ninguna de ellas, como un túnel SSH
  inverso, parece local; entonces solo el token protege la ruta
  ([protección de rutas](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#path-guard)).
- **El token del túnel de Cloudflare.** Se le pasa a `cloudflared` en la línea
  de comandos, así que otros usuarios de la máquina pueden verlo en la lista de
  procesos ([Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29)).
- **Limpieza del túnel SSH.** `autoReclaimPort` (activado de forma
  predeterminada) termina el proceso de tu inicio de sesión SSH que ocupa el
  puerto remoto; `reclaimStaleSshSessions` termina además tus sesiones SSH
  inactivas allí
  ([puerto remoto ocupado](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29#reclaim)).

<a id="page-policy"></a>

## Solo el propio origen de la página <kbd>Nuevo en 0.9.33</kbd>

- **Una política de página.** La página de la app, el lector de un enlace
  compartido y **Preview as shared** (Vista como compartida) envían una
  `Content-Security-Policy` que deja a la página cargar y conectarse solo a su
  propio origen: scripts, estilos, fuentes, imágenes, solicitudes, la conexión
  en vivo, el service worker y los formularios, además de imágenes `data:` y
  `blob:` para el uso propio de la página. No nombra ningún host, dirección ni
  puerto, y no lee ningún ajuste, así que funciona igual con una dirección IP,
  con un nombre de host de una sola palabra, detrás de HTTPS con un certificado
  autofirmado o bajo un prefijo de ruta. Los scripts en línea de la propia
  página siguen ejecutándose. Lo que bloquea es que se haga que la página cargue
  código de otro sitio o envíe datos allí.
- **Sin incrustación por otros sitios.** La misma política lleva
  `frame-ancestors 'self'`, junto a `X-Frame-Options: SAMEORIGIN` en cada
  respuesta, para que otro sitio no pueda poner la app debajo de un señuelo y
  lograr que se haga clic en ella.
- **Las imágenes de otros sitios son enlaces.** Una imagen, un vídeo o un sonido
  en la dirección de otro sitio, en la respuesta de un agente, no se carga,
  porque la dirección puede sacar datos; la respuesta muestra un enlace
  ([Imágenes, multimedia y fórmulas](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#media-in-replies)).
- **Bibliotecas con hashes de integridad.** marked, KaTeX y highlight.js vienen
  con OAR y se cargan desde el relay, cada una comprobada con su hash. Un proxy o
  túnel que reescribe JavaScript rompe el renderizado de Markdown
  ([Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29)).
- **La plantilla de la página.** El relay sirve su página solo por las rutas
  propias de la app, y la página toma su ruta base solo de una dirección del
  propio host del relay. Antes de 0.9.33, un enlace manipulado a un relay podía
  hacer que la página cargara sus scripts desde otro sitio. Una ruta con `:` no
  se sirve desde la carpeta de la página (en Windows puede nombrar un flujo de
  un archivo).

<a id="leaves"></a>

## Qué sale de tu máquina

OAR no tiene telemetría. El relay no envía datos de uso a OAR ni a nadie más. Se
pone en contacto con estos hosts, y solo por estos motivos:

- **oar.sh, solo si lo activas.** **Check for updates automatically** (Buscar
  actualizaciones automáticamente) en **Settings → General** (Ajustes →
  General) está desactivado de forma predeterminada. Cuando lo activas, el relay
  consulta `https://oar.sh/latest.json` de inmediato, en cada arranque y luego
  aproximadamente cada 12 horas. La solicitud es un simple `GET` con
  `Accept: application/json` y, una vez que hay respuesta, `If-None-Match`. No
  lleva versión, token, cuenta ni información de la máquina. El botón
  **Check for updates** (Buscar actualizaciones) y `oar
update` sin `--to` leen el mismo archivo. `OAR_NO_UPDATE_CHECK=1` en el entorno
  del relay lo detiene todo. Consulta
  [La comprobación de actualizaciones](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#check).
- **npm, cuando actualizas.** `npm install -g` habla con el registro de npm.
- **Cada proveedor, en cada turn.** Tus mensajes y todo lo que el agente lee
  para la tarea van al proveedor que hay detrás de la conversación: GitHub
  Copilot, OpenAI (o la URL base que fijes), Claude, Claude API, Cursor, Grok o
  DeepSeek (o la URL base que fijes). Se aplican sus condiciones, no las de OAR.
- **DeepSeek.** <kbd>Nuevo en 0.9.17</kbd> El relay envía la clave de DeepSeek a
  `https://api.deepseek.com`, o a la URL base fijada en **Advanced** (Avanzado)
  en **Settings → Providers → DeepSeek** (Ajustes → Proveedores → DeepSeek)
  (`https`, o `http` solo en la misma máquina), y a ningún otro host: para
  listar los modelos cuando guardas la clave o la URL base o actualizas la lista
  en **🤗 Select Models** (Seleccionar modelos), y para leer el saldo (ver más
  abajo). El Claude Code de un chat de DeepSeek envía sus turns a `/anthropic`
  bajo esa dirección, con el mismo contexto de sesión que cualquier chat de
  Claude Code. OAR desactiva el tráfico propio de Claude Code hacia Anthropic
  (actualizaciones, telemetría). Consulta
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session).
- **Claude API.** <kbd>Nuevo en 0.9.18</kbd> El relay envía la clave de Claude API a
  `https://api.anthropic.com` y a ningún otro host: para listar los modelos de
  la clave cuando la guardas, activas Claude API o actualizas la lista. El
  Claude Code de un chat de Claude API envía allí sus turns con la clave.
  Consulta [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#security).
- **Claude Cloud.** El agente se ejecuta en Anthropic, sobre un clon de tu
  repositorio. El relay envía el token de inicio de sesión de Claude a
  `https://api.anthropic.com` y a ningún otro host. Consulta
  [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29).
- **Consumo del plan, cuando abres Check Usage.** El relay lee tus cuentas con
  los inicios de sesión que encuentra en la máquina: GitHub (`api.github.com`,
  con `GH_TOKEN`, `GITHUB_TOKEN` o el inicio de sesión de `gh`), Grok
  (`cli-chat-proxy.grok.com`, con el inicio de sesión de la Grok CLI), Anthropic
  (con Claude Cloud activado), <kbd>Nuevo en 0.9.17</kbd> DeepSeek (el saldo, en la URL base
  de DeepSeek con la clave guardada, mientras DeepSeek está activado) y, solo si
  introdujiste un token de sesión del panel, `cursor.com`. Consulta
  [Check Usage (Ver consumo)](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29).
- **GitHub Actions.** Para la comprobación de suspensión, el relay ejecuta
  `gh run list` en los repositorios de tus carpetas de trabajo ([Suspensión del host](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29)).
- **Relays emparejados.** Lo que un agente envía a través de `relay_tool` va a
  la dirección de ese relay con su token ([Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29)).
- **Instaladores de proveedores, cuando confirmas.** **Install** (Instalar)
  para Claude o Grok ejecuta el script de instalación propio del proveedor
  (`claude.ai`, `x.ai`) como el usuario del relay ([Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29), [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29)).
  <kbd>Nuevo en 0.9.28</kbd> **Install** para GitHub Copilot ejecuta el script de
  instalación de GitHub desde `raw.githubusercontent.com` en Linux y macOS, y
  `npm install -g @github/copilot` en Windows; **Update** (Actualizar) ejecuta
  `copilot update` ([GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install)).
- **Notificaciones push.** Pasan por el servicio push del fabricante de tu
  navegador, y el texto es genérico salvo que elijas otra cosa
  ([Qué muestra una notificación](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#content)).

<kbd>Nuevo en 0.9.33</kbd> Las bibliotecas de Markdown, matemáticas y resaltado vienen con
OAR, y la página las carga desde el relay, así que abrir la app no contacta con
ningún otro host. Antes de 0.9.33, cada navegador que abría la app las cargaba
desde `cdn.jsdelivr.net` y `cdnjs.cloudflare.com`. Consulta [Imágenes, multimedia y fórmulas](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29).

<a id="logs"></a>

## Registros

El relay copia su consola en `logs/relay-console.log` en la carpeta de estado,
con una marca de tiempo por línea. Rota a los 5 MB y conserva tres archivos
anteriores. Antes de escribir una línea, el relay sustituye tu token del relay,
y cualquier valor tras `?token=` o `&token=`, por `[token]`. <kbd>Nuevo en 0.9.27</kbd>
También recorta, por su forma, cada credencial que ha emitido (tokens de agente,
sesiones del navegador, enlaces de inicio de sesión, claves de relay).
`OAR_NO_CONSOLE_LOG=1` desactiva el archivo. Un solo token incorrecto no se
registra; una dirección bloqueada sí, con una línea que empieza por `[auth]`.
Una vista previa se identifica con un hash corto, nunca con su token. Una
lectura compartida se registra con la dirección del espectador, o con
`not stored` cuando **Store viewer IP addresses** (Guardar las direcciones IP de
los espectadores) está desactivado.

Los registros de los workers (`worker-<session>.log`) contienen la salida de
cada worker de sesión y los escriben los workers, sin pasar por ese
enmascaramiento. Los archivos de las conversaciones eliminadas se quedan. Un
proxy inverso o un túnel delante del relay guarda sus propios registros, que
pueden contener direcciones con `?token=`, y el túnel de Cloudflare gestionado
muestra su token como `<redacted>`. Trata todos los registros como privados, y
léelos antes de publicarlos en cualquier sitio.

Detalles: [Registros](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs).

<a id="checklist"></a>

## Antes de exponer un relay

1. Mantén el token aleatorio, en tu gestor de contraseñas y fuera de las
   direcciones que compartes. Si se filtró, [genera uno nuevo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#rotate)
   y cierra la sesión de los navegadores que no reconozcas en
   **Settings → Security** (Ajustes → Seguridad). Tras actualizar a 0.9.27,
   cámbialo una vez si antes se ejecutaron agentes en el relay.
2. Llega al relay por HTTPS: un túnel o un proxy inverso. Deja `localhostOnly`
   activado cuando el proxy o el túnel se ejecute en la misma máquina.
3. Detrás de un proxy en otra máquina, fija `trustProxy` a ese proxy, y
   `allowedOrigins` si reescribe `Host`
   ([Un proxy en otra máquina](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#other-host)). Un reenviador que no añade ninguna
   cabecera necesita una cabecera marcadora en `tunnelMarkerHeaders`. Si los
   usuarios remotos no deben reiniciar el relay, haz que el proxy rechace esos
   endpoints.
4. Ejecuta el relay con un usuario cuyos permisos, archivos e inicios de sesión
   le darías a los agentes. Fija `workspaceRootAllowList` si las conversaciones
   solo deben empezar en ciertas carpetas, y recuerda que no confina una shell.
5. Comparte una conversación solo después de leerla con
   [**Preview as shared**](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#preview) (Vista como compartida), y oculta lo que no deba estar ahí. El filtrado de rutas
   en texto libre se hace lo mejor posible, sin garantías. Detén los enlaces que
   ya no necesites en **Settings → Sharing**.
6. Publica una [vista previa](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#keep-in-mind) solo de algo que puedas enseñar a cualquiera que tenga el enlace,
   y ciérrala cuando termines. Sobrevive a un reinicio del relay.
7. Deja las [sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29) desactivadas salvo que las necesites. Para los [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#limits), elige
   el nivel de **Agents may** a conciencia y desactiva **Accept prompts from
   other relays' agents** donde no lo necesites. Vuelve a emparejar los relays
   que sigan marcados como **Legacy token** (Token heredado) u **Old version**
   (Versión antigua) cuando ambos ejecuten 0.9.27.
8. Haz clic en los botones de las [tarjetas de aprobación](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals).
9. Si no quieres ningún contacto con oar.sh, fija `OAR_NO_UPDATE_CHECK=1`.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/remote-access/security/">oar.sh/es/docs/remote-access/security/</a>. Los cambios hechos aquí se sobrescriben.</sub>
