<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Models-and-reasoning) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Zwei Entscheidungen bestimmen, was ein Turn kostet und wie gut er ist: das
Modell und wie viel es nachdenkt. Du triffst beide im Dialog **New chat**
(Neuer Chat) und vor jeder Nachricht erneut in den
[Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) des
Eingabebereichs. Diese Seite behandelt
die Auswahlen, woher die Modellliste jedes Providers kommt und was die
Effort-Werte bedeuten. Die Einrichtung der Provider steht auf den
Provider-Seiten, der Dialog Feld für Feld unter
[Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#dialog).

<a id="where"></a>

## Wo du wählst

| Ort | Was du einstellst |
|---|---|
| Dialog **New chat** | Modell und **Reasoning effort** (Reasoning-Effort) für eine Konversation, die es noch nicht gibt. |
| **Model** (Modell) in den **⚙**-Einstellungen des Eingabebereichs | Das Modell der nächsten Nachricht. |
| **Effort** (Reasoning-Effort) in denselben Einstellungen | Den Reasoning-Effort der nächsten Nachricht. Sein Tooltip lautet **Reasoning effort**; Bildmodelle nennen es **Quality** (Qualität). |
| **Context window** (Kontextfenster) in denselben Einstellungen | Die Kontextgröße des Modells, wo das Modell mehr als eine hat. Bei Bildmodellen ist es **Image size** (Bildgröße). |
| **🤗 Select Models** (Modelle auswählen) im [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu) der Konversation | Welche Modelle in all diesen Listen erscheinen. |

<kbd>Neu in 0.9.21</kbd> Die Beschriftung des Eingabebereichs zeigt das Modell und den
Reasoning-Effort, zum Beispiel `🔒 Opus 5.5 · high · Auto`; ein Tippen auf
eines davon öffnet die Einstellungen bei diesem Feld. Siehe
[Der Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings).

Eine Konversation nutzt einen Provider, daher listet der Eingabebereich nur die
Modelle, die dieser Provider anbietet. Modell und Effort gelten pro Nachricht:
Die Wahl, die du vor dem Senden triffst, ist die, mit der diese Nachricht
rausgeht. Eine Konversation merkt sich ihr letztes Modell und ihren letzten
Effort, und der Browser merkt sich die, die du zuletzt irgendwo gewählt hast.
Ein neuer Chat startet mit denen des Browsers. Bietet das Modell, zu dem du
wechselst, einen gemerkten Effort nicht an, tritt der nächstgelegene Effort
dieses Modells an seine Stelle; **Ultracode** wird so nie gewählt.

Bei einer Konversation ohne Nachricht bietet das Feld **Model** außerdem **Auto** an,
wo der Provider es hat. Nach der ersten Nachricht ist **Auto** deaktiviert, mit
dem Tooltip „Auto is available only for a new conversation“.

<a id="mid-conversation"></a>

### Kann das Modell mitten in der Konversation wechseln?

Das hängt vom Provider ab. Wo es festgelegt ist, zeigt das Feld **Model** das
Modell als gesperrten Eintrag (🔒), der sich nicht ändern lässt.

| Provider | Modell zwischen Nachrichten wechseln |
|---|---|
| GitHub Copilot | Ja. |
| OpenAI | Bis zur ersten Nachricht. Danach ist das Modell festgelegt. |
| Claude | Ja. |
| Claude API <kbd>Neu in 0.9.18</kbd> | Ja. Ein [Wechsel der Abrechnung](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing) behält das Modell und wird abgelehnt, wenn die andere Seite es nicht listet. |
| Claude Cloud | Ja. Die Sandbox wechselt vor der nächsten Nachricht. |
| Cursor | Ja. |
| Grok | Nein. Das Modell wird beim Anlegen des Chats festgelegt. |
| DeepSeek | Ja. Das Claude Code des Chats startet vor der nächsten Nachricht mit dem neuen Modell neu. Ein Modell ohne Bildeingabe wird abgelehnt, sobald der Chat Bilder enthält. |

OpenAI und Grok sperren das Feld **Model** ab der ersten Nachricht. Das Relay lehnt
ein anderes Grok-Modell mit „Grok model switching requires creating a new Grok
conversation“ ab. Um bei einem Provider mit festgelegtem Modell ein anderes zu
nutzen, startest du eine neue Konversation. Der Hinweis unter **Model** in den
Einstellungen des Eingabebereichs nennt das festgelegte Modell; siehe
[Ein Provider pro Konversation](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#provider).

<a id="select-models"></a>

## Select Models

**🤗 Select Models** (Untertitel: „Choose model variants shown in the composer
selector“) legt fest, welche der gefundenen Modelle in den Listen **Model**
erscheinen. Die Wahl wird für das ganze Relay gespeichert, nicht pro Browser
oder pro Konversation. Der Dialog zeigt auch, wann die Listen zuletzt
aktualisiert wurden.

Der Dialog hat einen Tab pro Runtime: **Copilot**, **OpenAI**, **Claude SDK**,
<kbd>Neu in 0.9.18</kbd> **Claude API**, **Cursor SDK**, **Grok** und <kbd>Neu in 0.9.17</kbd> **DeepSeek**. Ein Tab ist deaktiviert, wenn er keine Modelle
zu zeigen hat, z. B. solange sein Provider ausgeschaltet ist. Claude Cloud hat
keinen Tab: Seine Liste folgt der des Claude-Providers (siehe unten). Jedes
Modell hat einen Header mit seinem Namen, seinem Kontextfenster und einer Zeile
**Reasoning** mit Chips, einem pro angebotenem Effort. Unter dem Header stehen
die Zeilen des Modells mit je einer Checkbox.

- **💾 Save enabled models** (Aktivierte Modelle speichern) speichert die Häkchen des offenen Tabs. Andere Tabs
  behalten, was sie hatten. Ein Hinweis meldet „Saved model selection.“
- Auf einem Tab mit Copilot-Modellen muss mindestens eins angehakt bleiben:
  „Select at least one model variant.“
- <kbd>Neu in 0.9.43</kbd> Jedes Modell lässt sich abwählen. Vor 0.9.43 war ein Modell
  von Claude, Claude API, Cursor, Grok, DeepSeek oder OpenAI, das als **default
  model** (Standardmodell) markiert war, fest und ließ sich nicht abwählen. Ein
  als **unavailable** (Nicht verfügbar)
  markiertes Modell war früher angehakt und wird nicht mehr gemeldet; es bleibt
  erhalten, damit ein Update deine Wahl nicht zurücksetzt.
- <kbd>Neu in 0.9.24</kbd> Der Tab **OpenAI** listet die Modelle des Keys mit je einer
  Checkbox, wie bei den anderen Providern. Nach dem Upgrade bleiben alle an.
- **Refresh** (Aktualisieren) liest die Modelllisten neu ein, nicht nur die des
  offenen Tabs: die der Copilot CLI und die jedes anderen eingeschalteten
  Providers. Ein fehlgeschlagenes Einlesen bei OpenAI, Claude, Claude API,
  Cursor, Grok oder DeepSeek zeigt einen Hinweis wie „Claude model discovery
  failed. Cached Claude models were kept: …“.

Wenn sich die Modelldaten gar nicht laden lassen, zeigt der Eingabebereich
„Model metadata is unavailable. Refresh to choose a model and reasoning
effort.“ mit einem Button **Refresh models** (Modelle aktualisieren), und die Auswahlen bleiben
deaktiviert, bis es klappt.

<a id="remembered"></a>

### Pro Modell gemerkt <kbd>Neu in 0.9.24</kbd>

Jeder Provider merkt sich jedes Modell, das er angeboten hat, und ob es an ist.

- Ein Modell, das du abschaltest, bleibt aus. Eins, das aus der Liste
  verschwindet und zurückkommt, behält seinen Zustand.
- <kbd>Neu in 0.9.43</kbd> Nimmst du bei jedem Modell das Häkchen weg, bleibt keines an:
  Kein Standardmodell springt ein. Vor 0.9.43 blieb das Standardmodell an, und
  vor 0.9.24 wurden alle Modelle wieder eingeschaltet.
- Entfernst du einen Key von Cursor, DeepSeek, Claude API oder OpenAI und fügst
  wieder einen hinzu, findest du die Modelle so vor, wie sie waren.
- Wenn jedes Modell, das du eingeschaltet hast, aus der Liste verschwunden ist,
  sagt der Tab des Providers das: <kbd>Neu in 0.9.43</kbd> „⚠️ None of the models you
  turned on are offered any more. Turn on others.“ Vor 0.9.43 sprang das
  Standardmodell für sie ein.

Die Auswahlen zeigen nach dem Upgrade auf 0.9.24 dieselben Modelle wie vorher.

<a id="new-models"></a>

### Neue Modelle <kbd>Neu in 0.9.24</kbd>

Jeder Tab, Copilot und OpenAI eingeschlossen, beginnt mit dem Schalter
**Turn new models on automatically** (Neue Modelle automatisch einschalten),
standardmäßig an: „While this is on, a … model found from now on starts on. A
model you turned off stays off either way.“ Er wird mit
**💾 Save enabled models** gespeichert. Modelle, die beim Upgrade aus waren,
bleiben aus; nur Modelle, die ab dann gefunden werden, folgen dem Schalter.
Eine neue Effort-Stufe eines Copilot-Modells folgt den anderen Stufen des
Modells.

Eine Aktualisierung, die Modelle findet, die das Relay noch nicht gesehen hat,
zeigt 10 Sekunden lang einen Toast, etwa `2 new Cursor models (on)`, mit
mehreren Providern in einer Zeile. Sein **Show** (Anzeigen) öffnet
**Select Models** beim ersten genannten Provider. **🤗 Select Models** im Menü
`︙` hat einen Punkt und jedes neue Modell ein Tag **New** (Neu), bis
**Select Models** geöffnet wird.

<a id="sources"></a>

## Woher jede Modellliste kommt

Das Relay liest die Liste jedes Providers, und **Select Models** schränkt sie
ein. <kbd>Neu in 0.9.43</kbd> Es gibt kein Standardmodell: Ein neuer Chat startet nur auf
dem Modell, das er nennt, und die Tabs der Provider haben kein Feld **model
ID** (Modell-ID) oder **Default model** (Standardmodell). Die Erkennung fügt
ein solches Modell der Liste eines Providers nicht mehr hinzu. Vor 0.9.43 war
die Einstellung **model ID** eines Providers sein Standardmodell, mit dem eine
Konversation startete, wenn du nichts anderes wähltest.

| Provider | Die Liste kommt aus | Wann sie gelesen wird |
|---|---|---|
| GitHub Copilot | Der installierten Copilot CLI | Ein paar Sekunden nach dem Start des Relays, durch laufende Sessions und bei **Refresh**. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |
| OpenAI | Der Liste `/models` des Endpunkts | Wenn du den Key speicherst oder OpenAI wieder einschaltest, und bei **Refresh**. Die Liste bleibt erhalten, wenn ein Einlesen fehlschlägt. Ein Chat-Start nutzt die gespeicherte Liste. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |
| Claude | Dem Claude Agent SDK | Wenn du Claude einschaltest, nach einer Anmeldung und bei **Refresh**. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |
| Claude API <kbd>Neu in 0.9.18</kbd> | `GET /v1/models` von Anthropic mit dem gespeicherten Key | Wenn du den Key speicherst oder Claude API wieder einschaltest, und bei **Refresh** oder **Refresh models** des Tabs. Bis zum ersten Einlesen: die Liste des Claude-Providers. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |
| Claude Cloud | Den Modellen des Claude-Providers. Vor 0.9.43 plus dem **Default model** des Tabs | Kein eigenes Einlesen. |
| Cursor | Dem Cursor Agent SDK | Wenn du den API-Key speicherst oder Cursor wieder einschaltest, und bei **Refresh**. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |
| Grok | Der Grok CLI | Wenn du Grok einschaltest, nach einer Anmeldung, nach einer CLI-Installation aus der Leiste und bei **Refresh**. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |
| DeepSeek | Der Liste `/models` von DeepSeek, ihren `deepseek-*`-IDs | Wenn du den Key speicherst, DeepSeek wieder einschaltest oder seine Basis-URL änderst, und bei **Refresh**. Bis zum ersten Einlesen: `deepseek-flash` und `deepseek-v4-pro`. <kbd>Neu in 0.9.24</kbd> Dazu durch die [Suche nach neuen Modellen](#model-refresh). |

Schlägt ein Einlesen fehl, behält das Relay die letzte Liste, die es hatte. Ist
die Copilot-Liste die veraltete, zeigt der Eingabebereich ein Banner: „Model
list is cached from CLI; selection may be stale.“ Drück **Refresh**, wenn eine
Liste alt aussieht.

Die Liste von Copilot beginnt mit `auto` und gruppiert die Modelle dann nach
Hersteller, neueste Version zuerst. Bis zum ersten Einlesen bietet ein neues
Relay eine kurze eingebaute Liste an; siehe
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#models). Was zu tun ist, wenn
ein Modell eines anderen Providers fehlt, steht auf seiner Seite: [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29), [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#models),
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#models),
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29),
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#models).

<a id="model-refresh"></a>

### Nach neuen Modellen suchen <kbd>Neu in 0.9.24</kbd>

Ist **Check for new models** (Nach neuen Modellen suchen) in
[**Settings → General → Models**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general-models) (Einstellungen → Allgemein → Modelle)
an, was der Standard ist, fragt das Relay jeden eingeschalteten Provider von
selbst nach seiner Modellliste: eine Minute nach seinem Start bei den
Providern, die fällig sind, dann immer, wenn die Liste eines Providers älter
ist als **How often** (Wie oft), alle 6 h, 12 h, 24 h, 3 Tage oder 7 Tage,
standardmäßig 24 h. Claude und Grok werden nur gefragt, wenn ihre CLI
installiert ist oder sie angemeldet sind.

- Eine Liste, die auf andere Weise aktualisiert wurde, durch **Refresh**, ein
  Speichern in den Einstellungen, eine Anmeldung oder bei Copilot den Blick,
  den es beim Start des Relays wirft, wartet wieder ein volles Intervall.
  <kbd>Neu in 0.9.30</kbd> Solange Copilot ausgeschaltet ist, wird seine Liste gar nicht
  gelesen.
- Eine fehlgeschlagene Prüfung wird frühestens nach einer Stunde wiederholt.
- Ein Kästchen **Check …** (… prüfen) pro Provider, etwa **Check Cursor**
  (Cursor prüfen), nimmt diesen Provider heraus. Daneben steht seine letzte
  Prüfung oder `Not set up`.

Modelle, die die Prüfung findet, werden angekündigt, wie unter
[Neue Modelle](#new-models) beschrieben.

<a id="context-size"></a>

## Kontextgröße

Das Feld **Context window** zeigt die Fenster, die ein Modell anbietet,
z. B. `400K` und `1M`. Bei den meisten Modellen hat es einen Eintrag, und das
Feld meldet dann nur das Fenster.

Bei Claude wird ein Long-Context-Modell wie `claude-opus-5[1m]` nicht als
zweites Modell gelistet. `1M` in dem Feld zu wählen führt das Basismodell
mit der Long-Context-Variante aus. Der Katalog von Claude enthält keine Zahl
für das Standardfenster, daher lautet dieser Eintrag `—`. Ein Modell, das es
nur als `[1m]`-Variante gibt, bietet nur `1M` an. Die Konversation merkt sich
das gewählte Fenster. Mehr unter [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#context).
<kbd>Neu in 0.9.18</kbd> Ein Claude-API-Chat bietet `1M` für ein Modell an, dessen
Fenster Anthropic mit 1M Tokens oder mehr meldet oder dessen 1M-Variante der
Claude-Provider listet; siehe [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#models).

Für Copilot-Modelle mit einem Long-Context-Fenster bietet das Feld dieses als
zweiten Eintrag an, und die Preisangaben unter dem Eingabebereich folgen dem
gewählten Eintrag. Die Wahl wird mit der Nachricht gespeichert. Der Dialog
**New chat** zeigt das Fenster nur an. Ein Claude-Cloud-Chat hat keine Größe
zur Wahl; das Feld ist ausgeblendet.

Ein DeepSeek-Chat hat ein Fenster, 1.048.576 Tokens, das das Feld als
`1.05M` zeigt, ohne Wahlmöglichkeit. Er kompaktiert bei 400K, sofern das
[Auto-Kompaktierungsfenster](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#window) nicht gesetzt ist;
siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session).

<a id="effort"></a>

## Reasoning-Effort

Das Feld **Effort** gibt an, wie viel das Modell nachdenken darf, bevor es
antwortet. Höhere Werte bedeuten mehr Nachdenken vor der Antwort. Seine Optionen
sind die, die das gewählte Modell unterstützt, daher ändern sie sich, wenn du
das Modell wechselst. Die folgenden Werte sind alle, die es gibt; ein Modell
bietet einige davon an:

| Wert | Bedeutung |
|---|---|
| `none` | Es wird kein Effort angefordert. Wo das Modell `none` listet, wird es so gesendet; sonst läuft das Modell mit seinem eigenen Standard. |
| `minimal` | Die niedrigste Stufe, die ein Modell anbietet, unter `low`. |
| `low`, `medium`, `high` | Steigender Effort. |
| `xhigh`, `max` | Die höchsten Stufen. |
| **Ultracode** | Nur Claude. Siehe unten. |

Die Stufen von DeepSeek sind `low`, `high` (der Standard) und `max`, für jedes
Modell; siehe [unten](#deepseek-controls).

**default.** Ein Modell, das Reasoning nicht abschalten kann, zeigt `none` als
**default** (Standard). Diese Wahl sendet `none`, und das Modell läuft mit seinem eigenen
Standard-Reasoning. Cursor-Modelle machen das so.

Ein Effort wird mit jeder Nachricht gesendet. Das Feld bietet nur Werte an,
die das Modell nimmt. Nennt eine Nachricht einen Effort, den das Modell nicht
nimmt (ein Agent kann das tun), nutzen Claude, Cursor, Grok und Claude Cloud
`none`. GitHub Copilot und OpenAI lehnen die Nachricht mit einem Fehler ab.
DeepSeek bildet ihn auf seine eigenen Stufen ab. Eine Nachricht ohne Effort
bekommt `none` oder, wenn das Modell kein `none` hat, den ersten Wert der
Liste; bei DeepSeek behält sie den Effort der Konversation oder `high`.

<a id="claude-controls"></a>

### Claude

Das Feld **Effort** von Claude bietet `none` und die Stufen an, die das Modell meldet
(`low`, `medium`, `high`, `xhigh`, `max`). `none` fordert keine Effort-Stufe
an. **Ultracode** kommt bei Modellen hinzu, die `xhigh` unterstützen. Sein
Tooltip lautet „xhigh effort plus multi-agent workflow orchestration — expect
much higher token use“. Es ist keine Stufe, sondern ein Modus: Das Relay
fordert `xhigh` an und schaltet die
[Workflow-Orchestrierung](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#workflows) der
Session ein, und wer ihn verlässt, schaltet sie wieder aus.

Thinking hat zwei eigene Schalter, pro Konversation, im
[**🧠**-Kontext-Panel](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog): **Thinking** (Denken; an oder aus,
standardmäßig an) und **Thinking text** (Thinking-Text) mit **Summarized** (Zusammengefasst) oder **Hidden** (Ausgeblendet),
standardmäßig zusammengefasst. **Hidden** blendet nur den Text aus. Thinking
abzuschalten ist die Einstellung, die Tokens spart, und sie gilt für die
nächste CLI-Session, nicht mitten in einer Session. Siehe
[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#thinking-control).

<kbd>Neu in 0.9.18</kbd> Ein Claude-API-Chat hat dasselbe Feld und dieselben
Schalter. Seine Stufen kommen aus der Modellliste von Anthropic für den Key:
`none` und was das Modell meldet, plus **Ultracode** bei `xhigh`-Modellen, oder
nur `none` für ein Modell, das keine Effort-Unterstützung meldet. Siehe
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#reasoning-effort).

<a id="deepseek-controls"></a>

### DeepSeek <kbd>Neu in 0.9.17</kbd>

Die Modelle von DeepSeek denken immer, daher gibt es kein `none`. Das Feld
bietet `low`, `high` und `max` an; `high` ist der Standard. Ein anderer Effort
startet das Claude Code des Chats zwischen Turns neu. Ein Effort von woanders,
etwa `medium`, wird auf diese drei abgebildet. Es gibt keine Schalter für
**Thinking**. Die Abbildung und der Rest stehen unter
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#reasoning-effort).

<a id="agents"></a>

## Wenn ein Agent eine Session startet

Ein Agent, der mit
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#create-session)
eine Session auf einem Relay startet, kann `model` und `effort` übergeben.
Übergibt er kein Modell, bekommt die neue Session das Modell der Session, in
der der Agent arbeitet, wenn das Ziel-Relay es für diesen Provider anbietet
(ein `[1m]`-Claude-Modell passt zu seinem Basismodell), auch bei Claude Cloud
und Bild-Sessions. <kbd>Neu in 0.9.43</kbd> Sonst entsteht nichts: „Name a model:
<die angebotenen IDs>. No session was created.“ Vor 0.9.43 sprang das
Standardmodell des Ziels ein, und eine Claude-Cloud-Session bekam das
**Default model** des Claude-Cloud-Tabs. Eine Claude-Cloud-Session nimmt
keinen Effort. Bietet das Ziel den Effort des
Aufrufers für dieses Modell nicht an, nutzt die Session den Standard-Effort des
Ziels. [`send`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#send) nimmt dieselben
zwei Parameter; ohne sie behält die Session ihr eigenes Modell und ihren
eigenen Effort.

<kbd>Neu in 0.9.13</kbd> Ein Modell, das das Ziel-Relay für den Provider nicht listet,
wird abgelehnt, bevor etwas angelegt oder gesendet wird, zusammen mit den
ähnlichen Treffern; Claude nimmt außerdem `opus`, `sonnet` und `haiku`, und eine
Copilot-ID mit ihrem Effort, etwa `gpt-5.4-high`, läuft als dieses Modell mit
diesem Effort. Siehe [Welche Modelle angenommen
werden](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#models).

<kbd>Neu in 0.9.13</kbd> Jede Nachricht, die eine Konversation ohne Modell erreicht, von
einem Agent oder einem Skript statt aus dem Eingabebereich, läuft mit Modell,
Effort und [Modus](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) der Konversation und ändert
nichts davon. Früher bekam eine Copilot-Konversation für eine solche Nachricht
das erste Modell des Katalogs und behielt es. Ist das Modell einer
Copilot-Konversation aus dem Katalog verschwunden, wird eine solche Nachricht
mit *This conversation's model "…" is no longer available. Choose a model and
send again.* abgelehnt, statt auf ein anderes Modell zu wechseln.

<kbd>Neu in 0.9.43</kbd> Eine Nachricht läuft nie auf einem Standardmodell. Eine
Nachricht, die kein Modell nennt, behält das eigene Modell des Chats. Ein
alter Chat ohne eigenes Modell nimmt aus der Web-Oberfläche das Modell, das
der Eingabebereich zeigt. Ein Zeitplan, ein Relay-Ereignis oder ein `send`
eines Agents ohne Modell nimmt das Modell, das die Nachrichten des Chats
zuletzt nannten; gibt es keins, läuft nichts. Das Senden eines Agents an einen
solchen Copilot-Chat wird sofort abgelehnt (`CONVERSATION_MODEL_REQUIRED`,
„Choose a model in ⚙ and send again. Nothing was sent.“), und der Turn eines
Zeitplans oder eines Relay-Ereignisses schlägt fehl mit „This conversation has
no model of its own, so this turn did not run. Choose a model in ⚙ and send
the message again.“ Siehe [Upgrade-Hinweise zu 0.9.43](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-43).

<kbd>Neu in 0.9.45</kbd> Ein Claude-, Claude-API- oder DeepSeek-Chat ohne eigenes
Modell läuft auf seiner gespeicherten Modellvorgabe. Eine Nachricht ohne ein
Modell, das der Chat anbietet, läuft auf seinem festgelegten Modell, sonst auf
seiner gespeicherten Vorgabe, die ein alter Chat vielleicht als Einziges hat,
und legt es fest. Ein Chat ohne beides wird mit 409
`CONVERSATION_MODEL_REQUIRED` und den Modellen dieses Providers abgelehnt,
statt mit einem 400 *Claude model is not configured*. Ein gespeichertes oder
festgelegtes `auto` zählt bei diesen Providern als kein Modell, und einen
solchen Chat auf `auto` zu starten wird mit `MODEL_REQUIRED` abgelehnt. Das
`auto` von Copilot bleibt unverändert.

<a id="by-provider"></a>

## Nach Provider

| Provider | Modellliste | Wechsel mitten in der Konversation | Reasoning-Werte | Zusätzliche Einstellungen |
|---|---|---|---|---|
| GitHub Copilot | Runtime der Copilot CLI | Ja | Was die Runtime für das Modell meldet: `none` und `minimal` bis `xhigh`, soweit das Modell sie hat | **Context window**, wo das Modell ein langes Fenster hat |
| OpenAI | `/models` des Endpunkts | Bis zur ersten Nachricht | Nach dem Modellnamen: `gpt-5*`, `codex*`: `none`, `low`, `medium`, `high`, `xhigh`; `o1*`, `o3*`, `o4*`: `low`, `medium`, `high`; andere: `none` | Keine |
| OpenAI Image | Bildmodelle des Endpunkts | Bis zur ersten Nachricht | **Quality**: `auto`, `low`, `medium`, `high` | **Size** (Größe) statt Kontextfenster |
| Claude | Claude Agent SDK | Ja | `none` und was das Modell meldet, plus **Ultracode** bei `xhigh`-Modellen | `1M`-Kontext, **Thinking**, **Thinking text** |
| Claude API <kbd>Neu in 0.9.18</kbd> | `/v1/models` von Anthropic für den Key | Ja | Wie Claude, aus der Liste von Anthropic | Wie Claude |
| Claude Cloud | Liste von Claude | Ja | Keine Wahl | Keine |
| Cursor | Cursor Agent SDK | Ja | Was jedes Modell meldet; manche zeigen `none` als **default** | Keine |
| Grok | Grok CLI | Nein | Was das Modell meldet, sonst `none`, `low`, `medium`, `high`. Jeder Wert außer `none` geht als Hinweis an die Grok CLI, die ihn ignorieren kann | Keine |
| DeepSeek | `/models` von DeepSeek | Ja, zwischen Turns | `low`, `high` (Standard), `max` für jedes Modell | Keine; ein Fenster, angezeigt als `1.05M` |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/models-and-reasoning/">oar.sh/de/docs/providers/models-and-reasoning/</a>. Änderungen hier werden überschrieben.</sub>
