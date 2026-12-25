<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Updating-OAR) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%AE%E6%9B%B4%E6%96%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%9B%B4%E6%96%B0-OAR-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR no se actualiza solo en segundo plano. Un relay puede buscar una versión
más reciente, avisarte en **Settings** (Ajustes) e instalarla cuando pulsas **Update** (Actualizar)
o ejecutas [`oar update`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#update). Nada se instala sin ti, y la comprobación que encuentra
una versión está desactivada hasta que la activas.

<a id="check"></a>

## La comprobación de actualizaciones

La comprobación está desactivada por defecto. Un relay al que nunca se le ha dicho lo contrario no envía
nada a oar.sh.

1. Abre [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) (Ajustes → General).
2. Activa **Check for updates automatically** (Buscar actualizaciones automáticamente).

Con ella activada, el relay pregunta a oar.sh por la versión más reciente unas dos veces al día:
cada 12 horas, con una variación de hasta una hora para que no pregunten muchos relays a
la vez. También pregunta una vez cuando activas el interruptor y una vez cada vez que el
relay arranca con el interruptor activado. Desactivar el interruptor detiene las preguntas.

El botón **Check for updates** (Buscar actualizaciones) comprueba una vez, diga lo que diga el interruptor. La línea
de al lado dice `Last checked <date and time>`, o `Never checked.`

<a id="request"></a>

### Qué pide la comprobación

El relay solicita un archivo, el manifiesto `https://oar.sh/latest.json`: un simple
`GET` con una cabecera `Accept: application/json`, y una cabecera `If-None-Match`
con la etiqueta de la última respuesta en cuanto hay una, para que un manifiesto
sin cambios no cueste ninguna descarga. La solicitud no lleva ninguna información de versión, token, cuenta ni
máquina. Espera como máximo 5 segundos. No hay ningún otro contacto con
oar.sh. Instalar una actualización habla con el registro de npm, no con oar.sh.

El manifiesto tiene una entrada por canal con la versión más reciente, su fecha de
publicación, un enlace a sus notas de la versión y un indicador `critical`:

```json
{
  "schemaVersion": 1,
  "channels": {
    "stable": {
      "version": "0.9.26",
      "publishedAt": "2026-11-11T21:47:17.741Z",
      "notesUrl": "https://github.com/oar-sh/oar/releases/tag/v0.9.26",
      "minNode": "22.13",
      "critical": false
    }
  }
}
```

El relay lee la entrada de su propio canal (consulta [Canales](#channels)), o la
entrada estable cuando su canal no tiene ninguna. `minNode` nombra el Node.js más antiguo con el que
funciona la versión; ni el relay ni los instaladores lo leen.

Una comprobación automática que falla (sin red, un tiempo de espera agotado, una respuesta incorrecta) no dice
nada y vuelve a intentarlo en el siguiente intervalo. Un clic en **Check for updates**
que no obtiene ninguna respuesta utilizable muestra el aviso `Update check failed — the update
server could not be reached.` Un manifiesto con un `schemaVersion` distinto de 1
detiene las comprobaciones hasta que el relay se reinicia y añade ` The relay could not read
the update feed — try updating manually.` a la línea junto al botón.

<a id="found"></a>

### Cuando se encuentra una versión

Una versión más reciente aparece como una fila bajo **Check for updates** en **Settings →
General**:

```text
OAR 0.9.19 available
```

con un enlace **release notes** (notas de la versión), y los botones **Update** y **Dismiss** (Descartar).
No hay ningún banner ni ninguna insignia en otro lugar, y con la comprobación desactivada no aparece
nada, porque no se conoce ninguna versión más reciente. **Dismiss** oculta esa versión hasta que
aparece otra todavía más reciente. Una versión marcada como `critical` dice `OAR 0.9.19
available — critical update`, no se puede descartar, y aun así nunca se instala
sola. En un checkout de git la fila no tiene botón **Update**; dice `This relay
runs from a git checkout — pull and restart to update.`

<a id="kill"></a>

### Desactivar la comprobación para siempre

Define `OAR_NO_UPDATE_CHECK=1` en el [entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#relay) del relay. Entonces el relay no hace
ninguna solicitud, ni siquiera cuando pulsas **Check for updates**: el interruptor
y el botón quedan desactivados y una línea dice `Update checks are disabled by
OAR_NO_UPDATE_CHECK in this relay's environment.` `oar update` sin
`--to` también se niega. `OAR_UPDATE_MANIFEST_URL` dirige el relay y `oar
update` a otro manifiesto. Consulta
[Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29).

<a id="web"></a>

## Actualizar desde la interfaz web

Pulsa **Update** en **Settings → General**. Funciona en una instalación global, la
que hacen el instalador y `npm install -g`.

1. El relay ejecuta `npm install -g @oar-sh/oar@<version>`, <kbd>Nuevo en 0.9.24</kbd>
   sin `--allow-scripts` y <kbd>Nuevo en 0.9.33</kbd> con `--ignore-scripts`; consulta
   [npm 12 y los scripts de instalación](#allow-scripts). En macOS y Linux
   usa el npm que está junto al Node.js que ejecuta el relay, e instala
   en la carpeta en la que ya está el paquete. Eso cubre las tres disposiciones
   del [instalador](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#unix-where): tu propia
   carpeta global de npm, `~/.oar/npm` cuando tu carpeta de npm necesitaba root, y
   `~/.oar/npm` con el Node.js propio de OAR. En Windows ejecuta `npm.cmd` desde el
   `PATH`. npm tiene 10 minutos. <kbd>Nuevo en 0.9.20</kbd> Antes de que se ejecute npm,
   el **Update log** (Registro de actualización) dice si el primer arranque de
   la versión nueva hará una copia de seguridad de la base de datos, y dónde,
   o por qué no: `[backup] The next start backs up the
   database (<size>) to <folder> before the new version's migrations.`
2. La línea de estado dice `Updating to <version>…`, y se despliega un **Update log**
   con la salida de npm. **Cancel update** (Cancelar la actualización) detiene npm.
3. <kbd>Nuevo en 0.9.23</kbd> En Android con Termux, en ARM de 32 bits y en FreeBSD, el
   relay compila después el binding de SQLite en el paquete nuevo, como hace
   [`oar build-native`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#build-native), y su salida
   va al **Update log**. En los demás casos no hay nada que compilar.
   <kbd>Nuevo en 0.9.33</kbd> Allí, antes de que se ejecute npm, el relay comprueba que haya
   node-gyp, Python 3, make (`gmake` en FreeBSD) y un compilador de C++, y
   guarda una copia del binding con el que funciona. Si falta alguno, no se
   instala nada: `Update failed: @oar-sh/oar@<version> was not installed: its
   SQLite binding could not be built here (<what is missing>). Install <what>,
   then update again. @oar-sh/oar@<running> keeps running, unchanged.` Si la
   compilación falla de todos modos:
   - si la versión nueva viene con el mismo better-sqlite3, conserva el binding
     con el que funciona el relay, y la actualización sigue;
   - si no, se vuelve a instalar la versión en ejecución, con su binding:
     `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding
     did not build (<reason>), so @oar-sh/oar@<running> is installed again
     and keeps running.`;
   - solo cuando esa reinstalación también falla, la actualización termina con
     `… is installed, but its SQLite binding did not build …` y nombra
     `oar build-native`.

   Antes de 0.9.33, una compilación fallida terminaba la actualización con ese
   último error, con la versión nueva instalada y sin binding.
4. Cuando npm ha terminado, la línea dice `npm finished — the relay restarts
   once the running turns finish.` El relay se pide a sí mismo reiniciarse. Espera
   a los turns que están en curso; los mensajes que envías mientras tanto esperan en la queue
   y se ejecutan tras el reinicio. Un banner en cada dispositivo conectado muestra la
   espera, con **Restart now** (Reiniciar ahora) y **Cancel restart** (Cancelar el reinicio). <kbd>Nuevo en 0.9.13</kbd> Tras
   **Ask after a queued relay restart has waited** (Preguntar cuando un reinicio del relay en cola lleve esperando) (30 minutos por defecto)
   pregunta si reiniciar ahora, seguir esperando o cancelar. Consulta
   [Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#queued).
5. El relay se reinicia y la página se reconecta sola. <kbd>Nuevo en 0.9.20</kbd>
   Con el servicio de systemd de Linux, el relay pasa el reinicio a systemd,
   que arranca todo el servicio con el código nuevo; consulta
   [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#updates).

Si npm falla, la línea dice `Update failed: <reason>` y el registro muestra por qué.
El relay sigue ejecutando la versión antigua.

> [!NOTE]
> **Si cancelas el reinicio**
>
> **Cancel restart** en el banner solo detiene el reinicio. La versión nueva está instalada
> pero el relay sigue ejecutando la antigua, y la línea de estado sigue diciendo `npm
> finished — the relay restarts once the running turns finish.` Reinicia tú mismo el relay
> para cargarla.

<a id="allow-scripts"></a>

### npm 12 y los scripts de instalación <kbd>Nuevo en 0.9.23</kbd>

npm 12 no ejecuta ningún script de instalación que no se le haya indicado que
permita. <kbd>Nuevo en 0.9.24</kbd> Ningún paquete de 0.9.24 tiene uno: koffi se fue con el
SDK de Copilot, y en Windows el relay lo descarga él mismo sin scripts (consulta
[SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks-koffi)). El botón
**Update** y `oar update` de 0.9.24 no pasan ningún `--allow-scripts`, y a una
instalación con `strict-allow-scripts` no le queda nada que permitir.

La actualización de 0.9.23 a 0.9.24 ejecuta la propia actualización de 0.9.23,
que pasa `--allow-scripts=koffi`; ahí el nombre no cambia nada. En 0.9.23, koffi,
que traía el SDK de Copilot, era el único paquete con script de instalación, y
la actualización desde 0.9.22 pasaba la lista más larga de 0.9.22,
`--allow-scripts=@oar-sh/oar,better-sqlite3,koffi`. Una entrada `allow-scripts`
en `.npmrc` no cambia lo que pasan esas actualizaciones, porque su propio
`--allow-scripts` la sustituye.

<kbd>Nuevo en 0.9.33</kbd> El botón **Update** y `oar update` instalan con
`--ignore-scripts`, así que durante una actualización no se ejecuta ningún
script de instalación, diga lo que diga `.npmrc`. Ningún paquete que OAR instala
tiene uno. En Termux, en ARM de 32 bits y en FreeBSD, el relay compila después
el binding de SQLite por sí mismo, con el node-gyp que viene con npm; ya no
descarga uno con `npx`. Donde npm no lo tiene, instálalo una vez con
`npm install -g --ignore-scripts node-gyp`. La actualización a 0.9.33 sigue
ejecutándola la propia 0.9.32, que no pasa `--ignore-scripts`; consulta
[0.9.33](#upgrade-0-9-33).

<kbd>Nuevo en 0.9.34</kbd> El paquete incluye un `npm-shrinkwrap.json`. Con npm 11, una
actualización instala exactamente el árbol de dependencias con el que se probó
la versión, incluidas las dependencias de las dependencias. npm 12 ignora ese
archivo: las dependencias propias de OAR se instalan en sus versiones exactas, y
las de ellas en las versiones más nuevas que permiten sus rangos. Consulta
[npm](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#npm).

<a id="verify"></a>

### Cómo comprueba el relay el resultado

Antes de reiniciarse, el relay anota qué versión intentó instalar.
En el siguiente arranque la compara con la versión que ejecuta. Si coinciden, muestra
`Updated to <version>.` Si no coinciden, por ejemplo porque npm no reemplazó
el paquete, muestra `Update to <version> did not apply.` con el final del
registro de npm. Una nota de más de 7 días se descarta sin mensaje. **Dismiss**, junto
a la línea, la borra.

<a id="cli"></a>

## Actualizar desde un terminal

```bash
oar update
```

Busca en el manifiesto la versión más reciente de tu canal, la instala
con `npm install -g` (<kbd>Nuevo en 0.9.33</kbd> `--ignore-scripts`), y pide a un relay en marcha que se reinicie cuando su queue esté
inactiva. Muestra `Already up to date (<version>).` cuando no hay nada más reciente.
Las opciones y los códigos de salida están en
[`oar update`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#update).

Para instalar una versión exacta, también una más antigua, nómbrala con un espacio tras
la opción:

```bash
oar update --to 0.9.9
```

`--to` lee el registro de npm y se salta el manifiesto, así que también funciona con
`OAR_NO_UPDATE_CHECK=1`. Escribe `--to 0.9.9`, no `--to=0.9.9`: la segunda
forma se ignora e instala la versión más reciente de tu canal.

El instalador es otra forma. Vuelve a instalar el paquete, así que ejecutarlo
de nuevo actualiza; consulta [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#unix-again).

<kbd>Nuevo en 0.9.23</kbd> En Termux, ARM de 32 bits y FreeBSD, `oar update` compila el
binding de SQLite después de npm, antes de pedir al relay que se reinicie.
<kbd>Nuevo en 0.9.33</kbd> Antes comprueba las herramientas de compilación como hace el botón
**Update**; si falta alguna, muestra `Not updated to <version>: its SQLite
binding could not be built here (…).` y qué instalar, y sale con 1 sin instalar
nada. Si la compilación falla, conserva el binding en ejecución cuando
better-sqlite3 es el mismo, o vuelve a instalar la versión en ejecución: `Not
updated: <version> cannot run here without that build, so <running> is
installed again, whole. The relay keeps running it.`, salida 1. Solo si eso
también falla, muestra `The relay keeps running the version it has loaded. Run
oar build-native, then restart it.`

<a id="downgrade-0-9-47"></a>

### Volver a 0.9.47 <kbd>Nuevo en 0.9.48</kbd>

Volver es posible: `oar update --to 0.9.47` o `npm install -g
@oar-sh/oar@0.9.47`. En un checkout de git: `git checkout v0.9.47`, `npm ci` y
luego un reinicio del relay. 0.9.47 lee la versión de esquema: sobre una base
de datos en la que se ha ejecutado 0.9.48 (esquema 80) no arranca, se detiene
con el código de salida 78 y `DB_SCHEMA_NEWER`, y no cambia nada. Así que
primero [restaura la copia de seguridad](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#restore-backup)
que el relay escribió antes de que 0.9.48 se ejecutara por primera vez,
`oar-0.9.47-<date and time>-pre-update.db` (desde un checkout de git el nombre
termina en `-pre-update-<7 hex>.db`), y luego arranca 0.9.47. Lo que ocurrió
desde esa copia no está en ella: sesiones y mensajes nuevos, cambios en
proyectos, tramos y pipelines. Lo que cambia además:

- **Sin parada por inactividad y sin Keep awake:** cada worker sigue en
  ejecución hasta que se detiene solo, como en 0.9.47.
- **Los tramos vuelven a comprobarse contra la rama de destino del proyecto.**
- **Sin eventos `session_idle_stopped` ni `bot_message_received`:** las
  pipelines con un disparador así no arrancan, y las suscripciones a ellos no
  reciben nada.
- **Una sesión ocupada conserva su worker antiguo** tras una actualización
  hasta que descansa.
- **Sin Arrange+** en el lienzo de la pipeline.
- **Al volver a 0.9.46 o anterior,** también se aplican las
  [notas de 0.9.47](#downgrade-0-9-46).

<a id="downgrade-0-9-46"></a>

### Volver a 0.9.46 <kbd>Nuevo en 0.9.47</kbd>

Volver es posible: `oar update --to 0.9.46` o `npm install -g
@oar-sh/oar@0.9.46`. En un checkout de git: `git checkout v0.9.46`, `npm ci` y
luego un reinicio del relay. 0.9.46 lee la versión de esquema: sobre una base
de datos en la que se ha ejecutado 0.9.47 (esquema 78) no arranca, se detiene
con el código de salida 78 y `DB_SCHEMA_NEWER`, y no cambia nada. Así que
primero [restaura la copia de seguridad](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#restore-backup)
que el relay escribió antes de que 0.9.47 se ejecutara por primera vez,
`oar-0.9.46-<date and time>-pre-update.db` (desde un checkout de git el nombre
termina en `-pre-update-<7 hex>.db`), y luego arranca 0.9.46. Lo que ocurrió
desde esa copia no está en ella: sesiones y mensajes nuevos, secretos fijados
o descritos, enlaces de bots y sus modos, cambios en proyectos y pipelines. Lo
que cambia además:

- **Los tokens de agente vuelven a enviar prompts a las sesiones
  directamente** con `POST /api/message`, y a cambiar el título, el grupo, la
  carpeta y lo demás de otras sesiones como en 0.9.46. El interruptor
  **Direct prompts from host scripts** no se lee; su valor se queda.
- **0.9.46 no conoce `failure: { skip: true }`,** y lo cuenta como una
  propiedad desconocida, un problema: una pipeline así no se puede usar allí
  hasta que quites la clave.
- **Running now** vuelve a mostrar como inactiva una sesión que espera a una
  tarea en segundo plano.
- **Los bots de Telegram vuelven a enviarlo todo** desde cada sesión
  vinculada, sin formato, y dejan el mensaje de una tarjeta como estaba
  cuando se cierra en OAR. Los agentes no tienen `notify`.
- **Los secretos no tienen descripciones.**
- **Al volver a 0.9.45 o anterior,** también se aplican las
  [notas de 0.9.46](#downgrade-0-9-45).

<a id="downgrade-0-9-45"></a>

### Volver a 0.9.45 <kbd>Nuevo en 0.9.46</kbd>

Volver es posible: `oar update --to 0.9.45` o `npm install -g
@oar-sh/oar@0.9.45`. En un checkout de git: `git checkout v0.9.45`, `npm ci` y
luego un reinicio del relay. 0.9.45 no lee la versión de esquema que 0.9.46
anota en la base de datos, y las migraciones de 0.9.46 solo añadieron tablas,
columnas y un índice, que 0.9.45 no lee: 0.9.45 arranca sobre la base de
datos tal como está. Lo que cambia:

- **Cada sesión vuelve a ejecutarse con todas las herramientas.** Las
  selecciones de herramientas de las sesiones y los valores predeterminados
  se quedan en la base de datos; de vuelta en 0.9.46 vuelven a aplicarse.
- **Las pipelines vuelven a pedir un permiso.** 0.9.45 no lee los
  interruptores **Agents may run and control** (Los agentes pueden ejecutar
  y controlar); sus valores se quedan.
- **Las carpetas seguras no se leen:** cada borrado sobre el que pregunta
  Claude Code vuelve a tener su tarjeta Safety check. La lista se queda para
  0.9.46.
- **No hay pausa por almacenamiento.** Un disco lleno hace fallar las
  escrituras como antes, y los archivos temporales de la base de datos
  vuelven a ir a la carpeta TEMP del sistema.
- **Un turn cuyo worker se detuvo después de que empezara una herramienta
  vuelve a ejecutarse** en la recuperación, en lugar de fallar con «may have
  run partly».
- **Las pipelines con un segmento `audio` no se ejecutan en 0.9.45,** que no
  conoce ese tipo de segmento; el límite diario de audio y su gasto se
  quedan en la base de datos.
- **0.9.45 no lee los scripts propios de una pipeline:** un paso `script`
  que nombra uno de ellos (`script: <name>`) falla como un paso sin
  `command`. Los scripts y sus revisiones se quedan en la base de datos para
  0.9.46.
- **Tu `oar` deja de comprobar versiones:** el `oar` de 0.9.45 no tiene esa
  comprobación.
- **Si vuelves a 0.9.44 o anterior,** también se aplican las
  [notas de 0.9.45](#downgrade-0-9-44).

<a id="downgrade-0-9-44"></a>

### Volver a 0.9.44 <kbd>Nuevo en 0.9.45</kbd>

Volver es posible: `oar update --to 0.9.44` o `npm install -g
@oar-sh/oar@0.9.44`. En un checkout de git: `git checkout v0.9.44`, `npm ci` y
luego un reinicio del relay. Las migraciones de 0.9.45 solo añadieron tablas
y columnas, que 0.9.44 no lee: 0.9.44 arranca sobre la base de datos tal como
está, sin aviso. Lo que cambia:

- **Las pipelines desaparecen de la app y de `relay_tool`;** ellas y sus
  ejecuciones se quedan en la base de datos. Las ejecuciones en espera o en
  marcha se detienen donde están, y las llamadas a webhooks no reciben
  respuesta de ninguna pipeline. Cancela las ejecuciones que deban terminar
  antes de volver.
- **Los horarios de las pipelines terminan.** 0.9.44 los termina. 0.9.45
  los vuelve a crear en su primer arranque. Un horario de una sola vez cuya
  hora ya pasó no se vuelve a crear.
- **Archiva las sesiones que las pipelines crearon con `tools: decision` o
  `tools: false` antes de volver:** 0.9.44 las ejecuta con todas las
  herramientas del relay.
- **Las tarjetas abiertas de pipelines se quedan en la Inbox.** Responder a
  una allí o descartarla no mueve ninguna ejecución en 0.9.44, pero de vuelta
  en 0.9.45 esa respuesta se aplica al arrancar. Deja las tarjetas abiertas
  si quieres decidir más tarde.
- **0.9.44 descarta la opción run pipeline scripts** de cada relay
  emparejado: solo conserva los campos del emparejamiento que conoce. De
  vuelta en 0.9.45 la opción está desactivada para cada relay emparejado, así
  que sus pasos de script aquí fallan hasta que la vuelvas a activar en
  **⚙️ Settings → Relays**.
- **0.9.44 y anteriores no leen los interruptores (migración 0072);** sus
  valores y cambios se quedan en la base de datos. De vuelta en 0.9.45, cada
  interruptor tiene el valor que tenía, y uno que nunca se fijó está
  apagado.
- **La página del proyecto de un relay emparejado vuelve a abrirse solo en
  su origen,** y los grupos vinculados al proyecto de un relay emparejado ya
  no lo muestran.
- **0.9.44 ya no somete las llamadas de proyecto de un relay emparejado al
  permiso de este relay para ese emparejamiento;** el *full* escrito en los
  emparejamientos guardados sin permiso se queda.
- **Un chat de Claude, Claude API o DeepSeek con solo una preferencia
  guardada** vuelve a fallar al enviar hasta que elijas un modelo.
- **Si vuelves a 0.9.43 o anterior,** también se aplican las
  [notas de 0.9.44](#downgrade-0-9-43).

<a id="downgrade-0-9-43"></a>

### Volver a 0.9.43 <kbd>Nuevo en 0.9.44</kbd>

Volver es posible: `oar update --to 0.9.43` o `npm install -g
@oar-sh/oar@0.9.43`. En un checkout de git: `git checkout v0.9.43`, `npm ci` y
luego un reinicio del relay. Las migraciones 0059 y 0060 solo añadieron
tablas, que 0.9.43 no lee: 0.9.43 arranca sobre la base de datos tal como
está, sin aviso. Lo que cambia:

- **Las tarjetas que 0.9.44 conservó para sesiones archivadas vuelven a
  aparecer en la Inbox** y cuentan en su insignia, ya que 0.9.43 lista todas
  las tarjetas sin responder; respóndelas o descártalas allí.
- **Las liberaciones de reservas aún no entregadas se quedan sin enviar.** El
  relay emparejado que guarda el proyecto mantiene esas reservas; su
  propietario las libera allí con **Release claim…** (Liberar la reserva…) en
  cuanto ejecute 0.9.44.
- **Cancel move** (Cancelar la mudanza) **vuelve a poder cancelar aquí a la
  fuerza** cuando no se puede preguntar al otro relay. No lo uses para una
  mudanza que ese relay puede haber aceptado: el proyecto quedaría entonces en
  los dos relays.
- **Algunas escrituras al proyecto de un relay emparejado vuelven a esperar en
  una cola** (hasta 14 días) mientras ese relay está ausente, y los relays emparejados que ejecutan
  0.9.44 rechazan una escritura con `version` a este relay
  (`PROJECT_HOME_OUTDATED`).
- **`relay_tool` vuelve a decidirse cuando arranca la CLI de una sesión**, así
  que una CLI que arranca mientras el relay se reinicia puede quedarse sin ella
  hasta que se reinicie.
- **Las respuestas retenidas para un relay emparejado no se envían,** y las
  tarjetas de ese relay vuelven a responderse allí. Retira las respuestas
  retenidas antes de volver, o responde esas tarjetas en su propio relay.
- **La pantalla de arranque vuelve a esperar al service worker,** sin límite de
  tiempo, como en 0.9.43.
- **La búsqueda 🔍 pierde sus pestañas** y busca en todas las conversaciones.
- **Si vuelves a 0.9.42 o anterior,** también se aplican las
  [notas de 0.9.43](#downgrade-0-9-42): vuelven los campos Default model de
  las pestañas de los proveedores, en Windows con el inicio automático activado
  desactívalo (`oar autostart off`) antes de volver, y para 0.9.41 o anterior ten a mano los tokens de tus bots.

<a id="downgrade-0-9-42"></a>

### Volver a 0.9.42 <kbd>Nuevo en 0.9.43</kbd>

Volver es posible: `oar update --to 0.9.42` o `npm install -g
@oar-sh/oar@0.9.42`. En un checkout de git: `git checkout v0.9.42`, `npm ci` y
luego un reinicio del relay. La migración 0056 solo cambió datos: 0.9.42
arranca sobre la base de datos tal como está, sin aviso. Lo que cambia:

- **Los chats conservan los modelos que les dio 0056.** 0.9.42 lee ese modelo
  como el propio del chat, igual que 0.9.43.
- **Vuelven los campos Default model de las pestañas de los proveedores**, con
  los valores guardados antes de 0.9.43 (0.9.43 los dejó en la base de datos e
  ignoró cualquier cambio), y 0.9.42 vuelve a usarlos para un chat o un envío
  que no nombra modelo.
- **En Windows con el inicio automático activado, desactívalo antes de
  volver.** 0.9.42 no reconoce el lanzador que escribió 0.9.43 y lo deja en su
  sitio: sigue arrancando 0.9.42 de nuevo tras cada salida que no sea una
  parada limpia, sin las esperas entre arranques, así que un `oar stop --now`
  forzado puede ver volver el relay. Ejecuta `oar autostart off` en 0.9.43,
  vuelve, y activa de nuevo el inicio automático en 0.9.42 (`oar autostart
  signin` o `boot`). `relay-supervisor.log` y el archivo de estado del
  supervisor se quedan y no hacen daño.
- **Si vuelves a 0.9.41 o anterior,** también se aplican las
  [notas de 0.9.42](#downgrade-0-9-41): los bots se quedan callados, y esa
  versión quita los tokens de los bots de `relay-secrets.json` la próxima vez
  que escribe ese archivo. Ten a mano los tokens de tus bots antes de volver.

<a id="downgrade-0-9-41"></a>

### Volver a 0.9.41 <kbd>Nuevo en 0.9.42</kbd>

Volver es posible: `oar update --to 0.9.41` o `npm install -g
@oar-sh/oar@0.9.41`. En un checkout de git: `git checkout v0.9.41`, `npm ci` y
luego un reinicio del relay. La base de datos se queda en la migración 0055: no
se deshace nada, y 0.9.41 arranca sobre ella e ignora las tablas de los bots.
Lo que cambia:

- **Los bots se callan.** 0.9.41 no tiene bots: ni sondeo, ni avisos a
  Telegram, nada del chat vinculado llega a una sesión, y los ajustes no tienen
  la pestaña **Bots**. Sus filas se quedan en la base de datos y vuelven a
  funcionar al actualizar.
- **0.9.41 puede perder los tokens de los bots de `relay-secrets.json`.** Lee
  ese archivo sin los bots, y la próxima vez que lo escribe los tokens y los
  secretos de webhook de los bots desaparecen: al rotar el token del
  propietario en los ajustes o con `oar setup --new-token`, o al volver a poner
  un token en `config.json`. Un arranque que solo lee el archivo los conserva.
  De vuelta en 0.9.42, un bot así muestra "Not polling: the bot has no token."
  y necesita su token otra vez con **Replace token** (Reemplazar el token); su
  nombre, sus interruptores de avisos, su chat vinculado y sus vínculos con
  sesiones siguen ahí. Ten a mano los tokens de tus bots antes de volver.
- **Un bot en modo webhook sigue registrado en Telegram** mientras corre
  0.9.41, que responde a las entregas de Telegram con un error, porque no
  tiene esa ruta. 0.9.42 nunca pide a Telegram que descarte las
  actualizaciones pendientes: de vuelta en 0.9.42, el bot recibe las que
  Telegram aún guarda cuando Telegram las vuelve a enviar. Cuánto tiempo las
  guarda es regla de Telegram.

<a id="downgrade-0-9-40"></a>

### Volver a 0.9.40 <kbd>Nuevo en 0.9.41</kbd>

Volver es seguro: `oar update --to 0.9.40` o `npm install -g
@oar-sh/oar@0.9.40`. En un checkout de git: `git checkout v0.9.40`, `npm ci`
y después un reinicio del relay. No hay ninguna migración que deshacer; 0.9.40
arranca sobre la base de datos tal como la dejó 0.9.41. Lo que vuelve a
cambiar:

- **Una clave de API de xAI guardada no se usa.** Se queda en la base de
  datos, pero 0.9.40 no la lee ni la muestra, y no tiene campo para quitarla:
  Grok inicia sesión con `XAI_API_KEY` del entorno del relay o con el
  `grok login` del host. Tras la siguiente actualización a 0.9.41, la clave
  guardada vuelve a usarse.
- **`XAI_API_KEY` del entorno del relay vuelve a llegar a todos los workers**,
  como antes de 0.9.41.
- **Los eventos de pestañas llegan a las suscripciones diga lo que diga Agents
  may use linked browsers**, y una suscripción a ellos ya no se rechaza
  mientras está desactivado.
- **Una respuesta a la tarjeta de un esbozo de plan de un proyecto archivado
  o en traslado cierra la tarjeta y no se escribe en el tramo**, como antes de
  0.9.41. El mínimo de stubs de un proyecto vuelve a aceptar `true`, `"12"` o
  `""`.

<a id="downgrade-0-9-39"></a>

### Volver a 0.9.39 <kbd>Nuevo en 0.9.40</kbd>

Volver es seguro: `oar update --to 0.9.39` o `npm install -g
@oar-sh/oar@0.9.39`. En un checkout de git: `git checkout v0.9.39`, `npm ci`
y después un reinicio del relay. 0.9.39 arranca sobre la base de datos
actualizada tal como está: ignora las columnas nuevas y la tabla nueva y las
deja en paz. Lo que vuelve a cambiar:

- **Las marcas de merged no se muestran ni se ponen.** 0.9.39 no muestra
  ninguna marca **merged** ni pone ninguna cuando una comprobación del commit
  responde ok. Las marcas se quedan en la base de datos y vuelven a mostrarse
  en 0.9.40.
- **Un esbozo de plan es un tramo planificado corriente.** Conserva su clave
  `ps-NNNN`, título, notas e hito, sin la pregunta ni la respuesta de su
  tarjeta. Una respuesta que des a su tarjeta en 0.9.39 no se escribe en el
  tramo, tampoco después de volver a avanzar; la tarjeta la guarda. De vuelta
  en 0.9.40 los esbozos vuelven a mostrarse con lo que se escribió en ellos, y
  el siguiente esbozo se numera por encima de cada clave `ps-`, así que ningún
  número se da dos veces.
- **La página del proyecto no tiene menús «…»**, ni **Add milestone** (Añadir
  hito) ni **Remove** en los enlaces; **Reopen** y **Move** de un tramo
  vuelven a estar en su parte desplegada.
- **Un proyecto que se muda a o desde un relay con 0.9.39** llega sin sus
  marcas de merged, las tarjetas de sus esbozos ni su mínimo de stubs; sus
  tramos se quedan con sus claves, títulos y notas.

<a id="downgrade-0-9-37"></a>

### Volver a 0.9.37 <kbd>Nuevo en 0.9.38</kbd>

Volver es seguro: `oar update --to 0.9.37` o `npm install -g
@oar-sh/oar@0.9.37`. En un checkout de git: `git checkout v0.9.37`, `npm ci`
y después un reinicio del relay. No hay ningún cambio de la base de datos que
deshacer. Lo que vuelve a cambiar:

- **Una propuesta de repositorio espera sin verse.** 0.9.37 no muestra
  **Proposed by …** (Propuesto por …) en la página del proyecto ni la tarjeta
  **Repository · waits on you** (Repositorio · te espera), y allí no se puede
  confirmar ni descartar. Las comprobaciones del commit siguen usando el
  repositorio que confirmaste. De vuelta en 0.9.38, la propuesta en espera se
  muestra de nuevo tal como estaba. En 0.9.37, los `repo` y `branch` de un
  agente vuelven a llegar bajo `ignored`, y una llamada sin nada más se
  rechaza por no tener nada que hacer.
- **Los avisos nuevos desaparecen.** Un tramo verificado cuya comprobación
  del commit sigue pendiente vuelve a mostrar `commit_check` («The commit
  check is still pending.»), notificado una vez tras su primera nueva
  comprobación horaria, y no hay tarjeta **Commit check · waits on you**
  (Comprobación del commit · te espera); `reopened` y
  `verified_before_dependency` no se muestran. El `verified` de un agente
  sobre un tramo verificado recibe la respuesta sin cambios y no ejecuta
  ninguna comprobación.
- **Una línea de repositorio con un carácter de control invisible o
  bidireccional**, o una rama con un espacio no ASCII, se puede volver a
  guardar en 0.9.37.
- **La página de un proyecto abierta por un enlace con la clave del
  proyecto** vuelve a guardar sus hitos abiertos, sus tramos desplegados y su
  última visita aparte de la página abierta desde la lista; lo que 0.9.38 ya
  unió se queda con la página de la lista.
- **Las líneas de creadores que 0.9.38 completó se quedan**, y 0.9.37 las
  usa.

<a id="downgrade-0-9-36"></a>

### Volver a 0.9.36 <kbd>Nuevo en 0.9.37</kbd>

Volver es seguro: `oar update --to 0.9.36` o `npm install -g
@oar-sh/oar@0.9.36`. En un checkout de git: `git checkout v0.9.36`, `npm ci`
y después un reinicio del relay. No hay ningún cambio de la base de datos que
deshacer. Lo que vuelve a cambiar:

- **Un tramo movido se queda donde se movió.** 0.9.36 lo muestra en el hito al
  que fue, en su lugar allí, con su id, estado, historial, enlaces,
  comprobaciones y dependencias; los dos hitos conservan su orden.
- **Los cambios del proyecto solo nombran adónde fue un tramo:** un
  movimiento aparece como «Slice <key> moved to <milestone>», sin el hito del
  que venía.
- **Con 0.9.36 los tramos no se pueden mover.** Su página no tiene
  **Move to milestone…** (Mover a un hito…), y el `update_project` de un
  agente omite `slices.move`: una llamada que solo mueve se rechaza con
  «update_project needs something to do: create, name, goal, milestones,
  slices, close_milestone or propose», y una llamada que hace más hace sus
  otros cambios y lista `slices.move` como ignorado.
- **Un movimiento en el proyecto de un relay emparejado** que ejecuta 0.9.37
  llega aquí a una suscripción `project_changed` como
  `warning on slice "<key>" (<id>)`.

<a id="downgrade-0-9-35"></a>

### Volver a 0.9.35 <kbd>Nuevo en 0.9.36</kbd>

Volver es seguro: `oar update --to 0.9.35` o `npm install -g
@oar-sh/oar@0.9.35`. En un checkout de git: `git checkout v0.9.35`, `npm ci`
y después un reinicio del relay. 0.9.35 arranca sobre la base de datos
actualizada tal como está: ignora las tablas y columnas nuevas y las deja
como están. Lo que vuelve a cambiar:

- **Termina o descarta antes las importaciones de proyectos.** 0.9.35 no
  tiene importaciones. Un borrador que hizo una importación aparece en
  **Projects** (Proyectos) como un borrador simple, sin **Confirm**
  (Confirmar) ni **Discard** (Descartar), y su clave sigue ocupada. La sesión
  de la importación sigue como una sesión de agente corriente, sin los límites
  de una importación. De vuelta en 0.9.36 el borrador vuelve a tener su
  **Confirm** y su **Discard**.
- **Reanuda antes un hito aparcado, o termínalo.** 0.9.35 muestra un hito
  aparcado como uno abierto, sin la marca **parked** (aparcado). Sus tramos
  vuelven a contar en el progreso del proyecto, y a un agente que pide el
  siguiente tramo se le puede dar uno de ellos. Un agente no puede aparcar ni
  reanudar: una llamada que solo aparca o reanuda se rechaza con
  «update_project needs something to do: create, name, goal, milestones,
  slices or close_milestone», y un aparcamiento dentro de una llamada que hace
  más se omite. De vuelta en 0.9.36 el hito vuelve a estar aparcado.
- **Con 0.9.35 no se cuenta el consumo.** La página de un proyecto no tiene
  la parte **Usage** (Consumo), y los turns ejecutados con 0.9.35 no se
  cuentan nunca, tampoco después de volver a actualizar. Lo que se contó antes
  se queda en la base de datos y vuelve a verse en 0.9.36.
- **Las reglas permanentes se guardan, pero no se entregan.** 0.9.35 no pone
  las reglas de un proyecto en el primer prompt de una sesión; los agentes
  siguen leyéndolas con `read_project`. Una regla que propuso un agente no
  tiene tarjeta con 0.9.35 y espera; de vuelta en 0.9.36 su tarjeta vuelve a
  aparecer.
- **Responde antes a una mudanza que espera a que la aceptes.** 0.9.35 no
  puede mostrarla ni aceptarla. El relay del que viene el proyecto pregunta
  por la mudanza, oye que este relay no la conoce y la termina: el proyecto se
  queda allí y vuelve a aceptar escrituras, y aquí no llega nada. De vuelta en
  0.9.36 su tarjeta vuelve a aparecer, y **Accept** (Aceptar) entonces solo la
  retira.

<a id="downgrade-0-9-34"></a>

### Volver a 0.9.34 <kbd>Nuevo en 0.9.35</kbd>

Volver es seguro: `oar update --to 0.9.34` o `npm install -g
@oar-sh/oar@0.9.34`. En un checkout de git: `git checkout v0.9.34`, `npm ci`
y después un reinicio del relay. 0.9.34 arranca sobre la base de datos
actualizada tal como está: ignora las tablas y columnas nuevas y las deja
como están. Lo que vuelve a cambiar:

- **Los proyectos no se ven, pero no se pierden.** 0.9.34 no tiene vista de
  proyectos, ni página de proyecto, ni acciones de proyecto en `relay_tool`.
  Los proyectos, su historial, el proyecto de las sesiones y las tarjetas
  archivadas se quedan en la base de datos. Una tarjeta creada con 0.9.34 en
  una sesión que trabaja en un proyecto se sigue archivando bajo su tramo. De
  vuelta en 0.9.35, vuelven a estar ahí.
- **Las actualizaciones que esperan a un relay emparejado siguen
  esperando.** 0.9.34 no las entrega. De vuelta en 0.9.35 salen al arrancar,
  en orden; una que lleva más de 14 días esperando se descarta en su lugar, y
  la sesión que la hizo recibe aviso.
- **Resuelve una mudanza antes de volver.** Una mudanza sin resolver queda
  abierta con 0.9.34, y nada pregunta al otro relay por ella. De vuelta en
  0.9.35 la mudanza se retoma al arrancar y se resuelve como de costumbre.
  Resuelve o termina antes una mudanza si puedes.
- **Un proyecto en pausa ya no retiene sesiones de agentes** con 0.9.34; no
  hay tarjeta y la sesión arranca.

<a id="downgrade-0-9-33"></a>

### Volver a 0.9.33 <kbd>Nuevo en 0.9.34</kbd>

Volver atrás es seguro: `oar update --to 0.9.33` o
`npm install -g @oar-sh/oar@0.9.33`. En un checkout de git:
`git checkout v0.9.33`, `npm ci` y luego un reinicio del relay. 0.9.34 no añade
ninguna migración ni ninguna tabla. Lo que cambia al volver:

- **0.9.33 conserva los derechos guardados y los ignora.** El nivel de
  **Create session groups** (Crear grupos de sesiones) sigue en la base de
  datos, y cada **Allow for this session** (Permitir en esta sesión) sigue junto
  a los desbloqueos de relays de la conversación. 0.9.33 no los muestra en
  ningún sitio, ni en Settings ni en `list_relays`, no los cuenta como un relay
  desbloqueado (un relay bloqueado sigue bloqueado) y solo los quita junto con
  los desbloqueos de esa conversación. De vuelta en 0.9.34, el nivel y las
  sesiones permitidas vuelven a estar ahí.
- **En 0.9.33 los agentes no crean grupos.** Un agente que inicia una sesión
  nombrando un grupo que no existe obtiene la sesión sin grupo, con una nota de
  que solo tú creas grupos; no aparece ninguna tarjeta, sea cual sea el nivel
  guardado. Los grupos que los agentes crearon en 0.9.34 se quedan; también
  0.9.33 quita uno en cuanto su última sesión lo deja.

<a id="downgrade-0-9-32"></a>

### Volver a 0.9.32 <kbd>Nuevo en 0.9.33</kbd>

`oar update --to 0.9.32` basta, y `npm install -g @oar-sh/oar@0.9.32`
funciona igual. En un checkout de git: `git checkout v0.9.32`, `npm ci` y luego
reiniciar el relay.

- **Ningún paso en la base de datos.** 0.9.33 no añade ninguna migración ni
  ningún ajuste, y no guarda ninguna opción de Copilot: prepara cada sesión de
  Copilot cuando arranca.
- **Copilot vuelve a fallar con Copilot CLI 1.0.113 y posteriores.** 0.9.32
  arranca el runtime de Copilot como lo necesitan las CLI antiguas, y estas lo
  rechazan: todos los turns de Copilot y de OpenAI fallan, y la lista de modelos
  y la importación de sesiones también fallan. Con 0.9.32 solo funciona una
  Copilot CLI de 1.0.112 o anterior, y 0.9.33 vuelve a rechazar esa.
- **`oar update --to 0.9.32` lo ejecuta 0.9.33.** Instala con `--ignore-scripts`, y en
  Termux, ARM de 32 bits y FreeBSD comprueba primero las herramientas de
  compilación. Cuando el binding de 0.9.32 no compila, conserva el binding con el
  que funciona el relay (ambos vienen con better-sqlite3 13.0.3), y 0.9.32
  arranca con él. Las actualizaciones posteriores las ejecuta de nuevo 0.9.32,
  sin esa comprobación. Si en su lugar usas `npm install -g @oar-sh/oar@0.9.32`, ejecuta después
  `oar build-native` en Termux, ARM de 32 bits y FreeBSD.
- **La página vuelve a cargar sus bibliotecas desde jsDelivr y cdnjs**, sin la
  política de página, y las imágenes y los vídeos que un agente enlaza desde otro
  sitio se cargan de nuevo, en el chat y en **🖼️ Media**.
- **Una fila de estado del SDK vacía** puede volver a escribirla un arranque de
  0.9.32; 0.9.32 la lee como antes.

<a id="downgrade-0-9-31"></a>

### Volver a 0.9.31 <kbd>Nuevo en 0.9.32</kbd>

Basta con `oar update --to 0.9.31`, y `npm install -g @oar-sh/oar@0.9.31`
también funciona. En un checkout de git: `git checkout v0.9.31`, `npm ci`, y
luego un reinicio del relay.

- **Ningún paso en la base de datos.** 0.9.32 no añade ninguna migración y no
  guarda nada que 0.9.31 no pueda leer. Un turn que falló por estar atascado
  conserva su nota.
- **El límite de vistas previas vuelve a ser `previews.maxLive`.** 0.9.31 no
  lee **Maximum live previews** (Máximo de vistas previas en vivo); el valor
  guardado se queda en la base de datos y no hace nada. El límite es
  `previews.maxLive` de `config.json`, o 8 sin él, y `previews.maxLive: 0`
  vuelve a significar 8. Las vistas previas activas siguen hasta que se
  cierran. De vuelta en 0.9.32, el valor guardado del control deslizante
  vuelve a aplicarse.
- **Las barras de Claude pueden volver a desaparecer.** 0.9.31 muestra la
  lectura de Claude guardada tal cual, incluida una barra conservada de un turn
  anterior, sin la nota sobre su antigüedad, y una cuya ventana ya se
  reinició, hasta que el siguiente turn de Claude la sustituye. A partir de
  ahí, un turn que solo lee algunos de los límites vuelve a sustituir las
  barras, y cada turn de Claude vuelve a recorrer las transcripciones al
  terminar. Una tarjeta sin barras vuelve a decir que la sesión se identifica
  con una clave de API o un proveedor externo, también cuando la lectura
  guardada es una lectura de los límites que falló o agotó el tiempo.
- **`relay_info` vuelve a listarlo todo.** Nombra `provider` y `verbose`,
  cuando un agente los pasa, en `ignored`, y los resultados de `relay_tool`
  vuelven a tener sangría.
- **Grok** vuelve a cortar los resultados de herramientas en 20.000 bytes,
  salvo que el entorno del worker fije `GROK_MAX_MCP_OUTPUT_BYTES` o
  `MAX_MCP_OUTPUT_BYTES`. La primera
  llamada a una herramienta del relay en un chat nuevo puede volver a fallar,
  el texto alrededor de una llamada a herramienta vuelve a quedar pegado, y la
  tarjeta de consumo ya no dice por qué no tiene cifra.
- **La Inbox se abre en All.** 0.9.31 no lee la vista de la Inbox que 0.9.32
  guarda en el navegador, y 0.9.32 eliminó la clave antigua con tu elección de
  **Mine** (Mías) o **Agents** (Agentes). **Unanswered** (Sin responder),
  **This relay** (Este relay), los grupos y el plegado no están. De
  vuelta en 0.9.32, la Inbox vuelve tal como la dejaste; un **Mine** o
  **Agents** que eligieras mientras tanto con 0.9.31 se descarta.
- **🔥 vuelve a 5 minutos.** 0.9.31 ignora la ventana que fijaste y usa sus 5
  minutos fijos; se conserva si 🔥 está activado o no. De vuelta en 0.9.32,
  vuelve la ventana que habías fijado.
- **Un turn de Claude en silencio vuelve a retener el chat** hasta que pulses
  **Stop** (Detener) y, cuando Claude Code ignora la detención, hasta **☠️
  Kill session** (Matar la sesión). 0.9.31 solo anota ese silencio en el log
  del worker.
- **Relays emparejados:** una Inbox con 0.9.32 lista sin grupos los elementos
  de un relay con 0.9.31, y una Inbox con 0.9.31 ignora los grupos que envía
  un relay con 0.9.32.

<a id="downgrade-0-9-30"></a>

### Volver a 0.9.30 <kbd>Nuevo en 0.9.31</kbd>

Basta con `oar update --to 0.9.30`, y `npm install -g @oar-sh/oar@0.9.30`
también funciona. En un checkout de git: `git checkout v0.9.30`, `npm ci`, y
luego un reinicio del relay.

- **Ningún paso en la base de datos.** 0.9.31 no añade ninguna migración y no
  guarda nada que 0.9.30 no lea. Los chats compactados se quedan en el
  proveedor con el que se crearon.
- **El interruptor de Copilot conserva su valor.** Hay un caso distinto:
  cuando la actualización de la base de datos que mantiene Copilot activado en
  un relay en uso falló con 0.9.31, el interruptor sigue sin valor. 0.9.30
  vuelve a ejecutar esa actualización al arrancar y, si funciona, mantiene
  Copilot activado, como haría el siguiente arranque de 0.9.31. Si vuelve a
  fallar, 0.9.30 no mantiene Copilot desactivado: decide el interruptor a
  partir de la CLI de Copilot (activado si está instalada y se ha ejecutado una
  vez, desactivado si no) y guarda esa respuesta. Si tampoco se puede guardar
  esa respuesta, 0.9.30 se detiene justo después de arrancar, porque su
  primera lectura del interruptor lanza un error.
- **De vuelta en 0.9.31,** el interruptor tiene el valor que tenía.

<a id="downgrade-0-9-29"></a>

### Volver a 0.9.29 <kbd>Nuevo en 0.9.30</kbd>

Basta con `oar update --to 0.9.29`, y `npm install -g @oar-sh/oar@0.9.29`
también funciona. En un checkout de git: `git checkout v0.9.29`, `npm ci`, y
luego un reinicio del relay.

- **Ningún paso en la base de datos.** 0.9.29 arranca y funciona con la base
  de datos tal como está. El ajuste que guarda el interruptor de Copilot es uno
  que 0.9.29 nunca lee.
- **Copilot vuelve a estar activado,** diga lo que diga su interruptor, como
  siempre lo estuvo en 0.9.29, y los chats de Copilot vuelven a aceptar
  mensajes.
- **Los chats vacíos vuelven a moverse,** al guardar unos ajustes, nunca al
  arrancar. Cada guardado en la pestaña de Grok pasa los chats que aún no han
  enviado ningún mensaje de Copilot a Grok mientras Grok está activado, y de
  Grok a Copilot mientras está desactivado. Desactivar Claude o Claude API y
  quitar la clave de OpenAI, Cursor, DeepSeek o Claude API pasan a Copilot los
  chats vacíos de ese proveedor. Así, un chat vacío que se quedó en Grok
  mientras estaba desactivado en 0.9.30 se mueve en el siguiente guardado de la
  pestaña de Grok, no solo al volver a desactivarlo; en los demás proveedores
  solo se mueve al volver a desactivarlo o al quitar la clave.
- **De vuelta en 0.9.30,** el interruptor tiene el valor que tenía.

<a id="downgrade-0-9-28"></a>

### Volver a 0.9.28 <kbd>Nuevo en 0.9.29</kbd>

Basta con `oar update --to 0.9.28`, y `npm install -g @oar-sh/oar@0.9.28`
también funciona. En un checkout de git: `git checkout v0.9.28`, `npm ci`, y
luego un reinicio del relay.

- **Ningún paso en la base de datos.** Ambas versiones usan el mismo esquema.
- **Las notificaciones push siguen funcionando.** 0.9.28 vuelve a traer el
  paquete `web-push` y firma con las mismas claves de la base de datos, así
  que los mismos dispositivos siguen recibiendo notificaciones.
- **Archivar ya no cancela los mensajes en cola:** en 0.9.28, un prompt
  programado, un evento o un mensaje de seguimiento en la cola de una
  conversación que archives puede volver a iniciarla.

<a id="downgrade-0-9-27"></a>

### Volver a 0.9.27 <kbd>Nuevo en 0.9.28</kbd>

Basta con `oar update --to 0.9.27`, y `npm install -g @oar-sh/oar@0.9.27`
también funciona. En un checkout de git: `git checkout v0.9.27`, y luego un
reinicio del relay.

- **Ningún paso en la base de datos.** 0.9.27 ignora las tres columnas que
  añadió la migración 0042.
- **Las respuestas tardías se detienen.** Una respuesta tardía que se registró
  pero aún no se entregó se queda sin entregar. Un prompt enviado sin esperar
  vuelve a despertar a un agente que vigila con `turn_end`, como antes de
  0.9.28.
- **La protección contra bucles vuelve a estar fija en 30.** 0.9.27 ignora el
  ajuste **Loop guard** (Protección contra bucles) y las conversaciones para
  las que respondiste **Allow for this session** (Permitir en esta sesión):
  pregunta tras 30 prompts en todas las conversaciones. Ambos se quedan
  guardados para una actualización posterior.
- **Los interruptores vuelven como estaban.** 0.9.27 vuelve a leer sus valores
  de funciones guardados, ya que no se borró nada: un interruptor que tenías
  desactivado vuelve a estar desactivado allí.
- **El motor de extensión vuelve.** 0.9.27 vuelve a leer el **Copilot engine**
  (Motor de Copilot) guardado, y su `oar copilot` vuelve a escribir el
  envoltorio global en `~/.copilot/extensions/web-relay/` en su siguiente
  ejecución.
- **La CLI de Copilot se queda.** Una CLI instalada desde **Settings → Providers
  → Copilot** (Ajustes → Proveedores → Copilot) sigue instalada, y 0.9.27 la
  usa. Allí la fila vuelve a ser de solo lectura, y una CLI instalada o
  actualizada mientras el relay se ejecuta necesita un reinicio del relay. En
  macOS, 0.9.27 solo busca en `~/Library/Application Support/copilot/pkg`, no en
  `~/Library/Caches/copilot/pkg`, donde la CLI guarda sus versiones, y por eso
  recurre al motor de extensión.
- **Volver a 0.9.28** después de eso: un prompt que envió 0.9.27, y cuya
  respuesta no recibió ninguna espera, recibe entonces su respuesta tardía,
  siempre que 0.9.27 todavía la conservara (un día). Uno cuya respuesta sí
  recibió una espera, no.

<a id="downgrade-0-9-26"></a>

### Volver a 0.9.26 <kbd>Nuevo en 0.9.27</kbd>

Basta con `oar update --to 0.9.26`, también con npm 12: 0.9.26 no ejecuta
ningún script de instalación. `npm install -g @oar-sh/oar@0.9.26` también
funciona, y donde el instalador puso OAR en `~/.oar/npm`, también
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.26 sh`. En un checkout de git:
`git checkout v0.9.26`, y luego un reinicio del relay.

- **Quita primero los relays emparejados.** En **Settings → Relays** (Ajustes
  → Relays), quita cada relay emparejado antes de volver atrás, y vuelve a
  emparejarlos después. 0.9.26 no conoce las claves, y una vez por minuto
  envía su propio token del relay a cada relay emparejado que entiende que usa
  ese token. 0.9.27 guarda en su lugar sus emparejamientos con clave y sin
  token con un marcador de posición fijo, así que 0.9.26 envía eso, el otro
  relay lo rechaza y la fila muestra *unauthorized* (no autorizado); pero una
  entrada editada a mano seguiría recibiendo el token.
- **El token del relay.** 0.9.26 lee su token de `config.json`, que ya no
  contiene ninguno, así que se inventa uno en cada arranque y responde `401` a
  todo el mundo. Ejecuta allí `oar setup --new-token`: escribe un token nuevo en
  `config.json` y lo muestra.
- **Los navegadores vuelven a iniciar sesión.** 0.9.26 no conoce las sesiones
  del navegador: ignora la tabla que añadió la migración 0041, y todos los
  navegadores reciben el cuadro de inicio de sesión. Inicia sesión con el token
  de `oar setup --new-token`.
- **Ningún paso en la base de datos.** 0.9.26 ignora lo que 0.9.27 añadió a la
  base de datos.
- **Volver a 0.9.27** después de eso: el token que `oar setup --new-token`
  escribió en `config.json` vuelve a ser el token del relay, como hash, y la
  interfaz web dice *The relay token was changed outside OAR*: descártalo si
  fuiste tú. El token que habías creado en 0.9.27 antes de volver atrás ya no
  funciona.

<a id="downgrade-0-9-25"></a>

### Volver a 0.9.25 <kbd>Nuevo en 0.9.26</kbd>

Basta con `oar update --to 0.9.25`, también con npm 12: 0.9.25 no ejecuta
ningún script de instalación. `npm install -g @oar-sh/oar@0.9.25` también
funciona, y donde el instalador puso OAR en `~/.oar/npm`, también
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.25 sh`. En un checkout de git:
`git checkout v0.9.25`, y luego un reinicio del relay.

- **Ningún paso en la base de datos.** 0.9.26 no tiene ninguna migración.
- **Lo que 0.9.25 hace de otra forma.** Los ajustes vuelven a sus antiguos
  lugares en **General**, con sus valores, y un navegador que tenía abierta
  **Appearance** (Apariencia) por última vez abre **General**. Las fórmulas
  vuelven a seguir las reglas de 0.9.25, y las respuestas de Claude, Claude
  API y DeepSeek en *plan* con líneas de lista vuelven a recibir tableros del
  plan. Los tableros creados en 0.9.26 conservan su plan completo.

<a id="downgrade-0-9-24"></a>

### Volver a 0.9.24 <kbd>Nuevo en 0.9.25</kbd>

Basta con `oar update --to 0.9.24`, también con npm 12: 0.9.24 no ejecuta
ningún script de instalación. Donde el instalador puso OAR en `~/.oar/npm`,
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.24 sh` hace lo mismo. En una copia
de git: `git checkout v0.9.24`, y luego `npm ci`.

- **Ningún paso en la base de datos.** 0.9.24 ignora las tablas y columnas
  nuevas. Los triggers de la migración 0039 se quedan y siguen anotando los
  mensajes nuevos para el índice, que 0.9.25 procesa cuando vuelvas a
  actualizar. Si alguna vez quitas el índice a mano, elimina primero sus dos
  triggers y luego sus tres tablas: una tabla eliminada antes que su trigger
  hace fallar cada mensaje nuevo.
- **Lo que 0.9.24 no tiene.** No hay galería ni límite diario de imágenes: los
  turns de imagen vuelven a funcionar sin límite, y uno fallido vuelve a la cola
  como antes de 0.9.25. Tus ajustes predefinidos de imagen y el límite quedan
  guardados para una actualización posterior.

<a id="downgrade-0-9-23"></a>

### Volver a 0.9.23 <kbd>Nuevo en 0.9.24</kbd>

0.9.23 necesita el script de instalación de koffi, y `oar update --to 0.9.23` de
0.9.24 no pasa ningún `--allow-scripts`. Con npm 12, koffi se queda entonces sin
él. Vuelve atrás con npm en su lugar:

```bash
npm install -g @oar-sh/oar@0.9.23 --allow-scripts=koffi
```

Donde el instalador puso OAR en `~/.oar/npm`, vuelve a ejecutar el instalador,
`curl -fsSL oar.sh/install | OAR_VERSION=0.9.23 sh`, que permite los scripts por
sí mismo. Con npm 10 u 11 basta con `oar update --to 0.9.23`. En un checkout de
git: `git checkout v0.9.23` y después `npm ci`.

- **Ningún paso de base de datos.**
- **Las elecciones de modelos hechas en 0.9.24 no vuelven atrás.** Para Claude,
  Claude API, Cursor, Grok y DeepSeek, 0.9.23 muestra los modelos que estaban
  activados en la actualización, y OpenAI vuelve a ofrecer todos los modelos.
  Copilot conserva sus elecciones.
- **La carpeta de los SDK.** 0.9.23 no usa `sdks/` en la carpeta de estado.
  Elimínala cuando ya no se ejecute ningún relay 0.9.24.

<a id="downgrade"></a>

### Volver a 0.9.22 <kbd>Nuevo en 0.9.23</kbd>

0.9.22 necesita los scripts de instalación de `@oar-sh/oar`, better-sqlite3 y
koffi, y `oar update --to 0.9.22` de 0.9.23 solo nombra koffi. Con npm 12, el
módulo de SQLite antiguo se queda entonces sin binding y el relay no arranca.
Vuelve atrás con npm, que conserva la lista antigua:

```bash
npm install -g @oar-sh/oar@0.9.22 --allow-scripts=@oar-sh/oar,better-sqlite3,koffi
```

Donde el instalador puso OAR en `~/.oar/npm`, vuelve a ejecutar el instalador en
su lugar, `curl -fsSL oar.sh/install | OAR_VERSION=0.9.22 sh`: pasa la misma
lista. Con npm 10 u 11 basta con `oar update --to 0.9.22`. La base de datos no
necesita ningún paso.

<a id="channels"></a>

## Canales

Hay dos canales, *stable* (estable) y *beta*. Una versión beta tiene el aspecto
`0.9.19-beta.1` y se ordena por debajo de la versión estable con el mismo número.

Un relay no tiene ningún ajuste de canal. Sigue el canal de la versión que ejecuta: una
versión beta sigue beta, cualquier otra sigue stable. Eso vale para su propia comprobación
y para `oar update`.

| Quieres | Haz esto |
|---|---|
| Beta desde el principio | Instala con `OAR_CHANNEL=beta`; consulta [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#unix-options) |
| Pasar una instalación estable a beta | `oar update --beta` una vez |
| Quedarte en beta | Nada |
| Volver a stable | `oar update --to <stable version>`, por ejemplo `oar update --to 0.9.10`. Un relay con una versión estable vuelve a seguir stable |

A un relay beta se le ofrece la versión que el manifiesto liste bajo beta, siempre
que sea más reciente que la que está en marcha. Cuando la entrada beta lista una versión estable,
como hacen ambas entradas para 0.9.19, un relay beta pasa a ella y sigue stable a partir
de entonces. Pasar a una versión más antigua necesita `--to`.

<a id="touches"></a>

## Lo que una actualización no toca

| | Tras una actualización |
|---|---|
| Carpeta de estado, configuración, archivos subidos, registros | Intactos. Consulta [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29) |
| Datos que una versión anterior guardaba dentro del paquete | <kbd>Nuevo en 0.9.14</kbd> Se copian a `data/rescued-package-data/<time>/` mientras se instala la actualización, antes de que npm elimine la versión antigua, y se adoptan en el siguiente arranque. <kbd>Nuevo en 0.9.23</kbd> Ya no se copian: desde 0.9.13 o anterior, cópialos tú antes. Consulta [Notas de actualización de 0.9.23](#upgrade-0-9-23) |
| Base de datos | Se conserva. Las migraciones que necesita una versión se ejecutan solas en el primer arranque. <kbd>Nuevo en 0.9.20</kbd> Antes de ellas, el primer arranque de una versión nueva copia la base de datos en `backups/` y conserva las dos últimas copias. Consulta [Copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) |
| App instalada | La interfaz web viene del relay, así que cambia con él. La app instalada cambia a la versión nueva cuando arranca; no la reinstalas. Consulta [Instalar como app](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#updates) |
| Sesiones en marcha | Consulta más abajo |
| SDK de agentes | <kbd>Nuevo en 0.9.24</kbd> Las versiones que corresponden a la nueva versión se descargan en su primer arranque, en segundo plano, para los proveedores en uso. El relay conserva también la versión anterior y elimina las más antiguas. Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks) |
| CLI de proveedores | No se actualizan. Consulta más abajo |

<a id="sessions"></a>

### Sesiones que estaban en marcha

El reinicio espera hasta que no haya ningún turn en curso, y luego el relay vuelve a arrancar con
el código nuevo. Los procesos de agente que se iniciaron antes de la actualización tienen el
código antiguo hasta que vuelven a arrancar. El agente de una sesión conoce sus herramientas cuando
arranca. La versión 0.9.10 es un ejemplo: una sesión que ya estaba en marcha
antes de la actualización no ofrece ni `subscribe` ni `usage` de
[`remote_relay`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29) (ahora `relay_tool`)
hasta que su agente se reinicia. En 0.9.11, un worker iniciado antes de la actualización no puede informar de sus
[tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#restart) al relay reiniciado. En 0.9.12, la
[consola](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#console) de un comando necesita un
agente iniciado tras la actualización, y lo mismo los terminales de Grok en el panel de tareas.
En 0.9.13, la [marca de un comando canalizado a
`tail`](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29#tail) necesita un agente iniciado
tras la actualización, porque es el agente el que informa de la línea de comandos.
[**Kill session**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#kill) (Matar la sesión) en una sesión inactiva la reinicia, y el siguiente mensaje
arranca un agente nuevo. Consulta
[Reinicios y reanudación](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29).

<kbd>Nuevo en 0.9.21</kbd> A partir de 0.9.21, el relay lo hace por sí mismo: en cuanto una
sesión está inactiva, sustituye un proceso de agente que ejecuta código antiguo
por uno con el código nuevo, normalmente unos 10 minutos después del último
turn de la sesión. La conversación y sus mensajes se conservan; no hace falta
hacer nada a mano. Esto cubre también los procesos iniciados antes de la
actualización a 0.9.21. <kbd>Nuevo en 0.9.48</kbd> También se sustituye una sesión que
siempre está ocupada, unos segundos después de que termine uno de sus turns.
Consulta
[Los workers tras una actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle).

<a id="provider-clis"></a>

### CLI de proveedores

OAR solo se actualiza a sí mismo. Las herramientas de línea de comandos de [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#cli), [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#cli) y [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#needs)
son programas aparte; consulta
[Instalar o actualizar la CLI de un proveedor](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29#cli).

<a id="caveats"></a>

## Conviene saber

- **Cursor en una instalación global.** <kbd>Nuevo en 0.9.14</kbd> Los almacenes de agentes de Cursor
  viven en `cursor-agents`, en la carpeta de datos del relay, así que una actualización ya no
  los reemplaza. Antes de 0.9.14 estaban por defecto dentro de la carpeta del paquete,
  y una conversación cuyo almacén eliminaba una actualización recibía un agente nuevo. Consulta
  [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#outside) y
  [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28ES%29).
- **Windows.** Una instalación global ejecuta el relay desde la carpeta de estado de OAR
  (`%APPDATA%\oar`), no desde la carpeta del paquete, así que una actualización puede reemplazar el
  paquete mientras el relay está en marcha. Las entradas de inicio automático arrancan el paquete
  instalado; consulta [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29).

<a id="checkout"></a>

## Un checkout de git

Un checkout nunca se actualiza solo, y ni **Update** ni `oar update` funcionan
en él. Haz pull, instala y luego reinicia el relay con [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#restart) (Reiniciar el relay web) en el
menú `︙` de una conversación:

```bash
git pull
npm install
```

<kbd>Nuevo en 0.9.20</kbd> El primer arranque de cada commit nuevo hace una copia de
seguridad de la base de datos en `server/backups/` antes de las migraciones,
como hace una versión nueva en una instalación global. Consulta [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#checkout).

<a id="upgrade-notes"></a>

## Notas de actualización

Los pasos que una actualización necesita de ti, empezando por la versión más reciente. Las versiones que no aparecen
no necesitan ninguno.

<a id="upgrade-0-9-48"></a>

### 0.9.48 <kbd>Nuevo en 0.9.48</kbd>

0.9.48 no necesita nada de ti en una instalación global. Lo que cambia:

- **Dos migraciones de la base de datos, 0079 y 0080;** la versión de esquema
  es 80. Añaden columnas y no cambian ningún dato: la rama de destino propia
  de un tramo (vacía para cada tramo existente, que conserva la rama de
  destino del proyecto) y **Keep awake** (desactivado para cada sesión
  existente). Con las copias de seguridad activadas, el relay escribe primero
  una copia de la base de datos con el nombre de 0.9.47
  (`oar-0.9.47-<date and time>-pre-update.db`); es la que usa
  [volver a 0.9.47](#downgrade-0-9-47). Con las copias de seguridad
  desactivadas, ejecuta antes [`oar backup`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#backup).
- **Los workers de las sesiones ocupadas se reinician una vez** entre dos
  turns tras la actualización, para que [ejecuten el código
  nuevo](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle). Los temporizadores
  puestos con CronCreate o ScheduleWakeup del propio Claude Code terminan
  entonces; usa programaciones del relay para lo que deba sobrevivir a un
  reinicio.
- **Ningún valor predeterminado cambia para lo que tienes:** **Stop idle
  session workers after** empieza en **Never**.
- **Relays emparejados:** la rama de destino de un tramo necesita el relay de
  origen del proyecto en 0.9.48; uno más antiguo la rechaza.

<a id="upgrade-0-9-47"></a>

### 0.9.47 <kbd>Nuevo en 0.9.47</kbd>

0.9.47 no necesita nada de ti en una instalación global, salvo que scripts o
agentes tuyos envíen prompts a sesiones con un token de agente. Lo que cambia:

- **Dos migraciones de la base de datos, 0077 y 0078;** la versión de esquema
  es 78. Añaden columnas y no cambian ningún dato: una descripción por
  secreto, el modo de un enlace de bot (*all* para cada enlace existente) y el
  canal por el que llegó un mensaje. Con las copias de seguridad activadas, el
  relay escribe primero una copia de la base de datos con el nombre de 0.9.46
  (`oar-0.9.46-<date and time>-pre-update.db`); es la que usa
  [volver a 0.9.46](#downgrade-0-9-46). Con las copias de seguridad
  desactivadas, ejecuta antes [`oar backup`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#backup).
- **Un prompt directo con un token de agente se rechaza** con 403
  `AUTH_RELAY_TOOL_REQUIRED`. Usa `relay_tool` `send` o, para tus propios
  scripts con `oar agent-token`, activa **Direct prompts from host
  scripts**. Consulta [Prompts de agentes y scripts](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#prompts).
- **`notify` aparece en una sesión solo después de que su worker se reinicie
  una vez vinculado un bot.** Una sesión cuyo worker arrancó antes de que se
  vinculara un bot a un chat no lo ofrece hasta su siguiente arranque.
- **Ningún valor predeterminado cambia para lo que tienes:** **Direct prompts
  from host scripts** empieza desactivado, cada enlace de bot sigue enviando
  cada respuesta, y ninguna pipeline se salta un paso fallido salvo que diga
  `failure: { skip: true }`.

<a id="upgrade-0-9-46"></a>

### 0.9.46 <kbd>Nuevo en 0.9.46</kbd>

0.9.46 no necesita nada de ti en una instalación global, pero a partir de
ahora un OAR más antiguo rechaza una base de datos que escribió uno más
nuevo, y un `oar` más antiguo en tu `PATH` se niega a ejecutar el relay. Lo
que cambia:

- **En el primer arranque se ejecutan cuatro migraciones de la base de
  datos, 0073–0076.** 0073 añade la tabla del interruptor
  **Agents may run and control** de las pipelines (una pipeline sin fila lo
  tiene desactivado); 0074 añade a la queue dos columnas para cuándo
  empezaron un turn y su primera herramienta, un contador a los eventos del
  relay y un índice; 0075 añade la selección de herramientas de una sesión
  (vacía para cada sesión anterior: todas sus herramientas siguen
  activadas); 0076 añade las tablas para los scripts propios de una pipeline
  y sus revisiones (`pipeline_scripts`, `pipeline_script_revisions`) y la
  columna `pipeline_runs.scripts_json` (vacía para cada ejecución anterior).
  Añaden tablas, columnas y un índice y no cambian ningún dato.
- **La base de datos anota su versión de esquema** (76 para 0.9.46) y
  `/api/status` la muestra como `schemaVersion`. Un OAR más antiguo que ese
  esquema se niega a arrancar sobre la base de datos: no cambia nada en ella
  y se detiene con el código de salida 78 y `DB_SCHEMA_NEWER`. 0.9.45 y
  anteriores no la leen, así que [volver a 0.9.45](#downgrade-0-9-45) sigue
  funcionando; volver a 0.9.46 desde una versión posterior que añada
  migraciones significa restaurar una copia de seguridad hecha antes de que
  esa versión se ejecutara por primera vez. Consulta
  [Instalar y arrancar](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#starting).
- **Haz una copia de seguridad antes de actualizar.** Con las copias de
  seguridad activadas, el relay copia la base de datos antes de que una
  versión nueva se ejecute por primera vez, con el nombre de la versión que
  se ejecutaba antes (`oar-0.9.45-<date and time>-pre-update.db`). Con las
  copias desactivadas, o para una copia propia, ejecuta antes
  [`oar backup`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#backup).
- **Un `oar` comprueba su versión frente al relay** antes de cada comando
  (solo lo hacen 0.9.46 y posteriores). Uno más antiguo que el esquema del
  relay o de la base de datos rechaza los comandos que ejecutan el relay o
  escriben sus datos, con el código de salida 78 y `CLI_VERSION_MISMATCH`.
  Justo después de `npm install -g`, el `oar` nuevo junto al relay antiguo
  que sigue en marcha solo rechaza `start`; `oar update` y `oar restart`
  pasan el relay a la versión nueva como antes. Consulta
  [Comprobación de versión](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#version-check) y
  [Otro oar en esta máquina](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#another-oar).
- **Los archivos temporales de la base de datos pasan a `tmp/` en la carpeta
  de datos,** en el propio disco de la base de datos, que ahora necesita el
  espacio; una unidad TEMP del sistema llena ya no hace fallar las
  escrituras en la base de datos. Consulta
  [Relay en pausa](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#storage-hold).
- **El relay descarga Claude Agent SDK 0.3.354** en su primer arranque, como
  en cada subida de versión del SDK.
- **Relays emparejados:** un agente lee o escribe los
  [scripts propios de una pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#scripts) en un relay
  emparejado solo cuando ese relay ejecuta 0.9.46 o posterior; uno más
  antiguo se rechaza con 409 `REMOTE_RELAY_UNSUPPORTED` antes de enviar
  nada.
- **Nada de lo que tienes cambia por defecto:** cada sesión conserva todas
  sus herramientas, los valores predeterminados de herramientas están todos
  activados, la lista de carpetas seguras está vacía,
  **Agents may run and control** está desactivado en cada pipeline, y el
  nuevo límite diario de audio es de USD 2.
- **No hay paquetes nuevos.** El `package.json` y el `package-lock.json` de
  la raíz solo cambian su versión. El botón **Update** de
  0.9.45 y `oar update` instalan 0.9.46 como antes.
- **Si vienes de 0.9.44 o anterior,** también se aplican las
  [notas de 0.9.45](#upgrade-0-9-45).
- **Volver a 0.9.45** es posible. Consulta
  [Volver a 0.9.45](#downgrade-0-9-45).

<a id="upgrade-0-9-45"></a>

### 0.9.45 <kbd>Nuevo en 0.9.45</kbd>

0.9.45 no necesita nada de ti en una instalación global, pero un
emparejamiento por debajo de *full* rechaza más, e iniciar un chat de
Claude, Claude API o DeepSeek con `auto` se rechaza. Lo que cambia:

- **En el primer arranque se ejecutan nueve migraciones de la base de datos,
  0061–0064, 0066–0068, 0070 y 0072.** 0061 añade las pipelines, sus
  revisiones y permisos; 0062 sus ejecuciones y pasos; 0063 las sesiones que
  reutilizan los pasos de pipeline, una referencia a la pipeline en una
  sesión y la cola de GPU; 0064 el almacén de secretos; 0066 los webhooks de
  las pipelines y un tipo de destino en los horarios del relay; 0067 los
  archivos que los pasos se pasan y sus copias entre relays, y columnas de
  pipeline en las reservas de imágenes; 0068 los grupos que este relay ha
  vinculado a proyectos de relays emparejados; 0070 la política de
  herramientas de una sesión (solo se fija en las sesiones que crea una
  pipeline); 0072 dos tablas para los interruptores: el valor que se dio a
  cada interruptor y el registro de sus cambios (un interruptor sin valor
  allí está apagado). Añaden tablas y columnas y no cambian datos.
- **Al principio no hay carpeta de pipelines,** así que los pasos de script
  se ejecutan en la raíz del workspace (un relay sin ninguna de las dos no
  ejecuta scripts). Fija **⚙️ Settings → Security → Pipeline folder**
  (Ajustes → Seguridad → Carpeta de pipelines) para mantener el trabajo de
  las pipelines en una carpeta propia. Consulta
  [La carpeta de pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#folder).
- **Relays emparejados con versiones distintas.** Los pasos de script, las
  llamadas y `offline: skip` en un relay emparejado necesitan ese relay en
  0.9.45, *Full* en ambos sentidos y **run pipeline scripts** activado allí
  para este relay; uno más antiguo hace fallar el paso. La página del
  proyecto de un relay emparejado y vincular un grupo a su proyecto también
  lo necesitan en 0.9.45 (`PROJECT_HOME_OUTDATED`). Un relay más antiguo no
  tiene pipelines: las llamadas de pipelines de `relay_tool` a él se
  rechazan con 409 `REMOTE_RELAY_UNSUPPORTED`. Consulta
  [Pasos en un relay emparejado](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29#paired).
- **Los emparejamientos por debajo de *full* rechazan más.** Los agentes de
  un relay emparejado ya no pueden cambiar un proyecto de aquí más allá del
  permiso de este relay para ese emparejamiento. Sube el emparejamiento en
  **⚙️ Settings → Relays** donde lo necesiten.
- **Iniciar un chat de Claude, Claude API o DeepSeek con `auto` se
  rechaza** con `MODEL_REQUIRED`: `auto` no nombra ningún modelo allí, así
  que los scripts y los agentes deben nombrar uno. Un inicio sin modelo ya se
  rechazaba antes; `create_session` de `relay_tool` sin modelo sigue tomando
  el modelo de la sesión que llama cuando ese proveedor lo ofrece.
- **Ningún paquete nuevo.** El `package.json` raíz y `package-lock.json` solo
  cambian su versión. El botón **Update** de 0.9.44 y `oar update` instalan
  0.9.45 como antes.
- **Si vienes de 0.9.43 o anterior,** también se aplican las
  [notas de 0.9.44](#upgrade-0-9-44).
- **Volver a 0.9.44** es posible; cancela antes las ejecuciones que deban
  terminar, y los valores de los interruptores se quedan en la base de datos.
  Consulta [Volver a 0.9.44](#downgrade-0-9-44).

<a id="upgrade-0-9-44"></a>

### 0.9.44 <kbd>Nuevo en 0.9.44</kbd>

0.9.44 no necesita nada de ti en una instalación global, pero los scripts y
los agentes que escriben en los proyectos de un relay emparejado ven
respuestas nuevas. Lo que cambia:

- **Dos migraciones de la base de datos, 0059 y 0060, se ejecutan en el
  primer arranque.** 0059 añade `project_claim_releases` (las reservas que las
  sesiones de este relay tienen sobre proyectos de relays emparejados, y su
  liberación). 0060 añade `relay_held_answers` (las respuestas que diste a las
  tarjetas de un relay emparejado mientras estaba ausente) y
  `relay_answer_receipts` (las respuestas que los relays emparejados
  entregaron aquí). Ninguna cambia datos.
- **Relays emparejados con versiones distintas.** Una escritura con `version`
  a un relay que ejecuta 0.9.43 o anterior se rechaza con
  `PROJECT_HOME_OUTDATED`; omite la versión o actualiza ese relay. Liberar una
  reserva para un relay así espera hasta que ejecute 0.9.44. Las tarjetas de
  sesiones archivadas solo aparecen desde relays emparejados que ejecutan
  0.9.44. Consulta
  [Proyectos en un relay emparejado](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#paired).
- **Los dos relays de un par necesitan 0.9.44 antes de que se respondan
  tarjetas de uno en el otro.** Hasta entonces, cada tarjeta se responde en su
  propio relay, como antes.
- **Responder aquí las tarjetas de un relay emparejado sigue su nivel para
  este relay.** Para responder desde esta Inbox sus preguntas, tarjetas de
  pregunta, tarjetas del plan y mudanzas, la entrada de ese relay para este
  relay necesita **prompt** (Leer y enviar prompts) o **full** (Acceso total);
  para aprobaciones y permisos de Claude Cloud, **full** fijado por su
  propietario. Con **read** (Solo lectura), o donde este relay añadió aquel en
  un solo sentido, se siguen respondiendo allí. Consulta [Tarjetas de un relay
  emparejado](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#paired-answers).
- **Los prompts de Telegram guardados antes de este cambio conservan la
  insignia antigua,** la del prompt de un agente que no se pudo comprobar.
  Solo los mensajes enviados después de la actualización aparecen como tus
  propias palabras.
- **Los scripts y agentes que escribían en el proyecto de un relay emparejado
  mientras estaba ausente** recibían antes `"status": "queued"` en algunas escrituras; ahora reciben
  `PROJECT_HOME_OFFLINE` y deben volver a intentarlo cuando ese relay
  responda. Las actualizaciones que 0.9.43 puso en cola antes de la
  actualización se entregan una vez cada una, en orden, salvo que esperaran
  14 días y caducaran.
- **Las tarjetas que canceló un archivado anterior siguen canceladas.** Solo
  los archivados desde 0.9.44 conservan las tarjetas de una sesión.
- **Ningún paquete nuevo.** El `package.json` raíz y `package-lock.json` solo
  cambian su versión, y las versiones fijadas de los SDK de agente no cambian.
  El botón **Update** de 0.9.43 y `oar update` instalan 0.9.44 como antes.
- **Si vienes de 0.9.42 o anterior,** también se aplican las
  [notas de 0.9.43](#upgrade-0-9-43): la migración 0056, los chats de Copilot
  sin modelo, nombrar un modelo en los scripts, y los lanzadores de Windows
  reescritos en el primer arranque.
- **Volver a 0.9.43** es posible; no uses su **Cancel move** forzado en una
  mudanza que el otro relay puede haber aceptado. Consulta
  [Volver a 0.9.43](#downgrade-0-9-43).

<a id="upgrade-0-9-43"></a>

### 0.9.43 <kbd>Nuevo en 0.9.43</kbd>

0.9.43 no necesita nada de ti en una instalación global, pero los scripts que
inician chats tienen que nombrar un modelo. Lo que cambia:

- **Una migración de la base de datos, 0056, se ejecuta en el primer
  arranque.** No cambia ninguna tabla: solo da un modelo a los chats activos
  antiguos. Un chat activo sin modelo propio recibe el predeterminado que tenía
  vigente la pestaña de su proveedor: el último que guardó, o si no, el que
  usaba sin uno guardado. Los chats archivados se dejan como están. El registro
  del relay cuenta los chats por proveedor.
- **Los chats de Copilot no se marcan.** Copilot no tenía modelo
  predeterminado propio, así que la migración 0056 deja como están sus chats
  activos sin modelo. Desde la interfaz web, un chat así toma en su siguiente
  envío el modelo que muestra el área de redacción. Una programación, un evento
  del relay o el envío de un agente que no nombra modelo toma el modelo que
  nombraron por última vez los mensajes del chat; si no hay ninguno, no corre y
  pide elegir un modelo en ⚙. Para que un chat así siga funcionando con
  programaciones, eventos y agentes, ábrelo y elige su modelo en ⚙.
- **Nombra un modelo en los scripts.** Quienes llaman a la API y los agentes
  que inician chats sin modelo reciben `MODEL_REQUIRED` con la lista para
  elegir. Consulta [Cuando un agente inicia una sesión](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#agents).
- **Ningún paquete nuevo.** El `package.json` raíz y `package-lock.json` no
  cambian. El SDK de agente de Claude sigue en 0.3.319; su lock fijado sube
  diez de sus dependencias a versiones de parche o menores más nuevas. El
  botón **Update** de 0.9.42 y `oar update` instalan 0.9.43 como antes.
- **Inicio automático en Windows:** en su primer arranque, 0.9.43 reescribe
  los lanzadores que escribió OAR antes (uno editado a mano se queda como
  está); el [bucle de reinicio](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-restart)
  funciona desde el siguiente inicio de sesión o arranque del sistema.
- **Desarrolladores, tras el pull:** el lock del SDK de Claude cambió;
  ejecutad de nuevo `npm run test:sdks` cuando `npm test` lo pida.
- **Volver a 0.9.42** es posible; en Windows con el inicio automático
  activado, desactívalo antes. Consulta [Volver a 0.9.42](#downgrade-0-9-42).

<a id="upgrade-0-9-42"></a>

### 0.9.42 <kbd>Nuevo en 0.9.42</kbd>

0.9.42 no necesita nada de ti en una instalación global. Lo que cambia:

- **Dos migraciones de la base de datos se ejecutan en el primer arranque**:
  0054 añade las tablas de los [bots de Telegram](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) y sus vínculos con
  sesiones, 0055 la tabla de los mensajes que enviaron los bots. Las dos solo
  añaden tablas. El token de un bot no está en la base de datos sino en el
  `relay-secrets.json` del relay, bajo el bot.
- **Ningún paquete nuevo.** Las dependencias de ejecución no cambian; seis
  paquetes de desarrollo, entre ellos los SDK de agentes, salieron del
  `package.json` raíz. El botón **Update** de 0.9.41 y `oar update` instalan
  0.9.42 como antes.
- **Un checkout de git ya no instala los SDK de agentes con `npm install`.**
  Su relay los descarga en la misma carpeta que una instalación global.
  Consulta [Los SDK de agentes en un checkout de git](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks-checkout).
- **Desarrolladores, tras el pull:** ejecutad `npm ci`, que quita las copias
  de los SDK de `node_modules`, y luego `npm run test:sdks` una vez por
  checkout; `npm test` nombra ese comando cuando falta la carpeta o cambiaron
  las versiones fijadas. Un relay que corre desde un checkout: ejecutad
  `node bin/oar.js sdk install claude` y `cursor`, en Windows también `koffi`,
  antes de su reinicio, para que ningún chat espere una descarga.
- **Volver a 0.9.41** es posible, pero puede perder los tokens de los bots.
  Consulta [Volver a 0.9.41](#downgrade-0-9-41).

<a id="upgrade-0-9-41"></a>

### 0.9.41 <kbd>Nuevo en 0.9.41</kbd>

0.9.41 no necesita nada de ti. Lo que cambia:

- **No se ejecuta ninguna actualización de la base de datos**: 0.9.41 no trae
  ninguna migración. Una clave de API de xAI guardada es una fila más de la
  tabla de ajustes que el relay ya tiene. No hay paquetes nuevos y las
  dependencias de ejecución no cambian, así que no se reinstala nada.
- **La actualización a 0.9.41 la ejecuta el actualizador de 0.9.40**, tanto
  el botón **Update** como `oar update`: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.41` con el npm que encuentra el relay y después un
  reinicio del relay, como antes.
- **Los workers que no son de Grok ya no reciben `XAI_API_KEY`** del entorno
  del relay. Un chat de Grok inicia sesión como antes: con `XAI_API_KEY` si
  está puesto y, si no, con el `grok login` del host. Consulta
  [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#credential).
- **Una suscripción que nombra `browser_tab_shared` o
  `browser_tab_unshared`** se queda como está, pero solo trae eventos de
  pestañas mientras **Agents may use linked browsers** está activado.
  Consulta [Eventos de pestañas](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#events).
- **Un relay emparejado que aún ejecuta 0.9.40** mantiene sus propias
  reglas: envía sus eventos de pestañas a los relays a los que dio acceso a
  sus navegadores diga lo que diga su ajuste, y una respuesta a la tarjeta de
  uno de sus esbozos de plan cierra la tarjeta aunque el proyecto del esbozo
  esté archivado o en traslado.
- **Volver a 0.9.40** es seguro; no hay ninguna migración que deshacer.
  Consulta [Volver a 0.9.40](#downgrade-0-9-40).

<a id="upgrade-0-9-40"></a>

### 0.9.40 <kbd>Nuevo en 0.9.40</kbd>

0.9.40 no necesita nada de ti. Lo que cambia:

- **Dos actualizaciones de la base de datos se ejecutan en el primer
  arranque**, las migraciones 0052 y 0053. Solo añaden cosas: dos columnas de
  los tramos de los proyectos (la marca de merged y el esbozo de plan), una
  columna de los proyectos (el mínimo de stubs, 0 en cada proyecto) y una
  tabla con el último número de esbozo del relay. No se cambia nada de lo que
  ya existe. No hay paquetes nuevos y las dependencias de ejecución no
  cambian, así que no se reinstala nada.
- **La actualización a 0.9.40 la ejecuta el actualizador de 0.9.39**, tanto
  el botón **Update** como `oar update`: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.40` con el npm que encuentra el relay y después un
  reinicio del relay, como antes.
- **Un relay emparejado que aún ejecuta 0.9.39** y guarda un proyecto no
  acepta ni el cambio de nombre de un hito, ni `append_note`, ni una marca de
  merged: la llamada responde que el relay de origen es anterior y que no se
  aplicó, y los demás cambios de la misma llamada se hacen allí. Un
  `read_project` compacto de su proyecto vuelve compacto igualmente: aquel
  relay responde completo y este relay hace la respuesta compacta. Una sesión
  en él no se vincula a un proyecto de este relay con
  `project_relay: "this"`: no encuentra tal proyecto y lo rechaza; vincúlala
  desde el lado de aquel relay. Consulta
  [Proyectos en un relay emparejado](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#paired).
- **Volver a 0.9.39** es seguro; 0.9.39 ignora lo que añadieron las
  actualizaciones de la base de datos. Consulta
  [Volver a 0.9.39](#downgrade-0-9-39).

<a id="upgrade-0-9-39"></a>

### 0.9.39 <kbd>Nuevo en 0.9.39</kbd>

Las notas de la versión 0.9.39 no indican pasos para la actualización ni para
volver atrás. Qué cambia:

- **El vínculo con el navegador está desactivado hasta que lo actives.**
  **Agents may use linked browsers** (Los agentes pueden usar los navegadores
  vinculados) está desactivado por defecto, igual que **may use my linked
  browsers** (puede usar mis navegadores vinculados) en la fila de cada relay
  emparejado. Consulta [Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29).
- **Una descarga más pequeña.** El paquete de npm ya no trae las fuentes
  `.woff` y `.ttf` de KaTeX; las matemáticas se dibujan con sus fuentes
  `.woff2`, que todo navegador donde corre la interfaz web ya usa.

<a id="upgrade-0-9-38"></a>

### 0.9.38 <kbd>Nuevo en 0.9.38</kbd>

0.9.38 no necesita nada de ti. Lo que cambia:

- **Ninguna actualización de la base de datos y ningún paquete nuevo.**
  0.9.38 arranca sobre la base de datos de 0.9.37 tal como está, y sus
  dependencias de ejecución tienen las mismas versiones que las de 0.9.37.
  Los avisos nuevos se calculan al leer un proyecto, no se guardan; una
  propuesta de repositorio se guarda en los cambios del proyecto.
- **La actualización a 0.9.38 la ejecuta el actualizador de 0.9.37**, tanto
  el botón **Update** como `oar update`: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.38` con el npm que encuentra el relay y después un
  reinicio del relay, como antes.
- **Una línea de repositorio guardada en 0.9.37 se queda como está**, también
  una con un carácter de control invisible o bidireccional o con un espacio
  no ASCII en su rama, y las comprobaciones del commit la siguen usando.
  Volver a guardar una línea así, o proponerla, se rechaza.
- **Un relay emparejado que aún ejecuta 0.9.37** y guarda un proyecto no
  acepta una propuesta de repositorio: el `update_project` de un agente con
  `repo` y `branch` recibe la respuesta «the home relay is older: the
  repository proposal was not applied», y los demás cambios de la misma
  llamada se hacen allí (la respuesta los lista). Consulta
  [Proponer el repositorio](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#repo-proposal).
- **Una sesión en un relay emparejado que aún ejecuta 0.9.37** no se entera
  cuando reabres un tramo en el que trabajó: ese relay no acepta el mensaje.
  La página la cuenta igualmente como «on a paired relay being told»; que se
  omitió porque ese relay es anterior solo consta en el registro de este
  relay.
- **Un relay en 0.9.37 que vigila un proyecto de aquí** con
  `project_changed` lee los avisos nuevos por su nombre, por ejemplo
  `warning verified_before_dependency on slice "<key>" (<id>)`.
- **Volver a 0.9.37** es seguro; no hay ningún cambio de la base de datos que
  deshacer. Consulta [Volver a 0.9.37](#downgrade-0-9-37).

<a id="upgrade-0-9-37"></a>

### 0.9.37 <kbd>Nuevo en 0.9.37</kbd>

0.9.37 no necesita nada de ti. Lo que cambia:

- **Ninguna actualización de la base de datos y ningún paquete nuevo.**
  0.9.37 arranca sobre la base de datos de 0.9.36 tal como está, y sus
  dependencias de ejecución tienen las mismas versiones que las de 0.9.36.
- **La actualización a 0.9.37 la ejecuta el actualizador de 0.9.36**, tanto
  el botón **Update** como `oar update`: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.37` con el npm que encuentra el relay y después un
  reinicio del relay, como antes.
- **Un relay emparejado que aún ejecuta 0.9.36** y guarda un proyecto deja
  fuera un movimiento: el `slices.move` de un agente allí recibe como
  respuesta «the home relay is older: slices.move was not applied», y los
  demás cambios de la misma llamada se hacen allí (la respuesta los lista).
  Una llamada que solo mueve no cambia nada allí. Los movimientos en los
  proyectos propios de este relay no se ven afectados. Consulta
  [Mover un tramo](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#move-slice).
- **Un relay con 0.9.36 que vigila un proyecto de aquí** con
  `project_changed` lee un movimiento a otro hito como
  `warning on slice "<key>" (<id>)`.
- **Una sesión que creó un relay con 0.9.36** sigue sin poder verificar
  tramos cuando le falta la línea de sus creadores: el rechazo dice que ese
  relay ejecuta un OAR más antiguo que no da la línea de una sesión, y podrá
  hacerlo en cuanto ese relay se actualice.
- **Volver a 0.9.36** es seguro; no hay ningún cambio de la base de datos que
  deshacer. Consulta [Volver a 0.9.36](#downgrade-0-9-36).

<a id="upgrade-0-9-36"></a>

### 0.9.36 <kbd>Nuevo en 0.9.36</kbd>

0.9.36 no necesita nada de ti. Lo que cambia:

- **Dos actualizaciones de la base de datos se ejecutan en el primer
  arranque**, las migraciones 0049 y 0050. Solo añaden cosas: una tabla para
  las mudanzas que esperan tu **Accept** (Aceptar), dos columnas de las
  mudanzas, el motivo dado con un **Refuse** (Rechazar) y cuánto tiempo un
  **Accept** mantiene abierta una mudanza, y dos tablas para el consumo de los
  proyectos. No se cambia nada de lo que ya existe. No hay paquetes nuevos y
  las dependencias de ejecución no cambian, así que no se reinstala nada.
- **La actualización a 0.9.36 la ejecuta el actualizador de 0.9.35**, tanto
  el botón **Update** como `oar update`: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.36` con el npm que encuentra el relay y después un
  reinicio del relay, como antes.
- **El consumo de los proyectos se cuenta desde esta versión.** Los turns
  ejecutados antes de la actualización no se cuentan.
- **Un relay emparejado que aún ejecuta 0.9.35** recibe al instante un
  proyecto que se muda a él, sin **Accept**, como antes; la lista de relays a
  los que mudarlo lo dice. Omite un aparcamiento y rechaza un proyecto con un
  hito aparcado que se muda a él. Consulta
  [Proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#accept).
- **Volver a 0.9.35** es seguro; antes termina o descarta las importaciones,
  reanuda los hitos aparcados y responde a las mudanzas que esperan tu
  **Accept**. Consulta [Volver a 0.9.35](#downgrade-0-9-35).

<a id="upgrade-0-9-35"></a>

### 0.9.35 <kbd>Nuevo en 0.9.35</kbd>

0.9.35 no necesita nada de ti. Lo que cambia:

- **Cinco actualizaciones de la base de datos se ejecutan en el primer
  arranque**, las migraciones 0044 a 0048. Solo añaden cosas: las tablas de
  proyectos, las tarjetas archivadas bajo un tramo, la cola de
  actualizaciones para relays emparejados y las mudanzas. Añaden una columna
  a las conversaciones, el proyecto en el que trabaja una sesión, y una a las
  suscripciones a eventos, el proyecto que vigila una suscripción. No se
  cambia nada de lo que ya existe. Las dependencias de ejecución no cambian.
- **La actualización a 0.9.35 la ejecuta el actualizador de 0.9.34**, tanto
  el botón **Update** como `oar update`: `npm install -g --ignore-scripts
  @oar-sh/oar@0.9.35` con el npm que encuentra el relay y después un
  reinicio del relay, como antes.
- **Un relay emparejado que aún ejecuta 0.9.34 no tiene proyectos.** Su fila
  en **Projects** (Proyectos) dice *unavailable (OAR too old)*;
  **Settings → Home relay** (Ajustes → Relay de origen) en la página de un
  proyecto dice que no puede recibir el proyecto, de modo que una mudanza a
  él se rechaza y el proyecto se queda donde está; y las acciones de
  proyecto de un agente allí se rechazan, indicando que ese relay ejecuta un
  OAR anterior. Las sesiones, los grupos y todo lo demás entre los dos relays
  funcionan como antes. Consulta [Proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29).
- **Volver a 0.9.34** es seguro; los proyectos se quedan en la base de
  datos, sin verse. Consulta [Volver a 0.9.34](#downgrade-0-9-34).

<a id="upgrade-0-9-34"></a>

### 0.9.34 <kbd>Nuevo en 0.9.34</kbd>

0.9.34 no necesita nada de ti. Lo que cambia:

- **Sin migración** y sin tabla nueva. 0.9.34 funciona sobre una base de datos
  de 0.9.33 tal como está. El nuevo derecho vive en lo que ya hay: su nivel en
  el ajuste de la app `remote_relay_agent_right_levels`, y cada **Allow for
  this session** como una fila de los desbloqueos de relays de la conversación
  (`right:groups`). Las dependencias de ejecución no cambian.
- **Los agentes pueden crear grupos de sesiones si lo permites.** Por defecto,
  **Create session groups** está en **Ask** (Preguntar), así que un agente que
  nombra un grupo que aún no existe te pregunta con una tarjeta. Consulta
  [Grupos de sesiones para agentes](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#groups).
- **La actualización a 0.9.34 la ejecuta el actualizador de 0.9.33**, tanto el
  botón **Update** como `oar update`:
  `npm install -g --ignore-scripts @oar-sh/oar@0.9.34` con el npm que encuentra
  el relay y luego un reinicio del relay, como antes. Con npm 11 eso ya instala
  el árbol del shrinkwrap de la versión. npm 12 ignora el shrinkwrap: las
  dependencias propias de OAR se instalan en sus versiones exactas, y las de
  ellas en las versiones más nuevas que permiten sus rangos, como con 0.9.33.
- **Un relay emparejado que aún ejecuta 0.9.33 no crea grupos para los
  agentes.** Una sesión que un agente inicia allí queda sin grupo, y el agente
  lo sabe; mover allí una sesión a un grupo que ese relay no tiene se rechaza, y
  no cambia nada. Unirse a un grupo que existe funciona como antes.
- **Volver a 0.9.33** es seguro; conserva los derechos guardados y los ignora.
  Consulta [Volver a 0.9.33](#downgrade-0-9-33).

<a id="upgrade-0-9-33"></a>

### 0.9.33 <kbd>Nuevo en 0.9.33</kbd>

0.9.33 necesita Copilot CLI 1.0.113 o posterior, si usas Copilot, OpenAI u
OpenAI Image. Lo que cambia:

- **Ninguna migración** y ningún ajuste nuevo. La base de datos queda como está.
- **Copilot CLI 1.0.113 o posterior.** Actualízala con **Update** en
  [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install),
  o con `copilot update` en el host del relay. El relay encuentra la CLI nueva sin reiniciar.
  Con una anterior, un turn falla con *The installed Copilot SDK … is older than
  1.0.113, which this OAR needs*. Consulta
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#needs).
- **Un proxy no debe reescribir JavaScript.** La página comprueba marked, KaTeX y
  highlight.js con sus hashes de integridad; un proxy inverso o un túnel que
  reescribe las respuestas de JavaScript o inyecta algo en ellas rompe el
  renderizado de Markdown. Consulta [Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29).
- **La página no carga nada de otros sitios.** Las bibliotecas vienen del relay,
  y las imágenes que un agente enlaza desde otro sitio son enlaces. Consulta
  [Solo el propio origen de la página](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29#page-policy).
- **La actualización a 0.9.33 la ejecuta 0.9.32.** El botón **Update** y
  `oar update` de 0.9.32 instalan con `npm install -g` sin `--ignore-scripts`;
  ningún paquete que OAR instala tiene un script de instalación, así que en
  ningún caso se ejecuta ninguno. En Termux, ARM de 32 bits y FreeBSD, 0.9.32
  compila después el binding como antes, sin comprobación previa y sin camino de
  vuelta: cuando la compilación falla, el relay sigue en marcha hasta su próximo
  arranque, que se detiene y pide `oar build-native`. El `oar build-native` de
  0.9.33 no descarga ningún node-gyp; donde npm no lo tiene, ejecuta antes
  `npm install -g --ignore-scripts node-gyp`. La comprobación de las
  herramientas de compilación y el camino de vuelta valen desde la primera
  actualización que ejecuta la propia 0.9.33.
- **Termux, ARM de 32 bits, FreeBSD:** una actualización ejecutada por 0.9.33 se
  rechaza hasta que haya node-gyp, Python 3, make y un compilador de C++. Un host
  que dependía de la descarga de node-gyp con `npx` de 0.9.32 lo instala una vez
  con `npm install -g --ignore-scripts node-gyp`.
- **Dependencias:** ningún cambio en tiempo de ejecución; una devDependency
  nueva, que solo instala un checkout de git (`npm ci`).
- **Volver a 0.9.32** es seguro, pero Copilot vuelve a fallar con Copilot CLI
  1.0.113 y posteriores; consulta [Volver a 0.9.32](#downgrade-0-9-32).

<a id="upgrade-0-9-32"></a>

### 0.9.32 <kbd>Nuevo en 0.9.32</kbd>

0.9.32 no necesita nada de ti, salvo que tu `config.json` tenga
`previews.maxLive: 0`. Lo que cambia:

- **Ninguna migración.** La base de datos se queda como está.
- **Un ajuste nuevo para las vistas previas.** **Maximum live previews** en
  **Settings → Previews** (Ajustes → Vistas previas) fija cuántas vistas
  previas pueden estar activas, de 0 a 128. Hasta que lo guardas, el límite es
  `previews.maxLive` de `config.json`, o 8 sin él, como antes; una vez
  guardado, manda el control deslizante. `previews.maxLive: 0` significa ahora
  que no hay vistas previas nuevas, donde antes significaba 8: quítalo o pon un
  número. Consulta [Vistas previas](https://github.com/oar-sh/oar/wiki/Vistas-previas-%28ES%29#manage).
- **`relay_info` responde con un resumen.** Los agentes y scripts que leen de
  él ids de modelo o valores de reasoning effort pasan `provider` para un
  proveedor, o `verbose: true` para todas las listas como antes. Los resultados
  de `relay_tool` son el mismo JSON sin sangría. Consulta
  [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#relay-info).
- **Grok pasa resultados de herramientas más largos.** OAR inicia la CLI de
  Grok con `GROK_MAX_MCP_OUTPUT_BYTES=65536`, salvo que el entorno del worker
  ya tenga esa variable o `MAX_MCP_OUTPUT_BYTES`. Consulta [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29#environment).
- **Un turn de Claude en silencio termina solo.** Tras 10 minutos sin señales
  de vida de Claude Code, 30 mientras se ejecuta una herramienta, el turn
  falla con una nota, y un **Stop** que Claude Code ignora libera el chat un
  minuto después. Dos variables opcionales cambian las ventanas,
  `OAR_TURN_STALL_MODEL_MS` y `OAR_TURN_STALL_TOOL_MS`; consulta [Cuando un
  turn está atascado](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29#stuck).
- **La Inbox conserva tu filtro.** Un **Mine** o **Agents** que hubieras
  elegido pasa a los nuevos [filtros y el
  plegado](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#filters).
- **Ningún cambio en las dependencias.**
- **Volver a 0.9.31** es seguro; consulta [Volver a
  0.9.31](#downgrade-0-9-31).

<a id="upgrade-0-9-31"></a>

### 0.9.31 <kbd>Nuevo en 0.9.31</kbd>

0.9.31 no necesita nada de ti. Lo que cambia:

- **Ninguna migración, ningún cambio de ajustes.** La base de datos se queda
  como está, y el [interruptor de Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch)
  conserva su valor.
- **`/compact` mantiene el proveedor.** La conversación nueva se queda con el
  proveedor, el modelo y el reasoning effort de la antigua, y `/compact` se
  rechaza, sin cambiar nada, mientras ese proveedor está desactivado o sin
  configurar. Consulta
  [Cuándo se rechaza `/compact`](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29#refused).
- **Ningún cambio en las dependencias.**
- **Volver a 0.9.30** es seguro; consulta [Volver a
  0.9.30](#downgrade-0-9-30).

<a id="upgrade-0-9-30"></a>

### 0.9.30 <kbd>Nuevo en 0.9.30</kbd>

0.9.30 no necesita nada de ti. Lo que cambia:

- **Una migración, sin cambio de esquema.** En el primer arranque guarda el
  [interruptor de Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#switch) como
  activado en un relay que está en uso: uno con una conversación, o con un
  ajuste que hiciste tú. Copilot sigue activado y no cambia nada. Un valor que
  ya existe nunca se sobrescribe.
- **Una instalación nueva** lo decide una sola vez, en su primer arranque:
  Copilot activado si la CLI de Copilot está instalada y se ha ejecutado una
  vez, desactivado si no. Instalar la CLI más tarde no lo activa; actívalo en
  **Settings → Providers → Copilot**.
- **Desactivar un proveedor ya no pasa ningún chat a otro proveedor.** Una conversación que aún no ha
  enviado ningún mensaje conserva su proveedor cuando ese proveedor se
  desactiva o pierde su clave. Consulta
  [Un proveedor desactivado](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29#switched-off).
- **Ningún cambio en las dependencias.**
- **Volver a 0.9.29** es seguro; consulta [Volver a
  0.9.29](#downgrade-0-9-29).

<a id="upgrade-0-9-29"></a>

### 0.9.29 <kbd>Nuevo en 0.9.29</kbd>

0.9.29 no necesita nada de ti. Lo que cambia:

- **Ninguna migración.** La base de datos se queda como está.
- **El paquete `web-push` sale de las dependencias,** y con él 13 paquetes en
  total. El relay envía las [notificaciones push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29)
  por sí mismo, con las claves y las suscripciones de dispositivos que ya
  están en su base de datos. En un checkout de git, `npm ci` después del pull
  quita el paquete; el relay ya no lo carga, así que nada se rompe mientras
  tanto.
- **Archivar cancela los mensajes en cola.** Una conversación que archivas se
  lleva consigo sus mensajes en cola, y **Unarchive** no los recupera.
  Consulta [Archivar y desarchivar](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#archive).
- **Volver a 0.9.28** es seguro; consulta [Volver a
  0.9.28](#downgrade-0-9-28).

<a id="upgrade-0-9-28"></a>

### 0.9.28 <kbd>Nuevo en 0.9.28</kbd>

0.9.28 elimina el motor de extensión de Copilot y todo lo que solo usaba él,
convierte la protección contra bucles en un ajuste, entrega las respuestas
tardías y añade gráficos a **Check Usage** (Ver consumo). Lo que cambia para
ti:

- **Copilot se ejecuta en un solo worker.** Los chats de Copilot, OpenAI y
  OpenAI Image se ejecutan cada uno en un worker sin interfaz sobre el SDK que
  viene con la CLI de Copilot. El selector **Copilot engine**, `oar copilot`, la
  vista de terminal de Copilot con **🖥️ Inspect tmux console** (Inspeccionar la
  consola de tmux) y los comandos de barra de la CLI de Copilot ya no existen.
  Consulta [Eliminado en 0.9.28](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#removed).
- **La pestaña Features ya no existe.** Sus interruptores están siempre
  activados. Consulta [Features](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#features).
- **La protección contra bucles** pregunta tras 30 prompts entre agentes sin un
  mensaje tuyo, como antes, pero el número es ahora **Loop guard** en
  **Settings → Relays → Agent sessions** (Ajustes → Relays → Sesiones de
  agentes), de 10 a 500, o 0 para no preguntar nunca, y su tarjeta ofrece
  **Allow for this session**. Consulta [La protección contra
  bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard).
- **Respuestas tardías.** Una respuesta que un agente no esperó llega por sí
  sola a su conversación, y un agente que vigila ya no recibe el `turn_end` de
  ese turn. Consulta [Respuestas
  tardías](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29#late-replies).

Lo que hace el primer arranque y lo que queda en tus manos:

- **Una migración.** La 0042 añade tres columnas para las respuestas tardías.
  Los prompts enviados en la hora anterior a la actualización todavía pueden
  recibir una respuesta tardía; los más antiguos conservan su `turn_end` como
  antes. Como antes, el primer arranque de una versión nueva copia antes la
  base de datos en la [carpeta de copias de
  seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup).
- **Inicia el relay con `oar start` o con el servicio.** El relay ya no lo
  inician la CLI de Copilot, `oar copilot`, `npm run copilot:relay` ni
  `node server/relay.mjs`, que ya no existe. Cambia los scripts, los archivos de
  unidad y las tareas programadas que ejecutaban uno de ellos a `oar start`, o
  instala el servicio con
  [`oar service install`](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#service). El reinicio
  propio del relay (**🌄 Restart web relay**, `oar restart`) no cambia. En un
  checkout de git, inicia el relay con `npm start` o `node server/server.js`.
- **Instala la CLI de Copilot y ejecútala una vez.** Los chats de Copilot,
  OpenAI y OpenAI Image la necesitan en el host del relay. Sin ella fallan con
  *Copilot SDK not found. Install the GitHub Copilot CLI and run it once
  (copilot --version); no relay restart is needed. Looked in: …*. **Install**
  (Instalar) en
  [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29#install)
  hace ambas cosas; para los chats de Copilot sigues teniendo que iniciar
  sesión una vez en una terminal con `copilot`.
- **Los ajustes antiguos se ignoran.** Un relay configurado con el motor de
  extensión funciona con el worker y lo indica una vez en su registro al
  arrancar. Una sesión de la CLI de Copilot del motor antiguo que siga en
  ejecución no recibe más turns y se detiene cuando su conversación recibe el
  siguiente. Un interruptor de funciones desactivado, una variable
  `COPILOT_REMOTE_…` o una clave `features` en `config.json` se ignoran, y el
  registro lo indica una vez. Las claves de
  [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28ES%29) `cliPort` y
  `restartGracefulTimeoutMs`, `restartReadyCooldownMs`,
  `restartShutdownTimeoutMs`, `restartSpawnTimeoutMs`, `restartRebindTimeoutMs`,
  `restartMaxAttempts` y `restartRetryBackoffMs` se ignoran sin ningún aviso;
  puedes borrarlas.
- **Recarga las páginas abiertas.** Una página cargada antes de la
  actualización muestra *Failed to load feature flags from the relay.* en su
  pestaña Features, y *Failed to update Copilot settings* cuando cambias el
  antiguo selector de motor, hasta que se recarga.
- **El envoltorio antiguo de la CLI de Copilot se va.**
  `~/.copilot/extensions/web-relay/`, que escribió `oar copilot`, ahora
  fallaría en cada arranque de la CLI de Copilot. El relay lo quita en su
  primer arranque cuando es el que generó OAR. Uno que editaste a mano se
  queda; bórralo tú.
- **Mensajes aparcados por una versión anterior.** Un mensaje que una versión
  anterior aparcó durante el reinicio de una sesión sigue aparcado: el relay
  registra cuántos hay al arrancar. Cancela ese mensaje en su conversación y
  vuelve a enviarlo.
- **La protección contra bucles.** No hay nada que hacer: el valor
  predeterminado es 30, como antes. Para cambiarlo, o para desactivarla con 0,
  consulta [El ajuste](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard-setting).
- **Tus scripts.** `POST /api/settings/copilot` y `/api/settings/features` ya no
  existen, y `/api/status` ya no tiene `features`, `restartOrchestrator` ni
  `readyBanner.pollingUrl`. Los scripts que llamaban a las rutas de reinicio
  eliminadas (`/api/restart-orchestrator…`,
  `POST /api/relay/recover-processing`) reinician el relay con `oar restart` o
  con `POST /api/relay/shutdown` y `{"restart": true}`.
- **Volver a 0.9.27** no necesita ningún paso en la base de datos; consulta
  [Volver a 0.9.27](#downgrade-0-9-27).

<a id="upgrade-0-9-27"></a>

### 0.9.27 <kbd>Nuevo en 0.9.27</kbd>

0.9.27 cambia quién puede hacer qué en un relay; consulta
[Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29). Lo que hace el primer arranque y lo que queda en
tus manos:

- **Una migración.** La 0041 añade la tabla de [sesiones del
  navegador](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#browser-sessions), solo con hashes de sus
  secretos. Como antes, el primer arranque de una versión nueva copia antes la
  base de datos en la [carpeta de copias de
  seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup).
- **El token del relay sale de la configuración.** En su primer arranque, el
  relay saca `authToken` de `config.json` (y de `relay-previous.json`) y lo
  pasa a `relay-secrets.json`, en la carpeta de datos, como hash SHA-256. El
  mismo token sigue funcionando. Guárdalo en tu gestor de contraseñas: después
  ningún archivo lo contiene, y `oar url` ya no lo imprime.
- **Los navegadores pasan a sesiones una vez.** Un navegador que ya tenía la
  sesión iniciada cambia el token de su cookie por una sesión propia cuando
  arranca la página, sin el cuadro de inicio de sesión. Una pestaña abierta
  desde antes de la actualización ejecuta la página antigua: recárgala una vez.
- **Un banner recomienda un token nuevo.** Los agentes podían leer el anterior
  en `config.json`, y puede haber copias en el historial de la shell o en
  copias de seguridad. Genera uno nuevo en **Settings → Security** (Ajustes →
  Seguridad); los navegadores conservan la sesión y los agentes siguen
  trabajando. Hazlo después del reinicio de abajo, donde tu instalación lo
  necesite, y mejor cuando [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#about)
  (Acerca de OAR) no muestre workers de un build más antiguo: el worker de una
  sesión de antes de la actualización llega al relay con el token anterior
  hasta que el relay lo [sustituye](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle),
  y un token nuevo deja fuera a ese worker. Consulta [El
  banner](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#banner).
- **Los relays emparejados pasan a claves** por sí solos en más o menos un
  minuto una vez que ambos ejecutan 0.9.27. Un relay emparejado con una versión
  anterior sigue funcionando con el token de este relay, pero sus prompts
  llegan como *claimed* (no verificados) y sus peticiones y vigilancias se rechazan
  hasta que se actualiza y se vuelve a emparejar con **Re-pair** (Volver a
  emparejar). Después de generar un token nuevo, ese relay necesita el nuevo
  enlace de emparejamiento. Un emparejamiento en un solo sentido que se añada
  a partir de ahora recibe una clave solo entrante del otro relay en lugar de
  guardar su token. Consulta [Claves
  propias](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#keys).
- **Reinicia después de actualizar con npm.** Un relay de 0.9.26 o anterior
  que siguió ejecutándose después de `npm i -g @oar-sh/oar`, cuando nada lo
  reinició, sigue buscando las versiones fijadas de los SDK de agentes con sus
  nombres antiguos; ahora vienen como `pin.json` y `pin-lock.json`. Hasta que
  se reinicie, una instalación o actualización de un SDK falla allí con
  `ENOENT`. Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks).
- **Tus scripts.** Un script que leía `authToken` de la configuración usa en su
  lugar `OAR_AGENT_TOKEN` (`oar agent-token` fuera de una sesión); uno que no
  envía ningún token recibe `401` *The relay token is no longer in the config; use
  OAR_AGENT_TOKEN*. Un script que llama a la API con la cookie de un navegador
  necesita también la clave de comprobación de ese navegador; dale
  `OAR_AGENT_TOKEN` en su lugar.
- **Los agentes ya no responden preguntas,** solo inician sesiones mediante
  `create_session`, solo nombran grupos existentes y solo pueden poner en cola
  un reinicio. Consulta [Lo que pueden hacer los
  agentes](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#agent-tokens).

**El reinicio, según el tipo de instalación.** La actualización reinicia el
relay cuando no hay ningún turn en curso, como antes. Donde el relay no lo
inició el servicio de usuario de systemd, el proceso que lo vigila lo inició
0.9.26 y puede que todavía tenga el token del relay en su línea de comandos,
donde otros programas de la máquina pueden leerlo. Detén y arranca ese relay
una vez más antes de generar un token nuevo, sobre todo uno iniciado por
`oar copilot` o con un `--token` manual; hasta entonces, un aviso en la
interfaz web lo dice. El nuevo supervisor no pasa ningún `--token`, y en
cuanto existe `relay-secrets.json` un `--token` se ignora con una advertencia,
así que el token anterior nunca vuelve a tener validez.

| Instalación | Tras la actualización |
|---|---|
| Linux, instalación global o checkout de git, con el servicio de usuario de systemd | Nada más: el reinicio de la actualización arranca todo el servicio desde cero, y el servicio nunca tuvo el token en su línea de comandos |
| Instalación global iniciada con `oar start` (macOS, Linux sin el servicio de usuario) | `oar stop` y luego `oar start` |
| Android con Termux | `oar stop` y luego `oar start`. La actualización compila antes el binding de SQLite, como antes |
| Windows, inicio automático al iniciar sesión o al encender | `oar stop` y luego `oar start`; o arranca el relay desde su entrada de inicio automático: cierra la sesión de Windows y vuelve a iniciarla (al iniciar sesión), o reinicia el equipo (al encender) |
| Un relay iniciado por `oar copilot` | Termina la sesión de Copilot y vuelve a iniciarla |
| Un checkout de git ejecutado con `npm start` | Reinícialo como siempre tras `git pull` y `npm install` (Ctrl+C y luego `npm start`), si lo iniciaste con `--token` |

- **Si `relay-secrets.json` no se puede leer** (su propietario o sus permisos,
  un programa que lo tiene abierto), el relay se detiene con el código de
  salida 78 y una línea que nombra el archivo, y nunca crea un token nuevo
  encima; consulta [Solución de problemas](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#starting).
- **Volver a 0.9.26** necesita quitar antes los relays emparejados, allí un
  token nuevo y un nuevo inicio de sesión en todos los navegadores; consulta
  [Volver a 0.9.26](#downgrade-0-9-26).

<a id="upgrade-0-9-26"></a>

### 0.9.26 <kbd>Nuevo en 0.9.26</kbd>

- **Ninguna migración.** Como antes, el primer arranque de una versión nueva
  copia la base de datos en la [carpeta de copias de
  seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup); no hay nada más que
  esperar.
- **Actualizar.** En una instalación global, [**Update**](#web) en **Settings →
  General** o [`oar update`](#cli) instala 0.9.26 y reinicia el relay cuando
  no hay ningún turn en curso; en Termux, ARM de 32 bits y FreeBSD compila
  antes el binding de SQLite, como antes. En un checkout de git: `git pull`,
  `npm install`, y luego **🌄 Restart web relay**; consulta [Un checkout de
  git](#checkout).
- **Basta con reiniciar el relay** en cualquier tipo de instalación. La parte
  que arranca y vigila el relay y el comando `oar` no cambiaron, así que el
  servicio de systemd y el inicio automático de Windows no necesitan un
  reinicio propio, y no hace falta volver a ejecutar `oar service install`.
- **Las sesiones que siguen con el worker de 0.9.25 esperan un arranque de
  worker.** Una sesión cuyo worker todavía ejecuta el código antiguo recibe un
  worker nuevo entre dos turns, como en 0.9.25: una sesión de Claude, Claude
  API, DeepSeek o Cursor fuera de un checkout de git, antes de su siguiente
  mensaje; cualquier otra, cuando su agente lleva unos 10 minutos inactivo.
  Consulta [Workers tras una
  actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle). Su agente
  aprende la [notación de las
  fórmulas](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#formulas-agents) con el worker nuevo,
  salvo en Claude Cloud y en el motor de extensión, y los chats de Claude,
  Claude API y DeepSeek reciben con él la [nueva regla del tablero del
  plan](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29#hand-over-only).
- **Tus ajustes se quedan como estaban.** Los ajustes de
  [Appearance](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#appearance) se guardan en el
  navegador con las mismas claves, y los ajustes propios del relay en su base
  de datos; solo cambia su lugar en Settings.
- **Las respuestas antiguas siguen las nuevas reglas de las fórmulas** cuando
  se vuelven a mostrar: un paréntesis que 0.9.25 dibujaba como fórmula ahora
  es texto, igual que un `\[x\]` de una sola línea sin un espacio dentro de
  ambos extremos, y el TeX escrito entre paréntesis sin más se muestra tal como se
  escribió. Consulta [Fórmulas](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#formulas).
- **KaTeX y xterm.js se cargan en el navegador,** desde `cdn.jsdelivr.net`, y
  los scripts de xterm.js también desde `unpkg.com`, no desde el relay; ninguno de los dos
  está en el paquete de npm. Un navegador sin acceso a ellos muestra las
  fórmulas tal como se escribieron y la [consola de
  tmux](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#tmux) como texto sin formato, llegue a lo que
  llegue el host del relay.
- **Las versiones mezcladas funcionan juntas.** La [regla de
  informar](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29#limits) la comprueba el relay
  en el que se ejecuta la sesión iniciada: ese necesita 0.9.26, y el relay de
  la sesión que la inició puede tener 0.9.25.
- **Ninguna dependencia nueva en el paquete.** Volver a 0.9.25 no necesita
  ningún paso en la base de datos; consulta [Volver a 0.9.25](#downgrade-0-9-25).

<a id="upgrade-0-9-25"></a>

### 0.9.25 <kbd>Nuevo en 0.9.25</kbd>

- **Dos migraciones.** La 0039 añade el índice de la [galería
  multimedia](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29#gallery): tres tablas,
  `media_items` para las imágenes, los vídeos y los archivos de cada mensaje,
  `media_index_queue` para los mensajes pendientes de indexar y
  `media_index_meta` para su versión, y dos triggers en la tabla de mensajes que añaden un mensaje a esa
  lista cuando se escribe o se cambia. La 0040 añade los valores
  predeterminados propios de un chat de imágenes y las opciones de imagen de un
  mensaje en cola, una columna cada uno. Ambas solo añaden; ninguna reescribe
  las filas que ya hay. Como antes, el primer arranque de una versión nueva
  copia la base de datos en la [carpeta de copias de
  seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) antes de las
  migraciones.
- **La galería se llena en segundo plano.** Tras el primer arranque, el relay
  indexa los mensajes de antes de la actualización, unos pocos cada vez, así que
  una base de datos grande tarda un rato. Hasta que termina, la galería dice
  cuántos quedan: `Indexing older messages… (1250 left)`.
- **Los chats de imágenes tienen ahora un límite diario de USD 5.** Cuenta desde
  el primer arranque, sobre lo que cuesten los turns de imagen a partir de
  entonces. Si haces más imágenes que eso en un día, sube el límite o ponlo a 0
  en [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#openai)
  (Ajustes → Proveedores → OpenAI) antes de empezar. Consulta [El límite
  diario](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#daily-cap).
- **Un turn de imagen fallido ya no se envía una y otra vez.** Cuesta como
  máximo dos solicitudes, y la nota dice si puede haberse facturado. Consulta
  [Cuando una solicitud falla](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image-failures).
- **Los modelos de imagen de Copilot desaparecen de Copilot.** Un chat de
  Copilot que estaba con un modelo `gpt-image-*` o `dall-e-*` se rechaza en su
  siguiente mensaje, con una indicación hacia un [chat de OpenAI
  Image](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29#image).
- **La ruta de imágenes propia del relay solo acepta llamadas locales.** El
  token de un relay emparejado ya no puede llamarla directamente, saltándose la
  cola. Los agentes de relays emparejados usan `relay_tool`, como antes.
- **Los agentes ven los parámetros de imagen cuando su worker tiene 0.9.25.** El
  worker de cada sesión se sustituye una vez tras la actualización, unos 10
  minutos después de su último turn (consulta [Workers tras una
  actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle)); hasta entonces,
  el `relay_tool` de su agente no tiene `images` ni `image`. Un relay emparejado
  debe tener 0.9.25 para las
  [imágenes](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#images); todo lo demás
  funciona entre versiones como antes.
- **Ninguna dependencia nueva.** Volver a 0.9.24 no necesita ningún paso en la
  base de datos; consulta [Volver a 0.9.24](#downgrade-0-9-24).

<a id="upgrade-0-9-24"></a>

### 0.9.24 <kbd>Nuevo en 0.9.24</kbd>

- **El primer chat de Claude o de Cursor tras la actualización puede esperar.**
  El relay nuevo descarga los SDK de agentes de los proveedores en uso en su
  primer arranque, en segundo plano, una vez: unos 360–370 MB para Claude,
  345–350 MB en macOS arm64, y 40–50 MB para Cursor. Un chat que llega antes
  muestra `Installing
  the … SDK` y se ejecuta en cuanto termina la descarga. Un host que no llega al
  registro de npm, ni a un mirror fijado en su configuración de npm, no puede
  ejecutar chats de Claude, Claude API, DeepSeek ni Cursor en esta versión.
  Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#agent-sdks).
- **Las sesiones que siguen en el worker de 0.9.23 esperan un arranque de
  worker.** Una sesión cuyo worker aún ejecuta el código antiguo recibe un worker
  nuevo antes de su siguiente mensaje, así que el primer mensaje tras la
  actualización espera a ese arranque en lugar de fallar.
- **Ninguna migración.** Como antes, el relay copia su base de datos en la
  [carpeta de copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup)
  antes del primer arranque de una versión nueva.
- **Volver a 0.9.23** no necesita ningún paso de base de datos, pero npm 12
  necesita que se permita el script de instalación de koffi, y las elecciones de
  modelos hechas en 0.9.24 no vuelven atrás. Consulta
  [Volver a 0.9.23](#downgrade-0-9-23).

<a id="upgrade-0-9-23"></a>

### 0.9.23 <kbd>Nuevo en 0.9.23</kbd>

- **Desde 0.9.13 o anterior, copia antes los datos fuera del paquete.** Un relay
  anterior a 0.9.14 podía guardar su base de datos, sus archivos subidos y su
  configuración dentro de la carpeta del paquete, que `npm install -g` borra, y
  0.9.23 ya no los copia fuera. Copia `data/`, `uploads/` y `config.json` de la
  carpeta `server` del paquete instalado, `<npm root -g>/@oar-sh/oar/server`, a
  una carpeta nueva bajo `rescued-package-data` en la carpeta de datos, por
  ejemplo `~/.oar/data/rescued-package-data/before-update/` o, en Windows,
  `%APPDATA%\oar\data\rescued-package-data\before-update\`. El primer
  arranque los adopta. Desde 0.9.14 no hay nada que hacer.
- **Termux, ARM de 32 bits, FreeBSD: la actualización desde 0.9.22 necesita
  `oar build-native` una vez.** El botón **Update** y `oar update` de 0.9.22
  instalan 0.9.23 pero no compilan el binding de SQLite, así que el relay se
  detiene en su primer arranque con 0.9.23: su registro nombra el comando, y la
  página no llega al relay. En Termux ejecuta:

  ```sh
  pkg install python clang make
  oar build-native
  oar start
  ```

  En ARM de 32 bits y FreeBSD, instala en su lugar Python 3, make y un
  compilador de C++ con los paquetes del sistema. Las actualizaciones
  posteriores compilan el binding por sí mismas, antes de que el relay se
  reinicie. Consulta
  [Termux, ARM de 32 bits, FreeBSD](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#build-native).
- **Linux necesita glibc 2.34 o posterior,** por ejemplo Debian 12, Ubuntu 22.04
  o RHEL 9. El binding de SQLite que better-sqlite3 13 incluye para Linux sobre
  x64 y arm64 la necesita, y un binding compilado con `oar build-native` no se
  usaría ahí. En un sistema más antiguo, un relay que se actualiza a 0.9.23 se
  queda parado en su primer arranque y dice que actualices el sistema
  operativo. Quédate en 0.9.22 hasta que el sistema esté actualizado; para
  volver atrás, consulta [Volver a 0.9.22](#downgrade).
- **Ninguna migración.** Volver a 0.9.22 no necesita ningún paso en la base de
  datos.

<a id="upgrade-0-9-22"></a>

### 0.9.22 <kbd>Nuevo en 0.9.22</kbd>

- **Dos migraciones pequeñas.** 0037 añade a cada pregunta el turn que la hizo,
  para la [línea en ese turn](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#notebook-line).
  0038 añade el número de secuencia de los pensamientos y las líneas de
  herramientas de un turn, con dos índices, uno en cada una de sus dos tablas,
  para la
  [vista de flujo](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29#stream-view). Ninguna
  reescribe las filas que ya existen, así que las preguntas anteriores aparecen
  como una línea al final de su conversación y los turns anteriores conservan
  la disposición agrupada. Como antes, el primer arranque de una versión nueva
  copia la base de datos en la carpeta de
  [copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup) antes de las
  migraciones.
- **Cada worker de sesión se sustituye una vez después de la actualización**,
  como en 0.9.21: en cuanto su sesión está inactiva y el programa de su agente
  ha terminado, normalmente unos 10 minutos después de su último turn. Consulta
  [Los workers tras una
  actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle). Una sesión de
  Claude muestra el [Safety check](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#safety-check)
  en cuanto su worker ejecuta 0.9.22. No hace falta hacer nada.
- **Las versiones mezcladas funcionan juntas.** Un worker de 0.9.21 en un relay
  de 0.9.22 mantiene su latido de 10 segundos, y un worker de 0.9.22 en un relay
  de 0.9.21 late cada 10 segundos; consulta
  [Un relay inactivo](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#idle-relay). Los
  relays emparejados de ambas versiones siguen funcionando entre sí.
- **Sin dependencias nuevas.** Volver a 0.9.21 no necesita ningún paso en la
  base de datos: no toca las columnas nuevas ni los índices.

<a id="upgrade-0-9-21"></a>

### 0.9.21 <kbd>Nuevo en 0.9.21</kbd>

- **Cada worker de sesión se sustituye una vez después de la actualización.**
  Los workers de 0.9.20 no indican ningún build, así que el relay los cuenta
  como de un build más antiguo y sustituye cada uno en cuanto su sesión está
  inactiva, normalmente unos 10 minutos después de su último turn. Hasta
  entonces, [**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29#about)
  muestra *M on an older build* (M en un build más antiguo). No hace falta
  hacer nada; cada sustitución cuesta un arranque en frío con el siguiente
  mensaje de la sesión. Consulta [Los workers tras una
  actualización](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#recycle).
- **Sin migración ni dependencias nuevas.** Volver a 0.9.20 no necesita ningún
  paso en la base de datos.

<a id="upgrade-0-9-20"></a>

### 0.9.20 <kbd>Nuevo en 0.9.20</kbd>

- **Con el servicio de systemd, ejecuta `oar service install` después de
  actualizar**, `node bin/oar.js service install` en un checkout de git, para
  obtener la unidad nueva. Una unidad hecha a mano se indica y se conserva;
  `oar service install --replace` pone la de OAR en su lugar y guarda una
  copia como `oar.service.bak`. Los drop-ins de `oar.service.d/` se quedan y
  siguen aplicándose. Consulta [Unidades que OAR no
  escribió](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#linux-hand-made).
- **La unidad hecha a mano de un checkout que solo se ejecuta en el checkout
  no es su servicio.** Una unidad con `WorkingDirectory=<checkout>` cuyo
  `ExecStart` no nombra `<checkout>/server/server.js`, como `npm start` o un
  `server/server.js` relativo, se conserva como hecha a mano:
  `node bin/oar.js start` y `restart` se niegan, y `status` dice que no es
  para este checkout. Ejecuta `node bin/oar.js service install --replace`
  para poner la unidad de OAR en su lugar.
- **Después, en un momento de inactividad, ejecuta `oar restart --now` una
  vez.** El supervisor de 0.9.19 sigue en marcha hasta que systemd reinicia el
  servicio. Ese reinicio termina una vez los turns en curso; después, los
  reinicios esperan a que terminen. Los workers de sesión arrancados antes de
  él pueden detenerse con él, una sola vez; los arrancados después se ejecutan
  en scopes propios y siguen en marcha.
- **El primer arranque de 0.9.20 hace una copia de seguridad de la base de
  datos.** Tras `oar update` o un `git pull`, el nombre de la copia lleva la
  versión en marcha y dice `pre-update-from-unknown`, como
  `oar-0.9.20-20261103-091500-pre-update-from-unknown.db`, aunque contiene
  los datos de la versión anterior: las versiones anteriores no anotaban qué
  versión se ejecutaba sobre los datos. Tras una actualización con el botón
  **Update**, lleva la versión anterior. La copia necesita
  espacio libre para una copia más de la base de datos. Cuando al disco le
  quedaría demasiado poco espacio libre, o la carpeta de copias de seguridad
  contiene un archivo `DO_NOT_TOUCH`, se omite con un aviso y el arranque
  sigue; `oar doctor` muestra el resultado. Consulta [Copias de seguridad](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#backup). Las copias que hiciste a mano antes
  (`copilot-pre-*`, `main-*`, `oar-pre-*`) se quedan donde están y nunca se
  cuentan ni se eliminan.
- **No hay nada que hacer por el nombre nuevo de la base de datos.** Un relay
  que funcionaba con `copilot.db` sigue funcionando con él; solo la base de
  datos de una instalación nueva es `oar.db`. Para darle el nombre nuevo, a
  mano y con el relay detenido:
  1. Haz una copia de seguridad: `oar backup --reason pre-rename`.
  2. Detén el relay por completo: `oar stop`, y el servicio de systemd o el
     inicio automático, para que nada vuelva a arrancarlo.
  3. Comprueba que ningún programa tiene abiertos los archivos. En Linux:
     `fuser copilot.db*`. En Windows, cierra los navegadores de bases de datos
     y las vistas previas del Explorador.
  4. Asegúrate de que no hay ya un `oar.db-wal` ni un `oar.db-shm`; si lo hay,
     muévelo a una carpeta tuya.
  5. Renombra `copilot.db` a `oar.db`, y `copilot.db-wal` y
     `copilot.db-shm`, donde estén, a `oar.db-wal` y `oar.db-shm`.
  6. Vuelve a arrancar el relay. `oar doctor` muestra entonces `oar.db`. Los
     scripts propios que abren `copilot.db` por su ruta necesitan antes el
     nombre nuevo.
- **Volver a 0.9.19 con `copilot.db` no requiere ningún paso.** Las
  migraciones 0035 y 0036 solo añaden una columna, dos tablas y un índice.
  0.9.19 abre la base de datos tal como está y las ignora, así que el bloqueo
  de solo plan de una sesión no se mantiene en 0.9.19, y los recuentos de
  tokens guardados hasta entonces vuelven a estar en el siguiente arranque de
  0.9.20. Los turns ejecutados en 0.9.19 no anotan tokens.
- **Volver a una versión anterior a 0.9.20 con `oar.db`**, una instalación
  nueva de 0.9.20 o una renombrada a mano: detén el relay por completo,
  asegúrate de que no hay ya un `copilot.db-wal` ni un `copilot.db-shm`,
  renombra `oar.db`, `oar.db-wal` y `oar.db-shm`, los que haya, a
  `copilot.db`, `copilot.db-wal` y `copilot.db-shm`, y después arranca la
  versión anterior. Si te saltas esto, la versión anterior arranca con un
  `copilot.db` nuevo y vacío. De vuelta en 0.9.20, ese se aparta si no se hizo
  nada en él, y si se hizo algo, el arranque se detiene con los dos nombres,
  código de salida 78; consulta
  [Dos archivos de base de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#two-databases).
- **Tras volver a una versión anterior y subir de nuevo, ejecuta `oar backup`
  antes de la actualización.** Las versiones anteriores a 0.9.20 no anotan que
  se ejecutaron, así que la segunda actualización no ve ningún cambio de
  versión y no hace copia.
- **Para restaurar una copia de seguridad**, consulta [Restaurar una copia de
  seguridad de la base de datos](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#restore-backup).
- Node.js 22.13 o posterior sigue bastando.

<a id="upgrade-0-9-19"></a>

### 0.9.19 <kbd>Nuevo en 0.9.19</kbd>

- **Sin migraciones.** Volver a 0.9.18 no requiere ningún paso: 0.9.18 ignora `heapLimitMb`, y la carpeta `diagnostics` se queda como está.
- **El relay tiene ahora un [límite de heap](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#out-of-memory)** y escribe una instantánea del heap en `diagnostics`, dentro de la carpeta de datos, cuando se acerca a él. Una instantánea contiene el token de acceso y las claves de API: nunca compartas una tal cual.
- **Detén `oar` y vuelve a iniciarlo una vez tras la actualización.** El proceso que inicia y vigila el relay conserva el código con el que arrancó: un reinicio por la actualización, desde la interfaz web o con `oar restart` sin el servicio de systemd solo reinicia el relay que lleva dentro. Hasta que ese proceso arranque con 0.9.19, el relay funciona sin el límite de heap, sin `heapLimitMb` y sin la instantánea del heap, y un relay que se queda sin memoria sigue quedándose caído. Con el servicio de systemd de Linux, ejecuta `oar restart`; si no, `oar stop` y después `oar start`. Para un relay iniciado por `oar copilot`, termina esa sesión e iníciala de nuevo.
- **Las sesiones de agentes iniciadas antes de 0.9.19 conservan su lista de proveedores.** Sus workers siguen funcionando durante la actualización, con el `relay_tool` con el que arrancaron. Esa lista es la de 0.9.19, así que ahora no cambia nada; le faltan los proveedores que añada una actualización posterior hasta que el worker de la sesión se reinicie, por ejemplo tras **☠️ Kill session** en el menú `⋯`.
- Node.js 22.13 o posterior sigue bastando.

<a id="upgrade-0-9-18"></a>

### 0.9.18 <kbd>Nuevo en 0.9.18</kbd>

- **Las migraciones 0031 a 0034** se ejecutan solas en el primer arranque: 0031
  marca cada mensaje en cola con su proveedor, 0032 añade las columnas del
  [selector de facturación](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing), y 0033 y
  0034 añaden las tablas de la [tarjeta de consumo de Claude
  API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#usage-card). Una versión anterior ignora las
  columnas y tablas nuevas. Los dos triggers que 0031 pone en la tabla de la queue siguen
  marcando su columna nueva allí, lo que no causa ningún daño.
- **La herramienta de agente ahora se llama `relay_tool`.** Si tus propias instrucciones,
  reglas de permisos o hooks nombran `remote_relay` o `mcp__relay__remote_relay`,
  cámbialos a `relay_tool` o `mcp__relay__relay_tool`. Consulta [El
  nombre](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#name).
- **Antes de volver a 0.9.17, vuelve a pasar a Subscription (Suscripción) los chats de Claude que usan
  la clave de Claude API.** 0.9.17 no conoce Claude API: vincula a Copilot un chat
  de un proveedor que no conoce, así que un chat que se quedó en la clave se ejecuta
  allí como chat de Copilot. Eso incluye un chat que empezó con la
  suscripción y se pasó a la clave.
- **Volver a 0.9.17 reactiva los hooks en los chats de DeepSeek.** Vuelven a ejecutar
  los hooks y la línea de estado de sus carpetas de ajustes; consulta
  [Los ajustes de carpeta no pueden desviar DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#settings-pin).
- Node.js 22.13 o posterior sigue bastando.

<a id="upgrade-0-9-17"></a>

### 0.9.17 <kbd>Nuevo en 0.9.17</kbd>

- **Las migraciones 0024 a 0030** añaden las tablas de la [tarjeta de consumo de
  DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#usage-card): el gasto por modelo y por día,
  el saldo con el que se mide y, en 0030, las cifras de una [exportación de
  consumo importada](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#import-usage-export). Se ejecutan
  solas en el primer arranque, también en un relay que nunca usa DeepSeek,
  y no tocan ninguna tabla que use una versión anterior. Una versión anterior las ignora.
- **Un token de inicio de sesión de Claude en el entorno del relay
  (`CLAUDE_CODE_OAUTH_TOKEN`) solo llega a los workers de Claude y Claude Cloud.**
  Los workers de Copilot, OpenAI, Cursor, Grok y DeepSeek se arrancan sin él,
  con o sin tmux. Consulta [Qué variables llegan a los
  agentes](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#workers).
- **`ANTHROPIC_API_KEY` y `ANTHROPIC_AUTH_TOKEN` en el entorno del relay
  no llegan a ningún worker.** Los chats de Claude que se ejecutaban con una clave así ahora se ejecutan con el
  inicio de sesión de Claude del host. Si el host no tiene ninguno, inicia sesión con
  [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#relogin) (Volver a iniciar sesión) en **Settings → Providers
  → Claude** (Ajustes → Proveedores → Claude). Consulta [Variables de entorno](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#claude).
- **Un relay arrancado desde dentro de una sesión de Claude Code ya no pasa esa
  sesión a sus workers.** Sus variables se descartan para todos los workers, también
  con un servidor tmux que todavía las lleva. Tus propios ajustes `CLAUDE_CODE_*`
  se quedan. Consulta [Qué variables llegan a los
  agentes](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29#workers).
- **Una sesión que se une a un grupo que ordenaste a mano va la primera** en el
  grupo, ya no la última. Consulta [Grupos de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#order).
- Node.js 22.13 o posterior sigue bastando, y no hace falta cambiar ningún ajuste ni ninguna clave de
  `config.json`.

<a id="upgrade-0-9-16"></a>

### 0.9.16 <kbd>Nuevo en 0.9.16</kbd>

- **Tres migraciones de la base de datos** se ejecutan solas en el primer arranque: 0019
  (las [opciones de suscripción](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#subscribe-options)
  y los prompts propios del agente que vigila), 0020, el interruptor [**Agents in this
  conversation may start sessions**](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#may-create) (Los agentes de esta conversación pueden iniciar sesiones), y 0021 (qué
  [grupos de sesiones](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29#agents) creó un agente, y qué grupos tuyos vació un agente).
  Solo añaden columnas y una tabla. Volver a una versión anterior no necesita ningún
  cambio de datos: las ignora, mantiene la regla de un solo nivel y elimina un
  grupo vacío al arrancar, como antes.
- **La migración 0022** añade la tabla de los [prompts programados](https://github.com/oar-sh/oar/wiki/Prompts-programados-%28ES%29), con de dónde
  vienen los mensajes de cada programación (`origin_json`, con sus saltos) y cuándo
  se retuvo un disparo para ti (`held_since`). Se ejecuta sola en el primer
  arranque, junto con 0019 a 0021.
- **La migración 0023** añade la tabla de las [preguntas que no bloquean](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29)
  (`relay_asks`). También se ejecuta sola en el primer arranque. Una
  versión anterior la ignora.
- **Las suscripciones que reciben `question_asked`** también reciben a partir de ahora `question_answered`,
  tu respuesta a una pregunta.
- **La protección contra bucles solo cuenta como tuyos tus propios mensajes.** Antes de 0.9.16 un
  evento del relay, el seguimiento tras un límite de uso o la nota tras un reinicio ponían a cero el
  recuento de prompts que un agente puede enviar a otros agentes antes de que se te pregunte, así que dos
  agentes que se vigilaban mutuamente podían seguir sin ti. Ahora solo lo pone a cero un mensaje
  que escribes tú, y los agentes en un bucle así te preguntan antes. Consulta
  [las reglas](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#rules).
- **Agentes que pasan argumentos que una acción no admite:** `create_session` y
  `update_session` ahora rechazan la llamada y no cambian nada; las demás acciones
  siguen ejecutándose y los nombran en `ignored`. Consulta [Acciones](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#actions).
- **Un agente que vigila y que esperó la respuesta a su propio prompt** ya no recibe además el
  `turn_end` de ese turn como evento.
- Node.js 22.13 o posterior sigue bastando, y no hace falta cambiar ningún ajuste ni ninguna clave de
  `config.json`.

<a id="upgrade-0-9-15"></a>

### 0.9.15

- **Desde 0.9.14 con una tarea de inicio automático creada a mano en Windows:** cambiar al
  modo de arranque en 0.9.14 podía eliminar sin copia una tarea existente con el mismo nombre
  (`oar-relay`, o la de antes del cambio de nombre). 0.9.15
  conserva esa tarea y pide `--replace`, que primero guarda una copia. Si una
  tarea tuya ya ha desaparecido, OAR no tiene ninguna copia de ella.
- **Cambiar el inicio automático ya no reemplaza nada que OAR no haya creado.** Una
  tarea de arranque o un lanzador editado a mano, una tarea que creó otra persona, la tarea de
  arranque de antes del cambio de nombre y una entrada de Inicio creada a mano detienen ahora el
  cambio, tanto en la interfaz web como en `oar autostart`, donde 0.9.14 los reemplazaba.
  `oar autostart <mode> --replace` los reemplaza, guardando una copia de cada uno. Consulta
  [Entradas que OAR no creó](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-hand-made).
- **Comandos nuevos:** `oar autostart` y `oar uninstall`, y `oar setup` pregunta
  por el modo de inicio automático en Windows. Consulta [El comando oar](https://github.com/oar-sh/oar/wiki/El-comando-oar-%28ES%29#autostart).
- **El paquete es más pequeño:** los README para desarrolladores, `server/README.md` con
  la API HTTP y el de la extensión del relay web, ya no están en él. Están en el
  [repositorio en GitHub](https://github.com/oar-sh/oar).
- Node.js 22.13 o posterior sigue bastando, y no hace falta cambiar ningún ajuste ni ninguna clave de
  `config.json`.

<a id="upgrade-0-9-14"></a>

### 0.9.14

> [!WARNING]
> **Inicio automático de Windows, o un relay que arrancó un gh copilot simple: guarda antes tus datos**
>
> Antes de 0.9.14, un relay que arrancaba el inicio automático de Windows, o que arrancaba un
> `gh copilot` simple después de que `oar copilot` instalara su extensión, se ejecutaba con
> la base de datos y los archivos subidos *dentro del paquete instalado*, y `npm install -g`
> los elimina junto con la versión antigua. Un relay que solo arrancaste con
> `oar start`, `oar restart` o el servicio de Linux ya se ejecutaba con la carpeta de datos
> de OAR y no necesita ninguno de los pasos siguientes.

0.9.14 copia primero esos datos, mientras se instala, a
`rescued-package-data/<time>/` en la carpeta de datos de OAR (`%APPDATA%\oar\data`,
`~/.oar/data`), y el relay adopta la copia en su siguiente arranque. npm 10
y 11 ejecutan esa copia (11.21 con un aviso), y si falla vuelven a poner la versión
antigua con sus datos. npm 12 se la salta salvo que se permita `@oar-sh/oar`:
entonces la instalación tiene éxito y los datos antiguos desaparecen. Con
`strict-allow-scripts`, npm 11 y 12 rechazan la instalación y no cambian nada.
Una entrada `allow-scripts` en `.npmrc` no ayuda al botón **Update** ni a
`oar update` de 0.9.13, porque su propio `--allow-scripts` la reemplaza. Para
ir sobre seguro, haz esta actualización a mano:

1. Cierra todas las sesiones de `gh copilot` (su extensión vuelve a arrancar el relay),
   luego ejecuta `oar stop` y espera hasta que `oar status` diga que no está en marcha. Si
   el `oar stop` de 0.9.13 no detiene un relay que arrancó el lanzador de inicio del sistema,
   termina el relay antes de instalar: finaliza los procesos del relay en el Administrador
   de tareas (node.exe ejecutando OAR).
2. Ejecuta `npm root -g` y abre `<that folder>/@oar-sh/oar/server` (normalmente
   `%APPDATA%\npm\node_modules\@oar-sh\oar\server`). Copia **ambas** carpetas, `data`
   y `uploads`, con todos sus archivos, a un lugar seguro.
3. Actualiza con los scripts de instalación de npm permitidos:
   `npm install -g --allow-scripts=@oar-sh/oar,better-sqlite3,koffi @oar-sh/oar`.
   Nunca actualices con `--ignore-scripts`: se salta la copia y los módulos
   nativos (better-sqlite3, koffi), así que después el relay no puede arrancar.
4. Antes de arrancar el relay, vuelve a copiar las dos carpetas en la misma carpeta
   `server`.
5. Ejecuta `oar start`. En `relay-console.log`, en la carpeta `logs` de OAR, busca
   `[data] Brought over the database …`: tus conversaciones deberían haber vuelto. Una
   base de datos que ya estaba en la carpeta de datos de OAR se guarda en
   `backups/<time>/` en la carpeta de OAR (`%APPDATA%\oar`, `~/.oar`). La carpeta
   adoptada conserva su base de datos como `copilot.db.adopted-<time>`; las demás
   examinadas conservan la suya como `copilot.db.older-<time>`. No se elimina nada.
6. Si el relay se detiene con `[data] Not starting: each database has changes
   newer than the other's`, las dos contienen trabajo. La línea nombra ambas carpetas; una
   puede estar bajo `rescued-package-data/<time>/data`. Elige la que quieres conservar, mueve
   los `copilot.db`, `copilot.db-wal` y `copilot.db-shm` de la otra a una
   carpeta tuya (no los elimines), y luego vuelve a ejecutar `oar start`.
7. Si ya actualizaste sin guardar y no se copió nada, OAR no puede
   recuperar la base de datos del paquete.

También en 0.9.14:

- **Un relay que no puede ejecutarse con sus datos se detiene con el código de salida 78**: cuando
  otro relay tiene su bloqueo, cuando dos bases de datos contienen trabajo más reciente, o
  cuando no se puede crear su carpeta de datos o de archivos subidos. La línea anterior a la salida
  dice cuál es el caso y qué hacer. Una unidad de systemd escrita por `oar service install`
  de 0.9.14 no lo reinicia; vuelve a ejecutar `oar service install` para obtener esa
  unidad. Consulta [Un relay por carpeta de datos](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#lock).
- **Adoptar una base de datos grande lleva minutos.** El relay registra su tamaño,
  el progreso al menos una vez por minuto y el tiempo de cada paso, y `oar start` indica
  mientras tanto que todavía la está adoptando. No arranques un segundo relay.
- **El inicio automático de Windows** ahora espera hasta 5 minutos a `%TEMP%` y a la unidad
  de datos, y el primer arranque tras la actualización pone al día una entrada o un
  lanzador generados. Consulta [Inicio automático](https://github.com/oar-sh/oar/wiki/Arrancar-el-relay-autom%C3%A1ticamente-%28ES%29#windows-data).
- **Los almacenes de agentes de Cursor** pasan a `cursor-agents` en la carpeta de datos, y
  **los archivos subidos siguen a `dataDir`**; los archivos subidos que una versión anterior dejó en
  `server/uploads` o en `uploads/` de la carpeta de estado se siguen leyendo donde
  están. Consulta [Archivos y carpetas](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#outside).
- Node.js 22.13 o posterior sigue bastando.

<a id="upgrade-0-9-13"></a>

### 0.9.13

- **La migración 0018** añade la tabla que conserva las consolas de tareas tras un
  reinicio del relay, y se ejecuta sola en el primer arranque. Las filas terminadas que el
  relay anterior a esta actualización guardaba en memoria se pierden una última vez en el
  reinicio hacia ella. Node.js 22.13 o posterior sigue bastando.
- **Ajustes nuevos** en **Settings → General**: **Ask after a queued relay
  restart has waited** (30 minutos por defecto) y **After a relay restart,
  tell interrupted sessions to carry on** (Tras reiniciar el relay, pedir a las sesiones interrumpidas que continúen) (desactivado por defecto). Una
  notificación nueva, **Queued relay restart waited its maximum time** (El reinicio del relay en cola esperó el tiempo máximo), está activada por
  defecto. Consulta [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general) y [Cuando la
  espera es larga](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29#max-wait).
- **Agentes que vigilan:** una suscripción que no nombraba eventos ahora omite los
  comandos de shell que terminaron bien; los subagents terminados y los fallos lo siguen
  despertando. Una que nombraba sus eventos los conserva. Nombra `task_finished` para recibir cada
  final de tarea. Consulta [Los eventos predeterminados](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#default-events).
- **Los scripts que publican un mensaje sin modelo** en una conversación
  existente ahora reciben el modelo, el effort y el modo propios de la conversación en lugar
  del primer modelo del relay, o un `409` con el código
  `CONVERSATION_MODEL_UNAVAILABLE` cuando ese modelo ha salido del catálogo. Consulta
  [Modelos y razonamiento](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29#agents).
- **Los agentes que pasan un modelo** a `relay_tool` deben usar un id que liste el destino;
  uno desconocido ahora se rechaza con `REMOTE_RELAY_UNKNOWN_MODEL`. Consulta
  [Qué modelos se aceptan](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#models).

<a id="upgrade-0-9-12"></a>

### 0.9.12

- **La migración 0017** añade dos índices para el historial de las conversaciones largas
  y se ejecuta sola en el primer arranque. Node.js 22.13 o posterior sigue
  bastando, y no hace falta cambiar ningún ajuste ni ninguna clave de `config.json`.
- **Dos ajustes nuevos** en **Settings → General**: **Mark a background task as
  quiet after** (Marcar una tarea en segundo plano como silenciosa tras) (10 minutos por defecto, para el relay) y **Messages kept per
  conversation for switching back** (Mensajes guardados por conversación para volver) (200 por defecto, en cada navegador). Consulta
  [Ajustes](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#general).
- **Los comandos en segundo plano de Claude** pueden ejecutarse 2 horas por defecto y hasta 8
  cuando Claude lo pide: **Settings → Providers → Claude → Claude background
  command limit** (Ajustes → Proveedores → Claude → Límite de comandos en segundo plano de Claude). OAR ahora define `BASH_DEFAULT_TIMEOUT_MS`,
  `BASH_MAX_TIMEOUT_MS` y `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` para sus
  sesiones de Claude, así que los valores de estas variables en el entorno del relay ya no
  se aplican. Consulta [Límite de comandos en segundo plano](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29#background-limit).
- **Las sesiones que están en marcha mientras actualizas** conservan su agente hasta que vuelve a
  arrancar, y hasta entonces no muestran salida en la consola de un comando. Consulta
  [Sesiones que estaban en marcha](#sessions).

<a id="upgrade-0-9-11"></a>

### 0.9.11

- **Detrás de un proxy inverso en otra máquina, define `trustProxy` y
  `allowedOrigins`.** 0.9.11 es la primera versión que comprueba el origen de
  la conexión en vivo y lee la dirección del cliente, el host y el esquema de las cabeceras
  `X-Forwarded-*` solo cuando el proxy es de confianza. Un proxy o un túnel en
  la propia máquina del relay ya es de confianza. Para uno en otra máquina, o
  uno que reescribe la cabecera `Host`, añade las dos claves a `config.json` y
  reinicia el relay. Sin ellas la página carga pero no recibe actualizaciones en vivo,
  y todos los clientes comparten la dirección del proxy y su bloqueo de inicio de sesión. Consulta
  [Un proxy en otra máquina](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#other-host).
- **Diez tokens incorrectos desde una dirección en un minuto reciben `429`** hasta
  que termina el minuto. Las solicitudes desde la propia máquina del relay que nada
  reenvió nunca se cuentan. Consulta [Protecciones en el inicio de sesión](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#protections).
- **`?token=` solo funciona en la dirección de la página.** Los scripts que piden direcciones de la API, de archivos
  o de recursos con `?token=` deben enviar en su lugar `Authorization: Bearer <token>`,
  o la cookie; un cliente de Socket.IO lo pasa como `auth.token`. Consulta
  [Formas de presentarlo](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29#present).
- **Restart web relay, cancelar un reinicio en cola y Empty queue (Vaciar la cola) solo necesitan
  el token**, desde cualquier dispositivo con la sesión iniciada. El socket de los workers de sesión y la
  ejecución de operaciones de imagen solo responden a solicitudes desde la máquina del relay que
  ningún túnel ni proxy reenvió. Consulta
  [Endpoints que solo puede usar la máquina del relay](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29#localhost-only).
- **Cuatro migraciones de la base de datos** (vistas previas, grupos de sesiones, la posición en un
  grupo, el registro de accesos a enlaces compartidos) se ejecutan solas en el primer arranque. Node.js
  22.13 o posterior sigue bastando.
- **Las dependencias están fijadas.** Los paquetes que OAR usa directamente, entre ellos los SDK de Claude,
  Copilot y Cursor, se instalan en las versiones exactas con las que se probó la
  versión; una más reciente llega con una actualización de OAR.

<a id="changelog"></a>

## Qué ha cambiado

El registro de cambios está en [oar.sh](https://oar.sh/es/#changelog) y en el repositorio como
`CHANGELOG.md`. Cada versión también tiene notas de la versión en GitHub, que abre el
enlace **release notes** de **Settings → General**. Los pasos que una actualización necesita
de ti están bajo *Upgrade notes* (Notas de actualización) en la entrada de una versión, cuando los tiene.

<a id="troubleshooting"></a>

## Si no funciona

| Lo que ves | Qué hacer |
|---|---|
| La comprobación no encuentra nada | Pulsa **Check for updates** y lee la línea de al lado. `Update check failed — the update server could not be reached` significa que el host del relay no recibió respuesta de oar.sh en 5 segundos; comprueba su red y su proxy. `Never checked.` tras pulsarlo significa lo mismo |
| El interruptor y el botón están desactivados | `OAR_NO_UPDATE_CHECK=1` está definida para el relay. Quítala y reinicia el relay, o usa `oar update --to <version>` |
| `Could not fetch <url>.` de `oar update` | El terminal no puede llegar al manifiesto, o `OAR_UPDATE_MANIFEST_URL` es incorrecta. Prueba `oar update --to <version>` |
| La actualización falla con un error de permisos (`EACCES`) | npm no puede escribir en la carpeta en la que está el paquete. No uses `sudo`. Ejecuta el instalador en macOS o Linux, o da a tu usuario una carpeta global de npm que le pertenezca; consulta [Instalación](https://github.com/oar-sh/oar/wiki/Instalaci%C3%B3n-%28ES%29#npm) |
| La actualización se ejecutó pero el relay no volvió | El reinicio espera a los turns en curso; busca el banner y espera o cancélalo. Si el relay está caído, arráncalo con `oar start` y lee el registro en la [carpeta de registros](https://github.com/oar-sh/oar/wiki/Archivos-y-carpetas-%28ES%29#logs) del relay |
| La versión no cambia tras una actualización | La línea `Update to <version> did not apply.` y el registro de debajo dicen por qué. Ejecuta `oar update` desde un terminal, u `oar update --to <version>`, y observa la salida de npm |
| `oar update` dice `Already up to date` en una beta que quieres dejar | Usa `oar update --to <stable version>` |
| `Update failed: @oar-sh/oar@<version> is installed, but its SQLite binding did not build …` | <kbd>Nuevo en 0.9.23</kbd> Termux, ARM de 32 bits o FreeBSD: faltan las herramientas de compilación o la compilación se rompió. El relay sigue en marcha. Instala Python 3, make y un compilador de C++, en Termux con `pkg install python clang make`, ejecuta `oar build-native` y luego reinicia el relay |
| <kbd>Nuevo en 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not installed: its SQLite binding could not be built here (…)`, o desde `oar update` `Not updated to <version>: its SQLite binding could not be built here (…).` | Termux, ARM de 32 bits o FreeBSD: falta una herramienta de compilación. No se instaló nada y el relay sigue en marcha. Instala lo que nombra el mensaje (node-gyp con `npm install -g --ignore-scripts node-gyp`; Python 3, make y un compilador de C++, en Termux `pkg install python clang make`) y actualiza de nuevo |
| <kbd>Nuevo en 0.9.33</kbd> `Update failed: @oar-sh/oar@<version> was not kept: its SQLite binding did not build (…)`, o desde `oar update` `Not updated: <version> cannot run here without that build, so <running> is installed again, whole. The relay keeps running it.` | El binding de la versión nueva no compiló y su better-sqlite3 difiere del que está en ejecución, así que se volvió a instalar la versión en ejecución con su binding; el relay sigue en marcha. La salida de la compilación está en el **Update log**. Corrige lo que nombra y actualiza de nuevo |
| Falta **Update** | El relay se ejecuta desde un checkout de git, la actualización se descartó, o aún no se conoce ninguna versión más reciente. Pulsa primero **Check for updates** |
| Tras la actualización, un chat de Claude o de Cursor muestra `Installing the … SDK` | <kbd>Nuevo en 0.9.24</kbd> El relay descarga una vez el SDK de agentes de la nueva versión. El mensaje se ejecuta cuando termina la descarga. Consulta [SDK de agentes](https://github.com/oar-sh/oar/wiki/Soluci%C3%B3n-de-problemas-%28ES%29#agent-sdks) en Solución de problemas |

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/updates/">oar.sh/es/docs/updates/</a>. Los cambios hechos aquí se sobrescriben.</sub>
