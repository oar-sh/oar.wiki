<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%B0%86-OAR-%E5%AE%89%E8%A3%85%E4%B8%BA%E5%BA%94%E7%94%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La interfaz web de OAR es una Progressive Web App (PWA). Instalada, tiene su
propio icono y su propia ventana, y arranca sin la barra de direcciones ni las
pestañas del navegador. Es la misma interfaz web que muestra el navegador,
servida por tu relay: no hay nada más que instalar en el dispositivo, y el
relay conserva todas las sesiones.

<a id="needs"></a>

## Lo que necesita

La instalación, y las [notificaciones push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29), necesitan un contexto seguro: al relay
hay que llegar por HTTPS o a través de `localhost`. Un relay de tu red en una
dirección `http` simple no sirve, y ese es el motivo habitual para configurar
un túnel para un teléfono: consulta [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29),
[Túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29) o
[Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29). Si el navegador ofrece
después la instalación, y cómo, depende de las reglas del navegador.

<a id="install"></a>

## Instalarla

Abre el relay en el navegador del dispositivo e inicia sesión primero
(consulta [Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#open)). Después:

| Dispositivo y navegador | Cómo |
|---|---|
| Android, Chrome | Abre el menú del navegador (**⋮**) y elige **Install app** (Instalar la app) o **Add to Home screen** (Añadir a la pantalla de inicio). Si Chrome dice que la app ya está instalada, ábrela desde el lanzador o desinstala primero la copia antigua. |
| iPhone y iPad, Safari | Abre el relay en Safari, toca **Share** (Compartir) y elige **Add to Home Screen**. |
| Navegadores de escritorio | Abre el menú del navegador y elige **Install app** (o **Add to Home screen**, donde el navegador lo llama así). |

OAR también tiene su propio botón **⬇**, a la derecha de la cabecera de la
lista de conversaciones, junto a **+ New Chat** (Nuevo chat) y **Status**
(Estado) (en una pantalla estrecha, abre la lista con **☰**):

- Cuando el navegador ha ofrecido su aviso de instalación, la información
  sobre herramientas del botón dice *Install app to home screen* (Instalar la
  app en la pantalla de inicio). Al pulsarlo se abre ese aviso. Cuando
  aceptas, OAR muestra *Install accepted. The app will appear on your home
  screen.*, y *App installed.* en cuanto el navegador lo comunica.
- Cuando el navegador no ha ofrecido ninguno, la información sobre
  herramientas dice *Show install instructions* (Mostrar las instrucciones de
  instalación), y al pulsar el botón aparece un mensaje con los pasos para tu
  plataforma (iPhone y iPad, Android o cualquier otro dispositivo), los mismos
  que en la tabla de arriba.

El botón está oculto en la app instalada y en una [conversación
compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29), donde no se ofrece la instalación.

<a id="name"></a>

## Nombre e icono

La app instalada toma su nombre de **Settings → Relays → Relay name**
(Ajustes → Relays → Nombre del relay) (consulta
[Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays)). Admite hasta 60 caracteres;
mientras está vacío, la app se llama `OAR`. La etiqueta bajo el icono es la
primera palabra del nombre, o sus primeros 12 caracteres cuando esa palabra es
más larga. Ese mismo nombre es el que usan los [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) para
este relay.

El nombre se guarda en el relay y se sirve en el manifiesto de la app a todos
los navegadores y direcciones, así que la dirección LAN y la dirección de un
túnel coinciden. La app pertenece a la dirección desde la que se instaló: un
relay detrás de un proxy inverso con un prefijo de ruta (`remotePath`, consulta [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29))
es una app propia. Una
instalación nueva usa el nombre que hay en el momento de instalar. Una app ya
instalada en Android recibe un nombre nuevo mediante la actualización normal
del manifiesto de Chrome: un aviso de confirmación muestra el nombre nuevo y
después cambia la etiqueta del lanzador. Lo que hagan otros sistemas con un
nombre cambiado depende de ellos.

El icono sigue el [**Theme**](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#theme) (Tema): el modo Día usa el icono claro y un fondo de arranque
blanco, el modo Noche el icono oscuro y un fondo oscuro. Después de cambiar el
tema, la pantalla de arranque de la app instalada se actualiza cuando el
sistema refresca la app, lo que en Android puede tardar un día.

Para distinguir varios relays en un mismo dispositivo, instala cada uno desde
su propia dirección y dale a cada uno un **Relay name** distinto: cada
dirección es una app aparte con su propio icono y su propia etiqueta.

<a id="sign-in"></a>

## Iniciar sesión dentro de la app

El relay mantiene la sesión de un navegador con una cookie (consulta
[Primer arranque](https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29#open)). Cuando la app
instalada no tiene un inicio de sesión válido, muestra el cuadro de inicio de
sesión, **Enter your access token to connect** (Introduce tu token de acceso
para conectarte). Pega el [token](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#token) en el campo **Access token** (Token de acceso) y pulsa **Connect** (Conectar). <kbd>Nuevo en 0.9.27</kbd> El cuadro es un formulario, así que tu
gestor de contraseñas puede rellenarlo. Para iniciar sesión en la app sin el
token, crea un enlace en un navegador con la sesión iniciada, en **Settings →
Security → Sign in another device** (Ajustes → Seguridad → Iniciar sesión en
otro dispositivo), y ábrelo en la app; consulta
[Iniciar sesión en otro dispositivo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device). Un nuevo
token del relay no cierra la sesión de la app: cada navegador y cada app
instalada tiene su propia sesión, que lista **Settings → Security**.

<a id="behaviour"></a>

## Cómo se comporta la app

<a id="back"></a>

### Botón y gesto de atrás

El botón o el gesto de atrás del sistema nunca cierra la app instalada de
golpe. Atrás cierra el visor de archivos abierto (<kbd>Nuevo en 0.9.9</kbd>) o el visor de
subagents. <kbd>Nuevo en 0.9.21</kbd> También cierra un menú abierto, un cuadro de diálogo,
los ajustes del chat del área de redacción o la lista de conversaciones, y
después recorre hacia atrás las conversaciones que abriste; en un teléfono,
atrás desde la primera muestra la lista de conversaciones. Consulta
[Atrás y adelante](https://github.com/oar-sh/oar/wiki/Atr%C3%A1s-y-adelante-%28ES%29). Cuando ya no queda nada a
lo que volver, la app muestra
*Press back again to close the app*; una segunda pulsación, sin tocar la app
entretanto, la cierra. El visor de archivos se describe en [Atrás en un teléfono y en
la app instalada](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29#back), el visor de subagents en
[El visor de subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29#viewer).

Antes de tu primer toque, el navegador deja que atrás salga de la app, y una
página no puede cambiarlo. En una pestaña del navegador, el botón de atrás
sigue siendo el del navegador.

<a id="fullscreen"></a>

### Pantalla completa

La app se abre en su propia ventana independiente. En una pantalla estrecha
también pide al sistema la pantalla completa en tu primer toque, donde el
sistema lo permite. El botón de instalación **⬇** propio de OAR y su botón de
pantalla completa están ocultos en la app. La página usa toda la pantalla,
incluida la muesca, y mantiene su cabecera por debajo de la zona segura
superior.

<a id="background"></a>

### Volver desde segundo plano

Un cambio de app breve no cambia nada: la app mantiene su conexión con el
relay durante 45 segundos después de pasar a segundo plano. Después cierra la
conexión. Cuando vuelves, se reconecta al
instante y vuelve a leer la lista de conversaciones y la conversación actual,
la lista de modelos, el estado de los workers de sesión y las [preguntas](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) y los [tableros del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) abiertos, así que lo que pasó mientras no estabas
aparece sin que hagas nada. Lo mismo ocurre cuando el dispositivo vuelve a
estar en línea o despierta de la suspensión. Mientras no se puede llegar al
relay, el [punto de estado](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#status-dot)
a la izquierda de la cabecera de la lista de conversaciones está gris y su
información sobre herramientas dice *Web relay unreachable* (Relay web
inaccesible); la app sigue intentándolo.

Mientras la app está en primer plano se lo comunica al relay, y el relay envía
notificaciones push solo cuando ningún dispositivo tiene la app delante.

<a id="updates"></a>

## Actualizaciones

La interfaz web la sirve el relay, así que una actualización de OAR en el host
del relay también cambia la interfaz. La app instalada guarda una copia de su
estructura básica, pero carga primero la página y sus
scripts desde el relay siempre que puede llegar a él. Cuando arranca y
encuentra una versión más reciente, cambia a ella sin preguntarte; si eso
falla una vez, borra la estructura guardada y recarga. No tienes que
reinstalar.

<a id="limits"></a>

## Límites

- Sin conexión, la app puede abrir su estructura básica guardada, pero todo lo
  que necesita el relay no funciona: las conversaciones, el explorador de
  archivos, enviar un mensaje. Las llamadas de la app al relay nunca se
  guardan.
- La instalación necesita el contexto seguro descrito en
  [Lo que necesita](#needs).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/devices/install-as-app/">oar.sh/es/docs/devices/install-as-app/</a>. Los cambios hechos aquí se sobrescriben.</sub>
