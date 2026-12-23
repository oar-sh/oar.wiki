<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Los-proveedores-de-un-vistazo-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%83%90%E3%82%A4%E3%83%80%E3%83%BC%E3%81%AE%E6%A6%82%E8%A6%81-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E4%BE%9B%E5%95%86%E4%B8%80%E8%A7%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%BE%9B%E6%87%89%E5%95%86%E4%B8%80%E8%A6%BD-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Provider ist der Agent hinter einer Konversation. OAR betreibt acht davon:
GitHub Copilot, OpenAI mit deinem eigenen Key (mit OpenAI Image), Claude,
Claude API, Claude Cloud, Cursor, Grok und DeepSeek. Sie teilen sich denselben
Chat, dieselbe Queue, denselben Verlauf und denselben Dateibrowser. Was sich
unterscheidet: wo der Agent läuft, was er von dir braucht und welche Funktionen
er unterstützt. Diese Seite stellt die Provider nebeneinander.

<a id="providers"></a>

## Die Provider

**GitHub Copilot.** <kbd>Neu in 0.9.30</kbd> Wird ein- und ausgeschaltet wie die
anderen: Ein Relay, das schon in Gebrauch war, behält es eingeschaltet, und ein
neues Relay startet nur dann mit eingeschaltetem Copilot, wenn die Copilot CLI
installiert und einmal gelaufen ist. Der Agent läuft auf dem
Rechner des Relays, in einem Headless-Worker pro Konversation auf dem SDK, das
mit der Copilot CLI kommt, und nutzt dort die Anmeldung der CLI. <kbd>Neu in 0.9.28</kbd>
Der Unter-Tab **Copilot** kann die CLI installieren und aktualisieren. Vor
0.9.28 konnte Copilot auch auf einer Extension-Engine laufen, gewählt in diesem
Unter-Tab; sie wurde entfernt. Siehe
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29).

**OpenAI (BYOK).** Der Copilot-Agent, gerichtet auf einen OpenAI-kompatiblen
Endpunkt mit deinem eigenen API-Key. Er braucht den Key und
nimmt optional eine Basis-URL, alles im Unter-Tab **OpenAI**. Er läuft auf dem
Copilot-Worker, daher muss die Copilot CLI auf dem Rechner des Relays
installiert und einmal ausgeführt sein. Siehe [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29).

**OpenAI Image (BYOK).** Ein Chat, dessen Antworten Bilder sind. Es läuft kein
Agent: Das Relay ruft die OpenAI Images API selbst auf, mit demselben Key. Auch
sein Worker ist der von Copilot, daher braucht er ebenfalls die installierte
Copilot CLI. Unter einem erzeugten Bild arbeitet
[**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-edit) (Dieses Bild bearbeiten) daran weiter.

**Claude.** Das Claude Agent SDK, in einem Worker pro Konversation auf dem
Rechner des Relays. Es nutzt die dortige Claude-Anmeldung, die du im Unter-Tab
**Claude** wechseln kannst, daher gibt es keinen Key einzugeben. Schalte es mit
**Enable Claude for New Chat model selection** (Claude in der Modellauswahl für
neue Chats aktivieren) ein. Siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29).

**[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29)** <kbd>Neu in 0.9.18</kbd>**.** Derselbe
Claude-Agent, abgerechnet über einen API-Key der Claude Console statt über dein
Abo. Füge den Key im Unter-Tab **Claude API** ein. Ein Claude-Chat kann
zwischen Turns zwischen Abo und Key wechseln, und ein optionales Monatslimit
stoppt die Ausgaben auf dem Key.

