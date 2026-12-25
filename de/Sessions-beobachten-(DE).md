<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Watching-sessions) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-vigiladas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%9B%A3%E8%A6%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%9B%91%E8%A7%86%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%9B%A3%E7%9C%8B-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Agent kann andere Sessions beobachten, statt immer wieder nach ihnen zu
sehen. Er abonniert sie, macht mit seiner eigenen Arbeit weiter oder wartet,
und OAR weckt ihn, wenn in den beobachteten Sessions etwas passiert: Eine
Rückfrage wartet auf eine Antwort, ein Turn schlägt fehl, eine Session
antwortet, ein Hintergrund-Task endet. Das Wecken ist eine kurze Nachricht, die
OAR in die Konversation des beobachtenden Agents schreibt.

Typische Bitten:

- **Einen Stapel betreuen.** „Beobachte die drei Review-Sessions. Weck mich,
  wenn eine eine Rückfrage stellt oder fehlschlägt, und fass die Antworten
  zusammen, wenn alle fertig sind.“
- **Auf eine lange Arbeit warten.** „Starte den vollen Testlauf in einer
  Session und beobachte sie. Sag mir, wenn ihr Hintergrund-Task fertig ist, und
  sag es, wenn er fehlschlägt.“
- **Einen anderen Rechner im Auge behalten.** „Beobachte die nächtliche
  Deploy-Session auf `build-box` und sag mir Bescheid bei Fehlern.“

