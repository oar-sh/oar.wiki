<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E8%87%AA%E5%8B%95%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8A%A8%E5%90%AF%E5%8A%A8%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%87%AA%E5%8B%95%E5%95%9F%E5%8B%95%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

[`oar start`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#start) ejecuta el relay en segundo plano hasta que lo detienes o la máquina
se reinicia. Para que el relay vuelva solo, instala el inicio automático:
[`oar service install`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#service) <kbd>Nuevo en 0.9.9</kbd> lo configura en Linux y Windows.
<kbd>Nuevo en 0.9.15</kbd> [`oar autostart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#autostart) elige cualquiera de los dos modos de Windows, al
iniciar sesión o al encender, y `oar setup` lo pregunta en Windows. A partir de
ahí no necesitas una terminal abierta, y en un host sin pantalla no necesitas
iniciar sesión.

El servicio ejecuta el mismo relay que `oar start`: la misma configuración, la
misma carpeta de datos y la misma carpeta de registros. Nada cambia en tus
conversaciones.
<kbd>Nuevo en 0.9.14</kbd> En Windows esto también se cumple para los dos modos de inicio
automático; antes de 0.9.14 guardaban los datos dentro del paquete instalado
(consulta [Carpeta de datos de las entradas de Windows](#windows-data)).

<a id="commands"></a>

## Los comandos

```bash
oar service install
oar service status
oar service remove
```

`oar service status` es el predeterminado cuando no das ninguna palabra. Los
comandos son para instalaciones globales; en un checkout de git lo indican y no
hacen nada, <kbd>Nuevo en 0.9.20</kbd> salvo en Linux (consulta
[En un checkout de git](#linux-checkout)). `oar` solo abre un menú con una entrada para lo mismo: *Install or
remove the service* (Instalar o quitar el servicio). [`oar setup --start`](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#setup) y el instalador de macOS y Linux instalan el
servicio de Linux por ti donde existe una sesión de usuario de systemd.

| Comando | Linux | Windows |
|---|---|---|
| `oar service install` | Escribe y activa el servicio de usuario de systemd, activa el lingering y arranca el relay | Activa el inicio automático al iniciar sesión. No arranca el relay ahora: ejecuta `oar start` |
| `oar service remove` | Detiene y desactiva el servicio y elimina su archivo de unidad. El relay se detiene | Desactiva el inicio automático al iniciar sesión. Un relay en marcha sigue en marcha |
| `oar service status` | Imprime `Service: installed, running`, `installed, not running` o `not installed`, y <kbd>Nuevo en 0.9.20</kbd> de quién es la unidad, sus drop-ins y si el lingering está desactivado | Imprime `Autostart: on, at boot (scheduled task)`, `on, at sign-in` u `off` |

`oar service install` necesita una configuración: ejecuta antes [`oar setup`](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#setup).

<kbd>Nuevo en 0.9.15</kbd> `oar autostart` nombra el modo en lugar de un servicio:

```bash
oar autostart signin    # Windows: at sign-in
oar autostart boot      # Windows: at boot, before anyone signs in
oar autostart off
oar autostart status    # the default when you give no word
```

En Windows es el comando para [los dos modos](#windows), con las mismas reglas
que el control **Autostart (Windows)** (Inicio automático, Windows) de
**Settings** (Ajustes). En Linux es `oar service`: `signin` y `boot` ejecutan
ambos `oar service install`, `off` ejecuta `oar service remove` y `status`
ejecuta `oar service status`. En macOS dice
`Autostart is not supported on macOS yet. Start the relay with: oar start`.
En un checkout de git dice que es para instalaciones globales. `signin` y `boot`
necesitan una configuración; `off` y `status`, no.

<a id="linux"></a>

## Linux: el servicio de usuario de systemd

<kbd>Nuevo en 0.9.8</kbd>

El servicio se llama `oar`. `oar service install` escribe su archivo de unidad en
`~/.config/systemd/user/oar.service`, lo activa y lo arranca. También ejecuta
`loginctl enable-linger` para tu usuario. El lingering mantiene tus servicios de
usuario en marcha mientras nadie tiene la sesión iniciada, así que el relay
vuelve tras un reinicio y sigue en marcha después de que cierres la sesión. Nada
de esto necesita `sudo`. Si no se puede activar el lingering, el comando lo
indica y te da la línea que debes ejecutar tú, porque sin él el relay se detiene
al cerrar la sesión:

```bash
loginctl enable-linger "$USER"
```

La unidad arranca el relay con el Node.js que ejecutó el comando y lo vuelve a
arrancar tras un fallo. <kbd>Nuevo en 0.9.20</kbd> El supervisor propio del relay relanza
él mismo los dos primeros fallos; tras el tercer fallo en 10 minutos, systemd
lo vuelve a arrancar al cabo de 2 segundos, luego con esperas más largas de
hasta 5 minutos, y nunca se rinde (systemd anterior a 254: cada 10 segundos).
La unidad tiene `KillMode=mixed`, así que no queda ningún proceso del relay de
un supervisor muerto ocupando el puerto. Hasta 0.9.19, la unidad reiniciaba el
relay 5 segundos después de un fallo.
<kbd>Nuevo en 0.9.14</kbd> No reinicia un relay que se detuvo con el código de salida 78
(`RestartPreventExitStatus=78`): el relay usa ese código cuando no puede
funcionar sobre sus datos, por ejemplo cuando otro relay tiene su bloqueo
(consulta [Si no funciona](#troubleshooting)). Una unidad escrita por una versión
anterior no tiene esa línea hasta que vuelvas a ejecutar `oar service install`.
Lleva el `PATH` de la shell que ejecutó `oar service install`, más
`~/.local/bin` y la carpeta de ese Node.js, porque de lo contrario un servicio de
usuario de systemd arranca con un `PATH` mínimo. Las sesiones del relay
encuentran a través de él las CLI de los proveedores y `node`, así que ejecuta
el comando desde una shell de inicio de sesión tuya, no desde dentro de una
sesión de agente. Cuando tu `PATH` o tu Node.js hayan cambiado, vuelve a
ejecutar `oar service install` y luego <kbd>Nuevo en 0.9.20</kbd> `oar restart --now`:
install reescribe la unidad, pero no reinicia un servicio que ya está en
marcha, y dice `The new unit applies at the next restart: oar restart --now`.

Si hay en marcha un relay que arrancaste a mano, install lo detiene primero para
que el servicio pueda tomar el puerto. Si ese relay está ocupado y no se detiene
de inmediato, el servicio se instala y toma el relevo en el siguiente inicio de
sesión, o cuando ejecutes `oar start` una vez que el relay se haya detenido.

<a id="linux-control"></a>

### start, stop y restart

Con el servicio instalado, `oar start` pasa por systemd. <kbd>Nuevo en 0.9.20</kbd>
`oar stop` y `oar restart` le piden al relay, como sin el servicio, y esperan
a los turns en curso.

| Comando | Qué hace |
|---|---|
| `oar start` | Activa y arranca el servicio, e imprime la URL del relay |
| `oar stop` | El relay se detiene cuando terminan sus turns en curso. El servicio sigue activado, así que vuelve a arrancar la próxima vez que se inicie tu sesión de usuario: al encender con lingering, si no, al iniciar sesión, o con `oar start`. `oar service remove` lo quita definitivamente |
| `oar restart` | Cuando terminan sus turns en curso, el relay pasa el reinicio a systemd, que vuelve a arrancar todo el servicio desde cero con el código que hay en disco. Después imprime la URL del relay |
| `oar stop --now`, `oar restart --now` | Pasan por `systemctl --user` al instante: un turn en curso termina. Un relay que no responde también se detiene o se reinicia así |
| `oar status` | Dice si el relay está en marcha y muestra el servicio como `installed, running`, `installed` o `not installed` |

**🌄 Restart web relay** (Reiniciar el relay web), el botón **Update**
(Actualizar) y `oar update` reinician el servicio de la misma manera.
<kbd>Nuevo en 0.9.20</kbd> Donde funciona `systemd-run`, el relay arranca sus workers de
sesión en scopes propios
(`systemd-run --user --scope`), así que detener o reiniciar el servicio no los
termina, y sus tareas en segundo plano siguen en marcha. Un worker en un
servidor de tmux, o uno arrancado antes de 0.9.20, sigue dentro del servicio y
puede detenerse en su primer reinicio completo, una sola vez.
Los procesos auxiliares que el relay ejecuta durante un rato, como una CLI de
proveedor que se está instalando o el inicio de sesión de un proveedor, siguen
terminando con un reinicio completo.

> [!WARNING]
> **Antes de 0.9.20 el servicio se detenía de inmediato**
>
> Hasta 0.9.19, `oar stop` y `oar restart` con el servicio pasaban por systemd
> al instante: un turn en curso terminaba, y los workers de sesión y sus
> procesos en segundo plano terminaban con el servicio. Un reinicio desde la
> interfaz web solo relanzaba el relay dentro del servicio, que conservaba su
> código antiguo. Tras la actualización a 0.9.20, consulta las
> [notas de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-20).
> [Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart) explica
> qué vuelve tras un reinicio.

<a id="linux-hand-made"></a>

### Unidades que OAR no escribió <kbd>Nuevo en 0.9.20</kbd>

OAR solo cambia una unidad que escribió para esta instalación, tal como la
escribe esta versión o la 0.9.19. Una unidad editada o escrita a mano, o
escrita para otra instalación, como la instalación global junto a un checkout
de git, es *hand-made* (hecha a mano).
`oar service install`, `oar service remove`, `oar setup --start` y
`oar autostart` la dejan como está y la nombran:

```text
[oar] Left as it is: /home/dev/.config/systemd/user/oar.service (hand-made). To replace it with this install's, keeping a copy: oar service install --replace
```

`--replace` la reemplaza, o con `remove` la elimina, después de guardar una
copia como `oar.service.bak` a su lado (`oar.service.bak-2` cuando ese nombre
ya está ocupado).

Los ajustes propios, como una variable de entorno o un límite de memoria, van
en un drop-in: un archivo `~/.config/systemd/user/oar.service.d/<name>.conf`.
OAR nunca los escribe ni los elimina, siguen aplicándose tras `--replace`, y
`oar service status` los lista:

```text
[oar] Service: installed, running
[oar] Unit: /home/dev/.config/systemd/user/oar.service (written by OAR for this install)
[oar] Drop-in: /home/dev/.config/systemd/user/oar.service.d/memory.conf (your own settings, kept)
[oar] Lingering is off: the relay stops when you log out. Switch it on with: loginctl enable-linger "$USER"
```

<a id="linux-checkout"></a>

### En un checkout de git <kbd>Nuevo en 0.9.20</kbd>

```bash
node bin/oar.js service install
```

instala el servicio para el checkout. Su unidad ejecuta `node server/server.js`
en el checkout, con el `server/config.json`, los datos y los registros del
checkout, como hace `npm start`. Las variables como
`COPILOT_WEB_RELAY_DATA_DIR` definidas en tu shell no se trasladan; `install`
nombra cada una, y tú la pones en un drop-in. `node bin/oar.js start`, `stop`,
`restart` y `status` pasan entonces por el servicio.

Una unidad hecha a mano solo cuenta como servicio del checkout cuando su
`ExecStart` ejecuta `<checkout>/server/server.js`. Una con
`WorkingDirectory=<checkout>` que ejecuta `npm start` o un `server/server.js`
relativo no cuenta:
`node bin/oar.js start` y `restart` se niegan, y `status` dice que no es para
este checkout. `node bin/oar.js service install --replace` pone la unidad de
OAR en su lugar.

<a id="linux-logs"></a>

### Estado y registros

```bash
systemctl --user status oar
```

muestra si el servicio está en marcha. La unidad no redirige la salida del relay,
así que systemd la guarda en el journal: `journalctl --user -u oar` la lee.

La unidad también fija la carpeta de registros del relay en la carpeta `logs` de
la [carpeta de estado](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs) de OAR (`~/.oar/logs` por defecto). El relay guarda allí una copia de su consola
en `relay-console.log`, y cada worker de sesión escribe un `worker-<session>.log`.
[`oar doctor`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#doctor) imprime la carpeta de estado en la que se encuentran.

> [!NOTE]
> **server-err.log**
>
> Cuando `oar start` falla, dice `The relay did not come up — see …/server-err.log`.
> Ese archivo solo se escribe cuando el propio `oar start` arranca el relay en
> segundo plano, no con el servicio. Con el servicio instalado, lee en su lugar el
> journal o `relay-console.log`.

<a id="windows"></a>

## Windows

<kbd>Nuevo en 0.9.2</kbd>

Windows tiene dos modos de inicio automático. Ambos ejecutan el mismo relay con
la misma configuración.

| | Al iniciar sesión | Al encender |
|---|---|---|
| Qué es | Un script en tu carpeta Startup (Inicio) que abre una ventana de terminal visible titulada *OAR Web Relay* cuando inicias sesión | Una tarea programada llamada `oar-relay` que ejecuta el relay con tu usuario, sin ventana, antes de que nadie inicie sesión. Arranca 30 segundos después del encendido y, si el relay falla, se reinicia hasta 5 veces, con un minuto de separación |
| Cuándo es accesible el relay | Después de que inicies sesión | Unos 60 segundos después del encendido, sin nadie con la sesión iniciada |
| Se fija con | `oar autostart signin`, `oar service install`, `oar setup` o el control **Autostart (Windows)** | `oar autostart boot`, `oar setup` o el control **Autostart (Windows)** |
| Permisos | Ninguno más allá de los tuyos | Una confirmación de administrador (UAC), para activarlo y para desactivarlo |
| Lo que queda en segundo plano | La ventana de terminal | La tarea. Sin ventana, nada que cerrar |

El control está en [**⚙️ Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General), con la etiqueta **Autostart (Windows)**.
Solo aparece en un relay de Windows y tiene tres opciones:

```text
Off
At sign-in — visible terminal after you log on
At system startup — headless, no logon needed
```

<kbd>Nuevo en 0.9.15</kbd> En una terminal de Windows, [`oar setup`](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#setup) pregunta el modo
como última pregunta, con el modo vigente como valor predeterminado:

```text
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

Enter conserva el modo tal como está. `oar setup --autostart signin|boot|off` lo
fija sin la pregunta. Si no se puede leer la tarea de arranque, setup no
pregunta. Cuando el cambio no se completa, setup escribe igualmente la
configuración, dice
`The config is written; the autostart step did not go through (see above).`
y sale con 1.

Cada cambio quita la entrada del otro modo, pero solo una que haya generado OAR
(consulta [Entradas que OAR no creó](#windows-hand-made)).

<a id="windows-signin"></a>

### Al iniciar sesión

Elige **At sign-in** (Al iniciar sesión), o ejecuta `oar autostart signin` u
`oar service install`. Todos escriben la misma entrada, `oar-web-relay.cmd` en tu
carpeta Startup, así que los comandos y el control coinciden.
`oar autostart off`, `oar service remove` u **Off** (Desactivado) la eliminan.
Ninguno de ellos arranca el relay en el momento: el relay arranca en tu siguiente
inicio de sesión, o ahora con `oar start`. Pasar del modo de encendido al de
inicio de sesión requiere la confirmación de administrador que quita la tarea de
arranque.

<a id="windows-boot"></a>

### Al encender

Elige **At system startup** (Al encender), o ejecuta `oar autostart boot`.
Registrar una tarea de arranque requiere permisos de administrador, y el relay se
ejecuta sin ellos, así que Windows pide una confirmación de administrador; la
única parte elevada es la llamada a `schtasks`. La petición solo aparece en el
escritorio del propio PC. `oar autostart` imprime
`Confirm the administrator prompt to register the boot task …` y espera. Desde un
navegador en otro dispositivo, **Settings** muestra *Confirm the admin prompt on
the PC…* (Confirma la petición de administrador en el PC…). Ambos esperan hasta
dos minutos; una petición que nadie haya respondido para entonces cuenta como
fallida. La tarea se ejecuta con tu usuario sin una contraseña guardada. Los
archivos locales y el túnel funcionan como siempre; la tarea no tiene
credenciales para recursos compartidos de red.

Volver a **Off** o a **At sign-in** (`oar autostart off`,
`oar autostart signin`) requiere la misma confirmación para quitar la tarea.
<kbd>Nuevo en 0.9.15</kbd> El control activa la entrada de inicio de sesión solo después de
que se haya confirmado esa petición y la tarea haya desaparecido.

<kbd>Nuevo en 0.9.15</kbd> Una petición rechazada no cambia nada: `Nothing changed: the
administrator prompt was declined.` El modo anterior queda como estaba, y no se
deja ningún archivo atrás. Si el propio cambio falla después de la petición,
restaura las tareas que eliminó a partir de sus copias (`<task>.task.xml.bak` en
la carpeta de OAR, `%APPDATA%\oar`), conserva las copias e informa del fallo. Si
la petición se confirmó pero después no se puede volver a leer la tarea, OAR lo
indica, nombra las copias y no deshace nada. En la interfaz web, un fallo muestra
el problema y un comando para ejecutar en su lugar desde un PowerShell elevado.

<kbd>Nuevo en 0.9.15</kbd> El modo de encendido se activa y se desactiva aunque la ruta de tu
perfil tenga un espacio, un apóstrofo o caracteres no ASCII, por ejemplo
`C:\Users\Jürgen`. Las versiones anteriores fallaban ahí, o tomaban la propia
tarea de OAR por una hecha a mano.

La tarea de arranque inicia un script lanzador que genera OAR,
`oar-web-relay-launcher.cmd` en la carpeta de OAR. <kbd>Nuevo en 0.9.11</kbd> El lanzador
añade la carpeta de Node.js al final del `PATH`. El relay arranca sus workers con
su propio Node.js por ruta completa, así que arrancan aunque el `PATH` de la
tarea no tenga `node` ([El proceso del agente](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#worker)).

Cuando falta un lanzador generado o procede de una versión anterior,
**Settings** nombra la diferencia en lugar de informar de un fallo, y elegir de
nuevo **At system startup** (u `oar autostart boot`) lo regenera. Cuando falla un
cambio del ajuste, **Settings** muestra el motivo del relay. Si existe una
entrada de inicio de sesión junto a la tarea de arranque, el ajuste avisa de que
puede arrancar el relay dos veces; elige de nuevo **At system startup** para
limpiarlo.

`oar service` solo informa de este modo. Mientras exista la tarea de arranque,
`oar service install` y `oar service remove` se niegan y te remiten a
`oar autostart signin|off` o a **Settings**; `oar service status` imprime
`on, at boot (scheduled task)`.

<a id="windows-restart"></a>

### Volver a arrancar tras una salida <kbd>Nuevo en 0.9.43</kbd>

El lanzador de cualquiera de los dos modos, al iniciar sesión desde la carpeta
Inicio o al arrancar el sistema desde la tarea `oar-relay`, vuelve a arrancar
el relay unos 2 segundos después de que termine, salvo tras una parada limpia,
una parada intencionada o si falta Node. Cada vez añade una línea a su
registro, `oar-web-relay.log` al iniciar sesión y `oar-web-relay-launcher.log`
al arrancar el sistema:

```text
relay exited with code N; starting it again
```

Un relay que sigue terminando de forma no limpia en menos de 10 minutos espera
más antes de cada nuevo arranque: 10 s, 30 s, 1 min, 2 min y luego 5 min cada
vez. El lanzador nunca se rinde, y un final limpio reinicia la cuenta.

- **Nada que instalar.** El inicio automático se activa como antes. En su
  primer arranque, 0.9.43 actualiza los lanzadores que escribió un OAR
  anterior; uno editado a mano se deja como está (consulta
  [Entradas que OAR no creó](#windows-hand-made)). El bucle funciona desde el
  siguiente inicio de sesión o arranque del sistema.
- **Una parada sigue siendo una parada.** `oar stop` y `oar restart --now`
  terminan primero el bucle del lanzador. `oar start` no tiene ese bucle.
- **Antes de volver a 0.9.42,** desactiva el inicio automático. Consulta
  [Volver a 0.9.42](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-42).

<kbd>Nuevo en 0.9.43</kbd> Un relay que arranca justo después de que otro se haya detenido
ya no se rechaza con «Relay already running»: al arrancar espera hasta 5
segundos a que el relay anterior suelte su bloqueo, y la primera apertura de la
base de datos se reintenta durante hasta 5 segundos mientras el relay anterior
aún tiene sus archivos. Un relay que sigue en marcha después de eso se rechaza
como antes. Los demás sistemas no esperan.

<a id="windows-status"></a>

### Estado <kbd>Nuevo en 0.9.15</kbd>

`oar autostart status` imprime el modo, luego cada entrada que haya y si la
generó OAR:

```text
[oar] Autostart: at boot, before anyone signs in (scheduled task)
[oar]   scheduled task \oar-relay (generated by OAR)
[oar]   C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (generated by OAR)
```

El modo es `at sign-in (Startup folder)`, `at boot, before anyone signs in
(scheduled task)`, `off` o `unknown, the boot task could not be read
(<reason>)`. Una entrada hecha a mano dice `<path> (hand-made)`, y una que dejó
otra instalación de OAR, `<path> (hand-made: it starts the OAR install in <folder>)`.
Cuando hay una, una última línea dice cómo sustituirla.

<a id="windows-hand-made"></a>

### Entradas que OAR no creó <kbd>Nuevo en 0.9.15</kbd>

OAR solo cambia las entradas de inicio automático que están exactamente como las
generó una versión de OAR para esta instalación, tanto en la interfaz web como en
`oar autostart`. Cualquier otra entrada es *hand-made* (hecha a mano) y nunca se
elimina ni se sobrescribe:

- una entrada de Startup que editaste, o una de otra instalación o configuración
  de OAR;
- la tarea de arranque cuando difiere de la que registra OAR en la cuenta, el
  nivel de ejecución, su única acción, su único desencadenador de arranque o sus
  ajustes;
- un lanzador que editaste;
- una tarea llamada `oar-relay` que creó otra persona, y la tarea de arranque de
  antes del cambio de marca.

Mientras una entrada hecha a mano fuera a quedarse junto al nuevo modo, o fuera a
ser sustituida por él, un cambio no modifica nada y nombra la entrada:

```text
[oar] Nothing changed: OAR does not delete or overwrite an autostart entry it did not make. Remove it yourself, or replace it keeping a copy: oar autostart boot --replace.
[oar] Left as it is: C:\Users\dev\AppData\Roaming\oar\oar-web-relay-launcher.cmd (hand-made).
```

La interfaz web muestra el mismo mensaje. Una entrada hecha a mano del modo que
eliges sirve para ese modo y se queda (`Left as it is: …`). Para sustituir las
entradas hechas a mano por las propias de OAR, ejecuta el cambio con `--replace`:

```bash
oar autostart boot --replace
```

Primero guarda una copia de cada entrada, como `<name>.bak` en la carpeta de OAR
(`%APPDATA%\oar`): la del lanzador junto a él, el XML exportado de una tarea como
`<task>.task.xml.bak`, que `schtasks /create /xml` vuelve a aceptar, y la de una
entrada de Startup también allí, porque Windows abriría al iniciar sesión una
copia que quedara en la carpeta Startup. Una copia anterior nunca se sobrescribe:
la siguiente es `.bak-2`. Nada salvo `--replace` sustituye una entrada hecha a
mano.

Una tarea de arranque que OAR no puede leer, por ejemplo una que guarda la
contraseña de otra cuenta y responde *Access is denied* (Acceso denegado), nunca
se toma por inexistente. El estado dice
`unknown, the boot task could not be read (<reason>)`, y todos los cambios,
`--replace` incluido, se detienen con `Nothing changed: the boot task could not be
read (<reason>).`

<a id="windows-wait"></a>

### Esperar a TEMP y a la unidad de datos <kbd>Nuevo en 0.9.14</kbd>

Ambos modos esperan antes de arrancar el relay: hasta 5 minutos en total a la
carpeta `%TEMP%` y a la unidad de la carpeta de datos, por ejemplo un disco RAM o
una unidad que monta más tarde un script de inicio. Antes de 0.9.14, el lanzador
de encendido esperaba 2 minutos solo a `%TEMP%`, y la entrada de inicio de sesión
no esperaba nada. No se espera a una carpeta de datos en un recurso compartido de
red. Un `TEMP` o `TMP` fijado con comillas (`"D:\My Temp"`), o uno que nombra una
carpeta que no existe, se corrige para el relay: se quitan las comillas, o usa tu
propia carpeta temporal.

Cuando se agota la espera, una línea nombra lo que sigue faltando y el relay
arranca de todos modos:

```text
[<date> <time>] Still missing after 300 s: data drive "R:\"; starting the relay anyway.
```

La línea va a `oar-web-relay-launcher.log` junto al lanzador de encendido, o a
`oar-web-relay.log` en la carpeta de OAR (`%APPDATA%\oar`) para la entrada de
inicio de sesión. Un relay cuya carpeta de datos sigue sin poder crearse se
detiene entonces con una línea que nombra la carpeta, y el código de salida 78,
en lugar de una traza de error.

<a id="windows-data"></a>

### Carpeta de datos de las entradas de Windows <kbd>Nuevo en 0.9.14</kbd>

Ambas entradas arrancan el relay con la configuración, la carpeta de datos y la
carpeta de registros que usa `oar start`: `%APPDATA%\oar\config.json`,
`%APPDATA%\oar\data` y `%APPDATA%\oar\logs` en una instalación global. Antes de
0.9.14 solo fijaban el archivo de configuración, así que un relay arrancado por
ellas guardaba su base de datos, sus archivos subidos y sus registros en
`server\data`, `server\uploads` y `server\logs` dentro del paquete instalado:
conversaciones distintas de las de `oar start`, y perdidas con la siguiente
actualización. Actualiza desde esas versiones como indica la
[nota de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14).

El relay pone al día por sí solo una entrada o un lanzador generado por OAR (a
partir de 0.9.0, también el `copilot-remote-web-relay.cmd` de antes del cambio de
marca) en su primer arranque tras la actualización, sin confirmación de
administrador. Una entrada que editaste, una que apunta a otro archivo de
configuración y una de un relay arrancado con carpetas de datos propias se dejan
como están. <kbd>Nuevo en 0.9.15</kbd> Cuentan como hechas a mano:
`oar autostart <mode> --replace` las sustituye, guardando una copia (consulta
[Entradas que OAR no creó](#windows-hand-made)). Reescribir un lanzador mientras
el relay que arrancó sigue en marcha es seguro. Los lanzadores cambian la consola
a UTF-8, así que una carpeta de usuario con caracteres no ASCII en su nombre
conserva sus rutas intactas.

<a id="macos"></a>

## macOS

El servicio aún no está disponible en macOS. `oar service` lo indica y nombra
`oar start`. Tras un reinicio, ejecuta `oar start` para volver a arrancar el
relay. El instalador lo arranca en segundo plano.

<a id="wsl"></a>

## WSL

El servicio de Linux necesita una sesión de usuario de systemd. Una distribución
de WSL solo la tiene cuando systemd está activado. Si no lo está,
`oar service install` se detiene con una indicación: fija `systemd=true` bajo
`[boot]` en `/etc/wsl.conf` y luego reinicia la distribución desde Windows con
`wsl --terminate <distro>`. Hasta entonces, usa `oar start`. Lo mismo vale para
un contenedor o cualquier Linux sin sesión de usuario de systemd.

<a id="updates"></a>

## Actualizaciones

[`oar update`](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#cli) pide al relay en marcha que se reinicie, y lo hace en cuanto su
queue está inactiva. Esto también vale con el servicio de Linux, así que no
corta los turns; <kbd>Nuevo en 0.9.20</kbd> allí el relay pasa después el reinicio a
systemd, de modo que todo el servicio ejecuta el código nuevo. Consulta
[Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#restart). El
servicio y las entradas de inicio automático arrancan el paquete instalado, así
que ejecutan la nueva versión tras ese reinicio. Actualizar el paquete nunca toca
la configuración ni los datos. <kbd>Nuevo en 0.9.14</kbd> La única excepción es la
actualización *a* 0.9.14 desde un relay con inicio automático de Windows, cuyos
datos estaban dentro del paquete: consulta la
[nota de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14).

<a id="by-platform"></a>

## Por plataforma

| | Linux | Windows | macOS | WSL |
|---|---|---|---|---|
| Instalación | `oar service install` u `oar autostart` | `oar autostart signin\|boot`, `oar setup`, **Settings** (cualquier modo); `oar service install` (inicio de sesión) | aún no disponible | `oar service install` con systemd activado |
| Qué se ejecuta | el servicio de usuario de systemd `oar` | el script de Startup, o la tarea programada `oar-relay` | nada | el servicio de Linux |
| Se ejecuta sin iniciar sesión | sí, con lingering | solo *At system startup* | no | el lingering se activa como en Linux |
| Permisos | los tuyos | ninguno para el inicio de sesión; una confirmación de administrador para el encendido | n/d | los tuyos |
| `oar stop` y `oar restart` | esperan a los turns en curso; `--now` no espera | esperan a los turns en curso | esperan a los turns en curso | como en Linux |
| Tras un reinicio sin el servicio | `oar start` | `oar start` | `oar start` | `oar start` |

<a id="troubleshooting"></a>

## Si no funciona

| Lo que ves | Qué hacer |
|---|---|
| `No systemd user session here, so there is no service to install.` | Un contenedor, o WSL sin systemd. Activa systemd (consulta [WSL](#wsl)), o ejecuta `oar start` |
| `The service is not supported on macOS yet.` | Usa `oar start` |
| `systemctl --user enable --now oar failed` | Lee `systemctl --user status oar` y `journalctl --user -u oar` |
| El servicio está en marcha, pero las sesiones dicen que no encuentran una herramienta o `node` | La unidad tiene el `PATH` del momento en que la instalaste. Corrige tu `PATH` y vuelve a ejecutar `oar service install` |
| `Could not enable lingering`, o `Lingering is off` en `oar service status` | Ejecuta `loginctl enable-linger "$USER"`. Hasta entonces, el relay se detiene cuando cierras la sesión |
| `Left as it is: …/oar.service (hand-made)` | <kbd>Nuevo en 0.9.20</kbd> La unidad no es la que OAR escribe para esta instalación. Déjala, o reemplázala con `oar service install --replace`, que guarda una copia. Consulta [Unidades que OAR no escribió](#linux-hand-made) |
| Un relay que sigue fallando se vuelve a arrancar una y otra vez | <kbd>Nuevo en 0.9.20</kbd> La unidad nunca se rinde, con esperas de hasta 5 minutos. `systemctl --user status oar` muestra el estado, y `journalctl --user -u oar` el motivo |
| `Port 3333 is in use by another program` | Otro programa, o un relay con otro token, ocupa el puerto. Detenlo, o elige otro con `oar setup --port <port>`, y luego `oar restart` |
| El relay desaparece tras un reinicio en un servidor Linux | El lingering está desactivado. Ejecuta `oar service status` y luego `loginctl enable-linger "$USER"` |
| `The relay starts at boot through a scheduled task` (Windows) | `oar service` no cambia el modo de encendido. Usa `oar autostart signin` u `oar autostart off`, o **⚙️ Settings → General → Autostart (Windows)** |
| `Nothing changed: OAR does not delete or overwrite an autostart entry it did not make.` (Windows) | Una entrada hecha a mano lo impide; las líneas siguientes la nombran. Quítala tú, o ejecuta el mismo cambio con `--replace`. Consulta [Entradas que OAR no creó](#windows-hand-made) |
| `Nothing changed: the administrator prompt was declined.` (Windows) | Vuelve a ejecutar el comando y confirma la petición en el escritorio del propio PC |
| `Nothing changed: the boot task could not be read (…)` (Windows) | A menudo *Access is denied*: la tarea guarda la contraseña de otra cuenta. Examínala en el Programador de tareas como administrador, y elimínala o cámbiala tú |
| `no answer at the administrator prompt within 2 minutes` (Windows) | Nadie confirmó la petición a tiempo. Una petición confirmada más tarde aún puede ejecutar el cambio: compruébalo con `oar autostart status` |
| `Still missing after 300 s: …` en `oar-web-relay-launcher.log` u `oar-web-relay.log` (Windows) | La unidad o la carpeta `%TEMP%` que nombra no estaba disponible en los 5 minutos posteriores al arranque. Revisa el script o el programa que la monta. Consulta [Esperar a TEMP y a la unidad de datos](#windows-wait) |
| El relay sale con el código 78 y el servicio no lo reinicia | No pudo funcionar sobre sus datos: otro relay tiene el bloqueo, dos bases de datos tienen ambas trabajo más reciente, o no se puede crear la carpeta de datos. La línea anterior a la salida dice cuál es el caso y qué hacer; consulta [Solución de problemas](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#starting) |
| Tras la actualización, las conversaciones que mostraba un relay con inicio automático de Windows han desaparecido | Antes de 0.9.14, ese relay las guardaba dentro del paquete. Consulta la [nota de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-14) |

Hay más problemas de arranque en
[Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#troubleshooting). Para
instalar OAR desde cero, consulta [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/getting-started/autostart/">oar.sh/es/docs/getting-started/autostart/</a>. Los cambios hechos aquí se sobrescriben.</sub>
