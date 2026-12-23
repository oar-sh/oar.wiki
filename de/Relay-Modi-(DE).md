<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Relay-modes) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Relay-Modus sagt dem Agent, wie er deine nächste Nachricht bearbeiten soll:
erst fragen, nur planen, als normaler Coding-Agent arbeiten oder ohne Anhalten
weitermachen. Du wählst den Modus in den [Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) des Eingabebereichs für jede Nachricht, sodass du
in einer Nachricht planen und den Agent in der nächsten umsetzen lassen kannst.

<a id="modes"></a>

## Die vier Modi

| Modus | Was der Agent tut |
|---|---|
| *ask* | Stellt Rückfragen, bevor er mit der Umsetzung beginnt, und rät nicht, wo eine Antwort das Ergebnis ändern würde. |
| *plan* | Entwirft einen Plan und setzt ihn nicht um, außer du bittest darum. Den Code lesen ist erlaubt. |
| *agent* | Arbeitet als interaktiver Coding-Agent und nutzt seine Tools. Braucht er eine Klärung, fragt er über eine Rückfrage-Karte. Das ist der Standard. |
| *autopilot* | Handelt direkt nach der Anfrage und macht weiter. Er fragt nur, wenn deine Eingabe wirklich blockiert. |

Eine Frage in jedem Modus erscheint als [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29).
Selbst in *autopilot* wird der Agent angewiesen, auf diese Weise zu fragen,
wenn er dich wirklich braucht.

In *plan* endet die Antwort mit einem Board **Plan ready for review** (Plan
bereit zur Prüfung) unter dem Plan, mit den Aktionen **Approve plan** (Plan
genehmigen), **Implement in autopilot**
(Im Autopilot umsetzen), **Stop here and prompt myself** (Hier aufhören, ich prompte selbst) und **Stop here** (Hier
aufhören). <kbd>Neu in 0.9.20</kbd> **Approve plan** führt einen Turn im Modus *agent* aus
und lässt die Konversation in *plan*. Die nächsten beiden setzen den Modus der Konversation, *autopilot* für
die erste und *agent* für die zweite, und senden eine Nachricht, die den Plan
umsetzt. **Stop here** sendet nichts und lässt den Modus auf *plan*. Siehe
[Das Plan-Board](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29).

<a id="choosing"></a>

## Einen Modus wählen

- <kbd>Neu in 0.9.21</kbd> Das **⚙** des Eingabebereichs öffnet seine Einstellungen,
  deren Feld **Mode** (Modus) **Agent**, **Ask**, **Plan** und **Autopilot**
  anbietet. Ein Tippen auf den Modus in der Beschriftung des Eingabebereichs
  öffnet sie bei diesem Feld. Der Modus gilt für die Nachricht, die du als
  Nächstes sendest.
- Die Beschriftung zeigt den Modus als letzten Teil von Modell ·
  Reasoning-Effort · Modus; **Autopilot** heißt dort **Auto**.
- Du kannst ihn zwischen zwei beliebigen Nachrichten ändern. Jede Nachricht
  trägt den Modus, der beim Senden ausgewählt war.
- Die Wahl wird pro Konversation gespeichert. Öffnest du eine Konversation
  wieder, zeigt das Feld den Modus, mit dem sie zuletzt genutzt wurde.
- Eine neue Konversation startet mit dem Modus, den du zuletzt in diesem
  Browser gewählt hast, oder mit **Agent**, wenn du nie einen gewählt hast.
