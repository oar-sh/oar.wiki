<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-conversation-list) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Die Seitenleiste listet jede Konversation auf dem Relay, die mit der jüngsten
Aktivität zuerst. Eine Zeile sagt dir, wie die Konversation heißt, welcher
Provider sie ausführt und ob sie dich braucht. Von der Zeile aus öffnest du eine
Konversation, stoppst sie, räumst sie mit **Archive** (Archivieren) weg oder
entfernst sie mit **Delete** (Löschen).

<a id="row"></a>

## Was eine Zeile zeigt

| Teil | Was er dir sagt |
|---|---|
| Titel | Der Titel der Konversation. Seine Farbe ist der Zustand ihrer Session: siehe [Titelfarben](#colours). |
| Datum und Anzahl | Wann sich die Konversation zuletzt geändert hat (heute die Uhrzeit, für einen früheren Tag Datum und Uhrzeit) und wie viele Nachrichten sie hat (`1 msg`, `12 msgs`). |
| Provider | [Copilot, OpenAI, Claude, Cursor, Grok oder DeepSeek](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29). Eine Claude-Cloud-Konversation zeigt **☁ Claude Cloud**. Eine OpenAI-Image-Konversation zeigt OpenAI. Eine Konversation, deren Provider noch nicht bekannt ist, trägt kein Label. |
| **N open** (N offen) | Die Konversation hat N [Rückfrage-Karten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29), die auf eine Antwort warten. |
| **ⓘ** | <kbd>Neu in 0.9.21</kbd> Ein Agent hat diese Konversation gestartet, eine andere Konversation beobachtet sie, oder ein Zeitplan löst in sie aus. Siehe [Der ⓘ-Button](#info). |
| **›** und eine Plakette wie `3 · 1 running` | <kbd>Neu in 0.9.11</kbd> Die Zeile führt eine Gruppe von Sessions an. Siehe [Session-Gruppen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#look). |

Die Liste ist nach dem Zeitpunkt der letzten Änderung sortiert, die neueste
zuerst. Archivieren und Aus-dem-Archiv-Holen zählen als Änderung. Sessions, die
ein Agent gestartet hat, stehen eingerückt unter der Session, die sie gestartet
hat, in einer [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29), die sich als Ganzes
bewegt. Das Relay schickt die Liste in Seiten zu 40: Die nächste Seite lädt,
während du nach unten scrollst. Die Konversation, die du offen hast, ist
hervorgehoben.

<a id="info"></a>

### Der ⓘ-Button <kbd>Neu in 0.9.21</kbd>

Eine Zeile hat ein **ⓘ** in ihrer zweiten Zeile, wenn ein Agent die
Konversation gestartet hat, wenn eine andere Konversation sie beobachtet oder
wenn ein Zeitplan in sie auslöst. Sein Tooltip sagt, was davon zutrifft, zum
Beispiel *Details: started by an agent, watched* (Details: von einem Agent
gestartet, beobachtet). Ein Klick öffnet ein Menü mit einer Zeile für jedes:

| Zeile | Was sie bedeutet |
|---|---|
| *Started by an agent in “title”* (Von einem Agent in „title“ gestartet) | Ein Agent in der Konversation `title` auf diesem Relay hat diese gestartet. Die Zeile öffnet jene Konversation, solange sie noch in deiner Liste ist. Siehe [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#what-you-see). |
| *Started by an agent on relay “name”* (Von einem Agent auf Relay „name“ gestartet) | Ein Agent auf dem gekoppelten Relay `name` hat sie gestartet. Die Zeile öffnet dort die Session des Agents. Siehe [Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#what-you-see). |
| *Watched by …* (Beobachtet von …) | Eine andere Konversation beobachtet diese mit Namen. Siehe [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#badge). |
| *Scheduled · next …* (Geplant · nächster …) | Ein Zeitplan löst in diese Konversation aus, mit der nächsten Zeit. Siehe [Geplante Prompts](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29#see). |

Ein Mitglied einer [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) unter der Session,
die es gestartet hat, lässt die erste Zeile weg: Die Gruppe sagt es schon. Vor
0.9.21 zeigte die Zeile **via agent · "title"** (über Agent · „title“),
**↗ name**, **watched** (beobachtet) und **scheduled** (geplant) als getrennte
Labels.

<a id="colours"></a>

### Titelfarben

Die Titelfarbe folgt der Session der Konversation:

| Farbe | Zustand |
|---|---|
| Normaler Text | *Offline*: Kein Session-Prozess läuft. Die Konversation ruht. |
| Hellgrün | *Ready* (Bereit) und arbeitend: Der Session-Prozess führt einen Turn oder Hintergrundarbeit aus. |
| Dunkleres Grün | *Ready* und untätig: Der Session-Prozess läuft und wartet auf eine Nachricht. Im hellen Theme ein gedämpftes Grün. |
| Rot | *Question* (Rückfrage): Die Session wartet auf eine Eingabe, etwa eine Antwort auf eine Rückfrage-Karte. |
| Bernstein | *Error* (Fehler): Die Session hat ein Problem gemeldet. |

<kbd>Neu in 0.9.12</kbd> Der Titel der offenen Konversation im Header folgt derselben Regel. Vor 0.9.12 hatte der Titel jeder bereiten Session dasselbe Grün, und eine arbeitende hatte animierte Punkte dahinter.

<a id="find"></a>

## Eine Konversation finden

- **Filter conversations…** (Konversationen filtern…) über der Liste vergleicht Titel und ignoriert
  Groß- und Kleinschreibung. Solange ein Filter aktiv ist, lädt die Liste auch
  die älteren Seiten, sodass sie jede Konversation durchsucht, nicht nur die
  schon geladenen. **×** oder Escape leert ihn.
- <kbd>Neu in 0.9.27</kbd> **🔥** links vom Filter zeigt nur die aktiven Sessions: die,
  die arbeiten (ein Turn läuft oder ist eingereiht, oder Arbeit im
  Hintergrund), die innerhalb des Zeitfensters aktiv waren (ein Turn endete
  oder streamte), und die, bei denen eine Karte auf dich wartet (eine Frage,
  ein Safety check, eine Plan-Karte, ein Ask eines Relays).
  <kbd>Neu in 0.9.32</kbd> Solange 🔥 an ist, stellt ein Schieberegler unter dem Filter
  das Zeitfenster ein: 1, 2, 5, 10, 15 oder 30 Minuten oder 1, 2, 4, 8, 12
  oder 24 Stunden. Er steht anfangs auf 5 Minuten, dem Fenster vor 0.9.32, und
  wird pro Browser gemerkt. Arbeitende und wartende Sessions erscheinen bei
  jeder Einstellung. Der Button zählt die Zeilen, die er zeigt, und sein
  Tooltip nennt das Zeitfenster. Er lässt sich mit dem Titelfilter
  kombinieren und behält passende Sessions unter dem Kopf ihrer Gruppe, und ob
  er an ist, wird pro Browser gemerkt. Die Liste geht mit: Sessions kommen
  hinzu, sobald sie starten oder fragen, und fallen heraus, sobald ihre letzte
  Aktivität älter ist als das Zeitfenster. Ist nichts aktiv, sagt die Liste
  **Nothing active right now** (Gerade nichts aktiv), mit **Show all
  sessions** (Alle Sessions zeigen), das 🔥 ausschaltet. Ältere Seiten werden
  nur so weit geladen, wie nötig ist, um jede aktive Session zu finden; bei
  einem großen Zeitfenster können das viele Seiten sein. Archivierte Sessions
  erscheinen nie; in der
  Archivansicht ist 🔥 aus.
- **🔍** im Header der Konversation [durchsucht](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#search) den Text der Nachrichten,
  <kbd>Neu in 0.9.44</kbd> in der offenen Konversation (**This conversation**, Diese
  Konversation) oder über alle Konversationen, archivierte eingeschlossen
  (**Whole relay**, Ganzes Relay). Vor 0.9.44 durchsuchte es immer alle
  Konversationen. <kbd>Neu in 0.9.21</kbd> Hat der Header
  keinen Platz dafür, ist es **🔍 Search messages** (Nachrichten durchsuchen)
  im **︙**-Menü. Es braucht mindestens 2 Zeichen.
  <kbd>Neu in 0.9.45</kbd> Eine Suche, die länger als 20 Sekunden läuft, wird mit
  *Search took longer than 20 s and was stopped. Try more specific words.*
  gestoppt. Suchen laufen eine nach der anderen, der Reihe nach.
- Der Button **🗄️** neben dem Filter schaltet die Liste auf die archivierten
  Konversationen um. Ein Banner, **Archived conversations** (Archivierte Konversationen), sagt das; **Back to the
  list** (Zurück zur Liste) führt zurück. Der Filter funktioniert in beiden Ansichten.
- <kbd>Neu in 0.9.21</kbd> Solange die Liste [Gruppen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29)
  hat, trägt dieselbe Zeile einen Button zum Zuklappen aller Gruppen: **➖**
  klappt jede Gruppe zu, **➕** klappt sie alle wieder auf. Siehe
  [Alle zuklappen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#fold-all).

<a id="menu"></a>

## Das Menü der Zeile

Klicke mit Rechtsklick auf eine Zeile oder drücke sie auf dem Handy lange, um ihr
Menü zu öffnen. Diese Einträge kannst du nutzen, ohne die Konversation vorher zu
öffnen.

<kbd>Neu in 0.9.11</kbd> Auf dem Handy öffnet sich das Menü, wenn du den Finger hebst. Ein
Druck, der sich bewegt, zieht stattdessen die Zeile (siehe [Zeilen verschieben](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#moving)). Wo sich Zeilen nicht verschieben lassen,
in der Archivansicht, solange ein Filter aktiv ist, und auf der Namenszeile
einer Gruppe, öffnet sich das Menü, während du noch hältst.

| Eintrag | Was er tut |
|---|---|
| **Open** (Öffnen) | Öffnet die Konversation. |
| **Edit title** (Titel bearbeiten) | Öffnet die Konversation und schaltet ihren Titel in den Bearbeitungsmodus. |
| **Stop turn** (Turn stoppen) | Stoppt den laufenden Turn nach einer Bestätigung. Ausgegraut, wenn kein Turn läuft. |
| **Kill session** (Session beenden) | Stoppt den [Session-Prozess](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#kill) der Konversation nach einer Bestätigung. Ausgegraut, wenn sie keinen hat. |
| **Add to group…** (Zur Gruppe hinzufügen…) oder **Move to another group…** (In eine andere Gruppe verschieben…) und **Remove from group** (Aus der Gruppe entfernen) | Setzt die Session in eine [Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#menu), verschiebt sie oder nimmt sie heraus. Ein Mitglied hat außerdem **Move up** (Nach oben) und **Move down** (Nach unten), und die Kopfzeile einer Gruppe hat die [eigenen Einträge der Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#head-menu). |
| **Link to bot** (Mit Bot verknüpfen), **Make default for bot** (Als Standard für den Bot setzen), **Unlink from bot** (Vom Bot trennen) | <kbd>Neu in 0.9.42</kbd> Verknüpft die Session mit einem [Telegram-Bot](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#sessions), macht sie zum Standard des Bots oder trennt sie; das Menü sagt, welche Session der Standard eines Bots ist. Bei mehreren Bots listet ein einziger Eintrag, **Telegram bots…** (Telegram-Bots…), sie auf. |
| **Archive** oder **Unarchive** (Aus dem Archiv holen) | Siehe unten. |
| **Delete** | Siehe unten. In Rot angezeigt. |

Pfeiltasten bewegen sich durch das Menü, Escape oder ein Klick woanders schließt es.

<a id="archive"></a>

## Archivieren und aus dem Archiv holen

Archivieren nimmt eine Konversation aus der Liste, ohne etwas zu löschen. Nutze
es für Konversationen, mit denen du fertig bist, die du aber vielleicht noch
einmal lesen willst.

Starte es mit dem Button **🗄️** auf der Zeile (er erscheint, solange der Zeiger
über der Zeile ist), **Archive** im Menü der Zeile oder **🗄️ Archive conversation** (Konversation archivieren)
im [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu) der Konversation. In der Archivansicht steht an denselben Stellen
**Unarchive**, mit **📂** auf der Zeile.

Was Archivieren tut:

- Die Konversation verlässt die Liste und erscheint unter **🗄️**. Ihr Verlauf,
  Titel und ihre Einstellungen bleiben.
- Ihr Session-Prozess wird gestoppt, und nichts startet ihn wieder, solange sie
  archiviert ist. Ein Prozess, den eine andere aktive Konversation noch nutzt,
  bleibt, ebenso der Copilot-Prozess einer importierten Session, die das Relay
  nie ausgeführt hat.
- Das Beobachten endet: Abonnements der archivierten Konversation und solche,
  die sie beobachten, enden. Siehe [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29).
- Die Session einer Claude-Cloud-Konversation bei Anthropic wird mit archiviert
  und mit **Unarchive** zurückgeholt.
- <kbd>Neu in 0.9.29</kbd> Ihre eingereihten Nachrichten werden abgebrochen: geplante
  Prompts, Ereignisse und Folgenachrichten, die auf sie warten, auch eine am
  [Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) zurückgehaltene
  Folgenachricht. So startet keine davon die archivierte Konversation wieder.
  Eine einzige Notiz im Verlauf nennt, was abgebrochen wurde. **Unarchive**
  holt diese Nachrichten nicht zurück; sende sie erneut.
- <kbd>Neu in 0.9.44</kbd> Ihre unbeantworteten Asks bleiben, außer du ziehst sie
  zurück, wenn das Archivieren nachfragt. Sie verlassen die Inbox und ihre
  Zahl, lassen sich weiter beantworten und kommen mit **Unarchive** zurück in
  die Inbox. Siehe [Karten archivierter
  Sessions](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#archived). Vor 0.9.44 beendete
  das Archivieren sie.

Was es nicht tut: Es löscht keinen Verlauf und keine Dateien, und der eigene
Session-Eintrag des Providers bleibt.

Eine archivierte Konversation kann gelesen werden, aber ihr Eingabebereich ist
deaktiviert: *This conversation is archived. Unarchive it to continue.* Eine
Nachricht, die sie trotzdem erreicht, etwa von einem Agent auf einem gekoppelten
Relay, holt sie aus dem Archiv.

<a id="archive-confirm"></a>

### Die Bestätigung

<kbd>Neu in 0.9.10</kbd> Das Archivieren einer Konversation, deren Session-Prozess noch läuft (grün in der
Liste, untätig oder arbeitend), fragt zuerst nach, weil Archivieren den Prozess stoppt:

```text
Archive this session? Its process is still active.
```

**Archive** macht weiter; **Cancel** (Abbrechen) oder Escape behält die
Konversation. Eine Konversation ohne laufenden Prozess wird sofort
archiviert, <kbd>Neu in 0.9.44</kbd> außer sie hat unbeantwortete Asks.

<kbd>Neu in 0.9.44</kbd> Hat die Konversation unbeantwortete Asks, fragt **Archive**
zuerst, was aus ihnen wird: behalten, zurückziehen (sie schließen sich, und
niemand erfährt davon) oder abbrechen, was nichts archiviert. Siehe [Karten
archivierter Sessions](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#archived).

Eine Konversation, die noch arbeitet, wird nicht archiviert. Läuft ein Turn
(auch ein Turn, der auf eine Rückfrage-Karte oder eine Freigabe wartet), lautet
die Frage *Archive this session? It is still working on a reply.* Auch wenn du
bestätigst, lehnt das Relay mit einem Hinweis ab und archiviert auch später
nicht. Dasselbe passiert, solange Hintergrund-Tasks der Konversation laufen. Stoppe zuerst den Turn oder die Tasks, oder nutze
**Kill session**, und archiviere dann. Lässt sich der Session-Prozess nicht
stoppen, wird nichts archiviert; siehe [Wenn die Session nicht stoppt](#stop-failed).

<a id="delete"></a>

## Löschen

**🗑** auf der Zeile oder **Delete** im Menü der Zeile entfernt eine Konversation
endgültig. Der Browser fragt *Delete this conversation?*, und nichts wird
entfernt, bevor du bestätigst.

Löschen entfernt:

- die Konversation, ihre Nachrichten, ihre Rückfrage-Karten und Plan-Boards und
  ihre [Preview](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29)-Karten;
- Dateien, die du [angehängt](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#attachments) hast und die keine andere Konversation nutzt, und Bilder, die der Agent
  für sie erzeugt hat;
- den Session-Prozess der Konversation, der zuerst gestoppt wird;
- den eigenen Session-Eintrag des Providers, wo es einen gibt: siehe
  [Nach Provider](#by-provider).

Nichts davon lässt sich rückgängig machen. Löschen ist auch kein Archivieren:
Nutze [Archivieren](#archive), wenn du die Konversation vielleicht zurück willst.

Eine Konversation, die noch arbeitet, wird nicht gelöscht, und ein Hinweis sagt
warum: Ein Turn läuft oder Hintergrund-Tasks laufen. Stoppe den Turn, stoppe die
Tasks in der [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) oder nutze **Kill session** für einen Task ohne **Stop**-Button (Stoppen),
und lösche dann. Lässt sich der Session-Prozess nicht stoppen, wird nichts
gelöscht, und der Hinweis bittet dich, es erneut zu versuchen; siehe [Wenn die
Session nicht stoppt](#stop-failed).

Eine gelöschte Konversation kommt beim nächsten Start des Relays nicht aus den
Copilot-Sessions des Hosts zurück.

<a id="stop-failed"></a>

### Wenn die Session nicht stoppt

Archivieren und Löschen stoppen zuerst den Session-Prozess der Konversation.
Läuft danach noch ein Prozess von ihr, obwohl das Relay ihn gestoppt hat, wird
nichts geändert, und der Hinweis sagt das:

```text
Couldn't stop this conversation's session, so it was not archived. Try again in a moment.
Couldn't stop this conversation's session, so nothing was deleted. Try again in a moment.
```

Unter Linux und macOS ist so ein Prozess einer, dessen Befehlszeile die
Session nennt, auch einer eines anderen Benutzers, den das Relay nicht stoppen
darf. Versuch es gleich noch einmal; scheitert es weiter, beende diesen
Prozess selbst.

<kbd>Neu in 0.9.26</kbd> Ein Worker, der schon beendet ist, blockiert Archivieren und
Löschen nicht mehr, auch wenn seine alte Prozess-ID jetzt einem anderen
Programm gehört, und Prozesse, die sich gerade von selbst beendeten, ebenso
wenig. Ein Prozess, den das Relay nicht stoppen darf, hindert es nicht mehr
daran, die anderen zu stoppen. Vor 0.9.26 konnte eine untätige Konversation
unter Linux und macOS diesen Hinweis immer wieder bekommen.

<a id="import"></a>

## Importierte Copilot-Sessions

Beim Start importiert das Relay die GitHub-Copilot-Sessions, die auf dem Host
gespeichert sind, über die installierte Copilot-Runtime. Sie erscheinen mit
ihrem Verlauf in der Liste, sodass du Sessions, die du in der Copilot CLI
begonnen hast, hier fortsetzen kannst. Der Import läuft einmal, beim Start: In
der App gibt es keinen Button dafür. Ist die Runtime nicht verfügbar, schlägt
der Import fehl, und das Relay rät die Sessions nicht aus Dateien. Eine Session,
die du löschst, wird nicht erneut importiert.

Eine importierte Session, die das Relay nie ausgeführt hat, wird beim Löschen
nur ausgeblendet: Ihre Copilot-Session bleibt auf dem Host, und kein Prozess
wird für sie gestoppt. Sobald das Relay sie ausgeführt hat, behandelt Löschen
sie wie jede andere Konversation.

<a id="by-provider"></a>

## Nach Provider

Die Liste und das Menü sind für jeden Provider gleich. Was sich unterscheidet,
ist, was **Delete** außer der eigenen Kopie des Relays entfernt:

| Provider | Löschen entfernt außerdem |
|---|---|
| GitHub Copilot, OpenAI | Die Copilot-Session, über die Runtime. Kann die Runtime sie nicht sofort entfernen, wird die Anfrage behalten und erneut versucht. <kbd>Neu in 0.9.31</kbd> Solange [Copilot ausgeschaltet ist](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch), bleibt die Session eines Copilot-Chats im Session-Ordner der Copilot CLI, und Copilot wird nicht gestartet. |
| Claude | Die Verlaufsdateien der Session unter dem Claude-Projektordner ihres Arbeitsverzeichnisses. |
| DeepSeek | <kbd>Neu in 0.9.17</kbd> Die Claude-Code-Session im eigenen DeepSeek-Ordner des Relays: ihren Verlauf, ihre Session-Ordner, die Dateien, die ihr gestopptes Claude Code hinterlassen hat, und den Projektordner, sobald keine andere Session ihn nutzt. Die Ausgaben, die sie verursacht hat, bleiben in den Summen der DeepSeek-Karte. Siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session). |
| Claude Cloud | Nichts: Die Session bei Anthropic wird archiviert, nicht gelöscht. Eine Claude-Cloud-Konversation zu archivieren archiviert sie auch dort. |
| Cursor, Grok | Nichts über die eigene Kopie des Relays hinaus. |
| OpenAI Image | Die erzeugten Bilder der Konversation, die Dateien auf dem Rechner des Relays sind. |

Archivieren und Aus-dem-Archiv-Holen funktionieren für alle gleich, abgesehen
von der oben genannten Claude-Cloud-Session.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/conversation-list/">oar.sh/de/docs/sessions/conversation-list/</a>. Änderungen hier werden überschrieben.</sub>
