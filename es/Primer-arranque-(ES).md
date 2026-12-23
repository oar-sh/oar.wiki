<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/First-run) · [Deutsch](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%88%9D%E5%9B%9E%E8%B5%B7%E5%8B%95-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E8%BF%90%E8%A1%8C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%A6%96%E6%AC%A1%E5%9F%B7%E8%A1%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Una vez instalado el comando `oar` (consulta
[Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29)), tres cosas te separan de una
conversación: el relay necesita una configuración (un puerto y quién puede
llegar a él) y un [token del relay](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#token), tiene que estar en marcha, y tu navegador tiene que iniciar sesión con
el token. Esta página las recorre en ese orden.

<a id="setup"></a>

## Configuración

`oar setup` escribe el archivo de configuración, [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29), en la carpeta de estado de OAR
(`~/.oar` en macOS y Linux, `%APPDATA%\oar` en Windows; la [variable de
entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29) `OAR_STATE_ROOT` la traslada). Fija tres cosas, y en Windows también el inicio automático:

| Ajuste | Significado | Valor predeterminado en una configuración nueva |
|---|---|---|
| Token del relay | El secreto con el que inicias sesión en un navegador. <kbd>Nuevo en 0.9.27</kbd> No forma parte de la configuración: el relay guarda solo su hash. | Uno aleatorio, generado para ti y mostrado una sola vez. |
| Acceso | *This machine only* (Solo esta máquina), o *LAN* (otros dispositivos de tu red). | Solo esta máquina. |
| Puerto | El puerto en el que escucha el relay. | 3333, o el primer puerto libre a partir de 3333. |
| Inicio automático (Windows) | <kbd>Nuevo en 0.9.15</kbd> Si el relay arranca solo: al iniciar sesión, al encender antes de que nadie inicie sesión, o nunca. No forma parte de la configuración. | El modo vigente; desactivado en una instalación nueva. |

El instalador de macOS y Linux ya ha ejecutado `oar setup --defaults
--start` por ti, así que hay un relay en marcha con esos valores predeterminados
y el instalador imprimió su dirección. El instalador de Windows termina
ejecutando `oar setup`, que hace las preguntas de abajo pero no arranca el relay:
ejecuta `oar start` a continuación. Tras un `npm install -g` manual, ejecuta tú
`oar setup` y luego `oar start`.

En una terminal, `oar setup` hace tres preguntas y muestra cada vez el valor
actual, así que Enter lo conserva. <kbd>Nuevo en 0.9.15</kbd> En Windows hace una cuarta,
cómo arranca el relay ([Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows)):

```text
New relay token? The current one stops working.
Access: 1 = this machine only, 2 = LAN (other devices on your network) [1]:
Port [3333]:
Autostart: 1 = at sign-in, 2 = at boot, before anyone signs in (one administrator prompt), 3 = off [3]:
```

*At boot* (Al encender) pide una confirmación de administrador en el PC; si la
rechazas, no cambia nada, y setup escribe igualmente la configuración.

<kbd>Nuevo en 0.9.27</kbd> La pregunta del token solo aparece cuando ya existe un token. Un
sí te pide que escribas `NEW`. Un token nuevo se muestra una sola vez, al final,
en la dirección de inicio de sesión y en una línea propia:

```text
[oar] Relay token (shown once, keep it in your password manager): oaro1_…
```

Guárdalo en tu gestor de contraseñas: después ningún archivo lo contiene. Setup
ejecutado sin terminal (por un servicio o un script) no imprime ningún token;
en ese caso ejecuta `oar setup --new-token` en una terminal del host del relay
para obtener uno que puedas ver.

El puerto que elijas debe estar libre. Setup no acepta un puerto que ocupe otro
programa, ni en WSL uno que ocupe Windows: con `--port` se detiene, y en la
pregunta vuelve a preguntar. El relay de esta misma instalación puede conservar
su propio puerto.

Setup también acepta opciones. Si das cualquiera de `--port`, `--lan`, `--local`,
`--new-token` o `--autostart`, setup no pregunta nada; lo que no hayas indicado
conserva su valor actual.

| Opción | Qué hace |
|---|---|
| `--port <port>` | Usa este puerto (un número de 1 a 65535). |
| `--lan` | Hace que el relay sea accesible desde otros dispositivos de tu red. |
| `--local` | Limita el relay a esta máquina. No se puede combinar con `--lan`. |
| `--new-token` | Sustituye el token del relay. <kbd>Nuevo en 0.9.27</kbd> Necesita una terminal y te pide que escribas `NEW`; el token antiguo deja de funcionar, los navegadores con sesión iniciada la conservan y los agentes siguen funcionando. |
| `--autostart signin\|boot\|off` | <kbd>Nuevo en 0.9.15</kbd> Cambia cómo arranca el relay por sí solo, como hace [`oar autostart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#autostart). Solo instalaciones globales. |
| `--defaults` | No pregunta nada. Una configuración existente se conserva tal cual; una nueva recibe solo esta máquina y el primer puerto libre a partir de 3333. |
| `--start` | Además arranca el relay, y en Linux con una sesión de usuario de systemd instala el servicio que lo arranca en cada inicio de sesión. El instalador lo usa. |
| `--migrate-from <dir>` | Para un checkout de git anterior de OAR, de antes del cambio de nombre: copia el estado del relay del checkout de `<dir>` en la carpeta de estado de OAR. El checkout nunca se modifica. Se rechaza mientras siga ejecutándose un relay desde él. Se ejecuta cada vez que nombras una carpeta: una que ya se trasladó solo lo indica, y una sin nada que trasladar es un error. Consulta [Trasladar una instalación antigua](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#migrate). |

Cuando hay un relay en marcha y cambias el token, el puerto o el acceso, setup lo
reinicia para que el cambio surta efecto. En una terminal pregunta antes:
*The relay is running. Restart it now to apply the change?* (El relay está en
marcha. ¿Reiniciarlo ahora para aplicar el cambio?). Con `--defaults`, o sin
terminal, reinicia de inmediato. Si respondes que no, el relay en marcha conserva
sus ajustes anteriores hasta `oar restart`.

Al final, setup imprime la dirección del relay, y un código QR cuando un teléfono
puede llegar a él (consulta [Desde un teléfono](#phone)).

<a id="start"></a>

## Arrancar y detener

Ejecuta `oar` sin argumentos en una terminal para obtener un [menú](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#menu): una cabecera con el
estado del relay (en marcha o detenido, versión, dirección, puerto, acceso,
servicio) y una entrada por cada comando. Usa las flechas o un dígito y Enter;
`q` sale. Fuera de una terminal, `oar` imprime en su lugar el estado y el uso.

Los comandos que necesitas primero:

| Comando | Qué hace |
|---|---|
| [`oar start`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#start) | Arranca el relay en segundo plano e imprime su dirección. Un relay que ya está en marcha se deja como está. |
| [`oar status`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#status) | Dice si el relay está en marcha, en qué puerto y con qué acceso. Su código de salida es 0 cuando el relay está en marcha y 3 cuando no. |
| [`oar url`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#url) | Vuelve a imprimir la dirección, sin el token, y un código QR donde un teléfono puede usarlo. `oar url --sign-in` imprime un enlace de inicio de sesión de un solo uso. |
| [`oar stop`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#stop) | Detiene el relay. Espera hasta que no haya ningún turn en curso. |
| [`oar restart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#restart) | Lo reinicia, esperando también a los turns en curso. |

`oar start` imprime líneas como estas:

```text
[oar] Relay URL: http://localhost:3333/
[oar] Sign in with your relay token (keep it in your password manager). Lost it? oar setup --new-token
```

<kbd>Nuevo en 0.9.27</kbd> La dirección no lleva token: el relay guarda solo su hash. Solo
`oar setup` pone en la dirección un token que acaba de crear, una vez, y esa
dirección es una contraseña. Con el acceso limitado a esta máquina, una línea lo
indica y nombra las dos formas de llegar desde un teléfono: el acceso LAN o un
túnel.

<a id="open"></a>

## Abrir el relay

Abre la dirección impresa en un navegador de la máquina que ejecuta el relay. El
relay muestra un cuadro de inicio de sesión que dice **Enter your access token
to connect** (Introduce tu token de acceso para conectarte). Pega el token del
relay y pulsa **Connect** (Conectar); uno incorrecto muestra *Invalid token*
(Token no válido). Una dirección con `?token=`, como la imprime `oar setup` con
un token nuevo, inicia tu sesión sin el cuadro, y la barra de direcciones deja
de mostrar el token.

<kbd>Nuevo en 0.9.27</kbd> Iniciar sesión le da al navegador una sesión propia, guardada en
una cookie HttpOnly, no el token. Dura 30 días desde su último uso, y
**Settings → Security** (Ajustes → Seguridad) lista todos los navegadores con
sesión iniciada. Consulta [Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions).

<a id="phone"></a>

### Desde un teléfono

Para un teléfono u otro ordenador de la misma red, activa el acceso LAN:

```bash
oar setup --lan
```

Si el relay está en marcha, setup lo reinicia (en una terminal pregunta antes).
Imprime una dirección con la dirección de red de tu máquina en lugar de
`localhost`, junto con un código QR. Escanéalo con el
teléfono. `oar url` imprime la misma dirección y el mismo código más tarde. El
código QR solo aparece cuando el relay tiene acceso LAN y la máquina tiene una
dirección de red; con el acceso LAN activado y sin dirección de red, el comando lo
indica. En WSL con su red predeterminada, la dirección es interna de WSL y los
demás dispositivos no pueden llegar a ella, así que setup no imprime ningún
código: usa un túnel, o cambia WSL a la red en modo espejo
(`networkingMode=mirrored` en `.wslconfig`).

La dirección es `http` sin cifrar. Más allá de tu propia red, usa uno de los
túneles de OAR, que añaden HTTPS (consulta [Desde fuera de tu red](#outside)).

<kbd>Nuevo en 0.9.27</kbd> Para iniciar sesión en el teléfono sin escribir el token, abre
**Settings → Security → Sign in another device** (Ajustes → Seguridad →
Iniciar sesión en otro dispositivo) en un navegador con la sesión iniciada,
pulsa **Make a sign-in link** (Crear un enlace de inicio de sesión), luego
**Show QR code** (Mostrar el código QR), y escanéalo con el teléfono. En una
terminal del host del relay, `oar url --sign-in` imprime un enlace y un código
QR así. Cualquiera de los dos enlaces funciona una vez, durante 10 minutos.
Consulta [Iniciar sesión en otro dispositivo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device).

<a id="lost-token"></a>

### Si pierdes el token

<kbd>Nuevo en 0.9.27</kbd> Ningún archivo contiene el token, así que nada puede volver a
imprimirlo. Desde un navegador que aún tenga la sesión iniciada, usa
**Settings → Security**: **Sign in another device** para un dispositivo más, o
**Generate new relay token** (Generar un nuevo token del relay). Sin ningún
navegador con la sesión iniciada, ejecuta `oar setup --new-token` en una
terminal del host del relay: escribe `NEW`, y muestra un token nuevo una sola
vez y reinicia el relay. Los navegadores que aún tengan la sesión iniciada la
conservan.

<a id="first-look"></a>

## El primer vistazo

La primera pantalla es la vista de conversación vacía. Lo que dice depende del
relay:

- **Set up a provider** (Configurar un proveedor), cuando ningún proveedor está
  listo. Ofrece **Open Settings** (Abrir Ajustes) y **+ New chat** (Nuevo chat).
  Todos los proveedores se activan en **Settings → Providers** (Ajustes →
  Proveedores). <kbd>Nuevo en 0.9.30</kbd> Un relay nuevo arranca con GitHub Copilot
  activado solo cuando la Copilot CLI está instalada y se ha ejecutado una
  vez en su primer arranque;
  Copilot necesita esa CLI con la sesión iniciada en el host del relay, y
  <kbd>Nuevo en 0.9.28</kbd> **Settings → Providers → Copilot** puede instalarla.
  [Los proveedores de un vistazo](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29) explica lo que
  necesita cada uno.
- **Start your first chat** (Inicia tu primer chat), cuando hay un proveedor
  listo. **+ New chat** es el botón principal.

**⚙️ Settings** está en el menú `︙` de la parte superior de una conversación, y la
pantalla vacía también tiene un botón para ello. En una pantalla estrecha, el
botón **☰** muestra la lista de conversaciones.

**+ New Chat** en la barra lateral abre el cuadro de diálogo en el que eliges el
proveedor, el modelo y la carpeta de trabajo.
[Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29) lo describe
campo por campo.

<a id="service"></a>

## Mantenerlo en marcha

`oar start` ejecuta el relay hasta que lo detienes o la máquina se reinicia. Para
arrancarlo en cada inicio de sesión, [`oar service install`](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29) lo configura en Linux con una sesión de
usuario de systemd y en Windows; el menú tiene una entrada para ello.
<kbd>Nuevo en 0.9.15</kbd> En Windows, `oar autostart boot` lo arranca en cambio al encender,
antes de que nadie inicie sesión. Aún no está disponible
en macOS: allí, arranca el relay con `oar start`.

<a id="outside"></a>

## Desde fuera de tu red

OAR tiene soporte integrado de túneles para llegar al relay desde fuera de tu red
por HTTPS: un [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29)
o un [túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29). Lee antes
[Qué expone OAR](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29).

<a id="troubleshooting"></a>

## Si no arranca

| Lo que ves | Qué hacer |
|---|---|
| `Port 3333 is in use by another program (or by a relay with another token).` de `oar start` | Otro programa usa el puerto, o sigue en marcha un relay con un token anterior. El mensaje sugiere `oar setup --port <port>`. |
| `Port 3333 is held by another program, or by a relay with another token.` de `oar status`, `oar stop` u `oar restart` | La misma causa. `oar stop` y `oar restart` añaden una segunda línea cuando parece que hay en marcha un relay de esta instalación, con su id de proceso: reinícialo desde su interfaz web, con **🌄 Restart web relay** (Reiniciar el relay web) en el menú `︙`, o termina ese proceso, y luego ejecuta `oar start`. `oar status` no da esa pista. |
| `Port 3333 is in use by another program.` de `oar setup` | La misma causa. Setup pide otro puerto, o con `--port` te dice que elijas uno. |
| `The relay did not come up — see …/server-err.log` | El relay arrancó y terminó. El mensaje nombra el archivo de registro en la carpeta `logs` de OAR; lee las últimas líneas. `oar doctor` muestra la instalación, la carpeta de estado y la configuración en uso. |
| Un servidor que arrancaste a mano termina de inmediato con *Relay already running* (El relay ya está en marcha) o *Relay appears to be owned by another live process* (El relay parece pertenecer a otro proceso activo) | Solo puede ejecutarse un relay por carpeta de datos. El mensaje aparece en esa terminal, o en el `server-err.log` cuando lo arrancó `oar`, y nombra el id de proceso del relay que tiene el bloqueo y el archivo de bloqueo. <kbd>Nuevo en 0.9.14</kbd> Termina con lo que hay que hacer (`oar stop, or end process <pid>`), y el relay sale con el código 78. Detén ese relay con `oar stop` y vuelve a arrancar. Consulta [Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock). |
| WSL: el navegador de Windows muestra otra página, o rechaza el token | Con la red predeterminada de WSL, un puerto puede estar libre en la distribución mientras un programa de Windows escucha en él, y `localhost:<port>` en un navegador de Windows llega entonces a ese programa. `oar setup` elige un puerto libre en ambos lados, y `oar status`, `oar start` y `oar doctor` avisan cuando Windows ocupa el puerto. Elige otro con `oar setup --port <port>`. |
| *Invalid token* en el cuadro de inicio de sesión | Usa el token de tu gestor de contraseñas. Tras un token nuevo, los tokens antiguos y las direcciones `?token=` antiguas dejan de funcionar. ¿Lo perdiste? Consulta [Si pierdes el token](#lost-token). |
| `The relay runs with its earlier settings; restart it to apply the new ones.` | Cambiaste el token, el puerto o el acceso mientras el relay estaba en marcha. `oar restart` los aplica. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/getting-started/first-run/">oar.sh/es/docs/getting-started/first-run/</a>. Los cambios hechos aquí se sobrescriben.</sub>
