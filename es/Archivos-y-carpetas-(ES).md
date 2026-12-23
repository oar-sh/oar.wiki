<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Files-and-folders) · [Deutsch](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E4%B8%8E%E6%96%87%E4%BB%B6%E5%A4%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR guarda todo lo que le pertenece en una sola carpeta, la carpeta de estado:
el archivo de configuración, la base de datos con tus conversaciones, los
registros y los [archivos subidos](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#attachments). Esta
página dice dónde está esa carpeta, qué contiene, qué partes puedes eliminar,
cuáles guardan secretos y qué elimina el relay por sí solo. Algunos datos no
están en la carpeta de estado: cada proveedor guarda sus propios datos de
sesión e inicios de sesión en sus propias carpetas.

<a id="state-folder"></a>

## La carpeta de estado

| Instalación | Carpeta de estado |
|---|---|
| Instalador o `npm install -g`, macOS, Linux y WSL | `~/.oar` |
| Instalador o `npm install -g`, Windows | `%APPDATA%\oar` |
| Instalación global con `OAR_STATE_ROOT` definida | la carpeta que indica |
| Checkout de git | dentro del checkout: `server/config.json`, `server/data/`, `server/uploads/`, `server/logs/`, <kbd>Nuevo en 0.9.20</kbd> `server/backups/` |

`npm install -g` y `oar update` reemplazan el paquete, pero nunca tocan la
carpeta de estado. `OAR_STATE_ROOT` tiene que estar definida en cada shell en
la que ejecutes `oar`; si no, el comando busca en la carpeta predeterminada;
consulta [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29). [`oar doctor`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#doctor)
muestra las rutas en uso: la carpeta de estado, el archivo de configuración, la
base de datos y su tamaño, y <kbd>Nuevo en 0.9.20</kbd> la carpeta de copias de seguridad con las copias que contiene. Las mismas rutas aparecen para cada instalación en
[Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#files).

Tres variables de entorno trasladan partes sueltas: `COPILOT_WEB_RELAY_CONFIG`
el archivo de configuración, `COPILOT_WEB_RELAY_DATA_DIR` la carpeta de datos
(base de datos, bloqueo y archivos subidos) y `COPILOT_WEB_RELAY_LOG_DIR` la
carpeta de registros. <kbd>Nuevo en 0.9.24</kbd> `OAR_SDK_DIR` traslada la
[carpeta de los SDK de agentes](#sdks). En `config.json`, la clave `dataDir` también traslada la
carpeta de datos; la variable de entorno tiene prioridad. Un `dataDir`
relativo se cuenta desde la carpeta de `config.json`.

<kbd>Nuevo en 0.9.14</kbd> Los archivos subidos también siguen a la carpeta de datos:
`<dataDir>/uploads`. Los archivos subidos que versiones anteriores dejaron en
`server/uploads`, o que una migración copió en `uploads/` de la carpeta de
estado, se siguen leyendo allí, en su sitio.

<kbd>Nuevo en 0.9.14</kbd> El relay de una instalación global usa la carpeta de datos de
la carpeta de estado, lo inicie quien lo inicie: `oar start`, el servicio de
Linux, los dos modos de inicio automático de Windows y, antes de 0.9.28, un
`gh copilot` normal con la extensión de OAR. Un `dataDir` en `config.json` que usó un relay de
inicio automático anterior se copia una vez y se deja como está.

> [!WARNING]
> **Antes de 0.9.14: inicio automático de Windows y gh copilot**
>
> Hasta la 0.9.13, las dos entradas de inicio automático de Windows, y el relay
> que iniciaba un `gh copilot` normal, solo fijaban el archivo de configuración
> (`gh copilot` ni siquiera eso). Un relay iniciado por ellos guardaba su base de
> datos, archivo de bloqueo, archivos subidos y registros en `server\data`,
> `server\uploads` y `server\logs` dentro de la carpeta del paquete instalado,
> que `npm install -g` y `oar update` reemplazan. La actualización a 0.9.14
> copia esos datos antes de que npm los elimine; consulta la
> [nota de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14).

En macOS y Linux, el relay deja la carpeta de datos legible solo para ti (modo
700), y el archivo de configuración y los archivos de la base de datos solo
para el propietario (modo 600).

<a id="migrate"></a>

### Trasladar una instalación antigua

Antes de que el proyecto cambiara de nombre, el estado estaba en la carpeta
`server/` de un checkout de git, y el archivo de configuración y los registros
del lanzador de un checkout en `~/.config/copilot-remote`
(`$XDG_CONFIG_HOME/copilot-remote` cuando está definida; Windows:
`%LOCALAPPDATA%\copilot-remote`). Una instalación global copia una vez el
archivo de configuración y los registros de esa carpeta en la carpeta de
estado, con su primer `oar setup` (antes de 0.9.28, también `oar copilot`). `oar start` no migra. Para
importar el estado de un checkout, que incluye su base de datos:

```bash
oar setup --migrate-from /home/dev/projects/old-oar
```

La carpeta es el propio checkout, no su carpeta `server/`. Qué ocurre:

- Copia la base de datos (con sus archivos `-wal` y `-shm`), el archivo de
  configuración, los almacenes de agentes de Cursor que estaban en `data/`
  (solo si había base de datos), la carpeta `uploads` y la carpeta `logs` si
  ocupa 50 MB o menos.
- Nunca cambia el origen. Elimina tú la carpeta antigua cuando estés
  conforme.
- Se niega mientras un relay siga ejecutándose desde el origen, y lo dice.
- Comprueba la copia antes de darla por buena: la base de datos debe pasar la
  comprobación de integridad de SQLite y contener el mismo número de
  conversaciones y mensajes. Si no, elimina lo que copió, <kbd>Nuevo en 0.9.14</kbd> ya no
  toda la carpeta de estado, y deja un mensaje.
- <kbd>Nuevo en 0.9.14</kbd> Nunca sobrescribe. Un `config.json` que ya esté en la carpeta
  de estado se conserva. La base de datos vacía que creó el relay de un
  instalador se mueve a `backups/` (detén antes el relay: `oar stop`); una base
  de datos con conversaciones hace que se niegue y diga qué hacer en su lugar.
  Mientras copia una base de datos mantiene el bloqueo del relay, así que
  entretanto ningún relay arranca sobre ella.
- Escribe un comprobante en `backups/MIGRATION.md` y un archivo marcador
  `.migrated` en la carpeta de estado.

> [!NOTE]
> **Después del instalador <kbd>Nuevo en 0.9.14</kbd>**
>
> El marcador solo se escribe tras una copia real, y una carpeta que indiques
> con `--migrate-from` siempre se migra, con una línea que dice qué se copió o
> por qué no se copió nada. Así que la opción también funciona después de que un
> instalador haya ejecutado `oar setup`. La misma carpeta una segunda vez solo
> dice que ya está migrada. Antes de 0.9.14, el primer `oar setup` u
> `oar copilot` escribía el marcador aunque no hubiera nada que importar, y un
> `--migrate-from` posterior no hacía nada sin decir una palabra.

<kbd>Nuevo en 0.9.14</kbd> Los archivos subidos migrados van a `data/uploads/`, donde el
relay los lee, y los almacenes de agentes de Cursor a `data/cursor-agents/`,
que el relay lee de forma predeterminada. Los archivos subidos que una
migración anterior dejó en `uploads/` de la carpeta de estado se fusionan en
`data/uploads/` en el siguiente arranque del relay; no se sobrescribe ni se
elimina nada. Las carpetas enlazadas simbólicamente en el checkout se copian
como carpetas reales.

<a id="contents"></a>

## Qué contiene

Las rutas son relativas a la carpeta de estado. «Se puede eliminar» significa
que el relay funciona después; no dice nada de lo que pierdes.

| Ruta | Qué contiene | ¿Se puede eliminar? |
|---|---|---|
| `config.json` | Puerto, acceso, temporizadores y túneles y vistas previas opcionales. <kbd>Nuevo en 0.9.27</kbd> Ningún token. Consulta [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) | Detén antes el relay. `oar setup` escribe uno nuevo. Los ajustes de túnel que contiene se pierden |
| `data/relay-secrets.json` | <kbd>Nuevo en 0.9.27</kbd> El hash del token del relay y la clave a partir de la cual el relay crea los tokens de agente. Legible solo para ti. Consulta [El token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#relay-token) | No. Sin él, el relay crea un token del relay y una clave de agente nuevos en su siguiente arranque; después, `oar setup --new-token` en una terminal te da un token que puedes ver. Un archivo que el relay no puede leer detiene su arranque (código de salida 78) |
| `data/oar.db`, o `data/copilot.db` | La base de datos: tus conversaciones y ajustes. <kbd>Nuevo en 0.9.20</kbd> La de una instalación nueva es `oar.db`; una instalación anterior a 0.9.20 conserva `copilot.db`. Consulta [La base de datos](#database) | No: es tu historial. Haz antes una copia de seguridad |
| `data/oar.db-wal`, `data/oar.db-shm` | El registro de escritura anticipada de la base de datos y su índice, presentes mientras el relay se ejecuta. Con `copilot.db` son `copilot.db-wal` y `copilot.db-shm` | Nunca por separado. Elimínalos solo junto con su base de datos |
| `data/db-backups.json` | <kbd>Nuevo en 0.9.20</kbd> La lista de las copias de seguridad que escribió el propio relay, y el resultado de la última. Consulta [Copias de seguridad](#backup) | Sí, pero entonces las copias que lista ya nunca rotan; se quedan |
| `data/copilot.db.older-<time>` | <kbd>Nuevo en 0.9.20</kbd> Un `copilot.db` que el relay apartó porque un `oar.db` a su lado era más reciente, o porque no contenía trabajo. Consulta [Dos archivos de base de datos](#two-databases) | Cuando estés seguro de que no lo necesitas |
| `data/uploads/<sha256>` | Un archivo por cada adjunto subido o pegado, con su hash SHA-256 como nombre, así que el mismo archivo se guarda una sola vez. Mientras se escribe un archivo subido existe un archivo `<sha256>.<pid>.<number>.tmp` | No a mano: la base de datos hace referencia a estos archivos, y una conversación que usó uno muestra un adjunto que falta. El relay elimina los que no se usan, consulta [Retención](#retention) |
| `data/relay-server.lock` | El bloqueo de un relay por carpeta, consulta [Un relay por carpeta de datos](#lock) | Solo cuando no hay ningún relay en ejecución |
| `data/tmp/` | <kbd>Nuevo en 0.9.46</kbd> Los archivos temporales de SQLite, en el propio disco de la base de datos en lugar de la carpeta temporal del sistema, para que una unidad TEMP llena o ausente no haga fallar las escrituras en la base de datos. Los archivos que dejó una ejecución anterior se eliminan al arrancar | Solo cuando no hay ningún relay en ejecución; el relay elimina por sí mismo lo que queda |
| `data/cursor-agents/` | <kbd>Nuevo en 0.9.14</kbd> Una carpeta por conversación de Cursor: el estado de su agente. Consulta [Fuera de la carpeta de estado](#outside) | No mientras uses Cursor: una conversación sin su almacén recibe un agente nuevo |
| `data/deepseek-claude/` | <kbd>Nuevo en 0.9.17</kbd> El estado de Claude Code de los chats de [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session): transcripciones y carpetas de sesión en `projects/`, lo que deja cada proceso de Claude Code (`sessions/`, `session-env/`, `shell-snapshots/`), los ajustes propios de Claude Code y `oar-cli-starts.json`, el registro que lleva el relay de cada arranque de Claude Code, que una eliminación usa para encontrar las instantáneas de shell correctas. Ningún inicio de sesión de Claude. Legible solo para ti (modo 700 en macOS y Linux). Eliminar una conversación de DeepSeek elimina su parte, consulta [Retención](#retention) | No mientras uses chats de DeepSeek: sus sesiones de Claude Code están aquí. El worker vuelve a crear la carpeta cuando arranca |
| `data/diagnostics/` | <kbd>Nuevo en 0.9.19</kbd> Instantáneas del heap (`*.heapsnapshot`) que el relay escribe cuando su heap se acerca al límite; consulta [El relay se quedó sin memoria](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#out-of-memory). Legibles solo para ti (modo 700 en macOS y Linux). Una instantánea contiene las claves de API y cualquier credencial que el relay tuviera en memoria | Sí. El relay nunca borra instantáneas: borra cada una cuando ya la hayas leído |
| `data/rescued-package-data/<time>/` | <kbd>Nuevo en 0.9.14</kbd> Los datos que una versión anterior a 0.9.14 guardaba dentro del paquete, copiados aquí por la actualización antes de que npm los eliminara. El relay los asume en su siguiente arranque. <kbd>Nuevo en 0.9.23</kbd> Ya nada escribe aquí, porque el paquete no tiene script de instalación; una copia que dejó aquí una actualización anterior o que dejaste tú se sigue asumiendo en el siguiente arranque. Consulta [Notas de actualización de 0.9.23](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-23) | Una vez que el relay los ha traído (`[data] Brought over the database …` en `relay-console.log`) |
| `backups/oar-<version>-<time>-<reason>.db` | <kbd>Nuevo en 0.9.20</kbd> Las [copias de seguridad de la base de datos](#backup) del relay, un archivo cada una | Sí. El relay elimina por sí solo las suyas que pasan de las dos últimas |
| `backups/<time>/` | <kbd>Nuevo en 0.9.14</kbd> Una base de datos que el relay reemplazó por otra más reciente que trajo; también la base de datos vacía que una migración apartó | Cuando estés seguro de que no la necesitas |
| `data/relay-previous.json` | El puerto con el que arrancó el relay en ejecución, guardado entre un `oar setup` que lo cambió y el reinicio que lo aplica. <kbd>Nuevo en 0.9.27</kbd> Ningún token: el primer arranque de 0.9.27 saca de él el token de una versión anterior. Se elimina solo | Sí |
| `logs/server.log`, `logs/server-err.log` | Lo que `oar start` imprimió al iniciar él mismo el relay, salida estándar y errores. Solo se escriben cuando `oar` inicia él mismo el relay; el servicio y un relay ejecutado en una terminal no los escriben | Sí. Nunca rotan y crecen |
| `logs/relay-console.log` | Una copia de la consola del relay con una marca de tiempo por línea, escrita por cada relay | Sí |
| `logs/relay-supervisor.log` | <kbd>Nuevo en 0.9.43</kbd> El registro propio del supervisor del relay: cada salida del relay con su código, su señal y su tiempo en marcha, un arranque que falló, y la salida del propio supervisor con su motivo | Sí |
| `logs/worker-<session>.log` | La salida de un worker de sesión, consulta [Registros](#logs) | Sí |
| `logs/worker-<session>.mcp.json` | La configuración de herramientas de una sesión. No contiene secretos | Sí. El relay escribe uno nuevo cuando arranca el worker de la sesión |
| `logs/ext-debug.log`, `logs/relay-banner-state.json` | Los escribía el motor de extensión de Copilot antes de 0.9.28. Ya nada los escribe; los archivos antiguos se quedan hasta que los borras | Sí |
| `sdks/<sdk>/<version>-<hash>/` | <kbd>Nuevo en 0.9.24</kbd> Un [SDK de agentes](#sdks) que descargó el relay, `claude`, `cursor` o, en Windows, `koffi`, con su marcador `oar-sdk.json` | No mientras se ejecute un relay. El relay elimina por sí solo las versiones antiguas; una carpeta eliminada a mano se vuelve a descargar cuando hace falta |
| `npm/` | El paquete de OAR, cuando el instalador lo puso aquí porque la carpeta global de npm requería root | No mientras uses esta instalación. Es el programa |
| `runtime/node/` | El Node.js propio de OAR, cuando la máquina no tenía uno lo bastante reciente | No mientras `oar` se ejecute con él |
| `logs/oar-uninstall.log` | <kbd>Nuevo en 0.9.15</kbd> El resultado de npm tras [`oar uninstall`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#uninstall), y cualquier carpeta oculta `.oar-*` que npm haya dejado. Con `--purge` va en cambio a la carpeta temporal del sistema | Sí |
| `oar-web-relay-launcher.cmd`, `oar-relay-task.xml` (Windows) | El lanzador que ejecuta la tarea de arranque y la definición de tarea que registra OAR. Consulta [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-boot) | No mientras el relay arranque al encender. `oar autostart off` elimina ambos |
| `*.bak`, `*.bak-2`, `<task>.task.xml.bak` (Windows) | <kbd>Nuevo en 0.9.15</kbd> Copias de entradas de inicio automático hechas a mano que `oar autostart --replace` reemplazó, y de las tareas que un cambio fallido restauró: un lanzador, una entrada de Inicio, el XML exportado de una tarea (`schtasks /create /xml` lo recupera). Las copias de entradas que generó OAR desaparecen una vez que un cambio ha funcionado | Sí, cuando ya no quieras recuperar la entrada |
| `backups/MIGRATION.md`, `.migrated` | El comprobante y el marcador de [una migración](#migrate) | El comprobante: sí. El marcador: déjalo; si no, la migración automática desde la carpeta de configuración anterior podría volver a ejecutarse |

Fuera de la carpeta de estado, el lanzador `oar` del instalador está en
`~/.local/bin/oar` (solo en los casos en que instala en `~/.oar/npm`), y el
servicio de Linux es `~/.config/systemd/user/oar.service`. <kbd>Nuevo en 0.9.20</kbd>
A su lado, `oar.service.d/*.conf` guarda ajustes propios tuyos para el
servicio, que OAR nunca escribe ni elimina, y `oar.service.bak` la copia de
una unidad hecha a mano que `--replace` reemplazó (consulta
[Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux-hand-made)). Cómo quitarlos se
describe en [Quitar OAR](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#remove).
<kbd>Nuevo en 0.9.15</kbd> [`oar uninstall`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#uninstall) quita el servicio y el paquete y
deja la carpeta de estado como está; `oar uninstall --purge` la elimina,
después de que escribas `delete`, incluidas las copias de seguridad de la base
de datos que hay en `backups/`.

Un checkout de git guarda los mismos archivos en `server/`. Las imágenes
generadas no están en la carpeta de estado, consulta [Fuera de la carpeta de
estado](#outside).

<a id="sdks"></a>

## La carpeta de los SDK de agentes <kbd>Nuevo en 0.9.24</kbd>

El relay descarga el Claude Agent SDK, el Cursor SDK y, en Windows, koffi cuando
un proveedor los necesita; consulta
[SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks). Viven en `sdks/`
dentro de la carpeta de estado, o en la carpeta que indique `OAR_SDK_DIR`. En
Windows esa carpeta debe ser local y tener como mucho 120 caracteres.

| Ruta | Qué es |
|---|---|
| `sdks/<sdk>/<version>-<hash>/` | Un SDK instalado: la versión que fija esta versión, y los primeros 8 dígitos hexadecimales de un hash sobre sus archivos fijados y la plataforma, así que una carpeta que comparten Windows y WSL nunca se reutiliza para el otro |
| `sdks/<sdk>/<version>-<hash>/oar-sdk.json` | El marcador, que se escribe el último: los archivos de la instalación con sus tamaños. Una carpeta sin él, o cuyos archivos no coinciden con él, no cuenta como instalada y se vuelve a instalar |
| `sdks/<sdk>/.leases/` | Un archivo pequeño por cada proceso que usa una carpeta, para que ninguna limpieza la elimine mientras una sesión se ejecuta en ella |
| `sdks/<sdk>/.store.lock` | Se retiene mientras un proceso instala o elimina, para que un relay y `oar sdk install` no trabajen a la vez en el mismo SDK |

El relay conserva la versión fijada, la otra más reciente, que es la versión
anterior, y cada carpeta que tenga reservada un proceso en ejecución. Las
carpetas más antiguas se eliminan en el siguiente arranque o instalación, y los
restos de una instalación que se cortó, en el siguiente arranque. <kbd>Nuevo en 0.9.42</kbd> Un
relay arrancado desde un checkout de git usa la misma carpeta; antes de 0.9.42
un checkout ejecutaba en su lugar sus devDependencies y dejaba la carpeta en
paz.

<a id="database"></a>

## La base de datos

La base de datos es un único archivo SQLite en la carpeta de datos. El relay
la crea en el primer arranque. <kbd>Nuevo en 0.9.20</kbd> Una base de datos creada por
0.9.20 o posterior es `oar.db` (con `oar.db-wal` y `oar.db-shm`). Una
instalación anterior a 0.9.20 sigue funcionando con `copilot.db`: no se
renombra nada, y `oar doctor` y
[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#about) (Acerca de OAR) muestran
con qué archivo funciona un relay. Una base de datos traída de otro sitio, por
ejemplo con `oar setup --migrate-from`, conserva su propio nombre. Las [notas
de actualización de 0.9.20](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-20) explican cómo
renombrarla a mano. La base de datos contiene lo que llamarías tus datos:

- las conversaciones y sus mensajes, con la [transcripción](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29), el índice de adjuntos
  y los [mensajes fijados](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#pins)
- la queue de mensajes, los mensajes en cola y en espera, y las preguntas que
  hizo un agente
- los ajustes del relay que cambias en la interfaz web (los interruptores de
  toda la app, los ajustes de proveedores, la retención elegida, las
  preferencias de actualización, las listas de modelos)
- las claves de API de OpenAI, Cursor, <kbd>Nuevo en 0.9.17</kbd> DeepSeek y <kbd>Nuevo en 0.9.41</kbd>
  xAI, si las introdujiste
- los relays emparejados y sus tokens, y las [suscripciones que vigilan sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) en
  este relay y en [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29)
- las suscripciones [web push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) de tus dispositivos y las claves push del relay
- los enlaces de [conversaciones compartidas](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29)
- los registros de [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) y de flujos de trabajo, la actividad y los pensamientos de cada conversación
- el índice de archivos subidos y qué mensajes los usan
- instantáneas de consumo para los medidores del plan de [Check Usage (Ver consumo)](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29), y <kbd>Nuevo en 0.9.17</kbd> lo
  que cuenta la [tarjeta de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#usage-card): los tokens y búsquedas de los
  turns de DeepSeek por modelo y por día, los últimos totales que informó cada
  sesión de DeepSeek, y las lecturas de saldo con las que se mide su barra
- los chats de imágenes: sus operaciones y los vínculos entre imágenes generadas,
  <kbd>Nuevo en 0.9.25</kbd> los valores predeterminados propios de cada chat de imágenes, y
  tus [ajustes predefinidos de imagen](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-presets), el
  [límite diario de imágenes](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap) y lo que cuestan
  los turns de imagen
- <kbd>Nuevo en 0.9.25</kbd> el índice de la [galería multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery):
  una fila por imagen, vídeo o archivo adjunto de un mensaje, y la lista de
  mensajes que faltan por indexar
- las tarjetas de [vista previa](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29)

Las migraciones se ejecutan solas cada vez que arranca el relay. Crean lo que
falta y añaden columnas, y volver a ejecutarlas no cambia nada. No las
ejecutas tú y no puedes saltártelas. <kbd>Nuevo en 0.9.20</kbd> Antes de las migraciones
de una versión nueva, el relay hace una copia de seguridad de la base de datos
(sección siguiente).

<a id="backup"></a>

### Copias de seguridad <kbd>Nuevo en 0.9.20</kbd>

En el primer arranque de cada versión nueva, y en un checkout de git de cada
commit nuevo, el relay copia la base de datos en la carpeta de copias de
seguridad antes de que se ejecuten las migraciones. Los reinicios normales no
hacen copia. Para hacer una tú mismo, también mientras el relay se ejecuta:

```bash
oar backup
oar backup --reason before-cleanup
```

| | |
|---|---|
| Carpeta | `backups/` en la carpeta de estado (`~/.oar/backups`, `%APPDATA%\oar\backups`; `server/backups/` en un checkout de git), o `dbBackups.dir` en [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29#db-backups) |
| Nombre | `oar-<version>-<time>-<reason>.db`, por ejemplo `oar-0.9.19-20261103-091500-pre-update.db`. La versión es la que se ejecutaba sobre los datos, la versión a la que volver. La hora está en UTC. El motivo es `pre-update` al arrancar una versión nueva, `pre-update-<commit>` en un checkout de git con el commit que se ejecutaba sobre los datos, `manual` para `oar backup`, o el texto de `--reason`, reducido a minúsculas, dígitos y guiones. [El primer arranque de 0.9.20](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-20) escribe `pre-update-from-unknown` |
| Forma | Un solo archivo comprobado, sin `-wal` ni `-shm`. En macOS y Linux, legible solo para ti |
| Se conservan | Las dos últimas propias del relay (`dbBackups.keep`). Solo elimina archivos que escribió él mismo, tal como figuran en `data/db-backups.json`. Las copias hechas a mano, `MIGRATION.md` y las carpetas `backups/<time>/` se quedan, y `oar doctor` las lista como no rotadas |

La copia se omite, con un aviso en el registro, en **ℹ️ About OAR**, en
`oar doctor` y en el registro de la actualización desde la app, cuando al
disco le quedaría después menos espacio libre que max(1 GiB, 5 % del disco), o
cuando la carpeta o una superior contiene un archivo cuyo nombre empieza por
`DO_NOT_TOUCH`. El arranque sigue sin ella. Un arranque que encuentra a
`oar backup` escribiendo una copia la espera, hasta 15 minutos, y después hace
la suya. Mientras tanto, `oar start` dice que el relay está haciendo una copia
de seguridad de su base de datos.

Una copia de seguridad contiene tus claves de API y tokens, consulta [Dónde
están los secretos](#secrets); mantenla tan privada como la carpeta de estado.
Ábrela solo en modo de solo lectura (`sqlite3 'file:<backup>?immutable=1'`).
Cómo volver a ponerla está en
[Restaurar una copia de seguridad de la base de datos](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#restore-backup).

<a id="two-databases"></a>

### Dos archivos de base de datos <kbd>Nuevo en 0.9.20</kbd>

Cuando `oar.db` y `copilot.db` están los dos en la carpeta de datos, por lo
general después de volver a una versión anterior, el arranque lee las dos. Un
`copilot.db` que no es más reciente, que está vacío o que solo contiene lo que
escribe un arranque de una versión anterior se aparta como
`copilot.db.older-<time>`, nunca se elimina, y el relay funciona con
`oar.db`. Cuando `copilot.db` tiene trabajo más reciente, o cada una tiene
trabajo más reciente en algún sitio, el arranque se detiene con el código de
salida 78 y no cambia nada. Un `oar.db-wal` o un `oar.db-shm` sin `oar.db`
también detiene el arranque. Qué hacer está en
[Solución de problemas](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#starting).

<a id="logs"></a>

## Registros

| Archivo | Lo escribe | Rotación |
|---|---|---|
| `relay-console.log` | el relay, siempre | A los 5 MB el archivo pasa a ser `relay-console.log.1`, los anteriores pasan a `.2` y `.3`, y el más antiguo se descarta. Las líneas muestran tu token del relay como `[token]`; <kbd>Nuevo en 0.9.27</kbd> los tokens de agente, las sesiones del navegador, los enlaces de inicio de sesión y las claves de relay se recortan por su forma. `OAR_NO_CONSOLE_LOG=1` desactiva el archivo |
| `server.log`, `server-err.log` | la shell de `oar start`, cuando inicia el relay en segundo plano | ninguna |
| `worker-<session>.log` | cada worker de sesión de Node (Copilot, OpenAI y OpenAI Image, Claude, Claude Cloud, Cursor, Grok, <kbd>Nuevo en 0.9.17</kbd> DeepSeek), que añade al final a través de los reinicios del worker | En cada inicio, un archivo de más de 10 MB pasa a ser `worker-<session>.log.1` y reemplaza al anterior. Los archivos de conversaciones eliminadas se quedan |

<kbd>Nuevo en 0.9.43</kbd> El supervisor del relay lleva `relay-supervisor.log` junto a
`relay-console.log`. Nombra cada salida del relay con su código, su señal y su
tiempo en marcha, un arranque que falló, y la salida del propio supervisor con
su motivo. Una tubería de consola rota ya no detiene el relay.

El worker de cada conversación escribe un `worker-<session>.log`. Antes de
0.9.28, una conversación de Copilot en el motor de extensión no tenía ninguno y
escribía en `ext-debug.log`. Un relay que se ejecuta como servicio de
systemd también escribe en el journal, consulta
[Arrancar el relay automáticamente](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux-logs).

Un checkout de git iniciado con `npm start` guarda sus registros en
`server/logs`. Uno iniciado con `oar start` los guarda en
`~/.config/copilot-remote/logs` (Windows: `%LOCALAPPDATA%\copilot-remote\logs`),
salvo que `COPILOT_WEB_RELAY_LOG_DIR` indique otra carpeta.

<a id="secrets"></a>

## Dónde están los secretos

| Secreto | Dónde se guarda |
|---|---|
| El token del relay | <kbd>Nuevo en 0.9.27</kbd> Solo su hash SHA-256, en `data/relay-secrets.json`, legible solo para ti, y una copia del hash en la base de datos, para detectar un cambio hecho fuera de OAR. Guarda el token en tu gestor de contraseñas; trata la dirección de inicio de sesión (`?token=`) como una contraseña. Antes de 0.9.27 estaba en `config.json` en texto plano: las copias antiguas y las copias de seguridad de ese archivo todavía lo contienen |
| La clave de agente | <kbd>Nuevo en 0.9.27</kbd> `data/relay-secrets.json`. Los tokens de agente se crean a partir de ella y no se guardan en ningún sitio; sobreviven a un token del relay nuevo |
| Tokens de los bots de Telegram | <kbd>Nuevo en 0.9.42</kbd> `data/relay-secrets.json`, bajo el bot, no la base de datos. No se vuelven a mostrar tras **Add bot** (Añadir bot) o **Replace token** (Reemplazar el token). Consulta [Bots de Telegram](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#add) |
| Sesiones del navegador | <kbd>Nuevo en 0.9.27</kbd> La cookie del navegador contiene la sesión, y el almacenamiento de la página su clave de comprobación; la base de datos solo guarda hashes de ambas |
| Un token de túnel de Cloudflare (túnel gestionado) | `config.json`, clave `cloudflaredTunnel.token`, o la variable de entorno `COPILOT_CLOUDFLARED_TOKEN` |
| Clave de API de OpenAI | La base de datos. El panel nunca la vuelve a mostrar y no se envía a los navegadores |
| Clave de API de Cursor | La base de datos, de la misma forma |
| Clave de API de DeepSeek | <kbd>Nuevo en 0.9.17</kbd> La base de datos, de la misma forma (ajuste `deepseek_api_key`). El relay solo la envía a la URL base de DeepSeek, y solo se la pasa a los workers de los chats de DeepSeek. Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#api-key) |
| La clave de un relay emparejado | <kbd>Nuevo en 0.9.27</kbd> La base de datos. Nunca se envía a navegadores ni a agentes. El relay que la emitió solo guarda su hash. Para un relay anterior a 0.9.27, la base de datos guarda en su lugar su token; un token que guardó y luego descartó puede seguir legible en las páginas libres de la base de datos y en `oar.db-wal` hasta que SQLite las reutilice |
| Tokens de los enlaces de conversaciones compartidas | La base de datos |
| Claves de web push y suscripciones de dispositivos | La base de datos |
| Copias de seguridad de la base de datos | <kbd>Nuevo en 0.9.20</kbd> `backups/`: copias completas de la base de datos, con todas las claves y tokens que contiene la base de datos |
| Instantáneas del heap | <kbd>Nuevo en 0.9.19</kbd> `data/diagnostics/`: todo lo que había en la memoria del relay, incluidas las claves de API. Nunca compartas una tal cual. Consulta [El relay se quedó sin memoria](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#out-of-memory) |
| Inicio de sesión de Claude | La carpeta propia de la CLI de Claude en la máquina del relay: `~/.claude`, o la carpeta de `CLAUDE_CONFIG_DIR`. El relay no guarda ninguno. Claude Cloud lee el mismo inicio de sesión y lo mantiene en memoria. Los chats de DeepSeek no lo usan |
| Clave de API de xAI | <kbd>Nuevo en 0.9.41</kbd> La base de datos, de la misma forma, como una fila más de los ajustes del relay. La página solo sabe si hay una guardada, y el relay solo se la pasa a los workers de los chats de Grok. Consulta [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#api-key) |
| Inicio de sesión de Grok | La carpeta propia de la CLI de Grok: `~/.grok/auth.json` |
| Inicio de sesión de GitHub Copilot | El inicio de sesión propio de la CLI de Copilot en la máquina del relay |

<kbd>Nuevo en 0.9.27</kbd> Las rutas de archivos de OAR nunca sirven ni cambian
`relay-secrets.json`, la base de datos ni `config.json`, sea cual sea la
credencial; consulta [Archivos que el relay nunca
sirve](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#protected-files). La propia shell de un agente aún
puede leerlos.

Mientras un worker arranca bajo tmux, el relay escribe la clave de su
proveedor (la clave de OpenAI, Cursor o <kbd>Nuevo en 0.9.17</kbd> DeepSeek, o un
`CLAUDE_CODE_OAUTH_TOKEN` del entorno del relay para un worker de Claude Cloud
o, <kbd>Nuevo en 0.9.17</kbd>, de Claude, o <kbd>Nuevo en 0.9.41</kbd> para un worker de Grok
`XAI_API_KEY`: la clave guardada en los ajustes o, si no hay, la del relay) en
un archivo temporal de la carpeta temporal
del sistema, legible solo para ti. La shell del worker lo lee una vez y lo
elimina. Cada worker recibe solo la clave de su propio proveedor.

<a id="retention"></a>

## Retención

El relay elimina esto por sí solo. No se elimina nada más salvo que elimines
una conversación.

| Qué | Regla |
|---|---|
| Archivos subidos sin usar | Un archivo al que no hace referencia ningún mensaje ni borrador se elimina cuando tiene más de 24 horas. La comprobación se ejecuta al arrancar el relay y cada 6 horas. No hay ningún ajuste. Eliminar una conversación también elimina los archivos que solo usaba ella |
| Registros de subagents | Las entradas y resultados de herramientas de los subagents terminados se eliminan tras los días de [**Keep sub-agent tool output**](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#retention) (Conservar la salida de herramientas de los subagents), en **Settings → General** (Ajustes → General): 7, 14, 30 o 90 días, o Always (Siempre). El valor predeterminado es 90. Los pensamientos, respuestas, notas y el resumen de una línea de cada llamada se quedan. La comprobación se ejecuta 30 segundos después del arranque, una vez al día y 5 segundos después de que cambies el ajuste. El archivo de la base de datos no se reduce; SQLite reutiliza el espacio liberado |
| Eventos del relay para vigilar sesiones | Los eventos que ya se han entregado a la conversación que vigila se eliminan tras 2 horas. Una suscripción que terminó se elimina tras 7 días. Detalles en [Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29). La limpieza se ejecuta cada 10 minutos |
| Eventos que un relay emparejado no ha recogido | Por suscripción se conservan los 500 más recientes, ninguno de más de 7 días, y una suscripción que nadie recogió durante 7 días termina. Las preguntas y los errores se descartan los últimos. Consulta [Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) |
| Copias de seguridad de la base de datos | <kbd>Nuevo en 0.9.20</kbd> Se quedan las dos últimas copias propias del relay (`dbBackups.keep`); una más antigua se elimina cuando se escribe una nueva. No se toca nada más de la carpeta de copias de seguridad |
| SDK de agentes | <kbd>Nuevo en 0.9.24</kbd> Se quedan la versión fijada, la anterior y cada carpeta que usa una sesión en ejecución; las más antiguas se van en el siguiente arranque o instalación. Consulta [La carpeta de los SDK de agentes](#sdks) |
| `relay-console.log` | Rota a los 5 MB y conserva tres archivos anteriores, consulta [Registros](#logs) |
| `worker-<session>.log` | Pasa a `.1` al iniciar si supera los 10 MB. Nada elimina los registros de conversaciones eliminadas |
| Imágenes generadas | Nunca por antigüedad. Eliminar la conversación elimina sus imágenes |
| El archivo de bloqueo | Se elimina cuando el relay se detiene. Tras un fallo, el siguiente arranque lo reemplaza, consulta [Un relay por carpeta de datos](#lock) |

Eliminar una conversación elimina de la base de datos sus mensajes, entradas
de la queue, preguntas y registros de subagents, y la transcripción de Claude
y las imágenes generadas que le pertenecen. <kbd>Nuevo en 0.9.17</kbd> En una conversación
de DeepSeek también elimina, en `data/deepseek-claude/`, la transcripción, las
carpetas de la sesión, lo que dejó su Claude Code detenido (su registro, el
entorno de hooks y la instantánea de shell) y la carpeta del proyecto cuando
ya no la usa ninguna otra sesión, y de la base de datos los últimos totales
que informaron sus sesiones. Lo que añadió a los totales y días de la tarjeta
de DeepSeek se queda. Lo que guarda cada proveedor por su cuenta está en la
siguiente sección.

<a id="outside"></a>

## Fuera de la carpeta de estado

| Qué | Dónde |
|---|---|
| Transcripciones y carpetas de sesión de Claude | En `projects` dentro de la carpeta de configuración de Claude (`~/.claude`, o `CLAUDE_CONFIG_DIR`). Eliminar una conversación elimina su transcripción. Consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#session). <kbd>Nuevo en 0.9.17</kbd> Los chats de DeepSeek guardan las suyas en la carpeta de datos: `data/deepseek-claude/`, arriba |
| Estado de sesión de GitHub Copilot | `~/.copilot/session-state`, o la carpeta de `COPILOT_SESSION_STATE_DIR` |
| Imágenes de los chats de OpenAI Image | En la carpeta de estado de sesión de Copilot, en `<session>/generated-images/` dentro de la conversación. <kbd>Nuevo en 0.9.25</kbd> Las vistas previas de un turn en curso están allí, en una carpeta `partials`, hasta que termina el turn. Consulta [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-storage) |
| Almacenes de agentes de Cursor | <kbd>Nuevo en 0.9.14</kbd> Una carpeta por conversación, en `cursor-agents` dentro de la carpeta de datos del relay (`~/.oar/data/cursor-agents`, `%APPDATA%\oar\data\cursor-agents`), o en la carpeta que indique `CURSOR_AGENT_STORE_DIR`. En la carpeta de estado en una instalación global; aparece aquí porque versiones anteriores los guardaban en otro sitio. Consulta [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29) |
| La CLI de Grok y su inicio de sesión | `~/.grok` |
| El envoltorio de la extensión de la CLI de Copilot | `~/.copilot/extensions/web-relay/`, escrito por `oar copilot` de una versión anterior. Ahora fallaría en cada arranque de la CLI de Copilot. <kbd>Nuevo en 0.9.28</kbd> El relay lo quita en su primer arranque, y también `oar update`, cuando es el que generó OAR y la extensión que carga ya no existe; un envoltorio editado a mano se queda. <kbd>Nuevo en 0.9.15</kbd> `oar uninstall` lo quita cuando es el que OAR escribió para esta instalación |
| Claude Cloud | Nada en disco. Una sesión en la nube se ejecuta en Anthropic; sus resultados vuelven como ramas subidas |
| Archivos temporales | El archivo de corta duración con la clave del proveedor mencionado arriba, en la carpeta temporal del sistema. <kbd>Nuevo en 0.9.46</kbd> Los archivos temporales de la base de datos están en cambio en `data/tmp/`; las sesiones y las herramientas que inician siguen usando la carpeta temporal del sistema |

Antes de 0.9.14, los almacenes de Cursor estaban de forma predeterminada en
`server/data/cursor-agents` dentro de la carpeta del paquete, que una
actualización reemplaza, así que una conversación podía perder su agente
guardado y recibir uno nuevo (consulta
[Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29#features)). Una conversación cuyo almacén
sigue en ese sitio antiguo lo sigue usando allí, y una con un almacén en ambos
sitios usa el que se modificó por última vez; no se mueve ni se elimina nada.

El trabajo de tus agentes, los archivos de tus carpetas de proyecto, está
completamente fuera del almacenamiento de OAR.

<a id="lock"></a>

## Un relay por carpeta de datos

El relay crea `relay-server.lock` en la carpeta de datos cuando arranca y lo
elimina cuando se detiene. El archivo contiene el número de proceso del relay,
un hash de su token y su hora de arranque.

Si un segundo relay arranca sobre la misma carpeta de datos mientras el
primero se ejecuta, el segundo imprime una línea y termina, <kbd>Nuevo en 0.9.14</kbd> con
el código 78 (antes, código 1), que el servicio de Linux no reintenta:

```text
Relay already running (pid=4242, startedAt=2026-01-05T09:12:40.000Z; lock /home/dev/.oar/data/relay-server.lock). It is held by relay process 4242: oar stop, or end process 4242.
```

`Relay appears to be owned by another live process` en lugar de `Relay already
running` significa que el relay en ejecución tiene otro token. Cuando no se
puede determinar que el proceso que lo retiene sea un relay, la indicación dice
`If no relay is running, end process 4242
or delete the lock.` `oar start` imprime la misma indicación después de `The relay did not
come up`. El primer relay no se toca. Los mensajes quedan pendientes cuando el
relay que esperabas no es el que se ejecuta; `oar doctor` muestra la
configuración y la base de datos en uso.

Tras un fallo o un corte de corriente, el archivo de bloqueo se queda.
<kbd>Nuevo en 0.9.14</kbd> Un bloqueo de antes del último arranque del sistema, o cuyo
número de proceso pertenece ahora a un proceso iniciado después de él, está
obsoleto: el siguiente arranque lo aparta, registra
`Recovered stale singleton lock` y asume el bloqueo. Esto ya no depende del
reloj, así que un salto del reloj no hace que un relay en ejecución parezca
desaparecido, y dos arranques que recuperan el mismo bloqueo no se ejecutan
ambos. Un bloqueo que no se puede leer (uno vacío que dejó un corte de
corriente) se vuelve a leer y cuenta como retenido salvo que su hora difiera en
más de 10 segundos. `oar start` ya no elimina un bloqueo escrito por esta
versión; sigue eliminando uno de una versión anterior cuando nada responde en
el puerto del relay.

<kbd>Nuevo en 0.9.24</kbd> En Windows, la comprobación lee las horas de inicio de los
procesos a través de koffi, que el relay descarga bajo demanda. Hasta que koffi
está ahí, un bloqueo cuya hora de inicio del propietario se desconoce cuenta como
obsoleto cuando se escribió antes del último arranque del sistema, o cuando su
número de proceso ejecuta ahora un programa distinto de Node.js. Así, un bloqueo
que dejó un fallo o un reinicio, cuyo número de proceso Windows ha reasignado, ya
no impide que el relay arranque. El arranque posterior a la llegada de koffi
vuelve a tener la comprobación completa.

Dos relays pueden ejecutarse a la vez cuando tienen carpetas de datos y
puertos separados. Consulta [El comando `oar`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29)
para saber cómo encuentra `oar` el relay, y [Reinicios y
reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29) para saber qué conserva un
reinicio.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/files-and-folders/">oar.sh/es/docs/reference/files-and-folders/</a>. Los cambios hechos aquí se sobrescriben.</sub>
