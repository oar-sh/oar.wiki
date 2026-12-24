<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Security) · [Deutsch](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un relay tiene una sola persona que responde por él: tú. Desde 0.9.27, todo lo
demás que habla con el relay tiene una credencial propia con menos alcance. Los
agentes reciben un token propio, cada navegador guarda una sesión en lugar del
token del relay y los relays emparejados inician sesión con claves. Esta página
explica qué puede hacer cada uno, qué ves en **Settings → Security** (Ajustes →
Seguridad) y qué sigue abierto. Para saber qué expone un relay en general,
consulta el [Resumen de seguridad](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29).

<a id="credentials"></a>

## Quién tiene qué

| Credencial | Quién la tiene | Qué abre |
|---|---|---|
| El token del relay | Tú, en tu gestor de contraseñas. El relay solo guarda su hash | Todo. Con él inicias sesión en un navegador y emparejas relays |
| Una sesión del navegador | Cada navegador con sesión iniciada, en su cookie, con una clave de comprobación en el almacenamiento de la página | Lo que puedes hacer en la interfaz web |
| Un token de agente | Cada sesión (`OAR_AGENT_TOKEN`) y el comando `oar` | Las rutas que necesitan los agentes, ninguna de las tuyas |
| Una clave de relay | Un relay emparejado, una clave por sentido | Solo las rutas por las que los relays se llaman entre sí |
| Un enlace de inicio de sesión | Quien lo reciba de ti, una vez, durante 10 minutos | Una sesión del navegador nueva |
| <kbd>Nuevo en 0.9.39</kbd> Una clave de vínculo con el navegador | Una [extensión de navegador vinculada](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29), en la máquina del relay. El relay guarda solo su hash | El socket de la extensión, nada más |

<a id="agent-tokens"></a>

## Qué pueden hacer los agentes y qué es tuyo

El entorno de cada sesión recibe `OAR_AGENT_TOKEN`, un token ligado a la
conversación de esa sesión. Con él llaman al relay el worker de la sesión, su
CLI y sus herramientas, y las herramientas de agente propias de OAR. Los agentes
ya no encuentran el token del relay en ninguna parte: ni en el entorno, ni en la
línea de comandos, ni en `config.json`, ni en los registros, ni en una
transcripción.

Un token de agente puede:

- leer sesiones, ajustes y consumo;
- <kbd>Nuevo en 0.9.47</kbd> enviar un prompt a una sesión solo mediante `relay_tool`
  `send` (consulta [Prompts de agentes y scripts](#prompts));
- <kbd>Nuevo en 0.9.47</kbd> solo para su propia sesión y las sesiones que inició:
  detener un turn, un sub-agente o una tarea en segundo plano, archivarla,
  compactarla, relanzarla y renombrarla, cambiar su raíz de workspace o su
  borrador, y moverla a un [grupo](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) existente
  o sacarla de uno. En cualquier otra sesión, esto responde 403 y no cambia
  nada: `AUTH_RELAY_TOOL_REQUIRED` nombra la acción de `relay_tool` que lo
  hace con la regla para los agentes (`update_session`, `archive`, `stop`), y
  el resto es tuyo;
- ejecutar sus propios turns;
- <kbd>Nuevo en 0.9.46</kbd> cambiar el modo, el modelo, el effort, la ventana de
  compactación automática o el thinking de una sesión solo mediante
  `relay_tool` `update_session`, con la regla para los agentes: la ruta que
  usa el área de redacción responde a un token de agente con 403
  `AUTH_RELAY_TOOL_REQUIRED`;
- mostrar sus propias tarjetas de pregunta y de plan;
- <kbd>Nuevo en 0.9.47</kbd> escribirte en Telegram con `relay_tool` `notify`, solo a
  través de los [bots vinculados a su propia sesión](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29#notify),
  como mucho 10 mensajes por sesión en una hora (429
  `NOTIFY_RATE_LIMITED`). Una sesión archivada o de importación se rechaza.
  Qué envía cada enlace es solo ajuste tuyo;
- usar [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29), los eventos
  del relay y las programaciones;
- usar archivos, unidades, git y archivos subidos, y las
  [vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) de su propia conversación;
- <kbd>Nuevo en 0.9.34</kbd> mediante `relay_tool`, crear un grupo nuevo solo con tu
  [permiso](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups);
- [poner en cola un reinicio del relay](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#queued)
  con un motivo, y cancelarlo.

Esto es solo tuyo, y un token de agente recibe `403 AUTH_PERSON_REQUIRED`:

- **responder o descartar cualquier tarjeta de pregunta**, incluida una normal
  de otra conversación, un [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check),
  una tarjeta de aprobación o una tarjeta de plan. `answer_question` de
  `relay_tool` dice *Only the person can answer questions; ask them in the relay
  UI*;
- la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox);
- los ajustes, los inicios de sesión en proveedores, los emparejamientos, los
  dispositivos push y los enlaces compartidos;
- eliminar una sesión, y crear, renombrar o eliminar grupos;
- un reinicio inmediato, un apagado simple, las actualizaciones y las
  instalaciones;
- la conexión en vivo de la interfaz web.

El token de una sesión actúa solo para esa sesión: `relay_tool` rechaza una
llamada para otra conversación (`AUTH_CONVERSATION_MISMATCH`), y un agente solo
inicia sesiones nuevas mediante `create_session` de `relay_tool`, donde se
aplican tu **Allow** (Permitir) y el límite de sesiones. Cuando un agente fija
`owner_approved`, el relay lo ignora.

Los scripts que ejecutas en el host del relay usan los mismos tokens: dentro de
una sesión, `Authorization: Bearer $OAR_AGENT_TOKEN`; fuera de una,
[`oar agent-token`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#agent-token) imprime un token.
Ninguno de los dos es el token del relay. Un script que no envía ningún token
recibe `401` *The relay token is no longer in the config; use OAR_AGENT_TOKEN*.

<a id="prompts"></a>

### Prompts de agentes y scripts <kbd>Nuevo en 0.9.47</kbd>

Un agente envía un prompt a una sesión solo mediante `relay_tool` `send` (relay
"this" y el id de la sesión), donde se aplican la protección contra bucles, los
límites de saltos y de frecuencia, la tarjeta del modo ask y la comprobación
del modelo. Un `POST /api/message` directo con un token de agente, y un cambio
de facturación con un mensaje, responden `403
AUTH_RELAY_TOOL_REQUIRED` antes de que se guarde, cambie o desarchive nada:
para cualquier sesión, incluida la del propio agente, y para el token que
imprime `oar agent-token`. Un mensaje `cd …` a una sesión que no es la del
propio agente ni una que él inició se rechaza del mismo modo.

Un script en el host del relay también puede usar `relay_tool`: el token de
`oar agent-token` en `POST /api/remote-relays/tool` con
`{ "conversationId": "<the session it acts for>", "action": "send", "args": { "relay": "this", "session": "<the target>", "text": "…" } }`.
Esto funciona mientras **Agents may start and use sessions on this relay** está
activado.

**Direct prompts from host scripts** (Prompts directos desde scripts del host)
en **Settings → Security** (Ajustes → Seguridad), desactivado por defecto,
permite que ese token, y ningún token de sesión, envíe un prompt a una sesión
con el propio `POST /api/message`. Un prompt así se salta la protección contra
bucles, los límites de saltos y de frecuencia, la tarjeta del modo ask y la
comprobación del modelo. Se pone en cola tal como está la sesión: un modelo,
effort, modo, proveedor o facturación distintos de los de la sesión, un nivel
de contexto u opciones de imagen responden `409
HOST_SCRIPT_SEND_CHANGE`, una sesión archivada `409 HOST_SCRIPT_SEND_ARCHIVED`,
y no se guarda nada. Una sesión ocupada lo recibe como recibe un prompt tuyo.
El relay lee el interruptor en cada envío, así que un cambio se aplica al
momento; solo tú puedes verlo o cambiarlo. Mientras está activado, cualquier
proceso del host que pueda ejecutar `oar agent-token` puede enviar prompts a
tus sesiones, entre ellos un agente con un shell.

<a id="browser-sessions"></a>

## Sesiones del navegador

Al iniciar sesión, el token del relay se canjea una vez, en el cuadro de inicio
de sesión o mediante una dirección de inicio de sesión, por una sesión de ese
navegador. A partir de ahí, la cookie del navegador guarda la sesión, nunca el
token, y el relay solo guarda un hash de ella.

- **Duración.** Una sesión dura 30 días desde su último uso y 400 días como
  máximo. El relay guarda 50 como máximo; una nueva desplaza a la que lleva más
  tiempo sin usarse.
- **La clave de comprobación.** Al iniciar sesión, la página recibe también un segundo
  secreto, que guarda en su propio almacenamiento y envía con cada solicitud. Un
  navegador envía la cookie del relay a todos los puertos del host del relay,
  así que un servidor de desarrollo que un agente ejecute allí la recibe cuando
  abres ese servidor. Sin la clave de comprobación, la cookie no abre nada salvo los
  adjuntos, las imágenes generadas y el contenido multimedia que un navegador
  carga por sí solo (consulta [Límites de esta protección](#not-closed)). Borrar
  los datos del sitio en el navegador elimina la clave: ese navegador vuelve a
  iniciar sesión.
- **La clave se queda con el relay.** La página envía la clave de comprobación
  solo a la dirección propia del relay, puerto incluido, bajo `/api/`. Una
  imagen que un agente pone en una respuesta desde otra dirección, incluido
  otro puerto del host del relay, nunca la recibe, y no tiene 🖍️ en el visor.
- **Archivos por ruta.** Un archivo que la página abre por su ruta (una imagen,
  un vídeo, una descarga, un PDF en una pestaña nueva) lleva un permiso de
  archivo, `k`, en su dirección. La página lo pide con su clave de
  comprobación. Abre ese único archivo, solo junto con la cookie de este
  navegador, durante 10 minutos como máximo, y la página lo renueva cuando
  hace falta, así que un vídeo largo sigue reproduciéndose. Un enlace de
  archivo copiado fuera de la página deja de funcionar después. Un `k` erróneo
  o caducado recibe `403
  AUTH_FILE_CAPABILITY`, la misma respuesta sea cual sea la ruta, así que no
  revela nada sobre los archivos.
- **Las direcciones multimedia llevan una etiqueta.** La [galería
  multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery) entrega cada dirección con una
  etiqueta `t`; una dirección multimedia sin su etiqueta recibe `404`, la pida
  quien la pida, así que una cookie copiada no puede recorrer el contenido
  multimedia. La etiqueta no caduca, pero cuando se sustituye
  `relay-secrets.json`, las direcciones multimedia antiguas dejan de funcionar
  y la galería entrega otras nuevas.
- **Los navegadores de antes de 0.9.27** guardan el token en su cookie. Esa
  cookie ya no abre nada: cuando la página arranca, la canjea una vez por una
  sesión y su clave de comprobación, sin el cuadro de inicio de sesión. Una
  pestaña que quedó abierta desde antes de la actualización ejecuta la página
  antigua y necesita recargarse una vez.
- **Sesión cerrada.** Un navegador cuya sesión ya no vale muestra *This browser
  was signed out* en su página de inicio de sesión; una notificación que
  respondes desde él dice *Signed out, open OAR*.
- **Los scripts no crean sesiones.** Una solicitud con el token del relay en una
  cabecera `Authorization` actúa como tú sin sesión y nunca añade un navegador a
  la lista.

<a id="settings"></a>

### Settings → Security

**Settings → Security** trata de quién puede usar este relay. Ni los agentes ni
los relays emparejados pueden abrirlo.

- **Browsers signed in** (Navegadores con sesión iniciada) lista cada navegador
  con una sesión aquí, este primero y marcado *this browser* (este navegador):
  su nombre, sacado del navegador y el sistema que indicó hasta que lo cambies
  con **Rename** (Renombrar); cuándo y cómo inició sesión (el token del
  relay, un enlace de inicio de sesión, la terminal o traspasado de antes de las
  sesiones), cuándo se vio por última vez y su última dirección. Un navegador
  cuya última solicitud llegó al relay desde su propio host a través de un
  proxy o un túnel allí muestra *this host (forwarded for …)* (este host,
  reenviado para …), con la dirección reenviada entre paréntesis.
- **Sign out** (Cerrar sesión) en una fila termina al instante la sesión de ese
  navegador, cierra su conexión en vivo y detiene sus notificaciones push.
  **Sign out all other browsers** (Cerrar sesión en todos los demás navegadores)
  deja solo este; **Sign out this browser** (Cerrar sesión en este navegador)
  muestra aquí el cuadro de inicio de sesión. Cada uno pregunta antes.

<a id="new-signins"></a>

### Avisos de nuevos inicios de sesión

Cuando un navegador inicia sesión con el token del relay, un enlace de inicio de
sesión o la terminal, todos los demás navegadores con sesión iniciada reciben un
aviso antes de que el inicio de sesión se complete:

- una sola fila en el banner bajo la cabecera, sean cuantos sean: *New
  browser signed in: <name>, <address>, via …*, con **Sign it out** (Cerrar su
  sesión) y **Got it** (Entendido), o *3 new browsers signed in (latest: …)*.
  **Show all** (Mostrar todo) abre la lista sobre la conversación, cada
  navegador con cómo y cuándo inició sesión y **Sign it out**; un solo
  **Got it** los descarta todos;
- una notificación push *New browser signed in*, también mientras un dispositivo
  tiene la app abierta, a cada dispositivo que tenga una sesión distinta de la
  nueva. Tiene una acción **Sign it out**, y un toque abre **Settings →
  Security**. Varias en 5 minutos se sustituyen entre sí. El interruptor es
  **A new browser signed in** (Un navegador nuevo inició sesión) en
  [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) (Ajustes →
  Notificaciones).

Un inicio de sesión que llega al relay desde su propio host a través de un
proxy o un túnel allí muestra *this host* (este host), con la dirección
reenviada entre paréntesis, nunca esa dirección sola.

El relay guarda los avisos 7 días. Cada navegador los descarta solo para sí
mismo, así que una sesión nueva no puede ocultar a los demás su propio inicio de
sesión. Un navegador que vuelve a iniciar sesión ve de nuevo los avisos de los
últimos 7 días, incluidos los que había descartado. El aviso de un inicio de
sesión desde la terminal se mantiene mientras ese navegador tenga la sesión
iniciada, por muchos inicios de sesión que vengan después.

<a id="another-device"></a>

## Iniciar sesión en otro dispositivo

Ya no hace falta escribir el token del relay en un teléfono.

1. En un navegador con sesión iniciada, abre **Settings → Security → Sign in
   another device** (Ajustes → Seguridad → Iniciar sesión en otro dispositivo)
   y pulsa **Make a sign-in link** (Crear un enlace de inicio de sesión).
2. Abre el enlace en el otro dispositivo, o pulsa **Show QR code** (Mostrar el
   código QR) y escanéalo con la cámara de ese dispositivo.

El enlace (`…/?signin=…`) inicia sesión en un navegador, una vez, en un plazo de
10 minutos. La pestaña muestra cuánto tiempo le queda. Quien lo abra primero
inicia sesión, así que muéstralo o envíalo solo donde nadie más que tú pueda
verlo. El código QR se oculta de nuevo al cabo de un minuto, cuando sales de la
página o cierras los ajustes, en cuanto el enlace se usa o caduca, y con
**Hide QR code** (Ocultar el código QR). Un enlace nuevo anula el anterior, y un
reinicio del relay también lo anula.

En el host del relay, [`oar url --sign-in`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#url)
imprime en una terminal un enlace así y su código QR, para la dirección a la que
llega un teléfono. El relay crea como máximo 3 de estos en 10 minutos, y uno
nuevo sustituye al anterior, que deja de funcionar; el comando lo indica. La
lista de navegadores dice *from the terminal (oar url --sign-in)* para un
navegador que inició sesión de esta forma.

Dos relays a los que se llega con el mismo nombre de host y distintos puertos
(`host:3333`, `host:3334`) comparten una cookie de inicio de sesión en un
navegador y se cierran la sesión el uno al otro. Da a cada uno su propio nombre
de host.

<a id="relay-token"></a>

## El token del relay

El token del relay es la credencial de la persona: guárdalo en tu gestor de
contraseñas. El relay solo guarda su hash, en `relay-secrets.json` en la carpeta
de datos; consulta
[Dónde están los secretos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#secrets). Los
tokens nuevos empiezan por `oaro1_`; un token de una versión anterior sigue
funcionando.

- **Se muestra una sola vez.** [`oar setup`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#setup)
  en una terminal muestra un token nuevo una vez, con un enlace de inicio de
  sesión y un código QR. Sin terminal (un servicio, un script, un agente) nada
  imprime un token, porque esa salida acaba en registros que los agentes pueden
  leer.
- **`oar url` no imprime ningún token.** El relay no puede: solo tiene el hash.
- **¿Lo perdiste?** Inicia sesión en otro dispositivo desde un navegador que
  siga con la sesión iniciada, o sustituye el token. Sin ningún navegador con
  sesión iniciada, ejecuta `oar setup --new-token` en una terminal en el host
  del relay.

<a id="rotate"></a>

### Generar un nuevo token del relay

**Settings → Security → Relay token** (Ajustes → Seguridad → Token del relay)
indica si hay un token fijado, que el relay solo guarda su hash, y cuándo se
creó o se sustituyó por última vez. **Generate new relay token** (Generar un
nuevo token del relay) pregunta antes, *The current token stops working at
once. Signed-in browsers stay signed in; agents keep working.*, y luego muestra
el token nuevo una vez:

- oculto hasta que pulsas **Show** (Mostrar), con **Save in password manager**
  (Guardar en el gestor de contraseñas), con el que tu gestor de contraseñas se
  ofrece a guardarlo con el nombre del relay, **Copy** (Copiar) y **Copy pairing
  link** (Copiar el enlace de emparejamiento);
- cuándo usó el token antiguo por última vez algo que no era una página del
  navegador, como un script o un relay emparejado más antiguo, y desde qué
  dirección;
- los relays emparejados que aún llaman con el token antiguo, cada uno con
  **Open there** (Abrir allí), que abre **Settings → Relays** (Ajustes → Relays)
  de ese relay con **Add a relay** (Añadir un relay) listo para el enlace de
  emparejamiento. Los relays que inician sesión con una clave siguen funcionando
  y no aparecen en la lista.

Al cerrar el cuadro de diálogo, el token desaparece de la página. Borra el
portapapeles después de pegarlo: el historial del portapapeles lo conserva.

Qué cambia al instante: el token antiguo deja de funcionar. Los navegadores con
sesión iniciada la conservan, los agentes, sus tokens y los workers de sesión
siguen trabajando, y los relays emparejados con clave siguen funcionando. Un
script que enviaba el token antiguo necesita el nuevo o, mejor,
`OAR_AGENT_TOKEN`. En una terminal, `oar setup --new-token` hace lo mismo
después de que escribas `NEW`, y reinicia el relay.

Un relay que 0.9.26 o anterior arrancó mediante `oar copilot`, o uno arrancado
con un `--token` manual, conserva el token antiguo en la línea de comandos de su
supervisor hasta que se detiene y se arranca una vez. Hazlo antes de generar un
token nuevo; consulta las [notas de actualización](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-27).

<a id="banner"></a>

### El banner y el punto Recommended

Tras actualizar a 0.9.27, un banner bajo la cabecera dice *Your relay token was
readable by agents until this version. Generate a new one.* **Generate new
token** (Generar un nuevo token) abre el cuadro de diálogo anterior; **Dismiss**
(Descartar) lo oculta, una vez para todo el relay. Mientras se siga
recomendando un token nuevo después de descartar el banner, la pestaña
**Security** conserva un pequeño punto y la fila del token una etiqueta
*Recommended* (Recomendado), hasta que sustituyas el token.

El banner también dice *The relay token was changed outside OAR* cuando el token
cambió sin que lo hiciera el relay: un `authToken` vuelto a poner en
`config.json`, o un `relay-secrets.json` modificado. Descártalo si fuiste tú; si
no, genera un token nuevo. Solo lo muestra tu propia página con sesión iniciada,
nunca una vista compartida.

<a id="protected-files"></a>

## Archivos que el relay nunca sirve

Sea cual sea la credencial, incluido el token del relay, las rutas de archivos
de OAR nunca sirven ni cambian los archivos propios del relay:
`relay-secrets.json`, la base de datos (`oar.db` con sus archivos `-wal` y
`-shm`, sus copias de seguridad y una copia de seguridad que se esté
escribiendo) y `config.json`. Responden `403 FILE_PROTECTED`. El [explorador de
archivos](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#changes) no puede renombrarlos, moverlos ni
eliminarlos, ni tampoco una carpeta que contenga alguno, y la galería
multimedia nunca sirve uno que nombre un mensaje. Un enlace o un enlace duro a
uno de ellos también se rechaza. Esto los mantiene fuera solo de las rutas de
archivos: la propia shell de un agente aún puede leerlos (consulta
[Límites de esta protección](#not-closed)).

<a id="paired-relays"></a>

## Relays emparejados

Los [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) ya no guardan el
token del relay del otro. Con 0.9.27 o posterior en ambos, el emparejamiento usa
una vez el token del enlace de emparejamiento del otro relay para intercambiar
claves. A partir de ahí, cada relay inicia sesión en el otro con su propia
clave, que abre solo las rutas por las que los relays se llaman entre sí: nunca
ajustes, archivos, emparejamiento, la facturación de una sesión ni responder a
una tarjeta o a una pregunta por su propia ruta (`403
REMOTE_RELAY_PEER_SCOPE`). <kbd>Nuevo en 0.9.44</kbd> Tus respuestas desde la Inbox de un
relay emparejado llegan solo por su ruta de respuesta, comprobadas según el
tipo de tarjeta frente al nivel de este relay para ese relay: **prompt** (Leer
y enviar prompts) para preguntas, tarjetas de pregunta, tarjetas del plan y
mudanzas de proyectos, y **full** (Acceso total), fijado por el propietario de
este relay, para tarjetas de aprobación
y permisos de Claude Cloud. La llamada de un agente allí se rechaza, y un
Safety check nunca se responde allí. Sustituir el token
de un relay ya no rompe un emparejamiento con clave. Los relays emparejados
antes pasan a claves por sí solos en un minuto más o menos, una vez que ambos
ejecutan 0.9.27.

- **En ambos sentidos.** Con **Also add this relay there** (Añadir también este
  relay allí) marcado, cada relay recibe una clave del otro.
- **En un solo sentido.** Sin marcar, el token del enlace se usa solo para
  añadirlo, en memoria, y nunca se guarda. El otro relay da a este una clave
  solo entrante y lo lista como **Inbound only** (Solo entrante): nunca llama a
  este relay, y su **Remove** (Quitar) revoca la clave al instante. Aquí la
  fila dice **One way** (En un solo sentido).
- **El token mientras añades.** Con 0.9.27 en ambos, el token del enlace se
  mantiene solo en memoria mientras se añade el relay, y nunca se escribe en la
  base de datos en cuanto una clave funciona. Solo lo guarda una adición que
  termina sin una clave que funcione (un relay más antiguo, o un intercambio
  fallido), hasta que una clave funcione. Un token guardado y descartado así
  puede seguir legible en las páginas libres de la base de datos y en su
  `oar.db-wal` hasta que SQLite las reutilice; si eso te importa, sustituye el
  token de ese relay.
- **Re-pair** (Volver a emparejar) en **Settings → Relays** vuelve a
  intercambiar claves con un clic. Cuando nada de lo que tiene este relay
  funciona ya allí, o el otro relay es más antiguo, abre **Add a relay** con la
  dirección rellenada: pega el enlace de emparejamiento de ese relay y la
  entrada se actualiza en el sitio.
- **Renew key** (Renovar la clave) y **Revoke key** (Revocar la clave) actúan
  sobre un relay. Las claves se renuevan solas cada 30 días. Una clave
  revocada sigue anulada hasta que la renuevas, o hasta que ese relay se vuelve
  a añadir desde el enlace de emparejamiento de este relay, lo que le da de
  nuevo una clave que funciona. Solo quitar el relay *y* generar un nuevo token
  del relay lo dejan fuera para siempre.

<a id="origins"></a>

### Orígenes verificados y no verificados

Un prompt de un relay emparejado nombra al relay cuya clave inició la sesión,
con el nombre que le diste aquí, nunca con lo que la solicitud dice de sí misma.

- **Verificado.** Un prompt que llegó con una clave. Puede hacer lo que permitan
  los [límites](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#limits).
- **No verificado.** Un relay sin una clave confirmada aquí (un OAR anterior a
  0.9.27, o una clave aún no confirmada) sigue llegando a sus sesiones, pero su
  prompt muestra una etiqueta **claimed** (no verificado), el agente lee
  «(unverified)» en su línea de cabecera, y no abre nada: ni acceso a
  respuestas, ni margen de saltos, ni supresión de notificaciones push, ni
  preguntas ni vigilancias. Al agente que envía se le explica por qué. Los
  prompts guardados antes de 0.9.27 también se leen como no verificados.
- **Declaraciones rechazadas.** Una clave que dice ser otro relay se rechaza
  (`REMOTE_RELAY_ORIGIN_MISMATCH`), igual que cualquier otra credencial que dice
  ser un relay que tiene clave (`REMOTE_RELAY_PEER_KEY_REQUIRED`). Cada rechazo
  se registra y se cuenta en la fila de ese relay, *N refused claims since
  start*, y el primero de cada relay deja un aviso en la Inbox.
- **Una identidad cambiada queda retenida.** En cuanto un relay tiene clave, o
  este relay tiene una clave suya, su dirección y su id de relay quedan
  fijados. Si cambian, u otro relay responde en su dirección, sus claves se
  revocan, este relay no le envía nada de lo que guarda para él (la clave que
  dio a este relay, o un token) y no se emite nada nuevo hasta que pulses
  **Confirm** (Confirmar) en su fila. Volver a poner la dirección con la que
  recibió la clave levanta una retención que solo causó el cambio de
  dirección.

Las preguntas de un relay emparejado se responden en ese relay, con la sesión
iniciada allí. La Inbox las muestra en solo lectura con **Open there** y, para un
relay con 0.9.27, con botones de opción que abren la pregunta allí en una
ventana pequeña; consulta
[Preguntas y la Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox).
<kbd>Nuevo en 0.9.44</kbd> Cuando ese relay deja que este las responda, también se
responden en la Inbox de aquí; consulta [Tarjetas de un relay
emparejado](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#paired-answers).

<a id="browser-link"></a>

## Vínculo con el navegador <kbd>Nuevo en 0.9.39</kbd>

Una [extensión de navegador vinculada](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29)
tiene una clave propia, `oarb1_…`, que obtiene una vez a cambio de un código
de emparejamiento, `oarbc1_…`.

- **El código** vive solo en la memoria del relay, vale una vez, durante 10
  minutos, y uno nuevo sustituye al anterior.
- **La clave.** El relay guarda solo su SHA-256, y ese hash es una credencial
  en sí: el handshake del socket demuestra que se conoce, con un HMAC sobre un
  nonce nuevo en cada sentido. Por eso nunca se registra, se exporta ni lo
  devuelve ninguna ruta. La clave abre el socket de la extensión y nada más:
  ninguna ruta de la API la acepta.
- **Solo local.** El emparejamiento y el socket de la extensión responden solo
  a peticiones del propio host del relay que no haya reenviado ningún proxy ni
  túnel, nunca a través de los túneles, y solo desde el `Origin` propio de la
  extensión (`chrome-extension://<id>`), que el socket fija a un id de
  extensión vinculada. Los códigos y pruebas erróneos cuentan para un bloqueo
  propio, diez por minuto, no para el del token del relay.
- **Lo que alcanzan los agentes.** Los agentes llegan a un navegador solo con
  el ajuste **Agents may use linked browsers** (Los agentes pueden usar los
  navegadores vinculados) activado y tu permiso en una tarjeta. Ven solo las
  pestañas que compartes en la extensión, y actúan en una página, es decir,
  ejecutan código o navegan, solo en una pestaña que compartiste en modo
  debug; los agentes de un relay emparejado, solo cuando permites a ese relay
  usar tus navegadores vinculados.
- **La línea de auditoría.** El relay registra una línea por llamada, también
  las rechazadas: op, pestaña, vínculo, un id de conversación corto, el relay
  que llama y el código de la respuesta, nunca sus argumentos ni su resultado.
  Cada campo conserva solo letras, dígitos, `_`, `.`, `:` y `-`, así que nada
  que envíe un relay emparejado o la extensión puede empezar una línea propia.

<a id="pipelines"></a>

## Pipelines <kbd>Nuevo en 0.9.45</kbd>

Una [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29) ejecuta trabajo en el relay sin que sigas
cada paso, así que su alcance lo fijas tú, no los agentes que la usan.

- **Permisos por pipeline.** Un agente lee pipelines y ejecuciones
  libremente. Ejecutar o controlar una necesita tu **Allow** en su tarjeta: un
  *permiso de ejecución* la ejecuta tal cual, comandos de script incluidos, y
  no deja al agente cambiarlos; un *permiso de edición* le deja además
  cambiar lo que ejecutan los scripts, sin volver a preguntar. Un permiso
  termina con la sesión del agente. Crear una pipeline necesita el derecho de
  agente **Create pipelines** (Crear pipelines). Ver [El permiso de ejecución](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#grant).
- **Las esperas son tuyas.** Solo tú respondes a la puerta de aprobación de
  una ejecución, a la tarjeta de un paso fallido, a la de un elemento de un fan-out sin reintentos y a una tarjeta de límite de imágenes, en la tarjeta o en la pestaña Runs; un token de agente y un relay
  emparejado no pueden. **Allow** y **Raise** en una tarjeta de límite de
  imágenes solo cuentan cuando respondes en la página propia de este relay.
- **La carpeta de pipelines** limita dónde corre el trabajo de las
  pipelines: la carpeta de trabajo de un paso de script, la carpeta de
  trabajo de un ejecutor con marcadores y el archivo espejo deben estar dentro
  de ella, los enlaces que salen de ella se rechazan, y el relay nunca vuelve
  a la raíz del workspace cuando desaparece. Solo se limita la carpeta de
  trabajo: el programa de un script puede estar en cualquier sitio, y se
  ejecuta como el usuario del relay. Solo tú fijas la carpeta; los agentes y
  los relays emparejados no pueden ni leerla ni cambiarla. Ver
  [La carpeta de pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#folder).
- **Lo que recibe un script.** Un script se ejecuta sin shell, con una lista
  corta de las variables del relay (`PATH`, carpetas temporal y personal,
  configuración regional, `CUDA_*`, `NVIDIA_*`, algunos nombres del sistema)
  y sus propias rutas `OAR_*`; las claves de API y todo lo demás quedan
  fuera. Lo que inició termina con el paso.
- **Los secretos** de los pasos http se fijan en **Settings → Security →
  Secrets** (Ajustes → Seguridad → Secretos) y no se vuelven a mostrar. Sus
  valores nunca salen del relay, se sustituyen por `[secret NAME]` en salidas,
  errores y respuestas, y los agentes y los relays emparejados no pueden
  fijarlos, leerlos ni listarlos. Se guardan en la base de datos del relay tal
  cual, sin cifrar: protege la carpeta de datos como protegerías los propios
  tokens.
- **Relays emparejados.** *Read only* deja a los agentes del otro relay
  listar y leer pipelines y ejecuciones, *Read and prompt* además ejecutar y
  controlar ejecuciones, *Full* además editar pipelines; los permisos se les
  aplican igual. Las pipelines de un relay emparejado solo ejecutan aquí
  pasos de script, o llaman a las pipelines de este relay, cuando marcas
  **run pipeline scripts for it** (ejecutar scripts de pipelines para él) en
  su fila, con *Full* en ambos sentidos: *Full* para él aquí, y su permiso
  para este relay también *Full*. Un script así usa la carpeta de pipelines
  de este relay, y sus rechazos nombran este relay, no la ruta de la carpeta.
<a id="sensitive-files"></a>

## Ediciones de archivos sensibles

Las sesiones de Claude, Claude API y DeepSeek te preguntan antes de editar un
archivo que Claude Code marca como sensible, porque un cambio allí puede alterar
cómo se comporta git, una shell o una herramienta: los archivos de arranque de
la shell como `.bashrc`, `.npmrc` y cualquier cosa bajo `.git/` o `.claude/`,
entre otros. Una edición así espera en una tarjeta
[Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#sensitive-files) en todos los
modos del relay, *autopilot* incluido, con el archivo y el cambio completo, y
**Allow once** (Permitir una vez) y **Deny** (Denegar). Solo tú puedes
responderla: un token de agente y la clave de un relay emparejado se rechazan.
Nunca permite más que esa única edición, y una tarjeta sin responder deja el
archivo sin cambios. Un agente o un relay emparejado que vigila la sesión solo
recibe la primera línea fija de la tarjeta y la línea `File:`, nunca el cambio.

Leer un archivo así, o enviarlo a través del relay, no pregunta nada, y
tampoco lo hace un comando que lo escribe de una forma que Claude Code no
marca. La tarjeta es una comprobación de las ediciones del agente, no un
sandbox.

<a id="safe-folders"></a>

## Carpetas seguras <kbd>Nuevo en 0.9.46</kbd>

Claude Code pregunta a una persona antes de algunos comandos, como un
`rm -rf` de la carpeta de trabajo; OAR muestra esas preguntas como una
tarjeta [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check).
**Settings → Security → Safe folders** (Ajustes → Seguridad → Carpetas
seguras) lista carpetas en las que una pregunta así se ejecuta sin la tarjeta
cuando es un borrado y cada ruta que nombra está estrictamente por debajo de
una de ellas. Al principio no hay ninguna.

<a href="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-safe-folders.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-safe-folders.light.png?v=0.9.46" alt="Los ajustes de OAR en la pestaña Security, en Safe folders: dos carpetas en la lista, Agent worktrees en /home/dev/worktrees y /home/dev/scratch, cada una con Remove, y debajo el formulario Folder, Label y Add"></picture></a>

- **Quién las fija.** Solo tú. Un agente de este relay o de un relay
  emparejado lee estos ajustes sin la lista, y un cambio que venga de uno se
  rechaza (403) sin aplicar nada de él.
- **Qué carpetas.** Una ruta completa (en Windows con su unidad). Se rechaza
  al guardar: una ruta de red o de dispositivo, una ruta con un segmento
  `.git`, una raíz, tu carpeta personal o una carpeta que la contenga, y la
  carpeta de datos o de configuración del relay o una carpeta dentro o por
  encima de ellas.
- **Qué comandos.** Un único `rm` o `rmdir` simple (solo las opciones
  `-r -R -f -d -v`, `--recursive --force --dir`), o un único `Remove-Item` de
  PowerShell (también `rm`, `del`, `ri`, `rd`, `rmdir` en Windows) con
  exactamente una ruta y solo `-Recurse` y `-Force`. Ningún segundo comando,
  tubería, redirección, variable ni comodín. `git clean`, `find -delete` y
  `cmd /c` no están cubiertos.
- **Qué rutas.** Cada ruta debe ser absoluta, sin segmentos `.`, `..` ni
  `.git`, y debe estar estrictamente por debajo de una carpeta segura tanto
  tal como está escrita como después de resolver sus enlaces: nunca la propia
  carpeta segura. La comprobación cubre las rutas que nombra el comando, no
  lo que hay dentro de ellas: una unión (junction) o un enlace simbólico
  dentro del árbol puede llevar fuera de la carpeta segura, y se ha informado
  de que Windows PowerShell 5.1 borra aquello a lo que apunta una unión del
  árbol. Deja fuera de tus carpetas seguras una carpeta que contenga uniones
  (un `node_modules` enlazado, por ejemplo), o elimina antes sus uniones.
- **Qué se queda.** Las tarjetas de archivos sensibles, cualquier otra
  pregunta reservada a una persona y los rechazos firmes propios de Claude
  Code no cambian. Un borrado permitido de esta forma se anota en el registro
  del worker de la sesión con la etiqueta de la carpeta.
- **Qué sesiones.** Solo Claude, Claude API y DeepSeek; las sesiones de
  Copilot, Cursor y Grok no muestran esa tarjeta.

<a id="not-closed"></a>

## Límites de esta protección

Los tokens de agente separan las herramientas de los agentes de las tuyas. No
son un sandbox: un agente se ejecuta con el mismo usuario del sistema operativo
que el relay, y ese usuario aún puede hacer lo siguiente.

- **Cambiar los archivos del relay.** Un agente puede escribir
  `relay-secrets.json`, `config.json`, la base de datos o el código del relay,
  luego poner en cola un reinicio, y así instalar un token propio. El relay solo
  lo detecta: al arrancar compara el hash del token con una copia en su base de
  datos e informa *The relay token was changed outside OAR*. Un agente que edite
  ambos puede saltarse eso. Con el mismo archivo también puede crear el token de
  agente de cualquier sesión. Las rutas de archivos rechazan estos archivos,
  pero la shell de un agente no las usa.
- **Usar las vías de la terminal.** Las comprobaciones de terminal de
  `oar setup --new-token` y `oar url --sign-in` son un obstáculo, no una
  frontera: un agente puede simular una terminal o llamar a la ruta con
  `oar agent-token`. Un inicio de sesión hecho así se anuncia a todos los demás
  navegadores, como arriba, y aparece como «via the terminal» en la lista de
  navegadores. Cierra la sesión de ese navegador y luego sustituye el token.
- **Tomar la sesión de un navegador en el host del relay.** Un navegador en la
  misma máquina y con el mismo usuario guarda su cookie y su clave de comprobación
  donde ese usuario puede leerlas. Juntas son una sesión completa: quien las
  tenga puede hacer lo mismo que tú en la interfaz web, incluido crear un token
  nuevo. Para recuperarte, genera un nuevo token del relay, inicia sesión con
  él y luego pulsa **Sign out all other browsers**. Un token nuevo por sí solo
  no cierra la sesión de ningún navegador.
- **Leer el contenido que solo pide la cookie.** Los adjuntos, las imágenes
  generadas y el contenido multimedia indexado que un navegador carga por sí
  solo, por su id o su hash, siguen abriéndose solo con la cookie, sin la clave
  de comprobación, así que un servidor en otro puerto del host que reciba tu
  cookie puede descargarlos. Los archivos por ruta no están entre ellos:
  necesitan la clave de comprobación o un permiso de archivo. Un token de
  agente lee todo esto de todos modos.
- **Leer las credenciales de los relays emparejados** que este relay guarda en
  su base de datos, y un token que guardó una vez para uno, que puede quedar en
  las páginas libres de la base de datos. Una clave solo abre allí las rutas de
  relay, y **Revoke key** en ese relay la anula.
- **Encontrar una copia antigua del token** de antes de 0.9.27: el historial de
  la shell, una copia de seguridad, un `config.json` copiado, o la línea de
  comandos del supervisor de un relay que arrancó `oar copilot` de una versión
  anterior o un `--token` manual, hasta que ese relay se detenga y se arranque una vez. Si antes se
  ejecutaron agentes en este relay, genera un token nuevo después de actualizar.
- **Detener el relay.** Un proceso del mismo usuario puede terminarlo, así que
  las comprobaciones del comando `oar` antes de una parada son una comodidad, no
  una protección.
- <kbd>Nuevo en 0.9.46</kbd> **Saltarse la selección de herramientas de una sesión.** La
  selección [🧰 Tools](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#tools) es una selección,
  no un sandbox. Con `relay_tool` o `preview` desactivados, el relay rechaza
  en esas dos el token de agente de esa sesión (403 `TOOL_DISABLED`); no te
  comprueba a ti, ni el token `cli`, ni el token de un paso de pipeline, ni
  la clave de un relay emparejado. El propio token de la sesión sigue
  llegando a lo que alcanza sin `relay_tool`, entre otras cosas un mensaje a
  una sesión existente, los ajustes de una sesión con las reglas de siempre,
  archivar, los grupos, y sus suscripciones y programaciones. Una
  herramienta integrada desactivada se le oculta al agente hasta donde su
  proveedor lo permite, pero una sesión con el shell activado puede hacer el
  mismo trabajo con comandos, o generar el token `cli` (`oar agent-token`) y
  llamar a cualquier ruta que pueda usar un agente.

El token del relay en sí sigue abriendo todo, para quien lo tenga.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/security/">oar.sh/es/docs/security/</a>. Los cambios hechos aquí se sobrescriben.</sub>
