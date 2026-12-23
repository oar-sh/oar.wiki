<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard) · [Deutsch](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%82%E4%B8%8E%E9%94%AE%E7%9B%98-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La interfaz web tiene un tema oscuro y uno claro, un zoom que puedes
cambiar, un punto de estado que te indica si el relay responde y una
disposición que alterna entre una barra lateral fija y un panel deslizable.
Todo ello se guarda en tu navegador, así que cada dispositivo tiene su propio
aspecto. Esta página también enumera los atajos de teclado.

<a id="theme"></a>

## Tema

Abre [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance) (Ajustes → Apariencia) y elige **Dark** (Oscuro) o **Light** (Claro) en **Theme** (Tema).
El oscuro es el predeterminado. La elección se guarda en el navegador que usas:
otro navegador u otro dispositivo conserva la suya. No hay opción para seguir
el ajuste del sistema.

La app instalada también sigue el tema. Con **Light**, el icono de la app, el
icono de la pestaña del navegador y el logotipo de la interfaz cambian al
juego claro, y el fondo de arranque de la app y el color de la barra de
herramientas pasan a blanco.

<kbd>Nuevo en 0.9.21</kbd> La cabecera de la conversación tiene el mismo interruptor como
un botón, **☀️** o **🌙**, y cuando la cabecera no tiene sitio para él, el
[menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons) lo tiene como una entrada, **☀️ Day mode** (Modo Día) o **🌙 Night
mode** (Modo Noche). Los dos llevan el nombre del modo al que cambias. <kbd>Nuevo en 0.9.11</kbd> Está
ahí siempre que has iniciado sesión, con o sin una conversación abierta. En la
[vista compartida de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer), que no
tiene ajustes, es la única acción.

<a id="text-size"></a>

## Zoom

**Text scaling** (Escala del texto) en **Settings → Appearance** aplica zoom a la
interfaz. <kbd>Nuevo en 0.9.21</kbd> Escala toda la interfaz en proporción: el texto, los
botones, los espacios, la lista de conversaciones, los menús y los cuadros de
diálogo por igual, así que la disposición conserva su forma con cualquier
tamaño. Antes de 0.9.21 solo escalaba el texto. Ofrece del 50 % al 150 % en
pasos del 10 %. El valor predeterminado es 100 %.

Dos gestos también lo ajustan, en el mismo rango del 50 % al 150 %:

- Mantén pulsado **Ctrl** (o **Cmd** en un Mac) y gira la rueda del ratón. Un
  giro lento cambia el tamaño en un 1 %, uno rápido en más.
- Pellizca con dos dedos en una pantalla táctil.

Mientras lo haces se muestra una pequeña insignia con el porcentaje. Tras un
gesto, el desplegable muestra el valor intermedio, como `73%`. Ambos gestos se
ignoran sobre una imagen en el [visor de archivos](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29),
donde hacen zoom en la imagen. El valor se guarda por navegador. Mientras lo
cambias, el mensaje que estabas leyendo se queda en su sitio.

<a id="status-dot"></a>

## El punto de estado del relay

El punto está en la parte superior de la lista de conversaciones, con el texto
**CLI online** (CLI en línea) o **CLI offline** (CLI sin conexión) al lado.
Pasa el puntero sobre él para ver una información sobre herramientas. En un
teléfono la lista es un panel deslizable que suele estar cerrado, así que las
barras del botón ☰ toman el mismo color.

| Color | Información sobre herramientas | Significado |
|---|---|---|
| Gris | `Web relay unreachable` | El navegador no tiene conexión con el relay. |
| Verde | `Web relay reachable` | El relay responde. |
| Verde | `Web relay reachable; CLI offline` | El relay responde, pero su lado de agente está sin conexión. Un banner dice «CLI is offline — messages will queue until it reconnects». |
| Ámbar | `Web relay reachable via Cloudflare Tunnel` | El relay responde y además es accesible desde internet a través de su [túnel de Cloudflare](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29). |
| Verde | `Web relay reachable; Cloudflare tunnel disconnected` | El túnel está configurado pero no conectado. El punto se queda en verde porque el relay en sí responde. La información sobre herramientas añade el error cuando lo hay. |
| Verde | `Web relay reachable; Cloudflare tunnel off: cloudflared is not installed` | El túnel está configurado, pero falta `cloudflared`. El texto de error del propio relay puede sustituir la última parte. |

Cuando la CLI está en línea, la información sobre herramientas termina con
cuántos workers de sesión están procesando, degradados o esperando una
pregunta, en ese orden de prioridad: por ejemplo `2 session workers processing`.
Las informaciones sobre herramientas de CLI sin conexión de la tabla conservan
el color del punto, así que el punto es ámbar cuando el túnel está conectado.

<a id="layout"></a>

## Disposición

<kbd>Nuevo en 0.9.21</kbd> La disposición es compacta: los menús, la barra lateral, los
cuadros de diálogo, los ajustes, las tarjetas, las burbujas y los paneles tienen
más o menos la mitad del espaciado de las versiones anteriores, y los controles
miden 28 píxeles de alto, también los botones de los cuadros de diálogo y las
pestañas. Cada botón y cada campo se puede pulsar en al menos 28 píxeles con el
zoom al 100 %; las etiquetas y los enlaces pequeños tienen una zona de pulsación
invisible de ese tamaño.

<a id="desktop"></a>

### Escritorio

La lista de conversaciones está fija a la izquierda. El botón ☰, **Toggle
conversations sidebar** (Mostrar u ocultar la barra lateral de conversaciones),
la pliega y la abre, y el navegador recuerda cuál de las dos. Arrastra el
divisor entre la lista y el chat para cambiar su tamaño, del 10 % al 50 % del
ancho de la ventana. El ancho se recuerda por separado para ventanas en
vertical y en horizontal.

<kbd>Nuevo en 0.9.36</kbd> El ancho propio de la lista decide su cabecera. <kbd>Nuevo en 0.9.42</kbd>
**📁 Projects** (Proyectos) pasó a la [cabecera de la conversación](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons).
**📋 Status** (Estado) y **📥 Inbox** (Bandeja de entrada)
muestran cada uno su icono con su palabra; una lista demasiado estrecha para
todas las palabras dice **+ New** (Nuevo) en lugar de **+ New Chat** (Nuevo
chat), y más estrecha aún muestra solo los iconos. El divisor baja hasta el
ancho en el que solo caben los botones. Por el camino se engancha suavemente
donde **+ New Chat** con todas las palabras cabe justo, y donde cabe
**+ New**; una vez enganchado, se mantiene hasta que te alejas un poco más.
Una lista enganchada en uno de esos anchos se queda en él cuando crece o baja
la cuenta de la bandeja de entrada, también la próxima vez que abres la app,
hasta la mitad de la ventana. Un arrastre que termina en otro sitio la suelta.
Un ancho guardado antes se carga como estaba, dentro de los nuevos límites.

<a id="phone"></a>

### Teléfono

Con 680 píxeles de ancho de ventana o menos, la lista se convierte en un panel
deslizable sobre el chat que ocupa el 92 % del ancho. ☰ lo abre, y un toque en
la zona oscurecida de fuera lo cierra. El tamaño del texto sigue el ancho de la
pantalla dentro de un rango fijo, y tu **Text scaling** lo multiplica.
<kbd>Nuevo en 0.9.36</kbd> Su cabecera muestra **📋** y **📥** como iconos, cada
uno del ancho de un dedo, con la cuenta de la bandeja de entrada en su icono,
y **New** en lugar de **+ New Chat**, de modo que la fila cabe en una línea
hasta en un teléfono de 320 píxeles de ancho con el texto más grande. Una
ventana cuyo ancho cruza los 680 píxeles cambia la lista al instante.

Diferencias por debajo de 680 píxeles:

- La tecla Enter del teclado en pantalla añade una línea. Envías con el botón
  **Send** (Enviar).
- Tras un envío, el área de redacción suelta el teclado. En una pantalla más
  ancha conserva el foco.

<a id="phone-landscape"></a>

### Un teléfono en horizontal

Un teléfono girado en horizontal (una pantalla táctil cuyo lado corto mide 500
píxeles o menos) suele tener más de 680 píxeles de ancho. Aun así conserva el
tamaño del texto del teléfono, basado en el lado corto de la pantalla, así que
el teclado en pantalla no encoge el texto. <kbd>Nuevo en 0.9.21</kbd> También conserva el
comportamiento del teléfono, y el espacio se dedica a la conversación:

- **La cabecera ocupa una línea**: **☰**, el título, los botones de icono y
  **︙**. Las líneas bajo el título no aparecen; los botones y los menús siguen
  llevando a lo que muestran.
- **Mientras escribes**, la fila de la etiqueta del área de redacción se
  pliega, con el <kbd>Nuevo en 0.9.42</kbd> chip de tareas que contiene, como
  **2 finished**. Un **⚙** flotante abre los [ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings)
  y deja el teclado arriba. Mientras hay tareas en segundo plano en ejecución,
  un **🤖** flotante muestra el [panel de tareas](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) encima
  del área de redacción; un segundo toque, o un toque en otro sitio, lo oculta.
  Los dos vuelven cuando el teclado baja.
- **Elegir una conversación** en la lista cierra la lista y no hace aparecer el
  teclado.

<a id="keyboard"></a>

## Teclado

En un Mac, **Cmd** sustituye a **Ctrl**. Nada de esto se puede reasignar.

| Dónde | Tecla | Qué hace |
|---|---|---|
| Área de redacción | **Ctrl+Enter** | Envía el mensaje. |
| Área de redacción | **Enter**, **Shift+Enter** | Añade una línea nueva. |
| Menús `/` y `@` | **↑**, **↓** | Mueven el resaltado. **↑** en la fila superior lo quita. |
| Menús `/` y `@` | **Tab** | Acepta la fila resaltada, o la superior. |
| Menús `/` y `@` | **Enter** | Acepta una fila a la que te moviste con las flechas. Si no, es una línea nueva. |
| Menús `/` y `@` | **Esc** | Cierra el menú. |
| Tarjeta de pregunta, campo de texto | **Ctrl+Enter** | Envía la respuesta. |
| Filtro de la lista de conversaciones | **Esc** | Borra el filtro. |
| Búsqueda de mensajes | **Enter** | Ejecuta la búsqueda. |
| Búsqueda de mensajes | **Esc** | Cierra la búsqueda. |
| Edición del título | **Enter** | Guarda el título. |
| Edición del título | **Esc** | Cancela. |
| Explorador de archivos, renombrar o nueva carpeta | **Enter** | Confirma el nombre. |
| Explorador de archivos, renombrar o nueva carpeta | **Esc** | Cancela. |
| Explorador de archivos, confirmación de eliminación | **Enter** | Confirma la eliminación. |
| Menú **Change CWD** (Cambiar la carpeta de trabajo) | **↑**, **↓**, **Home**, **End** | Mueven el resaltado. |
| Menú **Change CWD** | **Enter**, **Space** | Abren el menú o eligen la carpeta resaltada. |
| Menú **Change CWD** | **Esc**, **Alt+↑**, **Tab** | Cierran el menú sin elegir. Las teclas de letra saltan a una carpeta que coincida. |
| Campos de repositorio y rama en la nube (conversación nueva) | **↑**, **↓**, **Enter**, **Esc** | Recorren las sugerencias, toman la resaltada, cierran la lista. |
| Fila de subagent en la transcripción | **Enter**, **Space** | La pliegan o despliegan (cuando la fila tiene el foco). |
| Visor de archivos | **→**, **←** | Archivo siguiente o anterior de la galería. |
| Visor de archivos | **Esc** | Cierra el visor. |
| Pestañas de Settings | **←**, **→**, **↑**, **↓**, **Home**, **End** | Pasan a otra pestaña y la abren. |
| Menús [contextuales](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#menu) | **↑**, **↓**, **Esc** | Recorren las entradas o cierran el menú. |
| Menú `︙` | **Esc** | Lo cierra. |
| Ajustes del chat del área de redacción | **Esc** | Los cierra. |
| Otras ventanas | **Esc** | Cierra la de más arriba: el visor de archivos, el visor de subagents, la ventana de cambios de Git y su diff, el editor de imágenes, el selector de emojis, el explorador de archivos y los cuadros de diálogo como **Suspend host** (Suspender el host). |

Los detalles de las teclas del área de redacción están en [El área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#sending).
Para las tarjetas de pregunta consulta [Tarjetas de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29),
y para la búsqueda [La transcripción](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29).

<a id="language"></a>

## Idioma

La interfaz web está en inglés. No tiene ajuste de idioma.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/devices/appearance/">oar.sh/es/docs/devices/appearance/</a>. Los cambios hechos aquí se sobrescriben.</sub>
