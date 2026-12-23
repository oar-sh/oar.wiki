<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Check-Usage) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Check Usage** (Verbrauch prüfen) beantwortet eine Frage: Wie viel ist vom
Plan jedes Providers noch übrig, und wann füllt er sich wieder auf? Er hat
einen Tab pro Provider, mit Anzeigen für die Limits, ihren Reset-Zeiten und
eingeklappten Details darunter. Nutze ihn, bevor du eine lange Aufgabe
startest, oder um zu sehen, warum ein Turn abgelehnt wurde. Er ist nicht
dasselbe wie der Button **🧠**, der zeigt, wie voll das Kontextfenster einer
Konversation ist. Siehe [Kontextfenster](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29).

<a id="open"></a>

## Öffnen

Klick im [Header der Konversation](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons) auf **📊**; sein Tooltip lautet *Check usage* (Verbrauch prüfen).
<kbd>Neu in 0.9.21</kbd> Hat der Header keinen Platz dafür, wähl stattdessen **📊 Check Usage** im
[`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu).
Er ist da, ob eine Konversation offen ist oder nicht. In einer
[geteilten schreibgeschützten Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#viewer) gibt es ihn nicht. Der Dialog heißt **Plan usage** (Plan-Verbrauch). Sein Untertitel zählt die
Provider, die Anzeigen melden, und nennt den nächsten Reset, z. B. `3 providers
reporting · next reset in 2 h 10 min`.

Die Tabs, in dieser Reihenfolge:

| Tab | Angezeigt |
|---|---|
| **Copilot** | <kbd>Neu in 0.9.30</kbd> Solange Copilot eingeschaltet ist |
| **Claude** | Immer |
| **Claude Cloud** | Nur, solange Claude Cloud eingeschaltet ist |
| **Claude API** | <kbd>Neu in 0.9.18</kbd> Solange ein Claude-API-Key gespeichert ist, auch bei ausgeschalteter Claude API |
| **Cursor** | Immer |
| **Grok** | Nur, solange Grok eingeschaltet ist |
| **DeepSeek** | <kbd>Neu in 0.9.17</kbd> Nur, solange DeepSeek eingeschaltet ist |
| **OpenAI images** (OpenAI-Bilder) | <kbd>Neu in 0.9.25</kbd> Solange ein OpenAI-Key gespeichert ist, oder wenn Bild-Turns diesen Monat etwas gekostet haben |

Der Dialog öffnet auf dem Tab der Konversation, in der du bist. Ein Claude-
Cloud-Chat öffnet auf **Claude Cloud**, ein Claude-API-Chat auf **Claude API**,
<kbd>Neu in 0.9.25</kbd> ein Bild-Chat auf **OpenAI images**.
Er öffnet auf dem ersten Tab, **Copilot**, wenn keine Konversation offen ist
oder der Provider der Konversation keinen Tab hat: ein OpenAI-Chat mit deinem
eigenen Key oder ein Claude-Cloud-Chat, während Claude Cloud
aus ist. Siehe [OpenAI](#openai).

<a id="card"></a>

## Eine Karte lesen

Jede Karte hat einen Titel, Badges, Anzeigen und eingeklappte Abschnitte mit
Details. Eine Anzeige ist ein Balken mit einem Prozentwert, einer Zeile wie
`120 of 1500 used · 1380 left` und einem Reset-Countdown (`resets in 3 d 4 h`
oder ein Datum, wenn es mehr als 14 Tage entfernt ist). Ein Guthaben, das
endgültig endet, zeigt `expires` statt `resets`. Der Balken ist unter
50 Prozent grün, wechselt bei 50 und bei 75 Prozent die Farbe und wird bei 90
rot. Eine Anzeige, die eine Schätzung ist, trägt eine kleine Markierung
*estimated* (Geschätzt). Ein Limit, das nahe ist, trägt das eigene Warnwort des Providers.
Die Karte endet mit einer Zeile `Updated <date> <time> UTC` und Links zur
eigenen Verbrauchs- oder Abrechnungsseite des Providers.

Die Badges sagen, was die Karte ist:

| Badge | Bedeutung |
|---|---|
| Der Planname | Der Plan, den der Provider meldet. Bei Cursor ohne Live-Balken lautet er **Manual allowance** (Manuelles Kontingent). |
| **Live** | Aus dem Konto des Providers gelesen |
| **Cached** (Zwischengespeichert) | Die Messung eines früheren Turns wird erneut gezeigt |
| **From last turn** (Aus dem letzten Turn) | Die Zahlen wurden vom letzten Turn dieses Providers geschrieben |
| **Estimated** | Von OAR berechnet, gegen Zahlen, die du eingegeben hast |
| **Partial** (Teilweise), **Unavailable** (Nicht verfügbar), **Not configured** (Nicht eingerichtet), **Error** (Fehler) | Die Karte konnte nur teilweise oder gar nicht gefüllt werden; die Zeile unter dem Titel sagt, warum |

Die Zeit bei **Updated** (Aktualisiert) ist die Zeit der Messung, aus der die
Anzeigen stammen, mit zwei Ausnahmen: Bei Cursor ist es der letzte Turn, den
OAR verbucht hat, und bei Grok der letzte Turn, den es aufgezeichnet hat, auch
wenn Live-Balken angezeigt werden. Eine Karte ohne etwas zu melden hat keine
Zeit.

<a id="charts"></a>

## Diagramme auf jedem Tab <kbd>Neu in 0.9.28</kbd>

Unter den Anzeigen, vor den Tokens-Abschnitten, zeichnet jeder Tab, was die
Turns dieses Relays bei diesem Provider gekostet oder verbraucht haben: ein
**Tagesdiagramm**, eine Säule pro Tag, nach Modell gestapelt, und eine
**Aufteilung nach Modell** über dieselben Tage. Die Aufteilung ist eine
einzige Leiste, unterteilt in alle Modelle, jeder Teil so lang wie sein
Anteil; darunter stehen Wert und Anteil jedes Modells, das größte zuerst.
Beide Diagramme stammen aus denselben Aufzeichnungen wie die
[Tokens-Abschnitte](#tokens), nach den Tagen des Relays.

<a href="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-charts.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46" alt="OAR Check Usage auf dem Tab Claude: die Auswahl 7, 30 und 90 Tage über einem Tagesdiagramm der Nutzung zu API-Preisen, nach Modell gestapelt, mit dem Spitzentag, der Summe und der Summe jedes Modells, und darunter die Aufteilung nach Modell als eine Leiste, in der jedes Modell mit Betrag und Anteil aufgeführt ist"></picture></a>

**Window** (Zeitraum) über den Diagrammen zeigt die letzten **7 days** (7 Tage),
**30 days** (30 Tage) oder **90 days** (90 Tage); anfangs 30. Die Wahl gilt für
jeden Tab und wird in diesem Browser gespeichert, über ein Aktualisieren, ein
erneutes Öffnen und ein Neuladen hinweg.

Was ein Tab zeichnet, hängt davon ab, was der Provider meldet:

| Tab | Diagramme | Was sie zeigen |
|---|---|---|
| Claude API, Grok, OpenAI-Bilder | **Daily spend** (Tägliche Ausgaben), **Where the money goes** (Wohin das Geld geht) | Das Geld: die Schätzung von Claude Code für den Key, die Kosten, die der Agent von Grok pro Turn meldet, die Schätzung von OAR pro Bildaufruf |
| Claude, Claude Cloud | **Daily use at API prices** (Tägliche Nutzung zu API-Preisen), **Where it would go at API prices** (Wohin es zu API-Preisen ginge) | Die Zahl von Claude Code zu API-Preisen, die das Abo nicht berechnet |
| Copilot, Cursor | **Daily tokens** (Tägliche Tokens), **Where the tokens go** (Wohin die Tokens gehen) | Tokens, weil diese Provider keine Kosten pro Turn melden: frische Eingabe, Ausgabe, Cache-Schreibvorgänge und Cache-Lesevorgänge |
| DeepSeek | eigene Diagramme | Siehe [die Verbrauchskarte von DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#usage-card) |

- Der Titel jedes Diagramms nennt seinen Zeitraum, zum Beispiel *Daily spend,
  last 30 days* (Tägliche Ausgaben, letzte 30 Tage). Jedes Diagramm hat
  dieselben Zahlen **As a table** (Als Tabelle) darunter.
- Beide Diagramme zeigen jedes Modell, und ein Modell hat in beiden und in
  jedem Zeitraum dieselbe Farbe, bestimmt durch seinen Rang über die 90 Tage:
  acht Farben, danach Grau. Nichts wird unter **Other models** (Andere
  Modelle) zusammengefasst.
- Über dem Tagesdiagramm nennt eine Zeile den Spitzentag und die Summe des
  Zeitraums, und seine Legende nennt die Summe jedes Modells, sodass die Zahlen
  auch ohne Tooltip dastehen. Auf einem schmalen Bildschirm sind die Säulen
  höher.
- Ein Tag ohne Turns ist eine leere Säule. Tokens ohne Preis werden im Hinweis
  genannt, nie als 0 $ gezeichnet. Ein Kosten-Tab, dessen Turns gar keine
  Kosten trugen, zeichnet Tokens und sagt, warum.
- Ein Zeitraum ohne Daten für die Diagramme meldet zum Beispiel *Nothing
  to chart in the last 7 days.* (In den letzten 7 Tagen nichts darzustellen),
  damit du einen längeren wählen kannst. Ein Tab, der in 90 Tagen nichts hat,
  zeigt keine Diagramme.
- Der Tab Copilot hat ein zweites Paar für deinen eigenen OpenAI-Key, betitelt
  *… — own OpenAI key* (…, eigener OpenAI-Key).
- Die Zählung begann mit 0.9.20, daher sind die 90 Tage bis Ende Januar 2027
  teilweise leer, und der Hinweis sagt, seit wann der Tab zählt.

<a id="tokens"></a>

## Tokens auf jedem Tab <kbd>Neu in 0.9.20</kbd>

Jeder Tab zeigt außerdem die Tokens, die die Turns dieses Relays bei diesem
Provider verbraucht haben, in zwei Abschnitten, die beim Öffnen des Dialogs
aufgeklappt sind:

- **Tokens**: **Today** (Heute), **This month** (Diesen Monat) und **All time**
  (Gesamt), jeweils mit dem Anteil der Eingabe, den der Cache geliefert hat,
  z. B. `45% of input from the cache`.
- **Tokens by model, this month** (Tokens nach Modell, diesen Monat): eine Zeile
  pro Modell, daneben die Summe dieses Modells von heute und seit Beginn.

Jede Zahl ist gleich aufgeteilt:

```text
in 1.2M · out 340k · cache w 1.1M · cache r 45.3M
```

| Teil | Was er zählt |
|---|---|
| `in` | frische Eingabe: Eingabe, die nicht aus dem Cache kam |
| `out` | Ausgabe |
| `cache w` | Cache-Schreibzugriffe: Eingabe, die in den Cache des Providers geschrieben wurde |
| `cache r` | Cache-Lesezugriffe: Eingabe, die der Cache geliefert hat |

Eine Zahl, die der Provider nicht meldet, steht als `—` da, und der Hinweis
unter dem Abschnitt sagt, warum, z. B. „OpenAI does not report cache writes.“,
oder dass einige Turns sie ausgelassen haben. `0` heißt immer, dass der
Provider null gemeldet hat. Der Hinweis sagt auch, seit wann der Tab zählt.
Tage und Monate folgen der Uhr und Zeitzone des Relays. Ein Tab, dessen
Provider seitdem keinen Turn ausgeführt hat, hat keine Tokens-Abschnitte.

Ein Modell erscheint unter dem Namen, den der Tab ihm auch sonst gibt. Zwei
Modell-IDs mit einem Namen, etwa eine Claude-ID mit und eine ohne Datum, sind
eine Zeile mit zusammengezählten Tokens; zeigst du auf die Zeile, siehst du
die IDs.

Auf dem Copilot-Tab bilden die Turns auf deinem eigenen OpenAI-Key eine eigene
Gruppe, **Tokens — own OpenAI key** (Tokens, eigener OpenAI-Key) und **Tokens
by model, this month — own OpenAI key** (Tokens nach Modell, diesen Monat,
eigener OpenAI-Key), nie mit den Zahlen des Plans vermischt. Auf den Tabs
Claude API und DeepSeek werden die Tage vor dem Upgrade auf 0.9.20 einmal
übernommen, mit den Cache-Schreibzugriffen in `in`, und der Hinweis sagt, bis
wann.

Das Zählen beginnt, sobald die Session-Worker des Relays 0.9.20 ausführen. Ein
Chat, den du löschst, nimmt seine eigenen Token-Einträge mit; die
Tagessummen bleiben. Nicht gezählt werden eine Copilot-Kompaktierung, die
zwischen zwei Turns endet, und im ersten Turn eines Claude-Chats, der in einem
neuen Prozess fortgesetzt wird, was seine Subagents verbraucht haben.
**ℹ️ About OAR** (Über OAR) zeigt die Tokens jedes Providers seit Beginn, siehe
[Das Konversationsmenü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#about).

<a id="refresh"></a>

## Aktualisieren und wie frisch die Zahlen sind

Der Dialog wartet nicht auf jeden Provider. Er zeigt sofort die Messung, die er
beim letzten Mal gezeigt hat (dein Browser behält sie, bis du den Browser-Tab
schließt), und liest nur den Provider des offenen Tabs live. Die Karte zeigt
`updating…` neben ihrem Titel, bis die Antwort da ist. Ein Provider, für den
das Relay noch keine frühere Antwort hat, wird ebenfalls einmal gelesen.

- **Refresh** (Aktualisieren) oben liest den offenen Tab live. Er aktualisiert
  sonst nichts.
- Der Wechsel auf einen anderen Tab liest dessen Provider live, wenn seine
  Messung älter als eine Minute ist.
- Die Tabs, die du nicht geöffnet hast, zeigen die letzte Live-Antwort des
  Relays für diesen Provider, damit eine Karte nicht nur deshalb leer ist, weil
  du sie noch nicht angesehen hast.

Schlägt ein Live-Lesen fehl, greift die Karte auf das zurück, was sie hat, wo
es etwas gibt:

- **Claude**: die Messung des letzten Claude-Turns, mit `Live account usage
  could not be read, so this is the reading of the last Claude turn.` und dem
  Grund. Das Lesen gibt nach 3 Sekunden auf.
- **Copilot** ohne Abrechnungsdetails: `Detailed billing data unavailable` und
  der Grund, wobei die Anzeigen bleiben. Lässt sich das Kontingent selbst nicht
  lesen, zeigt die Karte einen **Error** mit dem Grund und kein früheres
  Kontingent.
- **Claude Cloud**, **Cursor**, **Grok**: die Ausgaben, die OAR selbst gezählt
  hat.
- **DeepSeek**: das zuletzt gelesene Guthaben mit seiner Zeit und die
  Ausgaben, die OAR selbst gezählt hat.

Eine Karte, die nichts zu zeigen hat, sagt in der Zeile unter ihrem Titel,
warum, und bekommt ein Badge **Error**, **Unavailable** oder **Not configured**.

<a id="by-provider"></a>

## Nach Provider

<a id="copilot"></a>

### GitHub Copilot

<kbd>Neu in 0.9.30</kbd> Der Tab ist da, solange Copilot
[eingeschaltet](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) ist; solange es aus
ist, liest das Relay nichts von deinem Copilot-Konto.

Die Karte liest das Kontingent deines Copilot-Kontos. Sie
nutzt `GH_TOKEN` oder `GITHUB_TOKEN` aus der Umgebung des Relays, wenn eines
gesetzt ist, und sonst die Anmeldung von `gh` auf dem Rechner des Relays. Ihre
Badges sind der Planname, wie GitHub ihn meldet, und **Live**. Sie wird bei
jedem Aktualisieren des Tabs live gelesen und trägt deshalb nie **Cached**.

| Anzeige | Was sie ist |
|---|---|
| **AI credits** (KI-Guthaben) oder **Premium requests** (Premium-Anfragen) | Das gemessene Kontingent deines Plans. Die Beschriftung folgt dem, was GitHub für den Plan misst. |
| **Plan quota** (Plan-Kontingent) | Das eigene Kontingent des Plans, in derselben Einheit |
| **Chat & completions** (Chat & Vervollständigungen) | Eine kleinere Anzeige. `Included with your plan`, wenn sie unbegrenzt ist. |

Jede Anzeige zeigt Verbrauchtes, Kontingent, Verbleibendes und das
Reset-Datum. GitHub meldet einen Kalendertag, und OAR zählt ihn ab Mitternacht
UTC.

Eingeklappte Abschnitte ergänzen:

- **Billed usage this period** (Abgerechneter Verbrauch in diesem Zeitraum),
  **By model** (Nach Modell) und **By product** (Nach Produkt): was der
  Zeitraum gekostet hat, in Dollar. Sie erscheinen nur, wenn dein GitHub-Token
  die persönliche Abrechnung lesen darf; ein einfaches `gh`-Token darf das oft
  nicht, und die Anzeigen sind auch ohne sie vollständig.
- **Last SDK worker turn** (Letzter Turn des SDK-Workers): die KI-Guthaben, die dieser eine Turn verbraucht hat, seine Eingabe-,
  Ausgabe- und Kontext-Tokens, Modellaufrufe und Überschreitung, mit dem Modell
  und wie lange die Erfassung her ist. Es sind die Zahlen eines Turns, keine
  laufende Summe, und sie verschwinden nach sieben Tagen.

Die Zeile unter jeder Copilot-Antwort (`+N` Credits, `month N% left`) gehört zu
diesem einen Turn; die Karte ist der aktuelle Stand des Kontos. Siehe
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#usage).

<a id="claude"></a>

### Claude

Die Claude-Karte zeigt die Limits deines Claude-Abos als Anzeigen:

| Anzeige | Was sie ist |
|---|---|
| **Current session (5 h)** (Aktuelle Session, 5 h) | Ein 5-Stunden-Fenster, nur wenn Claude eines für dein Konto meldet |
| **Weekly limit** (Wochenlimit) | Das Wochenfenster des ganzen Plans |
| **Weekly** (Wöchentlich) plus ein Modell- oder Produktname, etwa **Weekly Fable** (Wöchentlich Fable), **Weekly Sonnet** (Wöchentlich Sonnet), **Weekly Opus** (Wöchentlich Opus) oder **Weekly (OAuth apps)** (Wöchentlich, OAuth-Apps) | Die Wochenfenster pro Modell und pro Produkt, wenn dein Plan sie hat |
| **Extra usage credits** (Guthaben für zusätzliche Nutzung) | Ausgaben für zusätzliche Nutzung gegen ihr Monatslimit, oder `Extra usage is disabled for this account` |

Jede Anzeige zeigt, wie viel ihres Fensters verbraucht ist und wann es
zurückgesetzt wird, zum Beispiel *57% used · resets in 2 d 6 h* (57 %
verbraucht · Reset in 2 Tagen und 6 Stunden), mit dem Prozentwert neben ihrem Namen.
Unter ihrem Titel nennt die Karte das angemeldete Claude-Konto (siehe [was der Dialog
über dich zeigt](#privacy)). Eingeklappte Abschnitte zeigen **Latest session
totals** (Summen der letzten Session) (Kosten, API- und Echtzeit, geänderte
Zeilen), **By model (session)** (Nach Modell, Session) mit Tokens und **What
is driving usage** (Was den Verbrauch treibt) für die letzten 24 Stunden und
7 Tage. Der letzte ist ungefähr: Er wird nur aus Verläufen auf dem Rechner des
Relays gezählt. <kbd>Neu in 0.9.32</kbd> Diese Zählung ist langsam, deshalb läuft sie
nicht mehr am Ende jedes Turns: Höchstens alle 30 Minuten lässt das Relay
einen Claude-Worker sie in einem eigenen Claude-Code-Prozess ausführen, und die
Karte behält ihr Ergebnis bis zu einer Stunde.

Es gibt zwei Quellen, und das Badge sagt, welche du siehst:

- **Letzter Turn.** Ohne Claude Cloud werden die Zahlen am Ende eines
  Claude-Turns aus der laufenden Session gelesen. Das Relay startet nie einen
  versteckten Turn, um sie aufzufrischen, die Messung ist also so alt wie dein
  letzter Claude-Turn, und das Badge zeigt **Cached**. Vor dem ersten Turn sagt
  die Karte, dass noch kein Verbrauch erfasst wurde. Eine Session, die sich mit
  einem API-Key oder über einen Drittanbieter anmeldet, hat keine Plan-Limits
  und zeigt nur ihre Session-Kosten.
  <kbd>Neu in 0.9.32</kbd> Ein Turn, der nicht jedes Limit lesen konnte, weil das Lesen
  in ein Timeout lief oder die Antwort ein Zeitfenster ausließ, behält die
  Balken des Turns davor: Ein solcher Balken bleibt, mit einem Hinweis, wie alt
  er ist, bis sein Zeitfenster zurückgesetzt wird. Ein Balken nach seinem Reset
  wird nicht gezeichnet. Eine Messung, die sagt, dass die Anmeldung keine
  Plan-Limits hat oder ein anderer Plan ist, ersetzt die Balken sofort. Eine
  Karte ohne Balken sagt, warum.
- **Live** <kbd>Neu in 0.9.7</kbd>. Mit eingeschaltetem [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29)
  werden die Limits aus dem Konto gelesen, wenn der Dialog den Tab Claude oder
  Claude Cloud liest (eine Minute lang behalten), ohne dass ein Turn beteiligt
  ist. Die Karte bekommt ein Badge **Live**, das Warnwort des Providers bei
  einem Limit, das nahe rückt, **This week by product** (Diese Woche nach
  Produkt) (Claude Code, Chats und die anderen Produkte als Anteile der Woche)
  und die **Prepaid credits** (Prepaid-Guthaben) der Organisation, wenn es
  welche gibt. Limit-Resets werden nur auf claude.ai
  angezeigt; die Karte verlinkt dorthin.

Ein Turn, der an ein Limit stößt, wird pausiert und läuft nach dem Reset
weiter. Siehe
[Wenn ein Nutzungslimit erreicht ist](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29).

<a id="claude-cloud"></a>

### Claude Cloud

Der Tab **Claude Cloud** erscheint nur, solange der Schalter **Enable Claude
Cloud for New Chat** (Claude Cloud für neue Chats aktivieren) unter
[**Settings → Providers → Claude Cloud**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#providers) (Einstellungen → Provider → Claude Cloud) an ist. Der Schalter
erlaubt dem Relay außerdem, die Zahlen des Kontos mit der Anmeldung der
Claude-CLI zu lesen. Siehe [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#usage).

Die Karte hat:

- eine Anzeige pro Dollar-Guthaben, das das Konto hält: verbraucht, übrig und
  wann es abläuft;
- **Cloud spend (OAR sessions)** (Cloud-Ausgaben, OAR-Sessions): die Kosten,
  die Anthropic pro Cloud-Session meldet, aufsummiert über die
  Cloud-Konversationen, die dieses Relay noch hat. Öffnest du den Dialog aus
  einem Cloud-Chat, zeigt der eingeklappte Abschnitt auch die eigenen Kosten
  dieses Chats;
- **Latest cloud session report** (Letzter Cloud-Session-Bericht): seine
  gemeldeten Kosten und Zeiten und **By model (latest cloud session report)**
  (Nach Modell, letzter Cloud-Session-Bericht) mit Tokens.

Das sind die von Anthropic gemeldeten Kosten, keine Abrechnung, und Sessions,
die anderswo gestartet wurden, werden nicht gezählt. Ein Guthaben, das
angeboten, aber noch nicht eingelöst ist, wird mit einem Link zu claude.ai
erwähnt. Cloud-Turns verbrauchen zuerst das Cloud-Guthaben; ohne eines zählen
sie gegen die Claude-Limits im Claude-Tab. Lässt sich das Konto nicht lesen,
sagt die Karte `The account usage could not be read, so a cloud credit is not
shown.` und behält die Ausgaben, die sie kennt.

<a id="claude-api"></a>

### Claude API <kbd>Neu in 0.9.18</kbd>

Der Tab **Claude API** ist da, solange ein Key in [**Settings → Providers
→ Claude API**](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#api-key) (Einstellungen → Provider → Claude API) gespeichert ist, auch bei
ausgeschalteter Claude API, damit die Ausgaben des Monats sichtbar bleiben.
Seine Karte dreht sich um Geld: was die Turns dieses Relays auf dem Key heute
und in diesem Monat geschätzt gekostet haben, pro Modell, und ein Balken
**Monthly cap** (Monatslimit), wenn ein Limit gesetzt ist. <kbd>Neu in 0.9.20</kbd> Seine
Tokens stehen in den [Tokens-Abschnitten](#tokens), mit den
Cache-Schreibzugriffen getrennt. Die Zahlen
sind die eigene Schätzung von Claude Code aus seiner Preistabelle; die
Abrechnungsseite der Console, von der Karte aus mit **Console billing**
(Console-Abrechnung) verlinkt, hat die echten und das Guthaben. Ein Modell, für
das Claude Code keinen Preis hat, zeigt `no price known`, nie 0 $. Das Badge
zeigt **From last turn**.

Alles auf der Karte wird unter
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#usage-card) erklärt, mit dem
[Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap).

<a id="cursor"></a>

### Cursor

Cursor teilt OAR nicht mit, was dein Plan enthält, deshalb hat die Karte zwei
Quellen und sagt, welche sie genutzt hat. Einstellungen, Pools und das Token
sind unter [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28DE%29#usage) beschrieben. Solange Cursor
aus ist, zeigt die Karte `Cursor is not enabled in provider settings.`

- **Ausgaben aus OAR, eine Schätzung.** Nach jedem Turn verbucht OAR die
  abgerechneten Ausgaben des Agents im aktuellen Abrechnungszeitraum, im Pool
  **Cursor Models** (Cursor-Modelle) oder **Other Models** (Andere Modelle), je nach dem Modell,
  das ihn ausgeführt hat. Ein dritter, **Unclassified** (Nicht zugeordnet),
  erscheint nur, wenn es Ausgaben gibt, die OAR nicht zuordnen kann. Gegen das
  monatliche Kontingent, das du für einen Pool eingegeben hast, zeigt die
  Anzeige Verbrauchtes und Übriges; ohne eines zeigt sie nur Ausgaben. Die
  Anzeigen messen die reinen Modellkosten; die eingeklappten Abschnitte
  listen, was Cursor tatsächlich berechnet hat, was bei im Plan enthaltener
  Nutzung oft 0,00 $ ist. Die Badges zeigen **Manual allowance** und
  **Estimated**, und die Karte verlinkt auf das Spending-Dashboard von Cursor,
  das maßgeblich ist.
- **Live-Planbalken, aus dem Dashboard.** Mit einem Dashboard-Session-Token
  fügt die Karte die Balken **Plan usage (total)** (Plan-Verbrauch, gesamt),
  **Auto + Composer** und **API** hinzu, live von Cursor gelesen, ein
  Plan-Badge mit dem Plannamen, einen Abschnitt **Plan (live)** mit enthaltenen
  und On-Demand-Ausgaben und die echten Daten des Zeitraums. Das Badge wird zu
  **Live**, und die Pool-Anzeigen treten in die zweite Reihe zurück. Lehnt
  Cursor das Token ab oder wird keines gefunden, sagt die Karte das und greift
  auf die Schätzungen zurück.

<a id="grok"></a>

### Grok

Der Tab **Grok** erscheint nur, solange Grok eingeschaltet ist. Die
Einstellungen stehen unter [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29#usage).

- **Weekly plan usage** (Wöchentlicher Plan-Verbrauch) ist ein Live-Prozentwert
  mit der Reset-Zeit, gelesen mit der Anmeldung der Grok CLI auf dem Rechner des
  Relays, mit dem Anteil jedes Produkts, wenn das Konto ihn meldet. Ein Plan mit
  einem anderen Zeitraum zeigt **Plan usage** und den Zeitraum. Ohne
  CLI-Anmeldung oder wenn das Konto keine solche Zahl meldet, fehlt der Balken.
  <kbd>Neu in 0.9.32</kbd> Die Karte sagt dann, warum: Grok ist auf dem Relay nicht
  angemeldet, xAI hat die Anfrage für diese Anmeldung abgelehnt (am
  wahrscheinlichsten kein Abo oder eine abgelaufene Anmeldung), die Anfrage ist
  fehlgeschlagen oder in ein Timeout gelaufen, oder xAI hat in einem Format
  geantwortet, das OAR nicht kennt, jeweils mit dem Zeitpunkt des letzten
  Versuchs.
- **Estimated monthly spend** (Geschätzte monatliche Ausgaben) erscheint, wenn
  du unter **Settings → Providers → Grok** (Einstellungen → Provider → Grok)
  ein **Monthly allowance (USD)** (Monatliches Kontingent in USD) eingibst. Es
  vergleicht OAR's eigene Zählung der Grok-Turns mit deinem Budget und ist als
  Schätzung markiert. Grok meldet kein Dollar-Guthaben. Das Badge zeigt
  **Estimated**, wenn keine Live-Zahl angezeigt wird.
- **Latest turn** (Letzter Turn) und **By model (last turn)** (Nach Modell,
  letzter Turn) stammen aus dem Bericht des Agents über seinen letzten Turn:
  Kosten (eine Schätzung), Modell, Tokens und API-Zeit. **Current cycle
  (local)** (Aktueller Zyklus, lokal) summiert die Grok-Turns dieses Relays
  seit dem Reset der Abrechnung.

Gibt es weder eine Live-Zahl noch schon einen Turn, sagt die Karte, dass kein
Grok-Verbrauch erfasst wurde.

<a id="deepseek"></a>

### DeepSeek

<kbd>Neu in 0.9.17</kbd> Der Tab **DeepSeek** erscheint nur, solange DeepSeek
eingeschaltet ist. Seine Karte dreht sich um Geld, nicht um Limits. Sie zeigt
das Guthaben des Kontos, gelesen mit dem gespeicherten Key, und was die
DeepSeek-Turns auf diesem Relay gekostet haben, was OAR aus den
veröffentlichten Preisen von DeepSeek schätzt. Turns, die anderswo mit
demselben Key gemacht wurden, werden nicht gezählt. Die Karte zeichnet einen
Guthabenbalken, die täglichen Ausgaben der letzten 7, 30 oder 90 Tage, je
nachdem, was die Auswahl [Window](#charts) einstellt <kbd>Neu in 0.9.28</kbd>, wohin das Geld pro
Modell geht, und einen Balken für das Monatsbudget, wenn du ein Budget setzt.
Sie verlinkt auf die Verbrauchsseite und die Aufladeseite von DeepSeek. An den
Tagen eines Verbrauchsexports, den du im DeepSeek-Tab der Einstellungen
importierst, zeigt sie die eigenen Zahlen von DeepSeek statt der Schätzung;
siehe [Verbrauchsexport importieren](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#import-usage-export).

Alles auf der Karte wird unter
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#usage-card) erklärt, mit dem
[Monatsbudget](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#monthly-budget), dem
[Startguthaben](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#starting-balance) und wie [die
Schätzung](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#estimate) entsteht und was sie auslässt.

<a id="openai"></a>

### OpenAI mit eigenem Key

OpenAI mit eigenem Key hat keinen eigenen Tab: OAR misst seine Ausgaben nicht,
und das eigene Dashboard des Providers zeigt sie. <kbd>Neu in 0.9.20</kbd> Seine Tokens
stehen auf dem Tab **Copilot** unter **Tokens — own OpenAI key**, siehe
[Tokens](#tokens). Aus einem OpenAI-Chat öffnet **Check Usage** auf dem ersten
Tab, **Copilot**, und du kannst zu jedem anderen wechseln. OpenAI-Turns haben auch keine Verbrauchszeile unter der Antwort.
Siehe [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29).

<a id="openai-images"></a>

### OpenAI images <kbd>Neu in 0.9.25</kbd>

Was [Bild-Turns](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-costs) dieses Relay kosten, wie
OAR sie bepreist, und sein [Tageslimit](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#daily-cap). Der
Tag ist der lokale Tag des Relays.

- **Today** (Heute), ein Balken der heutigen Ausgaben gegen das Limit, die noch
  laufenden Bild-Turns eingeschlossen, mit einer Marke bei 80 %. Ohne Limit sagt
  die Karte `No daily cap is set for OpenAI images on this relay.`
- **This month** (Diesen Monat) und **Daily cap** (Tageslimit; *No cap* für 0).
- **In progress** (Läuft), **Estimated** (Geschätzt) und **Unknown price**
  (Unbekannter Preis), wenn es welche gibt: die gerade laufenden Versuche, die
  Versuche, die zu einer Schätzung gebucht wurden, weil OpenAI keinen Verbrauch
  meldete, und die Versuche eines Modells, für das OAR keinen Preis hat.
- **Past the cap today** (Heute über dem Limit): *Not allowed*, oder *Allowed
  since 14:05*, nachdem du Bild-Turns für heute über das Limit hinaus erlaubt
  hast.
- **This chat** (Dieser Chat), geöffnet aus einem Bild-Chat: was seine Bilder
  gekostet haben.
- Ab 80 % eine Meldung wie `Today's OpenAI image spend: USD 4.10 of 5.00.`, und
  sobald das Limit erreicht ist, was das bedeutet.

Ein Badge **Cap reached** (Limit erreicht) oder **Allowed today** (Heute
erlaubt) steht neben dem Titel der Karte. Die Karte folgt jedem Bild-Turn, wenn
er endet, ohne Aktualisieren. Ihr Link **OpenAI usage** (OpenAI-Verbrauch)
öffnet die eigene Verbrauchsseite von OpenAI, die jede Anfrage auf dem Key hat.

<a id="summary"></a>

### Zusammenfassung

| Provider | Zahlen kommen aus | Braucht zusätzliche Einrichtung |
|---|---|---|
| GitHub Copilot | Live-Kontingent des Kontos; der letzte SDK-Turn als Detail | Eine GitHub-Anmeldung (`gh`) oder `GH_TOKEN` / `GITHUB_TOKEN`; ein Token, das die Abrechnung lesen darf, für die Abschnitte zum abgerechneten Verbrauch |
| Claude | Der letzte Claude-Turn; live aus dem Konto bei eingeschaltetem Claude Cloud | Den Schalter für Claude Cloud, für Live-Limits |
| Claude Cloud | Live-Guthaben des Kontos; die von Anthropic gemeldeten Kosten für Cloud-Chats | Den Schalter für Claude Cloud |
| Claude API | Die Schätzung von Claude Code für die Turns dieses Relays auf dem Key | Den API-Key; ein Monatslimit im Tab Claude API, wenn du diesen Balken willst |
| Cursor | Schätzung aus OAR's eigener Zählung, gegen deine Kontingente; Live-Balken mit einem Dashboard-Token | Die Pool-Kontingente und ein Token auf Hosts ohne die Cursor-App |
| Grok | Live-Wochenverbrauch des Plans, wenn das Konto ihn meldet; letzter Turn; eine Schätzung gegen dein Budget | Die Anmeldung der Grok CLI und ein Monatskontingent für die Schätzung |
| DeepSeek | Das Live-Guthaben des Kontos; eine Schätzung der DeepSeek-Ausgaben dieses Relays aus den Preisen von DeepSeek oder die eigenen Zahlen von DeepSeek an den Tagen eines importierten Verbrauchsexports | Den API-Key; ein Monatsbudget und ein Startguthaben im DeepSeek-Tab, wenn du diese Balken willst |
| OpenAI (eigener Key) | Nur Tokens, auf dem Copilot-Tab | Keine |

<a id="privacy"></a>

## Was der Dialog über dich zeigt

Der Dialog kann auf dem Bildschirm sein, während du deinen Bildschirm teilst,
deshalb steht hier die vollständige Liste dessen, was er über dich zeigt.

> [!WARNING]
> **Die Claude-Karte zeigt deine E-Mail-Adresse**
>
> Unter ihrem Titel zeigt die Claude-Karte die E-Mail-Adresse und den Plan der
> Claude-Anmeldung auf dem Rechner des Relays, z. B. `you@example.com · max`,
> oder `Not logged in`. Sie erscheint, wenn die Claude-Karte gelesen wird, steht
> also immer auf dem Bildschirm, wenn dieser Tab offen ist. Schließ den Dialog
> oder wechsle zu einem anderen Tab, bevor du deinen Bildschirm teilst.

- **Plannamen.** Das Badge jeder Karte zeigt den Plan, den der Provider meldet,
  etwa den Plan von GitHub Copilot, Claude oder Cursor.
- **Ausgaben und Verbrauch.** Dollarbeträge, Guthaben, Prozentwerte,
  Modellnamen, Token-Zahlen, bei Claude Cloud die Kosten dieses Chats und bei
  DeepSeek das Guthaben des Kontos. Die Karte Claude API zeigt kein Guthaben.
  Die Prepaid-Guthaben von Claude gehören der Organisation.
- **Sonst nichts.** Keine Karte zeigt einen API-Key, ein Anmelde-Token oder ein
  Session-Token, und keine Karte zeigt einen GitHub- oder xAI-Kontonamen. Das
  Cursor-Dashboard-Token und die Anmeldung der Claude-CLI bleiben auf dem
  Relay.

Jede Zahl gilt für das Konto, das das Relay nutzt. Die Schätzungen zählen nur
Turns, die auf diesem Relay liefen; die Live-Balken sind die des Kontos.

<a id="agents"></a>

## Was Agents sehen

Ein Agent kann dieselben Zahlen mit der Aktion `usage` von
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#usage) lesen, auf
seinem eigenen Relay oder einem [gekoppelten](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29): pro Provider seinen Status, den Plannamen, die Anzeigen (verbraucht,
Kontingent, verbleibend, Auslastung, Reset-Zeit), die Meldung und Hinweise der
Karte, die Zeilen der eingeklappten Abschnitte und ob ein Claude-Nutzungslimit
dort Turns pausiert hat. Er fragt jeden Provider live ab, das kann also ein
paar Sekunden dauern.

Der Agent bekommt weniger als du. Er sieht keinen Kontonamen, keine
E-Mail-Adresse und keine Links, die Zeile mit dem Claude-Konto erreicht ihn
also nie, und in einem Text, der eine Adresse oder eine lange tokenartige
Zeichenkette enthält, wird diese durch `[address]` oder `[hidden]` ersetzt.
Provider, die nicht eingerichtet sind, kommen mit diesem Status zurück. Jeder
Text wird bei 300 Zeichen abgeschnitten, und die Antwort enthält höchstens
12 Provider, 12 Anzeigen pro Provider und 8 Detailabschnitte.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/usage/check-usage/">oar.sh/de/docs/usage/check-usage/</a>. Änderungen hier werden überschrieben.</sub>