**Claude Cloud** <kbd>Neu in 0.9.7</kbd>**.** Experimentell und standardmäßig aus. Claude
Code läuft in einer Sandbox bei Anthropic, auf einem eigenen Klon eines
GitHub-Repositorys, und die Ergebnisse kommen als Branches zurück. Nichts auf
deinem Rechner ist dafür sichtbar. Es braucht die Claude-Anmeldung des
Relay-Rechners (ein claude.ai-Konto) mit verbundenem GitHub und wird über
dieses Konto abgerechnet. Schalte es mit **Enable Claude Cloud for New Chat**
(Claude Cloud für neue Chats aktivieren) ein. Siehe
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29).

**[Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29).** Das Cursor Agent SDK, in einem Worker
pro Konversation auf dem Rechner des Relays. Es braucht deinen Cursor-API-Key,
eingefügt im Unter-Tab **Cursor**, und **Enable Cursor for New Chat model
selection** (Cursor in der Modellauswahl für neue Chats aktivieren).

**[Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29).** Die Grok CLI, gesteuert auf dem Rechner des
Relays mit dem Konto, bei dem die CLI angemeldet ist. Im Unter-Tab **Grok**
kannst du dich an- und abmelden oder <kbd>Neu in 0.9.41</kbd> einen xAI-API-Key speichern. Schalte es mit **Enable Grok for New Chat
model selection** (Grok in der Modellauswahl für neue Chats aktivieren) ein.

**[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29)** <kbd>Neu in 0.9.17</kbd>**.** Claude Code auf
dem Rechner des Relays, gerichtet auf die Anthropic-kompatible API von DeepSeek
mit deinem DeepSeek-API-Key, daher hat es die unten genannten
Claude-Funktionen. Es braucht keine Claude-Anmeldung und keine eigene CLI:
Füge den Key im Unter-Tab **DeepSeek** ein. Turns werden über das
DeepSeek-Konto abgerechnet.

<a id="sdk-contacts"></a>

## Was die Agent-SDKs kontaktieren

OAR selbst schickt nichts irgendwohin außer der Update-Prüfung, die aus ist, bis
du sie einschaltest; siehe [Was deinen Rechner verlässt](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29#leaves).
Die drei Agent-SDKs, die OAR ausführt, und die CLIs, die mit ihnen kommen,
sprechen vom Rechner des Relays aus mit ihren eigenen Diensten, sobald ein Chat
von ihnen läuft:

- **Copilot** (die Copilot CLI und das SDK, das mit ihr kommt): der
  Copilot-Dienst von GitHub, mit der Anmeldung der Copilot CLI auf dem Rechner
  des Relays. Chats mit OpenAI (BYOK) führen dieselbe Runtime gegen den
  OpenAI-kompatiblen Endpunkt aus, den du einstellst.
- **Claude, Claude API und DeepSeek** (`@anthropic-ai/claude-agent-sdk`, das
  Claude Code mitbringt): die API von Anthropic, mit der Claude-Anmeldung des
  Rechners oder mit dem API-Key der Claude API; DeepSeek-Chats stattdessen am
  Endpunkt von DeepSeek. In Chats mit Claude und der Claude API macht Claude Code
  außerdem eigene Aufrufe an Anthropic, für Update-Prüfungen, Telemetrie und
  Fehlerberichte, wie überall. Ein DeepSeek-Chat schaltet diese ab; siehe
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29).
- **Cursor** (`@cursor/sdk`): das Backend von Cursor, `api2.cursor.sh`, mit
  deinem Cursor-API-Key. Der Agent läuft dort, und seine Tools laufen über das
  SDK auf dem Rechner des Relays. Das SDK enthält den JavaScript-Client von
  Statsig, eine Abhängigkeit, die es fest vorgibt, um Feature-Flags zu lesen. In
  der Version, die OAR mitbringt, startet dieser Client mit ausgeschaltetem
  Event-Logging und blockiertem eigenem Netzverkehr und bezieht seine Flags vom
  Backend von Cursor. Paket-Scanner führen ihn trotzdem als Telemetrie. Es gibt
  keine Einstellung, die ihn weglässt, außer Cursor nicht zu nutzen.

