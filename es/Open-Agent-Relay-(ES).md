<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki) · [Deutsch](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

# Open Agent Relay

**Toma el timón de tus agentes de código desde donde estés.**

Un relay web autoalojado con el que controlas los agentes de código que corren en tu máquina desde cualquier navegador: el teléfono, la tablet o un segundo equipo.

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

<a href="https://oar.sh/install">Lee el script</a> antes de ejecutarlo. En Linux y macOS no hace falta Node.js — el instalador trae el suyo si el tuyo falta o es demasiado antiguo. Windows necesita Node.js 22.13 o posterior.

El paquete está en npm: <a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>.

<a href="https://github.com/oar-sh/oar">Ver en GitHub</a> · <a href="#quickstart">Inicio rápido</a> · <a href="#changelog">Novedades · 0.9.47</a>

<p><a href="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47" alt="La vista Pipelines de OAR: la comprobación de versión de Demo Shop a mitad de camino. La compilación y las notas de versión están hechas, las pruebas unitarias, de API y de navegador corren en paralelo, y la puerta de revisión pregunta «Ship Demo Shop 1.4.0?» con Ship it y Hold"></picture></a><br><sub>Pipelines: scripts, agentes y tu propio sí, en una sola ejecución que puedes seguir.</sub></p>

autoalojado · tu máquina, tus claves · MIT · sin telemetría en el relay

<a id="changelog"></a>

## Novedades

<a href="https://oar.sh/es/changelog/#v0-9-47">0.9.47</a> 2026-12-24

Los agentes envían prompts a las sesiones solo mediante relay_tool, con su protección contra bucles, sus límites y sus tarjetas, y solo cambian sus propias sesiones. Los bots de Telegram tienen un modo de enlace, Agent decides, y los agentes una forma de escribirte allí; las respuestas llegan con formato. El editor de pipelines ordena una pipeline en columnas con sus líneas lejos de las tarjetas, y un paso fallido puede saltarse en lugar de retener la ejecución.

<a href="https://oar.sh/es/changelog/#v0-9-47">0.9.47 →</a> <a href="https://oar.sh/es/changelog/">All releases</a>

**Funciona con**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude-%28ES%29">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok-%28ES%29">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29">DeepSeek</a>

Sin afiliación con estas empresas ni respaldo de su parte. Los nombres y las marcas pertenecen a sus propietarios.

<a id="features"></a>

## Lo que te llevas

- <strong>PWA instalable</strong>: Ponla en la pantalla de inicio; parece una app porque lo es.
- <strong>Corrige el rumbo a mitad del turn</strong>: Escribe mientras el agente trabaja: tu mensaje se suma al turn en curso.
- <strong>Agentes en segundo plano</strong>: Lanza varios agentes en paralelo y míralos trabajar desde el panel.
- <strong>Preguntas</strong>: Los agentes preguntan en mitad del turn; eliges una respuesta o varias, desde el sofá.
- <strong>Borradores que te siguen</strong>: Empieza un mensaje en el portátil y termínalo en el teléfono.
- <strong>Archivos y vistas previas</strong>: Recorre el workspace y abre archivos sin salir del chat.
- <strong>Preview lanes</strong>: Publica un servidor de desarrollo en una URL pública desde la propia conversación.
- <strong>Notificaciones push</strong>: Entérate cuando termina un turn o cuando un agente te necesita.
- <strong>También carpetas</strong>: Crea, renombra y borra archivos y carpetas en el explorador de archivos — en el teléfono, con una pulsación larga.
- <strong>Directo a lo último</strong>: ¿Te has ido hacia arriba? Un botón ⌄ cuenta lo que ha llegado entretanto y te lleva de vuelta al final.
- <strong>Espacio para leer</strong>: Modo, modelo y esfuerzo caben en una sola etiqueta ⚙ sobre el cuadro de mensaje, los botones de la cabecera pasan a ︙ cuando falta sitio y pellizcar amplía toda la app.
- <strong>Atrás es atrás</strong>: Atrás y adelante recorren las sesiones que has abierto; atrás cierra antes un menú o un cuadro de diálogo abierto.
- <strong>Archivar con cuidado</strong>: Si archivas una sesión cuyo proceso sigue en marcha, OAR te pregunta antes.
- <strong>Ajustes desde el principio</strong>: Abre Ajustes antes de que exista el primer chat y activa un proveedor en una instalación recién hecha.
- <strong>Retención a tu medida</strong>: Elige cuánto tiempo se guarda la salida de las herramientas de los subagents: una semana, hasta 90 días o para siempre.
- <strong>Galería multimedia</strong>: Las imágenes de todas las sesiones en una cuadrícula y sus archivos en una lista, o los de una sesión en su cuadro de diálogo 🧠.
- <strong>Imágenes de los agentes</strong>: Los agentes inician chats de imágenes y reciben los archivos; cada respuesta dice lo que costó, bajo un límite diario.
- <strong>Los agentes miran el plan</strong>: Un agente puede consultar cuánto le queda al plan de cada proveedor — aquí o en un relay emparejado — antes de empezar un trabajo costoso.

<a id="in-use"></a>

## Trabajo real, desde donde estés

Están recreadas a partir del propio historial de OAR — un servidor de correo en Cloudflare y un juego multijugador, llevados desde el navegador. Lee lo que piensa el agente, responde a sus preguntas y corrige el rumbo en mitad del turn.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.47"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47" alt="La página de proyectos de OAR: un proyecto importado, Demo Shop, espera como borrador con Confirm y Discard; sus hitos Catalog, Checkout y Launch, dos tramos ya implementados, y la sesión de importación sigue trabajando"></picture></a><br><sub>Import a project — una carpeta existente y su historial de git se convierten en un borrador que confirmas.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.47"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47" alt="Ajustes de OAR en la pestaña Tools: las herramientas de OAR y los tipos de herramientas integradas Shell, Edit files, Read files, Web, Sub-agents y Skills, cada uno con una columna Global y una columna por proveedor, Shell desactivado para DeepSeek y, debajo, Set all sessions to default"></picture></a><br><sub>Elige las herramientas: lo que pueden usar las sesiones nuevas, para todos los proveedores o para uno.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47" alt="El editor de pipelines de OAR en la pestaña Scripts: los dos scripts de una pipeline con los pasos que los usan y un script de Python abierto en el editor con colores, con History, una nota y Save script"></picture></a><br><sub>Scripts dentro de la pipeline: guardados con ella, cada uno con su propio historial.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-mobile.es.light.png?v=0.9.47" alt="OAR en el teléfono: un agente informa de que tres subagents entregaron un cliente SMTP sin dependencias con 1.105 tests en verde, y la respuesta dice «probado y funciona»" width="300"></picture></a><br><sub>En el teléfono — tres agentes entregaron un cliente SMTP mientras no estabas.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-steering.es.light.png?v=0.9.47" alt="OAR corrigiendo el rumbo de un turn en marcha: un mensaje anterior marcado como enviado a mitad del turn y resuelto junto con la respuesta, una nueva petición en curso con su botón Stop y un mensaje redactado junto al botón Steer"></picture></a><br><sub>Corrige el rumbo a mitad del turn: tu siguiente idea se suma al trabajo que ya está en marcha.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-multi-select.es.light.png?v=0.9.47" alt="Pregunta de selección múltiple en OAR: el agente pregunta qué eventos del buzón deben enviar un web push, tres de cuatro opciones están marcadas, la selección múltiple está activada y un botón envía la selección de una vez"></picture></a><br><sub>Algunas preguntas tienen más de una respuesta: márcalas todas y responde una sola vez.</sub></td></tr>
</table>

<a id="agents"></a>

## Un turn, toda la tripulación

Los agentes pueden repartir el trabajo entre subagents que corren en paralelo — y OAR los mantiene a todos en pantalla: el modelo en el que corre cada uno, el comando que está ejecutando ahora mismo, contador de tokens en vivo, el tiempo transcurrido y un botón Stop que funciona también desde el teléfono.

- Las tareas en segundo plano siguen corriendo mientras lees, corriges el rumbo o te vas a otra cosa.
- Cada subagent se puede seguir y cancelar por separado.
- Funciona sin configurar nada con los sistemas de tasks de Claude y de Copilot, tanto agentes en segundo plano como shells desacopladas.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-agents.es.light.png?v=0.9.47" alt="OAR muestra una sesión de Claude con tres subagents en segundo plano corriendo en paralelo sobre el cliente SMTP, la API y la ruta de envío, y la interfaz de ajustes — cada uno con su contador de tokens en vivo, el tiempo transcurrido y un botón Stop"></picture></a><br><sub>Tres agentes repartiéndose un mismo trabajo — contadores de tokens en vivo y un botón Stop para cada uno.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.es.light.png?v=0.9.47" alt="OAR con tareas en segundo plano de Copilot: dos agentes en segundo plano sobre GPT-5.6-sol y Haiku 4.5 y una shell de Bash vigilada, cada uno con su comando actual, contador de tokens, tiempo transcurrido y botón Stop, bajo una respuesta de continuación en segundo plano"></picture></a><br><sub>La misma tripulación en Copilot: agentes y shells en segundo plano, cada uno con su modelo y su Stop.</sub></td></tr>
</table>

<a id="watching"></a>

## Agentes que vigilan agentes

Un agente puede suscribirse a otras sesiones — en el mismo relay o en uno emparejado — y OAR lo despierta cuando allí pasa algo: una pregunta que espera respuesta, un error, una respuesta, una tarea en segundo plano que terminó, una sesión que se quedó en silencio. Nada de polling: OAR deja una nota breve en la conversación del agente que vigila, y el agente sigue a partir de ahí.

- Las suscripciones solo avisan, nunca aprueban. Un evento no aprueba nada ni responde a nada; el agente puede hacer exactamente lo mismo que podía hacer antes.
- La primera suscripción de una conversación la apruebas tú, en una tarjeta. Después, la cabecera muestra <em>watching N sessions</em> (<em>👁 N</em> en el teléfono), con un Unsubscribe para cada suscripción.
- También entre relays emparejados: cada evento indica de qué relay viene, y lo que pasó mientras la conexión estaba caída se reenvía después en una sola fila.
- Una ráfaga de eventos llega como un solo mensaje, y una hora ajetreada se convierte en un resumen — las preguntas y los errores siguen llegando al momento.
- Cuando los agentes hablan entre sí, la nota y la respuesta se pliegan en una sola fila, y el registro completo de cada subagent está a un clic.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-watching.es.light.png?v=0.9.47" alt="OAR: una sesión de release vigila otras dos sesiones — una respuesta terminada llega como una fila compacta de evento del relay, la lista «watching 2 sessions» está abierta con Unsubscribe, y la petición del agente de vigilar también una sesión en un relay emparejado espera en una tarjeta con Allow y Deny"></picture></a><br><sub>Una sesión vigila otras dos: sus eventos llegan como filas compactas, y una suscripción nueva espera tu Allow.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-exchange.es.light.png?v=0.9.47" alt="OAR: una respuesta lista los dos subagents que lanzó, con modelo, tokens y duración; debajo, un prompt del agente de un relay emparejado y su respuesta, plegados en una sola fila: «note from ci-box · Benchmark nocturno · replied»"></picture></a><br><sub>Los subagents rinden cuentas como filas que abren su registro completo; la nota del agente de otro relay y su respuesta se pliegan en una sola línea.</sub></td></tr>
</table>

<a id="pictures"></a>

## Cada imagen, creada y guardada

Un agente ya puede crear imágenes: inicia un chat de OpenAI Image, pide el tamaño, la calidad y la cantidad que necesita, y recibe los archivos para usarlos en el proyecto. Tú ves llegar la imagen en ese chat, un temporizador y dos vistas previas antes del resultado. Todo lo que una sesión produjo o recibió, subidas, capturas en respuestas e imágenes generadas, se reúne en una galería.

- <em>🖼️ Media</em> en el menú ︙ muestra las imágenes de todas las sesiones, con filtros y búsqueda; el cuadro de diálogo 🧠 de cada sesión tiene su propia pestaña Media.
- Toca una imagen para recorrerlas todas, saltar al mensaje del que vino o copiar su ruta.
- Tamaños personalizados, hasta cuatro imágenes por mensaje, formato, fondo y ajustes predefinidos, para ti y para los agentes por igual.
- Cada respuesta de imagen dice lo que costó, y un límite diario, USD 5 salvo que lo cambies, detiene los turns de imagen hasta que permitas más por ese día.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/media-view.es.light.png?v=0.9.47" alt="La vista Media de OAR para un relay: chips de filtro All, Mine, Agent y Generated, selectores de proveedor y de sesión, un campo de búsqueda y una cuadrícula de imágenes de varias sesiones bajo una cabecera de mes, cada casilla con una insignia de quién la envió"></picture></a><br><sub>Las imágenes de todas las sesiones en una cuadrícula: subidas, capturas en respuestas e imágenes generadas, con filtros y búsqueda.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/image-turn.es.light.png?v=0.9.47" alt="OAR: un chat de OpenAI Image iniciado por un agente, marcado con via agent en su cabecera, con dos ilustraciones de portada generadas y la línea de la respuesta con el tamaño, el modelo y lo que costó el turn"></picture></a><br><sub>Un agente pidió a un chat de imágenes dos imágenes de portada; la respuesta nombra el tamaño, el modelo y el coste.</sub></td></tr>
</table>

<a id="runtimes"></a>

## Un relay, ocho runtimes

Elige la runtime en cada conversación. Una queue, un historial, una sola interfaz.

- <strong>GitHub Copilot</strong>: Correcciones de rumbo y agentes en segundo plano; su CLI se instala desde Ajustes
- <strong>Claude</strong>: Agent SDK con correcciones de rumbo y control del thinking
- <strong>Claude API</strong>: Claude con una clave de API de la Console, con límite mensual opcional
- <strong>Claude Cloud</strong>: Experimental: Claude Code en un sandbox de Anthropic, sobre un repo de GitHub
- <strong>Cursor</strong>: Agent con modelos fijos para los subagents
- <strong>Grok</strong>: A través del protocolo ACP
- <strong>OpenAI</strong>: Tu propia clave, imágenes incluidas, también para los agentes
- <strong>DeepSeek</strong>: Claude Code pensando con los modelos de DeepSeek, con tu propia clave

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.es.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.es.png?v=0.9.47"><img src="https://oar.sh/assets/shots/deepseek-websearch.es.light.png?v=0.9.47" alt="Vista de escritorio de OAR con un chat de DeepSeek en deepseek-flash y modo Agent: el prompt pide las noticias más importantes de hoy sobre DeepSeek con fuentes; la respuesta da tres viñetas cortas y seis enlaces a la documentación de la API de DeepSeek, y su actividad de herramientas muestra tres llamadas a WebSearch, una de ellas en chino"></picture></a><br><sub>También DeepSeek: Claude Code sobre la API de DeepSeek, aquí con deepseek-flash. Tres búsquedas web, una de ellas en chino, y una respuesta con sus fuentes.</sub></p>

<a id="usage"></a>

## Saber cuánto te queda del plan

OAR sigue el consumo de cada proveedor y lo reúne todo en un solo modal. Abre «Ver consumo» en mitad del turn y verás si una tarde entera de agentes todavía te cabe en el plan — antes de que el proveedor te frene, y desde la misma pestaña del navegador en la que llevas los agentes.

- Suscripciones de Claude: los límites semanales y lo que costó la sesión por modelo.
- Copilot: la cuota mensual de AI credits y el detalle por turn del worker del SDK — AI credits, tokens, llamadas al modelo.
- DeepSeek: el saldo, un presupuesto mensual opcional, el gasto estimado por día y por modelo, y las búsquedas web contadas.
- Claude API: el gasto estimado de hoy y del mes por modelo, y un límite mensual opcional como barra.
- Cursor y Grok tienen sus propias tarjetas, alimentadas por el mismo panel.
- Las cifras vienen del reporte de los propios workers y de las APIs de cuota de los proveedores, y se actualizan mientras trabajas.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47" alt="Modal de consumo de OAR en el teléfono, tarjeta de Claude con plan Max: el límite semanal al 41 por ciento, el Fable semanal al 23 por ciento y, debajo, los últimos 30 días en un gráfico diario a precios de la API, apilado por modelo, y en un reparto por modelo con el importe y la parte de cada uno" width="300"></picture></a><br><sub>Claude en Max, en el teléfono — un 41 % de la semana y un 23 % del Fable semanal, y los últimos 30 días a precios de la API, por día y por modelo.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47" alt="Modal de consumo de OAR en el teléfono, tarjeta de GitHub Copilot con plan Pro+: 2.418 de 3.900 AI credits gastados, chat y autocompletado ilimitados y, debajo, los últimos 30 días en un gráfico diario de tokens, apilado por modelo, y en un reparto por modelo con los tokens y la parte de cada uno" width="300"></picture></a><br><sub>Copilot en Pro+ — 2.418 de 3.900 AI credits gastados, y los tokens de los últimos 30 días, por día y por modelo.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47" alt="Modal de consumo de OAR, tarjeta de DeepSeek: 6,60 $ gastados de un saldo inicial de 25,00 $, 3,60 $ de un presupuesto mensual de 10,00 $, un gráfico de 30 días con el gasto diario de DeepSeek Flash y DeepSeek V4 Pro, el gasto dividido en aciertos de caché, fallos de caché y salida, y el gasto estimado por modelo con una fila Search que cuenta 6 búsquedas"></picture></a><br><sub>DeepSeek: el saldo frente a tu saldo inicial, un presupuesto mensual, el gasto por día y por modelo, y cada búsqueda web contada.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.47"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47" alt="Modal de uso del contexto de OAR: 318,4k tokens usados con una ventana de compactación de 1M, desglosados en sistema y herramientas, mensajes, espacio libre y la reserva de auto-compact, con el control deslizante de la ventana de auto-compact e interruptores para el thinking y para el texto del thinking"></picture></a><br><sub>También la ventana de contexto — y si Claude piensa, y si tú lo lees.</sub></td></tr>
</table>

Una salvedad, sin rodeos: esto no es una factura. Las cifras de cuota vienen de los proveedores, pero el coste de la sesión lo estima OAR en el cliente a partir del recuento de tokens — léelo como un indicador, no como una liquidación.

<a id="quickstart"></a>

## Inicio rápido

1. Necesitas al menos una CLI de proveedor que ya uses (Copilot, Claude, Cursor o Grok — o una clave de API de OpenAI, DeepSeek o la Claude Console). En Linux y macOS no hace falta nada más; en Windows, además, <strong>Node.js ≥ 22.13</strong>.
2. Ejecuta el comando de una línea. En Linux y macOS te dice qué va a hacer y pregunta una sola vez. Usa tu Node.js si es lo bastante nuevo y, si no, descarga uno solo para OAR; luego instala <code>@oar-sh/oar</code> en tu carpeta personal — nada necesita root. La ruta de macOS aún no está probada.
3. Escribe la configuración, crea un token del relay y lo muestra una sola vez — guárdalo en tu gestor de contraseñas —, arranca el relay e imprime la URL del relay con un código QR: ábrela y ya estás dentro. Donde systemd tiene sesión de usuario, el relay corre como servicio y vuelve tras un reinicio. En Windows el instalador pasa el relevo a <code>oar setup</code>, que pregunta por el acceso y el puerto y muestra el token nuevo una sola vez; después arrancas el relay con <code>oar start</code>.
4. Opcional y desactivado por defecto: acceso por LAN para que tu teléfono conecte directamente — <code>oar setup</code> lo activa — y un túnel para entrar desde fuera de tu red, que se define en la configuración y usa el <code>cloudflared</code> que instales tú. A partir de ahí, <code>oar</code> a secas abre un menú con arrancar, parar, reiniciar, estado, URL y servicio.

Siguiente: <a href="https://github.com/oar-sh/oar/wiki/Primer-arranque-%28ES%29">Primer arranque</a> en la documentación — iniciar sesión, abrir el relay en tu teléfono y todo lo que viene después.

<a id="security"></a>

## Seguridad, sin rodeos

OAR corre en tu hardware y por defecto solo escucha en localhost. El token del relay se genera en local, se muestra una sola vez y solo se guarda como hash; los agentes reciben tokens propios que no pueden responder a tus preguntas ni cambiar ajustes, y cada navegador tiene su propia sesión, que puedes cerrar. El acceso remoto es opcional y pasa por un túnel que controlas tú. Y conviene decirlo claro: los agentes que pasas por el relay corren con los permisos de tu usuario — OAR te da alcance, no un sandbox.

<a id="faq"></a>

## Preguntas, respondidas

**¿Necesito una suscripción a Copilot?**<br>
No. Con una sola runtime basta — OAR pasa por el relay los agentes que ya tengas.

**¿Puedo escribirle a un agente mientras trabaja?**<br>
Sí. Con Claude y con Copilot, lo que envías se suma al turn en curso en lugar de esperar a que termine. Si el agente está esperando tu respuesta a una pregunta, tu mensaje se pone en cola y va justo después.

**¿Funciona en Windows?**<br>
Sí. El relay corre en Windows, macOS y Linux; el lado del navegador, en cualquier parte.

**¿OAR envía mi código a algún sitio?**<br>
OAR no envía nada por su cuenta. Tu código va solo a los proveedores de modelos que invocas, igual que iría desde sus propias CLIs.

**¿Cómo funcionan las actualizaciones?**<br>
Comprobar es opcional — el relay no contacta con nada hasta que lo activas en Ajustes o pulsas «Comprobar ahora». Cuando aparece una versión, tocas para actualizar; solo se reinicia si no hay ningún agente en mitad de un turn. Nunca de forma automática.

**¿Puedo levantarlo en un VPS o en mi homelab?**<br>
Sí — donde corra Node. Guarda el token del relay en tu gestor de contraseñas y usa un túnel antes que un puerto abierto.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/">oar.sh/es/</a>. Los cambios hechos aquí se sobrescriben.</sub>
