<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Settings) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Settings** (Einstellungen) ist der Dialog, in dem du Provider einschaltest,
die Grenzen festlegst, unter denen ein Relay arbeitet, Relays koppelst und
wählst, wie ein Gerät dich benachrichtigt. Diese Seite ist die
Nachschlagetabelle: eine Zeile pro Bedienelement. Wie eine Funktion arbeitet,
erklärt die Seite, auf die jede Zeile verlinkt.

<a id="opening"></a>

## Öffnen

Öffne das `︙`-Menü im Header des Chats und wähl **⚙️ Settings**. Du brauchst
keine offene Konversation. Bei einer frischen Installation hat der leere
Bildschirm einen Button **Open Settings** (Einstellungen öffnen), und **New
Chat** (Neuer Chat) zeigt **Open Settings → Providers** (Einstellungen öffnen →
Provider), solange kein Provider bereit ist. So kannst du vor dem ersten Chat
einen Provider einschalten.

Der Dialog hat elf Tabs, in dieser Reihenfolge: **General** (Allgemein),
**Appearance** (Darstellung) <kbd>Neu in 0.9.26</kbd>, **Providers** (Provider),
**Tools** <kbd>Neu in 0.9.46</kbd>, **Relays**, **Security** (Sicherheit) <kbd>Neu in 0.9.27</kbd>,
**Browser link** (Browser-Verknüpfung) <kbd>Neu in 0.9.39</kbd>, **Previews**, **Sharing** (Teilen)
<kbd>Neu in 0.9.11</kbd>, **Notifications** (Benachrichtigungen) und **Bots** <kbd>Neu in 0.9.42</kbd>.
<kbd>Neu in 0.9.42</kbd> Die Tab-Leisten scrollen bei jeder Fensterbreite seitwärts, mit
einem Verlauf am Rand, sodass in einem schmalen Fenster oder bei größerer
Schrift der letzte Tab nicht mehr abgeschnitten ist. Vor 0.9.28 gab es einen
neunten, [**Features**](#features) (Funktionen). Er öffnet
sich wieder auf dem Tab, den du zuletzt genutzt hast, und **Providers** auf dem
Unter-Tab, den du zuletzt genutzt hast. Beides merkt sich der Browser. Die
schreibgeschützte Ansicht einer geteilten Konversation hat keine Settings.

<kbd>Neu in 0.9.26</kbd> Wie die Weboberfläche aussieht, hat einen eigenen Tab,
[Appearance](#appearance), und der Name des Relays und seine zwei
Neustart-Einstellungen stehen oben auf [Relays](#relays). Vor 0.9.26 waren sie
alle auf **General**. Jede Einstellung hat ihren Wert und ihren Standard
behalten.

<a id="stored"></a>

## Wo eine Einstellung gespeichert wird

| Gespeichert | Bedeutung |
|---|---|
| **Relay** | In der Datenbank des Relays gespeichert. Gilt für jeden Browser, der sich mit diesem Relay verbindet. |
| **Dieser Browser** | Im Browser gespeichert, den du gerade nutzt. Ein anderer Browser oder ein anderes Gerät behält seinen eigenen Wert. |
| **Relay, pro Gerät** | Auf dem Relay gespeichert, aber getrennt für jedes Gerät, das Benachrichtigungen abonniert hat. |

Nur acht Bedienelemente werden im Browser gespeichert: **Theme**, **Text
scaling** (Textskalierung), <kbd>Neu in 0.9.22</kbd> **Expand thoughts while an agent
works** (Überlegungen ausklappen, während ein Agent arbeitet), **Tool lines
shown while an agent works** (Tool-Zeilen, die angezeigt werden, während ein
Agent arbeitet), **Stream view: thoughts, tool calls and the reply in order**
(Stream-Ansicht: Überlegungen, Tool-Aufrufe und die Antwort der Reihe nach),
**Show Suspend host action** (Aktion „Host in den
Ruhezustand versetzen“ anzeigen), **Jump to the end when I send a message**
(Beim Senden ans Ende springen) und **Messages kept per conversation for
switching back** (Pro Konversation behaltene Nachrichten fürs Zurückwechseln).
Die ersten sechs bilden den Tab [Appearance](#appearance), die letzten zwei
stehen auf **General**. Alles andere ist eine Einstellung des Relays.

<a id="saving"></a>

## Wie eine Änderung gespeichert wird

- Schalter, Schieberegler, Auswahlen und Optionen auf **General**,
  **Appearance**, **Relays**, **Sharing** und **Notifications**
  speichern in dem Moment, in dem du sie änderst. Ein kurzer Hinweis oder eine
  Zeile unter dem Bedienelement bestätigt es.
- Textfelder speichern, wenn du das Feld verlässt: **Default CWD for new
  sessions** (Standard-Arbeitsordner für neue Sessions) auf **General**,
  **Relay name** (Relay-Name) und **Public address** (Öffentliche Adresse) auf
  **Relays**.
- Auf den Unter-Tabs von **Providers** brauchen Textfelder und Auswahlen den
  eigenen Button **Save …** (… speichern) des Unter-Tabs. Die Schalter zum
  Aktivieren dort speichern sofort.

<a id="general"></a>

## General (Allgemein)

<kbd>Neu in 0.9.22</kbd> Der Tab ist in Abschnitte mit Überschrift gegliedert:
**Reading** (Lesen), **Turns and tasks** (Turns und Tasks), <kbd>Neu in 0.9.24</kbd>
**Models** (Modelle), <kbd>Neu in 0.9.26</kbd> **This computer** (Dieser Computer) und
**Updates**. Die meisten Zeilen sagen, wo sie gespeichert werden: Die
Hilfezeile einer Relay-Einstellung endet mit „A setting of this relay.“, die
einer Browser-Einstellung mit „Saved in this browser.“

<kbd>Neu in 0.9.26</kbd> Der Abschnitt **Appearance** wurde zu einem eigenen Tab,
[Appearance](#appearance). **Relay name**, **After a relay restart, tell
interrupted sessions to carry on** (Nach einem Relay-Neustart unterbrochene
Sessions weitermachen lassen) und **Ask after a queued relay restart has
waited** (Nachfragen, nachdem ein eingereihter Relay-Neustart gewartet hat)
sind nach [Relays](#relays) umgezogen, und was vom Abschnitt **This relay**
(Dieses Relay) blieb, heißt jetzt **This computer**.

<a id="general-reading"></a>

### Reading (Lesen)

| Element | Art, gespeichert | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Jump to the end when I send a message** | Schalter, dieser Browser | On (An) | | <kbd>Neu in 0.9.11</kbd> Das Senden einer Nachricht bringt dich ans Ende der Konversation. Ist es aus, bleibst du, wo du liest. Der Verlauf bewegt sich nie von selbst, während du weiter oben liest; siehe [Scrollen](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#scrolling). |
| **Messages kept per conversation for switching back** | Schieberegler, dieser Browser | 200 Nachrichten | 100 bis 1.000 in Schritten von 100, dann *No limit* (Kein Limit) | <kbd>Neu in 0.9.12</kbd> Wie viele geladene Nachrichten jede der letzten acht Konversationen rund um die Stelle behält, an der du gelesen hast, sodass dich [das Zurückwechseln](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#position) mit den älteren Nachrichten, die du geladen hattest, dorthin zurückbringt. *No limit* behält alle, auf Kosten des Speichers der Seite. |

<a id="general-turns"></a>

### Turns and tasks (Turns und Tasks)

| Element | Art, gespeichert | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Max turn duration** (Maximale Turn-Dauer) | Schieberegler, Relay | 60 Min. | 0 bis 600 Min., in Schritten von 5; 0 zeigt *No limit* | Wie lange ein Turn höchstens laufen darf, bevor das Relay ihn zurück in die Queue stellt. Siehe [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck). |
| **Background task timeout** (Timeout für Hintergrund-Tasks) | Schieberegler, Relay | 4 h | 0 bis 600 Min., in Schritten von 5; 0 zeigt *No limit* | Wie lange [Hintergrundarbeit](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) allein eine Session nach ihrer Antwort am Leben halten darf. Dann werden die Tasks gestoppt. Siehe [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck). |
| **Mark a background task as quiet after** (Hintergrund-Task als still markieren nach) | Schieberegler, Relay | 10 Min. | 1 bis 120 Min., in Schritten von 1 | <kbd>Neu in 0.9.12</kbd> Ein laufender Shell-Befehl oder Monitor, der so lange nichts geschrieben hat, bekommt ein bernsteinfarbenes `no output for N min` in seiner Zeile und in seiner Konsole. Siehe [Stille Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#quiet). |
| **Stop idle session workers after** (Worker von Sessions im Leerlauf stoppen nach) | Schieberegler, Relay | Never (Nie) | 1 bis 24 Std., in Schritten von 1 Std.; ein Schritt über 24 Std. ist *Never* | <kbd>Neu in 0.9.48</kbd> Stoppt den Worker einer Session, die so lange im Leerlauf war, um Speicher freizugeben; die Session bleibt und wacht mit ihrer nächsten Nachricht auf. Sessions mit **Keep awake** in ihren 🧠-Einstellungen und Sessions, die andere beobachten oder Relay-Zeitpläne bekommen, werden nie gestoppt. Siehe [Worker im Leerlauf stoppen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#idle-stop). |
| **Keep sub-agent tool output** (Tool-Ausgaben von Subagents behalten) | Auswahl, Relay | 90 Tage | 7 Tage, 14 Tage, 30 Tage, 90 Tage, Always (Immer) | Nach so vielen Tagen entfernt das Relay einmal am Tag die Tool-Eingaben und -Ergebnisse aus den Aufzeichnungen abgeschlossener [Subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#retention). Gedanken, Antworten, Notizen und die einzeilige Zusammenfassung jedes Aufrufs bleiben. |

<a id="general-models"></a>

### Models (Modelle) <kbd>Neu in 0.9.24</kbd>

| Element | Art, gespeichert | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Check for new models** (Nach neuen Modellen suchen) | Schalter, Relay | On | | Das Relay fragt jeden eingeschalteten Provider von selbst nach seiner Modellliste. Siehe [Nach neuen Modellen suchen](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#model-refresh). |
| **How often** (Wie oft) | Auswahl, Relay | Alle 24 h | Alle 6 h, Alle 12 h, Alle 24 h, Alle 3 Tage, Alle 7 Tage | Wie lange die Liste eines Providers unverändert bleiben darf, bevor das Relay erneut fragt. Deaktiviert, solange der Schalter aus ist. |
| **Check …** (… prüfen) | Eine Checkbox pro eingeschaltetem Provider, Relay | On | | Nimmt einen Provider aus der Prüfung heraus, wenn das Häkchen fehlt. Daneben jeweils: `Last checked …`, etwa `Last checked 3 h ago`, `Last check failed …: <error>`, `Not checked yet` oder `Not set up` für einen Provider ohne seinen Key oder seine CLI, der nicht geprüft wird, bis er sie hat. |

Ob ein neues Modell eingeschaltet startet, wird pro Provider in
[**Select Models**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#new-models) (Modelle auswählen) eingestellt.

<a id="general-projects"></a>

### Projects (Projekte) <kbd>Neu in 0.9.46</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="OAR-Einstellungen auf dem Tab General bei Projects: New milestones auf Top, New slices auf Bottom und darunter der Hilfetext dazu, wohin ein neuer Meilenstein oder Slice kommt"></picture></a>

| Element | Art, gespeichert | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **New milestones** (Neue Meilensteine) | Auswahl, Relay | Bottom | Bottom, Top | Wohin ein Meilenstein in der Liste des Projekts kommt, wenn er ohne Stelle hinzugefügt wird: von der Seite eines Projekts, durch einen Agent oder durch eine Pipeline. |
| **New slices** (Neue Slices) | Auswahl, Relay | Bottom | Bottom, Top | Dasselbe für eine neue Slice in ihrem Meilenstein. |

Eine Stelle, die ein Agent nennt (`after`), gewinnt immer; eine Slice, die in
einen anderen Meilenstein verschoben wird, kommt trotzdem ans Ende, und ein
Import behält die Reihenfolge, die er gelesen hat. Der aktuelle Meilenstein
und die nächste Slice, die ein Agent bekommt, folgen der Liste, sodass mit Top
ein neuer Meilenstein der aktuelle wird. Bei einem Projekt, das auf einem
anderen Relay liegt, zählt die Einstellung jenes Relays. Siehe
[Ein Projekt auf seiner Seite ändern](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#edit).

<a id="general-computer"></a>

### This computer (Dieser Computer)

| Element | Art, gespeichert | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Default CWD for new sessions** | Text, Relay | leer (der Workspace-Stammordner des Relays) | ein Ordnerpfad auf dem Rechner des Relays | Der Arbeitsordner, in dem neue Sessions starten, wenn du keinen wählst. Siehe [Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29). |
| **Autostart (Windows)** | Drei Optionen, Relay | Off (Aus) | Off; At sign-in (Bei der Anmeldung) — sichtbares Terminal, nachdem du dich angemeldet hast; At system startup (Beim Hochfahren) — headless, keine Anmeldung nötig | Startet das Relay von selbst. Wird nur gezeigt, wenn das Relay unter Windows läuft (eine Gruppe von Optionsfeldern; auf anderen Systemen ist sie versteckt). Der Wechsel zu oder weg von *At system startup* fragt einmal auf dem PC selbst nach einer Administrator-Bestätigung; eine abgelehnte ändert nichts. <kbd>Neu in 0.9.15</kbd> Es gelten dieselben Regeln wie bei [`oar autostart`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#autostart): Ein Eintrag, den OAR nicht angelegt hat (ein von Hand bearbeiteter Start-Task oder Starter, ein Task, den jemand anderes angelegt hat, ein selbst angelegter Autostart-Eintrag), wird nie gelöscht oder ersetzt, und ein Wechsel, dem er im Weg steht, wird mit Begründung abgelehnt; `oar autostart <mode> --replace` ersetzt ihn und behält eine Kopie. Siehe [Autostart](https://github.com/oar-sh/oar/wiki/Das-Relay-automatisch-starten-%28DE%29#windows). |
| **Windows helper (koffi)** (Windows-Hilfsmodul, koffi) | Statuszeile | | | <kbd>Neu in 0.9.24</kbd> Nur Windows: der Zustand von koffi, das die [Lock-Prüfung](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#lock) des Relays bei Bedarf herunterlädt, mit **Retry** (Erneut versuchen) nach einer gescheiterten Installation. Siehe [Zeilen der Agent-SDKs](#agent-sdk-rows). |

<a id="general-updates"></a>

### Updates

| Element | Art, gespeichert | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Check for updates automatically** (Automatisch nach Updates suchen) | Schalter, Relay | Off | | Ist es an, [fragt das Relay etwa zweimal am Tag bei oar.sh](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#check) nach der neuesten Version. Ist es aus, sendet OAR nichts. Gesperrt, wenn `OAR_NO_UPDATE_CHECK` in der Umgebung des Relays gesetzt ist. |
| **Check for updates** (Nach Updates suchen) | Button | | | Prüft sofort, egal was der Schalter sagt. Die Zeile daneben zeigt, wann die letzte Prüfung lief. Deaktiviert, wenn `OAR_NO_UPDATE_CHECK` gesetzt ist. |
| **Update** (Aktualisieren) | Button | | | Erscheint, wenn eine neuere Version gefunden wurde, mit einem Link **release notes**. Installiert sie mit npm und startet das Relay neu, sobald kein Turn läuft ([OAR aktualisieren](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#web)). Nur bei einer globalen npm-Installation; ein Git-Checkout zeigt stattdessen einen Hinweis, zu pullen und neu zu starten. |
| **Dismiss** (Schließen) | Button | | | Blendet die gefundene Version aus, bis eine neuere erscheint. Bei einem kritischen Update nicht angeboten. |
| **Cancel update** (Update abbrechen) | Button | | | Erscheint, während ein Update installiert wird. Stoppt es. Darunter klappt ein **Update log** (Update-Log) auf. |

Nach einem Update sagt eine Zeile `Updated to <version>.` oder dass das Update
nicht übernommen wurde; **Dismiss** entfernt sie. Das Gegenstück der
Update-Buttons im Terminal ist
[`oar update`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#update).

Das Auto-Kompaktierungsfenster ist nicht hier. Es gehört zu jeder einzelnen
Konversation; siehe [Kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#window).

<a id="appearance"></a>

## Appearance (Darstellung) <kbd>Neu in 0.9.26</kbd>

Wie die Weboberfläche auf diesem Gerät aussieht und wie ein laufender Turn
gezeigt wird. Der Tab beginnt mit der Zeile *These settings are kept in this
browser; other devices keep their own.*

<a href="https://oar.sh/assets/shots/settings-appearance.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.de.light.png?v=0.9.46" alt="OAR-Einstellungen auf dem Tab Appearance: Theme auf Dark, Text scaling auf 100 %, Expand thoughts while an agent works an, Tool lines shown while an agent works auf 50 Zeilen, Stream view aus und Show Suspend host action an"></picture></a>

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Theme** | Auswahl | Dark (Dunkel) | Dark, Light (Hell) | Farben der Weboberfläche ([Darstellung](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#theme)). Setzt auch das Icon und die Farbe der Werkzeugleiste der installierten App. |
| **Text scaling** | Auswahl | 100 % | 50 % bis 150 % in Schritten von 10 % | <kbd>Neu in 0.9.21</kbd> [Zoomt die ganze Oberfläche](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#text-size): Text, Buttons, Abstände, Menüs und Dialoge. Strg oder Cmd mit dem Mausrad oder ein Zwei-Finger-Zoom ändern ihn auch, im selben Bereich von 50 % bis 150 %; dann zeigt die Auswahl den Zwischenwert. |
| **Expand thoughts while an agent works** | Schalter | On | | <kbd>Neu in 0.9.22</kbd> Öffnet Überlegungen im Live-Turn, in Subagent-Blasen und im Subagent-Viewer. Ist es aus, beginnen sie eingeklappt. Eine Überlegung, die du von Hand ein- oder ausklappst, bleibt so. Der Dialog **🧠** hat dieselbe Wahl als **💭 Thoughts** (Gedanken). Siehe [Überlegungen, während der Agent arbeitet](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#thoughts). |
| **Tool lines shown while an agent works** | Schieberegler | 50 Zeilen | 10 bis 500 Zeilen in Schritten von 10, dann *No limit* | <kbd>Neu in 0.9.22</kbd> Pro Agent: Der Haupt-Agent und jeder Subagent behalten so viele ihrer neuesten Tool-Zeilen in der Live-Blase. Das Relay behält bis zu 500 pro Agent. Siehe [Tool-Zeilen](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#tool-lines). |
| **Stream view: thoughts, tool calls and the reply in order** | Schalter | Off | | <kbd>Neu in 0.9.22</kbd> Zeigt die Überlegungen und Tool-Aufrufe eines Turns als eine Liste in der Reihenfolge, in der sie geschahen, mit der Antwort zuletzt. Turns, die vor 0.9.22 aufgezeichnet wurden, behalten die gruppierte Anordnung. Der Dialog **🧠** hat dieselbe Wahl als **🧵 Stream view** (Stream-Ansicht). Siehe [Stream-Ansicht](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stream-view). |
| **Show Suspend host action** | Schalter | On | | Zeigt oder versteckt **💤 Suspend host** (Host in den Ruhezustand versetzen) im `︙`-Menü, siehe [Den Host in den Ruhezustand versetzen](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29#entry). Der Eintrag erscheint standardmäßig, egal worauf das Relay läuft, und nichts blendet ihn für dich aus: Die Aktion funktioniert nur, wenn das Relay unter Windows läuft, und auf einem anderen System sagt ihr Fenster „Host suspend is only available when the relay runs on Windows.“ und hat nur einen Button **Close** (Schließen). Schalte das auf so einem Relay ab. |

<a id="providers"></a>

## Providers (Provider)

Ein Unter-Tab pro Provider, in dieser Reihenfolge: **Copilot**, **OpenAI**,
**Claude**, **Claude API** <kbd>Neu in 0.9.18</kbd>, **Claude Cloud**, **Grok**, **Cursor**, **DeepSeek** <kbd>Neu in 0.9.17</kbd>. Die Seite jedes Providers erklärt
seine Bedienelemente genauer. [Provider](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#switching-on)
zeigt, wie du sie einschaltest.

Alle Bedienelemente auf diesen Unter-Tabs werden auf dem Relay gespeichert.

<a id="agent-sdk-rows"></a>

### Zeilen der Agent-SDKs <kbd>Neu in 0.9.24</kbd>

Die Unter-Tabs **Claude**, **Claude API** und **DeepSeek** haben eine Zeile
**Claude Agent SDK**, der Unter-Tab **Cursor** eine Zeile **Cursor SDK**. Sie
zeigen das SDK, das das Relay für den Provider lädt; siehe
[Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks). Die drei
Claude-Zeilen zeigen ein und dasselbe SDK.

| Zustand | Button | Hinweis |
|---|---|---|
| **Not installed** (Nicht installiert) | **Install** (Installieren) | Das Relay installiert es auch, wenn du den Provider einrichtest, oder bei seinem ersten Chat |
| **Installing…** (Wird installiert…) | **Cancel** (Abbrechen) | **Installing by another OAR process (pid …)…** (Wird von einem anderen OAR-Prozess installiert, pid …), wenn ein anderes Relay oder `oar sdk install` auf demselben SDK-Ordner es installiert |
| **Installed** (Installiert) | **Reinstall** (Neu installieren) | |
| **Install failed** (Installation fehlgeschlagen) | **Retry** | Der Fehler und nach einem Netzwerkfehler `Next automatic retry at <time>.` |
| **Not available on this platform** (Auf dieser Plattform nicht verfügbar) | keiner | Kein Build des Herstellers für den Relay-Host; wird nie erneut versucht |

Nach dem Zustand nennt die Zeile die Version, die dieses Release festlegt, und
die installierte, zum Beispiel `Installed · pinned 1.3.1 · installed 1.3.1`.
Darunter klappt ein **Install log** (Installationslog) mit der Ausgabe von npm
auf. <kbd>Neu in 0.9.27</kbd> Ein **Reinstall**, der scheitert, sagt das unter der
Zeile, `Reinstall failed: <reason>.
<folder> stays in use.`, lässt die Zeile auf **Installed** und öffnet das
Installationslog. Die Zeile **Windows helper (koffi)** unter **General**
funktioniert genauso, hat aber kein **Reinstall**.

<a id="copilot"></a>

### Copilot

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Enable GitHub Copilot** (GitHub Copilot aktivieren) <kbd>Neu in 0.9.30</kbd> | Schalter | An; bei einem neuen Relay: an, wenn die Copilot CLI bei seinem ersten Start installiert und einmal gelaufen ist | | Bietet Copilot in **New Chat**, in den Modelllisten und in **Check Usage** an. Ist es aus, behalten Copilot-Chats ihren Verlauf, nehmen aber keine Nachricht an. Siehe [Copilot ein- und ausschalten](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch). |
| **GitHub Copilot CLI** | Statuszeile mit Buttons | | **Install**, **Update**, **Cancel**, **Dismiss** | Zeigt, ob die CLI [gefunden](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#finding) wurde, ihre Version und wo sie liegt. <kbd>Neu in 0.9.28</kbd> **Install**, wenn sie fehlt, **Update**, wenn sie da ist, jeweils nach einer Bestätigung, die den Befehl nennt; die Ausgabe klappt als **Install log** (Installationslog) auf. Siehe [Die CLI aus den Einstellungen installieren und aktualisieren](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install). |

Vor 0.9.28 hatte der Unter-Tab außerdem **Copilot engine** (Copilot-Engine) und
**Save Copilot settings** (Copilot-Einstellungen speichern); Copilot läuft jetzt
nur noch auf einem Worker. Siehe [GitHub
Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#removed).

<a id="openai"></a>

### OpenAI

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI* (Braucht die GitHub Copilot CLI) <kbd>Neu in 0.9.30</kbd> | Statuszeile mit **Install** | | angezeigt, solange die Copilot CLI fehlt | OpenAI-Chats laufen im Worker der Copilot CLI, brauchen also die CLI, aber keine Copilot-Anmeldung und nicht den Schalter von Copilot. **Install** funktioniert wie im [Unter-Tab Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install). |
| **OpenAI API key** (OpenAI-API-Key) | Passwortfeld | leer | | Dein Key. Lass es leer, um den gespeicherten Key zu behalten. |
| **Enable OpenAI API key for New Chat model selection** (OpenAI-API-Key in der Modellauswahl für neue Chats aktivieren) | Schalter | an nach dem ersten Speichern | nicht verfügbar, bis ein Key gespeichert ist | Bietet OpenAI und [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image) in [**New Chat**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider) an. |
| **Base URL** (Basis-URL) | Text | `https://api.openai.com/v1` | optional | Ein [anderer](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#base-url) OpenAI-kompatibler Endpunkt. |
| **Save OpenAI settings** (OpenAI-Einstellungen speichern) | Button | | | Speichert die Felder und liest die Modellliste des Endpunkts. |
| Key-Status <kbd>Neu in 0.9.46</kbd> | Statuszeile | | | Ob der Key funktioniert: *saved, not tested yet* (gespeichert, noch nicht getestet), bis ein Aufruf mit ihm gemacht wird, danach das Ergebnis des letzten echten Aufrufs (die Modellliste, ein Bild-Turn oder der Audio-Schritt einer Pipeline), mit dem Fehler von OpenAI, wenn er gescheitert ist, nie mit einem Teil des Keys. Ein neuer Key oder eine neue Basis-URL gilt wieder als ungetestet. |
| **Remove saved key** (Gespeicherten Key entfernen) | Button | | | Löscht nach einer Bestätigung den Key und schaltet OpenAI ab. Wird abgelehnt, solange eine OpenAI-Konversation eine Nachricht hat. <kbd>Neu in 0.9.24</kbd> Welche Modelle an waren, bleibt für einen später hinzugefügten Key erhalten. |
| **Daily image cap (USD)** (Tageslimit für Bilder, USD) <kbd>Neu in 0.9.25</kbd> | Zahl | 5 | 0 oder <kbd>Neu in 0.9.46</kbd> 0,01 bis 10.000, höchstens zwei Nachkommastellen; 0 ist kein Limit | Was Bild-Turns dieses Relay pro Tag kosten dürfen, Relay-Zeit, Schätzungen eingeschlossen. Sobald die heutigen Ausgaben es erreichen, werden neue Bild-Turns abgelehnt. Siehe [Das Tageslimit](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap). |
| **Save cap** (Limit speichern) <kbd>Neu in 0.9.25</kbd> | Button | | | Speichert das Limit: `Daily image cap saved: USD 5.00.`, oder `Daily image cap off: image turns are not stopped by spend.` für 0. |
| Heutige Ausgaben <kbd>Neu in 0.9.25</kbd> | Statuszeile | | | Heute gegen das Limit und diesen Monat, etwa `Today USD 1.20 of 5.00 · this month USD 7.80`; ab 80 % bernsteinfarben, am Limit rot. |
| **Allow past the cap for today** (Heute über das Limit hinaus erlauben) <kbd>Neu in 0.9.25</kbd> | Button | | angezeigt, solange es ein Limit gibt und heute nicht erlaubt ist; **Allow for today** (Für heute erlauben), sobald es erreicht ist | Lässt Bild-Turns bis Mitternacht Relay-Zeit über das Limit hinaus laufen. |
| **Stop allowing** (Nicht mehr erlauben) <kbd>Neu in 0.9.25</kbd> | Button | | allein angezeigt, solange heute erlaubt ist | Bild-Turns stoppen wieder am Limit. Solange heute erlaubt ist, bleibt die Ausgabenzeile bernsteinfarben, auch über dem Limit. |
| **Daily audio cap (USD)** (Tageslimit für Audio, USD) <kbd>Neu in 0.9.46</kbd> | Zahl mit **Save cap** | 2 | 0 oder 0,01 bis 10.000, höchstens zwei Nachkommastellen; 0 ist kein Limit | Was die [Audio-Schritte](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#audio) der Pipelines dieses Relay pro Tag kosten dürfen, Relay-Zeit, Schätzungen eingeschlossen. Darüber hinaus scheitern Audio-Schritte bis Mitternacht oder bis du für heute mehr erlaubst. Es hat seine eigene Zeile *Today USD x of y* und **Allow past the cap for today**, wie das Bildlimit. |
| **Image presets** (Bild-Presets) <kbd>Neu in 0.9.25</kbd> | Liste | die fünf eingebauten | eigene: höchstens 30 | Die [Presets](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-presets), die Bild-Chats und Agents nennen können. Deine eigenen haben **Delete** (Löschen); du speicherst sie in den ⚙-Einstellungen eines Bild-Chats mit **Save as preset…**. |

Vor 0.9.43 hatte der Unter-Tab auch **OpenAI model ID** (OpenAI-Modell-ID), das
Standardmodell. <kbd>Neu in 0.9.43</kbd> Kein Provider hat ein Standardmodell: Ein Chat
startet auf dem [Modell](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#sources), das er
nennt.

Siehe [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#setup).

<a id="claude"></a>

### Claude

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Claude Code CLI** | Statuszeile | | | Zeigt den Zustand der CLI. Die Buttons **Install**, **Update**, **Switch to native installer** (Zum nativen Installer wechseln), **Cancel** und **Dismiss** erscheinen, wie der Zustand es braucht; ein **Install log** klappt auf. |
| **Claude Agent SDK** | Statuszeile | | | <kbd>Neu in 0.9.24</kbd> Das SDK, auf dem Claude-Chats laufen. Siehe [Zeilen der Agent-SDKs](#agent-sdk-rows). |
| **Relogin** (Neu anmelden) | Button | | | Startet aus dem Browser eine [Anmeldung](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#relogin) bei einem Claude-Konto: Anmeldeseite öffnen, den Code in das Feld **Paste the code from claude.ai** (Code von claude.ai einfügen) einfügen, **Submit code** (Code absenden). **Copy link** (Link kopieren) und **Cancel** liegen im selben Bereich. |
| **Logout** (Abmelden) | Button | | | [Meldet](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#logout) den Relay-Host nach einer Bestätigung bei Claude ab. |
| **Enable Claude for New Chat model selection** (Claude in der Modellauswahl für neue Chats aktivieren) | Schalter | Off | | Bietet Claude in **New Chat** an. Wirkt sofort. |
| **Commit attribution** (Commit-Zuschreibung) | Auswahl | OAR | OAR — Co-authored-by: Open Agent Relay (model); Vanilla — die eigene Zuschreibung von Claude Code; Off — keine Zuschreibung | Was [Commits und Pull Requests](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#attribution), die Claude erstellt, über ihren Autor sagen. |
| **Claude background command limit** (Limit für Claude-Hintergrundbefehle) <kbd>Neu in 0.9.12</kbd> | Schieberegler | 2 h | 30 Min. bis 8 h, in Schritten von 30 Minuten | Wie lange ein Befehl, den Claude im Hintergrund ausführt, dauern darf, bevor Claude Code ihn stoppt, wenn Claude ihm kein eigenes Timeout gibt. <kbd>Neu in 0.9.17</kbd> Es gilt auch für DeepSeek-Chats, die ebenfalls Claude Code ausführen, und <kbd>Neu in 0.9.18</kbd> für Claude-API-Chats. Siehe [Limit für Hintergrundbefehle](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#background-limit). |
| **Save Claude settings** (Claude-Einstellungen speichern) | Button | | | Speichert die Zuschreibung und das Limit für Hintergrundbefehle. |

Vor 0.9.43 hatte der Unter-Tab auch **Claude model ID** (Claude-Modell-ID).

Siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#setup) und seine
[CLI-Zeile](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#cli).

<a id="claude-api"></a>

### Claude API <kbd>Neu in 0.9.18</kbd>

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Claude Agent SDK** | Statuszeile | | | <kbd>Neu in 0.9.24</kbd> Das SDK, auf dem Claude-API-Chats laufen, dasselbe wie auf dem Unter-Tab **Claude**. Siehe [Zeilen der Agent-SDKs](#agent-sdk-rows). |
| **Enable Claude API for New Chat and the billing switch** (Claude API für neue Chats und den Abrechnungsschalter aktivieren) | Schalter | an nach dem ersten Speichern | nicht verfügbar, bis ein Key gespeichert ist | Bietet Claude API in [**New Chat**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider) und den [Abrechnungsschalter](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing) in Claude-Chats an. Wirkt sofort. |
| Das Key-Feld unter **Claude API**, *Claude Console API key…* (Claude-Console-API-Key…) | Passwortfeld | leer | | Dein Key. Wird auf dem Relay gespeichert und nie an Browser gesendet. Sobald ein Key gespeichert ist, zeigt das Feld *Saved API key (enter to replace)* (Gespeicherter API-Key, zum Ersetzen eingeben); lass es leer, um den gespeicherten Key zu behalten. |
| **Monthly cap in US dollars (optional)** (Monatslimit in US-Dollar, optional) | Zahl | leer, *No cap* (Kein Limit) | 0,01 bis 1.000.000 | Lehnt neue Turns auf dem Key ab, sobald die geschätzten Ausgaben dieses Monats es erreichen. Siehe [Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap). |
| **Save Claude API settings** (Claude-API-Einstellungen speichern) | Button | | | Speichert die Felder. Ein neuer Key liest die Modelle, die der Key nutzen darf. |
| **Refresh models** (Modelle aktualisieren) | Button | | | Fragt Anthropic erneut, welche Modelle der Key nutzen darf. |
| **Remove saved key** | Button | | | Löscht nach einer Bestätigung den Key und schaltet Claude API ab. Wird abgelehnt, solange eine Claude-API-Konversation eine Nachricht oder eine eingereihte hat. <kbd>Neu in 0.9.24</kbd> Welche Modelle an waren, bleibt für einen später hinzugefügten Key erhalten. |
| **Claude tab** (Claude-Tab) | Button | | | Öffnet den Unter-Tab **Claude**. Commit-Zuschreibung, das Limit für Hintergrundbefehle, die Effort-Stufen und das Kompaktierungsfenster teilt Claude API mit Claude; sie werden dort eingestellt. |

Vor 0.9.43 hatte der Unter-Tab auch **Default model** (Standardmodell).

Siehe [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#api-key).

<a id="claude-cloud"></a>

### Claude Cloud

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat** (Claude Cloud für neue Chats aktivieren) | Schalter | Off | abgelehnt, solange der Host keine Claude-Anmeldung hat | Bietet Claude Cloud in **New Chat** an und schaltet die Live-Kontozahlen in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#claude-cloud) (Verbrauch prüfen) ein. |
| **Claude login** (Claude-Anmeldung) | Button | | | Springt zum Unter-Tab **Claude**, wo die Anmeldung geändert wird. Wird zusammen mit der Kontozeile gezeigt, sobald die Einstellungen geladen sind. |
| **Cloud environment** (Cloud-Umgebung) | Auswahl | die erste aktive Umgebung des Kontos, gespeichert, wenn du Claude Cloud einschaltest | die Umgebungen des Kontos, angezeigt mit Name und ID | Die Umgebung, in der neue Cloud-Sessions [laufen](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#start). |
| **Save Claude Cloud settings** (Claude-Cloud-Einstellungen speichern) | Button | | | Speichert die Umgebung. |
| **Open claude.ai/code** (claude.ai/code öffnen) | Link | | | Öffnet claude.ai/code in einem neuen Tab. |

Vor 0.9.43 hatte der Unter-Tab auch **Default model** (Standardmodell).

Siehe [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#setup).

<a id="grok"></a>

### Grok

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Grok CLI** | Statuszeile | | | Zeigt den Zustand der CLI, mit **Install**, **Update**, **Switch to native installer**, **Cancel** und **Dismiss**, wie der Zustand es braucht. |
| **Sign in** (Anmelden) | Button | | | Startet auf dem Relay-Host eine [Anmeldung per Gerätecode](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#login). Der Bereich zeigt einen Link, **Copy link**, den zu bestätigenden Code und **Cancel**. |
| **Sign out** (Abmelden) | Button | | | [Meldet](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#logout) den Relay-Host nach einer Bestätigung bei Grok ab. |
| **xAI API key** (xAI-API-Key) | Passwortfeld | leer | 8 bis 512 druckbare ASCII-Zeichen, keine Leerzeichen | <kbd>Neu in 0.9.41</kbd> Ein [xAI-API-Key](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#api-key) für Grok-Chats, vor `XAI_API_KEY` und dem `grok login` verwendet. **Save key** (Key speichern) speichert ihn; **Remove saved key** (Gespeicherten Key entfernen), sichtbar, sobald ein Key gespeichert ist, fragt erst nach. Der Key bleibt auf dem Relay und wird nie zurückgezeigt; die Zeile unter dem Feld sagt, ob einer gespeichert ist und welche Zugangsdaten gelten. Einen anderen Key speichern oder ihn entfernen startet die laufenden Grok-Chats mit ihrer nächsten Nachricht neu. |
| **Enable Grok for New Chat model selection** (Grok in der Modellauswahl für neue Chats aktivieren) | Schalter | Off | | Bietet Grok in **New Chat** an. Wirkt sofort. |
| **Monthly allowance (USD)** (Monatliches Kontingent in USD) | Zahl | leer | 0 oder mehr, in Cent | Dein Monatsbudget, für die Anzeige des geschätzten Rests in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#grok). |
| **Billing resets on day of month** (Abrechnung startet neu am Monatstag) | Zahl | 1 | 1 bis 31 | Der Tag, an dem der Abrechnungszeitraum beginnt. |
| **Save allowances** (Kontingente speichern) | Button | | | Speichert beide Felder. |
| **Reset tracked spend** (Erfasste Ausgaben zurücksetzen) | Button | | | Löscht nach einer Bestätigung die für den Zeitraum gezählten Ausgaben. Nutze es nach einem Wechsel des Plans oder des Kontos. |

Vor 0.9.43 hatte der Unter-Tab auch **Grok model ID** (Grok-Modell-ID) und
**Save Grok settings** (Grok-Einstellungen speichern).

Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#setup) und sein
[Kontingent](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#allowance).

<a id="cursor"></a>

### Cursor

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Cursor SDK** | Statuszeile | | | <kbd>Neu in 0.9.24</kbd> Das SDK, auf dem Cursor-Chats laufen. Siehe [Zeilen der Agent-SDKs](#agent-sdk-rows). |
| **Cursor API key** (Cursor-API-Key) | Passwortfeld | leer | | Dein Key. Wird auf dem Relay gespeichert und nie an Browser gesendet. Lass es leer, um den gespeicherten Key zu behalten. |
| **Enable Cursor for New Chat model selection** (Cursor in der Modellauswahl für neue Chats aktivieren) | Schalter | an nach dem ersten Speichern | nicht verfügbar, bis ein Key gespeichert ist | Bietet Cursor in **New Chat** an. |
| **Save Cursor settings** (Cursor-Einstellungen speichern) | Button | | | Speichert den Key und liest die Modelle, die der Key nutzen kann. |
| **Remove saved key** | Button | | | Löscht nach einer Bestätigung den Key und schaltet Cursor ab. Wird abgelehnt, solange eine Cursor-Konversation eine Nachricht hat. <kbd>Neu in 0.9.24</kbd> Welche Modelle an waren, bleibt für einen später hinzugefügten Key erhalten. |
| **Cursor Models pool (USD)** (Pool Cursor Models in USD) | Zahl | leer | 0 oder mehr, in Cent | Monatliches Kontingent des Pools Cursor Models. |
| **Other Models pool (USD)** (Pool Other Models in USD) | Zahl | leer | 0 oder mehr, in Cent | Monatliches Kontingent des Pools Other Models. |
| **Billing resets on day of month** | Zahl | 1 | 1 bis 31 | Der Tag, an dem der Abrechnungszeitraum beginnt. |
| **Save allowances** | Button | | | Speichert die drei Felder. |
| **Reset tracked spend** | Button | | | Setzt nach einer Bestätigung die Erfassung auf einen neuen Ausgangswert. Nutze es nach einem Wechsel des Plans oder des Kontos. |
| **Dashboard session token (live plan bars)** (Dashboard-Session-Token, Live-Planbalken) | Passwortfeld | leer oder auf dem Host gefunden | | Der Wert des Cookies `WorkosCursorSessionToken`. Schaltet die Live-Balken *Included in plan* (Im Plan enthalten) in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#cursor) frei. |
| **Save token** (Token speichern) / **Remove** (Entfernen) | Buttons | | | Speichern das Token oder löschen es nach einer Bestätigung. |

Vor 0.9.43 hatte der Unter-Tab auch **Cursor model ID** (Cursor-Modell-ID).

Siehe [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29#setup) und seinen
[Verbrauch](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29#usage).

<a id="deepseek"></a>

### DeepSeek <kbd>Neu in 0.9.17</kbd>

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Claude Agent SDK** | Statuszeile | | | <kbd>Neu in 0.9.24</kbd> Das SDK, auf dem DeepSeek-Chats laufen, dasselbe wie auf dem Unter-Tab **Claude**. Siehe [Zeilen der Agent-SDKs](#agent-sdk-rows). |
| **Enable DeepSeek for New Chat model selection** (DeepSeek in der Modellauswahl für neue Chats aktivieren) | Schalter | an nach dem ersten Speichern | nicht verfügbar, bis ein Key gespeichert ist | Bietet DeepSeek in [**New Chat**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider) an. Wirkt sofort. |
| Das Key-Feld unter **DeepSeek**, *DeepSeek API key…* (DeepSeek-API-Key…) | Passwortfeld | leer | | Dein Key. Wird auf dem Relay gespeichert und nie an Browser gesendet. Sobald ein Key gespeichert ist, zeigt das Feld *Saved API key (enter to replace)*; lass es leer, um diesen Key zu behalten. Siehe [API-Key](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#api-key). |
| **Commit attribution** | Auswahl | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)*; *Off: no attribution* (Aus: keine Zuschreibung) | Was Commits, die in DeepSeek-Chats entstehen, über ihren Autor sagen. |
| **Monthly budget (optional)** (Monatsbudget, optional) | Zahl | leer | 0 oder mehr, in Cent; leer oder 0 für kein Budget | Das Budget, an dem die Karte in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#deepseek) die geschätzten Ausgaben dieses Kalendermonats (UTC) misst. Siehe [Monatsbudget](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#monthly-budget). |
| **Budget currency** (Budgetwährung) | Auswahl | USD ($) für ein neues Budget | USD ($); CNY (¥); The balance's currency (may change) (Währung des Guthabens, kann sich ändern) | Die Währung des Monatsbudgets. |
| **Starting balance (optional)** (Startguthaben, optional) | Zahl | leer | 0 oder mehr, in Cent; leer oder 0, um ab dem Guthaben nach der letzten Aufladung zu messen, die das Relay gesehen hat | Der Betrag in der Währung des Guthabens, ab dem der Guthabenbalken der Karte misst, z. B. deine erste Aufladung. Beim Speichern wird das Guthaben gelesen. Eine spätere Aufladung ersetzt ihn; der Tab sagt dann, dass er nicht mehr genutzt wird, bis du wieder einen Betrag eingibst. Siehe [Startguthaben](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#starting-balance). |
| **Advanced → Base URL** (Erweitert → Basis-URL) | URL | leer: `https://api.deepseek.com` | `https://`, oder `http://` nur auf diesem Rechner; kein Benutzername, kein Passwort, keine Query, kein Fragment | Eine andere Adresse für die API von DeepSeek, z. B. ein Proxy. Der Key wird dorthin gesendet und nirgendwo sonst hin. |
| **Save DeepSeek settings** (DeepSeek-Einstellungen speichern) | Button | | | Speichert die Felder. Ein neuer Key oder eine neue Basis-URL liest die Modelle, die DeepSeek auflistet. |
| **Remove saved key** | Button | | | Löscht nach einer Bestätigung den Key und schaltet DeepSeek ab. Wird abgelehnt, solange eine DeepSeek-Konversation eine Nachricht oder eine eingereihte hat. <kbd>Neu in 0.9.24</kbd> Welche Modelle an waren, bleibt für einen später hinzugefügten Key erhalten. |
| **Import usage export** (Verbrauchsexport importieren) | Zwei Dateifelder, **Amount file** (Betragsdatei) und **Cost file** (Kostendatei), sowie ein Button | | die beiden CSV-Dateien des Verbrauchsexports von DeepSeek | Importiert die eigenen Zahlen von DeepSeek für die Tage der Verbrauchskarte, die sie abdecken. Die Zeile darunter sagt, was importiert wurde. Siehe [Verbrauchsexport importieren](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#import-usage-export). |

Vor 0.9.43 hatte der Unter-Tab auch **Default model** (Standardmodell).

Siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29).

<a id="tools"></a>

## Tools <kbd>Neu in 0.9.46</kbd>

Welche Tools neue Sessions bekommen: die eigenen Tools von OAR (`relay_tool`
und `preview`) und die Arten der eingebauten Tools der CLI: **Shell**, **Edit
files** (Dateien bearbeiten), **Read files** (Dateien lesen), **Web**,
**Sub-agents** (Subagents) und **Skills**. Eine Tabelle hat eine Zeile pro Tool
und eine Spalte für **Global** und für jeden eingerichteten Provider (Claude,
Claude API, DeepSeek, Copilot, Cursor, Grok); die Zelle eines Providers ist
**On** (An), **Off** (Aus) oder **Global** (folgt der globalen Spalte), und
**—**, wo sich die eingebauten Tools dieses Providers nicht schalten lassen.
Sessions von Claude Cloud und OpenAI Image haben keine OAR-Tools und daher
keine Tool-Auswahl. Gespeichert auf dem Relay.

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="OAR-Einstellungen auf dem Tab Tools: eine Tabelle mit den Zeilen relay_tool, preview, Shell, Edit files, Read files, Web, Sub-agents und Skills und den Spalten Global, Claude, Claude API, DeepSeek, Copilot, Cursor und Grok; bei DeepSeek steht Shell auf Off, Grok zeigt einen Strich für seine eingebauten Tools und Cursor für Skills, unter jedem Anbieter ein Knopf Apply und darunter Set all sessions to default"></picture></a>

- **Änderungen gelten für neue Sessions.** Eine Session behält die Tools, mit
  denen sie angelegt wurde. **Set all sessions to default** (Alle Sessions auf
  Standard setzen) und **Apply to <provider> sessions** (Auf
  <provider>-Sessions anwenden) geben den offenen Sessions diese Standards,
  nach einer Bestätigung, die sagt, wie viele sich ändern; laufende Turns
  behalten ihre Tools, bis sie enden.
- Der Unter-Tab jedes Providers unter [Providers](#providers) sagt, was eine
  neue Session bekommt, etwa *Tools for new sessions: built-in tools on*.
- Die Tools einer einzelnen Session schaltest du im Tab **🧰 Tools** ihres
  Fensters 🧠; siehe [Kontextfenster](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#tools).
- Das Relay lehnt Aufrufe von `relay_tool` und `preview` einer Session ab, bei
  der sie aus sind (403 `TOOL_DISABLED`); die Aufrufe des Besitzers sind nicht
  betroffen. Sessions von Claude, Claude API und DeepSeek verbergen die
  ausgeschalteten Tools außerdem vor dem Agent; ihre CLI startet einmal neu
  und setzt fort, wenn sich die Auswahl ändert.
- **Copilot, Cursor und Grok** lassen ebenfalls weg, was aus ist, ab dem
  nächsten Turn derselben Session. Copilot lässt die eingebauten Tools der
  ausgeschalteten Arten weg und lehnt ihre Aufrufe ab. Cursor nimmt sie aus
  dem Toolset des Agents; seine Subagents behalten ihre eigenen Tools, außer
  **Sub-agents** ist ebenfalls aus, und **Skills** lässt sich dort nicht
  schalten; seine Bilderzeugung zählt als **Edit files**, weil sie das Bild in
  den Workspace schreibt. Die eigenen eingebauten Tools von Grok lassen sich
  nicht schalten, sein `relay_tool` und `preview` schon.
- **Agents** können die Tools einer Session mit `relay_tool` setzen, nie über
  diese Standards hinaus; siehe [Die Tools einer Session](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#session-tools).
- **Eine Auswahl, keine Sandbox.** Das Relay setzt die Schalter oben durch;
  eine Session mit eingeschaltetem **Shell** kann trotzdem vieles davon mit
  Befehlen erledigen. Siehe [Grenzen dieses Schutzes](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#not-closed).

<a id="relays"></a>

## Relays

Die eigenen Einstellungen dieses Relays, Kopplung mit anderen OAR-Relays und
was Agents über Relays hinweg tun dürfen. Alle Bedienelemente werden auf dem
Relay gespeichert. <kbd>Neu in 0.9.26</kbd> Der Tab beginnt mit dem Namen und der
Adresse dieses Relays und den zwei Neustart-Einstellungen.

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Relay name** | Text | leer | bis zu 60 Zeichen | Der Name der [installierten App](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#name) auf jedem Gerät und der Name, unter dem [gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#identity) dieses Relay kennen. Solange er leer ist, heißt die App `OAR` und gekoppelte Relays sehen den Hostnamen des Rechners. <kbd>Neu in 0.9.26</kbd> Das leere Feld zeigt diesen Hostnamen als Platzhalter, wo es vorher `OAR` zeigte, und eine Umbenennung auf einem anderen Gerät erscheint in offenen Settings, ohne sie neu zu öffnen. Wird gespeichert, wenn du das Feld verlässt; leeren setzt ihn zurück. |
| **Public address** | Text | leer; der Platzhalter des Felds zeigt die Adresse der Seite, die du offen hast, außer sie ist `localhost` | eine `https://`-Adresse (einfaches `http://` nur auf Loopback und in privaten Netzwerken) | Wie andere Relays dieses erreichen. Wird gespeichert, wenn du das Feld verlässt. Nötig für **Also add this relay there** (Dieses Relay auch dort hinzufügen); ist es noch leer, wenn du ein Relay hinzufügst, wird die Adresse der Seite gespeichert, von der aus du koppelst. Siehe [Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#identity). |
| **After a relay restart, tell interrupted sessions to carry on** | Schalter | Off | | <kbd>Neu in 0.9.13</kbd> Eine Session, deren Turn ein Relay-Neustart endgültig abgeschnitten hat, bekommt vom Relay, sobald es wieder da ist, eine Notiz, die den Agent bittet, zu prüfen, woran er war, und weiterzumachen. Deine Nachricht wird nie erneut gesendet; untätige, archivierte und pausierte Sessions bekommen nichts. Siehe [Eine unterbrochene Session weitermachen lassen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#carry-on). |
| **Ask after a queued relay restart has waited** | Auswahl | 30 Min. | 5 Min., 10 Min., 15 Min., 30 Min., 1 h, 2 h, 4 h, No limit | <kbd>Neu in 0.9.13</kbd> Ein eingereihter Relay-Neustart wartet auf die laufenden Turns und hält neue Nachrichten so lange zurück. Nach dieser Zeit fragt das Banner, ob jetzt neu gestartet, weiter gewartet oder abgebrochen werden soll; es startet nie neu, während Turns laufen, und startet weiterhin neu, sobald sie enden. *No limit* wartet, bis die Turns enden. Siehe [Wenn das Warten lange dauert](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#max-wait). |
| **Accept prompts from other relays' agents** (Prompts von Agents anderer Relays annehmen) | Schalter | On | | Ist es aus, können Agents auf gekoppelten Relays Sessions hier weiter lesen, aber keine Prompts senden, keine Sessions starten, keine Fragen beantworten und keine Turns stoppen. Siehe [Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#inbound). |
| **Agents may start and use sessions on this relay** (Agents dürfen auf diesem Relay Sessions starten und nutzen) | Schalter | Off | | Lässt Agents mit dem Tool `relay_tool` andere Sessions auf diesem Relay starten und nutzen. Der erste in einer Konversation fragt nach deiner [Freigabe](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#approval). Wird gezeigt, sobald das Relay mit seinen Einstellungen antwortet. Siehe [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#setup). |
| **Longest wait per tool call** (Längste Wartezeit pro Tool-Aufruf) | Schieberegler | 10 Min. | 2 bis 60 Min., in Schritten von 1 Min. | Wie lange ein Agent in einem Aufruf [auf eine Session warten](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#waiting) darf, auf diesem Relay oder einem gekoppelten. Wirkt unabhängig davon, ob der Schalter darüber an ist. Ein Hinweis neben dem Schalter nennt, wie viele Sessions pro Konversation gleichzeitig arbeiten dürfen. |
| **Loop guard** (Schleifenschutz) | Zahl | 30 (*Ask after 30 prompts*, Nach 30 Prompts fragen) | 0 oder 10 bis 500 in Schritten von 10; 0 ist *Never ask* (Nie fragen) | <kbd>Neu in 0.9.28</kbd> Wie viele Prompts der Agent einer Konversation an andere Agents senden darf, hier oder auf einem gekoppelten Relay, ohne eine Nachricht von dir, bevor der nächste dich fragt. Eine Änderung wirkt sofort. Wirkt unabhängig davon, ob der Schalter darüber an ist. Siehe [Der Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard-setting). |
| **Loop guard off for:** (Schleifenschutz aus für) | Liste | leer | | <kbd>Neu in 0.9.28</kbd> Die Konversationen, für die du auf einer Karte des Schleifenschutzes **Allow for this session** (Für diese Session erlauben) geantwortet hast, jede mit **Revoke** (Widerrufen), das den Schleifenschutz dort wieder fragen lässt. |
| **Agent rights: Create session groups** (Agent-Rechte: Session-Gruppen anlegen) | Zwei Optionen | Ask (Fragen) | Ask, Always allow (Immer erlauben) | <kbd>Neu in 0.9.34</kbd> Ob ein Agent eine Session-Gruppe anlegen darf, die es noch nicht gibt, wenn er eine Session startet oder verschiebt. **Ask** zeigt eine Karte im Turn des Agents mit **Allow once**, **Allow for this session**, **Always allow** und **No** (Nein); **Always allow** lässt jeden Agent auf diesem Relay das ohne Nachfrage tun. Siehe [Session-Gruppen für Agents](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups). |
| **Create session groups allowed for:** (Session-Gruppen anlegen erlaubt für) | Liste | leer | | <kbd>Neu in 0.9.34</kbd> Die Sessions, für die du auf dieser Karte **Allow for this session** gewählt hast, die neueste zuerst, jede mit **Revoke**, das die Karte dort wieder fragen lässt. Eine solche Session endet mit ihrer Konversation, wenn sie archiviert oder gelöscht wird. |
| **Agent rights: Create projects** (Agent-Rechte: Projekte anlegen) | Zwei Optionen | Ask | Ask, Always allow | <kbd>Neu in 0.9.35</kbd> Ob ein Agent auf diesem Relay ein Projekt anlegen darf. **Ask** zeigt eine Karte im Turn des Agents; **Always allow** lässt jeden Agent auf diesem Relay das ohne Nachfrage tun. Darunter die Sessions, für die du **Allow for this session** gewählt hast, die neueste zuerst, jede mit **Revoke**. Siehe [Was deine Erlaubnis braucht](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#rights). |
| **Agent rights: Plan milestones and slices** (Agent-Rechte: Meilensteine und Slices planen) | Zwei Optionen | Ask | Ask, Always allow | <kbd>Neu in 0.9.35</kbd> Ob ein Agent ein Projekt planen darf: Name oder Ziel ändern, Meilensteine und Slices hinzufügen, umordnen und verwerfen, eine verworfene Slice zurückholen und die Notizen einer Slice ändern; <kbd>Neu in 0.9.45</kbd> und eine Pipeline mit `project:` in ihrem Header mit einem Projekt verknüpfen; siehe [Läufe in ein Projekt spiegeln](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#project). **Ask** und **Always allow** wirken wie oben. Darunter die Sessions, für die du **Allow for this session** gewählt hast, die neueste zuerst, jede mit **Revoke**. Siehe [Was deine Erlaubnis braucht](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#rights). |
| **Agent rights: Close, park and unpark milestones** (Agent-Rechte: Meilensteine abschließen, parken und wieder aufnehmen) | Zwei Optionen | Ask | Ask, Always allow | <kbd>Neu in 0.9.35</kbd> Ob ein Agent einen Meilenstein abschließen darf, und <kbd>Neu in 0.9.36</kbd> ihn parken und wieder aufnehmen. Vor 0.9.36 hieß es **Close milestones** (Meilensteine abschließen). **Ask** und **Always allow** wirken wie oben. Darunter die Sessions, für die du **Allow for this session** gewählt hast, die neueste zuerst, jede mit **Revoke**. Siehe [Was deine Erlaubnis braucht](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#rights). |
| **Agent rights: Create pipelines** (Agent-Rechte: Pipelines anlegen) | Zwei Optionen | Ask | Ask, Always allow | <kbd>Neu in 0.9.45</kbd> Ob ein Agent auf diesem Relay eine Pipeline anlegen darf. **Ask** (Fragen) zeigt eine Karte im Turn des Agents (**Allow once**, **Allow for this session**, **Always allow**, **No**); **Always allow** (Immer erlauben) lässt jeden Agent auf diesem Relay es ohne Nachfrage tun. Eine bestehende Pipeline zu ändern, auszuführen oder zu steuern fragt auf einer eigenen Karte. Siehe [Die Ausführungsfreigabe](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#grant). |
| **Remote relays** (Remote-Relays) | Liste | leer | | Die gekoppelten Relays. Jede Zeile hat ein Menü **Agents may** (Agents dürfen) mit *Read only* (Nur lesen), *Read and prompt* (Lesen und Prompts senden) und *Full* (Vollzugriff). Dazu kommen die Buttons **Check** (Prüfen) und **Remove** sowie ein Link **Open** (Öffnen), wenn das Relay eine nutzbare Adresse hat. Siehe [Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#agents-may). <kbd>Neu in 0.9.27</kbd> Eine Markierung sagt, wie sich das Relay anmeldet: **Keyed** (Per Key gekoppelt), **Legacy token** (Altes Token), **Old version** (Alte Version), **One way** (Einseitig), **Inbound only** (Nur eingehend) oder **Re-add from link** (Über Link neu hinzufügen), mit *N refused claims since start*, falls es welche gab; die Buttons **Re-pair** (Neu koppeln), **Renew key** (Key erneuern) und **Revoke key** (Key widerrufen) wirken auf seine Keys, und **Confirm** (Bestätigen) übernimmt eine geänderte Adresse oder Relay-ID. Siehe [Keys und Neukopplung](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#keys). <kbd>Neu in 0.9.39</kbd> Jede Zeile, auch Zeilen „Nur eingehend“, hat **may use my linked browsers** (darf meine verknüpften Browser nutzen), standardmäßig aus: Die Agents dieses Relays dürfen die mit diesem Relay verknüpften Browser nutzen, und ihr eigener Benutzer erlaubt dort trotzdem jede Konversation auf einer Karte. Siehe [Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#paired). <kbd>Neu in 0.9.45</kbd> Jede Zeile hat außerdem **run pipeline scripts for it** (Pipeline-Skripte dafür ausführen; standardmäßig aus): Die Pipelines jenes Relays dürfen hier ihre Skript-Schritte ausführen und die Pipelines dieses Relays aufrufen, als Benutzer dieses Relays; dafür braucht es *Full* in beide Richtungen: die Berechtigung *Full* für jenes Relay hier, und die Berechtigung jenes Relays für dieses ebenfalls *Full*. Siehe [Schritte auf einem gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#paired). |
| **This browser on your paired relays** (Dieser Browser auf deinen gekoppelten Relays) | Liste | | | <kbd>Neu in 0.9.27</kbd> Pro gekoppeltem Relay **Sign in there** (Dort anmelden) und **Turn on push there** (Push dort einschalten), jeweils in einem neuen Fenster: Jedes Relay hat seine eigene Anmeldung und seine eigenen Push-Geräte. Ein Relay auf dem Host dieser Seite mit einem anderen Port wird markiert: Die beiden teilen sich ein Anmelde-Cookie und melden sich gegenseitig ab. |
| **Add a relay** (Relay hinzufügen) | Text | leer | | Die Webadresse des anderen Relays. Drück Enter oder **Add** (Hinzufügen). |
| **Token of the other relay** (Token des anderen Relays) | Passwortfeld | versteckt | | Wird nach **Use a different token** (Anderes Token verwenden) gezeigt, oder wenn das andere Relay nicht angenommen hat, was dieses Relay gesendet hat. <kbd>Neu in 0.9.27</kbd> Nötig, wenn die eingefügte Adresse kein `?token=` trägt: Dieses Relay sendet nie sein eigenes Token. Einmal genutzt, nie behalten. |
| **Use a different token** | Button | | | Zeigt das Token-Feld. |
| **Also add this relay there** | Checkbox | Angehakt | | Koppelt in beide Richtungen: Das andere Relay bekommt die öffentliche Adresse dieses Relays. <kbd>Neu in 0.9.27</kbd> Mit 0.9.27 oder neuer auf beiden meldet sich danach jedes Relay mit einem eigenen Key beim anderen an. Ohne Haken ist die Kopplung einseitig: Das andere Relay gibt diesem einen Key und führt es als **Inbound only**. |
| **Add** | Button | | | Koppelt das Relay. |

<a id="security"></a>

## Security (Sicherheit) <kbd>Neu in 0.9.27</kbd>

Wer dieses Relay nutzen kann: die angemeldeten Browser, ein Anmeldelink für ein
weiteres Gerät und das Relay-Token. Agents und gekoppelte Relays können diesen
Tab nicht öffnen. Wie das funktioniert, steht auf [Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29). <kbd>Neu in 0.9.45</kbd> Außerdem die Secrets von Pipelines und der Pipeline-Ordner.

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Browsers signed in** (Angemeldete Browser) | Liste | | | Jeder Browser mit einer Session hier, dieser zuerst, markiert mit *this browser* (dieser Browser): Name, wann und wie er sich angemeldet hat, zuletzt gesehen, letzte Adresse, oder *this host (forwarded for …)* (dieser Host, weitergeleitet für …) bei einem, der über einen Proxy oder Tunnel auf dem Relay-Host kam. Pro Zeile: **Rename** (Umbenennen) und **Sign out**. Siehe [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#settings). |
| **Sign out all other browsers** (Alle anderen Browser abmelden) | Button | | | Beendet nach einer Bestätigung jede Session außer der dieses Browsers. |
| **Sign out this browser** (Diesen Browser abmelden) | Button | | | Beendet nach einer Bestätigung die Session dieses Browsers und zeigt das Anmeldefeld. |
| **Make a sign-in link** (Anmeldelink erstellen) | Button | | | Erzeugt einen Link, der einen weiteren Browser anmeldet, einmal, innerhalb von 10 Minuten, mit **Copy** (Kopieren) und **Show QR code** (QR-Code zeigen). Ein neuer Link beendet den vorigen. Siehe [Weiteres Gerät anmelden](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device). |
| **Generate new relay token** (Neues Relay-Token erzeugen) | Button | | | Fragt erst und zeigt dann einmal ein neues Relay-Token, mit **Show** (Anzeigen), **Save in password manager** (Im Passwortmanager speichern), **Copy** und **Copy pairing link** (Kopplungslink kopieren), und die gekoppelten Relays, die es noch brauchen. Das alte Token funktioniert sofort nicht mehr. Eine Markierung *Recommended* (Empfohlen) steht daneben, solange ein neues Token empfohlen ist. Siehe [Ein neues Relay-Token erzeugen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#rotate). |
| **Secrets** | Liste und Formular | leer | **Name**: ein Großbuchstabe, dann bis zu 63 Großbuchstaben, Ziffern oder `_`; **Value** (Wert): bis zu 8.192 Zeichen; 200 Secrets | <kbd>Neu in 0.9.45</kbd> Werte, die die http-Schritte einer Pipeline als `{{ secret.NAME }}` nutzen. **Save** (Speichern) speichert einen Namen mit seinem Wert, und das Speichern eines vorhandenen Namens ersetzt seinen Wert. Die Liste zeigt nur die Namen und wann jeder gesetzt, geändert und zuletzt benutzt wurde; ein Wert wird nie wieder gezeigt. <kbd>Neu in 0.9.47</kbd> Unter jedem Namen eine eigene Beschreibung (welcher Bot, welche Plattform), reiner Text bis zu 200 Zeichen: Klick sie an, um sie zu bearbeiten; Enter oder das Verlassen des Felds speichert, Escape behält, was da war, und eine leere löscht sie. Siehe [Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#file). |
| **Safe folders** (Sichere Ordner) <kbd>Neu in 0.9.46</kbd> | Liste und Formular mit **Folder** (Ordner), **Label** (Bezeichnung) und **Add** (Hinzufügen) | leer | vollständige Pfade (unter Windows mit Laufwerk); kein Netzwerk- oder Gerätepfad, kein Segment `.git`, keine Wurzel, nicht dein Home-Ordner oder ein Ordner, der ihn enthält, und nicht der Daten- oder Config-Ordner des Relays | Ordner, in denen ein Löschen, für das Claude Code deine Freigabe verlangt (`rm`, `rmdir`, `Remove-Item`), ohne die Karte Safety check läuft, wenn jeder Pfad, den es nennt, ein vollständiger Pfad echt unterhalb eines davon ist. Jeder andere Safety check behält seine Karte. Nur Sessions von Claude, Claude API und DeepSeek. Siehe [Sichere Ordner](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#safe-folders). |
| **Pipeline folder** (Pipeline-Ordner) | Text | leer: der Workspace-Stammordner | der absolute Pfad eines vorhandenen Ordners; unter Windows mit Laufwerksbuchstaben oder Netzwerkfreigabe | <kbd>Neu in 0.9.45</kbd> Der Ordner, auf den Pipeline-Arbeit beschränkt ist: Skript-Schritte, Arbeitsordner von Executors mit Platzhaltern und Spiegeldateien müssen darin liegen, statt im Workspace-Stammordner. **Save** wendet ihn auf die Schritte an, die von da an starten; ihn zu leeren führt zum Workspace-Stammordner zurück. Schreibgeschützt, wenn `COPILOT_PIPELINE_ROOT` ihn setzt. In `config.json` als `pipelineRoot` gespeichert. Siehe [Der Pipeline-Ordner](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#folder). |
| **Direct prompts from host scripts** (Direkte Prompts aus Host-Skripten) <kbd>Neu in 0.9.47</kbd> | Schalter | Aus | | Lässt ein Skript auf diesem Rechner, das das CLI-Token (`oar agent-token`) nutzt, eine Session mit `POST /api/message` prompten, ohne `relay_tool`. Solche Prompts umgehen den Schleifenschutz, die Hop- und Ratenlimits, die Karte des Ask-Modus und die Modellprüfung und werden so eingereiht, wie die Session steht. Das eigene Agent-Token einer Session bleibt abgelehnt. Ein Agent mit einer Shell auf diesem Rechner kann ebenfalls ein CLI-Token ausgeben. Siehe [Prompts von Agents und Skripten](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#prompts). |

<a id="browser-link"></a>

## Browser link (Browser-Verknüpfung) <kbd>Neu in 0.9.39</kbd>

Verknüpft die OAR-Browser-Erweiterung auf diesem Rechner mit dem Relay, damit
Agents sich die Tabs ansehen können, die du darin freigibst. Wie das
funktioniert, steht unter [Browser-Verknüpfung](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29).

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Agents may use linked browsers** (Agents dürfen verknüpfte Browser nutzen) | Schalter | Aus | | Auf dem Relay gespeichert. Ist er an, fragt dich der erste `browser`-Aufruf eines Agents in einer Konversation trotzdem auf einer Karte: **Allow once** (Einmal erlauben), **Allow for this session** (Für diese Session erlauben) oder **No** (Nein). Ist er aus, wird jeder Aufruf abgelehnt. <kbd>Neu in 0.9.41</kbd> Die Tab-Ereignisse (`browser_tab_shared`, `browser_tab_unshared`) folgen ihm auch: Solange er aus ist, abonniert sie kein Agent, und ihn auszuschalten verwirft die, die noch auf diesem Relay warten. Siehe [Die Einstellung und die Karte](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#allow). |
| **Make a pairing code** (Kopplungscode erstellen) | Schaltfläche | | | Unter **Link a browser** (Browser verknüpfen). Erstellt einen Code für die Erweiterung, mit **Copy** (Kopieren); er gilt einmal, 10 Minuten lang, und ein neuer ersetzt den letzten. |
| **Relay URL for the extension** (Relay-URL für die Erweiterung) | Text | | | Die Adresse, die du in die Erweiterung einträgst, auf `127.0.0.1`: Die Erweiterung verknüpft sich nur über Loopback. |
| **Linked browsers** (Verknüpfte Browser) | Liste | leer | | Jeder verknüpfte Browser: seine Bezeichnung, *Connected* oder *Not connected* (verbunden oder nicht verbunden), wann er verknüpft und zuletzt gesehen wurde, seine Erweiterungs-ID und, solange er verbunden ist, die Tabs, die er freigibt, mit Site, Titel und Modus: *look* oder *debug*, *paused*. **Revoke** (Widerrufen) entfernt die Verknüpfung und schließt ihre Verbindung. <kbd>Neu in 0.9.44</kbd> Ein Eintrag, der nicht verbunden ist und zu dessen Browsernamen es eine spätere Kopplung gibt, zeigt *replaced* (ersetzt) mit dem Zeitpunkt dieser Kopplung. Jeder andere Eintrag sagt *Share from the copy with this ID. Another copy of the extension cannot reach agents.* Zwei verbundene Browser mit demselben Namen arbeiten beide, und keiner wird gekennzeichnet. Siehe [Einen Browser verknüpfen](https://github.com/oar-sh/oar/wiki/Browser-Verkn%C3%BCpfung-%28DE%29#linking). |

<a id="previews"></a>

## Previews

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Maximum live previews** (Maximale Zahl an Live-Previews) <kbd>Neu in 0.9.32</kbd> | Schieberegler | 8, oder `previews.maxLive` | 0 bis 128 | Wie viele [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#manage) gleichzeitig aktiv sein dürfen, für das ganze Relay. Wirkt sofort, ohne Neustart. Senkst du den Wert, wird keine geschlossen: Neue werden abgelehnt, bis weniger aktiv sind. Bei 0 wird keine neue Preview veröffentlicht. Einmal gespeichert, gilt er vor `previews.maxLive` in `config.json`. Nur du kannst ihn ändern. |
| **Live previews** (Live-Previews) | Liste | leer | | Jede auf diesem Relay veröffentlichte [Preview](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#manage), über alle Konversationen hinweg. Jede Zeile hat **Open**, **Copy link** und **Close** und <kbd>Neu in 0.9.11</kbd> sagt, wann die Preview veröffentlicht und zuletzt geöffnet wurde. Eine Preview, die das Relay bei seinem Start nicht prüfen konnte, wird als nicht ausgeliefert aufgeführt. Previews laufen nicht von selbst ab und überstehen einen Relay-Neustart; sie bleiben, bis du sie schließt oder ihre Konversation löschst. Jeder Link ist öffentlich. |

<a id="sharing"></a>

## Sharing (Teilen) <kbd>Neu in 0.9.11</kbd>

Deine [geteilten Konversationen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) und was ihre Links zeigen. Alle Bedienelemente werden
auf dem Relay gespeichert und gelten für jeden Link.

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Shared conversations** (Geteilte Konversationen) | Liste | leer | | Jede Konversation, die einen Link hat, mit dem Zeitpunkt, an dem sie geteilt und zuletzt geöffnet wurde, wie oft und von wie vielen Betrachtern. Pro Zeile: **Copy link**, **Renew link** (Link erneuern), **Stop sharing** (Teilen beenden) und **Access log** (Zugriffsprotokoll). Siehe [Deine geteilten Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#manage). |
| **Store viewer IP addresses** (IP-Adressen der Betrachter speichern) | Schalter | On | | Ob neue Einträge im [Zugriffsprotokoll](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#access-log) die IP-Adresse des Betrachters behalten. Beim Abschalten wird angeboten, die bereits gespeicherten Adressen zu entfernen. |
| **Paths and file names** (Pfade und Dateinamen) | Drei Optionen | Hide the path, show the file name (Pfad ausblenden, Dateinamen zeigen) | Show every path and file name (Alle Pfade und Dateinamen zeigen); Hide the path, show the file name; Hide paths and file names (Pfade und Dateinamen ausblenden) | Was geteilte Links von den Pfaden des Relay-Hosts zeigen. Siehe [Pfade und Dateinamen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#paths). |

Previews müssen zuerst auf dem Relay eingerichtet werden; siehe
[preview](https://github.com/oar-sh/oar/wiki/preview-%28DE%29#setup).

<a id="notifications"></a>

## Notifications (Benachrichtigungen)

[Push-Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29) werden pro Gerät eingestellt. Die Seite muss über HTTPS (oder
`localhost`) geöffnet sein, und der Browser muss Web Push unterstützen, sonst
sagt der Abschnitt, warum er nicht nutzbar ist. Benachrichtigungen werden nur
gesendet, solange kein Gerät die App im Vordergrund hat. Alle Bedienelemente
werden auf dem Relay gespeichert, getrennt für jedes Gerät.

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Enable push notifications on this device** (Push-Benachrichtigungen auf diesem Gerät aktivieren) | Schalter | Off | | Fragt den Browser nach der Berechtigung und abonniert dieses Gerät. Beim Abschalten bleibt das Abonnement erhalten, und es wird nichts mehr gesendet. |
| **Include conversation title** (Titel der Konversation einschließen) | Schalter | Off | | Fügt der Benachrichtigung den Titel der Konversation hinzu. |
| **Message preview** (Nachrichtenvorschau) | Auswahl | None (generic text) (Keine, allgemeiner Text) | None (generic text); Truncated (Gekürzt); Full text (Volltext) | Wie viel von der Nachricht die Benachrichtigung zeigt. |
| **Preview length (characters)** (Vorschaulänge in Zeichen) | Zahl | 80 | 20 bis 500 | Länge einer gekürzten Vorschau. Nur aktiv mit **Truncated**. |
| **Questions from the agent** (Rückfragen des Agents) | Schalter | On | | Benachrichtigt, wenn ein Agent dir eine [Frage](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) stellt. Kurze Auswahlen (bis zu drei) werden zu Buttons in der Benachrichtigung. |
| **Turn completed** (Turn abgeschlossen) | Schalter | On | | Benachrichtigt, wenn ein Turn fertig ist. Wird nicht gesendet für einen Turn, den der Agent eines anderen Relays gestartet hat, oder für einen Turn, der auf ein Relay-Ereignis antwortet. |
| **Turn failed** (Turn fehlgeschlagen) | Schalter | On | | Benachrichtigt, wenn ein Turn fehlschlägt. Dieselben Ausnahmen wie bei **Turn completed**. |
| **Boards (plan reviews)** (Boards, Plan-Prüfungen) | Schalter | On | | Benachrichtigt, wenn ein [Plan-Board](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29#notifications) auf Prüfung wartet. |
| **CLI went offline** (CLI ist offline gegangen) | Schalter | Off | | Benachrichtigt, wenn das Relay seine Verbindung zum CLI-Host verliert. Immer allgemeiner Text. |
| **Host suspend fired or was dropped** (Host-Ruhezustand ausgelöst oder verworfen) | Schalter | On | | Benachrichtigt, wenn ein eingereihter [Host-Ruhezustand](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29#notification) ausgelöst oder verworfen wird. Sein Text wird gezeigt, egal was **Message preview** sagt. |
| **A new browser signed in (sent even while the app is open)** (Ein neuer Browser hat sich angemeldet, auch bei offener App gesendet) | Schalter | On | | <kbd>Neu in 0.9.27</kbd> Benachrichtigt, wenn sich ein anderer Browser bei diesem Relay anmeldet, auch während ein Gerät die App offen hat, nie an den neuen Browser. Sie hat eine Aktion **Sign it out** (Abmelden). Siehe [Hinweise auf neue Anmeldungen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** (Relay pausiert, seine Platte nimmt nichts mehr an, und wieder aufgenommen) | Schalter | On | | <kbd>Neu in 0.9.46</kbd> Benachrichtigt, wenn das Relay pausiert (höchstens einmal alle 15 Minuten) und wenn es weiterläuft. Siehe [Relay pausiert](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold). |
| **Queued relay restart waited its maximum time** (Eingereihter Relay-Neustart hat die Höchstzeit gewartet) | Schalter | On | | <kbd>Neu in 0.9.13</kbd> Benachrichtigt, wenn ein eingereihter Relay-Neustart die Zeit aus [**Ask after a queued relay restart has waited**](#relays) gewartet hat und fragt, was zu tun ist. Sein Text wird gezeigt, egal was **Message preview** sagt. |
| **Devices** (Geräte) | Liste | leer | | Jedes abonnierte Gerät mit seiner letzten Zustellung. Pro Zeile: **Rename** und **Revoke** (Widerrufen). |

Die Schalter für Ereignisse und die Bedienelemente für den Inhalt sind
deaktiviert, bis dieses Gerät aktiviert ist.

<a id="bots"></a>

## Bots <kbd>Neu in 0.9.42</kbd>

Die [Telegram-Bots](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) dieses Relays, eine Karte pro Bot. Alles hier wird
auf dem Relay gespeichert; das Token eines Bots liegt in seiner
Secrets-Datei.

| Element | Art | Standard | Bereich oder Optionen | Was es tut |
|---|---|---|---|---|
| **Bot token** (Bot-Token), **Add bot** (Bot hinzufügen) | Passwortfeld, Knopf | leer | `<digits>:<secret>` | Fügt einen Bot mit seinem Token hinzu. Das Relay prüft das Token bei Telegram; es wird nie wieder angezeigt, und das Feld wird sofort geleert. |
| **Name (optional)** (Name, optional) <kbd>Neu in 0.9.43</kbd> | Text | leer: der Name des Bots in Telegram | höchstens 60 Zeichen | Ein eigener Name für den Bot, unter **Bot token**. Bleibt das Feld leer, nimmt der Bot den in BotFather gesetzten Namen, sonst seinen Benutzernamen. Vor 0.9.43 stand im Formular zuerst **Name**. |
| **Make a start code** (Startcode erstellen) | Knopf | | | Ein Code, der einmal und 10 Minuten lang gilt, mit seinem `t.me`-Link, um [deinen Chat zu verknüpfen](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#link). Ein verknüpfter Bot hat stattdessen **Unlink chat** (Chat trennen). |
| Polling-Zustand, **Restart polling** (Polling neu starten) | Statuszeile, Knopf | | | Ob der Bot Telegram abfragt; ein gestopptes Polling sagt, warum und seit wann. |
| **Forward urgent cards** (Dringende Karten weiterleiten) | Schalter | An | | Fragen, die ein Agent als dringend markiert hat. Siehe [Was der Bot schickt](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#notices). |
| **Forward all ask cards** (Alle Ask-Karten weiterleiten) | Schalter | Aus | | Jede Frage, die dir ein Agent stellt. |
| **Forward errors** (Fehler weiterleiten) | Schalter | Aus | | Gescheiterte Turns und gestoppte Worker. |
| **Skip while the app is open** (Auslassen, solange die App offen ist) | Schalter | Aus | | Nichts wird geschickt, solange OAR in einem Browser offen ist. |
| **Linked sessions** (Verknüpfte Sessions) <kbd>Neu in 0.9.47</kbd> | Auswahlliste | **Every reply** (Jede Antwort) | **Every reply**, **Agent decides** (Agent entscheidet) | Eine Zeile je Session, die mit dem Bot verknüpft ist: was diese Session schickt. Siehe [Link-Modus](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#link-mode). |
| **Switch to webhook** (Auf Webhook umstellen), **Switch to polling** (Auf Polling umstellen) | Knopf | Polling | | Siehe [Webhook-Modus](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#webhook). |
| **Replace token** (Token ersetzen) | Knopf | | | Das neue Token des Bots nach einem Widerruf bei BotFather; der Chat bleibt verknüpft. |
| **Remove bot** (Bot entfernen) | Knopf | | | Löscht den Bot, sein Token und seine Verknüpfungen, nach einer Rückfrage. |

<a id="features"></a>

## Features (Funktionen)

Der Tab **Features** wurde in 0.9.28 entfernt. Seine Schalter, **Session worker
routing** (Session-Worker-Routing), **Continuation answer routing** (Routing von
Fortsetzungsantworten) und **Generated-image continuity** (Kontinuität
generierter Bilder), sind immer an: Jede Konversation hat einen eigenen
[Worker-Prozess](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#worker), eine Antwort auf
eine Frage wird gegen die Konversation, die Fortsetzung und den Worker der
Frage geprüft, und [**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-edit)
(Dieses Bild bearbeiten) ist immer da. Der reservierte **Worker fallback
restart** (Worker-Neustart als Fallback) hatte keine Wirkung und ist ebenfalls
weg.

Ein gespeicherter Wert, eine Variable `COPILOT_REMOTE_…` und ein Key
`features` in `config.json` werden ignoriert. Ein Relay, bei dem ein Schalter
auf aus stand, läuft mit ihm an und meldet das einmal beim Start in seinem
Log. Eine Seite, die vor dem Update geladen wurde, zeigt in ihrem Tab Features
*Failed to load feature flags from the relay.*, bis du sie neu lädst. Siehe
[Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#flags).

<a id="restart"></a>

## Was einen Neustart braucht

| Änderung | Wirkt |
|---|---|
| **Loop guard** <kbd>Neu in 0.9.28</kbd> | Sofort, auch für eine Zählung, die schon läuft. |
| **Relogin**, **Logout**, **Sign in**, **Sign out** | Für neue Sessions. Laufende Claude- oder Grok-Sessions behalten das vorige Konto, bis ihre Worker neu starten. |
| **Max turn duration**, **Background task timeout** | Sofort, ohne Neustart. Ein laufender Worker übernimmt das neue Timeout mit seiner nächsten Nachricht. |
| **Commit attribution** | Mit der nächsten Nachricht einer laufenden Claude-, Claude-API- oder DeepSeek-Session. |
| Ein neuer **DeepSeek API key** (DeepSeek-API-Key) <kbd>Neu in 0.9.17</kbd> | Laufende DeepSeek-Worker werden gestoppt, auch mitten in einem Turn, und ihre nächste Nachricht startet sie mit dem neuen Key. |
| Ein neuer **Claude API key** (Claude-API-Key) <kbd>Neu in 0.9.18</kbd> | Laufende Claude-API-Worker werden gestoppt, auch mitten in einem Turn, und ihre nächste Nachricht startet sie mit dem neuen Key. |
| **Enable … for New Chat** (… für neue Chats aktivieren), Keys | Für neue Konversationen. Was mit Konversationen passiert, die noch keine Nachricht gesendet haben, steht auf der Seite des jeweiligen Providers. |
| **Update** | Das Relay startet sich selbst neu, sobald kein Turn läuft. |
| Alles andere | Sofort. |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/settings/">oar.sh/de/docs/reference/settings/</a>. Änderungen hier werden überschrieben.</sub>
