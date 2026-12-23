<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-plan-board) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cuando un agente en modo *plan* tiene un plan, OAR lo muestra con un tablero: el
texto del plan y unos pocos botones que deciden qué pasa después. Lees el plan y
luego haces que se lleve a cabo o tomas tú el control. El tablero es la forma en
que un plan se convierte en trabajo sin que vuelvas a escribir nada.

El tablero lleva el encabezado **Plan ready for review** (Plan listo para revisar) en todos los proveedores. Está dentro de la
respuesta del agente, debajo del texto y encima de sus adjuntos y líneas de
herramientas. Mientras el turn sigue en curso, está en la burbuja del turn en
curso, y pasa a la respuesta cuando llega la respuesta. Si la respuesta ya
contiene el plan, el plan se muestra una sola vez, como la respuesta, y el
tablero solo añade sus botones.

Para saber qué es el modo *plan* y con qué firmeza lo respeta cada proveedor,
consulta [Modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29).

<a id="actions"></a>

## Los botones

Los botones vienen en este orden en todos los proveedores:

| Botón | Qué hace |
|---|---|
| **Approve plan** (Aprobar el plan) <kbd>Nuevo en 0.9.20</kbd> | Marca el plan como aprobado sin empezar el trabajo. Envía un mensaje por ti: «Plan approved by the user. Do not implement. Finish only the plan-only steps you were given, then stop.» Ese único turn corre en modo *agent*, porque *plan* bloquea las escrituras y puede que el documento del plan necesite un commit. La sesión se queda en *plan*, así que tu siguiente mensaje vuelve a planificar. |
| **Implement in autopilot** (Implementar en autopilot) | Envía un mensaje por ti en modo *autopilot*: «Please implement the approved plan now.» El área de redacción cambia a **Autopilot**. |
| **Stop here and prompt myself** (Detenerse aquí y escribir yo el prompt) | Envía un mensaje por ti en modo *agent*: «I approved the plan. Let's proceed interactively with implementation.» El área de redacción cambia a **Agent**. |
| **Stop here** (Detenerse aquí) | Cierra el tablero. No envía nada y deja el modo como está (sigue en *plan*). |

Los mensajes aparecen en la transcripción como mensajes tuyos y se ejecutan
como turns normales. Usan el modelo más reciente de la conversación. <kbd>Nuevo en 0.9.20</kbd>
Solo llevan su línea, no el plan: la sesión escribió el plan y ya lo tiene.
Las tarjetas que seguían esperando cuando el relay se actualizó a 0.9.20
también reciben **Approve plan**.

El tablero no tiene ningún campo para instrucciones. Para cambiar el plan,
escribe un mensaje en el [área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29) como siempre, por ejemplo «Quita el paso 3 y usa en su
lugar el helper que ya existe». Con el área de redacción todavía en **Plan**, el
agente revisa el plan y puede seguir un tablero nuevo.

Un tablero admite una sola elección. Cuando haces clic, los botones dejan paso a
una línea que dice qué se eligió, por ejemplo `Chosen: Implement in autopilot`.
El plan se queda en la respuesta. Si el tablero se cerró sin una elección
registrada, la línea dice `Dismissed` o `Closed`. En una [vista compartida de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer) los botones no
se muestran.

<a id="waiting"></a>

## Mientras el tablero está abierto

En Claude, DeepSeek y Copilot, el agente no está esperando. La
herramienta de plan se rechaza a propósito, para que el agente no pase sin más a
implementar, y se le indica que termine el turn con un mensaje de cierre breve:
tu decisión llega como un mensaje nuevo. En Cursor y Grok, el tablero se crea a
partir de la respuesta terminada, así que el turn ya ha acabado. Por tanto, el
turn ha terminado cuando ves el tablero, y la conversación está inactiva.

El tablero no tiene límite de tiempo y nada lo cierra por sí solo. Se queda hasta
que usas un botón o eliminas la conversación. Escribir un mensaje normal no lo
cierra, y sus botones siguen funcionando después. La lista de conversaciones no
muestra ningún estado especial para un tablero pendiente: el color del título
sigue a la sesión, como se describe en [La lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29).

Si pulsas un botón mientras el turn del plan sigue en curso, su mensaje no se
envía a ese turn: espera y corre como turn propio cuando el turn del plan ha
terminado.

