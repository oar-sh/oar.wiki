<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-composer) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%85%A5%E5%8A%9B%E6%AC%84-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%93%E5%85%A5%E5%8C%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%BC%B8%E5%85%A5%E5%8D%80-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Eingabebereich ist das Feld unten in einer Konversation. Darin schreibst
du die nächste Nachricht, wählst, wie der Agent sie behandeln soll, hängst
Dateien an und sendest. Was du getippt, aber nicht gesendet hast, bleibt als
Entwurf auf dem Relay erhalten, sodass es noch da ist, wenn du die Seite neu
lädst oder die Konversation auf einem anderen Gerät öffnest.

<a id="controls"></a>

## Die Bedienelemente

<kbd>Neu in 0.9.21</kbd> Eine schmale Zeile über dem Textfeld trägt die Bedienelemente,
und **Send** (Senden) steht neben dem Textfeld:

| Bedienelement | Was es tut |
|---|---|
| **⚙**, Tooltip **Chat settings** (Chat-Einstellungen) | Öffnet die [Chat-Einstellungen](#settings): Modus, Modell, Reasoning-Effort, Kontextfenster und Abrechnung. |
| Die Beschriftung | Sagt, womit die nächste Nachricht läuft, als Modell · Reasoning-Effort · Modus, zum Beispiel `🔒 Opus 5.5 · high · Auto`. **🔒** erscheint, solange der Chat auf die Modelle seines Providers festgelegt ist, **Auto** steht für den Modus **Autopilot**, und das Kontextfenster kommt am Ende hinzu, wenn es nicht der Standard des Modells ist. Ein Tippen öffnet die Einstellungen an der Stelle, auf die du getippt hast. |
| **Code** oder **API** am Ende der Beschriftung | <kbd>Neu in 0.9.42</kbd> Die Abrechnung eines Claude-Chats als Wort: **Code** (orange) beim Claude-Abo, **API** (gelb) bei einem API-Key. Sichtbar, solange [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing) mit einem gespeicherten Key an ist. Ein Tippen auf das Wort öffnet die Einstellungen bei **Billing** (Abrechnung). Vor 0.9.42 war es eine Plakette neben der Beschriftung, **Subscription** (Abo) oder **API key** (API-Key). |
| **🧰 N off** (N aus) | <kbd>Neu in 0.9.46</kbd> Sichtbar, solange N Tools der Session ausgeschaltet sind. Ein Tippen öffnet den Dialog 🧠 auf seinem Tab [🧰 Tools](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#tools). |
| Der Task-Chip | <kbd>Neu in 0.9.42</kbd> Ein Chip in der Zeile der Beschriftung, der die [Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) zusammenfasst, etwa **2 finished**. Ein Tippen öffnet die [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) über dem Eingabebereich. |
| 📁, **Browse files** (Dateien durchsuchen) | Öffnet den [Dateibrowser](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29). Auf dem Handy ist es 🗂️, mit dem Tooltip **Open file explorer** (Datei-Explorer öffnen). |
| 📎, **Attach file** (Datei anhängen) | Öffnet die Dateiauswahl deines Geräts. Siehe [Anhänge](#attachments). |
| 🙂, Tooltip **Emoji picker (Tip: Win + .)** (Emoji-Auswahl, Tipp: Win + .) | Öffnet ein Raster mit 24 Emoji. Ein Klick fügt eines an der Cursorposition ein und schließt das Raster. Der Button zeigt danach das zuletzt verwendete; der Browser merkt es sich. Nicht auf dem Handy. |
| Textfeld | Wächst mit dem, was du tippst, bis zu einer Grenze, und scrollt dann. |
| **Send** | Sendet die Nachricht. Die Beschriftung ändert sich, während ein Turn läuft, siehe [Senden](#sending). |

Vor 0.9.21 waren Modus, Modell, Reasoning-Effort und Kontextfenster
Dropdowns im Eingabebereich selbst, und der Abrechnungsschalter saß darunter.

Über dem Textfeld zeigt der Eingabebereich die Chips angehängter Dateien, einen
Hinweis, wenn ein Modell womöglich keine Bilder lesen kann, und die Task-Leiste,
die unter [Hintergrund-Tasks](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29) beschrieben ist, sobald du sie öffnest.
<kbd>Neu in 0.9.42</kbd> Die Zeile, die die Hintergrund-Tasks über dem Eingabebereich
zusammenfasste, ist weg; ihre Zusammenfassung ist der Task-Chip in der Zeile
der Beschriftung.
Ein quer gehaltenes Handy klappt die Zeile mit der Beschriftung weg, während
du tippst; siehe
[Ein quer gehaltenes Handy](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#phone-landscape).

<a id="settings"></a>

## Chat-Einstellungen <kbd>Neu in 0.9.21</kbd>

**⚙** oder ein Tippen auf die Beschriftung oder ihr Abrechnungswort öffnet
**Chat settings**. Auf dem Desktop öffnen sie sich als kleines Fenster über der
Zeile, auf dem Handy als Blatt, das vom unteren Bildschirmrand hereinfährt.
**✕**, Escape, ein Tippen außerhalb oder die Zurück-Taste schließt sie.

| Feld | Was es einstellt |
|---|---|
| **Mode** (Modus) | Der Relay-Modus der nächsten Nachricht: **Agent**, **Ask**, **Plan** oder **Autopilot**. Siehe [Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29). |
| **Model** (Modell) | Das Modell der nächsten Nachricht. Es bietet nur die Modelle des Providers der Konversation an, und der Hinweis darunter sagt das. Siehe [Modelle und Reasoning](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29). |
| **Effort** (Reasoning-Effort) | Wie gründlich das Modell über die nächste Nachricht nachdenkt. Es zeigt **Unavailable** (Nicht verfügbar) und ist ausgegraut, wenn das Modell keine solche Einstellung hat. |
| **Context window** (Kontextfenster) | Die [Kontextgröße](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29) des Modells, wo es mehr als eine anbietet. |
| **Billing** | Der Schalter `Subscription \| API key` eines Claude-Chats, solange Claude API mit einem gespeicherten Key an ist. Siehe [Einen Chat umstellen](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#switch-billing). |
| **🧠 Context usage** (Kontextnutzung) | Öffnet das Fenster [*Context usage*](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog). |

Die Werte gelten für die nächste Nachricht, nicht für die Konversation. Ein
Bild-Chat zeigt **Quality** (Qualität) und **Image size** (Bildgröße) anstelle
von **Effort** und **Context window**, und <kbd>Neu in 0.9.25</kbd> dazu **Preset**,
**Count** (Anzahl), **Format** und **Background** (Hintergrund), wo das Modell sie nimmt; siehe [Der
Eingabebereich eines Bild-Chats](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-composer). Eine
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29)-Konversation hat keinen Modus,
kein Kontextfenster und keinen Reasoning-Effort, deshalb zeigen ihre
Einstellungen nur **Model** und ihre Beschriftung nur das Modell.

<a id="usage-warning"></a>

## Die Claude-Verbrauchswarnung <kbd>Neu in 0.9.21</kbd>

Nahe an einem Claude-Nutzungslimit zeigt eine Claude-Konversation eine kurze
Zeile über dem Eingabebereich, zum Beispiel:

```text
⚠ Claude 94 % weekly · resets Tue 04:00
```

Ein Tippen darauf oder der Mauszeiger darüber zeigt den ganzen Satz. **✕**
blendet sie bis zur nächsten Meldung aus. Siehe
[Die Warnung vor dem Limit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29#warning).

<a id="sending"></a>

## Schreiben und Senden

**Ctrl+Enter** (**Cmd+Enter** auf dem Mac) sendet die Nachricht. Ein einfaches
**Enter** sendet nicht: Es beginnt eine neue Zeile, ebenso **Shift+Enter**. Das
lässt sich nicht ändern. Auf dem Handy fügt die Enter-Taste der
Bildschirmtastatur eine Zeile ein, und du tippst auf **Send**.

Nach dem Senden auf einem schmalen Bildschirm (680 Pixel oder weniger) gibt der Eingabebereich die Tastatur frei. Auf dem Desktop
behält er den Fokus.

Was auf dem Senden-Button steht, hängt vom Zustand der Konversation ab:

| Zustand | Button | Tooltip |
|---|---|---|
| Es läuft kein Turn | **Send** | **Send message** (Nachricht senden) |
| Ein Turn läuft, du hast etwas getippt, und der Provider nimmt eine Nachricht in einen laufenden Turn auf | **Steer** (Nachsteuern) | **Steer message into the running turn** (Nachricht in den laufenden Turn einsteuern) |
| Dasselbe bei einem Provider, der das nicht kann, oder während der Turn auf eine Rückfrage wartet oder kompaktiert | **Queue** (Einreihen) | **Queue message behind current turn** (Nachricht hinter dem laufenden Turn einreihen) oder der Grund, warum die Nachricht wartet |
| Ein Turn läuft, und der Eingabebereich ist leer | **Send**, deaktiviert | **Type a message to send** (Nachricht eingeben und senden) |
| Anhänge werden noch hochgeladen | deaktiviert | **Waiting for attachments to finish uploading** (Warte, bis die Anhänge hochgeladen sind) |
| Die Konversation ist archiviert | deaktiviert | **This conversation is archived. Unarchive it to continue.** (Diese Konversation ist archiviert. Hol sie aus dem Archiv, um weiterzumachen.) |
| <kbd>Neu in 0.9.30</kbd> Ein Copilot-Chat, während Copilot ausgeschaltet ist | **Copilot settings** (Copilot-Einstellungen), öffnet Settings → Providers → Copilot | **Copilot is switched off on this relay. Switch it on in Settings → Providers → Copilot to continue this chat.** (Copilot ist auf diesem Relay ausgeschaltet. Schalte es unter Settings → Providers → Copilot ein, um diesen Chat fortzusetzen.) |
| <kbd>Neu in 0.9.30</kbd> Kein Chat ist offen, während Copilot ausgeschaltet ist | **New chat** (Neuer Chat), öffnet [New Chat](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29) | **Start a chat with + New Chat: it asks for the provider and the model.** (Starte einen Chat mit + New Chat: Der Dialog fragt nach Provider und Modell.) |

Was eine nachgesteuerte oder eingereihte Nachricht bewirkt, steht unter
[Während ein Turn läuft](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#sending). Welche
Provider nachsteuern können, steht in der Tabelle unter
[Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29#matrix).

Die Nachricht ist der Text des Felds mit seinen Zeilenumbrüchen, ohne Leerraum am Anfang oder Ende.

<a id="slash"></a>

## Slash-Befehle

Eine Nachricht, die mit `/` beginnt, kann ein Befehl sein, den OAR selbst
ausführt, ohne den Agent zu fragen. OAR hat zwei:

| Befehl | Was er tut |
|---|---|
| `/compact` | Macht in einer frischen Konversation weiter, die mit einer Zusammenfassung beginnt, auf demselben Provider und Modell. Siehe [Eine Konversation kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29#manual). |
| `/preview <port\|dir> [label]` | Veröffentlicht einen laufenden Dev-Server oder einen Ordner auf dem Preview-Host. `/preview list` listet die laufenden Previews auf, und `/preview close <token>` schließt eine. Siehe [Was du siehst](https://github.com/oar-sh/oar/wiki/preview-%28DE%29#what-you-see). |

Tippst du `/` als erstes Zeichen, öffnet sich ein Menü dieser Befehle mit je
einer kurzen Beschreibung. Tipp weiter, um es einzugrenzen. Nach `/preview `
bietet das Menü `list`, `close` und einen Hinweis zu jeder der beiden Formen
an; nach `/preview close ` listet es die laufenden Previews auf, die dieser
Konversation zuerst. Das Menü ergänzt nur am Anfang einer Nachricht: Ein `/`
an anderer Stelle ist nur ein Zeichen, ebenso eines in einer späteren Zeile.

Tasten im Menü:

| Taste | Bewirkt |
|---|---|
| Up / Down | Bewegt die Markierung. Anfangs ist nichts markiert. |
| Tab | Übernimmt die markierte Zeile oder die oberste. |
| Enter | Übernimmt die Zeile nur, wenn du mit den Pfeiltasten zu ihr gegangen bist. Sonst ist es wie gewohnt eine neue Zeile. |
| Ctrl+Enter / Cmd+Enter | Sendet weiterhin. |
| Escape | Schließt das Menü. |

`/compact` läuft nur, wenn es die ganze Nachricht ist und nichts angehängt ist.
`/preview` läuft, wenn nichts angehängt ist. Mit Text nach `/compact` oder mit
einem Anhang geht die Nachricht als gewöhnlicher Text an den Agent.

<a id="unknown-command"></a>

### Ein unbekannter Befehl

Eine Nachricht, die mit `/` beginnt, aber keiner von OARs Befehlen ist, ist
wahrscheinlich ein Tippfehler, und sie zu senden würde den Agent einen Turn
kosten. OAR hält eine solche einzeilige Nachricht deshalb einmal zurück und
zeigt einen Hinweis:

```text
Unknown command /compcat — press send again to send as text.
```

Sendest du denselben Text innerhalb von 8 Sekunden noch einmal, geht er als
Text an den Agent. Die Prüfung gilt nicht für Nachrichten mit mehreren Zeilen
oder mit Anhängen.

OAR führt die eigenen Slash-Befehle eines Providers nicht aus und listet sie
nicht im Menü auf. Ihr Text geht nach dem Zurückhalten oben wie jede andere
Nachricht an den Agent.

<a id="mentions"></a>

## Erwähnungen

Tippst du `@` am Anfang eines Worts, öffnet sich ein Menü der Relays, mit denen
dieses Relay [gekoppelt](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#pairing) ist. Es listet die auf, deren Name oder Hostname mit dem beginnt, was du
getippt hast, mit einem Punkt, der zeigt, ob das Relay online ist. Wählst du
eines, schreibt das `@name ` in die Nachricht (`@host `, wenn der Name leer ist oder zwei Relays ihn teilen). Erst diese Erwähnung lässt den Agent der
Konversation dieses Relay nutzen. Siehe [Ein Relay durch Erwähnen freischalten](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#unlock).

Die Tasten sind die des Slash-Menüs: Up und Down zum Markieren, Tab
zum Übernehmen, Enter zum Übernehmen einer Zeile, zu der du gegangen bist,
Escape zum Schließen, und Ctrl/Cmd+Enter sendet weiterhin. Das Menü schließt
sich, wenn das Getippte zu keinem Relay passt, sodass `@file:` und anderer Text
nach einem `@` unberührt bleiben. `@` bietet sonst nichts an.

<a id="file-references"></a>

## Dateiverweise

Um den Agent auf eine Datei oder einen Ordner im Arbeitsordner hinzuweisen,
setz ein Verweis-Token in die Nachricht:

```text
Please look at `@file:src/app.js` and the tests in `@folder:tests`.
```

Du musst sie nicht tippen. Klick im [Dateibrowser](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#references) auf den Titel einer
geöffneten Dateivorschau, um ihr Token zu kopieren, oder auf den Button
**Copy `@folder`** (@folder kopieren) über der Ordnerliste, um das des offenen
Ordners zu kopieren. Beide kopieren das Token in Backticks; du fügst es in den
Eingabebereich ein. Pfade in einem Repository sind relativ zu diesem, und Pfade
auf einem Laufwerk behalten ihre volle Form, etwa `C:/projects/shop`.

Das Token bleibt als Text in der Nachricht, und der Agent öffnet die Datei
selbst. Zusätzlich hängt das Relay bei einem Token `@file:`, das ein Bild bis
1 MB nennt, das Bild an die Nachricht an, sodass ein Modell, das Bilder sehen
kann, seinen Inhalt bekommt. Ein größeres Bild bleibt ein einfacher Verweis.
Text und andere Dateien werden durch ein Token nie angehängt. Ein Token zählt
zur Grenze von sechs Anhängen.

<a id="attachments"></a>

## Anhänge

Häng Dateien mit dem Button 📎 an, durch Einfügen aus der Zwischenablage oder
indem du sie auf den Eingabebereich ziehst. Während du ziehst, zeigt der
Eingabebereich **Drop files to attach** (Dateien zum Anhängen ablegen). Ein
Einfügen, das eine Datei enthält, hängt sie an und verwirft mitgelieferten
Text; ein Einfügen mit reinem Text ist ein gewöhnliches Einfügen. Ein
eingefügtes Bild ohne echten Namen heißt `pasted-`, gefolgt von Datum und
Uhrzeit.

- **Typen.** Jede Datei. Eine Claude-Cloud-Konversation nimmt nur Bilder, siehe
  [Nach Provider](#by-provider).
- **Anzahl.** Bis zu 6 pro Nachricht. Kommen mehr, werden die ersten behalten,
  und ein Hinweis sagt, wie viele verworfen wurden: `Only 6 attachments allowed — 2 files were dropped.`
- **Größe.** Bis zu 64 MB pro Datei.
- **Upload.** Eine Datei wird hochgeladen, sobald du sie hinzufügst, nicht erst
  beim Senden. Der Chip zeigt einen Spinner, und **Send** wartet, bis jeder
  Upload fertig ist. Ein Chip mit ⟳ ist ein fehlgeschlagener Upload: Klick
  darauf, um es erneut zu versuchen.
- **Entfernen.** Klick auf das **×** eines Chips. Die Datei verlässt den
  Entwurf.
- **Wo sie liegen.** Uploads werden auf dem Relay gespeichert. Eine gesendete
  Datei bleibt bei ihrer Nachricht, bis die Konversation gelöscht wird. Eine
  Datei, auf die keine Nachricht und kein Entwurf verweist, wird entfernt,
  sobald sie älter als 24 Stunden ist. Siehe
  [Dateien und Ordner](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#retention).

Bilder werden vor dem Hochladen verkleinert, wo der Browser das kann. Ein Bild
über 2 MB (kein GIF, SVG oder APNG) wird erneut als JPEG gespeichert und
verkleinert, wenn seine längste Seite über 2560 Pixel liegt. Ist das Ergebnis
nicht kleiner, wird das Original verwendet. Ein Bild, das kein PNG, JPEG, GIF,
SVG oder APNG ist, etwa WebP, AVIF, HEIC oder BMP, wird in seiner Größe nach
JPEG umgewandelt, egal wie groß es ist. Kann ein Modell womöglich keine Bilder
lesen, sagt ein Hinweis über dem Feld, dass das Bild stattdessen als
Dateiverweis geht.

Tippst du auf einen Bild-Chip (er trägt ein 🖍️-Zeichen), öffnet er sich zum
Markieren, siehe [Medien](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29).

<a id="by-provider"></a>

### Nach Provider

Alle Provider nehmen Anhänge, unterscheiden sich aber darin, wie die Datei den
Agent erreicht. Außer bei Claude Cloud nennt der Nachrichtentext auch jeden
Anhang, mit seinem Pfad, wo es einen gibt.

| Provider | Bilder | Andere Dateien |
|---|---|---|
| GitHub Copilot und OpenAI | Inline bis 5 MB, darüber als Dateipfad | Als Dateianhang mit seinem Pfad |
| Claude | Inline bis 5 MB (JPEG, PNG, GIF, WebP), darüber oder bei anderen Bildtypen als Pfad | Als Pfad in der Nachricht |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Wie Claude bei einem Modell, das Bilder nimmt (DeepSeek Flash); als Pfad in der Nachricht bei einem, das keine nimmt (DeepSeek V4 Pro) | Als Pfad in der Nachricht |
| Claude Cloud | Inline, JPEG, PNG, GIF oder WebP bis 5 MB | Abgelehnt |
| Cursor | Inline bis 5 MB, darüber als Pfad | Als Pfad in der Nachricht |
| Grok | Als Pfad in der Nachricht | Als Pfad in der Nachricht |

Bei Claude Cloud lehnt der Eingabebereich alles andere schon beim Hinzufügen
ab, mit einem Hinweis wie `Claude Cloud chats take images only (JPEG, PNG, GIF or WebP up to 5 MB). Not attached: notes.pdf.`
Die Sandbox kann die Dateien des Relays nicht lesen. Siehe
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29).
Bei Grok bekommt der Agent nach deinem Text eine Zeile `[Attached file: <path>]`
und muss die Datei selbst lesen. Siehe [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29).

<kbd>Neu in 0.9.17</kbd> Sobald eine DeepSeek-Konversation ein Bild enthält, wird eine
Nachricht abgelehnt, die sie auf ein Modell ohne Bildeingabe umstellt, und die
Nachricht bleibt im Eingabebereich. Welche Modelle Bilder nehmen: [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#models).

<a id="drafts"></a>

## Entwürfe

Was du in einer Konversation tippst und die Dateien, die du anhängst, werden
als Entwurf dieser Konversation auf dem Relay gespeichert. Jede Konversation
hat ihren eigenen. Der Entwurf ist nach einem Neuladen da und auf einem anderen
Gerät, das die Konversation offen hat.

- **Wann er gespeichert wird.** Etwa eine halbe Sekunde, nachdem du aufhörst zu
  tippen, und nur, wenn sich Text oder Anhänge wirklich geändert haben. Ein
  Gerät, auf dem du nicht tippst, übernimmt den neuen Entwurf.
- **Größe.** Der Text eines Entwurfs wird bis 20.000 Zeichen gespeichert.
  Darüber sagt ein Hinweis `Drafts are saved up to 20,000 characters; the rest stays only in this tab until you send.`
  Die Nachricht selbst ist nicht begrenzt.
- **Zwei Geräte gleichzeitig.** Jedes Speichern wird gegen die Version geprüft,
  von der es ausging, sodass ein Gerät, das nur zusieht, nie das überschreibt,
  auf dem du tippst. Ändern zwei Geräte den Entwurf zur selben Zeit, gewinnt
  der neueste Tastendruck. Ein Hinweis, `Your edit replaced a newer draft from another device.`,
  hat einen Button **Restore** (Wiederherstellen), der den anderen Text
  zurückholt; der ersetzte Text wartet dann hinter einem **Undo** (Rückgängig)
  im Hinweis `Draft restored.`
- **Senden leert ihn.** Nach dem Senden ist der Eingabebereich leer.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/composer/">oar.sh/de/docs/conversation/composer/</a>. Änderungen hier werden überschrieben.</sub>
