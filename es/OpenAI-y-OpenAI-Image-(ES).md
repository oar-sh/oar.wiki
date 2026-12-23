<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) · [Deutsch](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR ofrece dos proveedores que funcionan con tu propia clave de API de OpenAI, y
guardas la clave una sola vez para ambos.

- **OpenAI (BYOK)** es un agente de programación. Es la runtime de GitHub Copilot,
  dirigida a la API de OpenAI (o a un endpoint compatible) con tu clave en lugar
  de los modelos de un plan de Copilot. Lee archivos, ejecuta comandos y edita
  código como una conversación de Copilot.
- **OpenAI Image (BYOK)** no es un agente. Es un chat en el que cada mensaje se
  convierte en una solicitud a la API Images de OpenAI, y cada respuesta es una o
  varias imágenes. <kbd>Nuevo en 0.9.25</kbd> Un agente en otra sesión también puede
  manejar uno; consulta [Agentes en chats de imágenes](#image-agents).

Ambos se facturan a tu cuenta de OpenAI. Los dos necesitan la CLI de GitHub
Copilot instalada en el host del relay y ejecutada una vez, sin iniciar
sesión, <kbd>Nuevo en 0.9.33</kbd> en la versión 1.0.113 o posterior: el agente de OpenAI corre sobre la runtime de Copilot, y el worker de
un chat de imágenes es el de Copilot, aunque sus imágenes vengan del relay.
**Settings → Providers → Copilot** (Ajustes → Proveedores → Copilot) puede
instalarla; consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install).

<a id="setup"></a>

## Configurarlo

Abre [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#openai) (Ajustes → Proveedores → OpenAI).

| Campo | Qué es | Predeterminado |
|---|---|---|
| **OpenAI API key** (Clave de API de OpenAI) | Tu clave. Hasta que se guarda una clave, el texto de ejemplo muestra el comienzo de una clave de OpenAI; después dice `Saved API key (enter to replace)`. | ninguno |
| **Enable OpenAI API key for New Chat model selection** (Activar la clave de API de OpenAI en la selección de modelo de los chats nuevos) | Ofrece OpenAI (BYOK) y OpenAI Image (BYOK) en **New Chat** (Nuevo chat). Se activa en cuanto guardas una clave, y no está disponible hasta que existe una clave. | activado tras el primer guardado |
| **Base URL** (URL base) (opcional) | Adónde van las solicitudes. Déjalo vacío para usar el propio OpenAI. | `https://api.openai.com/v1` |

<kbd>Nuevo en 0.9.43</kbd> Ya no hay campo **OpenAI model ID** (ID de modelo de OpenAI): un
chat empieza con el modelo que nombra. Antes de 0.9.43 ese campo fijaba el
modelo predeterminado, `gpt-4o`.

Pulsa **Save OpenAI settings** (Guardar los ajustes de OpenAI). El relay pide
entonces al endpoint su lista de modelos (`/models` bajo la URL base) y añade lo
que encuentra a los selectores de modelo. Si eso falla, los ajustes se guardan
igualmente y una notificación dice por qué; los modelos anteriores se mantienen.

La clave se almacena en la [base de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#database) del relay en el host. El campo no vuelve a
mostrarla nunca: una vez guardada una clave, su texto de ejemplo dice `Saved API key (enter to
replace)`. Déjalo en blanco para conservar la clave guardada, o escribe una nueva
para reemplazarla.

La línea de estado bajo los campos te dice en qué punto estás:

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>Nuevo en 0.9.46</kbd> El estado bajo la clave dice si la clave funciona: *saved, not
tested yet* (guardada, aún sin probar) hasta que se hace una llamada con ella,
y después el resultado de la última llamada real (la lista de modelos, un
turn de imagen o el paso de audio de una pipeline), con el error de OpenAI
cuando falló. Una clave o una URL base nuevas vuelven a quedar sin probar. Los
errores de OpenAI nunca muestran ninguna parte de la clave: su respuesta de
clave incorrecta cita la clave enmascarada, y esa cita se corta, igual que
cualquier trozo más largo de la clave guardada.

<kbd>Nuevo en 0.9.30</kbd> Mientras falta la CLI de Copilot, la subpestaña también dice
*Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login
is needed.* (Necesita la CLI de GitHub Copilot: los chats de OpenAI se ejecutan
en su worker. No hace falta iniciar sesión en Copilot.) con un botón
**Install** (Instalar), que instala la CLI como lo hace la
[subpestaña Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install). OpenAI no
necesita el [interruptor](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch) de Copilot.

<a id="off"></a>

### Desactivarlo o quitar la clave

| Haces | Qué pasa |
|---|---|
| Desactivar el interruptor de activación | **New Chat** deja de ofrecer ambos proveedores. La clave y la lista de modelos siguen guardadas. Las conversaciones que aún no han enviado ningún mensaje se quedan donde están. |
| Pulsar **Remove saved key** (Quitar la clave guardada) | Tras una confirmación, se eliminan la clave y la lista de modelos y OpenAI se desactiva. <kbd>Nuevo en 0.9.24</kbd> Qué modelos estaban activados se conserva para una clave que se añada más tarde. <kbd>Nuevo en 0.9.30</kbd> No se mueve ninguna conversación: una que aún no ha enviado ningún mensaje conserva OpenAI, y su primer mensaje falla en el worker hasta que se vuelva a guardar una clave. Antes de 0.9.30 esas conversaciones pasaban a Copilot. |
| Pulsar **Remove saved key** mientras una conversación de OpenAI tiene un mensaje o un elemento en cola | Se rechaza. Una alerta muestra `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.` y la clave se mantiene. |

Aquí los chats de imágenes cuentan como conversaciones de OpenAI. En la práctica,
la clave solo se puede quitar una vez eliminadas todas las conversaciones de
OpenAI u OpenAI Image que tengan algún mensaje. Si solo quieres dejar de tener
chats nuevos de OpenAI, desactiva el interruptor en su lugar. Las conversaciones
de otros proveedores no importan.

<a id="base-url"></a>

## Otro endpoint

Pon en **Base URL** la dirección de cualquier endpoint que hable la API de
OpenAI, por ejemplo `https://llm.example.com/v1`, y en **OpenAI API key** la
clave que espera ese endpoint. El agente habla con él para las conversaciones, y
el relay para la detección de modelos y para las imágenes. Volver a guardar la
dirección predeterminada borra el valor almacenado.

El agente necesita un modelo que admita llamadas a herramientas y streaming, con
una ventana de contexto de al menos 128k tokens para obtener los mejores
resultados. Ese es el requisito de la CLI de Copilot para cualquier modelo con
clave propia; OAR no lo comprueba. Un chat de imágenes necesita un endpoint con
la ruta de generación de imágenes y, para las ediciones, la ruta de edición de
imágenes, y que liste un modelo de imagen.

<a id="agent"></a>

## OpenAI, el agente

Elige **OpenAI (BYOK)** como **Provider** (Proveedor) en **New Chat**. La lista
de modelos es la guardada para tu clave. <kbd>Nuevo en 0.9.24</kbd> [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models)
(Seleccionar modelos → OpenAI) elige cuáles de sus modelos ofrecen los
selectores. La conversación se comporta entonces
como una conversación de Copilot: el mismo campo **Mode** (Modo), la queue, la
corrección del rumbo, las tarjetas de pregunta y las herramientas de archivos.
Consulta [Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29)
para el cuadro de diálogo y [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) para
los modos.

Lo que se deriva de funcionar sobre la runtime de Copilot:

- **El mismo worker que Copilot.** Cada conversación corre en un worker sin
  interfaz sobre el SDK que viene con la CLI de Copilot, así que tiene
  [corrección del rumbo](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#sending), el [panel de tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#panel) y
  [tarjetas de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) como Copilot;
  consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#worker).
- **El modelo queda fijado.** Después del primer mensaje, el área de redacción
  queda bloqueada en el modelo con el que empezó la conversación, y la nota de
  bloqueo bajo **Model** (Modelo) en los ajustes del área de redacción lo indica.
- **El reasoning effort depende del modelo.** Las opciones de **Reasoning effort**
  siguen el nombre del modelo. La primera opción está preseleccionada salvo que
  la última vez usaras otra.

  | El nombre del modelo empieza por | Opciones |
  |---|---|
  | `gpt-5`, `codex` | `none`, `low`, `medium`, `high`, `xhigh` |
  | `o1`, `o3`, `o4` | `low`, `medium`, `high` |
  | cualquier otra cosa | `none` |

- **Formato de transmisión.** Los modelos `gpt-5`, `codex-`, `o1`, `o1-`, `o3`,
  `o3-` y `o4-` usan la Responses API; los demás usan Chat Completions. Esto
  importa si tu endpoint solo admite una de las dos.
- **Sin consumo del plan.** Los turns de OpenAI no tienen línea de consumo bajo la
  respuesta ni entrada en [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#openai) (Ver consumo); esas son solo para Copilot. La compactación, los reinicios y
  la reanudación funcionan como en Copilot: consulta [Compactación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) y
  [Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29).

<a id="image"></a>

## OpenAI Image, el chat de imágenes

Un chat de imágenes sirve para crear y retocar imágenes a partir de una
descripción. No hay agente: el relay envía tu mensaje a la API Images y muestra
en el chat lo que vuelve.

<a id="image-start"></a>

### Iniciar uno

1. Abre **New Chat** y pon **Provider** en **OpenAI Image (BYOK)**. Aparece junto
   a **OpenAI (BYOK)** en cuanto OpenAI está activado.
2. Elige un **Model**. Solo se listan modelos de imagen: aquellos cuyo
   nombre empieza por `gpt-image-` o `dall-e-`. La detección de modelos del relay
   solo conserva los nombres que empiezan por `gpt-`, `chatgpt-`, `o1`, `o3`,
   `o4-`, `codex-` u `openai/`, así que los modelos `gpt-image-*` se encuentran
   en tu endpoint, y un modelo `dall-e-*` no. Antes de 0.9.43 un modelo
   `dall-e-*` aparecía si introducías su ID como **OpenAI model ID**. Si no se
   lista ningún modelo de imagen, no hay nada que elegir.
3. Fija **Quality** y **Size** (Calidad / Tamaño).
4. Pulsa **Start chat** (Iniciar chat) y luego describe la imagen.

Un chat con un modelo que no es de imagen se rechaza: `OpenAI image provider requires an
image model (received "model-name")`.

| Selector | Opciones | Predeterminado |
|---|---|---|
| **Quality** | `auto`, `low`, `medium`, `high` | La opción que usaste la última vez (comparte la memoria de **Reasoning effort**); si no, `auto` |
| **Size**, `gpt-image-*` y otros modelos de imagen | `auto`, `1024x1024`, `1536x1024`, `1024x1536` | El tamaño que usaste la última vez; si no, `auto` |
| **Size**, `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` | El tamaño que usaste la última vez si se ofrece; si no, `1024x1024` |
| **Size**, `dall-e-2` | `256x256`, `512x512`, `1024x1024` | El tamaño que usaste la última vez si se ofrece; si no, `256x256` |

Lo «usado la última vez» se recuerda por navegador. En el chat abierto toman el
relevo los [ajustes](#image-composer) del área de redacción, con más tamaños,
más calidades en los modelos más nuevos y hasta cuatro imágenes por mensaje.
La calidad y el tamaño también se fijan en
[Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#image).

<kbd>Nuevo en 0.9.43</kbd> Un agente que inicia un chat de imágenes sin modelo recibe el
modelo de su propia sesión cuando ese modelo genera imágenes; si no, no se crea
nada y el rechazo lista los modelos de imagen disponibles. Antes de 0.9.43 un
chat así funcionaba con el primero de `gpt-image-2.5-flare`, su snapshot con
fecha y `gpt-image-2` que tuviera la lista de modelos de tu clave; si no, con
el primer modelo `gpt-image-*` de la lista.

<a id="image-composer"></a>

### El área de redacción de un chat de imágenes <kbd>Nuevo en 0.9.25</kbd>

Abre **⚙** en el área de redacción de un chat de imágenes. Junto a **Mode**
(Modo) y **Model** (Modelo), los [ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings)
tienen los campos de imagen:

| Campo | Opciones | Qué fija |
|---|---|---|
| **Preset** (Ajuste predefinido) | **None** (Ninguno), los cinco integrados, los tuyos | Rellena los campos de abajo de una vez, y **Save as preset…** (Guardar como ajuste predefinido…) guarda los campos tal como están. Consulta [Ajustes predefinidos](#image-presets). |
| **Quality**, en el lugar de **Effort** | `auto`, `low`, `medium`, `high`; además `xhigh` y `max` en los modelos `gpt-image-2.5` y `gpt-image-2.6` | Cuánto trabajo se dedica a cada imagen. |
| **Image size** (Tamaño de imagen), en el lugar de **Context window** (Ventana de contexto) | Los tamaños del modelo, y **Custom…** (Personalizado…) en los modelos `gpt-image-*` | El tamaño de cada imagen. |
| **Count** (Cantidad) | 1 a 4 | Imágenes por mensaje. No se muestra para `dall-e-3`, que crea una. |
| **Format** (Formato) | **PNG**, **WebP**, **JPEG** | El tipo de archivo que devuelve OpenAI. Solo modelos `gpt-image-*`. |
| **Background** (Fondo) | **Auto** (Automático), **Transparent** (Transparente), **Opaque** (Opaco) | Si la imagen puede tener fondo transparente. **Transparent** necesita PNG o WebP: con JPEG aparece en gris, y elegir JPEG pone **Auto**. Solo modelos `gpt-image-*`. |

**Custom…** abre un campo bajo el selector con la pista `2048x1152`. Escribe
el ancho y el alto en píxeles, unidos por una `x`; el campo comprueba el tamaño
mientras escribes y dice qué falla, por ejemplo `Enter WIDTHxHEIGHT, e.g.
2048x1152`. Un mensaje con un tamaño que el modelo no acepta no se envía: se
queda en el área de redacción, y el campo dice por qué.

Lo que acepta cada familia de modelos, en el área de redacción y desde los
agentes por igual:

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| Tamaño | `auto`, o cualquier ancho × alto con los dos lados múltiplos de 16, el lado más largo de 3840 como máximo, 3840 × 2160 píxeles en total como máximo y una proporción entre 1:3 y 3:1. `gpt-image-2` y los modelos 2.x posteriores aceptan al menos 655.360 píxeles, como 1024x640 | `1024x1024`, `1792x1024`, `1024x1792` | `256x256`, `512x512`, `1024x1024` |
| Calidad | `auto`, `low`, `medium`, `high`; `xhigh` y `max` en los modelos 2.5 y 2.6 | `standard`, `hd` | `standard` |
| Imágenes por mensaje | 1 a 4 | 1 | 1 a 4 |
| Formato y fondo | PNG, WebP o JPEG; auto, transparente con PNG o WebP, u opaco | ninguno | ninguno |

En un modelo `dall-e-*`, `auto` como tamaño o calidad no envía nada, así que
se aplica el valor predeterminado de OpenAI.

Este navegador guarda el tamaño, la cantidad, el formato, el fondo y el ajuste
predefinido por chat, así que un chat se abre con lo que usaste en él la última
vez. La calidad se guarda con el propio chat.

<a id="image-presets"></a>

### Ajustes predefinidos <kbd>Nuevo en 0.9.25</kbd>

Un ajuste predefinido es un conjunto de opciones de imagen con nombre. Cinco
vienen integrados:

| Ajuste predefinido | Tamaño | Calidad | Formato y fondo |
|---|---|---|---|
| **Draft square** (Borrador cuadrado) | `1024x1024` | `low` | |
| **Photo landscape** (Foto apaisada) | `1536x1024` | `medium` | |
| **Portrait** (Retrato) | `1024x1536` | `medium` | |
| **Wallpaper 4K** (Fondo de pantalla 4K) | `3840x2160` | `high` | |
| **Sticker** (Pegatina) | `1024x1024` | `medium` | PNG, fondo transparente |

Al elegir uno en **Preset**, fija los campos que nombra, y una nota bajo el
selector dice qué fijó. Un campo que el modelo del chat no acepta conserva su
valor, y la nota lo nombra: `Not for dall-e-3: size 3840x2160. Those fields
keep what they show.` Lo que cambies después de elegir un ajuste predefinido
prevalece sobre él.

**Save as preset…** pide un nombre y guarda el tamaño, la calidad, la cantidad,
el formato y el fondo que muestran los campos. Un nombre que ya usaste pregunta
antes: `A preset "Name" exists. Replace it with the options shown now?`

- Como máximo 30 ajustes predefinidos propios, con nombres de hasta 40
  caracteres.
- Un nombre no puede ser el de uno integrado, en ninguna combinación de
  mayúsculas, ni contener caracteres de control o invisibles.
- Tus ajustes predefinidos se guardan en el relay, así que todos los navegadores
  y todos los chats de imágenes los ofrecen, y los agentes pueden nombrarlos.
- Elimínalos en [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#openai)
  (Ajustes → Proveedores → OpenAI), en la lista **Image presets** (Ajustes
  predefinidos de imagen), con **Delete** (Eliminar) junto a cada uno. Los
  integrados llevan la etiqueta *built-in* (integrado) y no se pueden eliminar.

Un mensaje conserva las opciones con las que se envió: un ajuste predefinido
que se cambie o elimine después no cambia un mensaje que aún espera en la cola.

<a id="image-progress"></a>

### Mientras se crea la imagen <kbd>Nuevo en 0.9.25</kbd>

La burbuja de la respuesta muestra cómo llega la imagen:

1. **Making the image** (Creando la imagen), un temporizador (`0:12`) y una
   línea con el tamaño, la calidad, la cantidad y el modelo, por ejemplo
   `1536x1024 · high · 2 images · gpt-image-2.5-flare`. Debajo, una casilla por
   imagen, con la forma del tamaño pedido, así que nada se mueve cuando llega la
   imagen.
2. Dos vistas previas por imagen, según las transmite OpenAI. Cada una ocupa en
   su casilla el lugar de la anterior. Los modelos `dall-e-*` no envían vistas
   previas.
3. Las imágenes terminadas, como respuesta.

Si el primer intento falla y empieza un segundo, aparece *trying again*
(intentándolo de nuevo) junto al temporizador, y las casillas vuelven a empezar.

Las vistas previas son solo para tus navegadores abiertos. No forman parte de
la transcripción, de una [vista compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29), de la
[galería multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery) ni de lo que leen los
agentes, y sus archivos se eliminan cuando termina el turn, haya salido bien o
no.

<a id="image-edit"></a>

### Edición y mensajes de seguimiento

Un mensaje nuevo es una imagen nueva. Para retocar una que ya tienes, usa **Edit
this image** (Editar esta imagen) bajo ella:

1. Pulsa **Edit this image** bajo la imagen. Un chip encima del área de redacción
   dice *Editing* (Editando) y el nombre de la imagen, con un botón para cancelar,
   y el campo de entrada pide `Describe how to edit this image…`.
2. Escribe qué cambiar y envíalo. El relay envía esa imagen exacta y tu texto a la
   ruta de edición de la API Images, y la imagen nueva aparece como respuesta.
3. La imagen nueva también tiene **Edit this image**, y un enlace **Edited from
   previous image** (Editada a partir de la imagen anterior) que vuelve a la
   imagen de la que procede.

Como la edición parte de la imagen bajo la que pulsaste el botón, puedes
ramificar: editar de nuevo una imagen anterior sin que vengan las posteriores. El
chip desaparece después de enviar el mensaje.

También puedes [adjuntar imágenes](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#attachments)
tuyas a un mensaje en un chat de imágenes. <kbd>Nuevo en 0.9.25</kbd> Todas van a la
edición, en el orden en que las adjuntaste, la primera como base; antes de
0.9.25 solo se usaba la primera. El formato y el fondo que fijaste también
llegan a OpenAI.

Antes de 0.9.28, **Edit this image** se podía desactivar con *Generated-image
continuity* (Continuidad de imágenes generadas) en [**Settings →
Features**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#features) (Ajustes → Funciones). Ese
interruptor ya no existe, y el botón siempre está.

<a id="image-storage"></a>

### Dónde se guardan las imágenes

El relay guarda cada imagen generada como un archivo en el host, en la carpeta de
estado de sesión de la CLI de Copilot (`~/.copilot/session-state`, o la carpeta
indicada por `COPILOT_SESSION_STATE_DIR`), bajo la conversación. Las muestra en
el chat desde ahí, y un [enlace compartido de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) también las muestra. Se conservan
mientras exista la conversación; eliminar la conversación elimina sus imágenes.
<kbd>Nuevo en 0.9.25</kbd> Las vistas previas de un turn en curso están a su lado, en una
carpeta `partials`, hasta que termina el turn. Las imágenes también aparecen en
la [galería multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery), marcadas con ✨.

<a id="image-failures"></a>

### Cuando una solicitud falla <kbd>Nuevo en 0.9.25</kbd>

Un mensaje cuesta como máximo dos solicitudes a OpenAI.

- **Tiempo.** OpenAI tiene 3 minutos para una imagen nueva y 5 minutos para una
  edición, incluido el flujo de vistas previas. Los dos límites son
  [`openaiImageGenerateTimeoutMs` y `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29#turns)
  en `config.json`.
- **Otro intento.** Un tiempo de espera agotado, un error del servidor, o una
  conexión o un flujo de vistas previas que se corta, se intenta una segunda
  vez. Si eso también falla, el turn termina con una nota que dice si la
  solicitud puede haberse facturado, como `OpenAI did not answer within 180 s
  (tried twice); the request may have been billed; retry the message.`
- **Sin otro intento.** Un rechazo de OpenAI, entre ellos un límite de
  frecuencia o una cuota agotada, termina el turn enseguida con el mensaje de
  OpenAI: `OpenAI refused the image request (400): …`. Una excepción: un
  endpoint compatible con OpenAI que rechaza los campos de flujo recibe la
  solicitud otra vez sin ellos, y esa es la segunda solicitud.
- **Ambos pueden haberse facturado.** Cuando el segundo intento funciona tras
  un primero que puede haber llegado a OpenAI, la respuesta lo dice tras su
  línea: `Note: OpenAI did not answer the first try within 180 s; it was sent
  once more and the first try may have been billed as well.` Un endpoint inalcanzable también se
  intenta otra vez; si no se pudo llegar a OpenAI, no hay tal nota: `OpenAI could not be reached; nothing was
  billed; retry the message.`
- **Nunca vuelve a la cola.** Un turn de imagen cuya solicitud salió no vuelve
  a la cola, y un reinicio del relay durante la llamada lo termina con una nota
  «may have been billed». Antes de 0.9.25, un turn de imagen fallido volvía a la
  cola hasta cinco veces, cada vez con una solicitud nueva, y terminaba como
  «Relay timeout after 5 attempts».

<a id="image-not"></a>

### Lo que no tiene un chat de imágenes

La solicitud es solo tu texto y, para una edición, las imágenes. Así que no hay
carpeta de trabajo que leer o escribir, ni herramientas, ni preguntas de un
agente, ni corrección del rumbo de un turn en curso, ni tareas en segundo plano,
ni compactación. El campo **Mode** sigue mostrándose, pero no tiene efecto;
consulta [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#openai-image). En el host
del relay no se ejecuta nada salvo la solicitud.

<a id="image-agents"></a>

### Agentes en chats de imágenes <kbd>Nuevo en 0.9.25</kbd>

Un agente en otra sesión, en este relay o en uno emparejado, puede iniciar un
chat de imágenes y darle prompts con el `relay_tool`, con el tamaño, la
calidad, la cantidad, el formato, el fondo o un ajuste predefinido para cada
turn, y con imágenes de los archivos del relay para editar. Sus turns cuestan y
cuentan para el [límite diario](#daily-cap) igual que los tuyos. Consulta
[Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#images) y la
[referencia de `relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#images).

<a id="costs"></a>

## Costes

Ambos proveedores se facturan a tu cuenta de OpenAI, o a la cuenta a la que
pertenezca tu endpoint. OAR no mide el agente de OpenAI: sus turns no tienen
línea de coste, y sus tokens están en la pestaña **Copilot** de
[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#tokens) (Ver consumo). Vigila ese
gasto en el panel de tu proveedor. Un turn del agente puede hacer muchas
solicitudes al modelo, porque cada paso con herramientas es otra ida y vuelta.

<a id="image-costs"></a>

### Lo que cuestan los turns de imagen <kbd>Nuevo en 0.9.25</kbd>

El relay pone precio a cada intento de un turn de imagen cuando termina, a
partir del consumo que informa OpenAI y de los precios publicados de OpenAI para
ese modelo, que OAR guarda en una tabla propia. Lo ves en tres sitios:

- **La línea de la respuesta** termina con el coste:
  `2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`. Añade *(estimate)*
  cuando una parte es una estimación, y *(price unknown, estimated)* para un
  modelo que la tabla no conoce. A partir del 80 % del [límite
  diario](#daily-cap) también nombra el gasto de hoy: `· today USD 4.10 of 5.00
  (82 %)`.
- **El menú `︙` de la conversación** tiene una línea con lo que han costado las
  imágenes del chat: `OpenAI images: USD 0.84 in this chat (4 images)`.
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#openai-images)** tiene una pestaña
  **OpenAI images** (Imágenes de OpenAI) con hoy, este mes y el límite.

Cuando OpenAI no informa consumo de un intento que aun así puede haberse
facturado (un tiempo de espera agotado, un error del servidor, una conexión o
un flujo cortados), el relay anota una estimación a partir del modelo, el tamaño
y la calidad: la salida de la imagen, 100 tokens de salida por cada vista previa
que llegó y una reserva para la entrada, 500 tokens para el prompt y 4.000 por
cada imagen adjunta, ya que OpenAI no publica cifras de entrada. Un modelo que
la tabla no conoce se anota al precio más caro que tiene la tabla para ese
tamaño y esa calidad. Son las cifras de OAR, no la factura de OpenAI: la página
de consumo de OpenAI tiene cada solicitud de la clave.

<a id="daily-cap"></a>

### El límite diario <kbd>Nuevo en 0.9.25</kbd>

El relay detiene los turns de imagen cuando han costado **USD 5** en un día,
salvo que cambies el límite en [**Settings → Providers → OpenAI → Daily image
cap (USD)**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#openai) (Ajustes → Proveedores → OpenAI
→ Límite diario de imágenes, USD). `0` significa sin límite; <kbd>Nuevo en 0.9.46</kbd>
cualquier otro límite es de al menos USD 0,01 (antes, uno más pequeño se
redondeaba a 0, sin límite). El día es el día local del relay, y vuelve a
empezar a medianoche.
<kbd>Nuevo en 0.9.46</kbd> Los [pasos de audio](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#audio) de una pipeline
tienen un límite propio, **Daily audio cap (USD)** (Límite diario de audio,
USD), de USD 2 por defecto, que funciona igual.

- **Antes de cada solicitud**, el relay suma la estimación de esa solicitud a
  lo que ya ha costado hoy, con las estimaciones y las solicitudes aún en curso.
  Si la suma pasaría del límite, la solicitud no se envía y el turn termina con
  una nota como `Today's estimated OpenAI image spend on this relay, USD 4.95,
  and this turn's estimate, USD 0.17, would pass the daily cap of USD 5.00, so
  nothing was sent to OpenAI.`, con un botón **OpenAI image cap** (Límite de
  imágenes de OpenAI) que abre el ajuste.
- **Una vez alcanzado el límite**, un mensaje nuevo a un modelo de imagen se
  rechaza antes de entrar en la cola, tuyo o de un agente, y dice `Nothing was
  sent.` Un turn que ya está en curso termina. Los chats con otros modelos
  nunca se ven afectados.
- **Avisos.** A partir del 80 % del límite, un chat de imágenes muestra el
  gasto de hoy sobre el área de redacción, `Today's OpenAI image spend: USD
  4.10 of 5.00`, en ámbar; al llegar al límite se vuelve rojo: `Daily image cap
  reached: image turns are refused until tomorrow (relay time) or until you
  allow more today in Settings → Providers → OpenAI`.
- **Permitir por hoy.** Bajo el campo del límite, debajo de su texto de ayuda y del gasto de hoy, **Allow past the cap for today**
  (Permitir hoy por encima del límite), o **Allow for today** (Permitir por hoy)
  una vez alcanzado, deja que los turns de imagen sigan hasta medianoche, hora
  del relay. **Stop allowing** (Dejar de permitir) lo deshace. Solo puedes
  hacerlo tú, en los ajustes: ni un agente ni un relay emparejado.

<a id="compare"></a>

## Comparación

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| Qué se ejecuta | La runtime de Copilot, con tu clave | El relay, llamando a la API Images |
| Necesita la CLI de Copilot | Instalada y ejecutada una vez | Instalada y ejecutada una vez |
| Respuesta | Texto, código, actividad de herramientas | De 1 a 4 imágenes por mensaje, con una línea de coste |
| Modelos | Los modelos de chat detectados | `gpt-image-*` y `dall-e-*` |
| Selectores de New Chat | **Reasoning effort** | **Quality** y **Size** |
| Ajustes del área de redacción | **Effort** | **Preset**, **Quality**, **Image size**, **Count**, **Format**, **Background** |
| Herramientas, carpeta de trabajo, modos del relay | Sí | No (el campo **Mode** no tiene efecto) |
| Corrección del rumbo, tareas en segundo plano, tarjetas de pregunta | Sí | No |
| Seguimiento | La conversación continúa | **Edit this image**, o imágenes adjuntas |
| Gasto | OAR no lo mide | Con precio por turn, con un [límite diario](#daily-cap) |

<a id="troubleshooting"></a>

## Si no funciona

| Lo que ves | Causa y solución |
|---|---|
| OpenAI (BYOK) y OpenAI Image (BYOK) no aparecen en **Provider** | No hay ninguna clave guardada, o el interruptor de activación está desactivado. Abre **Settings → Providers → OpenAI**. |
| `OpenAI API key is not configured` al iniciar un chat | No hay ninguna clave guardada. Vuelve a guardar una. |
| `Save an OpenAI API key before enabling OpenAI.` | Activaste el interruptor sin ninguna clave guardada. Introduce una clave y pulsa **Save OpenAI settings**. |
| Una notificación tras guardar de que la detección de modelos falló, como `OpenAI model discovery failed (401)` | El endpoint rechazó la clave, o la URL base es incorrecta. Los ajustes están guardados; corrige la clave o la URL y vuelve a guardar. |
| `OpenAI model "name" is not available` | El modelo no está en la lista guardada. Comprueba la lista de modelos del endpoint, o pulsa **Refresh** (Actualizar) en [**Select Models**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models). |
| Un chat de imágenes no tiene ningún modelo que elegir | El endpoint no lista ningún modelo `gpt-image-*` ni `dall-e-*`. |
| `Name a model: … No session was created.` | <kbd>Nuevo en 0.9.43</kbd> Un agente inició un chat de imágenes sin modelo, y el modelo de su propia sesión no genera imágenes. Nombra uno de los modelos de imagen que lista el rechazo, o activa uno en [**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#select-models). |
| `OpenAI refused the image request (401): …` u otro estado | El endpoint rechazó la solicitud. El mensaje de OpenAI sigue al estado. Las causas habituales son una clave incorrecta, la falta de acceso a ese modelo o un tamaño o una calidad rechazados. |
| `OpenAI could not be reached; nothing was billed; retry the message.` | El relay no pudo llegar al endpoint. Comprueba la URL base y la red del host. |
| Una respuesta que termina con `the request may have been billed; retry the message.`, como `OpenAI did not answer within 180 s (tried twice); …` | OpenAI no respondió a tiempo, respondió con un error del servidor, la conexión se cortó o el relay se reinició durante la llamada. El relay lo intenta como máximo dos veces, nunca una tercera: reinténtalo solo si el coste te parece bien. Un endpoint lento recibe más tiempo con [`openaiImageGenerateTimeoutMs` y `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29#turns), hasta 5 minutos. Consulta [Cuando una solicitud falla](#image-failures). |
| Una línea roja bajo **Custom…**, y el mensaje se queda en el área de redacción | El modelo no acepta ese tamaño. Consulta la tabla de [El área de redacción](#image-composer). |
| `Not for <model>: …` bajo **Preset** | El ajuste predefinido nombra un campo que ese modelo no acepta; el campo conserva su valor. |
| *Daily image cap reached* (Límite diario de imágenes alcanzado) sobre el área de redacción, una respuesta que termina con `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.`, o un envío de un agente rechazado con `OPENAI_IMAGE_DAILY_CAP_REACHED` | El gasto en imágenes de hoy ha alcanzado el [límite diario](#daily-cap). Pulsa **OpenAI image cap** en la respuesta fallida, o abre **Settings → Providers → OpenAI**: sube **Daily image cap (USD)** o pulsa **Allow for today**. El límite vuelve a empezar a medianoche, hora del relay. |
| Un chat de Copilot con un modelo `gpt-image-*` se rechaza: `"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>Nuevo en 0.9.25</kbd> La runtime de Copilot no puede crear imágenes. La lista de modelos de Copilot deja fuera esos modelos; inicia un chat de OpenAI Image. |
| Una edición dice `The parent generated image is unavailable` | El archivo de la imagen ya no está en el host. Empieza desde una imagen nueva. |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | Consulta [Desactivarlo o quitar la clave](#off). |
| El agente de OpenAI no arranca | Comprueba que la CLI de Copilot está instalada en el host (consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install)) y que el modelo encaja con el endpoint, incluido el formato de transmisión mencionado arriba. |
| Un chat falla con *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* | <kbd>Nuevo en 0.9.28</kbd> El relay no encontró ninguna runtime de la CLI de Copilot, que también necesitan los chats de OpenAI y OpenAI Image. Instala la CLI desde **Settings → Providers → Copilot**, o instálala tú y ejecuta `copilot --version` una vez, y luego vuelve a enviar. Consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install). |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/providers/openai/">oar.sh/es/docs/providers/openai/</a>. Los cambios hechos aquí se sobrescriben.</sub>
