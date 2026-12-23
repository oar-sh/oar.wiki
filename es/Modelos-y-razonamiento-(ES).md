<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Models-and-reasoning) · [Deutsch](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Dos decisiones marcan lo que cuesta un turn y lo bueno que es: el modelo y
cuánto razona. Las tomas en el cuadro de diálogo **New chat** (Nuevo chat) y de
nuevo en los [ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings) del
área de redacción antes de cualquier mensaje. Esta página trata los selectores, de dónde sale la
lista de modelos de cada proveedor y qué significan los valores de effort. La
configuración de cada proveedor está en las páginas de los proveedores, y el
cuadro de diálogo campo por campo está en
[Iniciar una conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#dialog).

<a id="where"></a>

## Dónde se elige

| Lugar | Qué fijas |
|---|---|
| Cuadro de diálogo **New chat** | El modelo y el **Reasoning effort** de una conversación que aún no existe. |
| **Model** (Modelo) en los ajustes **⚙** del área de redacción | El modelo del próximo mensaje. |
| **Effort** (reasoning effort) en esos mismos ajustes | El reasoning effort del próximo mensaje. Su tooltip dice **Reasoning effort**; los modelos de imagen lo llaman **Quality** (Calidad). |
| **Context window** (Ventana de contexto) en esos mismos ajustes | El tamaño de contexto del modelo, cuando el modelo tiene más de uno. En los modelos de imagen es **Image size** (Tamaño de imagen). |
| **🤗 Select Models** (Seleccionar modelos) en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu) de la conversación | Qué modelos aparecen en todas estas listas. |

<kbd>Nuevo en 0.9.21</kbd> La etiqueta del área de redacción muestra el modelo y el effort,
por ejemplo `🔒 Opus 5.5 · high · Auto`; un toque en cualquiera de los dos abre
los ajustes en ese campo. Consulta [El área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings).

Una conversación usa un proveedor, así que el área de redacción solo lista los
modelos que sirve ese proveedor. El modelo y el effort se aplican por mensaje:
la elección que haces antes de pulsar enviar es con la que sale ese mensaje.
Una conversación recuerda su último modelo y su último effort, y el navegador
recuerda los últimos que elegiste en cualquier sitio. Un chat nuevo empieza con
los del navegador. Si el modelo al que pasas no ofrece un effort recordado, lo
sustituye el effort más cercano que ofrezca ese modelo; **Ultracode** nunca se
elige así.

En una conversación que aún no tiene mensajes, el campo **Model** también ofrece
**Auto**, cuando el proveedor lo tiene. Después del primer mensaje **Auto** se
desactiva, con el tooltip "Auto is available only for a new conversation".

<a id="mid-conversation"></a>

### ¿Puede cambiar el modelo a mitad de la conversación?

Depende del proveedor. Donde está fijado, el campo **Model** muestra el modelo como
una entrada bloqueada (🔒) y no se puede cambiar.

| Proveedor | Cambiar el modelo entre mensajes |
|---|---|
| GitHub Copilot | Sí. |
| OpenAI | Hasta el primer mensaje. Después, el modelo queda fijado. |
| Claude | Sí. |
| Claude API <kbd>Nuevo en 0.9.18</kbd> | Sí. Un [cambio de facturación](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing) conserva el modelo, y se rechaza cuando el otro lado no lo lista. |
| Claude Cloud | Sí. El sandbox cambia antes del próximo mensaje. |
| Cursor | Sí. |
| Grok | No. El modelo se fija al crear el chat. |
| DeepSeek | Sí. El Claude Code del chat se reinicia con el modelo nuevo antes del próximo mensaje. Un modelo sin entrada de imágenes se rechaza en cuanto el chat contiene imágenes. |

OpenAI y Grok bloquean el campo **Model** a partir del primer mensaje. El relay
rechaza otro modelo de Grok con "Grok model switching requires creating a new
Grok conversation". Para usar otro modelo en un proveedor fijado, inicia una
conversación nueva. La nota bajo **Model** en los ajustes del área de redacción
nombra el modelo fijado; consulta
[Un proveedor por conversación](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#provider).

<a id="select-models"></a>

## Select Models (Seleccionar modelos)

**🤗 Select Models** (subtítulo: "Choose model variants shown in the composer
selector") decide cuáles de los modelos detectados aparecen en las listas de
**Model**. La elección se guarda para todo el relay, no por navegador ni por conversación.
El cuadro de diálogo también muestra cuándo se actualizaron las listas por
última vez.

El cuadro de diálogo tiene una pestaña por runtime: **Copilot**, **OpenAI**, **Claude SDK**,
<kbd>Nuevo en 0.9.18</kbd> **Claude API**, **Cursor SDK**, **Grok** y <kbd>Nuevo en 0.9.17</kbd> **DeepSeek**. Una pestaña se desactiva cuando no tiene modelos que mostrar,
por ejemplo mientras su proveedor está desactivado. Claude Cloud no tiene
pestaña: su lista sigue la del proveedor Claude (consulta más abajo). Cada
modelo tiene una cabecera con su nombre, su ventana de contexto y una línea
**Reasoning** (Razonamiento) de chips, uno por cada effort que ofrece. Debajo de
la cabecera están las filas del modelo, con una casilla.

- **💾 Save enabled models** (Guardar los modelos activados) guarda las marcas
  de la pestaña abierta. Las otras pestañas conservan lo que tenían. Un aviso
  dice "Saved model selection."
- En una pestaña con modelos de Copilot tiene que quedar al menos uno marcado:
  "Select at least one model variant."
- <kbd>Nuevo en 0.9.43</kbd> Cualquier modelo se puede desmarcar. Antes de 0.9.43 un modelo
  de Claude, Claude API, Cursor, Grok, DeepSeek u OpenAI marcado como **default
  model** (modelo predeterminado) era fijo y no se podía desmarcar. Un modelo
  marcado como **unavailable** (no disponible) se marcó
  antes y ya no se informa; se conserva, para que una actualización no
  restablezca tu elección.
- <kbd>Nuevo en 0.9.24</kbd> La pestaña **OpenAI** lista los modelos de la clave con una
  casilla cada uno, como los demás proveedores. Tras la actualización, todos
  siguen activados.
- **Refresh** (Actualizar) vuelve a leer las listas de modelos, no solo la de la
  pestaña abierta: la de la CLI de Copilot y las de todos los demás proveedores
  que están activados. Una lectura fallida de OpenAI,
  Claude, Claude API, Cursor, Grok o DeepSeek muestra un aviso como "Claude model discovery
  failed. Cached Claude models were kept: …".

Cuando los datos de los modelos no se pueden cargar en absoluto, el área de
redacción muestra "Model metadata is unavailable. Refresh to choose a model and
reasoning effort." con un botón **Refresh models** (Actualizar modelos), y los
selectores siguen desactivados hasta que funcione.

<a id="remembered"></a>

### Se recuerda por modelo <kbd>Nuevo en 0.9.24</kbd>

Cada proveedor recuerda todos los modelos que ha ofrecido y si están activados.

- Un modelo que desactivas sigue desactivado. Uno que sale de la lista y vuelve
  conserva su estado.
- <kbd>Nuevo en 0.9.43</kbd> Si desmarcas todos los modelos, no queda ninguno activado:
  ningún modelo predeterminado los sustituye. Antes de 0.9.43 el modelo
  predeterminado quedaba activado, y antes de 0.9.24 se volvían a activar
  todos los modelos.
- Si quitas una clave de Cursor, DeepSeek, Claude API u OpenAI y vuelves a añadir
  una, encuentras los modelos como estaban.
- Cuando todos los modelos que activaste han salido de la lista, la pestaña del
  proveedor lo dice: <kbd>Nuevo en 0.9.43</kbd> "⚠️ None of the models you turned on are
  offered any more. Turn on others." Antes de 0.9.43 el modelo predeterminado
  los sustituía.

Los selectores muestran tras la actualización a 0.9.24 los mismos modelos que
antes.

<a id="new-models"></a>

### Modelos nuevos <kbd>Nuevo en 0.9.24</kbd>

Cada pestaña, Copilot y OpenAI incluidos, empieza con el interruptor **Turn new
models on automatically** (Activar automáticamente los modelos nuevos), activado
por defecto: "While this is on, a … model found from now on starts on. A model
you turned off stays off either way." Se guarda con **💾 Save enabled models**.
Los modelos que estaban desactivados en la actualización siguen desactivados;
solo los modelos encontrados a partir de entonces siguen el interruptor. Un
nivel de effort nuevo de un modelo de Copilot sigue a los demás niveles del
modelo.

Una actualización de las listas que encuentra modelos que el relay no ha visto
antes muestra un toast durante 10 segundos, como `2 new Cursor models (on)`, con
varios proveedores en una línea. Su **Show** (Mostrar) abre **Select Models** en
el primer proveedor nombrado. **🤗 Select Models** del menú `︙` tiene un punto, y
cada modelo nuevo una etiqueta **New** (Nuevo), hasta que se abre
**Select Models**.

<a id="sources"></a>

## De dónde sale cada lista de modelos

El relay lee la lista de cada proveedor, y **Select Models** la acota.
<kbd>Nuevo en 0.9.43</kbd> No hay modelo predeterminado: un chat nuevo solo empieza con el
modelo que nombra, y las pestañas de los proveedores no tienen campo **model
ID** (ID de modelo) ni **Default model** (Modelo predeterminado). La detección
ya no añade un modelo así a la lista de un proveedor. Antes de 0.9.43 el ajuste
**model ID** de un proveedor era su modelo predeterminado, con el que empezaba
una conversación cuando no elegías otro.

| Proveedor | La lista sale de | Cuándo se lee |
|---|---|---|
| GitHub Copilot | La CLI de Copilot instalada | Unos segundos después de arrancar el relay, en las sesiones que corren y con **Refresh**. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |
| OpenAI | La lista `/models` del endpoint | Cuando guardas la clave o vuelves a activar OpenAI, y con **Refresh**. La lista se conserva cuando una lectura falla. Al iniciar un chat se usa la lista guardada. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |
| Claude | El Claude Agent SDK | Cuando activas Claude, después de un inicio de sesión y con **Refresh**. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |
| Claude API <kbd>Nuevo en 0.9.18</kbd> | `GET /v1/models` de Anthropic con la clave guardada | Cuando guardas la clave o vuelves a activar Claude API, y con **Refresh** o con **Refresh models** de la pestaña. Hasta la primera lectura: la lista del proveedor Claude. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |
| Claude Cloud | Los modelos del proveedor Claude. Antes de 0.9.43, más el **Default model** de la pestaña | No hace lectura propia. |
| Cursor | El Cursor Agent SDK | Cuando guardas la clave de API o vuelves a activar Cursor, y con **Refresh**. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |
| Grok | La CLI de Grok | Cuando activas Grok, después de un inicio de sesión, después de instalar la CLI desde el panel y con **Refresh**. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |
| DeepSeek | La lista `/models` de DeepSeek, sus IDs `deepseek-*` | Cuando guardas la clave, vuelves a activar DeepSeek o cambias su URL base, y con **Refresh**. Hasta la primera lectura: `deepseek-flash` y `deepseek-v4-pro`. <kbd>Nuevo en 0.9.24</kbd> Y con la [búsqueda de modelos nuevos](#model-refresh). |

Si una lectura falla, el relay conserva la última lista que tenía. Cuando la
lista desactualizada es la de Copilot, el área de redacción muestra un banner,
"Model list is cached from CLI; selection may be stale." Pulsa **Refresh**
cuando una lista parezca antigua.

La lista de Copilot empieza por `auto` y luego agrupa los modelos por
fabricante, con la versión más reciente primero. Hasta la primera lectura, un
relay nuevo ofrece una lista corta integrada; consulta
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#models). Qué hacer cuando
falta un modelo de otro proveedor está en su página:
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29), [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#models),
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#models),
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29),
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#models).

<a id="model-refresh"></a>

### Buscar modelos nuevos <kbd>Nuevo en 0.9.24</kbd>

Con **Check for new models** (Buscar modelos nuevos) activado en
[**Settings → General → Models**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general-models)
(Ajustes → General → Modelos), que es lo predeterminado, el relay pide por sí
solo a cada proveedor activado su lista de modelos: un minuto después de
arrancar para los proveedores a los que les toca, y después cada vez que la
lista de un proveedor es más antigua que **How often** (Con qué frecuencia),
cada 6 h, 12 h, 24 h, 3 días o 7 días, por defecto 24 h. A Claude y Grok solo se
les pregunta cuando su CLI está instalada o tienen la sesión iniciada.

- Una lista actualizada de otra forma, con **Refresh**, al guardar los ajustes,
  con un inicio de sesión o, en Copilot, con la consulta que hace al arrancar el
  relay, vuelve a esperar un intervalo completo. <kbd>Nuevo en 0.9.30</kbd> Mientras
  Copilot está desactivado, su lista no se lee en absoluto.
- Una comprobación fallida se vuelve a intentar como pronto tras una hora.
- Una casilla **Check …** (Comprobar …) por proveedor, como **Check Cursor**
  (Comprobar Cursor), deja fuera a ese proveedor. A su lado está su última
  comprobación, o `Not set up`.

Los modelos que encuentra la comprobación se anuncian como se describe en
[Modelos nuevos](#new-models).

<a id="context-size"></a>

## Tamaño del contexto

El campo **Context window** muestra las ventanas que ofrece un modelo, por
ejemplo `400K` y `1M`. En la mayoría de los modelos tiene una sola entrada, y
entonces el campo solo informa de la ventana.

En Claude, un modelo de contexto largo como `claude-opus-5[1m]` no aparece como
un segundo modelo. Elegir `1M` en el campo ejecuta el modelo base con la
variante de contexto largo. El catálogo de Claude no trae ninguna cifra para la
ventana predeterminada, así que esa entrada muestra `—`. Un modelo que solo
existe como variante `[1m]` ofrece solo `1M`. La conversación recuerda la
ventana que elegiste. Más en [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#context).
<kbd>Nuevo en 0.9.18</kbd> Un chat de Claude API ofrece `1M` para un modelo cuya ventana
Anthropic informa como de 1M tokens o más, o cuya variante 1M lista el
proveedor Claude; consulta [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#models).

En los modelos de Copilot que tienen una ventana de contexto largo, el campo
la ofrece como segunda entrada, y los detalles de precio bajo el área de
redacción siguen la entrada que elijas. La elección se guarda con el mensaje. El cuadro
de diálogo **New chat** muestra la ventana en solo lectura. Un chat de Claude
Cloud no tiene tamaño que elegir; el campo está oculto.

Un chat de DeepSeek tiene una sola ventana, de 1.048.576 tokens, que el
campo muestra como `1.05M` sin nada que elegir. Compacta a los 400K salvo
que se fije la
[ventana de compactación automática](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#window); consulta
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#folder-and-session).

<a id="effort"></a>

## Reasoning effort

El campo **Effort** indica cuánto puede pensar el modelo antes de responder.
Los valores más altos significan más thinking antes de la respuesta. Sus
opciones son las que admite el modelo elegido, así que cambian cuando cambias
de modelo. Los valores de abajo son todos los que hay; cada modelo ofrece
algunos:

| Valor | Significado |
|---|---|
| `none` | No se pide ningún effort. Donde el modelo lista `none` se envía tal cual; si no, el modelo corre con su propio valor predeterminado. |
| `minimal` | El nivel más bajo que ofrece un modelo, por debajo de `low`. |
| `low`, `medium`, `high` | Effort creciente. |
| `xhigh`, `max` | Los niveles más altos. |
| **Ultracode** | Solo Claude. Consulta más abajo. |

Los niveles de DeepSeek son `low`, `high` (el predeterminado) y `max`, para
todos los modelos; consulta [más abajo](#deepseek-controls).

**default.** Un modelo que no puede desactivar el razonamiento muestra `none`
como **default** (predeterminado). Elegirlo envía `none`, y el modelo corre con
su propio razonamiento predeterminado. Los modelos de Cursor hacen esto.

El effort se envía con cada mensaje. El campo solo ofrece valores que el
modelo acepta. Si un mensaje indica un effort que el modelo no acepta (un
agente puede hacerlo), Claude, Cursor, Grok y Claude Cloud usan `none`. GitHub
Copilot y OpenAI rechazan el mensaje con un error. DeepSeek lo convierte a sus
propios niveles. Un mensaje que no indica effort recibe `none`, o el primer
valor de la lista si el modelo no tiene `none`; en DeepSeek conserva el effort
de la conversación, o `high`.

<a id="claude-controls"></a>

### Claude

El campo **Effort** de Claude ofrece `none` y los niveles que informa el modelo (`low`,
`medium`, `high`, `xhigh`, `max`). `none` no pide ningún nivel de effort.
**Ultracode** se añade en los modelos que admiten `xhigh`. Su tooltip dice
"xhigh effort plus multi-agent workflow orchestration — expect much higher
token use". No es un nivel sino un modo: el relay pide effort `xhigh` y activa
la [orquestación de flujos de trabajo](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#workflows) de la sesión, y salir de él la desactiva.

El thinking tiene dos interruptores propios, por conversación, en el [panel de
contexto **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog): **Thinking** (Razonamiento) (activado o desactivado, activado por defecto) y **Thinking text** (Texto del razonamiento), con
**Summarized** (Resumido) o **Hidden** (Oculto), resumido por defecto. **Hidden** solo oculta el
texto. Desactivar el thinking es el control que ahorra tokens, y se aplica a la
siguiente sesión de la CLI, no a mitad de sesión. Consulta
[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#thinking-control).

<kbd>Nuevo en 0.9.18</kbd> Un chat de Claude API tiene el mismo campo y los mismos
controles. Sus niveles salen de la lista de modelos de Anthropic para la clave:
`none` y lo que informa el modelo, más **Ultracode** en los modelos con `xhigh`,
o solo `none` en un modelo que no informa de soporte de effort. Consulta [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#reasoning-effort).

<a id="deepseek-controls"></a>

### DeepSeek <kbd>Nuevo en 0.9.17</kbd>

Los modelos de DeepSeek siempre piensan, así que no hay `none`. El campo
ofrece `low`, `high` y `max`; `high` es el predeterminado. Un effort distinto
reinicia el Claude Code del chat entre turns. Un effort de otra procedencia,
como `medium`, se convierte a uno de estos tres. No hay controles de
**Thinking**. La conversión y lo demás están en
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#reasoning-effort).

<a id="agents"></a>

## Cuando un agente inicia una sesión

Un agente que inicia una sesión en un relay con
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#create-session)
puede pasar `model` y `effort`. Si no pasa ningún modelo, la sesión nueva
recibe el modelo de la sesión en la que trabaja el agente cuando el relay de
destino lo ofrece para ese proveedor (un modelo de Claude `[1m]` coincide con
su modelo base), también en Claude Cloud y en las sesiones de imágenes.
<kbd>Nuevo en 0.9.43</kbd> Si no, no se crea nada: "Name a model: <los IDs disponibles>.
No session was created." Antes de 0.9.43 lo sustituía el modelo
predeterminado del destino, y una sesión de Claude Cloud recibía el **Default
model** de la pestaña de Claude Cloud. Una sesión de Claude Cloud no acepta
effort. Si
el destino no ofrece el effort del agente que llama para ese modelo, la sesión
usa el effort predeterminado del destino.
[`send`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#send) acepta los mismos dos
parámetros; sin ellos, la sesión conserva su propio modelo y su effort.

<kbd>Nuevo en 0.9.13</kbd> Un modelo que el relay de destino no lista para el proveedor se
rechaza antes de crear o enviar nada, junto con las coincidencias cercanas;
Claude también acepta `opus`, `sonnet` y `haiku`, y un id de Copilot con su
effort, como `gpt-5.4-high`, corre como ese modelo con ese effort. Consulta
[Qué modelos se aceptan](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#models).

<kbd>Nuevo en 0.9.13</kbd> Cualquier mensaje que llega a una conversación sin modelo,
desde un agente o un script en lugar del área de redacción, corre con el
modelo, el effort y el [modo](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) de la conversación,
y no cambia ninguno. Antes, una conversación de Copilot recibía para ese
mensaje el primer modelo del catálogo y se quedaba con él. Cuando el modelo de
una conversación de Copilot ha salido del catálogo, ese mensaje se rechaza con
*This conversation's model "…" is no longer available. Choose a model and send
again.* en lugar de pasar a otro modelo.

<kbd>Nuevo en 0.9.43</kbd> Un mensaje nunca corre con un modelo predeterminado. Un mensaje
que no nombra modelo conserva el modelo propio del chat. Un chat antiguo sin
modelo propio toma, desde la interfaz web, el modelo que muestra el área de
redacción. Una programación, un evento del relay o un `send` de un agente que
no nombra modelo toma el modelo que nombraron por última vez los mensajes del
chat; si no hay ninguno, no corre. El envío de un agente a un chat así de
Copilot se rechaza de inmediato (`CONVERSATION_MODEL_REQUIRED`, "Choose a model
in ⚙ and send again. Nothing was sent."), y el turno de una programación o de
un evento del relay falla con "This conversation has no model of its own, so
this turn did not run. Choose a model in ⚙ and send the message again."
Consulta las [notas de actualización de 0.9.43](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#upgrade-0-9-43).

<kbd>Nuevo en 0.9.45</kbd> Un chat de Claude, Claude API o DeepSeek sin modelo propio
corre con su preferencia de modelo guardada. Un envío sin un modelo que el
chat ofrezca corre con su modelo fijado, si no con su preferencia guardada,
que puede ser lo único que tenga un chat antiguo, y lo fija. Un chat sin
ninguno de los dos se rechaza con 409 `CONVERSATION_MODEL_REQUIRED` y los
modelos de ese proveedor, en lugar de un 400 *Claude model is not
configured*. Un `auto` guardado o fijado cuenta como ningún modelo para estos
proveedores, e iniciar un chat así con `auto` se rechaza con
`MODEL_REQUIRED`. El `auto` de Copilot no cambia.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | Lista de modelos | Cambio a mitad de la conversación | Valores de razonamiento | Controles adicionales |
|---|---|---|---|---|
| GitHub Copilot | Runtime de la CLI de Copilot | Sí | Lo que la runtime informa para el modelo: `none` y de `minimal` a `xhigh`, según los tenga el modelo | **Context window**, cuando el modelo tiene una ventana larga |
| OpenAI | `/models` del endpoint | Hasta el primer mensaje | Según el nombre del modelo: `gpt-5*`, `codex*`: `none`, `low`, `medium`, `high`, `xhigh`; `o1*`, `o3*`, `o4*`: `low`, `medium`, `high`; otros: `none` | Ninguno |
| OpenAI Image | Modelos de imagen del endpoint | Hasta el primer mensaje | **Quality**: `auto`, `low`, `medium`, `high` | **Size** (Tamaño) en lugar de la ventana de contexto |
| Claude | Claude Agent SDK | Sí | `none` y lo que informa el modelo, más **Ultracode** en los modelos con `xhigh` | Contexto `1M`, **Thinking**, **Thinking text** |
| Claude API <kbd>Nuevo en 0.9.18</kbd> | `/v1/models` de Anthropic para la clave | Sí | Como Claude, a partir de la lista de Anthropic | Como Claude |
| Claude Cloud | La lista de Claude | Sí | Nada que elegir | Ninguno |
| Cursor | Cursor Agent SDK | Sí | Lo que informa cada modelo; algunos muestran `none` como **default** | Ninguno |
| Grok | CLI de Grok | No | Lo que informa el modelo; si no, `none`, `low`, `medium`, `high`. Cualquier valor salvo `none` se pasa a la CLI de Grok como sugerencia, que esta puede ignorar | Ninguno |
| DeepSeek | `/models` de DeepSeek | Sí, entre turns | `low`, `high` (predeterminado), `max` para todos los modelos | Ninguno; una sola ventana, mostrada como `1.05M` |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/providers/models-and-reasoning/">oar.sh/es/docs/providers/models-and-reasoning/</a>. Los cambios hechos aquí se sobrescriben.</sub>
