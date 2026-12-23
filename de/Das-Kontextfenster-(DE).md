<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-context-window) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Das Kontextfenster ist die Menge an Text, die ein Modell auf einmal lesen kann.
Es enthält den System-Prompt, die Tool-Definitionen, alle Memory-Dateien und
jede Nachricht, jedes Tool-Ergebnis und jede Antwort der bisherigen
Konversation. In einer langen Konversation füllt es sich, und ein volleres
Fenster bedeutet langsamere und teurere Turns, bis der Verlauf gekürzt wird;
siehe [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29).

OAR zeigt an zwei Stellen, wie voll das Fenster ist: als dünne Linie entlang der
Oberkante des [Eingabebereichs](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29), die du immer siehst, und im Kontextdialog **🧠**,
der die Zahl aufschlüsselt.

<a id="indicator"></a>

## Die Linie über dem Eingabebereich

Die Linie verläuft entlang der Oberkante des Eingabebereichs. Sie zeigt dir auf
einen Blick, wie viel des Fensters die Konversation nutzt. Sie hat zwei
Anzeigemodi, die in `config.json` mit `contextIndicatorMode` gesetzt werden
(siehe [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29)):

| Modus | Was du siehst |
|---|---|
| `default` | Eine Linie über die volle Breite. Ihre Farbe reicht von Grün bei leerem Fenster bis Rot bei vollem. |
| `bar` | Dieselbe Linie, die von links bis zum genutzten Anteil des Fensters wächst. |

