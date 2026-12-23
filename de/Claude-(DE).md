<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Claude) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Claude-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Claude-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Claude-Provider führt den Agent Claude Code von Anthropic auf dem Rechner
des Relays aus, über das Claude Agent SDK. OAR startet einen Worker-Prozess
pro Konversation. Es gibt keinen API-Key einzugeben: Claude nutzt die
Claude-Anmeldung des Relay-Rechners, und du kannst diese Anmeldung im Browser
wechseln.

[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29) führt Claude Code in einer
Sandbox bei Anthropic aus statt auf deinem Rechner. Es ist ein eigener Provider
mit eigener Einrichtung. <kbd>Neu in 0.9.18</kbd> [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29)
betreibt dieselben Claude-Chats mit einem API-Key der Claude Console statt mit
deinem Abo, und ein Claude-Chat kann zwischen beiden wechseln.

<a id="need"></a>

## Was du brauchst

- Eine Claude-Anmeldung auf dem Rechner, auf dem das Relay läuft. Das Relay
  speichert keinen Claude-Key; die Claude CLI hält die Anmeldung, und OAR
  steuert sie nur. Du kannst dich im Browser anmelden (siehe
  [Das Claude-Konto](#account)) oder indem du `claude` einmal auf dem Rechner
  ausführst.
- Die Claude Code CLI (`claude`) auf diesem Rechner, für die Anmeldung im
  Browser und die Kontozeile. Claude-Turns brauchen sie nicht: Sie laufen auf
  dem Claude-Code-Build, der mit dem Agent SDK kommt. OAR kann die CLI für dich
  installieren, und ab dann nutzen neue Sessions diese Kopie.
- <kbd>Neu in 0.9.24</kbd> Das Claude Agent SDK, das das Relay einmal pro OAR-Version
  von npm lädt; siehe [Das Claude Agent SDK](#agent-sdk).

<a id="cli"></a>

### Die Zeile Claude Code CLI

Oben in [**Settings → Providers → Claude**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#claude) (Einstellungen → Provider → Claude) zeigt eine Zeile
**Claude Code CLI**, ob die CLI installiert ist, ihre Version, wo sie liegt und
ob sie aktuell ist. Ihre Buttons hängen vom Zustand ab:

| Button | Wann | Was er tut |
|---|---|---|
| **Install** (Installieren) | Keine CLI gefunden | Fragt nach einer Bestätigung, nennt dabei den Befehl und den Ordner, in den er schreibt, und führt dann den Installer von Anthropic als Benutzer des Relays aus. Unter Linux und macOS ist das `curl -fsSL https://claude.ai/install.sh \| bash`; unter Windows `irm https://claude.ai/install.ps1 \| iex`. |
| **Update** (Aktualisieren) | CLI gefunden | Führt `claude update` aus. |
| **Switch to native installer** (Zum nativen Installer wechseln) | Die CLI wurde mit npm in einen Ordner installiert, in den der Benutzer des Relays nicht schreiben kann | Führt `claude install` aus. Die npm-Kopie bleibt, wo sie ist; der native Build hat auf dem `PATH` Vorrang. |
| **Cancel** (Abbrechen) / **Dismiss** (Schließen) | Während eine Installation läuft / nachdem sie beendet ist | Stoppt den Lauf / entfernt das Ergebnis. |

Die Ausgabe der Installation läuft live als **Install log** (Installationslog) in die Leiste. Sie
bleibt erhalten, wenn du die Einstellungen schließt, und lässt sich von einem
anderen Gerät aus verfolgen. Auf dem Relay läuft immer nur eine Installation
gleichzeitig. Nichts, was du tippst, erreicht eine Shell: Die Befehle sind fest
im Relay hinterlegt.

OAR sucht `claude` auf dem `PATH` des Relays, dann in `~/.local/bin` und
`/usr/local/bin`. Nach einer Installation oder einem Update nutzt es die neue
Binary sofort und merkt sie sich über Neustarts hinweg, du musst das Relay also
nicht neu starten. Sessions, die schon laufen, behalten die Binary, mit der sie
gestartet sind.

<a id="agent-sdk"></a>

### Das Claude Agent SDK <kbd>Neu in 0.9.24</kbd>

Das SDK ist nicht im Paket von OAR. Das Relay lädt es, etwa 360–370 MB
(345–350 MB auf macOS arm64), wenn du dich anmeldest oder Claude einschaltest,
beim ersten Claude-Chat und bei einem Start des Relays, solange Claude in
Gebrauch ist. Ein erster Chat öffnet sich sofort, zeigt `⏳ Installing the Claude Agent SDK on the relay host,
once for this version.` und läuft, wenn der Download fertig ist. Die Zeile
**Claude Agent SDK** unter der CLI-Zeile zeigt seinen Zustand, mit
**Install**, **Cancel**, **Retry** (Erneut versuchen) oder **Reinstall** (Neu
installieren); Chats mit Claude API und DeepSeek nutzen dasselbe SDK. Auf
Android unter Termux, 32-Bit-ARM und FreeBSD gibt es keinen Build, und
Claude-Chats sind nicht verfügbar. Siehe
[Agent-SDKs](https://github.com/oar-sh/oar/wiki/Installation-%28DE%29#agent-sdks).

<a id="setup"></a>

## Einschalten

Claude ist standardmäßig aus. Öffne **Settings → Providers → Claude**. Unter
**Claude SDK**:

| Einstellung | Standard | Was sie tut |
|---|---|---|
| **Enable Claude for New Chat model selection** (Claude in der Modellauswahl für neue Chats aktivieren) | Aus | Macht Claude in **New Chat** (Neuer Chat) wählbar und startet die Modellerkennung. Wirkt sofort beim Umschalten, ohne **Save Claude settings** (Claude-Einstellungen speichern). |
| **Commit attribution** (Commit-Zuschreibung) | **OAR** | Was Commits und Pull Requests sagen. Siehe [Commit-Zuschreibung](#attribution). Braucht ebenfalls **Save Claude settings**. |

<kbd>Neu in 0.9.43</kbd> Eine **Claude model ID** (Claude-Modell-ID) gibt es nicht mehr:
Ein Chat startet auf dem Modell, das er nennt. Vor 0.9.43 setzte sie das
Standardmodell, `claude-sonnet-5`.

Eine Zeile unter den Einstellungen sagt, in welchem Zustand Claude ist. Claude
auszuschalten nimmt es aus **New Chat** heraus. <kbd>Neu in 0.9.30</kbd> Es verschiebt
keine Konversation: Auch eine, die noch keine Nachricht gesendet hat, behält
Claude. Vor 0.9.30 wechselten solche Konversationen zu Copilot.

<a id="models"></a>

### Modelle

Claude einzuschalten erkennt die Modelle, die das Agent SDK anbietet, und fügt
ihre `claude-*`-IDs zu den Auswahlen hinzu. Mit
[**Select Models → Claude SDK**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) (Modelle auswählen → Claude SDK)
wählst du, welche davon im Eingabebereich erscheinen. Vor 0.9.43 blieb das
Standardmodell immer aktiviert.

Long-Context-Varianten wie `claude-opus-5[1m]` erscheinen nicht als eigene
Modelle. Sie zeigen sich als Eintrag 1M im
[Feld **Context window**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#context-size) (Kontextfenster)
des Basismodells, in **New Chat** und in den Einstellungen des Eingabebereichs.

> [!NOTE]
> **Ein neues Modell kommt mit einem OAR-Update**
>
> Die Erkennung fragt den Claude-Code-Build, der mit dem Agent SDK gebündelt ist,
> daher lässt `claude update` allein kein neues Claude-Modell erscheinen. Es
> kommt mit einem OAR-Update.

<kbd>Neu in 0.9.46</kbd> OAR legt Claude Agent SDK 0.3.354 mit Claude Code 2.1.354 fest.
Die Erkennung findet Claude Opus 5.6 und Claude Sonnet 5.6 mit den
Effort-Stufen, die Claude Code für sie meldet; die 5.5-Modelle bleiben. Sie
läuft beim Start, bei der Prüfung im Hintergrund und wenn du in **🤗 Select
Models** auf **Refresh** (Aktualisieren) drückst.

<a id="account"></a>

## Das Claude-Konto

Unter der CLI-Zeile nennt die Kontozeile das angemeldete Konto und seinen Plan,
z. B. `Account: dev@example.com · Max plan`, oder `Not logged in`.

<a id="relogin"></a>

### Relogin (Neu anmelden)

1. Drück **Relogin**. Das Relay führt die Anmeldung der Claude CLI auf seinem
   Rechner aus.
2. Ein Link **Open the Claude login page** (Claude-Anmeldeseite öffnen) erscheint, mit einem Button
   **Copy link** (Link kopieren). Öffne den Link auf einem beliebigen Gerät und
   autorisiere auf claude.ai.
3. Claude.ai zeigt einen Code. Füge ihn in das Feld ein (**Paste the code from
   claude.ai**, Code von claude.ai einfügen) und drück **Submit code** (Code absenden; oder Enter).
4. Die Leiste meldet `Logged in as …`. Eine neue Modellerkennung läuft, du
   musst das Relay also nicht neu starten.

**Cancel** bricht die Anmeldung ab. Eine Anmeldung, die niemand abschließt,
endet nach 10 Minuten. Auf einem Relay läuft immer nur eine Anmeldung
gleichzeitig. Sie wird an jeden offenen Browser übertragen, du kannst sie also
auf einem Gerät beginnen und auf einem anderen abschließen, und das Schließen
der Einstellungen verliert sie nicht.

Das Relay hält kein Claude-Geheimnis. Die CLI schreibt die neue Anmeldung in den
Claude-Konfigurationsordner des Relay-Rechners (`~/.claude` oder den Ordner in
`CLAUDE_CONFIG_DIR`).

<a id="logout"></a>

### Logout (Abmelden)

**Logout** öffnet **Log out of Claude** (Von Claude abmelden), das das Konto nennt und sagt, wie
viele Claude-Worker laufen. Bestätige mit **Log out**. Neue Claude-Turns
schlagen dann fehl, bis du dich wieder anmeldest.

<a id="running"></a>

### Laufende Sessions

Laufende Claude-Sessions behalten das vorherige Konto, bis ihr Worker-Prozess
endet. Neue Sessions nutzen das neue Konto.

<a id="attribution"></a>

## Commit-Zuschreibung

Claude Code fügt den Commits, die ein Agent macht, normalerweise eine eigene
Zeile `Co-Authored-By: Claude …` hinzu und eine Zeile zu Pull-Request-Texten.
OAR lässt dich wählen:

| Wahl | Commits | Pull Requests |
|---|---|---|
| **OAR** (Standard) | Enden mit `Co-authored-by: Open Agent Relay (<model>) <no-reply@oar.sh>`, mit dem Namen des Modells in den Klammern, z. B. `Claude Fable 5.1`. | Enden mit `🤖 Generated with [Open Agent Relay](https://oar.sh)`. |
| **Vanilla** | Die eigenen Zeilen von Claude Code. | Die eigene Zeile von Claude Code. |
| **Off** (Aus) | Keine Zuschreibungszeile. | Keine Zuschreibungszeile. |

OAR und Off halten außerdem einen Link zur Session aus dem Commit- und
Pull-Request-Text heraus.

Stell die Wahl für das ganze Relay in **Settings → Providers → Claude →
Commit attribution** ein. Unter der Auswahl zeigt eine Beispielzeile, was
Commits sagen werden.

<a id="folder"></a>

### Pro Ordner

Der [**🧠**-Kontext-Button](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog) einer
Claude-Konversation zeigt **Commit attribution** für den Ordner der
Konversation, mit einer Auswahl: **Inherit (provider: …)** (Erben, Provider: …), **OAR**,
**Vanilla** oder **Off**. Eine Wahl hier gilt für jede Claude-Session in diesem
Ordner. **Inherit** kehrt zur relayweiten Einstellung zurück.

Eine Änderung erreicht eine laufende Session mit ihrer nächsten Nachricht. Ein
Wechsel zu Vanilla startet die CLI der Session zwischen Turns neu.
Claude-Cloud-Konversationen folgen ebenfalls der relayweiten Einstellung.
<kbd>Neu in 0.9.18</kbd> [Claude-API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#shared)-Chats sind
Claude-Sessions und folgen der Wahl des Ordners wie jede andere.
<kbd>Neu in 0.9.17</kbd> [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#attribution)-Konversationen
im Ordner folgen der Wahl des Ordners, wobei **Vanilla** als **OAR** gilt; ihre
relayweite Einstellung steht im Unter-Tab **DeepSeek**. Andere Provider sind
nicht betroffen.

<a id="background-limit"></a>

## Limit für Hintergrund-Befehle <kbd>Neu in 0.9.12</kbd>

**Settings → Providers → Claude → Claude background command limit** (Einstellungen → Provider → Claude → Limit für Claude-Hintergrundbefehle) legt fest,
wie lange ein Befehl, den Claude im Hintergrund ausführt, dauern darf, bevor
Claude Code ihn stoppt, wenn Claude dem Befehl keinen eigenen Timeout gibt. Der
Schieberegler reicht von 30 Minuten bis 8 Stunden in 30-Minuten-Schritten; der
Standard ist 2 Stunden. **Save Claude settings** speichert ihn. Claude kann für
einen einzelnen Befehl trotzdem bis zu 8 Stunden anfordern.

- Ein Befehl, den Claude im Vordergrund ausführt, wandert nach 2 Minuten in den
  Hintergrund, sodass der Turn weiterläuft, während er läuft, und erscheint mit
  seiner Konsole in der [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29).
- Befehle, die mit `sleep` beginnen, und Befehle von Subagents bleiben im
  Vordergrund und können den Turn dann bis zum Limit aufhalten.
- Claude bekommt das Limit mitgeteilt, außerdem die Anweisung, die volle
  Ausgabe eines langen Befehls in eine Logdatei zu schreiben, statt sie in
  `tail` oder `head` zu leiten, und einen Lauf, der einen Session-Neustart
  überleben muss, mit `nohup` losgelöst zu starten.
- Die CLI liest das Limit beim Start: Eine Änderung gilt für Claude-Sessions,
  die nach dem Speichern starten; eine laufende Session behält ihr Limit, bis
  sie neu startet. Claude-Cloud-Chats sind nicht betroffen; <kbd>Neu in 0.9.17</kbd>
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session)- und <kbd>Neu in 0.9.18</kbd>
  [Claude-API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#shared)-Chats, die ebenfalls Claude
  Code ausführen, nutzen dasselbe Limit.

OAR übergibt das Limit an Claude Code als `BASH_DEFAULT_TIMEOUT_MS`, mit
`BASH_MAX_TIMEOUT_MS` auf 8 Stunden und `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`
auf 2 Minuten. Diese drei werden für jede Claude-Session gesetzt, die OAR
startet, daher haben dieselben Variablen in der Umgebung des Relays keine
Wirkung.

<a id="thinking"></a>

## Effort und Thinking

<a id="effort"></a>

### Reasoning-Effort

Der [Reasoning-Effort](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#effort) wird pro
Nachricht gesetzt: Du kannst ihn zwischen Turns ändern. Das Feld **Effort**
(Reasoning-Effort) bietet `none` und
die Stufen an, die das Modell meldet (`low`, `medium`, `high`, `xhigh`, `max`).
**Ultracode** erscheint bei Modellen, die `xhigh` unterstützen. Es bedeutet
`xhigh`-Effort zusammen mit Multi-Agent-Workflow-Orchestrierung und verbraucht
deutlich mehr Tokens.

<a id="context"></a>

### Kontextfenster

Für Modelle mit einer 1M-Variante bietet das Feld **Context window** das
Standardfenster des Modells an (angezeigt als `—`, da der Katalog des SDK keine
Zahl enthält) und `1M`. Ein Modell, das es nur als 1M-Variante gibt, bietet nur
diese an.

<a id="thinking-control"></a>

### Thinking

Der **🧠**-Kontext-Button enthält außerdem zwei Einstellungen nur für Claude,
pro Konversation:

| Einstellung | Optionen | Standard |
|---|---|---|
| **Thinking** (Denken) | **On** (An), **Off** | An |
| **Thinking text** (Thinking-Text) | **Summarized** (Zusammengefasst), **Hidden** (Ausgeblendet) | Summarized |

Thinking einzuschalten und den Text zu ändern gilt ab der nächsten Nachricht.
Thinking auszuschalten gilt für die nächste CLI-Session. **Hidden** blendet nur
den Text aus; das Modell denkt trotzdem, und die Tokens zählen trotzdem.
**Off** ist die Einstellung, die Tokens spart.

<a id="features"></a>

## Was auf Claude besonders gut funktioniert

- **Nachsteuern.** Eine Nachricht, die du während eines laufenden Turns
  sendest, geht in diesen Turn; der Senden-Button heißt **Steer**
  (Nachsteuern). Siehe [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29)
  und [Während ein Turn läuft](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#sending).
- **Modi.** *plan* nutzt den eigenen Plan-Modus des SDK und endet mit einem
  Board **Plan ready** (Plan bereit) aus dem Plan-Tool von Claude. Siehe
  [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#claude).
- **Rückfrage-Karten.** `AskUserQuestion` von Claude wird zu einer Karte,
  Mehrfachauswahl inklusive. Siehe [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29).
- **Safety check.** <kbd>Neu in 0.9.22</kbd> OAR erlaubt die Tool-Aufrufe von Claude,
  außer einem Aufruf, den Claude Code als „nur durch eine Person“ markiert,
  etwa ein `rm -rf` des Arbeitsordners. Ein solcher wartet auf einer Karte
  **Safety check** (Sicherheitsprüfung) mit **Allow once** (Einmal erlauben) und
  **Deny** (Ablehnen), die nur du beantworten kannst. Siehe
  [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check).
- **Hintergrund-Tasks und Subagents.** Befehle im Hintergrund, Subagents,
  Monitore und Workflows überdauern die Antwort, die sie gestartet hat, und
  erscheinen in der [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel)
  des Eingabebereichs. Der Titel eines Subagents öffnet seine
  [vollständige Aufzeichnung](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#viewer). Nur ein
  Subagent im Hintergrund lässt sich einzeln stoppen; einer, der im aktuellen
  Turn läuft, stoppt mit dem Turn.
  [**Settings → General → Background task timeout**](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#timeout) (Einstellungen → Allgemein → Timeout für Hintergrund-Tasks)
  (Standard 4 h) begrenzt, wie lange Hintergrund-Tasks allein eine Session am
  Laufen halten.
- **Genaue Aufschlüsselung des Kontexts.** Der Button **🧠** zeigt die
  Kategorien, die das SDK meldet.
- **Automatische Kompaktierung.** Claude kompaktiert eine lange Session
  selbst. Das Fenster **🧠** hat einen Schieberegler **Auto-compact window** (Auto-Kompaktierungsfenster):
  **Auto**, 100k, 150k, 200k, 300k, 500k oder 1M. Siehe
  [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#window).
- **Pause am Nutzungslimit.** Ein Turn, der das Nutzungslimit des Abos
  erreicht, wird pausiert und läuft nach dem Reset weiter. Siehe
  [Wenn ein Nutzungslimit erreicht ist](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29).
- **Session-Kontinuität.** Die Session-ID des SDK wird gespeichert, daher wird
  eine Konversation fortgesetzt, nachdem ihr Worker neu gestartet ist.
- **Anhänge.** Bilder bis 5 MB werden inline gesendet. Größere Bilder und
  andere Dateien werden als Pfade übergeben, die Claude liest.

Claude-Turns haben keine Verbrauchszeile unter der Antwort. Die Plan-Limits von
Claude stehen in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#claude) (Verbrauch prüfen).

<a id="session"></a>

## Wo die Session liegt

Im [Dateibrowser](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#drives) öffnet der Button
**Session root** (Session-Stammordner; 🕵️) den eigenen Ordner der Session im Projektbereich des
Agent SDK, in `~/.claude/projects` (oder in `CLAUDE_CONFIG_DIR`). Der Verlauf
ist die `.jsonl`-Datei neben diesem Ordner. Der Ordner wird erst angelegt, wenn
die Session Subagent- oder Tool-Ergebnis-Dateien hat, daher kann er bei einer
jungen Konversation leer sein. Eine Konversation zu löschen löscht ihren
Verlauf.

<a id="environment"></a>

## Umgebungsvariablen

Setze diese in der Umgebung, in der das Relay startet.

| Variable | Was sie tut |
|---|---|
| `CLAUDE_CONFIG_DIR` | Der Claude-Konfigurationsordner statt `~/.claude`: die Anmeldung und wo Session-Ordner gesucht werden. |
| `CLAUDE_CODE_EXECUTABLE` | Die Claude-Code-Binary, die die Worker statt des mit dem Agent SDK gebündelten Builds nutzen. Eine Installation oder ein Update aus der Leiste setzt sie für dich. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Überschreibt das Auto-Kompaktierungsfenster. Die Zeile unter dem Schieberegler nennt sie dann als Quelle. Wird von Claude Code selbst gelesen; wo Sessions unter tmux laufen, erreicht sie die Einstellung für das Relay nicht (siehe [welche Variablen die Agents erreichen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers)). |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | <kbd>Neu in 0.9.12</kbd> Werden nicht aus der Umgebung des Relays gelesen: OAR setzt sie für jede Claude-Session aus dem [Limit für Hintergrund-Befehle](#background-limit). |
| `CLAUDE_CODE_OAUTH_TOKEN` | Ein Anmelde-Token statt der Anmeldedatei der CLI, für [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29) und für lokale Claude-Chats, deren CLI es der Anmeldedatei vorzieht. <kbd>Neu in 0.9.17</kbd> Nur Claude- und Claude-Cloud-Worker bekommen es, unter tmux über eine Datei, die nur der Benutzer des Relays lesen kann; die Worker anderer Provider, auch die von DeepSeek, nie. |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` | <kbd>Neu in 0.9.17</kbd> Werden nicht an die Worker übergeben. Ein Claude-Chat läuft auf der Claude-Anmeldung, nie auf einem Key in der Umgebung des Relays; vor 0.9.17 zog Claude Code einen solchen Key der Anmeldung vor. Ein Claude-API-Chat läuft auf dem Key, der in **Settings → Providers → Claude API** gespeichert ist, nie auf diesen. |

<kbd>Neu in 0.9.18</kbd> **Ein Abo-Chat läuft nie auf einem API-Key.** Claude Code nimmt
einen API-Key statt deiner Claude-Anmeldung, wenn eine seiner eigenen
Einstellungen ihm einen gibt: `env.ANTHROPIC_API_KEY` in
`~/.claude/settings.json` oder in `.claude/settings*.json` des Chat-Ordners,
ein `apiKeyHelper` oder eine Console-Anmeldung. Ein solcher Chat lief früher
auf diesem Key und belastete dessen Besitzer. Jetzt stoppt der Turn, wenn
Claude Code startet, mit einer Notiz, die die Quelle und die zu entfernende
Einstellung nennt, und dem Code `relay.subscription-key-source`. Claude Code
sendet seine erste Modellanfrage einen Moment nach diesem Start, daher kann
höchstens eine Modellanfrage vorher über den Key rausgehen. Um einen Chat auf
einem API-Key zu betreiben, nutze [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29) und
seinen Abrechnungsschalter.

<a id="troubleshooting"></a>

## Fehlerbehebung

| Problem | Was zu tun ist |
|---|---|
| Claude fehlt in **New Chat** | Schalte **Enable Claude for New Chat model selection** in **Settings → Providers → Claude** ein. |
| Die CLI-Zeile zeigt **Not installed** (Nicht installiert), oder die Kontozeile kann das Konto nicht lesen | Die Anmeldung im Browser und die Kontozeile brauchen `claude` auf dem Rechner des Relays. Drück **Install** oder installiere es selbst und öffne die Einstellungen erneut. |
| `Not logged in`, oder eine Antwort sagt, dass Claude sich nicht authentifizieren kann | Drück **Claude settings** (Claude-Einstellungen) an der fehlgeschlagenen Antwort, dann **Relogin** (oder führ `claude` auf dem Rechner aus). Sende die Nachricht dann erneut. |
| Die Anmeldung ist abgelaufen | Wie oben. Eine laufende Session behält ihr altes Token, bis ihr Worker endet; sende die Nachricht nach der Anmeldung erneut. |
| Die Antwort verweist auf Abrechnung, Abo oder die Organisation | Prüf das Konto, das die Leiste nennt: sein Abo, seine Zahlungsmethode und ob die Organisation Claude Code erlaubt. **Relogin** meldet ein anderes Konto an. |
| Ein Turn wurde an einem Nutzungslimit pausiert | Warte auf den Reset oder nutze **Resume now** (Jetzt fortsetzen) oder **Cancel** im Banner. Siehe [Wenn ein Nutzungslimit erreicht ist](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29). |
| Ein neues Modell fehlt in der Liste **Model** (Modell) | Modelle kommen aus dem gebündelten Claude-Code-Build des SDK; sie kommen mit einem OAR-Update, nicht mit `claude update`. |
| Ein Chat wartet mit `Installing the Claude Agent SDK`, oder die Zeile **Claude Agent SDK** zeigt *Install failed* (Installation fehlgeschlagen) oder *Not available on this platform* (Auf dieser Plattform nicht verfügbar) | <kbd>Neu in 0.9.24</kbd> Siehe [Agent-SDKs](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#agent-sdks) in der Fehlerbehebung. |
| <kbd>Neu in 0.9.18</kbd> `Claude Code took an API key for this subscription turn (source "…"), so the turn was stopped` (`relay.subscription-key-source`) | Entferne `ANTHROPIC_API_KEY` aus dem `env` der Einstellungen von Claude Code (`~/.claude/settings.json` oder `.claude/settings*.json` des Ordners), entferne einen `apiKeyHelper` oder melde die Console-Anmeldung ab und sende die Nachricht dann erneut. Um den Chat auf dem in Settings gespeicherten Key zu betreiben, [stell ihn auf API-Key um](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing). |
| **Relogin** schlägt unter Windows fehl | Der Anmeldeablauf ist für Linux und macOS gebaut; unter Windows funktioniert er nur nach Möglichkeit. Führ stattdessen `claude` in einem Terminal aus. |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/claude/">oar.sh/de/docs/providers/claude/</a>. Änderungen hier werden überschrieben.</sub>
