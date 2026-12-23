<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-context-window) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La ventana de contexto es la cantidad de texto que un modelo puede leer de una
vez. Contiene el prompt del sistema, las definiciones de herramientas, los
archivos de memoria que haya, y cada mensaje, resultado de herramienta y
respuesta de la conversación hasta ahora. En una conversación larga se llena,
y una ventana más llena implica turns más lentos y más caros hasta que se
acorta el historial; consulta [Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29).

OAR muestra cuánto ocupa la ventana en dos lugares: una línea fina a lo largo
del borde superior del [área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29), que siempre está a la vista, y el cuadro de diálogo de contexto **🧠**,
que desglosa la cifra.

<a id="indicator"></a>

## La línea sobre el área de redacción

La línea recorre el borde superior del área de redacción. Te dice de un vistazo
cuánta parte de la ventana usa la conversación. Tiene dos modos de
visualización, que se fijan en `config.json` con `contextIndicatorMode` (consulta
[config.json](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29)):

| Modo | Lo que ves |
|---|---|
| `default` | Una línea a todo lo ancho. Su color va del verde, cuando la ventana está vacía, al rojo, cuando está llena. |
| `bar` | La misma línea, que crece desde la izquierda hasta la parte de la ventana en uso. |

Cuando OAR no tiene ninguna cifra para la conversación, la línea es de un gris
neutro. Es lo que pasa antes del primer turn, y con los proveedores que no
informan de nada (consulta [Por proveedor](#by-provider)).

La línea se actualiza:

- cuando abres una conversación;
- poco después de que llegue un mensaje a la conversación que estás viendo;
- cuando termina un turn.

En Claude, DeepSeek, Claude Cloud, Cursor y Grok la cifra se registra cuando
termina un turn, así que la línea se mueve una vez por turn.

<a id="dialog"></a>

## El cuadro de diálogo de contexto 🧠

Haz clic en **🧠** en la [cabecera de la conversación](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons); su tooltip dice *Check current
context* (Comprobar el contexto actual). <kbd>Nuevo en 0.9.21</kbd> Cuando la cabecera no
tiene sitio para él, es **🧠 Context usage** (Uso del contexto) en el menú
**︙**, y los [ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings) del
área de redacción tienen la misma entrada. El cuadro de diálogo se titula **Context usage**. Su subtítulo es
del tipo `Claude session 1a2b3c4d`: el proveedor y los ocho primeros caracteres
del id de la sesión (las conversaciones de OpenAI dicen *Copilot*, porque las
ejecuta el agente de Copilot). Antes de que exista una sesión dice `Conversation` y los ocho
primeros caracteres del id de la conversación. Sin una conversación abierta, el cuadro de diálogo dice
*Open a conversation to see its context usage.* (Abre una conversación para ver su uso del contexto.)

<kbd>Nuevo en 0.9.25</kbd> Con una conversación abierta, arriba hay pestañas: **🧠
Context** (Contexto), en la que se abre el cuadro de diálogo y que describe
esta página, y **🖼️ Media** (Multimedia), con el número de imágenes y vídeos
de la conversación en la pestaña. **🖼️ Media** los muestra como una
cuadrícula; consulta [La galería multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery).
<kbd>Nuevo en 0.9.46</kbd> Una tercera pestaña, **🧰 Tools** (Herramientas), cambia las
herramientas de la sesión ([más abajo](#tools)); el **🧰 N off** (N desactivadas) del área de
redacción abre ahí el cuadro de diálogo.

Lo que muestra la pestaña **🧠 Context**, de arriba abajo:

- **El modelo**, y un titular con el total y la ventana. En Claude y
  DeepSeek el titular es del tipo `60.9k used · compaction window 100.0k · model limit 1M`;
  el límite del modelo aparece cuando se conoce. En los demás proveedores es
  del tipo `221.3k / 1.0M tokens (22%)`.
- **Una barra** con una parte de color por categoría.
- **Una tabla** con las columnas **Category** (Categoría), **Tokens** y **Usage** (Consumo) (la
  parte de la ventana).
- **Notas** bajo la barra: *As of the last completed turn* (Según el último turn completado), seguido de la
  hora y el modelo, te dice cuándo se tomaron las cifras. Otras notas indican
  cuándo una cifra es una estimación (consulta [Por proveedor](#by-provider)).
- En Claude, el control deslizante de la [ventana de compactación automática](#slider), los controles de razonamiento
  y la fila **Commit attribution** (Atribución de commits). Consulta
  [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#thinking-control). Los chats de Claude Cloud iniciados
  desde una carpeta también muestran la fila de atribución. <kbd>Nuevo en 0.9.17</kbd> Los chats de DeepSeek
  muestran solo el control deslizante: DeepSeek siempre razona, y su atribución de commits se
  fija en su pestaña de ajustes. Consulta
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#reasoning-effort).
- <kbd>Nuevo en 0.9.22</kbd> Con cualquier proveedor, **💭 Thoughts** (Pensamientos) con
  **Expanded** (Expandido) o **Collapsed** (Contraído), y **🧵 Stream view**
  (Vista de flujo) con **On** (Activado) u **Off** (Desactivado): las mismas
  opciones que
  [**Expand thoughts while an agent works**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#thoughts)
  (Expandir el razonamiento mientras un agente trabaja) y
  [**Stream view**](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stream-view) en
  **Settings → Appearance** (Ajustes → Apariencia), guardadas en este navegador para
  todas las conversaciones.
- <kbd>Nuevo en 0.9.16</kbd> En una sesión que inició un agente, con cualquier proveedor, el interruptor
  **Agents in this conversation may start sessions** (Los agentes de esta conversación pueden iniciar sesiones). Consulta
  [Permitir que una sesión iniciada inicie sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#may-create).
- Un bloque plegado **Raw details** (Detalles sin procesar) con el texto propio de la runtime, cuando lo
  hay.

**Refresh** (Actualizar), arriba a la derecha, vuelve a leer las cifras. En Claude, DeepSeek,
Claude Cloud, Cursor y Grok solo cambian cuando termina un turn, así que importa sobre todo tras un
turn que terminó con el cuadro de diálogo abierto.

<a id="categories"></a>

### Las categorías

Las filas de la tabla dependen del proveedor. En Claude y DeepSeek, ambos
ejecutados por Claude Code, son las categorías de las que informa el propio Claude Code, con los nombres que él les da, por
ejemplo **System prompt** (Prompt del sistema),
**System tools** (Herramientas del sistema), **Skills** (Habilidades) y **Messages** (Mensajes), y **MCP tools** (Herramientas MCP), **Memory
files** (Archivos de memoria) y **Custom agents** (Agentes personalizados) cuando la sesión los tiene. Dos filas más
describen el resto de la ventana:

| Fila | Significado |
|---|---|
| **Free space** (Espacio libre) | La parte de la ventana que sigue sin usarse y que la conversación puede llenar. |
| **Auto-compact reserve** (Reserva de compactación automática) | La parte de la ventana por encima del umbral de compactación automática. La conversación se compacta antes de llegar ahí, así que nunca se llena. Solo aparece cuando la compactación automática está activada y se conoce el umbral. |

Una herramienta que Claude Code lista pero no ha cargado se marca como *(deferred)* (diferido). Se
muestra en la tabla pero no cuenta en el total, y una nota lo indica. Por
eso las filas pueden sumar más que el titular.

<a id="tools"></a>

## La pestaña 🧰 Tools <kbd>Nuevo en 0.9.46</kbd>

La pestaña **🧰 Tools** lista las herramientas de la sesión en dos grupos,
cada una con un interruptor. **OAR tools** (Herramientas de OAR) reúne
`relay_tool` y `preview`; **Built-in tools** (Herramientas integradas) reúne
**Shell**, **Edit files** (Editar archivos), **Read files** (Leer archivos),
**Web**, **Sub-agents** (Subagents) y **Skills**. Una herramienta que no está
como dicen los valores predeterminados se marca con un punto azul (su
tooltip dice *Differs from the default*, Difiere del valor predeterminado), y **Reset to default** (Restablecer los
valores predeterminados) devuelve la sesión a los valores predeterminados de
[Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#tools) (Ajustes → Herramientas).

<a href="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/session-tools-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46" alt="El cuadro de diálogo 🧠 de una conversación de Claude en OAR, en su pestaña 🧰 Tools: los grupos OAR tools y Built-in tools con un interruptor por herramienta, Shell y Web desactivados y cada uno marcado con un punto como distinto del valor predeterminado, y Reset to default; el área de redacción detrás dice 🧰 2 off"></picture></a>

Un cambio vale a partir del siguiente turn. Un `relay_tool` o un `preview`
desactivado se rechaza si el agente lo llama. Las sesiones de Claude, Claude
API y DeepSeek también ocultan al agente las herramientas desactivadas, y lo
mismo hacen las de Copilot, Cursor y Grok (ver más abajo). Mientras alguna
herramienta está desactivada, la etiqueta del área de redacción muestra
**🧰 N off** (N desactivadas). Donde las herramientas integradas de un
proveedor no se pueden cambiar, la pestaña lo dice; las sesiones de Claude
Cloud y de OpenAI Image no tienen herramientas de OAR. Las sesiones que crea
un paso de pipeline conservan sus propias herramientas fijas.

Las sesiones de Claude, Claude API, DeepSeek, Copilot, Cursor y Grok ocultan
todas lo que la pestaña desactiva. En Cursor, un subagent conserva sus
propias herramientas salvo que **Sub-agents** también esté desactivado,
**Skills** no se puede cambiar, y la generación de imágenes cuenta como
**Edit files**; en Grok solo se pueden cambiar `relay_tool` y `preview`. La
selección no es un sandbox: una sesión con **Shell** activado puede hacer
buena parte del mismo trabajo con comandos (consulta
[Límites de esta protección](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#not-closed)).

<a id="slider"></a>

## El control deslizante de la ventana de compactación automática

En Claude y DeepSeek, el cuadro de diálogo contiene el control deslizante **Auto-compact window** (Ventana de compactación automática).
Fija cuántos tokens de contexto puede acumular la conversación antes de que Claude
Code la compacte. El ajuste pertenece a la conversación, no al relay.
Los demás proveedores no tienen un control así.

El control deslizante tiene siete posiciones: **Auto**, 100k, 150k, 200k, 300k, 500k y 1M.
**Auto** es el valor predeterminado y deja la elección a Claude Code, que elige una
ventana adecuada al modelo. 100k es el mínimo: Claude Code ignora cualquier valor
menor. <kbd>Nuevo en 0.9.17</kbd> En un chat de DeepSeek, **Auto** significa 400k tokens: el
relay le da a Claude Code esa ventana salvo que elijas otra posición, así que un chat
largo de DeepSeek se compacta mucho antes de que se llene su ventana de 1M. La compactación en sí, y lo que significa cada posición, están en
[Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#window).

Lo que te dice el cuadro de diálogo alrededor del control deslizante:

- **La línea de debajo** empieza por *Effective:* (Efectivo:) y da el umbral
  vigente, por ejemplo `compacts at 967.0k of 1.0M tokens · auto (model-tuned)`.
  La última parte dice de dónde viene: *auto (model-tuned)* (auto, ajustado al modelo), *model
  default* (predeterminado del modelo), *from settings* (de los ajustes) (tu control deslizante), *from
  CLAUDE_CODE_AUTO_COMPACT_WINDOW* (de CLAUDE_CODE_AUTO_COMPACT_WINDOW), o *from client data* (de los datos del cliente). Antes del primer
  turn dice *— (known after the first turn)* (se conoce tras el primer turn). La variable de entorno se describe en
  [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29).
- *Auto-compact is disabled for this session.* (La compactación automática está desactivada en esta sesión.) aparece cuando Claude Code informa
  de que la compactación automática está desactivada.
- Una nota dice cuándo entra en vigor un ajuste nuevo: *Applies after the current turn.* (Se aplica tras el turn actual.),
  *Applies when background work has finished.* (Se aplica cuando termina el trabajo en segundo plano.) o *Applies on the next message
  (the session restarts once).* (Se aplica en el próximo mensaje; la sesión se reinicia una vez.)
- *The conversation will be compacted on the next message.* (La conversación se compactará en el próximo mensaje.) te avisa cuando
  eliges una ventana menor que lo que la conversación ya usa.

Mover el control deslizante solo cambia la etiqueta y las notas. El ajuste se guarda
cuando cierras el cuadro de diálogo (con **×**, Escape o un clic fuera de él), y un
aviso breve lo confirma, por ejemplo *Auto-compact window set to 200k tokens.* (Ventana de compactación automática fijada en 200k tokens.)
Si eliges **Auto**, el aviso es *Auto-compact window back to the model default.* (Ventana de compactación automática de vuelta al valor predeterminado del modelo.)
Claude Code solo lee la ventana al arrancar, así que la sesión se reinicia una vez
antes de tu próximo mensaje para aplicarla; consulta
[Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#window).

<a id="size"></a>

## El tamaño de la ventana

El tamaño de la ventana depende del modelo. Algunos modelos ofrecen una segunda
ventana, más grande, por ejemplo `1M`; la eliges en el campo **Context window** (Ventana de contexto) de los
[ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings) del área de redacción antes de enviar. Consulta
[Tamaño del contexto](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#context-size).

En Claude y DeepSeek el titular muestra dos cifras: la *compaction window* (ventana de compactación), que es
donde se compactará la conversación, y el *model limit* (límite del modelo), que es lo máximo que
puede contener el modelo. La ventana de compactación no puede ser mayor que el
límite del modelo. En los demás proveedores el titular muestra la ventana del modelo. Cuando
un proveedor no le indica a OAR la ventana, OAR usa una tabla integrada de modelos
conocidos, que incluye los modelos de DeepSeek con 1M; un modelo que no está en ninguna de las dos no tiene cifra de ventana. Para Cursor y Grok el cuadro de diálogo
muestra entonces solo un bloque de texto simple con los recuentos de tokens, sin barra, tabla ni
porcentaje.

<a id="by-provider"></a>

## Por proveedor

| | De dónde salen las cifras | Lo que muestra el cuadro de diálogo |
|---|---|---|
| GitHub Copilot y OpenAI | El registro de sesión que mantiene la runtime de Copilot. Medido. | Un desglose más grueso: **System/Tools** (Sistema/Herramientas) y **Messages**, luego **Free space** y, cuando la runtime informa de ella, **Auto-compact reserve**. |
| Claude | Claude Code informa del desglose tras cada turn. Medido. | Las categorías exactas, el titular de la ventana, el control deslizante. |
| DeepSeek | Como en Claude: Claude Code informa del desglose tras cada turn. Medido. | Lo mismo que en Claude, sin los controles de razonamiento ni la fila de atribución. |
| Claude Cloud | La sesión en la nube informa de los tokens usados y máximos tras cada turn. | El total, la ventana y el porcentaje, sin categorías. |
| Cursor | Calculado a partir de los recuentos de tokens del último turn. | El total y el porcentaje de la ventana, sin categorías. |
| Grok | Calculado a partir de los recuentos de tokens del último turn. | Lo mismo que en Cursor: un total, y un porcentaje cuando se conoce la ventana. |
| OpenAI Image | Nada. | Ningún dato de contexto. |

Algunos detalles:

- **Copilot.** Si la runtime ya no informa del desglose completo, OAR muestra
  solo un límite inferior a partir de los tokens que el modelo ha escrito hasta ahora, etiquetado
  *Estimated lower bound — this runtime does not report a full breakdown.* (Límite inferior estimado: esta runtime no informa de un desglose completo.) Le
  faltan las partes del prompt, el sistema, las herramientas y la caché.
- **Cursor.** Cada llamada al modelo de un turn vuelve a enviar el contexto, y Cursor
  informa de la suma. OAR divide la parte del prompt entre el número de llamadas y suma
  la salida. Cuando un turn hizo más de una llamada, el cuadro de diálogo indica que la cifra
  se estima a partir del consumo agregado de tokens del turn.
- **Grok.** El total es la entrada, los tokens en caché y la salida del
  último turn, y no se marca como estimación. El porcentaje solo aparece
  cuando se conoce la ventana del modelo.
- **Claude Cloud.** Las cifras se leen de la sesión cuando termina el turn.
  Si la sesión no informa de ningún consumo, el cuadro de diálogo no tiene nada que mostrar.

Antes del primer turn de una conversación de Claude, DeepSeek, Claude Cloud, Cursor o Grok
el cuadro de diálogo no tiene cifras. Muestra un bloque de texto simple con el modelo como
*unavailable* (no disponible) y una línea **Note** (Nota): *No context data captured yet for this
session; it is recorded when a turn completes.* (Aún no se han capturado datos de contexto para esta sesión; se registran cuando termina un turn.)

<a id="full"></a>

## Cuando la ventana está casi llena

| Proveedor | Qué pasa |
|---|---|
| Claude | Claude Code compacta la conversación en el umbral de compactación automática, por defecto cerca del límite del modelo. |
| DeepSeek | Claude Code compacta la conversación en el umbral de compactación automática: 400k tokens de la ventana de 1M, salvo que elijas otra ventana. |
| Copilot y OpenAI | La runtime compacta en segundo plano al 80 % de la ventana y se bloquea para compactar al 95 %. |
| Claude Cloud | OAR no fija nada; la transcripción muestra una línea cuando la sesión informa de una compactación. |
| Cursor, Grok | OAR no fija ni muestra nada. |

En cualquier proveedor puedes iniciar una conversación nueva que lleve un resumen
con [`/compact`](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#slash). Todo esto se describe en
[Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#by-provider).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/usage/context-window/">oar.sh/es/docs/usage/context-window/</a>. Los cambios hechos aquí se sobrescriben.</sub>
