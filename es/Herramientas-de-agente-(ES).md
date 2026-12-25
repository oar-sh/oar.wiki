<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agent-tools) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%83%84%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%B7%A5%E5%85%B7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%B7%A5%E5%85%B7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cada agente de programación trae sus propias herramientas: leer archivos,
ejecutar comandos, editar código. OAR añade un pequeño conjunto encima, para que
un agente pueda hacer cosas que solo puede hacer el relay: [trabajar con otras sesiones](https://github.com/oar-sh/oar/wiki/Agentes-que-trabajan-juntos-%28ES%29), publicar una [vista previa web](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29) y hacerte
una [pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) que puedes responder con un toque.

Nunca llamas tú a estas herramientas. Pides lo que quieres con palabras normales
y el agente elige la herramienta. Esta sección sirve para saber qué *puede*
hacer un agente, para qué necesita tu aprobación y qué envía y recibe
exactamente.

<a id="the-tools"></a>

## Las herramientas

| Herramienta | Qué hace un agente con ella | Página |
|---|---|---|
| `relay_tool` | Lista, lee, envía prompts, inicia, detiene y vigila otras sesiones, en este relay o en uno emparejado. Una herramienta, 31 acciones. | [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) |
| `preview` | Publica un servidor de desarrollo local o una carpeta en un enlace público, lista las vistas previas de su conversación y las cierra. | [preview](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) |
| `ask_user` | Te hace una pregunta con una tarjeta con botones y espera la respuesta. | [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29) |

- **[relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29)**: La herramienta de agente relay_tool — trabaja con sesiones en este relay y en relays emparejados. Las 31 acciones, sus parámetros y resultados, permisos, límites y errores.
- **[preview](https://github.com/oar-sh/oar/wiki/preview-%28ES%29)**: La herramienta de agente preview — publica un servidor de desarrollo local o una carpeta en un enlace público. Acciones, parámetros, resultados, configuración y límites.
- **[ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29)**: Cómo te hacen preguntas los agentes con una tarjeta con botones — la herramienta ask_user de OAR y las herramientas de pregunta propias de los proveedores, con sus parámetros por proveedor.

<a id="asking"></a>

## Lo que puedes pedir

Algunas peticiones y la herramienta que usaría un agente:

| Escribes | El agente usa |
|---|---|
| «Inicia tres sesiones que revisen cada una una de estas carpetas y luego resume lo que encontraron.» | `relay_tool`: `create_session`, `wait`, `read_session` |
| «Pregunta a la sesión de @build-box si el despliegue salió bien.» | `relay_tool`: `list_sessions`, `send` |
| «Vigila esas sesiones y avísame cuando una haga una pregunta o falle.» | `relay_tool`: `subscribe` |
| «¿Cuánto me queda del plan de Claude en este relay?» | `relay_tool`: `usage` |
| «Arranca el servidor de desarrollo y dame un enlace que pueda abrir en el teléfono.» | `preview`: `create` |
| «Antes de cambiar el esquema, consúltame.» | `ask_user` |

<a id="by-provider"></a>

## Por proveedor

Lo que hace una herramienta es igual en todos los proveedores. Lo que cambia es
si los agentes de un proveedor reciben la herramienta y el nombre con el que la
ven.

| Proveedor | `relay_tool` | `preview` | Tarjetas de pregunta |
|---|---|---|---|
| Claude | sí, como `mcp__relay__relay_tool` | sí, como `mcp__relay__preview` | `AskUserQuestion`, la propia de Claude, que OAR muestra como tarjeta |
| Claude API <kbd>Nuevo en 0.9.18</kbd> | sí, como `mcp__relay__relay_tool` | sí, como `mcp__relay__preview` | `AskUserQuestion`, la propia de Claude, que OAR muestra como tarjeta |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | sí, como `mcp__relay__relay_tool` | sí, como `mcp__relay__preview` | `AskUserQuestion` de Claude Code, que OAR muestra como tarjeta |
| GitHub Copilot y OpenAI | sí, como `relay_tool` | no hay herramienta: en su lugar, al agente se le explica cómo llamar a la API de vistas previas del relay | `ask_user` de OAR |
| Cursor | sí, como `relay_tool` | sí, como `preview` | `ask_user` de OAR |
| Grok | sí, mediante el servidor MCP de OAR (`oar`) | sí, mediante el servidor MCP de OAR (`oar`) | ninguna |
| Claude Cloud | no | no | `AskUserQuestion`, la propia de Claude, que OAR muestra como tarjeta |

> [!NOTE]
> **Por qué cambian los nombres**
>
> Los proveedores que reciben herramientas mediante el Model Context Protocol (MCP)
> anteponen el nombre del servidor al de la herramienta. Los agentes de Claude, de
> Claude API y de DeepSeek reciben las herramientas de OAR de un servidor llamado
> `relay`, así que `preview` aparece como `mcp__relay__preview`.
> Grok las recibe de un servidor llamado `oar`, y antepone el nombre a su manera.
> En todos los casos es la misma herramienta.

Los chats de **Claude API** y **DeepSeek** ejecutan Claude Code en el host del
relay, así que sus agentes reciben las herramientas exactamente igual que los de
un chat de Claude. Consulta
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) y [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29).

Las sesiones de **Claude Cloud** se ejecutan en un sandbox de Anthropic, no en tu
máquina. Las herramientas del relay no llegan hasta allí: una sesión en la nube
no tiene `relay_tool` ni `preview`. Los agentes de otras sesiones sí pueden
iniciar, leer, enviar prompts a y detener una sesión en la nube con `relay_tool`.

**Grok** recibe las herramientas de un pequeño servidor MCP que OAR conecta al
agente; la CLI de Grok las llama `oar__relay_tool` y `oar__preview`. Fijar la [variable de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29)
`OAR_MCP_SERVER=0` para el relay desactiva ese servidor; los agentes de Grok se
quedan entonces sin `relay_tool`, y en lugar de tener una herramienta `preview`
se les explica cómo llamar a la API de vistas previas. Antes de 0.9.28, el motor
de extensión de Copilot usaba el mismo servidor.

<a id="availability"></a>

## Cuándo está disponible una herramienta

| Herramienta | Los agentes la tienen cuando |
|---|---|
| `relay_tool` | hay al menos un relay emparejado, o **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay** (Ajustes → Relays → Sesiones de agentes → Los agentes pueden iniciar y usar sesiones en este relay) está activado. Sin ninguna de las dos cosas, la herramienta no se ofrece en absoluto. |
| `preview` | siempre, en los proveedores que la tienen. Que pueda publicar depende de la preview lane, que está desactivada hasta que la [configuras](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#setup); con la lane desactivada, la herramienta responde con el motivo. |
| `ask_user` | siempre, en los proveedores que la tienen. |

Una sesión sabe si recibe `relay_tool` cuando arranca su proceso de agente.
Después de emparejar el primer relay o de activar las sesiones de agentes, una
conversación que ya estaba en marcha puede no tener la herramienta hasta que su
agente se haya iniciado de nuevo. <kbd>Nuevo en 0.9.18</kbd> Lo mismo vale para el nuevo
nombre de la herramienta: una sesión que estaba en marcha cuando actualizaste a
0.9.18 puede tenerla todavía como `remote_relay`; consulta [El nombre](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#name).

<a id="control"></a>

## Lo que sigues controlando tú

- **Nada que vaya más allá de la conversación está activado de forma
  predeterminada.** Las sesiones de agentes están desactivadas hasta que las
  activas, un [relay emparejado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#unlock) está bloqueado en cada
  conversación hasta que lo mencionas, y la preview lane está desactivada hasta
  que la configuras.
- **Tarjetas de aprobación.** La primera sesión que un agente inicia en una
  conversación, la primera vez que vigila sesiones en un relay y cada acción de
  escritura en los [modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) *ask* y *plan* te preguntan primero, con una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals).
- **Las herramientas nunca le dan un token a un agente.** Las llamadas a otro
  relay pasan por tu propio relay, que guarda el token de ese relay. Esto no es
  un sandbox: un agente se ejecuta como el usuario del relay y podría leer del
  disco el archivo de configuración y la base de datos. Consulta
  [Qué expone OAR](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29#secrets).
- **Los enlaces de vista previa son públicos.** Cualquiera que tenga un enlace de
  vista previa puede abrirlo sin iniciar sesión. Al agente se le dice que lo
  advierta cuando te dé uno. Un agente solo lista y cierra las vistas previas de
  su propia conversación <kbd>Nuevo en 0.9.14</kbd>;
  **Settings → Previews** (Ajustes → Vistas previas) las muestra y cierra todas.

Los detalles están en la página de cada herramienta:
[relay_tool → Permisos y aprobaciones](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#permissions)
y [preview → Límites](https://github.com/oar-sh/oar/wiki/preview-%28ES%29#limits).

<a id="not-tools"></a>

## Lo que no son herramientas

Algunas cosas que hacen los agentes en OAR funcionan sin ninguna herramienta de
OAR:

- **Imágenes, vídeo y audio en una respuesta.** A los agentes se les dice que
  pueden insertar un archivo multimedia por su ruta absoluta; el relay [lo muestra integrado](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29). Es
  una instrucción en el prompt, no una herramienta. Los agentes de Claude Cloud
  no la reciben.
- **`/preview` en el área de redacción.** Puedes publicar, listar y cerrar vistas
  previas tú mismo escribiendo `/preview` ([área de redacción](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#slash)). No cuesta ningún turn de agente y funciona con
  todos los proveedores.
- **El tablero del plan.** Cuando un agente termina de planificar, OAR muestra un
  [tablero](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) **Plan ready** (Plan listo). En Claude y DeepSeek procede de la herramienta de plan propia de Claude Code, que
  OAR recoge.

<details>
<summary>En el código fuente</summary>

Para colaboradores y curiosos: dónde viven estas herramientas en el
[repositorio de OAR](https://github.com/oar-sh/oar). Cada herramienta se define
una sola vez, sin depender de un proveedor, en `shared/`, y un pequeño adaptador
la conecta a cada proveedor.

| Archivo | Qué contiene |
|---|---|
| [shared/remote-relay-contract.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/remote-relay-contract.mjs) | `relay_tool`: descripción, parámetros, acciones, permisos, límites, códigos de error, comprobación de la entrada |
| [shared/remote-relay-tool-core.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/remote-relay-tool-core.mjs) | `relay_tool`: la llamada que hace el adaptador de cada proveedor, y cuándo se ofrece la herramienta |
| [server/services/remote-relay-dispatcher.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/remote-relay-dispatcher.mjs) | `relay_tool`: qué hace cada acción, las comprobaciones previas, la espera de una respuesta |
| [server/services/pipeline-tool.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/pipeline-tool.mjs) | <kbd>Nuevo en 0.9.45</kbd> `relay_tool`: las acciones de pipelines, sus permisos y comprobaciones |
| [shared/relay-events.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/relay-events.mjs) | Suscripciones a eventos: tipos de evento, límites, el texto de un mensaje de evento |
| [server/services/relay-event-service.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/relay-event-service.mjs) | Suscripciones a eventos: su almacenamiento y la entrega de eventos |
| [shared/preview-tool-core.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/preview-tool-core.mjs) | `preview`: descripción, parámetros, comprobación de la entrada, la llamada |
| [server/services/preview-registry-service.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/preview-registry-service.mjs) | `preview`: las vistas previas en sí y sus límites |
| [shared/ask-user-bridge.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/ask-user-bridge.mjs) | Tarjetas de pregunta: de la pregunta del agente a la tarjeta y vuelta |
| [server/claude-worker/claude-sdk-adapter.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/claude-worker/claude-sdk-adapter.mjs) | Claude, Claude API y DeepSeek: el servidor MCP `relay` y el puente de `AskUserQuestion` |
| [server/cursor-worker/cursor-turn-runner.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/cursor-worker/cursor-turn-runner.mjs) | Cursor: `relay_tool`, `preview` y `ask_user` como herramientas personalizadas |
| [server/copilot-worker/copilot-sdk-session-process.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/copilot-worker/copilot-sdk-session-process.mjs) | GitHub Copilot y OpenAI: `relay_tool` y `ask_user` como herramientas de sesión |
| [server/mcp/oar-mcp-server.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/mcp/oar-mcp-server.mjs) | El servidor MCP `oar` para Grok |
| [server/relay-tools.md](https://github.com/oar-sh/oar/blob/v0.9.48/server/relay-tools.md) | Las instrucciones permanentes que recibe el worker de Copilot sobre estas herramientas |

</details>

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/reference/agent-tools/">oar.sh/es/docs/reference/agent-tools/</a>. Los cambios hechos aquí se sobrescriben.</sub>