- Das Feld ist in einer [geteilten, schreibgeschützten Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) und in einem [Claude-Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#limits)-Chat ausgeblendet. Ein [OpenAI-Image](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-not)-Chat zeigt weiterhin alle vier Modi, aber sie wirken dort nicht.

<a id="plan-only"></a>

## Plan-only-Sessions <kbd>Neu in 0.9.20</kbd>

Eine Session lässt sich in *plan* sperren, sodass Agents sie nicht daraus
herausholen können. Das nutzt du für eine Session, die nur planen soll,
während andere Agents ihr Prompts schicken oder ihre Einstellungen ändern.

- **Einschalten.** Schalte im [Dialog **🧠**](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog)
  der Session **Plan only: agents can't take this session out of plan mode**
  (Nur planen: Agents können diese Session nicht aus dem Plan-Modus holen) ein.
  Der Schalter ist bei jeder Session da, und du kannst ihn jederzeit
  ausschalten. Ein Agent kann die Sperre mit
  [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#plan-only) setzen,
  wenn du ihn darum bittest. *plan* allein zu wählen setzt sie nie.
- **Was du siehst.** Die Beschriftung des Eingabebereichs und sein Feld
  **Mode** zeigen **Plan 🔒**, das Feld mit gestricheltem Rahmen. Sein Tooltip lautet „Mode · plan-only: agents can't take this session
  out of plan mode“.
- **Was Agents nicht können.** Eine Nachricht oder Einstellungsänderung eines
  Agents, die einen anderen Modus nennt, wird abgelehnt, und nichts wird
  eingereiht oder geändert. Eine Nachricht, die keinen Modus nennt, läuft im
  eigenen Modus der Session. Die Sperre schützt vor Versehen: Ein Agent kann
  sie trotzdem aufheben, aber nur in derselben Einstellungsänderung, die den
  neuen Modus nennt.
- **Was du weiterhin kannst.** Den Modus selbst ändern, mit dem Feld **Mode** oder
  einem Button des [Plan-Boards](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29#plan-only). Das
  Board fragt vor einem Button, der *plan* verlässt.

Eine Kompaktierung behält die Sperre. Ein Turn, der von einem Nutzungslimit
oder einem Relay-Neustart abgeschnitten wurde, geht in *plan* weiter, außer
dem Turn von **Approve plan** selbst, der in *agent* zu Ende läuft.

<a id="agent-tools"></a>

## Was ein Modus für Agent-Tools ändert

- **`relay_tool`.** In *ask* und *plan* fragt dich jede Schreibaktion von
  [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#approvals) (`send`,
  `create_session`, `answer_question`, `stop`, `archive`) zuerst mit einer
  Rückfrage-Karte. In *agent* und *autopilot* nicht, außer eine andere Regel
  dieses Tools greift. <kbd>Neu in 0.9.20</kbd> Der Agent einer Plan-only-Session gilt
  hier als in *plan*, auch während des einen *agent*-Turns nach **Approve
  plan**.
- **Eine Rückfrage-Karte, die niemand beantwortet.** Nach dem Timeout der Karte
  bekommt der Agent gesagt: „[No user response before timeout — continue according to the current
  relay mode.]“ Was er dann tut, liegt beim Agent und den Anweisungen des
  Modus. Der Timeout selbst steht auf der Seite
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29#timeout).

<a id="by-provider"></a>

## Nach Provider

Jeder Modus ist eine Bitte an den Agent; manche Provider erzwingen auch einen
Teil davon. Die Tabelle zeigt, wie jeder Provider einen Modus umsetzt.

| Provider | *plan* | *ask* | *autopilot* | *agent* |
|---|---|---|---|---|
| GitHub Copilot und OpenAI | Nativer Plan-Modus plus eine Prompt-Anweisung. Alles, was nicht nur liest, wird abgelehnt. | Prompt-Anweisung. Jede Aktion, die nicht nur liest, fragt dich zuerst. | Nativer Autopilot-Modus plus eine Prompt-Anweisung. | Normaler Modus plus eine Prompt-Anweisung. |
| Claude | Der Plan-Berechtigungsmodus des Agent SDK. | Zum System-Prompt hinzugefügt. | Zum System-Prompt hinzugefügt. | Standardverhalten. |
| Claude Cloud | Keine Modi. | Keine Modi. | Keine Modi. | Der einzige Modus. |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude. | Wie Claude. | Wie Claude. | Wie Claude. |
| Cursor | Der native Plan-Modus des SDK. | Anweisung im Nachrichtentext. | Anweisung im Nachrichtentext. | Standard, nichts hinzugefügt. |
| Grok | Anweisung im Nachrichtentext. | Anweisung im Nachrichtentext. | Anweisung im Nachrichtentext. | Standard, nichts hinzugefügt. |
| OpenAI Image | Keine Wirkung. | Keine Wirkung. | Keine Wirkung. | Keine Wirkung. |

<a id="copilot-sdk"></a>

### GitHub Copilot und OpenAI

Diese Provider halten sich am strengsten daran. Neben der Anweisung übergibt OAR
den Modus an die Copilot-Runtime (*plan* als Plan-Modus, *autopilot* als
Autopilot-Modus, die anderen als normalen interaktiven Modus) und entscheidet
jede Berechtigungsanfrage selbst:

- Eine Anfrage, die nur liest, wird in jedem Modus genehmigt.
- In *agent* und *autopilot* wird alles andere genehmigt.
- In *plan* wird alles andere abgelehnt. Der Agent bekommt gesagt, dass die
  Konversation im Plan-Modus ist, dass Lesen erlaubt ist und dass er die
  Änderung stattdessen beschreiben oder dich bitten soll, in den Agent-Modus zu wechseln.
- In *ask* zeigt alles andere eine Rückfrage-Karte, „Copilot wants to run: ...
  Approve this action?“, mit **Approve** (Genehmigen) und **Deny** (Ablehnen). Du kannst
  einen Grund tippen, statt **Deny** zu drücken, und der Agent erhält ihn.
  Läuft die Karte unbeantwortet ab, bekommt der Agent gesagt, dass niemand
  verfügbar war.

Bei diesen Providern kommt ein [**Plan ready**](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29#recognized)-Board (Plan bereit) auch aus einer Antwort in *ask*,
wenn in diesem Turn nichts genehmigt wurde und die Antwort sich wie ein Plan liest.

Die Berechtigungsprüfung folgt dem Modus der Nachricht, die den laufenden Turn
eröffnet hat. Sendest du eine Nachricht in einem anderen Modus, während dieser
Turn läuft, bekommt der Agent den neuen Modus gesagt, aber Genehmigungen und
Ablehnungen bleiben beim ersten Modus, bis der Turn endet. Eine Nachricht über
die Grenze von *plan* hinweg wartet stattdessen, siehe [unten](#changing).

<a id="claude"></a>

### Claude

- *plan* nutzt den eigenen Plan-Berechtigungsmodus des Agent SDK, sodass der
  Provider ihn erzwingt. Wenn der Agent seinen Plan fertig hat, erscheint das
  Board und der Turn endet zu deiner Prüfung. Der Agent geht nicht in die
  Umsetzung über.
- *ask* und *autopilot* sind Sätze, die dem System-Prompt hinzugefügt werden.
  *agent* fügt nichts hinzu.
- Claude führt in allen Modi jedes Tool aus, ohne dich zu fragen. *ask* macht
  aus Tool-Nutzung keine Freigaben; es bringt den Agent dazu, Fragen zu stellen.
  <kbd>Neu in 0.9.22</kbd> Die einzige Ausnahme ist ein Aufruf, den Claude Code als „nur
  durch eine Person“ markiert, etwa ein `rm -rf` des Arbeitsordners: Er wartet
  auf einer Karte [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check).

Eine Modusänderung wirkt mit der nächsten Nachricht, die einen Turn startet.
Eine Nachricht, die du in einen noch laufenden Turn sendest, ändert den Modus
nicht, egal was das Feld **Mode** zeigt; der neue Modus gilt ab dem Turn danach. Eine
Nachricht über die Grenze von *plan* hinweg wird gar nicht in den laufenden
Turn gesendet, siehe [unten](#changing). Der
System-Prompt wird festgelegt, wenn der Session-Prozess startet. Ein Wechsel zu
oder von *ask* oder *autopilot* startet sofort einen frischen Prozess, wenn
dort nichts läuft. Solange Hintergrund-Tasks oder eingereihte Folgenachrichten
aktiv sind, läuft der Turn stattdessen mit dem früheren Prompt, sodass *ask*
und *autopilot* womöglich erst wirken, wenn diese fertig sind (*plan* wechselt
in jedem Fall sofort).

<a id="claude-cloud"></a>

### Claude Cloud

Ein Claude-Cloud-Chat hat keine Relay-Modi. Die Session läuft unter dem eigenen
Berechtigungsmodus der Cloud, und die Einstellungen des Eingabebereichs haben
kein Feld **Mode**.

<a id="deepseek"></a>

### DeepSeek

<kbd>Neu in 0.9.17</kbd> Ein DeepSeek-Chat führt Claude Code auf dem Relay-Host aus und
übernimmt den Modus daher genau wie ein [Claude](#claude)-Chat: *plan* ist der
Plan-Berechtigungsmodus von Claude Code und endet mit dem Board **Plan ready for review**,
*ask* und *autopilot* werden dem System-Prompt hinzugefügt, und eine
Modusänderung wirkt zu denselben Zeitpunkten.

<a id="cursor"></a>

### Cursor

- *plan* führt die Nachricht im nativen Plan-Modus des SDK aus. Jeder andere
  Modus läuft als normaler Agent-Modus.
- Das SDK hat keinen Platz für dauerhafte Anweisungen, daher setzt OAR für
  *ask* und *autopilot* eine Zeile, die mit `[Relay mode: ...]` beginnt, vor
  deine Nachricht. Das tut es nur, wenn sich der Modus ändert. Wechselst du von
  einem dieser Modi in einen anderen Modus, trägt die nächste Nachricht eine
  Zeile, die sagt, dass die Anweisungen des früheren Modus nicht mehr gelten.
- Ein Plan-Turn zeigt ein **Plan ready**-Board, wenn die letzte Antwort wie ein
  Plan aussieht.

<a id="grok"></a>

### Grok

Grok hat keinen Modus, den OAR setzen kann. Alle drei Modi außer *agent*
funktionieren über eine Zeile `[Relay mode: ...]` vor deiner Nachricht, die
hinzugefügt wird, wenn sich der Modus ändert. Das gilt auch für *plan*: Der
Agent wird gebeten, einen Plan zu erstellen, bevor er Code ändert, und Schritte
zu skizzieren statt umzusetzen. Nichts hindert ihn daran, trotzdem Dateien zu
bearbeiten, und OAR genehmigt in jedem Modus jede Berechtigungsanfrage, die Grok
stellt. Ein Plan-Turn zeigt ein **Plan ready**-Board, wenn die letzte Antwort
wie ein Plan aussieht.

<a id="openai-image"></a>

### OpenAI Image

Ein Bild-Chat schickt deinen Prompt an die OpenAI Images API, die keine Modi
kennt. Der Modus wirkt dort nicht.

<a id="changing"></a>

## Wenn sich der Modus ändert

Ein Modus gilt ab der nächsten Nachricht.

<kbd>Neu in 0.9.20</kbd> Eine Nachricht, deren Modus auf der anderen Seite von *plan*
liegt als der laufende Turn, wartet und läuft als eigener Turn, sobald der
laufende endet: *plan* auf der einen Seite, *agent*, *ask* und *autopilot* auf
der anderen. Nachgesteuert würde sie einem *plan*-Turn mittendrin
Schreibzugriff geben oder ihn einem schreibenden Turn nehmen. Der Senden-Button
lautet dann **Queue** (Einreihen), mit dem Tooltip „Queued behind the running
turn: plan mode and the writing modes do not steer into each other“.
Nachrichten auf derselben Seite steuern wie bisher nach, bei den Providern, die
[nachsteuern](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29).

Bei den Providern, die beim
Moduswechsel eine Anweisung hinzufügen (Copilot, Cursor, Grok), bleibt die
Anweisung in Kraft, bis du den Modus wieder änderst; weitere Nachrichten im
selben Modus tragen sie nicht erneut. Für einen Turn, der schon läuft, siehe die
Hinweise unter Claude (die auch für DeepSeek gelten) und unter GitHub Copilot
und OpenAI oben. Für die anderen Provider sagt diese Seite
nichts.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/relay-modes/">oar.sh/de/docs/sessions/relay-modes/</a>. Änderungen hier werden überschrieben.</sub>
