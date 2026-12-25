<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Pipelines) · [Deutsch](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Una pipeline es un trabajo en pasos fijos que el relay ejecuta por ti: un
agente redacta, un script renderiza, un segundo agente revisa, tú apruebas,
una llamada HTTP publica. La construyes una vez en el navegador, como grafo o
como texto, y el relay la ejecuta a mano, según una programación, desde un
webhook o ante un evento del relay, y guarda cada ejecución, cada paso y cada
intento. Los agentes leen, cambian y ejecutan pipelines con
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#pipelines), con tu
permiso.

Esta página es la guía para ti como usuario. La referencia completa, con cada
tipo de segmento, cada propiedad, cada límite y dos ejemplos desarrollados, es
la [guía de pipelines del repositorio](https://github.com/oar-sh/oar/blob/v0.9.48/docs/pipelines.md).

<a id="concepts"></a>

## Qué es una pipeline

- **Pipeline**: un archivo con nombre, guardado con cada revisión. Su
  *clave* es su nombre corto, como `nightly-report`. Una pipeline es un
  **borrador** o está **activa**: un borrador aún puede tener problemas y
  nunca se ejecuta; una pipeline activa no tiene ninguno y se ejecuta cuando
  algo la inicia.
- **Segmento**: una parte del trabajo, con un tipo: `agent`, `check`,
  `script`, `image`, `audio` <kbd>Nuevo en 0.9.46</kbd>, `owner_gate`, `branch`, `http`, `fanout`, `join`,
  `pipeline` (ejecuta otra pipeline), `wait_control` (espera a un
  interruptor), `resources` (lee lo que el relay tiene libre) o `pick` (elige
  una de sus entradas).
- **Puerto**: un valor con nombre y tipo que un segmento recibe o entrega:
  texto, un número, JSON, un archivo, una imagen, una lista y más. Una
  *conexión* une una entrada con una entrada de la pipeline o con la salida de
  otro segmento.
- **Ruta**: un salto por una decisión: la condición de un branch, la opción
  que eliges en una puerta de aprobación, o adónde va un paso que falló. Una
  ruta de vuelta a un segmento anterior lo ejecuta otra vez con comentarios.
- **Ejecución**: una pasada por la pipeline, numerada por pipeline. Una
  ejecución conserva la revisión con la que empezó; un cambio en el archivo no
  toca las ejecuciones que ya están en marcha.
- **Paso**: el trabajo de un segmento en una ejecución. Cada nueva prueba es
  un *intento*; los anteriores quedan registrados.
- **Ejecutor**: quién hace un paso de agente o de revisión: una sesión nueva
  por paso, una sesión para toda la ejecución, una sesión que la pipeline
  conserva, o una de tus sesiones existentes.

**Recursos, elección y la queue de la GPU.** Un paso `resources` lee lo que
este relay tiene libre ahora (memoria, CPU, la carga del último minuto, el
disco libre en una ruta, el hueco de la GPU y su queue) y puede comprobar
mínimos, con `enough` y `why` como salidas. Un `pick` elige uno de varios
candidatos por una condición `where`, `order_by` y `prefer`; todas sus
entradas son opcionales, así que es donde las ramas vuelven a juntarse, y
sale bien igualmente, con `none`, cuando no queda nada. Los pasos que
necesitan la GPU esperan en una sola queue por relay: un segmento de script con
`needs: [gpu]` espera al único hueco de GPU del relay, por orden entre
pipelines y ejecuciones, también tras un reinicio, y muestra *waiting for GPU
(2nd in line)* mientras espera.

<a id="view"></a>

## La vista Pipelines

**🔀 Pipelines** en la cabecera, o en el menú **︙**, abre la lista de las
pipelines de este relay: cada una con su estado (*draft*, *active* o *active
· paused*), revisión, problemas, cuándo cambió, su última ejecución (*last run
succeeded …*), cuántas ejecuciones esperan, y *queue full (N)* cuando la
queue está llena. Una pipeline con interruptores los muestra bajo su fila.
**+ New pipeline** (Nueva pipeline) pide una clave y un título y crea un
borrador vacío. Una dirección con `?pipeline=<key>` abre una pipeline, y
`?pipeline=<key>&run=<run id>` una de sus ejecuciones.

<a id="editor"></a>

## El editor

Una pipeline abierta tiene seis pestañas:

- **Canvas** (Lienzo): los segmentos como grafo. La **paleta** de encima
  tiene una entrada por tipo de segmento, cada una con un icono y una
  descripción emergente que dice lo que hace: toca una para añadir un
  segmento, o arrástrala al lienzo. Traza una conexión desde un puerto de
  salida a un puerto de entrada; una conexión que la pipeline no puede aceptar
  se rechaza con el motivo (*Not wired: …*). Selecciona un segmento para
  editarlo en el **panel de propiedades** junto al lienzo, que muestra un
  texto de ayuda breve bajo cada etiqueta. **Delete** o **Backspace** quita la
  conexión o el segmento seleccionado.
- **Text** (Texto): el archivo en sí, comprobado mientras escribes, con cada
  error y cada problema marcado en su línea. Mientras el texto tenga errores,
  el lienzo es de solo lectura hasta que vuelva a poder leerse.
- **Scripts** <kbd>Nuevo en 0.9.46</kbd>: los scripts propios de la pipeline; ver
  [La pestaña Scripts](#scripts-tab).
- **History** (Historial): cada revisión con su diff y quién la hizo, y
  **Revert to revision N** (Volver a la revisión N).
- **Triggers** (Disparadores): las programaciones, los webhooks con sus
  secretos, y los disparadores que se ignoraron.
- **Runs** (Ejecuciones): las ejecuciones de la pipeline; ver
  [Seguir las ejecuciones](#runs).

<kbd>Nuevo en 0.9.47</kbd> Las líneas del lienzo esquivan las tarjetas: una curva suave
donde cabe y, si no, en ángulo recto alrededor de ellas, y en línea recta
hasta la tarjeta en el último tramo. **Arrange** (Ordenar), junto a los
botones de zoom, vuelve a colocar todos los segmentos en columnas, desde las
entradas a la izquierda; **Save** lo conserva. Una pipeline sin posiciones,
nueva o importada como texto, se ordena al abrirse; las posiciones que
colocaste se quedan hasta que pulses **Arrange**. En disposiciones muy
grandes o muy llenas, algunas líneas todavía pueden cruzar una tarjeta;
**Arrange** lo arregla.

<kbd>Nuevo en 0.9.48</kbd> Cada pulsación de **Arrange** da otra disposición compacta.
**Arrange+**, a su lado, ocupa más espacio y coloca los segmentos de modo que
las líneas puedan ir como curvas simples sin ninguna tarjeta en su camino. No
siempre puede despejar todas las líneas (segmentos conectados en círculo,
muchas líneas hacia un segmento, cientos de segmentos), pero nunca adopta una
colocación en la que más líneas tengan una tarjeta en su camino que ahora.
Pulsa cualquiera de los dos unas cuantas veces para encontrar la disposición
más fácil de leer.

El recuadro **Executor** (Ejecutor) del panel de propiedades fija quién hace
los pasos de agente y de revisión, para toda la pipeline o para un segmento:
su tipo (*temporary*, *spawned* o *permanent*), el relay, y proveedor, modelo,
reasoning effort y modo de las mismas listas que **New Chat** (Nuevo chat).
Elegir un proveedor vacía un modelo o un effort que no ofrece; un valor del
archivo que las listas no tienen se queda, marcado como no disponible.
Indica un modelo: un paso cuyo ejecutor no indica ninguno falla sin crear una
sesión. La carpeta de trabajo (`cwd`) también va aquí; con marcadores dentro,
debe estar dentro de la [carpeta de pipelines](#folder).

**Save** (Guardar) guarda tu cambio como una revisión nueva. **Make active**
y **Make draft** (Activar / Pasar a borrador) cambian el estado; solo una
pipeline sin problemas puede estar activa. Si alguien guardó entretanto, el
editor ofrece **Load theirs (drop mine)** (Cargar la suya, descartar la mía) o
**Keep mine** (Conservar la mía). La sección **Controls** (Interruptores) del
panel de propiedades añade, renombra y quita [interruptores](#controls), y su
campo **Use** (Uso) guarda una línea para los agentes: cuándo ejecutar la
pipeline y con qué entradas.

**En el teléfono en vertical** (una pantalla de hasta 600 píxeles de ancho) el
editor es de solo lectura: puedes ver el lienzo, el texto y el historial, y
**Run…** (Ejecutar…) y los interruptores siguen funcionando. **+ New pipeline**
está oculto, y la lista dice *To create or edit a pipeline, turn your phone
sideways or use a wider screen.* Un teléfono en horizontal puede crear y
editar. La pestaña Runs muestra la lista, luego la
ejecución con sus pasos, luego el detalle del paso, sin lienzo, y los botones
de una ejecución en espera ocupan todo el ancho.

<a id="file"></a>

## El archivo en breve

Una pipeline es un archivo Markdown: una cabecera entre dos líneas `---` en
un subconjunto pequeño y estricto de YAML, que nombra los segmentos, sus
conexiones y ajustes, y después una sección `##` por segmento con su prompt.

```markdown
---
pipeline: nightly-report
title: Nightly report from the build log
version: 1
use: Run after the nightly build; give the log as inputs.log.
executor:
  kind: temporary
  provider: claude
  model: claude-sonnet-5-5
inputs:
  - name: log
    type: text
segments:
  draft:
    type: agent
    inputs: { log: inputs.log }
    outputs:
      - name: report
        type: text
    timeout_minutes: 30
  review:
    type: check
    inputs: { report: draft.report }
    executor_must_differ_from: draft
    timeout_minutes: 20
    failure: { then: draft }
  approve:
    type: owner_gate
    inputs: { report: draft.report }
    options: [Send, Drop]
    on: { Send: post }
  post:
    type: http
    method: POST
    url: https://reports.example.com/api/nightly
    headers:
      authorization: "Bearer {{ secret.REPORT_TOKEN }}"
    body: { text: "{{ draft.report }}" }
---
Writes the nightly report and has a second agent check it.

## draft
Summarise the build log below for the team: what failed, what is new, in
at most ten lines.

## review
Check that the report matches the log and leaves nothing that failed out.

## approve
Send the nightly report?
```

- `{{ inputs.<port> }}`, `{{ <segment>.<port> }}`, `{{ run.id }}` y
  `{{ run.marker }}` (como `nightly-report#12`) se rellenan cuando empieza un
  paso. `{{ secret.NAME }}` solo funciona en `url`, `headers` y `body` de un
  segmento http; los secretos se fijan en **⚙️ Settings → Security →
  Secrets** (Ajustes → Seguridad → Secretos), y el valor de un secreto se
  sustituye por `[secret NAME]` dondequiera que fuera a aparecer.
  <kbd>Nuevo en 0.9.47</kbd> Cada secreto puede llevar allí una descripción tuya, como
  para qué bot o plataforma es; no forma parte del valor.
- Un paso de agente o de revisión informa de su resultado con `relay_tool`
  `step_result`; el relay lo comprueba contra los puertos de salida. Un turn
  que termina sin resultado deja el paso en marcha, así que da a los segmentos
  de agente y de revisión un `timeout_minutes`.
- Una revisión responde `{ "ok": true or false, "findings": [...] }`. Un no
  ok hace fallar el intento, y `failure: { then: draft }` devuelve el trabajo
  a `draft` con los hallazgos como comentarios.
- <kbd>Nuevo en 0.9.47</kbd> `failure: { skip: true }` deja que una ejecución siga más
  allá de un paso que falló: una vez agotados sus reintentos, el paso termina
  como *skipped after failure* en lugar de retener la ejecución. Conserva su
  error, y sus salidas se omiten, así que los pasos que las necesitan también
  se omiten, y una entrada marcada `required: false` se ejecuta sin el valor.
  No se puede combinar con `then`. Algunos fallos siguen reteniendo la
  ejecución, como una cancelación, un hijo detenido, una pérdida por reinicio
  o un límite. La cabecera de la ejecución, `read_run` y `run_pipeline` con
  `wait_seconds` cuentan esos pasos (`skippedAfterFailure`).
- Una puerta de aprobación pone una tarjeta en tu bandeja de entrada; la
  opción que eliges decide por dónde sigue la ejecución. En el ejemplo,
  **Drop** no tiene ruta, así que `post` se omite y la ejecución termina sin
  enviar nada.
- Un archivo que no se puede leer se rechaza y no se guarda. Un archivo con
  *problemas*, como una conexión a un puerto que no existe, se puede guardar
  como borrador, pero no activar. Cada problema indica su línea.

<a id="running"></a>

## Ejecutar una pipeline

**Run…** en el editor abre un formulario con un campo por cada entrada de la
pipeline, el valor por defecto como marcador de posición, y **Start run**
(Iniciar ejecución). La línea de debajo dice si la ejecución empezó, espera en
la queue o se omitió, y por qué. Tu propio **Run…** siempre inicia una
pipeline activa.

Otras formas de iniciar una ejecución son entradas bajo `triggers:` en el
archivo:

- **programación**: a una hora con zona horaria, y otra vez cada 5 a 10.080
  minutos. Una hora que se perdió mientras el relay estaba apagado se dispara
  una vez cuando vuelve.
- **webhook**: en la pestaña **Triggers**, escribe un nombre de hook y pulsa
  **Make hook** (Crear hook). El secreto se muestra una vez; guárdalo y pulsa
  **Done, I kept it** (Hecho, lo he guardado). Otro programa inicia entonces
  una ejecución con un `POST` a la dirección que muestra la pestaña, con el
  secreto en la cabecera `X-OAR-Hook-Secret`. **New secret** (Nuevo secreto)
  lo sustituye, **Delete…** (Eliminar…) acaba con el hook.
- **evento**: un evento del relay, como el `turn_end` de una sesión o un
  tramo de un proyecto que pasó a `verified`. <kbd>Nuevo en 0.9.48</kbd> También
  `session_idle_stopped`, cuando el relay [detiene el worker de una sesión
  inactiva](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#idle-stop) (su detalle nombra
  la sesión, su proveedor, modelo, carpeta, proyecto y tramo, y los minutos de
  inactividad), y `bot_message_received`, un mensaje o una pulsación de botón
  desde un [chat de Telegram](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) vinculado,
  filtrado con `bot` y `session`. Los eventos no pueden formar un
  bucle: una pipeline no se inicia por sus propios cambios, y una cadena de
  pipelines iniciadas por eventos se detiene tras 3.

Los ajustes de `run:` dicen cómo se ponen en cola las ejecuciones: `parallel`
(por defecto 1) ejecuciones a la vez, `queue_cap` (por defecto 10)
ejecuciones pueden esperar, y `max_steps` (1–16, por defecto 4) pasos de una
ejecución trabajan a la vez. Un disparador que no puede iniciar una ejecución
la registra igualmente como **omitida**, con el motivo: un borrador, en pausa,
entradas que no encajan, o una queue llena.

**Inicio automático.** Con `run.autostart: false`, las ejecuciones de
programaciones, webhooks, eventos y agentes esperan en la queue, *waiting for
a manual start*; la lista de ejecuciones las marca con *waits for Start*. Tu
propio **Run…** siempre inicia.

<a id="grant"></a>

### El permiso de ejecución

Un agente puede leer pipelines y ejecuciones sin preguntar. Para ejecutar o
controlar una pipeline existente necesita un permiso para esa pipeline, y una
tarjeta en su turn te pregunta, con el nivel más estrecho que necesita la
llamada:

- Un **permiso de ejecución** cubre `run_pipeline` y `control_run`. Su
  tarjeta dice *Allow this agent ("…") to run and control the pipeline "…"
  on …?* Deja la pipeline como está: cuando la pipeline tiene segmentos de
  script, la tarjeta dice que ejecuta sus comandos tal cual y que no deja al
  agente cambiarlos.
- Un **permiso de edición**, en la tarjeta *… to edit, run and control …*,
  deja además al agente cambiar, eliminar y revertir la pipeline, comandos de
  script incluidos.
  <kbd>Nuevo en 0.9.46</kbd> También cubre los scripts propios de la pipeline: el agente
  puede crearlos, cambiarlos, renombrarlos, revertirlos y eliminarlos sin
  volver a preguntar, y la tarjeta lo dice.

Las respuestas son **Allow once** (Permitir una vez), **Allow for this
session** (Permitir en esta sesión) y **No**; un permiso termina con la
sesión del agente. Crear una pipeline nueva necesita el derecho de agente
**Create pipelines** (Crear pipelines) en **⚙️ Settings → Relays → Agent
rights** (Ajustes → Relays → Derechos de los agentes), con **Ask** (Preguntar)
o **Always allow** (Permitir siempre); la sesión que creó una pipeline puede
editarla, ejecutarla y controlarla hasta que termine esa sesión. Un agente que guarda
una pipeline que llama a otras pipelines necesita además un permiso de
ejecución para cada una. Vincular una pipeline a un
[proyecto](#project), es decir, añadir o cambiar `project:`, necesita además
el derecho de agente de planificar tramos, **Plan milestones and slices**
(Planificar hitos y tramos).

<a id="agents-may-run"></a>

### Los agentes pueden ejecutar y controlar <kbd>Nuevo en 0.9.46</kbd>

**Agents may run and control** (Los agentes pueden ejecutar y controlar) es
un interruptor en la página de una pipeline, bajo su título, desactivado por
defecto. Con él activado, los agentes ejecutan la pipeline y controlan sus
ejecuciones sin tarjeta y sin permiso: todos los agentes de este relay, y los
de los relays emparejados cuyo emparejamiento tiene el permiso *prompt* o
*full*.

<a href="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-agents-may-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47" alt="Una pipeline activa, Benchmark report, abierta en el editor de pipelines de OAR: bajo su título el interruptor Agents may run and control está activado, con la línea que explica qué hace y la nota It has script segments (collect, render): agents run its commands as they are; debajo, el lienzo con sus tres segmentos, collect, render y review, y el cuadro Pipeline inputs"></picture></a>

- Cambiar, eliminar y revertir siguen necesitando un permiso de edición;
  leer sigue siendo libre.
- Cuando la pipeline tiene segmentos de script, la página lo dice: los
  agentes ejecutan entonces sus comandos tal cual.
- Solo tú fijas el interruptor, en el navegador; ningún agente puede, ni
  ningún campo del archivo de la pipeline.
- Cuando un agente cambia, elimina o revierte la pipeline, o una pipeline a
  la que esta llama en este relay, el interruptor se desactiva, y la página
  dice qué sesión lo hizo y cuándo. Tus propios cambios lo dejan activado.
- El interruptor no da derechos nuevos sobre las pipelines a las que llama:
  una llamada en un relay emparejado la sigue comprobando ese relay en cada
  ejecución.
- `list_pipelines` y `read_pipeline` lo muestran como `agentsMayRun`.

<a id="runs"></a>

## Seguir las ejecuciones

La pestaña **Runs** lista las ejecuciones de la pipeline, la más reciente
primero, con **Load older runs** (Cargar ejecuciones anteriores) al final.
Cada fila muestra *Run n*, su estado (*queued*, *running*, *held*, *ok*,
*failed*, *cancelled* o *skipped*), cómo empezó, cuándo, cuánto duró, su
revisión, y por qué espera, aguarda o falló.

Abre una ejecución para verla dibujada en el lienzo como la revisión que
ejecuta: cada segmento muestra el estado y el intento de su paso. Los pasos
en marcha tienen un borde de color, los que salieron bien verde, los fallidos
rojo; los que aguardan un borde discontinuo; los omitidos y cancelados se ven
atenuados; un paso en espera tiene un borde de aviso, y una puerta de
aprobación que te espera brilla. La cabecera de la ejecución dice qué revisión
ejecuta, cuándo empezó y terminó, por qué aguarda, su error y sus entradas.
**← Runs** (← Ejecuciones) vuelve a la lista.

Elige un segmento, o un paso en la lista junto al lienzo, para ver su
detalle: el intento, el elemento del fan-out, el relay emparejado en el que
corrió, la ruta que tomó, a qué espera, su error, los comentarios para el
siguiente intento, y sus entradas y salidas. **Refused N×** (Rechazado N×)
lista los resultados que envió su agente y que no encajaban con las salidas.
**Open session** (Abrir la sesión) abre la sesión del paso; **Log**
(Registro) muestra las últimas 80 líneas del registro de un script y sigue a
un paso en marcha. Una sesión que trabaja en un paso muestra un chip en su
cabecera (*Started by pipeline K for run n, step s*) que abre la pipeline.

**La píldora de la pipeline.** Mientras una sesión tiene un paso de una
ejecución que no ha terminado, una píldora nombra la pipeline para la que
trabaja: en su fila de la lista de conversaciones, con *+N* cuando trabaja
para más, y la primera entre los chips de su cabecera. Un toque en la píldora
abre esa ejecución.

**El árbol de llamadas.** Una ejecución que llama a otras pipelines, o que
fue llamada, muestra su **Call tree** (Árbol de llamadas), cada ejecución un
enlace con su estado; la fila y la cabecera de una ejecución hija nombran la
ejecución que la llamó, y el detalle de un paso pipeline tiene **Open child
run** (Abrir la ejecución hija).

<a id="holds"></a>

### Esperas y cómo responderlas

Una ejecución *queda en espera* cuando te necesita: una puerta de aprobación
espera tu elección, un paso falló tras sus reintentos y devoluciones, un
branch saltó atrás 20 veces, o un [paso de imagen](#images) superaría un
límite. Entonces va una tarjeta a la sesión del paso, o a la conversación que
inició la ejecución. Una ejecución sin ninguna de las dos, una que iniciaste
con **Run…** o una que inició una programación, un webhook o un evento, pone
su tarjeta en la bandeja de entrada como *Not in a session*. Una espera que
aguarda sin tarjeta recibe su tarjeta cuando arranca el relay, una vez.

- La tarjeta de una puerta de aprobación pregunta *Pipeline \<key\>, run
  \<n\>: \<segment\> — …* con las entradas de la puerta y sus opciones; su
  detalle lista cada entrada de imagen con un enlace a su archivo. Escribir
  otro texto lo añade a la nota de la puerta y vuelve a preguntar.
- La tarjeta de un paso fallido ofrece **Retry \<segment\>** (Reintentar
  \<segment\>), **Send back to \<segment\>** (Devolver a \<segment\>) para los
  segmentos anteriores, y **Stop run** (Detener la ejecución).
- Un elemento de un fan-out que se ha quedado sin reintentos pone la ejecución
  en espera como un paso fallido: su tarjeta ofrece **Retry this item**
  (Reintentar este elemento), **Drop this item and go on** (Descartar este
  elemento y seguir) y **Stop run**.
- Tras 20 saltos atrás por reglas de branch: **Continue (20 more)**
  (Continuar, 20 más) o **Stop run**.

La misma pregunta aparece en la cabecera de la ejecución abierta en la
pestaña Runs, *Held: … Answer here or on its card in the Inbox.*, con los
mismos botones y un campo para una respuesta escrita. Responde en cualquiera
de los dos sitios: el otro se cierra, y una segunda respuesta se rechaza con
*This was answered already*. Una tarjeta descartada no termina la ejecución;
sigue en espera hasta que respondas en la vista de la ejecución. Solo tú
respondes a las esperas; los agentes y los relays emparejados actúan sobre las
ejecuciones con `control_run`.

Aparte de responder, la pestaña Runs solo muestra ejecuciones. Pausar,
reanudar, cancelar, detener, reintentar un paso, devolver trabajo, o
reintentar y descartar un elemento de un fan-out lo hace un agente con
`control_run`.
Cuando un agente reintenta o descarta un elemento con `control_run`, es su
propio control, no la respuesta a la espera.

<a id="controls"></a>

## Interruptores

Una pipeline puede declarar interruptores bajo `controls:` en su cabecera,
cada uno encendido o apagado, como una *ventana de mantenimiento*. Sus valores
viven en el relay, no en el archivo, así que cambiar uno no crea una revisión
nueva.

- Todo interruptor empieza apagado, también uno renombrado, hasta que alguien
  lo enciende; un `default:` en el archivo no lo enciende.
- La lista Pipelines los muestra bajo la fila de la pipeline, y la pipeline
  abierta bajo su título. Un toque cambia uno; si el relay lo rechaza, vuelve
  atrás y una nota breve dice por qué. Cada cambio queda en el historial de la
  pipeline.
- Un segmento lee un interruptor como la entrada `controls.<key>` cuando
  empieza su paso. Un segmento `wait_control` deja la ejecución en espera
  hasta que el interruptor tiene el valor que espera; cambiarlo deja seguir la
  ejecución al instante.
- Un agente cambia interruptores con `control_run` y `controls`, con su
  permiso de ejecución.

<a id="paired"></a>

## Pasos en un relay emparejado

Un ejecutor con `relay:` ejecuta su sesión en un
[relay emparejado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29), y un segmento de
script con `relay:` ejecuta allí su programa. Ambos necesitan aquí el permiso
*Full* del emparejamiento. Un script allí necesita *Full* en ambos sentidos:
el permiso de ese relay para este también debe ser *Full*, y su propietario
marca **run pipeline scripts for it** (ejecutar scripts de pipelines para él)
en la fila de este relay en **⚙️ Settings → Relays** (Ajustes → Relays).
Antes de que empiece aquí un paso de agente o de
revisión, sus entradas de archivo del otro relay se copian aquí, como mucho
2 GiB cada una y comprobadas contra su hash.

<a id="remote-call"></a>

### Llamar allí a una pipeline

Un segmento `pipeline` con `relay:` ejecuta una pipeline de ese relay
emparejado y toma sus salidas:

```yaml
resize:
  type: pipeline
  pipeline: resize-photos
  relay: relay-b
  inputs: { folder: inputs.folder }
  offline: skip
  timeout_minutes: 60
```

- Sigue el camino de los scripts allí: permiso *Full* en ambos sentidos y
  **run pipeline scripts for it** marcado en la fila de este relay en
  **⚙️ Settings → Relays** allí, comprobados en cada llamada.
- La ejecución hija es una ejecución de ese relay: su inicio automático, su
  queue, sus esperas y sus tarjetas se quedan allí, y el paso de aquí aguarda
  con el motivo (*waiting for start on relay "…"*, *held on relay "…": …*).
  Sus salidas vuelven cuando sale bien.
- El tiempo límite del paso, una cancelación y el final de la ejecución
  cancelan allí la ejecución hija; una cancelación que ese relay no puede
  aceptar ahora se envía en cuanto vuelve a responder, también tras un
  reinicio de este relay, durante hasta 24 horas.
- Los niveles de llamada cuentan a través de los relays: tres niveles en
  total, y ninguna pipeline que ya esté entre las ejecuciones que llaman.

<a id="offline"></a>

### Cuando el otro relay está desconectado

`offline: fail`, el valor por defecto, hace fallar un paso cuyo relay no
responde al empezar (se aplican sus reintentos). `offline: skip` termina el
paso como **omitido**, sin reintento, sin espera y sin tarjeta; los pasos que
necesitan sus salidas también se omiten. Una salida de la ejecución leída
directamente de un paso así queda fuera de las salidas de la ejecución,
aunque sea obligatoria, en vez de hacer fallar la ejecución; una salida
obligatoria de la ejecución leída de un paso que se omitió porque necesitaba
ese paso sigue haciendo fallar la ejecución, así que declara esa salida con
`required: false`.
Mientras corre un script, el paso
solo se omite cuando el emparejamiento figura como desconectado o sus
comprobaciones han fallado durante 90 segundos. Un rechazo de ese relay, como
un permiso por debajo de *Full*, sigue haciendo fallar el paso.

Una regla de branch también puede preguntar antes:
`if: "relay relay-b online"` (o `offline`) se cumple mientras ese relay
responde.

<a id="images"></a>

## Pasos de imagen

Un segmento `image` envía su prompt a una sesión de imagen (un ejecutor con
el proveedor `openai` y un modelo gpt-image o dall-e) y entrega como salidas
las imágenes que hizo el turn. `preset`, `size`, `quality` y `count` son las
opciones de imagen del turn, como en un chat de imagen. Las entradas de imagen
(PNG, JPEG o WebP) van con el prompt para que el modelo las edite o parta de
ellas, como mucho 4 por paso.

Límites, en este orden:

1. El límite diario de imágenes del relay, de los ajustes de imagen: un paso
   que lo superaría falla con el texto del límite, sin tarjeta.
2. Los límites propios de la pipeline bajo `limits:`: `images_per_run` e
   `image_spend_per_day_usd`. Un paso que superaría uno deja la ejecución en
   espera con una tarjeta: **Allow N more images for this run** (Permitir N
   imágenes más en esta ejecución), **Raise the pipeline limit to M images**
   (Subir el límite de la pipeline a M imágenes; una revisión nueva para las
   ejecuciones siguientes) o **Stop run**; el límite de gasto ofrece lo mismo
   en dólares. **Allow** y **Raise** solo cuentan cuando respondes en la
   página propia de este relay; **Stop run** cuenta desde cualquier sitio.

Un paso de imagen se ejecuta solo en este relay; uno en un relay emparejado
falla.

<a id="audio"></a>

## Pasos de audio <kbd>Nuevo en 0.9.46</kbd>

Un segmento `audio` pronuncia su prompt con la Realtime API de OpenAI, con la
clave de OpenAI del relay, y entrega el clip como archivo.

```yaml
narrate:
  type: audio
  outputs: [{ name: clip, type: audio }, { name: transcript, type: text }]
  voice: marin
  instructions: Warm and calm, a little slower than usual.
```

- El prompt es el texto, como mucho 4096 caracteres; un texto más largo se
  divide con un fanout. Una voz por paso: un diálogo es un fanout de pasos de
  audio y un paso de script que une los clips.
- `model` es por defecto `gpt-realtime-2.1-mini`, el modelo que OpenAI indica
  en lugar de los modelos de su endpoint de voz, que se apagan el
  2027-01-06. `voice` (por defecto `marin`), `instructions` (tono, emoción,
  ritmo) y `speed` (de 0,25 a 1,5, por defecto 1; 1,1 es un poco más rápido).
- `format` es `wav` (por defecto) o `pcm` (audio en bruto sin cabecera). Para
  MP3 u otros formatos, convierte en un paso de script.
- Una salida `text` llamada `transcript` recibe lo que el modelo dice que
  pronunció. OpenAI advierte de que la voz puede no coincidir palabra por
  palabra con el texto.
- Cada clip se apunta según el consumo que informa OpenAI, contra el límite
  propio del relay, **Daily audio cap (USD)** (Límite diario de audio, USD),
  en **⚙️ Settings → Providers → OpenAI** (Ajustes → Proveedores → OpenAI):
  USD 2 por defecto, con **Allow past the cap for today** (Permitir hoy por
  encima del límite). Un paso que supera el límite falla con
  `OPENAI_AUDIO_DAILY_CAP_REACHED` y se aplica su política de fallo. El
  `limits: audio_per_run` de la pipeline deja la ejecución en espera con la
  misma tarjeta que `images_per_run`. Los contadores de una ejecución suman
  su audio: `audio: { clips, seconds, usd }`.
- Sin música: la Realtime API solo genera voz. Los modelos de audio locales
  se ejecutan como pasos de script.

<kbd>Nuevo en 0.9.46</kbd> Los archivos se reconocen por sus bytes como MP3, AAC, OGG,
FLAC, WAV, WebM/Matroska y texto plano, así que los puertos de audio con un
límite `mime` ya no fallan con `file_unmeasured`. La duración de los archivos
WAV, FLAC, MP3, OGG y WebM se lee de sus cabeceras, y `maxSeconds` se
comprueba con ella en lugar de con la duración declarada.

<a id="scripts"></a>

## Los scripts propios de una pipeline <kbd>Nuevo en 0.9.46</kbd>

Una pipeline puede guardar ella misma sus scripts, en lugar de depender de
archivos en el disco del relay. Un segmento de script nombra entonces uno con
`script` en lugar de `command`:

```yaml
render:
  type: script
  script: render_sheet.py
  args: [--ref, "{{ inputs.ref }}", --out, sheet.png]
  needs: [gpu]
  outputs:
    - name: sheet
      type: image
```

- Un script es un nombre y su código, con revisiones propias, aparte del
  texto de la pipeline: guardar un script no crea una revisión nueva de la
  pipeline; solo un cambio de nombre la crea, porque también renombra el
  script en los segmentos. Una pipeline tiene como mucho 50 scripts, cada uno
  de como mucho 256 KB de texto.
- Un nombre tiene como mucho 64 caracteres: letras, dígitos, `_` y `-`, con
  puntos entre ellos, como `render_sheet.py` o `tools.sh`; empieza por una
  letra o un dígito. También se rechazan `..`, los nombres de dispositivo de
  Windows (`con`, `prn`, `aux`, `nul`, `com0`–`com9`, `lpt0`–`lpt9`, también
  con una terminación, como `con.txt`, en mayúsculas o minúsculas) y los
  nombres que empiezan por `psc_`, con lo que empieza el id de un script. Su
  terminación elige el programa y los colores en el editor. `script` es
  siempre un nombre, nunca un marcador; `script` y `command` se excluyen
  entre sí.
- **Qué código se ejecuta.** Una ejecución toma, al empezar, la revisión más
  reciente de cada script que nombran sus segmentos, y sus pasos ejecutan ese
  código, también en un reintento, una devolución o tras un reinicio del
  relay. Un cambio en un script cuenta a partir de la ejecución siguiente.
  Las ejecuciones a las que una ejecución llama en este relay toman sus
  scripts como estaban cuando empezó la primera ejecución del árbol de
  llamadas.
- **Valores.** `args` son los argumentos del script y admiten marcadores. El
  código en sí nunca se rellena: un `{{ ... }}` en un script se queda tal
  como está escrito. Un script lee sus valores como argumentos, del archivo
  `OAR_STEP_INPUTS` o del entorno, y escribe su resultado en
  `OAR_STEP_OUTPUTS`, como cualquier paso de script.
- **Programa.** `program` dice qué ejecuta el script, sin shell: `auto` (por
  defecto: `.py` Python, `.sh` y `.bash` Bash, `.js`, `.mjs` y `.cjs` el
  propio Node.js del relay, `.ps1` PowerShell, `.cmd` y `.bat` cmd),
  `python`, `bash`, `node`, `powershell`, `cmd` (solo en Windows), o una lista
  para tu propia línea de comandos, como `[/home/dev/venv/bin/python, -u]`.
  <kbd>Nuevo en 0.9.47</kbd> En Windows también se encuentra un Python instalado desde la
  Microsoft Store. En Windows, `auto` nunca elige Bash: elígelo tú. En otros sistemas, un
  script cuya terminación `auto` no conoce pero cuyo código empieza con una
  línea `#!` se ejecuta como su propio programa. Un programa que no está
  hace fallar el paso con `script_program`; lo que no puede ejecutarse en
  absoluto en el relay es un problema al guardar.
- **cmd** vuelve a leer su línea de comandos, así que en un script que
  ejecuta cmd ningún argumento puede contener `&`, `|`, `<`, `>`, `^`, `%`,
  `!`, `"` ni un salto de línea: ese argumento se rechaza
  (`script_args_cmd`), no se entrecomilla a ciegas. Pasa esos valores en
  `OAR_STEP_INPUTS`.
- **Archivos.** En cada intento, los scripts de la ejecución se escriben uno
  junto a otro en una carpeta `<step id>.scripts` dentro de la carpeta de la
  ejecución, para que un script pueda llamar a otro o importarlo. La carpeta
  de trabajo sigue siendo el `cwd` de la pipeline.
- **Relay.** Los scripts de una pipeline solo se ejecutan en su propio relay;
  un segmento que nombra uno y se ejecuta en un relay emparejado es un
  problema (`script_ref_relay`). Para hacer ese trabajo allí, dale a ese relay
  una pipeline con el script y [llámala](#remote-call).
- `script-programs`, como `check` y `schema`, no puede ser la clave de una
  pipeline (`PIPELINE_KEY_RESERVED`).

<a id="scripts-tab"></a>

### La pestaña Scripts

- La lista muestra cada script con sus líneas y los segmentos que lo usan
  (*used by render, pack* o *not used*). **+ New script** (Script nuevo) pide
  un nombre.
- Elige un script para editar su código, coloreado según su terminación.
  **Tab** sangra y **Shift+Tab** quita la sangría; pulsa **Escape** y después
  **Tab** para salir del campo.
- **Save script** (Guardar script) guarda el código como la siguiente
  revisión del script, con una nota opcional; el **Save** propio de la
  pipeline va aparte. Si otra persona cambió el script entretanto, la pestaña
  ofrece **Load theirs (drop mine)** o **Keep mine**.
- **History** lista las revisiones del script con sus diffs; volver a una
  convierte su código en una revisión nueva.
- **Rename…** (Renombrar…) cambia el nombre del script y de los segmentos que
  lo nombran. **Delete…** se rechaza mientras un segmento use el script.
- Los scripts eliminados conservan su historial y aparecen bajo
  **Deleted (n)** (Eliminados, n); **Restore** (Restaurar) recupera uno con
  su nombre mientras ningún otro script lo tenga.

En las propiedades de un segmento de script, elige **Script of this
pipeline** (Script de esta pipeline) o **Program on this relay** (Programa en
este relay). Para un script, **Script** elige uno, con **New script** y
**Edit script** (Editar script) al lado, y **Program** (Programa) ofrece
**Automatic** (Automático), que muestra lo que encuentra este relay, como
*Automatic (python3)*, y después **Python**, **Bash**, **Node.js**,
**PowerShell**, **Windows batch** (lotes de Windows) u **Own** (Propio), tu
propia línea de comandos, un argumento por línea.

<a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46" alt="El editor de pipelines de OAR en la pestaña Scripts: + New script sobre la lista con collect_numbers.mjs, 9 líneas, used by collect, y render_sheet.py, 17 líneas, used by render; render_sheet.py está abierto en el editor de código coloreado con History, Rename y Delete encima y Save script debajo"></picture></a>

Los agentes leen y escriben los scripts de una pipeline mediante
`relay_tool`; ver [Para los agentes](#agents).

<a id="project"></a>

## Reflejar las ejecuciones en un proyecto

Una pipeline puede reflejar sus ejecuciones en un
[proyecto](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29) de este relay. Con `project:` en
su cabecera, cada ejecución recibe un hito y un tramo por segmento, que las
sesiones de los pasos reservan e implementan, y que se verifican con una
revisión superada o por el propietario que respondió a una puerta de
aprobación.

```yaml
project:
  key: website
  milestone: per_run     # or the key of an open milestone
```

- `milestone: per_run` crea un hito por ejecución, con la clave
  `<pipeline>-<run number>`; con la clave de un hito, los tramos van a ese
  hito abierto.
- La ejecución es la fuente: editar un tramo no dirige la ejecución. Si el
  proyecto o el hito no se encuentran, o el hito no está abierto, la ejecución
  sigue sin el reflejo.
- Vincular una pipeline a un proyecto, es decir, añadir o cambiar `project:`,
  necesita el derecho de agente de planificar tramos; consulta
  [El permiso de ejecución](#grant).

<a id="folder"></a>

## La carpeta de pipelines

Sin ella, el trabajo de las pipelines ocurre dentro de la raíz del workspace
del relay. Para mantenerlo en una carpeta propia, pon en **⚙️ Settings →
Security → Pipeline folder** (Ajustes → Seguridad → Carpeta de pipelines) la
ruta absoluta de una carpeta existente, como `/home/dev/pipelines` o
`C:\oar-pipelines`, y pulsa **Save**. Vacía el campo para volver a la raíz
del workspace.

- Con ella fijada, el `cwd` de un paso de script, el `cwd` de un ejecutor
  con marcadores y la carpeta del archivo espejo de una pipeline (`mirror:`,
  el archivo en el que también se escribe cada revisión guardada) deben estar
  dentro de ella. Un `cwd` relativo se lee desde ella. Los enlaces que salen
  de ella se rechazan.
- En cuanto se fija la carpeta, un paso de script cuyo `cwd` estaba dentro de
  la raíz del workspace pero fuera de la carpeta nueva falla con
  `cwd_refused`, y un paso de agente o de revisión cuyo `cwd` de ejecutor
  tiene marcadores y queda fuera de ella falla con `executor_cwd_refused`:
  mueve el trabajo a la carpeta o dale un `cwd` allí. Un `cwd` de ejecutor
  sin marcadores no se comprueba contra la carpeta.
- Una ruta relativa, un archivo o una carpeta que no existe se rechazan al
  guardar; en Windows la ruta necesita una letra de unidad o un recurso
  compartido de red. Si la carpeta desaparece más tarde, los pasos de script
  fallan con `cwd_refused` y los pasos de agente o de revisión con marcadores
  en el `cwd` de su ejecutor con `executor_cwd_refused`; el relay nunca
  vuelve a la raíz del workspace.
- Un cambio se aplica a los pasos que empiezan después, sin reinicio.
- `COPILOT_PIPELINE_ROOT` en el entorno del relay gana sobre el ajuste (ver
  [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#relay)), y
  Settings la muestra entonces como solo lectura.
- Solo tú la fijas. Los agentes y los relays emparejados no pueden ni leerla
  ni cambiarla. Un script que este relay ejecuta para un relay emparejado usa
  la carpeta de este relay.
- Las sesiones no se ven afectadas: los chats nuevos, el explorador de
  archivos y las vistas previas siguen con la raíz del workspace.

<a id="agents"></a>

## Para los agentes

Los agentes trabajan con pipelines mediante `relay_tool`, en este relay o en
uno emparejado; los detalles están en
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#pipelines).

- `list_pipelines`: las pipelines, cada una con su línea `use`.
- `read_pipeline`: el texto, los problemas, las revisiones y los
  interruptores de una pipeline, y las pipelines a las que llama y que la
  llaman.
- `update_pipeline`: crear, cambiar, activar, eliminar o revertir una.
- <kbd>Nuevo en 0.9.46</kbd> Con `script`, `read_pipeline` lee uno de los scripts propios
  de la pipeline y sus revisiones, y `update_pipeline` crea, cambia,
  renombra, revierte o elimina uno, con el permiso de edición de la pipeline.
  Un agente no puede restaurar un script eliminado ni vaciar su código; en un
  relay emparejado esto necesita allí 0.9.46 o posterior.
- `run_pipeline`: iniciar una ejecución; con `wait_seconds` responde después
  con el final de la ejecución y sus salidas, o con *held* y sus tarjetas o
  *paused* en cuanto la ejecución queda en espera o se pausa, o con *queued*
  o *running* cuando se acaba la espera.
- `read_run`: una ejecución, sus pasos y salidas, y su árbol de llamadas; o
  las ejecuciones de una pipeline.
- `control_run`: pausar, reanudar, cancelar, detener, reintentar o devolver
  una ejecución, y fijar los interruptores de una pipeline.
- `step_result`: entregar el resultado del propio paso del agente.

`subscribe` con `pipeline_changed` y `pipeline_step_changed` despierta a un
agente cuando cambia una ejecución de esa pipeline o uno de sus pasos.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/pipelines/">oar.sh/es/docs/pipelines/</a>. Los cambios hechos aquí se sobrescriben.</sub>
