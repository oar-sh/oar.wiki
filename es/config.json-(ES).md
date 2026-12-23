<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/config.json) · [Deutsch](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/config.json-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/config.json-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`config.json` es el archivo de configuración propio del relay: su puerto, quién
puede llegar a él, los temporizadores que deciden cuándo un
turn se considera atascado, y los túneles y la [preview lane](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) opcionales. `oar setup` lo crea. Lo
editas a mano para todo lo que la configuración inicial no pregunta.

La mayor parte de lo que ajustas en la interfaz web no está en este archivo.
Consulta [Ajustes en la interfaz web y en el
entorno](#ui-and-env).

<a id="location"></a>

## Dónde está el archivo

| Instalación | Ruta |
|---|---|
| Instalación global en macOS, Linux y WSL | `~/.oar/config.json` |
| Instalación global en Windows | `%APPDATA%\oar\config.json` |
| Instalación global con `OAR_STATE_ROOT` definida | `config.json` en esa carpeta |
| Checkout de git | `server/config.json` en el checkout |

`OAR_STATE_ROOT` traslada toda la carpeta de estado de una instalación global
(configuración, datos y registros); consulta [Dónde guarda OAR sus archivos](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#files).

`COPILOT_WEB_RELAY_CONFIG` apunta el relay a un archivo concreto, esté donde
esté, pero solo cuando el relay se inicia sin el lanzador propio de `oar`, con
`node server/server.js`. `oar setup`, `oar start`, `oar restart` y el servicio
usan siempre el `config.json` propio de la instalación, diga lo que diga la
variable. Consulta [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29).

El relay mantiene el archivo legible solo para su propietario (modo `0600` en
macOS y Linux). <kbd>Nuevo en 0.9.27</kbd> No contiene ningún token: el relay solo guarda
el hash del token, en `relay-secrets.json`, en la carpeta de datos (consulta
[El token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#relay-token)). Una copia del archivo de una
versión anterior todavía contiene el token en texto plano: trata esa copia como
una contraseña.

<a id="writers"></a>

## Quién lo escribe

- **`oar setup`** escribe `localhostOnly` y `port`, y deja cada una de
  las demás claves tal como la encuentra. Un archivo que crea, o uno al que le
  faltan, recibe además `pollIntervalMs`, `processingTimeoutMs` (`600000`) y `conversationSessionMode`.
  Consulta [`oar setup`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#setup) y
  [el primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#setup).
- **El relay** escribe `cliBinaries` cuando instalas o actualizas la CLI de un
  proveedor desde **Settings** (Ajustes). Solo cambia esa clave. Si no puede
  leer el archivo como JSON, se niega a escribir y conserva la asociación solo
  para el proceso en marcha.
- **El relay** crea el archivo cuando no existe ninguno al arrancar, con el
  puerto `3333`, `localhostOnly: true`, `pollIntervalMs` y
  `conversationSessionMode`. <kbd>Nuevo en 0.9.28</kbd> Ya no elimina una clave `features`
  que haya quedado de versiones anteriores (consulta
  [Claves obsoletas, ignoradas e internas](#legacy)).
- **Tú**, en cualquier editor de texto.

<a id="editing"></a>

## Editarlo a mano

El archivo es un único objeto JSON. Las claves que omites toman su valor
predeterminado, y un bloque anidado como `previews` se lee entero. Edítalo y
luego reinicia el relay: **el relay lee el archivo una sola vez, al arrancar.**
Nada de lo que tiene un relay en marcha cambia cuando guardas el archivo.
Reinicia con `oar restart` (instalaciones globales), o con
**🌄 Restart web relay** (Reiniciar el relay web) en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart) de una conversación.

- **Una clave desconocida** se ignora y se conserva. La configuración inicial y
  las escrituras propias del relay la dejan en su sitio.
- **Un JSON no válido** no detiene el relay. Registra `Failed to read
  config.json, using defaults.` y funciona con los valores predeterminados:
  puerto 3333 y solo esta máquina. <kbd>Nuevo en 0.9.27</kbd> El token no se ve afectado:
  no está en este archivo. Un segundo lector, el que elige la carpeta de
  datos, recurre a la carpeta predeterminada. El relay no toca el archivo roto.
- **Un valor incorrecto** se trata clave por clave. Los valores predeterminados
  de abajo son los que usa el relay cuando falta un temporizador o un límite o
  no se puede usar. Los túneles y la preview lane se quedan desactivados y
  registran el motivo; el relay en sí sigue funcionando.
- **La línea de comandos gana al archivo** durante una ejecución: `--port <number>`
  en `node server/server.js` anula `port` y nunca se guarda en el archivo. Un
  `--port` que no sea un número del 1 al 65535 se ignora con una advertencia.
  <kbd>Nuevo en 0.9.27</kbd> Un `--token <value>` solo se lee en el primer arranque de
  todos, cuando todavía no hay ningún token guardado, y se convierte en el token
  del relay; después se ignora con una advertencia.

> [!WARNING]
> **No ejecutes oar setup sobre un archivo que no sea JSON válido**
>
> `oar setup` trata un archivo que no puede analizar como si no existiera.
> Entonces escribe encima un `config.json` nuevo, y se pierden
> todas las demás claves del archivo antiguo. Arregla primero el JSON. Guarda una
> copia de cualquier archivo que edites a mano.

<a id="network"></a>

## Red y acceso

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `authToken` | cadena | ninguno | <kbd>Nuevo en 0.9.27</kbd> Ya no existe. Si al arrancar se encuentra uno aquí, de una versión anterior o vuelto a poner a mano, se pasa como hash a `relay-secrets.json` y se saca del archivo; uno vuelto a poner a mano se notifica como *The relay token was changed outside OAR*. Consulta [El token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#relay-token). |
| `port` | número | `3333` | El puerto HTTP y WebSocket, un número entero del 1 al 65535. |
| `localhostOnly` | booleano | `true` | `true` vincula el relay a `127.0.0.1`, de modo que solo esta máquina llega a él. Cualquier otro valor, incluidos `false`, `null`, `1` y `"yes"`, lo vincula a todas las interfaces (`0.0.0.0`), de modo que tu LAN puede llegar a él. Solo `true` y el texto `"true"` (en mayúsculas o minúsculas) cuentan como activado; el valor predeterminado solo se aplica cuando falta la clave. No afecta a los túneles de abajo. |
| `remotePath` | cadena | `""` | Un prefijo de ruta, cuando un [proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29) sirve el relay bajo una subruta, por ejemplo `/oar`. Se añade una barra inicial y se quitan las barras finales. El relay quita el prefijo de las peticiones entrantes y lo pone en la ruta de la cookie de inicio de sesión, en la ruta del socket y en las direcciones de los archivos y de los [enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29). |
| `trustProxy` | valor de `trust proxy` de Express | `"loopback"` | Qué proxies pueden fijar las cabeceras `X-Forwarded-*` a las que el relay hace caso. La dirección del cliente (límites de frecuencia, el [bloqueo de inicio de sesión](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections), el [registro de accesos de los enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#access-log)) y el host y el esquema de los enlaces compartidos nuevos se leen a través de él, de modo que un cliente directo no puede falsificarlos. <kbd>Nuevo en 0.9.27</kbd> Lo mismo vale para si la cookie de inicio de sesión se marca como `Secure`: detrás de un proxy que termina HTTPS, solo cuando aquí se confía en el proxy y este envía `X-Forwarded-Proto: https`. El valor predeterminado sirve para un proxy o un túnel en la misma máquina. Usa un número de saltos (`1`), una dirección o subred (`"10.0.0.0/8"`), o una lista de ellos cuando un proxy de otro host reenvía al relay ([Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#trustproxy)). |
| `allowedOrigins` | array de cadenas | `[]` | <kbd>Nuevo en 0.9.11</kbd> Orígenes de navegador adicionales (esquema, host y un puerto distinto del predeterminado, como `"https://relay.example.com"`) que la conexión Socket.IO en vivo acepta además del propio del relay, y <kbd>Nuevo en 0.9.27</kbd> que pueden escribir con la cookie de inicio de sesión. Hace falta para un proxy que reescribe la cabecera `Host`. Consulta [Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#allowedorigins). |
| `publicHostnames` | array de cadenas | `[]` | Nombres de host que llegan al propio relay. La preview lane rechaza un `previews.publicBaseUrl` en uno de ellos (y también `localhost` y `127.0.0.1`), para que una app en vista previa nunca comparta una cookie de inicio de sesión con el relay. |
| `tunnelMarkerHeaders` | array de cadenas | `[]` | Nombres de cabecera adicionales que el borde de un [túnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29) añade al tráfico. Una petición que lleva `cf-ray` o una de estas cabeceras no puede llegar a las rutas de los workers de sesión (los sockets que usan los workers de tus propios agentes, que solo se ejecutan en esta máquina). `cf-ray` está siempre en la lista. También sirve una cadena separada por comas. Los nombres de la variable de entorno `COPILOT_TUNNEL_MARKER_HEADERS` (separados por comas) se suman a estos; una lista vacía aquí no los desactiva. |
| `pushVapidSubject` | cadena | `mailto:copilot-remote@example.com` | La dirección de contacto que el relay envía a los servicios push con las peticiones de Web Push ([notificaciones](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29)). Ponle una dirección `mailto:` tuya. |
| `sharedPresenceMaxPerConversation` | número | `200` | Máximo de espectadores en vivo que se cuentan para el enlace de una [conversación compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#watchers). Como mínimo 1. Cuando se alcanza, se descarta al espectador que lleva más tiempo inactivo para hacer sitio. |
| `sharedPresenceMaxGlobal` | número | `5000` | Máximo de espectadores en vivo de enlaces compartidos que se cuentan en total, con la misma regla. Nunca menor que el límite por conversación. |

Para la primera conexión, el token y el acceso por LAN, consulta
[el primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29).

<a id="turns"></a>

## Turns y temporizadores

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `processingTimeoutMs` | número, ms | `600000` | Cuánto tiempo puede pasar un turn sin señales de vida de su worker antes de que el relay lo devuelva a la queue. No es un límite de la duración de un turn. Un valor de 0 o menor usa el predeterminado. Consulta [Cuando un turn se atasca](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck). |
| `maxRequeueRetries` | número | `5` | Cuántas veces se puede intentar un mensaje antes de que falle definitivamente. Como mínimo 1. Consulta [Volver a poner en cola](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#requeue). |
| `openaiImageGenerateTimeoutMs` | número, ms | `180000` | <kbd>Nuevo en 0.9.25</kbd> Cuánto espera un turn de [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-failures) a que OpenAI cree una imagen nueva, incluido su flujo de vistas previas, antes de intentarlo otra vez y luego rendirse. Por encima de `300000`, el cliente HTTP de Node puede terminar antes una solicitud: espera como máximo 5 minutos las cabeceras de la respuesta. Un valor de 0 o menos usa el predeterminado. Se lee al arrancar el relay. |
| `openaiImageEditTimeoutMs` | número, ms | `300000` | <kbd>Nuevo en 0.9.25</kbd> Lo mismo para una edición: un turn con imágenes adjuntas o generadas. |
| `contextIndicatorMode` | `"default"` o `"bar"` | `"default"` | Cómo muestra el área de redacción lo lleno que está el [contexto](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#indicator), con una línea a lo largo de su borde superior. `default` es una línea de ancho completo cuyo color pasa de verde a rojo a medida que se llena el contexto. `bar` es la misma línea creciendo desde la izquierda hasta la proporción de contexto usada. Cualquier otro valor, en mayúsculas o minúsculas, equivale a `default`. |

La duración máxima del turn, el tiempo límite de las tareas en segundo plano y
las vigilancias de inactividad no están aquí: consulta [Cuando un turn se atasca](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).

<a id="restart"></a>

## Reinicios y apagado

Ninguna clave de aquí determina el reinicio propio del relay ([**🌄 Restart web
relay**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart), `oar restart`); consulta
[Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29).

Antes de 0.9.28, `restartShutdownTimeoutMs`, `restartGracefulTimeoutMs`,
`restartSpawnTimeoutMs`, `restartRebindTimeoutMs`, `restartReadyCooldownMs`,
`restartMaxAttempts` y `restartRetryBackoffMs` ajustaban el reinicio de la CLI
de Copilot de una sesión, que solo usaba el motor de extensión, ya eliminado.
Ahora se ignoran, sin ningún aviso; puedes borrarlas.

<a id="memory"></a>

## Memoria <kbd>Nuevo en 0.9.19</kbd>

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `heapLimitMb` | número, MB | 60 % de la RAM, de 2.048 a 8.192 | El límite de heap del relay, un número entero de al menos 512. Lo leen todas las formas de iniciar el relay: `oar start`, el servicio de systemd y el inicio automático de Windows. Se aplica desde el siguiente inicio. Un valor que no sea un número entero de al menos 512 se ignora con una línea en el registro; uno por encima de la RAM de la máquina, o del límite de memoria de un contenedor, se reduce a ese valor. Gana un `--max-old-space-size` en `NODE_OPTIONS`, o en la línea de comandos de `node` que inicia `server.js`. Consulta [El relay se quedó sin memoria](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#out-of-memory). |

<a id="workspace"></a>

## Workspace y datos

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `workspaceRootAllowList` | array de cadenas | sin definir | Carpetas absolutas en las que [pueden iniciarse las conversaciones](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#folder), junto con todo lo que contienen. Sin definir o vacía permite cualquier carpeta existente. Una entrada que no es una carpeta existente se registra y se omite. La variable de entorno `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` gana cuando está definida. Consulta [Limitar dónde pueden iniciarse los chats](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#allow-list). |
| `pipelineRoot` | string | sin definir | <kbd>Nuevo en 0.9.45</kbd> La [carpeta de pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#folder): la ruta absoluta de una carpeta existente (como `/home/dev/pipelines`; en Windows con letra de unidad o recurso compartido de red) dentro de la cual deben estar los pasos de script de las pipelines, las carpetas de trabajo de los ejecutores con marcadores y los archivos espejo, en lugar de la raíz del workspace. Sin definir: la raíz del workspace. **Settings → Security → Pipeline folder** (Ajustes → Seguridad → Carpeta de pipelines) la escribe y la aplica al instante; editada a mano, se lee en el siguiente arranque. La variable de entorno `COPILOT_PIPELINE_ROOT` gana cuando está definida. |
| `dataDir` | cadena | `data/` junto al servidor | Dónde están la base de datos y el archivo de bloqueo del relay, y <kbd>Nuevo en 0.9.17</kbd> `deepseek-claude`, el estado de Claude Code de los chats de [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session). Una ruta relativa cuenta desde la carpeta que contiene `config.json`. Los archivos subidos la siguen y van a `uploads/` dentro de ella; solo un relay con el `data/` predeterminado junto al servidor, sin `COPILOT_WEB_RELAY_DATA_DIR`, los guarda en `uploads/` junto al servidor. `COPILOT_WEB_RELAY_DATA_DIR` gana cuando está definida. `oar start`, `oar restart` y el servicio systemd de Linux la definen siempre (como `~/.oar/data`, `%APPDATA%\oar\data` o tu propio valor), así que para un relay iniciado así esta clave no tiene efecto. Es para un checkout iniciado directamente. El lanzador de inicio de Windows fija solo el archivo de configuración, no esta variable. |

<a id="db-backups"></a>

## Copias de seguridad de la base de datos <kbd>Nuevo en 0.9.20</kbd>

El relay hace una copia de seguridad de su base de datos en el primer inicio
de cada versión nueva, antes de las migraciones; consulta
[Copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup). Las claves
están en un objeto, `dbBackups`:

```json
{
  "dbBackups": { "enabled": true, "keep": 2 }
}
```

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `dbBackups.enabled` | booleano | `true` | `false` detiene la copia al iniciar una versión nueva. `oar backup` sigue funcionando. Cualquier valor que no sea `true` ni `false` se usa como `true`, con una línea en el registro. |
| `dbBackups.keep` | número | `2` | Cuántas de las copias propias del relay se conservan, un número entero de al menos 1. Otro valor usa 2, con una línea en el registro. Solo se eliminan archivos que escribió el propio relay. |
| `dbBackups.dir` | cadena | `backups/` en la carpeta de estado; `server/backups/` en un checkout de git | Otra carpeta de copias de seguridad, como ruta absoluta. Una ruta relativa se rechaza: no se escribe ninguna copia, y el registro, **ℹ️ About OAR** (Acerca de OAR) y `oar doctor` dicen por qué. En la propia carpeta de datos nunca se escribe. `oar uninstall --purge` no elimina una carpeta fuera de la carpeta de estado. |

<a id="providers"></a>

## CLI de los proveedores

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `cliBinaries` | objeto | lo escribe el relay | Rutas a las CLI de los proveedores, por proveedor: `claude` y `grok`. El relay lo escribe cuando una instalación desde **Settings** resuelve una ruta, y lo usa en el siguiente arranque para volver a encontrar el mismo programa. Puedes fijar una ruta a mano. Una entrada que no es un archivo ejecutable se registra y se ignora. Otros nombres, incluido `copilot`, no se usan. |
| `sdkPath` | cadena | detectado | Ruta al `index.js` del SDK de Copilot. La búsqueda de una CLI de Copilot instalada solo se omite cuando `sdkPath` y `cliPath` están definidos los dos. Por sí solo, también elige la versión cuyo SDK reciben los workers de Copilot. Un `COPILOT_SDK_PATH` en el entorno del relay gana a ambos para los workers. |
| `cliPath` | cadena | detectado | Ruta a la entrada de la runtime de la CLI de Copilot (`app.js`). Se usa con `sdkPath`, para el uso que hace el propio relay de la runtime. Los workers no la toman: inician el `app.js` que hay junto a su carpeta del SDK. |
| `sdkVersion` | cadena | la más reciente encontrada | Una versión exacta como `1.0.63`. La búsqueda de una CLI de Copilot instalada acepta entonces solo esa versión. Se ignora cuando `sdkPath` y `cliPath` están definidos los dos. |

Esto importa allí donde el relay habla él mismo con la CLI de Copilot instalada,
por ejemplo para [importar sesiones de Copilot existentes](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#import) y para listar modelos. La
búsqueda mira en la caché de paquetes de la CLI de Copilot (`COPILOT_PKG_DIR`
añade una carpeta en la que buscar primero). Consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29).

<a id="previews"></a>

## Vistas previas

El bloque `previews` activa la [preview lane](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#config): un segundo listener con su propio
puerto y nombre de host que publica servidores de desarrollo y carpetas locales.
La configuración, los nombres de host y el proxy frontal están en la
[página de la herramienta preview](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#setup).

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `previews.enabled` | booleano | `false` | Activa la lane. Solo cuenta `true`. |
| `previews.port` | número | `port` del relay + 1 | El puerto del listener de vistas previas. Como mínimo 1024, y no el puerto del relay; `0` elige un puerto libre en cada arranque. |
| `previews.bindHost` | cadena | `127.0.0.1` | La dirección a la que se vincula el listener. Una dirección que no sea de loopback necesita `previews.allowPublicBind`. |
| `previews.allowPublicBind` | booleano | `false` | Permite un `previews.bindHost` que no sea de loopback. Entonces cada vista previa es accesible desde la red sin el proxy frontal. |
| `previews.publicBaseUrl` | cadena | ninguno | La dirección pública `http(s)` de la lane. Obligatoria cuando las vistas previas están activadas. Su nombre de host debe ser distinto del del relay (consulta `publicHostnames`). Se quita la barra final. |
| `previews.allowedTargetHosts` | array de cadenas | `[]` | Hosts, además de esta máquina, a los que puede apuntar una vista previa de puerto, como la dirección de un contenedor o de una VM. |
| `previews.maxLive` | número | `8` | Máximo de vistas previas a la vez para todo el relay. Un valor que no sea un número entero de 0 o más usa 8. <kbd>Nuevo en 0.9.32</kbd> `0` significa que no hay vistas previas nuevas; antes significaba 8. Solo es el valor inicial de **Maximum live previews** (Máximo de vistas previas en vivo) en **Settings → Previews** (Ajustes → Vistas previas): en cuanto guardas ese control deslizante, manda el control. |

Si una de estas reglas no se cumple con las vistas previas activadas, el relay
registra `PREVIEW LANE disabled` con el motivo, deja la lane desactivada y sigue
funcionando.

Estas variables de entorno anulan las claves correspondientes:
`COPILOT_PREVIEWS_ENABLED` (`1`, `true`, `0`, `false`), `COPILOT_PREVIEWS_PORT`,
`COPILOT_PREVIEWS_BIND_HOST`, `COPILOT_PREVIEWS_PUBLIC_BASE_URL` y
`COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` (separados por comas).

<a id="tunnels"></a>

## Túneles

Dos túneles pueden llegar al relay desde fuera de tu red. Son independientes y
pueden funcionar a la vez. Los dos están desactivados de forma predeterminada, y
un túnel gestionado al que le falta un valor obligatorio se queda desactivado y
registra por qué.

<a id="ssh-tunnel"></a>

### sshTunnel

Un túnel SSH inverso hacia un servidor tuyo. Consulta [Túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29).

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `sshTunnel.mode` | `"disabled"` o `"managed"` | `"disabled"` | `managed` hace que el relay ejecute y reinicie el túnel. |
| `sshTunnel.required` | booleano | `false` | Mientras el túnel gestionado no está conectado, incluso antes de su primera conexión y cuando falta un valor obligatorio, el relay deja de tomar mensajes de la queue. |
| `sshTunnel.user` | cadena | ninguno | El usuario SSH en el servidor. Obligatorio en modo gestionado. |
| `sshTunnel.host` | cadena | ninguno | El nombre de host o la dirección del servidor. Obligatorio en modo gestionado. |
| `sshTunnel.remotePort` | número | ninguno | El puerto que se abre en el servidor (del 1 al 65535). Obligatorio en modo gestionado. |
| `sshTunnel.remoteBind` | `"loopback"` o `"public"` | `"loopback"` | Si el puerto remoto se abre solo en el propio servidor o en todas sus interfaces. Independiente de `localhostOnly`. |
| `sshTunnel.command` | cadena | `ssh` | El programa SSH. Usa un nombre que esté en el `PATH` o una ruta absoluta: una ruta relativa cuenta desde la carpeta del programa del relay. |
| `sshTunnel.identityFile` | cadena | ninguno | La clave privada que se usa; `~` se expande. Sin ella, SSH usa su agente o sus claves predeterminadas. |
| `sshTunnel.autoReclaimPort` | booleano | `true` | Cuando el puerto remoto ya está ocupado, ejecuta una limpieza en el servidor y lo vuelve a intentar. Solo `false` lo desactiva. |
| `sshTunnel.reclaimStaleSshSessions` | booleano | `false` | Como parte de esa limpieza, termina también tus propias sesiones SSH en el servidor que no ejecutan nada. |
| `sshTunnel.remoteCleanupCommand` | cadena | integrado | Tu propio comando de limpieza para ejecutar en el servidor en lugar del integrado. |

<a id="cloudflared-tunnel"></a>

### cloudflaredTunnel

Ejecuta `cloudflared` de Cloudflare, que instalas tú; OAR no incluye ninguno. Consulta [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29).

| Clave | Tipo | Predeterminado | Qué hace |
|---|---|---|---|
| `cloudflaredTunnel.mode` | `"disabled"` o `"managed"` | `"disabled"` | `managed` hace que el relay ejecute `cloudflared`. `COPILOT_CLOUDFLARED_MODE` lo anula. |
| `cloudflaredTunnel.required` | booleano | `false` | Mientras el túnel gestionado no está conectado, incluso cuando falta un valor obligatorio, el relay deja de tomar mensajes de la queue. |
| `cloudflaredTunnel.token` | cadena | ninguno | El token de tu propio túnel de Cloudflare. Obligatorio en modo gestionado. `COPILOT_CLOUDFLARED_TOKEN` lo anula. |
| `cloudflaredTunnel.binary` | cadena | `cloudflared` | El programa, como ruta absoluta o como nombre que se busca en el `PATH`. `COPILOT_CLOUDFLARED_BINARY` lo anula. |
| `cloudflaredTunnel.extraArgs` | array de cadenas | `[]` | Argumentos que se añaden después de `cloudflared tunnel run --token <token>`. |

<a id="ui-and-env"></a>

## Ajustes en la interfaz web y en el entorno

**Los ajustes de la interfaz web no están en este archivo.** Los interruptores y
las claves de los proveedores, las listas de modelos y la [duración máxima del
turn y el tiempo límite de las tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) se guardan en la base de datos
del relay, en la carpeta de datos. El archivo contiene lo que el relay necesita
antes de abrir la base de datos (la carpeta de datos, el puerto, el token) y
datos sobre la máquina (rutas de CLI, túneles). Lo único que la interfaz escribe
en el archivo es `cliBinaries`. <kbd>Nuevo en 0.9.17</kbd> DeepSeek tampoco tiene ninguna
clave aquí: su clave de API, su URL base y su presupuesto se guardan desde
**Settings → Providers → DeepSeek** (Ajustes → Proveedores → DeepSeek) en la
base de datos.

**Variables de entorno.** La lista completa está en
[Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29). Cuando existe una
variable para una clave, la variable gana al archivo: `COPILOT_WEB_RELAY_DATA_DIR`
(`dataDir`), `COPILOT_WORKSPACE_ROOT_ALLOW_LIST`, `COPILOT_CLOUDFLARED_*` y
`COPILOT_PREVIEWS_*` (enumeradas en sus secciones). `COPILOT_TUNNEL_MARKER_HEADERS`
es la excepción: sus nombres se suman a `tunnelMarkerHeaders`. La opción
`--port` gana a ambos durante una ejecución.
`COPILOT_WEB_RELAY_CONFIG` se explica en [Dónde está el archivo](#location).

<a id="example"></a>

## Un ejemplo

Todos los valores son inventados. Borra los bloques que no uses.

```json
{
  "port": 3333,
  "localhostOnly": false,
  "remotePath": "",
  "trustProxy": "loopback",
  "allowedOrigins": [],
  "publicHostnames": ["relay.example.com"],
  "tunnelMarkerHeaders": ["x-edge-request-id"],
  "processingTimeoutMs": 600000,
  "maxRequeueRetries": 5,
  "contextIndicatorMode": "bar",
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"],
  "dataDir": "data",
  "cliBinaries": {
    "claude": "/home/dev/.local/bin/claude",
    "grok": "/home/dev/.grok/bin/grok"
  },
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "allowPublicBind": false,
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  },
  "sshTunnel": {
    "mode": "managed",
    "required": false,
    "user": "ubuntu",
    "host": "vps.example.com",
    "remotePort": 4444,
    "remoteBind": "loopback",
    "identityFile": "~/.ssh/id_ed25519"
  },
  "cloudflaredTunnel": {
    "mode": "disabled",
    "token": "",
    "binary": "cloudflared",
    "extraArgs": []
  }
}
```

<a id="legacy"></a>

## Claves obsoletas, ignoradas e internas

Si encuentras una de estas en un archivo, puedes dejarla o borrarla:

| Clave | Qué es |
|---|---|
| `features` | Se ignora desde 0.9.28: los interruptores que contenía están siempre activados, y un relay cuya clave todavía dice desactivado lo indica una vez en su registro al arrancar. Las versiones anteriores la copiaban en la base de datos y la eliminaban del archivo. Consulta [Features](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#features). |
| `sshTunnel.enabled`, `cloudflaredTunnel.enabled` | Forma antigua de `mode`. `true` significa `managed`, y solo se lee cuando `mode` no es `disabled` ni `managed`. |
| `pollIntervalMs` | Se escribe en los archivos nuevos, pero el relay no la lee. No tiene efecto. |
| `conversationSessionMode` | `isolated` o `shared`. Se escribe en los archivos nuevos. El relay guarda el valor en el registro de cada sesión y lo indica en su estado, pero nada en OAR se comporta de forma distinta con uno u otro valor. Para ti no tiene efecto. |
| `cliPort`, `model` | Se ignoran desde 0.9.28, sin ningún aviso. Las leía un modo independiente que se iniciaba a mano, ya eliminado. Un `cliPort` ya no mantiene la preview lane fuera de su puerto. |
| `restartShutdownTimeoutMs`, `restartGracefulTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`, `restartReadyCooldownMs`, `restartMaxAttempts`, `restartRetryBackoffMs` | Se ignoran desde 0.9.28, sin ningún aviso; consulta [Reinicios y apagado](#restart). |
| `host` | Solo la leen los workers de sesión, para construir la dirección que usan; el listener del propio relay la ignora (consulta `localhostOnly`). Omítela. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/config-json/">oar.sh/es/docs/reference/config-json/</a>. Los cambios hechos aquí se sobrescriben.</sub>
