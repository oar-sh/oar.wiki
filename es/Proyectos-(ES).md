<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Projects) · [Deutsch](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un proyecto guarda un plan: hitos, los tramos de trabajo de cada uno y las
sesiones que trabajan en ellos. Los agentes lo leen con
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#projects), toman el
siguiente tramo listo y marcan su trabajo como implementado y verificado, con
el commit comprobado. Tú lo sigues todo en **📁 Projects** (Proyectos) y en
la página de cada proyecto.

Usos típicos:

- **Una versión en tramos.** «Toma el siguiente tramo listo de walnut,
  impleméntalo y márcalo como implementado con el commit».
- **Un segundo par de ojos.** «Verifica los tramos de walnut que implementó
  otra sesión y comprueba cada commit».
- **Trabajo en dos máquinas.** Los agentes de un relay emparejado también leen
  y actualizan un proyecto guardado en otro relay, y el proyecto puede
  mudarse allí entero.
- **Un proyecto que ya tienes.** <kbd>Nuevo en 0.9.36</kbd> Impórtalo: una sesión lee su
  carpeta y su historial de git y hace un borrador que tú confirmas.

<a id="view"></a>

## La vista de proyectos

**📁 Projects** abre la lista de proyectos en el lugar de la transcripción,
como la Inbox: primero los proyectos de este relay, después los de cada relay
emparejado. Un toque siempre abre la lista, y el botón lo indica mientras
está abierta. <kbd>Nuevo en 0.9.42</kbd> Está entre los [botones de icono de la cabecera
de la conversación](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#icons), justo después de
**📊**, y en el menú **︙** tras **📊 Check Usage** (Ver consumo) cuando la
cabecera no tiene sitio para él, con o sin una conversación abierta. Mientras
se ve Projects, la cabecera solo tiene **📁**, una **✕** y **︙**; la **✕**
cierra Projects como atrás. Antes de 0.9.42 **📁 Projects** estaba en la
cabecera de la barra lateral, junto a **📋 Status** (Estado) y **📥 Inbox**
(Bandeja de entrada).

- **Una fila** muestra el nombre del proyecto, su estado («Active», «Paused
  until …», «Done», «Draft»), el hito actual, una barra con su progreso («3 of
  8 verified») y cuántos tramos verificados esperan todavía su comprobación
  del commit. <kbd>Nuevo en 0.9.36</kbd> También muestra cuántos avisos tiene el proyecto
  («⚠ 2 warnings»), también para el proyecto de un relay emparejado. El hito
  actual es el primero abierto, nunca uno aparcado, y el progreso deja fuera
  los tramos de los hitos aparcados.
- **Los proyectos de un relay emparejado** son de solo lectura aquí.
  <kbd>Nuevo en 0.9.36</kbd> Cada uno tiene su propio **Open there** (Abrir allí), que abre
  la página de ese proyecto en su relay; un relay emparejado sin ningún
  proyecto en la lista tiene en su lugar un **Open there** a su página. Un
  proyecto que se mudó a otro relay lo dice en su página de aquí, y su
  **Open there** lo abre en ese relay. Un relay que no responde en unos
  segundos aparece como no accesible, y uno con un OAR anterior lo indica. Los
  borradores y los proyectos archivados de un relay emparejado no se listan.
  <kbd>Nuevo en 0.9.44</kbd> Ese relay es el origen de cada uno de sus proyectos: la fila
  dice **Home:** (Origen:) con el nombre del relay, y el proyecto se cambia en
  la página propia de su origen, nunca desde esta lista. La cabecera de cada
  relay emparejado tiene el
  [punto de **Settings → Relays** (Ajustes → Relays)](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#status)
  y dice **Online** (En línea), o su estado y cuándo se vio por última vez,
  como *Offline · last seen 5 min ago* (Sin conexión · visto por última vez
  hace 5 min). Un relay que no es accesible dice cuándo se vio por última vez,
  si se sabe.
  <kbd>Nuevo en 0.9.45</kbd> Con ese relay en 0.9.45 o posterior, tocar uno de sus
  proyectos abre aquí la página del proyecto, leída desde allí, con **Open
  there** al lado; ver [El proyecto de un relay emparejado aquí](#remote-page).
- **Show archived** (Mostrar archivados) añade los proyectos archivados de
  este relay.
- <kbd>Nuevo en 0.9.46</kbd> **El orden de la lista** lo decides tú. **Order: Manual**
  (Orden: manual), en la barra de herramientas, cambia a **Order: A–Z**
  (Orden: A–Z, por nombre), a **Order: Z–A** (Orden: Z–A) y de vuelta. En
  orden manual, arrastra una fila a otro lugar de la lista de su relay (en un
  teléfono, una pulsación larga la levanta; Esc la deja donde estaba), o usa
  su **⋮**: **Move to top** (Mover al principio), **Move up** (Subir),
  **Move down** (Bajar), **Move to bottom** (Mover al final). Una fila con el
  foco se mueve con Alt+↑ y Alt+↓. Las filas de un relay emparejado también se
  mueven. El orden se guarda en este navegador, por relay; un proyecto nuevo
  se añade al final. Con el orden A–Z o Z–A, una fila no se arrastra: una
  pulsación dice *Sorted by name. Switch the order to Manual to move projects.*
- **Import a project** (Importar un proyecto) <kbd>Nuevo en 0.9.36</kbd>, en la barra de
  herramientas de la vista, inicia una [importación](#import).

Cambiar a otra app y volver, o que la conexión se corte y vuelva, deja
Projects y el proyecto que tienes abierto como estaban; la página se
actualiza en su sitio con los mismos hitos abiertos. Salir de Projects, con
atrás, con su botón o <kbd>Nuevo en 0.9.42</kbd> con la **✕** de la cabecera, vuelve a
mostrar la conversación de la sesión.

<kbd>Nuevo en 0.9.37</kbd> **Projects recuerda dónde estabas.** Este navegador recuerda
el proyecto cuya página estaba abierta cuando saliste de Projects, y
**📁 Projects** vuelve a abrirse en él, también después de recargar o de
reiniciar el relay. Si sales de un proyecto con **← Projects** o atrás,
Projects abre la lista la próxima vez. Un enlace a un proyecto tiene
prioridad, y un proyecto recordado que ya no está, que se archivó o que se
mudó abre la lista en su lugar. Si el relay no responde, esta vez se muestra
la lista y el proyecto se vuelve a intentar la próxima vez.

<kbd>Nuevo en 0.9.42</kbd> **Projects se abre donde lo dejaste.** La página de un
proyecto y la lista de proyectos guardan su posición de desplazamiento en este
navegador, por relay y proyecto, y vuelven a ella en cuanto la página se ha
dibujado.

<a id="link"></a>

### Un enlace a un proyecto <kbd>Nuevo en 0.9.36</kbd>

`?project=<project id>` tras la dirección del relay abre OAR en la página de
ese proyecto. La sesión que se habría abierto de todos modos, la que el enlace
nombra con `conv=` o la última tuya, es adonde te llevan después **Projects**
y atrás. Un enlace que no nombra ningún proyecto de aquí, como `?project=.`,
abre la lista y lo dice. Un relay con un OAR anterior abre en su lugar tu
última sesión.

<kbd>Nuevo en 0.9.38</kbd> Un enlace puede nombrar el proyecto por su clave. La página
que abre recuerda lo mismo que la página abierta desde la lista: los hitos
abiertos o cerrados, los tramos desplegados y la última visita se guardan una
vez por proyecto. Lo que una página abierta por un enlace guardaba antes se
une a ello la próxima vez que la abres, y donde las dos no coinciden en un
hito, gana la página de la lista.

<a id="page"></a>

## La página de un proyecto

Tocar cualquier parte de la fila de un proyecto abre su página en el lugar de
la lista; **← Projects** (← Proyectos) vuelve a la lista. <kbd>Nuevo en 0.9.36</kbd>
**← Projects** y **🔄** se quedan arriba mientras la página
se desplaza por debajo; en un teléfono o en una ventana de hasta 680 píxeles
de ancho, cada uno tiene el tamaño de un dedo. <kbd>Nuevo en 0.9.42</kbd> La barra fija
tiene **← Projects**, el [embudo](#filter), **⚙** para los [ajustes del
proyecto](#settings) en un proyecto de este relay, y **🔄**, que actualiza la
página; antes de 0.9.42 era un botón llamado **Refresh** (Actualizar).
<kbd>Nuevo en 0.9.46</kbd> **+ Add milestone** (Añadir hito) está junto a **← Projects**
(solo un **+** en un teléfono); consulta
[Cambiar un proyecto en su página](#edit). Atrás va de la página a la
lista y después a donde abriste Projects. La página tiene cinco partes:

- **Milestones** (Hitos), con el actual abierto. <kbd>Nuevo en 0.9.37</kbd> Un hito que
  cerraste se queda cerrado y uno que abriste se queda abierto: este
  navegador lo recuerda, por proyecto. Cada tramo muestra su
  estado, la sesión a la que pertenece, su commit y la comprobación del
  commit. Una comprobación que aún no pudo responder tiene **Check again**
  (Comprobar de nuevo). Consulta [Tramos e hitos](#slices).
- **Waiting on you** (Esperando por ti): los tramos por verificar, con
  **Verify** (Verificar) y **Reject** (Rechazar), y las preguntas, consultas y
  planes que esperan las sesiones del proyecto. Las tarjetas de un relay
  emparejado muestran solo su tipo, tramo y antigüedad, nunca su texto, con
  **Open there**.
- **Running now** (En curso): las sesiones que llevan el proyecto, aquí y en
  relays emparejados, primero las que trabajan. Un relay emparejado que no
  responde aparece como respondió la última vez, con cuándo.
  <kbd>Nuevo en 0.9.45</kbd> Las sesiones de los [grupos de sesiones vinculados](#group)
  al proyecto van después, aquí y en relays emparejados, cada una con el
  nombre de su grupo como etiqueta pequeña; las sesiones archivadas no
  aparecen. Las filas de un relay emparejado que no están al día se ven
  atenuadas, una que trabajaba dice *was working*, y un relay cuya última
  respuesta es demasiado antigua solo muestra *not reachable since …*.
  <kbd>Nuevo en 0.9.47</kbd> Una sesión que espera a una tarea en segundo plano en curso
  después de su turn cuenta como en marcha y dice *working: waiting on* con la
  descripción de la tarea (solo su tipo cuando la descripción es su línea de
  comandos).
- **Usage** (Consumo) <kbd>Nuevo en 0.9.36</kbd>: los tokens y el coste de los turns que
  ejecutaron las sesiones del proyecto. Consulta [Consumo](#usage).
- **Changes** (Cambios): quién cambió qué, lo más reciente primero, y cuántos
  cambios hubo desde tu última visita.

Abrir la página y **🔄** consultan a los relays emparejados; un cambio
mientras está abierta la recarga desde este relay. La página de un borrador o
de un proyecto archivado es de solo lectura. <kbd>Nuevo en 0.9.36</kbd> La cabecera de la
página muestra los [avisos](#warnings) del proyecto.

<kbd>Nuevo en 0.9.42</kbd> La página filtra desde su barra fija, y cada hito filtra sus
propios tramos; consulta [Filtrar la página](#filter). Reordenas tramos e
hitos arrastrándolos; consulta [Reordenar](#reorder).

<kbd>Nuevo en 0.9.40</kbd> Cambias el plan en la propia página: cada hito y cada tramo
tiene un menú **⋮**. Consulta
[Cambiar un proyecto en su página](#edit).

<a id="filter"></a>

### Filtrar la página <kbd>Nuevo en 0.9.42</kbd>

**El embudo de la página** está en la barra fija junto a **← Projects**, de
modo que la lista se puede filtrar en cualquier posición de desplazamiento.
Abre una pequeña ventana emergente:

- **Un campo de búsqueda** filtra mientras escribes, sobre los títulos y las
  claves de los hitos y las claves, los títulos y las sesiones propietarias de
  los tramos, y abre los hitos que encuentra. La búsqueda no se guarda.
- Hitos **All** (Todo), **Unfinished** (Sin terminar), es decir abiertos y
  aparcados, o **Finished** (Terminados), es decir cerrados, cada uno con su
  número. Este navegador guarda la elección por proyecto. Con **Unfinished**,
  los hitos abiertos se quedan aunque todos sus tramos estén verificados.
- Mientras la lista está filtrada, el embudo se ilumina con el número de hitos
  que deja fuera.

Antes de 0.9.42 la cabecera de la página tenía **Hide finished** (Ocultar los
terminados) para los hitos cerrados. Un **Hide finished** activado se lee
como **Unfinished**.

**El embudo de un hito** está junto a su **⋮** y aparece cuando tiene tramos.
Su ventana emergente tiene una búsqueda sobre las claves, los títulos y las
sesiones propietarias de los tramos, y los seis estados, **Planned**
(Planificado), **Ready** (Lista), **In progress** (En curso), **Implemented**
(Implementado), **Verified** (Verificado) y **Dropped** (Descartado), con sus
números, **All** y **None** (Ninguno).

- El embudo se ilumina con el número de tramos que deja fuera. El progreso
  del hito sigue contando todos los tramos, y si no queda ninguno dice *No
  slice matches*.
- Este navegador guarda los estados por proyecto e hito; la búsqueda no se
  guarda.
- El embudo de la página también se aplica. Un tramo que abre la Inbox se
  muestra aunque un embudo lo deje fuera.

<a id="reorder"></a>

### Reordenar <kbd>Nuevo en 0.9.42</kbd>

Arrastra un tramo por su cabecera a otro lugar dentro de su hito, o un hito
por su cabecera a otro lugar entre los hitos. En un teléfono, una pulsación
larga lo levanta y un movimiento lo arrastra. Una línea muestra dónde cae, y
Esc o soltarlo fuera de la lista lo deja donde estaba. El nuevo orden se ve
al momento y se guarda en el relay.

- **Un hito cerrado** y sus tramos se quedan en su sitio.
- <kbd>Nuevo en 0.9.46</kbd> **Mientras la lista está filtrada**, por un embudo o por la
  búsqueda, una fila se sigue moviendo: cae justo al lado de la fila donde la
  sueltas (antes de la primera que se ve, o después de la última), y las filas
  que quedan fuera mantienen su orden entre ellas. Antes de 0.9.46 nada se
  movía mientras la lista estaba filtrada. Con **Unfinished**, los hitos
  cerrados que quedan fuera mantienen su lugar.
- **Una lista que otra persona cambió entretanto** no se sobrescribe: la
  página lo dice y se recarga.

<a id="edit"></a>

### Cambiar un proyecto en su página <kbd>Nuevo en 0.9.40</kbd>

**El menú ⋮ de un hito** está en su cabecera:

- **Rename…** (Renombrar…) cambia su título, objetivo y clave. Un hito
  cerrado conserva su clave.
- **Close** (Cerrar) lo cierra. Está desactivado, con el motivo debajo,
  mientras haya tramos del hito abiertos o una verificación te espere.
- **Reopen** (Reabrir) vuelve a abrir un hito cerrado.
- **Park** o **Unpark** (Aparcar o Reanudar) lo aparca o lo recupera;
  consulta [Hitos aparcados](#parked).
- **Add slice…** (Añadir tramo…) le añade un tramo, con su clave, título,
  notas, y planificado o listo, mientras el hito no esté cerrado.

**+ Add milestone** <kbd>Nuevo en 0.9.46</kbd> está en la barra fija de la página, solo
un **+** en un teléfono; antes de 0.9.46, **Add milestone** cerraba la lista
de hitos. No aparece en una página de solo lectura, ni cuando el relay de
origen del proyecto no deja que este relay añada uno. El hito nuevo se abre
con su **⋮** enfocado y se desplaza hasta quedar a la vista.

<a href="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46" alt="La página de un proyecto en OAR, un poco desplazada hacia abajo: arriba la barra fija con ← Projects, + Add milestone, el embudo, ⚙ y 🔄, sobre Milestones and progress con el primer hito abierto"></picture></a>

<a href="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header-mobile.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46" alt="La página del mismo proyecto en un teléfono: la barra fija con ← Projects y un + solo para Add milestone, y luego el embudo, ⚙ y 🔄"></picture></a>

<kbd>Nuevo en 0.9.46</kbd> **Dónde va un hito o un tramo nuevo.** Al final de su lista, o
arriba cuando **⚙️ Settings → General → Projects** (Ajustes → General →
Proyectos) dice Top. **New milestones** (Hitos nuevos) y **New slices**
(Tramos nuevos) se ajustan por separado; consulta
[Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general-projects). Vale igual para la
página, para los agentes y para los pipelines, y decide el relay que guarda el
proyecto. Un lugar que nombra un agente (`after`) siempre gana, un tramo
movido a otro hito sigue yendo al final, y una importación conserva el orden
que leyó. Varias altas de una misma llamada de un agente forman un solo
bloque, en el orden dado. El hito actual y el siguiente tramo que recibe un
agente siguen la lista, así que con Top un hito nuevo abierto pasa a ser el
actual.

**El menú ⋮ de un tramo** está junto a su cabecera:

- **Edit…** (Editar…) cambia su título, notas y especificación, y planificado
  o listo mientras sea uno de los dos.
- **Reopen…** reabre un tramo verificado; consulta
  [Reabrir un tramo verificado](#reopen).
- **Move to milestone…** lo mueve; consulta
  [Mover un tramo](#move-slice).
- **Drop…** (Descartar…) lo descarta y pregunta por qué.
- **Restore to planned** (Devolver a planificado) recupera un tramo
  descartado como planificado.
- <kbd>Nuevo en 0.9.44</kbd> **Release claim…** (Liberar la reserva…) devuelve a listo un
  tramo en curso que tiene una sesión; consulta
  [Liberar una reserva](#release-claim).

Cada enlace de un tramo tiene un **Remove** (Quitar) que pregunta antes.

- **Cada cambio va con la versión que mostraba la página.** Si el proyecto
  cambió entretanto, el diálogo se cierra, lo dice y la página se recarga.
- **En un teléfono** cada menú y cada diálogo caben en la pantalla. **Esc** o
  **Cancel** devuelve el foco al **⋮**.
- <kbd>Nuevo en 0.9.42</kbd> **Los botones de menú** de un hito y de un tramo son los dos
  **⋮**, del mismo tamaño; antes de 0.9.42 eran **…**. Un toque junto al
  embudo o al **⋮** de una cabecera ya no la pliega ni la despliega.
- <kbd>Nuevo en 0.9.41</kbd> **Un segundo clic en un ⋮** cierra su menú; antes volvía a
  abrirlo.
- **Un problema conocido:** en un teléfono, los botones **⋮** y el embudo de
  un hito son más pequeños (24 × 38 píxeles) que los demás objetivos táctiles
  de la página, de 44 píxeles.

<a id="slices"></a>

### Tramos e hitos <kbd>Nuevo en 0.9.36</kbd>

- **Tramos plegados.** Cada tramo empieza plegado en una línea: su estado,
  clave, título, «waits on you» y la sesión a la que pertenece, además de su
  indicador giratorio mientras una sesión trabaja en él y su insignia **⚠**
  con el número de sus avisos. Un toque en su
  cabecera, o Enter o Espacio, muestra su commit, la comprobación del commit
  con **Check again**, sus avisos, nota y enlaces. <kbd>Nuevo en 0.9.40</kbd> **Reopen**
  (Reabrir) y **Move to milestone…** están en el [menú **⋮**](#edit) del
  tramo; antes eran botones de su parte desplegada. Este
  navegador recuerda los tramos que desplegaste, por relay y proyecto, entre
  recargas y visitas posteriores. Un tramo plegado cuya comprobación del
  commit falló, o que te espera, muestra un **!** en su cabecera.
- **Avisos en un tramo.** Un tramo con avisos tiene una insignia con su número
  justo después de su estado, y dice cada uno bajo su título.
- **Lo que está en marcha.** Un tramo en curso muestra un pequeño indicador
  giratorio mientras una sesión trabaja en él, en este relay o en uno
  emparejado. <kbd>Nuevo en 0.9.42</kbd> Un tramo implementado también muestra el
  indicador, con la etiqueta *Being verified*, mientras trabaja en él una
  sesión distinta de la que lo implementó o lo tomó; en el embudo del hito
  sigue bajo **Implemented**. Un hito muestra un indicador mientras uno de sus tramos lo
  muestra, y una marca verde cuando está cerrado o todos sus tramos no
  descartados están verificados. Las marcas aparecen y desaparecen cuando los
  turns empiezan y terminan; las sesiones de un relay emparejado se actualizan
  con **🔄**. Con movimiento reducido, el indicador es un punto quieto, y
  las marcas nunca desplazan la fila.
- **Una barra de progreso por hito**, plegado o no.
- <kbd>Nuevo en 0.9.44</kbd> **Fold all / Unfold all** (Contraer todo / Expandir todo),
  un botón en la cabecera de cada hito, pliega todos los tramos de ese hito,
  o los despliega todos cuando todos están plegados. Este navegador lo
  recuerda, como recuerda el pliegue de cada tramo.
- **parked** (aparcado) en la cabecera de un hito marca un
  [hito aparcado](#parked).
- <kbd>Nuevo en 0.9.37</kbd> **Move to milestone…** (Mover a un hito…) en un tramo lo
  mueve a otro hito del proyecto. Consulta [Mover un tramo](#move-slice).
- <kbd>Nuevo en 0.9.40</kbd> **merged** junto al estado de un tramo dice que su commit ha
  llegado a la rama de destino del proyecto; **merged?** mientras esa
  comprobación está pendiente. Consulta [La marca de merged](#merged).

<a id="merged"></a>

### La marca de merged <kbd>Nuevo en 0.9.40</kbd>

Si el commit de un tramo ha llegado a la rama de destino del proyecto es una
marca propia, junto a su estado y aparte de verificado.

- **Sola.** Cuando la comprobación del commit de un tramo verificado responde
  ok, el relay pone la marca.
- **Por un agente.** Una sesión con el derecho a planificar la pone en un
  tramo implementado o verificado de un proyecto con repositorio. El relay
  comprueba el commit como en una verificación: ok se guarda, pendiente se
  guarda como pendiente y se muestra como **merged?**, y un commit que falta o
  que no está en la rama de destino se rechaza.
- **Se queda** cuando el tramo se reabre.

<kbd>Nuevo en 0.9.48</kbd> **La rama de destino propia de un tramo.** El trabajo que debe
quedarse en otra rama que la del proyecto puede nombrar su propia rama de
destino en el tramo (`target_branch`, la pone un agente con el derecho a
planificar). Sus comprobaciones de verificado y merged se ejecutan entonces
contra esa rama, y un rechazo nombra la rama que comprobó. Cambiarla retira
una verificación que te espera. Los detalles del tramo en la página del
proyecto muestran la rama cuando difiere de la del proyecto. Un relay de
origen del proyecto anterior a 0.9.48 la rechaza, y **Check again** dice
cuándo un relay más antiguo comprobó en su lugar la rama del proyecto, sin
guardar nada.

<a id="move-slice"></a>

### Mover un tramo a otro hito <kbd>Nuevo en 0.9.37</kbd>

**Move to milestone…** en un tramo (<kbd>Nuevo en 0.9.40</kbd> en su menú **⋮**) pide el hito, uno abierto o aparcado del
mismo proyecto, y el lugar dentro de él: al final, o después de uno de sus
tramos. Un hito aparcado aparece marcado como que no cuenta en ninguna parte.
**Esc** o **Cancel** (Cancelar) lo deja. Luego la página abre ese hito y
muestra allí el tramo.

- **El tramo lo conserva todo:** su id, estado, historial, enlaces,
  comprobaciones, consumo y dependencias.
- **Un hito cerrado** en cualquiera de los dos lados rechaza el movimiento.
  El botón no está en un tramo de un hito cerrado, ni cuando el proyecto no
  tiene otro hito abierto o aparcado.
- **Si el tramo o ese hito cambió** desde que se dibujó la página, no se mueve
  nada y la página se vuelve a dibujar.
- **Los cambios del proyecto** muestran un movimiento como «Slice parser moved
  from m1 to m2». Un hito que un movimiento deja vacío sigue abierto; solo tú
  cierras un hito vacío.

Los agentes también mueven tramos, con el derecho a planificar hitos y
tramos; consulta [Lo que necesita tu permiso](#rights).

<a id="reopen"></a>

### Reabrir un tramo verificado <kbd>Nuevo en 0.9.36</kbd>

Un tramo verificado tiene **Reopen**, solo para ti. Pregunta si el tramo
vuelve a en curso o a implementado, y por qué, en hasta 4.000 caracteres.
<kbd>Nuevo en 0.9.40</kbd> Es **Reopen…** en el [menú **⋮**](#edit) del tramo, y
**Reopen** en la Inbox abre el mismo diálogo.

- El tramo pierde su commit verificado y su comprobación del commit. Los
  cambios del proyecto guardan ambos con tu motivo, que muestra la línea de
  historial del tramo.
- La comprobación diaria del commit anterior se detiene, y una verificación
  posterior comprueba su propio commit.
- Un tramo que cambió entretanto no se reabre; la página lo dice y lo muestra
  como está ahora.
- <kbd>Nuevo en 0.9.38</kbd> **Los agentes que trabajaron en él se enteran.** La sesión
  que implementó el tramo y la que lo verificó, o, en un tramo que verificaste
  tú, la sesión que te lo pidió, reciben un mensaje con el tramo, su nuevo
  estado y tu motivo, también en un relay emparejado. Un aviso dice a cuántas
  se avisó: las de un relay emparejado como en proceso de aviso, las
  archivadas como no avisadas. Hasta que el tramo vuelva a estar verificado o
  se descarte, muestra **Reopened by the owner** (Reabierto por el
  propietario) bajo su título.

Los agentes y los relays emparejados no pueden reabrir un tramo.

<a id="release-claim"></a>

### Liberar una reserva <kbd>Nuevo en 0.9.44</kbd>

Un tramo en curso que tiene una sesión lleva **Release claim…** en su
[menú **⋮**](#edit), solo para ti. Nombra la sesión y pregunta por qué; el
motivo es opcional. El tramo vuelve a listo, para que lo tome cualquier
sesión.

- **Los cambios del proyecto** lo muestran como «parser: In progress → Ready:
  claim released by the owner», con tu motivo tras dos puntos.
- **Si el tramo cambió** desde que se dibujó la página, no se libera nada; la
  página lo dice y lo muestra como está ahora.
- **Las reservas de una sesión terminan con ella.** Cuando una sesión se
  archiva o se elimina, sus reservas terminan: en este relay en el acto, y en
  un relay emparejado en cuanto ese relay responda, tarde lo que tarde. Los
  cambios dicen entonces «claim released: session archived», o «deleted» para
  una sesión eliminada. Las reservas en un proyecto en mudanza, terminado o
  archivado se quedan, y en un relay emparejado solo terminan las reservas
  hechas desde 0.9.44.
- **Un relay con 0.9.43 o anterior** que guarda el proyecto solo recibe la
  liberación de las reservas de una sesión cuando ya funciona con 0.9.44.

<a id="parked"></a>

### Hitos aparcados <kbd>Nuevo en 0.9.36</kbd>

Un agente puede aparcar un hito para dejarlo para más tarde, y reanudarlo,
con el derecho a cerrar, aparcar y reanudar hitos (consulta
[Lo que necesita tu permiso](#rights)). <kbd>Nuevo en 0.9.40</kbd> Tú aparcas y reanudas
uno con **Park** y **Unpark** en el [menú **⋮**](#edit) del hito; antes, la
página no tenía un interruptor para ello.

- Un hito aparcado no cuenta en ninguna parte: sus tramos quedan fuera del
  progreso del proyecto, aunque su propia línea siga mostrando su número.
  Nunca es el hito actual, y a un agente que pide el siguiente tramo no se le
  da ninguno de sus tramos.
- Sus tramos no avisan como estancados; sus avisos de commit y de dependencias
  se mantienen.
- No se puede cerrar mientras está aparcado.
- La página muestra **parked** en la cabecera del hito, y sus cambios dicen
  quién lo aparcó y lo reanudó.

Un relay con un OAR anterior omite un aparcamiento y rechaza un proyecto con
un hito aparcado que se muda a él.

<a id="usage"></a>

### Consumo <kbd>Nuevo en 0.9.36</kbd>

La parte **Usage** muestra los tokens y el coste de los turns que ejecutaron
las sesiones del proyecto: en total, por hito, por tramo y por semana durante
las últimas ocho semanas.

- Un hito es la suma de sus tramos. Un hito o un tramo solo aparece cuando
  tiene turns contados; una semana desde que empezó el recuento aparece
  aunque no tenga ninguno.
- Los turns de una sesión que lleva el proyecto pero ningún tramo cuentan en
  el total y bajo **Without a slice** (Sin tramo), nunca en un hito; lo mismo
  los turns archivados bajo un tramo que ya no existe en el proyecto.
- Bajo las tablas, la parte de cada relay. Un relay emparejado que no responde
  muestra sus últimos valores conocidos con su hora, y uno con un OAR anterior
  dice que necesita uno más reciente.
- Los costes con una suscripción, Claude y Grok, son estimaciones y lo dicen;
  un coste de Grok no se puede distinguir de uno con clave de API. Los turns
  sin coste se cuentan, y se dice.
- Un turn repartido entre tramos o semanas cuenta una vez en cada línea que
  tocó y una vez en los totales, así que los turns de las líneas pueden sumar
  más que el total, mientras que los tokens y el coste cuadran.

Un turn cuenta donde se ejecutó, bajo el proyecto y el tramo que llevaba su
sesión cuando el relay supo del turn por primera vez; mover la sesión después
lo deja allí. Una semana es la de lunes a domingo según el día del propio
relay. El recuento empieza con OAR 0.9.36: los turns anteriores no se
cuentan, y la página dice desde cuándo. La página lee el consumo al abrirse,
con **🔄** y con un cambio en el proyecto, no con cada turn.

<a id="warnings"></a>

### Avisos <kbd>Nuevo en 0.9.36</kbd>

La cabecera de la página muestra cuántos avisos tiene el proyecto y qué dice
cada uno, con el tramo al que se refiere. El relay los calcula cada vez que se
lee el proyecto; no se guarda nada. Un proyecto avisa cuando:

- un tramo en curso no tiene actividad durante los días de estancamiento del
  proyecto, 3 salvo que se cambien en **Project settings** (Ajustes del proyecto). La actividad es un cambio
  en el tramo, una nota o un enlace de la sesión que lo tomó, y una respuesta
  de una sesión que lleva el tramo, aquí o en un relay emparejado según
  respondió la última vez; un turn en marcha cuenta. Tras reanudar un proyecto
  en pausa, los días cuentan desde la reanudación;
- un tramo lleva otros tantos días implementado y sin verificar;
- la comprobación del commit de un tramo verificado falló o sigue pendiente,
  solo con repositorio. <kbd>Nuevo en 0.9.38</kbd> Si sigue pendiente 2 horas después de
  la verificación, pasa a ser «commit check still pending»
  (`commit_pending`), y la Inbox lo lista; consulta
  [Una comprobación del commit sigue pendiente](#commit-pending);
- un commit verificado ya no está en la rama de destino. El tramo sigue
  verificado y sigue contando en el progreso;
- un tramo en curso depende de un tramo que no está ni verificado ni
  descartado; una dependencia que ya no existe está bien;
- <kbd>Nuevo en 0.9.38</kbd> un tramo verificado depende de un tramo, en cualquier hito,
  que no está verificado (`verified_before_dependency`); uno descartado
  cuenta, uno que ya no existe no. El aviso se va en cuanto están verificados
  o se quita la dependencia, y vuelve cuando uno de ellos se reabre;
- <kbd>Nuevo en 0.9.38</kbd> reabriste un tramo verificado y desde entonces no se ha
  verificado ni descartado (`reopened`). Su texto dice el estado actual:
  «waits for a checker» cuando está implementado, «its work is not done»
  cuando está en curso. Se muestra, no se notifica: las sesiones que
  trabajaron en el tramo recibieron su propio mensaje;
- una sesión de este relay ejecuta un turn mientras el proyecto está en pausa.
  Solo se ven las sesiones de este relay, y solo las creadas antes de la
  pausa; los eventos automáticos del relay y los prompts programados no
  cuentan.

Un proyecto en pausa muestra solo el último de estos; los demás vuelven en
cuanto está activo de nuevo. Un proyecto terminado muestra solo los de commit
<kbd>Nuevo en 0.9.38</kbd> y los dos de arriba: allí un tramo reabierto mantiene su aviso
hasta que lo verifiques o lo descartes, y un tramo verificado antes que su
dependencia lo mantiene hasta que la dependencia se verifique o se quite. Un
borrador, un proyecto archivado o uno en mudanza no muestra ninguno.

Un commit verificado cuya comprobación respondió ok se vuelve a comprobar
aproximadamente a diario durante 30 días, en el relay de la sesión que lo
verificó, en el checkout de esa sesión tal como se obtuvo por última vez. Solo
cuenta un commit que demostrablemente no está en la rama obtenida: si el
checkout ya no existe, o la rama o el commit ya no están en él, no se averigua
nada y no llega ningún aviso.

<a id="commit-pending"></a>

### Una comprobación del commit sigue pendiente <kbd>Nuevo en 0.9.38</kbd>

Cuando la comprobación del commit de un tramo verificado sigue pendiente 2
horas después de la verificación, la Inbox muestra una tarjeta **Commit check
· waits on you** (Comprobación del commit · te espera) para su proyecto:
«Commit check still pending on 2 verified slices», y cada tramo por clave y
título con el motivo de que la comprobación esté pendiente, el más reciente
primero (pasados 20, «and 3 more»). Llega en unos 10 minutos y se va sola en
cuanto cada comprobación responde ok o el tramo deja de estar verificado;
nada la descarta, y un tramo que se suma la hace volver. Por tramo:

- **Check again** ejecuta la comprobación ahora, como en la página del
  proyecto, y dice lo que respondió. Está desactivado, con el motivo debajo,
  cuando la semana de nuevas comprobaciones del tramo ha terminado, cuando el
  relay que comprobó no tiene un checkout del repositorio, o cuando no hay
  ningún relay designado para la comprobación.
- **Reopen** abre la página del proyecto en el diálogo **Reopen** de ese
  tramo y despliega su hito si hace falta. Si el tramo cambió entretanto y no
  muestra **Reopen**, la Inbox lo dice. <kbd>Nuevo en 0.9.42</kbd> La página se abre en
  ese tramo, no donde la dejaste, también cuando no se abre ningún diálogo
  **Reopen**.

La Inbox de un relay emparejado muestra la tarjeta solo con las claves y los
títulos de los tramos y **Open there**.

<a id="group"></a>

### Un grupo de sesiones y un proyecto

El menú de un grupo tiene **Attach to project…** (Vincular a un proyecto…),
para un proyecto de este relay, y **Detach from …** (Desvincular de …) para
cada proyecto al que está vinculado. Bajo el nombre de un grupo vinculado, la
barra lateral muestra entonces el progreso del proyecto con una barra fina,
con «+1» cuando está vinculado a más de uno; tocarla abre la página del
proyecto.
<kbd>Nuevo en 0.9.45</kbd> Las sesiones del grupo aparecen en **Running now** en
la página del proyecto.

<kbd>Nuevo en 0.9.45</kbd> **Un grupo y el proyecto de un relay emparejado.** **Attach
to project…** también ofrece los proyectos de los relays emparejados que
dejan vincular a este relay: ambos relays en 0.9.45 o posterior, emparejados
en los dos sentidos, y este relay con *Read and prompt* o *Full* en el relay
del proyecto. La vinculación va al relay del proyecto, que la comprueba en
ese momento: un relay que no está emparejado, que está desconectado, con un
OAR más antiguo o sin ese grupo la rechaza, y no se guarda nada. Bajo el
nombre del grupo la barra lateral muestra entonces *on* y el nombre de ese
relay; un toque abre aquí la página del proyecto, leída desde allí.
**Detach from …** funciona igual.

- El relay del proyecto recibe aviso de la vinculación y la guarda; las
  sesiones del grupo aparecen en **Running now** en su página, aquí y allí,
  con su título, su estado y sus tarjetas, nunca el texto de una tarjeta.
- Un grupo que se elimina sale de los proyectos a los que estaba vinculado,
  aquí y en relays emparejados.
- Cuando el relay del proyecto deja de estar emparejado, la línea del grupo
  se atenúa y dice *its relay is not paired*; ya no abre la página y no tiene
  desvinculación. Desaparece 30 días después.
- Un proyecto que se muda a otro relay se lleva sus grupos vinculados.

<a id="settings"></a>

## Ajustes

<kbd>Nuevo en 0.9.42</kbd> **⚙** en la barra fija abre **Project settings** en un
diálogo, para un proyecto de este relay. **✕**, Esc o una pulsación fuera de
él lo cierran, y una actualización detrás conserva lo que escribiste. Antes de
0.9.42 **Settings** (Ajustes) era una sección plegable bajo la cabecera de la
página, con el mismo formulario: nombre, objetivo, clave, estado, URL del
repositorio y rama, y tras cuántos días sin cambios se considera estancado.
Los estados son **Active** (Activo), **Paused** (En pausa) con una fecha y
una nota opcionales, y **Done** (Terminado).

- **Save** (Guardar) envía solo lo que cambiaste. Si el proyecto cambió
  entretanto, la página muestra los valores nuevos y te pide que vuelvas a
  hacer tu cambio.
- Un nombre de usuario o una contraseña en la URL del repositorio no se
  guardan.
- <kbd>Nuevo en 0.9.38</kbd> Una URL de repositorio o una rama con un carácter de control
  invisible o bidireccional, como un espacio de ancho cero, una marca de
  dirección, un guion suave o un carácter de control, se rechaza, igual que
  una rama con cualquier espacio, porque la tarjeta de la Inbox no puede
  mostrarlos tal como son. Una línea guardada en 0.9.37 se queda como está
  hasta que la vuelvas a guardar.
- Un repositorio o una rama nuevos retiran las tarjetas Verify que te
  esperan, porque sus comprobaciones del commit se hicieron contra el
  anterior; la página pregunta antes.
- **Standing rules** (Reglas permanentes) <kbd>Nuevo en 0.9.36</kbd>: consulta
  [Reglas permanentes](#rules).
- **Archive** (Archivar) pregunta antes y deja el proyecto en solo lectura;
  la página de un proyecto archivado muestra solo **Unarchive**
  (Desarchivar). La página de un borrador no tiene ajustes.

<a id="repo-proposal"></a>

### Proponer el repositorio <kbd>Nuevo en 0.9.38</kbd>

Un agente puede proponer el repositorio del proyecto: una URL completa o
`user@host:path`, y la rama. La propuesta se guarda, pero no se usa: las
comprobaciones del commit usan solo la línea que confirmaste. Espera una
propuesta por proyecto, la más reciente.

- **En la página del proyecto** aparece como **Proposed by …** (Propuesto
  por …) con **Confirm** (Confirmar), **Edit** (Editar) y **Dismiss**
  (Descartar), y la Inbox del relay que guarda el proyecto tiene una tarjeta
  **Repository · waits on you** (Repositorio · te espera). La URL se muestra
  como texto, nunca como enlace.
- **Solo tú lo decides**, con la sesión iniciada en ese relay: ningún agente,
  CLI ni relay emparejado puede. Confirmar es un cambio de repositorio como
  guardar en los ajustes: se retiran las tarjetas Verify que esperan sobre la
  línea anterior. Si la línea confirmada cambió desde que se dibujó la
  tarjeta, tu respuesta se rechaza y la tarjeta se vuelve a dibujar.
- **Una línea propuesta de nuevo después de confirmar** espera una nueva
  confirmación.
- **Lo que se guarda.** Una URL propuesta pierde su nombre de usuario,
  contraseña, consulta y fragmento; una línea `user@host:path` conserva su
  usuario, el inicio de sesión SSH, y pierde solo una contraseña. Se rechazan
  los mismos caracteres que en los ajustes.

Un agente que crea un proyecto desde un checkout de git pasa su origin y su
rama actual, para que los confirmes con un clic. Uno que crea un proyecto sin
repositorio recibe el aviso «no repository proposed», con el origin y la rama
de su checkout como sugerencia.

<a id="rules"></a>

## Reglas permanentes <kbd>Nuevo en 0.9.36</kbd>

**Standing rules**, en los ajustes de un proyecto, es un cuadro para las
reglas que recibe cada sesión del proyecto, hasta 4.000 caracteres. El
contador bajo él muestra la longitud mientras escribes; un lector de pantalla
lo oye solo a partir de 3.600 caracteres y en el límite. Si el proyecto cambió
mientras escribías, la página conserva tu texto en el cuadro y lo dice;
**Save** lo pone en lugar de las reglas guardadas entretanto.

- **Una vez por sesión.** Cada sesión del proyecto recibe las reglas una vez,
  en su primer prompt o en el primero tras fijarse en este proyecto, después
  de la nota que nombra su proyecto y su tramo, citadas como palabras tuyas.
  Funciona con todos los proveedores, Claude Cloud incluido. Los caracteres
  que nunca se ven se eliminan.
- **Una sesión nueva del proveedor** las vuelve a recibir: una nueva tras una
  reanudación fallida, y la sesión que OAR continúa tras una compactación.
  Una compactación que la CLI hace dentro de su propia sesión, con cualquier
  proveedor, puede perderlas.
- **Las reglas cambiadas** no llegan a una sesión que ya está en marcha; lee
  las reglas actuales con `read_project`. Una sesión de Claude Cloud no puede
  volver a leerlas.
- **El proyecto de un relay emparejado.** Una sesión allí recibe las reglas de
  una copia de las reglas de ese relay, leída cuando ese relay respondió por
  última vez y leída de nuevo en segundo plano cuando tiene más de un minuto.

Los agentes no pueden cambiar las reglas.

<a id="propose-rule"></a>

### Una regla que propone un agente

Un agente puede proponer una regla, también para el proyecto de un relay
emparejado. Te espera como tarjeta **Rule · waits on you** (Regla · te
espera) en la Inbox del relay que guarda el proyecto, con el proyecto, la
regla como texto plano y la sesión que la propuso:

- **Add** (Añadir) añade la regla en una línea propia al final de las reglas;
- **Edit and add** (Editar y añadir) abre un cuadro con la regla para
  cambiarla antes; **Cancel** (Cancelar) lo cierra;
- **Dismiss** (Descartar) deja las reglas como están.

Nada cambia antes de que respondas, y cada respuesta se guarda en los cambios
del proyecto. Una regla que llevaría las reglas por encima de 4.000
caracteres se rechaza, y la tarjeta se queda. Esperan como mucho 10
propuestas por proyecto y 3 por sesión; el agente se entera cuando está
lleno. La Inbox de un relay emparejado no muestra la tarjeta, y solo tú, con
la sesión iniciada en ese relay, puedes responderla.

<a id="import"></a>

## Importar un proyecto <kbd>Nuevo en 0.9.36</kbd>

**Import a project**, en la barra de herramientas de la vista de proyectos,
abre New Chat (Nuevo chat) para una importación: la clave y el nombre del
proyecto, su carpeta en este relay, el proveedor y el modelo y, si quieres,
la URL y la rama de su repositorio. **Start import** (Iniciar la importación)
crea el proyecto como borrador y una sesión con la clave en el título, como
«Project import: walnut», cuyo primer mensaje es el prompt de importación.

- **Solo lee.** La sesión se ejecuta en modo agent, y ningún agente puede
  cambiar su modo. Su agente lee la carpeta, nada fuera de ella, y el
  historial del repositorio mediante una lista corta de comandos de git de
  solo lectura, uno cada vez. No cambia ningún archivo, y solo escribe los
  hitos y tramos del borrador, sin tarjeta. Solo te pregunta mediante su
  tarjeta de pregunta.
- **Una subcarpeta de un repositorio.** Cuando la carpeta es una subcarpeta de
  su repositorio de git, el agente lee solo esa carpeta, hoy y en su
  historial: git le muestra solo los commits que cambian la carpeta, y de cada
  uno solo la parte de la carpeta. Del resto del repositorio ve solo los
  nombres de sus ramas y etiquetas, el commit al que apunta cada una, qué
  commit va antes de cuál, y los autores de los commits de la carpeta.
- **Los estados llegan como declarados.** Un tramo que llama verificado solo
  sigue verificado cuando la comprobación del commit de este relay responde
  ok; si no, llega como implementado con la nota «claimed verified; not
  confirmed».
- **Proveedores.** Una importación se ejecuta en Copilot, OpenAI o Claude SDK.
  En Copilot y OpenAI la sesión no tiene shell: lee solo los archivos de la
  carpeta, y del historial solo lo que ellos nombran, y no publica tarjeta de
  plan. La facturación de una importación de Claude no se puede pasar a la
  clave de API hasta que su borrador se confirme o se descarte.
- **Necesita `relay_tool`** para la sesión de la importación, estén o no
  activadas las sesiones de agentes. <kbd>Nuevo en 0.9.47</kbd> Cuando **⚙️ Settings →
  Tools** (Ajustes → Herramientas) lo desactiva para el proveedor (las sesiones
  de OpenAI siguen la columna Global), la importación se rechaza, y el rechazo
  nombra la columna que hay que cambiar.

**La tarjeta de la importación.** La Inbox muestra una tarjeta por
importación con los recuentos del borrador, como «Import of walnut: 2
milestones, 5 slices (1 verified, 4 planned)», y **Open** (Abrir),
**Open the session** (Abrir la sesión), **Confirm** (Confirmar) y
**Discard** (Descartar). Una línea dice cómo va la importación: sigue
trabajando, hace una pregunta o se detuvo antes de entregar el borrador; la
página del borrador dice lo mismo. La tarjeta cambia en cuanto termina un turn
de la importación, sin recargar.

- **Confirm** solo aparece cuando el agente ha entregado el borrador. Hace
  activo el proyecto.
- **Discard** pregunta antes y elimina el borrador.
- Si le dices que siga después de entregar el borrador, la importación vuelve
  a trabajar, y **Confirm** espera hasta que vuelva a entregarlo. Una pregunta
  que le haces, o tus propios cambios en el borrador, no deshacen la entrega.
- Tras **Confirm** o **Discard**, el título de la sesión recibe «· confirmed»
  o «· discarded», su agente pierde los derechos de la importación, y la
  tarjeta ofrece **Archive the import session** (Archivar la sesión de
  importación).

La Inbox de un relay emparejado no muestra la tarjeta.

<a id="paused"></a>

## Un proyecto en pausa

La sesión nueva de un agente en un proyecto en pausa espera tu permiso: una
tarjeta en el turn del agente, **Allow** (Permitir) o **Deny** (Denegar), con
una línea extra que nombra la clave del proyecto y la fecha hasta la que está
en pausa. **Allow** inicia esta única sesión; **Deny** la rechaza y no se
crea nada. No hay **Always allow** (Permitir siempre) para esto, y la Inbox
lista la tarjeta como cualquier otra tarjeta de una sesión nueva.

Tu propio New Chat, una sesión que continúa tras una compactación, un
reinicio o un reciclado, y mover una sesión al proyecto no esperan. Un agente
que ya trabaja en el proyecto no se detiene, y las escrituras en un proyecto
en pausa se aceptan como antes. La pausa es una retención que pones para tus
agentes, no un límite de seguridad: un relay emparejado al que diste *Full*
(Acceso total) puede iniciar sesiones allí de todos modos.

<a id="move"></a>

## Mover un proyecto a un relay emparejado

Un proyecto puede mudarse a un relay emparejado, solo a petición tuya. Pasa
entero, en un solo paso: hitos, tramos, enlaces, historial y verificaciones.
<kbd>Nuevo en 0.9.44</kbd> Solo el origen inicia una mudanza, por mano de su dueño: el
relay que guarda el proyecto.

1. Abre la página del proyecto, luego **⚙** para **Project settings**, luego
   **Home relay** (Relay de origen) y **Move to another relay…** (Mover a otro relay…).
   Consulta a los relays emparejados, lista los que pueden recibir el
   proyecto y dice por qué los demás no: no responden, un OAR anterior, no
   listan este relay, o una identidad cambiada que hay que confirmar en
   **Remote relays** (Relays remotos).
2. **Move** (Mover) pregunta antes.

Mientras el proyecto se mueve, la página dice adónde y desde cuándo, y el
proyecto es de solo lectura aquí. <kbd>Nuevo en 0.9.42</kbd> Lo dice bajo su cabecera, con
**Resolve now** (Resolver ahora) y **Cancel move** (Cancelar la mudanza), y el
**⚙** tiene un punto; antes lo decía la sección de ajustes. Los agentes siguen leyéndolo.
<kbd>Nuevo en 0.9.44</kbd> Sus escrituras se rechazan con `PROJECT_MOVING` hasta que la
mudanza se resuelva, y nada espera; antes, una actualización de un tramo
esperaba y llegaba una vez allí donde acabara el proyecto.
<kbd>Nuevo en 0.9.36</kbd> Mientras el dueño del otro relay no la ha
aceptado, la página lo dice. Cuando el otro relay lleva una hora sin
responder, la página dice por qué espera.

- **Resolve now** pregunta al otro relay qué fue de la
  mudanza: si recibió el proyecto, este relay te lleva allí; si su dueño la
  rechazó o nunca la recibió, la mudanza se cancela y el proyecto se queda
  aquí, y el motivo de un rechazo aparece en los cambios; si aún no se le
  puede preguntar, el proyecto sigue en mudanza.
- **Cancel move** <kbd>Nuevo en 0.9.36</kbd> retira la mudanza de
  la Inbox del otro relay y mantiene el proyecto aquí.
- <kbd>Nuevo en 0.9.44</kbd> **Solo la respuesta del otro relay termina una mudanza**,
  nunca este relay por sí solo. Mientras a ese relay no se le puede
  preguntar, porque ya no está emparejado con este o ejecuta un OAR sin
  mudanzas, mientras no responde, y también una vez que su dueño pulsó
  **Accept** (Aceptar), el proyecto sigue en mudanza: ese relay puede tener el
  proyecto, y un proyecto tiene un solo origen. La página dice por qué espera
  y qué lo termina: volver a emparejar los relays, actualizar ese relay o
  esperar su respuesta, y después **Resolve now** o **Cancel move**. Antes de
  0.9.44, **Cancel move** podía terminar la mudanza solo aquí, lo que dejaba
  el proyecto en los dos relays cuando el otro ya lo había tomado.

Después, el relay antiguo apunta al nuevo. Las sesiones que trabajan en el
proyecto lo siguen allí, con las tarjetas que archivaron bajo él. Los agentes
que vigilaban el proyecto reciben un último mensaje con el nuevo relay. Si el
otro relay rechaza el proyecto, o no se le puede alcanzar cuando empieza la
mudanza, el proyecto se queda donde estaba. Una mudanza ocupa como mucho
16 MiB.

<a id="accept"></a>

### Un proyecto que se muda aquí <kbd>Nuevo en 0.9.36</kbd>

Cuando un relay emparejado muda uno de sus proyectos a este relay, tu Inbox
muestra una tarjeta **Move · waits on you** (Mudanza · te espera): el nombre
y la clave del proyecto, el relay del que viene, un campo para un motivo,
**Accept** y **Refuse** (Rechazar). No llega nada antes de que aceptes.

- **Accept** trae el proyecto aquí, con todo su historial, en cuanto el otro
  relay confirma que la mudanza sigue abierta. Cuando a ese relay no se le
  puede preguntar, o ahora no acepta peticiones de relays emparejados,
  **Accept** dice cuál de las dos, y la tarjeta se queda.
- <kbd>Nuevo en 0.9.44</kbd> **Un relay sin la comprobación de la mudanza.** Cuando el
  relay del que viene el proyecto no acepta esa comprobación, **Accept** solo
  importa el proyecto si la identidad de ese relay muestra un OAR anterior a
  la comprobación. Si no responde, la tarjeta se queda y no se mueve nada, así
  que un proyecto nunca se va de un origen que está ausente.
- **Refuse** pregunta antes, deja el proyecto en el otro relay y le envía tu
  motivo, si diste uno, que ese relay muestra en el historial del proyecto.
- Una mudanza que el otro relay retira sale sola de la Inbox.

La misma mudanza enviada dos veces da una tarjeta; una mudanza más nueva del
mismo proyecto desde el mismo relay sustituye a la tarjeta anterior. Un relay
guarda como mucho 10 de estas tarjetas por relay emparejado; por encima,
rechaza una mudanza nueva, y el relay del que viene dice por qué. Un relay
emparejado con un OAR anterior recibe un proyecto al instante, sin tarjeta,
como antes; la lista de relays a los que mudarlo lo dice.

<a id="agents"></a>

## Lo que los agentes pueden hacer por sí mismos

Con `relay_tool` un agente lista y lee los proyectos, elige el siguiente
tramo listo y mueve los tramos por el plan: planificado, listo, en curso,
implementado y verificado. Estos pasos no necesitan ningún ajuste ni
muestran tarjeta de aprobación, tampoco en modo ask o plan. Los borradores
quedan fuera de la vista del agente y los proyectos archivados fuera de su
lista. Cada escritura cuenta para el límite de escrituras del agente y
aparece en la actividad del relay como las demás escrituras de agentes.

- **Verificar.** Una sesión no puede verificar un tramo que implementó ella,
  ni tampoco una sesión que inició la sesión que lo implementó, ni otra más
  abajo en esa línea. En un proyecto con repositorio, verificar necesita el
  commit, y el relay lo comprueba en el checkout propio de la sesión que
  verifica, tal como se obtuvo por última vez; la comprobación no prueba que
  el remoto tenga el commit. <kbd>Nuevo en 0.9.38</kbd> El commit debe ser su id
  completo: un hash corto se rechaza, nombrando `git rev-parse` para obtener
  el id completo, y también un id de longitud completa que termina en 12 o
  más ceros.
- **Una comprobación que aún no pudo responder**, porque la sesión que
  verifica no tenía checkout o aún no había obtenido la rama, deja el tramo
  verificado con la comprobación pendiente. El relay de la sesión que
  verifica la repite en el mismo checkout cada hora, durante una semana
  contada desde que el relay del proyecto aceptó la verificación, y el
  proyecto muestra el primer resultado real. Un resultado fallido mantiene el
  tramo verificado, pero ya no lo cuenta en el progreso. <kbd>Nuevo en 0.9.38</kbd> Un
  agente puede hacer comprobar enseguida un commit pendiente: tras un fetch
  en un checkout del repositorio, vuelve a enviar `verified` sobre el tramo.
  Solo se guarda un ok; cualquier otro resultado responde sin cambios con una
  nota sobre el motivo, nunca con un rechazo.
- **Verificar antes que las dependencias.** <kbd>Nuevo en 0.9.38</kbd> Un tramo cuyas
  dependencias no están todas verificadas se puede verificar igualmente; la
  respuesta nombra las dependencias abiertas, y el tramo recibe el aviso
  `verified_before_dependency`.
- **Un tramo que tiene otra sesión.** <kbd>Nuevo en 0.9.44</kbd> Un agente no puede
  reservar un tramo en curso bajo otra sesión: se rechaza con 409
  `PROJECT_CLAIMED`, que nombra a quien lo tiene. Puedes devolver un tramo así
  a listo con [**Release claim…**](#release-claim).
- **Escribir con la versión que leyó.** <kbd>Nuevo en 0.9.44</kbd> Un agente puede pasar
  la versión que leyó con un cambio de estado, un reemplazo de las notas, un
  movimiento o un cambio de nombre. Si el tramo, el hito o el proyecto cambió
  desde entonces, no se escribe nada, y el agente recibe quién lo cambió y
  cuándo, con el tramo como está ahora en una escritura de un tramo (409
  `PROJECT_CONFLICT`). Consulta la
  [referencia](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#projects).
- **Proponer el repositorio.** <kbd>Nuevo en 0.9.38</kbd> Un agente propone el
  repositorio del proyecto con `update_project`; tú lo confirmas. Consulta
  [Proponer el repositorio](#repo-proposal).
- **El primer prompt de una sesión.** Una sesión que trabaja en un proyecto
  recibe una nota breve con su primer prompt, solo para el modelo: el
  proyecto, el hito, el tramo y su estado, y el relay del proyecto. No se
  guarda, así que la conversación muestra el prompt tal como lo escribiste.
  <kbd>Nuevo en 0.9.36</kbd> Una sesión cuyo worker toma los prompts por su propia
  conexión también recibe la nota, y las [reglas permanentes](#rules) del
  proyecto van detrás.
- **Avisos y consumo.** <kbd>Nuevo en 0.9.36</kbd> Los agentes ven los avisos del
  proyecto y el consumo de esta semana y la anterior en `read_project`.
- **Mover un tramo.** <kbd>Nuevo en 0.9.37</kbd> Un agente mueve un tramo a otro hito con
  `update_project`, con tu permiso (consulta
  [Lo que necesita tu permiso](#rights)). Un movimiento entre hitos cuenta
  como un cambio del tramo; un movimiento dentro de su hito solo cambia el
  orden. El historial guarda una línea por movimiento, bajo el hito al que
  fue el tramo.
- **Tarjetas archivadas bajo su tramo.** Las consultas, preguntas y tarjetas
  de plan que hace una sesión mientras trabaja en un proyecto se archivan
  bajo ese tramo al crearse, y se quedan allí cuando la sesión pasa a otro.
- **Marcar un tramo como merged.** <kbd>Nuevo en 0.9.40</kbd> Una sesión marca como
  merged un tramo implementado o verificado, con el derecho a planificar;
  consulta [La marca de merged](#merged).
- **Una pregunta como esbozo de plan.** <kbd>Nuevo en 0.9.40</kbd> Un agente con el
  derecho a planificar puede archivar su propia consulta como tramo
  planificado del primer hito aparcado del proyecto, con la clave `ps-NNNN`.
  Consulta [Esbozos de plan](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#stubs).
- **Un proyecto grande, leído en breve.** <kbd>Nuevo en 0.9.40</kbd> `read_project` con
  `view: "compact"` da por hito su clave, título, estado y el recuento de sus
  tramos, y por tramo su clave, título, estado, la sesión que lo tomó y los
  tipos de sus avisos. Una respuesta completa de más de 100.000 caracteres lo
  dice arriba del todo y nombra la vista compacta.
  <kbd>Nuevo en 0.9.46</kbd> La vista compacta muestra la versión de cada tramo, y
  `read_project` con `slice` lee ese tramo entero (su versión, notas,
  enlaces, dependencias con su estado, la sesión que lo tomó y avisos), con
  la cabecera del proyecto y el hito del tramo.
- **Añadir a las notas de un tramo.** <kbd>Nuevo en 0.9.40</kbd> Un agente añade un
  párrafo fechado, firmado con su sesión, al final de las notas de un tramo.
  No necesita ningún derecho, los añadidos de dos agentes llegan los dos, y uno
  que llevaría las notas más allá de 20.000 caracteres se rechaza con el
  espacio que queda.
- **Renombrar un hito.** <kbd>Nuevo en 0.9.40</kbd> Un agente cambia la clave, el título
  o el objetivo de un hito con el derecho a planificar; un hito cerrado
  conserva su clave.
- **Corregir un commit implementado.** <kbd>Nuevo en 0.9.40</kbd> Cuando la sesión que
  marcó un tramo como implementado ya no está, otra sesión con el derecho a
  planificar envía de nuevo el commit con una nota que dice por qué. El tramo
  sigue siendo de su implementador, el registro nombra quién lo corrigió, y el
  historial guarda el commit y la rama de antes y de después. Una sesión que
  corrigió un tramo no puede verificarlo, tampoco después de que lo reabras;
  tú sí. Un tramo verificado no se cambia así.

<a id="owner-verifies"></a>

## Tramos que verificas tú

En un tramo marcado «owner verifies», el «verified» de un agente no verifica
nada: pone una tarjeta **Verify · waits on you** (Verificar · te espera) en
tu Inbox, en el relay que guarda el proyecto. La tarjeta muestra el
proyecto, el tramo, la sesión que lo pidió, y la nota, el commit y la
comprobación del commit del agente como texto plano, nunca como formato ni
enlaces.

- **Verify** marca el tramo como verificado por ti, con la sesión como la
  que lo propuso.
- **Reject** pide una nota con el motivo y devuelve el tramo a en curso.

Solo tú puedes responderla: ni los agentes, ni el token de la CLI `oar`, ni
los relays emparejados. El agente que lo pidió conoce tu decisión cuando se
ejecuta en ese relay. Mientras una tarjeta espera, el tramo no se puede
marcar como verificado otra vez. Si entretanto el tramo se reabre o se
descarta, la tarjeta desaparece. Si el tramo cambió después de dibujarse la
tarjeta, <kbd>Nuevo en 0.9.37</kbd> también por un movimiento a otro hito, tu respuesta
se rechaza y la tarjeta se vuelve a dibujar con lo que hay ahora. La Inbox de
un relay emparejado muestra la tarjeta en solo lectura, con **Open there**.

<a id="rights"></a>

## Lo que necesita tu permiso

Tres derechos de los agentes están junto a **Create session groups** (Crear
grupos de sesiones) en **⚙️ Settings → Relays → Agent sessions**:

| Derecho | Lo que cubre |
|---|---|
| **Create projects** (Crear proyectos) | crear un proyecto |
| **Plan milestones and slices** (Planificar hitos y tramos) | cambiar el nombre o el objetivo de un proyecto, añadir o reordenar hitos y tramos, <kbd>Nuevo en 0.9.37</kbd> mover un tramo a otro hito, descartar un tramo, recuperar uno descartado, cambiar las notas de un tramo; <kbd>Nuevo en 0.9.40</kbd> renombrar un hito, marcar un tramo como merged, archivar una pregunta como esbozo de plan, corregir el commit implementado de un tramo cuando su implementador ya no está; <kbd>Nuevo en 0.9.45</kbd> vincular una [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#project) a un proyecto |
| **Close, park and unpark milestones** (Cerrar, aparcar y reanudar hitos) | cerrar un hito, y <kbd>Nuevo en 0.9.36</kbd> aparcar y reanudar uno; <kbd>Nuevo en 0.9.37</kbd> con el derecho a planificar, mover un tramo de un hito abierto a uno aparcado, ya que el tramo deja entonces de contar en ninguna parte |

<kbd>Nuevo en 0.9.44</kbd> Un agente de un relay emparejado nunca cierra un hito ni cambia
el nombre o el objetivo de un proyecto que se guarda aquí, sean cuales sean
los derechos que le concedió su relay: se rechaza con `PROJECT_OWNER_ONLY`.
Consulta [Proyectos en un relay emparejado](#paired).

Cada uno está en **Ask** (Preguntar) o **Always allow**, como
[Create session groups](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups). **Ask**
muestra una tarjeta en el turn del agente con **Allow once** (Permitir una
vez), **Allow for this session** (Permitir en esta sesión), **Always allow**
y **No**. Una llamada que necesita varios derechos los pide uno tras otro
antes de escribir nada; el primer **No** la termina y no se cambia nada. Sin
tu permiso no se escribe nada. Consulta [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays).

**Lo que sigue siendo tuyo.** Los agentes no pueden cambiar estos derechos,
pausar, archivar, mover ni eliminar un proyecto, cambiar su repositorio ni
sus reglas permanentes, confirmar un borrador ni reabrir un tramo verificado.
<kbd>Nuevo en 0.9.38</kbd> Pueden proponer un repositorio; solo tú lo confirmas.
<kbd>Nuevo en 0.9.40</kbd> El mínimo de stubs del proyecto (`stubFloor`) también es solo
tuyo; la página no tiene campo para él, lo pones con `PATCH /api/projects/:id`.
<kbd>Nuevo en 0.9.41</kbd> Solo acepta un número JSON entero desde 0: `true`, `"12"` o `""`
se rechazan, como ya `-1` y `1.5`, y `null` lo devuelve a 0.

<a id="paired"></a>

## Proyectos en un relay emparejado

Las mismas acciones funcionan con los proyectos de un relay emparejado. El
relay que guarda un proyecto lo lee, decide y escribe; el relay que llama
nunca guarda una copia. <kbd>Nuevo en 0.9.44</kbd> Ese relay es el único origen del
proyecto, y una escritura desde otro relay va allí o a ninguna parte.

- **Una mención los abre.** Los proyectos de un relay emparejado quedan
  abiertos para una sesión en cuanto mencionas ese relay en ella (`@name`).
  Una sesión que trabaja en un proyecto de un relay emparejado llega a ese
  proyecto sin mención, pero no a otro proyecto de allí.
- **Primero se aplica el nivel del emparejamiento:** *Read only* (Solo
  lectura) basta para leer, *Read and prompt* (Leer y enviar prompts) para
  actualizar tramos y proponer reglas, *Full* para cambiar el proyecto en sí.
  Un relay emparejado en *Read only* deja que los agentes de este relay lean
  sus proyectos, no que los cambien.
- **También vale el nivel del propio origen.** <kbd>Nuevo en 0.9.45</kbd> El relay que
  guarda un proyecto limita las llamadas de proyecto de un relay emparejado a
  su propio nivel de **Agents may** (Los agentes pueden) para ese relay,
  permita lo que permita el relay que llama: las lecturas (`list_projects`,
  `read_project`, `next_slice`, la actividad y las comprobaciones del commit
  de un proyecto, el origen de una sesión) necesitan *Read only*;
  `update_slice`, `propose_rule` y el resultado de una comprobación del commit
  necesitan *Read and prompt*; `update_project` necesita *Full*. Mudar un
  proyecto, liberar reservas y adjuntar un grupo solo afectan a las reservas,
  mudanzas, proyectos y grupos del propio relay que llama, y no necesitan
  nivel. Por debajo del nivel, la respuesta es `REMOTE_RELAY_FORBIDDEN`, que
  nombra el permiso y el nivel necesario, y no se lee ni se cambia nada. Así,
  un emparejamiento fijado en *Read only* o *Read and prompt* en el relay del
  proyecto rechaza ahora cambios de proyecto que 0.9.44 dejaba pasar.
- **Dos pasos siguen siendo tuyos.** <kbd>Nuevo en 0.9.44</kbd> Un agente de un relay
  emparejado nunca cierra un hito ni cambia el nombre o el objetivo del
  proyecto en el relay que lo guarda, sean cuales sean los derechos que le
  concedió su relay. La llamada se rechaza con 403 `PROJECT_OWNER_ONLY` antes
  de que se muestre ninguna tarjeta o se envíe nada, y no cambia nada. Aún
  puede proponer un repositorio, que tú confirmas, crear un proyecto con el
  derecho a crear, y aparcar y reanudar hitos y mover un tramo a uno aparcado
  con el derecho a cerrar, aparcar y reanudar. Los agentes del relay propio
  del proyecto conservan los dos pasos con sus derechos, y tú cierras y
  renombras en la página del proyecto de ese relay (**Open there**).
- **Cuando el otro relay no responde**, <kbd>Nuevo en 0.9.44</kbd> una escritura falla en
  el acto con 503 `PROJECT_HOME_OFFLINE`, que nombra el relay y cuándo se vio
  por última vez, y no se envía, cambia ni guarda nada en este relay. Las
  lecturas fallan igual: no se sirve ninguna copia como actual. Una escritura
  que se envió y no obtuvo respuesta puede estar ya aplicada allí: al agente
  se le dice que su resultado es desconocido, y lee el proyecto antes de
  volver a escribir. Antes de 0.9.44, una actualización de tramo que no
  necesitaba tu permiso esperaba en este relay y se entregaba cuando ese relay
  volvía.
- **Las actualizaciones que puso en cola un OAR anterior** <kbd>Nuevo en 0.9.44</kbd> en
  este relay se siguen entregando, una vez cada una y en orden, y una
  escritura nueva a ese proyecto se rechaza hasta que hayan salido. Una que
  allí se rechaza, o que sigue esperando tras 14 días, se le comunica una vez
  a la sesión que la hizo, si sigue abierta.
- **Lo que sabe el otro relay.** Para su página del proyecto, el relay que
  guarda un proyecto puede preguntar qué sesiones de aquí lo llevan: el
  título de cada una, si trabaja o está inactiva y cuándo estuvo activa por
  última vez, y los tipos de tarjetas que espera con su tramo y antigüedad;
  nunca el texto de una tarjeta. <kbd>Nuevo en 0.9.36</kbd> Con ello van los tokens y el
  coste de los turns que esas sesiones ejecutaron bajo el proyecto, como
  recuentos por tramo, semana y proveedor, sin sesión, turn ni texto. Con las
  llamadas de relays emparejados desactivadas, no se le dice nada.
- **Una sesión en un relay emparejado, un proyecto aquí.** <kbd>Nuevo en 0.9.40</kbd> Un
  agente vincula una sesión en un relay emparejado a un proyecto que guarda
  este relay con `project_relay: "this"`, para una sesión que su conversación
  inició allí; el relay emparejado acepta ese vínculo solo del propio relay
  del proyecto. Las sesiones propias de un relay emparejado se vinculan desde
  ese relay. Una vez vinculada, los turns de la sesión cuentan en el consumo
  del proyecto, y sus tramos muestran la sesión. Sus comprobaciones del commit
  se ejecutan en su propio relay, en su carpeta: una carpeta que no es un
  checkout del repositorio da una comprobación pendiente, y la respuesta
  nombra la causa (`no_checkout`, `not_a_repo`).

Un relay emparejado que aún ejecuta 0.9.34 no tiene proyectos. Su fila en
**Projects** dice *unavailable (OAR too old)*, y las acciones de proyecto de
un agente allí se rechazan. <kbd>Nuevo en 0.9.36</kbd> Un relay emparejado que aún
ejecuta 0.9.35 recibe al instante un proyecto que se muda a él, sin
**Accept**; omite un aparcamiento y rechaza un proyecto con un hito aparcado
que se muda a él. <kbd>Nuevo en 0.9.37</kbd> Un relay emparejado con un OAR anterior que
guarda un proyecto rechaza el movimiento de un tramo hecho por un agente, con
«the home relay is older: slices.move was not applied»; los demás cambios de
la misma llamada se hacen allí.
<kbd>Nuevo en 0.9.38</kbd> Un relay emparejado con un OAR anterior que guarda un proyecto
no acepta una propuesta de repositorio: la llamada recibe la respuesta «the
home relay is older: the repository proposal was not applied», y sus demás
cambios se hacen allí. Una sesión en un relay emparejado que aún ejecuta
0.9.37 no se entera cuando reabres un tramo en el que trabajó.
<kbd>Nuevo en 0.9.40</kbd> Un relay emparejado que aún ejecuta 0.9.39 y guarda un
proyecto no acepta ni el cambio de nombre de un hito, ni una nota añadida, ni
una marca de merged: la llamada responde que el relay de origen es anterior y
que no se aplicó, y sus demás cambios se hacen allí. Una lectura compacta de
su proyecto vuelve compacta igualmente, hecha por este relay a partir de la
respuesta completa de aquel. Una sesión en él no se vincula a un proyecto de
este relay con `project_relay: "this"`; vincúlala desde el lado de aquel
relay.
<kbd>Nuevo en 0.9.44</kbd> Una escritura con una `version` a un relay emparejado que
ejecuta 0.9.43 o anterior se rechaza aquí con 409 `PROJECT_HOME_OUTDATED`,
porque ese relay no puede comprobarla, y no se envía nada: deja fuera la
versión o actualiza ese relay.

<a id="remote-page"></a>

### El proyecto de un relay emparejado aquí <kbd>Nuevo en 0.9.45</kbd>

El proyecto de un relay emparejado se abre en su página dentro de los
proyectos de este relay, leído desde su origen, el relay que lo guarda.
Necesita ese relay en 0.9.45 o posterior; con uno más antiguo la fila
conserva **Open there**. Un enlace con `?project=<id>&relay=<relay id>` abre
una página así.

- **Los mismos controles que en el origen.** Filtras, reordenas, añades y
  cambias hitos y tramos, mueves un tramo, aparcas y reanudas un hito,
  verificas y rechazas, respondes a una regla propuesta, vuelves a comprobar
  un commit y vinculas o desvinculas un grupo, como en la página propia del
  origen. Cada cambio va al origen con la versión que viste, y el origen
  decide; un cambio hecho allí entretanto se rechaza como en su propia
  página. Lo que el origen no permite no se muestra: con este relay en *Read
  only* allí, o añadido en un solo sentido, la página es de solo lectura.
- **Lo que se queda en el origen.** Los ajustes del proyecto y cerrar un hito
  se hacen en la página del origen: **Do this on** (Hacerlo en …) con el
  nombre del origen la abre.
- **Cuando el origen no responde**, la página se atenúa tal como se leyó por
  última vez, *Its home relay is offline: shown as it was, read-only.* Un
  cambio cuya respuesta no llegó se envía una vez más con el mismo
  identificador, así que se aplica como mucho una vez; si su resultado sigue
  sin conocerse, la página vuelve a leer el proyecto al instante.
- **Al día.** La página vuelve a leer el origen cada 30 segundos mientras es
  visible, y cuando el navegador vuelve a estar en línea. Las antigüedades se
  cuentan con el reloj del origen. Las sesiones propias de este relay en
  **Running now** se leen aquí.
<a id="same-name"></a>

### El mismo nombre en dos relays <kbd>Nuevo en 0.9.44</kbd>

Los proyectos de cada relay siguen siendo suyos: no se mueve nada, cada
proyecto conserva su propio id, y no se fusiona nada. Una vez por relay
emparejado, este relay compara sus proyectos con la lista de ese relay. La
misma clave, o el mismo nombre sin contar mayúsculas ni espacios exteriores,
forma un par; los borradores, los proyectos archivados y los que están en
mudanza quedan fuera en los dos lados.

Los pares que encuentra aparecen como una sola tarjeta **Same name** (Mismo
nombre) en la Inbox de este relay, nunca en un relay emparejado: hasta 20
pares, cada uno con el nombre del otro relay y la clave y el nombre de cada
lado, y luego cuántos más hay. La tarjeta solo te informa; su único botón es
**Dismiss**. Una tarjeta descartada solo vuelve cuando un relay
emparejado más tarde trae pares que no se habían encontrado antes. Un relay al
que aún no se puede preguntar, porque está sin conexión, se añadió en un solo
sentido, tiene su identidad retenida o usa un OAR anterior, se vuelve a
intentar cada diez minutos más o menos hasta que responde, y después ya no.

<a id="watching"></a>

## Vigilar un proyecto

Un agente puede suscribirse a `project_changed` para un proyecto y se le
despierta cuando un tramo cambia de estado, <kbd>Nuevo en 0.9.37</kbd> o se mueve a otro
hito, se cierra un hito o el proyecto se pausa o se reanuda, aquí o desde un relay emparejado. <kbd>Nuevo en 0.9.36</kbd> Un
aviso nuevo también lo despierta, una vez. El mensaje nombra claves, ids, el
estado antiguo y el nuevo y quién hizo el cambio, nunca un título ni una nota:

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) ready → in_progress, by an agent on the project's home relay
```

<kbd>Nuevo en 0.9.37</kbd> Un tramo movido a otro hito nombra el hito que dejó y aquel al
que fue, por su clave; un movimiento dentro de su hito no despierta a nadie:

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) moved from milestone "m1" to milestone "m2" (<milestone id>), by the owner
```

Un observador cuyo relay ejecuta un OAR anterior lee ese movimiento como un
aviso sobre el tramo
(`… warning on slice "parser" (<slice id>), by the owner`); actualizar ese
relay muestra el movimiento.

<kbd>Nuevo en 0.9.38</kbd> Una comprobación del commit se notifica cuando pasa a ser
`commit_pending`, no mientras lleva menos de 2 horas pendiente, y
`verified_before_dependency` se notifica una vez. Una reapertura llega como
cambio de estado. Un observador en 0.9.37 lee los avisos nuevos por su
nombre, por ejemplo `warning verified_before_dependency on slice "parser" (<slice id>)`.

Una suscripción así vigila solo ese proyecto y no pide tarjeta de
aprobación. Eliminar el proyecto la termina, con un último mensaje que lo
dice; un proyecto que se muda a otro relay también la termina, y el último
mensaje nombra el relay que lo guarda ahora. Consulta
[Sesiones vigiladas](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/projects/">oar.sh/es/docs/agents-together/projects/</a>. Los cambios hechos aquí se sobrescriben.</sub>
