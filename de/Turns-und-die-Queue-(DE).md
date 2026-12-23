<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Los-turns-y-la-queue-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%A8%E3%82%AD%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BD%AE%E6%AC%A1%E4%B8%8E%E9%98%9F%E5%88%97-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9B%9E%E5%90%88%E8%88%87%E4%BD%87%E5%88%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Turn ist eine Arbeitsrunde: Du schickst einen Prompt, der Agent arbeitet
daran und antwortet. Eine Konversation ist eine Folge von Turns, einer nach dem
anderen. Schickst du eine Nachricht, während noch ein Turn läuft, hält OAR sie
in einer Queue, bis der Turn vorbei ist. Macht ein Turn keinen Fortschritt
mehr, bemerkt OAR das, stellt ihn zurück in die Queue oder beendet ihn mit
einer Notiz und lässt ihn nicht endlos weiterlaufen.

Das Nachsteuern eines laufenden Turns und der Button **Stop** (Stoppen) stehen
unter [Während ein Turn läuft](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29). Neustarts
stehen unter [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29).

<a id="states"></a>

## Die Zustände eines Turns

| Zustand | Was du siehst |
|---|---|
| In der Queue | Deine Nachricht steht im Verlauf, darunter ein Button **Cancel** (Abbrechen). |
| Läuft | Die Antwortblase füllt sich, während der Agent arbeitet, mit seinen Tool-Aktivitäten und einem Button **Stop**. Die Konversation wird in der Liste als beschäftigt angezeigt. |
| Wartet auf eine Rückfrage | Eine Rückfrage-Karte zeigt *Waiting for your answer* (Wartet auf deine Antwort). Der Turn geht weiter, sobald du antwortest. |
| Fertig | Die Antwort ist vollständig. |
| Fehlgeschlagen | Die Antwort ist eine kurze Systemnotiz, die sagt, was passiert ist. Siehe [Wenn ein Turn fehlschlägt](#failed). |
| Gestoppt | Du hast **Stop** gedrückt. |

Ein Turn, der auf eine Rückfrage-Karte wartet, gilt nie als hängend. Zur Karte
selbst siehe [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29).

<a id="queue"></a>

## Senden, während ein Turn läuft

Was auf dem Senden-Button während eines Turns steht, sagt dir, was mit der
Nachricht passiert:

- [**Steer**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#steered) (Nachsteuern): Die Nachricht geht in den laufenden Turn. Das gibt es bei
  Claude, DeepSeek und Copilot.
- **Queue** (Einreihen): Die Nachricht wartet hinter dem Turn und startet als
  nächster. Der Button zeigt **Queue** bei allen anderen Providern und auch bei
  Claude, DeepSeek und Copilot, während der Turn auf eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) oder eine [Plan-Freigabe](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) wartet oder während er
  [kompaktiert](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29), und bei Copilot, während ein Tool-Aufruf läuft. Dann
  wartet die Nachricht als eingereihte Nachricht und geht in den Turn, sobald
  die Karte beantwortet, die Kompaktierung beendet oder der Tool-Aufruf fertig
  ist.

Eingereihte Nachrichten laufen in der Reihenfolge, in der sie gesendet wurden,
die älteste zuerst.

Ist dein Gerät beim Senden offline, behält der Browser die Nachricht und zeigt
*You are offline. Message queued — it will send when the connection
returns.* Das ist eine andere Queue: Sie liegt auf deinem Gerät und leert sich
von selbst, wenn die Verbindung zurück ist.

<a id="cancel"></a>

### Eine eingereihte Nachricht abbrechen

Eine eingereihte Nachricht hat einen Button **Cancel**, bis der Agent sie
übernimmt. Ein Druck darauf entfernt die Nachricht aus der Queue und zeigt
*Queued message cancelled.* Hat der Agent inzwischen mit der Nachricht
begonnen, meldet das Relay *Message is already being processed. Use Stop on the
thinking bubble instead.*

<kbd>Neu in 0.9.29</kbd> Eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29), die
ein früherer Versuch der Nachricht gestellt hat, wird mit ihr geschlossen: Sie
erscheint sofort als abgebrochen, auf jedem Gerät.

