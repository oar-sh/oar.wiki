<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

# Open Agent Relay

**Deine Coding-Agents — von überall aus steuerbar.**

Ein selbst gehostetes Web-Relay, mit dem du die Coding-Agents auf deinem Rechner aus jedem Browser steuerst — vom Handy, vom Tablet oder vom Zweitrechner.

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

<a href="https://oar.sh/install">Lies das Skript</a>, bevor du es ausführst. Linux und macOS brauchen kein Node.js — der Installer bringt ein eigenes mit, wenn deins fehlt oder zu alt ist. Windows braucht Node.js 22.13 oder neuer.

Das Paket liegt auf npm: <a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>.

<a href="https://github.com/oar-sh/oar">Auf GitHub ansehen</a> · <a href="#quickstart">Schnellstart</a> · <a href="#changelog">Was ist neu · 0.9.46</a>

<p><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.46" alt="Die Projektseite von OAR: Ein importiertes Projekt, Demo Shop, wartet als Entwurf mit Confirm und Discard; seine Meilensteine Catalog, Checkout und Launch, zwei Slices schon umgesetzt, und die Import-Session arbeitet noch"></picture></a><br><sub>Import a project — ein bestehender Ordner und seine Git-Historie werden zu einem Entwurf, den du bestätigst.</sub></p>

selbst gehostet · dein Rechner, deine Keys · MIT · keine Telemetrie im Relay

<a id="changelog"></a>

## Was ist neu

<a href="https://oar.sh/de/changelog/#v0-9-46">0.9.46</a> 2026-12-23

Ein Relay, das weiterläuft, wenn seine Platte es nicht tut: Bei voller Platte pausiert es und läuft von selbst weiter, ein Prompt läuft nicht mehr zweimal, wenn seine Antwort nicht gespeichert werden kann, und ein älteres OAR lehnt eine neuere Datenbank ab. Settings → Tools wählt die Tools, die Sessions bekommen, sichere Ordner überspringen den Safety check bei Löschvorgängen, die du erlaubst, Pipelines sprechen mit Audio-Schritten, und der Dateibrowser lädt hoch.

<a href="https://oar.sh/de/changelog/#v0-9-46">0.9.46 →</a> <a href="https://oar.sh/de/changelog/">All releases</a>

**Funktioniert mit**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude-%28DE%29">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok-%28DE%29">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29">DeepSeek</a>

Nicht mit diesen Unternehmen verbunden und nicht von ihnen empfohlen. Namen und Marken gehören ihren Inhabern.

<a id="features"></a>

## Was du bekommst

- <strong>Installierbare PWA</strong>: Leg sie auf den Homescreen; sie fühlt sich an wie eine App, weil sie eine ist.
- <strong>Mitten im Turn nachsteuern</strong>: Schreib, während der Agent arbeitet — deine Nachricht fließt in den laufenden Turn ein.
- <strong>Hintergrund-Agents</strong>: Lass Agents parallel laufen und sieh ihnen im Panel bei der Arbeit zu.
- <strong>Rückfragen</strong>: Agents fragen mitten im Turn — du wählst eine Antwort oder mehrere, von der Couch aus.
- <strong>Entwürfe, die mitwandern</strong>: Fang eine Nachricht am Laptop an und schreib sie am Handy fertig.
- <strong>Dateien &amp; Vorschauen</strong>: Stöber durch den Workspace und schau dir Dateien an, ohne den Chat zu verlassen.
- <strong>Preview-Lanes</strong>: Veröffentliche einen Dev-Server direkt aus einer Konversation unter einer öffentlichen URL.
- <strong>Push-Benachrichtigungen</strong>: Du erfährst, wenn ein Turn fertig ist oder ein Agent dich braucht.
- <strong>Auch Ordner</strong>: Leg im Dateibrowser Ordner an, benenne Dateien und Ordner um oder lösch sie — auf dem Handy durch langes Drücken.
- <strong>Zurück zum Neuesten</strong>: Hochgescrollt? Ein ⌄-Knopf zählt, was inzwischen dazugekommen ist, und bringt dich zurück ans Ende.
- <strong>Platz zum Lesen</strong>: Modus, Modell und Reasoning-Effort sitzen hinter einer ⚙-Beschriftung über dem Nachrichtenfeld, Header-Knöpfe wandern ins ︙, wenn der Platz knapp wird, und ein Zwei-Finger-Zoom vergrößert die ganze App.
- <strong>Zurück heißt zurück</strong>: Zurück und Vorwärts gehen durch die Sessions, die du geöffnet hast; Zurück schließt zuerst ein offenes Menü oder einen offenen Dialog.
- <strong>Archivieren mit Bedacht</strong>: Läuft der Prozess einer Session noch, fragt OAR vor dem Archivieren nach.
- <strong>Einstellungen von Anfang an</strong>: Öffne die Einstellungen, bevor es den ersten Chat gibt, und schalte auf einer frischen Installation einen Provider ein.
- <strong>Aufbewahrung nach Wahl</strong>: Leg fest, wie lange die Tool-Ausgaben von Subagents aufbewahrt werden: von einer Woche bis zu 90 Tagen oder für immer.
- <strong>Mediengalerie</strong>: Die Bilder jeder Session in einem Raster und ihre Dateien in einer Liste, oder die einer Session in ihrem Dialog 🧠.
- <strong>Bilder von Agents</strong>: Agents starten Bild-Chats und bekommen die Dateien zurück; jede Antwort sagt, was sie gekostet hat, unter einem Tageslimit.
- <strong>Agents prüfen den Plan</strong>: Ein Agent kann nachsehen, was der Plan jedes Providers noch hergibt — hier oder auf einem gekoppelten Relay —, bevor er sich an teure Arbeit macht.

