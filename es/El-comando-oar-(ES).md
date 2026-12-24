<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-oar-command) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/oar-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/oar-%E5%91%BD%E4%BB%A4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/oar-%E6%8C%87%E4%BB%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

`oar` es la línea de comandos de la máquina del relay. Escribe la configuración,
inicia y detiene el relay, imprime la dirección que abres en un navegador,
instala el servicio de inicio al iniciar sesión, [actualiza OAR](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29),
comprueba la instalación y la vuelve a quitar. Actúa sobre la
instalación desde la que se inició, en la máquina donde se ejecuta; no habla con
un relay de otra máquina.

Ejecuta `oar` sin nada detrás para ver un menú, u `oar help` para ver el texto
de uso. Cómo instalar OAR está en [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29), el primer
arranque en [Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29).

<a id="commands"></a>

## Los comandos

| Comando | Qué hace |
|---|---|
| [`oar`](#menu) | Un menú en una terminal; en otros casos, el estado y el texto de uso |
| [`oar setup`](#setup) | Escribe la configuración: acceso (esta máquina o LAN) y puerto, y crea el token del relay; en Windows también el modo de inicio automático |
| [`oar start`](#start) | Inicia el relay en segundo plano; <kbd>Nuevo en 0.9.46</kbd> `--force` lo inicia junto a un relay más antiguo en ejecución |
| [`oar stop`](#stop) | Detiene el relay cuando no hay ningún turn en curso |
| [`oar restart`](#restart) | Reinicia un relay en ejecución, o inicia uno detenido |
| [`oar status`](#status) | Dice si el relay se está ejecutando, y <kbd>Nuevo en 0.9.46</kbd> su versión junto a la de este `oar`; código de salida 0, 3 o 4 |
| [`oar url`](#url) | Imprime la dirección del relay, y un código QR cuando un teléfono puede usarla; `--sign-in` imprime un enlace de inicio de sesión de un solo uso |
| [`oar agent-token`](#agent-token) | <kbd>Nuevo en 0.9.27</kbd> Imprime un token de agente para scripts en el host del relay |
| [`oar update`](#update) | Instala la versión más reciente, o la que indiques, y reinicia el relay |
| [`oar build-native`](#build-native) | <kbd>Nuevo en 0.9.23</kbd> Compila el binding de SQLite donde no se incluye uno precompilado: Termux, ARM de 32 bits, FreeBSD |
| [`oar sdk`](#sdk) | <kbd>Nuevo en 0.9.24</kbd> Muestra los SDK de agentes que el relay descarga bajo demanda, o instala uno sin el relay |
| [`oar service`](#service) | Instala, quita o informa del servicio de inicio al iniciar sesión |
| [`oar autostart`](#autostart) | <kbd>Nuevo en 0.9.15</kbd> Cambia cómo arranca el relay por sí solo: al iniciar sesión, al encender o nunca |
| [`oar uninstall`](#uninstall) | <kbd>Nuevo en 0.9.15</kbd> Quita las entradas de inicio automático y el paquete; los datos se quedan salvo que añadas `--purge` |
| [`oar doctor`](#doctor) | Imprime la instalación, la configuración y las CLI de proveedores que encuentra |
| [`oar backup`](#backup) | <kbd>Nuevo en 0.9.20</kbd> Copia la base de datos en la carpeta de copias de seguridad, también mientras el relay se ejecuta |
| [`oar help`](#help) | Imprime el texto de uso |
| [`oar version`](#help) | Imprime la versión |

La mayoría de los mensajes empiezan por `[oar]`. Los errores van a la salida de
error estándar, la salida normal a la salida estándar.

<a id="version-check"></a>

## Comprobación de versión <kbd>Nuevo en 0.9.46</kbd>

Antes de cada comando, `oar` se compara con el relay: con la versión y el
esquema del relay en ejecución o, cuando ninguno responde, con la versión de
esquema anotada en la base de datos, leída sin cambiarla.

- Un `oar` **más antiguo** que el esquema del relay o de la base de datos
  rechaza `start`, `restart`, `update`, `backup`, `setup`, `service`,
  `autostart`, `uninstall`, `build-native` y `sdk`. Termina con el código 78
  y `CLI_VERSION_MISMATCH`, y nombra las dos versiones y la ruta de este
  `oar`. No hay forma de saltárselo: usa el `oar` que vino con el relay, o
  vuelve a instalar este con el npm de su propio Node.js (`npm install -g
  @oar-sh/oar`; en un checkout, `git pull`). Consulta
  [Otro oar en esta máquina](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#another-oar).
- Un `oar` **más nuevo** que el relay en ejecución solo rechaza `start`, que
  ejecutaría un segundo relay a su lado (`--force` lo inicia igualmente).
  `restart` y `update` siguen adelante: son la forma en que el relay llega a
  la versión nueva. Con un relay detenido y una base de datos más antigua,
  `start` funciona como siempre y el relay migra la base de datos.
- Un relay de un OAR más antiguo que tiene su bloqueo mientras no responde,
  y cuyo proceso está vivo, cuenta como un relay más antiguo en ejecución:
  `start` (también con `--force`), `restart` y `update` se niegan con el
  código 78 y `CLI_VERSION_MISMATCH`, nombran su proceso y su archivo de
  bloqueo y no tocan el bloqueo. Detén ese relay con el `oar` que lo inició;
  si el proceso no es un relay, elimina el archivo de bloqueo.
- Cualquier otra discrepancia, y cualquier otro comando (`status`, `stop`,
  `url`, `agent-token`, `doctor`, `help`, `--version`, el menú), muestra una
  línea de advertencia y sigue. El menú comprueba cada entrada cuando la
  eliges.

Un `oar` de 0.9.45 o anterior no hace la comprobación.

<a id="parsing"></a>

## Cómo se lee la línea de comandos

- El comando es la primera palabra que no es una opción. Las opciones pueden ir
  antes: `oar --port 3400 setup` es `oar setup --port 3400`.
- `--port`, `--migrate-from`, `--to`, `--autostart` y <kbd>Nuevo en 0.9.20</kbd> `--reason` llevan un valor, como la palabra siguiente o como
  `--port=3400`. Sin valor, `oar` imprime `--port needs a value.` y termina con
  el código 2. Para `oar update --to` usa la forma separada por un espacio;
  consulta la nota de ese comando.
- `--help` o `-h` antes de un `--` imprime el texto de uso y termina con el
  código 0, haya lo que haya en la línea.
- `--setup`, `--start`, `--stop` y `--status` indican un comando cuando no se da
  otro: `oar --setup --start` es `oar setup --start`.
- `--version` o `-v` sin comando imprimen la versión. <kbd>Nuevo en 0.9.28</kbd>
  `--migrate-from` sin comando imprime `--migrate-from needs a command.`
  (pertenece a `oar setup`). Una parte `--`, `--install-extension` o
  `--no-install-extension` sin comando reciben la línea del eliminado
  [`oar copilot`](#copilot).
- Cada comando acepta solo sus propias opciones e imprime el texto de uso tras
  uno de estos mensajes (en la salida de error estándar), código de salida 2:

```text
[oar] Unknown command: restore
[oar] Unknown option: --verbose
[oar] Unknown option for oar start: --port
[oar] Unexpected argument: extra
[oar] --lan needs a command.
[oar] oar start takes no "--" part.
```

Ningún comando acepta una parte `--`.

<a id="menu"></a>

## El menú: `oar`

En una terminal, `oar` muestra la versión, si el relay se está ejecutando, la
URL (sin el token), el puerto, el acceso, el estado del servicio y cualquier
advertencia, y después estas entradas:

| Tecla | Entrada | Ejecuta |
|---|---|---|
| `1` | Start (Iniciar) | `oar start` |
| `2` | Stop (Detener) | `oar stop` |
| `3` | Restart (Reiniciar) | `oar restart` |
| `4` | Show URL and QR code (Mostrar URL y código QR) | `oar url` |
| `5` | Settings (Ajustes) | `oar setup`, con sus preguntas |
| `6` | Install or remove the service (Instalar o quitar el servicio) | `oar service install` cuando no hay ninguno instalado; `oar service remove` tras `Remove the service? [y/N]` cuando lo hay; `oar service status` donde no hay servicio disponible |
| `7` | Update (Actualizar) | `oar update`. Tras una actualización correcta el menú se cierra, porque sus propios archivos se han reemplazado |
| `8` | Doctor | `oar doctor` |
| `q` | Quit (Salir) | |

Muévete con las flechas (o `j` y `k`) y pulsa Enter, o pulsa un dígito o
`q`; <kbd>Nuevo en 0.9.28</kbd> un dígito más allá de la última entrada no hace nada. Cuando una entrada termina, cualquier tecla vuelve al menú. Ctrl+C dentro
de una pregunta vuelve al menú; en el menú termina `oar` con el código de
salida 130. La variable de entorno `NO_COLOR` desactiva los colores. Una
terminal que no puede leer teclas sueltas recibe la misma lista con una
pregunta `Choose (1-8, q):`. Antes de 0.9.28, el menú tenía una novena entrada,
**Copilot session** (Sesión de Copilot), que ejecutaba `oar copilot`.

Cuando la entrada o la salida estándar no es una terminal, `oar` imprime lo
que imprime [`oar status`](#status), una línea vacía y el texto de uso, y
termina con el código 0 sea cual sea el estado.

<a id="setup"></a>

## `oar setup`

```bash
oar setup [--port <port>] [--lan | --local] [--new-token] [--autostart signin|boot|off] [--defaults] [--start] [--migrate-from <dir>]
```

Escribe `config.json` en la carpeta de estado de OAR ([Dónde guarda `oar` sus archivos](#files);
las claves están en [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29)). Ejecútalo
después de instalar y siempre que quieras otro puerto, acceso o token. Los
ajustes que el comando no toca se quedan como están en una configuración
existente.

En una terminal, y cuando no pasas ninguna de `--port`, `--lan`, `--local`,
`--new-token`, `--autostart` ni `--defaults`, hace tres preguntas y muestra el
valor actual entre corchetes; Enter lo conserva. <kbd>Nuevo en 0.9.15</kbd> En Windows, una
cuarta pregunta cómo arranca el relay, con el modo vigente como valor
predeterminado; se omite cuando no se puede leer la tarea de arranque.
[Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29) las recorre.

```text
New relay token? The current one stops working. [y/N]
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

| Opción | Valor | Predeterminado | Efecto |
|---|---|---|---|
| `--port` | dígitos, de 1 a 65535 | el puerto de la configuración; en una configuración nueva, el primer puerto libre a partir de 3333 (de 20 probados; si no, 3333) | Fija el puerto sin preguntar. Se rechaza un puerto que ocupa otra cosa |
| `--lan` | ninguno | el acceso de la configuración | Acceso para otros dispositivos de tu red (`localhostOnly: false`). No junto con `--local` |
| `--local` | ninguno | el acceso de la configuración; *this machine only* (solo esta máquina) en una configuración nueva | Acceso solo para esta máquina |
| `--new-token` | ninguno | conserva el token; una instalación nueva recibe uno aleatorio | Crea un token del relay nuevo. <kbd>Nuevo en 0.9.27</kbd> Necesita una terminal para su entrada y su salida, y pregunta `Type NEW to make a new relay token (the current one stops working):`; cualquier cosa que no sea `NEW` no cambia nada (código 1). El token anterior deja de funcionar; los navegadores con sesión iniciada la conservan y los agentes siguen trabajando |
| `--autostart` | `signin`, `boot` u `off` | el modo vigente | <kbd>Nuevo en 0.9.15</kbd> Cambia el inicio automático sin preguntar, como hace [`oar autostart`](#autostart): en Windows, la entrada de inicio de sesión o la tarea de arranque (una solicitud de administrador); en Linux, el servicio. Solo instalaciones globales: un checkout de git se rechaza y no se escribe nada |
| `--defaults` | ninguno | desactivado | No pregunta nada, ni siquiera en una terminal, y reinicia un relay en ejecución sin preguntar |
| `--start` | ninguno | desactivado | Solo instalaciones globales (lo usa el instalador). Donde existe una sesión de usuario de systemd también escribe la unidad del servicio; después inicia el relay, a través del servicio si lo hay. Se ignora en un checkout de git |
| `--migrate-from` | una carpeta | ninguno | Copia el estado de un checkout de git de antes de que el proyecto cambiara de nombre (`<folder>/server`) en la carpeta de estado de OAR. El origen nunca se cambia. Un relay que siga ejecutándose desde él bloquea la copia. Solo instalaciones globales. Se ejecuta cada vez que indicas una carpeta: una carpeta ya traída cuya base de datos sigue ahí solo dice `<state folder> is already migrated from <folder>; nothing to do.`; una carpeta sin nada que traer es un error (`Nothing to migrate from <folder>: <reason>.`); una carpeta de estado cuya base de datos ya tiene conversaciones la rechaza, y no se sobrescribe nada. Consulta [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#migrate) |

Un puerto está libre cuando nada responde en él y se puede enlazar en esta
máquina. El puerto del relay en ejecución de esta misma instalación cuenta como
libre. En WSL también se rechaza un puerto que ocupa Windows. En una
configuración nueva cuyo puerto 3333 está ocupado, setup dice
`Port 3333 is in use — using <port>.` Una instalación global también recoge una
vez el estado de la carpeta de configuración gestionada anterior, sin la
opción.

Qué hace:

1. Migra el estado antiguo (instalaciones globales): la carpeta de
   configuración gestionada anterior, una vez y por sí solo, o la carpeta que
   indica `--migrate-from`. `[oar] Migrated
   <folder or "earlier relay state"> into <state folder> (<n> items, sources
   untouched; receipt in backups/MIGRATION.md).`
2. Escribe `config.json` (permiso 600 fuera de Windows) e imprime `[oar] Wrote
   <path>`. Una configuración nueva contiene `port`, `localhostOnly`,
   `pollIntervalMs` (3000), `processingTimeoutMs` (600000) y
   `conversationSessionMode` (`isolated`). <kbd>Nuevo en 0.9.27</kbd> No contiene ningún
   token: setup guarda el hash del token del relay en `relay-secrets.json`, en
   la carpeta de datos, y saca de la configuración el `authToken` de una versión
   anterior.
3. <kbd>Nuevo en 0.9.15</kbd> Cambia el inicio automático, según diga `--autostart` o la
   pregunta (instalaciones globales). Ejecuta [`oar autostart`](#autostart) con
   ese modo e imprime sus líneas.
4. Si el relay se está ejecutando y han cambiado el token, el puerto o el
   acceso, reinicia el relay y espera a que responda con los ajustes nuevos. En
   una terminal pregunta
   `The relay is running. Restart it now to apply the change? [Y/n]`; si
   respondes que no, imprime `The running relay keeps its earlier settings until it restarts:
   oar restart`. Sin terminal reinicia sin preguntar.
5. Imprime la URL del relay, y un código QR cuando un teléfono
   puede llegar a la dirección (acceso LAN con una dirección de red que no sea
   interna de WSL).
   <kbd>Nuevo en 0.9.27</kbd> Un token que acaba de crear va una vez en esa dirección, y
   sigue en una línea propia: `Relay token (shown once, keep it in your password
   manager): <token>`. Sin una terminal en su salida, setup no imprime ningún
   token: `A new relay token was made and stored as a hash; it is not printed
   without a terminal. To get one you can see, run in a terminal on this
   host: oar setup --new-token`.
   Si el paso del inicio automático no salió bien, dice
   después `The config is
   written; the autostart step did not go through (see above).` y termina con
   el código 1.
6. Cuando el relay no se está ejecutando, dice cómo iniciarlo: `oar start` (con
   una indicación sobre `oar service install` cuando no existe ningún servicio);
   en un checkout de git, `npm start`.

| Código de salida | Cuándo |
|---|---|
| 0 | La configuración está escrita, y el reinicio o el arranque que se pidió funcionó |
| 1 | El puerto está ocupado; el relay no se reinició o no llegó a arrancar; la migración se rechaza o falla (un relay que se ejecuta desde el origen o sobre la carpeta de estado, una base de datos que ya tiene conversaciones, nada que migrar desde la carpeta que indicaste); el paso del inicio automático no salió bien; `--autostart` en un checkout de git |
| 2 | `--port` no es un número de 1 a 65535 (`--port expects a number from 1 to 65535.`), `--autostart` no es `signin`, `boot` ni `off` (`--autostart expects signin, boot or off.`), o se dan a la vez `--lan` y `--local` |
| 130 | Ctrl+C en una pregunta |

<a id="start"></a>

## `oar start`

```bash
oar start [--force]
```

Inicia el relay en segundo plano e imprime la URL del relay (<kbd>Nuevo en 0.9.27</kbd>
sin token y sin código QR). <kbd>Nuevo en 0.9.46</kbd> Junto a un relay más antiguo en
ejecución se niega con el código 78: reinicia ese relay con este `oar`, o
añade `--force` para iniciarlo igualmente (consulta
[Comprobación de versión](#version-check)).
Necesita una configuración: sin ella imprime
`No config yet — run: oar setup`. Un checkout de git sin servicio propio se
rechaza (`This is a git checkout — start the relay with: npm start,
or run it as a service: node bin/oar.js service install`). Ambos terminan con el código 1.
<kbd>Nuevo en 0.9.20</kbd> En un checkout con su servicio instalado,
`node bin/oar.js start` inicia ese servicio ([`oar service`](#service-linux)).

- Un relay que ya responde se deja en paz: `The relay is already running.
  It keeps the version and settings it started with until you restart it: oar
  restart`.
- Si el relay se ejecuta con ajustes de antes de un `oar setup`, `oar start` lo
  dice y remite a `oar restart`.
- Con un servicio de usuario de systemd instalado (Linux), el servicio se
  activa y se inicia. Si no, el relay arranca como un proceso en segundo plano
  que sobrevive a la terminal y escribe `server.log` y `server-err.log` en la
  carpeta de registros. Tras reiniciar la máquina, vuelve a ejecutar
  `oar start`, o configura el [inicio al iniciar sesión](#service).
- Espera hasta 20 segundos a que el relay responda, y deja de esperar antes si
  el proceso que inició termina. Entonces: `The relay did not come up — see
  <log folder>/server-err.log` (a través del servicio: `see journalctl --user -u
  oar`). <kbd>Nuevo en 0.9.14</kbd> Cuando un relay vivo
  retiene el bloqueo, una segunda línea indica el bloqueo y dice qué hacer: `The lock
  <path> is held by relay process <pid> (started <time>): oar stop, or end
  process <pid>.` Cuando el bloqueo indica un proceso del que no se puede
  determinar que sea un relay: `The lock <path> names process <pid>, which cannot be told to be a
  relay: if no relay is running, end process <pid> or delete the lock.`
- <kbd>Nuevo en 0.9.14</kbd> Un relay que todavía está trayendo la base de datos con la que
  se ejecutaba hasta ahora (el primer arranque tras la actualización a 0.9.14)
  no se cuenta como fallido: `oar start` dice `The relay (process <pid>) is bringing over the
  database it ran on until now (…) and is still running; it answers once that
  is done.` e indica su registro. <kbd>Nuevo en 0.9.20</kbd> Lo mismo vale mientras el
  relay hace una copia de seguridad de su base de datos antes de las
  migraciones de una versión nueva (`is backing up its
  database … before this version's migrations`), o espera a un
  [`oar backup`](#backup) que está escribiendo una copia.
- Se espera, hasta 5 segundos, a un bloqueo cuyo relay sigue arrancando. Un
  bloqueo de una versión anterior cuyo relay no responde se elimina (`Removing a
  leftover relay lock`); <kbd>Nuevo en 0.9.14</kbd> un bloqueo escrito por esta versión se
  deja al relay, que reconoce él mismo uno obsoleto (consulta
  [Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock)).
- Un puerto que ocupa otro programa, o un relay con otro token: `Port
  <port> is in use by another program, or by a relay with another token.` y
  una indicación para elegir otro puerto con `oar setup --port <port>`.
- En WSL avisa cuando Windows ocupa el puerto ([WSL](#wsl)).

Código de salida 0: el relay se está ejecutando, o sigue trayendo su base de
datos. Código de salida 1: no hay configuración, es un checkout de git, el
puerto está ocupado o el relay no llegó a arrancar.

<a id="stop"></a>

## `oar stop`

```bash
oar stop [--now] [--yes]
```

Necesita una configuración (código 1 sin ella).

- Al relay se le pide que se detenga a través de su propia interfaz, y se
  detiene cuando no hay ningún turn en curso. Si hay turns en curso, se
  imprime `Waiting for the relay's running turns to
  finish …`. `oar stop` espera hasta 30 segundos y después imprime `The
  relay is stopped.` o `The relay is still busy; it stops by itself when its
  running turns finish (at once: oar stop --now).` Ambos terminan con el código 0.
- <kbd>Nuevo en 0.9.20</kbd> Eso también vale con el servicio de systemd. La unidad sigue
  activada, y la línea añade `The service stays enabled: it starts again at
  the next boot, or with: oar start`. Antes de 0.9.20, el servicio se detenía
  al instante.
- `--now` no espera. Con el servicio ejecuta `systemctl --user stop oar`, que
  termina los turns en curso, y dice `The relay service is stopped. It starts
  again at the next boot (without lingering: at the next login); to take it
  out: oar service remove`. Sin el servicio, le pide al relay que se detenga
  al instante. Con el servicio, un relay que no responde se detiene a través
  de `systemctl` de la misma manera.
- <kbd>Nuevo en 0.9.27</kbd> En una terminal, `--now` pregunta antes, `Stop the relay now?
  Running turns are cut off. [y/N]`. Sin terminal necesita `--yes`; si no, dice
  `No terminal to ask on. To go ahead without the question,
  run: oar stop --now --yes` (código 1). Esto protege contra un descuido; no es
  una protección de seguridad.
- <kbd>Nuevo en 0.9.27</kbd> Sin el servicio, `oar` se lo pide al relay con su propio
  [token de agente](#agent-token), directamente por loopback. Un relay de una
  versión anterior, o una llamada que pasa por un proxy, responde `The relay refused: stopping
  it is for you to do in the web UI (︙ → Restart web relay), since the oar
  command holds an agent token, not the relay token.`
- Ningún relay en ejecución: `The relay is not running.`, código 0.
- Puerto ocupado por otra cosa: `Port <port> is in use by another program, or
  by a relay with another token.`, código 1. Si el archivo de bloqueo indica un
  proceso vivo de esta instalación, una segunda línea da su id de proceso y te
  dice que lo reinicies desde su interfaz web, con [**︙ → Restart web relay**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart) (︙ → Reiniciar el relay web), o que termines ese proceso.
- `The relay did not accept the stop request.` o un `systemctl` fallido:
  código 1.

En Windows, y donde el servicio está instalado pero no en ejecución, el relay
se detiene a través de su propia interfaz; allí, `--now` le pide que no
espere. Consulta
[Reiniciar el relay](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart) para saber qué
hace una detención con los turns en curso.

<a id="restart"></a>

## `oar restart`

```bash
oar restart [--now] [--yes]
```

Reinicia un relay en ejecución para que cargue una versión nueva y vuelva a
leer la configuración, y después imprime la URL del relay. Un relay detenido
se inicia en su lugar, como con [`oar start`](#start). Necesita una
configuración.

- <kbd>Nuevo en 0.9.20</kbd> Con el servicio de systemd en ejecución, también se le pide
  al relay, y espera a sus turns en curso. Después pasa el reinicio a systemd,
  que vuelve a arrancar todo el servicio desde cero con el código que hay en
  disco. Antes de 0.9.20, systemd lo reiniciaba al instante y los turns en
  curso terminaban.
- `--now` no espera. Con el servicio ejecuta `systemctl --user restart
  oar`, tras borrar el backoff de reinicio de la unidad, y los turns en curso
  terminan ([Reiniciar el relay](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart)).
  Sin el servicio, el relay se reinicia al instante, como con **Restart now**
  (Reiniciar ahora). Con el servicio, un relay que no responde o que se niega
  se reinicia a través de `systemctl` de la misma manera. <kbd>Nuevo en 0.9.27</kbd> Igual
  que `oar stop --now`, pregunta `Restart the relay now? Running turns are cut off. [y/N]`
  en una terminal y necesita `--yes` sin ella.
- Al relay se le pide que se reinicie, y espera a sus turns en
  curso. El comando espera hasta 60 segundos a que el relay responda en el
  puerto de la configuración con el token de la configuración, y después
  imprime `The relay restarted.` Si sigue habiendo turns en curso: `The relay is still busy; it restarts by itself when its running
  turns finish.`, código 0. <kbd>Nuevo en 0.9.13</kbd> El reinicio se pone en cola como con
  **🌄 Restart web relay**: los navegadores muestran su banner, y pasado el
  tiempo de **Ask after a queued relay restart has waited** (Preguntar cuando
  un reinicio del relay en cola lleve esperando) pregunta allí si reiniciar
  ahora, seguir esperando o cancelar ([El reinicio espera](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#queued)).
- Código 1 con `The relay came back on its earlier port and token: it was
  started with fixed ones (on its command line). Stop it, then run: oar
  start`: un relay iniciado con un puerto y un token en su línea de comandos,
  por ejemplo por [`oar copilot`](#copilot) de una versión anterior, los
  conserva.
- Código 1 con `The relay did not accept the restart request. Restart it from
  the web UI (︙ → Restart web relay).` ([Restart web relay](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart)), `systemctl --user restart oar failed`
  o `The relay did not come back — see <log folder>/server-err.log` (a través
  del servicio: `see journalctl --user -u oar`).
- Un puerto ocupado por otra cosa: el mensaje de [`oar stop`](#stop), código 1.

<a id="status"></a>

## `oar status`

```bash
oar status
```

Imprime el estado del relay y termina con un código que un script puede
comprobar. <kbd>Nuevo en 0.9.46</kbd> Solo lee: no inicia nada y no escribe ni elimina
ningún archivo, tampoco el bloqueo del relay.

```text
[oar] OAR 0.9.46, schema 75
[oar] Relay: 0.9.46, schema 75
[oar] The relay is running on port 3333 (this machine only): http://localhost:3333/
[oar] Service: installed, running
[oar] Owner token: set (hashed)
```

| Línea | Significado |
|---|---|
| `Not set up yet — run: oar setup` | No hay configuración; solo va antes la línea de la versión |
| `OAR <version>, schema <n>` | <kbd>Nuevo en 0.9.46</kbd> La versión de este `oar` y el esquema que conoce |
| `Relay: <version>, schema <n>` | <kbd>Nuevo en 0.9.46</kbd> Los del relay en ejecución. Mientras ninguno responde: `Database: schema <n> (<path>)`, leído sin cambiarlo; el esquema 0 es una base de datos en la que no ha arrancado ningún 0.9.46 ni posterior. `Relay: an older OAR, version unknown (process <pid> holds its lock)` para un relay más antiguo que tiene su bloqueo y no responde |
| `The relay is running on port <port> (<access>): <url>` | El relay responde al token de `oar`. El *acceso* es *LAN access* (acceso LAN) o *this machine only*. La URL no lleva token |
| `The relay is not answering (port <port>, <access>): process <pid> holds its lock, started <time> ago. …` | <kbd>Nuevo en 0.9.46</kbd> Un proceso vivo tiene el bloqueo del relay, pero el relay no responde: está arrancando, recuperándose o fallando al arrancar. La línea nombra su `relay-console.log` |
| `The relay is on hold since <time>: <cause>, <n> MB free. Nothing new is accepted; reading works.` | <kbd>Nuevo en 0.9.46</kbd> El relay se ejecuta, pero su disco no admite escrituras; consulta [Relay en pausa](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#storage-hold) |
| `This oar (…) is older than …` / `is newer than …` | <kbd>Nuevo en 0.9.46</kbd> Las versiones no coinciden; consulta [Comprobación de versión](#version-check) |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Nada responde en el puerto |
| `Port <port> is in use by another program, or by a relay with another token.` | Algo responde, pero no es este relay con este token |
| `Owner token: <state>` | <kbd>Nuevo en 0.9.27</kbd> Si hay un token del relay establecido: `set (hashed)`. Nunca el token |
| `Service: <state>` | *installed, running* (instalado, en ejecución), *installed* (instalado) o *not installed* (no instalado); <kbd>Nuevo en 0.9.20</kbd> *not installed (oar.service belongs to another OAR install)* (no instalado, oar.service pertenece a otra instalación de OAR) cuando la unidad es de otra instalación. Se omite donde no hay nada que informar: macOS, un Linux sin sesión de usuario de systemd, un checkout de git fuera de Linux |
| `Tunnel: <state>` | Solo cuando el túnel de Cloudflare integrado está activado en la configuración. Para un relay en ejecución: `running`, `not connected`, `not connected (<reason>)` u `off: <reason>`. Si no, `managed (cloudflared: <path>)` o `managed, cannot start: <reason>` |
| una advertencia | `The relay runs with its earlier settings; restart it to apply the new ones.` tras un `oar setup` que cambió el puerto o el token; en WSL, que Windows ocupa el puerto |

Código de salida 0: el relay se está ejecutando (<kbd>Nuevo en 0.9.46</kbd> también en
pausa). Código de salida 3: está detenido, el puerto lo ocupa otra cosa o no
hay configuración.
<kbd>Nuevo en 0.9.46</kbd> Código de salida 4: un proceso vivo del relay tiene el bloqueo
pero no responde.

<a id="url"></a>

## `oar url`

```bash
oar url [--sign-in]
```

Imprime la dirección que hay que abrir en un navegador, igual que termina
`oar setup`. <kbd>Nuevo en 0.9.27</kbd> No imprime ningún token: el relay solo guarda su
hash, así que ningún archivo contiene uno que imprimir. Necesita una
configuración (código 1 sin ella). Si no, código 0.

```text
[oar] Relay URL: http://localhost:3333/
[oar] This machine only. For a phone, switch on LAN access (oar setup --lan) or use a tunnel (README: Remote access).
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

- Con acceso LAN, la dirección es la primera dirección IPv4 no interna de la
  máquina, y tras la primera línea sigue un código QR de ella.
- Con acceso LAN pero sin dirección de red: `LAN access is on, but this machine
  has no network address.` En la red predeterminada (NAT) de WSL, la dirección
  es interna de WSL; la salida lo dice y propone un túnel o la red en modo
  espejo como alternativas. En estos casos no hay código QR.
- Cuando el relay en ejecución informa de una dirección de túnel, sigue una
  línea `Tunnel URL:`, con un código QR de ella.
- Una última línea dice `The relay is not running. Start it with: oar start`
  o, tras un cambio de ajustes, que el relay se ejecuta con sus ajustes
  anteriores hasta `oar restart`.

<a id="sign-in"></a>

### `oar url --sign-in` <kbd>Nuevo en 0.9.27</kbd>

Imprime un enlace de inicio de sesión y su código QR, que inician sesión en un
navegador, una sola vez, en un plazo de 10 minutos, sin el token del relay:

```text
[oar] Sign-in link: https://relay.example.com/?signin=oarc1_…
[oar] Works once, until 14:32. Anyone who sees this can sign in as you.
```

- El enlace es para la dirección a la que llega un teléfono: el túnel o, si no,
  la dirección LAN. Con acceso solo para esta máquina dice `That address is this
  machine's only; a phone needs LAN access (oar setup --lan) or a tunnel.`
- Solo funciona en una terminal: sin una en su entrada y su salida dice
  `oar url --sign-in prints a sign-in link only in a terminal (stdin and
  stdout); --yes does not change that. In the web UI: Settings → Security →
  Sign in another device.` También se niega con `OAR_AGENT_TOKEN` establecido
  (la shell de un agente) y cuando el relay no se está ejecutando.
- Un enlace nuevo sustituye al anterior, que deja de funcionar; el comando lo
  indica.
- El relay crea como mucho 3 de estos enlaces en 10 minutos. A todos los demás
  navegadores con sesión iniciada se les avisa del nuevo inicio de sesión
  ([Avisos de nuevos inicios de sesión](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#new-signins)), y la
  lista de navegadores dice *from the terminal (oar url --sign-in)* para él.
- Nada de esto es una barrera frente a un agente en la misma máquina; consulta
  [Límites de esta protección](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#not-closed).

<a id="agent-token"></a>

## `oar agent-token` <kbd>Nuevo en 0.9.27</kbd>

```bash
oar agent-token
```

Imprime un token de agente (`oara1_…`) para scripts en el host del relay.
Envíalo como `Authorization: Bearer <token>`: abre las rutas que pueden usar los
agentes, como `relay_tool` o poner en cola un reinicio, nunca las tuyas
(consulta [Lo que pueden hacer los agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens)).
<kbd>Nuevo en 0.9.47</kbd> Envía un prompt a una sesión a través de `relay_tool` `send`; un
`POST /api/message` directo, solo mientras **Settings → Security → Direct
prompts from host scripts** está activado (consulta
[Prompts de agentes y scripts](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#prompts)). No es el token
del relay, que ningún archivo contiene. Dentro de una sesión, `OAR_AGENT_TOKEN`
ya está establecido. Antes del primer arranque del relay dice `No agent token yet: the relay
makes its agent key at its first start (oar start).` y termina con el código 1.

<a id="update"></a>

## `oar update`

```bash
oar update [--beta] [--to <version>]
```

Instala una versión más reciente de OAR desde npm y pide a un relay en
ejecución que se reinicie. Es el equivalente en la terminal del botón
**Update** (Actualizar) de **Settings → General** (Ajustes → General) ([Actualizar OAR](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#web)). Un
checkout de git imprime `This install runs from a git checkout — update with git
pull, then restart the relay.` y termina con el código 1.

| Opción | Valor | Predeterminado | Efecto |
|---|---|---|---|
| `--beta` | ninguno | desactivado | Toma la versión del canal beta del manifiesto de actualizaciones ([Canales](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#channels)). Sin ella, una versión beta sigue el canal beta y cualquier otra sigue el estable. Un canal sin versión recurre al estable |
| `--to` | `X.Y.Z`, opcionalmente con una prerelease (`X.Y.Z-beta.N`) | la más reciente del canal | Instala exactamente esta versión directamente desde npm, sin el manifiesto. También funcionan versiones anteriores; no compara con la que está en ejecución |

> [!WARNING]
> **Escribe --to con un espacio**
>
> `--to 0.9.2` funciona. `--to=0.9.2` pasa la comprobación de la línea de
> comandos pero se ignora: `oar update` instala entonces la versión más reciente
> del canal.

Qué hace:

1. Sin `--to`, descarga `https://oar.sh/latest.json` (5 segundos) en cada
   ejecución, esté o no activada la [comprobación automática](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#check) en la interfaz web.
2. Si la versión del canal no es más reciente que la que está en ejecución:
   `Already up to
   date (<version>).`, código 0.
3. Imprime `Updating @oar-sh/oar <old> -> <new> ...` y ejecuta `npm install -g
   @oar-sh/oar@<version>`. Fuera de Windows ejecuta
   el npm que está junto al Node.js que ejecuta `oar`, en el prefijo en el que
   está el paquete; en Windows, `npm.cmd`. npm
   imprime su propia salida; después, `Installed @oar-sh/oar@<version>.`
   <kbd>Nuevo en 0.9.24</kbd> No pasa ningún `--allow-scripts`, porque ningún paquete de
   0.9.24 tiene script de instalación; 0.9.23 pasa `--allow-scripts=koffi`.
   <kbd>Nuevo en 0.9.33</kbd> Pasa `--ignore-scripts`. Consulta [npm 12 y los scripts de instalación](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#allow-scripts)
   y, para `--to 0.9.23`, [Volver a 0.9.23](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-23).
4. <kbd>Nuevo en 0.9.23</kbd> En Termux, ARM de 32 bits y FreeBSD, compila el binding de
   SQLite como hace [`oar build-native`](#build-native). <kbd>Nuevo en 0.9.33</kbd> Antes del
   paso 3 comprueba que haya node-gyp, Python 3, make (`gmake` en FreeBSD) y un
   compilador de C++; si falta alguno: `Not updated to <version>: its SQLite
   binding could not be built here (…).`, qué instalar, código 1, nada
   instalado. Si la compilación falla, conserva el binding en ejecución cuando
   better-sqlite3 es la misma versión, o vuelve a instalar la versión en
   ejecución: `Not updated: <version> cannot run here without that build, so
   <running> is installed again, whole. The relay keeps running it.`, código 1.
   Solo si eso también falla: `The relay keeps running the version it has
   loaded. Run oar build-native, then restart it.`, código 1. Tras un fallo no
   se pide ningún reinicio.
5. <kbd>Nuevo en 0.9.28</kbd> Quita el envoltorio de la extensión de la CLI de Copilot que
   `oar copilot` de una versión anterior escribió en
   `~/.copilot/extensions/web-relay/`, que ahora fallaría en cada arranque de la
   CLI de Copilot: `Removed the Copilot CLI
   wrapper an earlier version wrote: <path>`. Un envoltorio editado a mano, o
   uno cuya extensión sigue ahí (otra instalación de una versión anterior), se
   queda.
6. Si hay un relay en ejecución, le pide que se reinicie cuando la queue esté
   inactiva (`Relay restart
   requested — it restarts once the queue is idle.`); si no hay ninguno,
   `No running
   relay detected — the update loads on the next start.` Un rechazo imprime `Could
   not request a relay restart; restart it manually to load the update.`
   <kbd>Nuevo en 0.9.27</kbd> Lo pide con el propio [token de agente](#agent-token) de `oar`.

> [!NOTE]
> **Actualizar desde 0.9.26 o anterior sin el servicio de systemd**
>
> Tras la actualización a 0.9.27, un relay iniciado con `oar start` (macOS, o
> Linux sin el servicio de usuario), por el inicio automático de Windows o por
> `oar copilot` de una versión anterior necesita detenerse y arrancar una vez por su cuenta: su proceso
> vigilante todavía tiene el token del relay anterior en su línea de comandos.
> Consulta [Notas de actualización de 0.9.27](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-27).

Código de salida 0: instalada, o ya actualizada. Código de salida 1: un
checkout de git; `--to` no es una versión como `0.9.2`; el manifiesto no se
puede descargar (`Could
not fetch <url>.`), tiene un `schemaVersion` distinto de 1 o no contiene
ninguna versión utilizable; `npm install` falló (`the running install is unchanged`);
<kbd>Nuevo en 0.9.23</kbd> el binding de SQLite no se compiló.

| Variable | Efecto |
|---|---|
| `OAR_NO_UPDATE_CHECK=1` | Bloquea la petición del manifiesto. `oar update` termina entonces con el código 1 y remite a `oar update --to X.Y.Z`, que sigue funcionando |
| `OAR_UPDATE_MANIFEST_URL` | Lee el manifiesto de esta URL en su lugar |

<a id="build-native"></a>

## `oar build-native` <kbd>Nuevo en 0.9.23</kbd>

```bash
oar build-native [--force]
```

Compila el binding de SQLite de better-sqlite3 en el paquete instalado.
better-sqlite3 incluye uno precompilado para Linux, macOS y Windows sobre x64 y
arm64; ahí el comando imprime `better-sqlite3 ships a prebuilt SQLite
binding for <platform>-<arch>; nothing to build.` y termina con 0, así que un
instalador puede ejecutarlo en cualquier sitio. En cualquier otro, en Android
con Termux, en ARM de 32 bits y en FreeBSD, compila el binding con node-gyp: el
que viene con npm o, <kbd>Nuevo en 0.9.33</kbd> si no, uno global (`npm install -g
--ignore-scripts node-gyp`); ya no recurre a `npx --yes node-gyp`. Necesita
Python 3, make y un compilador de C++; en Termux, `pkg install python clang make`. En un checkout
de git es `node bin/oar.js build-native`.

| Opción | Valor | Predeterminado | Efecto |
|---|---|---|---|
| `--force` | ninguno | desactivado | Compila también donde se incluye un binding precompilado. Eso solo prueba las herramientas de compilación: better-sqlite3 carga primero su binding precompilado |

Imprime `Building the SQLite binding of better-sqlite3 for <platform>-<arch>
in <folder>; this takes a few minutes.`, la salida de la propia compilación,
después abre una base de datos con el binding nuevo para comprobarlo y termina
con `The SQLite binding
is built.` Una compilación puede durar hasta 30 minutos antes de que se detenga.
Si falla, imprime `The build of the SQLite binding failed: <reason>.` y, cuando
falta una herramienta, qué instalar: `Install the build tools first: pkg
install python clang make, then run oar build-native again.` en Termux, o
`Install Python 3, make and a C++ compiler (build-essential on Debian and
Ubuntu), then run oar build-native again.` en los demás sistemas. Sin esa
indicación, imprime el final de la salida de la compilación.

El botón **Update** y [`oar update`](#update) ejecutan la misma compilación por
sí mismos en estas plataformas, antes de que el relay se reinicie. Un relay que
arranca sin el binding imprime lo siguiente y termina:

```text
[startup] better-sqlite3 has no prebuilt SQLite binding for android-arm64, and it has not been built here yet.
[startup] Build it with: oar build-native
[startup] It needs Python 3, make and a C++ compiler: pkg install python clang make
```

Código de salida 0: compilado, o nada que compilar. Código de salida 1: la
compilación falló, o el binding compilado no carga.

<a id="sdk"></a>

## `oar sdk` <kbd>Nuevo en 0.9.24</kbd>

```bash
oar sdk [status]
oar sdk install claude [--reinstall]
oar sdk install cursor [--reinstall]
oar sdk install koffi [--reinstall]
```

El relay descarga los [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks)
bajo demanda. `oar sdk` y `oar sdk status` imprimen las mismas líneas que la
parte de los SDK de agentes de [`oar doctor`](#doctor), leídas solo del disco, y
terminan con 0.

`oar sdk install` instala uno ahora, sin el relay, para un host sin interfaz
gráfica cuya interfaz web es el problema: `claude` es el Claude Agent SDK de los
chats de Claude, Claude API y DeepSeek, `cursor` el Cursor SDK, y `koffi` el
auxiliar de Windows, solo en Windows. Usa la misma carpeta, las mismas versiones,
los mismos límites y el mismo bloqueo que el relay, así que espera a un relay que
instale el mismo SDK mientras tanto. La salida de npm va saliendo en la terminal.
En un checkout de git es `node bin/oar.js sdk install …`.

| Opción | Valor | Predeterminado | Efecto |
|---|---|---|---|
| `--reinstall` | ninguno | desactivado | Vuelve a instalar la versión fijada, también cuando ya está instalada |

Termina con `[oar] <SDK> <version> is ready in <folder>.` y el código 0. Una
instalación fallida imprime el SDK y el error y termina con 1, por ejemplo
`[oar] Windows helper (koffi) is not available on this platform (linux-x64).`
Sin el SDK imprime `[oar] oar sdk install needs the SDK: claude,
cursor or koffi.` y termina con 2. <kbd>Nuevo en 0.9.27</kbd> Un `--reinstall` que falla
lo dice y nombra la carpeta que sigue en uso, `[oar] <SDK>: the reinstall
failed: <reason>. The installed folder <folder> stays in use.`, y termina con
1; antes decía que el SDK estaba listo.

<a id="service"></a>

## `oar service`

```bash
oar service [install | remove | status] [--replace]
```

Inicia el relay en cada inicio de sesión. `oar service` solo es
`oar service status`. Un checkout de git se rechaza (código 1), <kbd>Nuevo en 0.9.20</kbd>
salvo en Linux. La página
[Arrancar el relay automáticamente](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29) explica el
servicio desde el punto de vista del propietario.

<a id="service-linux"></a>

### Linux

Una unidad *user* de systemd, `oar.service`, en `~/.config/systemd/user/`.
Ejecuta el relay con las carpetas de configuración, datos y registros de esta
instalación y el `PATH` de tu shell más `~/.local/bin` y la carpeta del Node.js
en uso. <kbd>Nuevo en 0.9.20</kbd> Tras un fallo, el supervisor propio del relay lo
vuelve a iniciar dos veces; después, systemd lo inicia al cabo de 2 segundos,
luego con esperas más largas de hasta 5 minutos, y nunca se rinde (systemd
anterior a 254: cada 10 segundos). Hasta 0.9.19, systemd lo reiniciaba 5
segundos después de un fallo.

| Palabra | Qué hace |
|---|---|
| `install` | Necesita una configuración. Escribe la unidad; ejecuta `loginctl enable-linger` para que el relay sobreviva a un cierre de sesión (si eso falla, imprime el comando para que lo ejecutes tú); recarga systemd; detiene un relay que iniciaste a mano para que el servicio pueda tomar el puerto; activa e inicia el servicio. Si ese relay no se detiene, el servicio queda activado y toma el relevo en el siguiente arranque (sin lingering, en el siguiente inicio de sesión), o cuando ese relay se haya detenido y ejecutes `oar start`. Cuando el servicio ya se ejecuta y la unidad cambió: `The new unit applies at the next restart: oar restart --now` |
| `remove` | Desactiva y detiene el servicio, elimina la unidad y recarga systemd. `The service is not installed.` si no hay ninguno |
| `status` | `Service: installed, running`, `installed, not running`, `not installed` o <kbd>Nuevo en 0.9.20</kbd> `not installed for this install`. Después, `Unit: <path> (<whose>)`, una línea `Drop-in: <file> (your own settings, kept)` por cada archivo de `oar.service.d/`, y `Lingering is off: the relay stops when you log out.` cuando es así |

<kbd>Nuevo en 0.9.20</kbd> El valor de *whose* es `written by OAR for this install`,
`written by an
earlier OAR version`, `written by OAR for another install (<folder>)` o
`hand-made`. `install`, `remove` y `oar setup --start` dejan como está una
unidad hecha a mano o de otra instalación, y la nombran; `install` y `remove`
terminan entonces con el código 1:

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

| Opción | Efecto |
|---|---|
| `--replace` | <kbd>Nuevo en 0.9.20</kbd> Reemplaza la unidad hecha a mano por la de esta instalación (`install`) o la elimina (`remove`), después de guardar una copia como `oar.service.bak` a su lado (`oar.service.bak-2` cuando ese nombre ya está ocupado): `Kept a copy of <unit> as <copy>` |

<kbd>Nuevo en 0.9.20</kbd> En un checkout de git, `node bin/oar.js service install` escribe
una unidad que ejecuta `node server/server.js` en el checkout, con la
configuración, los datos y los registros propios del checkout, como hace
`npm start`. Las variables como `COPILOT_WEB_RELAY_DATA_DIR` definidas en tu
shell no se trasladan; `install` nombra cada una y dice que la pongas en un
archivo de `oar.service.d/`. Una unidad hecha a mano solo cuenta como servicio
del checkout cuando su `ExecStart` ejecuta `<checkout>/server/server.js`.

Sin una sesión de usuario de systemd, el comando lo dice y termina con el
código 1. En WSL, el mensaje añade cómo activar systemd: `systemd=true` en
`[boot]` dentro de `/etc/wsl.conf`, y después `wsl --terminate <distro>` desde
Windows.

<a id="service-windows"></a>

### Windows

Una entrada en tu carpeta de Inicio inicia el relay cuando inicias sesión.

| Palabra | Qué hace |
|---|---|
| `install` | Necesita una configuración. Activa el inicio al iniciar sesión; no inicia el relay ahora (`Start it now with: oar start`) |
| `remove` | Lo desactiva: `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | `Autostart: on, at sign-in`, `on, at boot (scheduled task)` u `off` |

Un inicio al encender mediante una tarea programada se configura con
[`oar autostart boot`](#autostart) o en la interfaz web en
**Settings → General → Autostart (Windows)** (Ajustes → General → Inicio automático, Windows) ([Windows](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-boot)). Mientras esa tarea esté lista, `install` y `remove`
se niegan (código 1) con `The relay starts at boot through a scheduled task. Change
that with oar autostart signin|off, or in the web UI: Settings → General →
Autostart (Windows).`; `status` lo indica.

<a id="service-macos"></a>

### macOS

`The service is not supported on macOS yet. Start the relay with: oar start`,
código 1 para cualquier palabra.

Código de salida 0: hecho, o `status`. Código de salida 1: un checkout de git
fuera de Linux, macOS, ninguna sesión de usuario de systemd, ninguna
configuración en `install`, una unidad hecha a mano sin `--replace`, una tarea
de arranque programada en Windows, o el relay no llegó a arrancar tras
`install`. Código de salida 2: una palabra distinta de las tres,
o una segunda palabra.

<a id="autostart"></a>

## `oar autostart` <kbd>Nuevo en 0.9.15</kbd>

```bash
oar autostart [signin | boot | off | status] [--replace]
```

Cambia cómo arranca por sí solo el relay de esta instalación. `oar autostart`
solo es `oar autostart status`. Un checkout de git se rechaza (`This is a git checkout —
autostart is for global installs.`, código 1). `signin` y `boot` necesitan una
configuración; `off` y `status` no. [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows)
explica los modos desde el punto de vista del propietario.

<a id="autostart-windows"></a>

### Windows

| Palabra | Qué hace |
|---|---|
| `signin` | Escribe la entrada en tu carpeta de Inicio y quita la tarea de arranque si la hay (una solicitud de administrador). Imprime `The relay starts when you sign in to Windows.` No inicia el relay ahora |
| `boot` | Registra la tarea programada `oar-relay` y su lanzador (una solicitud de administrador: `Confirm the administrator prompt to register the boot task …`), y quita la entrada de inicio de sesión. Imprime `The relay starts at boot, before anyone signs in (scheduled task \oar-relay).` Si ya está en modo de arranque, no cambia nada y no pide ninguna confirmación; si el lanzador generado falta o es de una versión anterior, vuelve a registrar la tarea, con una solicitud de administrador |
| `off` | Quita la tarea de arranque (una solicitud de administrador) y la entrada de inicio de sesión. `Autostart is off. A running relay keeps running; stop it with: oar stop` |
| `status` | El modo y cada entrada, cada una `(generated by OAR)` o `(hand-made)`; consulta [Estado](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-status) |

La solicitud de administrador aparece en el escritorio del propio PC y se
espera hasta 2 minutos. Solo la llamada a `schtasks` se ejecuta con privilegios
elevados. Una solicitud rechazada no cambia nada (`Nothing changed: the administrator prompt was declined.`).
Tras un cambio con `--replace`, se nombra cada copia: `Kept a copy of <entry>
as <copy>`. Un cambio que falló después de la solicitud restaura las tareas que
eliminó, y su línea de error termina con `Copies kept: …`.

Solo se eliminan o sobrescriben las entradas que generó OAR. Mientras una
entrada creada o editada a mano fuera a quedarse junto al nuevo modo, o fuera a
ser reemplazada por él, no cambia nada y se nombra la entrada; consulta [Entradas que no creó OAR](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-hand-made).

| Opción | Efecto |
|---|---|
| `--replace` | Reemplaza las entradas hechas a mano por las propias de OAR. Antes guarda una copia de cada una, como `<name>.bak` en la carpeta de OAR: la de un lanzador junto a él, el XML exportado de una tarea (`<task>.task.xml.bak`), la de una entrada de Inicio. Sin `--replace`, una entrada hecha a mano nunca se cambia |

Una tarea de arranque que no se puede leer, por ejemplo con *Access is denied*
(Acceso denegado), detiene cualquier cambio, `--replace` incluido: `Nothing changed: the boot task could not be
read (<reason>).`

<a id="autostart-other"></a>

### Linux y macOS

En Linux, las palabras se corresponden con [`oar service`](#service): `signin`
y `boot` ejecutan `oar service install`, `off` ejecuta `oar service remove`,
`status` ejecuta `oar service status`. Con lingering, el servicio arranca al
encender. En macOS:
`Autostart is not supported on macOS yet. Start the relay with: oar start`,
código 1.

Código de salida 0: hecho, o `status`. Código de salida 1: un checkout de git,
macOS, ninguna configuración para `signin` o `boot`, una entrada hecha a mano
que estorba, una solicitud de administrador rechazada o fallida, una tarea de
arranque que no se puede leer, o una entrada de inicio de sesión que no se
puede cambiar; en Linux, los de `oar service`. Código de salida 2: otra
palabra, una segunda palabra u otra opción.

<a id="uninstall"></a>

## `oar uninstall` <kbd>Nuevo en 0.9.15</kbd>

```bash
oar uninstall [--purge] [--yes]
```

Quita OAR de la máquina y conserva tus datos. Un checkout de git se rechaza
(`This is a git checkout — there is no global package to uninstall.`, código 1).
<kbd>Nuevo en 0.9.27</kbd> En una terminal pregunta antes, `Uninstall OAR? The relay stops
and the package is removed (the data stays unless --purge). [y/N]`; sin
terminal necesita `--yes`. Con `--purge` hace después sus preguntas (más
abajo); luego, en orden:

1. Detiene el relay, como hace [`oar stop`](#stop): espera a los turns en
   curso. Un relay que sigue ocupado después termina el comando (`The relay finishes
   its running turns first; it stops by itself after them.`), y no se cambia
   nada más. Un relay que retiene su bloqueo sin responder, mientras trae una
   base de datos o arranca, también lo termina: `The relay (process <pid>) is
   bringing over its database and does not answer yet; once oar status says it
   runs, run oar uninstall again.` o `A relay (process <pid>) holds <lock>
   without answering; stop it (oar stop, or end process <pid>).`
2. Quita las entradas de inicio automático que generó OAR para esta
   instalación: en Windows, la tarea de arranque (una solicitud de
   administrador) con su lanzador y el XML de la tarea, y la entrada de inicio
   de sesión; en Linux, la unidad de systemd, si es la que escribió
   `oar service install`. Después, el envoltorio de la extensión de la CLI de
   Copilot en `~/.copilot/extensions/web-relay/` que `oar copilot` de una
   versión anterior escribió para esta instalación.
   Una entrada o un envoltorio creados o cambiados a mano, o de otra
   instalación, se quedan y se nombran (`Left as it is: <path> (hand-made)`).
3. Con `--purge`, elimina los datos (más abajo).
4. Inicia `npm uninstall -g @oar-sh/oar` en segundo plano, con el npm que está
   junto al Node.js que ejecuta `oar` y en el prefijo en el que está el paquete
   (en Windows, `npm.cmd`). npm
   no puede quitar un paquete mientras se ejecuta, así que esto espera a que
   `oar` haya terminado (hasta 2 minutos) y después escribe el resultado de npm
   en `oar-uninstall.log`: en la carpeta `logs` de OAR o, con `--purge`, en la
   carpeta temporal.

Termina con lo que hizo:

```text
[oar] Done: stopped the relay.
[oar] Done: removed C:\Users\dev\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\oar-web-relay.cmd.
[oar] Your data stays in C:\Users\dev\AppData\Roaming\oar (config, database, uploads, logs). A later install picks it up again; delete the folder yourself if you no longer need it.
[oar] npm removes @oar-sh/oar once this command has ended (log: C:\Users\dev\AppData\Roaming\oar\logs\oar-uninstall.log).
```

Cuando la carpeta de datos está fuera de la carpeta de estado, la línea nombra
ambas. Los workers de sesión siguen ejecutándose cuando el relay se detiene, y
npm no puede quitar los archivos que retiene un programa en ejecución. Cuando
todavía se ejecutan programas desde el paquete, el comando indica sus ids de
proceso, y npm deja sus archivos en una carpeta oculta `.oar-*` junto a donde
estaba el paquete; el registro indica esa carpeta. Elimínala cuando hayan
terminado, como muy tarde tras reiniciar la máquina.

Si un paso falla, el comando se detiene con el motivo (por ejemplo `Uninstall
stopped: <reason>.` o `The relay did not stop.`), después `Done: …` y
`Not done: the autostart entries; the package.` (con `--purge` también `the
data`), y `Run oar uninstall again once that is sorted out.` (con
`--purge`: `oar uninstall --purge`).

| Opción | Efecto |
|---|---|
| `--purge` | También elimina para siempre la carpeta de estado: la configuración, la base de datos con todas las conversaciones, <kbd>Nuevo en 0.9.20</kbd> sus copias de seguridad, los archivos subidos y los registros, <kbd>Nuevo en 0.9.24</kbd> y los SDK de agentes de `sdks/`; una carpeta que `OAR_SDK_DIR` pone fuera de la carpeta de estado se queda. Primero dice `--purge deletes <folder> for good: …` y después te pide que escribas `delete` (`Type "delete" to confirm: `); cualquier otra cosa lo termina con `Not confirmed. Nothing was changed.` Ctrl+C, o no tener entrada que leer, lo termina con el código de salida 130 sin cambiar nada |

Con `--purge`, algunas carpetas reciben una pregunta propia, `[y/N]`, después
de `delete`: la carpeta de estado cuando está dentro de un checkout de git,
`rescued-package-data` (datos que una versión anterior guardaba dentro de su
paquete) y una carpeta de datos fuera de la carpeta de estado (`dataDir` en la
configuración, o `COPILOT_WEB_RELAY_DATA_DIR`). Escribas lo que escribas,
`--purge` no elimina nada en una carpeta de estado que sea la raíz de una
unidad o de un sistema de archivos, tu carpeta personal o una carpeta por
encima de ella, una carpeta del sistema o una carpeta por encima de una, una
carpeta dentro de la carpeta de Windows, un checkout de git, o una carpeta sin
una configuración ni una base de datos de OAR dentro:
`--purge deletes nothing in <folder> (<reason>). Nothing was changed.`
Una carpeta adicional así no se ofrece (`Not deleted, and not offered: …`).
<kbd>Nuevo en 0.9.20</kbd> Las copias de seguridad de un `dbBackups.dir` fuera de la
carpeta de estado no se eliminan: `Not deleted: the database backups in <folder> (dbBackups.dir in the
config); delete them yourself if you want them gone.`

Código de salida 0: se ha iniciado la eliminación del paquete. Código de salida
1: un checkout de git; una carpeta de estado que `--purge` rechaza; no se
escribió `delete`; un relay que no se detuvo o que retiene su bloqueo sin
responder; una entrada de inicio automático que no se pudo quitar (una
solicitud rechazada, una tarea de arranque que no se puede leer); una carpeta
que no se pudo eliminar; npm no se pudo iniciar (`remove it yourself: npm
uninstall -g @oar-sh/oar`). Código de salida 2: otra opción. Código de salida
130: Ctrl+C en una pregunta.

<a id="copilot"></a>

## `oar copilot`

Se eliminó en 0.9.28, junto con la sesión de terminal de Copilot que abría.
Copilot se ejecuta en la página web del relay; inicia el relay con
[`oar start`](#start) o con el [servicio](#service). `oar copilot`,
`oar -- <args>`, `--install-extension` y `--no-install-extension` imprimen ahora
el texto de uso tras esta línea y terminan con el código 2:

```text
[oar] oar copilot was removed: Copilot runs in the relay's web page. Start the relay with: oar start
```

[`oar update`](#update) y el primer arranque del relay quitan el envoltorio que
`oar copilot` escribió en `~/.copilot/extensions/web-relay/`; consulta
[Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#outside).

<a id="doctor"></a>

## `oar doctor`

```bash
oar doctor
```

Imprime lo que encuentra `oar`. Sin opciones, no cambia nada, termina con el
código 0.

```text
OAR 0.9.28
  node          : v22.13.0 (linux)
  mode          : global install
  state root    : /home/dev/.oar
  config        : /home/dev/.oar/config.json
  port          : 3333 (localhostOnly: yes)
  owner token   : set (hashed)
  tunnel        : disabled
  database      : /home/dev/.oar/data/copilot.db (12.4 MB)
  backups       : /home/dev/.oar/backups
                  at start: on, keep 2
                  last: written oar-0.9.23-20261108-091500-pre-update.db (12.1 MB), 3 h ago
                  this relay's (1 of 2):
                    oar-0.9.23-20261108-091500-pre-update.db  12.1 MB, 3 h ago
                  other files here (not rotated):
                    MIGRATION.md  0.0 MB
  provider CLIs :
    copilot       : GitHub Copilot CLI 1.0.82.
    claude        : 2.1.0 (Claude Code)
    grok          : not found
  agent SDKs    : /home/dev/.oar/sdks
    claude        : 0.3.319 ready
    cursor        : 1.3.1 not installed (installs on first setup or first chat)
```

| Línea | Significado |
|---|---|
| `mode` | `global install` o `git checkout` |
| `state root` | La carpeta de estado; `(repo-local server/)` en un checkout de git |
| `config` | La ruta de la configuración, con `(missing — run: oar setup)` cuando no hay ninguna; entonces se omiten `port`, `owner token` y `tunnel` |
| `port` | El puerto de la configuración; `localhostOnly: yes` es solo esta máquina, `no` es la red |
| `owner token` | <kbd>Nuevo en 0.9.27</kbd> `set (hashed)` cuando el relay guarda el hash de un token; nunca el token. Antes de 0.9.27 la línea era `auth token`, `set` o `MISSING` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` o `managed, cannot start: <reason>` |
| `database` | La ruta y el tamaño en MB, o `(not created yet)`. <kbd>Nuevo en 0.9.20</kbd> El archivo es `oar.db`, o `copilot.db` en una instalación anterior a 0.9.20. Las líneas de debajo nombran lo que es raro: `copilot.db` junto a `oar.db` (el siguiente arranque compara los dos), o un `-wal` o un `-shm` sin su base de datos |
| `backups` | <kbd>Nuevo en 0.9.20</kbd> La carpeta de copias de seguridad, o por qué no se escribe nada allí. Debajo: si el relay hace copia al arrancar y cuántas conserva, el último resultado (`written <file>`, o `skipped:` o `failed:` con el motivo), las copias propias de este relay y los demás archivos de la carpeta, que nunca rotan. Consulta [Copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) |
| `provider CLIs` | `copilot`, `claude` y `grok`: la primera línea de `<cli> --version` (recortada a 60 caracteres), `installed` si no hay ninguna, `not found` si el comando falla o no existe (límite de 5 segundos; <kbd>Nuevo en 0.9.28</kbd> 30 segundos para `copilot`, cuya primera ejecución tras una instalación o una actualización lo desempaqueta). Antes de 0.9.28, la primera línea era `gh (Copilot)`, la CLI de GitHub. <kbd>Nuevo en 0.9.24</kbd> Cursor no tiene línea aquí: no necesita CLI, y su SDK está bajo `agent SDKs` |
| `agent SDKs` | <kbd>Nuevo en 0.9.24</kbd> La carpeta de los SDK y después una línea por SDK con la versión que fija esta versión y su estado: `ready`; `not installed (installs on first setup or first chat)`; `<version> installed; the relay installs <pinned> at its next start or first chat` tras una actualización; `not available on this platform`. `koffi` solo aparece en Windows. En un checkout de git que ejecuta sus devDependencies, la primera línea dice `from the checkout's node_modules (OAR_AGENT_SDK_SOURCE=store uses the store)`, y cada SDK `from the checkout (devDependency)`. Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks) |
| `warning` | En WSL, cuando Windows ocupa el puerto del relay |

<a id="backup"></a>

## `oar backup` <kbd>Nuevo en 0.9.20</kbd>

```bash
oar backup [--reason <text>]
```

Copia la base de datos del relay en la carpeta de copias de seguridad, de
forma segura también mientras el relay se ejecuta. La copia se llama
`oar-<version>-<time>-manual.db`, o lleva el motivo que indiques en lugar de
`manual`: `--reason before-cleanup` o `--reason=before-cleanup`, reducido a
minúsculas, dígitos y guiones. Cuenta para `dbBackups.keep` igual que las
copias que hace el relay al arrancar una versión nueva, y se aplican la misma
rotación y las mismas omisiones; consulta
[Copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup). También funciona en un checkout de git, como `node bin/oar.js backup`.

Nunca crea una base de datos: `No database in <folder> to back up (neither
oar.db nor copilot.db).` Cuando se está ejecutando otra copia de la misma base
de datos: `Not
backing up now: another backup of this database is running (process <pid>);
run oar backup again once it is done.`

Código de salida 0: se escribió una copia, o se omitió con un aviso (un disco
lleno, una carpeta con un archivo `DO_NOT_TOUCH`). Código de salida 1: no se
pudo hacer ninguna copia.

<a id="help"></a>

## `oar help` y `oar version`

```bash
oar help          # also: oar --help, oar -h, oar <command> --help
oar version       # also: oar --version, oar -v
```

`help` imprime el texto de uso. `version` imprime la versión instalada, por
ejemplo `0.9.20`. Ambos terminan con el código 0. `--version` y `-v` solo
funcionan sin comando.

<a id="files"></a>

## Dónde guarda `oar` sus archivos

`oar` trabaja sobre una instalación: el paquete desde el que se inició y su
carpeta de estado.

| Instalación | Carpeta de estado | Configuración | Datos | Registros |
|---|---|---|---|---|
| Global, macOS y Linux | `~/.oar` | `config.json` dentro de ella | `data/` | `logs/` |
| Global, Windows | `%APPDATA%\oar` | `config.json` dentro de ella | `data\` | `logs\` |
| Checkout de git | `server/` del checkout | `server/config.json` | `server/data/` | `~/.config/copilot-remote/logs` (Windows: `%LOCALAPPDATA%\copilot-remote\logs`); `npm start` escribe en `server/logs` |

`OAR_STATE_ROOT` traslada la carpeta de estado de una instalación global. Una
carpeta de paquete que contiene `.git` cuenta como checkout de git. La carpeta
de datos contiene la base de datos, <kbd>Nuevo en 0.9.20</kbd> `oar.db` o, en instalaciones más antiguas, `copilot.db`, el archivo de bloqueo
`relay-server.lock` y, entre un `oar setup` y el reinicio que lo aplica,
`relay-previous.json`. Los registros son `server.log` y `server-err.log`. Otros
sitios en los que escribe `oar`:
`~/.config/systemd/user/oar.service` (servicio de Linux), `oar-web-relay.cmd`
en la carpeta de Inicio de Windows, `oar-web-relay-launcher.cmd`, el XML de la
tarea de arranque, `oar-relay-elevate.ps1`, `oar-web-relay.log` y
`oar-web-relay-launcher.log` en `%APPDATA%\oar`.
`oar update` y `oar uninstall` quitan `~/.copilot/extensions/web-relay/extension.mjs`,
que escribió `oar copilot` de una versión anterior.
<kbd>Nuevo en 0.9.15</kbd> `oar autostart --replace` guarda sus copias como `<name>.bak` en
la carpeta de estado, <kbd>Nuevo en 0.9.20</kbd> `oar service --replace` guarda su copia
como `oar.service.bak` junto a la unidad, `oar backup` escribe en `backups/`
de la carpeta de estado, y `oar uninstall` escribe `oar-uninstall.log` en la
carpeta de registros (con `--purge`, en la carpeta temporal).

<a id="env"></a>

### Variables de entorno

| Variable | La usa | Efecto |
|---|---|---|
| `OAR_STATE_ROOT` | todos | La carpeta de estado de una instalación global |
| `OAR_SDK_DIR` | `sdk`, `doctor` | <kbd>Nuevo en 0.9.24</kbd> La carpeta de los SDK de agentes en lugar de `sdks` en la carpeta de estado, como para el relay |
| `OAR_AGENT_SDK_SOURCE` | `sdk`, `doctor` | <kbd>Nuevo en 0.9.24</kbd> `store` hace que un checkout de git use la carpeta de los SDK e ignore los paquetes de SDK instalados a mano en su `node_modules`. <kbd>Nuevo en 0.9.42</kbd> Un checkout usa la carpeta de los SDK de todos modos cuando no hay tales paquetes |
| `OAR_NO_UPDATE_CHECK` | `update` | `1` bloquea la petición del manifiesto; `--to` sigue funcionando |
| `OAR_UPDATE_MANIFEST_URL` | `update` | Otra URL para el manifiesto |
| `COPILOT_WEB_RELAY_LOG_DIR` | todos | Otra carpeta de registros |
| `COPILOT_WEB_RELAY_DATA_DIR` | `start`, `restart`, `setup`, `uninstall`, inicio automático de Windows | Se pasa al relay como su carpeta de datos cuando estos lo inician, salvo el servicio de Linux. `setup` migra a ella, y `uninstall` la nombra y la ofrece con `--purge`. El propio `oar` busca el archivo de bloqueo en la carpeta de datos predeterminada |
| `COPILOT_CLOUDFLARED_MODE`, `COPILOT_CLOUDFLARED_TOKEN`, `COPILOT_CLOUDFLARED_BINARY` | `status`, `doctor` | Cambian la línea `Tunnel:` de `status` y la línea `tunnel` de `doctor`, igual que cambian el [túnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29) del relay |
| `COPILOT_CONFIG_HOME` | `update`, `uninstall` | La carpeta personal de Copilot en la que buscan el envoltorio que escribió un `oar copilot` anterior; predeterminada: `~/.copilot` |
| `APPDATA`, `USERPROFILE`, `LOCALAPPDATA`, `XDG_CONFIG_HOME` | todos | Ubicaciones de carpetas de Windows y heredadas |
| `NO_COLOR` | menú | Desactiva los colores |
| `PATH` | `service install` | El servicio recibe este `PATH` (más `~/.local/bin` y la carpeta del Node.js) |

<a id="finding"></a>

### Cómo encuentra `oar` el relay

`oar` lee el puerto del `config.json` de la instalación y consulta
`http://localhost:<port>/api/status` con un token: <kbd>Nuevo en 0.9.27</kbd> su propio
[token de agente](#agent-token), creado a partir de una clave en la carpeta de
datos del relay, ya que ningún archivo contiene el token del relay:

| Respuesta | `oar` la interpreta como |
|---|---|
| El estado de un relay | El relay se está ejecutando |
| Cualquier otra respuesta (un token incorrecto, otro programa), o ninguna respuesta en 2,5 segundos | El puerto lo ocupa otro programa, o un relay con otro token |
| La conexión se rechaza | El relay está detenido |

Un archivo de bloqueo no es ninguna prueba: puede sobrevivir a su relay.
`oar start` espera a un relay que lo retiene y todavía no responde, y solo
elimina un bloqueo escrito por una versión anterior.
`oar update` toma un bloqueo vivo como un relay en ejecución. `oar uninstall`
no continúa mientras un proceso vivo lo retenga. Entre un `oar setup` que
cambió el puerto o el token y el reinicio que lo aplica, el relay sigue
respondiendo con los anteriores; `oar` lo encuentra a través de
`relay-previous.json` y dice que se ejecuta con sus ajustes anteriores.

Con el servicio instalado en Linux, `start` pasa por systemd, y
<kbd>Nuevo en 0.9.20</kbd> `stop` y `restart` también le piden al relay a través de su
propia interfaz, que espera hasta que no haya ningún turn en curso; solo
`--now`, o un relay que no responde, pasa por systemd al instante. Sin el
servicio, `start` lanza un proceso desacoplado y `stop` y `restart` usan la
interfaz propia del relay. En Windows, el inicio automático nunca
interviene en `start`; `status` muestra `Service: installed` cuando el inicio
automático o la tarea de arranque están activados.

<a id="wsl"></a>

### WSL

En WSL, `oar` detecta la distribución (`WSL_DISTRO_NAME` o `WSL_INTEROP`, o la
versión del kernel) y pregunta a Windows qué programa ocupa un puerto.
`oar setup` rechaza un puerto que ocupa Windows. `oar setup`, `start`, `status`
y `doctor` imprimen
`Windows holds port <port> (<program>): a browser on Windows reaches that
program, not this relay. Pick another port: oar setup --port N`. Con el acceso
LAN activado en la red predeterminada de WSL, `oar url` dice que la dirección
es interna de WSL.

<a id="exit-codes"></a>

## Códigos de salida

| Código | Significado | Comandos |
|---|---|---|
| 0 | Hecho; en `stop` y `restart`, también cuando el relay sigue ocupado y termina por sí solo | todos; `status` solo cuando el relay se está ejecutando |
| 1 | El comando no pudo hacer lo que pediste: no hay configuración, es un checkout de git, el puerto está ocupado, el relay no llegó a arrancar o no aceptó la petición, `npm install` falló, <kbd>Nuevo en 0.9.23</kbd> el binding de SQLite no se compiló, <kbd>Nuevo en 0.9.24</kbd> un SDK de agentes no se instaló, se rechazó una solicitud de administrador, una entrada de inicio automático o una unidad hecha a mano estorba, no se confirmó `--purge`, no se pudo hacer ninguna copia de seguridad; también un error inesperado | `setup`, `start`, `stop`, `restart`, `url`, `update`, `build-native`, `sdk install`, `service`, `autostart`, `uninstall`, `backup` |
| 2 | Error de uso: comando u opción desconocidos, un valor que falta, un `--port` o un `--autostart` incorrectos, `--lan` con `--local`, <kbd>Nuevo en 0.9.24</kbd> `oar sdk install` sin el SDK, <kbd>Nuevo en 0.9.28</kbd> el eliminado `oar copilot` | todos |
| 3 | El relay no se está ejecutando (detenido, ocupado por otra cosa o sin configurar) | solo `status` |
| 4 | <kbd>Nuevo en 0.9.46</kbd> Un proceso vivo del relay tiene el bloqueo pero no responde | solo `status` |
| 78 | <kbd>Nuevo en 0.9.46</kbd> `CLI_VERSION_MISMATCH`: este `oar` no coincide con el relay o la base de datos (consulta [Comprobación de versión](#version-check)) | `start`, `restart`, `update`, `backup`, `setup`, `service`, `autostart`, `uninstall`, `build-native`, `sdk` |
| 130 | Ctrl+C en una pregunta o en el menú | `setup`, `uninstall`, el menú |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/oar-command/">oar.sh/es/docs/reference/oar-command/</a>. Los cambios hechos aquí se sobrescriben.</sub>