Hat OAR keine Zahl für die Konversation, ist die Linie neutral grau. Das ist vor
dem ersten Turn der Fall und bei Providern, die nichts melden (siehe
[Nach Provider](#by-provider)).

Die Linie wird aktualisiert:

- wenn du eine Konversation öffnest;
- kurz nachdem eine Nachricht in der Konversation ankommt, die du gerade
  ansiehst;
- wenn ein Turn endet.

Bei Claude, DeepSeek, Claude Cloud, Cursor und Grok wird die Zahl am Ende eines
Turns erfasst, die Linie bewegt sich also einmal pro Turn.

<a id="dialog"></a>

## Der Kontextdialog 🧠

Klick im [Header der Konversation](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons) auf **🧠**; sein Tooltip lautet *Check current
context* (Aktuellen Kontext prüfen). <kbd>Neu in 0.9.21</kbd> Hat der Header keinen
Platz dafür, ist es **🧠 Context usage** (Kontextnutzung) im **︙**-Menü, und
die [Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) des
Eingabebereichs haben denselben Eintrag. Der Dialog heißt **Context usage**.
Sein Untertitel lautet etwa `Claude session 1a2b3c4d`: der
Provider und die ersten acht Zeichen der Session-ID (OpenAI-Konversationen
zeigen *Copilot*, weil der Copilot-Agent sie ausführt). Bevor es eine Session
gibt, zeigt er `Conversation` und die ersten acht Zeichen der
Konversations-ID. Ohne offene Konversation sagt der Dialog
*Open a conversation to see its context usage.*

<kbd>Neu in 0.9.25</kbd> Mit offener Konversation sitzen oben Tabs: **🧠 Context**
(Kontext), auf dem der Dialog öffnet und den diese Seite beschreibt, und
**🖼️ Media** (Medien), mit der Zahl der Bilder und Videos der Konversation auf
dem Tab. **🖼️ Media** zeigt sie als Raster; siehe [Die
Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery). <kbd>Neu in 0.9.46</kbd> Ein dritter
Tab, **🧰 Tools**, schaltet die Tools der Session ([unten](#tools)); **🧰 N off**
(N aus) im Eingabebereich öffnet den Dialog dort.

Was der Tab **🧠 Context** zeigt, von oben:

- **Das Modell** und eine Kopfzeile mit der Summe und dem Fenster. Bei Claude
  und DeepSeek lautet die Kopfzeile etwa `60.9k used · compaction window 100.0k · model limit 1M`;
  die Modellgrenze erscheint, wenn sie bekannt ist. Bei den anderen Providern
  lautet sie etwa `221.3k / 1.0M tokens (22%)`.
- **Ein Balken** mit einem farbigen Teil pro Kategorie.
- **Eine Tabelle** mit den Spalten **Category** (Kategorie), **Tokens** und
  **Usage** (Verbrauch) (der Anteil am Fenster).
- **Hinweise** unter dem Balken: *As of the last completed turn*, gefolgt von
  der Zeit und dem Modell, sagt dir, wann die Zahlen erhoben wurden. Andere
  Hinweise sagen, wann eine Zahl eine Schätzung ist (siehe
  [Nach Provider](#by-provider)).
- Bei Claude der Schieberegler für das
  [Auto-Kompaktierungsfenster](#slider), die Thinking-Einstellungen und die
  Zeile **Commit attribution** (Commit-Zuschreibung). Siehe
  [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#thinking-control). Claude-Cloud-Chats, die
  aus einem Ordner gestartet wurden, zeigen die Zuschreibungszeile ebenfalls.
  <kbd>Neu in 0.9.17</kbd> DeepSeek-Chats zeigen nur den Schieberegler: DeepSeek denkt
  immer, und seine Commit-Zuschreibung wird in seinem Einstellungs-Tab gesetzt.
  Siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#reasoning-effort).
- <kbd>Neu in 0.9.22</kbd> Bei jedem Provider **💭 Thoughts** (Gedanken) mit **Expanded**
  (Ausgeklappt) oder **Collapsed** (Eingeklappt) und **🧵 Stream view**
  (Stream-Ansicht) mit **On** (An) oder **Off** (Aus): dieselben Wahlen wie
  [**Expand thoughts while an agent works**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#thoughts)
  (Überlegungen ausklappen, während ein Agent arbeitet) und
  [**Stream view**](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#stream-view) unter
  **Settings → Appearance** (Einstellungen → Darstellung), in diesem Browser für
  jede Konversation gespeichert.
- <kbd>Neu in 0.9.16</kbd> Bei einer Session, die ein Agent gestartet hat, bei jedem
  Provider, der Schalter **Agents in this conversation may start sessions**
  (Agents in dieser Konversation dürfen Sessions starten). Siehe
  [Eine gestartete Session Sessions starten lassen](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#may-create).
- Ein eingeklappter Block **Raw details** (Rohdaten) mit dem eigenen Text der
  Runtime, wo es einen gibt.

**Refresh** (Aktualisieren) oben rechts liest die Zahlen neu. Bei Claude,
DeepSeek, Claude Cloud, Cursor und Grok ändern sie sich nur, wenn ein Turn
endet, es zählt also vor allem nach einem Turn, der fertig wurde, während der
Dialog offen war.

<a id="categories"></a>

### Die Kategorien

Die Zeilen der Tabelle hängen vom Provider ab. Bei Claude und DeepSeek, die
beide von Claude Code ausgeführt werden, sind es die Kategorien, die Claude Code
selbst meldet, unter den Namen, die es ihnen gibt, z. B. **System prompt**
(System-Prompt), **System tools** (System-Tools), **Skills** und **Messages**
(Nachrichten), und **MCP tools** (MCP-Tools), **Memory files**
(Memory-Dateien) und **Custom agents** (Eigene Agents), wo die Session sie hat.
Zwei weitere Zeilen beschreiben den Rest des Fensters:

| Zeile | Bedeutung |
|---|---|
| **Free space** (Freier Platz) | Der Teil des Fensters, der noch ungenutzt ist und den die Konversation füllen kann. |
| **Auto-compact reserve** (Reserve für Auto-Kompaktierung) | Der Teil des Fensters oberhalb der Schwelle für die Auto-Kompaktierung. Die Konversation kompaktiert, bevor sie dort ankommt, er füllt sich also nie. Wird nur angezeigt, wenn die Auto-Kompaktierung an und die Schwelle bekannt ist. |

Ein Tool, das Claude Code auflistet, aber nicht geladen hat, ist mit
*(deferred)* (zurückgestellt) markiert. Es steht in der Tabelle, wird aber nicht
zur Summe gezählt, und ein Hinweis sagt das. Deshalb können die Zeilen
zusammen mehr ergeben als die Kopfzeile.

<a id="tools"></a>

## Der Tab 🧰 Tools <kbd>Neu in 0.9.46</kbd>

Der Tab **🧰 Tools** listet die Tools der Session in zwei Gruppen, jedes mit
einem Schalter: **OAR tools** (OAR-Tools) mit `relay_tool` und `preview`, und
**Built-in tools** (Eingebaute Tools) mit **Shell**, **Edit files** (Dateien
bearbeiten), **Read files** (Dateien lesen), **Web**, **Sub-agents**
(Subagents) und **Skills**. Ein Tool, das nicht so steht, wie es die
Standards sagen, ist mit einem blauen Punkt markiert (sein Tooltip lautet
*Differs from the default*, Weicht vom Standard ab), und **Reset to default** (Auf Standard zurücksetzen) stellt die
Session wieder auf die Standards aus
[Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#tools) (Einstellungen → Tools).

<a href="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/session-tools-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46" alt="OARs 🧠-Dialog einer Claude-Unterhaltung auf dem Tab 🧰 Tools: die Gruppen OAR tools und Built-in tools mit einem Schalter pro Tool, Shell und Web ausgeschaltet und jeweils mit einem Punkt als vom Standard abweichend markiert, und Reset to default; die Eingabeleiste dahinter zeigt 🧰 2 off"></picture></a>

Eine Änderung gilt ab dem nächsten Turn. Ein ausgeschaltetes `relay_tool` oder
`preview` wird abgelehnt, wenn der Agent es aufruft. Sessions von Claude,
Claude API und DeepSeek verbergen die ausgeschalteten Tools außerdem vor dem
Agent, ebenso Sessions von Copilot, Cursor und Grok (siehe unten). Solange ein
Tool aus ist, zeigt die Beschriftung im Eingabebereich **🧰 N off**. Wo sich die
eingebauten Tools eines Providers nicht schalten lassen, sagt der Tab das;
Sessions von Claude Cloud und OpenAI Image haben keine OAR-Tools. Die Sessions,
die ein Pipeline-Schritt anlegt, behalten ihre eigenen festen Tools.

Sessions von Claude, Claude API, DeepSeek, Copilot, Cursor und Grok verbergen
alle, was der Tab ausschaltet. Bei Cursor behält ein Subagent seine eigenen
Tools, außer **Sub-agents** ist ebenfalls aus, **Skills** lässt sich nicht
schalten, und Bilderzeugung zählt als **Edit files**; bei Grok lassen sich nur
`relay_tool` und `preview` schalten. Die Auswahl ist keine Sandbox: Eine
Session mit eingeschaltetem **Shell** kann vieles davon mit Befehlen erledigen
(siehe [Grenzen dieses Schutzes](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#not-closed)).

<a id="slider"></a>

## Der Schieberegler für das Auto-Kompaktierungsfenster

Bei Claude und DeepSeek enthält der Dialog den Schieberegler **Auto-compact
window** (Auto-Kompaktierungsfenster). Er legt fest, wie viele Tokens Kontext
die Konversation sammeln darf, bevor Claude Code sie kompaktiert. Die
Einstellung gehört zur Konversation, nicht zum Relay. Andere Provider haben
keine solche Einstellung.

Der Schieberegler hat sieben Stufen: **Auto**, 100k, 150k, 200k, 300k, 500k und
1M. **Auto** ist der Standard und überlässt die Wahl Claude Code, das ein zum
Modell passendes Fenster wählt. 100k ist die Untergrenze: Claude Code ignoriert
alles Kleinere. <kbd>Neu in 0.9.17</kbd> In einem DeepSeek-Chat bedeutet **Auto**
400k Tokens: Das Relay gibt Claude Code dieses Fenster, solange du keine andere
Stufe wählst, sodass ein langer DeepSeek-Chat deutlich vor dem Ende seines
1M-Fensters kompaktiert. Das Kompaktieren selbst und was jede Stufe bedeutet,
steht unter [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#window).

Was dir der Dialog rund um den Schieberegler sagt:

- **Die Zeile darunter** beginnt mit *Effective:* (Wirksam:) und nennt die
  geltende Schwelle, z. B.
  `compacts at 967.0k of 1.0M tokens · auto (model-tuned)`. Der letzte Teil
  sagt, woher sie kommt: *auto (model-tuned)* (auto, modellabhängig), *model
  default* (Modellstandard), *from settings* (aus den Einstellungen; dein
  Schieberegler), *from CLAUDE_CODE_AUTO_COMPACT_WINDOW* (aus CLAUDE_CODE_AUTO_COMPACT_WINDOW) oder *from client
  data* (aus Client-Daten). Vor dem ersten Turn lautet sie *— (known after the
  first turn)*. Die Umgebungsvariable ist unter
  [Umgebungsvariablen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29) beschrieben.
- *Auto-compact is disabled for this session.* erscheint, wenn Claude Code
  meldet, dass die Auto-Kompaktierung aus ist.
- Ein Hinweis sagt, wann eine neue Einstellung greift: *Applies after the
  current turn.*, *Applies when background work has finished.* oder *Applies on
  the next message (the session restarts once).*
- *The conversation will be compacted on the next message.* warnt dich, wenn du
  ein Fenster wählst, das kleiner ist als das, was die Konversation schon nutzt.

Das Bewegen des Schiebereglers ändert nur die Beschriftung und die Hinweise.
Die Einstellung wird gespeichert, wenn du den Dialog schließt (mit **×**,
Escape oder einem Klick daneben), und eine kurze Meldung bestätigt sie, z. B.
*Auto-compact window set to 200k tokens.* (die Wahl von **Auto** ergibt
*Auto-compact window back to the model default.*). Claude Code liest das
Fenster nur beim Start, deshalb startet die Session vor deiner nächsten
Nachricht einmal neu, um es anzuwenden; siehe
[Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#window).

<a id="size"></a>

## Die Größe des Fensters

Die Fenstergröße hängt vom Modell ab. Manche Modelle bieten ein zweites,
größeres Fenster an, z. B. `1M`; du wählst es vor dem Senden im Feld
**Context window** (Kontextfenster) der
[Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) des Eingabebereichs. Siehe
[Kontextgröße](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#context-size).

Bei Claude und DeepSeek zeigt die Kopfzeile zwei Zahlen: das *compaction
window* (Kompaktierungsfenster), an dem die Konversation kompaktiert wird, und
das *model limit* (Modellgrenze), das, was das Modell höchstens fassen kann. Das
Kompaktierungsfenster kann nicht größer sein als die Modellgrenze. Bei den
anderen Providern zeigt die Kopfzeile das Fenster des Modells. Teilt ein
Provider OAR das Fenster nicht mit, nutzt OAR eine eingebaute Tabelle bekannter
Modelle, in der die Modelle von DeepSeek mit 1M stehen; ein Modell, das in
keiner von beiden steht, hat keine Fensterzahl. Für Cursor und Grok zeigt der
Dialog dann nur einen einfachen Textblock mit den Token-Zahlen, ohne Balken,
Tabelle oder Prozentwert.

<a id="by-provider"></a>

## Nach Provider

| | Woher die Zahlen kommen | Was der Dialog zeigt |
|---|---|---|
| GitHub Copilot und OpenAI | Die Session-Aufzeichnung, die die Copilot-Runtime führt. Gemessen. | Eine gröbere Aufteilung: **System/Tools** und **Messages**, dann **Free space** und, wo die Runtime eine meldet, **Auto-compact reserve**. |
| Claude | Claude Code meldet die Aufschlüsselung nach jedem Turn. Gemessen. | Die genauen Kategorien, die Kopfzeile mit dem Fenster, den Schieberegler. |
| DeepSeek | Wie bei Claude: Claude Code meldet die Aufschlüsselung nach jedem Turn. Gemessen. | Dasselbe wie bei Claude, ohne die Thinking-Einstellungen und die Zuschreibungszeile. |
| Claude Cloud | Die Cloud-Session meldet nach jedem Turn die genutzten und die maximalen Tokens. | Die Summe, das Fenster und den Prozentwert, ohne Kategorien. |
| Cursor | Aus den Token-Zahlen des letzten Turns berechnet. | Die Summe und den Prozentwert des Fensters, ohne Kategorien. |
| Grok | Aus den Token-Zahlen des letzten Turns berechnet. | Dasselbe wie bei Cursor: eine Summe und einen Prozentwert, wenn das Fenster bekannt ist. |
| OpenAI Image | Nichts. | Keine Kontextdaten. |

Einige Details:

- **Copilot.** Meldet die Runtime die vollständige Aufschlüsselung nicht mehr,
  zeigt OAR nur eine Untergrenze aus den Tokens, die das Modell bisher
  geschrieben hat, beschriftet mit *Estimated lower bound — this runtime does
  not report a full breakdown.* Prompt, System, Tools und Cache fehlen darin.
- **Cursor.** Jeder Modellaufruf eines Turns sendet den Kontext erneut, und
  Cursor meldet die Summe. OAR teilt die Prompt-Seite durch die Zahl der
  Aufrufe und addiert die Ausgabe. Hat ein Turn mehr als einen Aufruf gemacht,
  sagt der Dialog, dass die Zahl aus dem gesamten Token-Verbrauch des Turns
  geschätzt ist.
- **Grok.** Die Summe ist die Eingabe, die gecachten Tokens und die Ausgabe des
  letzten Turns, und sie ist nicht als Schätzung markiert. Der Prozentwert
  erscheint nur, wenn das Fenster des Modells bekannt ist.
- **Claude Cloud.** Die Zahlen werden nach dem Ende des Turns aus der Session
  gelesen. Meldet die Session keinen Verbrauch, hat der Dialog nichts zu
  zeigen.

Vor dem ersten Turn einer Konversation mit Claude, DeepSeek, Claude Cloud,
Cursor oder Grok hat der Dialog keine Zahlen. Er zeigt einen einfachen
Textblock mit dem Modell als *unavailable* (nicht verfügbar) und einer Zeile
**Note** (Hinweis): *No context data captured yet for this session; it is
recorded when a turn completes.*

<a id="full"></a>

## Wenn das Fenster fast voll ist

| Provider | Was passiert |
|---|---|
| Claude | Claude Code kompaktiert die Konversation an der Schwelle für die Auto-Kompaktierung, standardmäßig nahe an der Grenze des Modells. |
| DeepSeek | Claude Code kompaktiert die Konversation an der Schwelle für die Auto-Kompaktierung: 400k Tokens des 1M-Fensters, solange du kein anderes Fenster wählst. |
| Copilot und OpenAI | Die Runtime kompaktiert im Hintergrund bei 80 % des Fensters und blockiert für eine Kompaktierung bei 95 %. |
| Claude Cloud | OAR setzt nichts; der Verlauf zeigt eine Zeile, wenn die Session eine Kompaktierung meldet. |
| Cursor, Grok | OAR setzt und zeigt nichts. |

Bei jedem Provider kannst du mit [`/compact`](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#slash)
eine neue Konversation starten, die eine Zusammenfassung mitnimmt. All das ist
unter [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#by-provider)
beschrieben.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/usage/context-window/">oar.sh/de/docs/usage/context-window/</a>. Änderungen hier werden überschrieben.</sub>