Cualquier dispositivo con sesión iniciada en el relay puede responder al
tablero, y todas las páginas abiertas se actualizan. <kbd>Nuevo en 0.9.20</kbd> El tablero
también está en la [Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#plan-cards), con
los mismos botones. Gana la primera respuesta:
una segunda se rechaza porque el tablero ya no está pendiente.

<a id="recognized"></a>

## Cómo se reconoce un plan

Un tablero del plan viene de una de dos fuentes:

- **La herramienta de plan propia del proveedor.** El agente la llama cuando ha
  terminado de planificar. OAR toma el texto del plan de la llamada.
- **El texto de la respuesta.** Cuando el proveedor no tiene herramienta de plan,
  o la herramienta no dio texto, OAR mira la respuesta final de un turn en modo
  *plan*. Si al menos dos líneas empiezan por `- `, `* ` o un número y un punto
  (`1. `), la respuesta se trata como un plan y el texto de la respuesta se
  convierte en el tablero. Los espacios iniciales no importan, así que las líneas
  sangradas cuentan. Un plan escrito como prosa no recibe tablero.
  <kbd>Nuevo en 0.9.26</kbd> Esta regla ya no se aplica en Claude, Claude API y DeepSeek;
  consulta [más abajo](#hand-over-only).

Cada turn recibe como mucho un tablero.

<a id="hand-over-only"></a>

### Claude, Claude API y DeepSeek: solo una entrega <kbd>Nuevo en 0.9.26</kbd>

En Claude, Claude API y DeepSeek un tablero solo viene de un plan que el
agente entrega con su herramienta de plan. Una respuesta en *plan* que termina
sin entrega no recibe tablero, aunque tenga una lista, así que una sesión que
se queda en *plan* ya no tiene botones bajo cada respuesta de estado. Los
tableros que una versión anterior creó a partir de esas respuestas siguen
pendientes hasta que usas un botón.

<a id="long-plans"></a>

## Planes largos <kbd>Nuevo en 0.9.26</kbd>

El tablero muestra el plan completo, hasta 200.000 caracteres. Un plan más
largo se corta, en un salto de línea cuando se puede, y termina con una línea
que dice cuánto falta y, si el agente indicó uno, el archivo que contiene el
plan completo. Un corte dentro de un bloque de código cierra primero el
bloque, para que esa línea no se muestre como código. Antes de 0.9.26 todos
los planes se cortaban a los 12.000 caracteres, sin ninguna marca.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | El tablero viene de | Cuándo |
|---|---|---|
| GitHub Copilot y OpenAI | La llamada de salida del plan de la runtime; si no, el texto de la respuesta | La regla del texto se aplica en *plan*, y en *ask* si en ese turn no se aprobó ninguna acción que cambie algo |
| Claude | Solo la herramienta de plan de Claude (`ExitPlanMode`) | Siempre que el agente entrega un plan. <kbd>Nuevo en 0.9.26</kbd> La regla del texto ya no se aplica; antes se aplicaba en *plan* |
| Claude API <kbd>Nuevo en 0.9.18</kbd> | Como Claude | Como Claude |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Como Claude | Como Claude |
| Claude Cloud | Sin tablero | Un chat de [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29) no tiene modos del relay |
| Cursor | Solo el texto de la respuesta | Solo *plan*. Consulta [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29) |
| Grok | Solo el texto de la respuesta | Solo *plan*. Consulta [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29) |
| OpenAI Image | Sin tablero | Los modos no tienen efecto ahí |

En Claude, Claude API y DeepSeek, un plan que llega como ruta de archivo en
lugar de como texto en línea se lee de ese archivo. Si no se encuentra ningún
texto del plan, se indica al agente que repita el plan completo como su
mensaje final. <kbd>Nuevo en 0.9.26</kbd> Esa respuesta ocupa entonces el lugar del plan
en el tablero; antes le llegaba el turno a la regla del texto.

<a id="plan-only"></a>

## En una sesión de solo plan <kbd>Nuevo en 0.9.20</kbd>

Una [sesión de solo plan](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#plan-only) está
bloqueada en *plan* frente a los agentes. Su tablero marca **Approve plan**
como el botón recomendado. Antes de **Implement in autopilot**, **Implement
with autopilot fleet** y **Stop here and prompt myself**, que salen de *plan*,
pregunta:

```text
This session is plan-only. Implement in autopilot leaves plan mode. Go on?
```

**Approve plan** y **Stop here** nunca preguntan. El bloqueo sigue activo
después de que confirmas; solo cambia el modo de la sesión.

<a id="notifications"></a>

## Notificaciones

Un plan listo envía una [notificación push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events) titulada **Plan ready for review**. Si el
dispositivo no tiene activada la vista previa del mensaje, el texto es «The agent
posted a board for review.»; con vista previa, muestra el título del tablero. El
interruptor es **Boards (plan reviews)** (Tableros, revisiones de plan) en
**Settings → Notifications** (Ajustes → Notificaciones), activado de forma
predeterminada. Como toda notificación push, solo se envía mientras ningún
dispositivo tiene la app en primer plano. Consulta [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#notifications).

<a id="transcript"></a>

## Después, en la transcripción

El tablero se queda en su respuesta: el plan y después la línea `Chosen: ...`.
Se vuelve a cargar cuando reabres la conversación. El mensaje que envió un botón
es un mensaje normal del usuario a continuación. Tras **Stop here** no hay
mensaje; el tablero muestra `Chosen: Stop here`.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/plan-board/">oar.sh/es/docs/conversation/plan-board/</a>. Los cambios hechos aquí se sobrescriben.</sub>
