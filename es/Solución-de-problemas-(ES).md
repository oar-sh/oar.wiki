<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Troubleshooting) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9A%BE%E8%A7%A3%E7%AD%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%96%91%E9%9B%A3%E6%8E%92%E8%A7%A3-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Empieza aquí cuando algo no funcione. Las primeras secciones son las
comprobaciones que sirven para casi todo. Las tablas que vienen después llevan
de lo que ves a la página que tiene la solución. La mayoría de esas páginas
terminan con su propia sección de solución de problemas; esta página no las repite.

<a id="first-steps"></a>

## Primeros pasos

En la máquina del relay, en un terminal:

```bash
oar status
oar doctor
```

1. **`oar status`** dice si el relay responde. Compara sus primeras líneas
   con la tabla de abajo.
2. **`oar doctor`** muestra la instalación, la configuración y las CLI de proveedores que
   encuentra. No cambia nada y siempre termina con 0, así que lee las líneas.
3. **Mira el navegador.** El punto de estado y los banners indican si el
   problema está entre el navegador y el relay o detrás del relay.
4. **Lee el registro** que corresponde al problema ([Registros](#logs)).
5. **Reinicia lo más pequeño** que pueda ayudar ([Reiniciar](#restarting)).

Los dos comandos se describen en [El comando `oar`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#status).

<a id="status"></a>

### Leer `oar status`

| Línea | A qué apunta |
|---|---|
| `Not set up yet — run: oar setup` | No hay configuración en esta instalación. Ejecuta `oar setup`. [Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#setup) |
| `The relay is running on port <port> (<access>): <url>` | El relay está bien. Abre la URL e inicia sesión con tu token del relay, o con un [enlace de inicio de sesión](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device). Entonces el problema está en el navegador, el inicio de sesión o una sesión |
| `The relay is stopped (port <port>, <access>). Start it with: oar start` | Nada responde en el puerto. Ejecuta `oar start` y lee [Instalar y arrancar](#starting) si falla |
| `Port <port> is held by another program, or by a relay with another token.` | Otro programa usa el puerto, o sigue en marcha un relay antiguo con un token anterior. Consulta [Si no arranca](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#troubleshooting) |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | Cambiaste el puerto, el token o el acceso con `oar setup`. Ejecuta `oar restart` |
| `Service: <state>` | El servicio de arranque al iniciar sesión. Consulta [Arrancar al iniciar sesión](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#troubleshooting) |
| `Tunnel: <state>` | El túnel de Cloudflare integrado. Consulta [Túnel de Cloudflare](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29#troubleshooting) |
| `The relay is not answering (…): process <pid> holds its lock …` | <kbd>Nuevo en 0.9.46</kbd> El relay está arrancando, recuperándose tras un fallo, trayendo una base de datos o fallando al arrancar una y otra vez. Espera un minuto y vuelve a preguntar; si sigue así, lee el final del `relay-console.log` que nombra la línea. `oar status` nunca inicia ni detiene nada y no toca el bloqueo |
| `The relay is on hold …` | <kbd>Nuevo en 0.9.46</kbd> Su disco no admite escrituras. Consulta [Relay en pausa](#storage-hold) |
| `This oar (…) is older than …` o `is newer than …` | <kbd>Nuevo en 0.9.46</kbd> Este `oar` no coincide con el relay. Consulta [Otro oar en esta máquina](#another-oar) |

El código de salida 3 significa que el relay no está en marcha, que otra cosa ocupa el puerto
o que no hay configuración. El código de salida 0 significa que el relay está en marcha
(<kbd>Nuevo en 0.9.46</kbd> también en pausa). <kbd>Nuevo en 0.9.46</kbd> El código de salida 4
significa que un proceso vivo del relay tiene el bloqueo pero no responde.

<a id="doctor"></a>

### Leer `oar doctor`

| Línea | Lo que te dice |
|---|---|
| `OAR <version>` y `node` | La versión de OAR y el Node.js que ejecuta `oar`. Incluye ambos en un informe |
| `mode` | *git checkout* (checkout de git): `oar update` y `oar service` se niegan a funcionar ahí. *global install* (instalación global) es el caso normal |
| `state root` y `config` | Qué instalación mira el comando. Dos instalaciones en una máquina tienen dos de cada. `(missing — run: oar setup)` tras la ruta de la configuración significa que no hay configuración; entonces se omiten `port`, `auth token` y `tunnel` |
| `port` | El puerto y quién puede llegar a él. `localhostOnly: yes` significa solo esta máquina; otros dispositivos necesitan `oar setup --lan` o un túnel |
| `auth token` | `MISSING` significa que no hay ningún token definido. Ejecuta `oar setup` |
| `tunnel` | `disabled`, `managed (cloudflared: <path>)` o `managed, cannot start: <reason>`. El motivo nombra lo que falla, por ejemplo que falta `cloudflared` |
| `database` | La base de datos que usa esta instalación, con su tamaño: <kbd>Nuevo en 0.9.20</kbd> `oar.db`, o `copilot.db` en una instalación anterior a 0.9.20. `(not created yet)` significa que el relay nunca se ejecutó desde esta instalación. Si faltan tus conversaciones, o los mensajes se quedan pendientes, comprueba que es la base de datos que esperas ([Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock)). Una línea debajo nombra un segundo archivo de base de datos o un `-wal` suelto que impide el siguiente arranque ([Instalar y arrancar](#starting)) |
| `backups` | <kbd>Nuevo en 0.9.20</kbd> La carpeta de copias de seguridad, el resultado de la última copia y las copias que hay allí. `skipped:` o `failed:` significa que la última versión nueva arrancó sin copia ([Instalar y arrancar](#starting)) |
| `provider CLIs` | `gh (Copilot)`, `claude` y `grok` muestran su versión, o `not found`. Doctor busca con el `PATH` de tu terminal; un servicio tiene el `PATH` del momento en que se instaló ([Arrancar al iniciar sesión](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#troubleshooting)). <kbd>Nuevo en 0.9.24</kbd> Cursor no necesita CLI y no tiene línea aquí |
| `agent SDKs` | <kbd>Nuevo en 0.9.24</kbd> La carpeta de los SDK y, para `claude`, `cursor` y, en Windows, `koffi`, la versión fijada y su estado: `ready`, `not installed …` o `not available on this platform`. Consulta [SDK de agentes](#agent-sdks) |
| `warning` | En WSL, Windows ocupa el puerto del relay. Elige otro con `oar setup --port <port>` |

Doctor muestra la carpeta de estado, no la carpeta de registros, y no dice si
el relay está en marcha: eso lo hace `oar status`. Dónde están los registros se explica en
[Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs).

<a id="logs"></a>

## Registros

| Problema | Lee |
|---|---|
| El relay no arranca, o se detiene | `server-err.log` en la carpeta de registros, pero solo cuando `oar start` arrancó el propio relay en segundo plano. Con el servicio de Linux los errores de arranque están en el journal (`journalctl --user -u oar`), no en `server-err.log`; consulta [Estado y registros](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux-logs) |
| Cualquier cosa que hizo el relay: vistas previas, túneles, actualizaciones, reinicios | `relay-console.log`. Muestra tu token de acceso como `[token]` |
| Una conversación no responde, o su agente se detiene | `worker-<session>.log`, el worker de esa conversación |
| El servicio no arranca | `systemctl --user status oar`, luego `journalctl --user -u oar` |

Todos los archivos de registro, su rotación y la carpeta en un checkout de git están en
[Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs).

<a id="browser"></a>

### En el navegador

- **El punto de estado** arriba de la lista de conversaciones: gris es *Web relay
  unreachable* (Relay web inaccesible) (el navegador no puede llegar al relay), verde es *Web relay
  reachable* (Relay web accesible), ámbar es el relay alcanzado a través de un túnel de Cloudflare
  conectado. El tooltip dice más, por ejemplo cuántos workers están ocupados.
  [El punto de estado](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#dot)
- **El banner** `CLI is offline — messages will queue until it reconnects`
  y **CLI offline** (CLI sin conexión) en la barra lateral significan que ningún worker de sesión se ha reportado en
  10 segundos. En un relay inactivo es normal: envía un mensaje y el banner
  desaparece. Si se queda, lee el registro del worker (<kbd>Nuevo en 0.9.30</kbd>
  [**📜 Worker log**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#worker-log) en el menú `︙`).
  [Cuando no se puede llegar al agente](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#offline)
- <kbd>Nuevo en 0.9.26</kbd> **Fórmulas que se muestran tal como se escribieron**, como
  `$x^2$`: el navegador no pudo cargar KaTeX. <kbd>Nuevo en 0.9.33</kbd> Viene del propio relay
  (`vendor/` bajo la dirección del relay), así que no hace falta acceso a
  internet: un proxy o un bloqueador de contenido por el medio frena esos
  archivos, o los reescribe de modo que su hash de integridad ya no coincide, o
  la página es una copia anterior a una actualización; vuelve a cargarla. Una sola fórmula que se
  muestra tal como se escribió mientras las demás se componen no se pudo leer.
  [Fórmulas](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#formulas)

<a id="restarting"></a>

### Reiniciar

| Qué | Cuándo | Cómo |
|---|---|---|
| El agente de una conversación | Una conversación está atascada, **Stop** (Detener) no funciona, o el agente debe tomar ajustes nuevos | **☠️ Kill session** (Matar la sesión) en el menú `︙`. El historial y la queue se quedan; el siguiente mensaje arranca un worker nuevo. [Kill session](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#kill) |
| El relay | Una versión nueva, una configuración cambiada, una CLI de proveedor recién instalada | `oar restart` en la máquina del relay, o **🌄 Restart web relay** (Reiniciar el relay web) en el menú `︙`. Los dos esperan a los turns en curso, <kbd>Nuevo en 0.9.20</kbd> también con el servicio de Linux; `oar restart --now` no espera. [Reiniciar el relay](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart) |

<a id="symptoms"></a>

## Síntomas

<a id="starting"></a>

### Instalar y arrancar

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| El relay no arranca: *…relay-secrets.json exists but cannot be read* (código de salida 78) | <kbd>Nuevo en 0.9.27</kbd> El archivo con el hash del token del relay está ahí, pero el usuario del relay no puede leerlo, u otro programa lo tiene abierto. El relay no crea un token nuevo encima | Corrige el propietario y los permisos del archivo (`chmod 600`, propiedad del usuario del relay), o cierra lo que lo tiene abierto, y luego `oar start`. El supervisor y el servicio de systemd no reintentan con el código de salida 78. [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#contents) |
| El relay no arranca: *Not starting (DB_SCHEMA_NEWER): this database was written by a newer OAR* (código de salida 78) | <kbd>Nuevo en 0.9.46</kbd> Se arrancó un OAR más antiguo sobre una base de datos que escribió uno más nuevo, normalmente un `oar` global antiguo o un checkout antiguo. No cambió nada en la base de datos | Arranca el OAR más nuevo (consulta [Otro oar en esta máquina](#another-oar)) o, para volver al más antiguo, restaura una copia de seguridad hecha antes de que la versión más nueva se ejecutara por primera vez ([Restaurar una copia de seguridad de la base de datos](#restore-backup)). El supervisor y el servicio de systemd no reintentan con el código de salida 78 |
| `oar` dice *CLI_VERSION_MISMATCH* (código de salida 78) | <kbd>Nuevo en 0.9.46</kbd> Este `oar` es más antiguo que el esquema del relay o de la base de datos, así que rechaza los comandos que ejecutan el relay o escriben sus datos; o es más nuevo que un relay en ejecución y se niega a iniciar un segundo relay a su lado | Uno más antiguo no puede actualizarse a sí mismo: vuelve a instalarlo con el npm de su propio Node.js (`npm install -g @oar-sh/oar`), o haz `git pull` en un checkout. Uno más nuevo: `oar restart` pasa el relay a esta versión (`--force` inicia igualmente un segundo relay). [Otro oar en esta máquina](#another-oar), [Comprobación de versión](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#version-check) |
| Una barra roja dice *Relay on hold* (Relay en pausa) | <kbd>Nuevo en 0.9.46</kbd> El disco con la base de datos del relay está casi lleno o no admite escrituras | [Relay en pausa](#storage-hold) |
| `oar copilot` u `oar -- <args>` dice `oar copilot was removed` | <kbd>Nuevo en 0.9.28</kbd> La sesión de terminal de Copilot ya no existe; Copilot se ejecuta en la página web del relay | Inicia el relay con `oar start`, o con el servicio. [`oar copilot`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#copilot) |
| `npm install -g @oar-sh/oar` falla con `EACCES` | La carpeta global de npm necesita root | Usa el instalador, no `sudo`. [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#troubleshooting) |
| Node.js demasiado antiguo o no encontrado; `oar: command not found`; `oar` bloqueado en PowerShell | Node.js anterior a 22.13, o el `PATH` no se ha recargado | [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#troubleshooting) |
| La instalación de 0.9.22 o anterior falla con errores de node-gyp o prebuild | No hay un `better-sqlite3` precompilado para tu plataforma | [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#troubleshooting) |
| `[startup] better-sqlite3 has no prebuilt SQLite binding for <platform>-<arch>, and it has not been built here yet.` y el relay termina | <kbd>Nuevo en 0.9.23</kbd> Termux, ARM de 32 bits o FreeBSD: ahí no se incluye ningún binding precompilado, y no se ha compilado | Ejecuta `oar build-native` y vuelve a arrancar el relay. Necesita Python 3, make y un compilador de C++; en Termux ejecuta antes `pkg install python clang make`. [Termux, ARM de 32 bits, FreeBSD](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#build-native). Las líneas están en `server-err.log` si `oar start` arrancó el relay, si no en el journal |
| `[startup] The SQLite binding that better-sqlite3 ships for <platform>-<arch> does not load on this system …` y `Update the operating system, or run the relay on a supported one.` | <kbd>Nuevo en 0.9.23</kbd> El binding incluido no carga; en Linux, normalmente porque la glibc es anterior a 2.34 | Actualiza el sistema operativo, o quédate en 0.9.22 hasta que esté actualizado; `oar build-native` no sirve ahí. [Linux necesita glibc 2.34](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#glibc), [Volver a 0.9.22](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade) |
| `Port 3333 is in use by another program ...` | Otro programa o un relay antiguo ocupa el puerto | [Si no arranca](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#troubleshooting) |
| `The relay did not come up — see …/server-err.log` | El relay arrancó y terminó | [Si no arranca](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#troubleshooting) |
| `Relay already running` o `Relay appears to be owned by another live process`, código de salida 78 | Un segundo relay en la misma carpeta de datos | Sigue la indicación del final de la línea (`oar stop, or end process <pid>`). [Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock) |
| `[data] Not starting: each database has changes newer than the other's` | <kbd>Nuevo en 0.9.14</kbd> El relay encontró una base de datos anterior en la que se ejecutaba, y las dos contienen trabajo | Quédate con una, mueve los `copilot.db`, `-wal` y `-shm` de la otra a una carpeta tuya, luego `oar start`. [Notas de actualización de 0.9.14](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14) |
| `[data] Not starting: …` y `Both …copilot.db and …oar.db are there; nothing was changed in either.`, código de salida 78 | <kbd>Nuevo en 0.9.20</kbd> La carpeta de datos contiene los dos nombres de base de datos, y `copilot.db` tiene trabajo más reciente, o cada una tiene algo que le falta a la otra; suele pasar al volver a una versión anterior a 0.9.20 sin devolver a `oar.db` su nombre anterior | Quédate con la que vas a seguir usando: detén el relay, mueve los tres archivos de la otra (`copilot.db`, `copilot.db-wal`, `copilot.db-shm`, o los mismos de `oar.db`) a una carpeta tuya y vuelve a arrancar. Un `copilot.db` sin trabajo se aparta solo. [Dos archivos de base de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#two-databases) |
| `[data] Not starting: …oar.db-wal is there without …oar.db`, código de salida 78 | <kbd>Nuevo en 0.9.20</kbd> Un cambio de nombre hecho a mano dejó atrás el `-wal` o el `-shm` de una base de datos. Una base de datos a la que más tarde se diera el nombre `oar.db` absorbería sus páginas y perdería las filas escritas desde entonces | Mueve el archivo a una carpeta tuya y vuelve a arrancar. Antes de renombrar a mano una base de datos, asegúrate de que no hay ningún `-wal` ni `-shm` con el nombre nuevo |
| `[backup] skipped: …` o `[backup] failed: …` en el registro, en **ℹ️ About OAR** (Acerca de OAR) o en `oar doctor` | <kbd>Nuevo en 0.9.20</kbd> Una versión nueva arrancó sin copia de la versión anterior: poco espacio en disco, una carpeta de copias de seguridad con un archivo `DO_NOT_TOUCH`, o un `dbBackups.dir` relativo | Resuelve la causa y ejecuta `oar backup`. [Copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) |
| `[oar] The relay … is bringing over the database it ran on until now …` | <kbd>Nuevo en 0.9.14</kbd> El primer arranque tras la actualización copia una base de datos grande | Espera; responde en cuanto termina. No arranques un segundo relay. [Notas de actualización de 0.9.14](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14) |
| Tras actualizar, han desaparecido las conversaciones de un relay de inicio automático de Windows o de `gh copilot` | Antes de 0.9.14 ese relay guardaba sus datos dentro del paquete | [Notas de actualización de 0.9.14](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14) |
| `[startup] Cannot create …` o `… is a file, not a folder`, código de salida 78 | <kbd>Nuevo en 0.9.14</kbd> No se puede crear la carpeta de datos o de archivos subidos, por ejemplo porque falta su unidad | Haz que la unidad o la carpeta estén disponibles. [Esperar a TEMP y a la unidad de datos](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-wait) |
| `No systemd user session here`, `Could not enable lingering`, el relay desaparece tras reiniciar la máquina | No hay sesión de usuario de systemd, o lingering está desactivado | [Arrancar al iniciar sesión](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#troubleshooting) |
| WSL: el navegador de Windows muestra otra página o rechaza el token | Windows ocupa el puerto | `oar setup --port <port>`. [Si no arranca](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#troubleshooting) |
| Con el servicio, las sesiones no encuentran una herramienta o `node` | El servicio conserva el `PATH` del momento en que se instaló | [Arrancar al iniciar sesión](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#troubleshooting) |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | <kbd>Nuevo en 0.9.15</kbd> Una entrada de Inicio, una tarea de arranque o un lanzador creado o editado a mano se interpone en el cambio | Quítalo tú mismo, o ejecuta el cambio con `--replace`, que guarda una copia. [Entradas que OAR no creó](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-hand-made) |
| `Nothing changed: the boot task could not be read (…)` (Windows) | <kbd>Nuevo en 0.9.15</kbd> La tarea existe pero OAR no puede leerla, a menudo *Access is denied* (Acceso denegado) porque guarda la contraseña de otra cuenta | Mírala en el Programador de tareas como administrador. [Entradas que OAR no creó](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-hand-made) |
| `oar uninstall` se detiene con `Not done: …` | <kbd>Nuevo en 0.9.15</kbd> Falló un paso: el relay no se detuvo, se rechazó una solicitud de administrador, no se pudo eliminar una carpeta | Resuelve la línea anterior y vuelve a ejecutar el mismo comando. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#uninstall) |
| Queda una carpeta oculta `.oar-*` junto al paquete eliminado | <kbd>Nuevo en 0.9.15</kbd> Un worker de sesión seguía ejecutándose desde el paquete mientras npm lo eliminaba | Elimina la carpeta cuando esos programas hayan terminado, a más tardar tras reiniciar la máquina. [`oar uninstall`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#uninstall) |

<a id="reaching"></a>

### Iniciar sesión y llegar al relay

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| *Invalid token* (Token no válido) en el cuadro de inicio de sesión | Un token antiguo o incorrecto | Usa el token de tu gestor de contraseñas. <kbd>Nuevo en 0.9.27</kbd> `oar url` ya no lo imprime. [Si pierdes el token](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#lost-token) |
| `oar url` no imprime ningún enlace con `?token=` | <kbd>Nuevo en 0.9.27</kbd> El relay solo guarda el hash del token | Inicia sesión con el token de tu gestor de contraseñas, o usa `oar url --sign-in`. [`oar url`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#url) |
| Ningún navegador tiene la sesión iniciada y el token se ha perdido, o nunca se mostró (el relay se configuró sin terminal) | <kbd>Nuevo en 0.9.27</kbd> Sin terminal nada imprime un token, a propósito | Para que un navegador inicie sesión sin el token, ejecuta `oar url --sign-in` en una terminal en el host del relay mientras el relay se ejecuta. Para crear en su lugar un token nuevo, ejecuta allí `oar setup --new-token` y escribe `NEW`: muestra una vez un token nuevo y reinicia el relay. [El token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#relay-token) |
| `oar url --sign-in` no imprime ningún enlace | <kbd>Nuevo en 0.9.27</kbd> Dice por qué: no hay terminal, `OAR_AGENT_TOKEN` está definido (la shell de un agente), el relay no se ejecuta o sigue con sus ajustes anteriores, más de 3 enlaces en 10 minutos, o un relay más antiguo o al que se llega a través de un proxy | Usa una terminal propia, `oar start` u `oar restart` según lo que diga, o espera los minutos que indique; si no, usa **Settings → Security → Sign in another device** (Ajustes → Seguridad → Iniciar sesión en otro dispositivo). Un enlace deja de funcionar en cuanto se crea uno más nuevo. [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#sign-in) |
| La página de inicio de sesión dice *This browser was signed out*, o la respuesta a una notificación dice *Signed out, open OAR* | <kbd>Nuevo en 0.9.27</kbd> La sesión de este navegador terminó: se cerró en **Settings → Security**, pasó 30 días sin usarse, llegó a sus 400 días o era la menos usada de más de 50; o se borraron los datos del sitio | Vuelve a iniciar sesión, con el token o con un enlace de inicio de sesión. [Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions) |
| *Too many failed sign-in attempts. Try again in … seconds.* (Demasiados intentos de inicio de sesión fallidos. Vuelve a intentarlo en … segundos.) | Diez tokens incorrectos desde esta dirección en un minuto | Espera a que pase el minuto y luego usa el token correcto. Detrás de un proxy en otra máquina, define `trustProxy`, o todos los visitantes comparten un mismo bloqueo. [Protecciones en el inicio de sesión](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections) |
| Un script recibe `401` en direcciones de la API o de archivos que llevan `?token=` | Desde 0.9.11 `?token=` solo inicia sesión en la página | Envía `Authorization: Bearer <token>`. [Formas de presentarlo](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#present) |
| Todos los dispositivos vuelven a pedir el token | Antes de 0.9.27, `oar setup --new-token` cerraba la sesión en todos los dispositivos. <kbd>Nuevo en 0.9.27</kbd> Un token nuevo no cierra la sesión en ningún navegador | [Si pierdes el token](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#lost-token) |
| Tras un token del relay nuevo, un script, un relay emparejado o una pestaña abierta desde 0.9.26 recibe `401` | <kbd>Nuevo en 0.9.27</kbd> El token anterior deja de funcionar al instante | Un script necesita el token nuevo o, mejor, `OAR_AGENT_TOKEN`; un relay emparejado necesita el nuevo enlace de emparejamiento; una pestaña antigua necesita recargarse. [Generar un nuevo token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#rotate) |
| Un banner dice *The relay token was changed outside OAR* | <kbd>Nuevo en 0.9.27</kbd> El hash del token no coincide con la copia de la base de datos sin que OAR lo haya rotado: un `authToken` vuelto a poner en `config.json`, un `relay-secrets.json` cambiado, una base de datos restaurada desde una copia de seguridad o una vuelta a 0.9.26 | Descártalo si fuiste tú; si no, genera un token nuevo y revisa **Browsers signed in** (Navegadores con sesión iniciada). [El banner](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#banner) |
| El punto de estado está gris: *Web relay unreachable* | El relay está detenido, o la dirección es incorrecta | Ejecuta `oar status` en la máquina del relay. [El punto de estado](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#dot) |
| Un teléfono no puede abrir la dirección | El acceso es *this machine only* (solo esta máquina) | `oar setup --lan`, o un túnel. [Desde un teléfono](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#phone) |
| El túnel está desactivado (`cloudflared is not installed`) o se reconecta una y otra vez | Falta `cloudflared`, el token es incorrecto o falla el inicio de sesión SSH | [Túnel de Cloudflare](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29#troubleshooting), [Túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29#troubleshooting) |
| Los mensajes se quedan en cola y la queue está en pausa | El túnel está configurado como `required` y no está conectado | Las mismas dos secciones |
| Detrás de Caddy o nginx la página se reconecta sin fin, sale en blanco bajo un prefijo, o pide el token una y otra vez | El proxy bloquea los WebSockets, quita un prefijo o necesita más ajustes | [Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#troubleshooting) |
| Detrás de un proxy la página carga pero nada se actualiza en vivo, y el registro del relay dice `Refused a handshake from origin` | El proxy reescribe la cabecera `Host` | Añade el origen público a `allowedOrigins`. [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#allowedorigins) |
| Dos relays en un mismo host con puertos distintos se cierran la sesión el uno al otro | <kbd>Nuevo en 0.9.27</kbd> Un navegador guarda una cookie de inicio de sesión por host, sea cual sea el puerto | Llega a cada uno con su propio nombre de host, por ejemplo `localhost` para uno y `127.0.0.1` para el otro, o con un túnel para cada uno. [Iniciar sesión en otro dispositivo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device) |

<a id="security"></a>

### Tokens de agente, sesiones del navegador y claves <kbd>Nuevo en 0.9.27</kbd>

Las respuestas que añadió OAR 0.9.27. Lo que puede hacer cada credencial está
en [Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29).

| Código o mensaje | Qué significa | Solución |
|---|---|---|
| `403 AUTH_PERSON_REQUIRED`: *Only the person signed in to this relay can do this*, o *Only the person can answer questions; ask them in the relay UI* | Un token de agente (`OAR_AGENT_TOKEN`, o el de `oar agent-token`) llamó a una ruta que es tuya: responder o descartar una tarjeta, una tarjeta del plan, la Inbox, los ajustes, los emparejamientos, los dispositivos push, los enlaces compartidos, eliminar una sesión, crear o renombrar grupos, un reinicio inmediato o un simple apagado | Hazlo tú en la interfaz web. Un agente puede poner en cola un reinicio (`{ "restart": true, "reason": "…" }`) y mover una sesión a un grupo existente; <kbd>Nuevo en 0.9.34</kbd> mediante `relay_tool` crea un grupo nuevo solo con tu [permiso](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups). [Lo que pueden hacer los agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) |
| `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN* | Un script en el host del relay no envió ningún token; la configuración ya no contiene ninguno | Envía `Authorization: Bearer $OAR_AGENT_TOKEN`; fuera de una sesión, usa el token que imprime `oar agent-token`. [`oar agent-token`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#agent-token) |
| `403 AUTH_SESSION_PROOF` | Una solicitud llegó con la cookie de la sesión pero sin la clave de comprobación de la sesión. En la propia página del relay: este navegador ha perdido su clave, se borraron los datos de su sitio. Desde una página en otro puerto del host del relay (la vista previa o el servidor de desarrollo de un agente) o un script que copió la cookie: la protección funcionando | En la página del relay, vuelve a iniciar sesión. Da a los scripts `OAR_AGENT_TOKEN` en lugar de una cookie. [Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions) |
| `403 AUTH_FILE_CAPABILITY` | Un archivo por ruta llegó con un `k` erróneo o caducado: un enlace de archivo copiado fuera de la página funciona durante 10 minutos, solo en ese navegador | Vuelve a abrir el archivo desde la página. [Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions) |
| `403 FILE_PROTECTED` | El archivo es del propio relay: `relay-secrets.json`, la base de datos o `config.json`, o una carpeta que contiene alguno | Por diseño, sea cual sea la credencial. [Archivos que el relay nunca sirve](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#protected-files) |
| `403 AUTH_COOKIE_UPGRADE` | Una cookie de antes de 0.9.27 todavía contiene el token. La página la cambia por una sesión por sí sola | Nada, en un navegador. Una pestaña abierta desde antes de la actualización necesita recargarse una vez. `409 AUTH_UPGRADE_PENDING` es un segundo cambio en menos de 10 segundos, desde otra pestaña |
| `403 AUTH_CROSS_SITE` | Una escritura llegó con la cookie desde otra página que no es la del propio relay: una página en otro puerto del mismo host (por ejemplo, la vista previa de un agente) u otro host del mismo dominio | Abre la dirección propia del relay. Detrás de un proxy que sirve el relay con otro origen, añádelo a [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#allowedorigins) |
| `403 AUTH_CONVERSATION_MISMATCH`, `403 AUTH_RELAY_TOOL_REQUIRED` | El token de agente de una sesión se usó para otra conversación, o para iniciar una sesión sin pasar por el `create_session` de `relay_tool`. <kbd>Nuevo en 0.9.47</kbd> También un `POST /api/message` directo con un token de agente, o un cambio en una sesión que no es la del propio agente ni una que él inició | Los agentes actúan para su propia sesión; las sesiones nuevas pasan por `create_session`, donde se aplica tu **Allow** (Permitir). Los prompts pasan por `relay_tool` `send`; para tus propios scripts, consulta [Prompts de agentes y scripts](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#prompts) |
| `409 HOST_SCRIPT_SEND_CHANGE`, `409 HOST_SCRIPT_SEND_ARCHIVED` | <kbd>Nuevo en 0.9.47</kbd> Un prompt directo desde un script del host indicó un modelo, esfuerzo, modo, proveedor, facturación u opción de imagen distintos de los de la sesión, o fue a una sesión archivada | Envía el prompt sin esos campos, o cambia antes la sesión en la interfaz web. [Prompts directos desde scripts del host](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#prompts) |
| `REMOTE_RELAY_PEER_KEY_REQUIRED` | En el relay que lo rechazó: una solicitud decía ser un relay emparejado que inicia sesión con una clave, sin esa clave. En el relay rechazado: no tiene ninguna clave que el otro relay acepte, y su fila dice **Re-add from link** (Volver a añadir desde el enlace) | Pega el enlace de emparejamiento del otro relay en **Settings → Relays → Add a relay** (Ajustes → Relays → Añadir un relay); la entrada se actualiza en su sitio, también después de un **Revoke key** (Revocar la clave) allí. O bien, en el otro relay, **Renew key** (Renovar la clave) en la fila de este relay. [Relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#troubleshooting) |
| `REMOTE_RELAY_PEER_SCOPE` | La clave de un relay emparejado se usó fuera de las rutas por las que los relays se llaman entre sí: ajustes, archivos, emparejamiento, la facturación de una sesión, responder una tarjeta o una petición | Es así por diseño. Hazlo en el propio relay |
| `REMOTE_RELAY_ORIGIN_MISMATCH` | La clave de un relay emparejado decía ser otro relay; se rechaza y se cuenta en su fila | Un OAR honesto nunca hace esto. Revisa qué se ejecuta allí y, si tienes dudas, usa **Revoke key** en su fila |
| `oar stop`, `oar stop --now`, `oar restart --now` u `oar uninstall` dice *The relay refused: … is for you to do in the web UI* | El relay ejecuta una versión anterior, o la llamada pasó por un proxy o un túnel | Usa **︙ → 🌄 Restart web relay**; con el servicio de systemd, `oar stop` y `--now` pasan por systemd. Un `oar restart` normal espera a los turns y funciona. [`oar stop`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#stop) |
| *No terminal to ask on. To go ahead without the question, run: … --yes* | `oar stop --now`, `oar restart --now` y `oar uninstall` preguntan antes, y sin terminal necesitan `--yes` | Responde `y` en una terminal, o añade `--yes` en un script. [`oar stop`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#stop) |

<a id="provider"></a>

### Una conversación no arranca o el agente no responde

Cada página de proveedor termina con los fallos que puede producir ese proveedor. Una
respuesta fallida suele nombrar su causa y a menudo lleva un botón que la soluciona.

| Proveedor | Fallos típicos | Solución |
|---|---|---|
| GitHub Copilot | <kbd>Nuevo en 0.9.28</kbd> *Copilot SDK not found* (no se encontró el SDK de Copilot, también en los chats de OpenAI y OpenAI Image), instalar la CLI desde Ajustes falla en su comprobación de sumas, la runtime no pudo autenticarse, no quedan créditos de IA, <kbd>Nuevo en 0.9.30</kbd> *Copilot is switched off on this relay* (Copilot está desactivado en este relay) | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#troubleshooting) |
| OpenAI | `OpenAI API key is not configured`, falló la detección de modelos, `OpenAI image API failed (401)` | [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#troubleshooting) |
| Claude | Falta en **New Chat** (Nuevo chat), `Not logged in`, una respuesta que apunta a la facturación, <kbd>Nuevo en 0.9.18</kbd> `relay.subscription-key-source` | [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#troubleshooting) |
| Claude API | <kbd>Nuevo en 0.9.18</kbd> La clave está fuera de un workspace (HTTP 400), se ha alcanzado el [límite mensual](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap), señalado por `relay.claude-api-cap-reached` o por **Start on subscription** (Iniciar con la suscripción) en New Chat, la clave no se acepta (`relay.claude-api-key`), el crédito o el límite de gasto de la cuenta (`relay.claude-api-credit`, `relay.claude-api-spend-limit`), la tarjeta muestra `no price known` para un modelo | [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#troubleshooting), [Errores](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#errors) |
| Claude Cloud | El inicio de sesión caducó, GitHub no está conectado, no hay entorno en la nube | [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#troubleshooting) |
| Cursor | `Cursor API key is not configured`, `Cursor model "…" is not available` | [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29#troubleshooting) |
| Grok | `Grok CLI was not found on PATH`, `Grok authentication failed` | [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#troubleshooting) |
| DeepSeek | <kbd>Nuevo en 0.9.17</kbd> El saldo se ha agotado (`relay.deepseek-balance`), la clave no se acepta (`relay.deepseek-api-key`), demasiadas solicitudes a la vez (`relay.deepseek-rate-limit`); otros fallos aparecen como `relay.deepseek-…`, por ejemplo `relay.deepseek-api-error` | [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#troubleshooting), [Errores](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#errors) |

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| Un chat de Copilot, OpenAI u OpenAI Image falla con *Copilot SDK not found. Install the GitHub Copilot CLI and run it once …* | <kbd>Nuevo en 0.9.28</kbd> El relay no encontró ninguna runtime de la CLI de Copilot en las carpetas que lista el mensaje | **Install** (Instalar) o **Update** (Actualizar) en **Settings → Providers → Copilot** (Ajustes → Proveedores → Copilot), que además ejecuta la CLI una vez, o instálala con npm y ejecuta `copilot --version`. Vuelve a enviar; no hace falta reiniciar el relay. [Cómo encuentra OAR la CLI](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#finding) |
| **Install** de la CLI de Copilot falla con *did not check the download against its checksum file* o *neither sha256sum nor shasum is installed* | <kbd>Nuevo en 0.9.28</kbd> El relay solo instala una descarga que comprobó el script de GitHub | Instala `sha256sum` o `shasum` en el host del relay, o vuelve a intentarlo más tarde. Un `copilot` anterior se queda. [Instalar la CLI desde Ajustes](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install) |
| Falta un proveedor en **New Chat** | Está desactivado, o no tiene clave ni inicio de sesión. <kbd>Nuevo en 0.9.30</kbd> Un relay nuevo arranca con Copilot desactivado cuando la CLI de Copilot no estaba instalada, o nunca se había ejecutado, en su primer arranque | La página del proveedor de arriba; [Un proveedor desactivado](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#switched-off), [Activar y desactivar Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch) |
| <kbd>Nuevo en 0.9.30</kbd> Un chat de Copilot dice *Copilot is switched off on this relay* | El interruptor de Copilot está desactivado. <kbd>Nuevo en 0.9.31</kbd> En un relay que ya estaba en uso, también cuando la actualización de la base de datos que mantiene Copilot activado falló en este arranque (el registro del relay dice *migration 0043 failed*; el siguiente arranque la reintenta) | Actívalo en **Settings → Providers → Copilot** y vuelve a enviar el mensaje. [Activar y desactivar Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch) |
| **Set up a provider** (Configurar un proveedor) en la primera pantalla | Ningún proveedor está listo | [El primer vistazo](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#first-look) |
| <kbd>Nuevo en 0.9.21</kbd> Los desplegables de modo, modelo y reasoning effort o el interruptor de facturación ya no están en el área de redacción | Se movieron a los ajustes del chat del área de redacción | **⚙** o la etiqueta encima del cuadro de mensaje. [Ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings) |
| Falta un botón de la cabecera como **🔍** o **📍** | La cabecera no tiene sitio para él | Está en el menú **︙**. [Los botones de icono](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons) |
| La lista de modelos es antigua o incorrecta | La detección tiene que volver a ejecutarse | **[🤗 Select Models](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models) → Refresh** (Seleccionar modelos → Actualizar); por proveedor, en su página de arriba |
| No hay línea de consumo bajo una respuesta | Solo los turns de Copilot registran el consumo del plan | [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#troubleshooting) |
| Una tarjeta de **Check Usage** (Ver consumo) muestra **Error**, **Unavailable** (No disponible) o solo estimaciones | Falló la lectura en vivo; la tarjeta recurre a lo que tiene | [Actualizar, y lo recientes que son las cifras](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#refresh) |

<a id="agent-sdks"></a>

### SDK de agentes <kbd>Nuevo en 0.9.24</kbd>

Los chats de Claude, Claude API, DeepSeek y Cursor se ejecutan en un SDK de
agentes que el relay descarga de npm; consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks).
La fila de cada SDK está en su pestaña de **Settings → Providers** (Ajustes →
Proveedores), con su **Install log** (Registro de instalación).

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| Un chat muestra `⏳ Installing the Claude Agent SDK on the relay host, once for this version.`, o lo mismo con el Cursor SDK, durante mucho tiempo | El relay descarga el SDK una vez por versión, antes del primer turn del chat: unos 370 MB para Claude, 40–50 MB para Cursor | Espera. El chat sigue siendo utilizable, y tu mensaje se entrega cuando termina la instalación. *Installing by another OAR process* (Instalación por otro proceso de OAR) significa que otro relay, u `oar sdk install`, está en ello en la misma carpeta de SDK, y este relay lo espera |
| El **Install log** crece despacio | Una conexión lenta | No hay nada que hacer mientras avance: solo 5 minutos sin progreso detienen la instalación, como un fallo de red que se vuelve a intentar tras 1, 5 y 15 minutos. Una instalación tarda como mucho 2 horas, lo que exige unos 0,4 Mbit/s para el SDK de Claude. Con una conexión más lenta, dirige npm a un mirror del registro más cercano al host (`npm config set registry …`), o ejecuta la instalación cuando la conexión sea más rápida; `oar sdk install` usa los mismos límites |
| *Install failed* (Falló la instalación) con `No connection to the npm registry. OAR needs it once per SDK version.` | El host del relay no pudo llegar al registro de npm | El relay lo vuelve a intentar por sí solo tras 1, 5 y 15 minutos, y en su siguiente arranque. Pulsa **Retry** (Reintentar) cuando el host tenga conexión. Se aplican los ajustes de registro, proxy y `cafile` de npm |
| *Install failed* con `The proxy asks for a login: set it in your npm config (npm config set proxy …).` | El proxy pide credenciales, `E407` | Pon el proxy con su inicio de sesión en la configuración de npm del usuario del relay, `proxy` y `https-proxy`, y luego pulsa **Retry** |
| *Install failed* con `The disk is full.` | `ENOSPC` | El Claude Agent SDK necesita unos 370 MB en la carpeta de los SDK, más espacio en la caché de npm. Libera espacio, o traslada la carpeta con `OAR_SDK_DIR` y reinicia el relay, y luego pulsa **Retry** |
| *Install failed* con `npm's cache holds a damaged copy: run npm cache verify, then try again.` | `EINTEGRITY` | Ejecuta `npm cache verify` como el usuario del relay en el host del relay y luego pulsa **Retry** |
| *Install failed* con `npm installed … without …; check the npm config for omit, os or cpu settings.` | Tu configuración de npm deja fuera el paquete de plataforma del fabricante, que contiene el binario del SDK: `omit=optional`, o un ajuste `os` o `cpu` para otra plataforma | Compruébalo con `npm config get omit`, `npm config get os` y `npm config get cpu`, quita el ajuste de tu `.npmrc` y luego pulsa **Retry** |
| `The SDK folder … is a network path; set OAR_SDK_DIR to a local folder.`, o `… is longer than 120 characters` | Ambos límites se aplican solo en Windows | Fija `OAR_SDK_DIR` en el entorno del relay a una carpeta corta en un disco local y reinicia el relay |
| *Not available on this platform* (No disponible en esta plataforma), o la nota de un chat dice `… is not available on this platform` | El fabricante no publica ninguna compilación para el host del relay. No se reintenta | El Cursor SDK no tiene ninguna para Windows sobre arm64; ningún SDK tiene una para Android con Termux, ARM de 32 bits ni FreeBSD. En Android, ejecuta OAR en un Debian dentro de Termux, que cuenta como Linux arm64. Consulta [Plataformas](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks-platforms) |
| La nota de un chat dice `The worker for this conversation could not be started` y nombra un SDK que no se pudo instalar | El SDK del proveedor no se pudo instalar; la causa viene a continuación en la nota | Soluciónalo como en las filas de arriba y pulsa **Retry** en la fila del SDK. El mensaje sigue en la queue: cuando ese **Retry**, o el reintento automático, instala el SDK, se entrega |
| Una instalación o actualización de un SDK falla con `ENOENT` en un relay de 0.9.26 o anterior que siguió ejecutándose después de `npm i -g @oar-sh/oar` | <kbd>Nuevo en 0.9.27</kbd> El paquete nuevo trae las versiones fijadas de los SDK con nombres nuevos, y el relay antiguo sigue buscando los antiguos | Reinicia el relay. [Notas de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-27) |
| **Reinstall** (Reinstalar) dice `Reinstall failed: <reason>. <folder> stays in use.`, u `oar sdk install … --reinstall` termina con 1 y *the reinstall failed* | <kbd>Nuevo en 0.9.27</kbd> npm falló; el SDK que estaba instalado sigue en uso | Corrige la causa como en las filas de arriba y vuelve a reinstalar. Antes de 0.9.27 el fallo se notificaba como listo |
| **Reinstall** en Windows dice `The folder … is in use; stop the sessions that use it, then try again.` | Las sesiones de Claude o de Cursor en ejecución mantienen abiertos archivos del SDK instalado | El relay lo intenta durante unos 30 segundos. Espera a que esas sesiones estén inactivas, o detenlas con **☠️ Kill session**, y luego vuelve a pulsar **Reinstall** |

<a id="turns"></a>

### Un turn se atasca, falla o vuelve a empezar

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| El banner `CLI is offline` | Ningún worker se ha reportado | [Cuando no se puede llegar al agente](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#offline) |
| Un turn largo vuelve a la queue y empieza de nuevo | Se agotó **Max turn duration** (Duración máxima del turn) (60 minutos por defecto) o la ventana de inactividad (10 minutos) | Sube o vacía **Max turn duration** en **Settings → General** (Ajustes → General). [Cuando un turn se atasca](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck) |
| `System note: the … runtime sent nothing for Ns ...` | La vigilancia de silencio de Copilot, de Cursor o de Grok terminó el turn, <kbd>Nuevo en 0.9.32</kbd> o la de Claude, Claude API o DeepSeek (`relay.claude-turn-stalled`, `relay.claude-api-turn-stalled`, `relay.deepseek-turn-stalled`), por ejemplo tras una petición que nunca llegó a conectarse cuando el equipo salió de la suspensión | Vuelve a enviar el mensaje. En Claude la sesión continúa, sobre un Claude Code recién iniciado cuando la nota dice que se detuvo; los mensajes con los que habías corregido el rumbo de ese turn se ejecutan solos, o aparecen como detenidos, con **Resend** (Reenviar), si Claude Code terminó el turn pero aún ejecuta tareas en segundo plano de la sesión. [Cuando un turn está atascado](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck) |
| `Relay timeout after 5 attempts` o `Relay recovery limit reached` | El turn se volvió a poner en cola hasta agotar los intentos | [Cuando un turn falla](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#failed) |
| Una conversación parece bloqueada; **Stop** no hace nada | El worker está colgado. <kbd>Nuevo en 0.9.32</kbd> En Claude, Claude API y DeepSeek, el relay detiene Claude Code por sí mismo un minuto después de un **Stop** que este ignoró | **☠️ Kill session**, luego vuelve a enviar el mensaje. [Kill session](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#kill) |
| Los mensajes se quedan pendientes | Hay un reinicio en cola que retiene los mensajes nuevos, u otro relay usa la base de datos | [El reinicio espera](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#queued), [Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock) |
| Los mensajes nuevos se quedan en cola y un banner dice *Relay restart queued — waiting for N sessions* (Reinicio del relay en cola: esperando a N sesiones) | Hay un reinicio en cola que espera a los turns en curso de las sesiones que enlaza; hasta entonces no se entrega ningún mensaje a una sesión | Espera, o pulsa **Restart now** (Reiniciar ahora) o **Cancel restart** (Cancelar el reinicio) en el banner. Tras **Ask after a queued relay restart has waited** (Preguntar cuando un reinicio del relay en cola lleve esperando) (30 minutos por defecto) el banner pregunta en lugar de seguir esperando. [El reinicio espera](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#queued) |
| Los mensajes a una conversación se quedan en cola tras un reinicio del relay | Su worker aún no se ha reconectado. Lo reintenta por sí solo, con un máximo de 8 segundos entre intentos, y desde 0.9.13 también cuando su conexión se cuelga | Su `worker-<session>.log` tiene una línea `worker ws disconnected` por cada intento fallido (los tres primeros, luego una por minuto) que dice por qué. **☠️ Kill session** arranca un worker nuevo. [Cuando no se puede llegar al agente](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#offline) |
| Tras un reinicio del relay una sesión se detuvo a mitad de un turn y no hizo nada más | Su turn no se podía volver a ejecutar: el agente ya había recibido el mensaje | Envía un breve «continúa», o activa **After a relay restart, tell interrupted sessions to carry on** (Tras reiniciar el relay, pedir a las sesiones interrumpidas que continúen) en **Settings → Relays**. Una fila **relay** que dice que el relay se reinició es esa nota. [Pedir a una sesión interrumpida que continúe](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#carry-on) |
| Un envío falla con *This conversation's model "…" is no longer available. Choose a model and send again.* (El modelo «…» de esta conversación ya no está disponible. Elige un modelo y vuelve a enviar.) | El envío no nombraba ningún modelo, y el modelo de Copilot fijado en la conversación ha salido del catálogo. Desde 0.9.13 el relay ya no cambia a otro modelo por sí solo | Elige un modelo en el área de redacción y vuelve a enviar. [Modelos y razonamiento](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29) |
| Un turno programado o de un evento del relay falla con *This conversation has no model of its own, so this turn did not run. Choose a model in ⚙ and send the message again.* | <kbd>Nuevo en 0.9.43</kbd> El mensaje no nombraba modelo, y ni el chat ni sus mensajes anteriores tienen uno. Los chats de Copilot de antes de 0.9.43 pueden ser así | Abre el chat, elige su modelo en ⚙ y vuelve a enviar. [Notas de actualización de 0.9.43](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-43) |
| Un script o un agente recibe `MODEL_REQUIRED` al iniciar un chat | <kbd>Nuevo en 0.9.43</kbd> Un chat nuevo solo empieza con un modelo que nombra | Nombra uno de los modelos que lista el rechazo. [Cuando un agente inicia una sesión](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#agents) |
| **Restart web relay** o **Empty queue** (Vaciar la cola) muestra un error | El relay rechazó la solicitud y nombra el motivo, o no respondió | [Restart web relay](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart), [Empty queue](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#empty) |
| Una variable definida para el relay no tiene efecto en los agentes | Con tmux solo les llega una lista fija de variables | [Qué variables llegan a los agentes](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#workers) |
| Un chat dice *⚠️ The relay could not stop this chat's old worker (pid …)* | <kbd>Nuevo en 0.9.27</kbd> Tras una actualización, el relay falló tres veces al detener el worker antiguo | Detén ese proceso a mano. [Cuando el worker antiguo no se detiene](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle-stuck) |
| Una respuesta se detuvo con una nota *Paused* (En pausa) | Un límite de uso | [Cuando se alcanza un límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29) |
| Un agente en segundo plano o un shell se detuvo solo | Alcanzó el **Background task timeout** (Tiempo límite de las tareas en segundo plano) (4 horas por defecto) | [Tiempo límite de las tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#timeout) |
| Una fila de tarea dice `no output for N min` en ámbar | El comando no ha escrito nada durante más tiempo que **Mark a background task as quiet after** (Marcar una tarea en segundo plano como silenciosa tras) (10 minutos por defecto) | Abre su consola para ver las últimas líneas. Algunos pasos pasan mucho tiempo en silencio; sube el ajuste, o detén la tarea con **Stop** si está colgada. [Tareas silenciosas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#quiet) |
| La consola de un comando dice *This session did not report an output file for this task.* (Esta sesión no indicó ningún archivo de salida para esta tarea.) | Una sesión cuyo agente arrancó antes de la actualización a 0.9.12, o un shell sin **Stop** en Copilot | Para el segundo caso, **☠️ Kill session** en una sesión inactiva; los comandos siguientes tienen consola. [Por proveedor](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#by-provider) |
| Una consola dice *This task's output is no longer available.* (La salida de esta tarea ya no está disponible.) | La tarea terminó hace más de una hora, o se ejecutó antes de la actualización a 0.9.13 y el relay se ha reiniciado desde entonces | [Comandos terminados](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#finished), [Tras un reinicio del relay](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#restart) |
| Una consola se para en *Output stops here: this command pipes into tail* (La salida se detiene aquí: este comando se canaliza a tail) | Un comando canalizado a `tail` no escribe nada hasta que termina; entonces llega la salida | Para seguir una ejecución así en vivo, haz que registre en un archivo (`> run.log 2>&1`) y sigue ese archivo. [Comandos canalizados a tail](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#tail) |
| Tras un reinicio del relay una consola dice que espera a su worker, sin **Stop** | El relay conservó la salida del comando, pero solo su worker puede decir si sigue en ejecución | Espera unos segundos. Un comando cuyo worker no volvió se marca como terminado al cabo de un minuto y medio, más o menos. [Tras un reinicio del relay](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#restart) |
| Al volver a una conversación larga no reaparecen todos los mensajes anteriores que habías cargado | Solo se conservan **Messages kept per conversation for switching back** (Mensajes guardados por conversación para volver) (200 por defecto) alrededor de tu posición, para las últimas ocho conversaciones | Súbelo en **Settings → General**. [Recargar, cambiar, girar](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29#position) |
| Una conversación no se deja eliminar ni archivar | Todavía corre un turn o una tarea en segundo plano | [Eliminar](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#delete) |
| *Couldn't stop this conversation's session, so it was not archived*, o *… so nothing was deleted* | Un proceso del worker de la conversación seguía en marcha después de que el relay lo hubiera detenido. <kbd>Nuevo en 0.9.26</kbd> Un worker que ya terminó ya no provoca esto | Vuelve a intentarlo en un momento; si sigue fallando, termina tú ese proceso. [Cuando la sesión no se detiene](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#stop-failed) |
| Una respuesta fallida muestra un botón | El relay conoce la solución | [Botones en una respuesta fallida](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#failed-buttons) |
| El relay se detuvo o se reinició, y su registro dice *JavaScript heap out of memory* | <kbd>Nuevo en 0.9.19</kbd> La memoria del relay llegó a su límite de heap | El relay vuelve a arrancar solo. [El relay se quedó sin memoria](#out-of-memory) |

<a id="questions"></a>

### Preguntas y aprobaciones

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| El agente espera y no pasa nada | Hay una tarjeta de pregunta o de aprobación abierta, quizá en otro dispositivo. Un turn que espera una tarjeta nunca se considera atascado | Responde a la tarjeta, o pulsa **Stop**. [Mientras una tarjeta está abierta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#waiting) |
| Una tarjeta de aprobación no acepta tu respuesta escrita | El texto escrito no es una forma de decir que sí | Usa **Allow** o **Deny** (Denegar). [Tarjetas de aprobación](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals) |
| La tarjeta desapareció y el agente siguió | Nadie respondió en 8 horas, o **Stop** la cerró | [Mientras una tarjeta está abierta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#waiting) |
| El botón de enviar dice [**Queue**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#held) (Poner en cola) | Hay una tarjeta abierta; el mensaje entra después de que respondas | [Mientras una tarjeta está abierta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#waiting) |
| `You are offline. Answer queued` | No había conexión cuando respondiste | [Responder desde otro sitio](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#elsewhere) |
| Una sesión de Claude espera en una **Safety check** (Comprobación de seguridad) por un archivo como `.bashrc`, `.npmrc`, o uno dentro de `.git/` o `.claude/`, incluso en *autopilot* | <kbd>Nuevo en 0.9.27</kbd> Claude Code marca el archivo como sensible, y solo tú apruebas una edición así, una vez | Revisa el archivo y el cambio, y luego **Allow once** (Permitir una vez) o **Deny**. Un cambio de más de 8.000 caracteres se rechaza sin tarjeta. [Ediciones de archivos sensibles](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#sensitive-files) |
| Un agente de Grok hace una pregunta y no aparece ninguna tarjeta | Grok no tiene [tarjetas](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29#by-provider) | Responde en el área de redacción. [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#troubleshooting) |
| Falta un botón de respuesta en una notificación | La pregunta no tiene opciones, o son demasiado largas | [Notificaciones](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#troubleshooting) |

<a id="together"></a>

### Agentes que trabajan con otras sesiones y relays

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| El agente no tiene la [herramienta para sesiones](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#setup), o informa de `REMOTE_RELAY_SESSION_LIMIT`, `REMOTE_RELAY_NESTED_SESSION` o `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | El interruptor está desactivado, o se aplica un límite | [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#troubleshooting) |
| `REMOTE_RELAY_LOCKED` | No has mencionado el relay en esta conversación | [Relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#troubleshooting) |
| Un relay aparece como **Offline** (Sin conexión) o **Token not accepted** (Token no aceptado) | El otro relay está caído, su token cambió o <kbd>Nuevo en 0.9.27</kbd> ya no acepta la clave que le dio a este relay | [Relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#troubleshooting) |
| La fila de un relay emparejado dice **Legacy token** (Token heredado), **Old version** (Versión antigua) o **Re-add from link**, o un prompt muestra **claimed** (no verificado) | <kbd>Nuevo en 0.9.27</kbd> Ese relay no tiene aquí ninguna clave confirmada, o rechaza la de este relay | Actualiza ambos a 0.9.27 o posterior y usa **Re-pair** (Volver a emparejar). [Claves propias](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#keys) |
| Se rechaza el `answer_question` de un agente | <kbd>Nuevo en 0.9.27</kbd> Solo tú respondes preguntas | Respóndela en su sesión o en la Inbox. [Lo que pueden hacer los agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) |
| Los agentes de otro relay no pueden enviar prompts aquí (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** (Aceptar prompts de agentes de otros relays) está desactivado | [Relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#troubleshooting) |
| Vigilar una sesión en un relay emparejado dice que necesita una actualización | El otro relay ejecuta un OAR más antiguo | [Sesiones en un relay emparejado](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#paired) |
| `REMOTE_RELAY_UNKNOWN_MODEL` | El agente nombró un modelo que el relay de destino no lista para el proveedor, por ejemplo `gpt-5-4` en lugar de `gpt-5.4` | La respuesta nombra las coincidencias cercanas y los ids válidos. [Qué modelos se aceptan](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#models) |
| Un agente que vigila ya no se despierta cuando termina un comando de shell | Desde 0.9.13 los eventos predeterminados omiten los comandos de shell que terminaron bien; los fallos lo siguen despertando | Suscríbete con `task_finished` en `events`. [Los eventos predeterminados](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#default-events) |
| Los agentes que trabajan juntos se detienen en una tarjeta **Loop guard** (Protección contra bucles) demasiado a menudo, o nunca | La [protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard) pregunta tras 30 prompts sin un mensaje tuyo | <kbd>Nuevo en 0.9.28</kbd> Cambia el número en **Settings → Relays → Agent sessions → Loop guard** (Ajustes → Relays → Sesiones de agentes → Protección contra bucles), o responde **Allow for this session** (Permitir en esta sesión); **Revoke** (Revocar), allí mismo, lo deshace |
| Un agente que vigila recibe un evento `late_reply` en lugar de un `turn_end` | <kbd>Nuevo en 0.9.28</kbd> Envió un prompt a esa sesión sin esperar la respuesta, o su espera se agotó | Nada: la respuesta tardía lleva la respuesta completa. [Respuestas tardías](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#late-replies) |
| Cualquier otro código `REMOTE_…` | | [Errores](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#errors) |

<a id="files"></a>

### Archivos, vistas previas y compartir

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| *File not found* (Archivo no encontrado) al hacer clic en una ruta de una respuesta | Una ruta absoluta fuera del workspace se lee como ruta del workspace | [Adónde lleva un enlace de una respuesta](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29#links), [Lo que puede abrir el visor](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29#access) |
| Un enlace a un archivo falla o un archivo no se abre | El archivo está fuera de lo que el visor puede leer | [Lo que puede abrir el visor](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29#access) |
| Un enlace de archivo copiado fuera de la página deja de funcionar | <kbd>Nuevo en 0.9.27</kbd> Un archivo por ruta se abre con un permiso de archivo que dura 10 minutos, solo en este navegador | Vuelve a abrirlo desde la página. [Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions) |
| Una carpeta del explorador de archivos se abre vacía | El relay no puede leerla | [Límites](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#limits) |
| El agente debería hacer commit, deshacer o hacer push, pero **Git changes** (Cambios de Git) no tiene ningún botón | Esa vista solo muestra los cambios | [Lo que no hace](https://github.com/oar-sh/oar/wiki/Cambios-de-Git-%28ES%29#limits) |
| Un enlace de [vista previa](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) no se abre, muestra `No such preview` o `Preview upstream unreachable`, o la página sale en blanco | La lane está desactivada, el servidor de desarrollo se detuvo, o la app escribe rutas absolutas | [Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#troubleshooting) |
| `Preview lane is disabled` o `Preview lane failed its startup checks` | La lane está desactivada o falló una comprobación | [Cuando la lane se niega a arrancar](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#interlocks) |
| `Too many live previews (max 8, set in Settings → Previews)` o `No new previews` | El límite, o un límite de 0 | [Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#troubleshooting) |
| Un enlace compartido pide al espectador que inicie sesión, muestra un estado antiguo, o nadie más puede abrirlo | Cloudflare Access, una regla de caché, o un relay que solo escucha en esta máquina | [Llegar al relay](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#reach) |
| Un enlace compartido responde `404` | Se dejó de compartir, se renovó el enlace o se eliminó la conversación | **Settings → Sharing** (Ajustes → Compartir) lista los enlaces que funcionan. [Tus enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#manage) |
| Una ruta sigue apareciendo en una vista compartida | Una ruta relativa, o una que está en una imagen | [Rutas y nombres de archivo](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#paths) |
| Una vista previa aparece como no servida en **Settings → Previews** (Ajustes → Vistas previas) | El relay no pudo comprobarla al arrancar | Se vuelve a comprobar cada 15 segundos. [Vistas previas tras un reinicio](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#restart) |

<a id="devices"></a>

### Notificaciones y la app instalada

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| El interruptor de notificaciones está en gris | La página no está en HTTPS ni en `localhost` | [Notificaciones](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#troubleshooting) |
| Las notificaciones dejaron de llegar, o llegan solo a un dispositivo | Bloqueadas en el navegador, un dispositivo desactivado, u otro dispositivo tiene OAR abierto en primer plano | [Notificaciones](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#troubleshooting) |
| El navegador no ofrece instalar | El relay no está en HTTPS ni en `localhost` | [Lo que necesita](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#needs) |
| La app muestra **Enter your access token to connect** (Introduce tu token de acceso para conectarte) | No hay un inicio de sesión válido en la app | [Iniciar sesión dentro de la app](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#sign-in) |
| **Suspend host** (Suspender el host) falta o no hace nada | Su ajuste está desactivado, el relay no está en Windows, o algo sigue en ejecución | [Suspender el host](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29#troubleshooting) |

<a id="updates"></a>

### Actualizaciones

| Lo que ves | Causa habitual | Solución |
|---|---|---|
| Falta **Update**, o la comprobación no encuentra nada | Un checkout de git, una versión descartada, o no se conoce ninguna versión más reciente | [Si no funciona](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#troubleshooting) |
| **Check for updates** (Buscar actualizaciones) está en gris | `OAR_NO_UPDATE_CHECK` está definida en el relay | [Si no funciona](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#troubleshooting) |
| `oar update` termina con 1 y `Could not fetch …` o remite a `--to` | No se puede descargar el manifiesto, o la comprobación está desactivada | `oar update --to X.Y.Z` sigue funcionando. [Si no funciona](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#troubleshooting) |
| `oar update --to=0.9.2` instala la versión más reciente | `--to=` se ignora | Escribe `--to 0.9.2` con un espacio. [`oar update`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#update) |
| Una actualización falla con `EACCES` | npm no puede escribir en la carpeta del paquete | [Si no funciona](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#troubleshooting) |
| La versión antigua sigue en marcha tras una actualización | El reinicio espera a los turns en curso, o la actualización no se aplicó | [El reinicio espera](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#queued), [Si no funciona](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#troubleshooting) |
| La app instalada muestra una página antigua | Cambia a la versión nueva cuando arranca | [Actualizaciones](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#updates) |
| Tras la actualización a 0.9.27, un banner te pide que detengas y arranques el relay una vez | <kbd>Nuevo en 0.9.27</kbd> Un relay sin el servicio de systemd todavía se ejecuta bajo un proceso que tiene el token anterior en su línea de comandos | `oar stop` y luego `oar start`; en Windows también puedes cerrar la sesión y volver a iniciarla. Consulta [Notas de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-27) |
| Tras volver a 0.9.26 o anterior, el relay responde `401` | Esa versión lee su token de `config.json`, que no contiene ninguno | Ejecuta allí `oar setup --new-token`. [Volver a 0.9.26](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-26) |
| Tras volver a 0.9.26 o anterior, los relays emparejados muestran *unauthorized* (no autorizado) | Esa versión no puede usar claves, y esta guardó sus emparejamientos de forma que la más antigua envía un marcador de posición en lugar de su token del relay | Quita cada relay emparejado en **Settings → Relays** y vuelve a emparejarlo. Quítalos antes de volver atrás. [Volver a 0.9.26](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-26) |
| **Settings → Features** (Ajustes → Funciones) dice *Failed to load feature flags from the relay.*, o cambiar **Copilot engine** (Motor de Copilot) dice *Failed to update Copilot settings* | <kbd>Nuevo en 0.9.28</kbd> La página se cargó antes de la actualización; ambos ya no existen | Recarga la página. [Notas de actualización de 0.9.28](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-28) |
| Tras la actualización a 0.9.28, un mensaje en cola nunca se ejecuta | <kbd>Nuevo en 0.9.28</kbd> Una versión anterior lo aparcó durante el reinicio de una sesión, y nada lo libera | Cancélalo en la conversación y vuelve a enviarlo. [Notas de actualización de 0.9.28](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-28) |
| **ℹ️ About OAR** dice *Workers: N, M on an older build* | <kbd>Nuevo en 0.9.21</kbd> Es normal durante un rato: el relay los sustituye en cuanto sus sesiones están inactivas, normalmente unos 10 minutos después del último turn; <kbd>Nuevo en 0.9.48</kbd> los de una sesión ocupada, unos segundos después de que termine un turn | No hay nada que hacer. Si la cifra se mantiene mucho más tiempo: [Los workers tras una actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle) |

<a id="storage-hold"></a>

## Relay en pausa <kbd>Nuevo en 0.9.46</kbd>

Cuando el disco que guarda la base de datos del relay está casi lleno (menos
de 512 MB libres), o una escritura en la base de datos falla porque el disco
está lleno o no se puede escribir en él (`SQLITE_FULL`, `SQLITE_IOERR`,
`SQLITE_CANTOPEN`), el relay entra en pausa en lugar de ir fallando
escrituras una a una o de entrar en un bucle de caídas. Todas las páginas
muestran una barra roja: *Relay on hold: <cause>. Nothing new is accepted;
reading works.* (Relay en pausa: <cause>. No se acepta nada nuevo; la
lectura funciona.)

<a href="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/storage-hold-bar.png?v=0.9.46"><img src="https://oar.sh/assets/shots/storage-hold-bar.light.png?v=0.9.46" alt="OAR con una conversación abierta y la barra roja de lado a lado arriba: Relay on hold: the disk with the database has 300 MB free. Nothing new is accepted; reading works. Con el botón Check now and resume"></picture></a>

- **Qué significa.** Los prompts nuevos, las sesiones nuevas, los archivos
  subidos, las programaciones, las ejecuciones de pipelines y los `send`,
  `create_session`, `ask` y `subscribe` de los agentes se rechazan
  (HTTP 503 `RELAY_STORAGE_HOLD`); la queue no entrega nada. La lectura
  funciona: las conversaciones, la Inbox, `/api/status`, `oar status`. Las
  tarjetas abiertas se pueden responder, y los turns que ya estaban en curso
  siguen. Nada se da por fallido ni se envía dos veces: lo que esperaba se
  retoma cuando el relay se reanuda. Una notificación push dice que el relay
  está en pausa (como mucho una cada 15 minutos) y otra que se reanudó.
- **Liberar espacio.** Haz sitio en el disco de la carpeta de datos: archivos
  antiguos tuyos, copias de seguridad que ya no necesitas (conserva la más
  reciente), archivos subidos grandes. Los archivos temporales de SQLite
  están en `tmp/` dentro de la carpeta de datos, no en la carpeta temporal
  del sistema, así que una carpeta temporal del sistema llena o pequeña no
  provoca una pausa, y solo este disco necesita espacio. Consulta
  [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29).
- **Reanudar.** El relay comprueba por sí mismo cada 30 segundos y se
  reanuda tras dos escrituras de prueba correctas seguidas, en cuanto hay al
  menos 1 GB libre. **Check now and resume** (Comprobar ahora y reanudar), en
  la barra roja, hace una escritura de prueba al momento y reanuda si sale
  bien; si no, dice por qué (por ejemplo, cuánto espacio queda libre). Le
  sigue una breve nota verde, *Relay resumed* (Relay reanudado).
- **Agentes.** `relay_info` y `list_relays` muestran `storageHold` para un
  relay, y a un agente que se suscribió al evento `storage_hold` se le avisa
  cuando el relay entra en pausa y cuando se reanuda (en un relay emparejado,
  al momento; en el propio relay en pausa, cuando se reanuda).

<a id="another-oar"></a>

## Otro oar en esta máquina <kbd>Nuevo en 0.9.46</kbd>

Un `oar` de una instalación más antigua (un `npm install -g` global de una
versión anterior, un checkout antiguo, un `oar.cmd` de Windows que `PATH`
encuentra primero) se puede seguir llamando en una máquina cuyo relay
ejecuta una versión más nueva. Desde 0.9.46, un `oar` comprueba primero su
versión y dice *CLI_VERSION_MISMATCH* con la ruta del `oar` que se ejecutó;
los más antiguos no lo comprueban, y uno muy antiguo arranca un relay con
cualquier comando que no conoce, también `oar status`.

1. Busca cada `oar` en `PATH`: `which -a oar` (Linux, macOS, WSL) o
   `where oar` (Windows). El `oar --version` de cada uno, o la ruta de la
   línea *CLI_VERSION_MISMATCH*, los distingue.
2. Quédate con el que vino con el relay y quita el global antiguo:
   `npm uninstall -g @oar-sh/oar` con el Node.js de esa instalación (su
   `npm` está junto al `oar` antiguo), o quita del `PATH` el enlace del
   checkout antiguo. No ejecutes el `oar uninstall` antiguo: quitaría el
   inicio automático del relay que conservas.
3. Ejecuta `oar status` con el que queda: muestra su versión junto a la del
   relay.

Un `oar` más nuevo junto a un relay más antiguo en ejecución es lo normal
justo después de `npm install -g`: `oar restart` (u `oar update`) pasa el
relay a la versión nueva.

<a id="restore-backup"></a>

## Restaurar una copia de seguridad de la base de datos <kbd>Nuevo en 0.9.20</kbd>

Las [copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) del relay
están en `backups/` en la carpeta de estado, en `server/backups/` en un
checkout de git, o en `dbBackups.dir`; `oar doctor` las lista. Cada una lleva
el nombre de la versión que se ejecutaba sobre los datos, la versión a la que
volver. Una copia `pre-update-from-unknown` contiene los datos de la versión
anterior a la que figura en su nombre.

1. Detén el relay por completo: `oar stop`, y el servicio de systemd o el
   inicio automático, para que nada vuelva a arrancarlo.
2. Saca los archivos de la base de datos en uso de la carpeta de datos a una
   carpeta tuya: `oar.db`, `oar.db-wal`, `oar.db-shm`, `copilot.db`,
   `copilot.db-wal` y `copilot.db-shm`, los que haya.
3. Copia la copia de seguridad en la carpeta de datos con el nombre con el
   que se ejecuta la versión que arrancas: `copilot.db` para una versión
   anterior a 0.9.20; para 0.9.20 y posteriores, el nombre con el que se
   ejecutaba el relay, el que mostraba `oar doctor`. La copia es un solo
   archivo: no le corresponde ningún `-wal` ni `-shm`.
4. Arranca la versión de la que son los datos: instálala antes si hace falta,
   con `oar update --to <version>` o con ese commit en un checkout de git, y
   luego `oar start`.

<kbd>Nuevo en 0.9.27</kbd> Una base de datos restaurada contiene una copia más antigua del
hash del token del relay. Si el token se sustituyó con `oar setup --new-token`,
o cambió fuera de OAR, después de hacer la copia de seguridad, el siguiente
arranque muestra *The relay token was changed outside OAR*: es lo esperado tras
una restauración que hiciste tú, así que descártalo. El token vigente es el de
`relay-secrets.json`.

La base de datos restaurada indica la versión antigua como la última que se
ejecutó sobre ella, así que un arranque posterior de una versión más nueva
vuelve a hacer una copia antes de sus migraciones. Abre una copia solo en modo
de solo lectura (`sqlite3 'file:<backup>?immutable=1'`): abrirla para escribir
crea archivos `-wal` y `-shm` junto a ella y puede cambiarla.

<a id="out-of-memory"></a>

## El relay se quedó sin memoria <kbd>Nuevo en 0.9.19</kbd>

El relay arranca con un límite de heap fijo: el 60 % de la RAM de la máquina, en pasos de 64 MB, como mínimo 2.048 MB y como máximo 8.192 MB, y nunca por debajo del valor predeterminado de Node.js, pero nunca por encima de la memoria que hay. En un contenedor con límite de memoria, cuenta ese límite en lugar de la RAM. En una máquina con 4 GB son unos 2,3 GB. Cada inicio escribe en el registro el límite y de dónde viene:

```text
[relay] heap limit 2368 MB (default: 60% of 3.9 GB RAM)
```

Al arrancar y cada 10 minutos, el registro recibe una línea como `[relay] memory rss=812 heapUsed=640 heapLimit=2560`, y una línea `[relay] memory high: …` adicional cuando el heap en uso supera el 80 % del límite. <kbd>Nuevo en 0.9.43</kbd> La línea añade la memoria externa y la de array buffers, la memoria libre y total de la máquina, el mayor retraso del bucle de eventos y, en Windows, la carga de confirmación (commit charge); mientras esa carga supera el 90 % de su límite, la línea llega cada minuto.

Cuando el relay se queda sin memoria, vuelve a arrancar solo, como tras cualquier fallo: hasta 2 veces seguidas, y el 3.er fallo seguido lo detiene con el código de salida 1, tras lo cual el servicio de systemd de Linux lo vuelve a iniciar. Una ejecución de 10 minutos o más pone la cuenta a cero. <kbd>Nuevo en 0.9.20</kbd> El servicio lo inicia al cabo de 2 segundos, luego con esperas más largas de hasta 5 minutos, y nunca se rinde (systemd anterior a 254: cada 10 segundos); consulta [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux). Antes de 0.9.19, un relay que se quedaba sin memoria seguía caído. Tras actualizar desde una versión anterior, el límite de heap y este rearranque solo funcionan cuando el propio `oar` se ha detenido y vuelto a iniciar ([Notas de actualización de 0.9.19](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-19)).

Para fijar el límite tú mismo, pon `heapLimitMb` (MB enteros, al menos 512) en [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29#memory) y reinicia el relay. Un `--max-old-space-size` en `NODE_OPTIONS`, o en la línea de comandos de `node` que inicia `server.js`, gana sobre `heapLimitMb`. A diferencia de `heapLimitMb`, un `NODE_OPTIONS` fijado en una shell se pierde cuando otra cosa reinicia el relay.

<a id="heap-snapshot"></a>

### La instantánea del heap

Cuando el heap se acerca a su límite, Node.js escribe una instantánea del heap (`Heap.<date>.<time>.<pid>.….heapsnapshot`) en la carpeta `diagnostics` de la carpeta de datos del relay ([Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#contents)). El relay crea esa carpeta y escribe su ruta en el registro al iniciar; en Linux y macOS solo tú puedes abrirla.

- **Disco:** una instantánea ocupa más o menos lo mismo que el heap en uso, es decir, hasta el límite. Cuando la unidad de la carpeta de datos tiene libre menos del doble del límite de heap, el relay arranca sin instantánea y escribe en el registro por qué.
- **Memoria:** escribirla puede necesitar hasta aproximadamente el doble del heap en uso, y el relay no responde mientras la escribe. En una máquina pequeña, escribirla puede fallar o hacer que el proceso termine; entonces el relay termina como lo habría hecho sin ella.
- **Leerla:** cópiala fuera de la máquina, ábrela en Chrome DevTools, en **Memory** → **Load** (Memoria → Cargar), y ordena por *Retained size* (tamaño retenido) para ver qué retiene la memoria. Una instantánea de una ejecución anterior y sana muestra qué creció.

> [!WARNING]
> **Una instantánea contiene tus secretos**
>
> Una instantánea del heap contiene todo lo que había en la memoria del relay, incluidos el token de acceso y las claves de API de los proveedores. Nunca compartas una tal cual, y bórrala cuando ya la hayas leído: el relay nunca borra instantáneas.

<a id="report"></a>

## Informar de un problema

Si nada de lo anterior ayuda, abre una incidencia en
[github.com/oar-sh/oar/issues](https://github.com/oar-sh/oar/issues). Incluye:

- la salida de `oar --version`;
- la salida de `oar doctor`, y de `oar status`;
- qué hiciste, qué esperabas y qué pasó, con el mensaje exacto;
- las líneas relevantes del registro que corresponde al problema ([Registros](#logs)), no el
  archivo entero.

> [!WARNING]
> **Quita antes los secretos**
>
> Antes de publicar, quita los tokens de acceso (también la parte `?token=` de una dirección),
> las claves de API y los tokens de túnel, y sustituye las rutas personales, los nombres de host y
> los nombres de cuenta. La incidencia es pública.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/troubleshooting/">oar.sh/es/docs/troubleshooting/</a>. Los cambios hechos aquí se sobrescriben.</sub>