<a id="in-use"></a>

## Echte Arbeit, von überall aus

Nachgestellt aus OARs eigener History — ein Cloudflare-Mailserver und ein Multiplayer-Spiel, aus dem Browser gesteuert. Lies mit, was der Agent denkt, beantworte seine Rückfragen und steuer mitten im Turn nach.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="OAR-Einstellungen auf dem Tab Tools: die Tools von OAR und die eingebauten Tool-Arten Shell, Edit files, Read files, Web, Sub-agents und Skills, jeweils mit einer Spalte Global und einer Spalte pro Anbieter, Shell für DeepSeek ausgeschaltet, darunter Set all sessions to default"></picture></a><br><sub>Tools auswählen — was neue Sitzungen nutzen dürfen, für alle Anbieter oder für einen.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46" alt="Der Pipeline-Editor von OAR auf dem Tab Scripts: die zwei Skripte einer Pipeline mit den Schritten, die sie nutzen, und ein Python-Skript, geöffnet im farbigen Editor mit History, einer Notiz und Save script"></picture></a><br><sub>Skripte in der Pipeline — bei ihr gespeichert, jedes mit eigenem Verlauf.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-mobile.de.light.png?v=0.9.46" alt="OAR auf dem Handy: Ein Agent meldet, dass drei Subagents einen abhängigkeitsfreien SMTP-Client geliefert haben, 1.105 Tests grün — die Antwort lautet „getestet und funktioniert“" width="300"></picture></a><br><sub>Auf dem Handy — drei Agents haben einen SMTP-Client geliefert, während du weg warst.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-incident.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-incident.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-incident.de.light.png?v=0.9.46" alt="OAR-Desktop-Ansicht: Der Agent meldet, dass sein eigenes Deploy jede Mailbox lahmgelegt hat, erklärt, warum die Reihenfolge der Migrationen schuld war, und hält fest, dass alle 37 Integrationstests grün waren, während die Produktion kaputt war"></picture></a><br><sub>„deploy“ — ein Wort genügt, und ein Agent meldet sein eigenes Versagen, im Detail.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-steering.de.light.png?v=0.9.46" alt="OAR steuert einen laufenden Turn nach: eine frühere Nachricht, als mitten im Turn nachgesteuert markiert und mit der Antwort zusammen erledigt, eine neue Anfrage, die mit ihrem Stop-Button läuft, und eine vorbereitete Nachricht am Steer-Button"></picture></a><br><sub>Mitten im Turn nachsteuern — dein nächster Gedanke fließt in die laufende Arbeit ein.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-multi-select.de.light.png?v=0.9.46" alt="OAR-Rückfrage mit Mehrfachauswahl: Der Agent fragt, welche Postfach-Ereignisse einen Web-Push auslösen sollen, drei von vier Optionen sind angehakt, die Mehrfachauswahl ist an, und ein Button schickt die Auswahl gemeinsam ab"></picture></a><br><sub>Manche Fragen haben mehr als eine Antwort — alle anhaken, einmal antworten.</sub></td></tr>
</table>

