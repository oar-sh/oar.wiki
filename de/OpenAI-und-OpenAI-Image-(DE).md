<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR bietet zwei Provider, die mit deinem eigenen OpenAI-API-Key laufen, und du
speicherst den Key einmal für beide.

- **OpenAI (BYOK)** ist ein Coding-Agent. Es ist die GitHub-Copilot-Runtime,
  die mit deinem Key auf die OpenAI API (oder einen kompatiblen Endpunkt) zeigt
  statt auf die Modelle eines Copilot-Plans. Er liest Dateien, führt Befehle aus
  und bearbeitet Code wie eine Copilot-Konversation.
- **OpenAI Image (BYOK)** ist kein Agent. Es ist ein Chat, in dem jede Nachricht
  zu einer Anfrage an die OpenAI Images API wird und jede Antwort ein oder mehrere
  Bilder ist. <kbd>Neu in 0.9.25</kbd> Auch ein Agent in einer anderen Session kann einen
  steuern; siehe [Agents in Bild-Chats](#image-agents).

Beide rechnen über dein OpenAI-Konto ab. Beide brauchen die GitHub Copilot CLI
auf dem Relay-Host, installiert und einmal ausgeführt, nicht angemeldet,
<kbd>Neu in 0.9.33</kbd> in Version 1.0.113 oder neuer: Der
OpenAI-Agent läuft auf der Copilot-Runtime, und der Worker eines Bild-Chats ist
der von Copilot, auch wenn seine Bilder vom Relay kommen. **Settings →
Providers → Copilot** (Einstellungen → Provider → Copilot) kann sie
installieren; siehe [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install).

<a id="setup"></a>

## Einrichten

Öffne [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#openai) (Einstellungen → Provider → OpenAI).

| Feld | Was es ist | Standard |
|---|---|---|
| **OpenAI API key** (OpenAI-API-Key) | Dein Key. Bis ein Key gespeichert ist, zeigt der Platzhalter den Anfang eines OpenAI-Keys; danach steht dort `Saved API key (enter to replace)`. | keiner |
| **Enable OpenAI API key for New Chat model selection** (OpenAI-API-Key in der Modellauswahl für neue Chats aktivieren) | Bietet OpenAI (BYOK) und OpenAI Image (BYOK) in **New Chat** (Neuer Chat) an. Es ist an, sobald du einen Key speicherst, und nicht verfügbar, solange kein Key existiert. | an nach dem ersten Speichern |
| **Base URL** (Basis-URL, optional) | Wohin Anfragen gehen. Leer lassen für OpenAI selbst. | `https://api.openai.com/v1` |

<kbd>Neu in 0.9.43</kbd> Ein Feld **OpenAI model ID** (OpenAI-Modell-ID) gibt es nicht
mehr: Ein Chat startet auf dem Modell, das er nennt. Vor 0.9.43 setzte dieses
Feld das Standardmodell, `gpt-4o`.

Drück **Save OpenAI settings** (OpenAI-Einstellungen speichern). Das Relay fragt dann den Endpunkt nach seiner
Modellliste (`/models` unter der Basis-URL) und fügt hinzu, was es findet, zu den
Modellauswahlen. Schlägt das fehl, sind die Einstellungen trotzdem gespeichert und
ein Hinweis sagt, warum; die bisherigen Modelle bleiben.

Der Key wird in der [Datenbank](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#database) des Relays auf dem Host gespeichert. Das Feld zeigt ihn nie
wieder: Sobald ein Key gespeichert ist, steht im Platzhalter `Saved API key (enter to
replace)`. Lass es leer, um den gespeicherten Key zu behalten, oder tipp einen
neuen ein, um ihn zu ersetzen.

Die Statuszeile unter den Feldern sagt dir, wo du stehst:

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>Neu in 0.9.46</kbd> Der Status unter dem Key sagt, ob der Key funktioniert: *saved,
not tested yet* (gespeichert, noch nicht getestet), bis ein Aufruf mit ihm
gemacht wird, danach das Ergebnis des letzten echten Aufrufs (die Modellliste,
ein Bild-Turn oder der Audio-Schritt einer Pipeline), mit dem Fehler von
OpenAI, wenn er gescheitert ist. Ein neuer Key oder eine neue Basis-URL gilt
wieder als ungetestet. Die Fehler von OpenAI zeigen nie einen Teil des Keys:
Die Antwort auf einen falschen Key zitiert ihn maskiert, und dieses Zitat wird
herausgeschnitten, ebenso jedes längere Stück des gespeicherten Keys.

<kbd>Neu in 0.9.30</kbd> Solange die Copilot CLI fehlt, sagt der Unter-Tab außerdem
*Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login
is needed.* (Braucht die GitHub Copilot CLI: OpenAI-Chats laufen in ihrem
Worker. Eine Copilot-Anmeldung ist nicht nötig.) und zeigt einen Button
**Install** (Installieren), der die CLI so installiert wie der
[Unter-Tab Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install). OpenAI braucht
den [Schalter](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#switch) von Copilot nicht.

<a id="off"></a>

### Ausschalten oder den Key entfernen

| Du tust | Was passiert |
|---|---|
| Den Schalter zum Aktivieren ausschalten | **New Chat** bietet beide Provider nicht mehr an. Key und Modellliste bleiben gespeichert. Konversationen, die noch keine Nachricht gesendet haben, bleiben, wo sie sind. |
| **Remove saved key** (Gespeicherten Key entfernen) drücken | Nach einer Bestätigung werden Key und Modellliste gelöscht und OpenAI wird ausgeschaltet. <kbd>Neu in 0.9.24</kbd> Welche Modelle an waren, bleibt für einen später hinzugefügten Key erhalten. <kbd>Neu in 0.9.30</kbd> Keine Konversation wechselt: Eine, die noch keine Nachricht gesendet hat, behält OpenAI, und ihre erste Nachricht scheitert am Worker, bis wieder ein Key gespeichert ist. Vor 0.9.30 wechselten solche Konversationen zu Copilot. |
| **Remove saved key** drücken, während eine OpenAI-Konversation eine Nachricht oder einen eingereihten Eintrag hat | Abgelehnt. Ein Hinweisfenster zeigt `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.` und der Key bleibt. |

Bild-Chats zählen hier als OpenAI-Konversationen. In der Praxis lässt sich der Key
erst entfernen, wenn jede OpenAI- oder OpenAI-Image-Konversation mit einer
Nachricht gelöscht ist. Wenn du nur neue OpenAI-Chats verhindern willst, schalte
stattdessen den Schalter aus. Konversationen anderer Provider spielen keine Rolle.

<a id="base-url"></a>

## Ein anderer Endpunkt

Trag die Adresse eines beliebigen Endpunkts, der die OpenAI API spricht, in
**Base URL** ein, zum Beispiel `https://llm.example.com/v1`, und den Key, den
dieser Endpunkt erwartet, in **OpenAI API key**. Der Agent spricht mit ihm für
Konversationen, das Relay für die Modellerkennung und für Bilder. Speicherst du
wieder die Standardadresse, wird der gespeicherte Wert gelöscht.

Der Agent braucht ein Modell, das Tool-Aufrufe und Streaming unterstützt, mit
einem Kontextfenster von mindestens 128k Tokens für die besten Ergebnisse. Das ist
die Anforderung der Copilot CLI an jedes Bring-your-own-Key-Modell; OAR prüft es
nicht. Ein Bild-Chat braucht einen Endpunkt mit der Route zur Bilderzeugung und,
für Bearbeitungen, der Route zur Bildbearbeitung, und der ein Bildmodell auflistet.

<a id="agent"></a>

## OpenAI, der Agent

Wähl **OpenAI (BYOK)** als **Provider** in **New Chat**. Die Modellliste ist die
für deinen Key gespeicherte. <kbd>Neu in 0.9.24</kbd> [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models) (Modelle auswählen → OpenAI)
wählt, welche ihrer Modelle die Auswahlen anbieten. Die Konversation verhält sich dann wie eine
Copilot-Konversation: dasselbe Feld **Mode** (Modus), Queue, Nachsteuern, Rückfrage-Karten
und Datei-Tools. Siehe [Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29)
für den Dialog und [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) für die Modi.

Was daraus folgt, dass er auf der Copilot-Runtime läuft:

- **Derselbe Worker wie bei Copilot.** Jede Konversation läuft in einem
  Headless-Worker auf dem SDK, das mit der Copilot CLI kommt, und hat daher
  [Nachsteuern](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#sending), die [Task-Leiste für Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) und
  [Rückfrage-Karten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) wie Copilot; siehe
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#worker).
- **Das Modell ist festgelegt.** Nach der ersten Nachricht ist der Eingabebereich
  auf das Modell festgelegt, mit dem die Konversation begann, und der
  Sperrhinweis unter **Model** (Modell) in den Einstellungen des
  Eingabebereichs nennt es.
- **Der Reasoning-Effort hängt vom Modell ab.** Die Optionen für **Reasoning effort** (Reasoning-Effort)
  folgen dem Namen des Modells. Die erste Option ist vorausgewählt, außer du hast
  zuletzt eine andere genutzt.

  | Modellname beginnt mit | Optionen |
  |---|---|
  | `gpt-5`, `codex` | `none`, `low`, `medium`, `high`, `xhigh` |
  | `o1`, `o3`, `o4` | `low`, `medium`, `high` |
  | alles andere | `none` |

- **Wire-Format.** Modelle `gpt-5`, `codex-`, `o1`, `o1-`, `o3`, `o3-` und `o4-`
  nutzen die Responses API; andere nutzen Chat Completions. Das ist wichtig, wenn
  dein Endpunkt nur eines von beiden unterstützt.
- **Kein Plan-Verbrauch.** OpenAI-Turns haben keine Verbrauchszeile unter der
  Antwort und keinen Eintrag in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#openai) (Verbrauch prüfen); diese gibt es nur für Copilot. Kompaktierung, Neustarts und
  Fortsetzen funktionieren wie bei Copilot: siehe [Kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29) und
  [Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29).

<a id="image"></a>

## OpenAI Image, der Bild-Chat

Ein Bild-Chat dient dazu, Bilder aus einer Beschreibung zu erstellen und zu
überarbeiten. Es gibt keinen Agent: Das Relay sendet deine Nachricht an die Images
API und zeigt im Chat, was zurückkommt.

<a id="image-start"></a>

### Einen starten

1. Öffne **New Chat** und setz **Provider** auf **OpenAI Image (BYOK)**. Er
   erscheint neben **OpenAI (BYOK)**, sobald OpenAI aktiviert ist.
2. Wähl ein **Model**. Nur Bildmodelle werden aufgelistet: solche, deren Name mit
   `gpt-image-` oder `dall-e-` beginnt. Die Modellerkennung des Relays behält nur
   Namen, die mit `gpt-`, `chatgpt-`, `o1`, `o3`, `o4-`, `codex-` oder `openai/`
   beginnen, daher werden `gpt-image-*`-Modelle von deinem Endpunkt gefunden, ein
   `dall-e-*`-Modell nicht. Vor 0.9.43 erschien ein `dall-e-*`-Modell, wenn du
   seine ID als **OpenAI model ID** eintrugst. Ist kein Bildmodell aufgelistet,
   gibt es nichts zu wählen.
3. Setz **Quality** (Qualität) und **Size** (Größe).
4. Drück **Start chat** (Chat starten) und beschreib dann das Bild.

Ein Chat mit einem Modell, das kein Bildmodell ist, wird abgelehnt: `OpenAI image provider requires an
image model (received "model-name")`.

| Auswahl | Optionen | Standard |
|---|---|---|
| **Quality** | `auto`, `low`, `medium`, `high` | Die Option, die du zuletzt genutzt hast (sie teilt sich den Speicher mit **Reasoning effort**), sonst `auto` |
| **Size**, `gpt-image-*` und andere Bildmodelle | `auto`, `1024x1024`, `1536x1024`, `1024x1536` | Die zuletzt genutzte Größe, sonst `auto` |
| **Size**, `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` | Die zuletzt genutzte Größe, falls angeboten, sonst `1024x1024` |
| **Size**, `dall-e-2` | `256x256`, `512x512`, `1024x1024` | Die zuletzt genutzte Größe, falls angeboten, sonst `256x256` |

„Zuletzt genutzt“ wird pro Browser gespeichert. Im offenen Chat übernehmen von
da an die [Einstellungen](#image-composer) des Eingabebereichs, mit mehr
Größen, mehr Qualitätsstufen auf den neuesten Modellen und bis zu vier Bildern
pro Nachricht. Qualität und Größe werden auch in
[Eine Konversation starten](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#image) gesetzt.

<kbd>Neu in 0.9.43</kbd> Ein Agent, der einen Bild-Chat ohne Modell startet, bekommt das
Modell seiner eigenen Session, wenn dieses Modell Bilder macht; sonst entsteht
nichts, und die Ablehnung listet die angebotenen Bildmodelle. Vor 0.9.43 lief
ein solcher Chat auf dem ersten von `gpt-image-2.5-flare`, seinem datierten
Snapshot und `gpt-image-2`, das die Modellliste deines Keys hatte, sonst auf
dem ersten gelisteten `gpt-image-*`-Modell.

<a id="image-composer"></a>

### Der Eingabebereich eines Bild-Chats <kbd>Neu in 0.9.25</kbd>

Öffne **⚙** im Eingabebereich eines Bild-Chats. Neben **Mode** (Modus) und
**Model** (Modell) haben die [Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings)
die Bildfelder:

| Feld | Optionen | Was es festlegt |
|---|---|---|
| **Preset** | **None** (Keins), die fünf eingebauten, deine eigenen | Füllt die Felder darunter mit einer Auswahl, und **Save as preset…** (Als Preset speichern…) behält die Felder, wie sie sind. Siehe [Presets](#image-presets). |
| **Quality**, an der Stelle von **Effort** | `auto`, `low`, `medium`, `high`; dazu `xhigh` und `max` auf den Modellen `gpt-image-2.5` und `gpt-image-2.6` | Wie viel Arbeit in jedes Bild geht. |
| **Image size** (Bildgröße), an der Stelle von **Context window** (Kontextfenster) | Die Größen des Modells, und **Custom…** (Eigene…) auf `gpt-image-*`-Modellen | Die Größe jedes Bildes. |
| **Count** (Anzahl) | 1 bis 4 | Bilder pro Nachricht. Nicht angezeigt für `dall-e-3`, das eins erzeugt. |
| **Format** | **PNG**, **WebP**, **JPEG** | Der Dateityp, den OpenAI zurückschickt. Nur `gpt-image-*`-Modelle. |
| **Background** (Hintergrund) | **Auto** (Automatisch), **Transparent**, **Opaque** (Deckend) | Ob das Bild einen transparenten Hintergrund haben darf. **Transparent** braucht PNG oder WebP: Bei JPEG ist es ausgegraut, und die Wahl von JPEG setzt **Auto**. Nur `gpt-image-*`-Modelle. |

**Custom…** öffnet unter der Auswahl ein Feld mit dem Hinweis `2048x1152`. Gib
Breite und Höhe in Pixeln ein, verbunden durch ein `x`; das Feld prüft die Größe
beim Tippen und sagt, was falsch ist, etwa `Enter WIDTHxHEIGHT, e.g.
2048x1152`. Eine Nachricht mit einer Größe, die das Modell nicht nimmt, wird
nicht gesendet: Sie bleibt im Eingabebereich, und das Feld sagt warum.

Was jede Modellfamilie nimmt, im Eingabebereich und von Agents gleichermaßen:

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| Größe | `auto`, oder jede Breite × Höhe mit beiden Kanten als Vielfachen von 16, der längeren Kante höchstens 3840, insgesamt höchstens 3840 × 2160 Pixeln und einem Seitenverhältnis zwischen 1:3 und 3:1. `gpt-image-2` und die späteren 2.x-Modelle nehmen mindestens 655.360 Pixel, etwa 1024x640 | `1024x1024`, `1792x1024`, `1024x1792` | `256x256`, `512x512`, `1024x1024` |
| Qualität | `auto`, `low`, `medium`, `high`; `xhigh` und `max` auf den 2.5- und 2.6-Modellen | `standard`, `hd` | `standard` |
| Bilder pro Nachricht | 1 bis 4 | 1 | 1 bis 4 |
| Format und Hintergrund | PNG, WebP oder JPEG; auto, transparent mit PNG oder WebP, oder opaque | keins | keins |

Auf einem `dall-e-*`-Modell sendet `auto` als Größe oder Qualität nichts, also
gilt der eigene Standard von OpenAI.

Dieser Browser merkt sich Größe, Anzahl, Format, Hintergrund und Preset pro
Chat, sodass ein Chat mit dem öffnet, was du zuletzt darin genutzt hast. Die
Qualität wird mit dem Chat selbst gespeichert.

<a id="image-presets"></a>

### Presets <kbd>Neu in 0.9.25</kbd>

Ein Preset ist ein benannter Satz von Bildoptionen. Fünf sind eingebaut:

| Preset | Größe | Qualität | Format und Hintergrund |
|---|---|---|---|
| **Draft square** (Entwurf quadratisch) | `1024x1024` | `low` | |
| **Photo landscape** (Foto quer) | `1536x1024` | `medium` | |
| **Portrait** (Hochformat) | `1024x1536` | `medium` | |
| **Wallpaper 4K** (Hintergrundbild 4K) | `3840x2160` | `high` | |
| **Sticker** | `1024x1024` | `medium` | PNG, transparenter Hintergrund |

Wählst du eins unter **Preset**, setzt es die Felder, die es nennt, und eine
Notiz unter der Auswahl sagt, was es gesetzt hat. Ein Feld, das das Modell des
Chats nicht nimmt, behält seinen Wert, und die Notiz nennt es: `Not for
dall-e-3: size 3840x2160. Those fields keep what they show.` Was du nach der
Wahl eines Presets änderst, gewinnt darüber.

**Save as preset…** fragt nach einem Namen und speichert Größe, Qualität,
Anzahl, Format und Hintergrund, wie die Felder sie zeigen. Ein Name, den du
schon benutzt hast, fragt zuerst: `A preset "Name" exists. Replace it with the
options shown now?`

- Höchstens 30 eigene Presets, mit Namen von bis zu 40 Zeichen.
- Ein Name darf nicht der eines eingebauten sein, in keiner Schreibweise, und
  keine Steuer- oder unsichtbaren Zeichen enthalten.
- Deine Presets liegen auf dem Relay, also bietet jeder Browser und jeder
  Bild-Chat sie an, und Agents können sie nennen.
- Lösch sie unter [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#openai)
  (Einstellungen → Provider → OpenAI), in der Liste **Image presets**
  (Bild-Presets), mit **Delete** (Löschen) neben jedem. Die eingebauten tragen
  das Etikett *built-in* (eingebaut) und lassen sich nicht löschen.

Eine Nachricht behält die Optionen, mit denen sie gesendet wurde: Ein Preset,
das später geändert oder gelöscht wird, ändert keine Nachricht, die noch in der
Warteschlange wartet.

<a id="image-progress"></a>

### Während das Bild entsteht <kbd>Neu in 0.9.25</kbd>

Die Sprechblase der Antwort zeigt das Bild kommen:

1. **Making the image** (Das Bild wird erstellt), ein Timer (`0:12`) und eine
   Zeile mit Größe, Qualität, Anzahl und Modell, etwa `1536x1024 · high · 2
   images · gpt-image-2.5-flare`. Darunter eine Kachel pro Bild, in der Form der
   verlangten Größe, sodass sich nichts verschiebt, wenn das Bild ankommt.
2. Zwei Vorschauen pro Bild, so wie OpenAI sie streamt. Jede nimmt in ihrer
   Kachel den Platz der vorigen ein. `dall-e-*`-Modelle senden keine Vorschauen.
3. Die fertigen Bilder, als Antwort.

Scheitert der erste Versuch und beginnt ein zweiter, steht *trying again*
(neuer Versuch) neben dem Timer, und die Kacheln fangen von vorn an.

Vorschauen sind nur für deine offenen Browser. Sie gehören nicht zum
Verlauf, nicht zu einer [geteilten Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29), nicht
zur [Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery) und nicht zu dem, was
Agents lesen, und ihre Dateien werden gelöscht, wenn der Turn endet, ob er
gelang oder nicht.

<a id="image-edit"></a>

### Bearbeiten und Folgenachrichten

Eine neue Nachricht ergibt ein neues Bild. Um ein vorhandenes zu überarbeiten,
nutz **Edit
this image** (Dieses Bild bearbeiten) darunter:

1. Drück **Edit this image** unter dem Bild. Ein Chip über dem Eingabebereich zeigt
   *Editing* (Bearbeiten) und den Namen des Bildes, mit einem Button zum Abbrechen, und die
   Eingabe fragt `Describe how to edit this image…`.
2. Tipp ein, was sich ändern soll, und sende. Das Relay sendet genau dieses Bild
   und deinen Text an die Bearbeitungsroute der Images API, und das neue Bild
   erscheint als Antwort.
3. Das neue Bild hat ebenfalls **Edit this image** und einen Link **Edited from
   previous image** (Aus dem vorigen Bild bearbeitet), der zu dem Bild zurückspringt, aus dem es entstand.

Weil die Bearbeitung von dem Bild ausgeht, unter dem du den Button gedrückt hast,
kannst du verzweigen: ein älteres Bild erneut bearbeiten, ohne dass die späteren
mitkommen. Der Chip verschwindet, nachdem die Nachricht gesendet ist.

Du kannst in einem Bild-Chat auch eigene [Bilder anhängen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#attachments).
<kbd>Neu in 0.9.25</kbd> Alle gehen in die Bearbeitung, in der Reihenfolge, in der du sie
angehängt hast, das erste als Grundlage; vor 0.9.25 wurde nur das erste
verwendet. Auch das Format und der Hintergrund, die du gesetzt hast, gehen an
OpenAI.

Vor 0.9.28 ließ sich **Edit this image** mit *Generated-image continuity*
(Kontinuität generierter Bilder) in [**Settings → Features**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#features)
(Einstellungen → Funktionen) ausschalten. Dieser Schalter ist weg, und der
Button ist immer da.

<a id="image-storage"></a>

### Wo die Bilder liegen

Das Relay speichert jedes erzeugte Bild als Datei auf dem Host, im
Session-State-Ordner der Copilot CLI (`~/.copilot/session-state` oder der Ordner,
den `COPILOT_SESSION_STATE_DIR` nennt), unter der Konversation. Von dort zeigt es
sie im Chat, und ein [geteilter Nur-Lese-Link](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) zeigt sie ebenfalls. Sie bleiben, solange die
Konversation besteht; das Löschen der Konversation löscht ihre Bilder.
<kbd>Neu in 0.9.25</kbd> Die Vorschauen eines laufenden Turns liegen daneben, in einem
Ordner `partials`, bis der Turn endet. Die Bilder erscheinen auch in der
[Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery), markiert mit ✨.

<a id="image-failures"></a>

### Wenn eine Anfrage scheitert <kbd>Neu in 0.9.25</kbd>

Eine Nachricht kostet höchstens zwei Anfragen an OpenAI.

- **Zeit.** OpenAI bekommt 3 Minuten für ein neues Bild und 5 Minuten für eine
  Bearbeitung, den Stream der Vorschauen eingeschlossen. Die beiden Grenzen sind
  [`openaiImageGenerateTimeoutMs` und `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29#turns)
  in `config.json`.
- **Noch einmal versucht.** Ein Timeout, ein Serverfehler oder eine Verbindung
  oder ein Stream von Vorschauen, die abbrechen, wird ein zweites Mal versucht.
  Scheitert auch das, endet der Turn mit einer Notiz, die sagt, ob die Anfrage
  berechnet worden sein könnte, etwa `OpenAI did not answer within 180 s (tried
  twice); the request may have been billed; retry the message.`
- **Nicht noch einmal versucht.** Eine Ablehnung von OpenAI, darunter ein
  Rate-Limit oder ein aufgebrauchtes Kontingent, beendet den Turn sofort mit der
  Meldung von OpenAI: `OpenAI refused the image request (400): …`. Eine
  Ausnahme: Ein OpenAI-kompatibler Endpunkt, der die Stream-Felder ablehnt,
  bekommt die Anfrage noch einmal ohne sie, und das ist die zweite Anfrage.
- **Beide könnten berechnet sein.** Klappt der zweite Versuch nach einem
  ersten, der OpenAI erreicht haben könnte, sagt die Antwort es nach ihrer
  Zeile: `Note: OpenAI did not answer the first try within 180 s; it was sent
  once more and the first try may have been billed as well.` Auch ein nicht erreichbarer Endpunkt wird noch
  einmal versucht; war OpenAI gar nicht erreichbar, gibt es keine solche Notiz: `OpenAI could not be reached;
  nothing was billed; retry the message.`
- **Nie wieder in die Warteschlange.** Ein Bild-Turn, dessen Anfrage
  rausgegangen ist, kommt nicht zurück in die Warteschlange, und ein
  Relay-Neustart während des Aufrufs beendet ihn mit einer Notiz „may have been
  billed“. Vor 0.9.25 kam ein gescheiterter Bild-Turn bis zu fünfmal zurück in
  die Warteschlange, jedes Mal eine neue Anfrage, und endete als „Relay timeout
  after 5 attempts“.

<a id="image-not"></a>

### Was ein Bild-Chat nicht hat

Die Anfrage besteht nur aus deinem Text und, bei einer Bearbeitung, den Bildern.
Daher gibt es keinen Arbeitsordner zum Lesen oder Schreiben, keine Tools, keine
Rückfragen von einem Agent, kein Nachsteuern eines laufenden Turns, keine
Hintergrund-Tasks und keine Kompaktierung. Das Feld **Mode** wird noch
angezeigt, hat aber keine Wirkung; siehe
[Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#openai-image). Auf dem Relay-Host läuft
außer der Anfrage nichts.

<a id="image-agents"></a>

### Agents in Bild-Chats <kbd>Neu in 0.9.25</kbd>

Ein Agent in einer anderen Session, auf diesem Relay oder einem gekoppelten,
kann mit dem `relay_tool` einen Bild-Chat starten und ihm Prompts geben, mit
Größe, Qualität, Anzahl, Format, Hintergrund oder einem Preset für jeden Turn
und mit Bildern aus den Dateien des Relays zum Bearbeiten. Seine Turns kosten
und zählen zum [Tageslimit](#daily-cap) wie deine. Siehe
[Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#images) und die
[Referenz zum `relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#images).

<a id="costs"></a>

## Kosten

Beide Provider rechnen über dein OpenAI-Konto ab oder über das Konto, zu dem dein
Endpunkt gehört. Den OpenAI-Agent misst OAR nicht: Seine Turns haben keine
Kostenzeile, und ihre Tokens stehen auf dem Tab **Copilot** von
[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#tokens) (Verbrauch prüfen). Behalte
diese Ausgaben im Dashboard deines Providers im Blick. Ein Agent-Turn kann viele
Modellanfragen stellen, weil jeder Tool-Schritt ein weiterer Roundtrip ist.

<a id="image-costs"></a>

### Was Bild-Turns kosten <kbd>Neu in 0.9.25</kbd>

Das Relay bepreist jeden Versuch eines Bild-Turns, wenn er endet, nach dem
Verbrauch, den OpenAI meldet, und den veröffentlichten Preisen von OpenAI für
dieses Modell, die OAR in einer eigenen Tabelle führt. Du siehst es an drei
Stellen:

- **Die Antwortzeile** endet mit den Kosten:
  `2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`. Sie hängt
  *(estimate)* an, wenn ein Teil davon geschätzt ist, und *(price unknown,
  estimated)* für ein Modell, das die Tabelle nicht kennt. Ab 80 % des
  [Tageslimits](#daily-cap) nennt sie auch die heutigen Ausgaben: `· today USD
  4.10 of 5.00 (82 %)`.
- **Das Menü `︙` der Konversation** hat eine Zeile mit dem, was die Bilder
  des Chats gekostet haben: `OpenAI images: USD 0.84 in this chat (4 images)`.
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#openai-images)** hat einen Tab
  **OpenAI images** (OpenAI-Bilder) mit heute, diesem Monat und dem Limit.

Wo OpenAI für einen Versuch keinen Verbrauch meldet, der trotzdem berechnet
worden sein könnte (ein Timeout, ein Serverfehler, eine abgebrochene Verbindung
oder ein abgebrochener Stream), bucht das Relay eine Schätzung aus Modell, Größe
und Qualität: die Ausgabe des Bildes, 100 Ausgabe-Tokens für jede angekommene
Vorschau und einen Zuschlag für die Eingabe, 500 Tokens für den Prompt und
4.000 für jedes angehängte Bild, da OpenAI keine Eingabezahlen veröffentlicht.
Ein Modell, das die Tabelle nicht kennt, wird zum teuersten Preis gebucht, den
die Tabelle für diese Größe und Qualität hat. Das sind die Zahlen von OAR, nicht
die Rechnung von OpenAI: Die Verbrauchsseite von OpenAI hat jede Anfrage auf dem
Key.

<a id="daily-cap"></a>

### Das Tageslimit <kbd>Neu in 0.9.25</kbd>

Das Relay stoppt Bild-Turns, sobald sie an einem Tag **USD 5** gekostet haben,
außer du änderst das Limit unter [**Settings → Providers → OpenAI → Daily image
cap (USD)**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#openai) (Einstellungen → Provider →
OpenAI → Tageslimit für Bilder, USD). `0` heißt kein Limit; <kbd>Neu in 0.9.46</kbd>
jedes andere Limit beträgt mindestens USD 0,01 (ein kleineres wurde vorher auf
0 gerundet, also kein Limit). Der Tag ist der lokale Tag des Relays, und er
beginnt um Mitternacht neu. <kbd>Neu in 0.9.46</kbd> Die
[Audio-Schritte](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#audio) einer Pipeline haben ein eigenes
Limit, **Daily audio cap (USD)** (Tageslimit für Audio, USD), standardmäßig
USD 2, das genauso funktioniert.

- **Vor jeder Anfrage** addiert das Relay die Schätzung dieser Anfrage zu dem,
  was heute schon gekostet hat, Schätzungen und noch laufende Anfragen
  eingeschlossen. Würde die Summe das Limit überschreiten, wird die Anfrage
  nicht gesendet, und der Turn endet mit einer Notiz wie `Today's estimated
  OpenAI image spend on this relay, USD 4.95, and this turn's estimate, USD
  0.17, would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.`,
  mit einem Button **OpenAI image cap** (OpenAI-Bildlimit), der die Einstellung
  öffnet.
- **Sobald das Limit erreicht ist**, wird eine neue Nachricht an ein Bildmodell
  abgelehnt, bevor sie in die Warteschlange kommt, von dir wie von Agents, und
  sie sagt `Nothing was sent.` Ein Turn, der schon läuft, läuft zu Ende. Chats
  auf anderen Modellen sind nie betroffen.
- **Warnungen.** Ab 80 % des Limits zeigt ein Bild-Chat die heutigen Ausgaben
  über dem Eingabebereich, `Today's OpenAI image spend: USD 4.10 of 5.00`,
  bernsteinfarben; am Limit wird es rot: `Daily image cap reached: image turns are
  refused until tomorrow (relay time) or until you allow more today in Settings
  → Providers → OpenAI`.
- **Für heute erlauben.** Unter dem Feld für das Limit, unter seinem Hilfetext und den heutigen Ausgaben, lässt **Allow past the cap for
  today** (Heute über das Limit hinaus erlauben), nach Erreichen des Limits
  **Allow for today** (Für heute erlauben), Bild-Turns bis Mitternacht
  Relay-Zeit laufen. **Stop allowing** (Nicht mehr erlauben) nimmt es zurück.
  Das kannst nur du, in den Einstellungen: weder ein Agent noch ein gekoppeltes
  Relay.

<a id="compare"></a>

## Im Vergleich

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| Was läuft | Die Copilot-Runtime, mit deinem Key | Das Relay, das die Images API aufruft |
| Braucht die Copilot CLI | Installiert und einmal ausgeführt | Installiert und einmal ausgeführt |
| Antwort | Text, Code, Tool-Aktivität | 1 bis 4 Bilder pro Nachricht, mit einer Kostenzeile |
| Modelle | Die erkannten Chat-Modelle | `gpt-image-*` und `dall-e-*` |
| Auswahlen in New Chat | **Reasoning effort** | **Quality** und **Size** |
| Einstellungen im Eingabebereich | **Effort** | **Preset**, **Quality**, **Image size**, **Count**, **Format**, **Background** |
| Tools, Arbeitsordner, Relay-Modi | Ja | Nein: Das Feld **Mode** hat keine Wirkung. |
| Nachsteuern, Hintergrund-Tasks, Rückfrage-Karten | Ja | Nein |
| Folgenachricht | Die Konversation geht weiter | **Edit this image** oder angehängte Bilder |
| Ausgaben | Von OAR nicht gemessen | Pro Turn bepreist, mit einem [Tageslimit](#daily-cap) |

<a id="troubleshooting"></a>

## Wenn es nicht funktioniert

| Du siehst | Ursache und Lösung |
|---|---|
| OpenAI (BYOK) und OpenAI Image (BYOK) fehlen unter **Provider** | Kein Key gespeichert, oder der Schalter zum Aktivieren ist aus. Öffne **Settings → Providers → OpenAI**. |
| `OpenAI API key is not configured` beim Starten eines Chats | Kein Key gespeichert. Speichere erneut einen. |
| `Save an OpenAI API key before enabling OpenAI.` | Du hast den Schalter ohne gespeicherten Key eingeschaltet. Gib einen Key ein und drück **Save OpenAI settings**. |
| Ein Hinweis nach dem Speichern, dass die Modellerkennung fehlschlug, etwa `OpenAI model discovery failed (401)` | Der Endpunkt hat den Key abgelehnt, oder die Basis-URL ist falsch. Die Einstellungen sind gespeichert; korrigiere Key oder URL und speichere erneut. |
| `OpenAI model "name" is not available` | Das Modell ist nicht in der gespeicherten Liste. Prüf die Modellliste des Endpunkts, oder drück **Refresh** (Aktualisieren) in [**Select Models**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models). |
| Ein Bild-Chat hat kein Modell zur Auswahl | Der Endpunkt listet kein `gpt-image-*`- oder `dall-e-*`-Modell. |
| `Name a model: … No session was created.` | <kbd>Neu in 0.9.43</kbd> Ein Agent hat einen Bild-Chat ohne Modell gestartet, und das Modell seiner eigenen Session macht keine Bilder. Nenn eines der Bildmodelle, die die Ablehnung listet, oder schalte eins an in [**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models). |
| `OpenAI refused the image request (401): …` oder ein anderer Status | Der Endpunkt hat die Anfrage abgelehnt. Die Meldung von OpenAI folgt auf den Status. Ein falscher Key, kein Zugriff auf dieses Modell oder eine abgelehnte Größe oder Qualität sind die üblichen Ursachen. |
| `OpenAI could not be reached; nothing was billed; retry the message.` | Das Relay konnte den Endpunkt nicht erreichen. Prüf die Basis-URL und das Netzwerk des Hosts. |
| Eine Antwort, die mit `the request may have been billed; retry the message.` endet, etwa `OpenAI did not answer within 180 s (tried twice); …` | OpenAI hat nicht rechtzeitig geantwortet, mit einem Serverfehler geantwortet, oder die Verbindung brach ab, oder das Relay startete während des Aufrufs neu. Das Relay versucht es höchstens zweimal, nie ein drittes Mal: Versuch es nur erneut, wenn die Kosten in Ordnung sind. Ein langsamer Endpunkt bekommt mehr Zeit mit [`openaiImageGenerateTimeoutMs` und `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29#turns), bis zu 5 Minuten. Siehe [Wenn eine Anfrage scheitert](#image-failures). |
| Eine rote Zeile unter **Custom…**, und die Nachricht bleibt im Eingabebereich | Die Größe nimmt das Modell nicht. Siehe die Tabelle in [Der Eingabebereich](#image-composer). |
| `Not for <model>: …` unter **Preset** | Das Preset nennt ein Feld, das dieses Modell nicht nimmt; das Feld behält seinen Wert. |
| *Daily image cap reached* (Tageslimit für Bilder erreicht) über dem Eingabebereich, eine Antwort, die mit `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.` endet, oder ein abgelehnter Send eines Agents mit `OPENAI_IMAGE_DAILY_CAP_REACHED` | Die heutigen Bildausgaben haben das [Tageslimit](#daily-cap) erreicht. Drück **OpenAI image cap** an der gescheiterten Antwort oder öffne **Settings → Providers → OpenAI**: Erhöh **Daily image cap (USD)** oder drück **Allow for today**. Das Limit beginnt um Mitternacht Relay-Zeit neu. |
| Ein Copilot-Chat auf einem `gpt-image-*`-Modell wird abgelehnt: `"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>Neu in 0.9.25</kbd> Die Copilot-Runtime kann keine Bilder erzeugen. Die Modellliste von Copilot lässt diese Modelle weg; starte einen OpenAI-Image-Chat. |
| Eine Bearbeitung sagt `The parent generated image is unavailable` | Die Datei des Bildes ist nicht mehr auf dem Host. Fang mit einem neuen Bild an. |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | Siehe [Ausschalten oder den Key entfernen](#off). |
| Der OpenAI-Agent startet nicht | Prüf, ob die Copilot CLI auf dem Host installiert ist (siehe [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install)) und ob das Modell zum Endpunkt passt, einschließlich des oben genannten Wire-Formats. |
| Ein Chat schlägt mit *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* fehl | <kbd>Neu in 0.9.28</kbd> Das Relay hat keine Runtime der Copilot CLI gefunden, die auch Chats mit OpenAI und OpenAI Image brauchen. Installiere die CLI über **Settings → Providers → Copilot**, oder installiere sie selbst und führ einmal `copilot --version` aus, dann sende erneut. Siehe [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install). |

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/providers/openai/">oar.sh/de/docs/providers/openai/</a>. Änderungen hier werden überschrieben.</sub>
