<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%90%E3%83%BC%E3%82%B9%E3%83%97%E3%83%AD%E3%82%AD%E3%82%B7%E3%81%AE%E8%83%8C%E5%BE%8C%E3%81%A7%E3%83%AA%E3%83%AC%E3%83%BC%E3%82%92%E5%8B%95%E3%81%8B%E3%81%99-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%90%8E%E8%BF%90%E8%A1%8C%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9C%A8%E5%8F%8D%E5%90%91-proxy-%E5%BE%8C%E9%9D%A2%E5%9F%B7%E8%A1%8C%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un proxy inverso es un servidor web propio que recibe la conexión del navegador
y se la pasa al relay. Lo necesitas cuando quieres HTTPS para un relay en tu LAN
o en un servidor, cuando el relay debe vivir bajo una subruta de un sitio que ya
tienes (`https://example.com/oar/`), o cuando el edge de un túnel (por ejemplo,
Cloudflare) se sitúa entre el navegador y el relay. Un proxy en la propia
máquina del relay funciona sin ningún ajuste. Un proxy en otra máquina necesita
dos o tres, que se muestran [más abajo](#other-host). Cinco claves de
`config.json` informan al relay sobre el proxy, y cada una resuelve algo
concreto; se explican después.

<a id="requirements"></a>

## Qué debe hacer el proxy

La página del relay, su API y su conexión en vivo usan un único puerto (`3333`
salvo que hayas cambiado `port`). El proxy debe:

- **Dejar pasar los upgrades a WebSocket.** La app mantiene abierta una
  conexión Socket.IO con el relay, en la ruta `/socket.io/` (con un prefijo,
  `<prefix>/socket.io/`). Si los upgrades no pasan, la página carga pero nunca
  muestra actualizaciones en vivo.
- **No almacenar en búfer ni cortar por tiempo las conexiones de larga
  duración.** Ese socket permanece abierto mientras la página esté abierta, y
  los turns se transmiten por él a medida que ocurren. Usa tiempos de espera de
  lectura e inactividad largos, y no almacenes las respuestas en búfer.
- **Dejar pasar la cabecera `Host`**, o enviar `X-Forwarded-Host`. El relay
  construye a partir de ella la dirección de un [enlace compartido](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#reach) y
  <kbd>Nuevo en 0.9.11</kbd> acepta la conexión en vivo solo desde una página en esa
  dirección (consulta [`allowedOrigins`](#allowedorigins)). `X-Forwarded-Host`
  y `X-Forwarded-Proto` solo cuentan si vienen de un proxy en el que el relay
  [confía](#trustproxy).
- **Enviar `X-Forwarded-Proto`** cuando el proxy termina TLS, para que el relay
  sepa que el navegador usó HTTPS (consulta [Cookies y HTTPS](#cookies)), y
  `X-Forwarded-For`, para que conozca la dirección del cliente.
- **Mantener la ruta tal cual.** No la reescribas. Si sirves el relay bajo un
  prefijo, el relay quita el prefijo por sí mismo (consulta [`remotePath`](#remotepath)).
- **Pasar el JavaScript sin cambios.** <kbd>Nuevo en 0.9.33</kbd> La página comprueba cada
  biblioteca que carga (marked, KaTeX, highlight.js) con su hash de integridad.
  Un proxy o túnel que reescribe o minifica las respuestas de JavaScript, o
  inyecta algo en ellas, rompe el renderizado de Markdown: las respuestas se
  muestran como texto sin formato.

No necesitas ninguna regla de caché. El relay envía `Cache-Control: no-store`
para su página, su service worker, su manifiesto y su API, y también
`CDN-Cache-Control: no-store` y `Cloudflare-CDN-Cache-Control: no-store`. No
añadas una regla que almacene en caché `/api/shared/*`: las vistas compartidas
consultan periódicamente si hay contenido nuevo, y una respuesta en caché
mostraría a los espectadores una instantánea antigua.

Un ejemplo mínimo de Caddy para un relay en la misma máquina. Caddy deja pasar
los upgrades a WebSocket por sí mismo y añade `X-Forwarded-Proto`:

```text
relay.example.com {
    reverse_proxy 127.0.0.1:3333
}
```

Para nginx o cualquier otro proxy, consulta en su propia documentación cómo
dejar pasar los upgrades y fijar los tiempos de espera, y compáralo con la lista
de arriba. Para los túneles, consulta [Túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29) y
[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29); para el token de
acceso, consulta [Acceso](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29).

<a id="other-host"></a>

## Un proxy en otra máquina <kbd>Nuevo en 0.9.11</kbd>

Los túneles integrados y un proxy en la propia máquina del relay llegan al relay
por `127.0.0.1`, y el `trustProxy` predeterminado se fía de sus cabeceras
reenviadas. Un proxy en otro host, o en otro contenedor o máquina virtual, es un
interlocutor distinto. Hasta que confíes en él, el relay ignora sus
`X-Forwarded-For`, `X-Forwarded-Host` y `X-Forwarded-Proto`, así que:

- todos los visitantes tienen la dirección del proxy: un solo [bloqueo de inicio de sesión](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections)
  para todos ellos, y una sola dirección en cada entrada del [registro de accesos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#access-log);
- los enlaces compartidos nuevos empiezan por `http://` y el host que envió el
  proxy;
- la cookie de inicio de sesión no se marca como `Secure`.

Fija tres claves en el archivo de configuración y reinicia el relay:

```json
{
  "localhostOnly": false,
  "trustProxy": "192.0.2.10",
  "allowedOrigins": ["https://relay.example.com"]
}
```

- `localhostOnly: false` deja que el relay escuche más allá de loopback.
  Mantén el puerto cerrado a todo salvo al proxy.
- `trustProxy` es la dirección del proxy, su subred o el número de proxies
  delante del relay (`1` para uno). Consulta [más abajo](#trustproxy).
- `allowedOrigins` solo hace falta cuando el proxy reescribe la cabecera `Host`
  y no envía `X-Forwarded-Host`. Consulta [más abajo](#allowedorigins).

Un proxy en la propia máquina del relay no necesita ni `trustProxy` ni
`localhostOnly: false`, y `allowedOrigins` solo si reescribe `Host`. Bajo un
prefijo de URL, fija también [`remotePath`](#remotepath).

<a id="keys"></a>

## Las claves que informan al relay sobre el proxy

Las cinco están en la tabla de [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29).
Reinicia el relay después de cambiarlas.

<a id="trustproxy"></a>

### `trustProxy`

Predeterminado `"loopback"`. Decide de qué cabeceras `X-Forwarded-*` se fía el
relay. Con el valor predeterminado, solo se fía de un proxy que se conecta desde
la misma máquina, lo cual es lo correcto para Caddy, nginx o `cloudflared`
ejecutándose junto al relay.

Lo que el relay toma de las cabeceras de un proxy de confianza:

- si la solicitud llegó por HTTPS, lo que decide si la cookie de inicio de
  sesión lleva el indicador `Secure`, y el esquema de un enlace compartido
  nuevo;
- el host al que se dirigió el navegador (`X-Forwarded-Host`), para los enlaces
  compartidos nuevos y para la [comprobación del origen](#allowedorigins) de la
  conexión en vivo;
- la dirección del cliente, para el [bloqueo de inicio de sesión](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections), el límite de presencia de
  las vistas compartidas y el [registro de accesos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#access-log) de los enlaces compartidos. El país de ese
  registro (`cf-ipcountry`) también se lee solo de un proxy de confianza.

Si tu proxy se ejecuta en otra máquina, el relay ve un interlocutor no local e
ignora esas cabeceras. Dale a `trustProxy` lo que acepta `trust proxy` de
Express: un número de saltos (`1`), una dirección o subred (`"10.0.0.0/8"`),
una lista de ellas o `"loopback"`.

> [!WARNING]
> **Solo con un proxy delante**
>
> Fija `trustProxy` más amplio que `"loopback"` solo cuando todas las conexiones
> al relay pasen de verdad por tu proxy. Si no, cualquiera que llegue al puerto
> puede enviar un `X-Forwarded-Proto` falsificado.

<kbd>Nuevo en 0.9.11</kbd> Todo uso de una cabecera reenviada sigue a `trustProxy`. En
0.9.10, el límite de presencia de las vistas compartidas y la dirección de un
enlace compartido nuevo las leían de cualquier cliente.

<a id="allowedorigins"></a>

### `allowedOrigins` <kbd>Nuevo en 0.9.11</kbd>

Predeterminado `[]`. La conexión en vivo (Socket.IO) acepta el handshake de un
navegador solo desde el propio origen del relay: el `Origin` que envía el
navegador debe tener el host al que se dirigió el navegador, que es
`X-Forwarded-Host` cuando un proxy de confianza lo envía y `Host` en caso
contrario. Una página de otro sitio no puede usar tu cookie de inicio de sesión
para abrir una conexión en vivo. Los clientes que no envían `Origin`, como los
scripts, no se ven afectados.

Un proxy que reescribe la cabecera `Host` con la dirección interna del relay y
no envía `X-Forwarded-Host` rompe esa comparación. En ese caso, lista el origen
público exactamente como lo muestra el navegador, con esquema, host y cualquier
puerto distinto del predeterminado:

```json
"allowedOrigins": ["https://relay.example.com"]
```

<kbd>Nuevo en 0.9.27</kbd> La misma lista cuenta para las escrituras hechas con la cookie de
inicio de sesión: una escritura que llega desde otro origen recibe
`403 AUTH_CROSS_SITE`.

Sin él, la página carga y puedes iniciar sesión, pero nada se actualiza en vivo,
y el relay registra una vez por origen:

```text
[socket] Refused a handshake from origin https://relay.example.com (host 127.0.0.1:3333); list it in allowedOrigins if a proxy rewrites the Host header
```

<a id="remotepath"></a>

### `remotePath`

Predeterminado `""`. Fíjalo al prefijo cuando el proxy sirve el relay bajo una
subruta, por ejemplo `"/oar"`. Se añade una barra inicial y se quitan las barras
finales.

Con él fijado, el relay:

- quita el prefijo de cada solicitud entrante, así que el proxy pasa la ruta
  **con** el prefijo y no lo elimina;
- pone el prefijo en la ruta de la cookie de inicio de sesión, la ruta del
  socket (`/oar/socket.io/`) y las direcciones de archivos y enlaces
  compartidos.

Sin él, un relay bajo un prefijo no encuentra sus propios archivos ni su
socket, porque la página pide `/socket.io/` y `/api/...` en la raíz del sitio.
Abre el relay con la barra final (`https://example.com/oar/`).

Una app instalada pertenece a la dirección desde la que se instaló, así que un
relay bajo un prefijo es una app propia. Consulta
[Instalar como app](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29).

<a id="publichostnames"></a>

### `publicHostnames`

Predeterminado `[]`. Lista los nombres de host que llegan al propio relay, por
ejemplo `["relay.example.com"]`. El relay los usa en un único sitio: la preview
lane rechaza un `previews.publicBaseUrl` en uno de esos nombres (o en
`localhost` o `127.0.0.1`), para que una app en vista previa nunca comparta una
cookie de inicio de sesión con el relay. Si pones el relay detrás de un proxy
con un nombre nuevo y usas [vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29), añade ese
nombre aquí.

<a id="tunnelmarkerheaders"></a>

### `tunnelMarkerHeaders`

Predeterminado `[]`. Los nombres de las cabeceras que tu proxy o el edge de tu
túnel añade a cada solicitud que reenvía. El relay los usa para la
[protección de rutas del worker de sesión](#path-guard) descrita abajo.
`cf-ray`, que añade Cloudflare, está siempre en la lista. El valor puede ser un
array o una cadena separada por comas. La variable de entorno
`COPILOT_TUNNEL_MARKER_HEADERS` (separada por comas) añade más nombres;
<kbd>Nuevo en 0.9.11</kbd> las dos listas se combinan, así que `tunnelMarkerHeaders: []` ya
no desactiva la variable. Consulta
[Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#tunnel).

> [!NOTE]
> **El punto de estado**
>
> `tunnelMarkerHeaders` no vuelve ámbar el punto de estado. El punto está ámbar
> mientras el túnel de Cloudflare gestionado por el propio relay está conectado
> (consulta [el menú de la conversación](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29)). Un proxy que
> ejecutas tú nunca lo vuelve ámbar.

<a id="path-guard"></a>

## La protección de rutas del worker de sesión

Cada sesión de agente se ejecuta en un worker en la máquina del relay, y el
worker habla con el relay por un WebSocket en `/api/session-worker/ws` (con un
prefijo, `<prefix>/api/session-worker/ws`). Un proxy o un túnel reenvía al relay
todas las rutas de su nombre de host, así que sin una protección esa ruta sería
accesible desde internet. Solo deben usarla los workers locales.

<kbd>Nuevo en 0.9.11</kbd> La protección deja pasar una solicitud a esa ruta solo cuando
viene de la propia máquina del relay y nada la ha reenviado:

- el interlocutor que se conecta es loopback (`127.0.0.1` o `::1`);
- no lleva ninguna cabecera marcadora: `cf-ray`, o una de `tunnelMarkerHeaders`;
- no lleva `X-Forwarded-For`, `Forwarded` ni `X-Real-IP`.

Todo lo demás se rechaza antes de comprobar el inicio de sesión:

- una solicitud normal recibe `403` con `{"error":"Session worker endpoints are reachable from this machine only"}`;
- un upgrade a WebSocket recibe `403 Forbidden` y la conexión se cierra.

Cada rechazo se registra como `[tunnel-guard] Blocked session-worker path …: not
local (…)`, indicando qué delató la solicitud. Los workers locales se conectan a
`127.0.0.1` directamente, sin ninguna de esas cabeceras, y no se ven afectados.
Los enlaces compartidos siguen funcionando a través del túnel: la protección se
basa solo en la ruta del worker, no en que una solicitud sea anónima.

Cloudflare añade `cf-ray` y Caddy añade `X-Forwarded-For` por sí mismo, así que
la protección funciona con ellos sin ningún ajuste; con nginx, envía
`X-Forwarded-For` con `proxy_set_header`. Un reenviador que no añade nada en
absoluto, como un túnel SSH inverso o un proxy TCP simple, parece un proceso
local; la ruta queda entonces protegida solo por el token de acceso. Con un
reenviador así, haz que añada una cabecera con un valor fijo no vacío, por
ejemplo `X-Oar-Edge: 1`, y lista su nombre:
`"tunnelMarkerHeaders": ["x-oar-edge"]`. O rechaza la ruta delante del relay.

<a id="localhost-only"></a>

## Endpoints que solo puede usar la máquina del relay

<kbd>Nuevo en 0.9.11</kbd> Dos cosas solo responden a solicitudes de la propia máquina del
relay que no haya reenviado ningún proxy, con la misma regla que la
[protección de rutas](#path-guard):

- el socket del worker de sesión, descrito arriba;
- la ejecución de una operación de imagen
  (`POST /api/image-operations/…/execute`), a la que llaman los propios workers
  del relay. Todo lo demás recibe `403` *Image operation execution is reachable
  from this machine only* (La ejecución de operaciones de imagen solo es
  accesible desde esta máquina).

Todo lo demás solo necesita el token de acceso o un inicio de sesión, venga de donde venga. Eso
incluye [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart) (Reiniciar el relay web), retirar un reinicio en cola con el botón **Cancel** (Cancelar)
de su banner, y [**🚮 Empty queue**](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#empty) (Vaciar la cola): cualquier navegador con sesión iniciada puede
usarlos, también por la LAN y a través de cualquier proxy o túnel.

Hasta 0.9.10 estas tres cosas estaban pensadas solo para la máquina del relay,
pero la comprobación dejaba pasar todo lo que llegaba por un túnel o un proxy en
la misma máquina, y rechazaba una conexión LAN directa mientras la página
informaba de éxito. Si los usuarios remotos no deben reiniciar el relay ni
vaciar su queue, haz que el proxy rechace `POST /api/relay/shutdown`,
`POST /api/relay/shutdown/cancel` y `POST /api/queue/empty`.
[`oar restart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#restart) en la máquina del relay siempre funciona.

<kbd>Nuevo en 0.9.27</kbd> El token de agente propio del comando `oar` también puede detener
el relay y reiniciarlo sin esperar (`oar stop`, `oar stop --now`, `oar restart
--now`, `oar uninstall` en un relay sin el servicio de systemd), pero solo
cuando su llamada llega directamente por loopback. Aquí esa regla es más
estricta: una solicitud con `X-Forwarded-For`, `Forwarded`, `X-Real-IP` o
`X-Forwarded-Proto` se rechaza (`403`) incluso desde `127.0.0.1`, porque un
relay detrás de un proxy en la misma máquina ve llegar desde ahí cada solicitud
pública.

<a id="cookies"></a>

## Cookies y HTTPS

La cookie de inicio de sesión es `HttpOnly` y `SameSite=Lax`, tiene la ruta `/`
(o el prefijo de `remotePath`) y <kbd>Nuevo en 0.9.27</kbd> ningún `Domain`, así que otros
hosts del mismo dominio no la reciben. Contiene una [sesión del
navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions), que dura 30 días desde su último
uso. Lleva `Secure` cuando el relay considera que la solicitud es segura.

- **El proxy termina TLS en la misma máquina.** El proxy envía
  `X-Forwarded-Proto: https`, el `trustProxy` predeterminado se fía de él y la
  cookie es `Secure`.
- **El proxy termina TLS en otra máquina.** Fija `trustProxy` como se indica
  arriba. Hasta que lo hagas, la cookie no tiene el indicador `Secure`, aunque
  sigue funcionando.
- **Configuraciones mixtas.** Si también abres el relay directamente por `http`
  sin cifrar en la LAN, esa solicitud no es segura, así que su cookie no tiene el
  indicador `Secure`; las solicitudes HTTPS a través del proxy sí lo reciben. Los
  navegadores guardan las cookies por dirección.

<a id="checklist"></a>

## Comprobar la configuración

1. Abre la dirección del proxy en un navegador. Aparece el inicio de sesión o
   la lista de conversaciones.
2. Mira el [punto de estado](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#status-dot): se vuelve verde y la página muestra actualizaciones en vivo
   cuando inicias un turn. Un estado de reconexión sin fin significa que el
   WebSocket no pasa.
3. Bajo un prefijo, abre la dirección con la barra final. Cargan la página, sus
   estilos y la conexión en vivo, y la ruta de la cookie es el prefijo (míralo
   en las herramientas de desarrollo del navegador).
4. Crea un enlace compartido ([Compartir](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29)). Su
   dirección usa el nombre de host público y `https`, y el prefijo si fijaste
   uno.
5. Prueba la protección desde fuera: pide
   `https://relay.example.com/api/session-worker/ws`. Deberías ver `403` y una
   línea `[tunnel-guard]` en el registro del relay. Si recibes otra respuesta,
   tu proxy no añade ni una cabecera marcadora ni `X-Forwarded-For`.
6. Detrás de un proxy en otra máquina: inicia sesión desde dos dispositivos y
   comprueba en **Settings → Sharing** (Ajustes → Compartir) que el [registro de accesos](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#access-log) de un enlace compartido muestra las
   direcciones de los espectadores, no la del proxy. Si muestra la del proxy,
   `trustProxy` no coincide con el proxy.

<a id="troubleshooting"></a>

## Si no funciona

| Lo que ves | Causa probable |
|---|---|
| La página carga pero se reconecta sin fin, o nunca se actualiza | El proxy no deja pasar los upgrades a WebSocket en `/socket.io/`, o cierra las conexiones inactivas. |
| La página carga pero nada se actualiza en vivo, y el registro dice `Refused a handshake from origin` | El proxy reescribe la cabecera `Host`. Lista el origen público en [`allowedOrigins`](#allowedorigins), o haz que el proxy deje pasar `Host`. |
| El inicio de sesión dice *Too many failed sign-in attempts* (Demasiados intentos de inicio de sesión fallidos) a todo el mundo a la vez | El relay no confía en un proxy en otra máquina, así que todos los visitantes comparten su dirección y su [bloqueo](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections). Fija [`trustProxy`](#trustproxy). |
| Bajo un prefijo, la página está en blanco o faltan archivos | `remotePath` no está fijado, o el proxy elimina el prefijo. El proxy debe pasarlo. |
| Bajo un prefijo, se te pide iniciar sesión una y otra vez | La ruta de la cookie es el prefijo de `remotePath`, así que el navegador solo la envía bajo ese prefijo. Abre el relay bajo ese prefijo y con la barra final. |
| Los enlaces compartidos o de archivos tienen una dirección incorrecta o no tienen prefijo | `remotePath` no está fijado, o el proxy no envía `Host` ni `X-Forwarded-Host` / `X-Forwarded-Proto`, o el relay no [confía](#trustproxy) en el proxy. |
| Los enlaces compartidos empiezan por `http://`, o la cookie no tiene el indicador `Secure`, detrás de un proxy en otra máquina | `trustProxy` sigue en `"loopback"`. |
| La ruta del worker responde sin un `403` a través de tu proxy | El proxy no añade ni una cabecera marcadora ni `X-Forwarded-For`. Consulta [la protección de rutas](#path-guard). |
| El punto nunca se vuelve ámbar | Es lo esperado: solo lo hace el túnel de Cloudflare gestionado por el propio relay. |
| Las vistas previas no arrancan con el nombre nuevo | Añade el nombre de host del relay a `publicHostnames`. |

Para el primer inicio de sesión y el token de acceso, consulta
[Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/remote-access/reverse-proxy/">oar.sh/es/docs/remote-access/reverse-proxy/</a>. Los cambios hechos aquí se sobrescriben.</sub>
