<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Session-groups) · [Deutsch](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Cuando un agente inicia otras sesiones, la lista de conversaciones podría
llenarse de filas que van juntas. OAR las mantiene juntas: una sesión que un
agente de este relay inicia con la herramienta [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#create-session) se sitúa en un grupo bajo
la sesión que la inició, o en el grupo en el que ya está esa sesión.
<kbd>Nuevo en 0.9.16</kbd> Un agente también puede indicar un grupo existente para la sesión
que inicia, y mover una sesión a un grupo o sacarla de él, en este relay o en uno
emparejado. <kbd>Nuevo en 0.9.34</kbd> Con tu permiso también puede crear un grupo nuevo.
Tú puedes crear grupos a mano, ponerles nombre y meter y sacar sesiones.

Un grupo solo cambia el aspecto de la lista. Cada sesión del grupo sigue siendo
una conversación propia, con su propio worker, historial y menú.

<a id="look"></a>

## Cómo se ve un grupo

- **La fila de cabecera** es la sesión que inició las demás. Un grupo que
  creaste a mano, o uno cuya sesión inicial se archivó o eliminó, tiene en su
  lugar una línea con el nombre del grupo. <kbd>Nuevo en 0.9.21</kbd> Bajo el nombre dice
  cuándo estuvo activo el grupo por última vez y cuántas sesiones tiene, por
  ejemplo `14:02 · 4 sessions`.
- **Los miembros** aparecen sangrados bajo la fila de cabecera.
- **El chevron de plegar ›** de la fila de cabecera abre y cierra el grupo.
  Apunta hacia abajo mientras el grupo está abierto. Antes de 0.9.21 era ▾ o ▸.
- **La etiqueta** de la fila de cabecera resume los miembros, por ejemplo:

```text
3 · 1 waiting for you, 2 running
```

El primer número cuenta las sesiones. El resto indica cuántas esperan una
respuesta tuya, cuántas están en ejecución y cuántas fallaron, cuando las hay.
<kbd>Nuevo en 0.9.21</kbd> En una línea con el nombre del grupo, que ya cuenta las
sesiones, la etiqueta muestra solo lo que espera, se ejecuta o falló, y no
aparece cuando no hay nada de eso.

<kbd>Nuevo en 0.9.21</kbd> **El nombre del grupo** toma el color de sus sesiones, como el
[título de una conversación](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#colours):

| Color | Cuándo |
|---|---|
| Rojo | Una sesión del grupo te espera. |
| Verde brillante | Una sesión trabaja. |
| Verde más oscuro | Una sesión está inactiva con su proceso de sesión listo. |
| Texto normal | Ninguno de estos casos. |

Gana el primero que se cumple.

Un grupo al que nunca se le cambió el nombre muestra el título de la sesión
inicial.

<a id="folding"></a>

## Plegar

Un grupo está abierto mientras algo en él se ejecuta o te espera. Cuando todo lo
que contiene ha terminado, se pliega solo, salvo que lo hayas abierto o cerrado
tú: el navegador recuerda tu elección y esta prevalece.

Todos los grupos permanecen abiertos mientras hay un filtro activo, así que una
coincidencia nunca queda oculta.

<kbd>Nuevo en 0.9.21</kbd> Puedes plegar un grupo mientras una de sus sesiones está
abierta. Esa sesión sigue visible bajo la fila de cabecera plegada hasta que
abres otra, y abrir un miembro de un grupo plegado deja el grupo plegado. Antes
de 0.9.21, el grupo de la conversación abierta permanecía siempre abierto.

Cuando un miembro espera una respuesta a una [pregunta o una
aprobación](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29), la etiqueta lo indica, también
mientras el grupo está plegado. Un toque en la etiqueta abre ese miembro.

<a id="fold-all"></a>

### Plegar todo <kbd>Nuevo en 0.9.21</kbd>

Mientras la lista tiene grupos, la fila con **Filter conversations…** (Filtrar
conversaciones…) tiene un botón para plegarlos todos. Mientras un grupo está
abierto muestra **➖**, con la descripción emergente **Fold all groups**
(Plegar todos los grupos), y pliega todos los grupos. Cuando todos están
plegados muestra **➕**, con la descripción emergente **Unfold all groups**
(Desplegar todos los grupos), y vuelve a abrirlos todos. Cuenta como tu propia
elección para cada grupo, y aparece atenuado mientras hay un filtro activo.

La lista activa y la [vista de archivadas](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive)
guardan sus pliegues por separado: plegar todo en una deja la otra como estaba.

<a id="order"></a>

## Orden

Los grupos se sitúan en la lista como filas individuales, según su actividad más
reciente. La actividad de cualquier miembro sube todo el grupo arriba. Dentro de
un grupo, los miembros conservan el orden que fijaste (consulta [Mover filas](#moving)).

<kbd>Nuevo en 0.9.17</kbd> Una sesión que se une a un grupo que ordenaste a mano va primero,
justo debajo de la fila de cabecera: una sesión que un agente inicia en el grupo
y una que se mueve a él con un menú o por un agente. Antes se añadía al final. El
orden que fijaste para las demás se conserva, y tu siguiente arrastre vuelve a
numerar los miembros según el orden que ves. En un grupo que nadie ordenó, los
miembros van según su actividad más reciente, así que allí una sesión nueva
queda arriba de todos modos.

<a id="head-menu"></a>

## El menú de la fila de cabecera

Haz clic derecho en la fila de cabecera, o mantenla pulsada en un teléfono.
Además de las entradas propias del [menú de la
fila](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#menu), tiene:

| Entrada | Lo que hace |
|---|---|
| **Archive group (N)** (Archivar el grupo, N) | Archiva las N sesiones del grupo tras una confirmación. Los miembros que todavía trabajan se conservan y se nombran en el aviso; detenlos primero. Consulta [Archivar](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive). |
| **Stop all running (N)** (Detener todas las activas, N) | Detiene todos los turns en curso y las tareas en segundo plano del grupo tras una confirmación. Cada sesión se detiene en su siguiente punto seguro. Una tarea sin botón **Stop** (Detener) se nombra; usa allí **Kill session** (Matar la sesión). |
| **Rename group** (Renombrar el grupo) | Le da al grupo un nombre propio, de hasta 60 caracteres. |
| **Dissolve group** (Disolver el grupo) | Termina el grupo tras una confirmación. Sus sesiones se quedan, como filas individuales. |
| **Attach to project…** (Vincular a un proyecto…) | <kbd>Nuevo en 0.9.35</kbd> Vincula el grupo a un proyecto de este relay. Bajo el nombre del grupo, la barra lateral muestra entonces el progreso del proyecto; tocarlo abre la página del proyecto. Consulta [Proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#group). <kbd>Nuevo en 0.9.45</kbd> Las sesiones del grupo aparecen allí en **Running now**. La lista también ofrece los proyectos de los relays emparejados que dejan vincular a este relay (ambos en 0.9.45 o posterior); la línea del grupo dice entonces *on* y el nombre de ese relay, abre aquí la página del proyecto, leída desde allí, y se atenúa con *its relay is not paired* en cuanto ese relay deja de estar emparejado. |
| **Detach from …** (Desvincular de …) | <kbd>Nuevo en 0.9.35</kbd> Desvincula el grupo de ese proyecto, una entrada por cada proyecto vinculado. <kbd>Nuevo en 0.9.45</kbd> También del proyecto de un relay emparejado, salvo uno cuyo relay ya no está emparejado. |

<a id="menu"></a>

## Añadir y mover sesiones

El menú de cada fila tiene las entradas de grupo:

| Fila | Entradas |
|---|---|
| Una sesión individual | **Add to group…** (Añadir al grupo…): elige un grupo, o escribe un nombre bajo **New group** (Nuevo grupo) para crear uno. |
| Una sesión de un grupo | **Move to another group…** (Mover a otro grupo…), **Remove from group** (Quitar del grupo) y, para un miembro, también **Move up** (Subir) y **Move down** (Bajar). |

**🧩 Session group…** (Grupo de sesiones…) en el [menú `︙`](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#menu) de la conversación abre el mismo selector para
la conversación abierta.

<a id="moving"></a>

## Mover filas

Arrastra una sesión a un grupo, fuera de él o a otro sitio dentro de él. El
orden que fijas se conserva, y una sesión que se une más tarde va primero
(consulta [Orden](#order)). Suelta una sesión individual sobre el centro de otra
sesión individual y las dos forman un grupo nuevo.

- **Con un ratón**, arrastra la fila.
- **En un teléfono**, mantén pulsada la fila hasta que se levante y luego mueve
  el dedo para arrastrarla. Una pulsación que no se mueve abre el menú de la
  fila al levantar el dedo.
- **Con el teclado**, usa **Move up** y **Move down** en el menú de un
  miembro.

Las filas no se mueven en la vista de archivadas, mientras hay un filtro activo
ni en la línea con el nombre de un grupo. Allí una pulsación larga abre el menú
mientras aún mantienes pulsado.

<a id="agents"></a>

## Lo que ven los agentes

[`list_sessions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#list-sessions) indica el grupo en el que está cada
sesión, y [`read_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#read-session) añade los
demás miembros del grupo y lo que hace cada uno.

<kbd>Nuevo en 0.9.16</kbd> [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#relay-info) lista los grupos de un relay con su id, su nombre y
su número de sesiones, pero sin los títulos de los miembros. <kbd>Nuevo en 0.9.32</kbd> Lista
los 15 con la actividad más reciente, y todos con `verbose: true`. Los ve un agente de
este relay, y también un agente de un relay que emparejaste con este. Con esa
lista, un agente puede iniciar una sesión directamente en un grupo existente:
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#create-group) acepta `group`, el id del grupo o su nombre sin distinguir mayúsculas y minúsculas.
La [tarjeta de aprobación](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#approval) nombra el grupo. Un nombre que encaja con dos grupos se
rechaza, igual que un id que no existe; no se crea ninguna sesión.

<kbd>Nuevo en 0.9.34</kbd> Un nombre que allí no es un grupo solo crea uno si permites a los
agentes crear grupos de sesiones: **Create session groups** (Crear grupos de
sesiones) en **Always allow** (Permitir siempre) en **Settings → Relays → Agent
sessions** (Ajustes → Relays → Sesiones de agentes), un **Allow for this
session** (Permitir en esta sesión) anterior en esa conversación, o una tarjeta
en el turn del agente con **Allow once** (Permitir una vez), **Allow for this
session**, **Always allow** y **No**. Sin tu permiso no se crea ni se inicia
nada, y el agente sabe por qué. Un relay emparejado que ejecuta un OAR más
antiguo no crea grupos para los agentes: la sesión empieza sin grupo, y el
agente lo sabe. Consulta
[Grupos de sesiones para agentes](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups).
De 0.9.27 a 0.9.33, un grupo que no existía no detenía la llamada: la sesión
empezaba sin grupo, y al agente se le pedía que te lo dijera. Antes de 0.9.27
se rechazaba.

| La sesión nueva de un agente | Va a parar a |
|---|---|
| En este relay, sin `group` | El grupo de la sesión que la inició, o un grupo nuevo con esa sesión como cabecera |
| En un relay emparejado, sin `group` | Ningún grupo |
| Con `group` | El grupo indicado, en cualquiera de los dos relays; <kbd>Nuevo en 0.9.34</kbd> uno nuevo solo con tu permiso |

<kbd>Nuevo en 0.9.16</kbd> Con [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#update-session) un agente mueve una sesión a un
grupo (por id o por nombre), o la saca con `"none"`. <kbd>Nuevo en 0.9.34</kbd> Un
nombre nuevo solo crea un grupo con tu permiso, como arriba; sin él no cambia
nada. De 0.9.27 a 0.9.33 un nombre nuevo se rechazaba, y antes de 0.9.27 creaba
un grupo nuevo. Mover una sesión que no inició la propia conversación
del agente necesita tu **Allow** (Permitir) una vez por conversación.

- **Un agente nunca quita un grupo que creaste tú.** Cuando un agente saca su
  última sesión, el grupo se queda en la lista como **group · empty** (grupo ·
  vacío). Cámbiale el nombre o disuélvelo desde su menú (clic derecho, o
  mantenerlo pulsado en un teléfono); nada lo quita por sí solo, y los agentes
  todavía pueden indicarlo.
- **Un grupo que se formó cuando un agente inició sesiones** desaparece en
  cuanto queda vacío, <kbd>Nuevo en 0.9.34</kbd> y también un grupo que un agente creó con
  tu permiso.

Cambiar el nombre, disolver y reorganizar grupos sigue siendo cosa tuya.
<kbd>Nuevo en 0.9.34</kbd> Los agentes solo crean grupos con tu permiso; de 0.9.27 a 0.9.33
solo los creabas tú.

<a id="by-provider"></a>

## Por proveedor

Nada cambia según el proveedor. Cualquier sesión puede estar en un grupo, y un
agente de cualquier proveedor que tenga la herramienta [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) pone en un
grupo las sesiones que inicia.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/sessions/session-groups/">oar.sh/es/docs/sessions/session-groups/</a>. Los cambios hechos aquí se sobrescriben.</sub>
