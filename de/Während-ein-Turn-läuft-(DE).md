<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/While-a-turn-runs) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Mientras-corre-un-turn-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A1%8C%E4%B8%AD-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%80%E8%BD%AE%E8%BF%90%E8%A1%8C%E6%9C%9F%E9%97%B4-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E5%9F%B7%E8%A1%8C%E6%9C%9F%E9%96%93-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Während der Agent an einem Turn arbeitet, zeigt seine Antwortblase, was er tut:
den Text, während er geschrieben wird, seine Überlegungen und eine Zeile pro
Tool-Aufruf. Du kannst mitlesen, eine Nachricht hinzufügen oder den Turn
stoppen. Diese Seite behandelt diese drei Dinge und was der Verlauf bietet,
wenn der Turn vorbei ist.

<a id="live"></a>

## Die Live-Antwort

Der laufende Turn hat eine Blase unten im Verlauf. Von oben nach unten enthält
sie:

- einen Header mit **Stop** (Stoppen) links und drei Folgen-Buttons rechts,
- **💭 Thoughts** (Gedanken), einen Abschnitt mit den Überlegungen des Agents,
  während sie ankommen, offen, außer du hast [es anders gewählt](#thoughts),
- den Antworttext, der wächst, während der Agent ihn schreibt,
- drei sich bewegende Punkte, solange der Turn arbeitet,
- die Tool-Aktivität: eine Zeile pro Tool-Aufruf, etwa `Tool (Bash): npm test`,
  mit einem Emoji für die Art des Tools (🛠️ für ein Tool ohne eigenes).
  <kbd>Neu in 0.9.22</kbd> Sie zeigt standardmäßig die neuesten [50 Zeilen](#tool-lines) jedes Agents,
- eine verschachtelte Blase für jeden [Subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29), den der Turn startet, mit eigenen Überlegungen,
  Aktivität und Text.

Eine lange Antwort behält ihren Header und damit **Stop** oben im Chat
angeheftet, während sie scrollt.

Der Verlauf folgt neuen Zeilen, solange du an seinem Ende bist, und sonst
nirgends. Hast du nach oben gescrollt, bleibst du, wo du liest, während der
Turn weitergeht, und ein runder Button **⌄** über dem Eingabebereich zeigt,
was unten angekommen ist, und bringt dich zurück ans Ende. Siehe
[Scrollen](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#scrolling).
<kbd>Neu in 0.9.12</kbd> Weit oben im Verlauf geöffnet, bei einem Pin oder einem
Suchergebnis, wartet die Antwort unten, bis du zu ihr hinunterscrollst; siehe
[Weit oben lesen](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#far-up).

Endet der Turn, wird die Blase zur Antwort. Die Überlegungen bleiben in einem
eingeklappten Abschnitt **💭 Thoughts (3)** darüber, mit der Zahl der
Überlegungsblöcke, und die Tool-Zeilen bleiben in einem eingeklappten
Abschnitt **🔧 Tool activity (5)** (Tool-Aktivität, 5) darunter.
<kbd>Neu in 0.9.22</kbd> Eine fertige Antwort zeigt die neuesten 200 Tool-Zeilen des
Haupt-Agents und die neuesten 50 jedes Subagents. Hat der Haupt-Agent mehr als
200 ausgeführt, sagt eine Zeile wie *… 120 earlier tool lines omitted* (… 120
frühere Tool-Zeilen ausgelassen), wie viele weggelassen wurden; die Zahl in
**🔧 Tool activity** zählt diese Zeile nicht mit. Vor 0.9.22 zeigte eine
fertige Antwort die ersten 48 Zeilen des ganzen Turns.

<a id="thoughts"></a>

### Überlegungen, während der Agent arbeitet <kbd>Neu in 0.9.22</kbd>

**Expand thoughts while an agent works** (Überlegungen ausklappen, während ein
Agent arbeitet) unter [**Settings →
Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance) (Einstellungen →
Darstellung) entscheidet, ob Überlegungen offen beginnen, während
ein Agent arbeitet: im Live-Turn, in den Live-Blasen der
[Subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29) und im Subagent-Viewer, dort auch
fertige Überlegungen. Die Einstellung ist standardmäßig an und wird in diesem
Browser gespeichert. Der [Dialog **🧠**](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog)
hat dieselbe Wahl als **💭 Thoughts**, mit **Expanded** (Ausgeklappt) und
**Collapsed** (Eingeklappt); änderst du das eine, ändert sich das andere.

Eine offene Live-Überlegung behält einen einzeiligen Header, 💭 und ihre ersten
Wörter, an dem du sie einklappen kannst. Eine Überlegung, die du von Hand ein-
oder ausklappst, bleibt so, während weiterer Text hereinkommt. Der Abschnitt
**💭 Thoughts** einer fertigen Antwort bleibt eingeklappt, wie bisher.

<a id="tool-lines"></a>

### Tool-Zeilen <kbd>Neu in 0.9.22</kbd>

Die Live-Blase zählt Tool-Zeilen pro Agent: Der Haupt-Agent und jeder Subagent
behalten ihre eigenen neuesten Zeilen, sodass ein viel beschäftigter Subagent
die Zeilen des Haupt-Agents nicht mehr verdrängt. **Tool lines shown while an
agent works** (Tool-Zeilen, die angezeigt werden, während ein Agent arbeitet)
unter [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance)
legt fest, wie viele: standardmäßig 50, 10 bis 500 in Schritten von 10 oder
*No limit* (Kein Limit). Die Einstellung wird in diesem Browser gespeichert.
Das Relay sendet höchstens 500 Zeilen pro Agent eines laufenden Turns, egal was
eingestellt ist. Eine Subagent-Blase, die so viele Zeilen enthält, wie die
Einstellung erlaubt, sagt das in ihrem Header, etwa **50+ steps** (50+ Schritte).
Vor 0.9.22 zeigte die Live-Blase 24 Zeilen für den ganzen Turn.

<a id="follow"></a>

### Einem Abschnitt folgen

Ein langer Strom von Überlegungen schiebt die Antwort und die Tool-Zeilen weg.
Die drei Buttons im Header der Blase halten einen Abschnitt im Blick, während
die Antwort wächst:

| Button | Tooltip | Hält im Blick |
|---|---|---|
| 💭 | Follow the thoughts | Die Liste der Überlegungen |
| 📃 | Follow the streamed answer | Den Antworttext |
| 🛠️ | Follow the tool list | Die Tool-Aktivität |

Die Unterkante des verfolgten Abschnitts bleibt knapp über dem Eingabebereich.
Drück den leuchtenden Button erneut, um das Folgen abzuschalten, oder drück
einen anderen, um zu ihm zu wechseln. Scrollst du den Verlauf von Hand, mit dem
Mausrad, per Touch, mit den Tasten oder der Scrollleiste, schaltet das Folgen
ebenfalls ab; Tippen im Eingabebereich nicht.

Die Wahl wird pro Konversation gemerkt, aber nur, bis du die Seite neu lädst.

<a id="poll"></a>

### Wie die Seite mitkommt <kbd>Neu in 0.9.22</kbd>

Während ein Turn läuft, fragt die Seite das Relay etwa einmal pro Sekunde nach
der Konversation. Sie nennt jetzt die fertigen Antworten, deren Tool-Zeilen und
Überlegungen sie schon hat, und das Relay lässt diese weg, sofern sie sich
seitdem nicht geändert haben. Bei einer viel beschäftigten Konversation ist eine
Abfrage dann etwa 6 KB groß statt über 200 KB. Das Öffnen einer Konversation,
das Zurückblättern und jedes andere Laden bekommen weiterhin alles. Einzustellen
gibt es nichts.

<a id="stream-view"></a>

## Stream-Ansicht <kbd>Neu in 0.9.22</kbd>

Standardmäßig gruppiert die Blase eines Turns, was der Agent getan hat: oben die
Überlegungen, dann die Antwort, darunter die Tool-Zeilen. **Stream view:
thoughts, tool calls and the reply in order** (Stream-Ansicht: Überlegungen,
Tool-Aufrufe und die Antwort der Reihe nach) unter [**Settings →
Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance) zeigt sie
stattdessen als eine Liste in der Reihenfolge, in der sie geschahen, mit der
Antwort zuletzt: live, während der Turn läuft, und in der fertigen Nachricht.
Die Einstellung ist standardmäßig aus und wird in diesem Browser gespeichert.
Der [Dialog **🧠**](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog) hat dieselbe Wahl als
**🧵 Stream view** (Stream-Ansicht), mit **On** (An) und **Off** (Aus).

- Jede Überlegung ist ein Abschnitt zum Aufklappen, der mit 💭 und ihrer ersten
  Zeile beginnt. In einem fertigen Turn sind diese Abschnitte zugeklappt.
- Die Liste enthält die Überlegungen und Tool-Zeilen des Haupt-Agents.
  Subagents behalten ihre eigenen Blasen und den
  [Subagent-Viewer](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#viewer).
- Bei Copilot, Cursor und Grok kommen Tool-Aufrufe und Überlegungen in der
  Reihenfolge herein, in der sie eintreffen, und die Antwort kommt danach.
- Ein fertiger Turn, der [Tool-Zeilen weggelassen hat](#live), zeigt die Zeile
  *… 120 earlier tool lines omitted* an der Stelle des Schnitts.
- Ab 0.9.22 nummeriert das Relay die Überlegungen und Tool-Zeilen eines Turns
  in einer einzigen Folge. Turns, die davor aufgezeichnet wurden, behalten die
  gruppierte Anordnung, auch mit eingeschalteter Stream-Ansicht.

<a id="sending"></a>

## Senden, während der Agent arbeitet

Du kannst tippen, während ein Turn läuft. Was auf dem Senden-Button steht,
sagt dir, was mit der Nachricht passiert:

| Button | Was passiert |
|---|---|
| **Steer** (Nachsteuern) | Die Nachricht geht in den laufenden Turn. Der Agent greift sie im selben Turn auf, bei seinem nächsten Schritt. Tooltip: *Steer message into the running turn* (Nachricht in den laufenden Turn einsteuern). |
| **Queue** (Einreihen) | Die Nachricht wartet hinter dem Turn und startet als nächster. Tooltip: *Queue message behind current turn* (Nachricht hinter dem laufenden Turn einreihen). |

Bei leerem Eingabebereich zeigt der Button **Send** (Senden) und ist
deaktiviert. Der Senden-Button wird nie zu **Stop**; dieser Button sitzt an der
Antwortblase.

Welche Provider nachsteuern, steht unter [Nach Provider](#by-provider). Eine eingereihte Nachricht wartet und läuft als nächste; die Queue steht unter [Senden, während ein Turn läuft](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#queue). Eine nachgesteuerte Nachricht
trägt einen versteckten Hinweis, der dem Modell sagt, sie zusätzlich zu der
Anfrage zu bearbeiten, an der es schon arbeitet; du siehst nur deinen eigenen
Text.

<a id="steered"></a>

### Wie eine nachgesteuerte Nachricht aussieht

Der Agent entscheidet, wie er eine nachgesteuerte Nachricht aufnimmt, und der
Verlauf zeigt, welcher von drei Fällen eingetreten ist:

- **Eingeflossen.** Der Agent hat sie innerhalb des laufenden Turns
  beantwortet. Deine Nachricht bleibt, wo du sie gesendet hast, und eine
  kompakte Markierung darunter lautet *Handled together with the previous
  reply — this message was steered into that turn.* Die Antwort steht in der
  Antwort des Turns.
- **Einzeln beantwortet.** Der Agent hat erst die laufende Antwort beendet und
  dann deine Nachricht beantwortet. Die Antwort wird um deine Nachricht herum
  geteilt, und die nachgesteuerte Nachricht und ihre Antwort werden zusammen
  mit dem Teil davor gezeichnet.
- **Abgeschnitten.** Du hast **Stop** gedrückt, oder der Turn ist
  fehlgeschlagen, bevor der Agent dazu kam. Die Markierung lautet *Stopped with
  the turn — not answered.* oder *Steered into the turn above, which failed —
  not answered.* und bietet [**Resend**](#resend) (Erneut senden).

Du kannst mehr als eine Nachricht in denselben Turn nachsteuern. Nach einem
Neuladen zeichnet der Verlauf sie genauso.

<a id="held"></a>

### Wenn der Button Queue zeigt

Manchmal kann ein Turn eine Nachricht gerade nicht aufnehmen. Der Button zeigt
dann **Queue**, und sein Tooltip sagt, warum:

| Tooltip | Der Turn |
|---|---|
| Will steer in after you answer the question | Wartet auf eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) oder eine [Plan-Freigabe](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) |
| Will steer in once the conversation finishes compacting | [Kompaktiert](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) seinen Kontext |
| Will steer in once the compaction recovery finishes | Erholt sich nach einer Kompaktierung |
| Will steer in once the running tool call finishes | Führt einen Tool-Aufruf aus (nur Copilot) |
| Will steer in once steering resumes | Nimmt aus einem anderen Grund keine Nachricht an, z. B. während er gestoppt wird |

Die Nachricht geht nicht verloren und überspringt die Karte nicht. Sie steht
als gewöhnliche eingereihte Nachricht mit **Cancel** (Abbrechen) im Verlauf
und geht von selbst in den Turn, sobald die Sperre endet. Eine Rückfrage-Karte
wird nie beantwortet oder verworfen, weil du eine Nachricht gesendet hast;
beantworte sie wie üblich.

Der Button folgt dem Agent innerhalb von etwa einer Sekunde.

<a id="unsteer"></a>

### Ein Nachsteuern zurücknehmen

Eine Nachricht, die als eingereihte Nachricht wartet, hat **Cancel**, bis der
Agent sie übernimmt; siehe [Eine eingereihte Nachricht abbrechen](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#cancel).

Bei Copilot behält die neueste Nachricht, die du in den Turn
nachgesteuert hast, ihr **Cancel**, bis die Runtime sie aufnimmt. Abbrechen
holt sie wieder heraus, sodass der Agent sie nie beantwortet. Ältere
nachgesteuerte Nachrichten verlieren **Cancel**, sobald sie übergeben sind. Bei
Claude und DeepSeek verliert eine Nachricht **Cancel**, sobald sie in den Turn
übergeben ist. <kbd>Neu in 0.9.29</kbd> Eine Nachricht abzubrechen schließt auch die
Rückfrage-Karten, die ein früherer Versuch dieser Nachricht gestellt hat.

<a id="stop"></a>

## Einen Turn stoppen

**Stop** sitzt an der Blase der laufenden Antwort. Das [Rechtsklick-Menü](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#menu) einer Konversation in
der Liste hat ebenfalls **Stop turn** (Turn stoppen), sodass du einen Turn
stoppen kannst, ohne die Konversation zu öffnen.

1. Drück **Stop**. Ein Fenster fragt *Stop this turn?*, mit dem Hinweis *The
   agent stops after its current step*, und erklärt: *Work already done stays;
   anything the agent was about to do is cut short.*
2. Drück **⏹ Stop turn** oder **Keep running** (Weiterlaufen lassen), um alles
   so zu lassen, wie es ist.
3. Der Button zeigt **Stopping…** (Wird gestoppt…), bis der Agent gestoppt hat.

Der Turn endet dann mit einer kurzen Systemnotiz als Antwort:

```text
System note: This turn was stopped from the relay UI before completion. Error code: relay.turn-aborted. Send a new message to continue when you are ready.
```

Der Text, den der Agent bis dahin gestreamt hatte, wird nicht behalten: Die
Notiz ist die ganze gespeicherte Antwort. Die Überlegungen und Tool-Zeilen des
Turns bleiben in ihren eingeklappten Abschnitten. Dateien, die der Agent vor
dem Stopp geändert hat, und Befehle, die er ausgeführt hat, bleiben, wie sie
sind. Die Konversation selbst geht weiter: Eine neue Nachricht startet einen
neuen Turn in derselben Session.

Was ein Stopp weiterlaufen lässt, hängt vom Provider ab:

- **Hintergrundarbeit.** Bei Claude, DeepSeek und Copilot
  beendet **Stop** nur die Antwort. Hintergrund-Tasks, die der Turn gestartet
  hat, etwa ein Befehl, der im Hintergrund läuft, oder ein Hintergrund-Agent,
  laufen weiter. Jeder hat sein eigenes **Stop** in der [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) des Eingabebereichs. Kann die Runtime bei Copilot die
  Antwort nicht selbst unterbrechen, bricht der Fallback auch ihre
  Hintergrund-Agents ab.
- **Nachgesteuerte Nachrichten.** Eine Nachricht, die du vor dem Stopp in den
  Turn nachgesteuert hast, läuft später nicht von selbst. Sie endet als
  *Stopped with the turn — not answered.* mit [**Resend**](#resend).

Bei einem Turn, der hängt, funktioniert **Stop** trotzdem. Bei Copilot wird
auf eine Runtime, die den Stopp nicht innerhalb von
10 Sekunden beantwortet, nicht länger gewartet: Der Turn endet als gestoppt.
<kbd>Neu in 0.9.32</kbd> Bei Claude, Claude API und DeepSeek bestätigt Claude Code einen
Stopp sofort, aber ein hängender Turn endet womöglich nie. Eine Minute nach
einem **Stop**, der den Turn nicht beendet hat, stoppt das Relay Claude Code
samt den Hintergrund-Tasks der Session, und die nächste Nachricht startet es
wieder in derselben Session. Vorher erschien die Antwort als gestoppt, während
jede spätere Nachricht dahinter in der Queue hängen blieb.

<a id="after"></a>

## Nach dem Turn

<a id="resend"></a>

### Erneut senden

**Resend** erscheint unter einer nachgesteuerten Nachricht, die der Agent nie
beantwortet hat, weil der Turn gestoppt wurde oder fehlschlug. Ein Druck sendet
den ursprünglichen Text und die Anhänge erneut als neue Nachricht, mit dem
Modell, dem Reasoning-Effort, der Kontextgröße und dem Modus, die jetzt im
Eingabebereich gewählt sind. Anhänge, die nicht mehr verfügbar sind, werden
weggelassen, und ein Hinweis sagt das. Wurde vor ein paar Minuten eine andere
Nachricht mit demselben Text gesendet, wird nichts gesendet, und der Button
bleibt. Danach zeigt der Button **Resent** (Erneut gesendet), auf jedem Gerät
und nach einem Neuladen. Jede Nachricht kann einmal erneut gesendet werden;
wird dieses Resend abgebrochen oder schlägt es fehl, ist der Button wieder
verfügbar.

Resend wird bei einem gewöhnlichen fehlgeschlagenen Turn nicht angeboten. Dort
sendest du die Nachricht selbst erneut. Siehe [Wenn ein Turn fehlschlägt](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#failed).

<a id="failed-buttons"></a>

### Buttons an einer fehlgeschlagenen Antwort

Wo es für einen Fehlschlag eine Lösung in der OAR-Oberfläche gibt, trägt die
fehlgeschlagene Antwort einen Button dafür:

| Button | Erscheint, wenn |
|---|---|
| **Claude settings** (Claude-Einstellungen) | Das Claude-Konto hat den Turn abgelehnt: Anmeldung fehlgeschlagen, ein Abrechnungsproblem, eine Organisation, die nicht erlaubt ist, ein gesperrtes Konto, eine nötige Verifizierung oder kein Zugriff. Siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29). |
| **Install Grok CLI** (Grok CLI installieren), **Grok settings** (Grok-Einstellungen) | Ein Grok-Turn konnte nicht starten, weil die CLI fehlt. |
| **Sign in to Grok** (Bei Grok anmelden), **Grok settings** | Ein Grok-Turn konnte nicht starten, weil keine Anmeldung besteht. Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29). |
| **Top up DeepSeek** (DeepSeek aufladen), **DeepSeek settings** (DeepSeek-Einstellungen) | <kbd>Neu in 0.9.17</kbd> DeepSeek hat einen Turn abgelehnt, weil das Guthaben des Kontos aufgebraucht ist (`relay.deepseek-balance`). **Top up DeepSeek** öffnet die Aufladeseite von DeepSeek in einem neuen Tab. |
| **DeepSeek settings** | <kbd>Neu in 0.9.17</kbd> DeepSeek hat den API-Key nicht akzeptiert (`relay.deepseek-api-key`). Er öffnet **Settings → Providers → DeepSeek** (Einstellungen → Provider → DeepSeek). Siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#errors). |
| **Retry** (Erneut versuchen) | Eine Notiz des Relays sagt, dass es aufgehört hat, den Session-Worker der Konversation zu starten. Er startet den Worker erneut. |

<a id="copy"></a>

### Kopieren

Jeder Codeblock in einer Antwort oder in den Überlegungen hat in seiner Ecke
einen Button **Copy** (Kopieren). Er kopiert den Text des Blocks und zeigt
kurz **✓ Copied** (Kopiert) oder **Copy failed** (Kopieren fehlgeschlagen),
wenn der Browser es verweigert. Um eine ganze Antwort zu kopieren, markiere
ihren Text.

<a id="away"></a>

### Wenn ein Turn endet, während du weg bist

Sind [Push-Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events) für ein Gerät an, unter **Settings → Notifications** (Einstellungen → Benachrichtigungen), sendet
ein fertiger Turn eine Benachrichtigung *Turn completed* (Turn abgeschlossen) und ein
fehlgeschlagener *Turn failed* (Turn fehlgeschlagen); ein Turn, den du gestoppt hast, zählt als
fehlgeschlagen. Sie werden nur gesendet, solange kein Gerät OAR im Vordergrund
hat, und zeigen allgemeinen Text, außer du erlaubst auf diesem Gerät
Nachrichtenvorschauen.

<a id="by-provider"></a>

## Nach Provider

| Provider | Nachricht während eines Turns | Überlegungen | Stop |
|---|---|---|---|
| GitHub Copilot und OpenAI | **Steer**; **Queue**, solange eine Rückfrage-Karte, eine Freigabe, eine Kompaktierung oder ein laufender Tool-Aufruf sie aufhält | Gestreamt, wenn das Modell lesbare Überlegungen sendet; gehostetes Copilot-Reasoning kann verschlüsselt sein, dann erscheint keine Überlegung | Beendet nur die Antwort; Hintergrund-Agents laufen weiter |
| Claude | **Steer**; **Queue**, solange eine Rückfrage-Karte, eine Plan-Freigabe oder eine Kompaktierung sie aufhält | Gestreamt. **Thinking** (Denken) und **Thinking text** (Thinking-Text) im Panel **🧠** können sie abschalten oder den Text ausblenden; siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#thinking-control) | Beendet nur die Antwort; Hintergrund-Tasks laufen weiter |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude | Gestreamt. DeepSeek denkt immer, und das Panel **🧠** hat dafür keinen Regler **Thinking**; siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#reasoning-effort) | Wie Claude |
| Claude Cloud | **Queue** | Kommen als ganze Blöcke, nicht Wort für Wort | Unterbricht den Cloud-Turn. Bestätigt die Cloud nicht innerhalb von 30 Sekunden, endet der Turn in OAR mit einer Notiz, dass der Agent dort womöglich noch arbeitet |
| Cursor | **Queue** | Gestreamt | Beendet den Turn, auch während eine Rückfrage-Karte wartet |
| Grok | **Queue** | Gestreamt | Bricht den Turn ab |

Das Nachsteuern ist bei Copilot und OpenAI gleich, weil OpenAI der
Copilot-Agent ist, der auf deinen eigenen Endpunkt zeigt. Auch der Antworttext
von Claude Cloud kommt blockweise. Die anderen Unterschiede in dem, was die
Live-Blase zeigt, etwa wie viel von einem Subagent aufgezeichnet wird, stehen
unter [Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#matrix).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/while-a-turn-runs/">oar.sh/de/docs/conversation/while-a-turn-runs/</a>. Änderungen hier werden überschrieben.</sub>