<a id="agents"></a>

## Ein Turn, die ganze Crew

Agents können ihre Arbeit auf Subagents verteilen, die parallel laufen — und OAR behält jeden einzelnen davon im Blick: das Modell, auf dem er läuft, den Befehl, den er gerade ausführt, Live-Token-Zähler, die verstrichene Zeit und einen Stop-Button, der auch vom Handy aus funktioniert.

- Hintergrund-Tasks laufen weiter, während du liest, nachsteuerst oder einfach weggehst.
- Jeder Subagent lässt sich einzeln verfolgen und abbrechen.
- Funktioniert out of the box mit den Task-Systemen von Claude und Copilot — für Hintergrund-Agents ebenso wie für abgekoppelte Shells.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-agents.de.light.png?v=0.9.46" alt="OAR zeigt eine Claude-Session mit drei parallel laufenden Hintergrund-Subagents — am SMTP-Client, an der API samt Send-Path und an der Settings-UI —, jeweils mit Live-Token-Zähler, verstrichener Zeit und Stop-Button"></picture></a><br><sub>Drei Agents teilen sich eine Aufgabe — Live-Token-Zähler und je ein Stop-Button.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.de.light.png?v=0.9.46" alt="OAR mit Hintergrund-Tasks unter Copilot: zwei Hintergrund-Agents auf GPT-5.6-sol und Haiku 4.5 und eine beobachtete Bash-Shell, jeweils mit aktuellem Befehl, Token-Zähler, Laufzeit und Stop-Button, unter einer Antwort aus einem Hintergrund-Folgeturn"></picture></a><br><sub>Dieselbe Crew unter Copilot — Hintergrund-Agents und Shells, jeweils mit Modell und Stop.</sub></td></tr>
</table>

<a id="watching"></a>

## Agents, die Agents im Blick haben

Ein Agent kann andere Sessions abonnieren — auf demselben Relay oder auf einem gekoppelten — und wird geweckt, sobald dort etwas passiert: eine offene Rückfrage, ein Fehler, eine Antwort, ein fertiger Hintergrund-Task, eine Session, die verstummt ist. Kein Polling: OAR schreibt eine kurze Notiz in die Konversation des beobachtenden Agents, und der übernimmt von da an.

- Abonnements melden nur — mehr nicht. Ein Ereignis genehmigt nichts und beantwortet nichts; der Agent darf danach genau das, was er vorher durfte.
- Das erste Abonnement einer Konversation bestätigst du auf einer Karte. Danach zeigt der Header <em>watching N sessions</em> (<em>👁 N</em> auf dem Handy), mit einem Unsubscribe für jedes Abonnement.
- Auch über gekoppelte Relays hinweg: Jedes Ereignis nennt sein Relay, und was passiert ist, während die Verbindung weg war, kommt gesammelt als eine nachgereichte Zeile an.
- Viele Ereignisse auf einmal ergeben eine Nachricht, und aus einer hektischen Stunde wird eine Zusammenfassung — Rückfragen und Fehler kommen trotzdem sofort durch.
- Reden Agents miteinander, klappen Notiz und Antwort zu einer Zeile zusammen, und das vollständige Protokoll jedes Subagents ist nur einen Klick entfernt.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pagewright-watching.de.light.png?v=0.9.46" alt="OAR: Eine Release-Session beobachtet zwei andere Sessions — eine fertige Antwort kommt als kompakte Relay-Event-Zeile an, die Liste „watching 2 sessions“ ist mit Unsubscribe geöffnet, und die Bitte des Agents, auch eine Session auf einem gekoppelten Relay zu beobachten, wartet auf einer Karte mit Allow und Deny"></picture></a><br><sub>Eine Session beobachtet zwei andere: Ihre Ereignisse kommen als kompakte Zeilen an, und ein neues Abonnement wartet auf dein Allow.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pagewright-exchange.de.light.png?v=0.9.46" alt="OAR: Eine Antwort listet die zwei Subagents, die sie gestartet hat, mit Modell, Tokens und Laufzeit; darunter ein Prompt vom Agent auf einem gekoppelten Relay und die Antwort darauf, zu einer Zeile zusammengeklappt: „note from ci-box · Nächtlicher Benchmark · replied“"></picture></a><br><sub>Subagents melden sich als Zeilen zurück, die ihr ganzes Protokoll öffnen; die Notiz vom Agent eines anderen Relays und die Antwort darauf klappen zu einer Zeile zusammen.</sub></td></tr>
</table>

