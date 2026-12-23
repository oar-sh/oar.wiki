<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Reading-the-transcript) · [Deutsch](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%AA%AD%E3%82%80-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%98%85%E8%AF%BB%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BD%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La transcripción es la parte desplazable de una conversación: todo lo que tú y
el agente habéis dicho, en orden. Esta página explica cómo está dispuesta y
cómo te mueves por ella cuando es larga: desplazamiento, búsqueda, mensajes
fijados y enlaces que abren una conversación.

<a id="layout"></a>

## Lo que muestra la transcripción

Las filas van del mensaje cargado más antiguo, arriba, al más reciente, abajo.

- **Tus mensajes** llevan la etiqueta **You** (Tú).
- **Las respuestas** no llevan nombre. Su etiqueta muestra el modelo, el
  reasoning effort cuando lo hay, el modo del relay y la hora (consulta
  [Etiquetas](#labels)).
- **La actividad de herramientas, los pensamientos y los [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29)** van dentro de la respuesta a la que
  pertenecen. Consulta [Mientras corre un turn](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29).
- **Las filas de eventos** son las filas compactas marcadas con **relay event**
  (evento del relay). Consulta
  [Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#rows).
- **Las notas de agentes** de otras sesiones se pliegan en una sola fila; la
  respuesta a ellas se muestra como siempre. Consulta [Notas de agentes](https://github.com/oar-sh/oar/wiki/Mensajes-entre-agentes-%28ES%29#fold).
- **Los separadores de día** son una línea a todo el ancho con la fecha, al
  principio de la transcripción y de nuevo cada vez que cambia el día local.
  La etiqueta dice `Today`, `Yesterday` y después una fecha como `Mon, 18 Aug`,
  con el año añadido en años anteriores.
- **Un marcador de compactación** es una línea a todo el ancho donde una sesión de Claude o DeepSeek compactó
  su contexto, por ejemplo `Context compacted · 410k → 38k tokens`. Cuando no
  se conoce el tamaño posterior dice `Context compacted · was 410k tokens`.
  Mientras corre la compactación dice `Compacting context…`. Consulta
  [Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29).

Los separadores de día y los marcadores de compactación también aparecen como
pequeños puntos junto a la barra de desplazamiento, en su lugar dentro de la
conversación. Pasa el puntero sobre un punto para ver su etiqueta. Los puntos
abarcan los mensajes cargados; una conversación sin ninguno de los dos tipos
de línea no tiene puntos. <kbd>Nuevo en 0.9.35</kbd> Cada mensaje que enviaste también recibe
allí un punto verde oscuro; al pasar el puntero se ve cómo empieza el
mensaje, y los mensajes muy cercanos comparten un punto. Los puntos se mueven
mientras se escribe una respuesta, no solo cuando termina el turn.

<a id="older"></a>

### Mensajes anteriores

Una conversación se abre con sus 20 mensajes más recientes. Desplázate hacia
arriba y los 20 anteriores se cargan solos justo antes de llegar arriba, y la
vista se queda en el mensaje que estabas leyendo. Un botón **Load older
messages** (Cargar mensajes anteriores) arriba hace lo mismo cuando haces clic
en él.

<kbd>Nuevo en 0.9.12</kbd> El relay lee de su base de datos solo la página que pides, así
que abrir una conversación y retroceder páginas tarda lo mismo en una
conversación de unos pocos miles de mensajes que en una corta.

<a id="scrolling"></a>

## Desplazamiento

<kbd>Nuevo en 0.9.11</kbd> La transcripción se mueve sola solo en dos casos: mientras estás
al final y justo después de que hayas enviado tú un mensaje. En cualquier otro
punto se queda exactamente donde estás leyendo, llegue lo que llegue debajo:
una respuesta, un evento del relay, la nota de otro agente, una pregunta, una
aprobación o un tablero del plan. El [botón **⌄**](#jump) te avisa de que ha
llegado algo.

**Jump to the end when I send a message** (Ir al final al enviar un mensaje) en
[**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General) decide el segundo
caso. Está activado por defecto y se guarda en el navegador. Si lo desactivas,
tu propio mensaje también te deja donde estás.

<a id="jump"></a>

### Saltar al último mensaje <kbd>Nuevo en 0.9.10</kbd>

Un botón redondo **⌄** aparece encima del área de redacción en cuanto estás
aproximadamente una pantalla por encima del final, o en cuanto llega algo nuevo
debajo de ti. Una vez visible, se queda hasta que vuelves al final.

| El botón | Significa |
|---|---|
| Normal | Estás lejos del final; no ha llegado nada nuevo desde que te desplazaste. |
| Azul con un número | <kbd>Nuevo en 0.9.11</kbd> Han llegado esas filas debajo desde que te desplazaste, hasta `99+`. La nota de un agente y la respuesta a ella cuentan como dos filas. |
| Azul con un punto | <kbd>Nuevo en 0.9.11</kbd> Una respuesta de abajo aún se está escribiendo, así que todavía no hay ninguna fila nueva que contar. |
| Ámbar con **?** | <kbd>Nuevo en 0.9.11</kbd> Una pregunta o una aprobación de abajo espera tu respuesta. |

Los lectores de pantalla anuncian el botón como *Jump to the latest message*
(Ir al último mensaje), con el número añadido cuando lo hay, y oyen *New
messages below.* o *A question is waiting for your answer below.* cuando eso
cambia.

- Un clic desplaza hasta el final, de forma suave cuando estás a tres
  pantallas o menos y de golpe cuando estás más lejos (y de golpe si tu
  sistema pide movimiento reducido). Después la transcripción vuelve a seguir
  las filas nuevas.
- Si llegaste a un mensaje antiguo desde un resultado de búsqueda o un mensaje
  fijado, los mensajes más recientes aún no están cargados. El botón carga
  entonces primero el final de la conversación. Consulta [Leer muy arriba](#far-up).
- Un clic también desactiva el seguimiento de una sección de una respuesta en
  curso (consulta
  [Seguir una sección](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#follow)).

<a id="position"></a>

### Recargar, cambiar, girar

<kbd>Nuevo en 0.9.12</kbd> El navegador recuerda, por conversación, el mensaje que estabas
leyendo, o que estabas al final.

- **Al volver** a una conversación que viste en esta pestaña, se dibuja al
  instante tal como la dejaste: en el mismo mensaje, con los mensajes
  anteriores que habías cargado y con lo que se escribió entretanto. La copia
  nueva del relay se fusiona cuando llega. Si estabas al final, se abre al
  final. La página guarda esto para las últimas ocho conversaciones, hasta
  **Messages kept per conversation for switching back** (Mensajes guardados por
  conversación para volver) alrededor de tu posición (200 por defecto; consulta
  [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general)).
- **Una recarga** vuelve a abrir la última conversación que tenías abierta, en
  el mensaje que estabas leyendo y con los mensajes de alrededor. El resto se
  carga según te desplazas, hacia arriba o hacia abajo.
- **Girar un teléfono**, abrir el teclado o cambiar el tamaño de la ventana
  mantiene en su sitio el mensaje que estabas leyendo, y te mantiene al final
  si estabas allí.

<kbd>Nuevo en 0.9.11</kbd> El texto que lees también mantiene su sitio cuando termina la
respuesta que estás leyendo a medias, y cuando la conversación se recarga.
<kbd>Nuevo en 0.9.12</kbd> Las imágenes por encima de tu posición que cargan tarde ya no
la empujan hacia abajo, tampoco en un navegador sin anclaje de desplazamiento
como Safari. La transcripción mantiene tu posición mientras cargan y la suelta
en cuanto te desplazas.

<a id="far-up"></a>

### Leer muy arriba <kbd>Nuevo en 0.9.12</kbd>

Una conversación abierta en un mensaje fijado, en un resultado de búsqueda o,
tras una recarga, en el punto donde estabas leyendo, muestra los mensajes
alrededor de ese punto, no los del final. Mientras lees allí:

- Un mensaje o una respuesta que llega no se coloca debajo de lo cargado.
  Espera, y el [botón **⌄**](#jump) lo cuenta.
- Al desplazarte hacia abajo se cargan todos los mensajes intermedios, en
  orden, y después los que esperan. Una respuesta que aún se está escribiendo
  aparece cuando llegas allí.
- **⌄** carga el final y te lleva allí.
- Un mensaje que envías desde allí carga el final y te lleva a él, donde se
  ven tu mensaje, su respuesta y todo lo intermedio. Esto ocurre incluso
  cuando **Jump to the end when I send a message** está desactivado.

La vista no se sustituye por los mensajes más recientes cuando la página se
actualiza, hasta que llegas al final de una de estas formas.

<a id="search"></a>

## Búsqueda

**🔍 Search messages** (Buscar mensajes) en la cabecera de la conversación
(<kbd>Nuevo en 0.9.21</kbd> en el menú **︙** cuando la cabecera no tiene sitio para él) abre
una búsqueda en el texto de los mensajes. <kbd>Nuevo en 0.9.44</kbd> Dos pestañas encima
de su campo eligen lo que abarca:

- **This conversation** (Esta conversación): la conversación que está abierta.
- **Whole relay** (Todo el relay): todas tus conversaciones, incluidas las
  archivadas.

Este navegador recuerda la pestaña que usaste por última vez. Sin ninguna
conversación abierta, la búsqueda abarca todo el relay. Antes de 0.9.44 la
búsqueda siempre abarcaba todas las conversaciones, y no había búsqueda
dentro de una sola.

- Escribe al menos 2 caracteres. Los resultados aparecen tras una breve pausa,
  o al instante con Enter. Hasta entonces, el cuadro dice *Type at least 2
  characters to search message history.*
- La búsqueda lee el texto de los mensajes, no los títulos de las
  conversaciones. Las conversaciones eliminadas no se buscan. Qué escribir
  está [más abajo](#search-words).
- Las mejores coincidencias van primero; <kbd>Nuevo en 0.9.44</kbd> entre las igual de
  buenas, el mensaje más reciente va primero.
- Cada resultado muestra el título de la conversación, el rol (`user` o
  `assistant`), la hora y un fragmento con las palabras encontradas
  resaltadas. Los resultados se cargan de 40 en 40; desplaza la lista para
  ver más.
- Un clic cierra la búsqueda, abre esa conversación alrededor del mensaje y
  se desplaza hasta él con un breve resaltado. Un mensaje dentro de un
  intercambio de agentes plegado abre primero la fila.
- Escape o el botón de cerrar oculta la búsqueda y conserva tu consulta y los
  resultados para la próxima vez que la abras. El botón de borrar los vacía.
- <kbd>Nuevo en 0.9.44</kbd> Una búsqueda nueva ya no espera a otra que sigue en marcha,
  y la búsqueda es más rápida en un relay grande.
- <kbd>Nuevo en 0.9.44</kbd> La búsqueda sigue abierta cuando la página se reconecta:
  conserva lo que escribiste y vuelve a buscar. Antes, una reconexión la
  cerraba y descartaba tu texto. Un campo que vacías vuelve a mostrar la
  indicación, no los últimos resultados.

<a id="search-words"></a>

### Palabras y frases

Cada palabra que escribes debe aparecer en un mensaje, en cualquier lugar y
en cualquier orden. Cuentan hasta 12 palabras.

- <kbd>Nuevo en 0.9.44</kbd> El texto entre comillas dobles es una frase exacta: esas
  palabras juntas, en ese orden, como `"target language"`. Las palabras y las
  frases se combinan: `German "target language"`.
- No hay OR: para encontrar una de dos palabras, busca una y luego la otra.
  <kbd>Nuevo en 0.9.44</kbd> `OR`, `NOT` y `NEAR` son palabras normales.
- Una palabra coincide con el comienzo de una palabra: `deploy` encuentra
  *deployment*, y `lang` encuentra *language* pero no *metalanguage*.
  <kbd>Nuevo en 0.9.44</kbd> Las palabras de una frase son palabras completas, salvo la
  última mientras falta la comilla de cierre: esa coincide con el comienzo de
  una palabra.
- Las mayúsculas, las diéresis y los acentos no importan: `schon` también
  encuentra *schön*. <kbd>Nuevo en 0.9.44</kbd> La puntuación entre las palabras de una
  frase no cuenta.

Para encontrar una conversación por su título, usa el filtro de encima de la
lista. Consulta
[La lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#find).

<a id="pins"></a>

## Mensajes fijados <kbd>Nuevo en 0.9.9</kbd>

Un mensaje fijado es un marcador sobre un mensaje en una conversación larga.

- Pasa el puntero sobre un mensaje, o tócalo en un teléfono, para mostrar
  **Pin** (Fijar) junto a **Hide** (Ocultar). Un mensaje fijado se marca con
  *📍 Pinned* (Fijado) y ofrece **Unpin** (Dejar de fijar).
- En cuanto una conversación tiene mensajes fijados, aparece en su cabecera un
  botón **📍** con su número. Abre **📍 Pinned messages** (Mensajes fijados):
  los mensajes fijados en el orden de la conversación, cada uno con la hora,
  una breve vista previa y quién lo escribió: **You** o **Agent** (Agente).
  <kbd>Nuevo en 0.9.21</kbd> Cuando la cabecera no tiene sitio para el botón, la misma lista
  es **📍 Pinned messages** en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons).
- Un clic en una fila cierra la lista y se desplaza hasta el mensaje, también
  cuando está muy arriba en el historial. Si el mensaje ya no existe, una nota
  dice *That message is no longer in this conversation.* **🗑** en una fila
  lo deja de fijar.
- Una conversación admite como máximo 100 mensajes fijados. En el límite,
  **Pin** responde *This conversation already has 100 pinned messages. Unpin
  one first.*
- Los mensajes fijados se guardan en el relay, así que todos los dispositivos
  que tienen la conversación abierta los muestran al instante. La vista
  compartida no los muestra.
- Una conversación continuada con `/compact` empieza sin mensajes fijados; se
  quedan con la original archivada. Consulta
  [Compactar una conversación](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29).

Los mensajes en cola y el mensaje del turn en curso no tienen botón **Pin**
hasta que se asientan.

<a id="actions"></a>

## Botones de un mensaje

Un mensaje no tiene menú. Estos son todos los botones que puede llevar:

| Botón | Dónde | Qué hace |
|---|---|---|
| **Pin** / **Unpin** | Junto a **Hide**, al pasar el puntero o tocar | Marca el mensaje como fijado. |
| **Hide** / **Unhide** (Ocultar / Mostrar) | Junto a **Pin** | Deja el mensaje fuera de la [vista compartida](https://github.com/oar-sh/oar/wiki/Compartir-una-conversaci%C3%B3n-%28ES%29#hide); tú lo sigues viendo, marcado como *Hidden from shared viewers* (Oculto para quienes ven el enlace compartido). |
| **Cancel** (Cancelar) | En un mensaje en cola | Lo saca de la queue antes de que se recoja. |
| **Stop** (Detener) | En la respuesta en curso | [Detiene el turn](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stop). |
| **Resend** (Reenviar) | En un mensaje de corrección de rumbo que un Stop cortó | Lo envía de nuevo como un turn nuevo; después dice **Resent** (Reenviado) en todos los dispositivos. |
| **Retry** (Reintentar) | En una nota que dice que no se pudo iniciar un worker, una vez que el relay ha dejado de intentarlo | Vuelve a iniciar el worker de la conversación. |

Los bloques de código de una respuesta llevan su propio botón de copiar. No hay
ningún botón para copiar un mensaje entero ni para citarlo en tu siguiente
respuesta.

<a id="labels"></a>

## Etiquetas, horas y consumo

La línea bajo un mensaje muestra la hora. Hoy es la hora del día; en un día
anterior es la fecha y la hora. El formato sigue el idioma de tu navegador.

Tus mensajes muestran **You** y el modo del relay. La línea de una respuesta
añade, en este orden y cuando corresponde:

- el modelo, y el reasoning effort cuando no es *none*,
- el [modo del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29), como *agent*,
- *auto* cuando OAR eligió el modelo,
- *background continuation* (continuación en segundo plano) cuando el agente
  siguió por su cuenta tras una
  [tarea en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#finish),
- *ran on* (se ejecutó en) un proveedor, cuando el turn se ejecutó en otro
  proveedor distinto del de la conversación,
- una cifra de consumo.

Solo los turns de GitHub Copilot llevan una cifra de consumo: los créditos que
usó el turn (por ejemplo `+1`), la parte del mes que usó entre paréntesis y `month 62.4% left`
cuando se conoce la cifra del plan, con *stale* (obsoleto) cuando esa cifra es
antigua. Consulta [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29).

<a id="links"></a>

## Enlaces que abren una conversación

Dos direcciones abren una conversación cuando se carga la app:

- `?conv=<id>` es la dirección de la conversación abierta. <kbd>Nuevo en 0.9.21</kbd> La
  barra de direcciones la muestra para cada conversación que abres, así que una
  recarga abre la misma conversación y atrás y adelante recorren las que
  abriste ([Atrás y adelante](https://github.com/oar-sh/oar/wiki/Atr%C3%A1s-y-adelante-%28ES%29)). La insignia de
  origen de la nota de un agente enlaza a ella cuando la nota vino de un relay
  emparejado.
- `?push_conv=<id>` es lo que abre un toque en una [notificación push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#tapping).

La app lee `?push_conv=<id>` una vez y lo convierte en `?conv=<id>`. Antes de
0.9.21 quitaba los dos de la barra de direcciones, así que una recarga no volvía
a abrir esa conversación.

<a id="text-size"></a>

## Tamaño del texto

La transcripción sigue el ajuste **Text scaling** (Escala del texto) (consulta [Zoom](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29#text-size)), del 50 % al 150 %. <kbd>Nuevo en 0.9.21</kbd> Amplía
toda la interfaz, no solo el texto. Ctrl (o
Cmd) con la rueda del ratón y el gesto de pellizcar con dos dedos también lo
cambian. Consulta [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance).

<a id="by-provider"></a>

## Por proveedor

La transcripción funciona igual con todos los proveedores. Solo difiere la
cifra de consumo bajo una respuesta (consulta [Etiquetas, horas y consumo](#labels)); los
marcadores de compactación del contexto vienen de las sesiones de Claude y
DeepSeek.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/conversation/transcript/">oar.sh/es/docs/conversation/transcript/</a>. Los cambios hechos aquí se sobrescriben.</sub>
