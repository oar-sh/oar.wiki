<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Install) · [Deutsch](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%85-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E8%A3%9D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR es un relay que ejecutas en tu propia máquina. Al instalarlo, el comando
`oar` queda disponible en esa máquina. En macOS y Linux, una sola línea hace todo
el trabajo: encuentra o descarga Node.js, instala OAR, escribe la configuración y
arranca el relay. En Windows, el instalador necesita que Node.js ya esté
instalado, y siempre puedes instalar con npm o desde un checkout de git.

<a id="requirements"></a>

## Requisitos

| Requisito | Necesario para | Notas |
|---|---|---|
| macOS, Linux, Windows o WSL | el host del relay | El instalador de macOS y Linux puede descargar Node.js para CPU x64 y arm64. WSL usa el instalador de Linux. <kbd>Nuevo en 0.9.23</kbd> En Linux, glibc 2.34 o posterior, por ejemplo Debian 12, Ubuntu 22.04 o RHEL 9; consulta [Linux necesita glibc 2.34](#glibc) |
| Node.js 22.13 o posterior | siempre | El instalador de macOS y Linux descarga su propia copia cuando la tuya falta o es demasiado antigua. El instalador de Windows solo lo comprueba |
| tmux (opcional) | Linux y macOS | Los workers de sesión se ejecutan en sesiones de tmux desacopladas. Sin tmux, se ejecutan como procesos en segundo plano normales. Windows nunca usa tmux |
| `cloudflared` (opcional) | el [túnel de Cloudflare](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29) integrado | OAR no lo incluye; instálalo tú |
| La CLI o la clave de un proveedor (opcional) | los chats con ese proveedor | Cada proveedor tiene su propio inicio de sesión; consulta las [páginas de proveedores](https://github.com/oar-sh/oar/wiki/Proveedores-%28ES%29) |
| El registro de npm, una vez por versión de SDK de agentes | los chats de Claude, Claude API, DeepSeek y Cursor | <kbd>Nuevo en 0.9.24</kbd> El relay descarga el SDK de agentes que necesita un chat así cuando configuras el proveedor o lo usas por primera vez: unos 360–370 MB para Claude, 40–50 MB para Cursor. Consulta [SDK de agentes](#agent-sdks) |
| Python 3, make y un compilador de C++ | solo en Android con Termux, ARM de 32 bits y FreeBSD | <kbd>Nuevo en 0.9.23</kbd> Allí, [`oar build-native`](#build-native) compila con ellos el binding de SQLite. En Termux: `pkg install python clang make` |

No hace falta nada más para instalar. Los proveedores los añades cuando OAR ya
está en marcha.

<a id="unix"></a>

## macOS y Linux

```bash
curl -fsSL oar.sh/install | sh
```

Puedes leer antes el script en [oar.sh/install](https://oar.sh/install).
Necesita `curl` o `wget`, y `tar` cuando tiene que descargar Node.js. Se niega a
ejecutarse como root: OAR se instala por usuario, y nada necesita root.

<a id="unix-steps"></a>

### Qué hace

1. Mira lo que tiene la máquina e imprime un plan: qué Node.js usa, dónde instala
   OAR, qué escribe en el perfil de tu shell y cómo se arrancará el relay.
2. Pregunta `Continue? [Y/n]`. Enter o `y` continúa; cualquier otra respuesta no
   cambia nada.
3. Instala el paquete `@oar-sh/oar` (la última versión, salvo que fijes una
   versión o un canal).
4. Ejecuta `oar setup --defaults --start`: escribe la configuración (acceso
   solo para esta máquina, el primer puerto libre a partir de 3333 o el puerto
   que fijes con `OAR_PORT`), crea un token del relay y arranca el relay.
   Imprime la URL del relay y un código QR. <kbd>Nuevo en 0.9.27</kbd> Un token nuevo se
   muestra una sola vez, en esa dirección y en una línea propia: guárdalo en tu
   gestor de contraseñas, porque después ningún archivo lo contiene.
5. Imprime la versión, te dice que el relay está en marcha y lista los comandos
   `oar`, `oar setup` y `oar doctor`.

<kbd>Nuevo en 0.9.23</kbd> Entre los pasos 3 y 4 ejecuta [`oar build-native`](#build-native),
que no tiene nada que hacer donde se incluye un binding de SQLite precompilado.
Si la compilación falla, el instalador se detiene ahí y explica cómo compilar el
binding. Una versión fijada anterior a 0.9.23 no tiene ese comando, y el
instalador se salta el paso.

En Linux con una sesión de usuario de systemd, el relay se arranca como un
[servicio de usuario de systemd](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux), así que vuelve tras un reinicio. En los demás casos (macOS, contenedores, WSL
sin systemd) se arranca en segundo plano, y `oar start` lo vuelve a arrancar tras
un reinicio.

<a id="unix-where"></a>

### Dónde se instala

Cuál de los tres casos se aplica depende del Node.js que tenga la máquina.

| La máquina tiene | Lo que hace el instalador |
|---|---|
| Node.js 22.13 o posterior, y una carpeta global de npm en la que puedes escribir (nvm, fnm, Homebrew, un prefijo de usuario) | Ejecuta `npm install -g`, como harías a mano |
| Node.js 22.13 o posterior, pero una carpeta global de npm que necesita root (un paquete de la distribución o de NodeSource) | Instala el paquete en `~/.oar/npm` con tu Node.js y pone un comando `oar` en `~/.local/bin`. Tu configuración de npm no cambia |
| Ningún Node.js, uno anterior a 22.13, un Node.js sin npm, o `OAR_NODE=private` | Descarga el Node.js 24 actual de nodejs.org en `~/.oar/runtime/node` (con suma de comprobación verificada, unos 30 MB), instala con él el paquete en `~/.oar/npm` y pone un comando `oar` en `~/.local/bin` |

Solo OAR usa su propio Node.js. El comando `oar` de `~/.local/bin` pone ese
Node.js al final del `PATH`, así que un Node.js tuyo sigue teniendo prioridad en
las sesiones del relay.

En los dos últimos casos, cuando `~/.local/bin` no está en tu `PATH`, el
instalador incluye el cambio en su plan y luego añade una línea de comentario
(`# added by the OAR installer`) y una línea `export PATH` al archivo de inicio de
tu shell: `~/.zshrc` para zsh, `~/.bash_profile` para bash en macOS,
`~/.bashrc` para bash en Linux y `~/.profile` en los demás casos. Las terminales
nuevas encuentran `oar`; en la actual, ejecuta la línea `export PATH=...` que
imprime el instalador.

<a id="unix-options"></a>

### Opciones

Los flags van después de `sh -s --`. Las variables van antes de `sh`.

| Opción | Efecto |
|---|---|
| `--yes`, `-y` | Omite la pregunta. Úsalo en scripts y en CI |
| `OAR_YES=1` | Lo mismo que `--yes` |
| `OAR_VERSION=x.y.z` | Instala esa versión en lugar de la última |
| `OAR_CHANNEL=beta` | Instala desde el canal beta en lugar del estable. Cualquier otro valor significa estable. `OAR_VERSION` prevalece sobre él |
| `OAR_PORT=n` | Fija el puerto del relay en la configuración |
| `OAR_NODE=private` | Usa el propio Node.js de OAR en `~/.oar/runtime/node` aunque el tuyo sirva |
| `OAR_DRY_RUN=1` | Imprime el plan y no instala nada |

Cualquier otro flag detiene el instalador con `unknown option`.

```bash
curl -fsSL oar.sh/install | sh -s -- --yes
curl -fsSL oar.sh/install | OAR_VERSION=0.9.19 OAR_PORT=3400 sh
curl -fsSL oar.sh/install | OAR_DRY_RUN=1 sh
```

<a id="unix-again"></a>

### Volver a ejecutarlo

El instalador puede volver a ejecutarse en cualquier momento. Instala de nuevo el
paquete (la última versión, salvo que fijes una), así que también sirve como
actualización. Conserva una configuración existente, reutiliza el propio Node.js
de OAR si sigue siendo lo bastante reciente, reescribe el lanzador `oar` y añade
las líneas de `PATH` a tu perfil una sola vez.

<a id="unix-no-tty"></a>

### Ejecutarlo sin terminal

Cuando se canaliza desde `curl`, el script hace su pregunta en la terminal. Sin
terminal, por ejemplo en un job de CI, se detiene con `no terminal to ask on` y no
cambia nada. En ese caso, pasa `--yes`.

<a id="unix-limits"></a>

### Dónde se detiene

- No tiene una compilación de Node.js para sistemas musl como Alpine, ni para CPU
  que no sean x64 y arm64. Instala tú Node.js 22.13 o posterior y vuelve a
  ejecutar el instalador.
- Si no se puede llegar a nodejs.org, falla una descarga o una suma de
  comprobación, o el Node.js descargado no se ejecuta, se detiene y no instala
  nada.
- Las versiones anteriores a 0.9.8 se instalan igual, pero su `oar setup` no puede
  arrancar el relay. En ese caso, el instalador solo escribe la configuración y no
  arranca el relay.

<a id="windows"></a>

## Windows

```powershell
irm oar.sh/install.ps1 | iex
```

Esto necesita PowerShell 5 o posterior y Node.js 22.13 o posterior ya instalado.
A diferencia del instalador de macOS y Linux, no descarga Node.js, no pide
confirmación y no arranca el relay. Hace esto:

1. Comprueba que existen `node` y `npm` y que Node.js es lo bastante reciente.
2. Imprime el plan.
3. Ejecuta `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   <kbd>Nuevo en 0.9.24</kbd> La versión actual no necesita `--allow-scripts`: la lista está
   ahí para una versión anterior fijada, y sus nombres no cambian nada en una más
   reciente. <kbd>Nuevo en 0.9.23</kbd> Después ejecuta [`oar build-native`](#build-native), que no tiene nada que
   hacer en Windows sobre x64 y arm64, y se detiene si falla.
4. Ejecuta `oar setup`. En una terminal pregunta si crear un token del relay
   nuevo, el acceso (solo esta máquina, o LAN), el puerto y,
   <kbd>Nuevo en 0.9.15</kbd> cómo arranca el relay: al iniciar sesión, al encender antes de
   que nadie inicie sesión (con una petición de administrador) o nunca. Después
   escribe la configuración e imprime la URL del relay.

Ejecuta después `oar start` para arrancar el relay; el inicio automático que
elegiste lo arranca en el siguiente inicio de sesión o encendido.
[`oar autostart`](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows) cambia el modo más
adelante. Lo que viene a continuación está en
[Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29).

| Opción | Efecto |
|---|---|
| `$env:OAR_VERSION = '0.9.19'` | Instala esa versión en lugar de la última |
| `$env:OAR_CHANNEL = 'beta'` | Instala desde el canal beta en lugar del estable |
| `$env:OAR_DRY_RUN = '1'` | Imprime el plan y no instala nada |

Fija la variable en la misma ventana de PowerShell antes del comando. El
instalador de Windows no tiene `OAR_PORT`; `oar setup` pregunta el puerto, o
ejecutas `oar setup --port <port>`.

> [!NOTE]
> **PowerShell bloquea los scripts**
>
> El instalador llama a los shims `.cmd` de `npm` y `oar`, porque la directiva de
> ejecución predeterminada de Windows PowerShell rechaza los `.ps1`. Si tu
> directiva es `Restricted` o `AllSigned`, te lo indica al final. Escribe `oar.cmd`
> en lugar de `oar`, o permite los scripts locales una vez:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

Si la instalación funciona pero no se encuentra `oar`, abre una terminal nueva y
ejecuta `oar.cmd setup`.

<a id="npm"></a>

## npm

```bash
npm install -g @oar-sh/oar
oar setup
```

<kbd>Nuevo en 0.9.24</kbd> El paquete ocupa unos 50 MB en Linux x64, y ninguna de sus
dependencias tiene script de instalación, así que npm 12 no necesita
`--allow-scripts`. Los SDK de agentes de Claude y Cursor no están en él: el relay
descarga el que necesita un proveedor la primera vez que se usa; consulta
[SDK de agentes](#agent-sdks).

<kbd>Nuevo en 0.9.34</kbd> El paquete incluye un `npm-shrinkwrap.json`. Con npm 11,
`npm install -g @oar-sh/oar` (también a través de los instaladores de oar.sh y
de `oar update`) instala exactamente las versiones con las que se probó la
versión, incluidas las dependencias de las dependencias. npm 12 ignora ese
archivo; allí las dependencias propias de OAR se quedan en sus versiones
exactas, y las de ellas llegan en las versiones más nuevas que permiten sus
rangos, como antes.

Una versión anterior necesita que npm 12 permita sus scripts de instalación.
0.9.23 necesita `--allow-scripts=koffi`, y 0.9.22 o anterior la lista más larga
`--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`; consulta
[Volver a 0.9.23](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-23). npm 10 y 11 aceptan el flag
y no lo necesitan.

> [!WARNING]
> **Versiones anteriores a 0.9.24: nunca con --ignore-scripts**
>
> `--ignore-scripts` omite todos los scripts de instalación. En 0.9.23 es el de
> koffi, y hasta 0.9.22 también el del módulo nativo de SQLite, así que el relay no
> puede arrancar, y la copia de los datos de una versión anterior.

<a id="build-native"></a>

### Termux, ARM de 32 bits, FreeBSD <kbd>Nuevo en 0.9.23</kbd>

better-sqlite3, el módulo de SQLite de OAR, incluye su binding para Linux, macOS
y Windows sobre x64 y arm64. En cualquier otro sitio, en Android con Termux, en
ARM de 32 bits y en FreeBSD, `oar build-native` lo compila una vez en el paquete
instalado. Necesita Python 3, make y un compilador de C++. En Termux:

```sh
pkg install nodejs python clang make
npm install -g @oar-sh/oar
oar build-native
oar setup
```

La compilación tarda unos minutos. Un relay que arranca sin el binding indica
qué comando ejecutar y termina. Las actualizaciones posteriores con el botón
**Update** (Actualizar) o con `oar update` compilan el binding por sí mismas antes
de que el relay se reinicie; consulta [Actualizar desde la interfaz web](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#web).
<kbd>Nuevo en 0.9.33</kbd> `oar build-native` usa el node-gyp que viene con npm, o uno
instalado con `npm install -g --ignore-scripts node-gyp`; él mismo no descarga
ninguno. Una actualización comprueba si estas herramientas están antes de
instalar nada, y se niega indicando qué instalar cuando falta alguna.

<kbd>Nuevo en 0.9.24</kbd> Ningún SDK de agentes tiene una compilación para Android con
Termux, ARM de 32 bits o FreeBSD. Allí, los chats de Claude, Claude API, DeepSeek
y Cursor dicen que el SDK no está disponible en esta plataforma; los chats de
Copilot y OpenAI funcionan. En Android, OAR en un Debian que se ejecuta dentro de
Termux cuenta como Linux arm64, donde se instalan los dos SDK. Consulta
[SDK de agentes](#agent-sdks-platforms).

<a id="glibc"></a>

### Linux necesita glibc 2.34 <kbd>Nuevo en 0.9.23</kbd>

El binding que better-sqlite3 incluye para Linux sobre x64 y arm64 necesita
glibc 2.34 o posterior, por ejemplo Debian 12, Ubuntu 22.04 o RHEL 9. En un
sistema más antiguo, el relay se detiene en su primer arranque y dice que
actualices el sistema operativo. Un binding compilado con `oar build-native` no
se usaría ahí. Quédate en 0.9.22 hasta que el sistema esté actualizado.

`oar setup` crea la configuración e imprime la URL del relay, pero no arranca el
relay salvo que pases `--start`. Usa después `oar start`. La carpeta global de npm
debe admitir escritura y su carpeta `bin` debe estar en tu `PATH`;
`npm prefix -g` muestra dónde está. Si necesita root, no uses `sudo`: ejecuta en
su lugar el instalador en macOS o Linux. Para actualizar más adelante, ejecuta
[`oar update`](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#cli).

<a id="checkout"></a>

## Desde un checkout de git

```bash
git clone https://github.com/oar-sh/oar
cd oar
npm install
node bin/oar.js setup   # writes server/config.json and makes a relay token, shown once
npm start               # the same as: node server/server.js
```

Un checkout se diferencia de una instalación global en estas cosas:

- **El estado vive dentro del repositorio:** `server/config.json`, `server/data/`,
  `server/uploads/`, `server/logs/` y <kbd>Nuevo en 0.9.20</kbd> `server/backups/`. Una instalación global guarda su estado en
  `~/.oar` (consulta [Dónde guarda OAR sus archivos](#files) y [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#state-folder)).
- **Nunca se actualiza solo.** Actualiza con `git pull` y `npm install`, y luego
  reinicia el relay con [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart) (Reiniciar el relay web) en el menú `︙` de una conversación.
  `oar update` es para instalaciones globales.
- **`oar start`, `oar stop` y `oar restart` son solo para instalaciones globales.**
  En un checkout, `npm start` ejecuta el relay en primer plano. <kbd>Nuevo en 0.9.23</kbd>
  Un relay arrancado en una terminal imprime sus líneas de registro, cada una
  con su hora, como bajo un servicio. <kbd>Nuevo en 0.9.20</kbd>
  En Linux, `node bin/oar.js service install` ejecuta el checkout como servicio
  de usuario de systemd, y `node bin/oar.js start`, `stop`, `restart` y
  `status` pasan entonces por él. Consulta [En un checkout de
  git](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux-checkout).
- <kbd>Nuevo en 0.9.42</kbd> **Descarga los SDK de agentes como una instalación global**,
  en la misma carpeta: `npm install` no los instala. Consulta [En un checkout
  de git](#agent-sdks-checkout).

`node server/server.js --port <port>` sobrescribe el puerto de la configuración
durante una ejecución sin guardarlo. <kbd>Nuevo en 0.9.27</kbd> `server/config.json` no
contiene ningún token: el relay guarda el hash del token en su carpeta de datos,
y `node bin/oar.js setup` crea uno y lo muestra una sola vez. Un
`--token <token>` solo se lee en el primer arranque, cuando aún no hay ningún
token guardado, y después se ignora con una advertencia, porque otros procesos
del host pueden leer una línea de comandos.

<a id="agent-sdks"></a>

## SDK de agentes <kbd>Nuevo en 0.9.24</kbd>

Los chats de Claude, Claude API y DeepSeek se ejecutan en el Claude Agent SDK, y
los de Cursor en el Cursor SDK. Ninguno viene en el paquete: el relay descarga el
SDK que necesita un proveedor desde el registro de npm, en la versión exacta que
fija esta versión de OAR. Un proveedor que nunca usas no cuesta ninguna descarga
ni espacio en disco. Los chats de Copilot y OpenAI no necesitan descargar nada:
se ejecutan en la runtime que viene con la Copilot CLI. Claude Cloud y Grok
tampoco necesitan ningún SDK.

<a id="agent-sdks-when"></a>

### Cuándo descarga uno el relay

Siempre en segundo plano:

- cuando configuras su proveedor: un inicio de sesión de Claude, o Claude, Claude
  API, DeepSeek o Cursor activados o con una clave en
  [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#providers) (Ajustes → Proveedores);
- en el primer chat de un proveedor cuyo SDK falta. El chat se abre enseguida y
  muestra el aviso de abajo; tu mensaje espera en la queue y se entrega cuando
  termina la instalación;
- cuando arranca el relay, para cada proveedor en uso: activado, con la sesión
  iniciada o con una conversación que no está archivada. Tras una actualización
  son las versiones que corresponden a la nueva versión, así que el primer chat de Claude o de
  Cursor tras una actualización puede esperar a esta descarga. Mientras tanto el
  relay está en marcha; el arranque nunca la espera.

```text
⏳ Installing the Claude Agent SDK on the relay host, once for this version. Your message is delivered when it is ready.
```

Si la instalación falla, el chat muestra la causa, y el mensaje sigue en la queue
hasta que el SDK se instala, con un **Retry** (Reintentar) en Ajustes o con el
reintento automático. Consulta [Solución de problemas](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#agent-sdks).

<a id="agent-sdks-row"></a>

### Seguir y reintentar

Las pestañas **Claude**, **Claude API**, **DeepSeek** y **Cursor** de
**Settings → Providers** tienen cada una una fila para su SDK, **Claude Agent SDK**
o **Cursor SDK**: su estado, la versión fijada y la instalada, un
**Install log** (Registro de instalación), y **Install** (Instalar), **Cancel**
(Cancelar), **Retry** o **Reinstall** (Reinstalar), según lo que pida el estado.
La [referencia de ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#agent-sdk-rows) lista los
estados.

Cada 15 segundos se comprueba el progreso de una instalación: la salida de npm y
los bytes que descarga. 5 minutos sin ningún progreso cuentan como un fallo de
red. Una instalación tarda como mucho 2 horas, lo que basta para el SDK de Claude
incluso con una conexión de unos 0,4 Mbit/s. Una descarga que falla por falta de
conexión, o que se atasca así, se vuelve a intentar tras 1, 5 y 15 minutos.
Cualquier otro fallo espera a **Retry** o al siguiente arranque del relay.

En un host sin interfaz gráfica, [`oar sdk`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#sdk) y
`oar doctor` muestran la carpeta de los SDK y, de cada SDK, la versión fijada, la
versión instalada y el estado, y `oar sdk install claude` instala uno sin el
relay.

<a id="agent-sdks-network"></a>

### Red

Estos proveedores no funcionan sin conexión: OAR necesita el registro de npm una
vez por versión de SDK. La descarga ejecuta el npm que está junto al Node.js del
relay con tu configuración de npm, así que se aplican un mirror del registro, un
proxy, `cafile`, la caché de npm y sus ajustes `offline` y `prefer-offline`. Los
demás ajustes de npm que solo un proceso padre puso en el entorno del relay se
dejan fuera.

<a id="agent-sdks-space"></a>

### Espacio en disco

Los SDK viven en `sdks/` dentro de la carpeta de estado, `~/.oar/sdks` o
`%APPDATA%\oar\sdks` en Windows; `OAR_SDK_DIR` traslada esa carpeta. En Windows
debe ser una carpeta local, no una ruta de red, y tener como mucho 120
caracteres.

| SDK | Tamaño |
|---|---|
| Claude Agent SDK | unos 360–370 MB en Windows y Linux x64, unos 345–350 MB en macOS arm64, en su mayor parte el binario de Claude Code |
| Cursor SDK | 40–50 MB |
| Auxiliar de Windows, koffi | unos 3 MB, solo en Windows |

El relay conserva la versión fijada, la anterior y cualquier carpeta que una
sesión en curso aún use; las más antiguas se eliminan en el siguiente arranque o
instalación. Por eso, tras una actualización, un SDK puede ocupar durante un
tiempo el doble de su tamaño. `oar uninstall --purge` elimina la carpeta junto con
la carpeta de estado, pero una carpeta que `OAR_SDK_DIR` pone en otro sitio se
queda. La estructura está en
[Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#sdks).

Cada SDK se instala con `npm ci` a partir de un lockfile que viene con OAR, en
versiones exactas y con los scripts de npm desactivados, en una carpeta nueva que
se mueve a su sitio cuando está completa. <kbd>Nuevo en 0.9.27</kbd> El paquete trae cada
versión fijada como `server/agent-sdks/<sdk>/pin.json` y `pin-lock.json`, no
como `package.json` y `package-lock.json`, que los escáneres de dependencias
leen como dependencias propias de OAR; el relay los escribe en la carpeta nueva
con los nombres que necesita `npm ci`. Los SDK ya instalados no se vuelven a
descargar. Una carpeta cuenta como instalada solo
cuando el archivo marcador, que se escribe el último, lista sus archivos con sus
tamaños y estos coinciden; una a medio terminar o dañada se vuelve a instalar.

<a id="agent-sdks-koffi"></a>

### El auxiliar de Windows

En Windows, la comprobación del relay de que solo se ejecuta un relay por carpeta
de datos lee las horas de inicio de los procesos a través de koffi, que se
descarga de la misma manera, en cada arranque mientras falte. Su fila es
**Settings → General → This computer → Windows helper (koffi)** (Ajustes →
General → Este equipo → Auxiliar de Windows, koffi). Su binario nativo viene precompilado en
`@koromix/koffi-win32-x64` o `@koromix/koffi-win32-arm64`, así que no necesita
script de instalación. Hasta que koffi está ahí, la comprobación usa una prueba
más sencilla; consulta
[Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock).

<a id="agent-sdks-platforms"></a>

### Plataformas

Un SDK solo está disponible donde su fabricante publica una compilación. Sin ella,
la fila del proveedor dice *Not available on this platform* (No disponible en
esta plataforma) y no se reintenta nada. *Tiene una compilación*
significa que el fabricante publica una y npm la elige para esa plataforma, pero
la descarga bajo demanda aún no se ha probado allí.

| Plataforma | Claude Agent SDK | Cursor SDK |
|---|---|---|
| Windows x64 | probado con un turn | tiene una compilación |
| Linux x64, glibc | probado: se instala, y su binario de Claude Code se ejecuta | tiene una compilación |
| Linux arm64, glibc | probado: se instala y se carga, y un turn se ejecutó en la CLI de Claude Code del host | probado: se instala y se carga |
| macOS arm64 y x64 | tiene una compilación | tiene una compilación |
| Linux con musl, como Alpine | tiene una compilación | sin compilación para musl: npm instala la de glibc, sin probar |
| Windows arm64 | tiene una compilación | no disponible |
| Android con Termux, ARM de 32 bits, FreeBSD | no disponible | no disponible |

En Android, ejecuta OAR en un Debian dentro de Termux, que cuenta como Linux
arm64.

<a id="agent-sdks-checkout"></a>

### En un checkout de git

<kbd>Nuevo en 0.9.42</kbd> El relay de un checkout descarga y usa los SDK como lo hace
una instalación global: `npm install` en el checkout no los instala. Van a
`~/.oar/sdks`, `%APPDATA%\oar\sdks` en Windows, como en una instalación
global, y no a la carpeta `server/` del checkout, salvo que `OAR_SDK_DIR`
indique otra carpeta. El primer chat de un proveedor descarga su SDK, o
ejecuta antes `node bin/oar.js sdk install claude`, o `cursor`. Las pruebas
unitarias del checkout usan una carpeta propia, `.oar-test-sdks` en su raíz,
que llena `npm run test:sdks`.

Antes de 0.9.42 un checkout obtenía los dos SDK, y koffi, como devDependencies
con `npm install` y los ejecutaba desde su `node_modules`, salvo que estuviera
puesto `OAR_AGENT_SDK_SOURCE=store` o faltaran, por ejemplo tras
`npm install --omit=dev`.

<a id="platform"></a>

## Por plataforma

| | macOS | Linux | Windows | WSL |
|---|---|---|---|---|
| Instalador | `curl -fsSL oar.sh/install \| sh` | el mismo | `irm oar.sh/install.ps1 \| iex` | el de Linux, dentro de la distribución |
| Descarga Node.js | sí | sí | no, instálalo antes | sí |
| Arranca el relay | en segundo plano | como servicio de usuario de systemd si hay una sesión de usuario; si no, en segundo plano | no, ejecuta `oar start` | como servicio de systemd si systemd está activo; si no, en segundo plano |
| Arranque al iniciar sesión | aún no | `oar service install` | `oar autostart signin` o `boot` | solo con systemd |
| Carpeta de estado | `~/.oar` | `~/.oar` | `%APPDATA%\oar` | `~/.oar` dentro de la distribución |
| tmux para los workers de sesión | opcional | opcional | no se usa | opcional |

Tras un reinicio, `oar start` arranca un relay que se ejecuta en segundo plano.

<a id="wsl"></a>

### WSL

Ejecuta el instalador de Linux dentro de la distribución, no en Windows. Con la
red predeterminada de WSL, un puerto puede estar libre dentro de la distribución
mientras un programa de Windows escucha en él, y `localhost:<port>` en un
navegador de Windows llega entonces a ese programa. Por eso, una configuración
nueva toma el primer puerto libre en ambos lados, y `oar setup` rechaza un puerto
que ocupe Windows. `oar status`, `oar start` y `oar doctor` avisan cuando Windows
ocupa el puerto del relay. Para solucionarlo, elige otro puerto:

```bash
oar setup --port 3400
```

Una dirección LAN dentro de WSL es interna de WSL. Para acceder desde el teléfono,
usa un túnel o la red en modo espejo de WSL.

<a id="remove"></a>

## Quitar OAR

<kbd>Nuevo en 0.9.15</kbd> `oar uninstall` quita OAR de la máquina y conserva tus datos:

```bash
oar uninstall
```

Detiene el relay (esperando a los turns en curso), quita las entradas de inicio
automático que generó OAR (la unidad de systemd, o la entrada de inicio de sesión
y la tarea de arranque de Windows, con una petición de administrador para la
tarea de arranque) y el envoltorio de la extensión de la CLI de Copilot que
escribió `oar copilot` de una versión anterior, y hace que npm elimine el paquete cuando el comando ha terminado. Las entradas que
creaste o editaste a mano se quedan y se nombran. Tu configuración, tu base de
datos, tus archivos subidos y tus registros se quedan en la carpeta de estado, y
el comando imprime dónde; una instalación posterior los vuelve a usar.
[`oar uninstall`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#uninstall) tiene los detalles y
todos los mensajes.

Para eliminar también los datos:

```bash
oar uninstall --purge
```

Elimina la carpeta de estado después de que escribas `delete`, <kbd>Nuevo en 0.9.20</kbd>
incluidas las copias de seguridad de la base de datos de su carpeta `backups/`, y pregunta aparte
antes de eliminar una carpeta de datos fuera de ella, una dentro de un checkout de
git o `rescued-package-data`. Rechaza la raíz de una unidad, tu carpeta personal,
una carpeta del sistema y cualquier carpeta que no contenga la configuración o la
base de datos de OAR. Esto elimina tus conversaciones.

`oar uninstall` no deshace lo que el instalador de macOS y Linux añadió fuera del
paquete:

- el script `oar` de `~/.local/bin`, cuando el instalador lo puso allí (sus
  casos segundo y tercero);
- las dos líneas que añadió al archivo de inicio de tu shell, si las hay (el
  comentario `# added by the OAR installer` y la línea `export PATH` que lo
  sigue);
- `~/.oar/runtime`, el propio Node.js de OAR, si está ahí. Está dentro de la
  carpeta de estado, así que se queda sin `--purge`.

Antes de 0.9.15, o cuando `oar` ya no se ejecuta, quita las piezas a mano:
detén el relay con `oar stop` y ejecuta [`oar service remove`](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#commands)
donde haya un servicio o un inicio automático de Windows configurado; elimina el
paquete con `npm uninstall -g @oar-sh/oar`, o, tras los otros dos casos del
instalador, borra `~/.oar/npm`; después, las piezas de arriba, y `~/.oar` o
`%APPDATA%\oar` solo si quieres eliminar tus datos.

<a id="files"></a>

## Dónde guarda OAR sus archivos

Una instalación global guarda su estado en `~/.oar` (`%APPDATA%\oar` en Windows;
`OAR_STATE_ROOT` lo traslada):

- `config.json`
- `data/`, con la base de datos y los archivos subidos. <kbd>Nuevo en 0.9.20</kbd> La base
  de datos es `oar.db`, o `copilot.db` en una instalación anterior a 0.9.20
- <kbd>Nuevo en 0.9.20</kbd> `backups/`, con las [copias de seguridad de la base de
  datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) que hace el relay antes de
  las migraciones de una versión nueva, y las de `oar backup`
- `logs/`, con `server.log` y `server-err.log` cuando `oar` arrancó el relay,
  y un `worker-<session>.log` por cada worker de sesión de Node
- <kbd>Nuevo en 0.9.24</kbd> `sdks/`, con los [SDK de agentes](#agent-sdks) que descargó el
  relay (`OAR_SDK_DIR` la traslada)

Actualizar el paquete con npm nunca toca estos archivos. El instalador de macOS y
Linux puede añadir ahí dos carpetas que no son estado: `npm/` (el paquete, cuando
no se podía escribir en la carpeta global de npm) y `runtime/node/` (el propio
Node.js de OAR). `oar doctor` imprime las rutas en uso.

<a id="afterwards"></a>

## Lo que tienes después

- El comando `oar`. En una terminal, [`oar` solo abre un menú](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#menu) con el estado del
  relay y los demás comandos. [`oar setup`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#setup) cambia los ajustes (acceso desde
  otros dispositivos, puerto, token), y [`oar url`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#url) vuelve a imprimir la URL del relay.
- Una configuración, y un token del relay que se mostró una sola vez. Con el acceso
  predeterminado, el relay solo es accesible desde esta máquina, en
  `http://localhost:3333/` o el siguiente puerto libre.
- En macOS y Linux: un relay en marcha. En Windows y tras una instalación manual
  con npm: un relay que arrancas con `oar start`.

Comprueba lo que está instalado:

```bash
oar --version
oar doctor
```

[`oar doctor`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#doctor) imprime la versión, Node.js, el modo de instalación, la carpeta de estado, la ruta
de la configuración, el puerto, si hay un token del relay fijado (<kbd>Nuevo en 0.9.27</kbd> `set (hashed)`), la ruta y el tamaño de la
base de datos, <kbd>Nuevo en 0.9.20</kbd> la carpeta de copias de seguridad y sus copias, qué
CLI de proveedores responden y, <kbd>Nuevo en 0.9.24</kbd> la carpeta de los SDK de agentes con
el estado de cada SDK. No cambia nada.

<a id="troubleshooting"></a>

## Solución de problemas

Para problemas posteriores a la instalación, consulta [Solución de problemas](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#starting).

| Síntoma | Qué hacer |
|---|---|
| `npm install -g @oar-sh/oar` falla con `EACCES` | La carpeta global de npm necesita root, como con un Node.js de la distribución o de NodeSource. No uses `sudo`. Ejecuta el instalador de macOS y Linux, que instala en `~/.oar/npm` |
| El instalador de Windows dice que tu Node.js es demasiado antiguo | OAR necesita 22.13 o posterior. Instala un Node.js actual de nodejs.org y vuelve a ejecutar el instalador. (El instalador de macOS y Linux descarga en su lugar su propio Node.js y explica por qué en su plan) |
| `Node.js not found` en Windows | Instala Node.js 22.13 o posterior de nodejs.org, abre una terminal nueva y vuelve a ejecutar el instalador |
| `oar: command not found` después del instalador | Abre una terminal nueva, o ejecuta la línea `export PATH=...` que imprimió el instalador. En Windows, abre una terminal nueva y ejecuta `oar.cmd setup` |
| `oar` está bloqueado en PowerShell | Escribe `oar.cmd`, o ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| La instalación de 0.9.22 o anterior falla con errores de node-gyp o prebuild | `better-sqlite3` no tiene un binario precompilado para tu plataforma. Instala una cadena de compilación de C/C++ y Python, y vuelve a intentarlo |
| El relay se detiene al arrancar con `better-sqlite3 has no prebuilt SQLite binding for …` | <kbd>Nuevo en 0.9.23</kbd> Termux, ARM de 32 bits o FreeBSD: ejecuta `oar build-native` y vuelve a arrancar el relay. Consulta [Termux, ARM de 32 bits, FreeBSD](#build-native) |
| El relay se detiene al arrancar con `The SQLite binding that better-sqlite3 ships for … does not load on this system` | <kbd>Nuevo en 0.9.23</kbd> La glibc del sistema es anterior a 2.34. Actualiza el sistema operativo o quédate en 0.9.22. Consulta [Linux necesita glibc 2.34](#glibc) |
| Un error de `koffi` tras instalar 0.9.23 con npm 12 | Solo 0.9.23: npm 12 omitió el script de instalación de koffi. Reinstálala con `npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi`, o instala la versión actual, que no necesita ningún flag |
| Un chat de Claude, Claude API, DeepSeek o Cursor espera con `Installing the … SDK`, o la fila de su SDK dice *Install failed* (Falló la instalación) | <kbd>Nuevo en 0.9.24</kbd> El relay descarga el SDK de agentes una vez por versión. Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#agent-sdks) en Solución de problemas |
| El instalador dice `no terminal to ask on` | Añade `--yes`: `curl -fsSL oar.sh/install \| sh -s -- --yes` |
| El instalador dice `refusing to run as root` | Vuelve a ejecutarlo con tu propio usuario, sin `sudo` |
| No hay descarga de Node.js para tu sistema (musl, otra CPU) | Instala tú Node.js 22.13 o posterior y vuelve a ejecutar el instalador |
| WSL: el navegador de Windows muestra otra página o rechaza el token | Windows ocupa el puerto. Ejecuta `oar setup --port <port>` con otro |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/getting-started/install/">oar.sh/es/docs/getting-started/install/</a>. Los cambios hechos aquí se sobrescriben.</sub>
