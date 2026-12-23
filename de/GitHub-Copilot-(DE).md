<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/GitHub-Copilot) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

GitHub Copilot nutzt die Copilot CLI, die auf dem Relay-Host angemeldet ist.
<kbd>Neu in 0.9.30</kbd> Es hat einen Schalter wie die anderen Provider: Ein Relay, das
schon in Gebrauch war, behält es eingeschaltet, und ein neues Relay startet
nur dann mit eingeschaltetem Copilot, wenn die Copilot CLI installiert und
einmal gelaufen ist (siehe [Copilot ein- und ausschalten](#switch)). Jede Konversation
läuft in einem Headless-Worker auf dem SDK, das mit der Copilot CLI kommt. Er
bietet dir Nachsteuern, eine [Task-Leiste für Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel)
und [Fragen mit Mehrfachauswahl](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#several).

OpenAI mit deinem eigenen Key und OpenAI Image laufen auf demselben Worker,
daher gelten die Teile dieser Seite über die CLI und den Worker auch für sie.
Key und Modelle stehen auf der Seite [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29).

<a id="needs"></a>

## Was du brauchst

- **Die Copilot CLI**, angemeldet, auf dem Relay-Host. Installiere sie über
  [**Settings → Providers → Copilot**](#install) (Einstellungen → Provider →
  Copilot) oder mit `npm install -g @github/copilot`, führ dann einmal
  `copilot` in einem Terminal auf dem Relay-Host aus und melde dich an. Dein
  GitHub-Konto braucht einen Copilot-Plan, der Copilot CLI enthält. Chats mit
  OpenAI und OpenAI Image brauchen die CLI installiert und einmal ausgeführt,
  aber nicht angemeldet.
- **Copilot CLI 1.0.113 oder neuer.** <kbd>Neu in 0.9.33</kbd> Das Copilot SDK hat in
  1.0.113 geändert, wie eine Session aufgesetzt wird, und OAR steuert nur diese
  Art. Mit einer älteren CLI schlägt ein Turn mit Copilot, OpenAI oder OpenAI
  Image fehl, mit *The installed Copilot SDK … is older than 1.0.113, which this
  OAR needs. Update the Copilot CLI …*, und die Modellliste und der Import von
  Sessions brechen mit derselben Meldung ab. Aktualisiere mit **Update**
  (Aktualisieren) in [**Settings → Providers → Copilot**](#install) oder mit
  `copilot update` auf dem Relay-Host, und sende dann erneut; das Relay braucht
  keinen Neustart.
- **Keinen Neustart des Relays.** <kbd>Neu in 0.9.28</kbd> Das Relay sucht die Runtime
  der CLI jedes Mal, wenn der Worker einer Konversation mit Copilot, OpenAI
  oder OpenAI Image startet. Eine CLI, die installiert oder aktualisiert wird,
  während das Relay läuft, nutzt also schon der nächste Chat.
- **Die GitHub CLI (`gh`), angemeldet** (optional), nur für die Copilot-Karte in
  [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#copilot) (Verbrauch prüfen). Ein
  Token in `GH_TOKEN` oder `GITHUB_TOKEN` geht auch.

<a id="install"></a>

### Die CLI aus den Einstellungen installieren und aktualisieren <kbd>Neu in 0.9.28</kbd>

Oben in [**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#copilot)
zeigt die Zeile **GitHub Copilot CLI**, ob die CLI installiert ist, ihre
Version und wo sie liegt. Ihre Buttons hängen vom Zustand ab:

| Button | Wann | Was er tut |
|---|---|---|
| **Install** (Installieren) | Keine CLI gefunden | Bittet dich um Bestätigung und nennt dabei den Befehl und den Ordner, in den er schreibt. Unter Linux und macOS führt er das Installationsskript von GitHub aus (`curl -fsSL https://raw.githubusercontent.com/github/copilot-cli/main/install.sh \| bash`) und legt `copilot` in `~/.local/bin` ab. Unter Windows führt er `npm install -g @github/copilot` aus. |
| **Update** (Aktualisieren) | CLI gefunden | Bittet dich um Bestätigung und führt dann `copilot update` aus. |
| **Cancel** (Abbrechen) / **Dismiss** (Schließen) | Während ein Lauf läuft / nachdem er geendet hat | Stoppt den Lauf / räumt das Ergebnis weg. |

- **Nur geprüfte Downloads.** Unter Linux und macOS wird nichts installiert,
  wenn das Skript den Download nicht gegen die Prüfsummendatei des Releases
  geprüft hat. Dafür braucht der Relay-Host `sha256sum` oder `shasum`. Lief die
  Prüfung nicht, schlägt die Installation fehl, und ein früheres `copilot`
  bleibt, wie es war. Unter Windows prüft npm das Paket gegen den
  Integritäts-Hash der Registry.
- **Kein Terminal, keine Änderungen am Profil.** Das Skript läuft ohne
  Terminal und fragt deshalb nie, ob es dein Shell-Profil ändern darf. Das
  Relay findet `copilot` in `~/.local/bin`, auch wenn dieser Ordner nicht in
  deinem `PATH` liegt.
- **Der erste Lauf.** Das SDK existiert erst nach dem ersten Lauf der CLI. Nach
  einer Installation oder einem Update führt das Relay einmal `copilot
  --version` aus, was die CLI entpackt und einige Sekunden dauern kann, und
  zählt den Lauf erst als erledigt, wenn es danach das SDK findet. Ein
  Copilot-Chat, der danach startet, nutzt es.
- **Eine anders installierte Kopie.** `copilot update` schreibt in deinen
  Benutzer-Cache, nie in den Ordner, in dem die CLI installiert ist. **Update**
  funktioniert deshalb auch für eine CLI, die mit npm, Homebrew oder in einen
  Systemordner installiert wurde. Eine solche Kopie wird über die Einstellungen
  weder neu installiert noch entfernt; die Zeile sagt das. Ein `copilot`, das
  nicht im `PATH` des Relays, in `~/.local/bin`, in `/usr/local/bin` oder,
  unter Windows, in `%APPDATA%\npm` liegt, erscheint als nicht installiert, und
  **Install** legt eine zweite Kopie an, die Login und Cache mit ihm teilt.
- **Anmelden im Terminal.** Die Einstellungen melden dich nicht an. Führ
  einmal `copilot` in einem Terminal auf dem Relay-Host aus und folge seiner
  Anmeldung.

Die Ausgabe läuft als **Install log** (Installationslog) in die Einstellungen,
auch auf anderen Geräten. Siehe auch [Die CLI eines Providers installieren oder
aktualisieren](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#cli).

<a id="finding"></a>

### Wie OAR die CLI findet

Der Worker steuert die Runtime, die mit der Copilot CLI kommt: den Ordner
`copilot-sdk` in einem der Versionsordner der CLI. Das Relay lädt für Copilot
nichts herunter. Es durchsucht diese Ordner und nimmt die neueste Version, die
es findet:

| System | Ordner |
|---|---|
| Linux | `~/.cache/copilot/pkg`, `~/.copilot/pkg`, dann `~/.local/share/copilot/pkg` |
| macOS | `~/Library/Caches/copilot/pkg`, `~/.copilot/pkg`, dann `~/Library/Application Support/copilot/pkg` |
| Windows | `%LOCALAPPDATA%\copilot\pkg`, dann `~/.copilot/pkg` |

Unter Linux folgen die Ordner `XDG_CACHE_HOME` und `XDG_DATA_HOME`, wenn du sie
setzt. Setz `COPILOT_PKG_DIR`, um einen Ordner zur Suche hinzuzufügen, oder
`COPILOT_SDK_PATH`, um das `copilot-sdk`-Verzeichnis der Runtime direkt
anzugeben. Vor 0.9.28 durchsuchte das Relay unter macOS
`~/Library/Application Support/copilot/pkg`, wo die CLI ihre Versionen nicht
ablegt.

Wird nichts gefunden, startet der Worker nicht, und der Turn schlägt mit einer
Meldung fehl, die die durchsuchten Ordner nennt:

```text
Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …
```

<a id="switch"></a>

## Copilot ein- und ausschalten <kbd>Neu in 0.9.30</kbd>

**Enable GitHub Copilot** (GitHub Copilot aktivieren), oben in
[**Settings → Providers → Copilot**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#copilot),
schaltet den Provider ein und aus wie die Schalter der anderen Provider. Die
Zeile darunter sagt, was gilt:

```text
Copilot is on: its models are in New Chat. It runs on the GitHub Copilot CLI and its login on the relay host.
Copilot is off: its models are not in New Chat, and Copilot chats take no messages until it is switched on again.
```

- **Nach dem Update auf 0.9.30** behält ein Relay, das in Gebrauch war (es hat
  eine Konversation oder eine Einstellung, die du vorgenommen hast), Copilot
  eingeschaltet. Es ändert sich nichts.
- **Ein neues Relay** entscheidet einmal, bei seinem ersten Start: ein, wenn
  die Copilot CLI installiert und einmal gelaufen ist, sodass ihr
  Versionsordner im [Paket-Cache](#finding) der CLI entpackt ist
  (`copilot --version` erledigt das), sonst aus. `COPILOT_SDK_PATH` zählt
  nicht. Die CLI später zu installieren schaltet es nicht ein; die CLI-Zeile
  sagt dann *Switch Copilot on above to use it.* (Schalte Copilot oben ein, um
  sie zu nutzen.) Es hier einzuschalten genügt.
- <kbd>Neu in 0.9.31</kbd> **Schlägt das Datenbank-Update fehl**, das Copilot für ein
  Relay in Gebrauch eingeschaltet hält, und zwar bei einem Start von
  0.9.31 oder später, bleibt Copilot aus, bis ein späterer Start das Update nachholt oder du
  es hier einschaltest; das Log des Relays sagt *migration 0043 failed*. Bis dahin
  wird nichts anhand der CLI entschieden.
- **Einschalten** liest die Modellliste von Copilot erneut.

Solange Copilot aus ist:

- Es steht nicht in [**New Chat**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider) (Neuer Chat),
  seine Modelle verschwinden aus den Modelllisten und aus
  [**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) (Modelle auswählen),
  und [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#copilot) hat keinen
  Copilot-Tab.
- Das Relay [importiert keine Copilot-Sessions](#import) und liest die
  Modellliste von Copilot nicht, weder beim Start noch nach einer Installation
  der CLI.
- Ein Copilot-Chat behält seinen Verlauf, nimmt aber keine Nachricht an. Der
  Eingabebereich ist gesperrt mit *Copilot is switched off on this relay.
  Switch it on in Settings → Providers → Copilot to continue this chat.*
  (Copilot ist auf diesem Relay ausgeschaltet. Schalte es unter Settings →
  Providers → Copilot ein, um diesen Chat fortzusetzen.), und sein Button
  lautet **Copilot settings** (Copilot-Einstellungen). Ein `send` eines
  Agents wird mit `409 COPILOT_SWITCHED_OFF` abgelehnt. Eine Nachricht, die
  auf anderem Weg eingereiht wird (ein Zeitplan, ein Relay-Ereignis, die
  Aktion einer Plan-Karte, ein fortgesetzter Turn), oder eine, die schon
  eingereiht war, schlägt mit demselben Rat und einem Button
  **Copilot settings** fehl. Schalte Copilot ein und sende die Nachricht
  erneut; nichts wird zu einem anderen Provider verschoben.
- Solange es aus ist, startet kein Copilot-Worker: nicht beim Start des
  Relays, nicht wenn du einen Copilot-Chat aus dem Archiv holst, und nicht bei
  einem Start von Hand, der mit `409 COPILOT_SWITCHED_OFF` abgelehnt wird. Die
  wartenden Nachrichten des Chats schlagen stattdessen mit dem Hinweis des
  Schalters fehl. <kbd>Neu in 0.9.31</kbd> Das gilt auch für eine Nachricht, die kurz
  vor dem Ausschalten angenommen wurde, und ein Copilot-Worker, den das Relay
  nach einem Update ersetzt, wird gestoppt und nicht wieder gestartet.
- <kbd>Neu in 0.9.31</kbd> [**Delete**](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#delete)
  (Löschen) entfernt einen Copilot-Chat, ohne Copilot zu starten: Seine
  Session bleibt im Session-Ordner der Copilot CLI. Den Verlauf eines Chats neu
  von Copilot zu laden wird mit dem Grund abgelehnt.
- <kbd>Neu in 0.9.31</kbd> [`/compact`](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#refused) in einem
  Copilot-Chat wird mit dem Grund abgelehnt; nichts wird angelegt oder
  archiviert. Das Kompaktieren eines Chats auf einem anderen Provider ist nicht
  betroffen.
- Ist kein Chat offen, startet der Eingabebereich von sich aus keinen Chat:
  Sein Button lautet **New chat** und öffnet New Chat, wo du den
  Provider wählst.
- [Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29) ab 0.9.30 und
  ihre Agents sehen Copilot als nicht eingerichtet. Eines, das noch auf 0.9.29
  läuft, listet es als eingerichtet, aber ein
  [`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#create-session)
  für Copilot wird trotzdem abgelehnt, und es wird nichts angelegt.

[OpenAI und OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) behalten ihren eigenen
Schalter. Sie brauchen die installierte Copilot CLI, aber weder den Schalter
von Copilot noch seine Anmeldung. Solange die CLI fehlt, sagt der Unter-Tab
**OpenAI** *Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No
Copilot login is needed.* (Braucht die GitHub Copilot CLI: OpenAI-Chats laufen
in ihrem Worker. Eine Copilot-Anmeldung ist nicht nötig.) und zeigt einen
Button **Install**.

<a id="worker"></a>

## Wie Copilot läuft

Jede Copilot-Konversation hat einen eigenen Worker-Prozess auf dem Relay-Host,
der die Runtime der Copilot CLI ohne Terminal steuert. Darauf bekommst du:

- <kbd>Neu in 0.9.3</kbd> [**Steer**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#sending)
  (Nachsteuern): Eine Nachricht, die du während eines Turns sendest, geht in
  den laufenden Turn. Der Button zeigt **Queue** (Einreihen), solange eine
  Rückfrage-Karte oder Freigabe offen ist, der Turn kompaktiert oder ein
  Tool-Aufruf läuft.
- <kbd>Neu in 0.9.3</kbd> Hintergrund-Agents und abgelöste Shells in der
  [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) des
  Eingabebereichs, jeweils mit einem funktionierenden **Stop** (Stoppen). **Stop** an
  der Antwort beendet nur die Antwort; Hintergrund-Agents laufen unter ihrem
  eigenen **Stop** weiter.
- <kbd>Neu in 0.9.3</kbd> Fragen mit Mehrfachauswahl: Das Modell kann eine Frage als
  Mehrfachauswahl markieren, und Auswahlkarten haben einen Schalter **Select
  several** (Mehrere auswählen). Eine Karte wartet 8 Stunden auf eine Antwort.
- [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) als Tool. Für
  [`preview`](https://github.com/oar-sh/oar/wiki/preview-%28DE%29) wird dem Agent gesagt, wie
  er die Preview-API des Relays aufruft.
- Native Plan- und Autopilot-Modi: *plan* lehnt alles ab, was nicht nur lesend
  ist, *ask* fragt vor jeder solchen Aktion. Siehe [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29).
- Kompaktierung im Hintergrund bei 80 % des Kontextfensters und eine
  blockierende bei 95 %. Siehe [Kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29).
- Eine Stille-Überwachung, die einen Turn nach 120 s Stille fehlschlagen lässt,
  nach 300 s während einer Modellanfrage und nach 30 Minuten während eines
  Tools. Siehe [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).
- **Last SDK worker turn** (Letzter Turn des SDK-Workers) auf der Copilot-Karte
  in **Check Usage**.

Der Worker hat keine Terminalansicht (TUI) und keine eingebauten
Slash-Befehle der Copilot CLI. Seine Ausgabe geht in seine
`worker-<session>.log` im [Log-Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs).

<a id="settings"></a>

## Einstellungen

**Settings → Providers → Copilot** enthält <kbd>Neu in 0.9.30</kbd> **Enable GitHub
Copilot** (siehe [Copilot ein- und ausschalten](#switch)) und die Zeile
**GitHub Copilot CLI**, siehe [Die CLI aus den Einstellungen installieren und aktualisieren](#install).
Vor 0.9.28 gab es dort auch die Auswahl **Copilot engine** (Copilot-Engine) und
**Save Copilot settings** (Copilot-Einstellungen speichern); siehe [Entfernt in
0.9.28](#removed).

Andere Einstellungen, die Copilot-Sessions betreffen, liegen anderswo:

| Einstellung | Standard | Wirkung auf Copilot |
|---|---|---|
| [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) (Einstellungen → Allgemein → Timeout für Hintergrund-Tasks) | 4 h | Wie lange Hintergrund-Agents und abgelöste Shells allein eine Session nach ihrer Antwort weiterlaufen lassen dürfen. Danach werden sie gestoppt. 0 heißt kein Limit; der größte Wert ist 10 h. |
| [**Settings → General → Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen → Allgemein → Maximale Turn-Dauer) | 60 min | Wie lange ein Turn höchstens laufen darf, bevor das Relay ihn neu einreiht. |

<a id="models"></a>

## Modelle

Das Relay liest die Modellliste aus der installierten Runtime der Copilot CLI
wenige Sekunden nach dem Start. Jedes Modell
zeigt die Reasoning-Efforts und das Kontextfenster, die die Runtime meldet. Die
Liste beginnt mit `auto` und gruppiert die Modelle dann nach Hersteller (OpenAI,
Anthropic, Google, xAI, Microsoft, Azure OpenAI, Moonshot AI, dann andere
alphabetisch), neueste Version zuerst.

Bis zur ersten Erkennung bietet ein neues Relay `gpt-5.4`, `gpt-5.4-mini` (der
Standard), `gpt-5.3-codex`, `claude-sonnet-4.6` und `claude-haiku-4.5` an.

<kbd>Neu in 0.9.25</kbd> Die Runtime listet auch Bildmodelle, `gpt-image-*` und
`dall-e-*`, die sie nicht ausführen kann. Sie fehlen in der Liste von Copilot,
und ein Copilot-Chat, der auf einem davon gestartet oder auf eins umgestellt
wird, wird abgelehnt mit `"gpt-image-2" makes images: start an OpenAI Image chat
(provider openai) for it.` Bilder entstehen in einem
[OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image).

Mit [**🤗 Select Models → Copilot**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) (Modelle auswählen → Copilot) im `︙`-Menü einer Konversation wählst du, welche
Modelle im Eingabebereich erscheinen, dann **💾 Save enabled models** (Aktivierte Modelle speichern). **Refresh** (Aktualisieren)
liest die Liste erneut. Wirkt die Liste veraltet, drück **Refresh**.

<a id="usage"></a>

## Verbrauch

- **Unter einer Antwort** zeigt ein Copilot-Turn, was er verbraucht hat: `+N` für
  die Credits, mit dem Anteil an deinem Monatsplan in Klammern, und `month N% left`.
  Ein `stale`-Tag heißt, dass die Zahlen für diesen Turn nicht aktualisiert werden
  konnten. Nur Copilot-Turns bekommen diese Zeile; andere Provider, OpenAI
  eingeschlossen, verbrauchen keine Copilot-Credits.
- **Im Header** summiert eine Session-Zeile die Konversation, zum Beispiel
  `Session: 1.25 AIC used`.
- **In Check Usage**: Öffne [**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#copilot) im `︙`-Menü und wähl den
  Copilot-Tab für das Live-Kontingent (AI-Credits oder Premium-Requests, Chat und
  Plan). Dazu kommt **Last SDK worker turn**: die Credits, die
  dieser Turn tatsächlich verbraucht hat, seine Tokens und Modellaufrufe. Das sind
  die Zahlen eines Turns, keine laufende Summe, und der Abschnitt verschwindet nach
  sieben Tagen.
- <kbd>Neu in 0.9.20</kbd> **Tokens.** Der Copilot-Tab hat außerdem die [Tokens-Abschnitte](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#tokens),
  die jeder Tab hat: die Copilot-Turns dieses Relays nach heute, diesem Monat
  und seit Beginn sowie nach Modell, mit Cache-Schreib- und Cache-Lesezugriffen
  getrennt. Turns auf deinem eigenen OpenAI-Key bilden eine eigene Gruppe,
  **Tokens — own OpenAI key** (Tokens, eigener OpenAI-Key).
- <kbd>Neu in 0.9.28</kbd> **Diagramme.** Copilot meldet keine Kosten pro Turn, daher
  zeigen die [Diagramme](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#charts) des Tabs **Daily
  tokens** (Tägliche Tokens) und **Where the tokens go** (Wohin die Tokens
  gehen), mit einem zweiten Paar für deinen eigenen OpenAI-Key.

Die Copilot-Karte liest dein Konto über `gh`. Wenn du `gh` nicht nutzt, setz
`GH_TOKEN` oder `GITHUB_TOKEN` in der Umgebung des Relays.

<a id="import"></a>

## Vorhandene Sessions importieren

Beim Start importiert das Relay die auf dem Host gespeicherten Copilot-Sessions,
sodass sie mit ihrem Verlauf in [deiner Liste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#import) erscheinen. Es liest sie über die
installierte Copilot-Runtime. Ist die Runtime nicht verfügbar, wird der Import als
fehlgeschlagen gemeldet. Das Relay rät nicht anhand der Dateien. <kbd>Neu in 0.9.30</kbd>
Solange Copilot ausgeschaltet ist, wird nichts importiert.

Eine solche Session zu löschen blendet sie nur aus: Die eigene Session der Copilot
CLI bleibt, weil das Relay sie nie ausgeführt hat.

<kbd>Neu in 0.9.28</kbd> Löschst du eine Konversation mit Copilot, OpenAI oder OpenAI
Image, die das Relay ausgeführt hat, löscht das auch ihre Session der Copilot
CLI, einmal. Schlägt das fehl, wird die Konversation trotzdem gelöscht, das
Relay-Log sagt *[delete] Copilot session … was not deleted: …*, und der Zustand
der Session bleibt unter `~/.copilot/session-state/`. Nichts versucht es
erneut.

<a id="environment"></a>

## Umgebungsvariablen

Setz diese in der Umgebung des Relay-Prozesses und starte das Relay dann neu.

| Variable | Was sie tut |
|---|---|
| `COPILOT_SDK_PATH` | Das `copilot-sdk`-Verzeichnis der Runtime der Copilot CLI, statt des neuesten im Paket-Cache |
| `COPILOT_PKG_DIR` | Ein zusätzlicher Paket-Cache, in dem nach der Runtime gesucht wird |
| `GH_TOKEN`, `GITHUB_TOKEN` | Ein GitHub-Token für die Copilot-Karte in **Check Usage**, statt `gh auth token` |

<a id="limits"></a>

## Grenzen

- Es gibt kein Terminal zum Anhängen.
- Das Relay gibt einem Turn 2 Minuten Stille, wenn nichts läuft, 5 Minuten
  während einer Modellanfrage und 30 Minuten, während ein Tool läuft, bevor es
  den Turn fehlschlagen lässt. Ein Turn, der auf eine Rückfrage-Karte wartet,
  gilt nie als hängend. Die Fenster stehen in
  [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).
- Eine OpenAI-Konversation mit deinem eigenen Key läuft auf demselben Worker,
  verbraucht aber deinen Key, daher tragen ihre Turns keine Copilot-Verbrauchszeile.

<a id="removed"></a>

## Entfernt in 0.9.28

- **Die Extension-Engine** und die Auswahl **Copilot engine** mit **Save
  Copilot settings**. Copilot läuft nur noch auf dem oben beschriebenen
  Worker. Ein Relay, das auf Extension eingestellt war, läuft darauf und sagt
  das einmal beim Start in seinem Log. Eine Session der Copilot CLI der alten
  Engine, die nach dem Update noch läuft, bekommt keinen Turn mehr; sie wird
  gestoppt, wenn ihre Konversation ihren nächsten Turn bekommt. Eine Seite, die
  vor dem Update geladen wurde, zeigt die Auswahl noch, bis sie neu geladen
  wird, und eine Änderung daran zeigt *Failed to update Copilot settings*.
- **Das Ausweichen auf die Extension-Engine**, wenn das SDK nicht gefunden
  wird. Ein solches Relay hat kein Copilot, bis die CLI installiert und einmal
  ausgeführt ist.
- **`oar copilot`**, die Copilot-Terminal-Session mit angehängtem Relay. Starte
  das Relay mit `oar start` oder dem Dienst; siehe
  [`oar copilot`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#copilot).
- **Die Terminalansicht einer Copilot-Session** und **🖥️ Inspect tmux
  console** (tmux-Konsole ansehen); siehe [Die
  tmux-Konsole](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#tmux).
- **Slash-Befehle der Copilot CLI** im Eingabebereich und das Anhängen einer
  eigenen Session der Copilot CLI an eine Konversation.

<a id="troubleshooting"></a>

## Wenn es nicht funktioniert

| Was passiert | Warum, und was zu tun ist |
|---|---|
| Ein Chat mit Copilot, OpenAI oder OpenAI Image schlägt mit *Copilot SDK not found* fehl | Das Relay hat in den Ordnern, die die Meldung aufzählt, keine Runtime der Copilot CLI gefunden. **Install** oder **Update** in [**Settings → Providers → Copilot**](#install), was die CLI auch einmal ausführt, oder installiere sie mit npm und führ `copilot --version` aus. Sende dann erneut; ein Neustart des Relays ist nicht nötig. |
| <kbd>Neu in 0.9.33</kbd> Ein Turn schlägt mit *The installed Copilot SDK … is older than 1.0.113, which this OAR needs* fehl | Die Copilot CLI auf dem Relay-Host ist älter als 1.0.113. Aktualisiere sie ([**Update**](#install) in den Einstellungen oder `copilot update`) und sende dann erneut. Siehe [Was du brauchst](#needs). |
| Chats schlagen direkt nach einem Update der Copilot CLI fehl | Das SDK führt die Runtime der CLI auf dem eigenen Node.js des Relays aus. Prüf, ob es so neu ist, wie dieses Release der CLI es braucht. |
| **Install** schlägt mit *did not check the download against its checksum file* oder *neither sha256sum nor shasum is installed* fehl | Das Relay installiert nur einen Download, den das Skript geprüft hat. Installiere `sha256sum` (coreutils) oder `shasum` auf dem Relay-Host, oder versuch es erneut, wenn GitHub antwortet. Ein früheres `copilot` bleibt, wie es war. |
| Die Antwort sagt, die Copilot-Runtime konnte sich nicht authentifizieren | Führ `copilot` auf dem Relay-Host aus, melde dich an und sende die Nachricht erneut. |
| Die Antwort sagt, GitHub Copilot hat für dieses Abrechnungsfenster keine AI-Credits mehr | Der Plan ist aufgebraucht. Öffne **Check Usage** für die Reset-Zeit und versuch es danach erneut, oder wechsle die Konversation zu einem anderen Provider. Das Relay versucht es hier nicht erneut. |
| <kbd>Neu in 0.9.30</kbd> Ein Copilot-Chat sagt *Copilot is switched off on this relay* | Der Schalter von Copilot ist aus. Schalte ihn in [**Settings → Providers → Copilot**](#switch) ein und sende die Nachricht erneut. Auf einem neuen Relay startet Copilot ausgeschaltet, wenn die CLI beim ersten Start nicht installiert war oder noch nie gelaufen war. |
| <kbd>Neu in 0.9.30</kbd> Copilot fehlt in **New Chat** | Copilot ist ausgeschaltet; siehe [Copilot ein- und ausschalten](#switch). |
| `oar copilot` sagt, der Befehl wurde entfernt | Copilot läuft in der Webseite des Relays. Starte das Relay mit `oar start`. |
| Die Modellliste ist veraltet oder falsch | **🤗 Select Models → Refresh**. |
| Keine Verbrauchszeile unter einer Antwort | Nur Copilot-Turns erfassen sie. |

Agent-Sessions, Relay-Modi und anderes Verhalten, das nicht vom Provider
abhängt, funktionieren wie auf den Seiten zu
[Sessions](https://github.com/oar-sh/oar/wiki/Sessions-%28DE%29) und [Agents im Zusammenspiel](https://github.com/oar-sh/oar/wiki/Agents-im-Zusammenspiel-%28DE%29) beschrieben.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/github-copilot/">oar.sh/de/docs/providers/github-copilot/</a>. Änderungen hier werden überschrieben.</sub>
