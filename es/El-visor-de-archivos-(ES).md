<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-file-viewer) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E6%9F%A5%E7%9C%8B%E5%99%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E6%AA%A2%E8%A6%96%E5%99%A8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

El visor de archivos muestra un archivo cada vez a pantalla completa. Se abre
cuando haces clic en un archivo en [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#open-file) (Explorar archivos), en un nombre de archivo que un agente escribió en su
respuesta, o en una imagen, un vídeo o un audio adjuntos en la conversación.
Puedes leer el archivo, reproducirlo, hacer zoom, guardarlo y, en las
imágenes, hacer anotaciones.

Las imágenes, los vídeos y los audios se muestran sobre fondo negro. El texto
va en una columna que sigue siendo legible en una pantalla ancha. El título,
los botones y una línea con el tipo y el tamaño del archivo flotan sobre el
contenido. Un toque o un clic en el contenido los oculta y los vuelve a
mostrar. Mientras se reproduce un vídeo o un audio también se desvanecen tras
tres segundos, y mover el ratón o tocar un botón los vuelve a mostrar. Un
reproductor en pausa siempre los muestra.

<a id="kinds"></a>

## Cómo se ve cada tipo

El relay decide el tipo a partir de la extensión del archivo y, para el
texto, de un vistazo a sus primeros bytes.

| Tipo | Lo que ves |
|---|---|
| Imagen | La imagen, ajustada a la pantalla, con zoom (consulta [Zoom](#zoom)). También se muestran SVG, GIF, ICO, BMP y AVIF. |
| Vídeo | Un reproductor con controles. Puedes avanzar y retroceder, porque el relay sirve el vídeo por partes. |
| Audio | Una tarjeta con el nombre del archivo y un reproductor. |
| Markdown (`.md`, `.mdx`, `.markdown`) | Renderizado, con encabezados, tablas, código y fórmulas. **Raw** (Sin formato) muestra el código fuente. <kbd>Nuevo en 0.9.11</kbd> Una tabla más ancha que el visor se desplaza en horizontal en su propio cuadro, como un bloque de código, y un deslizamiento que empieza en ella se queda en el archivo. |
| Código y texto | El texto con resaltado de sintaxis cuando el relay conoce el lenguaje. Sin números de línea. Las líneas largas no se ajustan: el bloque se desplaza en horizontal. Cada bloque tiene un botón **Copy** (Copiar). |
| PDF | Una tarjeta con **Open in new tab** (Abrir en una pestaña nueva; el visor de PDF propio de tu navegador) y **Download** (Descargar). El visor no muestra los PDF por sí mismo. |
| Cualquier otro | Una tarjeta con el nombre, el tamaño, «no inline preview» y **Download**. |

La línea sobre el contenido dice algo como `CODE · javascript · 4.2 KB`: el
tipo, el lenguaje cuando lo hay y el tamaño.

<a id="text-buttons"></a>

### Botones de texto

Para los archivos de Markdown, de código y de texto del workspace, de las
unidades o de la carpeta de la sesión, la barra de herramientas tiene
**Preview** (Vista previa) y **Raw**. Preview es la vista renderizada o
resaltada, Raw es el texto sin formato.

Un archivo de Markdown se abre con su HTML de diseño activado, y una línea
dice *⚠ Safe layout HTML enabled; active content is blocked*. **Show literal
HTML** (Mostrar el HTML literal) lo desactiva, de modo que el HTML del archivo
aparece como texto, y **Show HTML layout** (Mostrar el diseño HTML) lo vuelve
a activar. Los scripts no se ejecutan nunca en ningún caso.

Un enlace relativo dentro de un archivo de Markdown renderizado abre el
archivo enlazado en el mismo visor, y aparece un botón **← Back** (Atrás) en
la barra de herramientas para volver al archivo anterior. Un enlace a una
dirección web se abre en una pestaña nueva. Un archivo abierto así no tiene
vecinos a los que deslizar. <kbd>Nuevo en 0.9.37</kbd> Las imágenes y los enlaces de un
archivo de Markdown se cargan en relación con la carpeta de ese archivo.

<kbd>Nuevo en 0.9.38</kbd> Una consulta tras una ruta relativa se ignora: `x.png?v=2`
carga `x.png` desde la carpeta del archivo; un ancla (`chart.svg#part`) se
conserva. Una ruta que nombra una carpeta (`.`, `..`, `img/`) no carga nada.
Un `<picture>` muestra una imagen: la primera `<source>` cuyo `media` encaja
y cuyo `type` es una imagen que el navegador muestra, si no su `<img>`;
`prefers-color-scheme` sigue el tema de OAR, no el del sistema, así que un
logotipo de README con una fuente oscura y una clara muestra la del tema de
OAR. De un `srcset` toma un candidato. Un `<video>` o un `<audio>` reproduce
la primera `<source>` cuyo `type` puede reproducir, si no su primera
`<source>`.

<a id="large"></a>

### Archivos grandes y binarios

- **Texto grande.** El visor lee los primeros 512 KB de un archivo de texto.
  En un archivo más largo, la línea sobre el contenido añade `truncated to 512 KB`.
  El resto no se muestra; **Download** da el archivo completo.
- **Contenido binario.** Un archivo que por su extensión parece texto pero
  cuyos bytes son binarios (o que el relay sirve como tipo binario) se muestra
  como la tarjeta «no inline preview».
- **Imágenes, vídeo, audio.** En el visor no se les aplica ningún límite de
  tamaño.
- **Un archivo que no se puede leer.** El visor muestra *Preview failed*
  (Error en la vista previa) con el error, por ejemplo *File not found*
  (Archivo no encontrado).

<a id="gallery"></a>

## Pasar de un archivo a otro

Que puedas pasar del archivo abierto a otro depende de cómo lo abriste.

| Abierto desde | La galería es |
|---|---|
| Una carpeta en **📁 Browse files** | Los archivos de esa carpeta, en el orden en que los enumera el explorador. Las subcarpetas se omiten. |
| Una imagen o un adjunto en una conversación | Todos los adjuntos de imagen, vídeo y audio y todas las imágenes incrustadas en una respuesta, en el orden de la conversación, del más antiguo al más reciente. |
| Un nombre de archivo en una respuesta, o un enlace dentro de un archivo de Markdown | Ninguna. El visor muestra ese único archivo. |
| Una casilla de la [galería multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery) <kbd>Nuevo en 0.9.25</kbd> | Todo lo de esa galería, con sus filtros, lo más reciente primero. El visor carga más cuando llegas al final. |

Una carpeta con un solo archivo, o una conversación con una sola imagen, se
abre sin galería. Cuando la hay, aparecen abajo dos botones (‹ y ›) y la
posición (por ejemplo `3 / 12`). La galería no da la vuelta: los botones están
desactivados en ambos extremos. Los vecinos de ambos lados se obtienen por
adelantado, así que un paso llega al archivo en lugar de a *Fetching file
preview…* (Obteniendo la vista previa del archivo…).

Un archivo de una conversación que no es una imagen, un vídeo ni un audio (un
PDF, por ejemplo) es un enlace normal bajo el mensaje y se abre en una pestaña
nueva del navegador, no en el visor.

<kbd>Nuevo en 0.9.25</kbd> Abierto desde la galería, el pie del visor nombra la
conversación, la fecha y quién envió el archivo, y su contador dice algo como
`60 / 60+` mientras quedan más. Tiene dos botones más: **Open in session**
(Abrir en la sesión), que salta al mensaje del que vino el archivo, y **Copy
path** (Copiar ruta) para un archivo de la máquina del relay, o **Copy link**
(Copiar enlace) para una imagen de la web.

<a id="closing"></a>

### Cerrarlo

- **Desliza hacia abajo** sobre una imagen, un reproductor o una tarjeta. El
  contenido sigue tu dedo y se va si deslizas lo bastante lejos o rápido. El
  texto, en cambio, se desplaza bajo tu dedo.
- **Desliza en horizontal** para recorrer la galería. Arrastrar con el ratón
  no desliza, así que sigue sirviendo para seleccionar texto; una imagen
  ampliada se desplaza en lugar de deslizar.
- **×** en la esquina superior derecha, o **Esc**.
- **Atrás** en un teléfono, consulta abajo.

<a id="zoom"></a>

## Zoom y desplazamiento

| Acción | Resultado |
|---|---|
| Rueda del ratón | Amplía y reduce alrededor del puntero. |
| Pellizcar (dos dedos) | Amplía alrededor del punto entre ellos, hasta 8 veces. |
| Doble clic o doble toque | Amplía 3 veces en ese punto. Un segundo doble clic vuelve a la vista ajustada. |
| Arrastrar, con zoom | Mueve la imagen. |

Una imagen se muestra primero a su tamaño ajustado y nunca más pequeña. Sin
zoom, un deslizamiento horizontal pasa al archivo siguiente y uno hacia abajo
cierra el visor. Con zoom, esos arrastres desplazan la imagen.

<a id="back"></a>

## Atrás en un teléfono y en la app instalada

Mientras el visor está abierto, el gesto o el botón de atrás del sistema
cierra el visor y nada más. La dirección del navegador no cambia.

En la [app instalada](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29) desde el navegador (Android, iOS o escritorio), Atrás nunca
cierra la app por sí solo. Cuando no queda nada que cerrar, muestra *Press
back again to close the app*, y una segunda pulsación la cierra. Antes de que
hayas tocado la página una vez, el navegador deja que Atrás salga, cosa que
una página no puede cambiar. En una pestaña normal del navegador, el botón de
atrás es el del navegador, como siempre.

<a id="actions"></a>

## Acciones

| Botón | Qué hace | Dónde |
|---|---|---|
| **Download** | Guarda el archivo. Un archivo del workspace o de las unidades se guarda con la hora de su último cambio en el nombre, como `report (1005-0719).pdf` (mes, día, hora, minuto), para que distingas las versiones y nunca obtengas una copia antigua. Un adjunto conserva su nombre. | Todos los archivos |
| **Copy** | Copia la imagen al portapapeles como PNG. La etiqueta muestra *Copied ✓* (Copiado) o *Copy failed* (Error al copiar). | Imágenes |
| **🖍️ Annotate** (Anotar) | Cierra el visor y abre el editor de imágenes. La copia anotada va al área de redacción. El original queda intacto. No disponible para GIF ni SVG. Consulta [Anotar una imagen](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#annotate). | Imágenes, no en un enlace compartido |
| **Open in new tab** | Abre el archivo en el visor propio del navegador. | Tarjetas de PDF |
| **← Back** | Vuelve al archivo anterior, después de seguir un enlace en un archivo de Markdown. | Solo después de un enlace así |

Haz clic en el título de la parte superior para copiar la referencia del
archivo, como `` `@file:src/app.js` ``, que puedes pegar en el [área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#file-references) para que el
agente lea ese archivo. La información sobre herramientas del título muestra
el texto exacto. Para un archivo de las unidades o de la carpeta de la sesión,
la referencia lleva la ruta absoluta.

<a id="links"></a>

## Adónde lleva un enlace de una respuesta

- **Un nombre de archivo o una ruta en texto normal**, como `src/app.js`, con
  la extensión de un tipo de archivo conocido, es un enlace que abre el
  archivo en el visor. Siempre se lee como una ruta dentro del workspace de la
  conversación. Una ruta absoluta se recorta a la parte dentro del workspace.
  Una ruta absoluta que no está en el workspace, como `/var/log/app.log`,
  también se convierte en una ruta del workspace y falla con *File not found*.
  Los nombres dentro de fragmentos y bloques de código no se convierten en
  enlaces.
- **Una imagen que el agente incrustó** por su ruta absoluta se abre en el
  visor con el resto de multimedia de la conversación. Esto funciona también
  con archivos de fuera del workspace. Consulta
  [Multimedia en la respuesta de un agente](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#media-in-replies).
- **Un enlace de Markdown** a una ruta de archivo abre el archivo sin formato
  en una pestaña nueva del navegador, no en el visor, y lo mismo hace uno a
  una dirección web. La misma ruta escrita como texto normal se abre en el
  visor.

<a id="access"></a>

## Lo que puede abrir el visor

El visor pide el archivo al relay, así que decide el relay.

| Origen | Qué archivos |
|---|---|
| Workspace | Los archivos dentro de la carpeta de trabajo de la conversación. Una ruta con `..` se rechaza, y también un enlace simbólico que lleva fuera de la carpeta. |
| Unidades | En Linux y macOS, cualquier archivo que pueda leer el usuario que ejecuta el relay, en cualquier lugar. En Windows, los archivos de las unidades que el relay enumera en **📁 Browse files**. |
| Carpeta de la sesión | Se lee como las unidades. |
| Adjuntos | Los archivos que tú o un agente adjuntasteis a un mensaje de la conversación. |

Una ruta que nombra una carpeta, o un archivo que ya no existe, se rechaza.
Los archivos HTML y XML se muestran como texto y un SVG no puede ejecutar
scripts, así que un archivo escrito por un agente nunca se ejecuta como una
página en el relay. Un [enlace compartido de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) no
puede obtener archivos del workspace ni de las unidades, y allí un clic en una
imagen incrustada no hace nada.

<kbd>Nuevo en 0.9.27</kbd> La página abre un archivo por su ruta con un permiso de archivo,
`k`, en la dirección, hecho para este navegador y ese único archivo. Dura 10
minutos como máximo y la página lo renueva cuando hace falta, así que un enlace
de archivo copiado fuera de la página deja de funcionar después. El archivo de
secretos, la base de datos y la configuración propios del relay nunca se
sirven, sea cual sea el origen (`403 FILE_PROTECTED`). Consulta [Sesiones del
navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions).

<a id="keys"></a>

## Teclas

| Tecla | Qué hace |
|---|---|
| **Esc** | Cierra el visor. |
| **→** | El archivo siguiente de la galería. |
| **←** | El archivo anterior de la galería. |

Las teclas de flecha solo funcionan cuando hay una galería, y no mientras
escribes en un campo.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/files/file-viewer/">oar.sh/es/docs/files/file-viewer/</a>. Los cambios hechos aquí se sobrescriben.</sub>
