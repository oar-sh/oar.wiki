<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas) · [Deutsch](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

En OAR, las respuestas son algo más que texto. Un agente puede mostrarte una
captura de pantalla o reproducir un clip que ha hecho, las fórmulas aparecen
compuestas tipográficamente, los bloques de código tienen un botón **Copy**
(Copiar) y puedes anotar una captura antes de devolverla. <kbd>Nuevo en 0.9.25</kbd> La
galería multimedia reúne todas las imágenes de una conversación, o de todo el
relay, en una cuadrícula. Esta página trata cada una de estas cosas.

<kbd>Nuevo en 0.9.33</kbd> Las bibliotecas de Markdown, fórmulas y resaltado de código
(marked, KaTeX 0.19.1 con mhchem y sus fuentes, highlight.js) vienen con OAR. La
página las carga desde el propio relay, cada una con un hash de integridad, así
que ni tu navegador ni el host del relay necesitan acceso a internet para ellas.
Antes de 0.9.33, el navegador las cargaba desde `cdn.jsdelivr.net` y
`cdnjs.cloudflare.com`.

<a id="media-in-replies"></a>

## Multimedia en la respuesta de un agente <kbd>Nuevo en 0.9.2</kbd>
Un agente puede poner una imagen, un vídeo o un archivo de audio en su
respuesta escribiendo una imagen de Markdown cuyo destino es la ruta absoluta
del archivo en la máquina del relay:

```text
![the failing page](/home/dev/projects/shop/shots/checkout.png)
![demo clip](C:\Users\dev\Videos\demo.mp4)
```

No subes nada y el agente no necesita ninguna herramienta adicional. El relay
lee el archivo cuando tu navegador lo pide.

| Tipo de archivo | Lo que ves |
|---|---|
| Imágenes | La imagen en línea, ajustada al ancho del mensaje. |
| `mp4`, `webm`, `m4v`, `mov` | Un reproductor de vídeo con controles. |
| `mp3`, `m4a`, `ogg`, `opus`, `wav`, `flac` | Un reproductor de audio con controles. |

Que aparezca una imagen o un reproductor depende de la terminación del nombre
del archivo, no de lo que el agente escribió como descripción. La descripción
se convierte en la información emergente del reproductor.

Haz clic en una imagen para abrirla en el [visor](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29), con el resto de multimedia de la
conversación para pasar de una a otra. Los reproductores conservan sus propios
controles. Escribe la ruta como la escribe la máquina del relay: `/home/…` en
Linux y macOS, `C:\…` en Windows.

<kbd>Nuevo en 0.9.33</kbd> **Una imagen, un vídeo o un sonido de otro sitio no se carga.**
Cuando una imagen Markdown de un agente apunta a una dirección `http` o
`https`, la respuesta muestra un enlace en su lugar: la descripción como texto,
o la dirección si no hay ninguna. Solo se abre en una pestaña nueva cuando haces
clic en él. La página no carga nada de otros sitios (consulta
[Solo el propio origen de la página](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29#page-policy)),
porque una dirección que eligió un agente puede sacar datos. Un archivo en la
máquina del relay, una subida y una imagen `data:` se muestran como antes.

<a id="limits"></a>

### Qué se puede mostrar

- **Solo para ti.** El relay sirve un archivo solo a una solicitud que lleva su
  token o una sesión, como hace un navegador con la sesión iniciada en el relay. Un [enlace
  compartido de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) no tiene token, así que no muestra la multimedia, y hacer clic en
  una imagen ahí no hace nada.
- **Carpetas.** En Linux y macOS no hay una lista de carpetas permitidas: se
  sirve cualquier ruta absoluta a un archivo que pueda leer el usuario que
  ejecuta el relay, dentro del workspace o no, y los segmentos `..` se
  resuelven. En Windows, el archivo debe estar en una de las unidades que el
  relay lista en [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#roots) (Explorar archivos).
  Una respuesta no puede leer un archivo por el agente, pero hace que tu
  navegador lo pida, así que cualquier cosa que pueda leer el usuario del relay
  puede aparecer en tu pantalla.
- **Archivo inexistente, o una carpeta.** El relay rechaza la solicitud y la
  imagen o el reproductor no se carga.
- **Tipos seguros.** Los archivos HTML y XML se sirven como texto sin formato
  para que no puedan ejecutarse en la página del relay. Las imágenes SVG se
  muestran, pero no pueden ejecutar scripts.
- **Tamaño.** OAR no fija ningún límite de tamaño. El vídeo y el audio se
  transmiten por partes, así que un reproductor puede saltar a cualquier punto.
- **Sin HTML sin procesar.** El HTML que un agente escribe en una respuesta
  aparece como texto, no como una página.

No se copia nada: si el archivo cambia en el disco, la siguiente carga muestra
la versión nueva.

<a id="by-provider"></a>

### Por proveedor

Los agentes tienen que conocer el truco. OAR se lo dice en las instrucciones
que da al agente, una vez por proveedor. Esa es la única diferencia: lo que ves
es lo mismo.

| Proveedor | Se le indica incrustar multimedia |
|---|---|
| GitHub Copilot | Sí |
| OpenAI (tu propia clave) | Sí |
| Claude | Sí |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Sí |
| Claude Cloud | No |
| Cursor | Sí |
| Grok | Sí |

Los chats de OpenAI Image no tienen agente, así que no hay nada que indicar.

Consulta
[Los proveedores de un vistazo](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29) para el resto de
diferencias entre proveedores, y
[Lo que no son herramientas](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29#not-tools) para saber por qué esto es
una instrucción y no una herramienta.

<a id="sent-images"></a>

## Imágenes que envías

Una imagen que adjuntas aparece como miniatura en tu mensaje. Haz clic en ella
para abrir el visor. Cómo se adjuntan las imágenes, cómo se reducen antes de
subirse y cómo se pasan a cada proveedor se explica en [El área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#attachments).

<a id="annotate"></a>

## Anotar una imagen <kbd>Nuevo en 0.9.2</kbd>
Usa el resaltador para señalar la parte de una captura de pantalla a la que te
refieres.

- **Antes de enviar.** Haz clic en una imagen en el área de redacción. Las
  imágenes que puedes anotar llevan una insignia 🖍️. Las imágenes GIF y SVG no
  se pueden anotar.
- **Desde el visor.** Abre una imagen, desde un mensaje o desde **📁 Browse
  files**, y haz clic en **🖍️ Annotate** (Anotar). El botón no está para GIF y
  SVG, ni en una vista compartida.

Se abre sobre la página un editor titulado *Annotate image* (Anotar imagen), que
muestra la imagen. Sus botones solo llevan iconos; los nombres de abajo son sus
etiquetas accesibles.

| Control | Qué hace |
|---|---|
| Cuatro colores | Amarillo (el predeterminado), rojo, verde, azul. |
| Tres grosores | Fino, medio (el predeterminado), grueso. El grosor es una fracción del lado más largo de la imagen, así que una marca se ve igual en una captura de teléfono y en una captura grande. |
| ↩️ **Undo** (Deshacer) | Deshace el último trazo o el último borrado. |
| 🗑️ **Clear all** (Borrar todo) | Quita todos los trazos. Undo los recupera. |
| ✅ **Accept** (Aceptar) | Guarda. Desactivado hasta que hayas dibujado algo. |
| ✖ | Cierra sin guardar. Pregunta *Discard annotations?* (¿Descartar las anotaciones?) si has dibujado algo. Escape hace lo mismo. |

Los trazos son translúcidos, así que el texto bajo una marca sigue siendo
legible. Un toque deja un punto.

**Táctil.** Un dedo dibuja. Un segundo dedo cambia al zoom con pellizco y
descarta el trazo que habías empezado. Toca dos veces para ampliar y vuelve a
tocar dos veces para ajustar la imagen. **Ratón.** Arrastrar con el botón
izquierdo dibuja, la rueda hace zoom, y arrastrar con el botón derecho o el
central desplaza la imagen. Un doble clic hace zoom.

<a id="annotate-saving"></a>

### Guardar

**Accept** aplana los trazos en un PNG al tamaño completo de la imagen, con un
nombre como `screenshot-annotated.png` (el nombre original y después
`-annotated.png`). El original no se modifica nunca. La copia pasa después por
los mismos pasos que cualquier adjunto, así que una grande se reduce antes de
subirse.

- Si empezaste desde el área de redacción, la copia anotada sustituye a ese
  adjunto y se sube.
- Si empezaste desde el visor, la copia anotada se añade al área de redacción
  como un adjunto nuevo, y se sube, para tu siguiente mensaje. El mensaje ya
  enviado queda como estaba. Si el área de redacción está llena, el editor
  sigue abierto para que puedas liberar un hueco y aceptar de nuevo.

Si la imagen no se puede abrir o guardar, un aviso breve lo indica, *Could not open
the annotation editor* (No se pudo abrir el editor de anotaciones) o *Could not
save annotations* (No se pudieron guardar las anotaciones), y el editor queda como
está.

<a id="generated-images"></a>

## Imágenes generadas

En un chat de OpenAI Image, las respuestas son imágenes que generó el modelo. Se
describen en [OpenAI y OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image).
<kbd>Nuevo en 0.9.25</kbd> Mientras se crea una imagen, su burbuja muestra un temporizador
y dos vistas previas antes de la imagen terminada, y la línea de la respuesta
termina con lo que costó el turn; consulta [Mientras se crea la imagen](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-progress)
y [Lo que cuestan los turns de imagen](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-costs).

<a id="gallery"></a>

## La galería multimedia <kbd>Nuevo en 0.9.25</kbd>

La galería muestra las imágenes y los vídeos que las conversaciones produjeron
o recibieron, como una cuadrícula, y los demás archivos adjuntos como una
lista. Hay dos formas de entrar:

- **La pestaña 🖼️ Media** (Multimedia) de una conversación. Abre el [cuadro
  de diálogo 🧠](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog): ahora tiene dos
  pestañas, **🧠 Context** (Contexto), en la que siempre se abre, y **🖼️
  Media**, con el número de imágenes y vídeos de la conversación en la pestaña.
- **La vista 🖼️ Media** de todo el relay. Elige **🖼️ Media** en el
  [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu), que la tiene con o sin una
  conversación abierta. Ocupa el lugar de la conversación, como la [Bandeja de
  entrada](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29), sin el área de redacción; en el
  escritorio la barra lateral se queda. El botón Atrás, **🖼️ Media** otra vez o
  elegir una conversación la cierra.

<a id="gallery-grid"></a>

### Lo que muestra

**Media** es una cuadrícula de casillas cuadradas bajo cabeceras de mes, lo más
reciente primero, tres columnas en el móvil. Un vídeo lleva ▶ y se reproduce en
el visor. Una insignia en la esquina de cada casilla dice de dónde viene:

| Insignia | De |
|---|---|
| 👤 | Ti: una subida, o una imagen que adjuntaste con `@file:` |
| 🤖 | Un agente, que puso la imagen en una respuesta |
| ✨ | Un [chat de OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image), que la generó |
| 🌐 | Otro sitio: una imagen o un vídeo que un agente enlazó desde la web. <kbd>Nuevo en 0.9.33</kbd> No se carga: la miniatura es un marcador con el nombre del sitio, igual que el chat muestra un enlace |

**Files** (Archivos) lista los archivos subidos que no son imágenes ni vídeos:
PDF 📄, audio 🎵 y otros archivos 📎, cada uno con su tamaño, fecha y
conversación. <kbd>Nuevo en 0.9.27</kbd> Un archivo que un mensaje nombra por su ruta, como
un texto o un PDF, se abre desde el chat, no desde aquí; la galería sirve un
archivo así solo como imagen o vídeo.

Las conversaciones archivadas se incluyen, con sus casillas atenuadas. La
galería carga 60 cada vez y más al desplazarte, o con **Load more** (Cargar
más). Sin nada que mostrar, dice `No pictures or videos yet.`, `No files yet.`
o, con filtros puestos, `Nothing matches these filters.`

<a id="gallery-sources"></a>

### Lo que recoge

- Los archivos que subiste o adjuntaste a un mensaje, y las imágenes que
  nombraste con `@file:`.
- Las imágenes y los vídeos que un agente puso en una respuesta como [imagen
  Markdown](#media-in-replies): un archivo en la máquina del relay, un enlace
  `http` o `https`, o una imagen `data:`. El Markdown dentro de fragmentos y
  bloques de código no cuenta, ya que el chat lo muestra como código.
- Las imágenes de los chats de OpenAI Image.

Las imágenes que un agente solo leyó o escribió con sus herramientas, sin
mostrarlas en una respuesta, no se recogen, ni tampoco las vistas previas de un
turn de imagen en curso. Si un archivo es una imagen, un vídeo o audio lo decide
la terminación de su nombre, como en una respuesta.

- **Una vez.** Una imagen que aparece en varios mensajes se muestra una vez, en
  su mensaje más reciente.
- **Archivos que faltan.** Un archivo de la máquina del relay que se borró o se
  movió se deja fuera, y también un archivo que ya no es lo que dice su nombre,
  como un `.png` que no es una imagen. Bajo la cuadrícula una línea los cuenta:
  `2 missing files are not shown.` Un archivo cuya unidad no responde en 1,5
  segundos, por ejemplo una unidad de red desconectada, cuenta como ausente para
  esa página.

<a id="gallery-filters"></a>

### Filtros

La vista **🖼️ Media** tiene filtros; la pestaña de una sola conversación no
tiene.

| Filtro | Opciones |
|---|---|
| Chips | **All** (Todo), **Mine** (Míos; 👤), **Agent** (Agente; 🤖), **Generated** (Generadas; ✨) |
| Proveedor | **All providers** (Todos los proveedores) o un proveedor |
| Sesión | **All sessions** (Todas las sesiones) o una conversación, con su número, y *(archived)* tras una archivada |
| **Hide archived** (Ocultar archivadas) | Deja fuera las conversaciones archivadas |
| Búsqueda | *Search name, alt text, session*: el nombre del archivo, la descripción que un agente dio a la imagen y el título de la conversación |

<a id="gallery-open"></a>

### Abrir una imagen

Un toque abre la imagen o el vídeo en el [visor](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29#gallery),
a pantalla completa. Desliza, o usa las teclas de flecha, para recorrer toda la
galería; el visor carga más cuando llegas al final, y su contador dice algo como
`60 / 60+` mientras quedan más. Su pie nombra la conversación, la fecha y quién
la envió, e *in 3 messages* para una imagen que aparece más de una vez.
<kbd>Nuevo en 0.9.33</kbd> Un elemento 🌐 abre una tarjeta en lugar de la imagen: **Open on
*site*** (Abrir en *site*) abre su dirección en una pestaña nueva (solo las
direcciones `http` y `https` son enlaces), y **Copy link** (Copiar enlace) la
copia.

- **Open in session** (Abrir en la sesión) cierra la galería y salta al mensaje
  del que vino la imagen.
- **Copy path** (Copiar ruta) copia dónde está un archivo en la máquina del
  relay, y **Copy link** (Copiar enlace) la dirección de una imagen de la web.
  Las subidas, las imágenes generadas y las imágenes `data:` no tienen ninguno
  de los dos.

Desde la pestaña 🖼️ Media, el visor se abre sobre el cuadro de diálogo 🧠, y
[🖍️ Annotate](#annotate) funciona allí igual que desde un mensaje.

<a id="gallery-index"></a>

### Quién la ve y cómo se llena

- **Solo tú.** La galería es para el propietario del relay. Un [enlace
  compartido de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) no tiene 🖼️ Media,
  y ningún agente puede leerla con `relay_tool`, ni en este relay ni en uno
  emparejado.
- **Solo lo que nombró un mensaje.** La galería sirve un archivo solo a través
  de su entrada en el índice, así que solo un archivo al que se refirió un
  mensaje. Vuelve a comprobar la ruta en cada solicitud, y no sirve una imagen o
  un vídeo local cuyos primeros bytes no corresponden a su nombre.
- **El índice.** El relay guarda un índice de los archivos multimedia en su
  [base de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#database) y añade un
  mensaje cuando se escribe. Tras la actualización a 0.9.25 indexa los mensajes
  antiguos en segundo plano, en tramos cortos; hasta que termina, la galería
  muestra lo indexado y dice cuánto queda: `Indexing older messages… (1250
  left)`.
- **Tras perder la conexión.** Las imágenes en pantalla que no pudieron cargarse
  mientras el relay no estaba se cargan de nuevo en cuanto vuelve. Una que
  quedó fuera de la vista espera a la siguiente reconexión.

<a id="formulas"></a>

## Fórmulas

Las matemáticas y la química se componen con KaTeX, en las respuestas y en el
razonamiento. Las fórmulas químicas usan `\ce{…}`, de la extensión mhchem de
KaTeX, que la página carga junto con KaTeX. <kbd>Nuevo en 0.9.26</kbd> Una fórmula se lee
solo a partir de sus delimitadores, nunca se adivina por el texto dentro de un
paréntesis o un corchete.

<a href="https://oar.sh/assets/shots/maths-reply.es.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/maths-reply.es.png?v=0.9.46"><img src="https://oar.sh/assets/shots/maths-reply.es.light.png?v=0.9.46" alt="Vista de escritorio de OAR con una respuesta que explica cómo ordena sus resultados una búsqueda en la documentación: la fórmula de BM25 como una ecuación destacada y centrada, y sus términos como fórmulas en línea en tres viñetas"></picture></a>

| Escribes | Resultado |
|---|---|
| `$E = mc^2$` o `\(E = mc^2\)` | Fórmula en línea, dentro de la línea de texto. |
| `$$\int_0^1 x\,dx$$` o `\[ … \]` | Una fórmula destacada en su propia línea, centrada. |
| Un bloque de código con el lenguaje `math` <kbd>Nuevo en 0.9.26</kbd> | Una fórmula destacada, en cuanto el bloque se cierra. |
| `$\ce{2H2 + O2 -> 2H2O}$` | Una ecuación química. |

Un bloque `math` delimitado contiene solo la fórmula:

~~~text
```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```
~~~

Una fórmula destacada se abre con `$$` o `\[` al principio de una línea y
llega hasta la línea que termina en `$$` o `\]`, en una sola línea o en
varias.
<kbd>Nuevo en 0.9.26</kbd> También puede abrirse al final de una línea, como en
`So: $$`, y cerrarse en una línea propia. Dentro de una frase, `$$x^2$$` sin
espacios dentro también es una fórmula destacada. `\[ x^2 \]` en una sola
línea necesita un espacio dentro de ambos extremos, esté donde esté; `\[x^2\]` sin ellos es texto. Antes de 0.9.26 todo `\[…\]`
de una sola línea era una fórmula.

<kbd>Nuevo en 0.9.27</kbd> Un entorno que KaTeX compone como fórmula destacada, escrito al
principio de una línea sin `$$` alrededor, es una fórmula destacada hasta la
línea que termina con su `\end{…}`: `align`, `align*`, `equation`, `gather`, `alignat`,
`cases`, las matrices (`matrix`, `pmatrix`, `bmatrix`, `Bmatrix`, `vmatrix`,
`Vmatrix`, `smallmatrix`), `array`, `CD` y sus variantes. Solo esos cuentan:
`\begin{itemize}` o `\begin{document}` es texto, y también lo es un `\begin`
dentro de una frase. Antes de 0.9.27 un entorno así se mostraba sin componer
y perdía sus `\\`.

~~~text
\begin{align*}
  a &= b + c \\
  d &= e - f
\end{align*}
~~~

<kbd>Nuevo en 0.9.27</kbd> Un punto, una coma o unas comillas de cierre justo detrás de
una fórmula en línea se quedan en la línea de la fórmula.

<kbd>Nuevo en 0.9.27</kbd> `\def`, `\gdef` y `\newcommand` en una fórmula valen para las
fórmulas posteriores del mismo mensaje, en orden de lectura, y solo para ese
mensaje. Redefinir uno de los comandos propios de KaTeX se rechaza, como hace
KaTeX.

<kbd>Nuevo en 0.9.26</kbd> Un signo de porcentaje en una fórmula de una línea se muestra,
como en `$50%$`; en TeX empezaría un comentario.

<kbd>Nuevo en 0.9.26</kbd> El TeX entre paréntesis o corchetes sin más ya no se compone.
Antes de 0.9.26 una fórmula entre paréntesis normales se componía cuando
parecía TeX, y también las líneas entre un `[` y un `]` sueltos que usaban un
comando de TeX. Las respuestas antiguas siguen las reglas nuevas cuando se
vuelven a mostrar, así que ese texto aparece en ellas tal como se escribió.

<a id="dollars"></a>

### Signos de dólar y precios

<kbd>Nuevo en 0.9.26</kbd> Un `$` suelto abre una fórmula solo donde las matemáticas se
escriben así: al principio del texto, o después de un espacio, un paréntesis,
corchete o llave de apertura, unas comillas, un guion o un carácter no ASCII, como el
de un texto chino o japonés, y sin espacio después. El siguiente `$` la cierra,
justo después de la fórmula y antes de un espacio, un signo de puntuación, un
guion, un carácter no ASCII, una etiqueta HTML o el final; `$n$th` también funciona. Una
fórmula puede ocupar hasta un salto de línea.

Así, precios como `it cost $5 and $9`, `$5/$10` y `$5 or 10$`, y variables de
shell como `$HOME/$PATH` y `$(date)` quedan como texto sin formato, y `$x^2$`
es una fórmula. `\$` siempre es un signo de dólar normal.

<a id="not-formulas"></a>

### Lo que queda como texto <kbd>Nuevo en 0.9.26</kbd>

- Todo lo que está en un fragmento de código o en un bloque de código, salvo
  un bloque con el lenguaje `math`.
- Una ruta de Windows como `C:\Program Files\(x86)`.
- Los corchetes escapados: `\[1\]`, `\[x\]` y `## \[Unreleased\]`.
- `$...$` con solo puntos entre los signos.
- Un `$` o `$$` que no se cierra. Una respuesta que todavía está llegando lo
  muestra como texto hasta que llega el signo de cierre.
- El TeX entre paréntesis o corchetes sin más.
- Todas las fórmulas de un mensaje de más de 100.000 caracteres.

<a id="formula-errors"></a>

### Entrada no válida

Una fórmula que KaTeX no puede leer no rompe la respuesta. <kbd>Nuevo en 0.9.26</kbd> Se
muestra tal como se escribió, en el color de texto normal. Antes de 0.9.26 el
texto fuente aparecía en el color de error.

<a id="formulas-agents"></a>

### Lo que se dice a los agentes <kbd>Nuevo en 0.9.26</kbd>

Una vez por sesión, al agente se le dice qué notación se
muestra como fórmula: `$…$` en una frase y `$$…$$` en líneas propias, también
`\(…\)` y `\[…\]`, que el TeX entre paréntesis o corchetes sin más no, y que
un importe en dólares queda como texto. Así, un modelo que escribiría TeX
entre paréntesis sin más usa `$…$` en su lugar. Reciben esta nota Claude,
Claude API, DeepSeek, Cursor, Grok, GitHub Copilot y OpenAI; Claude Cloud no
la recibe. El prompt que muestra una
transcripción deja fuera esta nota. Una sesión cuyo worker arrancó antes de la
actualización a 0.9.26 la recibe cuando obtiene un worker nuevo.

<a id="code-blocks"></a>

## Bloques de código

Un bloque delimitado con nombre de lenguaje se resalta. Sin él, el resaltado
adivina el lenguaje. Cada bloque tiene un botón **Copy** en su esquina superior
derecha, <kbd>Nuevo en 0.9.26</kbd> en una franja propia encima de la primera línea, así
que una línea larga ya no queda debajo de él. Copia solo el código, y la
etiqueta cambia un momento a **✓ Copied**
(Copiado), o a **Copy failed** (Error al copiar). Las líneas largas no se
ajustan: el bloque se desplaza en horizontal.

<a id="links"></a>

## Enlaces

- Un enlace a una dirección web se abre en una pestaña nueva. La página que se
  abre no puede acceder de vuelta a OAR.
- Un nombre de archivo o una ruta escrita como texto normal en una respuesta (no
  en un fragmento de código ni en un enlace), con la terminación de un tipo de
  archivo conocido, como `src/app.js`, se convierte en un enlace que abre el
  archivo en el [visor](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29#links) de la app en lugar de en una pestaña nueva.
- Solo se conservan los enlaces `http`, `https` y `mailto` y las direcciones
  dentro de OAR. Los demás tipos se eliminan.

<a id="markdown"></a>

## Otro Markdown

Las respuestas usan Markdown estándar: encabezados, negrita y cursiva, tachado,
citas, listas con viñetas y numeradas, tablas, líneas horizontales y código en
línea. Las tablas ocupan el ancho del mensaje. El HTML de una respuesta se
muestra como texto.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/media/">oar.sh/es/docs/conversation/media/</a>. Los cambios hechos aquí se sobrescriben.</sub>
