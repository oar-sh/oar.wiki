<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agent-sessions) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Sind Agent-Sessions eingeschaltet, kann ein Agent Teile seiner Aufgabe an
andere Sessions auf demselben Relay abgeben. Er startet sie, gibt jeder einen
Prompt, wartet auf sie und liest, was sie antworten. Jede Session, die er
startet, ist eine gewöhnliche Konversation in deiner Liste: Du kannst sie
öffnen, mitlesen, ihre Rückfragen beantworten und sie stoppen.

Typische Anwendungen:

- **Eine Arbeit aufteilen.** „Starte pro Paket eine Session, die seine
  Abhängigkeiten aktualisiert und die Tests ausführt, und sag mir dann, welche
  fehlgeschlagen sind.“
- **Eine zweite Meinung einholen.** „Lass eine Session mit einem anderen Modell
  diesen Plan prüfen, bevor du anfängst.“
- **Einen anderen Provider nutzen.** „Lass eine Cursor-Session die Migration
  schreiben und prüf ihr Ergebnis selbst.“
- **In einem anderen Ordner arbeiten.** „Starte eine Session im
  Doku-Repository und lass sie die Installationsseite passend aktualisieren.“

Ein zweites Relay ist dafür nicht nötig. Für Sessions auf einem *anderen*
Relay müssen die Relays [gekoppelt](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#pairing) sein; siehe
[Ein Relay benennen](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#relay).

<a id="setup"></a>

## Einschalten

Standardmäßig ist es aus.

1. Öffne [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) (Einstellungen → Relays).
2. Schalte unter **Agent sessions** (Agent-Sessions) **Agents may start and use sessions on
   this relay** (Agents dürfen auf diesem Relay Sessions starten und nutzen) ein.

Das Relay braucht dafür mindestens einen aktivierten Provider. Ab dann können
Agents auf diesem Relay jede Session hier auflisten und lesen, einer einen
Prompt schicken, eine starten, auf sie warten, ihre Rückfrage beantworten, ihren
Turn stoppen und sie archivieren. Schaltest du den Schalter aus, ist das Relay
wieder für sie geschlossen.

> [!NOTE]
> **Eine Konversation, die schon offen war**
>
> <kbd>Neu in 0.9.44</kbd> `relay_tool` ist in jeder Session, bei jedem Provider außer
> Claude Cloud (dessen Sandbox hat es nicht, wie bisher), und das Relay beurteilt jeden Aufruf, wenn er kommt. Eine Konversation, die schon
> lief, bevor du den Schalter eingeschaltet hast, kann ohne Neustart Sessions
> starten. Vor 0.9.44 erfuhr eine Session beim Start ihres Agent-Prozesses, ob
> sie das Tool hatte, und eine solche Konversation brauchte einen Neustart ihres
> Agents: [**Kill session**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#kill) (Session beenden) im
> `︙`-Menü der Konversation erledigte das, ebenso ein Neustart des Relays. Eine
> Session, deren Agent startete, während das Relay neu startete oder beschäftigt
> war, konnte ebenfalls ohne das Tool sein, bis ihr Agent neu startete.

<a id="approval"></a>

## Die Freigabekarte

Wenn ein Agent in einer Konversation zum ersten Mal eine Session starten will,
muss er dich fragen. In dieser Konversation erscheint eine [Freigabekarte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals), die
den Provider, den Ordner oder das Repository und den Prompt nennt:

```text
This agent wants to start sessions on this relay (claude, the default folder).
Sessions it starts use this relay's accounts.
```

| Deine Wahl | Was passiert |
|---|---|
| **Allow** (Erlauben) | Die Session startet. Der Agent dieser Konversation darf weitere Sessions starten, ohne erneut zu fragen, auch nach einem Neustart des Relays. |
| **Deny** (Ablehnen) | Nur dieser eine Aufruf wird abgelehnt. |

<kbd>Neu in 0.9.16</kbd> Nennt der Agent eine [Session-Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#agents) für die neue Session, sagt
die Detailzeile der Karte, wohin sie kommt, zum Beispiel `Group: Release 2.4 (grp_…)`.
Die Gruppe wird nachgeschlagen, bevor die Karte erscheint; eine, die es nicht
gibt, wird ohne Karte abgelehnt. <kbd>Neu in 0.9.34</kbd> Ein Name, der noch keine Gruppe
ist, legt nur mit deiner Erlaubnis eine an; siehe
[Session-Gruppen für Agents](#groups).

Die Freigabe gehört zur Konversation, nicht zum Relay: Ein Agent in einer
anderen Konversation fragt nach seiner eigenen.

In den [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools) *ask* und *plan* wirst du öfter gefragt. Dort fragt
jede Aktion, die etwas ändert, zuerst: eine Session starten, ihr einen Prompt
schicken, ihre Rückfrage beantworten, <kbd>Neu in 0.9.16</kbd> ihre Einstellungen ändern,
sie stoppen und archivieren.

<a id="rules"></a>

## Die Regeln

| Regel | |
|---|---|
| Höchstens 4 bei der Arbeit | Von den Sessions, die der Agent einer Konversation gestartet hat, dürfen 4 gleichzeitig einen Turn in der Queue oder laufend haben. Eine fünfte wird abgelehnt, bis eine davon fertig ist. |
| Nur eine Ebene | Eine Session, die ein Agent gestartet hat, kann selbst keine Sessions starten, <kbd>Neu in 0.9.16</kbd> außer du erlaubst es für diese Session ([unten](#may-create)). |
| Nicht bei sich selbst | Ein Agent kann der Konversation, in der er läuft, keinen Prompt schicken, sie nicht stoppen, archivieren, nicht auf sie warten oder ihr antworten, <kbd>Neu in 0.9.16</kbd> und auch ihre Einstellungen nicht ändern. |
| <kbd>Neu in 0.9.16</kbd> Einstellungen ändern | Die Einstellungen der Sessions, die seine eigene Konversation gestartet hat, ändert ein Agent frei. Jede andere Session, deine oder die eines anderen Agents, braucht einmal pro Konversation dein **Allow**. Siehe [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#update-session). |
| Der Schleifenschutz | Hat ein Agent 30 Prompts an andere Agents gesendet, ohne dass dazwischen eine Nachricht von dir kam, fragt der nächste dich auf einer Karte. <kbd>Neu in 0.9.28</kbd> Die Zahl ist eine Einstellung. Siehe [Der Schleifenschutz](#loop-guard). |
| Deine Konten | Sessions, die ein Agent startet, laufen über die Provider-Konten dieses Relays und zählen gegen deren [Verbrauch](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29). |
| Nichts wird für dich aufgeräumt | Das Relay archiviert diese Sessions nie von selbst. Sie bleiben in deiner Liste, bis du sie archivierst oder löschst oder der Agent eine archiviert. |

<a id="may-create"></a>

## Eine gestartete Session Sessions starten lassen <kbd>Neu in 0.9.16</kbd>

Eine Session, die ein Agent gestartet hat, kann keine eigenen Sessions starten.
Um das für eine solche Session aufzuheben, öffne ihren [**🧠**-Dialog](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog) und schalte **Agents in this
conversation may start sessions (even though an agent started it)** (Agents in dieser Konversation dürfen Sessions starten, auch wenn ein Agent sie gestartet hat) ein. Der
Schalter erscheint nur bei Sessions, die ein Agent gestartet hat.

Die anderen Regeln gelten für sie weiter: höchstens 4 bei der Arbeit, dein
**Allow** für die erste Session und **Agents may start and use sessions on this relay**.
Nur du kannst den Schalter setzen: Ein Agent, ob von diesem Relay oder von
einem gekoppelten, wird abgelehnt. Agents sehen ihn als `"mayCreateSessions": true` in `list_sessions` und
`read_session`.

<a id="what"></a>

## Was ein Agent starten kann

Eine Session mit jedem [Provider](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29), der auf dem Relay aktiviert ist: GitHub Copilot,
OpenAI, Claude, Claude API, Cursor, Grok, DeepSeek oder Claude Cloud. <kbd>Neu in 0.9.25</kbd> Auch einen OpenAI-Image-Chat:
siehe [Bilder](#images). Vor 0.9.25 konnte ein Agent keinen starten.

- **In einem Ordner.** Der Agent kann den Arbeitsordner nennen. Nennt er
  keinen, bekommt die Session den Standardordner des Relays.
- **In einem Repository, bei Claude Cloud.** Eine Cloud-Session nimmt statt
  eines Ordners ein GitHub-Repository und optional einen Branch. Sie arbeitet
  auf einem frischen Klon in einer Sandbox bei Anthropic, daher muss der Agent
  ihr sagen, auf welchem Branch sie arbeiten soll und dass sie pushen soll.

Der Agent kann auch das Modell, den Relay-Modus und den Reasoning-Effort
wählen. Was er weglässt, richtet sich nach der Session, in der er arbeitet.

<kbd>Neu in 0.9.20</kbd> Wenn du darum bittest, kann der Agent eine Session als
[plan-only](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#plan-only) starten oder eine bestehende
sperren: Agents können sie dann nicht mehr aus *plan* herausholen, und ein
Agent, der einen anderen Modus für sie nennt, wird mit `plan_only` abgewiesen.
Der Agent einer Plan-only-Konversation gilt selbst als in *plan*, daher fragen
seine schreibenden Aktionen dich zuerst, und eine Session, die er ohne Angabe
eines Modus startet, beginnt in *plan*. Einzelheiten stehen in
[der Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#plan-only).

<kbd>Neu in 0.9.20</kbd> Ein Prompt an eine bestehende Session behält deren Relay-Modus,
sofern der Agent keinen nennt. Vor 0.9.20 lief er im eigenen Modus des Agents,
daher setzte ein *plan*-Agent die Sessions, denen er Prompts schickte, auf *plan*.

Eine neue Session weiß nichts von der Konversation, aus der sie gestartet
wurde. Sie bekommt nur den Prompt, den der Agent für sie schreibt. Scheint
einer gestarteten Session Kontext zu fehlen, dann schau dort nach: Öffne sie
und lies die erste Nachricht.

<a id="images"></a>

## Bilder <kbd>Neu in 0.9.25</kbd>

Ein Agent kann einen [OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image)
starten, auf diesem Relay oder einem gekoppelten, und ihm Prompts geben: „Lass
eine Bild-Session zwei Hero-Bilder für die Docs-Site im Querformat zeichnen und
leg das bessere nach `docs/assets/`.“ Es ist derselbe Chat, den du selbst
starten würdest, also kannst du ihn öffnen und zusehen, wie die Bilder kommen,
mit ihren Vorschauen und der Kostenzeile.

- **Der Chat.** Der Agent verlangt den Provider `openai` und gibt `images` oder
  `image` mit: Ein `image` nur mit einem Preset, oder sogar `{}`, genügt. Ohne
  Modell läuft der Chat dann auf dem Bild-Standard des Relays (siehe [Einen
  starten](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-start)). Der Provider `openai` allein
  startet stattdessen einen Text-Chat mit dem OpenAI-Agent.
- **Die Optionen.** Für jeden Prompt kann er Größe, Qualität, Anzahl (1 bis 4),
  Format und Hintergrund setzen oder ein [Preset](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-presets)
  nennen, deine eingeschlossen. Er kann auch die eigenen Standards eines Chats
  setzen, von denen jeder spätere Prompt ausgeht.
- **Bilder als Ausgangspunkt.** Er kann bis zu 4 PNG-, JPEG- oder WebP-Dateien
  von je bis zu 20 MB anhängen, als Pfade auf dem Relay, auf dem der Bild-Chat
  läuft. Eine abgelehnte Datei sendet nichts; startete der Agent gerade einen
  neuen Bild-Chat, ist der Chat ohne seinen ersten Prompt da, und der Agent kann
  erneut an ihn senden. Nur zwei Arten von Dateien werden genommen: Dateien im
  Arbeitsordner des Bild-Chats und Bilder, die eine Session auf diesem Relay
  generiert hat. Das Relay folgt Links zur echten Datei und lehnt einen ab, der
  woandershin führt. Es liest nie seinen eigenen Datenordner, Uploads, seine
  Datenbank oder Konfigurationsdatei, Netzwerkpfade oder eine Datei, deren erste
  Bytes kein PNG, JPEG oder WebP sind, was auch immer ihr Name sagt.
- **Was zurückkommt.** Die Antwort listet die Bilder mit ihren Pfaden auf diesem
  Relay, sodass der Agent eines an seinen nächsten Prompt hängen oder ins
  Projekt kopieren kann. Hat das Modell keinen Text geschrieben, lautet die
  Antwort etwa `1 image · 1536x1024 · gpt-image-2`. Vorschauen erreichen den
  Agent nie.
- **Kosten.** Die Bild-Turns des Agents zählen zum
  [Tageslimit](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap) des Relays. Ist es erreicht,
  wird der Prompt des Agents abgelehnt und nichts gesendet; der Agent soll dich
  fragen, und nur du kannst für den Tag mehr erlauben. Die heutigen
  Bildausgaben kann er mit der Aktion `usage` lesen.

Ein gekoppeltes Relay muss dafür mit 0.9.25 oder neuer laufen; ein älteres wird
abgelehnt, bevor etwas entsteht oder gesendet wird. Die Parameter stehen in
[der Referenz](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#images).

<a id="what-you-see"></a>

## Was du siehst

- **Im Header** trägt eine Session, die ein Agent gestartet hat, unter ihrem
  Titel **via agent · "title"** (über Agent · „Titel“), mit dem Titel der
  Konversation, in der der Agent läuft; ein Klick darauf öffnet jene
  Konversation. <kbd>Neu in 0.9.21</kbd> **In der
  [Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#info)** hat ihre Zeile
  ein **ⓘ**, dessen Menü *Started by an agent in “title”* (Von einem Agent in
  „Titel“ gestartet) zeigt und ebenfalls jene Konversation öffnet. Vor 0.9.21
  zeigte die Zeile **via agent**.
- <kbd>Neu in 0.9.11</kbd> **In einer Gruppe.** Die Session steht eingerückt unter der
  Konversation, die sie gestartet hat, in einer [Session-Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29), deren Kopfzeile
  zusammenfasst, was läuft und was auf dich wartet. <kbd>Neu in 0.9.16</kbd> Hat der Agent
  eine bestehende Gruppe genannt, steht die Session stattdessen in dieser Gruppe.
  <kbd>Neu in 0.9.34</kbd> Mit deiner Erlaubnis kann ein Agent dafür auch
  [eine neue Gruppe anlegen](#groups).
- **An den Nachrichten** trägt ein Prompt, den der Agent gesendet hat, eine
  Badge mit derselben Markierung und dem Modell des Agents, damit du ihn von
  einer eigenen Nachricht unterscheiden kannst.
- **In der Antwort des Agents** erscheint jeder Aufruf als Aktivitätszeile mit
  einem 🛰️: die Aktion und die Session, an die sie ging.
- **Rückfragen.** Stellt eine gestartete Session eine Rückfrage, wartet ihre
  Karte wie gewohnt in dieser Session. Der Agent, der sie gestartet hat,
  erfährt von der Rückfrage; er ist angewiesen, sie dir vorzulegen, statt sie
  selbst zu beantworten, außer du hast ihm gesagt, selbst zu entscheiden.

<a id="waiting"></a>

## Wie lange ein Agent wartet

Schickt ein Agent einer Session einen Prompt, wartet er eine Weile auf die
Antwort und bekommt, was da ist, wenn die Zeit um ist; danach kann er erneut
warten. Der Schieberegler **Longest wait per tool call** (Längste Wartezeit pro Tool-Aufruf) unter dem Schalter legt
die längste einzelne Wartezeit fest: standardmäßig 10 Minuten, von 2 bis 60 Minuten.

Das Limit gilt auch, wenn die Agents dieses Relays auf eine Session auf einem
gekoppelten Relay warten; deshalb lässt sich der Regler verschieben, ob der
Schalter an ist oder nicht.

Ein Turn, der wartet, zählt weiter gegen **Max turn duration** (Maximale Turn-Dauer) unter [**Settings →
General**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen → Allgemein). Für Arbeit, die länger dauert, als ein Turn sollte, kann ein Agent
stattdessen [die Sessions beobachten](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#watching)
und geweckt werden, wenn sie fertig sind.

<kbd>Neu in 0.9.28</kbd> Eine Antwort, auf die der Agent nicht gewartet hat, geht nicht
verloren. Hat er den Prompt ohne Warten gesendet oder ist seine Wartezeit
abgelaufen, kommt die Antwort später von selbst in seine Konversation, als
[verspätete Antwort](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#late-replies).

<a id="loop-guard"></a>

## Der Schleifenschutz

Agents, die sich gegenseitig Prompts schicken, könnten ohne Ende weitermachen.
Der Schleifenschutz verhindert das: Hat der Agent einer Konversation eine
bestimmte Zahl von Prompts an andere Agents gesendet, ohne dass dazwischen eine
Nachricht von dir kam, wartet sein nächster auf dein Okay. Er zählt Prompts an
Sessions auf diesem Relay und auf gekoppelten Relays, egal ob **Agents may start
and use sessions on this relay** an ist oder nicht. Einen Prompt senden, eine
Session starten und ein [geplanter
Prompt](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29#target) an eine andere Session
zählen jeweils. <kbd>Neu in 0.9.16</kbd> Nur eine Nachricht, die du geschrieben hast,
zählt als deine: Relay-Ereignisse, die Nachfrage nach einem Nutzungslimit und
die Notiz nach einem Neustart setzen die Zählung nicht zurück.

<a id="loop-guard-setting"></a>

### Die Einstellung <kbd>Neu in 0.9.28</kbd>

<a href="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-loop-guard.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46" alt="OAR-Einstellungen im Tab Relays, Agent-Sessions: der Schalter für Agent-Sessions, Längste Wartezeit pro Tool-Aufruf, das Feld Schleifenschutz, das nach 30 Prompts fragt, und eine Zeile Schleifenschutz aus für mit einem Button Widerrufen"></picture></a>

**Loop guard** (Schleifenschutz) unter **Agent sessions** in [**Settings →
Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) legt fest, nach wie vielen Prompts
der nächste dich fragt: standardmäßig 30, von 10 bis 500 in Zehnerschritten,
oder 0, um nie zu fragen. Daneben steht *Ask after 30 prompts* (Nach 30 Prompts
fragen), bei 0 *Never ask* (Nie fragen). Eine Änderung gilt sofort, auch für
eine schon laufende Zählung. Die Zählung selbst liegt nur im Speicher: Ein
Neustart des Relays beginnt sie für jede Konversation bei 0. Vor 0.9.28 lag das
Limit fest bei 30.

<a id="loop-guard-card"></a>

### Die Karte

Die Karte erscheint in der Konversation des Agents, der weitermachen will, in
jedem [Relay-Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#agent-tools):

```text
The agent has sent 30 prompts to other agents since your last message. Let it go on?
```

| Deine Wahl | Was passiert |
|---|---|
| **Allow** | Dieser Prompt geht durch, und die Zählung beginnt neu. |
| **Allow for this session** (Für diese Session erlauben) <kbd>Neu in 0.9.28</kbd> | Dasselbe, und der Schleifenschutz fragt in dieser Konversation nicht mehr, bis du das widerrufst. Das hält über Neustarts des Relays hinweg, geht mit der Konversation mit, wenn sie [kompaktiert](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) wird, und endet, wenn die Konversation archiviert oder gelöscht wird. |
| **Deny** | Dieser Prompt wird abgelehnt. |

<kbd>Neu in 0.9.28</kbd> Unter der Einstellung **Loop guard** listet **Loop guard off
for:** (Schleifenschutz aus für) jede Konversation, für die du **Allow for this
session** gewählt hast, jede mit **Revoke** (Widerrufen). **Revoke** lässt den
Schleifenschutz dort wieder zählen und fragen.

<kbd>Neu in 0.9.28</kbd> Eine Karte des Schleifenschutzes sendet immer eine
[Push-Benachrichtigung](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29) von dem Relay, auf dem sie
liegt, auch während ein OAR-Tab offen ist. Vor 0.9.28 galt ein Tab, der auf
irgendeiner Session offen war, als gesehen, sodass weder dieses Relay noch ein
gekoppeltes sie pushte, und der Agent konnte unbemerkt auf der Karte warten.

<a id="loop-guard-reports"></a>

### Berichte an die Session, die sie gestartet hat <kbd>Neu in 0.9.28</kbd>

Eine Session, die ein Agent gestartet hat, darf zurückberichten, ohne zu
zählen. Ihr `send` an die Session, deren Agent sie gestartet hat, wird nicht
gezählt, solange ihr Turn mindestens einen Prompt dieser Session enthält und
sonst nur solche Prompts und deine eigenen Nachrichten. Ein Turn mit einem
Relay-Ereignis, einem geplanten Prompt oder einer Fortsetzung darin zählt
weiter, ebenso die eigenen Prompts der startenden Session an sie.

<a id="loop-guard-schedule"></a>

### Ein zurückgehaltener Zeitplan <kbd>Neu in 0.9.28</kbd>

Ein [Zeitplan](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29), der in einer anderen
Session auslöst, zählt wie ein Prompt. Hält der Schleifenschutz ihn zurück,
erscheint eine Karte in der Konversation, die den Zeitplan gesetzt hat. Sie ist
ein dringender [Ask](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29), steht also auch in der
[Inbox](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#inbox) und sendet eine
Push-Benachrichtigung:

```text
Schedule '<schedule>' into '<session>' is held by the loop guard (30 prompts since your last message).
```

| Deine Wahl | Was passiert |
|---|---|
| **Allow once** (Einmal erlauben) | Die Zählung beginnt neu, sodass das zurückgehaltene Auslösen stattfinden kann. |
| **Allow for this session** | Der Schleifenschutz fragt in dieser Konversation nicht mehr, wie oben. |
| **Leave held** (Zurückgehalten lassen) | Das Auslösen bleibt zurückgehalten, bis du in der Konversation schreibst, die den Zeitplan gesetzt hat. |

Die Karte blockiert den Agent dieser Konversation nicht. Sie wird
zurückgezogen, wenn wieder ein Auslösen dieser Konversation stattfindet; nach einem
`unschedule` bleibt sie, bis du sie beantwortest oder schließt.

<a id="groups"></a>

## Session-Gruppen für Agents <kbd>Neu in 0.9.34</kbd>

Ein Agent, der mit `relay_tool` eine Session startet oder verschiebt, darf eine
[Session-Gruppe](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#agents) nennen, die es noch
nicht gibt. Einer Gruppe beizutreten, die schon da ist, braucht nichts weiter.
Eine neue Gruppe wird nur mit deiner Erlaubnis angelegt, und die gibst du auf
einem von drei Wegen:

- **Create session groups** (Session-Gruppen anlegen) auf **Always allow**
  (Immer erlauben) in
  [**Settings → Relays → Agent sessions**](#groups-setting);
- ein früheres **Allow for this session** in dieser Konversation;
- eine Karte im laufenden Turn des Agents.

Ohne deine Erlaubnis wird nichts angelegt, gestartet oder geändert, und der
Agent erfährt, warum. Du antwortest auf dem Relay, auf dem der Agent läuft, auch
für eine Gruppe auf einem gekoppelten Relay.

<a id="groups-card"></a>

### Die Karte

Solange **Create session groups** auf **Ask** (Fragen) steht, erscheint die
Karte in der Konversation des Agents, der die Gruppe anlegen will:

| Du wählst | Was passiert |
|---|---|
| **Allow once** | Genau diese eine Gruppe wird angelegt. |
| **Allow for this session** | Die Gruppe wird angelegt, und die Agents dieser Konversation dürfen ab jetzt ohne Nachfrage Gruppen anlegen. |
| **Always allow** | Die Gruppe wird angelegt, und jeder Agent auf diesem Relay darf ohne Nachfrage Gruppen anlegen: **Create session groups** wird auf **Always allow** gesetzt. |
| **No** (Nein) | Nichts wird angelegt, gestartet oder geändert. |

**Allow for this session** endet mit seiner Konversation, wenn du sie
archivierst oder löschst.

<a id="groups-setting"></a>

### Die Einstellung

Unter **Agent sessions** in [**Settings →
Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) hält **Agent rights**
(Agent-Rechte) dieses Recht:

- **Create session groups**: **Ask** (der Standard) zeigt die Karte oben;
  **Always allow** lässt jeden Agent auf diesem Relay ohne Nachfrage Gruppen
  anlegen.
- Darunter die Sessions, für die du **Allow for this session** gewählt hast,
  die neueste zuerst, jede mit **Revoke**. **Revoke** lässt die Karte in dieser
  Session wieder fragen.

<a id="groups-rules"></a>

### Was gleich bleibt

- Eine ID, die es nicht gibt, oder ein Name, den mehrere Gruppen teilen, wird
  abgelehnt, und nichts wird angelegt.
- Ein gekoppeltes Relay mit einem älteren OAR legt keine Gruppen für Agents
  an: Eine dort gestartete Session landet in keiner Gruppe, und der Agent
  erfährt das; eine Session dort in eine Gruppe zu verschieben, die dieses
  Relay nicht hat, wird abgelehnt, und nichts ändert sich.
- Eine Gruppe, die ein Agent angelegt hat, verschwindet, sobald ihre letzte
  Session sie verlässt.
- Umbenennen, Auflösen und Umordnen von Gruppen bleibt deine Sache.

<a id="by-provider"></a>

## Nach Provider

| Provider | Kann andere Sessions starten und nutzen | Kann von einem Agent gestartet werden |
|---|---|---|
| Claude | ja | ja |
| GitHub Copilot und OpenAI | ja | ja |
| Cursor | ja | ja |
| Grok | ja | ja |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | ja | ja |
| Claude Cloud | nein: Die Tools des Relays reichen nicht in die Cloud-Sandbox | ja, mit einem Repository statt eines Ordners |
| OpenAI Image | nein | <kbd>Neu in 0.9.25</kbd> ja, siehe [Bilder](#images) |

Davon abgesehen funktionieren Agent-Sessions bei jedem Provider gleich.

<a id="troubleshooting"></a>

## Wenn es nicht funktioniert

| Was passiert | Warum, und was zu tun ist |
|---|---|
| Der Agent sagt, er habe dafür kein Tool | Der Schalter ist aus, oder der Agent der Konversation ist gestartet, bevor du ihn eingeschaltet hast. Siehe [Einschalten](#setup). |
| Der Agent meldet `REMOTE_RELAY_SESSION_LIMIT` | Vier seiner Sessions sind noch bei der Arbeit. Er muss warten, bis eine fertig ist. |
| Der Agent meldet `REMOTE_RELAY_NESTED_SESSION` | Der Agent läuft selbst in einer Session, die ein Agent gestartet hat. Nur die Agents deiner eigenen Konversationen können Sessions starten. |
| Der Agent meldet `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | Der Provider, den er verlangt hat, ist auf diesem Relay nicht aktiviert. <kbd>Neu in 0.9.18</kbd> Bei einem [Wechsel der Abrechnung](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#send-billing) auch: Claude API oder Claude ist nicht eingerichtet, oder das [Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap) ist erreicht; `remoteCode` sagt, was davon. |
| <kbd>Neu in 0.9.34</kbd> Der Agent meldet `AGENT_RIGHT_REQUIRED` | Er hat eine Session-Gruppe genannt, die es nicht gibt, und du hast ihm nicht erlaubt, eine anzulegen. Nichts wurde geändert. Siehe [Session-Gruppen für Agents](#groups). |
| Der Turn des Agents endet, während er wartet | Das Warten ist an **Max turn duration** gestoßen. Bitte ihn, kürzer zu warten oder stattdessen die Sessions zu beobachten. |

Alle Codes stehen unter
[Fehler](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#errors).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/agents-together/agent-sessions/">oar.sh/de/docs/agents-together/agent-sessions/</a>. Änderungen hier werden überschrieben.</sub>
