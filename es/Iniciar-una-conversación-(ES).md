<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Starting-a-conversation) · [Deutsch](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**+ New Chat** (Nuevo chat) abre un cuadro de diálogo en el que decides con qué
se ejecuta la conversación y dónde trabaja: el proveedor, el modelo, cuánto
piensa el modelo y la carpeta en el host del relay. Eliges todo esto antes de
que la conversación exista. El proveedor no se puede cambiar después, así que
merece la pena revisarlo antes de pulsar **Start chat** (Iniciar chat).
<kbd>Nuevo en 0.9.36</kbd> En una lista de conversaciones estrecha el botón dice
**+ New** (Nuevo), y en un teléfono **New**.

<a id="dialog"></a>

## El cuadro de diálogo

El cuadro de diálogo se titula **Choose model for new chat** (Elegir el modelo
del chat nuevo). Los campos solo aparecen cuando son pertinentes: cuando eliges
otro proveedor, aparecen y desaparecen filas, y no queda en pantalla nada del
proveedor anterior.

| Campo | Qué es | Predeterminado |
|---|---|---|
| **Working directory** (Carpeta de trabajo) | La carpeta en la que trabaja el agente, en el host del relay. | **Default** (Predeterminado), mostrado con su ruta, salvo que tu último chat empezara en otra carpeta que siga en la lista (consulta [La carpeta de trabajo](#folder)). |
| **Provider** (Proveedor) | Qué agente ejecuta la conversación. <kbd>Nuevo en 0.9.30</kbd> Lista los proveedores que están activados, y se oculta mientras solo lo está uno. | <kbd>Nuevo en 0.9.30</kbd> El proveedor con el que iniciaste tu último chat en este navegador, si sigue activado; si no, el primero de la lista. Antes de 0.9.30, **Copilot** siempre. |
| **Model** (Modelo) | Los modelos que ofrece este proveedor. <kbd>Nuevo en 0.9.43</kbd> El chat siempre empieza con el modelo que se muestra, nunca con un predeterminado del relay. Un proveedor sin modelos muestra «No models — Refresh models» y no ofrece nada que iniciar. | <kbd>Nuevo en 0.9.43</kbd> El modelo con el que se inició por última vez en este navegador un chat de este proveedor, si la lista lo tiene; si no, la primera entrada. Antes de 0.9.43, el último modelo que usaste; si no, `auto` cuando la lista lo tenía, y si no, la primera entrada. |
| **Reasoning effort** | Cuánto [piensa el modelo](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#effort). Sus opciones son las que admite el modelo elegido. | El último reasoning effort que usaste, o el más cercano que ofrece este modelo. Sin ninguno, la primera opción que no sea `none`; en DeepSeek, `high`. |
| **Context window** (Ventana de contexto) | La ventana del modelo elegido. Solo lectura. | Solo en Copilot, y solo cuando se conoce la ventana. El nivel se cambia en los [ajustes](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#context-size) del área de redacción una vez abierto el chat. |

«El último que usaste» significa el último reasoning effort que elegiste en el
área de redacción o con el que iniciaste un chat, en este navegador; en
**Model**, el último modelo con el que se inició un chat de ese proveedor. Un cuadro de diálogo que cancelas, o un chat que el relay rechaza, no
cambia nada. Un chat de Claude Cloud tampoco los cambia nunca.

Las opciones de reasoning effort aparecen con los niveles propios del modelo
(`low`, `medium`, `high`, etc.). Un modelo que no puede desactivar el
razonamiento muestra `none` como **default**. En los modelos de Claude que
admiten `xhigh`, la lista termina en **Ultracode**. Solo viene preseleccionado si
fue tu última elección.

El chat también empieza en el modo del relay seleccionado en los ajustes del
área de redacción; consulta [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29). Un chat de
Claude Cloud no tiene modos del relay y empieza en *agent*.

<a id="setup"></a>

### Cuando no hay ningún proveedor listo

Si no hay ningún proveedor listo, el cuadro de diálogo lo dice encima de los
botones:

```text
Turn on a provider in Settings → Providers: Copilot, Claude, Cursor, OpenAI, Grok or DeepSeek.
```

[**Open Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#providers) (Abrir Ajustes → Proveedores) pasa a ser el botón principal, y **Start chat**
cambia a **Start chat anyway** (Iniciar el chat igualmente), porque la
comprobación de si un proveedor está listo puede equivocarse. <kbd>Nuevo en 0.9.30</kbd>
Sin ningún proveedor activado, no hay botón **Start**. Si el proveedor
elegido no tiene ningún modelo que ofrecer, el cuadro de diálogo no se abre y un
aviso dice «No model is currently available for a new conversation.» (Ahora
mismo no hay ningún modelo disponible para una conversación nueva.)

<a id="claude-api-refused"></a>

### Cuando Claude API rechaza el chat <kbd>Nuevo en 0.9.18</kbd>

Un chat nuevo de **Claude API** se rechaza mientras Claude API no tiene clave,
está desactivado o ha alcanzado su [límite mensual](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap).
El cuadro de diálogo se queda entonces abierto y dice por qué, con **Claude API
settings** (Ajustes de Claude API) y, mientras Claude está activado, **Start on
subscription** (Iniciar con la suscripción), que inicia el mismo chat con tu
suscripción de Claude. No se creó nada. En un teléfono, el cuadro de diálogo se
desplaza hasta el mensaje.

<a id="provider"></a>

## Un proveedor por conversación

El proveedor se elige en este cuadro de diálogo y se queda con la conversación.
Para usar otro proveedor, inicia otra conversación. <kbd>Nuevo en 0.9.18</kbd> Un chat de
Claude es la excepción: puede [cambiar entre tu suscripción y la clave de Claude
API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing) entre turns. <kbd>Nuevo en 0.9.21</kbd> La etiqueta del área de redacción empieza por **🔒**,
y una nota bajo **Model** en sus [ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings) dice
qué proveedor es, con un color por proveedor:

```text
🔒 Session locked to GitHub Copilot models.
```

El bloqueo aparece en cuanto se abre el chat, también antes del primer mensaje. El
nombre que contiene es uno de GitHub Copilot, OpenAI, OpenAI Image, Claude SDK,
Claude API, Cursor SDK, Grok, DeepSeek o ☁ Claude Cloud. El área de redacción solo
ofrece modelos que el proveedor de la conversación puede servir.

Una vez enviado el primer mensaje, las conversaciones de OpenAI y Grok también
fijan su modelo. La nota lo nombra entonces entre paréntesis, y el campo
**Model** lo muestra como una entrada bloqueada que no puedes cambiar.

<a id="switched-off"></a>

### Un proveedor desactivado

<kbd>Nuevo en 0.9.30</kbd> Desactivar un proveedor, o quitar su clave, lo quita de este
cuadro de diálogo y no mueve ninguna conversación. Una conversación que no ha
enviado su primer mensaje también conserva su proveedor. Su primer mensaje va
entonces como en un chat ya empezado de ese proveedor:

| Proveedor | El primer mensaje, mientras el proveedor está desactivado o no tiene clave |
|---|---|
| GitHub Copilot | Se rechaza: el área de redacción queda bloqueada y remite a **Copilot settings** (Ajustes de Copilot). Consulta [Activar y desactivar Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch). |
| Claude API | Falla con su nota, como un chat de Claude API ya empezado. |
| OpenAI, Cursor, DeepSeek | Falla en el worker una vez quitada la clave. Desactivarlos sin quitar la clave no cambia nada para un chat abierto. |
| Claude, Grok, Claude Cloud | Se ejecuta como en un chat ya empezado: desactivarlos solo los quita del cuadro de diálogo. |

Vuelve a activar el proveedor, o inicia un chat nuevo con un proveedor que esté
activado. Antes de 0.9.30, una conversación que no había enviado ningún mensaje
pasaba a Copilot cuando se desactivaba Claude, Claude API o Grok, o se quitaba
la clave de OpenAI, Cursor, DeepSeek o Claude API, y activar Grok pasaba a Grok
los chats vacíos de Copilot.

OpenAI, Cursor, DeepSeek y Claude API no te dejan quitar la clave mientras una de
sus conversaciones haya enviado un mensaje o tenga uno en cola. En su lugar,
desactiva el proveedor para los chats nuevos.

<a id="folder"></a>

## La carpeta de trabajo

El agente trabaja en una carpeta del host del relay. La lista **Working directory**
ofrece, en este orden:

| Entrada | Qué es |
|---|---|
| **Default** | La carpeta que usa el relay cuando no eliges nada. Es la **Default CWD for new sessions** (Carpeta de trabajo predeterminada de las sesiones nuevas) de [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General), o la carpeta de workspace propia del relay cuando está vacía. Si la carpeta guardada ya no existe, un aviso dice «Saved default CWD is unavailable. Update it in Settings.» (La carpeta de trabajo predeterminada guardada no está disponible. Actualízala en Ajustes.) |
| La carpeta de la conversación abierta | Su carpeta de trabajo actual. |
| El workspace del relay | La carpeta de workspace propia del relay. |
| La carpeta del explorador de archivos | La carpeta abierta en [**Browse files**](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29) (Explorar archivos). |
| Carpetas recientes | Carpetas que usaron conversaciones recientes; el relay recuerda las últimas 12. |
| **Custom path…** (Ruta personalizada…) | Un campo de texto para la ruta completa de una carpeta en el host del relay. |

El botón 📁 junto a la lista abre el [explorador de archivos](https://github.com/oar-sh/oar/wiki/El-explorador-de-archivos-%28ES%29#picker) para elegir una carpeta. La
carpeta que eliges va al campo **Custom path…** y se comprueba igual que una que
escribes. **📁+ New folder** (Nueva carpeta) en ese explorador puede crear la
carpeta que necesitas.

Debajo, el cuadro de diálogo dice dónde empezará el chat, por ejemplo
`This chat starts in /home/dev/projects/shop.` La carpeta de tu último chat se
vuelve a seleccionar la próxima vez si sigue en la lista. Esto se recuerda por
navegador, y solo una vez que la conversación existe, así que una ruta rechazada
nunca se convierte en la siguiente predeterminada.

La carpeta se aplica antes de que el worker de la conversación arranque por
primera vez, así que el primer arranque ya ocurre allí. Una ruta debe ser una
ruta absoluta a una carpeta existente. Si no lo es, o está fuera de la
[lista de permitidas](#allow-list), el relay la rechaza, el cuadro de diálogo se
queda abierto y puedes corregirla. Si la carpeta desaparece entre la
comprobación y el inicio, el chat se crea igualmente, en la carpeta
predeterminada, y un aviso lo indica.

<a id="change-cwd"></a>

### Cambiarla más tarde

[**🗂️ Change CWD**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu) (Cambiar la carpeta de trabajo) en el menú `︙` de la conversación abre un cuadro de diálogo que muestra la
**Current CWD** (Carpeta de trabajo actual) y la carpeta de **Next launch**
(Próximo inicio). Introduce una **Manual path** (Ruta manual) (📁 abre el
explorador) o elige entre **Known CWDs** (Carpetas de trabajo conocidas); una
ruta manual tiene prioridad sobre la lista. Dos botones deciden cuándo surte
efecto:

| Botón | Efecto |
|---|---|
| **🗂️ Save next-launch CWD** (Guardar la carpeta de trabajo del próximo inicio) | Guarda la carpeta. El agente en ejecución conserva su carpeta actual; la nueva se aplica la próxima vez que arranque el agente de la conversación. |
| **🚀 Set new CWD and (re)launch** (Fijar la nueva carpeta de trabajo e iniciar o reiniciar) | Guarda la carpeta, detiene el agente y lo vuelve a iniciar en la carpeta nueva. Espera a que termine un turn en curso: «Wait for the active turn to finish before changing CWD.» (Espera a que termine el turn activo antes de cambiar la carpeta de trabajo.) |

Si el agente en ejecución conserva su carpeta tras un reinicio, un aviso lo
indica y te dice que lo detengas y lo vuelvas a iniciar. Una conversación de
Claude Cloud no tiene **Change CWD**: trabaja en un clon en Anthropic.

<a id="allow-list"></a>

### Limitar dónde pueden empezar los chats

Para mantener las conversaciones dentro de ciertas carpetas, fija
`workspaceRootAllowList` en el [archivo de configuración](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) del relay como una lista de rutas absolutas:

```json
{
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"]
}
```

Una carpeta está permitida cuando es una de las carpetas listadas o está dentro
de una. `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` fija la misma lista desde el
[entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29), separada por el delimitador
de rutas de tu plataforma; si se fijan ambas, gana la variable. El relay la lee
al arrancar. Sin fijar, o con una lista vacía, se permite cualquier carpeta
existente. La lista comprueba cada carpeta que eliges o escribes en el cuadro de
diálogo de New chat y en **Change CWD**, y rechaza las que quedan fuera.
**Default** no envía ninguna carpeta, así que la lista no la comprueba. Una
entrada que no es una carpeta existente se registra en el log y se omite, así
que una errata no puede dejarte fuera.

<a id="title"></a>

## El título

Una conversación nueva se llama **New Conversation** (Nueva conversación).
Cámbiale el nombre en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu) de la conversación con **✍️ Edit conversation title** (Editar el título de la conversación), o haz clic derecho
en su fila de la [lista](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#menu) (una pulsación larga en un teléfono) y elige **Edit title** (Editar el título). Un
título no puede estar vacío y tiene como máximo 120 caracteres.

<a id="start"></a>

## Al pulsar Start chat

1. El botón se desactiva mientras el relay trabaja, y el cuadro de diálogo se
   queda abierto.
2. El relay comprueba la carpeta, crea la conversación con tu proveedor, modelo
   y reasoning effort, y guarda la carpeta.
3. Después, el relay inicia el proceso worker de la conversación. El chat se
   abre cuando eso ha salido bien.
4. El chat se abre vacío, con **No messages yet** (Aún no hay mensajes) y la
   línea **Start the conversation below** (Empieza la conversación abajo). La
   carpeta se muestra en la cabecera.

Si el worker no pudo arrancar, la conversación existe igualmente y se abre, con
un aviso: «The chat was created, but its session could not start: …» (El chat
se creó, pero su sesión no pudo iniciarse: …). Si el relay rechazó algo,
como la carpeta, el cuadro de diálogo se queda abierto con el mensaje y puedes
corregirlo y volver a pulsar **Start chat**.

Un chat de Claude Cloud crea su sesión en Anthropic con tu primer mensaje, no
cuando pulsas **Start chat**.

<a id="cloud"></a>

## Claude Cloud: repositorio y rama

Un [chat de Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#start) trabaja en un clon de un repositorio de GitHub, así que el cuadro de diálogo
muestra **Repository** (Repositorio) y **Branch** (Rama) en lugar de un
reasoning effort. La **Working directory** solo los rellena: se lee para obtener
su remoto de GitHub y su rama actual, y no se ejecuta nada en ella.

| Campo | Lo que introduces |
|---|---|
| **Repository** | `owner/repo` o una URL de GitHub. La lista sugiere los repositorios a los que llega la app de GitHub de Claude, y **↻** la vuelve a leer. |
| **Branch** | Un nombre de rama, con sugerencias para el repositorio elegido. Vacío significa la rama predeterminada del repositorio. |

La lista de modelos es la del proveedor Claude, sin las variantes `[1m]`.
<kbd>Nuevo en 0.9.43</kbd> El modelo preseleccionado es aquel con el que este navegador
inició por última vez un chat en la nube; si no, el primero. Antes de 0.9.43
era el **Default model** (Modelo predeterminado) de la pestaña Claude Cloud. Los errores aparecen junto al
campo al que se refieren, por ejemplo «Enter a GitHub repository.» (Introduce un
repositorio de GitHub.) El cuadro de diálogo también avisa de commits sin
enviar, cambios sin confirmar y de un repositorio al que la app no llega.

<a id="image"></a>

## OpenAI Image: calidad y tamaño

Un chat de [**OpenAI Image (BYOK)**](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-start) solo ofrece modelos de imagen. La fila de razonamiento
se llama en su lugar **Quality** (Calidad), y aparece una fila **Size** (Tamaño):

| Modelo | Tamaños |
|---|---|
| `gpt-image-*` y otros modelos de imagen | `auto`, `1024x1024`, `1536x1024`, `1024x1536` |
| `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` |
| `dall-e-2` | `256x256`, `512x512`, `1024x1024` |

El último tamaño que usaste viene preseleccionado cuando el modelo lo ofrece; si
no, el primer tamaño de la lista.

<kbd>Nuevo en 0.9.25</kbd> Una vez abierto el chat, su área de redacción ofrece más: un
tamaño personalizado, `xhigh` y `max` en los modelos más nuevos, hasta cuatro
imágenes por mensaje, el formato y el fondo, y ajustes predefinidos. Consulta
[El área de redacción de un chat de imágenes](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-composer).

<a id="by-provider"></a>

## Por proveedor

Lo que cambia entre los proveedores está a continuación.

| Proveedor | Aparece en la lista como | Se ofrece cuando | Diferencias en el cuadro de diálogo |
|---|---|---|---|
| GitHub Copilot | **Copilot** | <kbd>Nuevo en 0.9.30</kbd> Copilot está activado | Muestra la **Context window** de solo lectura cuando se conoce. |
| OpenAI | **OpenAI (BYOK)** | OpenAI está activado | Los modelos son los guardados para la clave. |
| OpenAI Image | **OpenAI Image (BYOK)** | OpenAI está activado | Solo modelos de imagen. **Quality** y **Size**. |
| Claude | **Claude SDK** | Claude está activado | Reasoning effort por modelo; **Ultracode** en los modelos con `xhigh`. |
| Claude Cloud | **Claude Cloud** | Claude Cloud está activado | **Repository** y **Branch**, sin reasoning effort, sin **Change CWD**. |
| Cursor | **Cursor SDK** | Cursor está activado | Reasoning effort por modelo; algunos modelos muestran `none` como **default**. |
| Grok | **Grok** | Grok está activado | Ninguna. |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | **DeepSeek** | **Enable DeepSeek for New Chat model selection** (Activar DeepSeek en la selección de modelo de los chats nuevos) está activado, lo que requiere una clave de API guardada | Reasoning effort `low`, `high` o `max` en todos los modelos; `high` cuando no hay un último reasoning effort que retomar. Consulta [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#reasoning-effort). |

Qué proveedores activar, y cómo, se explica en [Los proveedores de un vistazo](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#switching-on).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/sessions/starting-a-conversation/">oar.sh/es/docs/sessions/starting-a-conversation/</a>. Los cambios hechos aquí se sobrescriben.</sub>
