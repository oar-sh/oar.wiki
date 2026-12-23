<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un relay tiene un propietario y un token del relay (el cuadro de inicio de
sesión lo llama token de acceso). Quien lo tenga tiene el control total del
relay y, a través de sus agentes, de la cuenta de usuario con la que se ejecuta
el relay. <kbd>Nuevo en 0.9.27</kbd> Los navegadores, los agentes y los relays emparejados
ya no lo tienen: cada uno recibe una credencial propia con menos alcance,
descrita en [Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29). Esta página explica de dónde sale el
token, cómo lo presenta un navegador o un script, quién puede conectarse, qué es
accesible sin él y qué hacer si se filtra.

<a id="token"></a>

## El token

`oar setup` crea el token (43 letras, dígitos, `-` y `_` aleatorios, desde
0.9.27 tras el prefijo `oaro1_`). <kbd>Nuevo en 0.9.27</kbd> El relay guarda solo su hash
SHA-256, en `relay-secrets.json` en su carpeta de datos, legible solo para ti
fuera de Windows: no en `config.json`, en el entorno, en la línea de comandos ni
en los registros. Un token de una versión anterior sigue funcionando; el primer
arranque de 0.9.27 mueve allí un `authToken` que encuentre en `config.json` y lo
quita de la configuración. Consulta [Dónde se guardan los secretos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#secrets).

`oar setup` en una terminal muestra un token nuevo una sola vez, con una
dirección de inicio de sesión y un código QR: guárdalo en tu gestor de
contraseñas. Sin terminal (un servicio, un script, un agente) nada imprime un
token, porque esa salida acaba en registros que los agentes pueden leer.
[`oar url`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#url) imprime la dirección sin token;
`oar url --sign-in` imprime en su lugar un enlace de inicio de sesión de un solo
uso. Si no tienes token ni ningún navegador con la sesión aún iniciada, ejecuta
`oar setup --new-token` en una terminal del host del relay.

Un `--token <value>` en la línea de comandos del relay solo se lee en el primer
arranque, cuando aún no hay ningún token guardado. Después se ignora con una
advertencia, porque otros procesos del host pueden leer una línea de comandos.

<a id="present"></a>

### Formas de presentarlo

| Forma | La usa |
|---|---|
| El cuadro de inicio de sesión, **Enter your access token to connect** (Introduce tu token de acceso para conectarte), y luego **Connect** (Conectar) | Un navegador sin sesión iniciada. Un token incorrecto muestra *Invalid token* (Token no válido); un cuadro vacío muestra *Please enter a token* (Introduce un token). El cuadro es un formulario que tu gestor de contraseñas puede rellenar |
| La parte `?token=` de la dirección de la página | Un navegador, la primera vez. La página saca el token de la barra de direcciones y lo cambia por una [sesión del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions). <kbd>Nuevo en 0.9.11</kbd> Solo funciona en la dirección de la página: las direcciones de la API, de archivos y de recursos no aceptan `?token=` |
| Un enlace de inicio de sesión, `?signin=…` | <kbd>Nuevo en 0.9.27</kbd> Un navegador más, una vez, en 10 minutos, sin el token. Consulta [Iniciar sesión en otro dispositivo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device) |
| Una cabecera `Authorization: Bearer <token>` | Scripts y llamadas a la API. No crea ninguna sesión del navegador. En el host del relay, los scripts usan en su lugar un [token de agente](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) |

El token nunca se lee del cuerpo de una solicitud ni, desde 0.9.11, de la query
de una solicitud. Si una solicitud lleva a la vez una cabecera y la cookie, el
relay usa la cabecera. Un valor incorrecto no se pasa por alto: una cabecera
incorrecta se rechaza aunque la cookie sea correcta.

> [!WARNING]
> **Un token en la dirección**
>
> La primera solicitud de la página, `/?token=...`, lleva el token en su
> dirección. Así, el token puede acabar en el historial del navegador, en los
> registros de un proxy inverso o un túnel delante del relay y en cualquier sitio
> donde copies la dirección. La página lo quita de la barra de direcciones tras
> cargarse, y ninguna otra solicitud toma el token de la dirección. Siempre que
> puedas, usa el cuadro de inicio de sesión o un
> [enlace de inicio de sesión](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device).

> [!NOTE]
> **Scripts que usaban `?token=`**
>
> Hasta 0.9.10 el relay aceptaba `?token=` en cada solicitud. Un script que pide
> con él direcciones de la API, de archivos o de recursos recibe ahora `401`:
> envía `Authorization: Bearer <token>` en su lugar. Consulta
> [Notas de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-11).

<a id="cookie"></a>

### La cookie de inicio de sesión

<kbd>Nuevo en 0.9.27</kbd> La cookie, `copilot_auth`, contiene la sesión del navegador,
nunca el token. Es HttpOnly, así que los scripts de la página no pueden leerla,
`SameSite=Lax`, solo para su host (otros hosts del mismo dominio no la reciben)
y `Secure` cuando se llega al relay por HTTPS, también detrás de un proxy TLS en
el que el relay [confía](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#trustproxy). Una
sesión dura 30 días desde su último uso y 400 días como máximo. Junto con la
cookie, la página envía también la clave de comprobación de la sesión; la cookie sola
solo abre los adjuntos, las imágenes generadas y el contenido multimedia que un
navegador carga por sí mismo. Un archivo por ruta necesita la clave de
comprobación o un permiso de archivo, `k`, que la página añade a la dirección
del archivo durante 10 minutos como máximo. Consulta
[Sesiones del navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions).

Una escritura que llega con la cookie desde otro sitio, incluidas una página en
otro puerto del host del relay o un host hermano del mismo dominio, recibe `403
AUTH_CROSS_SITE`. Añade en
[`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#allowedorigins) los
orígenes adicionales bajo los que un proxy sirve el relay.

<a id="revoke"></a>

### Cerrar sesión y revocar un dispositivo

<kbd>Nuevo en 0.9.27</kbd> **Settings → Security** (Ajustes → Seguridad) lista todos los
navegadores con sesión iniciada, con **Sign out** (Cerrar sesión) para cada uno,
**Sign out all other browsers** (Cerrar sesión en todos los demás navegadores) y
**Sign out this browser** (Cerrar sesión en este navegador). Un navegador cuya
sesión se cierra ahí pierde al instante su conexión en vivo y sus
notificaciones push. Consulta [Settings → Security](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#settings).
Cerrar sesión no cambia el token.

<a id="rotate"></a>

### Rotar el token

<kbd>Nuevo en 0.9.27</kbd> Usa **Generate new relay token** (Generar un nuevo token del
relay) en **Settings → Security**, o en una terminal del host del relay:

```bash
oar setup --new-token
```

`oar setup --new-token` necesita una terminal, te pide que escribas `NEW`,
muestra el token nuevo una sola vez y reinicia el relay (consulta
[oar setup](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#setup)). En ambos casos:

- **El token antiguo deja de funcionar al instante.** Un script o un relay
  emparejado que todavía lo envíe recibe `401`.
- **Los navegadores con sesión iniciada la conservan**, y los agentes, sus
  tokens y los workers de sesión siguen funcionando.
- **Los relays emparejados** que inician sesión con una clave propia siguen
  funcionando. Un relay que todavía llama con el token de este relay (un OAR
  anterior a 0.9.27) necesita el enlace de emparejamiento nuevo; consulta
  [Generar un nuevo token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#rotate).
- **Los enlaces compartidos y los enlaces de vista previa** tienen sus propios
  tokens y no se ven afectados.

Para dejar fuera también a todos los navegadores, genera el token nuevo, inicia
sesión con él y luego usa **Sign out all other browsers**.

<a id="network"></a>

## Quién puede conectarse

`localhostOnly` en la configuración decide dónde escucha el relay:

| `localhostOnly` | Opción de configuración | El relay escucha en | Accesible desde |
|---|---|---|---|
| `true` (el valor predeterminado) | `oar setup --local`, o responder 1 | `127.0.0.1` | Solo esta máquina |
| cualquier otro valor | `oar setup --lan`, o responder 2 | `0.0.0.0` (todas las interfaces) | Cualquier dispositivo que llegue a la dirección y el puerto de la máquina |

Solo el booleano `true` y el texto `"true"` (en mayúsculas o minúsculas) cuentan
como local. `false`, `null`, `1`, `"yes"` y cualquier otro valor abren el relay
a la red; el valor predeterminado solo se aplica cuando falta la clave.
`oar setup` escribe la clave como `true` o `false`. Un cambio necesita
`oar restart`.

`oar setup`, `oar url` y `oar status` leen la clave de otra forma: para ellos
solo el booleano `false` cuenta como acceso LAN, y `oar doctor` muestra
`localhostOnly: no` solo con `false`. Con un valor como `null` o `"no"` el relay
escucha en todas las interfaces mientras esos comandos informan *this machine
only* (solo esta máquina). Limita la clave a `true` o `false`. Consulta
[config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29).

En una LAN, el token es la única barrera: el relay no comprueba de dónde viene
una solicitud. Con el acceso *this machine only*, un teléfono no puede
conectarse hasta que actives el acceso LAN o uses un [túnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29). `localhostOnly` no
afecta a los túneles gestionados, que se conectan hacia fuera desde la máquina.

Un relay que está detrás de un [proxy](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29) o un túnel en la misma máquina puede quedarse
en *this machine only*. Qué proxies le merecen confianza al relay para sus
cabeceras `X-Forwarded-*` lo fija `trustProxy` (predeterminado `loopback`); eso
decide si trata una conexión como HTTPS y marca la cookie como `Secure`.

<a id="table"></a>

## Qué necesita el token

Todo lo que lee o cambia tus conversaciones, archivos, ajustes o agentes
necesita el token o, desde 0.9.27, en su lugar una credencial que el relay haya
emitido: una sesión del navegador, un token de agente o la clave de un relay
emparejado. Abajo, «el token» se refiere a cualquiera de ellos. Estas son las
excepciones, y la lista completa.

| Ruta | ¿Necesita el token? | Qué da |
|---|---|---|
| `/` y `/index.html` | No | La app web y su cuadro de inicio de sesión |
| Los archivos de script, estilo e iconos de la app web, `/sw.js`, `/socket.io/socket.io.js` | No | La app en sí, que no contiene ninguno de tus datos |
| `/manifest.webmanifest` | No | El manifiesto de instalación. Lleva el [nombre de la app](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#name) que fijas en **Settings** (Ajustes) |
| `/shared/<link token>` | No | La página de una [conversación compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) |
| `/api/shared/<link token>` y sus rutas de presencia, archivos subidos e imágenes generadas | No, pero sí un token de enlace válido y no revocado | Acceso de solo lectura a esa conversación. Consulta [Compartir](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) |
| Enlaces de vista previa en el host de vistas previas | No, pero sí un token de vista previa válido | Solo la app de la vista previa; el host de vistas previas no sirve el relay. Consulta [Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) |
| `POST /api/telegram/<bot id>/webhook` | <kbd>Nuevo en 0.9.42</kbd> No, pero sí un bot en modo webhook y su cabecera secreta | Una actualización de Telegram para ese bot. Todo lo demás, incluido un bot en modo de sondeo, recibe el mismo 401 vacío. Consulta [Modo webhook](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#webhook) |
| `/api/...` (todas las demás rutas) | Sí | Conversaciones, ajustes, archivos, estado, vistas previas, [emparejamiento](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#pairing) |
| La conexión en vivo (Socket.IO) | Sí, y <kbd>Nuevo en 0.9.11</kbd> un navegador debe abrirla desde la propia dirección del relay | Las actualizaciones en vivo de la app. Consulta [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#allowedorigins) para un proxy que reescribe el host |
| La conexión de los workers con el relay | Sí | La usan los propios procesos de tus agentes en esta máquina |
| Archivos de tus unidades y del workspace, archivos subidos e imágenes generadas por su propia dirección | Sí | Un espectador de un enlace compartido no puede cargarlos así; las rutas compartidas de arriba sirven los que usa esa conversación. Consulta [Multimedia y archivos](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29) |

No hay ningún endpoint de salud o de versión sin autenticación: `/api/status`,
al que llama `oar status`, necesita el token.

Los enlaces compartidos y los enlaces de vista previa son públicos por diseño.
El token aleatorio del enlace es su única protección, así que ciérralos o
revócalos cuando termines. Los archivos que sirve el relay se envían con una
política de sandbox, así que un archivo HTML o SVG servido no puede ejecutar
scripts en el origen del relay.

La conexión de los workers solo responde a solicitudes de la propia máquina del
relay que no haya reenviado ningún proxy ni túnel; todo lo demás se rechaza con
`403` antes de comprobar el token. Los enlaces compartidos a través de un túnel
no se ven afectados. Consulta
[La protección de rutas del worker de sesión](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#path-guard).

<a id="protections"></a>

## Protecciones en el inicio de sesión

- Para el inicio de sesión y la conexión en vivo, el relay compara los tokens en
  tiempo constante.
- <kbd>Nuevo en 0.9.11</kbd> **Diez tokens incorrectos bloquean una dirección durante un
  minuto.** Diez tokens incorrectos desde una misma dirección de cliente en un
  minuto, en una cabecera, la cookie, el cuadro de inicio de sesión o el
  handshake de una conexión en vivo, hacen que el relay responda a esa dirección
  `429` con `Retry-After` hasta que pase el minuto, incluido el token correcto.
  El cuadro de inicio de sesión dice *Too many failed sign-in attempts. Try
  again in 42 seconds.* (Demasiados intentos de inicio de sesión fallidos.
  Vuelve a intentarlo en 42 segundos.). El mismo valor incorrecto repetido
  cuenta una vez, así que una pestaña con una cookie antigua no te bloquea.
  <kbd>Nuevo en 0.9.27</kbd> De varias cookies de inicio de sesión en una solicitud solo se
  leen las dos primeras, y cada una que no coincide con nada cuenta, así que
  muchos valores en una solicitud cuentan para los diez intentos igual que
  cualquier otro. El
  relay registra una línea que empieza por `[auth]` cuando rechaza una
  dirección.
- Las solicitudes de la propia máquina del relay que no haya reenviado ningún
  proxy ni túnel nunca se cuentan ni se bloquean, así que los workers del relay
  y las herramientas de los agentes siguen funcionando.
- La dirección del cliente es aquella en la que el relay [confía](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#trustproxy). Detrás de un proxy en
  otra máquina en el que el relay no confía, todos los clientes tienen la
  dirección del proxy, y los tokens incorrectos de un cliente los bloquean a
  todos.
- El bloqueo frena los intentos de adivinar; no sustituye a un buen token.
  Mantén el token largo y aleatorio: `oar setup` genera uno; no lo cambies por
  una palabra corta.
- El único límite de frecuencia en rutas que no necesitan token es el de los
  pings de presencia de las conversaciones compartidas: 24 cada 10 segundos por
  enlace compartido y dirección de cliente. <kbd>Nuevo en 0.9.11</kbd> La dirección del
  cliente sigue a `trustProxy`, como el bloqueo, así que un cliente no puede
  elegir la suya enviando `X-Forwarded-For`.
- <kbd>Nuevo en 0.9.27</kbd> Un enlace de inicio de sesión incorrecto o ya usado cuenta para
  el bloqueo como un token incorrecto, y lo mismo una clave incorrecta de un
  relay emparejado.
- El token no se escribe en el registro. <kbd>Nuevo en 0.9.27</kbd> Cada credencial del
  relay (`oaro1_`, `oara1_`, `oars1_`, `oarc1_`, `oarp1_`) se recorta de su
  registro por su forma, y el proxy de vistas previas nunca reenvía ninguna.

<a id="agents"></a>

## Los agentes y el token

<kbd>Nuevo en 0.9.27</kbd> Los agentes no reciben el token del relay. Cada sesión recibe un
token de agente propio, `OAR_AGENT_TOKEN`, que abre las rutas que necesitan los
agentes y ninguna de las tuyas: responder tarjetas de pregunta, los ajustes, los
emparejamientos y cosas así quedan en tus manos. Consulta
[Qué pueden hacer los agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens).

Un agente sigue ejecutándose con el usuario del relay, en la máquina del relay,
así que cualquier cosa que ese usuario pueda hacer en la máquina se le puede
pedir a un agente. Lo que eso deja abierto está en
[Límites de esta protección](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#not-closed).

El relay no comunica a los agentes la clave ni el token de un relay emparejado:
los agentes llegan a un relay emparejado a través de este relay, que los añade
([Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#addresses)).

<a id="http"></a>

## HTTP sin cifrar en una LAN

Con acceso LAN y una dirección `http://`, el token y la cookie cruzan la red sin
cifrar. Cualquiera que pueda observar ese tráfico puede leer el token. Úsalo en
una red de confianza o pon HTTPS delante. Con HTTP sin cifrar, la cookie no se
marca como `Secure`.

Instalar OAR como app y las notificaciones push necesitan HTTPS o `localhost`,
así que ninguna de las dos funciona con una dirección LAN sin cifrar: consulta
[Instalar como app](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29) y
[Notificaciones](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29).

<a id="leaked"></a>

## Si crees que el token se filtró

1. Genera un token nuevo: **Settings → Security → Generate new relay token**,
   o `oar setup --new-token` en una terminal del host del relay. El antiguo
   deja de funcionar al instante.
2. Inicia sesión con el token nuevo si hace falta y luego revisa **Browsers
   signed in** (Navegadores con sesión iniciada) y cierra la sesión de todos los
   navegadores que no reconozcas, o usa **Sign out all other browsers**.
3. En cada relay emparejado con este que todavía llame con el token (un OAR
   anterior a 0.9.27), pega el enlace de emparejamiento nuevo
   ([Relays remotos](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#troubleshooting)).
4. Comprueba dónde se guardó el token: scripts, historial de la shell, la
   dirección que pegaste en un chat y copias o copias de seguridad de
   `config.json` de antes de 0.9.27.
5. Detén o renueva los enlaces compartidos en **Settings → Sharing** (Ajustes →
   Compartir) ([Tus enlaces compartidos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#manage)) y cierra las vistas previas que no reconozcas. Esos
   tienen sus propios tokens.
6. Si alguien pudo usar el relay mientras estaba expuesto, revisa lo que
   hicieron sus agentes. Quien tiene el token puede iniciar agentes que ejecutan
   comandos como el usuario del relay.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/remote-access/access/">oar.sh/es/docs/remote-access/access/</a>. Los cambios hechos aquí se sobrescriben.</sub>
