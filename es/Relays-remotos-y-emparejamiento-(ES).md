<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) · [Deutsch](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%A8%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E4%B8%AD%E7%BB%A7%E4%B8%8E%E9%85%8D%E5%AF%B9-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E4%B8%AD%E7%B9%BC%E8%88%87%E9%85%8D%E5%B0%8D-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Si ejecutas más de un relay de OAR, por ejemplo uno en tu estación de trabajo
y otro en un servidor, puedes emparejarlos. Un agente de cualquier
conversación puede entonces listar y leer las sesiones del otro relay, enviar
un prompt a una, iniciar una nueva, esperar la respuesta y traerte una
pregunta que hizo el otro agente. Tú decides a qué relays puede acceder un
agente, y hasta dónde.

Los agentes usan para ello la herramienta `relay_tool`. Sus acciones se
describen en la [referencia](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29); esta
página trata de lo que configuras y lo que ves. Para sesiones en el *mismo*
relay, consulta [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29).

<a id="pairing"></a>

## Emparejamiento

1. Abre [**Settings → Relays** (Ajustes → Relays)](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29#relays).
2. En **Add a relay** (Añadir un relay), pega el enlace de emparejamiento del otro relay: su
   dirección web con `?token=`, tal como lo da **Copy pairing link** (Copiar el enlace de emparejamiento) en ese relay
   (consulta [Generar un nuevo token del relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#rotate)). Su
   dirección web sin más también funciona; entonces pegas su token en el paso siguiente.
3. Deja marcada **Also add this relay there** (Añadir también este relay allí) si el otro relay también debe
   listar este. Pulsa **Add** (Añadir).

OAR comprueba la dirección con el `?token=` que lleve el enlace pegado. Si no
lo lleva, o si el otro relay no lo acepta, aparece un campo **Token of the other
relay** (Token del otro relay); pega allí el token del otro relay y vuelve a pulsar **Add**.
También puedes abrir el campo desde el principio con **Use a different token** (Usar otro token). El
token se envía una vez y no se guarda en la página. <kbd>Nuevo en 0.9.27</kbd> Este relay
nunca envía su propio token: solo guarda su hash.

El relay obtiene el nombre del otro relay del propio otro relay. Con **Also add
this relay there** marcada, después se presenta usando su **Public
address** (Dirección pública), para que el emparejamiento funcione en ambos sentidos. <kbd>Nuevo en 0.9.27</kbd>
La presentación no lleva ningún token: con 0.9.27 o posterior en ambos relays,
cada uno recibe una [clave propia](#keys); a un relay más antiguo se le pide
que añada este a mano. La línea de
estado bajo el formulario te dice cómo ha ido, por ejemplo que el relay se
añadió y también añadió este, o que añadirlo allí falló y por qué. El relay del
otro lado muestra la entrada con una etiqueta **Paired automatically** (Emparejado automáticamente). Ese relay
conserva la entrada aunque todavía no pueda llegar a la dirección.

<kbd>Nuevo en 0.9.45</kbd> El id de un relay emparejado no puede estar vacío ni ser
`self` o `this`: se rechaza un emparejamiento o una clave solo de entrada que
nombre un id así, en mayúsculas o en minúsculas.

<a id="identity"></a>

### El nombre y la dirección de este relay

En **Settings → Relays**, la parte superior de la pestaña muestra el nombre de
este relay y los campos que necesitan los otros relays:

- **Relay name** (Nombre del relay) es el nombre con el que los relays
  emparejados conocen a este relay, y el nombre de la
  [app instalada](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29#name). Si está vacío, se usa
  el nombre de host de la máquina. <kbd>Nuevo en 0.9.26</kbd> Se configura aquí, arriba
  del todo en la pestaña; antes se configuraba en **General** y la pestaña
  Relays solo lo mostraba. El campo vacío muestra el nombre de host con el que
  el relay se identifica entonces, y un cambio de nombre hecho en otro
  dispositivo aparece al instante en un Settings abierto.
- **Public address** es cómo llegan los otros relays a este: la dirección con la
  que abres este relay desde otro dispositivo. Hace falta para **Also add this relay
  there**. Si está vacía cuando añades un relay, OAR guarda como dirección
  pública la dirección de la página desde la que emparejas, salvo que esa
  página esté en una dirección de loopback como `localhost`; entonces el
  emparejamiento de vuelta falla hasta que introduces una.
- **Accept prompts from other relays' agents** (Aceptar prompts de agentes de otros relays) se describe
  [más abajo](#inbound).

<a id="removing"></a>

### Quitar un emparejamiento

**Remove** (Quitar) en la fila de un relay termina el lado de este relay: los agentes de
aquí ya no pueden trabajar en ese relay. No deshace el otro lado:

- El otro relay conserva su propia entrada para este. Quítala allí también
  para desemparejarlos en ambos sentidos.
- <kbd>Nuevo en 0.9.27</kbd> El otro relay sigue teniendo la clave que le dio este relay.
  **Revoke key** (Revocar la clave) en su fila detiene esa clave hasta que la
  renuevas, o hasta que alguien con el enlace de emparejamiento de este relay
  lo vuelve a añadir. Solo quitar el relay *y* [generar un nuevo token del
  relay](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#rotate) aquí lo dejan fuera para siempre. Un relay
  anterior a 0.9.27 puede seguir teniendo un token de este relay de un
  emparejamiento anterior; el token nuevo también lo anula.

> [!WARNING]
> **El token del relay es el verdadero límite**
>
> Cualquiera que tenga el token de un relay tiene acceso total a él. **Agents may** (Los agentes pueden) y
> **Accept prompts from other relays' agents** limitan lo que hacen los *agentes* a
> través de la herramienta; no limitan lo que hace directamente quien tiene el
> token. <kbd>Nuevo en 0.9.27</kbd> La clave de un relay emparejado es más limitada: solo
> abre las rutas por las que los relays se llaman entre sí.

<a id="keys"></a>

### Claves propias <kbd>Nuevo en 0.9.27</kbd>

Con 0.9.27 o posterior en ambos relays, los relays emparejados ya no guardan
el token del relay del otro. El emparejamiento usa una vez el token del
enlace: cada relay envía al otro una clave que creó para él, cada clave se
comprueba de vuelta en la dirección que tiene guardada el relay que la recibe,
y el token se mantiene solo en memoria mientras se añade el relay: en cuanto
la clave funciona, nunca se escribe en la base de datos. A partir de entonces,
cada relay inicia sesión en el otro con su clave. Los relays emparejados antes
pasan solos a las claves en más o menos un minuto después de que ambos se
actualicen, sin que tengas que hacer nada.

- **Qué abre una clave.** Solo las rutas por las que los relays se llaman
  entre sí: identidad y estado, modelos, consumo, los ajustes de cada
  proveedor para leerlos, sesiones (listar, leer, enviar prompts, crear,
  detener, archivar, los ajustes de una sesión que inició ese relay, la salida
  de una tarea en segundo plano), preguntas, vigilancias y la lectura de la
  Inbox. El emparejamiento, los cambios de ajustes, los archivos, la facturación de una sesión y
  responder cualquier tarjeta o pregunta por su propia ruta responden `403 REMOTE_RELAY_PEER_SCOPE`.
  Una clave nunca cuenta como tú. <kbd>Nuevo en 0.9.44</kbd> Tus respuestas desde la Inbox
  de un relay emparejado llegan por la ruta de respuesta del relay, según el
  nivel de su entrada aquí; consulta [Tarjetas de un relay emparejado](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#paired-answers).
- **Cambiar el token de un relay** no rompe un emparejamiento con clave. Solo
  los relays sin clave necesitan el nuevo enlace de emparejamiento; el cuadro
  de diálogo del token los lista.
- **En un solo sentido.** Si lo añades con **Also add this relay there**
  desactivada, el token del enlace se usa solo para añadirlo y nunca se
  guarda. El otro relay le da a este una clave y lo lista como **Inbound
  only** (Solo entrante): nunca llama a este relay, y su **Remove** revoca la
  clave al instante. Los prompts de aquí llegan allí verificados, y su Inbox,
  las preguntas y las vigilancias funcionan. Si falla algún paso, no se guarda
  nada y el formulario dice por qué; vuelve a añadirlo. Para que funcione en
  ambos sentidos, añade el relay otra vez con la casilla marcada (**Re-pair**,
  Volver a emparejar, abre eso), o añade este relay en el otro lado; la
  entrada de solo entrada pasa a ser normal, sin una segunda fila.
- **Con un relay anterior a 0.9.27** no hay claves: este relay guarda el token
  de ese relay, que allí lo abre todo, y sus prompts llegan allí como
  *claimed*, es decir, no verificados (ver abajo).
- **Renew key** (Renovar la clave) envía una clave nueva y **Revoke key** la
  anula al instante, y sus prompts anteriores pierden también su peso, hasta
  que la renuevas o ese relay vuelve a añadir este desde su enlace de
  emparejamiento. Las claves se renuevan solas cada 30 días.
- **Una identidad cambiada queda retenida.** En cuanto un relay tiene una
  clave, o este relay tiene una clave suya, también en un solo sentido, su
  dirección y su id de relay quedan fijados. Si otro relay responde en su
  dirección, o cambias la dirección, sus claves se revocan, no se le envía
  nada de lo que este relay guarda para él (la clave que dio a este relay, o
  un token) y no se emite nada hasta que pulses **Confirm** (Confirmar) en su
  fila, que dice **Identity changed** (Identidad cambiada). Volver a poner la
  dirección con la que recibió la clave levanta una retención que solo causó
  el cambio de dirección.

Cada fila dice cómo inicia sesión el relay:

| Etiqueta | Significado | Qué hacer |
|---|---|---|
| **Keyed** (Emparejado con claves) | Claves en ambos sentidos | Nada |
| **Legacy token** (Token heredado) | Todavía llama con el token de este relay, o su clave aún no está confirmada | **Re-pair** |
| **Old version** (Versión antigua) | Un OAR anterior a 0.9.27 | Actualízalo y luego **Re-pair** |
| **One way** (En un solo sentido) | Añadido con **Also add this relay there** desactivada | **Re-pair** para que funcione en ambos sentidos |
| **Inbound only** | Añadió este relay en un solo sentido e inicia sesión aquí con una clave que le dio este relay; este relay nunca lo llama | **Remove** revoca su clave |
| **Re-add from link** (Volver a añadir desde el enlace) | Ya no acepta lo que tiene este relay: allí se revocó su clave, ya no lista este relay, o este relay no tiene ninguna | Pega su enlace de emparejamiento en **Add a relay** |

**Re-pair** es un clic: claves en ambos sentidos otra vez. Cuando este relay
ya no tiene nada que funcione allí, o el otro relay es más antiguo, abre **Add
a relay** con la dirección rellenada: pega el enlace de emparejamiento y la
entrada se actualiza en su sitio.

<a id="origins"></a>

### Prompts verificados y no verificados <kbd>Nuevo en 0.9.27</kbd>

Un prompt, una sesión nueva, una pregunta o una vigilancia de un relay
emparejado indica el relay al que pertenece su clave, con el nombre que le
diste aquí. Lo que la solicitud dice sobre su relay no se usa.

- **No verificado.** Un relay sin una clave confirmada aquí (un OAR anterior a
  0.9.27, o una clave aún no confirmada) sigue llegando a sus sesiones aquí, y
  sus prompts llegan. Muestran una etiqueta **claimed** (no verificado) en la
  insignia **↗ from …**, el agente lee "(unverified)" en la primera línea del
  prompt, y no abren nada: ni acceso a respuestas, ni margen de saltos, ni
  respuesta de vuelta a la sesión que lo inició, ni supresión de push. Las
  preguntas y las vigilancias de un relay así se rechazan. Al agente que envía
  se le dice por qué y qué lo arregla. Los prompts guardados antes de 0.9.27
  también se leen como no verificados.
- **Declaraciones rechazadas.** Una clave que dice ser de otro relay se
  rechaza (`REMOTE_RELAY_ORIGIN_MISMATCH`), igual que una solicitud con
  cualquier otra credencial que dice ser de un relay que tiene clave
  (`REMOTE_RELAY_PEER_KEY_REQUIRED`). Cada rechazo se registra y se cuenta en
  la fila de ese relay, *N refused claims since start*, hasta que este relay
  se reinicia, y el primero de cada relay deja un aviso en la Inbox.

Consulta también [Relays emparejados en la página de Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#paired-relays).

<a id="status"></a>

## En línea o sin conexión

Cada relay emparejado muestra un punto y una línea con su nombre de host, su
versión de OAR (cuando se conoce) y cuándo se vio por última vez, o *not
reached yet* (aún no alcanzado). Para un punto distinto de Online (En línea) o Not checked yet (Aún no comprobado), el motivo
aparece bajo el nombre. Este relay comprueba cada relay emparejado una vez por minuto.
**Check** (Comprobar) comprueba uno ahora. **Open** (Abrir) abre el relay en una pestaña nueva.

| Punto | Significado |
|---|---|
| Online | El relay respondió. |
| Offline (Sin conexión) | No se pudo llegar a él, o una pasarela delante de él informa de que está caído. |
| Token not accepted (Token no aceptado) | Respondió, pero rechazó el token o la clave guardados para él. <kbd>Nuevo en 0.9.27</kbd> La línea bajo el nombre dice cuál: *Rejected the key it gave this relay (401)* o *Rejected the token (401)*. |
| Error | Algo más salió mal; la línea bajo el nombre dice qué. |
| Not checked yet | Todavía no ha terminado ninguna comprobación. |

<a id="unlock"></a>

## Mencionar un relay para desbloquearlo

Los agentes siempre pueden ver qué relays están emparejados. Pero un relay
emparejado está *bloqueado* en una conversación hasta que lo abres, para que
un agente no entre en un relay al que no te referías. Dos cosas lo abren:

- **Lo mencionas** en uno de tus mensajes. Escribe `@` y elige el relay de la
  [lista](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29#mentions), o escribe su nombre o su nombre de host. Un nombre de host que es una
  dirección IP o `localhost` nunca cuenta, y un relay cuyo nombre es una
  dirección solo cuenta con una `@` delante.
- **Un agente de ese relay escribe en la conversación.** El relay queda
  entonces abierto para la conversación, dentro de lo que permite **Agents
  may**, para que el agente al que se preguntó pueda responder, repreguntar o
  informar más tarde.

Una vez desbloqueado, un relay queda abierto durante el resto de la
conversación. Un prompt de un agente nunca desbloquea ningún *otro* relay. Un
relay bloqueado lo rechaza todo excepto listar los relays; al agente se le
indica que te pida que lo menciones. Este relay en sí no necesita mención.

<a id="agents-may"></a>

## Qué pueden hacer los agentes

Cada relay emparejado tiene un menú **Agents may** en su fila. Los
emparejamientos nuevos empiezan en **Full** (Acceso total).

| Nivel | Qué puede hacer un agente en ese relay |
|---|---|
| **Read only** (Solo lectura) | Mirar: listar y leer sesiones, leer la salida de un comando en segundo plano, ver los proveedores y lo que les queda a los planes, esperar una respuesta, vigilar sesiones. |
| **Read and prompt** (Leer y enviar prompts) | Todo lo anterior, y enviar prompts a una sesión existente. |
| **Full** | Todo lo anterior, e iniciar sesiones, <kbd>Nuevo en 0.9.16</kbd> cambiar sus ajustes, detener turns y archivar. <kbd>Nuevo en 0.9.27</kbd> Ningún agente responde una pregunta en otro relay: solo tú, con la sesión iniciada allí. |

La referencia lista las [acciones por nivel](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#agents-may).

<kbd>Nuevo en 0.9.45</kbd> **Tu nivel también limita aquí las llamadas de ese relay.**
Este relay limita las llamadas de un relay emparejado a sus
[proyectos](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29#paired) y
[pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29) a su propio nivel de **Agents may** para ese
relay, permita lo que permita el relay que llama: *Read only* para las
lecturas y `step_result`, *Read and prompt* para `update_slice`,
`propose_rule`, el resultado de una comprobación de commit, `run_pipeline` y
`control_run`, *Full* para `update_project` y `update_pipeline`. Por debajo
del nivel, la respuesta es `REMOTE_RELAY_FORBIDDEN`, que nombra el permiso y
el nivel necesario, y no se lee ni se cambia nada. Así, un emparejamiento
fijado aquí en *Read only* o *Read and prompt* rechaza ahora cambios de
proyecto de ese relay que 0.9.44 dejaba pasar; súbelo donde sus agentes los
necesiten.

<kbd>Nuevo en 0.9.39</kbd> **may use my linked browsers** (puede usar mis navegadores
vinculados) en la fila de un relay, desactivado por defecto y presente
también en una fila de solo entrante, deja que los agentes de ese relay usen
los navegadores vinculados a este relay, mientras aquí esté activado **Agents
may use linked browsers** (Los agentes pueden usar los navegadores
vinculados). Su propio usuario sigue permitiendo cada conversación en una
tarjeta allí, y necesitan este relay desbloqueado con **Full**. Consulta
[Vínculo con el navegador](https://github.com/oar-sh/oar/wiki/V%C3%ADnculo-con-el-navegador-%28ES%29#paired).

<a id="inbound"></a>

### Accept prompts from other relays' agents

Este interruptor está en este relay y decide qué pueden hacer aquí los agentes
de *otros* relays. Está activado de forma predeterminada. Si lo desactivas,
sus agentes todavía pueden listar y leer aquí las sesiones y la salida de los
comandos en segundo plano, esperar respuestas y ver los proveedores y el
consumo del plan de este relay. Se rechaza todo lo que cambia algo: enviar
prompts, iniciar sesiones, responder preguntas, detener turns, archivar y
desarchivar, y vigilar sesiones aquí. El rechazo que reciben dice: *This
relay does not accept prompts from other relays' agents* (Este relay no acepta prompts de agentes de otros relays).

El interruptor solo afecta a los agentes de otros relays. A los agentes de
este relay que trabajan en sesiones de aquí los rige el ajuste **Agents may start and use
sessions on this relay** (Los agentes pueden iniciar y usar sesiones en este relay), no este interruptor.

Es una decisión distinta de **Agents may**: ese limita a tus agentes en otro
relay; este limita a los suyos en el tuyo.

<a id="limits"></a>

## Límites que te protegen

- **Dos relays, no tres.** Un prompt que ya ha cruzado dos relays no pasa a un
  tercero salvo que hayas desbloqueado ese relay tú mismo con una mención.
  Siempre se puede responder al relay del que vino el prompt. Leer y esperar
  nunca se limitan de esta forma. <kbd>Nuevo en 0.9.26</kbd> Una sesión que inició un
  agente de un relay emparejado siempre puede enviar a la sesión que la
  inició, también cuando su turn atiende además prompts de sesiones de su
  propio relay, así que su informe vuelve por el mismo camino por el que llegó
  su trabajo. Otra sesión de ese relay, un tercer relay y una sesión nueva
  siguen sujetos al límite.
- **La protección contra bucles.** Cuando el agente de una conversación ha
  enviado 30 prompts a otros agentes sin un mensaje tuyo entremedias, el
  siguiente te pregunta en una tarjeta, en cualquier modo del relay. Enviar un
  prompt, iniciar una sesión y responder una pregunta cuentan cada uno, y
  también los dirigidos a sesiones de este relay. **Allow** (Permitir) reinicia
  la cuenta. <kbd>Nuevo en 0.9.28</kbd> El número es el ajuste **Loop guard** (Protección
  contra bucles), y la tarjeta también ofrece **Allow for this session**
  (Permitir en esta sesión). Una sesión que inició un agente puede informar a
  la sesión que la inició sin que cuente. Consulta [La protección contra
  bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard).
- **Aprobación en *ask* y *plan*.** En estos [modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29#agent-tools), cada acción
  que cambia algo en otro relay te pregunta primero en una [tarjeta de pregunta](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29#approvals):
  enviar prompts, iniciar una sesión, responder una pregunta, detener y archivar.
- **Al agente del otro lado se le avisa.** El prompt que recibe empieza con
  una línea que dice que otro agente le está hablando, con el relay y la
  sesión que lo envían.
- **Tus cuentas no se mueven.** Una sesión iniciada en otro relay usa las
  cuentas de proveedor de ese relay, no las tuyas de aquí.

<a id="what-you-see"></a>

## Lo que ves

En el relay que *recibe* el prompt de un agente:

- **↗ from …** (de …) en el mensaje: una insignia con el relay que lo envía, su
  sesión y el modelo del agente. Enlaza de vuelta a la sesión de origen.
- <kbd>Nuevo en 0.9.21</kbd> Un **ⓘ** en la fila de la sesión en la [lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#info),
  cuyo menú dice *Started by an agent on relay “name”* (Iniciada por un agente
  en el relay «nombre») y abre allí la sesión del agente. Antes de la 0.9.21,
  la fila mostraba **↗ name**.
- **Ninguna [notificación de «respuesta lista»](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events)** para un turn que inició un agente. El
  agente que espera la respuesta informa él mismo a su usuario. Las
  notificaciones de preguntas siguen llegando.

En el relay donde *corre* el agente, la llamada aparece como una línea de
actividad con un 🛰️, y una pregunta del agente remoto llega como una tarjeta
en tu conversación. Las esperas más largas se fijan con **Longest wait per tool call** (Espera máxima por llamada a herramienta) en
[Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#waiting); ese
control deslizante también se aplica a los relays emparejados.

<kbd>Nuevo en 0.9.20</kbd> Este relay también consulta la
[Inbox](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#inbox) de cada relay emparejado más
o menos cada 20 segundos, aunque no haya ningún navegador abierto. Así, la
insignia de **Inbox** (Bandeja de entrada) sigue a las tarjetas de allí en
unos 20 segundos, la tarjeta de aprobación de un relay emparejado dice
[de qué se trata](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29#paired-approvals), y una
tarjeta a la que espera un turn de allí puede [avisar a tus dispositivos](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#paired-relays)
una vez, también cuando ese relay no los tiene configurados.

Un agente también puede pedir que lo despierten cuando pase algo en sesiones
de un relay emparejado. Eso se llama [vigilar sesiones](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29);
el lado de la herramienta está en la
[referencia](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#watching).

<a id="addresses"></a>

## Direcciones y tokens

- Las direcciones remotas deben usar `https://`. Una dirección pegada sin
  esquema se lee como `https://`. Un enlace del cliente web pegado funciona;
  OAR lo reduce a la dirección base del relay.
- `http://` sin cifrar solo se acepta para direcciones de loopback (un
  reenvío de puertos por SSH, por ejemplo) y rangos de red privados:
  `10.x.x.x`, `172.16.x.x` a `172.31.x.x`, `192.168.x.x`, `100.64.x.x` a
  `100.127.x.x` y el rango IPv6 `fc00::/7`. Un relay al que se llega así se
  marca con un aviso. En un rango privado, el aviso dice que el token cruza tu
  red sin cifrar.
- Un `?token=` en un enlace pegado se usa para el emparejamiento y no se
  guarda como parte de la dirección almacenada.
- <kbd>Nuevo en 0.9.27</kbd> La clave del otro relay, o el token de un relay anterior a
  0.9.27, se guarda en este relay. Nunca aparece en la lista de ajustes ni en
  la página web. La herramienta nunca da una clave ni un token a un agente: sus llamadas pasan por este relay, que lo añade. Sin embargo, un
  agente corre como el usuario del relay y podría leer lo que está guardado en
  disco: consulta [Secretos](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29#secrets).

<a id="troubleshooting"></a>

## Si no funciona

| Qué pasa | Por qué, y qué hacer |
|---|---|
| El agente dice que el relay está bloqueado (`REMOTE_RELAY_LOCKED`) | No lo has mencionado en esta conversación. Escribe `@` y elige el relay. |
| La fila muestra **Offline** (o el agente recibe `REMOTE_RELAY_OFFLINE`) | El otro relay no está en marcha o no se puede llegar a él en la dirección guardada. Pulsa **Check** cuando vuelva. |
| **Token not accepted** (o `REMOTE_RELAY_UNAUTHORIZED`) | El token del otro relay cambió, o ya no acepta la clave que le dio a este relay. Pega su enlace de emparejamiento en **Add a relay**; la fila existente se actualiza. |
| La fila dice **Re-add from link**, o el agente recibe *Relay "…" refused this call … Ask the person to re-add relay "…" from its link* | <kbd>Nuevo en 0.9.27</kbd> El otro relay rechaza a este porque le falta una clave que acepte (`REMOTE_RELAY_PEER_KEY_REQUIRED`): una copia de seguridad restaurada, la clave revocada o la entrada quitada allí. Pega su enlace de emparejamiento en **Add a relay**; las claves siguen en ambos sentidos, también después de un **Revoke key** allí. O bien, en el otro relay, **Renew key** en la fila de este relay le envía una clave nueva. |
| Después de volver a 0.9.26 o anterior, los relays emparejados muestran *unauthorized* (no autorizado) | <kbd>Nuevo en 0.9.27</kbd> Esa versión no puede usar claves. Quita cada relay emparejado en **Settings → Relays** antes de volver atrás, y vuelve a emparejarlos después. Consulta [Volver a 0.9.26](https://github.com/oar-sh/oar/wiki/Actualizar-OAR-%28ES%29#downgrade-0-9-26). |
| Un prompt muestra **claimed**, o el agente que lo envió recibió *Arrived unverified: …* | <kbd>Nuevo en 0.9.27</kbd> Ese relay no tiene aquí ninguna clave confirmada. Actualiza ambos relays a 0.9.27 o posterior y usa **Re-pair**. Consulta [Prompts verificados y no verificados](#origins). |
| `REMOTE_RELAY_ORIGIN_MISMATCH` en el registro o en una respuesta | <kbd>Nuevo en 0.9.27</kbd> La clave de un relay emparejado dijo ser de otro relay y se rechazó. Un OAR honesto nunca hace esto: revisa qué se ejecuta allí y, si tienes dudas, usa **Revoke key** en su fila. |
| `REMOTE_RELAY_PEER_SCOPE` | <kbd>Nuevo en 0.9.27</kbd> Se usó la clave de un relay emparejado en una ruta fuera de las rutas entre relays, como los ajustes, los archivos o la ruta de respuesta propia de una tarjeta. Es así por diseño; hazlo en el propio relay. |
| Añadirlo en un solo sentido dice *Nothing was saved here* | <kbd>Nuevo en 0.9.27</kbd> El intercambio de claves falló a medias (el otro relay se desconectó, respondió un proxy o rechazó el token del enlace). No se guardó nada. Vuelve a pulsar **Add**. |
| Al añadirlo se indica que el otro relay no aceptó el token | Pega su token en **Token of the other relay** y vuelve a pulsar **Add**. |
| Añadirlo funcionó, pero "adding this relay there failed" | A menudo **Public address** está vacía, o el otro relay ejecuta un OAR antiguo. Añade este relay a mano en el otro lado. <kbd>Nuevo en 0.9.27</kbd> Un relay anterior a 0.9.27 no recibe ningún token de este: añade este relay allí con el enlace de emparejamiento de este relay. |
| El otro relay ejecuta un OAR antiguo | Un relay de antes del emparejamiento se puede seguir añadiendo desde aquí, y su fila muestra su versión de OAR, pero no puede emparejarse de vuelta. Algunas acciones, como el consumo del plan y vigilar sesiones, necesitan un relay más nuevo y lo indican. |
| Los agentes del otro relay no pueden enviar prompts aquí (`REMOTE_INBOUND_DISABLED`) | **Accept prompts from other relays' agents** está desactivado en este relay. |
| Un agente recibe un rechazo con `REMOTE_RELAY_HOP_LIMIT` | El prompt en el que trabaja vino de otro relay y viajaría a un tercero. Menciona tú mismo ese tercer relay para permitirlo. <kbd>Nuevo en 0.9.26</kbd> Una sesión iniciada desde un relay emparejado ya no recibe un rechazo cuando informa a la sesión que la inició; para eso su propio relay necesita 0.9.26. |
| Esa dirección es este relay | Pegaste la dirección de este mismo relay. Pega la dirección de otro relay. |

Todos los códigos de error aparecen en
[Errores](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#errors).

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/remote-relays/">oar.sh/es/docs/agents-together/remote-relays/</a>. Los cambios hechos aquí se sobrescriben.</sub>
