<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Previews) · [Deutsch](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A2%84%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%A0%90%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Una vista previa pone algo con interfaz web en un enlace público: un servidor de
desarrollo que escucha en un puerto de la máquina del relay, o una carpeta de
archivos sin más. Abres el enlace desde cualquier dispositivo y puedes enviárselo
a quien quieras. El relay no queda expuesto: las vistas previas las sirve un
listener aparte en un nombre de host aparte.

Usos típicos:

- **Abrir la app en tu teléfono.** El agente arranca el servidor de desarrollo,
  tú tocas el enlace y pruebas el diseño en el dispositivo real.
- **Enviarle un enlace a alguien.** Un compañero abre una maqueta o un sitio
  compilado sin acceso a tu máquina ni a tu relay.
- **Apuntar un webhook a un servidor de desarrollo.** Un servicio que necesita
  una dirección pública puede llamar a la app que estás construyendo.

Esta página es la guía para propietarios y operadores. La herramienta del agente,
con sus parámetros, resultados y límites, se describe en
[preview](https://github.com/oar-sh/oar/wiki/preview-%28ES%29).

> [!WARNING]
> **Un enlace de vista previa es público**
>
> El token del enlace (128 bits) es la única protección. Cualquiera que tenga el
> enlace llega a la app sin iniciar sesión. Una vista previa de algo con datos
> reales es una exposición real. Cierra una vista previa cuando termines.

<a id="isolation"></a>

## Cómo se mantienen las vistas previas separadas del relay

Las vistas previas las sirve un segundo listener HTTP en su propio puerto,
publicado en un nombre de host propio. De ahí se siguen dos cosas:

- **El relay no está en ese puerto.** Su API, su app web, su conexión en vivo y
  sus enlaces compartidos no están montados allí. El tráfico de las vistas previas
  no puede llegar a ellos, porque no existen en ese listener. Crear o cerrar una
  vista previa requiere una sesión iniciada o un token del relay y solo ocurre
  en el propio puerto del relay.
- **El nombre de host es distinto.** Una app en vista previa se ejecuta en otro
  origen del navegador que el relay. Su JavaScript no puede enviar tu cookie de
  inicio de sesión del relay ni leer el almacenamiento de la app web del relay.

Tiene que cambiar el nombre de host, no solo el puerto. Las cookies ignoran los
puertos, así que `relay.example.com:3334` compartiría la cookie de inicio de
sesión de `relay.example.com`. El relay se niega a arrancar la lane cuando los
nombres de host coinciden.

Además, la lane nunca reenvía a una app en vista previa la cookie de inicio de
sesión del relay (`copilot_auth`) ni una cabecera `Authorization` que contenga el
token del relay, aunque una petición hecha a mano los lleve. La
cabecera `Authorization` propia de una app pasa sin cambios. <kbd>Nuevo en 0.9.27</kbd>
Tampoco se reenvía ninguna credencial del relay: un token de agente, una sesión
del navegador, un enlace de inicio de sesión o una clave de relay, que se
reconocen por su forma.

Las vistas previas sí comparten un nombre de host entre ellas, cada una bajo su
propia ruta. Consulta [Lo que hay que tener en cuenta](#keep-in-mind).

<a id="setup"></a>

## Configurarlo

Las vistas previas están desactivadas hasta que el operador las configura. Son
tres pasos.

<a id="hostname"></a>

### 1. Un nombre de host

Elige un nombre de host que controles y cuyo nombre sea distinto del del relay,
por ejemplo `preview.example.com` junto a `relay.example.com`. Apunta su DNS a tu
proxy frontal o a tu túnel. Las vistas previas se separan por ruta, no por
subdominio, así que basta con un único nombre de host de una etiqueta bajo una
zona que ya tengas. En Cloudflare, ese nombre lo cubre el certificado Universal.
Un comodín de dos etiquetas como `*.preview.example.com` no lo estaría, y por
eso no hay un subdominio por vista previa.

<a id="proxy"></a>

### 2. Un proxy frontal

El [proxy](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29) envía el nombre de host de las vistas previas al listener de vistas previas, que por defecto
usa el puerto del relay más uno (`3334` cuando el relay usa `3333`). Usa un
puerto que fijes con `previews.port`; el proxy necesita un destino estable.

**Caddy**

```text
preview.example.com {
    reverse_proxy 127.0.0.1:3334
}
```

**Cloudflare Tunnel**

Añade un segundo nombre de host público al [túnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29#previews) que ya usas, en el panel de
Cloudflare en *Public Hostnames → Add* (Nombres de host públicos → Añadir) o en el `config.yml` del túnel:

```yaml
ingress:
  - hostname: preview.example.com
    service: http://127.0.0.1:3334
  - hostname: relay.example.com
    service: http://127.0.0.1:3333
  - service: http_status:404
```

<a id="config"></a>

### 3. El bloque `previews`

Añade el bloque al `config.json` del relay y reinicia el relay (consulta
[`oar restart`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#restart)):

```json
{
  "publicHostnames": ["relay.example.com"],
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  }
}
```

| Clave | Qué poner ahí |
|---|---|
| `publicHostnames` | Todos los nombres de host en los que responde el propio relay. La comprobación de `publicBaseUrl` usa esta lista (y siempre `localhost` y `127.0.0.1`), así que un nombre de host que dejes fuera no se comprueba. |
| `previews.enabled` | `true` para activar la lane. Está desactivada por defecto. |
| `previews.port` | El puerto del listener. Por defecto: el puerto del relay más uno. `0` elige un puerto libre en cada arranque, algo que un proxy frontal no puede seguir. |
| `previews.bindHost` | Dónde escucha el listener. Por defecto `127.0.0.1`. Mantenlo en loopback: el proxy frontal se ejecuta en la misma máquina. |
| `previews.allowPublicBind` | Solo hace falta cuando `bindHost` no es loopback. Cada vista previa queda entonces accesible desde la red sin pasar por el proxy. |
| `previews.publicBaseUrl` | La dirección pública de la lane: `https://preview.example.com`. Los enlaces se construyen a partir de ella. |
| `previews.allowedTargetHosts` | Hosts, además de esta máquina, a los que puede apuntar una vista previa de puerto, como un contenedor o una VM. |
| `previews.maxLive` | Máximo de vistas previas a la vez, para todo el relay. Por defecto 8. <kbd>Nuevo en 0.9.32</kbd> Solo es el valor inicial de **Maximum live previews** (Máximo de vistas previas en vivo) en **Settings → Previews** (Ajustes → Vistas previas): en cuanto guardas ese control deslizante, manda él. `0` significa que no hay vistas previas nuevas. |

Cada clave, valor predeterminado y caso límite está en la tabla de
[config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29#previews).

<a id="env"></a>

#### Sobrescrituras por entorno

`COPILOT_PREVIEWS_ENABLED`, `COPILOT_PREVIEWS_PORT`,
`COPILOT_PREVIEWS_BIND_HOST`, `COPILOT_PREVIEWS_PUBLIC_BASE_URL` y
`COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` sobrescriben las claves correspondientes.
Sus valores y qué prevalece sobre qué están en
[Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#previews).

<a id="interlocks"></a>

### Cuando la lane se niega a arrancar

Una lane mal configurada nunca tumba el relay. El relay sigue funcionando y la
lane queda desactivada. Ninguna de estas comprobaciones se convierte en un aviso,
porque cada una protege la separación descrita arriba.

| Motivo | Mensaje |
|---|---|
| Falta `publicBaseUrl` o no es una dirección `http(s)` | `previews.publicBaseUrl is required (an http(s) URL on a hostname of your own)` |
| `publicBaseUrl` usa un nombre de host del relay | `previews.publicBaseUrl must use a different hostname than the relay (got <hostname>)` |
| El puerto es inferior a 1024 | `previews.port must be >= 1024 (got <port>)` |
| El puerto es el del relay o su puerto de CLI | `previews.port <port> collides with a relay port` |
| No se puede determinar el puerto | `previews.port could not be resolved (set previews.port or config.port)` |
| `bindHost` no es loopback | `previews.bindHost <address> is not loopback; set previews.allowPublicBind to override` |

Lo ves en dos sitios:

- **El registro del relay**, al arrancar: una línea `PREVIEW LANE disabled: <message>` por
  cada comprobación fallida. Cuando las comprobaciones pasan, el registro dice
  `[preview] listener on http://127.0.0.1:3334 → https://preview.example.com`.
  Dónde está el registro: [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29).
- **La respuesta a una petición de publicación.** La API responde 503 con
  `Preview lane failed its startup checks` y los mensajes en `details`. La
  herramienta `preview` del agente lo transmite, y al agente se le indica que te
  lo diga. Cuando `previews.enabled` no está fijado, la respuesta es
  `Preview lane is disabled (set previews.enabled and previews.publicBaseUrl)`,
  y el registro no tiene ninguna línea.

**Settings → Previews** y el aviso de `/preview` no
muestran el motivo. La pestaña de ajustes lista las vistas previas que existen, y
el aviso solo dice que la publicación falló (consulta [`/preview`](#command)).
Mira en el registro del relay.

Si otro programa ocupa el puerto, las comprobaciones pasan, pero el listener no
puede escuchar en él. El registro dice entonces
`PREVIEW LANE failed to bind :<port> — <reason>`. Para la API, la lane está
activa, pero nada responde en el puerto de vistas previas, así que los enlaces no
se abren. Libera el puerto o fija otro `previews.port`.

<a id="publish"></a>

## Tres formas de publicar

<a id="ask"></a>

### Pedírselo al agente

Di lo que quieres: «arranca el servidor de desarrollo y dame un enlace»,
«enséñame el sitio compilado». El agente usa la herramienta `preview`, o la API de
vistas previas del relay cuando un proveedor no tiene la herramienta. Te da el
enlace y te dice que es público. Qué proveedores tienen la herramienta está en la
[tabla de la página de referencia](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#by-provider).

<a id="command"></a>

### `/preview` en el área de redacción

El comando se ejecuta en tu navegador contra el relay. Funciona con todos los
proveedores y no cuesta ningún turn del agente. Se ejecuta cuando no hay nada
adjunto al mensaje. El aviso aparece en la conversación.

| Escribes | Qué ocurre |
|---|---|
| `/preview 5173 web app` | Publica el puerto 5173 con la etiqueta «web app». Imprime `Preview published: <url>`. |
| `/preview ./dist built site` | Publica la carpeta `./dist` como vista previa estática, con la etiqueta «built site». La primera palabra es la carpeta, así que no puede contener espacios. Imprime `Preview published: <url>`. |
| `/preview list` | Lista todas las vistas previas del relay, una por línea: los 8 primeros caracteres del token, la etiqueta, el puerto o la carpeta, ` — offline` si lo está, y el enlace. Imprime `No live previews.` si no hay ninguna, y `The preview lane is disabled on this relay.` cuando está desactivada. |
| `/preview close` | Cierra la vista previa de esta conversación. Si no hay ninguna, imprime `No live previews in this conversation.` Si hay varias, imprime las coincidencias y pide un prefijo más largo. |
| `/preview close 3f9c` | Cierra la vista previa cuyo token empieza por esos 4 a 32 caracteres hexadecimales, en cualquier conversación. Imprime `Preview closed: <label>`. Sin coincidencias: `No preview matches "3f9c".` |
| `/preview` | Imprime la línea de uso, igual que cualquier cosa que no pueda interpretar. |

Una primera palabra formada por dígitos es siempre un puerto, y un puerto fuera
del rango 1 a 65535 imprime la línea de uso. Para una carpeta llamada `8080`,
escribe `./8080`.

Si la publicación falla, el aviso es el mismo para todas las causas (un puerto
incorrecto, una carpeta fuera de la carpeta de trabajo, una lane llena, una lane
desactivada):

```text
Preview failed — check the port/path, or whether the preview lane is enabled (Settings → Live previews).
```

El motivo exacto no se muestra. La lista está en [**Settings → Previews**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#previews), bajo
el encabezado **Live previews** (Vistas previas en vivo). Para ver el motivo,
llama a la API (abajo) o mira la tabla de [Solución de problemas](#troubleshooting).
Si no se puede llegar al relay, el aviso es `Preview command failed — could not reach the relay.`
El menú de comandos y sus teclas están en
[El área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#slash).

<a id="api"></a>

### La API

Todo lo anterior usa la misma API en el puerto del relay. <kbd>Nuevo en 0.9.27</kbd> Un
agente o un script en el host del relay envía su [token de
agente](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens) como bearer token,
`Authorization: Bearer $OAR_AGENT_TOKEN`; el token de agente de una sesión solo
llega a las vistas previas de su propia conversación, y el relay toma la
conversación de él. Regístrala primero, para
conocer la ruta base, y luego arranca la app de modo que encaje bajo esa ruta
(consulta
[Hacer que una app funcione bajo la ruta de la vista previa](#base-path)):

```bash
curl -sX POST http://127.0.0.1:3333/api/previews \
  -H "authorization: Bearer $OAR_AGENT_TOKEN" -H 'content-type: application/json' \
  -d '{"port":5173,"label":"web app"}'
```

```json
{
  "ok": true,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "preview": { "token": "0123456789abcdef0123456789abcdef" },
  "existing": false
}
```

`existing` es `true` cuando la conversación ya tenía una vista previa activa del
mismo puerto o carpeta y te devolvió esa.

| Petición | Finalidad |
|---|---|
| `POST /api/previews` | `port` o `dir` (no ambos) y, opcionalmente, `conversationId`, `host`, `label`. |
| `GET /api/previews` | Todas las vistas previas. `?conversationId=`, o la cabecera de conversación que envía un worker de sesión, la limita a una conversación. |
| `DELETE /api/previews/<token>` | Cierra una. El servidor de desarrollo no se toca. <kbd>Nuevo en 0.9.14</kbd> Una petición que nombra una conversación (como en `GET`) solo puede cerrar las vistas previas de esa conversación; la de otra se rechaza (403). |

<a id="base-path"></a>

## Hacer que una app funcione bajo la ruta de la vista previa

Cada vista previa vive bajo `/test_<token>/` en el nombre de host compartido de
las vistas previas. La regla que se deriva de lo que hace el proxy:

- El navegador pide `/test_<token>/…`.
- La app recibe la ruta **sin** ese prefijo.
- Así que la app debe poner en sus páginas enlaces y URL de recursos que lleven
  el prefijo o sean relativos, y aun así debe responder a peticiones que no lo
  lleven.

Lo que hace el proxy por el camino:

| El proxy | |
|---|---|
| Quita el prefijo | La app recibe la ruta que sigue a `/test_<token>`, con la query. Una visita a `/test_<token>` a secas se redirige (301) a la misma dirección con una barra final, para que las URL relativas se resuelvan dentro de la vista previa. |
| Envía `X-Forwarded-Prefix` | El prefijo sin barra final. |
| Envía `X-Forwarded-Host` | El `Host` que recibió el listener de vistas previas. |
| Envía `X-Forwarded-Proto` | El que envió el proxy frontal; `https` si no envió ninguno. |
| Envía `X-Forwarded-For` | La dirección de quien se conectó al listener. Detrás de un proxy frontal en la misma máquina, es el proxy. |
| Fija `Host` | A la dirección propia de la app (`127.0.0.1:5173`), para los servidores de desarrollo que la comprueban. |
| Reescribe `Location` | Una redirección a `/x` pasa a ser `/test_<token>/x`, igual que una redirección absoluta a la dirección propia de la app. Una redirección que ya lleva el prefijo, una con `//`, una relativa o una a otro sitio se deja como está. |
| Acota `Set-Cookie` | La cookie recibe `Path=/test_<token>/` y pierde `Domain`, para que las cookies de una vista previa no lleguen a otra. Una cookie llamada `copilot_auth` se descarta. |
| Marca las respuestas | `X-Robots-Tag: noindex, nofollow, noarchive`, y descarta `Service-Worker-Allowed`. |

**No** reescribe el cuerpo de páginas, hojas de estilo ni scripts. Una app que
escribe `/assets/app.js` en su HTML lo pide a la raíz del nombre de host de las
vistas previas, donde no vive ninguna vista previa, y el navegador recibe la
página `No such preview` (404). Esa es la señal de que la app no conoce su
prefijo.

Más abajo, `PREVIEW_BASE` representa el `basePath` que devolvió la
publicación (`/test_<token>/`). Lo fijas tú al compilar o arrancar la app.

<a id="frameworks"></a>

### Lo que funciona

- **URL relativas.** Una app cuyas páginas usan direcciones del estilo
  `./assets/app.js` funciona tal cual: la página está en `/test_<token>/`, así que
  se resuelven dentro de la vista previa. Esto se deriva de cómo funciona el
  proxy; no se probó framework por framework.
- **Leer el prefijo.** Una app que enruta por rutas sin prefijo y construye sus
  enlaces a partir de `X-Forwarded-Prefix` cumple la regla exactamente.
  Consulta [Express](#express).
- **Un sitio compilado.** Compila con el prefijo como base y luego publica la
  carpeta de salida como [vista previa estática](#static). Las peticiones de
  `/test_<token>/assets/…` se sirven desde la carpeta, así que funcionan tanto
  las URL con prefijo como las relativas. Publica primero la carpeta de
  salida, aunque siga vacía si quieres, para conocer el prefijo, y luego
  compila en ella. Consulta [Vite](#vite) y [Next.js](#nextjs).

<a id="frameworks-not"></a>

### Lo que no funciona tal cual

Un ajuste que hace que la app espere el prefijo en **cada** petición, como la
ruta base de un servidor de desarrollo o un router montado en el prefijo,
nunca coincide, porque el prefijo ya no está cuando llega la petición.

- **Servidor de desarrollo de Vite con `base` fijado al prefijo (`--base`).**
  El servidor de desarrollo solo atiende rutas que empiezan por `base`.
  Responde a una petición de `/` con una redirección a `base`, que entra en
  un bucle a través del proxy. Las demás peticiones sin prefijo reciben un
  404 que dice que el servidor tiene una URL base pública. La recarga en
  caliente solo escucha en la ruta bajo `base`, con la que no coincide la
  petición recortada. Publica en su lugar una compilación como carpeta, o
  ejecuta el servidor de desarrollo detrás del
  [proxy de prefijo](#re-prefix-proxy). Consulta [Vite](#vite).
- **`next dev` con `basePath`.** Responde 404 a todas las peticiones, porque
  ninguna lleva el prefijo. Publica en su lugar una exportación estática, o
  ejecútalo detrás del [proxy de prefijo](#re-prefix-proxy). Consulta
  [Next.js](#nextjs).
- **Express con el router montado en el prefijo**
  (`app.use(PREVIEW_BASE, router)`). La app recibe `/x`, no
  `/test_<token>/x`, así que el montaje nunca coincide. Monta las rutas en
  `/`, como en [Express](#express).

SvelteKit fija su base con `kit.paths.base`. No se comprobó contra el
listener de vistas previas. SvelteKit funciona sobre Vite, así que cabe
esperar lo mismo que allí: una compilación estática publicada como carpeta
encaja, y el servidor de desarrollo necesita el
[proxy de prefijo](#re-prefix-proxy).

<a id="vite"></a>

### Vite

Usa esta configuración, publica `dist/` como carpeta y compila con
`PREVIEW_BASE=/test_<token>/ vite build`:

```js
// vite.config.js
export default defineConfig({ base: process.env.PREVIEW_BASE || '/' });
```

El servidor de desarrollo con `base` fijado al prefijo no encaja por sí solo
(consulta [Lo que no funciona tal cual](#frameworks-not)). Ejecútalo detrás
del [proxy de prefijo](#re-prefix-proxy): las páginas, los módulos y el
WebSocket de la recarga en caliente se conectan todos a través de él. No se
comprobó una actualización en vivo en un navegador.

<a id="nextjs"></a>

### Next.js

Una exportación estática, publicada como carpeta:

```js
// next.config.mjs
const base = (process.env.PREVIEW_BASE || '').replace(/\/$/, '');
export default { output: 'export', basePath: base, trailingSlash: true };
```

Crea `out/`, publícala con `{"dir": "out"}` y luego ejecuta
`PREVIEW_BASE=/test_<token>/ next build`. Las páginas, los enlaces y los
recursos de `/_next/` quedan todos bajo el prefijo. Vuelve a compilar tras un
cambio. Una exportación no tiene funciones del lado del servidor; la guía de
Next.js sobre exportaciones estáticas las enumera.

`next dev` funciona detrás del [proxy de prefijo](#re-prefix-proxy), con
`basePath` y `assetPrefix` fijados los dos al prefijo sin su barra final. La
recarga en caliente ahí no se comprobó.

<a id="express"></a>

### Express

Monta las rutas en `/`, ya que la app recibe rutas sin prefijo, y construye
los enlaces a partir de `X-Forwarded-Prefix`:

```js
app.use((req, res, next) => {
  res.locals.base = `${req.get('x-forwarded-prefix') || ''}/`;
  next();
});
// in a template: <link rel="stylesheet" href="<%= base %>style.css">
```

Las redirecciones no necesitan prefijo: el proxy reescribe `Location`.

<a id="re-prefix-proxy"></a>

### El proxy de prefijo

Un servidor de desarrollo que solo responde bajo su ruta base puede
funcionar detrás de un pequeño proxy que vuelve a poner `X-Forwarded-Prefix`
delante de la ruta, en las peticiones y en las actualizaciones a WebSocket
(recarga en caliente). Publica el puerto del proxy, no el del servidor de
desarrollo: publica 5174, arranca el servidor de desarrollo en 5173 con
`PREVIEW_BASE` fijado al `basePath` devuelto, y luego ejecuta
`node preview-prefix.mjs 5174 5173`.

```js
// preview-prefix.mjs <port> <dev-server-port>
import http from 'node:http';
import net from 'node:net';

const [port, target] = process.argv.slice(2).map(Number);
const prefixed = (req) => {
  const prefix = req.headers['x-forwarded-prefix'];
  return prefix && !req.url.startsWith(`${prefix}/`) ? prefix + req.url : req.url;
};

const server = http.createServer((req, res) => {
  const upstream = http.request(
    { host: '127.0.0.1', port: target, method: req.method, path: prefixed(req), headers: req.headers },
    (answer) => { res.writeHead(answer.statusCode, answer.headers); answer.pipe(res); },
  );
  upstream.on('error', () => { res.writeHead(502); res.end(); });
  req.pipe(upstream);
});

server.on('upgrade', (req, socket, head) => {
  const upstream = net.connect(target, '127.0.0.1', () => {
    const lines = [`${req.method} ${prefixed(req)} HTTP/1.1`];
    for (let i = 0; i < req.rawHeaders.length; i += 2) lines.push(`${req.rawHeaders[i]}: ${req.rawHeaders[i + 1]}`);
    upstream.write(`${lines.join('\r\n')}\r\n\r\n`);
    upstream.write(head);
    upstream.pipe(socket).pipe(upstream);
  });
  upstream.on('error', () => socket.destroy());
  socket.on('error', () => upstream.destroy());
});

server.listen(port, '127.0.0.1');
```

> [!NOTE]
> **Publica primero cuando la app necesita el prefijo**
>
> Un agente llama a `create` antes de arrancar el servidor de desarrollo, para
> poder darle el prefijo a la app si lo necesita. Para una app que funciona con URL
> relativas, el orden da igual.

<a id="static"></a>

## Vistas previas estáticas

Con `dir` en lugar de `port`, el propio relay sirve una carpeta. No tiene que
ejecutarse nada, lo que encaja con una salida de compilación, una maqueta, un
único archivo HTML o un informe de cobertura.

- La carpeta se toma de la carpeta de trabajo de la conversación (absoluta, o
  relativa a ella) y debe estar dentro de ella. Una vista previa publicada sin
  conversación usa la propia carpeta de trabajo del relay. Esto se comprueba al
  publicar y en cada petición, así que un enlace simbólico creado más tarde no
  puede llevar fuera.
- Para una ruta de carpeta se sirve `index.html`. No se almacena nada en caché.
- Nunca se sirven: archivos y carpetas cuyo nombre empieza por un punto (`.git`,
  `.env`) ni archivos de claves (`*.pem`, `*.key`, nombres que empiezan por
  `id_rsa`, `id_ed25519`, `id_ecdsa` o `id_dsa`).
- Las rutas relativas de recursos funcionan. También las que empiezan por el
  prefijo de la vista previa. Las absolutas desde la raíz (`/assets/app.js`), no.
- Una carpeta sin `index.html`, y cualquier archivo que falte, recibe una página
  `Not found` (404).
- Una vista previa estática está siempre `online` y rechaza las conexiones
  WebSocket.

<a id="manage"></a>

## Gestionar las vistas previas

- **La tarjeta en el panel de tareas en segundo plano.** Cada vista previa de la
  conversación tiene una tarjeta con su etiqueta, el puerto, una nota de que el
  enlace es público, una insignia `online` u `offline` cuando el relay la ha
  comprobado, y los botones **Open** (Abrir), **Copy link** (Copiar enlace) y
  **Close** (Cerrar). El panel se describe en
  [Tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29).
- **Una tarjeta de enlace en la transcripción.** Cuando se publica una vista
  previa mientras corre un turn de la conversación, la respuesta lleva una
  tarjeta de enlace, la haya publicado el agente o tú con `/preview`. Una vista
  previa publicada entre turns no tiene tarjeta en la transcripción. Cuando la
  vista previa ya no existe, la tarjeta muestra una insignia `closed` y ningún
  enlace.
  Una [conversación compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer) muestra la tarjeta solo con su etiqueta, y
  cada enlace de vista previa citado en su texto dice `[preview link removed]`.
- **Settings → Previews.** La lista **Live previews** muestra todas las vistas
  previas del relay, de todas las conversaciones, con los 8 primeros caracteres
  del id de la conversación y <kbd>Nuevo en 0.9.11</kbd> cuándo se publicó y cuándo se abrió
  por última vez. Cierra una aquí cuando hayas salido de su conversación.
  <kbd>Nuevo en 0.9.32</kbd> El control deslizante que hay encima, **Maximum live
  previews**, fija cuántas pueden estar activas. Consulta
  [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#previews).

`offline` y `closed` son cosas distintas. El relay comprueba cada vista previa de
puerto cada 15 segundos, intentando conectarse al puerto (y una vez de inmediato
al publicar). Cuando nada responde, la tarjeta muestra una insignia `offline` y
la nota «offline — dev server not responding». El enlace sigue siendo válido:
vuelve a arrancar el servidor en el mismo puerto y el mismo enlace funciona.
`closed` significa que la vista previa ya no existe y el enlace ya no se resuelve.

Cerrar una vista previa solo termina el enlace. El servidor de desarrollo sigue
ejecutándose como la tarea en segundo plano que es.

Una vista previa no caduca sola. Termina cuando la cierras, o <kbd>Nuevo en 0.9.11</kbd>
cuando eliminas su conversación (también mediante una reconstrucción de la caché
del relay). Archivar una conversación mantiene activas sus vistas previas, en
**Settings → Previews**.

Publicar de nuevo el mismo puerto o carpeta en la misma conversación devuelve la
vista previa que ya está activa, con el mismo enlace y la etiqueta sin cambios,
en lugar de una nueva.

Como máximo hay 8 vistas previas activas a la vez, para todo el relay.
<kbd>Nuevo en 0.9.32</kbd> **Maximum live previews** en **Settings → Previews** cambia ese
número, de 0 a 128, sin reiniciar; hasta que lo guardas, el límite es
`previews.maxLive`. Bajarlo no cierra nada: las vistas previas nuevas se
rechazan hasta que haya menos activas. Con 0 no se publica ninguna vista previa
nueva. Solo tú puedes cambiar el límite; un agente puede leerlo, pero no
guardarlo. El rechazo nombra las tres más antiguas, con cuándo se publicó y se
abrió por última vez cada una, y cómo cerrarlas.

<a id="restart"></a>

### Después de un reinicio del relay <kbd>Nuevo en 0.9.11</kbd>

Las vistas previas sobreviven a un reinicio del relay, a una actualización o a un
fallo: el relay las guarda en su base de datos y las restaura al arrancar, así
que un enlace que hayas repartido sigue funcionando. Cada una se comprueba antes
de nuevo, y termina cuando la comprobación determina que ya no es válida:

- una vista previa de **carpeta** cuya carpeta ya no existe, o ya no está dentro
  de la carpeta de trabajo de su conversación;
- una vista previa de **puerto** después de reiniciar la máquina: el servidor de
  desarrollo ya no existe, y el puerto puede pertenecer más adelante a otra cosa;
- una vista previa cuya conversación ya no existe.

Linux y macOS informan de un reinicio de forma fiable. En Windows, un **Restart**
(Reiniciar) cuenta como tal, pero con *fast startup* (inicio rápido) activado (el
valor predeterminado de Windows), **Shut down** (Apagar) y volver a encender no:
una vista previa de puerto de antes vuelve y llega a lo que escuche entonces en
su puerto. Cierra las vistas previas que ya no necesites.

Una comprobación que no puede responder, porque la base de datos está ocupada o
la carpeta no se puede leer por otro motivo que no sea que ya no existe, no
termina la vista previa. Mientras tanto no se sirve: **Settings → Previews** y el
`list` de la herramienta la muestran como no servida (`unverified`), cuenta para
el límite y se puede cerrar. El relay la vuelve a comprobar cada 15 segundos y la
sirve de nuevo bajo su enlace en cuanto la comprobación responde; publicar de
nuevo el mismo puerto o carpeta en su conversación lo hace al instante. Tras diez
minutos sin respuesta, la vista previa termina, y el registro lo indica.

Una vista previa de puerto también se sondea una vez justo después del arranque,
para que su insignia `online` u `offline` esté al día. El registro del relay
nombra una vista previa por un hash corto, nunca por su token. Consulta también
[Lo que conserva y lo que pierde un reinicio](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#survives).

<a id="websockets"></a>

### WebSockets

Una vista previa de puerto deja pasar las conexiones WebSocket bajo el mismo
prefijo, quitándolo como en cualquier petición, así que los sockets propios de
una app funcionan cuando el navegador se conecta a través del enlace de la vista
previa. Un servidor de desarrollo cuya recarga en caliente solo escucha bajo
su ruta base necesita el [proxy de prefijo](#re-prefix-proxy), que también
vuelve a poner el prefijo en las actualizaciones a WebSocket. Una vista previa estática, y un enlace desconocido o cerrado, responden
a una petición WebSocket con 404. Si la app responde al upgrade con una respuesta
normal, el navegador recibe ese estado. Si la app no está en marcha, 502.

<a id="keep-in-mind"></a>

## Lo que hay que tener en cuenta

- **Las vistas previas comparten origen entre ellas.** Las cookies se acotan a la
  ruta de cada vista previa y los tokens no se pueden adivinar, pero dos vistas
  previas no están tan separadas entre sí como lo está cada una del relay.
- **Solo tu propia máquina, por defecto.** Una vista previa de puerto solo puede
  apuntar a direcciones de loopback, más los hosts de
  `previews.allowedTargetHosts`. Los propios puertos del relay siempre se
  rechazan, ya que publicar uno pondría la página de inicio de sesión del relay
  en el nombre de host público.
- **El relay no ejecuta la app.** Nunca arranca ni reinicia un servidor de
  desarrollo. Si el servidor se detiene, la tarjeta pasa a `offline`.

<a id="by-provider"></a>

## Por proveedor

Las vistas previas se ven igual en todos los proveedores; solo cambia la forma en
que publica un agente, como muestra la
[página de referencia](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#by-provider).
`/preview` y **Settings → Previews** funcionan con todos ellos.

<a id="troubleshooting"></a>

## Solución de problemas

| Lo que ves | Causa y solución |
|---|---|
| El agente o la API responde `Preview lane is disabled` o `Preview lane failed its startup checks` (503) | La lane está desactivada o se negó a arrancar. Lee las líneas `PREVIEW LANE disabled` del registro del relay, corrige `previews` y reinicia el relay. Consulta [Cuando la lane se niega a arrancar](#interlocks). |
| El enlace muestra una página `Preview upstream unreachable` (502) | Nada escucha en el puerto, o la conexión falló. Vuelve a arrancar el servidor de desarrollo en el mismo puerto y recarga; el enlace sigue siendo válido. |
| Faltan recursos o la página sale en blanco, y las peticiones de `/assets/...` reciben `No such preview` (404) | La app escribe rutas absolutas desde la raíz. Haz que emita URL relativas o con prefijo ([regla](#base-path)). |
| La página se carga en bucle, o la app responde 404 a todas las peticiones o con una nota sobre una «public base URL» | La app espera el prefijo en cada petición, pero el proxy lo quita ([lo que no funciona](#frameworks-not)). Publica una compilación como carpeta, o pon el [proxy de prefijo](#re-prefix-proxy) delante del servidor de desarrollo. |
| `No such preview` en todo el enlace | El enlace es desconocido o está cerrado, su conversación se eliminó, o un reinicio determinó que ya no es válido ([después de un reinicio](#restart)). Vuelve a publicar. |
| Una vista previa aparece como no servida (`unverified`) | El relay no pudo comprobarla al arrancar. Se vuelve a comprobar cada 15 segundos; publicar de nuevo el mismo destino en su conversación la recupera al instante. |
| El enlace no se abre en absoluto | El proxy frontal o el DNS no están configurados, o el listener no pudo escuchar en su puerto (`PREVIEW LANE failed to bind` en el registro). |
| La tarjeta dice `offline` | El servidor de desarrollo ha dejado de responder. Vuelve a arrancarlo en el mismo puerto. |
| `Too many live previews (max 8, set in Settings → Previews); previews stay until closed. Oldest: …` (429) | Cierra una en **Settings → Previews**, con `/preview close` o con `DELETE /api/previews/<token>`; un agente puede cerrar las de su propia conversación con la acción `close` de la herramienta; o sube **Maximum live previews**. |
| `No new previews: the maximum number of live previews is set to 0, so previews are switched off.` (429) | <kbd>Nuevo en 0.9.32</kbd> **Maximum live previews** está en 0, o `previews.maxLive` es `0` y el control deslizante nunca se guardó. Sube el control deslizante en **Settings → Previews**. |
| `Port <n> belongs to the relay and cannot be previewed` (400) | Diste el puerto del relay, su puerto de CLI o el puerto de vistas previas. Publica el puerto del servidor de desarrollo. |
| `Target port must be between 1024 and 65535` (400) | Usa un puerto más alto. |
| `Target host ... is not loopback and not in previews.allowedTargetHosts` (400) | Añade el host a `previews.allowedTargetHosts`. |
| `dir must live inside the workspace root (...)`, `Directory not found: ...` o `Not a directory: ...` (400) | La carpeta debe existir y estar dentro de la carpeta de trabajo de la conversación. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/files/previews/">oar.sh/es/docs/files/previews/</a>. Los cambios hechos aquí se sobrescriben.</sub>
