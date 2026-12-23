<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-file-browser) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E6%B5%8F%E8%A7%88%E5%99%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E7%80%8F%E8%A6%BD%E5%99%A8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**📁 Browse files** (Explorar archivos) muestra los archivos de la máquina del relay sin salir de la
conversación: la carpeta en la que trabaja el agente, el resto de la máquina y
la carpeta que guarda la propia sesión del agente. Lo usas para ver qué cambió
el agente, para abrir un archivo, para copiar una referencia para tu siguiente
mensaje y para poner orden. El mismo explorador elige una carpeta cuando
[inicias una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#folder) o cambias su
carpeta de trabajo.

<a id="open"></a>

## Abrirlo

| Dónde | Control |
|---|---|
| Escritorio | El botón **📁** en la fila del [área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#controls) (información sobre herramientas **Browse files**). |
| Teléfono | El botón **🗂️** en la fila del área de redacción, con la información sobre herramientas **Open file explorer** (Abrir el explorador de archivos). |

El explorador se abre como un cuadro de diálogo sobre la conversación. Su
título indica en qué raíz estás: **Repository Browser** (Explorador del
repositorio), **Drives Browser** (Explorador de unidades) o **Session
Browser** (Explorador de la sesión). Ciérralo con **×** o con Escape.

En un escritorio, el cuadro de diálogo tiene dos paneles uno junto al otro. El
panel izquierdo, **File tree** (Árbol de archivos), solo muestra carpetas. El
panel derecho muestra los archivos de la carpeta abierta, con una barra de
ruta encima. En un teléfono, los dos paneles van uno encima del otro, con el
árbol arriba. Haz clic en una carpeta del árbol para abrirla. **⌖ Focus**
(Enfocar) pliega el árbol hasta la carpeta abierta. Un contador al lado
muestra cuántas entradas contiene el árbol, por ejemplo `12 nodes` en el
workspace y `12 entries` en los demás casos.

**List** (Lista) e **Icons** (Iconos) cambian el panel de archivos entre filas
y tarjetas. Las tarjetas muestran una miniatura para las imágenes.

<a id="roots"></a>

## Las tres raíces

Tres botones a la izquierda de la barra de herramientas eligen lo que muestra
el explorador.

| Botón | Raíz | Qué muestra |
|---|---|---|
| 💼 | Workspace | La carpeta de trabajo de la conversación, como un árbol que empieza en esa carpeta. |
| 📀 | Unidades | Toda la máquina. En Windows, la lista de letras de unidad que indica el sistema, como `C:`. En Linux y macOS, la carpeta `/`. |
| 🕵️ | Sesión | La carpeta propia de la sesión (consulta [Por proveedor](#by-provider)). El botón está desactivado mientras la conversación no tiene ninguna. |

<a id="workspace"></a>

### Qué carpeta es el workspace

La raíz del workspace es la carpeta de trabajo de la conversación. Sigue a la
conversación que tienes abierta, y una sesión en curso conserva la carpeta en
la que realmente trabaja. **🗂️ Change CWD** (Cambiar la carpeta de trabajo)
en el menú `︙` de la conversación la cambia para el siguiente arranque del
agente, o al instante con **🚀 Set new CWD and (re)launch** (Fijar la nueva
carpeta de trabajo e iniciar o reiniciar); consulta
[Cambiarla más tarde](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#change-cwd).
Cuando cambia la carpeta de trabajo, el explorador descarta lo que tenía
abierto y muestra la carpeta nueva. Escribir `cd` en un mensaje del chat no
mueve el explorador.

Un chat de [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29) no tiene carpeta de trabajo en tu máquina ni explorador
de archivos: el agente trabaja en un clon en Anthropic.

<a id="drives"></a>

### Las unidades y la carpeta de la sesión

La raíz de unidades llega a toda la máquina, no solo a la carpeta de trabajo. La lista de carpetas permitidas que limita dónde puede empezar un chat
([`workspaceRootAllowList`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29#workspace), consulta
[Limitar dónde pueden empezar los chats](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#allow-list))
no limita lo que puedes explorar.

La carpeta de la sesión enumera los archivos que el proveedor del agente
guarda para esta sesión. Puedes mirarlos y abrirlos. En el **Session Browser**,
el explorador solo ofrece **New folder** (Nueva carpeta): ni **Rename**
(Renombrar) ni **Delete** (Eliminar). Es una regla de la página, no del
relay. La misma carpeta, abierta a través de 📀, ofrece **Rename** y
**Delete**, y el relay no los rechaza.

<a id="toolbar"></a>

## La barra de herramientas

| Control | Qué hace |
|---|---|
| 💼 📀 🕵️ | Cambian la raíz (consulta arriba). |
| **List**, **Icons** | Cambian el panel de archivos entre filas y tarjetas. |
| **Hidden: Off** / **Hidden: On** (Ocultos: Desactivado / Activado) | En el workspace: muestra u oculta las entradas cuyo nombre empieza por un punto, en todas las plataformas. En las raíces de unidades y de sesión, el botón dice **Hidden/System: Off** / **Hidden/System: On** (Ocultos/Sistema: Desactivado / Activado). En Linux y macOS abarca los nombres que empiezan por un punto. En Windows abarca las entradas con el atributo oculto o de sistema, y un nombre que empieza por un punto se muestra en cualquier caso. |
| **Heavy: Off** / **Heavy: On** (Pesadas: Desactivado / Activado) | Muestra u oculta las carpetas llamadas `.git` y `node_modules` (con cualquier combinación de mayúsculas) en el workspace. En las demás raíces dice **Heavy: n/a** (Pesadas: n/d) y está desactivado. |
| **Refresh** (Actualizar) | Vuelve a leer la raíz abierta. Las carpetas que tenías desplegadas y la carpeta abierta se quedan como estaban. |
| **📁+ New folder** | Crea una carpeta en la carpeta abierta (consulta [Carpetas y archivos](#changes)). |
| **💾 Upload** (Subir) | <kbd>Nuevo en 0.9.46</kbd> Sube archivos a la carpeta abierta (consulta [Subir archivos](#upload)). |

Hidden y Heavy están ambos desactivados la primera vez. Un nombre oculto que
además es pesado necesita los dos interruptores. Un cambio surte efecto al
instante y actualiza el árbol.

Tu navegador recuerda los filtros: Hidden para el workspace, Hidden para las
raíces de unidades y de sesión (un solo ajuste para ambas) y Heavy. No
recuerda la raíz, la vista ni qué carpetas estaban abiertas; eso dura mientras
la página sigue abierta, y sobrevive a **Refresh** y a cerrar y volver a abrir
el cuadro de diálogo, pero no a recargar la página.

<a id="open-file"></a>

## Abrir un archivo

Haz clic en un archivo del panel de archivos para abrirlo en el [visor de archivos](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29). En el selector
de carpetas (abajo) no se pueden abrir archivos.

<a id="references"></a>

## Hacer referencia a un archivo o una carpeta en tu mensaje

Dos controles copian una referencia al portapapeles, entre comillas
invertidas. No la ponen en el área de redacción: la pegas tú en tu mensaje.

| Control | Dónde | Copia |
|---|---|---|
| **Copy `@folder`** (Copiar @folder) | La barra de ruta encima del panel de archivos, en cuanto hay abierta una carpeta distinta de la raíz del workspace (en Linux y macOS cuenta la raíz de unidades `/`). | `@folder:` y la ruta de la carpeta abierta. |
| El título de un archivo abierto | En la parte superior del visor de archivos. Haz clic en él. | `@file:` y la ruta del archivo. |

En el workspace, la ruta es relativa a la carpeta de trabajo, como
`@folder:src/components`. En las raíces de unidades y de sesión es la ruta
completa en la máquina. Lo que recibe el agente por una referencia, y cómo se
adjuntan las imágenes, está en
[Referencias a archivos](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#file-references).

<a id="changes"></a>

## Carpetas y archivos

<kbd>Nuevo en 0.9.10</kbd>
Puedes crear carpetas, renombrar archivos y carpetas, y eliminarlos. Esto
funciona en el workspace y en las unidades. En la carpeta de la sesión, el explorador solo ofrece carpetas nuevas.

<a id="new-folder"></a>

### Nueva carpeta

**📁+ New folder** abre un campo de nombre en la parte superior del panel de
archivos. Escribe el nombre y pulsa Enter: la carpeta se crea dentro de la
carpeta abierta y el explorador la abre. Escape cancela. Un aviso dice `Folder "name" created.`
Un nombre que ya existe, o que el sistema rechaza, se indica bajo el campo y
el campo se queda abierto. El botón está desactivado mientras no hay nada que
pueda contener una carpeta, como la lista de unidades de Windows.

<a id="upload"></a>

### Subir archivos <kbd>Nuevo en 0.9.46</kbd>

**💾 Upload**, junto a **New folder**, o **Upload here** (Subir aquí) en el
menú de una carpeta, elige uno o varios archivos de tu dispositivo y los sube
a la carpeta abierta, hasta 512 MB cada uno. En un escritorio también puedes
soltar archivos desde tu gestor de archivos sobre el panel de archivos; las
carpetas que vengan en lo que sueltas se dejan fuera. Funciona en el
workspace, en las unidades y en la carpeta de la sesión.

<a href="https://oar.sh/assets/shots/file-browser-upload.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/file-browser-upload.png?v=0.9.46"><img src="https://oar.sh/assets/shots/file-browser-upload.light.png?v=0.9.46" alt="El explorador de archivos de OAR con 📁+ New folder y 💾 Upload en su barra de herramientas y la pregunta Replace notes.md? A file with this name is already in the folder, con Replace y Skip, sobre la lista de la carpeta; un aviso arriba dice Uploading 2 files…"></picture></a>

- Un nombre que ya existe pregunta **Replace <name>?** (¿Reemplazar <name>?)
  con **Replace** (Reemplazar) o **Skip** (Omitir), archivo por archivo. Una carpeta con
  ese nombre nunca se reemplaza.
- Un archivo reemplazado conserva su modo.
- La lista se actualiza al final, y una línea breve dice cuántos se subieron,
  se omitieron o fallaron. Los errores del disco se dicen con palabras
  sencillas.
- Un proxy o un túnel delante del relay puede permitir menos de 512 MB por
  petición.
- En Windows se rechazan los nombres que Windows reserva, igual que para las
  carpetas nuevas y los cambios de nombre (consulta
  [Nombres y enlaces](#rules)).

<a id="context-menu"></a>

### El menú contextual

Haz clic derecho en una carpeta del árbol o en un archivo del panel de
archivos. En un teléfono, mantén pulsado. El menú ofrece:

| Entrada | En | Qué hace |
|---|---|---|
| **📁 New folder here** (Nueva carpeta aquí) | Carpetas | Abre la carpeta y muestra en ella el campo de nombre. |
| **Rename** | Archivos y carpetas | Convierte el nombre en un campo. Enter guarda, Escape cancela, y un nombre sin cambios equivale a cancelar. |
| **Delete** | Archivos y carpetas | Abre el cuadro de diálogo de eliminación. |

Rename y **Delete** no se ofrecen para una raíz (la carpeta de trabajo, `/` o
una unidad), ni para nada del **Session Browser**. Una carpeta que renombras conserva su sitio en el árbol
y sigue abierta.

<a id="delete"></a>

### Eliminar

**Delete** pregunta primero al relay qué se eliminaría, y el cuadro de diálogo
te lo dice antes de que se quite nada:

| Lo que eliminas | El cuadro de diálogo dice |
|---|---|
| Un archivo | `Delete the file name?` |
| Una carpeta vacía | `Delete the empty folder name?` |
| Una carpeta con contenido | `Delete the folder name and everything in it?` y `It contains 12 files and 3 folders.` A partir de 10.000 entradas el recuento se detiene y el cuadro de diálogo dice `more than 10,000 entries`. |

Para una carpeta con contenido, el botón rojo **🗑 Delete** sigue desactivado
hasta que escribes el nombre de la carpeta en el campo **Type the folder name
to confirm** (Escribe el nombre de la carpeta para confirmar). Eliminar quita
el archivo o la carpeta del disco; no va a ninguna papelera.

<a id="rules"></a>

### Nombres y enlaces

- Un nombre es un solo segmento: no puede estar vacío, ni ser `.` o `..`, no
  puede contener `/` ni `\`, y tiene como máximo 255 bytes.
- Cuando el relay se ejecuta en Windows, un nombre tampoco puede contener `< > : " | ? *` ni
  caracteres de control, no puede terminar en punto ni en espacio, y no puede
  ser un nombre que Windows reserva, como `con` o `nul`; <kbd>Nuevo en 0.9.46</kbd>
  tampoco `CONIN$`, `CONOUT$` ni los puertos escritos con dígitos en
  superíndice (`COM¹`, `LPT²`, …).
- Los nombres se comparan exactamente: un nombre que ya está en la carpeta se
  rechaza con `That name is already taken`. Cambiar solo las mayúsculas de un
  nombre está permitido.
- Un enlace (un enlace simbólico) nunca se renombra ni se elimina: el relay lo
  rechaza con `Links cannot be changed here`. El árbol del workspace no
  enumera enlaces. En Linux y macOS, las raíces de unidades y de sesión sí los
  enumeran, y muestran un enlace a una carpeta como una carpeta, así que
  puedes abrirlo y leer a través de él; solo el enlace en sí está protegido.
  Una ruta que pasa por un enlace a una carpeta sigue llegando a la carpeta de
  detrás. En el workspace, un enlace que lleva fuera de la carpeta de trabajo
  se rechaza como ruta no válida.
- Un cambio que el sistema operativo no permite se indica como `Permission
  denied`. Un renombrado o una eliminación rechazados aparecen como aviso; una
  carpeta nueva rechazada aparece bajo el campo de nombre.
- <kbd>Nuevo en 0.9.27</kbd> Los archivos propios del relay, `relay-secrets.json`, la base
  de datos y `config.json`, y cualquier carpeta que contenga alguno, no se
  pueden renombrar, mover ni eliminar aquí, lo pida quien lo pida: el relay
  responde `403 FILE_PROTECTED`. Consulta [Archivos que el relay nunca
  sirve](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#protected-files).

<a id="picker"></a>

## Como selector de carpetas

El mismo explorador elige una carpeta para **New chat** (Nuevo chat) y para
**🗂️ Change CWD**: pulsa **📁** junto al campo de ruta. El explorador se abre
en la raíz de unidades, una barra en la parte inferior muestra la carpeta
seleccionada (o `Select a folder…`), y **✅ Use this folder as CWD** (Usar esta
carpeta como carpeta de trabajo) la devuelve. Las tres raíces siguen
disponibles. En este modo los archivos no se abren, y no se ofrecen **Rename**
ni **Delete**; **📁+ New folder** y **📁 New folder here** funcionan, así que
puedes crear una carpeta de proyecto y elegirla de una vez. Consulta
[La carpeta de trabajo](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#folder).

<a id="limits"></a>

## Límites

- El árbol del workspace carga una carpeta cada vez, cuando la abres. Los
  nombres ocultos y pesados se omiten hasta que los activas.
- Una carpeta que el relay no puede leer se abre vacía en lugar de mostrar un
  error. Las entradas que no puede leer se omiten de la lista.
- La raíz de la sesión está vacía, no da error, en una sesión de Claude o
  DeepSeek que aún no ha escrito ningún archivo.

<a id="by-provider"></a>

## Por proveedor

El explorador es el mismo con todos los proveedores que trabajan en una
carpeta de la máquina del relay. Lo que cambia es la carpeta de la sesión
detrás de 🕵️.

| Proveedor | La carpeta de la sesión (🕵️) |
|---|---|
| GitHub Copilot | La carpeta de la runtime para la sesión, en `~/.copilot/session-state` (o la carpeta que indique `COPILOT_SESSION_STATE_DIR`). Desactivado hasta que la carpeta existe. |
| OpenAI | Como en GitHub Copilot: los chats de OpenAI se ejecutan en la runtime de Copilot, así que la carpeta es del mismo tipo. |
| OpenAI Image | La misma carpeta de estado de sesión de Copilot; las imágenes generadas están en ella, en `generated-images`. Consulta [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-storage). |
| Claude | La carpeta de la sesión en la zona de proyectos del Agent SDK, dentro de `~/.claude/projects` (o `CLAUDE_CONFIG_DIR`), con la transcripción de la sesión (un archivo `.jsonl`) en la lista. La carpeta en sí solo aparece cuando la sesión escribe archivos de subagents o de resultados de herramientas. Consulta [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#session). |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude, pero en la carpeta de Claude Code propia de DeepSeek: dentro de `data/deepseek-claude/projects` en la [carpeta de estado](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#state-folder) del relay, nunca en `~/.claude`. Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session). |
| Claude Cloud | Sin explorador de archivos: el agente trabaja en un clon en Anthropic, y no hay carpeta de trabajo ni carpeta de sesión en tu máquina. Consulta [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29). |
| Cursor | El almacén del agente para la sesión, una carpeta por conversación creada en su primer turn. Consulta [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29). |
| Grok | Ninguna: el relay no guarda carpeta de sesión para Grok, así que el botón sigue desactivado. |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/files/file-browser/">oar.sh/es/docs/files/file-browser/</a>. Los cambios hechos aquí se sobrescriben.</sub>
