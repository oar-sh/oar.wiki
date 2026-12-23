<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Relay-modes) · [Deutsch](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un modo del relay le dice al agente cómo trabajar en tu siguiente mensaje:
preguntar primero, solo planificar, trabajar como un agente de programación
normal o seguir sin detenerse. Eliges el modo en los [ajustes del chat](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#settings) del área de redacción para cada mensaje, así que puedes planificar en un
mensaje y dejar que el agente implemente en el siguiente.

<a id="modes"></a>

## Los cuatro modos

| Modo | Lo que hace el agente |
|---|---|
| *ask* | Hace preguntas aclaratorias antes de empezar a implementar, y no adivina donde una respuesta cambiaría el resultado. |
| *plan* | Redacta un plan y no lo implementa salvo que se lo pidas. Puede leer el código. |
| *agent* | Trabaja como un agente de programación interactivo y usa sus herramientas. Cuando necesita una aclaración, pregunta mediante una tarjeta de pregunta. Es el modo predeterminado. |
| *autopilot* | Actúa directamente sobre la petición y sigue adelante. Solo pregunta cuando tu respuesta es realmente imprescindible para continuar. |

Una pregunta en cualquier modo aparece como una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29).
Incluso en *autopilot* se le indica al agente que pregunte así cuando de verdad te necesita.

En *plan*, la respuesta termina con un tablero **Plan ready for review** (Plan
listo para revisar) bajo el plan, con las acciones **Approve plan** (Aprobar el
plan), **Implement in autopilot** (Implementar en autopilot), **Stop here and
prompt myself** (Detenerse aquí y escribir yo el prompt) y **Stop here**
(Detenerse aquí). <kbd>Nuevo en 0.9.20</kbd> **Approve plan** ejecuta un turn en modo
*agent* y deja la conversación en *plan*. Las dos siguientes fijan el modo de la conversación, *autopilot* para la primera y *agent* para la
segunda, y envían un mensaje que ejecuta el plan. **Stop here** no envía nada y
deja el modo en *plan*. Consulta
[El tablero del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29).

<a id="choosing"></a>

## Elegir un modo

- <kbd>Nuevo en 0.9.21</kbd> El **⚙** del área de redacción abre sus ajustes, cuyo campo
  **Mode** (Modo) ofrece **Agent**, **Ask**, **Plan** y **Autopilot**. Un toque
  en el modo de la etiqueta del área de redacción los abre en ese campo. El modo
  se aplica al mensaje que envías a continuación.
- La etiqueta muestra el modo como el último de modelo · reasoning effort · modo;
  **Autopilot** aparece ahí como **Auto**.
- Puedes cambiarlo entre dos mensajes cualesquiera. Cada mensaje lleva el modo
  que estaba seleccionado cuando lo enviaste.
- La elección se guarda por conversación. Cuando vuelves a abrir una
  conversación, el campo muestra el modo con el que se usó por última vez.
- Una conversación nueva empieza con el modo que elegiste por última vez en este
  navegador, o **Agent** si nunca elegiste ninguno.
- El campo está oculto en una [vista compartida de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29) y en un chat de [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#limits). Un chat de [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-not) sigue mostrando los cuatro modos, pero allí no tienen efecto.

<a id="plan-only"></a>

## Sesiones de solo plan <kbd>Nuevo en 0.9.20</kbd>

Una sesión se puede bloquear en *plan* para que los agentes no puedan sacarla
de ahí. Sirve para una sesión que solo debe planificar mientras otros agentes
le envían prompts o cambian sus ajustes.

- **Activarlo.** En el [cuadro de diálogo **🧠**](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29#dialog)
  de la sesión, activa **Plan only: agents can't take this session out of plan
  mode** (Solo plan: los agentes no pueden sacar esta sesión del modo plan). El
  interruptor está en todas las sesiones, y puedes desactivarlo en cualquier
  momento. Un agente puede poner el bloqueo con
  [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#plan-only) cuando
  se lo pides. Elegir *plan* sin más nunca lo activa.
- **Lo que ves.** La etiqueta del área de redacción y su campo **Mode** dicen
  **Plan 🔒**, el campo con un borde discontinuo. Su descripción emergente dice «Mode · plan-only: agents can't
  take this session out of plan mode».
- **Lo que los agentes no pueden hacer.** Se rechaza un mensaje o un cambio de
  ajustes de un agente que indique otro modo, y no se pone nada en cola ni se
  cambia nada. Un mensaje que no indica modo corre en el modo propio de la
  sesión. El bloqueo protege de errores: un agente aún puede quitarlo, pero
  solo en el mismo cambio de ajustes que indica el modo nuevo.
- **Lo que tú sigues pudiendo hacer.** Cambiar el modo tú mismo, con el
  campo **Mode** o con un botón del [tablero del plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29#plan-only).
  El tablero pregunta antes de un botón que sale de *plan*.

Una compactación conserva el bloqueo. Un turn cortado por un límite de uso o
por un reinicio del relay sigue en *plan*, salvo el propio turn de **Approve
plan**, que termina en *agent*.

<a id="agent-tools"></a>

## Lo que cambia un modo para las herramientas de agente

- **`relay_tool`.** En *ask* y *plan*, cada acción de escritura de
  [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#approvals) (`send`,
  `create_session`, `answer_question`, `stop`, `archive`) te pregunta primero
  con una tarjeta de pregunta. En *agent* y *autopilot* no lo hace, salvo que se
  aplique otra regla de esa herramienta. <kbd>Nuevo en 0.9.20</kbd> El agente de una
  sesión de solo plan cuenta aquí como en *plan*, también durante el único
  turn en *agent* después de **Approve plan**.
- **Una tarjeta de pregunta que nadie responde.** Tras el tiempo límite de la
  tarjeta, se le dice al agente: «[No user response before timeout — continue according to the current
  relay mode.]» Lo que haga entonces depende del agente y de las instrucciones
  del modo. El tiempo límite en sí está en la página de
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29#timeout).

<a id="by-provider"></a>

## Por proveedor

Cada modo es una petición al agente; algunos proveedores también imponen parte
de él. La tabla muestra cómo aplica cada proveedor un modo.

| Proveedor | *plan* | *ask* | *autopilot* | *agent* |
|---|---|---|---|---|
| GitHub Copilot y OpenAI | Modo plan nativo, más una instrucción en el prompt. Se rechaza todo lo que no sea de solo lectura. | Instrucción en el prompt. Cada acción que no es de solo lectura te pregunta primero. | Modo autopilot nativo, más una instrucción en el prompt. | Modo normal, más una instrucción en el prompt. |
| Claude | El modo de permisos plan del Agent SDK. | Añadido al prompt del sistema. | Añadido al prompt del sistema. | Comportamiento predeterminado. |
| Claude Cloud | Sin modos. | Sin modos. | Sin modos. | El único modo. |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude. | Como Claude. | Como Claude. | Como Claude. |
| Cursor | El modo plan nativo del SDK. | Instrucción en el texto del mensaje. | Instrucción en el texto del mensaje. | Predeterminado, no se añade nada. |
| Grok | Instrucción en el texto del mensaje. | Instrucción en el texto del mensaje. | Instrucción en el texto del mensaje. | Predeterminado, no se añade nada. |
| OpenAI Image | Sin efecto. | Sin efecto. | Sin efecto. | Sin efecto. |

<a id="copilot-sdk"></a>

### GitHub Copilot y OpenAI

Estos proveedores son los que se ciñen más estrictamente. Además de la instrucción, OAR
pasa el modo a la runtime de Copilot (*plan* como modo plan, *autopilot* como
modo autopilot, los demás como el modo interactivo normal) y decide él mismo
cada solicitud de permiso:

- Una solicitud que solo lee se aprueba en todos los modos.
- En *agent* y *autopilot*, se aprueba todo lo demás.
- En *plan*, se rechaza todo lo demás. Se le dice al agente que la conversación
  está en modo plan, que leer está permitido y que en su lugar describa el
  cambio o te pida que cambies al modo agent.
- En *ask*, todo lo demás muestra una tarjeta de pregunta, «Copilot wants to run: ...
  Approve this action?» (Copilot quiere ejecutar: ... ¿Apruebas esta acción?),
  con **Approve** (Aprobar) y **Deny** (Denegar). Puedes escribir un motivo en
  lugar de pulsar **Deny**, y el agente lo recibe. Si la tarjeta agota su
  tiempo sin respuesta, se le dice al agente que no había nadie disponible.

En estos proveedores, un tablero [**Plan ready**](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29#recognized) (Plan listo) también puede salir de una respuesta en *ask*
cuando no se aprobó nada en ese turn y la respuesta se lee como un plan.

La comprobación de permisos sigue el modo del mensaje que abrió el turn en
curso. Si envías un mensaje en otro modo mientras ese turn está en curso, se le
dice al agente el nuevo modo, pero las aprobaciones y los rechazos siguen con el
primer modo hasta que termina el turn. Un mensaje que cruza la frontera de
*plan* espera en su lugar ([más abajo](#changing)).

<a id="claude"></a>

### Claude

- *plan* usa el modo de permisos plan propio del Agent SDK, así que el
  proveedor lo impone. Cuando el agente termina su plan, aparece el tablero y el
  turn termina para que lo revises. El agente no pasa a implementar por su
  cuenta.
- *ask* y *autopilot* son frases añadidas al prompt del sistema. *agent* no
  añade nada.
- Claude ejecuta todas las herramientas sin preguntarte, en todos los modos.
  *ask* no convierte el uso de herramientas en aprobaciones; hace que el agente
  haga preguntas. <kbd>Nuevo en 0.9.22</kbd> La única excepción es una llamada que Claude
  Code marca como reservada a una persona, como un `rm -rf` de la carpeta de
  trabajo: espera en una tarjeta [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check).

Un cambio de modo surte efecto con el siguiente mensaje que inicia un turn. Un
mensaje que envías a un turn que aún está en curso no cambia el modo, diga lo
que diga el campo **Mode**; el nuevo modo se aplica a partir del turn siguiente. Un
mensaje que cruza la frontera de *plan* no se envía en absoluto al turn en
curso ([más abajo](#changing)). El prompt del sistema se fija cuando arranca el proceso de sesión. Un cambio a
*ask* o *autopilot*, o desde ellos, inicia al instante un proceso nuevo si allí
no se está ejecutando nada. Mientras haya tareas en segundo plano o mensajes de
seguimiento en cola activos, el turn se ejecuta con el prompt anterior, así que
*ask* y *autopilot* pueden surtir efecto solo cuando estos terminen (*plan*
cambia al instante en cualquier caso).

<a id="claude-cloud"></a>

### Claude Cloud

Un chat de Claude Cloud no tiene modos del relay. La sesión se ejecuta bajo el
modo de permisos propio de la nube, y los ajustes del área de redacción no
tienen campo **Mode**.

<a id="deepseek"></a>

### DeepSeek

<kbd>Nuevo en 0.9.17</kbd> Un chat de DeepSeek ejecuta Claude Code en el host del relay, así
que toma el modo exactamente como un chat de [Claude](#claude): *plan* es el modo
de permisos plan de Claude Code y termina con el tablero **Plan ready for review**, *ask* y *autopilot*
se añaden al prompt del sistema, y un cambio de modo surte efecto en los mismos
momentos.

<a id="cursor"></a>

### Cursor

- *plan* ejecuta el mensaje en el modo plan nativo del SDK. Todos los demás
  modos se ejecutan como el modo agent normal.
- El SDK no tiene un sitio para instrucciones permanentes, así que para *ask* y
  *autopilot* OAR pone delante de tu mensaje una línea que empieza por
  `[Relay mode: ...]`. Solo lo hace cuando cambia el modo. Cuando pasas de uno de
  estos modos a otro modo, el siguiente mensaje lleva una línea que dice que las
  instrucciones del modo anterior ya no se aplican.
- Un turn de plan muestra un tablero **Plan ready** cuando la respuesta final
  parece un plan.

<a id="grok"></a>

### Grok

Grok no tiene ningún modo que OAR pueda fijar. Los tres modos distintos de
*agent* funcionan mediante una línea `[Relay mode: ...]` delante de tu mensaje,
añadida cuando cambia el modo. Esto incluye *plan*: se le pide al agente que
elabore un plan antes de cambiar código y que esboce pasos en lugar de
implementar. Nada le impide editar archivos de todos modos, y OAR aprueba todas
las solicitudes de permiso que hace Grok en todos los modos. Un turn de plan
muestra un tablero **Plan ready** cuando la respuesta final parece un plan.

<a id="openai-image"></a>

### OpenAI Image

Un chat de imágenes envía tu prompt a la API OpenAI Images, que no tiene
noción de modos. Allí el modo no tiene efecto.

<a id="changing"></a>

## Cuando cambia el modo

Un modo se aplica a partir del siguiente mensaje.

<kbd>Nuevo en 0.9.20</kbd> Un mensaje cuyo modo está al otro lado de *plan* respecto al
turn en curso espera y corre como turn propio cuando termina el que está en
curso: *plan* a un lado, *agent*, *ask* y *autopilot* al otro. Si se enviara
al turn en curso, le daría a un turn en *plan* acceso de escritura a mitad de
camino, o se lo quitaría a un turn que escribe. El botón de enviar dice
entonces **Queue** (Poner en cola), con la descripción emergente «Queued behind
the running turn: plan mode and the writing modes do not steer into each
other». Los mensajes del mismo lado se envían al turn en curso como antes, en
los proveedores que permiten [corregir el rumbo](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29).

En los proveedores que añaden
una instrucción cuando cambia el modo (Copilot, Cursor, Grok), la instrucción
sigue vigente hasta que vuelves a cambiar el modo; los mensajes siguientes en el
mismo modo no la vuelven a llevar. Para un turn que ya está en curso, consulta
las notas de Claude (que también se aplican a DeepSeek) y de GitHub Copilot y
OpenAI, más arriba. Para los demás proveedores, esta página no
lo dice.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/sessions/relay-modes/">oar.sh/es/docs/sessions/relay-modes/</a>. Los cambios hechos aquí se sobrescriben.</sub>
