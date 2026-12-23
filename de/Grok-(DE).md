<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Grok) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Grok-Provider steuert die Grok CLI auf dem Rechner des Relays. Grok verwendet das Konto,
bei dem die CLI angemeldet ist, und du kannst die CLI aus dem Browser installieren und dich dort
anmelden. <kbd>Neu in 0.9.41</kbd> Du kannst stattdessen auch einen xAI-API-Key in OAR speichern
(siehe [Der xAI-API-Key](#api-key)).

Grok hat keine [Rückfrage-Karten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29), kein [Nachsteuern](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#sending) und keinen Plan-Modus, den OAR durchsetzen kann.
Die Tabelle aller Provider steht unter
[Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#matrix).

<a id="need"></a>

## Was du brauchst

- Die Grok CLI (`grok`) auf dem Rechner, auf dem das Relay läuft. OAR kann sie für
  dich installieren (siehe [Die Zeile Grok CLI](#cli)).
- Ein Grok-Konto, auf diesem Rechner angemeldet. Du kannst dich aus dem Browser anmelden
  (siehe [Anmelden](#sign-in)) oder `grok login` auf dem Rechner ausführen. Die
  CLI hält die Anmeldung in `~/.grok/auth.json`. <kbd>Neu in 0.9.41</kbd> Oder ein xAI-API-Key,
  im selben Tab gespeichert (siehe [Der xAI-API-Key](#api-key)) oder als `XAI_API_KEY`
  in der Umgebung des Relays gesetzt.

Die Zeile **Grok CLI** sucht `grok` im `PATH` des Relays, dann in
`~/.grok/bin`, `~/.local/bin` und `/usr/local/bin`. Sessions, Anmeldung und Modellerkennung
starten `grok` aus dem `PATH`, oder die Binary, die in
`GROK_CLI_COMMAND` genannt ist (siehe [Umgebungsvariablen](#environment)).

<a id="cli"></a>

### Die Zeile Grok CLI

Oben in [**Settings → Providers → Grok**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#grok) (Einstellungen → Provider → Grok) zeigt eine Zeile **Grok CLI**, ob
die CLI installiert ist. Ist sie es, zeigt die Zeile die Version, wo sie liegt, wie sie
installiert wurde und ob sie aktuell ist, z. B.
`1.0.13 · ~/.grok/bin/grok · native · up to date`, oder `update available (…)`,
wenn es eine neuere Version gibt. Ihre Buttons hängen vom Zustand ab:

| Button | Wann | Was er tut |
|---|---|---|
| **Install** (Installieren) | Keine CLI gefunden | Bittet dich um Bestätigung, nennt dabei den Befehl und den Ordner, in den er schreibt, und führt dann xAIs eigenen Installer als Benutzer des Relays aus. Unter Linux und macOS ist das `curl -fsSL https://x.ai/cli/install.sh \| bash`, nach `~/.grok/bin`; unter Windows `irm https://x.ai/cli/install.ps1 \| iex`. |
| **Update** (Aktualisieren) | CLI gefunden | Bittet dich um Bestätigung und führt dann `grok update` aus. Den Installer führt er nicht erneut aus. |
| **Cancel** (Abbrechen) / **Dismiss** (Schließen) | Während ein Lauf läuft / nachdem er geendet hat | Stoppt den Lauf / löscht das Ergebnis. |

Die Ausgabe läuft als **Install log** (Installationslog) ins Panel, auch auf anderen Geräten.
Auf dem Relay läuft immer nur eine Installation, und eine, die länger als 10
Minuten läuft, wird gestoppt. Die Befehle sind im Relay fest vorgegeben und laufen nie mit
`sudo`. Nach einer Installation oder einem Update verwenden neue Sessions sofort die neue Binary,
und das Relay merkt sie sich über Neustarts hinweg; laufende Sessions behalten die, mit der sie
gestartet sind. Siehe auch
[Die CLI eines Providers installieren oder aktualisieren](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#cli).

<a id="setup"></a>

## Einschalten

Grok ist standardmäßig aus. Öffne **Settings → Providers → Grok**. Unter **Grok**:

| Element | Standard | Was es tut |
|---|---|---|
| **Enable Grok for New Chat model selection** (Grok in der Modellauswahl für neue Chats aktivieren) | Aus | Macht Grok in **New Chat** (Neuer Chat) wählbar und führt die Modellerkennung aus. Es gilt, sobald du es umschaltest. |

<kbd>Neu in 0.9.43</kbd> Eine **Grok model ID** (Grok-Modell-ID) und **Save Grok
settings** (Grok-Einstellungen speichern) gibt es nicht mehr: Ein Chat startet
auf dem Modell, das er nennt. Vor 0.9.43 setzte die Modell-ID das
Standardmodell, `grok-4.5`.

Eine Zeile unter den Elementen sagt, in welchem Zustand Grok ist. Grok auszuschalten nimmt
es aus **New Chat** heraus. <kbd>Neu in 0.9.30</kbd> Es verschiebt keine Konversation:
Auch eine, die noch keine Nachricht gesendet hat, behält Grok. Vor 0.9.30
wechselten solche Konversationen zu Copilot, und das Einschalten von Grok
verschob leere Copilot-Chats zu Grok. Siehe
[Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#switched-off).

Weiter unten im selben Panel steht **Grok monthly plan allowance** (Monatliches Grok-Plankontingent) (siehe
[Verbrauch](#usage)).

<a id="sign-in"></a>

## Anmelden

Unter der CLI-Zeile nennt die Kontozeile den Zustand des Kontos. Angemeldet zeigt sie,
was die Abrechnungsinformationen der CLI hergeben, z. B. `70% of weekly quota used`,
mit einem Produktnamen davor, wenn es genau einen gibt. Abgemeldet zeigt sie
`Not signed in`. Ein abgelaufenes Token zeigt `token expired, may need a new
sign-in`; die CLI erneuert es normalerweise selbst. Die Zeile erkennt nur eine Anmeldung,
die mit der CLI gemacht wurde.

<a id="credential"></a>

### Welche Zugangsdaten gelten

<kbd>Neu in 0.9.41</kbd> Ein Grok-Chat meldet sich mit dem ersten davon an, das vorhanden ist:

1. dem **xAI API key** (xAI-API-Key), gespeichert in **Settings → Providers → Grok**
   (siehe [Der xAI-API-Key](#api-key));
2. `XAI_API_KEY` in der Umgebung des Relays;
3. dem `grok login` des Hosts.

Unter tmux (Linux, macOS) geht, wenn keiner der beiden Keys gesetzt ist, ein
`XAI_API_KEY` in deinem `~/.profile` oder in der Umgebung des tmux-Servers der
Anmeldung vor. Der Tab sieht diesen Key nicht und nennt weiter die Anmeldung.

Die Zeile unter dem Key-Feld sagt, ob ein Key gespeichert ist und welche Zugangsdaten
gelten: `In use: the saved xAI API key.`, `In use: XAI_API_KEY in the relay's environment.`
oder `In use: the host's grok login.` Ohne alle drei lautet sie
`No Grok credential found on the relay: …`.

<a id="api-key"></a>

### Der xAI-API-Key

<kbd>Neu in 0.9.41</kbd> Unter der Kontozeile nimmt das Feld **xAI API key** einen Key aus der
xAI-Konsole. Füge ihn ein und drück **Save key** (Key speichern). Ein Key muss aus 8 bis
512 druckbaren ASCII-Zeichen ohne Leerzeichen bestehen; jeder andere wird mit
`The xAI API key has an invalid format` abgelehnt. Ist ein Key gespeichert, zeigt das Feld
`Key saved — paste a new one to replace it`, und **Remove saved key** (Gespeicherten Key
entfernen) erscheint; es fragt erst nach.

- **Der Key bleibt auf dem Relay.** Die Seite erfährt nur, ob einer gespeichert ist; der
  Key wird nie zurückgezeigt. Was der Agent eines Grok-Chats ausgibt, verliert ihn, wie bei
  den Keys für DeepSeek und Claude API, und auch eine fehlgeschlagene Modellerkennung
  zitiert ihn nicht.
- **Er erreicht nur Grok-Chats.** Wie `XAI_API_KEY` in der Umgebung des Relays geht er nur
  an Grok-Worker, unter tmux über eine Datei, die nur der Benutzer des Relays lesen kann
  (siehe [Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers)).
- **Einen anderen Key speichern oder ihn entfernen** startet die laufenden Grok-Chats mit
  ihrer nächsten Nachricht neu.
- **In einem Container** kann der gespeicherte Key `XAI_API_KEY` in der Umgebung des
  Containers ersetzen.

Die Kontozeile und der Wochenbalken in Check Usage lesen weiter nur die Anmeldung der CLI.

<a id="login"></a>

### Anmelden

1. Drück **Sign in** (Anmelden). Das Relay führt `grok login --device-auth` auf seinem Rechner aus.
2. Das Panel sagt `Starting the Grok sign-in on the relay host…` und zeigt dann den
   x.ai-Anmeldelink mit einem Button **Copy link** (Link kopieren) und daneben den Code in der
   Form `XXXX-XXXX`.
3. Öffne den Link auf einem beliebigen Gerät, z. B. einem Handy, und bestätige im Browser.
   Prüf, dass der Code, den der Browser zeigt, der aus dem Panel ist. Der Code ist
   schon Teil des Links, du tippst also nichts ein.
4. Das Panel wechselt von selbst zu `Signed in to Grok.`, und einen Moment später klappt
   der Anmeldebereich zu. Nichts wird in OAR zurückkopiert: Die CLI wartet auf x.ai
   und schließt von allein ab. Eine neue Modellerkennung läuft, du startest das Relay
   also nicht neu.

**Cancel** bricht die Anmeldung ab. Eine nicht abgeschlossene Anmeldung endet nach 10 Minuten mit
`Grok login timed out after 600s`. Auf einem Relay läuft immer nur eine, und jeder
offene Browser sieht sie, du kannst sie also auf einem Gerät starten und auf
einem anderen abschließen. Schlägt sie fehl, zeigt das Panel den Fehler und einen Button **Dismiss**.

<a id="logout"></a>

### Abmelden

**Sign out** (Abmelden) öffnet eine Bestätigung, die das Konto nennt und sagt, wie viele Grok-Worker
laufen. Bestätige mit **Sign out**. Neue Grok-Turns schlagen dann fehl, bis
du dich wieder anmeldest. Der Button ist deaktiviert, während eine Anmeldung läuft oder wenn kein
Konto angemeldet ist.

Laufende Grok-Sessions behalten das vorherige Konto, bis ihr Worker-Prozess
endet. Neue Sessions verwenden das neue Konto.

<a id="failure-buttons"></a>

### Bei einer fehlgeschlagenen Antwort

Schlägt ein Turn fehl, weil die CLI fehlt oder nicht angemeldet ist, trägt die fehlgeschlagene
Antwort Buttons, die zur Lösung führen:

| Die Antwort sagt | Buttons |
|---|---|
| `Grok CLI was not found on PATH. Install it from Settings → Providers → Grok.` | **Install Grok CLI** (Grok CLI installieren; öffnet dieselbe Bestätigung wie der Button **Install**), **Grok settings** (Grok-Einstellungen) |
| `Grok authentication failed. Sign in from Settings → Providers → Grok, or run `grok login` on the relay host / set XAI_API_KEY.` | **Sign in to Grok** (Bei Grok anmelden; öffnet die Einstellungen und startet die Anmeldung), **Grok settings** |

Sende die Nachricht erneut, sobald Installation oder Anmeldung abgeschlossen sind.

<a id="models"></a>

## Modelle

Das Einschalten von Grok findet die Modelle, die die CLI anbietet, und fügt sie den
Auswahlen hinzu. Das Relay fragt die CLI, wenn du Grok einschaltest, nach einer
Anmeldung und nach einer Installation aus dem Panel. <kbd>Neu in 0.9.43</kbd> Meldet die
CLI keine, bleibt die Liste, die das Relay hatte; vor 0.9.43 wurden dann nur
`grok-4.5` und deine Modell-ID angeboten. In [**Select Models**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) (Modelle auswählen)
legt der Tab **Grok** fest, welche davon im Eingabebereich erscheinen, gespeichert mit **💾 Save
enabled models** (Aktivierte Modelle speichern). Vor 0.9.43 blieb das Standardmodell immer aktiviert.

<a id="fixed"></a>

### Das Modell steht fest

Eine Grok-Konversation behält ein Modell. Das Modell, das du in **New Chat** wählst, wird
der CLI beim Start der Session übergeben, und die CLI kann innerhalb einer
Session kein Modell wechseln. Sobald die erste Nachricht gesendet ist, fixiert der Eingabebereich das Feld **Model** (Modell), und
das Relay lehnt ein anderes Modell mit *Grok model switching requires creating
a new Grok conversation* ab. Um ein anderes Modell zu verwenden, starte eine andere Konversation.
Siehe [Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider).

<a id="effort"></a>

### Reasoning-Effort

Das Feld für den [Reasoning-Effort](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#effort) bietet `none`, `low`, `medium` und `high` an, plus alle
weiteren Stufen, die die CLI für das Modell meldet. OAR sendet die gewählte Stufe (außer
`none`) mit jeder Nachricht als Hinweis. Ein CLI-Build, der das nicht unterstützt,
ignoriert ihn; verlass dich also nicht darauf, dass er die Antwort ändert.

<a id="features"></a>

## Was funktioniert und was nicht

- **Streaming, Überlegungen und Stop.** Die Antwort und die Überlegungen des Agents werden
  live gestreamt. [**Stop**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stop) (Stoppen) bricht den Turn ab.
- **Berechtigungen.** OAR beantwortet jede Berechtigungsanfrage des Agents mit
  *allow once* (einmal erlauben), in jedem Modus. Du wirst nicht gefragt.
- **Rückfrage-Karten.** Es gibt keine: Das Grok-Protokoll hat keinen Weg, dich zu fragen.
  Der Agent kann nur in seinem Antworttext fragen und auf deine nächste Nachricht warten. Siehe
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29).
- **Relay-Modi.** *ask*, *autopilot* und *plan* erreichen den Agent als
  Zeile `[Relay mode: ...]` vor deiner Nachricht, hinzugefügt, wenn sich der Modus ändert.
  Nichts setzt sie durch. Siehe [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#grok).
- **Plan-Board.** Im Modus *plan* erscheint ein Board [**Plan ready for review**](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) (Plan bereit zur Prüfung), wenn
  die letzte Antwort mindestens zwei Zeilen hat, die wie Planschritte aussehen. Es gibt kein
  Plan-Tool, auf das gewartet wird.
- **Kein Nachsteuern.** Eine während eines Turns gesendete Nachricht wartet dahinter, und der Senden-Button
  zeigt **Queue** (Einreihen). Siehe
  [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29).
- **OARs Agent-Tools.** Grok bekommt `preview` und, wenn ein Relay gekoppelt ist oder
  Agent-Sessions eingeschaltet sind, `relay_tool`, von einem kleinen MCP-Server, den OAR
  an jede Grok-Session anhängt. Die Grok CLI nennt sie `oar__preview` und
  `oar__relay_tool`. <kbd>Neu in 0.9.32</kbd> Der erste Prompt eines neuen Chats wartet,
  bis dieser Server verbunden ist, höchstens 10 Sekunden, sodass der erste
  Aufruf nicht mehr scheitert, und die CLI gibt Tool-Ergebnisse bis 65.536 Bytes
  vollständig weiter, wo sie sie bei 20.000 abschnitt und den Rest in einer Datei
  ablegte. Mit `OAR_MCP_SERVER=0` wird der Server nicht
  angehängt: Es gibt kein `relay_tool`, und der Agent bekommt gesagt, wie er stattdessen die
  Preview-API aufruft. Siehe
  [Agent-Tools → Nach Provider](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29#by-provider). Eine
  Grok-Konversation kann auch von einem anderen Agent
  [beobachtet](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29) werden.
- **Anhänge.** Dateien erreichen den Agent als Zeile `[Attached file: <path>]`
  nach deinem Text, nicht als Inhalt. Der Agent muss die Datei selbst lesen.
- **Subagents.** Ein Task- oder Agent-Tool-Aufruf von Grok erscheint als [Subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29)-Chip
  mit seinem Zustand. <kbd>Neu in 0.9.46</kbd> Die Subagents, die Grok selbst startet,
  erscheinen als Subagent-Läufe in der Turn-Blase und als Zeilen in der
  [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel). Die Zeile eines
  Subagents im Hintergrund bleibt nach dem Ende des Turns stehen, bis der
  Subagent fertig ist; seine Konsole und sein Lauf im Subagent-Viewer enthalten
  dann die endgültige Ausgabe, und sein Ende kommt als Hinweis wie bei anderen
  Hintergrund-Tasks. Das Warten auf Subagents steht in der Aktivität als
  *Waiting for N sub-agents*. Ihre Zeilen in der
  Task-Leiste haben kein **Stop**: Grok bietet keinen Weg, einen einzelnen
  Subagent zu stoppen. Ihre Läufe in der Turn-Blase zeigen **Stop** wie jeder
  laufende Subagent; drückst du es, während der Turn läuft, lehnt der
  Grok-Worker es ab, der Button wechselt zu **Stop unavailable** (Stoppen nicht
  möglich) und der Subagent läuft weiter (siehe
  [Einen Subagent stoppen](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#stopping)). Schließt sich der Grok-Agent,
  enden die Subagents, die noch offen sind.

- **Hintergrund-Tasks.** <kbd>Neu in 0.9.12</kbd> Die [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) listet jedes Terminal, das der
  Agent öffnet und das länger als zwei Sekunden läuft, als Zeile **Bash** mit
  **Stop** und einer [Konsole](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#console) seiner Ausgabe. Es verlässt die Leiste, wenn der
  Agent mit dem Terminal fertig ist oder der Befehl endet. [**Background task
  timeout**](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) (Timeout für Hintergrund-Tasks) gilt nicht für Grok.
- **Kontext.** Der [**🧠**-Button](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog) zeigt die Tokens des letzten Turns (Eingabe, Cache,
  Ausgabe). Er fügt einen Prozentsatz des Fensters hinzu, wenn die Fenstergröße des Modells
  bekannt ist. Es gibt keine Kategorien.
- **Kompaktierung.** OAR setzt und zeigt keine automatische Kompaktierung und hat keine Fenster-Einstellung
  für Grok. Siehe
  [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#by-provider).
- **Stille und die Turn-Obergrenze.** Ein Turn, der zu lange still ist, schlägt fehl:
  120 s, wenn nichts läuft, 300 s während einer Modellanfrage, 30 Minuten, während ein Tool
  läuft. Die Stille wird nicht gezählt, während der Agent auf einen `relay_tool`-Aufruf wartet
  oder auf einen Befehl, den das Relay für ihn ausführt und der in den letzten 5
  Minuten etwas ausgegeben hat. Der Turn ist außerdem durch [**Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Maximale Turn-Dauer) begrenzt, gezählt ab dem
  Start des Prompts, und ein Grok-Turn, der sie erreicht, schlägt fehl, statt in die
  Queue zurückzukehren. Die Stillefenster, wie du sie änderst, und die Obergrenze stehen unter
  [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).
- **Nach einem Neustart.** Das Relay speichert die Grok-Session-ID und lädt diese Session,
  wenn der Worker wieder startet. Kann die CLI sie nicht laden, sagt eine Notiz das, und der
  Turn startet eine frische Session ohne den früheren Kontext. Siehe
  [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#by-provider).
- **Verbrauch.** Grok-Antworten haben keine Verbrauchszeile; siehe [Verbrauch](#usage).

<a href="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/grok-subagents.png?v=0.9.46"><img src="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46" alt="Eine Grok-Unterhaltung in OAR mit einem laufenden Turn: zwei spawn_subagent-Tool-Zeilen, Waiting for 2 sub-agents und die beiden Subagent-Läufe in der Turn-Blase; darunter ist die Leiste der Hintergrund-Tasks offen, mit den beiden Subagents als Zeilen, grok-4.5, Subagent und ihrer Laufzeit, ohne Stop"></picture></a>

<a id="usage"></a>

## Verbrauch

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#grok) (Verbrauch prüfen) hat eine **Grok**-Karte, solange Grok eingeschaltet ist. Sie zeigt:

- **Weekly plan usage** (Wöchentlicher Plan-Verbrauch), einen Live-Prozentbalken mit dem Rücksetzdatum, gelesen mit
  der Anmeldung der CLI. Ohne CLI-Anmeldung fehlt der Balken, und die Karte zeigt die
  Schätzungen unten.
- **Latest turn** (Letzter Turn): die Kosten (eine Schätzung), das Modell, Tokens für Eingabe, Ausgabe, Cache und
  Reasoning, die in der API verbrachte Zeit und die Zahl der Agent-Turns, sowie eine
  Aufschlüsselung **By model (last turn)** (Nach Modell, letzter Turn).
- **Current cycle (local)** (Aktueller Zyklus, lokal): geschätzte Ausgaben, erfasste Turns und Tokens seit dem
  letzten Abrechnungs-Reset, summiert aus den Grok-Turns auf diesem Relay.

Die Karte verlinkt auf die xAI-Konsole. Die Kosten kommen aus dem eigenen Bericht des Agents und
sind als Schätzungen gekennzeichnet.

<kbd>Neu in 0.9.20</kbd> Die Karte hat außerdem die [Tokens-Abschnitte](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#tokens), die jeder Tab hat: die Grok-Turns dieses Relays nach heute, diesem Monat und seit Beginn sowie nach Modell, mit Cache-Schreib- und Cache-Lesezugriffen getrennt.

<a id="allowance"></a>

### Monatliches Kontingent

Grok meldet OAR kein verbleibendes Guthaben, daher kann OAR seine eigene
Schätzung mit einem Budget vergleichen, das du ihm gibst. Unter **Grok monthly plan allowance**:

| Element | Standard | Was es tut |
|---|---|---|
| **Monthly allowance (USD)** (Monatliches Kontingent in USD) | leer | Dein Monatsbudget. Damit fügt die Karte eine Anzeige **Estimated monthly spend** (Geschätzte monatliche Ausgaben) hinzu. Leer oder `0` bedeutet kein Kontingent. |
| **Billing resets on day of month** (Abrechnung startet neu am Monatstag) | `1` | Der Tag, an dem der Zeitraum beginnt, 1 bis 31. |
| **Save allowances** (Kontingente speichern) | | Speichert beide Felder. |
| **Reset tracked spend** (Erfasste Ausgaben zurücksetzen) | | Löscht nach einer Bestätigung die für den aktuellen Zeitraum gezählten Ausgaben. Verwende es, nachdem du Plan oder Konto gewechselt hast. |

<a id="environment"></a>

## Umgebungsvariablen

Setz diese in der Umgebung, in der das Relay startet.

| Variable | Was sie tut |
|---|---|
| `GROK_CLI_COMMAND` | Die Grok-Binary, die statt `grok` aus dem `PATH` verwendet wird. Eine Installation oder ein Update aus dem Panel setzt sie für dich. `GROK_COMMAND` wird gelesen, wenn sie nicht gesetzt ist. Sessions, Anmeldung und Modellerkennung verwenden sie; die Zeile **Grok CLI** nicht. |
| `OAR_MCP_SERVER` | `0` verhindert, dass OAR seinen MCP-Server anhängt, sodass Grok kein `relay_tool` hat und die Preview-Anweisungen als Text bekommt. |
| `GROK_MAX_MCP_OUTPUT_BYTES` | <kbd>Neu in 0.9.32</kbd> Wie viele Bytes eines Tool-Ergebnisses die CLI vollständig weitergibt. OAR setzt `65536`, außer die Umgebung des Workers hat sie, oder `MAX_MCP_OUTPUT_BYTES`, schon. |

Die Stillefenster haben eigene Variablen, aufgeführt unter
[Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#stuck).

`XAI_API_KEY` wird von der Grok CLI gelesen. <kbd>Neu in 0.9.41</kbd> Das Relay reicht ihn nur an
Grok-Worker weiter, auch unter tmux; andere Worker bekommen ihn nicht mehr. Ein im Tab
gespeicherter Key geht vor (siehe [Welche Zugangsdaten gelten](#credential)). Die Kontozeile
und der Wochenbalken ignorieren ihn. Vor 0.9.41 gab das Relay ihn unter tmux an keinen Worker
weiter und ohne tmux an jeden.

<a id="limits"></a>

## Grenzen

- Das Modell steht pro Konversation fest, und ein anderes Konto gilt nur für neue
  Sessions.
- Die Anmeldung verwendet nur den Gerätecode-Verfahren; die Browser-Callback- und
  Enterprise-Anmeldungen der CLI werden nicht angeboten.
- Es gibt keinen Button zum Deinstallieren und keine Möglichkeit, eine CLI-Version festzuhalten.

<a id="troubleshooting"></a>

## Fehlerbehebung

Eine fehlgeschlagene Antwort endet mit `Error code: relay.<code>.`; die Codes unten sind der
stabile Teil.

| Problem | Was zu tun ist |
|---|---|
| Grok fehlt in **New Chat** | Schalte **Enable Grok for New Chat model selection** in **Settings → Providers → Grok** ein. |
| Die CLI-Zeile sagt **Not installed** (Nicht installiert) | Drück **Install** oder leg `grok` in den `PATH` des Relays, und öffne die Einstellungen erneut. `GROK_CLI_COMMAND` allein ändert die Zeile nicht. |
| `Grok CLI was not found on PATH` (`relay.grok-cli-missing`) | Drück **Install Grok CLI** an der fehlgeschlagenen Antwort. Ein Neustart des Relays ist nicht nötig. Jeder andere Fehlschlag, dessen Text „not found“ oder „spawn“ enthält, wird ebenfalls so angezeigt; ist die CLI installiert, lies also stattdessen den eigenen Fehler der CLI. |
| `Grok authentication failed` (`relay.grok-authentication-failed`) | Drück **Sign in to Grok** an der fehlgeschlagenen Antwort und bestätige den Code in einem Browser. Eine laufende Session behält ihr altes Token, bis ihr Worker endet; sende die Nachricht nach der Anmeldung erneut. |
| Die Kontozeile sagt `Not signed in` | Drück **Sign in**. |
| `Grok login timed out after 600s` | Niemand hat den Code innerhalb von 10 Minuten bestätigt. Drück erneut **Sign in**. |
| `Grok login exited with code …` | Die CLI hat abgelehnt oder ist gescheitert; der Text danach ist die letzte Ausgabe der CLI. Drück **Dismiss**, dann erneut **Sign in**. |
| `Grok model discovery failed. Cached Grok models were kept: …` | Ein Hinweis nach **Refresh** (Aktualisieren) in **Select Models**. Die CLI hat nicht innerhalb von 20 Sekunden geantwortet oder ist abgemeldet. Melde dich an, schalte dann Grok aus und wieder ein, oder drück erneut **Refresh**. |
| `Grok model switching requires creating a new Grok conversation` | Das Modell steht fest. Starte eine neue Grok-Konversation mit dem gewünschten Modell. |
| `the Grok runtime sent nothing for 120s…` (`relay.grok-turn-stalled`) | Das Stillefenster ist abgelaufen. Sende die Nachricht erneut. |
| `grok turn exceeded the 60-minute turn ceiling` (`relay.grok-turn-stalled`) | **Max turn duration** wurde erreicht. Sende eine neue Nachricht oder erhöhe die Einstellung. |
| `System note: the previous Grok session could not be restored…` | Die CLI konnte die gespeicherte Session nicht laden. Der Turn hat frisch begonnen, ohne den früheren Kontext. |
| Der Agent stellt eine Frage und nichts passiert | Bei Grok gibt es keine Karten. Antworte im Eingabebereich. |
| `Error code: relay.grok-turn-error` | Jeder andere Fehler der CLI, mit ihrem eigenen Text vor dem Code. Sende die Nachricht erneut; wiederholt es sich, prüf die CLI auf dem Rechner des Relays. |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/grok/">oar.sh/de/docs/providers/grok/</a>. Änderungen hier werden überschrieben.</sub>