<a id="empty"></a>

### Queue leeren

Das [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu) einer Konversation hat eine Zeile **Queue**. Sie zeigt die Zahlen des
ganzen Relays, nicht nur dieser Konversation:

```text
pending=1, processing=1, parked=0
```

*Pending*-Nachrichten warten auf ihren Turn. *Processing*-Nachrichten laufen.
*Parked*-Nachrichten wurden von einer Version vor 0.9.28 zurückgehalten, während
sie die Copilot CLI einer Session neu startete. Nichts parkt mehr eine
Nachricht; eine früher geparkte bleibt geparkt, bis du sie in ihrer
Konversation abbrichst.

**🚮 Empty queue** (Queue leeren) daneben verwirft alle, in jeder Konversation,
auch die Nachricht eines Turns, der gerade läuft. Vorher fragt eine Bestätigung:

```text
Drop all queue rows in pending, processing, and parked states?
This is a local maintenance action and cannot be undone.
```

Danach zeigt ein Hinweis *Queue emptied: dropped 3 rows.* oder *Queue is
already empty.*, wenn nichts zu verwerfen war. <kbd>Neu in 0.9.11</kbd> Jeder angemeldete
Browser kann das nutzen: Es braucht nur eine Anmeldung (siehe
[Endpunkte, die nur der Rechner des Relays nutzen darf](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#localhost-only)). Lehnt das Relay
ab, nennt *Failed to empty queue* den Grund. Die
Aktion entfernt die Nachrichten nur aus der Queue. Sie sagt einem laufenden
Agent nicht, dass er aufhören soll; dafür ist **Stop** da. Um eine einzelne
Nachricht loszuwerden, nutze stattdessen **Cancel** an ihr.

<a id="requeue"></a>

### Erneut einreihen

Ein Turn, der schiefging, ist nicht immer verloren. Das Relay stellt ihn zurück
in die Queue und versucht es erneut, wenn:

- der Turn hing (siehe unten),
- der Worker-Prozess der Session starb, während er lief,
- der Worker einen Fehler meldete, bei dem sich ein weiterer Versuch lohnt.

Jedes erneute Einreihen zählt als Versuch. Das Limit ist 5 Versuche pro
Nachricht (`maxRequeueRetries` in der Config-Datei, beim Start gelesen), der
fünfte Fehlschlag ist also endgültig. Die Wartezeit bis zum nächsten Versuch
hängt von der Ursache ab:

| Ursache | Wartezeit |
|---|---|
| Ein Turn, der hing | 30 Sekunden (2 Sekunden, solange das Relay die Verbindung zu seinem Agent als offline ansieht) |
| Der Worker-Prozess der Session starb | 2 Sekunden |
| Der Worker meldete einen Fehler | 1, 2, 4, dann 8 Minuten nach dem ersten, zweiten, dritten und vierten Fehlschlag |
| Der Worker meldete einen Fehler innerhalb von 15 Sekunden nach dem Start, vor jeder Aktivität oder jedem Antworttext | 10, 20, 40, dann 80 Sekunden |

Am Limit schlägt die Nachricht endgültig fehl, mit einer Notiz (siehe unten).

Zwei Arten von Turns werden nicht wiederholt. Eine Nachricht, die schon in
einen laufenden Turn eingeflossen war, würde zweimal beantwortet; sie schlägt
deshalb stattdessen mit einer Notiz fehl. Die eigene Fortsetzungsantwort eines
Hintergrund-Tasks hat keinen Prompt, der erneut gesendet werden könnte; sie
wird verworfen.

<a id="stuck"></a>

## Wenn ein Turn hängt

Ein Turn kann langsam sein, oder er kann hängen. OAR kann das nicht an der
Antwort erkennen und achtet deshalb auf Lebenszeichen. Es gibt drei Arten der
Überwachung: Das Relay überwacht den Worker, jeder Worker überwacht seinen
Agent, und zwei Limits begrenzen Hintergrundarbeit und Rückfrage-Karten.

| Timer | Standard | Wo du ihn änderst | Was du siehst, wenn er auslöst |
|---|---|---|---|
| Inaktivität: kein Lebenszeichen vom Worker der Session | 10 Min. (45 s, solange das Relay die Verbindung zu seinem Agent als offline ansieht) | `processingTimeoutMs` in der [Config-Datei](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29#turns), in Millisekunden; starte das Relay nach dem Bearbeiten neu | Der Turn geht zurück in die Queue und startet nach 30 Sekunden erneut. |
| **Max turn duration** (Maximale Turn-Dauer): die Gesamtzeit eines Turns | 60 Min., 0 bis 10 h in 5-Minuten-Schritten; 0 heißt kein Limit | [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen → Allgemein → Maximale Turn-Dauer) | Dasselbe: zurück in die Queue. Bei Grok schlägt der Turn stattdessen mit einer Notiz fehl. |
| Stille einer Runtime von Copilot, Cursor oder Grok: nichts in Arbeit | 120 s | `OAR_TURN_STALL_IDLE_MS` in der Umgebung des Relays; 0 schaltet die Überwachung ab | Der Turn schlägt mit einer Systemnotiz fehl. |
| Dasselbe, während eine Modellanfrage läuft | 300 s | `OAR_TURN_STALL_MODEL_MS`; 0 heißt kein Limit | Der Turn schlägt mit einer Systemnotiz fehl. |
| Dasselbe, während ein Tool-Aufruf läuft | 30 Min. | `OAR_TURN_STALL_TOOL_MS`; 0 heißt kein Limit | Der Turn schlägt mit einer Systemnotiz fehl. |
| <kbd>Neu in 0.9.32</kbd> Stille von Claude Code (Claude, Claude API, DeepSeek) während eines Turns | 10 Min. | `OAR_TURN_STALL_MODEL_MS`; 0 heißt kein Limit | Claude Code wird gebeten, den Turn zu unterbrechen, und gestoppt, wenn der Turn eine Minute später nicht beendet ist. Der Turn schlägt mit einer Systemnotiz fehl. |
| Dasselbe, während ein Tool-Aufruf läuft | 30 Min. | `OAR_TURN_STALL_TOOL_MS`; 0 heißt kein Limit | Dasselbe. |
| **Background task timeout** (Timeout für Hintergrund-Tasks): Nur Hintergrundarbeit hält eine Session nach ihrer Antwort am Laufen | 4 h, 0 bis 10 h in 5-Minuten-Schritten; 0 heißt kein Limit | [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) | Das Relay stoppt die Tasks. Bei Claude Cloud endet stattdessen der Turn. Siehe [Nach Provider](#by-provider). |
| Warten auf eine Rückfrage-Karte | 8 h | Nicht einstellbar | Der Agent erfährt, dass niemand geantwortet hat, und macht je nach Modus der Konversation weiter. |

> [!NOTE]
> **Die drei `OAR_TURN_STALL_*`-Variablen unter Linux und macOS**
>
> Wo Sessions unter tmux laufen, wird eine für das Relay gesetzte Variable nicht
> an die Prozesse der Agents weitergegeben, und diese drei wirken dann
> möglicherweise nicht. Siehe
> [welche Variablen die Agents erreichen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers).

So greifen sie ineinander:

- **Das Relay überwacht den Worker.** Der Worker meldet alle 10 Sekunden, an
  welcher Nachricht er arbeitet. Solange er das tut, lebt der Turn, egal wie
  lange er läuft. Bleiben die Meldungen für die Dauer des Inaktivitätsfensters
  aus, stellt das Relay den Turn zurück in die Queue. Es prüft alle 15
  Sekunden.
- **Max turn duration ist der harte Stopp.** Sie fängt einen Worker ab, der
  hängt, aber weiter meldet. Ein Turn ist über dem Limit, wenn der spätere von
  zwei Zeitpunkten älter ist als die Einstellung: der Start des Turns und die
  letzte Rückfrage-Karte, die du beantwortet hast. Ein Interview, das stundenlang
  auf deine Antworten gewartet hat, wird also nicht direkt nach der letzten
  Antwort abgebrochen. Es gibt einen Haken. Wenn die Prüfung irgendeinen Turn
  erneut einreiht, reiht sie jeden laufenden Turn erneut ein, dessen Start älter
  ist als das Limit, und schaut bei diesen nicht auf deine Antworten. Ein Turn,
  in dem du kürzlich eine Karte beantwortet hast, kann deshalb zusammen mit
  einem anderen Turn zurück in die Queue gehen, der in derselben Prüfung (alle
  15 Sekunden) ein Limit erreicht hat. Wird ein langer Turn ohne erkennbaren
  Grund erneut eingereiht, erhöhe diese Einstellung oder setze sie auf 0.
- **Jeder Worker überwacht auch seinen Agent.** Bei Copilot, Cursor und
  Grok schlägt ein Turn fehl, wenn von der Runtime länger als ihr
  Fenster überhaupt kein Ereignis kommt. Das Fenster hängt davon ab, was die
  Runtime gerade tut: Ein Befehl, der nichts ausgibt, kann lange still sein,
  ein Modell, das schreibt, nicht. Deshalb unterscheiden sich die drei Fenster.
  Ist nur das Leerlauffenster gesetzt, skalieren die anderen beiden mit.
- <kbd>Neu in 0.9.32</kbd> **Auch Claude Code wird überwacht** (Chats mit Claude, Claude
  API und DeepSeek), mit zwei Fenstern: 10 Minuten, oder 30, solange ein Tool
  läuft. Eine Leerlaufphase gibt es nicht, weil Claude Code innerhalb eines
  Turns auf das Modell wartet, sofern kein Tool offen ist. Ein Turn, der sein
  Fenster überschreitet, wird in zwei Schritten beendet, da der Prozess von Claude Code auch
  die Hintergrund-Tasks der Session trägt: Der Worker bittet Claude Code
  zuerst, den Turn zu unterbrechen, und ist der Turn eine Minute später nicht
  beendet, stoppt er Claude Code samt diesen Tasks. Die nächste Nachricht
  startet Claude Code wieder in derselben Session. Nachrichten, mit denen du in
  diesen Turn nachgesteuert hast, hat er nicht beantwortet: Sie gehen zurück in
  die Queue und laufen. Eine Ausnahme: Hat Claude Code den Turn beendet, laufen
  aber noch Hintergrund-Tasks der Session und öffnet es keinen Turn für sie,
  enden sie als gestoppt, mit **Resend** (Erneut senden). Ein erneuter API-Versuch, den Claude Code ankündigt,
  und die Zeit, in der der Rechner schlief, zählen nicht als Stille. Vor 0.9.32
  wurde ein solcher Turn nur ins Log des Workers geschrieben und hielt den Chat
  fest, bis du **Stop** gedrückt hast.
- **Ein wartender Turn hängt nie.** Ein Turn, der auf eine Rückfrage-Karte
  (oder, bei Claude, eine Berechtigungskarte) wartet, hält beide Wächter des Relays und die Stille-Überwachung des Workers an. (Die Grok-Obergrenze pausiert dafür nicht.) Eine Kompaktierung und ein
  [`relay_tool`-Aufruf](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29) halten die
  Stille-Überwachung ebenfalls an. Max turn duration kennt kein langes Warten
  auf `relay_tool`; ein Warten nahe an dessen Maximum kann mit den
  standardmäßigen 60 Minuten deshalb von ihr abgebrochen werden.
- **Hintergrund-Tasks sind getrennt.** Der Task-Timeout zählt erst nach der
  Antwort, wenn nur noch Hintergrund-Tasks die Session am Laufen halten. Er
  begrenzt keinen Turn. Claude Cloud ist die Ausnahme, siehe unten.

Ein erneutes Einreihen wird nicht als Fehler angezeigt. Die Nachricht geht
zurück auf *queued* und läuft erneut. Erst wenn die Versuche aufgebraucht sind,
schlägt der Turn fehl.

<a id="failed"></a>

## Wenn ein Turn fehlschlägt

Ein fehlgeschlagener Turn endet mit einer Antwort des Relays, in reinem Text.
Sie sagt, was passiert ist, endet mit einem Fehlercode und sagt dir, was du als
Nächstes tun kannst. Ein Turn, den die Stille-Überwachung beendet hat, lautet
z. B.:

```text
System note: the Copilot runtime sent nothing for 300s while a model request was running, so the relay ended the turn.
```

Lief gerade ein Tool, nennt die Notiz es: *while a tool was
running (build)*. <kbd>Neu in 0.9.32</kbd> Bei einem Claude-Chat, dessen Turn Claude
Code auf Nachfrage nicht beendet hat, geht die Notiz weiter: *Claude Code did
not end the turn when asked, so the relay stopped it; the next message starts
it again on the same session.*, und sie nennt, wie viele Hintergrund-Tasks mit
Claude Code geendet haben. Eine Runtime, die auf Nachfrage des Relays nicht mehr
antwortet, liest sich als *the Copilot runtime stopped answering … (nothing for
120s, no reply when asked), so the relay ended the turn.*

Eine Nachricht, deren Versuche aufgebraucht sind, schlägt mit einer dieser
Meldungen fehl:

```text
Relay timeout after 5 attempts. Message was skipped to keep the queue moving. Retry the message.
```

```text
Relay recovery limit reached after 5 attempts (stale-recovery). The worker kept dying before completing this turn, so the message was failed to keep the queue moving. Send it again to retry.
```

Die meisten Fehlschläge enden mit dem Rat, die Nachricht erneut zu senden.
Zwei Dinge helfen:

- **Erneut senden.** Füge die Nachricht ein oder tippe sie neu, oder drücke [**Resend**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#resend) (Erneut senden), wo der
  Verlauf es anbietet. **Resend** erscheint an einer Nachricht, die in einen
  Turn nachgesteuert wurde, der dann fehlschlug oder gestoppt wurde. Ihre
  Markierung lautet *Steered into the turn above, which failed — not answered.*
  oder *Stopped with the turn — not answered.* Nachdem du ihn gedrückt hast,
  zeigt der Button auf jedem Gerät **Resent** (Erneut gesendet).
- **Den Button an der Antwort nutzen.** Manche Fehlschläge nennen eine
  Korrektur, die das Relay für dich vornehmen kann, und die fehlgeschlagene
  Antwort trägt einen Button dafür. Ein Problem mit dem Claude-Konto zeigt
  **Claude settings** (Claude-Einstellungen). <kbd>Neu in 0.9.17</kbd> Ein DeepSeek-Turn, der abgelehnt wurde,
  weil das Guthaben aufgebraucht ist, zeigt **Top up DeepSeek** (DeepSeek aufladen) und **DeepSeek
  settings** (DeepSeek-Einstellungen); einer, der wegen des API-Keys abgelehnt wurde, zeigt **DeepSeek
  settings** (siehe [DeepSeek-Fehler](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#errors)). Ein Grok-Turn, der nicht starten konnte, zeigt
  **Install Grok CLI** (Grok CLI installieren) und **Grok settings** (Grok-Einstellungen) oder **Sign in to Grok** (Bei Grok anmelden) und
  **Grok settings**, wenn keine Anmeldung bestand.

Eine Konversation, deren Session-Worker wegen eines Startproblems stoppte,
zeigt an der Notiz einen Button **Retry** (Erneut versuchen), der den Worker
erneut startet.

Eine Konversation, die festzustecken scheint, lässt sich mit [**☠️ Kill session**](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#kill) (Session beenden) im
`︙`-Menü befreien; das stoppt ihren Worker. Sende die Nachricht danach erneut.

<a id="by-provider"></a>

## Nach Provider

Die Queue, **Cancel**, **Empty queue**, das Inaktivitätsfenster und **Max turn
duration** sind bei jedem Provider gleich. Was sich unterscheidet, ist die
Überwachung des Agents selbst.

| Provider | Stille-Überwachung | Steer oder Queue |
|---|---|---|
| GitHub Copilot und OpenAI | Ja: 120 s, 300 s und 30 Min. Einmal pro Leerlauffenster fragt der Worker die Runtime, ob sie noch da ist, mit 5 Sekunden Zeit für die Antwort; eine Runtime, die nicht antwortet, beendet den Turn sofort. | **Steer** |
| Claude und Claude API | <kbd>Neu in 0.9.32</kbd> Ja: 10 Minuten, 30 mit offenem Tool. Claude Code wird zuerst gebeten, den Turn zu unterbrechen, und samt seinen Hintergrund-Tasks gestoppt, wenn der Turn eine Minute später nicht beendet ist; siehe [oben](#stuck). Vor 0.9.32 wurde ein solcher Turn nur ins Log des Workers geschrieben. | **Steer** |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude: Ein DeepSeek-Chat führt Claude Code aus, mit derselben Überwachung. | **Steer** |
| Claude Cloud | Keine Stille-Überwachung des Agents. Der Worker überwacht seine Verbindung: Ein Stream ohne Daten für 120 s wird neu geöffnet, und ein Stream, der 5 Minuten wegbleibt, gibt die Nachricht an die Queue zurück, wo der nächste Versuch demselben Turn folgt, statt ihn erneut zu senden. Ein Cloud-Turn, der still ist, während seine Verbindung lebt, läuft weiter. Beendet der Agent seinen Turn, während noch Hintergrundarbeit läuft, bleibt der Turn für **Background task timeout** offen (60 Minuten, wenn das 0 ist). Dann endet er mit einer Aktivitätszeile, die dir sagt, eine Nachricht zu senden, um zu sehen, wie die Arbeit gelaufen ist. | **Queue** |
| Cursor | Ja, mit denselben drei Fenstern. Während ein Lauf geht, gibt es keine Idle-Phase: Er zählt als Modellanfrage, außer ein Tool-Aufruf ist offen. | **Queue** |
| Grok | Ja, mit denselben drei Fenstern; bei einem ausstehenden `relay_tool`-Aufruf wird zuerst nachgefragt. Ein `OAR_TURN_STALL_IDLE_MS` von 0 schaltet sie hier nicht ab. Der Turn ist außerdem auf **Max turn duration** begrenzt, gezählt ab dem Start des Turns ohne Neubeginn bei beantworteten Rückfragen, und eine Karte, die du unbeantwortet lässt, zählt mit. Ein Grok-Turn, der die Obergrenze erreicht, schlägt fehl mit *System note: the Grok turn stalled and was stopped (grok turn exceeded the 60-minute turn ceiling). Send a new message to retry.* (oder der Zahl, die du eingestellt hast). | **Queue** |

**Background task timeout** gilt für Claude, Claude API, DeepSeek, Copilot und Claude Cloud. Bei Claude, Claude API und DeepSeek stoppt er die Hintergrund-Tasks. Bei Copilot bricht das Relay sie ab. Bei Claude Cloud legt er nur fest, wie lange der Turn auf sie wartet. Für die anderen Provider gilt er nicht.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/turns-and-the-queue/">oar.sh/de/docs/sessions/turns-and-the-queue/</a>. Änderungen hier werden überschrieben.</sub>
