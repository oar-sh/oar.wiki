<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/preview) · [Deutsch](https://github.com/oar-sh/oar/wiki/preview-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/preview-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Con `preview` un agente pone algo con interfaz web en un enlace público, para
que lo abras desde tu teléfono o se lo envíes a alguien: un servidor de
desarrollo que escucha en un puerto de la máquina del relay, o una carpeta de
archivos sin más. También puede listar y cerrar las vistas previas de su propia
conversación.

Pídelo con palabras normales: «arranca el servidor de desarrollo y dame un
enlace», «enséñame el sitio compilado». Al agente se le indica que use la
herramienta siempre que quieras ver, probar o compartir una interfaz web, y que
nunca te mande a `localhost`.

> [!WARNING]
> **Un enlace de vista previa es público**
>
> Cualquiera que tenga el enlace puede abrir la app sin iniciar sesión. El token
> del enlace es la única protección. Al agente se le indica que lo diga cuando te
> dé un enlace. Cierra una vista previa cuando termines con ella.

<a id="what-you-see"></a>

## Lo que ves

- Una tarjeta de la vista previa en el [panel de tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) de la conversación, con
  **Open** (Abrir), **Copy link** (Copiar enlace) y **Close** (Cerrar).
- Una tarjeta de enlace en la transcripción, en la respuesta en la que el agente
  la publicó. Muestra una insignia `closed` en cuanto la vista previa deja de
  existir. Una vista compartida de la conversación muestra solo la etiqueta de la
  tarjeta, nunca el enlace.
- Todas las vistas previas del relay, de todas las conversaciones, en **Settings →
  Previews** (Ajustes → Vistas previas), cada una con un botón para cerrarla.
- Una insignia `offline` en la tarjeta cuando el servidor de desarrollo que hay
  detrás de una vista previa de puerto deja de responder. El enlace sigue
  registrado: arranca el servidor de nuevo en el mismo puerto y el mismo enlace
  vuelve a funcionar.

Puedes hacer lo mismo sin agente escribiendo `/preview` en el [área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#slash):

```text
/preview 5173 web app        publish a port
/preview ./dist built site   publish a folder
/preview list                list the previews
/preview close               close one
```

<a id="setup"></a>

## Configurarlo

Las [vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) están desactivadas hasta que el operador del relay las configura. Necesitan un
nombre de host propio, distinto del del relay, para que una app en vista previa
nunca pueda llegar al propio relay. Tres cosas:

1. Un nombre de host que controles y que se distinga del del relay por el
   nombre, no solo por el puerto.
2. Un proxy frontal (Caddy, un Cloudflare Tunnel, …) que dirija ese nombre de
   host al puerto de las vistas previas.
3. Un bloque `previews` en el [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) del relay:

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

Los agentes tienen la herramienta tanto si esto está hecho como si no. Sin ello,
una llamada `create` vuelve con el motivo, y al agente se le indica que te lo
transmita: el arreglo le corresponde al operador.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | |
|---|---|
| Claude, Claude API <kbd>Nuevo en 0.9.18</kbd>, DeepSeek <kbd>Nuevo en 0.9.17</kbd>, Cursor | tiene la herramienta `preview` |
| Grok | tiene la herramienta `preview`, a través del servidor MCP de OAR <kbd>Nuevo en 0.9.4</kbd> |
| GitHub Copilot y OpenAI | sin herramienta. Mientras las vistas previas estén configuradas, al agente se le explica cómo llamar a la API de vistas previas del relay, con las mismas reglas y con su conversación ya escrita en las llamadas. Lo que ves es lo mismo. |
| Claude Cloud | ninguna: una sesión en la nube se ejecuta en un sandbox en Anthropic, y no hay ningún puerto ni carpeta de tu máquina que publicar |

<a id="actions"></a>

## Acciones

| Acción | Qué hace | Parámetros |
|---|---|---|
| [`create`](#create) | publica un puerto o una carpeta | `port` o `dir`, opcionalmente `label` |
| [`list`](#list) | lista las vistas previas de esta conversación | |
| [`close`](#close) | cierra una de las vistas previas de esta conversación | `token`, opcional cuando la conversación tiene exactamente una |

Un resultado es JSON con `"ok": true`, o con `"ok": false` y un texto en
`error`. La herramienta nunca falla de otra manera; un parámetro incorrecto
vuelve como un `error` que el agente puede leer.

<a id="create"></a>

### `create`

Publica o un puerto o una carpeta, nunca ambos en una misma llamada.
<kbd>Nuevo en 0.9.11</kbd> Publicar de nuevo el mismo puerto o la misma carpeta en la misma
conversación devuelve la vista previa que ya está activa, con el mismo enlace y
la etiqueta sin cambios; el resultado dice entonces `"existing": true`.

| Parámetro | Tipo | |
|---|---|---|
| `port` | 1024–65535 | el puerto local de un servidor de desarrollo |
| `dir` | ruta | una carpeta que se sirve como archivos sin más: absoluta, o relativa a la carpeta de trabajo de la conversación |
| `label` | texto, hasta 120 caracteres | el nombre en la tarjeta de la vista previa |

<a id="create-port"></a>

#### Un servidor de desarrollo (`port`)

El relay reenvía las peticiones a un servidor que escucha en ese puerto. No
arranca, vigila ni reinicia ese servidor; eso sigue siendo una tarea en segundo
plano normal del agente, con su propio botón de detener.

Cada vista previa vive bajo su propia ruta en el nombre de host de las vistas
previas. El navegador pide `/test_<token>/…`; el relay quita ese prefijo antes
de reenviar la petición y le comunica el prefijo a la app en
`X-Forwarded-Prefix`. No reescribe las páginas. Así que una app funciona cuando
los enlaces y las direcciones de recursos que envía son relativos o llevan el
prefijo, mientras responde a peticiones sin el prefijo. Una app que pide
`/assets/app.js` desde la raíz del host no lo encontrará.

Por eso al agente se le indica que llame a `create` **primero** y lea el
`basePath` del resultado antes de arrancar el servidor de desarrollo.

<kbd>Nuevo en 0.9.44</kbd> La propia descripción de la herramienta dice lo que hace el
proxy: quita el prefijo antes de reenviar una petición, así que un servidor
de desarrollo configurado para esperar el prefijo en cada petición nunca
coincide. Antes de 0.9.44 sugería arrancar el servidor con la ruta base
configurada, como Vite `--base`, Next.js `basePath` o un prefijo de montaje
de Express, lo que no encaja.
[Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#base-path) muestra lo que sí encaja:
una compilación publicada como carpeta, para Vite y como exportación
estática de Next.js; los servidores de desarrollo de Vite y Next.js detrás de
un pequeño proxy que vuelve a poner el prefijo; y Express con sus rutas en
`/`.

```json
{ "action": "create", "port": 5173, "label": "web app" }
```

```json
{
  "ok": true,
  "existing": false,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "token": "0123456789abcdef0123456789abcdef",
  "mode": "port",
  "hint": "Serve the app under /test_0123456789abcdef0123456789abcdef/ (the proxy strips the prefix and sends X-Forwarded-Prefix). Bind the dev server to 127.0.0.1, not 0.0.0.0: the relay's proxy reaches it there and nothing else should. Tell the user the URL and that the link is public."
}
```

<kbd>Nuevo en 0.9.17</kbd> El `hint` también le indica al agente que vincule el servidor de
desarrollo a `127.0.0.1`, no a `0.0.0.0`: el proxy del relay llega a él ahí, y
nada más debería hacerlo. Solo las sesiones con la herramienta `preview` reciben
esta línea (consulta [Por proveedor](#by-provider)). Los agentes a los que se
les enseña la API de vistas previas en lugar de la herramienta no la reciben:
GitHub Copilot y OpenAI, y Grok cuando el relay se ejecuta con
`OAR_MCP_SERVER=0`.

<a id="create-dir"></a>

#### Una carpeta (`dir`)

El relay sirve él mismo los archivos de la carpeta. No tiene que ejecutarse
nada: va bien para el resultado de una compilación, una maqueta, un único
archivo HTML o un informe de cobertura.

- La carpeta tiene que estar dentro de la carpeta de trabajo de la conversación.
  Esto se vuelve a comprobar en cada petición, así que un enlace no puede
  hacerse apuntar fuera más tarde.
- Los archivos y carpetas cuyo nombre empieza por un punto (`.git`, `.env`)
  nunca se sirven, y tampoco los archivos de claves (`*.pem`, `*.key`,
  `id_rsa…`).
- Para la ruta de una carpeta se sirve `index.html`.
- Las rutas relativas de recursos funcionan tal cual, y también las rutas que
  llevan el prefijo (`/test_<token>/assets/app.js`). Las rutas desde la raíz
  del host sin él (`/assets/app.js`) no. Así que una compilación hecha con el
  prefijo como base encaja: consulta
  [Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#frameworks).
- No hay conexiones WebSocket.

```json
{ "action": "create", "dir": "./dist", "label": "built site" }
```

El resultado tiene los mismos campos, con `"mode": "static"`.

<a id="list"></a>

### `list`

Lista las vistas previas de la propia conversación del agente, con `token`,
`label`, `url`, `target` (la carpeta, o `localhost:<port>`), `online` y la
conversación. <kbd>Nuevo en 0.9.14</kbd> Antes de 0.9.14 la lista abarcaba todas las vistas
previas del relay; el token de una vista previa es su única protección, así que
ahora un agente solo ve las suyas. La lista de todo el relay es tuya, en
**Settings → Previews** y con `/preview list`. Una vista previa que el relay no
pudo comprobar tras un reinicio lleva `"unverified": true`
y no se sirve hasta que la comprobación responde (consulta
[Después de un reinicio del relay](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#restart)).

```json
{ "action": "list" }
```

```json
{
  "ok": true,
  "enabled": true,
  "previews": [
    { "token": "0123456789abcdef0123456789abcdef", "label": "web app", "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/", "target": "localhost:5173", "online": true, "conversationId": "3f9c…" }
  ]
}
```

<a id="close"></a>

### `close`

Cierra el enlace. Un servidor de desarrollo que haya detrás sigue ejecutándose.

| Parámetro | Tipo | |
|---|---|---|
| `token` | 32 caracteres hexadecimales | el `token` de `create` o `list`. Se puede omitir cuando la conversación tiene exactamente una vista previa. |

Sin `token` y con varias vistas previas en la conversación, la llamada vuelve
con un `error` y la lista entre la que elegir.

<kbd>Nuevo en 0.9.14</kbd> Un agente solo cierra las vistas previas de su propia
conversación. El token de la vista previa de otra conversación se rechaza:

```json
{ "ok": false, "error": "This preview belongs to another conversation; a conversation can close only its own previews. The owner can close it in Settings → Previews." }
```

```json
{ "action": "close", "token": "0123456789abcdef0123456789abcdef" }
```

```json
{ "ok": true, "closed": { "token": "0123456789abcdef0123456789abcdef", "label": "web app" } }
```

<a id="limits"></a>

## Límites

| Límite | Valor |
|---|---|
| Vistas previas a la vez, en todo el relay | 8, o <kbd>Nuevo en 0.9.32</kbd> el valor de **Maximum live previews** (Máximo de vistas previas en vivo) en **Settings → Previews**, de 0 a 128 (hasta que se guarda, `previews.maxLive`). Con 0 se rechaza toda publicación |
| Qué vistas previas puede listar y cerrar un agente | las de su propia conversación <kbd>Nuevo en 0.9.14</kbd> |
| Puerto | 1024–65535, y nunca uno de los puertos del propio relay |
| Adónde puede apuntar una vista previa de puerto | a la propia máquina del relay (loopback), más los hosts que el operador liste en `previews.allowedTargetHosts` |
| Adónde puede apuntar una vista previa de carpeta | dentro de la carpeta de trabajo de la conversación |
| Duración | hasta que se cierra o se elimina su conversación. <kbd>Nuevo en 0.9.11</kbd> Sobrevive a un reinicio del relay; una vista previa de puerto termina cuando la máquina se reinicia, una de carpeta cuando su carpeta sale de la carpeta de trabajo. Una vista previa no caduca por sí sola. |
| Etiqueta | 120 caracteres |

Las vistas previas se mantienen separadas del relay: se sirven en un puerto
aparte, bajo un nombre de host aparte, donde no existe ninguna de las páginas ni
la API del propio relay. Las vistas previas comparten ese nombre de host entre
ellas, cada una bajo su propia ruta.

> [!NOTE]
> **El alcance por conversación no es un muro**
>
> El relay limita una petición de vista previa a la conversación que nombra, en la
> consulta `conversationId` o en la cabecera de conversación que envían todos los
> workers de sesión y el servidor MCP de OAR. <kbd>Nuevo en 0.9.27</kbd> Un agente llama con
> el token de agente de su sesión (`OAR_AGENT_TOKEN`), que está ligado a su
> conversación, así que el relay toma el alcance del token, no de la petición:
> sin una conversación nombrada, lista, publica y cierra solo las vistas previas
> de esa conversación, y nombrar otra recibe `403 AUTH_PERSON_REQUIRED`. El token
> de agente `cli` de `oar agent-token` no recibe ninguna vista previa.
> <kbd>Nuevo en 0.9.46</kbd> Una sesión cuya herramienta preview está desactivada en su
> [selección de herramientas](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#tools) recibe
> `403 TOOL_DISABLED`, leído de nuevo en cada petición; tus propias llamadas no
> se ven afectadas. Solo el token del relay y tu navegador con sesión iniciada ven todas las vistas
> previas. Esto mantiene separadas las herramientas de los agentes; no es un muro
> frente a un agente que se propone actuar como otra sesión. Consulta
> [Límites de esta protección](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#not-closed).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/agent-tools/preview/">oar.sh/es/docs/reference/agent-tools/preview/</a>. Los cambios hechos aquí se sobrescriben.</sub>
