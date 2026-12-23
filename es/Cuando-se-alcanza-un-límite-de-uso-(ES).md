<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached) · [Deutsch](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%BF%E7%94%A8%E9%87%8F%E3%81%AE%E4%B8%8A%E9%99%90%E3%81%AB%E9%81%94%E3%81%97%E3%81%9F%E3%81%A8%E3%81%8D-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%BE%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%97%B6-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%94%E5%88%B0%E7%94%A8%E9%87%8F%E4%B8%8A%E9%99%90%E6%99%82-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Una suscripción de [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29) tiene límites de uso: una ventana de unas pocas horas y otra
semanal. Cuando un turn choca con uno, OAR no hace fallar el turn. Lo pausa, te
dice cuándo se reinicia el límite y vuelve a enviar el trabajo por sí solo tras
el reinicio. También puedes enviarlo antes o descartarlo.

<a id="turn"></a>

## Lo que pasa con el turn

Cuando Claude rechaza un turn por el límite:

1. La respuesta del agente se cierra con una nota. Lo que el turn había escrito
   antes del rechazo se queda encima.
2. El relay añade un mensaje propio a la conversación, retenido hasta el
   reinicio. Empieza por `Automatic message from OAR: the work was paused at
   the Claude usage limit.`, cita lo que se rechazó (hasta las últimas 5
   peticiones, en el orden en que las enviaste, cada una cortada a 4000 caracteres) y pide a Claude que continúe donde lo
   dejó, incluidos los [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28ES%29) y las [tareas en segundo plano](https://github.com/oar-sh/oar/wiki/Tareas-en-segundo-plano-%28ES%29).
3. Aparece un banner encima del área de redacción con **Resume now** (Reanudar
   ahora) y **Cancel** (Cancelar).

La nota dice qué límite fue y cuándo continúa el turn. Las ventanas se llaman
*5-hour limit* (límite de 5 horas), *weekly limit* (límite semanal), *weekly
Opus limit* (límite semanal de Opus), *weekly Sonnet limit* (límite semanal de
Sonnet) y *extra usage limit* (límite de uso adicional):

```text
⏸ Paused: the Claude 5-hour limit is reached. The turn carries on by itself at 22:01 UTC.
```

El banner encima del área de redacción dice lo mismo:

```text
⏸ Paused at the Claude 5-hour limit — carries on at 22:01
```

En el banner, las horas están en la zona horaria de tu navegador. La nota la
escribe el relay, así que sus horas están en la zona horaria del host del relay
y terminan con la abreviatura de la zona. Una hora de otro día lleva el día, por
ejemplo `Thu 2 Oct, 09:00`.

<a id="resume"></a>

## Cuándo continúa

| El reinicio está | Lo que pasa |
|---|---|
| A 6 horas o menos | El mensaje retenido se envía 1 minuto después del reinicio. No tienes que hacer nada. |
| A más de 6 horas, por ejemplo un límite semanal | El turn te espera. La nota dice cuándo se reinicia el límite y te pide que reanudes el turn una vez reiniciado. El banner dice `⏸ Paused at the Claude weekly limit — resets Thu 2 Oct, 09:00`. |
| Sin indicar, o ya pasado | Claude puede rechazar una vez más justo después de un reinicio. El relay vuelve a intentarlo tras 5 minutos, hasta 6 veces seguidas, y después te espera. La nota dice entonces `⏸ Paused: the Claude 5-hour limit is still reached. Resume the turn once it has reset.` y el banner no lleva hora. |

Una pausa sobrevive a un reinicio del relay. Si el relay está caído a la hora
del reinicio del límite, el mensaje retenido se envía en cuanto vuelve.

<a id="no-pause"></a>

### Cuando un límite no pausa el turn

Un reinicio a más de 8 días no se toma por una ventana de uso. El turn no se
pausa y falla como un turn fallido normal. Lo mismo vale para un error simple de
la API, como las solicitudes por minuto de una clave de API, y para una ventana
que cubre el uso adicional de la cuenta: esa no termina ningún turn.

<a id="buttons"></a>

### Resume now y Cancel

| Botón | Lo que hace |
|---|---|
| **Resume now** | Envía el mensaje retenido al instante, diga lo que diga el reinicio. Si el límite sigue alcanzado, el turn vuelve a pausarse. Un aviso dice `Paused turn resumed.` |
| **Cancel** | Descarta el mensaje retenido. No se envía nada en el reinicio. La nota de la conversación se queda; el mensaje propio del relay se quita. Un aviso dice `Paused turn cancelled.` |
| **Switch this chat to API key** (Pasar este chat a la clave de API) | <kbd>Nuevo en 0.9.18</kbd> Solo mientras [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) está activado con una clave guardada y el chat puede pasar a ella. Pasa el chat a la clave de Claude API, y el turn pausado continúa allí al instante. Un aviso dice `This chat now runs on the Claude API key; the paused turn carries on there.` Cuando se ha alcanzado el límite de Claude API de este mes, el banner dice en su lugar `No switch to the API key: this month's Claude API cap is reached.` Consulta [Cambiar un chat](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#switch-billing). |

El banner pertenece a la conversación que se pausó. En una pausa que se reanuda
sola, el banner desaparece cuando llega la hora. Una pausa que te espera se
queda hasta que usas un botón; tras el reinicio, su banner dice
`⏸ Paused at the Claude weekly limit — the limit has reset`. Si ya no había
ningún turn pausado, el aviso dice `No turn was paused.`

<a id="meanwhile"></a>

### Mensajes que envías mientras tanto

Una conversación retiene un solo mensaje de este tipo. Un mensaje que envías
durante la pausa se entrega al instante, como cualquier otro. Si Claude también
lo rechaza, el mensaje retenido vuelve al final de la conversación, cita también
esa petición, y la espera empieza de nuevo con la nueva hora de reinicio.

<a id="warning"></a>

## El aviso antes del límite

A partir del 90 % de una ventana, las conversaciones de Claude muestran un
banner encima del área de redacción. Se basa en los informes que Claude envía al
principio de cada turn, así que solo aparece con una suscripción. <kbd>Nuevo en 0.9.21</kbd>
El banner es una sola línea corta:

```text
⚠ Claude 96 % 5-hour · resets 22:01
```

Un toque en ella, o el puntero encima, muestra la frase completa:

```text
Claude usage at 96 % of the 5-hour limit — resets 22:01
```

Trata de la cuenta, así que aparece en todas las conversaciones de Claude, no
solo en la que consumió el plan. Una conversación con un turn pausado muestra en
su lugar el banner de pausa. **✕**, con el tooltip **Hide** (Ocultar), lo quita
hasta el siguiente informe (otra ventana, otra hora de reinicio o que se alcance
el límite). Cuando se alcanza el límite y aún no hay ningún turn pausado, la
línea dice `⚠ Claude 5-hour limit reached · resets 22:01`, y completa:

```text
Claude 5-hour limit reached — resets 22:01. A turn sent before that is paused until then.
```

Ninguna de las dos líneas aparece mientras la cuenta usa su uso adicional, y
ambas desaparecen a la hora del reinicio.

<a id="agents"></a>

## Para agentes y otras sesiones

- **Vigilancia.** Una sesión que
  [vigila](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) una sesión pausada recibe un
  evento `error` del tipo `usage_limit`, con la nota como mensaje. Un turn
  pausado no ha terminado, así que no recibe un evento de fin de turn.
- **Sin trabajo en curso.** Mientras el mensaje retenido espera, la sesión no
  cuenta como si ejecutara un turn, ni como trabajo en cola en el estado del
  relay.
- **Comprobar primero.** La acción [`usage`](https://github.com/oar-sh/oar/wiki/relay_tool-%28ES%29#usage)
  de `relay_tool` lista las sesiones pausadas de un relay con su ventana, la
  hora de reinicio, la hora a la que se reanudan (`resumeAt`) y si lo hacen
  solas (`auto`), junto al último informe de la cuenta.

<a id="notifications"></a>

## Notificaciones y suspensión del host

El turn pausado se notifica como uno terminado: envía la [notificación
push](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29#events) de un turn terminado, con la nota como texto. El turn posterior, tras enviarse el mensaje retenido, recibe la suya.
Una [suspensión del host](https://github.com/oar-sh/oar/wiki/Suspender-el-host-%28ES%29#waiting) en cola espera a una pausa que se reanuda sola, pero no a una
que te espera a ti.

<a id="by-provider"></a>

## Por proveedor

| Proveedor | Al alcanzar un límite de uso |
|---|---|
| Claude | Se pausa como se describe aquí. Aparece el banner de aviso. <kbd>Nuevo en 0.9.18</kbd> El banner puede pasar el chat a la clave de Claude API. Nada cambia por sí solo. |
| [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) <kbd>Nuevo en 0.9.18</kbd> | Sin pausa: la clave no tiene límites de suscripción. Un turn que Anthropic rechaza falla con una nota y botones; consulta [Errores de Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29#errors). |
| [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28ES%29#usage-limit) <kbd>Nuevo en 0.9.7</kbd> | Se pausa de la misma manera, con el mismo banner y los mismos botones. El aviso antes del límite es una línea en la actividad de herramientas (`Claude usage limit warning (...)`, o `Claude usage limit reached, resets ...`), no un banner. |
| GitHub Copilot | Sin pausa. Un turn que llega a la cuota del plan falla con una nota que dice que al plan no le quedan créditos de IA en esta ventana de facturación, y remite a [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29#copilot) para el reinicio. |
| OpenAI, Cursor, Grok | Sin pausa. Un turn detenido por un límite falla como cualquier turn fallido, y vuelves a enviar el mensaje. |
| DeepSeek <kbd>Nuevo en 0.9.17</kbd> | Sin pausa y sin banner de aviso, aunque un chat de DeepSeek ejecuta Claude Code: los límites del plan de Claude no se le aplican. Un turn que DeepSeek rechaza, por un saldo agotado o por su límite de concurrencia, falla con una nota, y vuelves a enviar el mensaje. Consulta [Errores de DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28ES%29#errors). |

La pausa cubre solo las ventanas de la suscripción de Claude.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/sessions/usage-limit-pause/">oar.sh/es/docs/sessions/usage-limit-pause/</a>. Los cambios hechos aquí se sobrescriben.</sub>
