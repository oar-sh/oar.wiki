<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Check-Usage) · [Deutsch](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Check Usage** (Ver consumo) responde a una pregunta: cuánto le queda al plan de cada proveedor
y cuándo se recarga. Tiene una pestaña por proveedor, con medidores para
los límites, sus horas de reinicio y detalles plegados debajo. Úsalo antes de
empezar un trabajo largo, o para ver por qué se rechazó un turn. No es lo mismo que el
botón **🧠**, que muestra cuánto ocupa la ventana de contexto de una conversación. Consulta
[Ventana de contexto](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29).

<a id="open"></a>

## Abrirlo

Haz clic en **📊** en la [cabecera de la conversación](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons); su tooltip dice *Check usage* (Ver consumo).
<kbd>Nuevo en 0.9.21</kbd> Cuando la cabecera no tiene sitio para él, elige en su lugar **📊 Check Usage** en
el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu).
Está ahí con o sin una conversación abierta. No está en una [vista
compartida de solo lectura](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#viewer). El cuadro de diálogo se titula **Plan usage** (Consumo del plan). Su subtítulo cuenta los
proveedores que informan de medidores y el próximo reinicio, por ejemplo `3 providers
reporting · next reset in 2 h 10 min`.

Las pestañas, en este orden:

| Pestaña | Se muestra |
|---|---|
| **Copilot** | <kbd>Nuevo en 0.9.30</kbd> Mientras Copilot está activado |
| **Claude** | Siempre |
| **Claude Cloud** | Solo mientras Claude Cloud está activado |
| **Claude API** | <kbd>Nuevo en 0.9.18</kbd> Mientras haya una clave de Claude API guardada, también con Claude API desactivado |
| **Cursor** | Siempre |
| **Grok** | Solo mientras Grok está activado |
| **DeepSeek** | <kbd>Nuevo en 0.9.17</kbd> Solo mientras DeepSeek está activado |
| **OpenAI images** (Imágenes de OpenAI) | <kbd>Nuevo en 0.9.25</kbd> Mientras haya una clave de OpenAI guardada, o cuando los turns de imagen hayan costado algo este mes |

El cuadro de diálogo se abre en la pestaña de la conversación en la que estás. Un chat de Claude Cloud
se abre en **Claude Cloud**, un chat de Claude API en **Claude API**, <kbd>Nuevo en 0.9.25</kbd> un chat de
imágenes en **OpenAI images**. Se abre en la primera pestaña, **Copilot**, cuando
no hay ninguna conversación abierta, o cuando el proveedor de la conversación no tiene pestaña: un
chat de OpenAI con tu propia clave, o un chat de Claude Cloud mientras
Claude Cloud está desactivado. Consulta [OpenAI](#openai).

<a id="card"></a>

## Leer una tarjeta

Cada tarjeta tiene un título, insignias, medidores y secciones plegadas con detalles. Un
medidor es una barra con un porcentaje, una línea como `120 of 1500 used · 1380 left`,
y una cuenta atrás hasta el reinicio (`resets in 3 d 4 h`, o una fecha cuando faltan más de 14
días). Un crédito que se acaba para siempre dice `expires` en lugar de `resets`.
La barra es verde por debajo del 50 %, cambia de color al 50 % y al 75 %, y
se vuelve roja al 90 %. Un medidor
que es una estimación lleva un pequeño indicador *estimated* (estimado). Un límite cercano
lleva la palabra de aviso del propio proveedor. La tarjeta termina con una
línea `Updated <date> <time> UTC` y enlaces a la página de consumo o de
facturación del propio proveedor.

Las insignias dicen qué es la tarjeta:

| Insignia | Significado |
|---|---|
| El nombre del plan | El plan del que informa el proveedor. En Cursor sin barras en vivo dice **Manual allowance** (Asignación manual). |
| **Live** (En vivo) | Leído de la cuenta del proveedor |
| **Cached** (En caché) | Se vuelve a mostrar la lectura de un turn anterior |
| **From last turn** (Del último turn) | Las cifras las escribió el último turn de este proveedor |
| **Estimated** (Estimado) | Calculado por OAR, frente a cifras que tú introdujiste |
| **Partial** (Parcial), **Unavailable** (No disponible), **Not configured** (No configurado), **Error** | Solo una parte de la tarjeta, o nada, se pudo rellenar; la línea bajo el título dice por qué |

La hora de **Updated** (Actualizado) es la hora de la lectura de la que salen los medidores, con dos
excepciones: en Cursor es el último turn que OAR registró, y en Grok el último
turn que anotó, aunque se muestren barras en vivo. Una tarjeta sin nada de lo que
informar no tiene hora.

<a id="charts"></a>

## Gráficos, en cada pestaña <kbd>Nuevo en 0.9.28</kbd>

Debajo de los medidores, antes de las secciones de Tokens, cada pestaña dibuja
lo que costaron o gastaron los turns de este relay con el proveedor: un
**gráfico diario**, con una columna por día apilada por modelo, y un **reparto
por modelo** sobre los mismos días, que es una sola línea dividida entre todos
los modelos, con cada tramo tan largo como su parte y debajo la cantidad y la
parte de cada modelo, de mayor a menor. Salen de los mismos registros que las
[secciones de Tokens](#tokens), por los días del relay.

<a href="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-charts.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46" alt="Check Usage de OAR en la pestaña Claude: el selector de 7, 30 y 90 días encima de un gráfico diario del uso a precios de API apilado por modelo, con el día más alto, el total y el total de cada modelo, y debajo el reparto por modelo como una sola línea con todos los modelos listados por cantidad y parte"></picture></a>

**Window** (Periodo), encima de los gráficos, muestra los últimos **7 days**,
**30 days** o **90 days** (7, 30 o 90 días); al principio, 30. La elección vale
para todas las pestañas y se recuerda en este navegador, al actualizar, al
volver a abrir el cuadro de diálogo y al recargar la página.

Lo que dibuja una pestaña depende de lo que informa el proveedor:

| Pestaña | Gráficos | Qué muestran |
|---|---|---|
| Claude API, Grok, OpenAI images | **Daily spend** (Gasto diario), **Where the money goes** (Adónde va el dinero) | El dinero: la estimación de Claude Code para la clave, el coste que el agente de Grok informa por turn, la estimación de OAR por llamada de imagen |
| Claude, Claude Cloud | **Daily use at API prices** (Uso diario a precios de API), **Where it would go at API prices** (Adónde iría a precios de API) | La cifra de Claude Code a precios de API, que la suscripción no cobra |
| Copilot, Cursor | **Daily tokens** (Tokens diarios), **Where the tokens go** (Adónde van los tokens) | Tokens, porque estos proveedores no informan de ningún coste por turn: entrada nueva, salida, escrituras en caché y lecturas de caché |
| DeepSeek | sus propios gráficos | Consulta [la tarjeta de consumo de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#usage-card) |

- El título de cada gráfico nombra su periodo, por ejemplo *Daily spend, last
  30 days* (Gasto diario, últimos 30 días). Cada gráfico tiene debajo las
  mismas cifras en **As a table** (Como tabla).
- Los dos gráficos muestran todos los modelos, y un modelo tiene el mismo color
  en ambos y en todos los periodos, según su puesto en los 90 días: ocho colores
  y luego gris. Nada se agrupa en **Other models** (Otros modelos).
- Encima del gráfico diario, una línea da el día más alto y el total del
  periodo, y su leyenda da el total de cada modelo, así que las cifras están a
  la vista sin tooltip. En una pantalla estrecha las columnas son más altas.
- Un día sin turns es una columna vacía. Los tokens sin precio se nombran en la
  nota, nunca se dibujan como 0 $. Una pestaña de costes cuyos turns no
  llevaron ningún coste dibuja tokens y dice por qué.
- Un periodo sin nada que dibujar lo dice, por ejemplo *Nothing to chart in the
  last 7 days.* (No hay nada que representar en los últimos 7 días), para que
  puedas elegir uno más largo. Una pestaña sin nada en 90 días no tiene
  gráficos.
- La pestaña de Copilot tiene un segundo par para tu propia clave de OpenAI,
  titulado *… — own OpenAI key* (… — clave propia de OpenAI).
- El recuento empezó con 0.9.20, así que hasta finales de enero de 2027 los
  90 días están en parte vacíos, y la nota dice desde cuándo cuenta la pestaña.

<a id="tokens"></a>

## Tokens, en cada pestaña <kbd>Nuevo en 0.9.20</kbd>

Cada pestaña muestra además los tokens que gastaron los turns de este relay
con ese proveedor, en dos secciones que están abiertas al abrir el cuadro de
diálogo:

- **Tokens**: **Today** (Hoy), **This month** (Este mes) y **All time** (Desde
  siempre), cada una con la parte de la entrada que sirvió la caché, por
  ejemplo `45% of input from the cache`.
- **Tokens by model, this month** (Tokens por modelo, este mes): una fila por
  modelo, con el total de ese modelo de hoy y de siempre al lado.

Cada cifra se desglosa igual:

```text
in 1.2M · out 340k · cache w 1.1M · cache r 45.3M
```

| Parte | Qué cuenta |
|---|---|
| `in` | entrada nueva: la entrada que no vino de la caché |
| `out` | salida |
| `cache w` | escrituras en caché: entrada escrita en la caché del proveedor |
| `cache r` | lecturas de caché: entrada que sirvió la caché |

Una cifra de la que el proveedor no informa dice `—`, y la nota bajo la
sección explica por qué, por ejemplo «OpenAI does not report cache writes.», o
que algunos turns no la incluyeron. `0` siempre significa que el proveedor
informó de cero. La nota también dice desde cuándo cuenta la pestaña. Los días
y los meses siguen el reloj y la zona horaria del relay. Una pestaña cuyo
proveedor no ha corrido ningún turn desde entonces no tiene secciones de
Tokens.

Un modelo aparece con el nombre que le da la pestaña en otros sitios. Dos ids
de modelo con un mismo nombre, como un id de Claude con fecha y otro sin ella,
son una sola fila con sus tokens sumados; al señalar la fila se ven los ids.

En la pestaña Copilot, los turns con tu propia clave de OpenAI forman un grupo
propio, **Tokens — own OpenAI key** (Tokens, clave de OpenAI propia) y
**Tokens by model, this month — own OpenAI key** (Tokens por modelo, este mes,
clave de OpenAI propia), nunca mezclado con las cifras del plan. En las
pestañas Claude API y DeepSeek, los días de antes de la actualización a 0.9.20
se copian una vez, con las escrituras en caché dentro de `in`, y la nota dice
hasta cuándo.

El recuento empieza cuando los workers de sesión del relay corren 0.9.20. Un
chat que eliminas se lleva sus propios registros de tokens; las sumas diarias
se quedan. No se cuentan una compactación de Copilot que termina entre dos
turns ni, en el primer turn de un chat de Claude reanudado en un proceso nuevo,
lo que gastaron sus subagents. **ℹ️ About OAR** (Acerca de OAR) muestra los
tokens de siempre de cada proveedor
([El menú de la conversación](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#about)).

<a id="refresh"></a>

## Actualizar, y lo recientes que son las cifras

El cuadro de diálogo no espera a todos los proveedores. Muestra al instante la lectura que mostró
la última vez (tu navegador la guarda hasta que cierras la pestaña del navegador) y
solo lee en vivo el proveedor de la pestaña abierta. La tarjeta dice `updating…` junto a
su título hasta que llega la respuesta. Un proveedor del que el relay no tiene ninguna respuesta anterior
también se lee una vez.

- **Refresh** (Actualizar), arriba, lee en vivo la pestaña abierta. No actualiza nada más.
- Al cambiar a otra pestaña se lee ese proveedor en vivo si su lectura tiene más
  de un minuto.
- Las pestañas que no abriste muestran la última respuesta en vivo del relay para ese
  proveedor, así que una tarjeta no está vacía solo porque aún no la hayas mirado.

Cuando falla una lectura en vivo, la tarjeta recurre a lo que tiene, si
hay algo:

- **Claude**: la lectura del último turn de Claude, con `Live account usage
  could not be read, so this is the reading of the last Claude turn.` y el
  motivo. La lectura se rinde a los 3 segundos.
- **Copilot** sin detalle de facturación: `Detailed billing data unavailable`
  y el motivo, conservando los medidores. Si no se puede leer la cuota en sí,
  la tarjeta muestra un **Error** con el motivo, y ninguna cuota anterior.
- **Claude Cloud**, **Cursor**, **Grok**: el gasto que ha contado el propio OAR.
- **DeepSeek**: el último saldo leído, con su hora, y el gasto que ha
  contado el propio OAR.

Una tarjeta sin nada que mostrar dice por qué en la línea bajo su título y recibe una
insignia **Error**, **Unavailable** o **Not configured**.

<a id="by-provider"></a>

## Por proveedor

<a id="copilot"></a>

### GitHub Copilot

<kbd>Nuevo en 0.9.30</kbd> La pestaña está ahí mientras Copilot está
[activado](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch); mientras está desactivado,
el relay no lee nada de tu cuenta de Copilot.

La tarjeta lee la cuota de tu cuenta de Copilot. Usa
`GH_TOKEN` o `GITHUB_TOKEN` del entorno del relay cuando hay uno definido y,
si no, el inicio de sesión de `gh` en la máquina del relay. Sus insignias son el nombre
del plan tal como lo indica GitHub y **Live**. Se lee en vivo cada vez que se
actualiza la pestaña, así que nunca lleva **Cached**.

| Medidor | Qué es |
|---|---|
| **AI credits** (Créditos de IA) o **Premium requests** (Solicitudes premium) | La cuota medida de tu plan. La etiqueta sigue lo que GitHub mide para el plan. |
| **Plan quota** (Cuota del plan) | La asignación propia del plan, en la misma unidad |
| **Chat & completions** (Chat y completados) | Un medidor más pequeño. `Included with your plan` cuando es ilimitado. |

Cada medidor muestra lo usado, la asignación, lo que queda y la fecha de reinicio. GitHub
indica un día natural, y OAR lo cuenta desde la medianoche UTC.

Las secciones plegadas añaden:

- **Billed usage this period** (Consumo facturado en este periodo), **By model** (Por modelo) y **By product** (Por producto): lo que
  costó el periodo, en dólares. Solo aparecen cuando tu token de GitHub puede leer la
  facturación personal; un token simple de `gh` a menudo no puede, y los medidores están
  completos sin ellas.
- **Last SDK worker turn** (Último turn del worker SDK): los créditos de IA que gastó
  ese turn, sus tokens de entrada, salida y contexto, las llamadas al modelo y el excedente, con
  el modelo y hace cuánto se capturó. Son las cifras de un turn, no un
  total acumulado, y desaparecen al cabo de siete días.

La línea bajo cada respuesta de Copilot (`+N` créditos, `month N% left`) corresponde a
ese turn; la tarjeta es el estado actual de la cuenta. Consulta
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#usage).

<a id="claude"></a>

### Claude

La tarjeta de Claude muestra los límites de tu suscripción de Claude como medidores:

| Medidor | Qué es |
|---|---|
| **Current session (5 h)** (Sesión actual, 5 h) | Una ventana de 5 horas, solo cuando Claude informa de una para tu cuenta |
| **Weekly limit** (Límite semanal) | La ventana semanal de todo el plan |
| **Weekly** (Semanal) más un nombre de modelo o de producto, como **Weekly Fable** (Fable semanal), **Weekly Sonnet** (Sonnet semanal), **Weekly Opus** (Opus semanal) o **Weekly (OAuth apps)** (Semanal, apps OAuth) | Las ventanas semanales por modelo y por producto, cuando tu plan las tiene |
| **Extra usage credits** (Créditos de uso adicional) | El gasto en uso adicional frente a su límite mensual, o `Extra usage is disabled for this account` |

Cada medidor muestra qué parte de su ventana se ha usado y cuándo se reinicia, por
ejemplo *57% used · resets in 2 d 6 h* (57 % usado · se reinicia en 2 d 6 h),
con el porcentaje junto a su nombre. Bajo su título, la
tarjeta nombra la cuenta de Claude con la sesión iniciada (consulta [lo que el cuadro de diálogo muestra sobre
ti](#privacy)). Las secciones plegadas muestran **Latest session totals** (Totales de la última sesión) (coste, tiempo de API
y tiempo real, líneas cambiadas), **By model (session)** (Por modelo, sesión) con tokens, y
**What is driving usage** (Qué impulsa el consumo) para las últimas 24 horas y los últimos 7 días. Esta última es
aproximada: se cuenta solo a partir de las transcripciones de la máquina del relay.
<kbd>Nuevo en 0.9.32</kbd> Ese recuento es lento, así que ya no se hace al final de cada
turn: como mucho cada media hora, el relay hace que un worker de Claude lo
ejecute en un proceso de Claude Code propio, y la tarjeta conserva su resultado
hasta una hora.

Hay dos fuentes, y la insignia dice cuál estás viendo:

- **Último turn.** Sin Claude Cloud, las cifras se leen de la sesión en
  curso al final de un turn de Claude. El relay nunca inicia un turn oculto
  para actualizarlas, así que la lectura tiene la antigüedad de tu último turn de Claude, y la
  insignia dice **Cached**. Antes del primer turn, la tarjeta dice que aún no se
  ha capturado ningún consumo. Una sesión que inicia sesión con una clave de API o con un proveedor
  de terceros no tiene límites de plan, y solo muestra el coste de su sesión.
  <kbd>Nuevo en 0.9.32</kbd> Un turn que no pudo leer todos los límites, porque la lectura
  agotó el tiempo o la respuesta omitió una ventana, conserva las barras del turn
  anterior: esa barra se queda, con una nota que dice su antigüedad, hasta que
  su ventana se reinicia. Una barra cuyo reinicio ya pasó no se dibuja. Una
  lectura que dice que el inicio de sesión no tiene límites de plan, o que es
  otro plan, sustituye las barras al instante. Una tarjeta sin barras dice por
  qué.
- **Live** <kbd>Nuevo en 0.9.7</kbd>. Con [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29)
  activado, los límites se leen de la cuenta cuando el cuadro de diálogo lee la pestaña
  Claude o Claude Cloud (se conservan un minuto), sin que intervenga ningún turn. La
  tarjeta recibe una insignia **Live**, la palabra de aviso del proveedor en un límite que se
  está acercando, **This week by product** (Esta semana por producto) (Claude Code, los chats y los demás
  productos como partes de la semana) y los **Prepaid credits** (Créditos prepagados) de la organización
  cuando los hay. Los reinicios de límites solo se muestran en claude.ai;
  la tarjeta enlaza allí.

Un turn que alcanza un límite se pausa y continúa tras el reinicio. Consulta
[Cuando se alcanza un límite de uso](https://github.com/oar-sh/oar/wiki/Cuando-se-alcanza-un-l%C3%ADmite-de-uso-%28ES%29).

<a id="claude-cloud"></a>

### Claude Cloud

La pestaña **Claude Cloud** solo aparece mientras el interruptor **Enable Claude Cloud for New
Chat** (Activar Claude Cloud en Nuevo chat) está activado en [**Settings → Providers → Claude Cloud**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#providers) (Ajustes → Proveedores → Claude Cloud). El interruptor
es también lo que permite al relay leer las cifras de la cuenta con el inicio de sesión de la CLI
de Claude. Consulta [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#usage).

La tarjeta tiene:

- un medidor por cada crédito en dólares que tiene la cuenta: lo usado, lo que queda y cuándo
  caduca;
- **Cloud spend (OAR sessions)** (Gasto en la nube, sesiones de OAR): el coste que Anthropic indica por cada sesión
  en la nube, sumado sobre las conversaciones en la nube que este relay aún tiene. Cuando
  abres el cuadro de diálogo desde un chat en la nube, la sección plegada también muestra el
  coste propio de ese chat;
- **Latest cloud session report** (Último informe de sesión en la nube): su coste y tiempos indicados, y **By model
  (latest cloud session report)** (Por modelo, último informe de sesión en la nube) con tokens.

Son los costes que indica Anthropic, no un extracto de facturación, y las sesiones
iniciadas en otro lugar no cuentan. Un crédito que se ofrece pero aún no se ha
reclamado se menciona con un enlace a claude.ai. Los turns en la nube gastan primero el crédito
en la nube; sin él cuentan contra los límites de Claude de la pestaña Claude. Si
no se puede leer la cuenta, la tarjeta dice `The account usage could not be
read, so a cloud credit is not shown.` y conserva el gasto que conoce.

<a id="claude-api"></a>

### Claude API <kbd>Nuevo en 0.9.18</kbd>

La pestaña **Claude API** está ahí mientras haya una clave guardada en [**Settings → Providers
→ Claude API**](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#api-key) (Ajustes → Proveedores → Claude API), también con Claude API
desactivado, para que el gasto del mes siga a la vista. Su tarjeta trata de dinero: lo que
se estima que han costado hoy y este mes los turns de este relay con la clave,
por modelo, y una barra **Monthly cap** (Límite mensual) cuando hay un límite fijado. <kbd>Nuevo en 0.9.20</kbd> Sus
tokens están en las [secciones de Tokens](#tokens), con las escrituras en caché aparte. Las
cifras son la estimación del propio Claude Code a partir de su tabla de precios; la página de
facturación de Console, enlazada desde la tarjeta con **Console billing** (Facturación de Console), tiene las reales y
el saldo. Un modelo para el que Claude Code no tiene precio muestra `no price known`,
nunca 0 $. La insignia dice **From last turn**.

Todo lo de la tarjeta se explica en
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#usage-card), junto con el [límite
mensual](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#monthly-cap).

<a id="cursor"></a>

### Cursor

Cursor no le dice a OAR qué incluye tu plan, así que la tarjeta tiene dos
fuentes y dice cuál usó. Los ajustes, las bolsas y el token se
describen en [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29#usage). Mientras Cursor está desactivado, la
tarjeta dice `Cursor is not enabled in provider settings.`

- **El gasto según OAR, una estimación.** Tras cada turn, OAR registra el gasto
  facturado del agente en el ciclo de facturación actual, en la bolsa **Cursor Models** (Modelos de Cursor) u **Other
  Models** (Otros modelos) según el modelo que lo ejecutó. Una tercera, **Unclassified** (Sin clasificar), solo aparece
  cuando hay gasto que OAR no puede atribuir. Frente a la asignación mensual
  que introdujiste para una bolsa, el medidor muestra lo usado y lo que queda; sin ella solo muestra
  el gasto. Los medidores miden el coste bruto del modelo; las secciones plegadas listan
  lo que Cursor cobró de verdad, que a menudo es 0,00 $ para el uso incluido en el plan.
  Las insignias dicen **Manual allowance** y **Estimated**, y la tarjeta enlaza
  al panel Spending de Cursor, que es el que manda.
- **Barras del plan en vivo, desde el panel.** Con un token de sesión del panel, la
  tarjeta añade las barras **Plan usage (total)** (Consumo del plan, total), **Auto + Composer** y **API**, leídas
  en vivo de Cursor, una insignia con el nombre del plan, una sección **Plan (live)** (Plan, en vivo)
  con el gasto incluido y bajo demanda, y las fechas reales del ciclo. La insignia
  pasa a ser **Live** y los medidores de las bolsas quedan en segundo plano. Si Cursor
  rechaza el token, o no se encuentra ninguno, la tarjeta lo dice y recurre a las
  estimaciones.

<a id="grok"></a>

### Grok

La pestaña **Grok** solo aparece mientras Grok está activado. Los ajustes están en
[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#usage).

- **Weekly plan usage** (Consumo semanal del plan) es un porcentaje en vivo con la hora de reinicio, leído con
  el inicio de sesión de la CLI de Grok en la máquina del relay, con la parte de cada producto cuando
  la cuenta la indica. Un plan con otro periodo dice **Plan usage** y
  el periodo. Sin inicio de sesión en la CLI, o cuando la cuenta no indica esa cifra,
  la barra falta. <kbd>Nuevo en 0.9.32</kbd> La tarjeta dice entonces por qué: Grok no
  tiene la sesión iniciada en el relay, xAI rechazó la petición para este inicio
  de sesión (lo más probable, sin suscripción o con un inicio de sesión
  caducado), la petición falló o agotó el tiempo, o xAI respondió en un formato
  que OAR no conoce, con cuándo lo intentó por última vez.
- **Estimated monthly spend** (Gasto mensual estimado) aparece cuando introduces una **Monthly allowance
  (USD)** (Asignación mensual, USD) en **Settings → Providers → Grok** (Ajustes → Proveedores → Grok). Compara el recuento propio de OAR de
  los turns de Grok con tu presupuesto, y se marca como estimación. Grok no indica
  ningún saldo en dólares. La insignia dice **Estimated** cuando no se muestra ninguna cifra en vivo.
- **Latest turn** (Último turn) y **By model (last turn)** (Por modelo, último turn) salen del informe del agente sobre
  su último turn: coste (una estimación), modelo, tokens y tiempo de API. **Current
  cycle (local)** (Ciclo actual, local) suma los turns de Grok de este relay desde el reinicio de la facturación.

Sin una cifra en vivo ni un turn todavía, la tarjeta dice que no se ha
capturado ningún consumo de Grok.

<a id="deepseek"></a>

### DeepSeek

<kbd>Nuevo en 0.9.17</kbd> La pestaña **DeepSeek** solo aparece mientras DeepSeek está
activado. Su tarjeta trata de dinero, no de límites. Muestra el saldo de la cuenta, leído
con la clave guardada, y lo que han costado los turns de DeepSeek en este relay, que
OAR estima a partir de los precios publicados de DeepSeek. Los turns hechos con la misma clave
en otro lugar no cuentan. La tarjeta dibuja una barra de saldo, el gasto diario de
los últimos 7, 30 o 90 días según elija el selector [Window](#charts)
<kbd>Nuevo en 0.9.28</kbd>, adónde va el dinero por modelo, y una barra de presupuesto mensual
cuando fijas un presupuesto. Enlaza a la página de consumo de DeepSeek y a su página de
recarga. En los días de una exportación de consumo que importas en la pestaña de ajustes de DeepSeek,
muestra las cifras propias de DeepSeek en lugar de la estimación; consulta [Importar la exportación
de consumo](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#import-usage-export).

Todo lo de la tarjeta se explica en
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#usage-card), junto con el [presupuesto
mensual](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#monthly-budget), el [saldo
inicial](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#starting-balance), y cómo se hace [la
estimación](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#estimate) y qué deja fuera.

<a id="openai"></a>

### OpenAI con tu propia clave

OpenAI con tu propia clave no tiene pestaña propia: OAR no mide su gasto, y
el panel propio del proveedor lo muestra. <kbd>Nuevo en 0.9.20</kbd> Sus tokens están en la
pestaña **Copilot**, bajo **Tokens — own OpenAI key** ([Tokens](#tokens)). Desde
un chat de OpenAI, **Check
Usage** se abre en la primera pestaña, **Copilot**, y puedes cambiar a cualquier otra.
Los turns de OpenAI tampoco tienen línea de consumo bajo la respuesta. Consulta
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29).

<a id="openai-images"></a>

### OpenAI images <kbd>Nuevo en 0.9.25</kbd>

Lo que cuestan a este relay los [turns de imagen](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-costs),
según el precio que les pone OAR, y su [límite diario](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap).
El día es el día local del relay.

- **Today** (Hoy), una barra del gasto de hoy frente al límite, incluidos los
  turns de imagen aún en curso, con una marca en el 80 %. Sin límite, la tarjeta
  dice `No daily cap is set for OpenAI images on this relay.`
- **This month** (Este mes) y **Daily cap** (Límite diario; *No cap* para 0).
- **In progress** (En curso), **Estimated** (Estimado) y **Unknown price**
  (Precio desconocido), cuando los hay: los intentos que están en curso, los
  intentos anotados con una estimación porque OpenAI no informó consumo, y los
  intentos de un modelo para el que OAR no tiene precio.
- **Past the cap today** (Hoy por encima del límite): *Not allowed*, o *Allowed
  since 14:05* después de que permitieras los turns de imagen por encima del
  límite por hoy.
- **This chat** (Este chat), abierta desde un chat de imágenes: lo que han
  costado sus imágenes.
- A partir del 80 %, un mensaje como `Today's OpenAI image spend: USD 4.10 of
  5.00.`, y una vez alcanzado el límite, lo que eso significa.

Una insignia **Cap reached** (Límite alcanzado) o **Allowed today** (Permitido
hoy) aparece junto al título de la tarjeta. La tarjeta sigue cada turn de imagen
cuando termina, sin actualizar. Su enlace **OpenAI usage** (Uso de OpenAI) abre
la página de consumo de OpenAI, que tiene cada solicitud de la clave.

<a id="summary"></a>

### Resumen

| Proveedor | De dónde salen las cifras | Necesita configuración adicional |
|---|---|---|
| GitHub Copilot | Cuota en vivo de la cuenta; el último turn SDK como detalle | Un inicio de sesión de GitHub (`gh`) o `GH_TOKEN` / `GITHUB_TOKEN`; un token que pueda leer la facturación para las secciones de consumo facturado |
| Claude | El último turn de Claude; en vivo desde la cuenta con Claude Cloud activado | El interruptor de Claude Cloud, para los límites en vivo |
| Claude Cloud | Crédito en vivo de la cuenta; el coste que indica Anthropic para los chats en la nube | El interruptor de Claude Cloud |
| Claude API | La estimación de Claude Code de los turns de este relay con la clave | La clave de API; un límite mensual en la pestaña Claude API, si quieres esa barra |
| Cursor | Estimación a partir del recuento propio de OAR, frente a tus asignaciones; barras en vivo con un token del panel | Las asignaciones de las bolsas, y un token en hosts sin la app de Cursor |
| Grok | Consumo semanal del plan en vivo cuando la cuenta lo indica; el último turn; una estimación frente a tu presupuesto | El inicio de sesión de la CLI de Grok, y una asignación mensual para la estimación |
| DeepSeek | El saldo en vivo de la cuenta; una estimación del gasto en DeepSeek de este relay a partir de los precios de DeepSeek, o las cifras propias de DeepSeek en los días de una exportación de consumo importada | La clave de API; un presupuesto mensual y un saldo inicial en la pestaña DeepSeek, si quieres esas barras |
| OpenAI (clave propia) | Solo tokens, en la pestaña Copilot | Ninguna |

<a id="privacy"></a>

## Lo que el cuadro de diálogo muestra sobre ti

El cuadro de diálogo puede estar en pantalla mientras compartes tu pantalla, así que esta es la lista
completa de lo que muestra sobre ti.

> [!WARNING]
> **La tarjeta de Claude muestra tu dirección de correo electrónico**
>
> Bajo su título, la tarjeta de Claude muestra la dirección de correo electrónico y el plan del
> inicio de sesión de Claude en la máquina del relay, por ejemplo `you@example.com · max`, o
> `Not logged in`. Aparece cuando se lee la tarjeta de Claude, así que está en pantalla
> siempre que esa pestaña está abierta. Cierra el cuadro de diálogo o cambia a otra pestaña antes
> de compartir tu pantalla.

- **Nombres de planes.** La insignia de cada tarjeta muestra el plan del que informa el proveedor,
  como el plan de GitHub Copilot, de Claude o de Cursor.
- **Gasto y consumo.** Importes en dólares, créditos, porcentajes, nombres de modelos, recuentos
  de tokens, en Claude Cloud el coste de este chat, y en DeepSeek el saldo de la
  cuenta. La tarjeta de Claude API no muestra ningún saldo. Los créditos prepagados de Claude son
  los de la organización.
- **Nada más.** Ninguna tarjeta muestra una clave de API, un token de inicio de sesión ni un token de sesión,
  y ninguna tarjeta muestra un nombre de cuenta de GitHub o de xAI. El token del panel de Cursor
  y el inicio de sesión de la CLI de Claude se quedan en el relay.

Cada cifra corresponde a la cuenta que usa el relay. Las estimaciones solo cuentan
los turns que se ejecutaron en este relay; las barras en vivo son las de la cuenta.

<a id="agents"></a>

## Lo que ven los agentes

Un agente puede leer las mismas cifras con la acción `usage` de
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#usage), en su propio
relay o en uno [emparejado](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29): por proveedor, su estado, el nombre del plan, los medidores (usado,
asignación, restante, utilización, hora de reinicio), el mensaje y las notas de la tarjeta,
las filas de las secciones plegadas, y si un límite de uso de Claude ha pausado
turns allí. Pide todos los proveedores en vivo, así que puede tardar unos segundos.

El agente recibe menos que tú. No ve ningún nombre de cuenta, ninguna dirección de correo electrónico
ni ningún enlace, así que la línea de la cuenta de Claude nunca le llega, y en un texto que
contiene una dirección o una cadena larga parecida a un token esta se sustituye por `[address]`
o `[hidden]`. Los proveedores que no están configurados vuelven con ese estado. Cada
texto se corta a los 300 caracteres, y la respuesta contiene como máximo 12 proveedores, 12
medidores por proveedor y 8 secciones de detalle.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/usage/check-usage/">oar.sh/es/docs/usage/check-usage/</a>. Los cambios hechos aquí se sobrescriben.</sub>