<a id="pictures"></a>

## Jedes Bild, erzeugt und aufbewahrt

Ein Agent kann jetzt Bilder erzeugen: Er startet einen OpenAI-Image-Chat, verlangt die Größe, Qualität und Anzahl, die er braucht, und bekommt die Dateien zurück, um sie im Projekt zu nutzen. Du siehst das Bild in diesem Chat kommen, einen Timer und zwei Vorschauen vor dem Ergebnis. Alles, was eine Session erzeugt oder bekommen hat, Uploads, Screenshots in Antworten und generierte Bilder, sammelt sich in einer Galerie.

- <em>🖼️ Media</em> im Menü ︙ zeigt die Bilder jeder Session, mit Filtern und Suche; der Dialog 🧠 jeder Session hat einen eigenen Tab Media.
- Tipp ein Bild an, um durch alle zu wischen, zu der Nachricht zu springen, aus der es kam, oder seinen Pfad zu kopieren.
- Eigene Größen, bis zu vier Bilder pro Nachricht, Format, Hintergrund und Presets, für dich wie für Agents.
- Jede Bildantwort sagt, was sie gekostet hat, und ein Tageslimit, USD 5, wenn du es nicht änderst, stoppt Bild-Turns, bis du für den Tag mehr erlaubst.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/media-view.de.light.png?v=0.9.46" alt="Die Ansicht Media von OAR für ein Relay: Filter-Chips All, Mine, Agent und Generated, Auswahlen für Provider und Session, ein Suchfeld und ein Raster von Bildern aus mehreren Sessions unter einer Monatsüberschrift, jede Kachel mit einem Abzeichen, von wem sie kommt"></picture></a><br><sub>Die Bilder jeder Session in einem Raster: Uploads, Screenshots in Antworten und generierte Bilder, mit Filtern und Suche.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/image-turn.de.light.png?v=0.9.46" alt="OAR: ein OpenAI-Image-Chat, den ein Agent gestartet hat, im Kopf mit via agent markiert, mit zwei generierten Hero-Illustrationen und der Antwortzeile mit Größe, Modell und den Kosten des Turns"></picture></a><br><sub>Ein Agent hat einen Bild-Chat um zwei Hero-Bilder gebeten; die Antwort nennt Größe, Modell und Kosten.</sub></td></tr>
</table>

<a id="runtimes"></a>

## Ein Relay, acht Runtimes

Wähl die Runtime pro Konversation. Eine Queue, eine History, eine Oberfläche.

- <strong>GitHub Copilot</strong>: Nachsteuern und Hintergrund-Agents; seine CLI lässt sich aus den Einstellungen installieren
- <strong>Claude</strong>: Agent SDK mit Nachsteuern und Thinking-Steuerung
- <strong>Claude API</strong>: Claude mit einem Console-API-Key, mit optionalem Monatslimit
- <strong>Claude Cloud</strong>: Experimentell: Claude Code in einer Sandbox bei Anthropic, auf einem GitHub-Repo
- <strong>Cursor</strong>: Agent mit fest gewählten Subagent-Modellen
- <strong>Grok</strong>: Über das ACP-Protokoll
- <strong>OpenAI</strong>: Eigener Key, Bilder inklusive, auch für Agents
- <strong>DeepSeek</strong>: Claude Code, das mit den Modellen von DeepSeek denkt, mit eigenem Key

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/deepseek-websearch.de.light.png?v=0.9.46" alt="OAR-Desktopansicht eines DeepSeek-Chats mit deepseek-flash im Agent-Modus: Der Prompt fragt nach den wichtigsten DeepSeek-News von heute mit Quellen; die Antwort gibt drei kurze Stichpunkte und sechs Links zur API-Doku von DeepSeek, und ihre Tool-Aktivität zeigt drei WebSearch-Aufrufe, einen davon auf Chinesisch"></picture></a><br><sub>Auch DeepSeek: Claude Code über die API von DeepSeek, hier mit deepseek-flash. Drei Websuchen, eine davon auf Chinesisch, und eine Antwort mit Quellen.</sub></p>