<kbd>Neu in 0.9.24</kbd> Keins davon ist im Paket von OAR. Die Copilot CLI installierst du
selbst, und das Relay lädt die SDKs von Claude und Cursor nur für einen
Provider, den du einrichtest oder nutzt, von npm; siehe
[Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks).

<a id="switching-on"></a>

## Provider einschalten

Öffne [**Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#providers) (Einstellungen → Provider). Der Tab hat einen Unter-Tab pro Provider,
in dieser Reihenfolge: **Copilot**, **OpenAI**, **Claude**, **Claude API**,
**Claude Cloud**, **Grok**, **Cursor**, **DeepSeek**. Jeder enthält die
Einstellungen des Providers, seine Anmeldung und den Schalter, der ihn in
**New Chat** (Neuer Chat) anbietet. OpenAI und OpenAI Image teilen sich den
Unter-Tab **OpenAI**.

Jede Konversation nutzt einen Provider. Du wählst ihn beim Start der
Konversation, und nach der ersten Nachricht bleibt er bei ihr. Die
Beschriftung des Eingabebereichs zeigt **🔒**, seine Einstellungen sagen,
welcher Provider es ist, und bieten nur die Modelle dieses Providers an. Für einen anderen Provider startest du eine weitere Konversation.
<kbd>Neu in 0.9.18</kbd> Die einzige Ausnahme: Ein Claude-Chat kann [zwischen Abo und
Claude-API-Key wechseln](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing) und
behält dabei seine Session. Siehe
[Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider).

<kbd>Neu in 0.9.30</kbd> Einen Provider auszuschalten oder seinen Key zu entfernen lässt
keine Konversation zu einem anderen Provider wechseln. Einen
Provider auszuschalten nimmt ihn aus **New Chat** heraus; einen Key zu
entfernen tut das auch. Eine Konversation, die noch keine Nachricht gesendet
hat, behält ihren Provider, und ihre erste Nachricht geht dann wie in einem
begonnenen Chat dieses Providers. Siehe
[Ein ausgeschalteter Provider](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#switched-off).
Vor 0.9.30 wechselten solche Konversationen zu Copilot.

<a id="matrix"></a>

## Was jeder Provider kann

OpenAI (BYOK) ist der Copilot-Agent und hat daher die Copilot-Spalten. OpenAI
Image steht nicht in der Tabelle: siehe den Abschnitt nach den Anmerkungen.

Claude API ist der Claude-Agent mit anderer Abrechnung und hat daher die
Claude-Spalte, mit zwei Unterschieden: keine Pause am Nutzungslimit und eine
eigene Karte in Check Usage (Verbrauch prüfen).

| | Copilot | Claude | Claude Cloud | Cursor | Grok | DeepSeek |
|---|---|---|---|---|---|---|
| Laufenden Turn nachsteuern | Ja | Ja | Nein | Nein | Nein | Ja |
| Rückfrage-Karten | Ja | Ja | Ja | Ja | Nein | Ja |
| Fragen mit Mehrfachauswahl | Ja | Ja | Ja | Ja | Nein | Ja |
| Plan-Board | Ja | Ja | Nein | Ja | Ja | Ja |
| Leiste für Hintergrund-Tasks | Ja | Ja | Nein | Nein | Ja | Ja |
| Subagent-Ansicht | Teilweise | Ja | Teilweise | Teilweise | Teilweise | Ja |
| Relay-Modi | Ja | Ja | Nein | Ja | Nur Prompt | Ja |
| Anhänge | Ja | Ja | Nur Bilder | Ja | Nur Pfade | Ja |
| Angewiesen, Medien in Antworten einzubetten | Ja | Ja | Nein | Ja | Ja | Ja |
| Anzeige des Kontextfensters | Ja | Ja | Ja | Ja | Ja | Ja |
| Karte in Check Usage | Ja | Ja | Ja | Ja | Ja | Ja |
| Automatische Kompaktierung | Ja | Ja | Nur Zeile | Nicht angezeigt | Nicht angezeigt | Ja |
| `relay_tool` | Ja | Ja | Nein | Ja | Ja | Ja |
| `preview` | Nur API | Ja | Nein | Ja | Ja | Ja |
| Arbeitsordner und Dateibrowser | Ja | Ja | Nein | Ja | Ja | Ja |
| Fortsetzen nach einem Neustart | Ja | Ja | Ja | Ja | Ja | Ja |

Anmerkungen zur Tabelle:

- **Nachsteuern.** Bei den Providern mit *Ja* geht eine Nachricht, die während
  eines Turns gesendet wird, in diesen Turn, und der Senden-Button heißt
  **Steer** (Nachsteuern). Bei den anderen wartet die Nachricht hinter dem Turn,
  und der Button heißt **Queue** (Einreihen). Siehe
  [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29) und
  [Während ein Turn läuft](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#sending).
- **Plan-Board.** Das Board **Plan ready for review** (Plan bereit zur Prüfung)
  erscheint, wenn ein Agent im Modus *plan* einen Plan fertigstellt. Bei
  Copilot erscheint es auch in *ask*, wenn im Turn nichts
  genehmigt wurde. Von seinen Buttons schaltet **Implement in
  autopilot** (Im Autopilot umsetzen) die Konversation auf *autopilot*,
  **Stop here and prompt myself** (Hier aufhören, ich prompte selbst) auf
  *agent*, und **Stop here** (Hier aufhören) lässt den Modus unverändert. Ein
  Claude-Cloud-Chat hat keine Relay-Modi und daher kein Plan-Board. Siehe
  [Das Plan-Board](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29).
- **Leiste für Hintergrund-Tasks.** Die [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel)
  des Eingabebereichs listet Arbeit, die die Antwort überdauert, die sie
  gestartet hat. Ein Claude-Cloud-Agent kann Hintergrundarbeit haben, und ihre
  Ergebnisse kommen als Fortsetzungsantworten, aber es gibt keine Leiste.
  <kbd>Neu in 0.9.12</kbd> Die Zeile eines Shell-Befehls öffnet seine
  [Konsole](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#console). Die Leiste von Grok
  listet seine Terminals, die länger als zwei Sekunden laufen.
- **Subagent-Ansicht.** Sie [öffnet die Überlegungen, Tool-Aufrufe und die
  Antwort eines Subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#viewer).
  Claude und DeepSeek zeichnen alles auf. Bei den anderen Providern zeigt sie,
  was der Provider meldet, daher kann die Aufzeichnung Lücken haben. Der eigene
  Antworttext eines Claude-Cloud-Subagents wird nicht veröffentlicht. Einen
  einzelnen Subagent stoppen geht bei Claude und DeepSeek für Subagents im
  Hintergrund und bei Copilot für Hintergrund-Tasks.
  Sonst stoppst du den ganzen Turn.
- **Relay-Modi.** *Nur Prompt* heißt, dass der Modus den Agent als Anweisung
  erreicht und nichts ihn durchsetzt. *Ja* bei Claude, DeepSeek und Cursor
  heißt, dass *plan* der eigene Plan-Modus des SDK ist; die anderen Modi sind
  Anweisungen. Wie jeder Provider einen Modus umsetzt, steht unter
  [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#by-provider).
- **Anhänge.** Claude Cloud nimmt nur Bilder (JPEG, PNG, GIF oder WebP, bis
  zu 5 MB je Bild) und lehnt einen Turn mit jedem anderen Anhang ab. Bei Grok
  erreichen Dateien den Agent als Pfade im Nachrichtentext, nicht als Inhalt.
  Bei Copilot, Claude und Cursor werden Bilder bis
  5 MB inline gesendet, andere Dateien als Referenzen oder Pfade übergeben, die
  der Agent liest. DeepSeek macht es auf DeepSeek Flash genauso; DeepSeek V4
  Pro nimmt keine Bilder und bekommt sie als Pfade.
- **Angewiesen, Medien in Antworten einzubetten.** Agents wird gesagt, dass sie
  [ein Bild, Video oder eine Audiodatei inline
  zeigen](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#media-in-replies) können, indem sie den
  absoluten Pfad als Markdown-Bild schreiben. Claude Cloud bekommt diese
  Anweisung nicht.
- **Anzeige des Kontextfensters.** Der [Button **🧠**](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog)
  zeigt, wie viel des Fensters belegt ist. Claude und DeepSeek zeigen genaue
  Kategorien. Copilot zeigt eine gröbere Aufteilung. Ein Claude-Cloud-Chat
  meldet nach jedem Turn eine Zahl, ohne Kategorien.
- **Karte in Check Usage.** [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29)
  hat einen Tab pro Provider, der Verbrauch meldet. OpenAI (BYOK) hat keinen
  eigenen Tab: Aus einem OpenAI-Chat öffnet sich der Dialog auf dem ersten Tab.
  Die Zahlen von Cursor sind Schätzungen gegen Kontingente, die du einträgst.
  Grok zeigt den aktuellen Plan-Verbrauch, wenn das Konto ihn meldet, plus eine
  Schätzung, wenn du ein Monatsbudget einträgst. Claude Cloud zeigt das
  Cloud-Guthaben des Kontos. DeepSeek zeigt das Guthaben des Kontos und eine
  Schätzung der DeepSeek-Ausgaben dieses Relays, siehe
  [die Verbrauchskarte von DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#usage-card).
  Claude API zeigt eine Schätzung der Ausgaben dieses Relays auf dem Key, siehe
  [die Verbrauchskarte von Claude
  API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#usage-card). Verbrauchszeilen pro Antwort
  gibt es nur bei Copilot.
- **Automatische Kompaktierung.** *Ja* bei Claude und DeepSeek heißt, dass du
  ein Auto-Kompaktierungsfenster einstellen kannst; DeepSeek kompaktiert bei 400K,
  wenn du keins einstellst. Bei Copilot zeigen
  Aktivitätszeilen sie an. *Nur Zeile* heißt, dass Claude Cloud eine Zeile
  zeigt, wenn die Session eine Kompaktierung meldet. *Nicht angezeigt* heißt,
  dass OAR eine Kompaktierung weder auslöst noch markiert. `/compact`
  funktioniert bei jedem Provider gleich. Siehe
  [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#by-provider).
- **`relay_tool` und `preview`.** Das sind die eigenen
  [Agent-Tools](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29) von OAR. Bei Copilot hat der
  Agent kein Tool `preview` und bekommt stattdessen gesagt, wie
  er die Preview-API des Relays aufruft. Siehe
  [Agent-Tools → Nach Provider](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29#by-provider).
  [`/preview`](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#command) im Eingabebereich zu tippen
  funktioniert bei jedem Provider.
- **Arbeitsordner und Dateibrowser.** Ein Claude-Cloud-Agent arbeitet auf
  einem Klon in einer Sandbox, daher gibt es kein Arbeitsverzeichnis zum
  Ändern und keinen Session-Ordner zum
  [Durchsuchen](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29). **Repository** und **Branch**
  treten an die Stelle des Ordners.
- **Fortsetzen nach einem Neustart.** Was jeder Provider fortsetzt, steht
  unter
  [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#by-provider).

<a id="openai-image"></a>

### OpenAI Image

Ein Bild-Chat hat keine der oben genannten Agent-Funktionen. Das Relay erzeugt
die Bilder, daher gibt es keine Agent-Tools, keine Relay-Modi (sie haben keine
Wirkung), kein Plan-Board und keine Hintergrund-Tasks. **New Chat** fragt nach
**Quality** (Qualität) und **Size** (Größe), wo andere Provider nach dem
Reasoning-Effort fragen.

<a id="cli"></a>

## Die CLI eines Providers installieren oder aktualisieren

Manche Provider führen ein Kommandozeilenprogramm auf dem Rechner des Relays
aus. Fehlt es, würde ein Turn sonst fehlschlagen, und du bräuchtest eine Shell
auf diesem Rechner. Die Unter-Tabs **Copilot**, **Claude** und **Grok** haben
deshalb oben eine CLI-Zeile, die die installierte Version und ihren Ort zeigt.
Die Zeilen heißen **GitHub Copilot CLI**, **Claude Code CLI** und **Grok CLI**.
Cursor hat keine Zeile, weil es keine CLI braucht. DeepSeek und Claude API
haben auch keine: Sie nutzen den Claude-Code-Build des Agent SDK oder den, den
die Zeile **Claude Code CLI** installiert hat.

| CLI | Buttons |
|---|---|
| **Grok CLI** | **Install** (Installieren), wenn sie fehlt, **Update** (Aktualisieren), wenn sie da ist |
| **Claude Code CLI** | **Install**, **Update** und **Switch to native installer** (Zum nativen Installer wechseln) |
| **GitHub Copilot CLI** | <kbd>Neu in 0.9.28</kbd> **Install**, wenn sie fehlt, **Update**, wenn sie da ist. Vor 0.9.28 hatte die Zeile keine Buttons. Siehe [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install) |

Was die Buttons tun:

- **Install** und **Update** fragen zuerst nach einer Bestätigung. Die
  Bestätigung nennt den genauen Befehl und den Ordner, in den er schreibt. Die
  Befehle sind die Installations-Einzeiler der Hersteller und deren eigene
  `update`-Befehle, fest im Relay hinterlegt: Nichts, was du tippst, erreicht
  eine Shell. Sie laufen auf dem Rechner des Relays als Benutzer des Relays,
  nie mit `sudo`.
- Die Ausgabe läuft live in die Leiste. Den Dialog zu schließen oder von einem
  anderen Gerät zuzusehen verliert sie nicht. Auf einem Relay läuft immer nur
  eine Installation gleichzeitig.
- Wenn sie fertig ist, findet das Relay das Programm und nutzt es ohne Neustart
  für neue Sessions. Sessions, die schon liefen, behalten das Programm, mit dem
  sie gestartet sind.
- <kbd>Neu in 0.9.28</kbd> Für Copilot führt **Install** unter Linux und macOS das
  Installationsskript von GitHub aus und installiert nur einen Download, den
  das Skript gegen die Prüfsummendatei des Releases geprüft hat; unter Windows
  führt es `npm install -g @github/copilot` aus. Danach führt das Relay einmal
  `copilot --version` aus, weil das SDK, auf dem Copilot-Chats laufen, erst nach
  dem ersten Lauf der CLI existiert. Anmelden musst du dich trotzdem einmal in
  einem Terminal auf dem Rechner des Relays, mit `copilot`.
- **Switch to native installer** erscheint nur bei Claude, wenn
  `claude doctor` meldet, dass eine npm-Installation in einem Ordner liegt, in
  den der Benutzer des Relays nicht schreiben kann. Es führt `claude install`
  aus. Die npm-Kopie bleibt, wo sie ist.

<a id="failure-buttons"></a>

## Buttons an Fehlerantworten

Wenn ein Turn aus einem von wenigen bekannten Gründen fehlschlägt, trägt die
Fehlerantwort Buttons, die direkt zur Lösung führen:

| Die Antwort sagt | Buttons |
|---|---|
| Die Grok CLI fehlt | **Install Grok CLI** (Grok CLI installieren; öffnet dieselbe Bestätigung wie der Unter-Tab), **Grok settings** (Grok-Einstellungen) |
| Grok ist nicht angemeldet | **Sign in to Grok** (Bei Grok anmelden), **Grok settings** |
| Claude ist nicht angemeldet, oder das Claude-Konto hat den Turn abgelehnt (Abrechnung, Organisation nicht zugelassen, Konto gesperrt, Verifizierung erforderlich, kein Zugriff) | **Claude settings** (Claude-Einstellungen) |
| DeepSeek hat den Turn wegen des Guthabens abgelehnt (`relay.deepseek-balance`) | **Top up DeepSeek** (DeepSeek aufladen), **DeepSeek settings** (DeepSeek-Einstellungen) |
| DeepSeek hat den API-Key nicht akzeptiert (`relay.deepseek-api-key`) | **DeepSeek settings** |
| <kbd>Neu in 0.9.18</kbd> Ein Claude-API-Turn lief nicht: kein Key, Claude API aus oder Monatslimit erreicht (`relay.claude-api-not-configured`, `relay.claude-api-cap-reached`) | **Claude API settings** (Claude-API-Einstellungen), **Switch to subscription** (Zum Abo wechseln) |
| <kbd>Neu in 0.9.18</kbd> Anthropic hat einen Claude-API-Turn abgelehnt: der Key, das Guthaben, die Abrechnung, ein Ausgaben- oder Ratenlimit | **Claude API settings**, **Add funds** (Guthaben hinzufügen), **Console billing** (Console-Abrechnung) oder **Console limits** (Console-Limits), je nach Fall; siehe [die Fehlercodes von Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#errors) |

**Grok settings**, **Claude settings** und **DeepSeek settings** öffnen den
passenden Unter-Tab unter **Settings → Providers**. **Top up DeepSeek** öffnet
die Aufladungsseite von DeepSeek; siehe
[die Fehlercodes von DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#errors). Für Claude
findest du dort [**Relogin**](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#relogin) (Neu anmelden)
und das angezeigte Konto. Andere Fehler haben keinen Button.

<a id="choosing"></a>

## Einen Provider wählen

- Wähl **Claude Cloud**, wenn der Agent an einem GitHub-Repository arbeiten
  soll, ohne deinen Rechner anzufassen. Er sieht nur, was gepusht ist, und
  seine Ergebnisse kommen als Branches zurück.
- Wähl **Claude API**, um Claude-Chats mit einem Console-Key zu betreiben,
  abgerechnet pro Token, oder um einen Claude-Chat auf dem Key fortzusetzen,
  wenn das Nutzungslimit des Abos erreicht ist.
- Wähl **Claude**, **Claude API**, **DeepSeek** oder **GitHub Copilot**, wenn du einen laufenden Turn nachsteuern und Hintergrund-Tasks in
  der Task-Leiste verfolgen willst.
- **Grok** hat keine Rückfrage-Karten: Ein Agent, der eine Antwort braucht,
  fragt im Text seiner Antwort.
- Wähl **OpenAI Image**, um Bilder zu erzeugen oder zu bearbeiten.
- Wähl **OpenAI (BYOK)**, um den Copilot-Agent gegen deinen eigenen
  OpenAI-kompatiblen Endpunkt und Key laufen zu lassen.
- Wähl **Cursor**, um die Modelle deines Cursor-Kontos zu nutzen. Es braucht
  einen API-Key und keine CLI.
- Wähl **DeepSeek**, um den Agent von Claude Code auf den Modellen von DeepSeek
  laufen zu lassen, bezahlt aus einem DeepSeek-Guthaben. Sein Thinking lässt
  sich nicht abschalten.
- **Claude**, **Claude API** und **DeepSeek** sind die einzigen Provider mit
  einer Einstellung für das Auto-Kompaktierungsfenster und der vollständigen
  Aufzeichnung eines Subagents.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/overview/">oar.sh/de/docs/providers/overview/</a>. Änderungen hier werden überschrieben.</sub>
