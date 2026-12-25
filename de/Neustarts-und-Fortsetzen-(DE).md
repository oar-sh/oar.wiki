<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Reinicios-y-reanudaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%86%8D%E8%B5%B7%E5%8B%95%E3%81%A8%E5%86%8D%E9%96%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E5%90%AF%E4%B8%8E%E6%81%A2%E5%A4%8D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%87%8D%E6%96%B0%E5%95%9F%E5%8B%95%E8%88%87%E7%B9%BC%E7%BA%8C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Jede Konversation hat ihren eigenen Agent, der in einem Hintergrundprozess auf
dem Rechner des Relays läuft. Die Konversation selbst, mit Verlauf, Queue und
Entwurf, liegt im Relay. Diese Seite erklärt, wie beides zusammenpasst, damit
du weißt, was dich ein **Kill session** (Session beenden), ein Neustart des
Relays oder ein Reboot kostet und was von selbst zurückkommt.

Die Kurzfassung: Nichts, was du geschrieben hast, geht verloren. Die nächste
Nachricht an eine Konversation startet ihren Agent erneut, falls er nicht
läuft, und der Agent setzt die eigene Session des Providers fort, keine leere.

<a id="worker"></a>

## Der Agent-Prozess einer Konversation

OAR nennt diesen Prozess den Session-Worker. Du startest ihn nicht selbst. Das
Relay startet ihn, wenn eine Konversation ihn braucht, meist mit deiner ersten
Nachricht, und der Worker verbindet sich zurück zum Relay, um Nachrichten zu
empfangen und die Antwort zu melden. Unter Linux und macOS mit installiertem
`tmux` laufen Worker in abgekoppelten tmux-Sessions; ohne tmux laufen sie als
einfache Hintergrundprozesse. Jeder Worker schreibt seine Ausgabe in seine eigene
[Log-Datei](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs), `worker-<session>.log`.

