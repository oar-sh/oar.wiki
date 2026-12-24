<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Das eigene Frage-Tool eines Agents (`ask_user` oder eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29)) hält seine
Arbeit an, bis du antwortest. Mit [`ask`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#ask) aus dem Tool `relay_tool` fragt ein
Agent dich stattdessen und macht mit allem weiter, was nicht von der Antwort
abhängt. Die Frage erscheint als Karte in seiner Session und in der [Inbox](#inbox),
aber die Session wartet nicht. <kbd>Neu in 0.9.22</kbd> In der Session liegt die Karte in
der [📓-Liste](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#notebook) im Header, und der
Turn, der gefragt hat, zeigt eine Zeile dafür: **📓 Question for you** (Frage an dich).

<a id="card"></a>

## Wie ein Ask aussieht

Ein Ask hat:

- die Frage, höchstens 500 Zeichen;
- bis zu acht Optionen, als Buttons angezeigt;
- die Empfehlung des Agents: eine der Optionen, die markiert ist, oder eine
  eigene Zeile: **Recommended: …** (Empfohlen: …);
- ein Detail, zugeklappt angezeigt, höchstens 2000 Zeichen;
- eine Dringlichkeit: `now` schickt dir zusätzlich eine [Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29), `normal` (der
  Standard) nicht.

Du kannst statt einer Option immer eine eigene Antwort tippen oder die Frage
mit **Dismiss** (Schließen) verwerfen. Alles, was ein Ask zeigt, hat ein Agent
geschrieben, vielleicht auf einem anderen Relay: OAR zeigt es als reinen Text,
nie als Formatierung oder Links.

<a id="answer"></a>

## Wie der Agent deine Antwort bekommt

`ask` kehrt sofort mit der ID der Frage zurück. Wenn du antwortest oder sie
verwirfst, erfährt der Agent es sofort als [Relay-Ereignis](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29) namens
`question_answered`: deine Antwort, die Option, die du gewählt hast, oder dass
du sie verworfen hast, und das Relay, auf dem du geantwortet hast. Der Agent
braucht dafür kein Abonnement.

Dieses Ereignis ist automatisch, wie jedes Relay-Ereignis, und genehmigt sonst
nichts. Seine Antwort ist deine eigene Antwort auf genau diese eine Frage, aber
sie zählt nie als Nachricht von dir für den [Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard), die Zahl der Prompts, die Agents
einander senden dürfen, bevor du schreibst. Einen Ask zu beantworten lässt
Agents nicht länger ohne dich weitermachen.

**Nur du beantwortest einen Ask.** Kein Agent kann es, auch nicht mit
`answer_question`. Du beantwortest ihn in seiner Session oder in der Inbox
dieses Relays. <kbd>Neu in 0.9.27</kbd> Ein Ask auf einem gekoppelten Relay wird auf
jenem Relay beantwortet, dort angemeldet; die Inbox eines damit gekoppelten
Relays zeigt ihn mit **Open there** (Dort öffnen); siehe [Die Inbox](#inbox).
<kbd>Neu in 0.9.44</kbd> Lässt jenes Relay deines ihn beantworten, beantwortest du ihn
auch in deiner Inbox; siehe [Karten eines gekoppelten Relays](#paired-answers).

Asks verfallen nicht: Einer bleibt, bis du ihn beantwortest oder verwirfst, der
Agent ihn zurückzieht oder seine Session gelöscht wird. <kbd>Neu in 0.9.44</kbd> Das
Archivieren der Session behält ihn, außer du ziehst ihn zurück; siehe
[Karten archivierter Sessions](#archived). Eine Konversation kann höchstens 20 offene Asks haben, und eine Session höchstens 20,
die auf dich warten.

<a id="behalf"></a>

## Im Auftrag einer anderen Session

Ein leitender Agent kann dich für eine Session fragen, mit der er arbeitet, zum
Beispiel für einen Umsetzer, den er gestartet hat:

- auf diesem Relay, wenn [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#setup) eingeschaltet sind;
- auf einem [gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29), wo dessen Stufe unter **Agents may** (Agents dürfen) mindestens
  **Read and prompt** (Lesen und Prompts senden) sein muss.

Wie ein Prompt an diese Session braucht es zuerst dein **Allow** (Erlauben),
wenn der leitende Agent im [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) *ask* oder *plan* läuft. Die Karte erscheint dann in jener Session,
und sowohl diese Session als auch der leitende Agent bekommen die Antwort. Ein
Ask zu einer Session auf einem gekoppelten Relay wird auf jenem Relay
gehalten, wo die Session lebt; dieses Relay fragt dort alle paar Sekunden nach
der Antwort, solange der Ask offen ist.

Der Ask eines Agents zu seiner eigenen Session braucht keine Einstellung und
keine Erwähnung.

<a id="stubs"></a>

## Plan-Stubs <kbd>Neu in 0.9.40</kbd>

Ein Agent kann seinen eigenen Ask als Plan-Stub eines
[Projekts](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29) auf diesem Relay ablegen, mit dem
Recht, Meilensteine und Slices zu planen. Die Frage erscheint wie gewohnt als
Karte und wird zugleich eine geplante Slice im ersten geparkten Meilenstein
des Projekts: Die Frage ist ihr Titel, das Detail ihre Notizen.

- **Ihr Key** ist `ps-NNNN`, die nächste Stub-Nummer des Relays: ein Zähler
  für alle Projekte des Relays, hinter jedem `ps-`-Key mit einer Nummer
  (`ps-0001`), den es hält. Wurden vorher Nummern außerhalb von OAR vergeben,
  hält die Stub-Untergrenze des Projekts (`stubFloor`, 0 als Standard) die
  letzte davon, und der nächste Stub wird dahinter nummeriert. Nur du setzt
  sie, mit `PATCH /api/projects/:id`; die Seite hat kein Feld dafür.
- **Deine Antwort** auf die Karte, oder dass du sie verworfen hast, wird in
  die Slice geschrieben.
- <kbd>Neu in 0.9.41</kbd> **Solange das Projekt des Stubs archiviert ist oder umzieht**,
  wird eine Antwort abgelehnt, und die Karte bleibt offen: Ein Toast nennt den
  Grund, `PROJECT_ARCHIVED` (hol das Projekt aus dem Archiv, um zu antworten,
  oder verwirf die Karte) oder `PROJECT_MOVING` (versuch es gleich noch
  einmal). Dasselbe gilt in der Inbox eines gekoppelten Relays. Verwerfen geht
  immer durch; bei einem solchen Projekt behält die Slice dann keine Notiz
  davon. Vor 0.9.41 schloss sich die Karte, und die Antwort erreichte die
  Slice nie.
- **Ein Projekt ohne geparkten Meilenstein** lehnt es ab, und nichts wird
  gefragt: parke zuerst einen.

<a id="inbox"></a>

## Die Inbox

**📥 Inbox** (Posteingang) oben in der Seitenleiste, neben **📋 Status**, zeigt, wie
viele Fragen auf dich warten, und öffnet sie alle in einer Liste anstelle des
Verlaufs. <kbd>Neu in 0.9.22</kbd> Solange ein dringender Ask wartet, also einer mit der
Dringlichkeit `now`, wird das Badge rot und zeigt die Zahl der dringenden
Asks; der Titel der Liste lautet dann etwa **Inbox · 1 urgent · 4 waiting**
(Posteingang · 1 dringende · 4 wartende). Die Liste enthält:

- die Asks und die Karten, auf die Sessions warten: Rückfragen, Titel **Question · the
  session waits** (Rückfrage · die Session wartet), und Freigabekarten, Titel **Approval · the session waits** (Freigabe · die Session wartet);
- <kbd>Neu in 0.9.20</kbd> Plan-Karten, Titel **Plan · ready for review** (Plan · bereit
  zur Prüfung), siehe [Plan-Karten in der Inbox](#plan-cards);
- <kbd>Neu in 0.9.28</kbd> die Karte eines Zeitplans, den der Schleifenschutz
  zurückhält, ein dringender Ask in der Konversation, die ihn gesetzt hat,
  siehe [Ein zurückgehaltener
  Zeitplan](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard-schedule);
- auf diesem Relay und auf jedem gekoppelten Relay, das antwortet. Ein Relay,
  das nicht antwortet, erscheint als **Not reachable** (Nicht erreichbar);
- <kbd>Neu in 0.9.22</kbd> ein [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check)
  (Sicherheitsprüfung) als **Question · the session waits** mit der Zeile
  **Safety check** und nur seinen Buttons **Allow once** (Einmal erlauben) und
  **Deny** (Ablehnen);
- <kbd>Neu in 0.9.36</kbd> die Karten der [Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29)
  dieses Relays: die Karte eines Imports mit **Confirm** (Bestätigen) und
  **Discard** (Verwerfen), ein Projekt, das hierher umzieht, als
  **Move · waits on you** (Umzug · wartet auf dich) mit **Accept** (Annehmen)
  und **Refuse** (Ablehnen), und eine Regel, die ein Agent vorschlägt, als
  **Rule · waits on you** (Regel · wartet auf dich) mit **Add** (Hinzufügen),
  **Edit and add** (Bearbeiten und hinzufügen) und **Dismiss** (Schließen);
- <kbd>Neu in 0.9.44</kbd> mit eingeschaltetem **Show cards from archived sessions**
  (Karten archivierter Sessions zeigen) die Karten archivierter Sessions,
  siehe [Karten archivierter Sessions](#archived);
- nach Relay gruppiert, das Neueste zuerst, jeweils mit seiner Session (ein Link,
  der sie öffnet), seinem Alter und seinem Relay. <kbd>Neu in 0.9.32</kbd> Innerhalb
  eines Relays sind die Einträge nach der
  [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) ihrer Session aufgeteilt, siehe
  [Filter, Gruppen und Einklappen](#filters). <kbd>Neu in 0.9.22</kbd> Bei einem Ask
  auf diesem Relay öffnet der Link die Session mit ihrer
  [📓-Liste](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#notebook), aufgeschlagen bei
  dieser Frage;
- **All** (Alle), **Mine** (Meine) für die Sessions, die du gestartet hast, und
  **Agents** für die Sessions, die ein Agent gestartet hat, zum Filtern,
  <kbd>Neu in 0.9.32</kbd> daneben **Unanswered** (Unbeantwortet), **This relay**
  (Dieses Relay) und **Groups ▾** (Gruppen);
- was du am letzten Tag beantwortet oder verworfen hast, unter **Answered in the last
  day** (Am letzten Tag beantwortet).

**Was du wo beantwortest:**

| Eintrag | In der Inbox |
|---|---|
| Ein Ask auf diesem Relay | Wähl eine Option, tippe eine Antwort oder **Dismiss** |
| Eine Karte, auf die eine Session auf diesem Relay wartet | Hier beantwortet wie in ihrer Session; eine Karte mit mehreren Feldern oder Mehrfachauswahl hat **Open the session to answer** (Session zum Antworten öffnen) |
| Ein Ask, eine Rückfrage, eine Plan-Karte, ein Projektumzug oder eine Freigabekarte auf einem gekoppelten Relay, das dieses Relay sie beantworten lässt | <kbd>Neu in 0.9.44</kbd> Die eigenen Buttons der Karte, daneben **Open there**; siehe [Karten eines gekoppelten Relays](#paired-answers) |
| Ein Safety check auf einem gekoppelten Relay, eine Karte dort mit mehreren Feldern oder Mehrfachauswahl und jede Karte eines gekoppelten Relays, das dieses Relay sie nicht beantworten lässt oder ein älteres OAR ausführt | <kbd>Neu in 0.9.27</kbd> Schreibgeschützt angezeigt, mit der Frage und ihren Details, und **Open there**, das die Web-Oberfläche jenes Relays bei der Session öffnet. Sie wird nur auf jenem Relay beantwortet, von dir, dort angemeldet. Läuft jenes Relay mit 0.9.27 oder neuer, bekommen ein Ask, eine einfache Rückfrage-Karte oder eine Freigabe außerdem Options-Buttons, eine Freigabe **Answer there** (Dort antworten); siehe [In einem Popup antworten](#popup) |
| Eine Plan-Karte auf diesem Relay | Die eigenen Buttons der Karte, wie in ihrer Session |

<kbd>Neu in 0.9.27</kbd> Von 0.9.27 bis 0.9.43 übertrug die Kopplung überhaupt keine
Antworten. Vor 0.9.27 beantwortete die Inbox die Asks eines gekoppelten
Relays über die Kopplung.

<a id="paired-answers"></a>

### Karten eines gekoppelten Relays <kbd>Neu in 0.9.44</kbd>

Die Karten eines gekoppelten Relays werden auch hier beantwortet, ohne die
Seite zu verlassen, wenn jenes Relay mit 0.9.44 oder neuer läuft und dieses
Relay sie beantworten lässt. In seinen **Settings → Relays** (Einstellungen →
Relays) braucht sein Eintrag für dieses Relay:

- **prompt** für Asks, Rückfragen, Plan-Karten und Projektumzüge;
- **full** für Freigabekarten und Claude-Cloud-Berechtigungen.

Ein Relay mit **read** nimmt von hier keine Antwort an. Freigaben und
Claude-Cloud-Berechtigungen brauchen **full**, gesetzt vom Besitzer jenes
Relays: Wo dieses Relay jenes einseitig hinzugefügt hat, hat es dort die
Standardstufe. Diese Karten werden dann dort beantwortet, und hier sagen sie,
warum, und behalten **Open there**.

Die Antwort geht über die Kopplung. Jenes Relay behält seine Prüfung, dass
eine Karte nur eine Antwort bekommt: Eine Karte, die dort inzwischen
beantwortet wurde, sagt das, und die Inbox zeigt sie so, wie sie jetzt ist.
**Open there** bleibt neben den Buttons. Ein Safety check wird nur auf seinem
eigenen Relay beantwortet. Kein Agent antwortet über die Kopplung.

Überschrift und Karten jedes gekoppelten Relays sagen, ob es **online** oder
**offline** ist: ob es auf die letzte Abfrage der Inbox geantwortet hat oder
nicht.

**Zurückgehaltene Antworten.** Eine Antwort an ein Relay, das sie nicht
innerhalb von 15 Sekunden annimmt, etwa weil es offline ist, wird hier
behalten:

- die Karte sagt **Waiting for <relay>, held since …** mit **Withdraw**
  (Zurückziehen) und zählt nicht mehr als wartend;
- dieses Relay sendet zurückgehaltene Antworten der Reihe nach, sobald jenes
  Relay wieder da ist;
- bis dahin nimmt **Withdraw** eine zurück, und sie wird nie gesendet; eine,
  die schon unterwegs ist, sagt **Sending to <relay> now**;
- eine zurückgehaltene Antwort, die jenes Relay dann ablehnt, etwa weil die
  Karte dort inzwischen beantwortet wurde, ist **Lost**: Ihre Karte sagt einen
  Tag lang, warum, und die Inbox sagt es dir einmal
  <kbd>Neu in 0.9.47</kbd> im ersten Browser, der sie sieht;
- eine Antwort, deren Karte nicht aufgeführt ist, weil ihr Relay offline ist,
  erscheint unter der Überschrift jenes Relays.

Die Session, die gefragt hat, wartet weiter, bis die Antwort ankommt.

Nur du antwortest. Kein Agent beantwortet oder verwirft eine Karte oder einen
Ask, weder aus seiner eigenen Konversation noch aus einer anderen:
`answer_question` von `relay_tool` wird abgelehnt mit *Only the person can
answer questions; ask them in the relay UI*. Siehe [Was Agents
dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens).

<a id="popup"></a>

### In einem Popup antworten <kbd>Neu in 0.9.27</kbd>

<kbd>Neu in 0.9.44</kbd> Das gilt für die Karten eines gekoppelten Relays, das dieses
Relay sie hier nicht beantworten lässt; siehe [Karten eines gekoppelten
Relays](#paired-answers). Ein Options-Button an einem solchen Eintrag öffnet
die Seite jenes Relays in einem kleinen Fenster, mit der vollständigen Karte, deiner gewählten
Option und **Confirm** (Bestätigen). Der Link selbst beantwortet nichts:

- **Confirm** wird aktiv, einen Moment nachdem das Fenster erscheint und du
  darin den Zeiger bewegst oder eine Taste drückst, damit ein Doppelklick auf
  einer anderen Seite nicht darauf landen kann. Es sendet den eigenen
  Optionstext jenes Relays.
- Bist du dort abgemeldet, zeigt das Fenster zuerst das Anmeldefeld, *Sign in
  to <relay> to answer*, und danach die Frage.
- Das Fenster schließt sich nach der Antwort von selbst, und die Inbox
  aktualisiert sich, wenn du zurückkommst.
- Plan-Karten, Karten mit Feldern und Karten mit Mehrfachauswahl behalten
  **Open there**.
- Auf einem iPhone oder iPad öffnet ein auf dem Home-Bildschirm installiertes
  OAR das Fenster in Safari, das seine eigene Anmeldung hat: Melde dich einmal
  in Safari beim anderen Relay an.

Um dich bei deinen gekoppelten Relays anzumelden und deren
Push-Benachrichtigungen einzuschalten, nutze **Settings → Relays → This browser
on your paired relays** (Einstellungen → Relays → Dieser Browser auf deinen
gekoppelten Relays).

Auf dem Handy ist die Inbox eine Spalte mit Buttons in voller Breite.

<kbd>Neu in 0.9.20</kbd> Ein aufgeklappter Bereich in der Inbox, ein Plan oder die
**Details** einer Rückfrage, bleibt offen, während die Liste im Hintergrund
aktualisiert wird, bis du ihn schließt oder sein Eintrag die Liste verlässt.
Dasselbe gilt für die **Details** einer Rückfrage auf ihrer Karte in der
Session. Vorher schloss jedes Update sie.

<kbd>Neu in 0.9.32</kbd> Diese Updates lassen auch die Karte, die du gerade liest, an
ihrem Platz: Eine neue Frage, die darüber einsortiert wird, oder eine darüber,
die beantwortet wird und unter die Trennlinie wandert, verschiebt die Liste
nicht mehr unter dir. Eine neue Frage über dir zählt weiterhin im Titel und im
Badge; scroll nach oben, um sie zu sehen. Auf dem Handy wirft das Öffnen eines
Antwortfelds (die Tastatur geht auf) die Inbox nicht mehr an eine andere
Stelle oder an ihr Ende.

<a id="filters"></a>

### Filter, Gruppen und Einklappen <kbd>Neu in 0.9.32</kbd>

Die Leiste über der Liste enthält die Filter und die Buttons zum Einklappen:

- **All**, **Mine** und **Agents**: wessen Sessions angezeigt werden.
- **Unanswered** blendet aus, was am letzten Tag beantwortet oder verworfen
  wurde.
- **This relay** blendet die gekoppelten Relays aus.
- Innerhalb jedes Relays sind die Einträge nach der
  [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) ihrer Session aufgeteilt: eine
  Zwischenüberschrift pro Gruppe, nach Namen sortiert, mit **No group** (Keine
  Gruppe) am Ende, jede mit eigenem wartendem und beantwortetem Teil. Ein
  Relay, dessen Einträge alle zur selben Gruppe gehören, hat keine
  Zwischenüberschrift.
- **Groups ▾** listet die Gruppen, die Einträge haben; die eines gekoppelten
  Relays tragen den Namen dieses Relays. Hak einige an, um nur diese zu sehen;
  ist keine angehakt, erscheinen alle.
- **➖** rechts in der Leiste klappt jede Karte auf eine Zeile ein: ihre Art,
  **urgent** (dringend), ihr Alter, die erste Zeile der Frage und die Session.
  Ein Klick auf diese Zeile klappt die Karte wieder auf, und **➕** klappt alle
  auf.
- Das **›** neben der Art einer Karte klappt nur diese Karte ein. Das **›**
  einer Relay- oder Gruppenüberschrift klappt den ganzen Abschnitt bis auf
  seinen Namen und seine Zahlen ein, etwa *3 waiting · 2 answered*.

Eine neue Frage erscheint aufgeklappt. Filter und eingeklappte Karten bleiben
in diesem Browser über ein Neuladen hinweg erhalten; ein **Mine** oder **Agents**, das du
vor 0.9.32 gewählt hattest, wird übernommen. Die
[📓-Liste](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#notebook-list) einer Session hat
ebenfalls **Unanswered** und **➖**, gemeinsam mit der Inbox.

Die Einträge eines gekoppelten Relays werden nach Gruppen aufgeteilt, sobald
jenes Relay mit 0.9.32 oder neuer läuft; ein älteres listet seine Einträge
ohne Gruppen.

<a id="plan-cards"></a>

### Plan-Karten in der Inbox <kbd>Neu in 0.9.20</kbd>

Für jede Session, die weder gelöscht noch archiviert ist, listet die Inbox ihre
neueste [Plan-Karte](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29), die auf dich wartet. Der
Plan ist unter **The plan** (Der Plan) eingeklappt, und die Karte hat ihre
eigenen Buttons, die wie in der Session funktionieren. In einer
[Plan-only-Session](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#plan-only) stellen sie vor einem
Button, der den Plan-Modus verlässt, dieselbe Frage. Plan-Karten zählen im
Badge **Inbox** mit.

Plan-Karten, die du am letzten Tag erledigt hast, bleiben unter der Trennlinie
und sagen, was du gewählt hast, zum Beispiel **Chosen: Approve plan** (Gewählt:
Plan genehmigen).

<kbd>Neu in 0.9.44</kbd> Die Plan-Karte eines gekoppelten Relays zeigt ihren Plan und
ihre Buttons, wenn jenes Relay dieses sie beantworten lässt (siehe [Karten
eines gekoppelten Relays](#paired-answers)); sonst nur ihren Titel und Status,
mit **Open there**.

<a id="archived"></a>

### Karten archivierter Sessions <kbd>Neu in 0.9.44</kbd>

Das Archivieren einer Session behält ihre unbeantworteten Asks. Hat die
Session welche, fragt **Archive** (Archivieren) zuerst nach:

- sie behalten;
- sie zurückziehen: Sie schließen sich, und niemand erfährt davon;
- oder abbrechen.

Ein Agent, der eine Session mit `relay_tool` archiviert, behält sie und
erfährt, wie viele, zum Beispiel `2 unanswered cards kept`.

Eine behaltene Karte verlässt die Inbox und ihre Zahl. **Show cards from
archived sessions**, standardmäßig aus, listet solche Karten wieder auf,
markiert mit **archived session** (archivierte Session), zusammen mit:

- den Karten, die ein Archivieren zurückgezogen hat, nur lesbar, etwa eine
  Woche lang;
- den Karten archivierter Sessions auf gekoppelten Relays, die 0.9.44 oder
  neuer ausführen.

Einen behaltenen Ask beantwortest du wie jeden anderen. Die archivierte
Session wird nicht geweckt, und die Session, die gefragt hat, erfährt es,
sobald sie wieder läuft. Holst du die Session aus dem Archiv, kommen ihre
behaltenen Karten zurück in die Inbox.

Vor 0.9.44 brach das Archivieren die Asks einer Session ab. Nur Archivierungen
ab 0.9.44 behalten sie: Karten, die ein früheres Archivieren abgebrochen hat,
bleiben abgebrochen.

<a id="paired-approvals"></a>

### Freigabekarten auf einem gekoppelten Relay <kbd>Neu in 0.9.20</kbd>

Die Freigabekarte eines gekoppelten Relays sagt, worum es geht, nie, was der
Agent senden würde. Ihre erste Zeile nennt die Art, dann nennt eine Zeile das
Relay und die Anfrage:

```text
New session · the session waits
build-box · New session requested by 'Release lead': Review server, claude-sonnet-5-5
```

Die anderen Arten sind **Loop guard** (Schleifenschutz), zum Beispiel `build-box · Loop guard: 30
prompts by 'Release lead'`, **Write** (Schreiben), **Session settings**
(Session-Einstellungen), **Watch** (Beobachten) und **Start sessions** (Sessions
starten). Der Name in Anführungszeichen ist die Session, die fragt. Prompt,
Antwort oder Frage des Agents verlassen nie ihr Relay, und die Karte hat
**Open there**. <kbd>Neu in 0.9.44</kbd> Sie hat außerdem ihre Buttons, wenn jenes
Relay dieses Freigaben beantworten lässt; siehe [Karten eines gekoppelten
Relays](#paired-answers). Ein Relay vor 0.9.20 zeigt stattdessen „An Allow
/ Deny card on that relay.“ <kbd>Neu in 0.9.28</kbd> Eine Karte des Schleifenschutzes
wird auf ihrem eigenen Relay beantwortet, mit ihren drei Auswahlmöglichkeiten
dort, und dieses Relay pusht sie immer selbst.

Dieses Relay prüft jedes gekoppelte Relay etwa alle 20 Sekunden, auch wenn kein
Browser offen ist, daher folgt das Badge **Inbox** innerhalb von etwa 20
Sekunden. Eine Karte, auf die dort ein Turn wartet, kann dich auch
[benachrichtigen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#paired-relays).

<kbd>Neu in 0.9.17</kbd> Die Inbox öffnet sich beim ersten Mal nach dem Laden der Seite
oben. Danach öffnet sie sich dort, wohin du sie gescrollt hattest, als du sie
zuletzt verlassen hast. Vorher öffnete sie sich auf der Scrollhöhe des
Verlaufs, den sie ersetzte.

<a id="lifetime"></a>

## Wann ein Ask endet

- Du beantwortest oder verwirfst ihn.
- Der Agent, der gefragt hat, zieht ihn mit `withdraw` zurück.
- Seine Session wird gelöscht: Ihre offenen Asks enden, ohne dass jemand
  davon erfährt. <kbd>Neu in 0.9.44</kbd> Wird sie archiviert, bleiben sie, außer du
  ziehst sie zurück; siehe [Karten archivierter Sessions](#archived). Vor
  0.9.44 beendete auch das Archivieren sie. Das [Kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) verschiebt sie stattdessen in die neue Konversation.
- Die Kopplung mit dem Relay, auf dem er gestellt wurde, wird entfernt.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/questions/">oar.sh/de/docs/agents-together/questions/</a>. Änderungen hier werden überschrieben.</sub>
