<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Starting-a-conversation) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**+ New Chat** (Neuer Chat) öffnet einen Dialog, in dem du festlegst, worauf die
Konversation läuft und wo sie arbeitet: den Provider, das Modell, wie stark das
Modell nachdenkt, und den Ordner auf dem Relay-Host. Das wählst du, bevor die
Konversation existiert. Der Provider lässt sich danach nicht mehr ändern, also
lohnt sich ein Blick, bevor du **Start chat** (Chat starten) drückst.
<kbd>Neu in 0.9.36</kbd> In einer schmalen Konversationsliste heißt der Button
**+ New** (Neu), auf dem Handy **New**.

<a id="dialog"></a>

## Der Dialog

Der Dialog heißt **Choose model for new chat** (Modell für den neuen Chat wählen). Felder erscheinen nur, wenn sie
zutreffen: Wählst du einen anderen Provider, kommen und gehen Zeilen, und vom
vorherigen Provider bleibt nichts auf dem Bildschirm.

| Feld | Was es ist | Standard |
|---|---|---|
| **Working directory** (Arbeitsordner) | Der Ordner, in dem der Agent arbeitet, auf dem Relay-Host. | **Default** (Standard), mit seinem Pfad angezeigt, außer dein letzter Chat startete in einem anderen Ordner, der noch in der Liste steht (siehe [Der Arbeitsordner](#folder)). |
| **Provider** | Welcher Agent die Konversation ausführt. <kbd>Neu in 0.9.30</kbd> Listet die eingeschalteten Provider und ist ausgeblendet, solange nur einer eingeschaltet ist. | <kbd>Neu in 0.9.30</kbd> Der Provider, mit dem du in diesem Browser zuletzt einen Chat gestartet hast, wenn er noch eingeschaltet ist; sonst der erste in der Liste. Vor 0.9.30 jedes Mal **Copilot**. |
| **Model** (Modell) | Die Modelle, die dieser Provider anbietet. <kbd>Neu in 0.9.43</kbd> Der Chat startet immer auf dem angezeigten Modell, nie auf einem Standard des Relays. Ein Provider ohne Modelle zeigt „No models — Refresh models“ und bietet nichts zum Starten an. | <kbd>Neu in 0.9.43</kbd> Das Modell, auf dem in diesem Browser zuletzt ein Chat dieses Providers startete, wenn die Liste es hat; sonst der erste Eintrag. Vor 0.9.43 das zuletzt verwendete Modell, sonst `auto`, wo die Liste es hatte, sonst der erste Eintrag. |
| **Reasoning effort** (Reasoning-Effort) | Wie stark das [Modell nachdenkt](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#effort). Die Optionen sind die, die das gewählte Modell unterstützt. | Der zuletzt verwendete Effort oder der nächstliegende, den dieses Modell anbietet. Ohne einen die erste Option, die nicht `none` ist; bei DeepSeek `high`. |
| **Context window** (Kontextfenster) | Das Fenster des gewählten Modells. Nur lesbar. | Nur bei Copilot, und nur, wenn das Fenster bekannt ist. Die Stufe änderst du in den [Einstellungen](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#context-size) des Eingabebereichs, sobald der Chat offen ist. |

„Zuletzt verwendet“ heißt: der letzte Effort, den du im Eingabebereich gewählt
oder mit dem du einen Chat gestartet hast, in diesem Browser; bei **Model** das
letzte Modell, auf dem ein Chat dieses Providers startete. Ein abgebrochener Dialog oder ein Chat, den das Relay ablehnt, ändert
nichts. Auch ein Claude-Cloud-Chat ändert sie nie.

Effort-Optionen tragen die eigenen Stufen des Modells (`low`, `medium`, `high`
und so weiter). Ein Modell, das Reasoning nicht abschalten kann, zeigt `none`
als **default**. Bei Claude-Modellen, die `xhigh` unterstützen, endet die Liste
mit **Ultracode**. Es ist nur vorausgewählt, wenn es deine letzte Wahl war.

Der Chat startet außerdem im Relay-Modus, der in den Einstellungen des
Eingabebereichs ausgewählt ist;
siehe [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29). Ein Claude-Cloud-Chat hat keine
Relay-Modi und startet in *agent*.

<a id="setup"></a>

### Wenn kein Provider bereit ist

Ist kein Provider bereit, sagt der Dialog das über den Buttons:

```text
Turn on a provider in Settings → Providers: Copilot, Claude, Cursor, OpenAI, Grok or DeepSeek.
```

[**Open Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#providers) (Einstellungen → Provider öffnen) wird zum Haupt-Button, und **Start chat**
wird zu **Start chat anyway** (Trotzdem Chat starten), weil die Prüfung, ob ein Provider bereit ist, falsch liegen
kann. <kbd>Neu in 0.9.30</kbd> Ist gar kein Provider eingeschaltet, gibt es keinen
Button **Start**. Hat der gewählte Provider kein Modell anzubieten, öffnet sich der Dialog
nicht, und ein Hinweis sagt „No model is currently available for a new conversation.“

<a id="claude-api-refused"></a>

### Wenn Claude API den Chat ablehnt <kbd>Neu in 0.9.18</kbd>

Ein neuer **Claude API**-Chat wird abgelehnt, solange Claude API keinen Key hat,
ausgeschaltet ist oder sein [Monatslimit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#monthly-cap)
erreicht hat. Der Dialog bleibt dann offen und sagt warum, mit **Claude API
settings** (Claude-API-Einstellungen) und, solange Claude eingeschaltet ist, **Start on subscription** (Mit
Abo starten), das denselben Chat stattdessen auf deinem Claude-Abo startet. Es
wurde nichts angelegt. Auf dem Handy scrollt der Dialog zur Meldung.

<a id="provider"></a>

## Ein Provider pro Konversation

Der Provider wird in diesem Dialog gewählt und bleibt bei der Konversation. Um
einen anderen Provider zu nutzen, starte eine andere Konversation. <kbd>Neu in 0.9.18</kbd> Ein Claude-Chat ist
die Ausnahme: Er kann zwischen Turns [zwischen deinem Abo und dem Claude-API-Key
wechseln](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing). <kbd>Neu in 0.9.21</kbd> Die Beschriftung des Eingabebereichs beginnt mit **🔒**,
und ein Hinweis unter **Model** in seinen [Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings) sagt,
welcher Provider es ist, je Provider eingefärbt:

```text
🔒 Session locked to GitHub Copilot models.
```

Die Sperre erscheint, sobald der Chat offen ist, auch vor der ersten Nachricht.
Der Name darin ist einer von GitHub Copilot, OpenAI, OpenAI Image, Claude SDK,
Claude API, Cursor SDK, Grok, DeepSeek oder ☁ Claude Cloud. Der Eingabebereich
bietet nur Modelle an, die der Provider der Konversation bedienen kann.

Sobald die erste Nachricht gesendet ist, legen OpenAI- und Grok-Konversationen
auch ihr Modell fest. Der Hinweis nennt es dann in Klammern, und das Feld
**Model** zeigt es als gesperrten Eintrag, den du nicht ändern kannst.

<a id="switched-off"></a>

### Ein ausgeschalteter Provider

<kbd>Neu in 0.9.30</kbd> Einen Provider auszuschalten oder seinen Key zu entfernen nimmt
ihn aus diesem Dialog heraus und verschiebt keine Konversation. Auch eine
Konversation, die ihre erste Nachricht noch nicht gesendet hat, behält ihren
Provider. Ihre erste Nachricht geht dann wie in einem begonnenen Chat dieses
Providers:

| Provider | Die erste Nachricht, solange der Provider aus ist oder keinen Key hat |
|---|---|
| GitHub Copilot | Abgelehnt: Der Eingabebereich ist gesperrt und verweist auf **Copilot settings** (Copilot-Einstellungen). Siehe [Copilot ein- und ausschalten](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch). |
| Claude API | Schlägt mit ihrem Hinweis fehl, wie in einem begonnenen Claude-API-Chat. |
| OpenAI, Cursor, DeepSeek | Scheitert am Worker, sobald der Key weg ist. Sie auszuschalten, ohne den Key zu entfernen, ändert für einen offenen Chat nichts. |
| Claude, Grok, Claude Cloud | Läuft wie in einem begonnenen Chat: Ausschalten nimmt sie nur aus dem Dialog. |

Schalte den Provider wieder ein oder starte einen neuen Chat auf einem
eingeschalteten Provider. Vor 0.9.30 wechselte eine Konversation, die noch
keine Nachricht gesendet hatte, zu Copilot, wenn Claude, Claude API oder Grok
ausgeschaltet oder der Key von OpenAI, Cursor, DeepSeek oder Claude API
entfernt wurde, und das Einschalten von Grok verschob leere Copilot-Chats zu
Grok.

OpenAI, Cursor, DeepSeek und Claude API lassen dich den Key nicht entfernen,
solange eine ihrer Konversationen eine Nachricht gesendet oder eine eingereiht
hat. Schalte den Provider stattdessen für neue Chats aus.

<a id="folder"></a>

## Der Arbeitsordner

Der Agent arbeitet in einem Ordner auf dem Relay-Host. Die Liste **Working
directory** bietet in dieser Reihenfolge an:

| Eintrag | Was es ist |
|---|---|
| **Default** | Der Ordner, den das Relay nutzt, wenn du nichts wählst. Das ist **Default CWD for new sessions** (Standard-Arbeitsordner für neue Sessions) aus [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#general) (Einstellungen → Allgemein), oder der eigene Workspace-Ordner des Relays, wenn das leer ist. Ist der gespeicherte Ordner weg, sagt ein Hinweis „Saved default CWD is unavailable. Update it in Settings.“ |
| Der Ordner der offenen Konversation | Ihr aktuelles Arbeitsverzeichnis. |
| Der Relay-Workspace | Der eigene Workspace-Ordner des Relays. |
| Der Ordner des Dateibrowsers | Der Ordner, der in [**Browse files**](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29) (Dateien durchsuchen) offen ist. |
| Zuletzt verwendete Ordner | Ordner, die jüngere Konversationen verwendet haben; das Relay merkt sich die letzten 12. |
| **Custom path…** (Eigener Pfad…) | Ein Textfeld für den vollständigen Pfad eines Ordners auf dem Relay-Host. |

Der 📁-Button neben der Liste öffnet den [Datei-Explorer](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#picker), um einen Ordner zu wählen. Der
gewählte Ordner landet im Feld **Custom path…** und wird genauso geprüft wie
einer, den du tippst. **📁+ New folder** (Neuer Ordner) in diesem Explorer kann den Ordner
anlegen, den du brauchst.

Darunter sagt der Dialog, wo der Chat startet, zum Beispiel
`This chat starts in /home/dev/projects/shop.` Der Ordner deines letzten Chats
wird beim nächsten Mal wieder ausgewählt, wenn er noch in der Liste steht. Das
wird pro Browser gespeichert, und erst, wenn die Konversation existiert, damit
ein abgelehnter Pfad nie zum nächsten Standard wird.

Der Ordner wird gesetzt, bevor der Worker der Konversation zum ersten Mal
startet, sodass schon der erste Start dort passiert. Ein Pfad muss ein absoluter
Pfad zu einem existierenden Ordner sein. Ist er das nicht, oder liegt er
außerhalb der [Allow-List](#allow-list), lehnt das Relay ihn ab, der Dialog
bleibt offen und du kannst ihn korrigieren. Verschwindet der Ordner zwischen
Prüfung und Start, wird der Chat trotzdem angelegt, im Standardordner, und ein
Hinweis sagt das.

<a id="change-cwd"></a>

### Später ändern

[**🗂️ Change CWD**](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu) (Arbeitsordner ändern) im `︙`-Menü der Konversation öffnet einen Dialog, der
**Current CWD** (Aktueller Arbeitsordner) und den Ordner für **Next launch** (Nächster Start) zeigt. Gib einen **Manual
path** (Manueller Pfad) ein (📁 öffnet den Explorer) oder wähle aus **Known CWDs** (Bekannte Arbeitsordner); ein manueller
Pfad hat Vorrang vor der Liste. Zwei Buttons entscheiden, wann es wirkt:

| Button | Wirkung |
|---|---|
| **🗂️ Save next-launch CWD** (Arbeitsordner für den nächsten Start speichern) | Speichert den Ordner. Der laufende Agent behält seinen aktuellen Ordner; der neue gilt beim nächsten Start des Agents der Konversation. |
| **🚀 Set new CWD and (re)launch** (Neuen Arbeitsordner setzen und neu starten) | Speichert den Ordner, stoppt den Agent und startet ihn im neuen Ordner neu. Ein laufender Turn wird abgewartet: „Wait for the active turn to finish before changing CWD.“ |

Behält der laufende Agent nach einem Neustart seinen Ordner, sagt ein Hinweis
das und fordert dich auf, ihn zu stoppen und neu zu starten. Eine
Claude-Cloud-Konversation hat kein **Change CWD**: Sie arbeitet auf einem Klon
bei Anthropic.

<a id="allow-list"></a>

### Einschränken, wo Chats starten dürfen

Um Konversationen in bestimmten Ordnern zu halten, setze `workspaceRootAllowList`
in der [Config-Datei](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) des Relays auf eine Liste absoluter Pfade:

```json
{
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"]
}
```

Ein Ordner ist erlaubt, wenn er einer der gelisteten Ordner ist oder darin liegt.
`COPILOT_WORKSPACE_ROOT_ALLOW_LIST` setzt dieselbe Liste aus der [Umgebung](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29),
getrennt durch das Pfad-Trennzeichen deiner Plattform; sind beide gesetzt, gewinnt
die Variable. Das Relay liest sie beim Start. Nicht gesetzt oder eine leere Liste
erlaubt jeden existierenden Ordner. Die Liste prüft jeden Ordner, den du im
Dialog „New chat“ und in **Change CWD** wählst oder tippst, und lehnt einen
außerhalb davon ab. **Default** sendet keinen Ordner, daher prüft die Liste ihn
nicht. Ein Eintrag, der kein existierender Ordner ist, wird geloggt und
ausgelassen, damit ein Tippfehler dich nicht aussperren kann.

<a id="title"></a>

## Der Titel

Eine neue Konversation heißt **New Conversation** (Neue Konversation). Benenne sie im
[`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu) der Konversation mit **✍️ Edit conversation title** (Titel der Konversation bearbeiten) um, oder klicke mit Rechtsklick
auf ihre Zeile in der [Liste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#menu) (auf dem Handy lange drücken) und wähle **Edit title** (Titel bearbeiten). Ein
Titel darf nicht leer sein und hat höchstens 120 Zeichen.

<a id="start"></a>

## Wenn du Start chat drückst

1. Der Button ist deaktiviert, während das Relay arbeitet, und der Dialog bleibt offen.
2. Das Relay prüft den Ordner, legt die Konversation mit deinem Provider, Modell
   und Effort an und speichert den Ordner.
3. Das Relay startet dann den Worker-Prozess der Konversation. Der Chat öffnet
   sich, wenn das geklappt hat.
4. Der Chat öffnet sich leer, mit **No messages yet** (Noch keine Nachrichten) und der Zeile **Start the
   conversation below** (Beginne die Konversation unten). Der Ordner wird im Header angezeigt.

Konnte der Worker nicht starten, existiert die Konversation trotzdem und öffnet
sich, mit einem Hinweis: „The chat was created, but its session could not start: …“. Hat das Relay etwas abgelehnt, etwa den Ordner, bleibt der
Dialog mit der Meldung offen, und du kannst es korrigieren und erneut
**Start chat** drücken.

Ein Claude-Cloud-Chat legt seine Session bei Anthropic mit deiner ersten
Nachricht an, nicht beim Drücken von **Start chat**.

<a id="cloud"></a>

## Claude Cloud: Repository und Branch

Ein [Claude-Cloud-Chat](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#start) arbeitet auf einem Klon eines GitHub-Repositorys, daher zeigt der Dialog
**Repository** und **Branch** statt eines Reasoning-Efforts. Das **Working
directory** füllt sie nur aus: Es wird auf sein GitHub-Remote und den aktuellen
Branch gelesen, und nichts läuft darin.

| Feld | Was du eingibst |
|---|---|
| **Repository** | `owner/repo` oder eine GitHub-URL. Die Liste schlägt die Repositorys vor, die die Claude-GitHub-App erreichen kann, und **↻** liest sie neu. |
| **Branch** | Ein Branch-Name, mit Vorschlägen für das gewählte Repository. Leer heißt der Standard-Branch des Repositorys. |

Die Modellliste ist die des Claude-Providers, ohne die `[1m]`-Varianten.
<kbd>Neu in 0.9.43</kbd> Vorausgewählt ist das Modell, auf dem dieser Browser zuletzt
einen Cloud-Chat startete, sonst das erste; vor 0.9.43 war es das **Default
model** (Standardmodell) des Claude-Cloud-Tabs. Fehler erscheinen neben dem Feld, das
sie betreffen, zum Beispiel „Enter a GitHub repository.“ Der Dialog warnt
außerdem vor nicht gepushten Commits, nicht committeten Änderungen und einem
Repository, das die App nicht erreichen kann.

<a id="image"></a>

## OpenAI Image: Qualität und Größe

Ein [**OpenAI Image (BYOK)**](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-start)-Chat bietet nur Bildmodelle an. Die Reasoning-Zeile
heißt stattdessen **Quality** (Qualität), und eine Zeile **Size** (Größe) erscheint:

| Modell | Größen |
|---|---|
| `gpt-image-*` und andere Bildmodelle | `auto`, `1024x1024`, `1536x1024`, `1024x1536` |
| `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` |
| `dall-e-2` | `256x256`, `512x512`, `1024x1024` |

Die zuletzt verwendete Größe ist vorausgewählt, wenn das Modell sie anbietet;
sonst die erste Größe in der Liste.

<kbd>Neu in 0.9.25</kbd> Ist der Chat offen, bietet sein Eingabebereich mehr: eine eigene
Größe, `xhigh` und `max` auf den neuesten Modellen, bis zu vier Bilder pro
Nachricht, Format und Hintergrund, und Presets. Siehe [Der Eingabebereich eines
Bild-Chats](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-composer).

<a id="by-provider"></a>

## Nach Provider

Was sich zwischen den Providern unterscheidet, steht unten.

| Provider | In der Liste angezeigt als | Angeboten, wenn | Unterschiede im Dialog |
|---|---|---|---|
| GitHub Copilot | **Copilot** | <kbd>Neu in 0.9.30</kbd> Copilot eingeschaltet ist | Zeigt das nur lesbare **Context window**, wenn bekannt. |
| OpenAI | **OpenAI (BYOK)** | OpenAI eingeschaltet ist | Die Modelle sind die für den Key gespeicherten. |
| OpenAI Image | **OpenAI Image (BYOK)** | OpenAI eingeschaltet ist | Nur Bildmodelle. **Quality** und **Size**. |
| Claude | **Claude SDK** | Claude eingeschaltet ist | Efforts pro Modell; **Ultracode** bei `xhigh`-Modellen. |
| Claude Cloud | **Claude Cloud** | Claude Cloud eingeschaltet ist | **Repository** und **Branch**, kein Effort, kein **Change CWD**. |
| Cursor | **Cursor SDK** | Cursor eingeschaltet ist | Efforts pro Modell; manche Modelle zeigen `none` als **default**. |
| Grok | **Grok** | Grok eingeschaltet ist | Keine. |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | **DeepSeek** | **Enable DeepSeek for New Chat model selection** (DeepSeek in der Modellauswahl für neue Chats aktivieren) an ist, was einen gespeicherten API-Key braucht | Effort `low`, `high` oder `max` bei jedem Modell; `high`, wenn es keinen letzten Effort zu übernehmen gibt. Siehe [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#reasoning-effort). |

Welche Provider du einschaltest, und wie, steht in [Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#switching-on).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/starting-a-conversation/">oar.sh/de/docs/sessions/starting-a-conversation/</a>. Änderungen hier werden überschrieben.</sub>