<kbd>Neu in 0.9.11</kbd> Worker laufen auf jeder Plattform auf dem eigenen Node.js des
Relays, über dessen vollen Pfad, sodass sie auch starten, wenn der `PATH` des
Relays kein `node` enthält, etwa bei einem Relay, das der Windows-Start-Task
gestartet hat, bevor sich jemand angemeldet hat.
`COPILOT_WEB_RELAY_NODE` legt ein anderes fest ([Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#relay)). Wenn der
`PATH` eines Workers kein `node` enthält, wird dieser Node.js-Ordner an sein
Ende angehängt, damit auch die CLIs und Befehle, die ein Worker startet, eines
finden.

Kann der Worker nicht gestartet werden, zeigt die Konversation eine Notiz:

```text
The worker for this conversation could not be started (2 tries). Cause: <reason>. Your message stays queued; the relay tries again every 1 minute until 14:20 UTC.
```

Das Relay versucht es 10 Minuten lang jede Minute erneut. Danach sagt die
Notiz, dass es aufgehört hat, und zeigt einen Button **Retry** (Erneut
versuchen). Deine Nachricht bleibt die ganze Zeit in der Queue und wird
zugestellt, sobald ein Worker startet. Unter Windows schlägt ein Start, der
fehlschlägt oder nie zurückkehrt, sofort fehl und nennt das Programm, und das
Log des Relays nennt den Befehl und den `PATH`, mit dem er gestartet wurde.

<a id="idle"></a>

### Von selbst stoppen

Eine Claude- oder DeepSeek-Konversation und eine GitHub-Copilot- oder
OpenAI-Konversation geben ihren Speicher frei, wenn nichts
passiert. Nach 10 Minuten ohne Aktivität beendet sich das eigene Programm des
Agents, und die nächste Nachricht startet es erneut und setzt dieselbe
Provider-Session fort. Der Worker-Prozess bleibt und behält seine Verbindung
zum Relay. Die App hat keine Einstellung für die 10 Minuten.

Der Agent wird nicht gestoppt, solange eines davon passiert:

- ein Turn läuft für ihn oder steht in der Queue,
- eine [Rückfrage- oder Berechtigungskarte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) wartet auf deine Antwort,
- ein Hintergrund-Task läuft, oder die Fortsetzung eines gerade beendeten
  steht noch aus.

Hintergrund-Tasks allein können ihn nur bis zum [**Background task
timeout**](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) (Timeout für Hintergrund-Tasks) in **Settings → General** (Einstellungen → Allgemein) offen halten (Standard 4 Stunden; 0 heißt kein Limit).

<kbd>Neu in 0.9.17</kbd> Eine DeepSeek-Konversation startet das Programm ihres Agents
auch neu, wenn du ihr Modell oder ihren Reasoning-Effort änderst, weil Claude
Code beides nur beim Start liest. Der Neustart passiert vor dem nächsten Turn,
wenn nichts im Programm läuft, und setzt dieselbe Session fort. Solange darin
noch Hintergrundarbeit läuft, läuft der Turn im Programm, wie es ist: Ein neues
Modell wird dort umgeschaltet, ein neuer Effort wartet auf den Neustart.

Die anderen Provider haben keinen solchen Leerlauf-Stopp. Ein Worker von Claude
Cloud, Cursor oder Grok läuft weiter, bis du die Session beendest, die
Konversation archivierst oder der Rechner stoppt. Ein Cursor-Worker, der 30
Minuten unbenutzt war, schließt sein Agent-Handle und öffnet bei der nächsten
Nachricht denselben Cursor-Agent wieder.

<a id="idle-stop"></a>

### Worker im Leerlauf stoppen <kbd>Neu in 0.9.48</kbd>

**Settings → General → Stop idle session workers after** (Einstellungen →
Allgemein → Worker von Sessions im Leerlauf stoppen nach; 1 bis 24 Stunden,
standardmäßig **Never**) stoppt den ganzen Worker einer Session, die so lange
im Leerlauf war, bei jedem Provider, um seinen Speicher freizugeben. Die
Session bleibt mit ihrer Konversation in der Liste; ihre nächste Nachricht
startet einen neuen Worker auf derselben Session des Providers, mit einem
Kaltstart.

Diese Sessions werden so nie gestoppt:

- eine Session mit eingeschaltetem **Keep awake** (Wach halten) in ihren
  🧠-Einstellungen (es bleibt an, wenn die Session kompaktiert wird; ein Agent
  setzt es mit
  [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#update-session)
  `keepAwake`),
- eine Session, die andere Sessions beobachtet (eine Subscription auf
  Relay-Ereignisse),
- eine Session, der ein Relay-Zeitplan Prompts schickt.

Ein **☀** neben einer Session in der Liste markiert eine davon; sein Tooltip
sagt, welche. Jeder Stopp löst das Relay-Ereignis `session_idle_stopped` aus,
auf das der [Ereignis-Auslöser einer Pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#running)
starten kann und das eine Subscription bekommt, die es nennt. Timer, die eine
Session in Claude Code selbst gesetzt hat (CronCreate, ScheduleWakeup), enden
mit ihrem Worker; Relay-Zeitpläne bleiben.

<a id="kill"></a>

### Kill session

**Kill session** im `︙`-Menü der Konversation oder im Menü ihrer Zeile in der
Liste stoppt den Worker und die Prozesse, die er gestartet hat. Nutze es, wenn
eine Konversation festhängt, wenn der Agent nicht auf [**Stop**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stop) (Stoppen) reagiert oder wenn
der Agent frisch starten soll, damit er neue Tools oder Einstellungen
übernimmt, z. B. nachdem du [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#setup) eingeschaltet hast.

Zuerst öffnet sich eine Bestätigung:

```text
Kill the session for <title>?
This stops the current worker and any active turn will need a manual retry or a new message.
```

Danach sagt ein kurzer Hinweis **Session killed.** (Session beendet.) Wurde kein laufender Prozess
gefunden, sagt er stattdessen *Session state cleared; no live worker process
was found.* Überlebt ein Prozess den Versuch, sagt eine Meldung *Failed to kill
session*, und nichts wird zurückgesetzt.

Ein Turn, der lief, endet mit einer Notiz in der Konversation: *This session
was killed from the relay UI before the turn completed.* Sende die Nachricht
erneut oder schreib eine neue. Die Konversation, ihr Verlauf und ihre
eingereihten Nachrichten bleiben. Die nächste Nachricht startet einen neuen
Worker, und die Provider-Session wird fortgesetzt.

Auch das Archivieren einer Konversation stoppt ihren Worker. Siehe
[Die Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#archive).

<a id="offline"></a>

### Wenn der Agent nicht erreichbar ist

Hat sich 10 Sekunden lang kein Worker gemeldet, erscheint ein Banner über der
Konversation, und die Statuszeile in der Seitenleiste zeigt **CLI offline**.
<kbd>Neu in 0.9.22</kbd> Solange die Verbindung eines Workers zum Relay offen ist, wartet
das Relay stattdessen 45 Sekunden, weil sich ein untätiger Worker nur alle 30
Sekunden meldet, siehe [Ein untätiges Relay](#idle-relay):

```text
⚠️ CLI is offline — messages will queue until it reconnects
```

Das Banner gehört zum Relay, nicht zu einer einzelnen Konversation, und auf
einem Relay, das länger untätig war, kann es normal sein. Nachrichten, die du
sendest, bleiben erhalten. Sende eine: Das Relay startet den Worker der
Konversation, und das Banner verschwindet, sobald er sich verbindet. Bleibt es,
sieh dir `worker-<session>.log` im Log-Ordner des Relays an; wo der liegt,
steht unter [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29).

Ein Worker, der seine Verbindung verloren hat, z. B. bei einem Neustart des
Relays, versucht weiter, sich neu zu verbinden, und wartet bis zu 8 Sekunden
zwischen den Versuchen. <kbd>Neu in 0.9.13</kbd>
Er gibt außerdem einen Verbindungsaufbau auf, der nicht innerhalb von 15
Sekunden fertig ist, und wartet nicht darauf, dass ein Relay, das herunterfährt,
die Verbindung schließt; ein hängender Neustart lässt ihn also nicht mehr ohne
nächsten Versuch zurück. Jeder fehlgeschlagene Versuch schreibt eine Zeile
`worker ws disconnected` mit dem Grund in sein
`worker-<session>.log`: die ersten drei, danach höchstens eine pro Minute. <kbd>Neu in 0.9.11</kbd>
Als Sicherheitsnetz ersetzt das Relay einen Worker, der 60 Sekunden ohne
Verbindung war, während eine Nachricht auf ihn wartet: Es stoppt den alten
Prozess und startet einen neuen, der die Nachricht übernimmt. Das tut es nie,
während ein Turn oder Hintergrundarbeit dieser Session läuft, und es schreibt
dabei eine Zeile `WORKER DETACHED` ins Log.

<a id="idle-relay"></a>

### Ein untätiges Relay <kbd>Neu in 0.9.22</kbd>

Ein untätiges Relay und seine Worker wachen viel seltener auf als früher. Das
Relay prüft seine Queue nicht mehr zweimal pro Sekunde: Eine Nachricht, die
zustellbar wird, weckt die Zustellung sofort, über Trigger auf der
Queue-Tabelle. Ein erneuter Versuch oder ein Zurückhalten am Nutzungslimit
bekommt einen Timer für den Moment, in dem es endet, und eine Prüfung alle 10
Sekunden bleibt als Rückfallebene. Die Zustellung wacht auch auf, wenn das Relay
fortgesetzt wird, ein eingereihter Neustart abgebrochen wird, ein Tunnel sich
verbindet, die Schonfrist nach einem Kill vorbei ist oder das Ersetzen eines
Workers fertig ist. Jeder Worker hat ein
einziges Keepalive, alle 30 Sekunden, solange er untätig ist, statt zwei Timern
alle 10 Sekunden, und das Relay zählt einen stillen Worker erst nach 90 statt
nach 30 Sekunden als weg. Worker und Relays älterer Versionen arbeiten mit den
neuen weiter zusammen; auf einem Relay, das den langsameren Takt nicht anbietet,
meldet sich ein Worker alle 10 Sekunden. Lassen sich die Trigger nicht
installieren, schreibt das Log `[queue-wake] queue wake triggers not installed, the queue is polled instead: …`,
und das Relay prüft die Queue wie früher zweimal pro Sekunde.

<a id="restart"></a>

## Das Relay neu starten

Starte das Relay neu, um eine neue Version, eine geänderte Config-Datei oder
eine neu installierte Provider-CLI zu laden. Wähle [**🌄 Restart web relay**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#restart) (Web-Relay neu starten) im `︙`-Menü
der Konversation, oder führe [`oar restart`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#restart) auf dem Rechner des Relays aus. [`oar update`](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#cli) und der
[Button **Update**](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#web) (Aktualisieren) in **Settings → General** starten es nach einer
Installation für dich neu.

<a id="preview"></a>

### Worauf der Neustart warten würde <kbd>Neu in 0.9.13</kbd>

**🌄 Restart web relay** zeigt zuerst, worauf ein Neustart warten würde und was
er weiterlaufen ließe:

- die Sessions mit einem laufenden Turn, jeweils mit Titel;
- wie viele Nachrichten er bis dahin zurückhalten würde;
- die Sessions mit Hintergrund-Tasks (Befehle, Monitore, Subagents), jeweils
  markiert als weiterlaufend oder als *may stop*. Ein Task, den das Relay von
  einem früheren Neustart behalten hat und den sein Worker noch nicht bestätigt
  hat, wird als noch nicht bestätigt aufgeführt.

Läuft ein Turn, bietet das Fenster **🌄 Restart when idle** (Neu starten, wenn
nichts läuft), das den Neustart einreiht, und **Restart now** (Jetzt neu
starten), das nicht wartet. Läuft nichts, heißt der Button **🌄 Restart web
relay**, und das Relay startet sofort neu.

<a id="queued"></a>

### Der Neustart wartet auf laufende Turns

Der Neustart unterbricht keinen Turn. **Restart when idle** reiht ihn ein, und
jede Seite auf jedem verbundenen Gerät zeigt ein Banner:

```text
🌄 Relay restart queued — waiting for 2 sessions · waited 4 min of 30 min
Waiting for: Review: server/, Build docs (2 turns)
New messages are held until the restart: 3 messages waiting.
```

Die Session-Namen sind Links, die die Konversation öffnen. Eine Zeile
**Background tasks:** folgt, wenn Sessions Hintergrundarbeit haben, mit der
Angabe, ob sie jeweils weiterläuft. Das Banner hat zwei Buttons:

- **Restart now** fragt zuerst, nennt die Sessions, auf die es nicht wartet,
  und startet dann neu. Deren Worker laufen weiter und melden sich beim neu
  gestarteten Relay; die Live-Ausgabe ihrer Turns pausiert, solange das Relay
  weg ist, und ein Turn, dessen Antwort nicht ankommt, muss erneut gesendet
  werden. <kbd>Neu in 0.9.20</kbd> Unter dem Linux-Dienst gilt das ebenfalls. Wo das Relay
  seine Worker nicht außerhalb des Dienstes starten konnte, können sie mit ihm
  stoppen, und das Fenster sagt das.
- **Cancel restart** (Neustart abbrechen) zieht den Neustart zurück. Die
  zurückgehaltenen Nachrichten gehen sofort raus.

Nur laufende Turns halten den Neustart auf. Solange er eingereiht ist, warten
Nachrichten, die du sendest, in der Queue und werden keinem Agent übergeben,
damit ein beschäftigtes Relay den Neustart nicht immer wieder hinausschieben
kann. Sie laufen nach dem Neustart. Ein Turn, dessen Agent verstummt ist, wird
nach dem [Inaktivitätsfenster](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck) des
Relays aufgegeben, standardmäßig 10 Minuten
(`processingTimeoutMs`), und hält ihn danach nicht mehr auf.

<a id="max-wait"></a>

#### Wenn das Warten lange dauert <kbd>Neu in 0.9.13</kbd>

Ein eingereihter Neustart wartet höchstens [**Ask after a queued relay restart
has waited**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) (Nachfragen, nachdem ein eingereihter Relay-Neustart gewartet hat) in **Settings → Relays** (Einstellungen → Relays): standardmäßig 30
Minuten; 5, 10, 15 oder 30 Minuten, 1, 2 oder 4 Stunden oder *No limit* (Kein Limit).
Dann wird das Banner zu einer Frage:

```text
🌄 The relay restart has waited 30 min for 2 sessions — restart now, keep waiting or cancel?
```

Es bietet **Restart now**, **Keep waiting (30 min)** (Weiter warten, 30 Min.) und **Cancel restart**.
**Keep waiting** wartet einen weiteren vollen Zeitraum, ab dann gezählt, und
fragt erneut. Geräte mit eingeschalteten [Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#events) bekommen
ebenfalls eine, mit dem Titel *Relay restart waiting* (Relay-Neustart wartet).

Das Relay startet nie von selbst neu, solange Turns laufen, ob mit Frage oder
ohne, und es startet weiterhin neu, sobald der letzte endet. Mit *No limit*
warten ein eingereihter Neustart und die Nachrichten, die er zurückhält, bis
die laufenden Turns enden oder du entscheidest.
Eine geänderte Einstellung gilt auch für einen Neustart, der schon eingereiht
ist.

Läuft nichts, zeigt das Banner *Relay restarting now…*, und das Relay ist nach
wenigen Augenblicken zurück. Ein geöffnetes Gerät zeigt eventuell einen kurzen
Verbindungsabbruch und, bis sich der erste Worker gemeldet hat, das Banner
*CLI is offline*.

`oar restart` verhält sich genauso: Es reiht den Neustart ein, sodass das
Banner und die Frage nach der maximalen Wartezeit auch dafür gelten. Es wartet
bis zu einer Minute und sagt dann, dass das Relay noch beschäftigt ist und von
selbst neu startet, wenn seine Turns fertig sind. `oar stop` wartet auf
dieselbe Weise bis zu 30 Sekunden. Mit `--now` wartet keiner von beiden, wie
bei **Restart now**.

<kbd>Neu in 0.9.20</kbd> Das gilt auch unter dem systemd-Dienst
([`oar service install`](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#linux-control)).
Sind die Turns fertig, übergibt das Relay den Neustart an systemd, das den
ganzen Dienst frisch mit dem Code auf der Platte startet. Dort gehen
`oar restart --now` und `oar stop --now` sofort über systemd, und ebenso beide,
wenn das Relay nicht antwortet: Ein laufender Turn endet dann und wird wie
[unten](#crash) beschrieben behandelt. Vor 0.9.20 wirkten `oar restart` und
`oar stop` unter dem Dienst immer sofort.

<kbd>Neu in 0.9.11</kbd> Jeder angemeldete Browser kann den Neustart einreihen oder
abbrechen; es braucht nur eine Anmeldung. Lehnt das Relay ab, zeigt die
Seite seinen Grund. Von einem Terminal auf dem Host aus funktioniert
`oar restart` immer.

<kbd>Neu in 0.9.13</kbd> Ein Agent, den du bittest, das Relay neu zu starten, reiht den
Neustart auf dieselbe Weise ein und erfährt, worauf der Neustart wartet, welche
Nachrichten er zurückhält und welche Hintergrund-Tasks weiterlaufen, damit er
es dir sagen kann. Agents sind angewiesen, das Warten nie zu überspringen: Ein
Neustart ohne Warten ist **Restart now**, und das ist deine Entscheidung.
<kbd>Neu in 0.9.27</kbd> Das Relay hält sie daran: Ein
[Agent-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens) darf einen Neustart mit einem
Grund einreihen, den das Log mit der fragenden Session festhält, und ihn
abbrechen; ein sofortiger Neustart und ein einfaches Herunterfahren beantworten
es mit `403 AUTH_PERSON_REQUIRED`.

<a id="survives"></a>

### Was ein Neustart behält und was er verliert

**Behalten:**

- Konversationen und ihr Verlauf
- Eingereihte Nachrichten, auch die, die auf den Neustart gewartet haben
- [Entwürfe im Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#drafts) und Anhänge
- <kbd>Neu in 0.9.11</kbd> [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#restart), beim Start erneut geprüft
- <kbd>Neu in 0.9.11</kbd> Die [Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#restart) von Workern, die weiterlaufen
- <kbd>Neu in 0.9.13</kbd> Die [Task-Konsolen](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#restart): fertige Zeilen für den Rest ihrer Stunde und die Ausgabe laufender Befehle
- Abonnements, die Agents eingerichtet haben, um [andere Sessions zu beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29)
- Die Genehmigung, die ein Agent zum Starten von Sessions bekommen hat
- Eine [Pause am Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29)
- Die Provider-Sessions der Konversationen

**Verloren:**

- Ein eingereihtes [**Suspend host**](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29) (Host in den Ruhezustand versetzen; Windows), das das Relay verwirft und meldet
- Hintergrund-Tasks von Workern, die der Neustart gestoppt hat (unter dem Linux-Dienst, siehe unten)

Das Relay stoppt die Worker beim Beenden nicht. Sie bemerken, dass die
Verbindung weg ist, und verbinden sich erneut mit dem neuen Relay. Unter dem
Dienst von `oar service install` stoppt systemd alles innerhalb des Dienstes.
<kbd>Neu in 0.9.20</kbd> Das Relay startet seine Worker in eigenen Scopes außerhalb des
Dienstes, sodass sie auch dort weiterlaufen. Ein Worker auf einem tmux-Server
oder einer, der vor 0.9.20 gestartet wurde, steckt noch im Dienst und kann bei
dessen erstem vollständigen Neustart stoppen, einmal; bis 0.9.19 stoppte jeder
Worker. Die nächste Nachricht an eine solche Konversation startet einen neuen
Worker, und die Konversation geht wie unten beschrieben weiter.

<a id="recycle"></a>

### Worker nach einem Update <kbd>Neu in 0.9.21</kbd>

Ein Worker lädt seinen Code, wenn er startet. Ein Neustart nach einem Update
gibt dem Relay neuen Code, aber die Worker, die weiterlaufen, haben noch den
alten. Deshalb nennt jeder Worker den Build, mit dem er gestartet ist, und das
Relay ersetzt einen Worker auf einem anderen Build, oder einen, der zu alt ist,
um ihn zu nennen, so wie [**🗂️ Change
CWD**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#change-cwd) (Arbeitsordner ändern)
ihn neu startet: Es stoppt den Worker und startet einen neuen für dieselbe
Konversation. Nach einem Update musst du keine Sessions beenden.

Das Relay wartet, bis die Session untätig ist (kein laufender Turn, keine
offene Rückfrage-Karte, keine Kompaktierung, kein Hintergrund-Task und keine
Nachricht im Anflug) und bis das Programm ihres Agents
[von selbst gestoppt](#idle) hat, etwa 10 Minuten nach dem letzten Turn. Ein
Worker, der sein Programm nicht meldet, wartet stattdessen 10 Minuten ohne
Turn. Eine Session wird also meist etwa 10 Minuten nach ihrem letzten Turn
ersetzt, nicht direkt nach dem Update. Der Worker einer archivierten
Konversation wird gestoppt und nicht wieder gestartet.

<kbd>Neu in 0.9.48</kbd> Auch eine Session, die immer beschäftigt ist, wird ersetzt:
ein paar Sekunden nach dem Ende eines Turns, oder innerhalb von etwa 10
Sekunden, wenn die nächste Nachricht schon wartet, nie während eines Turns,
einer Rückfrage, eines Hintergrund-Tasks oder einer Kompaktierung. Eine
Nachricht, die in der Zwischenzeit gesendet wird, wartet auf den neuen Worker
und wird einmal zugestellt. Das Programm ihres Agents startet auf derselben
Konversation neu, daher enden Timer, die es in Claude Code selbst gesetzt hat
(CronCreate, ScheduleWakeup); Relay-Zeitpläne bleiben.

Worker auf einem Agent-SDK, das das Relay herunterlädt, warten nicht auf ihr
Programm: Ein Update kann die Dateien entfernen, aus denen es starten würde.
Worker von Claude, Claude API und DeepSeek sowie <kbd>Neu in 0.9.28</kbd> Cursor-Worker
werden ersetzt, sobald die Session untätig ist, und bekommen bis dahin nichts
übergeben. Ein Git-Checkout, der ein solches SDK aus seinen eigenen
`node_modules` ausführt, wartet wie oben, und ebenso ein Cursor-Worker, den
eine Version vor 0.9.28 gestartet hat.

- **Die Konversation und ihre Nachrichten** bleiben erhalten. Der neue Worker
  setzt die Session des Providers fort, und eine Nachricht, die in der
  Zwischenzeit gesendet wird, geht an den neuen Worker.
- **Hintergrund-Tasks** halten das Ersetzen auf, bei jedem Provider außer
  Cursor, dessen Agent sie nicht meldet. Die Shells und Tasks im Hintergrund
  eines Cursor-Workers enden mit ihm; wo er die 10 ruhigen Minuten abwartet,
  schützen diese Minuten sie.
- **Der Preis** ist ein Kaltstart bei der nächsten Nachricht der Session.

[**ℹ️ About OAR**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#about) (Über OAR) zeigt den Stand,
zum Beispiel *Workers: 14, 3 on an older build* (Worker: 14, 3 auf einem
älteren Build). Eine Zahl, die viel länger über null bleibt, bedeutet eine
Session, die nie untätig wird, etwa ein Hintergrund-Task, der stundenlang
läuft, oder eine Rückfrage-Karte, die niemand beantwortet: Schließ sie ab oder
stoppe sie, oder nutze [**Kill session**](#kill).

Das Ersetzen ist gedrosselt: höchstens zwei auf einmal, ein Start alle 3
Sekunden und jede Session einmal pro Build des Relays. Für einen genaueren
Blick:

- **`/api/status`** hat unter `sessionWorker` den `buildId` des Relays und,
  pro Worker in `workers`, dessen `buildId`, `startedAt` und `stale` (`true`,
  solange er anderen Code als das Relay ausführt). Sein `recycle` nennt
  `staleCount`, die laufenden (`inFlight`) und erledigten (`recycled`)
  Ersetzungen und in `waiting` jede Session, auf die es wartet, mit dem Grund
  (`hold`): `turn`, `question`, `compaction`, `background`, `cli`, solange das
  Programm des Agents noch läuft, oder `quiet`, solange ein Worker, der sein
  Programm nicht meldet, seine 10 Minuten abwartet.
- **Das Log des Relays** hat eine Zeile `[worker-recycle]` für jedes Ersetzen
  und, höchstens einmal pro Minute und Session, eine dafür, worauf es wartet.
- **Agents** sehen dasselbe in [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#list-sessions):
  Jedes Session-Element trägt `worker` mit `kind`, `buildId` und `stale`, und
  <kbd>Neu in 0.9.48</kbd> `hold`, während ein veralteter Worker wartet.

<a id="recycle-stuck"></a>

#### Wenn der alte Worker nicht stoppt <kbd>Neu in 0.9.27</kbd>

Schlägt ein Austausch dreimal hintereinander fehl, weil der alte Worker nicht
stoppt oder der neue nicht startet, erscheint im Chat ein Hinweis: *⚠️ The
relay could not stop this chat's old worker (pid …) to restart it on the
updated code*, und er sagt, wie du den Worker von Hand stoppst. Das Log des
Relays hat `[worker-recycle] session <session> is stuck: 3 recycle attempts
failed (last: stop: …)`. Die üblichen
Gründe im Hinweis sind `worker-not-in-process-list` (der Worker läuft noch,
aber die Prozessliste, die das Relay liest, zeigt ihn nicht als Worker dieser
Session) und `worker-survived-stop`. Der Hinweis nennt eine PID nur, wenn das
Relay geprüft hat, dass der Prozess noch der Worker dieses Chats ist; ein
Hinweis ohne PID heißt, dass das Relay nicht sagen konnte, was unter der alten
PID läuft. Vor 0.9.27 wertete das Relay den ersten
dieser Fälle als erledigten Stopp, während der alte Worker weiter die Nachrichten der
Session annahm.

Bis der Stopp durchgeht, bedient der alte Worker den Chat womöglich weiter mit
dem alten Code, und eine Nachricht kann fehlschlagen, wenn das Update Dateien
entfernt hat, aus denen dieser Worker läuft, etwa den alten Ordner eines
Agent-SDKs. Nach einem Update warten die Nachrichten der Session die ersten
drei Versuche ab, zwischen ihnen etwa 15 Sekunden plus die Zeit, die die
Stopps brauchen; danach bekommt sie wieder der alte Worker. Das Relay versucht
es höchstens einmal pro Minute erneut. Stopp
den alten Worker selbst, dann startet der nächste Versuch innerhalb einer
Minute einen neuen mit dem aktuellen Code:

- Der Hinweis nennt die PID. Unter Linux und macOS `kill <pid>`, und `kill -9
  <pid>`, wenn er nach ein paar Sekunden noch da ist; unter Windows `taskkill /PID
  <pid> /T /F`.
- Ohne die PID such die Session-ID in den Befehlszeilen: Jeder Worker läuft
  mit `--session-id <session id>`. Unter Linux und macOS
  `ps -eo pid,args | grep -- '--session-id <session id>'`; unter Windows, in
  PowerShell, `Get-CimInstance Win32_Process | Where-Object CommandLine -like '*<session id>*' | Select-Object ProcessId, CommandLine`.
  `/api/status` listet jeden Worker mit seiner `sdkSessionId` und seiner `pid`
  unter `sessionWorker.workers`.
- Prüf den Prozess, bevor du ihn stoppst: Seine Befehlszeile muss die
  `--session-id` des Chats tragen. Eine PID wird wieder vergeben, sobald ihr
  Prozess endet; eine PID, unter der etwas anderes läuft, ist also nicht mehr
  der Worker: Lass sie in Ruhe.
- Ein Worker eines anderen Benutzers auf dem Host braucht diesen Benutzer oder
  `sudo`.

Ein Neustart des Relays beendet den Worker nicht, denn Worker laufen durch ihn
hindurch weiter; er beginnt nur die Versuche von vorn.

<a id="crash"></a>

## Ein Turn, der lief, als alles ausfiel

Ein geplanter Neustart wartet auf Turns, das betrifft also **Restart now**,
einen Absturz, ein Kill, einen Stromausfall oder einen Reboot.

Das Relay markiert einen Turn als laufend, bis sein Worker sich meldet. Hört
der Worker auf, sich zu melden, wartet das Relay sein Inaktivitätsfenster ab
(standardmäßig 10 Minuten, `processingTimeoutMs`; höchstens 45 Sekunden, wenn
überhaupt kein Worker verbunden ist) und stellt die Nachricht dann zurück in
die Queue. Die Nachricht wird erneut an einen neuen
Worker zugestellt, der die Provider-Session fortsetzt, sodass der Agent seine
frühere Konversation hat. Dateien, die der Agent schon geändert hat, bleiben
geändert.

- Eine Nachricht wird höchstens `maxRequeueRetries`-mal zurückgestellt
  (Standard 5). Dann schlägt sie fehl mit *Relay recovery limit reached … Send
  it again to retry.*
- Ein Turn, den der Agent nach einem Hintergrund-Task selbst gestartet hat,
  eine Fortsetzung, wird nicht zurückgestellt. Er wird verworfen, weil ein
  erneuter Lauf dem Agent seine eigene Benachrichtigung so übergeben würde, als
  wäre sie dein Prompt.
- Copilot behält eine fertige Antwort, die das Relay während
  des Neustarts nicht annehmen konnte, und bietet sie bis zu fünf Minuten lang
  erneut an, damit die Antwort nicht verloren geht und der Prompt nicht zweimal
  läuft. <kbd>Neu in 0.9.46</kbd> Das tut jetzt der Agent jedes Providers: Er behält die
  fertige Antwort und sendet sie erneut, bis das Relay sie annimmt, auch wenn
  das Relay sie wegen einer vollen Platte nicht speichern konnte, und der
  Prompt geht nicht zurück in die Queue.
- <kbd>Neu in 0.9.46</kbd> Eine Nachricht, deren Worker stehen blieb, nachdem ein Tool
  gestartet war, wird nicht zurückgestellt: Sie könnte außerhalb des Modells
  schon etwas geändert haben. Sie schlägt mit *may have run partly* (ist
  vielleicht teilweise gelaufen) fehl, damit du entscheidest, ob du sie erneut
  sendest. Eine Nachricht, deren Worker stehen blieb, bevor ein Tool gestartet
  war, wird wie oben zurückgestellt.
- <kbd>Neu in 0.9.46</kbd> Der Folge-Turn eines Hintergrund-Tasks wartet bis zu 30
  Minuten auf ein Relay, das weg ist, statt nach wenigen Sekunden verworfen zu
  werden.

Ein Worker, der den Neustart über weitergelaufen ist, behält seinen Turn: Er
meldet sich beim neuen Relay, und der Turn geht weiter.

<kbd>Neu in 0.9.20</kbd> In einer Plan-only-Session geht ein Turn, den ein Neustart
abgeschnitten hat, in *plan* weiter, außer dem Turn von **Approve plan** (Plan
genehmigen) selbst.

<a id="carry-on"></a>

### Einer unterbrochenen Session sagen, dass sie weitermachen soll <kbd>Neu in 0.9.13</kbd>

Einige Turns können nicht erneut laufen, weil der Agent die Nachricht schon
übernommen hatte: eine Nachricht, die du gesendet hast, während er arbeitete,
eine Fortsetzung oder ein Turn, der schon begonnen hatte, als sein Worker ohne
ihn zurückkam. Ein solcher Turn hört einfach auf, und der Agent erfährt nie,
dass er unterbrochen wurde.

Schalte [**After a relay restart, tell interrupted sessions to carry
on**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) (Nach einem Relay-Neustart unterbrochene Sessions weitermachen lassen) in **Settings → Relays** ein
(standardmäßig aus, eine Einstellung des Relays), und eine solche Session
bekommt eine Notiz vom Relay, sobald es zurück ist. Sie erscheint als kompakte
Zeile **relay** in der Konversation, und der Agent liest:

```text
Automatic message from OAR, not from the user: the relay restarted at 2026-10-20 14:05 UTC, and the turn you were working on was interrupted before it finished. Check where you were (the files you changed, the commands and background tasks you started) and carry on from there. Do not repeat steps that already completed; if the work was already done, say so briefly.
```

- Deine Nachricht wird nie erneut gesendet, und eine Session bekommt höchstens
  eine Notiz pro Neustart.
- Nichts wird gesendet an untätige Sessions, für Turns, die von selbst erneut
  laufen, an archivierte Konversationen oder während eine [Pause am
  Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) die Session hält (deren
  eigene Folgenachricht führt den Turn fort).
- Eine Nachricht, die du inzwischen eingereiht hast, geht zuerst; die Notiz
  wartet dahinter.
- Die Notiz startet den Agent der Session wie jede Nachricht. Es zählen Turns,
  die innerhalb von 30 Minuten nach dem Start des Relays abgebrochen wurden.

Ohne die Einstellung sende selbst eine kurze Nachricht wie „mach weiter“.

<a id="by-provider"></a>

## Nach Provider

Die Konversation und die Queue hält das Relay bei jedem Provider. Was der
Provider behält und wovon eine fortgesetzte Konversation also weitermacht,
unterscheidet sich. Konversationen mit OpenAI Image haben keinen Worker: Das
Relay ruft die Images API selbst auf, deshalb gilt nichts auf dieser Seite für
sie.

| | Was fortgesetzt wird | Wenn das nicht geht |
|---|---|---|
| GitHub Copilot und OpenAI | Die eigene Session der Copilot-Runtime, gefunden über die Session-ID der Konversation. Das Programm des Agents schließt sich nach 10 Minuten Leerlauf und öffnet sich bei der nächsten Nachricht wieder. | Eine Session, die die Runtime nicht kennt, wird neu angelegt. Jeder andere Fehler lässt den Turn fehlschlagen, und du kannst ihn erneut versuchen. |
| Claude | Die Claude-Code-Session, deren ID das Relay speichert und als fortzusetzende Session zurückgibt. Das Programm des Agents beendet sich nach 10 Minuten Leerlauf und startet bei der nächsten Nachricht erneut. | Der Turn schlägt mit dem Fehler *No conversation found with session ID* der Claude CLI fehl. OAR startet an ihrer Stelle keine leere Session. |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude: die Claude-Code-Session, abgelegt im eigenen Claude-Code-Ordner von DeepSeek auf dem Host des Relays (siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session)). Das Programm des Agents beendet sich nach 10 Minuten Leerlauf und startet bei der nächsten Nachricht erneut. | Wie Claude. |
| Claude Cloud | Die Cloud-Session bei Anthropic. Das Relay speichert ihre ID und wie weit es das Log der Session gelesen hat. Ein neuer Worker liest von dort weiter. Die Cloud-Session läuft weiter, während der Worker weg ist. | Der Turn wird aus dem Ereignis-Log verfolgt oder beantwortet, nie zweimal gesendet. |
| Cursor | Der Cursor-Agent, dessen ID das Relay speichert. | Ein neuer Agent wird angelegt, damit die Konversation nicht festhängt. |
| Grok | Die Grok-Session, geladen über die ID, die das Relay speichert, sofern die Grok CLI das Laden unterstützt. | Eine Notiz erscheint: *the previous Grok session could not be restored; this turn starts a fresh agent session without the earlier context.* |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/restarts-and-resume/">oar.sh/de/docs/sessions/restarts-and-resume/</a>. Änderungen hier werden überschrieben.</sub>
