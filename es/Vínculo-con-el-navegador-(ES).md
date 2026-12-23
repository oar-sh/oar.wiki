<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Browser-link) · [Deutsch](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%8F%E8%A7%88%E5%99%A8%E5%85%B3%E8%81%94-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%80%8F%E8%A6%BD%E5%99%A8%E9%80%A3%E7%B5%90-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

El vínculo con el navegador permite a los agentes ver las páginas en las que
trabajas en tu propio Chrome. La extensión de navegador de OAR vincula un
perfil de Chrome con el relay de la misma máquina, compartes en ella pestañas
sueltas, y un agente las inspecciona con la acción `browser` de
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#browser). Solo ve las
pestañas que compartes, en el modo que das a cada una, y solo después de que
lo permitas en una tarjeta.

La extensión es un programa aparte: instálala en Chrome en la máquina donde
corre el relay. Esta página trata la parte del relay: vincular un navegador,
el ajuste y la tarjeta, lo que pueden hacer los agentes y lo que pasa a los
relays emparejados.

Usos típicos:

- **Un fallo de maquetación.** «Mira la página de pago que compartí y dime por
  qué el botón se parte en una ventana estrecha.»
- **Una petición que falla.** «Revisa la consola y la red de la pestaña
  compartida mientras envío el formulario.»

<a id="linking"></a>

## Vincular un navegador

1. Abre **⚙️ Settings → Browser link** (Ajustes → Vínculo con el navegador) y
   toca **Make a pairing code** (Crear un código de emparejamiento). El código
   (`oarbc1_…`) vale una vez, durante 10 minutos; uno nuevo sustituye al
   anterior.
2. En la extensión, introduce la URL del relay que la pestaña muestra bajo
   **Relay URL for the extension** (URL del relay para la extensión)
   (`http://127.0.0.1:<port>`, por ejemplo `http://127.0.0.1:3333`) y el
   código.
3. La extensión cambia el código por una clave propia (`oarb1_…`) y se
   conecta. **Linked browsers** (Navegadores vinculados) la lista: su
   etiqueta, *Connected* o *Not connected* (conectado o no conectado), cuándo
   se vinculó y cuándo se vio por última vez, su id de extensión y las
   pestañas que comparte. **Revoke** (Revocar) quita el vínculo y cierra su
   conexión.

<kbd>Nuevo en 0.9.44</kbd> La lista también marca sus entradas:

- **Una entrada reemplazada**: una entrada que no está conectada, con un
  emparejamiento posterior del mismo nombre de navegador, muestra *replaced*
  (reemplazado) con la hora de ese emparejamiento, hasta que se revoca o
  vuelve a conectarse.
- **El mismo nombre dos veces**: dos navegadores conectados con el mismo
  nombre (el predeterminado de la extensión es «Chrome») funcionan los dos, y
  ninguno se marca.
- **La indicación**: cada entrada que no está reemplazada dice *Share from
  the copy with this ID. Another copy of the extension cannot reach agents.*

El manifiesto de la extensión tiene una clave fija, así que su id es el mismo
en cualquier carpeta. Una copia con otro id, una cargada antes de que se
añadiera la clave o una con el manifiesto editado, es otro navegador para
este relay, y lo que comparte nunca le llega. Todo esto se lee de la lista;
no se guarda nada más.

El vínculo y la conexión funcionan solo por loopback: la extensión debe
correr en la máquina del relay. El relay rechaza ambos cuando una petición
llegó a través de un túnel o un proxy, incluso uno de la misma máquina.
Vincular de nuevo la misma extensión sustituye su vínculo y su clave.

<a id="allow"></a>

## El ajuste y la tarjeta

Dos cosas deben decir que sí antes de que un agente llegue a un navegador:

- **Agents may use linked browsers** (Los agentes pueden usar los navegadores
  vinculados), un ajuste del relay en **Settings → Browser link**,
  desactivado por defecto. Desactivado, toda llamada responde
  `REMOTE_RELAY_BROWSER_DISABLED`, y <kbd>Nuevo en 0.9.41</kbd> ningún agente recibe los
  [eventos de pestañas](#events).
- **La tarjeta.** La primera llamada `browser` de una conversación muestra una
  tarjeta con la op y la pestaña. **Allow once** (Permitir una vez) vale solo
  para esa llamada. Tras **Allow for this session** (Permitir en esta sesión),
  las llamadas siguientes de esa conversación no preguntan nada, sea cual sea
  la op y la pestaña, ops de debug incluidas. **No** da
  `REMOTE_RELAY_BROWSER_DECLINED`. Se muestra en todos los
  [modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29): *plan*, *ask*, *agent* y
  *autopilot*. Las llamadas que llegan mientras la tarjeta está abierta la
  esperan: **Allow for this session** las deja pasar, **No** las rechaza, y
  tras **Allow once** cada una pregunta en una tarjeta propia. Una op que
  necesita el modo debug dice en la tarjeta que puede ejecutar código en la
  página y cambiarla.

`relay_tool` llega a un navegador vinculado con el ajuste activado, aunque no
haya ningún relay emparejado y las sesiones de agente estén desactivadas.
<kbd>Nuevo en 0.9.44</kbd> Cada sesión tiene `relay_tool`, con cada proveedor
excepto Claude Cloud (su sandbox no lo tiene, como antes).
`list_relays` muestra entonces el relay con
`browser: { linked, connected, tabs }`, solo cifras; `relay_info` muestra lo
mismo.

<a id="modes"></a>

## Pestañas y modos

La extensión decide qué se comparte: una pestaña está compartida cuando la
compartes allí, en uno de dos modos, y lo sigue hasta que dejas de
compartirla, la pausas o caduca. El relay guarda las pestañas compartidas del
último informe de la extensión: `tabId`, `url`, `title`, `site`, `mode`,
`paused` y `expiresAt`.

| Op | Modo que necesita la pestaña | Para qué sirve |
|---|---|---|
| `status` | ninguno | la extensión y su vínculo |
| `tabs` | ninguno | las pestañas compartidas; responde el propio relay |
| `open` | ninguno | pedirte que compartas una pestaña (te espera hasta 2 minutos) |
| `dom` | look | los elementos de la página |
| `styles` | look | estilos calculados |
| `layout` | look | tamaños y posiciones |
| `scroll` | look | desplazar la página o un elemento |
| `screenshot` | look | una imagen de la pestaña |
| `console` | look | los mensajes de consola de la página |
| `network` | look | las peticiones de la página |
| `eval` | debug | ejecutar JavaScript en la página |
| `cdp` | debug | un comando de Chrome DevTools Protocol |
| `emulate` | debug | emular un dispositivo, un viewport o una característica de medios |
| `navigate` | debug | cargar otra dirección en la pestaña |
| `reload` | debug | recargar la pestaña |

Una pestaña compartida en modo debug acepta también las ops de look. Una op de
debug en una pestaña que la extensión informó por última vez en modo look la
rechaza el propio relay con el código de la extensión `DEBUG_MODE_REQUIRED`, y
no se envía nada al navegador. La tarjeta va primero: el relay comprueba el
modo después de tu permiso, así que cuenta una pestaña que cambias a debug
mientras la tarjeta está abierta. Lo que acepta cada op está en la propia
documentación de la extensión.

La llamada exacta, sus tiempos de espera y sus códigos de error están en la
[referencia](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#browser).

<a id="screenshots"></a>

## Capturas de pantalla

Un `screenshot` se escribe en un archivo del relay cuyo agente lo pidió, y la
respuesta trae `image: { path, width, height, mime, bytes }` en lugar de la
imagen. El agente la muestra con una imagen Markdown de esa ruta. Los
archivos están en `<data folder>/browser-screenshots/<conversation>/`,
legibles solo por el usuario del relay (PNG, JPEG o WebP, comprobados por sus
primeros bytes). Se depuran tras cada archivo nuevo y al arrancar el relay:
los archivos de más de 14 días y luego los más antiguos primero, mientras
todos juntos pasen de 1 GB.

<a id="paired"></a>

## Entre relays

Un agente del relay A puede usar un navegador vinculado al relay B:

- **En el relay B**, donde está el navegador: su propietario marca **may use
  my linked browsers** (puede usar mis navegadores vinculados) en la fila del
  relay A en [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#agents-may)
  (Ajustes → Relays), desactivado por defecto y presente también en una fila
  de solo entrante, y tiene activado **Agents may use linked browsers**.
- **En el relay A**, donde corre el agente: el relay B está
  [desbloqueado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#unlock) en la
  conversación y tiene el permiso **Full** (Acceso total). La tarjeta aparece
  en A, para ti, como para los navegadores propios de este relay.

El relay B acepta una llamada así solo desde un emparejamiento vigente, con
**Accept prompts from other relays' agents** (Aceptar prompts de agentes de
otros relays) activado, su ajuste activado y A permitido, y no muestra tarjeta
propia. Una captura vuelve como datos y se escribe en A. Sin **may use my
linked browsers** para A la respuesta es `REMOTE_RELAY_FORBIDDEN`; un relay
con un OAR más antiguo responde `REMOTE_RELAY_UNSUPPORTED`.

<a id="events"></a>

## Eventos de pestañas

Un agente que [vigila](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) con los
eventos `browser_tab_shared` y `browser_tab_unshared` se despierta cuando
compartes una pestaña o dejas de compartirla. Los eventos llegan solo si se
nombran, y no necesitan sesiones. Una pestaña que deja de estar compartida dice
por qué: `closed`, `paused`, `expired` o `disconnected`, un navegador que se
ausenta más de 30 segundos.

<kbd>Nuevo en 0.9.41</kbd> Siguen a **Agents may use linked browsers**, como una llamada
`browser`, porque la dirección y el título de una pestaña pueden decir tanto
como la propia página. No necesitan tarjeta propia: una suscripción que solo
los nombra a ellos no vigila ninguna sesión.

- **Ajuste desactivado:** una suscripción que nombra cualquiera de los dos se
  rechaza con 403 `REMOTE_RELAY_BROWSER_DISABLED`, antes de cualquier tarjeta,
  y no se guarda nada. Vale también cuando se nombran otros eventos junto a
  ellos.
- **Ajuste desactivado más tarde:** desactivarlo detiene los nuevos eventos de
  pestañas y descarta los que este relay aún guarda: los que esperan en la
  agrupación de 30 segundos, en un resumen o en las horas de silencio, o la
  próxima consulta de un relay emparejado. Volver a activarlo antes de que
  hubieran salido no recupera ninguno. La suscripción se mantiene. Cada evento
  se comprueba cuando ocurre y otra vez cuando saldría.
- **Ya en camino:** un evento de pestaña ya escrito en un mensaje de eventos
  que espera en la cola del agente aún puede llegar al agente tras el cambio.
- **Ajuste activado de nuevo:** llegan los eventos posteriores; los del tiempo
  en que estaba desactivado, no.
- **En un relay emparejado:** el ajuste propio de ese relay debe estar
  activado, y debe permitir a este relay usar sus navegadores vinculados. Sin
  el ajuste, la respuesta es `REMOTE_RELAY_BROWSER_DISABLED`; sin el permiso,
  `REMOTE_RELAY_FORBIDDEN`. Ambos se comprueban de nuevo en cada evento y antes
  de cada consulta. La comprobación solo cubre los eventos que aún están en el
  relay del navegador: un evento que el relay que vigila ya ha recogido aún
  puede entregarse allí, con su propia agrupación, resumen u horas de
  silencio. El ajuste del relay que vigila se refiere a sus propios navegadores
  y aquí no cambia nada.

Antes de 0.9.41 los eventos de pestañas llegaban a una suscripción dijera lo
que dijera el ajuste.

<a id="log"></a>

## Lo que el relay guarda y registra

Cada llamada deja una línea en el registro del relay que tiene el navegador, y
una llamada rechazada antes de llegar allí (el ajuste, la tarjeta, el límite
de frecuencia, un relay bloqueado), una en el registro del relay que la
rechazó:

```text
[browser-link] <op> tab=<id> link=<id> conv=<8 characters> from=<relay> → ok|<code> <ms>ms
```

Nunca contiene los argumentos de la op ni su resultado. De la clave de la
extensión, el relay guarda solo un hash; consulta
[Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-link).

<a id="limits"></a>

## Límites

| Límite | Valor |
|---|---|
| Un código de emparejamiento | una vez, durante 10 minutos |
| Códigos o pruebas erróneos | 10 en un minuto bloquean el vínculo y las conexiones nuevas el resto de ese minuto (429 `BROWSER_LINK_LOCKED` con `Retry-After`); este bloqueo no cuenta para el del token del relay |
| Llamadas `browser` | cuentan para las 60 llamadas de `relay_tool` por minuto de una conversación |
| Un mensaje de la extensión | 48 MB; cabe una captura de unos 25 MB |
| Capturas | 14 días, 1 GB en total |

<details>
<summary>El protocolo, en breve</summary>

Para quien construye o revisa una extensión:

- **Emparejamiento:** `POST /api/browser-link/pair` con `{ code, extensionId,
  userAgent?, label? }` y el `Origin` propio de la extensión
  (`chrome-extension://<id>`, 32 letras de la a a la p) responde
  `{ key, linkId, relay: { id, name } }`. El relay guarda solo el SHA-256 de
  la clave.
- **El socket:** `GET /api/browser-link/socket` (un upgrade a WebSocket), solo
  desde el `Origin` de una extensión vinculada. En 5 s: el relay envía
  `challenge` con un nonce, la extensión responde `hello` con una prueba HMAC
  sobre él hecha con el hash de la clave, y el relay responde `welcome` con su
  propia prueba sobre el nonce de la extensión. La clave en sí nunca viaja tras
  el emparejamiento.
- **Frames tras `welcome`:** la extensión envía `state` (sus pestañas
  compartidas), `result`, `ping` (cada 20 s; el relay responde `pong`) y
  `bye`; el relay envía `call` y `cancel`. Un vínculo sin ningún frame en 60 s
  está muerto.
- **Códigos de cierre:** 4400 error de protocolo, 4401 no autorizado (una
  prueba errónea, o el vínculo se revocó), 4403 prohibido (otro origen), 4409
  sustituido (un socket vivo por vínculo: uno nuevo cierra el anterior), 4429
  bloqueado.
- **Entre relays:** el relay A envía la llamada a B con su clave
  (`POST /api/remote-browser/call`); B necesita `browserAccess` para A. Un
  relay que acepta estas llamadas dice `remoteRelays.browser: 1` en su
  identidad.

</details>

<a id="by-provider"></a>

## Por proveedor

Nada cambia: todo proveedor cuyos agentes tienen
[`relay_tool`](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29#by-provider) puede usar
`browser`.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/browser-link/">oar.sh/es/docs/agents-together/browser-link/</a>. Los cambios hechos aquí se sobrescriben.</sub>
