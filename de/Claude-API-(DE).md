<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Claude-API) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Claude-API-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Claude-API-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Provider Claude API betreibt [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29)-Chats mit
einem API-Key aus der Claude Console statt mit deinem Claude-Abo. Der Agent ist
derselbe: Claude Code auf dem Rechner des Relays, mit denselben Tools, Modi,
Rückfrage-Karten, Subagents, demselben Nachsteuern und denselben
Hintergrund-Tasks. Nur die Abrechnung ändert sich. Turns werden der
Console-Organisation berechnet, zu der der Key gehört.

Claude API steht neben deinem Abo, nicht an seiner Stelle. Du kannst einen Chat
auf dem Key starten, einen auf dem Abo starten und einen Claude-Chat zwischen
Turns vom einen zum anderen verschieben, wobei er seine Session behält. Ein
optionales Monatslimit stoppt die Ausgaben auf dem Key, sobald die Schätzung
dieses Relays es erreicht. Die Tabelle aller Provider steht unter
[Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#matrix).

<a id="api-key"></a>

## Der API-Key

Du brauchst einen API-Key aus der Claude Console, zu finden unter **API keys**
(API-Keys) auf platform.claude.com. Leg ihn in einem Workspace an; siehe [Grenzen](#limits).
Öffne [**Settings → Providers → Claude API**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#providers) (Einstellungen → Provider → Claude API),
den Unter-Tab nach **Claude**.

| Einstellung | Standard | Was sie tut |
|---|---|---|
| **Enable Claude API for New Chat and the billing switch** (Claude API für neue Chats und den Abrechnungsschalter aktivieren) | an, sobald ein Key gespeichert ist | Bietet **Claude API** in **New Chat** (Neuer Chat) an und den [Abrechnungsschalter](#switch-billing) in Claude-Chats. Lässt sich nicht anhaken, bevor ein Key gespeichert ist, und wirkt sofort beim Umschalten. |
| Das Key-Feld (`Claude Console API key…`) | leer | Dein Key. Sobald ein Key gespeichert ist, zeigt das Feld `Saved API key (enter to replace)`. Lass es leer, um den gespeicherten Key zu behalten. |
| **Monthly cap in US dollars (optional)** (Monatslimit in US-Dollar, optional) | leer (`No cap`) | Stoppt neue Turns auf dem Key, sobald die Schätzung dieses Monats es erreicht. Siehe [Das Monatslimit](#monthly-cap). |
| **Save Claude API settings** (Claude-API-Einstellungen speichern) | | Speichert die Felder oben. Das erste Speichern eines Keys schaltet Claude API auch ein. |
| **Refresh models** (Modelle aktualisieren) | | Fragt Anthropic erneut, welche Modelle der Key nutzen darf. |
| **Remove saved key** (Gespeicherten Key entfernen) | | Fragt `Remove the saved Claude API key?` und löscht dann den Key und die Modellliste des Keys und schaltet Claude API aus. <kbd>Neu in 0.9.24</kbd> Welche Modelle an waren, bleibt erhalten: Ein erneut hinzugefügter Key findet sie so vor, wie sie waren. |
| **Claude tab** (Claude-Tab) | | Öffnet den Unter-Tab **Claude**, der die gemeinsamen Einstellungen enthält. Siehe [Gemeinsam mit Claude](#shared). |

<kbd>Neu in 0.9.43</kbd> Ein **Default model** (Standardmodell) gibt es nicht mehr: Ein
Chat startet auf dem Modell, das er nennt. Vor 0.9.43 war es das
Standardmodell des Tabs **Claude**, wenn der Key es anbot, sonst das erste
Sonnet.

<kbd>Neu in 0.9.24</kbd> Eine Zeile **Claude Agent SDK** oben im Unter-Tab zeigt das
SDK, auf dem Claude-API-Chats laufen, dasselbe wie bei Claude, das das Relay
einmal pro OAR-Version lädt. Siehe
[Das Claude Agent SDK](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#agent-sdk).

Die Zeile unter den Feldern sagt, wo du stehst:

| Status | Bedeutung |
|---|---|
| `No API key saved. Claude chats run on the relay host's Claude login.` | Es ist kein Key gespeichert. |
| `API key saved, Claude API is off. Switch it on to offer it in New Chat.` | Ein Key ist gespeichert, und der Schalter ist aus. |
| `API key saved. Claude API is on: pick it in New Chat, or switch a Claude chat to the API key.` | Bereit. |
| `API key saved, but Anthropic refused it: …` | Anthropic hat den Key beim Speichern oder beim Aktualisieren seiner Modelle nicht akzeptiert. Der Key bleibt gespeichert; die Zeile bleibt, bis ein Speichern oder **Refresh models** durchgeht. |

Starte dann wie gewohnt eine Konversation: Wähl in **New Chat** **Claude API**.
Siehe [Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider).
Ein Claude-API-Chat trägt ein goldenes Label **Claude API**, und der
Sperrhinweis unter **Model** (Modell) in den Einstellungen des
Eingabebereichs lautet `🔒 Session locked to Claude API models.`

<a id="key-check"></a>

### Welche Keys angenommen werden

- Ein Console-API-Key, ein Key, der mit `sk-ant-` beginnt, mit 8 bis 512
  Zeichen ohne Leerzeichen.
- Claude-Anmelde- und Session-Tokens sowie Admin-Keys werden beim Speichern
  abgelehnt, mit einer Meldung, die nennt, was eingefügt wurde, z. B. `This is an Anthropic
  Admin API key (it manages an organisation and cannot run models), not an API
  key.` Ein Key eines anderen Herstellers bekommt `This does not look like a Claude API
  key.` Keine Meldung zitiert den Key.
- Ob Anthropic den Key akzeptiert, zeigt sich, wenn das Relay nach seinen
  Modellen fragt (siehe [Modelle](#models)). Ein abgelehnter Key bleibt
  gespeichert, und die Statuszeile sagt, warum.

<a id="key-changes"></a>

### Den Key speichern, ändern und entfernen

- Einen anderen Key zu speichern leert die Modellliste des Keys und stoppt die
  laufenden Claude-API-Worker, auch einen mitten in einem Turn, also ändere den
  Key zwischen Turns. Die nächste Nachricht startet sie mit dem neuen Key.
- Den Key zu entfernen wird abgelehnt, solange irgendein Claude-API-Chat eine
  Nachricht gesendet oder eine eingereiht hat: `Cannot remove the Claude API key while N Claude API
  conversation(s) still exist. Switch Claude API off for new conversations
  instead.` Es wird auch abgelehnt, solange noch ein Worker auf dem Key läuft.
- <kbd>Neu in 0.9.30</kbd> Den Key zu entfernen oder Claude API auszuschalten
  verschiebt keinen Chat: Einer, der noch keine Nachricht gesendet hat, bleibt
  ein Claude-API-Chat, und seine erste Nachricht schlägt mit dem üblichen
  Hinweis fehl. Vor 0.9.30 wechselten solche Chats zu Copilot. Ein Chat auf dem
  Key, der schon begonnen hat, behält seinen Abrechnungsschalter, sodass du ihn
  aufs Abo verschieben kannst; seine Turns auf dem Key laufen nicht, solange
  Claude API aus ist.

<a id="switch-billing"></a>

## Einen Chat zwischen Abo und Key wechseln

<kbd>Neu in 0.9.21</kbd> Ein Claude-Chat, mit beiden Abrechnungsarten, hat in den
[Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) des
Eingabebereichs ein Feld **Billing** (Abrechnung), einen Schalter
**Subscription** | **API key** (Abo | API-Key). <kbd>Neu in 0.9.42</kbd> Die
Beschriftung des Eingabebereichs endet mit der Seite, auf der der Chat ist,
als Wort: **Code** (orange) beim Abo, **API** (gelb) beim Key. Ein Tippen auf
das Wort öffnet die Einstellungen bei **Billing**; vor 0.9.42 tat das eine
Plakette neben der Beschriftung, **Subscription** oder **API key**. Beide
erscheinen, solange Claude API mit einem gespeicherten Key
eingeschaltet ist. Ein Chat, der auf dem
Key läuft, behält ihn, nachdem Claude API ausgeschaltet wurde, damit er
zurückwechseln kann.

- **Ab dem nächsten Turn.** Ein laufender Turn endet mit der Abrechnung, mit
  der er begonnen hat. Bereits eingereihte Nachrichten laufen mit der neuen.
- **Die Session bleibt.** Das Relay startet das Claude Code des Chats zwischen
  Turns neu und setzt dieselbe Session fort. Es wartet auf den laufenden Turn,
  eine offene Frage, eine Kompaktierung oder Hintergrund-Tasks, und der
  Schalter sagt, worauf, z. B. `Moves to the API key after the running turn.`
- **Der erste Turn auf dem Key kostet mehr.** Er hat keinen Prompt-Cache. Der
  Schalter sagt das: `The first turn on the API key has no prompt cache and costs more.`
- **Der Verlauf vermerkt jeden Wechsel**, z. B. `💳 Billing: this chat
  runs on the Claude API key from the next turn.`, mit `(switched by an
  agent)` oder `(switched at the usage limit)`, wo das zutrifft.
- **Wenn eine Seite nicht wählbar ist**, ist ihr Button ausgegraut, und ihr
  Tooltip sagt, warum. Der Wechsel wird abgelehnt, wenn Claude API keinen Key
  hat oder aus ist, wenn das [Limit](#monthly-cap) dieses Monats erreicht ist
  (der Schalter sagt dann `This month's
  Claude API cap is reached: the chat stays on the subscription.`), wenn
  Claude für einen Wechsel zurück aufs Abo ausgeschaltet ist
  (`CLAUDE_NOT_CONFIGURED`) oder wenn das Modell des Chats nicht auf der
  Modellliste der anderen Seite steht.
- **Eine Seite, die nicht aktuell ist.** Eine Nachricht, die von einer Seite
  gesendet wird, die noch die alte Abrechnung zeigte, wird nicht mit der neuen
  gesendet: Ihr Text geht zurück in den Entwurf.

Nichts anderes wechselt einen Chat. Es gibt drei Wege: den Schalter, das
Banner am Nutzungslimit und das `send` eines Agents:

- **Am Nutzungslimit.** Wenn ein Abo-Chat
  [am Nutzungslimit von Claude pausiert](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29#by-provider)
  ist, bietet das Banner **Switch this chat to API key** (Diesen Chat auf API-Key umstellen) an, wenn der Chat
  wechseln darf. Der pausierte Turn läuft dann sofort auf dem Key weiter. Am
  Limit sagt das Banner `No switch to the API key: this month's Claude API cap is reached.`
- **Durch einen Agent.** `send` von
  [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#send) nimmt für eine
  Claude-Session `provider` (`claude` oder `claude-api`) und wechselt sie
  zusammen mit der Nachricht. Die Freigabekarte sagt dann
  `Switches billing to API key`.

Es gibt keine Einstellung pro Ordner für die Abrechnung: Jeder Chat hat seine
eigene, gewählt in **New Chat** und geändert mit dem Schalter. Was ein Ordner
festlegt, seine [Commit-Zuschreibung](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#folder), gilt für
beide Abrechnungsarten.

<a id="monthly-cap"></a>

## Das Monatslimit

**Monthly cap in US dollars (optional)** begrenzt, was dieses Relay in einem
Kalendermonat auf dem Key ausgibt, nach seiner eigenen
[Schätzung](#usage-card). Beträge über 0, bis 1.000.000, mit höchstens zwei
Nachkommastellen; lass das Feld für kein Limit leer.

Sobald die Schätzung dieses Monats das Limit erreicht:

- **Ein neuer Turn auf dem Key läuft nicht.** Der Chat bekommt eine Notiz, die
  mit `Error code: relay.claude-api-cap-reached.` endet, und die Buttons
  **Claude API settings** (Claude-API-Einstellungen; öffnet den Tab am Limit-Feld) und **Switch to
  subscription** (Zum Abo wechseln).
- **Ein Wechsel auf den Key wird abgelehnt**, vom Schalter, vom Banner am
  Nutzungslimit oder von einem Agent.
- **New Chat lehnt einen Claude-API-Chat ab.** Der Dialog bleibt offen, mit
  dem Grund, **Claude API settings** und **Start on subscription** (Mit Abo
  starten), das denselben Chat stattdessen auf Claude startet (angeboten,
  solange Claude eingeschaltet ist). Auf dem Handy scrollt der Dialog dorthin.
- **Agents werden auch abgelehnt.** Das `send` eines Agents an eine Session auf
  dem Key und sein `create_session` für einen Claude-API-Chat werden abgelehnt:
  Das Relay antwortet mit 409 `CLAUDE_API_CAP_REACHED`, und nichts wird
  eingereiht oder angelegt.
- **Ein Turn, den Claude Code selbst startet** auf dem Key, wenn ein
  Hintergrund-Task sich zurückmeldet, bekommt die Notiz, und die
  Hintergrund-Tasks des Chats werden gestoppt, da jede Rückmeldung einen
  weiteren solchen Turn starten würde. Seine erste Anfrage kann bereits
  berechnet sein. Die Notiz kommt einmal pro Chat, bis das Limit wieder frei
  ist, eine Claude-API-Einstellung gespeichert wird oder ein Turn des Chats
  wieder auf dem Key läuft.

Ein Turn, der schon läuft, wird beendet. Die Kosten eines Turns werden bei
seinem Ende verbucht, daher können laufende Turns den Monat über das Limit
bringen. Das Limit zählt nur den Teil der Schätzung, der einen Preis hat (siehe
[Grenzen](#limits)). Solange ein Limit gesetzt ist und die Ausgaben sich nicht
lesen lassen, gilt das Limit als erreicht. Der Monat ist der des Relays: Er
beginnt um Mitternacht am 1. in der Zeitzone des Relays neu. Ausgabenlimits aus
der Console gelten zusätzlich.

Dieselbe Notiz und dieselben Buttons kommen, wenn Claude API keinen Key hat
(`relay.claude-api-not-configured`) oder ausgeschaltet ist: Der Turn läuft
nicht. New Chat lehnt dann ebenfalls einen Claude-API-Chat ab, mit
`CLAUDE_API_NOT_CONFIGURED`.

<a id="usage-card"></a>

## Die Verbrauchskarte

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#claude-api) (Verbrauch prüfen)
hat einen Tab **Claude API**, solange ein Key gespeichert ist, auch wenn Claude
API ausgeschaltet ist, damit die Ausgaben des Monats sichtbar bleiben. Er
zeigt, was die Turns dieses Relays auf dem Key geschätzt gekostet haben:

| Teil | Was er zeigt |
|---|---|
| Balken **Monthly cap** (Monatslimit) | Nur wenn ein Limit gesetzt ist: die Schätzung dieses Monats gegen das Limit, markiert als *estimated* (geschätzt), mit dem Zeitpunkt, an dem es neu beginnt. |
| **Estimated today** (Geschätzt heute), **Estimated this month** (Geschätzt diesen Monat) | Die Ausgaben des Tages und des bisherigen Monats. |
| **Estimated spend by model, this month** (Geschätzte Ausgaben nach Modell, diesen Monat) | Eine Zeile pro Modell, mit dem, was es heute gekostet hat. |
| Der Hinweis zur Schätzung | Woher die Zahlen kommen. |
| **Tokens**, **Tokens by model, this month** (Tokens nach Modell, diesen Monat) | <kbd>Neu in 0.9.20</kbd> Die [Tokens-Abschnitte](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#tokens), die jeder Tab hat, mit frischer Eingabe, Ausgabe, Cache-Schreib- und Cache-Lesezugriffen getrennt. Sie ersetzen das frühere **Tokens by model, this month** der Karte, das Cache-Schreibzugriffe in der sonstigen Eingabe mitzählte. Die Tage vor dem Upgrade werden übernommen, mit den Cache-Schreibzugriffen in der Eingabe. |

Der Balken wechselt bei 50 % und 75 % des Limits die Farbe und wird bei 90 %
rot, wie jeder Balken; siehe [Eine Karte lesen](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#card).
Die Karte verlinkt auf **Console billing** (Console-Abrechnung) und **Console limits** (Console-Limits).

**Woher die Zahlen kommen.** Sie sind die eigene Schätzung von Claude Code aus
seiner Preistabelle, für die Turns auf dem gespeicherten Key auf diesem Relay,
daher sind Subagents, Kompaktierung und Websuche enthalten. OAR führt keine
eigene Preistabelle. Tage und Monat folgen der Uhr und Zeitzone des Relays.
Turns, die aus dem API-Guthaben eines Max- oder Team-Plans bezahlt werden,
zählen ebenfalls; OAR sieht dieses Guthaben nicht, ebenso wenig das Guthaben in
der Console. Die Abrechnungsseite der Console hat die echten Zahlen und das
Guthaben. <kbd>Neu in 0.9.20</kbd> Ein Turn wird nicht mehr doppelt gezählt, wenn Claude
Code eines seiner Ergebnisse ohne Verbrauch pro Modell gemeldet hat; früher
zählte das nächste Ergebnis diesen Turn noch einmal.

**Tokens ohne Preis.** Ein Modell, für das Claude Code keinen Preis hat, zeigt
`no price known` statt eines Betrags, nie 0 $. Eine Summe, die solche Tokens
auslässt, lautet `(estimate incomplete)`.

Ein Agent kann dieselbe Karte mit der Aktion `usage` von
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#usage) lesen.

<a id="models"></a>

## Modelle

Das Relay fragt Anthropic, welche Modelle der Key nutzen darf
(`GET /v1/models`), wenn du einen Key speicherst, wenn du Claude API wieder
einschaltest, und bei **Refresh models**: im Tab oder mit **Refresh**
(Aktualisieren) in
[**🤗 Select Models**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) (Modelle auswählen).
Eine Anfrage gibt nach 10 Sekunden auf.

- **Bis zur ersten Antwort** bietet der Tab die Modelle des Tabs **Claude** an,
  mit dem Hinweis `Not listed by Anthropic yet: the Claude tab's models stand in
  until the key's list is read.`
- **Eine fehlgeschlagene Anfrage** behält die Liste, die das Relay hatte;
  **Refresh models** meldet
  `Claude API model discovery failed. The stored models were kept: …`.
- **Long Context.** Ein Modell mit einem Fenster von 1M Tokens oder mehr, oder
  eines, dessen 1M-Variante der Tab **Claude** listet, bekommt auch seine
  `[1m]`-Variante, angeboten im Feld
  [**Context window**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#context-size) (Kontextfenster)
  wie bei Claude.
- **Welche erscheinen.** **🤗 Select Models → Claude API** wählt, welche
  Modelle der Eingabebereich anbietet. Vor 0.9.43 wurde das **Default model**
  immer angeboten. <kbd>Neu in 0.9.24</kbd> Jedes Modell behält den Zustand, den du ihm gegeben
  hast; siehe
  [Pro Modell gemerkt](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#remembered).
- **Pro Nachricht.** Ein Chat kann sein Modell zwischen Turns wechseln, wie bei
  Claude.

<a id="reasoning-effort"></a>

## Reasoning-Effort

Das Feld [**Effort**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#effort) (Reasoning-Effort) funktioniert
wie bei [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#effort). Die Stufen kommen aus der
Modellliste von Anthropic: `none` und die Stufen, die das Modell meldet, plus
**Ultracode** bei einem Modell, das `xhigh` hat. Ein Modell, das keine
Effort-Unterstützung meldet, bietet nur `none` an. Bevor die Liste des Keys
gelesen ist, hat ein Modell die Stufen, die der Tab **Claude** dafür hat. Der
Dialog **🧠** hat dieselben Schalter für **Thinking** (Denken) wie bei Claude.

<a id="shared"></a>

## Gemeinsam mit Claude

Commit-Zuschreibung, das Limit für Hintergrund-Befehle, die Effort-Stufen und
das Kompaktierungsfenster sind die des Tabs **Claude**, daher ändert ein
Wechsel nur, wer bezahlt:

- [Commit-Zuschreibung](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#attribution), mit der Wahl
  eines Ordners aus dem Dialog **🧠**;
- das [Limit für Hintergrund-Befehle](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#background-limit);
- das [Auto-Kompaktierungsfenster](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#window).

**Ein Claude-Konfigurationsordner.** Claude-API-Chats nutzen denselben
Claude-Code-Ordner wie Abo-Chats (`~/.claude` oder `CLAUDE_CONFIG_DIR`):
dieselben Skills, Plugins, MCP-Server und Verläufe. Das erlaubt einem Chat,
beim Wechsel seine Session zu behalten. Einstellungen in diesem Ordner oder in
`.claude/` des Chat-Ordners können den Key nicht umleiten: Das Relay legt die
Adresse von Anthropic und den Key darüber fest.

**Nicht auf dem Key.** Die Plan-Anzeigen von Claude und die
[Pause am Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29) gelten nicht: Ein
Turn, den Anthropic ablehnt, schlägt mit einer Notiz fehl. Claude-API-Chats
laufen mit allen Hooks und der Statuszeile aus; siehe [Sicherheit](#security).

**Überall sonst gilt Claude.** Wo andere Seiten beschreiben, was Claude-Chats
tun, etwa Subagents, Hintergrund-Tasks, Kompaktierung, das Plan-Board,
Rückfrage-Karten oder der Senden-Button während eines Turns, tut ein
Claude-API-Chat dasselbe.

<a id="limits"></a>

## Grenzen

- **Ein Key außerhalb eines Workspace bekommt HTTP 400.** Anthropic beantwortet
  einen Key, der an keinen Workspace gebunden ist, mit HTTP 400, und der Tab
  sagt `API key saved, but
  Anthropic refused it: …`. Leg den Key in einem Workspace in der Claude
  Console an und speichere diesen. Den Workspace in OAR anzugeben ist geplant.
- **Modelle ohne Preis.** Ein Modell, für das Claude Code keinen Preis hat,
  derzeit Claude Haiku 5.5, zeigt `no price known` auf der Karte. Seine Tokens
  fehlen in der Schätzung und im Limit.
- **Die Schätzung ist die dieses Relays.** Andere Nutzung des Keys ist nicht
  enthalten; die Console hat jede Anfrage.
- **Kein Guthaben.** OAR liest weder das Guthaben in der Console noch das
  API-Guthaben des Plans.
- **Keine Basis-URL.** Der Key geht nur an `https://api.anthropic.com`. Es gibt
  keine Einstellung für einen anderen Endpunkt.
- **Der Agent kann den Key lesen.** Siehe [Sicherheit](#security).

<a id="errors"></a>

## Fehlercodes

Eine fehlgeschlagene Claude-API-Antwort endet mit `Error code: relay.<code>.`
und, bei manchen Codes, mit Buttons, die direkt zur Lösung führen:

| Code | Wann | Buttons |
|---|---|---|
| `relay.claude-api-cap-reached` | Die Schätzung dieses Monats hat das [Limit](#monthly-cap) erreicht; der Turn lief nicht. | **Claude API settings** (am Limit-Feld), **Switch to subscription** |
| `relay.claude-api-not-configured` | Claude API hat keinen Key, ist ausgeschaltet, oder das Relay konnte es nicht prüfen; der Turn lief nicht. | **Claude API settings**, **Switch to subscription** |
| `relay.claude-api-key` | Anthropic hat den Key nicht akzeptiert (HTTP 401 oder 403). | **Claude API settings** |
| `relay.claude-api-key-source` | Claude Code ist mit anderen Zugangsdaten als dem gespeicherten Key gestartet, und der Turn wurde gestoppt. Siehe [Sicherheit](#security). | **Claude API settings** |
| `relay.claude-api-credit` | Das Guthaben des Kontos ist zu niedrig. | **Add funds** (Guthaben hinzufügen), **Claude API settings** |
| `relay.claude-api-billing` | Anthropic hat die Anfrage aus einem Abrechnungsgrund abgelehnt (HTTP 402). | **Console billing** |
| `relay.claude-api-spend-limit` | Das Konto hat ein in der Console gesetztes Ausgabenlimit erreicht. | **Console limits** |
| `relay.claude-api-rate-limit` | Anthropic drosselt den Key oder ist überlastet (HTTP 429 oder 529). | **Console limits** |

**Claude API settings** öffnet **Settings → Providers → Claude API**. **Add
funds** und **Console billing** öffnen die Abrechnungsseite der Console,
**Console limits** ihre Limit-Seite. **Switch to subscription** verschiebt den
Chat ab seinem nächsten Turn auf dein Abo; sende die Nachricht erneut.

Die eigenen Ablehnungen des Relays haben ebenfalls Codes:

| Code | Wo | Bedeutung |
|---|---|---|
| `CLAUDE_API_CAP_REACHED` | New Chat, der Abrechnungsschalter, `send` oder `create_session` eines Agents | Das Limit ist erreicht. |
| `CLAUDE_API_NOT_CONFIGURED` | New Chat, der Abrechnungsschalter | Claude API hat keinen Key oder ist ausgeschaltet. |
| `CLAUDE_NOT_CONFIGURED` | New Chat, der Abrechnungsschalter | Der Claude-Provider (das Abo) ist ausgeschaltet: Ein Claude-Chat lässt sich nicht starten, und ein Chat auf dem Key kann nicht zurückwechseln. Schalte Claude in **Settings → Providers → Claude** ein. |
| `CLAUDE_BILLING_MODEL_UNAVAILABLE` | Der Abrechnungsschalter | Das Modell des Chats steht nicht auf der Liste der anderen Seite. Wähl ein Modell, das sie hat, und wechsle dann. |
| `CLAUDE_BILLING_SWITCH_REQUIRED`, `CLAUDE_BILLING_CHANGED` | Senden einer Nachricht | Die Nachricht nennt die andere Abrechnung oder kommt von einer Seite, die noch die alte zeigt. Nichts wird gesendet; der Text geht zurück in den Entwurf. |

<a id="troubleshooting"></a>

## Fehlerbehebung

| Problem | Was zu tun ist |
|---|---|
| Claude API fehlt in **New Chat**, oder der Schalter lehnt **API key** ab | Speichere einen Key in **Settings → Providers → Claude API** und prüf, dass **Enable Claude API for New Chat and the billing switch** angehakt ist und die Ausgaben des Monats das Limit nicht erreicht haben. Der Tooltip des Schalters sagt, warum. |
| `API key saved, but Anthropic refused it: …` mit einem 400, oder jeder Turn schlägt mit HTTP 400 fehl | Der Key ist an keinen Workspace gebunden. Leg einen in einem Workspace in der Claude Console an und speichere ihn. |
| `relay.claude-api-key` | Der Key ist falsch oder wurde widerrufen. Füge einen gültigen Key ein und speichere ihn, zwischen Turns. |
| `relay.claude-api-credit`, `relay.claude-api-billing` oder `relay.claude-api-spend-limit` | Drück **Add funds**, **Console billing** oder **Console limits**, behebe es in der Claude Console und sende die Nachricht dann erneut. |
| `relay.claude-api-cap-reached` | Drück **Switch to subscription** oder erhöhe das Limit über **Claude API settings**. Das Limit beginnt am 1. neu. |
| New Chat meldet, dass das Limit erreicht ist | Drück **Start on subscription** oder erhöhe das Limit. |
| Die Karte zeigt `no price known` für ein Modell | Claude Code hat noch keinen Preis dafür (derzeit Claude Haiku 5.5). Seine Tokens werden aufgeführt, sind aber nicht in der Schätzung oder im Limit. |
| Die Ausgaben auf der Karte sind niedriger als in der Console | Die Karte zählt nur die Turns dieses Relays auf dem Key. |
| `relay.claude-api-key-source` | Entferne den `apiKeyHelper` oder andere Zugangsdaten aus den Einstellungen von Claude Code auf dem Rechner des Relays (`settings.json`), prüf den Key im Tab und sende die Nachricht dann erneut. |
| `Cannot remove the Claude API key while …` | Archiviere oder lösche diese Chats, verschiebe sie aufs Abo oder schalte stattdessen Claude API aus. |

<a id="security"></a>

## Sicherheit

**Wo der Key liegt.** Der Key wird in der
[Datenbank](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#database) des Relays auf dem
Rechner des Relays gespeichert und nie an einen Browser gesendet: Der Tab sagt
nur, dass einer gespeichert ist. Das Relay nutzt ihn selbst für eine Anfrage,
die Modellliste, und sendet ihn an `https://api.anthropic.com` und nirgendwo
sonst hin. Er erreicht nur die Worker von Claude-API-Chats, wo Sessions unter
tmux laufen, über eine Datei, die nur der Benutzer des Relays lesen kann. Im
Worker erreicht er Claude Code über dessen Umgebung und über Einstellungen, die
auf seiner Standardeingabe übergeben werden, nie über seine Befehlszeile, die
andere Benutzer des Rechners lesen können. Ein Key in der eigenen Umgebung des
Relays (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`) erreicht keinen Chat.

**Was der Agent sehen kann.** Die eigenen Befehle des Agents können den Key aus
ihrer Umgebung lesen, wie bei jedem Key, den eine CLI hält. Das Relay ersetzt
den Key durch `[redacted]` in allem, was ein Worker sendet, und im Log des
Workers, ab dem Moment, in dem er gespeichert ist, wie bei
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#key-storage). Das hält ihn aus dem heraus,
was OAR speichert und zeigt; gegen den Agent ist es keine Schranke.

**Die Zugangsdaten werden geprüft, und eine Modellanfrage kann vorher
rausgehen.** Ein Claude-API-Chat teilt sich den Claude-Code-Ordner, in dem
deine Claude-Anmeldung liegt. Das Relay setzt den gespeicherten Key über alle
Zugangsdaten in den Einstellungen dieses Ordners oder des Chat-Ordners, und
wenn der Startbericht von Claude Code eine andere Quelle für seinen Key nennt,
stoppt das Relay den Turn sofort (`relay.claude-api-key-source`). Claude Code
wartet nicht auf diese Prüfung: Es sendet seine erste Modellanfrage etwa 50 bis
90 ms nach dem Bericht, daher kann eine Modellanfrage bereits mit den anderen
Zugangsdaten rausgegangen sein, z. B. deiner Claude-Anmeldung, bevor der Stopp
greift. Die Prüfung begrenzt falsche Zugangsdaten auf diese eine Modellanfrage;
sie verhindert sie nicht. Dieselbe Prüfung läuft umgekehrt in einem Chat auf
deinem Abo; siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#environment).

**Keine Hooks.** Claude Code startet in einem Claude-API-Chat mit allen Hooks
aus: Weder deine eigenen (`~/.claude`) noch die des Chat-Ordners
(`.claude/settings.json`, `settings.local.json`) noch die eines Plugins laufen,
und auch kein Statuszeilen-Befehl. Sie würden als Benutzer des Relays mit dem
Key in ihrer Umgebung laufen. Die Einstellung steht auf der Befehlszeile von
Claude Code, daher kann keine Einstellungsdatei sie wieder einschalten. Hooks
in verwalteten Einstellungen, denen des Administrators des Rechners, laufen
weiterhin. Chats auf deinem Abo behalten ihre Hooks und ihre Statuszeile.

**Was an Anthropic geht.** Alles, was der Agent während eines Turns liest und
schreibt, wie in einem Abo-Chat.

Mehr unter [Was OAR offenlegt und was nicht](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29#secrets).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/claude-api/">oar.sh/de/docs/providers/claude-api/</a>. Änderungen hier werden überschrieben.</sub>