<a id="usage"></a>

## Wissen, was dein Plan noch hergibt

OAR verfolgt den Plan-Verbrauch pro Provider und legt alles in ein einziges Modal. Öffne mitten im Turn „Verbrauch prüfen“ und du siehst, ob ein Abend voller Agents noch in deinen Plan passt — bevor der Anbieter dich ausbremst, und aus demselben Browser-Tab, aus dem du die Agents steuerst.

- Claude-Abos: die Wochenlimits und die Session-Kosten pro Modell.
- Copilot: das monatliche Kontingent an AI Credits plus der Turn-Report des SDK-Workers — AI Credits, Tokens, Model Calls.
- DeepSeek: das Guthaben, ein optionales Monatsbudget, die geschätzten Ausgaben pro Tag und pro Modell, und die Websuchen gezählt.
- Claude API: die geschätzten Ausgaben von heute und diesem Monat pro Modell, und ein optionales Monatslimit als Balken.
- Cursor und Grok haben eigene Karten, gespeist aus demselben Panel.
- Die Zahlen kommen aus dem Reporting der Worker selbst und den Quota-APIs der Anbieter — und aktualisieren sich, während du arbeitest.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.46" alt="OAR-Verbrauchsmodal auf dem Handy, Claude-Karte mit Max-Abo: Wochenlimit bei 41 Prozent, Weekly Fable bei 23 Prozent, darunter die letzten 30 Tage als Tagesdiagramm zu API-Preisen, nach Modell gestapelt, und als Aufteilung nach Modell mit Betrag und Anteil jedes Modells" width="300"></picture></a><br><sub>Claude auf Max, auf dem Handy — 41 % der Woche verbraucht, 23 % von Weekly Fable, dazu die letzten 30 Tage zu API-Preisen, pro Tag und pro Modell.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.46" alt="OAR-Verbrauchsmodal auf dem Handy, GitHub-Copilot-Karte mit Pro+-Abo: 2.418 von 3.900 AI Credits verbraucht, unbegrenzter Chat und unbegrenzte Completions, darunter die letzten 30 Tage als Tagesdiagramm der Tokens, nach Modell gestapelt, und als Aufteilung nach Modell mit Tokens und Anteil jedes Modells" width="300"></picture></a><br><sub>Copilot auf Pro+ — 2.418 von 3.900 AI Credits verbraucht, dazu die Tokens der letzten 30 Tage, pro Tag und pro Modell.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.46" alt="OAR-Verbrauchsmodal, DeepSeek-Karte: 6,60 $ von 25,00 $ Startguthaben verbraucht, 3,60 $ von 10,00 $ Monatsbudget, ein 30-Tage-Diagramm der täglichen Ausgaben für DeepSeek Flash und DeepSeek V4 Pro, die Ausgaben aufgeteilt in Cache-Treffer, Cache-Fehlschläge und Output, und die geschätzten Ausgaben pro Modell mit einer Search-Zeile, die 6 Suchen zählt"></picture></a><br><sub>DeepSeek — das Guthaben gegen dein Startguthaben, ein Monatsbudget, die Ausgaben pro Tag und pro Modell, und jede Websuche gezählt.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.46"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.46" alt="OAR-Kontextmodal: 318,4k Tokens verbraucht bei einem Kompaktierungsfenster von 1M, aufgeschlüsselt nach System und Tools, Nachrichten, freiem Platz und der Auto-Compact-Reserve, dazu der Regler für das Auto-Compact-Fenster und Schalter für Thinking und für den Thinking-Text"></picture></a><br><sub>Auch das Kontextfenster — plus, ob Claude denkt und ob du es mitliest.</sub></td></tr>
</table>

Ein Vorbehalt, im Klartext: Das hier ist keine Abrechnung. Die Kontingent-Zahlen kommen von den Anbietern, die Session-Kosten rechnet OAR clientseitig aus den Token-Zahlen — nimm sie als Anhaltspunkt, nicht als Rechnung.

