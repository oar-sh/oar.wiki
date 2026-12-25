<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Pipelines) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Eine Pipeline ist eine Arbeit in festen Schritten, die das Relay für dich
ausführt: Ein Agent entwirft, ein Skript rendert, ein zweiter Agent prüft, du
gibst frei, ein HTTP-Aufruf veröffentlicht. Du baust sie einmal im Browser,
als Graph oder als Text, und das Relay führt sie von Hand, nach Zeitplan, über
einen Webhook oder bei einem Relay-Ereignis aus und hebt jeden Lauf, jeden
Schritt und jeden Versuch auf. Agents lesen, ändern und starten Pipelines mit
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#pipelines), wenn du
es erlaubst.

Diese Seite ist die Anleitung für dich als Nutzer. Die vollständige Referenz,
mit jedem Segmenttyp, jeder Eigenschaft, jeder Grenze und zwei ausgearbeiteten
Beispielen, ist die
[Pipelines-Anleitung im Repository](https://github.com/oar-sh/oar/blob/v0.9.48/docs/pipelines.md).

<a id="concepts"></a>

## Was eine Pipeline ist

- **Pipeline**: eine benannte Datei, mit jeder Revision gespeichert. Ihr
  *Key* ist ihr Kurzname, etwa `nightly-report`. Eine Pipeline ist ein
  **Entwurf** oder **aktiv**: Ein Entwurf darf noch Probleme haben und läuft
  nie; eine aktive Pipeline hat keine und läuft, wenn etwas sie startet.
- **Segment**: ein Teil der Arbeit, mit einem Typ: `agent`, `check`,
  `script`, `image`, `audio` <kbd>Neu in 0.9.46</kbd>, `owner_gate`, `branch`, `http`, `fanout`, `join`,
  `pipeline` (führt eine andere Pipeline aus), `wait_control` (wartet auf
  einen Schalter), `resources` (liest, was das Relay frei hat) oder `pick`
  (wählt einen seiner Eingänge).
- **Port**: ein benannter, typisierter Wert, den ein Segment nimmt oder
  liefert: Text, eine Zahl, JSON, eine Datei, ein Bild, eine Liste und mehr.
  Eine *Verbindung* führt einen Eingang zu einem Eingang der Pipeline oder zum
  Ausgang eines anderen Segments.
- **Route**: ein Sprung nach einer Entscheidung: die Bedingung eines Branch,
  die Option, die du an einem Gate wählst, oder wohin ein gescheiterter
  Schritt geht. Eine Route zurück zu einem früheren Segment führt es mit
  Feedback erneut aus.
- **Lauf**: ein Durchgang durch die Pipeline, je Pipeline nummeriert. Ein
  Lauf behält die Revision, mit der er gestartet ist; eine Änderung an der
  Datei berührt Läufe nicht, die schon unterwegs sind.
- **Schritt**: die Arbeit eines Segments in einem Lauf. Jeder Anlauf ist ein
  *Versuch*; frühere Versuche bleiben festgehalten.
- **Executor**: wer einen Agent- oder Check-Schritt erledigt: eine neue
  Session je Schritt, eine Session für den ganzen Lauf, eine Session, die die
  Pipeline behält, oder eine deiner bestehenden Sessions.

**Ressourcen, Auswahl und die GPU-Queue.** Ein `resources`-Schritt liest, was
dieses Relay gerade frei hat (Arbeitsspeicher, CPUs, die Last der letzten
Minute, freien Plattenplatz unter einem Pfad, den GPU-Platz und seine Queue),
und kann Mindestwerte prüfen, mit `enough` und `why` als Ausgängen. Ein
`pick` wählt einen von mehreren Kandidaten nach einer `where`-Bedingung,
`order_by` und `prefer`; jeder Eingang ist optional, darum laufen dort Zweige
wieder zusammen, und er ist auch dann erfolgreich, mit `none`, wenn nichts
übrig bleibt. Schritte, die die GPU brauchen, warten in einer Queue je Relay:
Ein Skript-Segment mit `needs: [gpu]` wartet auf den einen GPU-Platz des
Relays, der Reihe nach über Pipelines und Läufe hinweg, auch über einen
Neustart, und zeigt beim Warten *waiting for GPU (2nd in line)*.

<a id="view"></a>

## Die Pipelines-Ansicht

**🔀 Pipelines** im Header oder im Menü **︙** öffnet die Liste der Pipelines
dieses Relays: jede mit ihrem Zustand (*draft*, *active* oder *active ·
paused*), Revision, Problemen, wann sie sich geändert hat, ihrem letzten Lauf
(*last run succeeded …*), wie viele Läufe warten, und *queue full (N)*, wenn
die Queue voll ist. Eine Pipeline mit Schaltern zeigt sie unter ihrer Zeile.
**+ New pipeline** (Neue Pipeline) fragt nach Key und Titel und legt einen
leeren Entwurf an. Eine Adresse mit `?pipeline=<key>` öffnet eine Pipeline,
`?pipeline=<key>&run=<run id>` einen ihrer Läufe.

<a id="editor"></a>

## Der Editor

Eine geöffnete Pipeline hat sechs Tabs:

- **Canvas** (Zeichenfläche): die Segmente als Graph. Die **Palette** darüber
  hat einen Eintrag je Segmenttyp, jeder mit Symbol und einem Tooltip, der
  sagt, was er tut: Tippe einen an, um ein Segment hinzuzufügen, oder zieh ihn
  auf die Zeichenfläche. Zieh eine Verbindung von einem Ausgangs-Port zu einem
  Eingangs-Port; eine Verbindung, die die Pipeline nicht annehmen kann, wird
  mit dem Grund abgelehnt (*Not wired: …*). Wähle ein Segment, um es im
  **Eigenschaftenbereich** neben der Zeichenfläche zu bearbeiten, der unter
  jeder Beschriftung einen kurzen Hilfetext zeigt. **Delete** oder
  **Backspace** entfernt die gewählte Verbindung oder das gewählte Segment.
- **Text**: die Datei selbst, beim Tippen geprüft, jeder Fehler und jedes
  Problem an seiner Zeile markiert. Solange der Text Fehler hat, ist die
  Zeichenfläche schreibgeschützt, bis er sich wieder lesen lässt.
- **Scripts** (Skripte) <kbd>Neu in 0.9.46</kbd>: die eigenen Skripte der Pipeline;
  siehe [Der Tab Scripts](#scripts-tab).
- **History** (Verlauf): jede Revision mit ihrem Diff und wer sie gemacht hat,
  und **Revert to revision N** (Auf Revision N zurücksetzen).
- **Triggers** (Auslöser): die Zeitpläne, die Webhooks mit ihren Secrets und
  die Auslöser, die ignoriert wurden.
- **Runs** (Läufe): die Läufe der Pipeline; siehe [Läufe verfolgen](#runs).

<kbd>Neu in 0.9.47</kbd> Linien auf der Zeichenfläche halten Abstand zu den Karten: ein
sanfter Bogen, wo das passt, sonst rechtwinklig um sie herum, und auf dem
letzten Stück gerade in die Karte. **Arrange** (Anordnen) neben den
Zoom-Knöpfen legt alle Segmente neu in Spalten aus, von den Eingaben links an;
**Save** behält das. Eine Pipeline ohne Positionen, neu oder als Text
importiert, wird beim Öffnen angeordnet; Positionen, die du gesetzt hast,
bleiben, bis du **Arrange** drückst. In sehr großen oder vollen Layouts kann
noch eine Linie eine Karte kreuzen; **Arrange** behebt das.

<kbd>Neu in 0.9.48</kbd> Jeder Druck auf **Arrange** gibt ein anderes kompaktes Layout.
**Arrange+** daneben nimmt mehr Platz und legt die Segmente so, dass die
Linien als einfache Bögen laufen können, ohne Karte im Weg. Es kann nicht
immer jede Linie freimachen (im Kreis verdrahtete Segmente, viele Linien zu
einem Segment, Hunderte von Segmenten), nimmt aber nie eine Anordnung, bei der
mehr Linien eine Karte im Weg haben als jetzt. Drück beide ein paar Mal, um
das Layout zu finden, das sich am leichtesten lesen lässt.

Der Kasten **Executor** im Eigenschaftenbereich legt fest, wer die Agent- und
Check-Schritte erledigt, für die ganze Pipeline oder ein Segment: seine Art
(*temporary*, *spawned* oder *permanent*), das Relay und Provider, Modell,
Effort und Modus aus denselben Listen wie **New Chat** (Neuer Chat). Die Wahl
eines Providers leert ein Modell oder einen Effort, den er nicht anbietet; ein
Wert aus der Datei, den die Listen nicht haben, bleibt und ist als nicht
verfügbar markiert. Nenne ein Modell: Ein Schritt, dessen Executor keins nennt, scheitert, ohne eine Session
anzulegen. Auch der Arbeitsordner (`cwd`) steht hier; mit Platzhaltern darin
muss er im [Pipeline-Ordner](#folder) liegen.

**Save** (Speichern) hält deine Änderung als neue Revision fest. **Make
active** und **Make draft** (Aktiv schalten / Zum Entwurf machen) wechseln
den Zustand; nur eine Pipeline ohne Probleme kann aktiv sein. Hat zwischendurch
jemand gespeichert, bietet der Editor **Load theirs (drop mine)** (Deren Stand
laden, meinen verwerfen) oder **Keep mine** (Meine behalten). Der Abschnitt
**Controls** (Schalter) im Eigenschaftenbereich fügt [Schalter](#controls)
hinzu, benennt sie um und entfernt sie, und sein Feld **Use** (Verwendung)
hält eine Zeile für Agents: wann die Pipeline laufen soll und mit welchen
Eingängen.

**Auf dem hochkant gehaltenen Handy** (einem Bildschirm bis 600 Pixel Breite)
ist der Editor schreibgeschützt: Du kannst die Zeichenfläche, den Text und den
Verlauf ansehen, und **Run…** (Ausführen…) und die Schalter funktionieren
weiter. **+ New pipeline** ist ausgeblendet, und die Liste sagt *To create or
edit a pipeline, turn your phone sideways or use a wider screen.* Ein quer
gehaltenes Handy kann anlegen und bearbeiten. Der Tab Runs zeigt die
Liste, dann den Lauf mit seinen Schritten, dann das Detail des Schritts, ohne
Zeichenfläche, und die Buttons eines angehaltenen Laufs nehmen die volle
Breite ein.

<a id="file"></a>

## Die Datei in Kürze

Eine Pipeline ist eine Markdown-Datei: ein Header zwischen zwei `---`-Zeilen
in einer kleinen, strengen Teilmenge von YAML, der die Segmente, ihre
Verbindungen und Einstellungen nennt, dann je Segment ein `##`-Abschnitt mit
seinem Prompt.

```markdown
---
pipeline: nightly-report
title: Nightly report from the build log
version: 1
use: Run after the nightly build; give the log as inputs.log.
executor:
  kind: temporary
  provider: claude
  model: claude-sonnet-5-5
inputs:
  - name: log
    type: text
segments:
  draft:
    type: agent
    inputs: { log: inputs.log }
    outputs:
      - name: report
        type: text
    timeout_minutes: 30
  review:
    type: check
    inputs: { report: draft.report }
    executor_must_differ_from: draft
    timeout_minutes: 20
    failure: { then: draft }
  approve:
    type: owner_gate
    inputs: { report: draft.report }
    options: [Send, Drop]
    on: { Send: post }
  post:
    type: http
    method: POST
    url: https://reports.example.com/api/nightly
    headers:
      authorization: "Bearer {{ secret.REPORT_TOKEN }}"
    body: { text: "{{ draft.report }}" }
---
Writes the nightly report and has a second agent check it.

## draft
Summarise the build log below for the team: what failed, what is new, in
at most ten lines.

## review
Check that the report matches the log and leaves nothing that failed out.

## approve
Send the nightly report?
```

- `{{ inputs.<port> }}`, `{{ <segment>.<port> }}`, `{{ run.id }}` und
  `{{ run.marker }}` (etwa `nightly-report#12`) werden beim Start eines
  Schritts gefüllt. `{{ secret.NAME }}` funktioniert nur in `url`, `headers`
  und `body` eines http-Segments; Secrets legst du unter **⚙️ Settings →
  Security → Secrets** (Einstellungen → Sicherheit → Secrets) an, und der Wert
  eines Secrets wird überall, wo er erscheinen würde, durch `[secret NAME]`
  ersetzt. <kbd>Neu in 0.9.47</kbd> Jedes Secret kann dort eine eigene Beschreibung
  tragen, etwa für welchen Bot oder welche Plattform es ist; sie gehört nicht
  zum Wert.
- Ein Agent- oder Check-Schritt meldet sein Ergebnis mit `relay_tool`
  `step_result`; das Relay prüft es gegen die Ausgangs-Ports. Ein Turn, der
  ohne Ergebnis endet, lässt den Schritt weiterlaufen, also gib Agent- und
  Check-Segmenten ein `timeout_minutes`.
- Ein Check antwortet `{ "ok": true or false, "findings": [...] }`. Nicht ok
  lässt den Versuch scheitern, und `failure: { then: draft }` schickt die
  Arbeit mit den Befunden als Feedback zurück an `draft`.
- <kbd>Neu in 0.9.47</kbd> `failure: { skip: true }` lässt einen Lauf über einen
  gescheiterten Schritt hinweg weitergehen: Sind seine Wiederholungen
  aufgebraucht, endet der Schritt als *skipped after failure*, statt den Lauf
  anzuhalten. Er behält seinen Fehler, und seine Ausgänge fehlen, also werden
  Schritte, die sie brauchen, ebenfalls übersprungen, und ein Eingang mit
  `required: false` läuft ohne den Wert. Es lässt sich nicht mit `then`
  kombinieren. Manche Fehlschläge halten den Lauf weiterhin an, etwa ein
  Abbruch, ein gestoppter Kind-Lauf, ein Verlust durch Neustart oder ein
  Limit. Der Kopf des Laufs, `read_run` und `run_pipeline` mit
  `wait_seconds` zählen solche Schritte (`skippedAfterFailure`).
- Ein Gate legt eine Karte in deinen Posteingang; die Option, die du wählst,
  entscheidet, wie der Lauf weitergeht. Im Beispiel hat **Drop** keine Route,
  also wird `post` ausgelassen und der Lauf endet, ohne dass etwas gesendet
  wurde.
- Eine Datei, die sich nicht lesen lässt, wird abgelehnt und nicht
  gespeichert. Eine Datei mit *Problemen*, etwa einer Verbindung zu einem
  Port, den es nicht gibt, lässt sich als Entwurf speichern, aber nicht aktiv
  schalten. Jedes Problem nennt seine Zeile.

<a id="running"></a>

## Eine Pipeline ausführen

**Run…** im Editor öffnet ein Formular mit einem Feld je Eingang der
Pipeline, einem Standardwert als Platzhalter und **Start run** (Lauf
starten). Die Zeile darunter sagt, ob der Lauf gestartet ist, in der Queue
wartet oder übersprungen wurde, und warum. Dein eigenes **Run…** startet eine
aktive Pipeline immer.

Andere Wege, einen Lauf zu starten, sind Einträge unter `triggers:` in der
Datei:

- **Zeitplan**: zu einer Zeit mit Zeitzone, und wieder alle 5 bis 10.080
  Minuten. Eine Zeit, die verpasst wurde, während das Relay aus war, feuert
  einmal, sobald es wieder läuft.
- **Webhook**: Gib im Tab **Triggers** einen Hook-Namen ein und drück **Make
  hook** (Hook anlegen). Das Secret wird einmal gezeigt; sichere es und drück
  **Done, I kept it** (Erledigt, ich habe es gesichert). Ein anderes Programm
  startet dann einen Lauf mit einem `POST` an die Adresse, die der Tab zeigt,
  das Secret im Header `X-OAR-Hook-Secret`. **New secret** (Neues Secret)
  ersetzt es, **Delete…** (Löschen…) beendet den Hook.
- **Ereignis**: ein Relay-Ereignis, etwa das `turn_end` einer Session oder
  eine Slice eines Projekts, die nach `verified` gewechselt ist. <kbd>Neu in 0.9.48</kbd>
  Auch `session_idle_stopped`, wenn das Relay [den Worker einer Session im
  Leerlauf stoppt](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#idle-stop) (sein Detail
  nennt die Session, ihren Provider, Modell, Ordner, Projekt und Slice und die
  Minuten im Leerlauf), und `bot_message_received`, eine Nachricht oder ein
  Button-Druck aus einem verknüpften [Telegram-Chat](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29),
  gefiltert mit `bot` und `session`. Ereignisse
  können keine Schleife bilden: Eine Pipeline wird nicht von ihren eigenen
  Änderungen gestartet, und eine Kette von Pipelines, die Ereignisse starten,
  endet nach 3.

Die Einstellungen unter `run:` sagen, wie sich Läufe einreihen: `parallel`
(Standard 1) Läufe gleichzeitig, `queue_cap` (Standard 10) Läufe dürfen
warten, und `max_steps` (1–16, Standard 4) Schritte eines Laufs arbeiten
gleichzeitig. Ein Auslöser, der keinen Lauf starten kann, hält trotzdem einen
als **übersprungen** fest, mit dem Grund: ein Entwurf, pausiert, Eingänge,
die nicht passen, oder eine volle Queue.

**Autostart.** Mit `run.autostart: false` warten Läufe aus Zeitplänen,
Webhooks, Ereignissen und von Agents in der Queue, *waiting for a manual
start*; die Liste der Läufe markiert sie mit *waits for Start*. Dein eigenes
**Run…** startet immer.

<a id="grant"></a>

### Die Ausführungsfreigabe

Ein Agent darf Pipelines und Läufe lesen, ohne zu fragen. Um eine bestehende
Pipeline auszuführen oder zu steuern, braucht er eine Freigabe für diese
Pipeline, und eine Karte in seinem Turn fragt dich, mit der engsten Stufe,
die der Aufruf braucht:

- Eine **Ausführungsfreigabe** deckt `run_pipeline` und `control_run`. Ihre
  Karte lautet *Allow this agent ("…") to run and control the pipeline "…"
  on …?* Sie lässt die Pipeline, wie sie ist: Hat die Pipeline
  Skript-Segmente, sagt die Karte, dass sie deren Befehle so ausführt, wie sie
  sind, und den Agent sie nicht ändern lässt.
- Eine **Bearbeitungsfreigabe**, auf der Karte *… to edit, run and control
  …*, lässt den Agent die Pipeline außerdem ändern, löschen und zurücksetzen,
  Skript-Befehle eingeschlossen. <kbd>Neu in 0.9.46</kbd> Sie deckt auch die eigenen
  Skripte der Pipeline: Der Agent kann sie anlegen, ändern, umbenennen,
  zurücksetzen und löschen, ohne erneut zu fragen, und die Karte sagt das.

Die Antworten sind **Allow once** (Einmal erlauben), **Allow for this
session** (Für diese Session erlauben) und **No** (Nein); eine Freigabe endet
mit der Session des Agents. Eine neue Pipeline anzulegen braucht das
Agent-Recht **Create pipelines** (Pipelines anlegen) unter **⚙️ Settings →
Relays → Agent rights** (Einstellungen → Relays → Agent-Rechte), mit **Ask**
(Fragen) oder **Always allow** (Immer erlauben); die Session, die eine
Pipeline angelegt hat, darf sie bearbeiten, ausführen und steuern, bis diese Session endet. Ein Agent, der eine Pipeline speichert, die andere Pipelines aufruft,
braucht außerdem für jede davon eine Ausführungsfreigabe. Eine Pipeline mit
einem [Projekt](#project) zu verknüpfen (`project:` hinzufügen oder ändern)
braucht außerdem das Agent-Recht, Slices zu planen, **Plan milestones and
slices** (Meilensteine und Slices planen).

<a id="agents-may-run"></a>

### Agents dürfen ausführen und steuern <kbd>Neu in 0.9.46</kbd>

**Agents may run and control** (Agents dürfen ausführen und steuern) ist ein
Schalter auf der Seite einer Pipeline, unter ihrem Titel, standardmäßig aus.
Ist er an, führen Agents die Pipeline aus und steuern ihre Läufe ohne Karte
und ohne Freigabe: jeder Agent auf diesem Relay und die Agents gekoppelter
Relays, deren Kopplung die Berechtigung *prompt* oder *full* hat.

<a href="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-agents-may-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47" alt="Eine aktive Pipeline, Benchmark report, offen in OARs Pipeline-Editor: unter ihrem Titel ist der Schalter Agents may run and control an, mit der Zeile, die erklärt, was er bewirkt, und dem Hinweis It has script segments (collect, render): agents run its commands as they are; darunter die Arbeitsfläche mit ihren drei Segmenten collect, render und review und dem Kasten Pipeline inputs"></picture></a>

- Ändern, Löschen und Zurücksetzen brauchen weiterhin eine
  Bearbeitungsfreigabe; Lesen bleibt frei.
- Hat die Pipeline Skript-Segmente, sagt die Seite das: Agents führen deren
  Befehle dann so aus, wie sie sind.
- Nur du setzt den Schalter, im Browser; kein Agent kann das, und kein Feld
  in der Datei der Pipeline.
- Ändert, löscht oder setzt ein Agent die Pipeline zurück, oder eine
  Pipeline, die sie auf diesem Relay aufruft, geht der Schalter aus, und die
  Seite sagt, welche Session das wann getan hat. Deine eigenen Änderungen
  lassen ihn an.
- Der Schalter gibt keine neuen Rechte an den Pipelines, die sie aufruft: Ein
  Aufruf auf einem gekoppelten Relay wird weiterhin bei jedem Lauf von jenem
  Relay geprüft.
- `list_pipelines` und `read_pipeline` zeigen ihn als `agentsMayRun`.

<a id="runs"></a>

## Läufe verfolgen

Der Tab **Runs** listet die Läufe der Pipeline, die neuesten zuerst, mit
**Load older runs** (Ältere Läufe laden) am Ende. Jede Zeile zeigt *Run n*,
seinen Zustand (*queued*, *running*, *held*, *ok*, *failed*, *cancelled* oder
*skipped*), wie er gestartet wurde, wann, wie lange er gedauert hat, seine
Revision, und warum er anhält, wartet oder gescheitert ist.

Öffne einen Lauf, um ihn auf der Zeichenfläche zu sehen, gezeichnet als die
Revision, die er ausführt: Jedes Segment zeigt Zustand und Versuch seines
Schritts. Laufende Schritte haben einen farbigen Rahmen, erfolgreiche einen
grünen, gescheiterte einen roten; wartende einen gestrichelten Rahmen;
übersprungene und abgebrochene sind abgeblendet; ein angehaltener Schritt hat
einen Warnrahmen, und ein Gate, das auf dich wartet, leuchtet. Der Kopf des
Laufs sagt, welche Revision er ausführt, wann er begann und endete, warum er
wartet, seinen Fehler und seine Eingänge. **← Runs** (← Läufe) führt zurück
zur Liste.

Wähle ein Segment oder einen Schritt in der Liste neben der Zeichenfläche für
sein Detail: den Versuch, das Fan-out-Element, das gekoppelte Relay, auf dem
er lief, die Route, die er nahm, worauf er wartet, seinen Fehler, das Feedback
für den nächsten Versuch und seine Ein- und Ausgänge. **Refused N×** (N×
abgelehnt) listet die Ergebnisse, die sein Agent geschickt hat und die nicht zu
den Ausgängen passten. **Open session** (Session öffnen) öffnet die Session
des Schritts; **Log** zeigt die letzten 80 Zeilen des Logs eines Skripts und
folgt einem laufenden Schritt. Eine Session, die an einem Schritt arbeitet,
zeigt in ihrem Header einen Chip (*Started by pipeline K for run n, step s*),
der die Pipeline öffnet.

**Die Pipeline-Pille.** Solange eine Session einen Schritt eines Laufs hält,
der noch nicht geendet hat, nennt eine Pille die Pipeline, für die sie
arbeitet: in ihrer Zeile in der Konversationsliste, mit *+N*, wenn sie für
mehr arbeitet, und als erster der Chips in ihrem Header. Ein Tippen auf die
Pille öffnet diesen Lauf.

**Der Aufrufbaum.** Ein Lauf, der andere Pipelines aufruft oder aufgerufen
wurde, zeigt seinen **Call tree** (Aufrufbaum), jeden Lauf als Link mit seinem
Zustand; Zeile und Kopf eines untergeordneten Laufs nennen den Lauf, der ihn
aufgerufen hat, und das Detail eines pipeline-Schritts hat **Open child run**
(Untergeordneten Lauf öffnen).

<a id="holds"></a>

### Halte und wie du sie beantwortest

Ein Lauf *hält an*, wenn er dich braucht: Ein Gate wartet auf deine Wahl, ein
Schritt ist nach seinen Wiederholungen und Rücksendungen gescheitert, ein
Branch ist 20-mal zurückgesprungen, oder ein [Bild-Schritt](#images) würde
eine Grenze überschreiten. Eine Karte geht dann an die Session des Schritts
oder an die Konversation, die den Lauf gestartet hat. Ein Lauf ohne beides,
einer, den du mit **Run…** gestartet hast, oder einer, den ein Zeitplan, ein
Webhook oder ein Ereignis gestartet hat, legt seine Karte als *Not in a
session* in den Posteingang. Ein Halt, der ohne Karte wartet, bekommt seine
Karte einmal, wenn das Relay startet.

- Die Karte eines Gates fragt *Pipeline \<key\>, run \<n\>: \<segment\> — …*
  mit den Eingängen des Gates und seinen Optionen; ihre Details listen jeden
  Bild-Eingang mit einem Link zu seiner Datei. Anderer Text, den du tippst,
  kommt in die Notiz des Gates, und die Karte fragt erneut.
- Die Karte eines gescheiterten Schritts bietet **Retry \<segment\>**
  (\<segment\> erneut versuchen), **Send back to \<segment\>** (Zurück an
  \<segment\>) für die Segmente davor und **Stop run** (Lauf stoppen).
- Ein Fan-out-Element, das keine Versuche mehr hat, hält den Lauf an wie ein
  gescheiterter Schritt: Seine Karte bietet **Retry this item** (dieses
  Element erneut versuchen), **Drop this item and go on** (dieses Element
  verwerfen und weitermachen) und **Stop run**.
- Nach 20 Sprüngen zurück durch Branch-Regeln: **Continue (20 more)**
  (Weiter, 20 weitere) oder **Stop run**.

Dieselbe Frage erscheint im Kopf des geöffneten Laufs im Tab Runs, *Held: …
Answer here or on its card in the Inbox.*, mit denselben Buttons und einem
Feld für eine getippte Antwort. Antworte an einer der beiden Stellen: Die
andere schließt sich, und eine zweite Antwort wird mit *This was answered
already* abgelehnt. Eine geschlossene Karte beendet den Lauf nicht; er hält
weiter an, bis du in der Laufansicht antwortest. Nur du beantwortest Halte;
Agents und gekoppelte Relays wirken mit `control_run` auf Läufe.

Außer zum Antworten zeigt der Tab Runs Läufe nur an. Pausieren, Fortsetzen,
Abbrechen, Stoppen, einen Schritt wiederholen, Arbeit zurückschicken oder ein
Fan-out-Element wiederholen und verwerfen erledigt ein Agent mit
`control_run`.
Wenn ein Agent ein Element mit `control_run` wiederholt oder verwirft, ist das
seine eigene Steuerung, nicht die Antwort auf den Halt.

<a id="controls"></a>

## Schalter

Eine Pipeline kann unter `controls:` in ihrem Header Schalter deklarieren,
jeder an oder aus, etwa ein *Wartungsfenster*. Ihre Werte liegen auf dem
Relay, nicht in der Datei, darum erzeugt das Umlegen keine neue Revision.

- Jeder Schalter, auch ein umbenannter, steht zunächst auf aus, bis ihn jemand
  einschaltet; ein `default:` in der Datei schaltet ihn nicht ein.
- Die Pipelines-Liste zeigt sie unter der Zeile der Pipeline, die geöffnete
  Pipeline unter ihrem Titel. Ein Tippen legt einen um; lehnt das Relay ab,
  springt er zurück, und eine kurze Notiz sagt warum. Jedes Umlegen wird im
  Verlauf der Pipeline festgehalten.
- Ein Segment liest einen Schalter als Eingang `controls.<key>`, wenn sein
  Schritt startet. Ein `wait_control`-Segment hält den Lauf an, bis der
  Schalter den Wert hat, auf den es wartet; Umlegen lässt den Lauf sofort
  weiter.
- Ein Agent legt Schalter mit `control_run` und `controls` um, mit seiner
  Ausführungsfreigabe.

<a id="paired"></a>

## Schritte auf einem gekoppelten Relay

Ein Executor mit `relay:` lässt seine Session auf einem
[gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) laufen, und ein
Skript-Segment mit `relay:` führt sein Programm dort aus. Beides braucht hier
die Berechtigung *Full* der Kopplung. Ein Skript dort braucht *Full* in beide
Richtungen: Die Berechtigung jenes Relays für dieses muss ebenfalls *Full*
sein, und sein Besitzer kreuzt in der Zeile dieses Relays unter **⚙️ Settings
→ Relays** (Einstellungen → Relays) **run pipeline scripts for it**
(Pipeline-Skripte dafür ausführen) an. Bevor ein Agent- oder
Check-Schritt hier startet, werden seine Datei-Eingänge vom anderen Relay
hierher kopiert, höchstens 2 GiB je Datei und gegen ihren Hash geprüft.

<a id="remote-call"></a>

### Dort eine Pipeline aufrufen

Ein `pipeline`-Segment mit `relay:` führt eine Pipeline jenes gekoppelten
Relays aus und übernimmt ihre Ausgänge:

```yaml
resize:
  type: pipeline
  pipeline: resize-photos
  relay: relay-b
  inputs: { folder: inputs.folder }
  offline: skip
  timeout_minutes: 60
```

- Es geht den Weg von Skripten dort: Berechtigung *Full* in beide Richtungen
  und **run pipeline scripts for it** dort in der Zeile dieses Relays unter
  **⚙️ Settings → Relays** angekreuzt, bei jedem Aufruf geprüft.
- Der untergeordnete Lauf ist ein Lauf jenes Relays: Sein Autostart, seine
  Queue, seine Halte und Karten bleiben dort, und der Schritt hier wartet mit
  dem Grund (*waiting for start on relay "…"*, *held on relay "…": …*). Seine
  Ausgänge kommen zurück, wenn er erfolgreich ist.
- Das Timeout des Schritts, ein Abbruch und das Ende des Laufs brechen den
  untergeordneten Lauf dort ab; ein Abbruch, den jenes Relay gerade nicht
  annehmen kann, wird gesendet, sobald es wieder antwortet, auch nach einem
  Neustart hier, bis zu 24 Stunden lang.
- Aufrufebenen zählen über Relays hinweg: drei Ebenen insgesamt, und keine
  Pipeline, die schon unter den aufrufenden Läufen ist.

<a id="offline"></a>

### Wenn das andere Relay offline ist

`offline: fail`, der Standard, lässt einen Schritt scheitern, dessen Relay
beim Start nicht antwortet (seine Wiederholungen gelten). `offline: skip`
beendet den Schritt stattdessen als **übersprungen**, ohne Wiederholung, ohne
Halt und ohne Karte; die Schritte, die seine Ausgänge brauchen, werden
ebenfalls übersprungen. Ein Lauf-Ausgang, der direkt aus einem solchen Schritt
gelesen wird, fehlt dann in den Ausgängen des Laufs, auch ein Pflicht-Ausgang,
statt den Lauf scheitern zu lassen; ein Pflicht-Ausgang des Laufs, der aus
einem Schritt gelesen wird, der übersprungen wurde, weil er jenen Schritt
brauchte, lässt den Lauf weiterhin scheitern, also deklariere einen solchen
Ausgang mit `required: false`.
Während ein Skript läuft, wird der Schritt erst
übersprungen, wenn die Kopplung offline zeigt oder ihre Prüfungen 90 Sekunden
lang gescheitert sind. Eine Ablehnung durch jenes Relay, etwa eine
Berechtigung unter *Full*, lässt den Schritt weiterhin scheitern.

Eine Branch-Regel kann auch vorher fragen: `if: "relay relay-b online"` (oder
`offline`) gilt, solange jenes Relay antwortet.

<a id="images"></a>

## Bild-Schritte

Ein `image`-Segment schickt seinen Prompt an eine Bild-Session (ein Executor
mit Provider `openai` und einem gpt-image- oder dall-e-Modell) und liefert die
Bilder, die der Turn erzeugt hat, als seine Ausgänge. `preset`, `size`,
`quality` und `count` sind die Bildoptionen des Turns, wie in einem Bild-Chat.
Bild-Eingänge (PNG, JPEG oder WebP) gehen mit, damit das Modell sie bearbeitet
oder von ihnen ausgeht, höchstens 4 je Schritt.

Grenzen, in dieser Reihenfolge:

1. Das tägliche Bildlimit des Relays aus den Bildeinstellungen: Ein Schritt,
   der es überschreiten würde, scheitert mit dem Text des Limits, ohne Karte.
2. Die eigenen Grenzen der Pipeline unter `limits:`: `images_per_run` und
   `image_spend_per_day_usd`. Ein Schritt, der eine davon überschreiten
   würde, hält den Lauf mit einer Karte an: **Allow N more images for this
   run** (N weitere Bilder für diesen Lauf erlauben), **Raise the pipeline
   limit to M images** (Pipeline-Limit auf M Bilder anheben; eine neue
   Revision für spätere Läufe) oder **Stop run**; das Ausgabenlimit bietet
   dasselbe in Dollar. **Allow** und **Raise** zählen nur, wenn du auf der
   eigenen Seite dieses Relays antwortest; **Stop run** zählt von überall.

Ein Bild-Schritt läuft nur auf diesem Relay; einer auf einem gekoppelten
Relay scheitert.

<a id="audio"></a>

## Audio-Schritte <kbd>Neu in 0.9.46</kbd>

Ein `audio`-Segment spricht seinen Prompt mit der Realtime API von OpenAI, mit
dem OpenAI-Key des Relays, und gibt den Clip als Datei weiter.

```yaml
narrate:
  type: audio
  outputs: [{ name: clip, type: audio }, { name: transcript, type: text }]
  voice: marin
  instructions: Warm and calm, a little slower than usual.
```

- Der Prompt sind die Worte, höchstens 4.096 Zeichen; teil längeren Text mit
  einem Fan-out auf. Eine Stimme je Schritt: Ein Dialog ist ein Fan-out von
  Audio-Schritten und ein Skript-Schritt, der die Clips zusammenfügt.
- `model` ist standardmäßig `gpt-realtime-2.1-mini`, das Modell, das OpenAI
  anstelle der Modelle seines Sprach-Endpunkts nennt, die am 2027-01-06
  abgeschaltet werden. `voice` (Standard `marin`), `instructions` (Ton,
  Gefühl, Tempo) und `speed` (0,25 bis 1,5, Standard 1; 1,1 ist etwas
  schneller).
- `format` ist `wav` (Standard) oder `pcm` (rohes Audio ohne Header). Für MP3
  oder andere Formate wandle in einem Skript-Schritt um.
- Ein `text`-Ausgang namens `transcript` bekommt, was das Modell nach eigener
  Aussage gesprochen hat. OpenAI warnt, dass die Sprache nicht Wort für Wort
  zum Text passen muss.
- Jeder Clip wird mit dem Verbrauch gebucht, den OpenAI meldet, gegen das
  eigene **Daily audio cap (USD)** (Tageslimit für Audio, USD) des Relays unter
  **⚙️ Settings → Providers → OpenAI** (Einstellungen → Provider → OpenAI),
  standardmäßig USD 2, mit **Allow past the cap for today** (Heute über das
  Limit hinaus erlauben). Ein Schritt über
  dem Limit scheitert mit `OPENAI_AUDIO_DAILY_CAP_REACHED`, und seine
  Fehlerregel gilt. `limits: audio_per_run` der Pipeline hält einen Lauf mit
  derselben Karte an wie `images_per_run`. Die Zähler eines Laufs summieren
  sein Audio: `audio: { clips, seconds, usd }`.
- Keine Musik: Die Realtime API erzeugt nur Sprache. Lokale Audiomodelle
  laufen als Skript-Schritte.

<kbd>Neu in 0.9.46</kbd> Dateien werden an ihren Bytes als MP3, AAC, OGG, FLAC, WAV,
WebM/Matroska und reiner Text erkannt, sodass Audio-Ports mit einer
`mime`-Grenze nicht mehr mit `file_unmeasured` scheitern. Die Länge von WAV-,
FLAC-, MP3-, OGG- und WebM-Dateien wird aus ihren Headern gelesen, und
`maxSeconds` wird gegen sie geprüft statt gegen die behauptete Länge.

<a id="scripts"></a>

## Die eigenen Skripte einer Pipeline <kbd>Neu in 0.9.46</kbd>

Eine Pipeline kann ihre Skripte selbst halten, statt sich auf Dateien auf der
Platte des Relays zu verlassen. Ein Skript-Segment nennt dann eines mit
`script` statt `command`:

```yaml
render:
  type: script
  script: render_sheet.py
  args: [--ref, "{{ inputs.ref }}", --out, sheet.png]
  needs: [gpu]
  outputs:
    - name: sheet
      type: image
```

- Ein Skript ist ein Name und sein Code, mit eigenen Revisionen, getrennt vom
  Text der Pipeline: Ein Skript zu speichern macht keine neue
  Pipeline-Revision; nur ein Umbenennen tut das, weil es das Skript auch in
  den Segmenten umbenennt. Eine Pipeline hat höchstens 50 Skripte, jedes
  höchstens 256 KB Text.
- Ein Name hat höchstens 64 Zeichen: Buchstaben, Ziffern, `_` und `-`, mit
  Punkten dazwischen, etwa `render_sheet.py` oder `tools.sh`; er beginnt mit
  einem Buchstaben oder einer Ziffer. Ebenfalls abgelehnt: `..`, die
  Windows-Gerätenamen (`con`, `prn`, `aux`, `nul`, `com0`–`com9`,
  `lpt0`–`lpt9`, auch mit Endung, etwa `con.txt`, in beliebiger Schreibung)
  und Namen, die mit `psc_` beginnen, womit die ID eines Skripts beginnt.
  Seine Endung wählt das Programm und die Farben im Editor. `script` ist immer
  ein Name, nie ein Platzhalter; `script` und `command` schließen einander aus.
- **Welcher Code läuft.** Ein Lauf nimmt beim Start die neueste Revision jedes
  Skripts, das seine Segmente nennen, und seine Schritte führen diesen Code
  aus, auch bei einer Wiederholung, einem Zurückschicken oder nach einem
  Neustart des Relays. Eine Änderung an einem Skript zählt ab dem nächsten
  Lauf. Die Läufe, die ein Lauf auf diesem Relay aufruft, nehmen ihre Skripte
  so, wie sie waren, als der erste Lauf des Aufrufbaums startete.
- **Werte.** `args` sind die Argumente des Skripts und nehmen Platzhalter an.
  Der Code selbst wird nie gefüllt: Ein `{{ ... }}` in einem Skript bleibt, wie
  es geschrieben ist. Ein Skript liest seine Werte als Argumente, aus der Datei
  `OAR_STEP_INPUTS` oder aus der Umgebung und schreibt sein Ergebnis nach
  `OAR_STEP_OUTPUTS`, wie jeder Skript-Schritt.
- **Programm.** `program` sagt, was das Skript ausführt, ohne Shell: `auto`
  (der Standard: `.py` Python, `.sh` und `.bash` Bash, `.js`, `.mjs` und
  `.cjs` das eigene Node.js des Relays, `.ps1` PowerShell, `.cmd` und `.bat`
  cmd), `python`, `bash`, `node`, `powershell`, `cmd` (nur Windows) oder eine
  Liste für deine eigene Befehlszeile, etwa `[/home/dev/venv/bin/python, -u]`.
  <kbd>Neu in 0.9.47</kbd> Unter Windows wird auch ein Python aus dem Microsoft Store
  gefunden. Unter Windows wählt `auto` nie Bash: Wähl es selbst. Anderswo läuft ein
  Skript, dessen Endung `auto` nicht kennt, dessen Code aber mit einer
  `#!`-Zeile beginnt, als sein eigenes Programm. Ein Programm, das nicht da
  ist, lässt den Schritt mit `script_program` scheitern; was auf dem Relay gar
  nicht laufen kann, ist beim Speichern ein Problem.
- **cmd** liest seine Befehlszeile erneut, darum darf bei einem Skript, das
  cmd ausführt, kein Argument `&`, `|`, `<`, `>`, `^`, `%`, `!`, `"` oder einen
  Zeilenumbruch enthalten: Ein solches Argument wird abgelehnt
  (`script_args_cmd`), nicht auf Verdacht gequotet. Gib solche Werte
  stattdessen in `OAR_STEP_INPUTS` mit.
- **Dateien.** Für jeden Versuch werden die Skripte des Laufs nebeneinander
  in einen Ordner `<step id>.scripts` im Ordner des Laufs geschrieben, sodass
  ein Skript ein anderes aufrufen oder importieren kann. Das Arbeitsverzeichnis
  bleibt das `cwd` der Pipeline.
- **Relay.** Die Skripte einer Pipeline laufen nur auf ihrem eigenen Relay;
  ein Segment, das eines nennt und auf einem gekoppelten Relay läuft, ist ein
  Problem (`script_ref_relay`). Um solche Arbeit dort laufen zu lassen, gib
  jenem Relay eine Pipeline mit dem Skript und [ruf sie auf](#remote-call).
- `script-programs` kann, wie `check` und `schema`, nicht der Key einer
  Pipeline sein (`PIPELINE_KEY_RESERVED`).

<a id="scripts-tab"></a>

### Der Tab Scripts

- Die Liste zeigt jedes Skript mit seinen Zeilen und den Segmenten, die es
  benutzen (*used by render, pack* oder *not used*). **+ New script** (Neues
  Skript) fragt nach einem Namen.
- Wähl ein Skript, um seinen Code zu bearbeiten, gefärbt nach seiner Endung.
  **Tab** rückt ein und **Shift+Tab** nimmt den Einzug zurück; drück
  **Escape**, dann **Tab**, um das Feld zu verlassen.
- **Save script** (Skript speichern) behält den Code als nächste Revision des
  Skripts, mit einer optionalen Notiz; das eigene **Save** der Pipeline ist
  davon getrennt. Hat jemand anderes das Skript inzwischen geändert, bietet
  der Tab **Load theirs (drop mine)** (Ihre laden, meine verwerfen) oder
  **Keep mine** (Meine behalten).
- **History** listet die Revisionen des Skripts mit ihren Diffs; das
  Zurücksetzen auf eine macht ihren Code zu einer neuen Revision.
- **Rename…** (Umbenennen…) benennt das Skript und die Segmente um, die es
  nennen. **Delete…** (Löschen…) wird abgelehnt, solange ein Segment das
  Skript benutzt.
- Gelöschte Skripte behalten ihren Verlauf und stehen unter **Deleted (n)**
  (Gelöscht, n); **Restore** (Wiederherstellen) holt eines unter seinem Namen
  zurück, solange kein anderes Skript ihn hat.

In den Eigenschaften eines Skript-Segments wählst du **Script of this
pipeline** (Skript dieser Pipeline) oder **Program on this relay** (Programm
auf diesem Relay). Bei einem Skript wählt **Script** (Skript) eines aus;
daneben stehen **New script** und **Edit script** (Skript bearbeiten).
**Program** (Programm) bietet **Automatic** (Automatisch), das zeigt, was
dieses Relay findet, etwa *Automatic (python3)*, dann **Python**, **Bash**,
**Node.js**, **PowerShell**, **Windows batch** (Windows-Batch) oder **Own**
(Eigenes), deine eigene Befehlszeile mit einem Argument je Zeile.

<a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46" alt="OARs Pipeline-Editor auf dem Tab Scripts: + New script über der Liste mit collect_numbers.mjs, 9 Zeilen, used by collect, und render_sheet.py, 17 Zeilen, used by render; render_sheet.py ist im farbigen Code-Editor offen, mit History, Rename und Delete darüber und Save script darunter"></picture></a>

Agents lesen und schreiben die Skripte einer Pipeline über `relay_tool`;
siehe [Für Agents](#agents).

<a id="project"></a>

## Läufe in ein Projekt spiegeln

Eine Pipeline kann ihre Läufe in ein [Projekt](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29)
dieses Relays spiegeln. Mit `project:` in ihrem Header bekommt jeder Lauf
einen Meilenstein und je Segment eine Slice, beansprucht und umgesetzt von den
Sessions der Schritte, geprüft durch einen bestandenen Check oder durch den
Besitzer, der ein Gate beantwortet hat.

```yaml
project:
  key: website
  milestone: per_run     # or the key of an open milestone
```

- `milestone: per_run` legt je Lauf einen Meilenstein an, mit dem Key
  `<pipeline>-<run number>`; mit dem Key eines Meilensteins kommen die Slices
  in diesen offenen Meilenstein.
- Der Lauf ist die Quelle: Eine Slice zu bearbeiten steuert den Lauf nicht.
  Lassen sich das Projekt oder der Meilenstein nicht finden, oder ist der
  Meilenstein nicht offen, läuft der Lauf ohne die Spiegelung weiter.
- Eine Pipeline mit einem Projekt zu verknüpfen (`project:` hinzufügen oder
  ändern) braucht das Agent-Recht, Slices zu planen; siehe
  [Die Ausführungsfreigabe](#grant).

<a id="folder"></a>

## Der Pipeline-Ordner

Ohne ihn findet Pipeline-Arbeit im Workspace-Stammordner des Relays statt. Um
sie in einem eigenen Ordner zu halten, setze **⚙️ Settings → Security →
Pipeline folder** (Einstellungen → Sicherheit → Pipeline-Ordner) auf den
absoluten Pfad eines vorhandenen Ordners, etwa `/home/dev/pipelines` oder
`C:\oar-pipelines`, und drück **Save**. Leere das Feld, um zum
Workspace-Stammordner zurückzukehren.

- Ist er gesetzt, müssen das `cwd` eines Skript-Schritts, das `cwd` eines
  Executors mit Platzhaltern und der Ordner der Spiegeldatei einer Pipeline
  (`mirror:`, die Datei, in die jede gespeicherte Revision auch geschrieben
  wird) darin liegen. Ein relatives `cwd` wird von ihm aus gelesen. Links aus ihm
  heraus werden abgelehnt.
- Sobald der Ordner gesetzt ist, scheitert ein Skript-Schritt, dessen `cwd`
  im Workspace-Stammordner, aber außerhalb des neuen Ordners lag, mit
  `cwd_refused`, und ein Agent- oder Check-Schritt, dessen Executor-`cwd`
  Platzhalter hat und außerhalb davon liegt, scheitert mit
  `executor_cwd_refused`: Verlege die Arbeit in den Ordner oder gib ihr ein
  `cwd` darin. Ein Executor-`cwd` ohne Platzhalter wird nicht gegen den
  Ordner geprüft.
- Ein relativer Pfad, eine Datei oder ein fehlender Ordner wird beim Speichern
  abgelehnt; unter Windows braucht der Pfad einen Laufwerksbuchstaben oder
  eine Netzwerkfreigabe. Ist der Ordner später weg, scheitern Skript-Schritte
  mit `cwd_refused` und Agent- oder Check-Schritte mit Platzhaltern in ihrem
  Executor-`cwd` mit `executor_cwd_refused`; das Relay fällt nie auf den
  Workspace-Stammordner zurück.
- Eine Änderung gilt für die Schritte, die danach starten, ohne Neustart.
- `COPILOT_PIPELINE_ROOT` in der Umgebung des Relays hat Vorrang vor der
  Einstellung (siehe [Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#relay)),
  und Settings zeigt ihn dann schreibgeschützt.
- Nur du setzt ihn. Agents und gekoppelte Relays können ihn weder lesen noch
  ändern. Ein Skript, das dieses Relay für ein gekoppeltes Relay ausführt,
  nutzt den Ordner dieses Relays.
- Sessions sind nicht betroffen: Neue Chats, der Dateibrowser und Previews
  behalten den Workspace-Stammordner.

<a id="agents"></a>

## Für Agents

Agents arbeiten mit Pipelines über `relay_tool`, auf diesem Relay oder einem
gekoppelten; die Einzelheiten stehen bei
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#pipelines).

- `list_pipelines`: die Pipelines, jede mit ihrer `use`-Zeile.
- `read_pipeline`: Text, Probleme, Revisionen und Schalter einer Pipeline und
  die Pipelines, die sie aufruft und die sie aufrufen.
- `update_pipeline`: eine anlegen, ändern, aktiv schalten, löschen oder
  zurücksetzen.
- <kbd>Neu in 0.9.46</kbd> Mit `script` liest `read_pipeline` eines der eigenen Skripte
  der Pipeline und seine Revisionen, und `update_pipeline` legt eines an,
  ändert, benennt um, setzt zurück oder löscht es, mit der
  Bearbeitungsfreigabe der Pipeline. Ein Agent kann ein gelöschtes Skript
  nicht wiederherstellen und den Code eines Skripts nicht leeren; auf einem
  gekoppelten Relay braucht das dort 0.9.46 oder neuer.
- `run_pipeline`: einen Lauf starten; mit `wait_seconds` antwortet es dann
  mit dem Ende des Laufs samt seinen Ausgängen, oder mit *held* samt seinen
  Karten oder *paused*, sobald der Lauf anhält oder pausiert, oder mit
  *queued* oder *running*, wenn die Wartezeit abläuft.
- `read_run`: ein Lauf, seine Schritte und Ausgänge und sein Aufrufbaum; oder
  die Läufe einer Pipeline.
- `control_run`: einen Lauf pausieren, fortsetzen, abbrechen, stoppen,
  wiederholen oder zurückschicken, und die Schalter einer Pipeline setzen.
- `step_result`: das Ergebnis des eigenen Schritts des Agents abgeben.

`subscribe` mit `pipeline_changed` und `pipeline_step_changed` weckt einen
Agent, wenn sich ein Lauf dieser Pipeline oder einer seiner Schritte ändert.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/pipelines/">oar.sh/de/docs/pipelines/</a>. Änderungen hier werden überschrieben.</sub>
