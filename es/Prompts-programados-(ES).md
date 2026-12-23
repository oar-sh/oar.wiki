<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Scheduled-prompts) · [Deutsch](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BA%88%E7%B4%84%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AE%9A%E6%97%B6%E6%8F%90%E7%A4%BA%E8%AF%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8E%92%E7%A8%8B%E6%8F%90%E7%A4%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un agente puede pedir al relay que envíe un prompt más tarde: una vez a una
hora fijada, cada N minutos, o ambas cosas. Una revisión nocturna, un repaso
cada media hora o una comprobación dentro de una hora siguen en marcha tras un
reinicio del relay o una actualización. Los temporizadores de la propia CLI
del agente no sobreviven a eso.

El agente crea una programación con la acción [`schedule`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#schedule) de la
herramienta `relay_tool`. El relay la guarda en su base de datos y, cuando
toca, pone el prompt en la cola de la sesión como un mensaje.

<a id="setup"></a>

## Activarlo

Las programaciones necesitan **Settings → Relays → Agent sessions → Agents may start and use
sessions on this relay** (Ajustes → Relays → Sesiones de agentes → Los agentes pueden iniciar y usar sesiones en este relay), incluso para la propia conversación de un
agente. Consulta [Sesiones de agente](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#setup). Las programaciones viven en el
relay que ejecuta la sesión; un agente no puede crear una en un relay
emparejado, que guarda las suyas.

<a id="when"></a>

## Cuándo se dispara

| El agente indica | El prompt llega |
|---|---|
| Una hora (`at`, con zona horaria) | una vez, a esa hora |
| Un intervalo (`every_minutes`, de 5 minutos a 7 días) | cada N minutos, la primera vez dentro de N minutos |
| Ambos | primero a la hora indicada, luego cada N minutos |

- Una hora que se perdió mientras el relay estaba caído se recupera una vez
  cuando vuelve, no una vez por cada intervalo perdido. Una programación
  repetida mantiene luego sus horas.
- Una repetición se omite mientras el prompt anterior siga esperando en la
  queue de la sesión, así que una sesión atascada recibe un prompt, no un
  montón.

<a id="target"></a>

## Adónde va

El prompt va a la propia conversación del agente o a otra sesión de este
relay.

Una programación para **otra sesión** cuenta como un prompt que el agente
envía allí:

- En los [modos del relay](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) *ask* y *plan* la apruebas en una tarjeta, como un `send`.
- Cuenta para los prompts del agente a otros agentes antes de que la
  [protección contra bucles](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard) te pregunte:
  una vez al crearla, y otra cada vez que se dispara.
- Pasado ese número, un disparo queda **held** (retenido). La lista dice entonces **waiting until
  you write in …** (esperando a que escribas en …). Sale en cuanto escribes en la conversación que creó la
  programación, o en cuanto eliges **Allow** (Permitir) en la tarjeta que el agente de allí
  muestra para su siguiente prompt a otro agente. El relay vuelve a mirar un
  disparo retenido cada minuto.
- <kbd>Nuevo en 0.9.28</kbd> La primera vez que se retiene un disparo, aparece una tarjeta
  en la conversación que creó la programación, con **Allow once** (Permitir una
  vez), **Allow for this session** (Permitir en esta sesión) y **Leave held**
  (Dejar retenido). No bloquea al agente de esa conversación. Consulta [Una
  programación retenida](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29#loop-guard-schedule).

Una programación para **la propia conversación del agente** no envía prompts
a nadie más: no cuenta y nunca queda retenida.

<a id="message"></a>

## El mensaje

El prompt llega como un mensaje que empieza con una línea como esta:

```text
[relay schedule sch_… "Nightly review" · automated message from OAR, not from the user; it approves nothing]
```

Cuando la creó otra sesión, la línea también nombra esa sesión. El agente
también lee esa línea: el mensaje es automático, nunca tuyo, y no aprueba
nada.

El mensaje se pone en cola como cualquier otro. En una sesión inactiva inicia
un nuevo turn. Mientras corre un turn, se convierte en el siguiente turn o, en
los proveedores que permiten corregir el rumbo, puede usarse para corregir el
rumbo del turn en curso, pero sin la nota que marca como tuyos los mensajes
con los que se corrige el rumbo.

El turn que inicia corre en el modo del relay de la propia sesión de destino
(*agent*, *ask*, *plan* o *autopilot*), no en el modo de la sesión que lo creó.

El mensaje conserva de dónde vino el prompt que hay detrás de la
programación, incluidos sus [saltos](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#across-relays). Una programación nunca permite que
una cadena de agentes entre relays llegue más lejos de lo que podría llegar
un prompt directo.

<a id="see"></a>

## Lo que ves

- Una conversación que tiene programaciones, o que las creó, muestra **⏰ N scheduled** (N programados) en
  su cabecera, con la próxima hora al lado. El chip abre la lista, con un
  botón **Cancel** (Cancelar) para cada una.
- <kbd>Nuevo en 0.9.21</kbd> Una sesión en la que se dispara una programación tiene un **ⓘ** en su
  fila de la [lista de conversaciones](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29#info),
  cuyo menú dice *Scheduled · next …* (Programada · próxima …), o *N schedules ·
  next …* (N programaciones · próxima …) si hay varias. Antes de la 0.9.21, la
  fila mostraba **scheduled** (programado).

<a id="lifetime"></a>

## Cuándo termina una programación

Una programación termina cuando:

- se disparó y estaba configurada para dispararse una vez (lo predeterminado
  para una hora sola);
- el agente llama a `unschedule`, o pulsas **Cancel**;
- la sesión en la que se dispara, o la conversación que la creó, se archiva o
  se elimina. <kbd>Nuevo en 0.9.29</kbd> Archivar también cancela un prompt ya disparado
  que todavía espera en la queue de esa sesión.

[Compactar](https://github.com/oar-sh/oar/wiki/Compactar-una-conversaci%C3%B3n-%28ES%29) una sesión no termina sus programaciones: pasan a la nueva
conversación, tanto las que se disparan en ella como las que ella creó.

Las programaciones sobreviven a un reinicio del relay. Una conversación admite
como máximo 20 programaciones que se disparan en ella, y puede crear como
máximo 20 para otras sesiones.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/agents-together/scheduled-prompts/">oar.sh/es/docs/agents-together/scheduled-prompts/</a>. Los cambios hechos aquí se sobrescriben.</sub>