<a id="quickstart"></a>

## Schnellstart

1. Du brauchst mindestens eine Provider-CLI, die du ohnehin schon nutzt (Copilot, Claude, Cursor oder Grok — oder einen API-Key von OpenAI, DeepSeek oder der Claude Console). Unter Linux und macOS ist das alles; Windows braucht zusätzlich <strong>Node.js ≥ 22.13</strong>.
2. Führ den Einzeiler aus. Unter Linux und macOS sagt er, was er vorhat, und fragt einmal. Er nimmt dein Node.js, wenn es neu genug ist, und lädt sonst eins nur für OAR herunter; dann installiert er <code>@oar-sh/oar</code> in dein Home-Verzeichnis — nichts braucht root. Der macOS-Weg ist noch nicht getestet.
3. Er schreibt die Config, erzeugt ein Relay-Token und zeigt es einmal an — bewahr es in deinem Passwortmanager auf —, startet das Relay und gibt die Relay-URL samt QR-Code aus: öffnen, und du bist drin. Wo systemd eine User-Session hat, läuft das Relay als Dienst und ist nach einem Neustart wieder da. Unter Windows übergibt der Installer an <code>oar setup</code>, das nach Zugriff und Port fragt und das neue Token einmal anzeigt; danach startest du das Relay mit <code>oar start</code>.
4. Optional und standardmäßig aus: LAN-Zugriff, damit dein Handy direkt verbindet — <code>oar setup</code> schaltet ihn ein — und ein Tunnel für den Zugriff von außerhalb deines Netzes, der in der Config steht und das <code>cloudflared</code> nutzt, das du installierst. Von da an öffnet <code>oar</code> allein ein Menü mit Start, Stopp, Neustart, Status, URL und Dienst.

Weiter geht’s mit <a href="https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29">Erster Start</a> in der Doku — anmelden, das Relay auf dem Handy öffnen und alles, was danach kommt.

<a id="security"></a>

## Sicherheit, im Klartext

OAR läuft auf deiner Hardware und lauscht standardmäßig nur auf localhost. Das Relay-Token entsteht lokal, wird einmal angezeigt und nur als Hash aufbewahrt; Agents bekommen eigene Tokens, die weder deine Fragen beantworten noch Einstellungen ändern können, und jeder Browser hält eine Session, die du abmelden kannst. Fernzugriff ist opt-in, über einen Tunnel, den du kontrollierst. Und eines gehört klar gesagt: Die Agents, die du relayst, laufen mit den Rechten deines Benutzers — OAR verschafft dir Reichweite, keine Sandbox.

<a id="faq"></a>

## Fragen, beantwortet

**Brauche ich ein Copilot-Abo?**<br>
Nein. Eine einzige Runtime reicht — OAR relayt die Agents, die du ohnehin hast.

**Kann ich einem Agent schreiben, während er arbeitet?**<br>
Ja. Bei Claude und bei Copilot fließt deine Nachricht in den laufenden Turn ein, statt zu warten, bis er fertig ist. Wartet der Agent gerade auf deine Antwort auf eine Rückfrage, reiht sich deine Nachricht ein und folgt direkt danach.

**Läuft das unter Windows?**<br>
Ja. Das Relay läuft unter Windows, macOS und Linux; die Browser-Seite überall.

**Schickt OAR meinen Code irgendwohin?**<br>
OAR selbst schickt nichts. Dein Code geht nur an die Modell-Anbieter, die du aufrufst — genau so, wie er es aus deren eigenen CLIs täte.

**Wie laufen Updates?**<br>
Die Prüfung ist opt-in — das Relay kontaktiert nichts, bis du sie in den Einstellungen aktivierst oder auf „Jetzt prüfen“ tippst. Zeigt sich eine Version, tippst du zum Aktualisieren; neu gestartet wird nur, wenn kein Agent mitten im Turn steckt. Nie automatisch.

**Kann ich es auf einem VPS oder im Homelab betreiben?**<br>
Ja — überall, wo Node läuft. Bewahr das Relay-Token in deinem Passwortmanager auf und nimm lieber einen Tunnel als einen offenen Port.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/">oar.sh/de/</a>. Änderungen hier werden überschrieben.</sub>