Die Sessions können auf diesem Relay liegen (mit eingeschalteten
[Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29)) oder auf einem
[gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29). Jeder Provider kann beobachten außer Claude Cloud und OpenAI Image, deren
Sessions nicht abonnieren können (siehe [Nach Provider](#by-provider)). Das
Tool selbst, `subscribe` von `relay_tool`, ist unter
[Sessions beobachten](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#subscribe) in
der Referenz beschrieben; diese Seite erklärt, was du siehst und was du steuerst.

<a id="events"></a>

## Was einen beobachtenden Agent weckt

Ein Abonnement nennt die zu beobachtenden Sessions oder *alle* Sessions eines
Relays, später angelegte eingeschlossen. Es kann darum bitten, benachrichtigt
zu werden bei:

| Ereignis | In deinen Worten |
|---|---|
| Question (Rückfrage) | Eine beobachtete Session wartet auf eine Antwort oder eine Freigabe. Die Nachricht enthält die Frage und ihre Optionen. <kbd>Neu in 0.9.16</kbd> Bei einer [Frage, die nicht blockiert](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29), erfährt das Abonnement später auch deine Antwort. |
| Error (Fehler) | Ein Turn ist fehlgeschlagen, ein [Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) wurde erreicht, oder der Agent-Prozess der Session ist abgestürzt. |
| Reply (Antwort) | Eine Session hat einen Turn beendet. Die Nachricht enthält den Anfang der Antwort. |
| Task started, finished, failed (Task gestartet, beendet, fehlgeschlagen) | Ein [Hintergrund-Agent oder Shell-Task](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) einer beobachteten Session ist gestartet (nur wenn das Abonnement danach fragt), abgeschlossen oder fehlgeschlagen. Ein Shell-Befehl, der mit einem anderen Code als null endet, gilt als fehlgeschlagen. |
| Stalled (Stillstand) | Eine Session ist still, obwohl sie noch arbeitet. |
| All idle (Alle untätig) | In den beobachteten Sessions läuft nichts mehr. |
| <kbd>Neu in 0.9.20</kbd> Plan card settled (Plan-Karte erledigt) | Du hast eine [Plan-Karte](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) einer beobachteten Session mit einem ihrer Buttons erledigt, **Stop here** (Hier aufhören) eingeschlossen. Die Nachricht nennt die Karte, den Button und die Nachricht, die sie eingereiht hat. |
| <kbd>Neu in 0.9.48</kbd> Session im Leerlauf gestoppt | Das Relay hat [den Worker einer Session im Leerlauf gestoppt](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#idle-stop). Nur wenn die Subscription danach fragt. |
| <kbd>Neu in 0.9.48</kbd> Bot-Nachricht | Ein verknüpfter [Telegram-Chat](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) hat einen Text geschickt oder den Button einer Karte gedrückt. Nur wenn die Subscription danach fragt; sie braucht keine Sessions, und nur für dieses Relay. Die Nachricht erreicht ihre Session trotzdem. |
| <kbd>Neu in 0.9.39</kbd> Tab freigegeben, Tab nicht mehr freigegeben | Du hast in einem [verknüpften Browser](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#events) einen Tab freigegeben, oder die Freigabe eines Tabs endete: geschlossen, pausiert, abgelaufen oder getrennt. Nur wenn die Subscription danach fragt; sie braucht keine Sessions. Auf einem gekoppelten Relay nur, solange dieses Relay diesem erlaubt, seine verknüpften Browser zu nutzen. |

<kbd>Neu in 0.9.13</kbd> Ein Abonnement, das keine Ereignisse nennt, wird nicht von einem
Shell-Befehl oder Monitor geweckt, der gut ausgegangen ist: Eine geschäftige
Session beendet etwa jede Minute einen, und jeder würde den beobachtenden Agent
einen Turn auf seinem ganzen Kontext kosten. Abgeschlossene Subagents und
fehlgeschlagene Tasks wecken ihn weiterhin. Ein Agent, der jedem Befehl folgen
muss, bittet um jedes Task-Ende. Früher angelegte Abonnements ohne genannte
Ereignisse wechseln von selbst zu diesem Standard; solche, die ihre Ereignisse
genannt haben, behalten sie.

Eine erledigte Plan-Karte gehört ebenfalls zum Standard. Abonnements, die mit
dem früheren Standard angelegt wurden, bekommen sie auch. Ihre Zeile lautet
zum Beispiel:

```text
[relay event] session "Checkout redesign" (5d1e…): board_settled "Plan ready for review" → "Approve plan" (action approve_only, board_id brd_…, queued message 8c2f…)
```

Nach **Stop here** endet die Zeile mit `nothing queued)`, statt eine Nachricht
zu nennen.

Die genauen Ereignisnamen und die Optionen eines Abonnements (ein regulärer
Ausdruck, auf den Antworten und Task-Ergebnisse passen müssen, Enden nach dem
ersten Auslösen, die Ruhezeit, bevor *stalled* gemeldet wird) stehen in der
[Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#events).

Die eigene Konversation des beobachtenden Agents wird nie beobachtet, seine
eigenen Turns können ihn also nicht wecken.

> [!NOTE]
> **Ein Abonnement benachrichtigt nur**
>
> Es genehmigt nichts und beantwortet nichts. Die Rückfrage einer beobachteten
> Session bleibt offen, bis du oder der Agent, der sie beantworten darf, das tut,
> genau wie zuvor. Eine Freigabekarte in einer beobachteten Session kannst nur du
> beantworten; das Ereignis sagt das.

<a id="approval"></a>

## Die Freigabekarte

Wenn ein Agent in einer Konversation zum ersten Mal Sessions eines Relays
abonniert, muss er dich fragen. In dieser Konversation erscheint eine [Freigabekarte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals):

```text
This agent wants to watch “Review: server/” (3f9c…), “Review: web/” (a12b…) and be woken by their events.

Events: question_asked, error, turn_end, subagent_finished, task_failed, stalled, all_idle, board_settled
```

| Deine Wahl | Was passiert |
|---|---|
| **Allow** (Erlauben) | Das Abonnement wird angelegt. Spätere Abonnements der Konversation auf Sessions desselben Relays brauchen keine neue Karte. |
| **Deny** (Ablehnen) | Das Abonnement wird abgelehnt. Der Agent erfährt es und macht ohne weiter. |

Sonderfälle:

- **Alle Sessions.** Ein Abonnement auf `all` wird immer ausgeschrieben („ALL
  sessions of this relay, including ones created later“; <kbd>Neu in 0.9.16</kbd> mit
  „except N it leaves out“, wenn es [Sessions auslässt](#fewer-wakeups)). War die erste Karte
  nicht für `all`, fragt ein späteres Abonnement auf `all` erneut. War sie es,
  deckt Allow jedes spätere Abonnement ab, `all` eingeschlossen.
- **Ein gekoppeltes Relay.** Die Karte nennt das Relay. Jedes Relay wird
  einzeln gefragt, und auf dem anderen Relay wird nichts gefragt.
- **Übernehmen.** Ein Agent, der einen anderen beobachtenden Agent ersetzt,
  kann jedes Abonnement des alten übernehmen. Das fragt immer, egal wie viele
  Karten du vorher erlaubt hast. Die Karte sagt, wie viele Abonnements wandern
  und aus welcher Session; die alte Session bekommt deren Ereignisse nicht mehr,
  und die Abonnements behalten ihre Einstellungen. Dein Allow zählt auch als
  Freigabe für Abonnements auf den beteiligten Relays, `all` eingeschlossen,
  wenn eines davon alle Sessions beobachtet hat.

<kbd>Neu in 0.9.16</kbd> Die Karte nennt auch die Optionen eines Abonnements: *once*
(einmal), *heartbeat every N min* (Heartbeat alle N Min.), *digest every N min*
(Zusammenfassung alle N Min.) und *quiet HH:MM–HH:MM* (Ruhezeit HH:MM–HH:MM)
mit der Zeitzone.

Die Karte erscheint in jedem [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29): Sie hängt nicht von *ask*, *plan* oder
*agent* ab. Die Freigabe gehört zur Konversation und bleibt über einen Neustart
des Relays erhalten.

<a id="see"></a>

## Was du siehst

<a id="chip"></a>

### Der Chip und seine Liste

Solange eine Konversation Abonnements hat, zeigt ihr Header **watching N
sessions** (beobachtet N Sessions) und zählt dabei jede einzelne Session, die
sie beobachtet. Mit einem Abonnement auf alle Sessions lautet er **watching all sessions** (beobachtet alle Sessions), gefolgt von **(+N
listed)** (+N aufgeführt), wenn die Konversation zusätzlich Sessions mit Namen
nennt. <kbd>Neu in 0.9.16</kbd> Ein kleiner Hinweis daneben zeigt die Optionen eines
Abonnements, **digest N min** (Zusammenfassung N Min.) oder
**quiet HH:MM–HH:MM**, höchstens zwei. Klick auf den Chip, um die
Liste zu öffnen: eine Zeile pro Abonnement, mit den Sessions (oder dem Relay),
den Ereignissen und ob es *once* ist oder einen Heartbeat hat, <kbd>Neu in 0.9.16</kbd>
eine Zusammenfassung, Ruhezeiten oder ausgelassene Sessions: *N left out*
(N ausgelassen). **Unsubscribe** (Abbestellen) beendet dieses Abonnement
sofort, ohne den Agent zu fragen.

<a id="badge"></a>

### Die Badge „watched“

Eine Session, die eine andere Konversation mit Namen beobachtet, trägt eine
Badge **watched** (beobachtet) in ihrem Header. Fahr mit der Maus darüber, um zu sehen, wer beobachtet; ein
Agent auf einem gekoppelten Relay erscheint als seine Session und sein Relay.
<kbd>Neu in 0.9.21</kbd> In der [Session-Liste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#info)
hat ihre Zeile ein **ⓘ**, dessen Menü *Watched by …* (Beobachtet von …) sagt;
vor 0.9.21 trug die Zeile die Badge. Ein Abonnement auf *alle* Sessions fügt
in der Session-Liste nichts hinzu, nur die Badge im Header jeder Session. Ein Abonnement von dir auf einem
gekoppelten Relay fügt auf deiner Seite keine Badge hinzu.
<kbd>Neu in 0.9.16</kbd> Eine Session, die ein Abonnement auf alle auslässt, zeigt dafür
keine Badge.

<a id="rows"></a>

### Ereigniszeilen

Im Verlauf des beobachtenden Agents ist ein Ereignis eine kompakte Zeile mit
der Markierung **relay event** (Relay-Ereignis), nie eine deiner Nachrichten.
Sie ist zu einer Zeile zugeklappt, etwa:

```text
relay event   3 events · question, reply
```

Öffne sie, um die Zeilen zu lesen, zum Beispiel:

```text
[relay event] session "Review: server/" (3f9c…): turn_end (done) "Found 4 places without input checks: …"
```

Eine Zeile mit einer Rückfrage oder einem Fehler bleibt offen. Eine Zeile, die
Ereignisse sammelt, die das Stundenlimit zurückgehalten hat, beginnt mit
**Digest** (Zusammenfassung); <kbd>Neu in 0.9.16</kbd> ebenso eine, die die
Zusammenfassung eines Abonnements gesammelt hat, und eine, die während der
Ruhezeiten zurückgehalten wurde, beginnt mit **After quiet hours** (Nach den
Ruhezeiten). Eine Zeile mit der Markierung **replayed** (erneut zugestellt)
enthält Ereignisse, die ein gekoppeltes Relay aufbewahrt hat, während die
Verbindung unterbrochen war.

Hinter der Zeile steckt eine Nachricht, die mit einer Zeile beginnt, die sagt,
dass sie automatisch ist, nicht von dir, und dass sie nichts genehmigt. Der
Agent liest diese Zeile auch.

<a id="delivery"></a>

### Wenn der beobachtende Agent beschäftigt ist

- **Untätig.** Die Nachricht startet einen neuen Turn.
- **Mitten in einem Turn.** Bei Claude, bei DeepSeek und bei GitHub Copilot
  und OpenAI wird die Nachricht in den laufenden Turn nachgesteuert. Bei den
  anderen Providern wartet sie und wird zum nächsten Turn. Ereignisse, die
  ankommen, während eine Nachricht noch wartet, werden ihr hinzugefügt, ein
  beschäftigter beobachtender Agent bekommt also eine Folgenachricht, nicht
  eine pro Ereignis.

<a id="pacing"></a>

## Taktung

Jedes Wecken kostet den beobachtenden Agent einen Turn, deshalb begrenzt OAR es.

- **Bündeln.** Ereignisse innerhalb von 30 Sekunden kommen als eine Nachricht an.
- **Stundenlimit.** Nach 20 Weckvorgängen in der letzten Stunde wird der Rest
  zurückgehalten und alle 10 Minuten als Zusammenfassung gesendet. Das Wecken
  in 30-Sekunden-Bündeln setzt wieder ein, sobald weniger als 20 Weckvorgänge
  in die letzte Stunde fallen.
- **Nie zurückgehalten.** Eine Rückfrage, <kbd>Neu in 0.9.16</kbd> deine Antwort auf einen Ask und ein Fehler kommen immer sofort, auch über das
  Limit hinaus. Sie zählen trotzdem dazu.
- **Stalled.** Eine Session gilt als stillstehend, wenn sie 15 Minuten lang
  (oder so lange, wie das Abonnement gewählt hat) still war, während ein Turn
  oder Hintergrund-Task noch läuft. Das wird einmal pro stiller Phase gemeldet.
  Eine Session, die auf eine Antwort wartet, steht nicht still: Ihre Rückfrage
  wurde schon gemeldet.
- **Heartbeat.** Hat der Agent einen verlangt, bekommt er in diesem Abstand
  eine Nachricht, solange ein beobachteter Turn oder Task läuft, und keine,
  solange alles untätig ist. Er sagt dem beobachtenden Agent, dass sein
  Beobachten funktioniert. Ein Heartbeat wird nicht für die Zusammenfassung
  zurückgehalten und zählt nicht zum Limit.

Dieselben Zahlen stehen unter
[Wie Ereignisse ankommen](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#delivery) in
der Referenz.

<a id="fewer-wakeups"></a>

### Weniger Weckvorgänge <kbd>Neu in 0.9.16</kbd>

Ein Agent kann pro Abonnement um weniger Weckvorgänge bitten. Eine Rückfrage
und ein Fehler kommen weiterhin sofort; alles andere wartet.

| Option | Was sie bewirkt |
|---|---|
| **Zusammenfassung** (`digest_minutes`, 1 bis 1440) | Die Ereignisse des Abonnements kommen alle N Minuten als eine Nachricht, die nächste frühestens N Minuten nach der letzten. |
| **Ruhezeiten** (`quiet_hours`, zum Beispiel `{"from":"23:00","to":"06:00","tz":"Europe/Berlin"}`) | Ein tägliches Zeitfenster in einer Zeitzone, das über Mitternacht reichen darf und den Zeitumstellungen folgt. Was darin passiert, kommt als eine Nachricht, wenn das Fenster endet, markiert als während der Ruhezeiten zurückgehalten. Darin wird kein Heartbeat gesendet. |
| **Sessions auslassen** (`exclude`, bis zu 50 Session-IDs) | Ein Abonnement auf alle Sessions ignoriert diese, auch für „nichts läuft mehr“ und den Heartbeat. |

In der Nacht, in der die Uhren zurückgestellt werden und die Endzeit zweimal
kommt, endet das Fenster beim ersten Mal und wird in der wiederholten Stunde
nicht erneut betreten; in der Nacht, in der sie vorgestellt werden und die
Endzeit überspringen, endet es im Moment des Sprungs. Eine Einschränkung: Eine
Startzeit innerhalb der wiederholten Stunde startet das Fenster beim ersten
Durchlauf, und beim zweiten Durchlauf zählen die Minuten vor der Startzeit als
außerhalb.

**Kein Echo.** Schickt der beobachtende Agent selbst einer Session einen Prompt
und wartet auf die fertige Antwort (über `send`, `create_session` oder ein
späteres `wait`), weckt ihn die Antwort dieses Turns nicht ein zweites Mal.
Ihre Fehler und Rückfragen tun es weiterhin.
<kbd>Neu in 0.9.28</kbd> Ein Prompt, auf den er nicht gewartet hat, bringt seine Antwort
als [verspätete Antwort](#late-replies) statt als `turn_end`. Vor 0.9.28 weckte
ein solcher Prompt den beobachtenden Agent mit dem `turn_end` des Turns.

Zurückgehaltene Ereignisse überstehen einen Neustart des Relays, und das
Stundenlimit gilt zusätzlich weiter. Der Agent sieht mit [`list_subscriptions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#list-subscriptions), wie viele Ereignisse jedes Abonnement
zurückhält und wann sie fällig sind. Die Details stehen unter
[Weniger Weckvorgänge](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#subscribe-options) in der Referenz.

<a id="lifetime"></a>

## Wie lange ein Abonnement hält

Ein Abonnement endet, wenn:

- der Agent oder du es abbestellt;
- die Konversation des beobachtenden Agents archiviert oder gelöscht wird;
- eine beobachtete Session archiviert oder gelöscht wird. Ein Abonnement, das
  mehrere Sessions auflistet, behält die anderen und endet mit der letzten;
- es ein Abonnement mit *once* war und ausgelöst hat (mit einem regulären
  Ausdruck: beim ersten Treffer);
- bei einem gekoppelten Relay die Kopplung entfernt wird: Die Abonnements auf
  jenem Relay enden sofort.

Abonnements und noch nicht zugestellte Ereignisse überstehen einen Neustart
des Relays.

Eine Konversation kann 20 Abonnements gleichzeitig haben.

<a id="paired"></a>

## Sessions auf einem gekoppelten Relay

Eine Session auf einem gekoppelten Relay zu beobachten braucht dasselbe wie
jeder Aufruf von `relay_tool` dort:

- Das Relay ist in der Konversation [freigeschaltet](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#locked);
- seine Stufe unter **Agents may** (Agents dürfen) für dieses Relay ist
  mindestens Lesen
  ([was ein gekoppeltes Relay erlaubt](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#agents-may));
- das andere Relay nimmt Agents anderer Relays an: **Accept prompts from other
  relays' agents** (Prompts von Agents anderer Relays annehmen).

Die Karte wird hier gefragt, wie oben beschrieben. Die Kopplung muss nur in
einer Richtung bestehen. Dein Relay holt die Ereignisse alle paar Sekunden vom
anderen ab, und ihre Zeilen beginnen mit dem Namen des anderen Relays:

```text
[relay event] build-box · session "Nightly deploy" (77aa…): turn_end (done) "Deployed. The health check is green."
```

Antwortet das andere Relay eine Minute lang nicht, gilt die Verbindung als
verloren. Das andere Relay bewahrt auf, was passiert: bis zu 500 Ereignisse
pro Abonnement, für bis zu 7 Tage. Wenn es wieder antwortet, bringt eine Zeile
mit der Markierung **replayed** sie herein, Rückfragen und Fehler zuerst,
zwischen einer Zeile `link_lost` und einer Zeile `link_restored`. Ist mehr
passiert, als es aufbewahren konnte, sagt die letzte Zeile, wie viele verworfen
wurden. Ein Abonnement, das 7 Tage lang niemand abgeholt hat, endet dort.
<kbd>Neu in 0.9.16</kbd> Erneut zugestellte Ereignisse halten sich wie alle anderen an die
Zusammenfassung und die Ruhezeiten des Abonnements; die letzte Zeile sagt dann,
wie viele davon später kommen.

<kbd>Neu in 0.9.16</kbd> Die Zusammenfassung und die Ruhezeiten eines Abonnements auf ein
gekoppeltes Relay gelten hier, wo der beobachtende Agent ist; dem anderen Relay
wird mitgeteilt, welche Sessions ausgelassen werden. Ein gekoppeltes Relay mit
einem älteren OAR kennt `exclude` nicht: Dein Relay verwirft die Ereignisse
dieser Sessions trotzdem, aber jenes Relay zählt sie für „nichts läuft mehr“,
für Stillstände und in der Liste des Heartbeats mit.

Ein gekoppeltes Relay, auf dem ein älteres OAR läuft, antwortet, dass es ein
Update braucht.

<a id="late-replies"></a>

## Verspätete Antworten <kbd>Neu in 0.9.28</kbd>

Ein Agent wartet nicht immer auf die Session, der er einen Prompt schickt: Er
kann mit `wait_seconds: 0` senden, oder seine Wartezeit läuft ab, bevor die
Antwort da ist. Die Antwort geht nicht verloren. Das Relay, auf dem der Agent
läuft, sucht selbst nach ihr und liefert sie als Relay-Ereignis `late_reply` in
die Konversation des Agents, wie die Ereignisse einer beobachteten Session: als
neuer Turn, wenn der Agent untätig ist, in den laufenden Turn nachgesteuert, wo
der Provider das erlaubt, sonst als nächster Turn. Ein Abonnement ist nicht
nötig.

```text
[relay event] late_reply: late reply from session "<title>" (<id>) [on relay "<name>"] to your prompt <message id> of <HH:MM>Z: its reply follows; you were no longer waiting for it. Your reply to this message reaches nobody: to answer, use relay_tool send.
[relay event] > <the reply, line by line>
```

- **Die Antwort** ist die, die ein `wait` zurückgegeben hätte, bis zu 8.000
  Zeichen. Wurde der Turn dort gestoppt oder ist er fehlgeschlagen, sagt die
  erste Zeile das statt „its reply follows“.
- **Bestätigungen wecken niemanden.** Eine kurze Antwort, die nur bestätigt,
  etwa `[ack] …` oder „Received.“, kommt als eine Zeile mit der nächsten
  Relay-Ereignis-Nachricht des Agents und weckt niemanden.
- **Nur ein Hop.** Die verspätete Antwort ist kein Prompt: Was der Agent darauf
  antwortet, geht nirgendwohin, und der Turn, den sie startet, benachrichtigt
  keinen beobachtenden Agent. Um der anderen Session zu antworten, sendet der
  Agent erneut, und das zählt für den
  [Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard) wie jeder
  Prompt.
- **Wie schnell.** Von einer Session auf diesem Relay kommt sie, sobald jener
  Turn endet. Von einem gekoppelten Relay innerhalb von 15 Sekunden, solange
  der Prompt jung ist, danach seltener, bis zu 7 Tage lang. Auf dem anderen
  Relay darf jede Version laufen.
- **Kein Empfänger.** Wurde die Konversation des Agents
  archiviert oder gelöscht, erfährt eine Session auf diesem Relay, die
  geantwortet hat, einmal, dass ihre Antwort niemanden erreicht hat. Eine
  kompaktierte Konversation reicht ihre verspäteten Antworten an die neue
  weiter.

Die genauen Regeln und Zeiten stehen in der
[Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#late-replies).

<a id="by-provider"></a>

## Nach Provider

Welche Sessions sich beobachten lassen, hängt nicht vom Provider ab: Jede
Session des Relays kann es. Was sich unterscheidet, ist die Session, die beobachtet.

| Provider der beobachtenden Session | Kann abonnieren | Ereignis, während ein Turn läuft |
|---|---|---|
| Claude | ja | wird in den laufenden Turn nachgesteuert |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | ja | wird in den laufenden Turn nachgesteuert |
| GitHub Copilot, OpenAI | ja | wird in den laufenden Turn nachgesteuert |
| Cursor | ja | wird zum nächsten Turn |
| Grok | ja | wird zum nächsten Turn |
| Claude Cloud | nein: Es hat kein `relay_tool` | |
| OpenAI Image | nein: Es ruft die Images API auf und führt keinen Agent aus | |

Welche Provider `relay_tool` überhaupt bekommen, steht unter
[Agent-Tools](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29#by-provider).

> [!NOTE]
> **Sessions, die vor dem Update gestartet sind**
>
> Ein Session-Worker baut seine Tools, wenn er startet. Eine Konversation, deren
> Agent schon lief, als du auf 0.9.10 aktualisiert hast, hat kein `subscribe`,
> bis sie neu gestartet wird: [**Kill session**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#kill) (Session beenden) auf einer untätigen Session genügt.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/watching-sessions/">oar.sh/de/docs/agents-together/watching-sessions/</a>. Änderungen hier werden überschrieben.</sub>
