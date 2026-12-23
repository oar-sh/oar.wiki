<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Appearance-and-keyboard) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Apariencia-y-teclado-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A6%B3%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%82%E4%B8%8E%E9%94%AE%E7%9B%98-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%A4%96%E8%A7%80%E8%88%87%E9%8D%B5%E7%9B%A4-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Die Weboberfläche hat ein dunkles und ein helles Theme, einen Zoom, den du
ändern kannst, einen Statuspunkt, der dir sagt, ob das Relay antwortet, und ein
Layout, das zwischen einer angedockten Seitenleiste und einer ausklappbaren
Leiste wechselt. All das wird in deinem Browser gespeichert, jedes Gerät hat
also sein eigenes Aussehen. Diese Seite listet auch die Tastenkürzel auf.

<a id="theme"></a>

## Theme

Öffne [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance) (Einstellungen → Darstellung) und wähl unter **Theme** **Dark** (Dunkel) oder **Light** (Hell).
Dark ist der Standard. Die Wahl wird im Browser gespeichert, den du nutzt: Ein
anderer Browser oder ein anderes Gerät behält seine eigene. Es gibt keine
Option, der Systemeinstellung zu folgen.

Die installierte App folgt dem Theme ebenfalls. Bei **Light** wechseln das
App-Icon, das Icon im Browser-Tab und das Logo in der Oberfläche zum hellen
Satz, und der Starthintergrund und die Farbe der Symbolleiste der App werden weiß.

<kbd>Neu in 0.9.21</kbd> Der Header der Konversation hat denselben Schalter als Button,
**☀️** oder **🌙**, und wenn der Header keinen Platz für ihn hat, hat ihn das
[`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons) als Eintrag, **☀️ Day mode** (Tagmodus) oder **🌙 Night
mode** (Nachtmodus). Beide sind nach dem Modus benannt, zu dem du wechselst. <kbd>Neu in 0.9.11</kbd> Er ist immer da,
wenn du angemeldet bist, mit oder ohne offene Konversation. In der
[geteilten Nur-Lese-Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#viewer), die keine
Einstellungen hat, ist er die einzige Aktion.

<a id="text-size"></a>

## Zoom

**Text scaling** (Textskalierung) unter **Settings → Appearance** zoomt die
Oberfläche. <kbd>Neu in 0.9.21</kbd> Es skaliert die ganze Oberfläche im gleichen
Verhältnis: Text, Buttons, Abstände, die Konversationsliste, Menüs und Dialoge,
sodass das Layout bei jeder Größe seine Form behält. Vor 0.9.21 skalierte es
nur den Text. Es bietet 50 % bis 150 % in Schritten von 10 %. Der Standard ist
100 %.

Zwei Gesten setzen sie ebenfalls, im selben Bereich von 50 % bis 150 %:

- Halte **Ctrl** (oder **Cmd** auf dem Mac) gedrückt und dreh das Mausrad. Eine
  langsame Drehung ändert die Größe um 1 %, ein schnelles Drehen um mehr.
- Zieh auf einem Touchscreen zwei Finger zusammen oder auseinander.

Währenddessen erscheint eine kleine Badge mit dem Prozentwert. Nach einer Geste
zeigt die Auswahl den Zwischenwert, etwa `73%`. Beide Gesten werden über einem
Bild im [Datei-Viewer](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29) ignoriert, wo sie das Bild
zoomen. Der Wert wird pro Browser gespeichert. Während du ihn änderst, bleibt
die Nachricht, die du gerade gelesen hast, an ihrem Platz.

<a id="status-dot"></a>

## Der Statuspunkt des Relays

Der Punkt sitzt oben in der Konversationsliste, daneben der Text **CLI online**
oder **CLI offline**. Fahr mit der Maus darüber für einen Tooltip. Auf dem
Handy ist die Liste eine ausklappbare Leiste, die meist geschlossen ist, deshalb
nehmen die Striche des ☰-Buttons dieselbe Farbe an.

| Farbe | Tooltip | Bedeutung |
|---|---|---|
| Grau | `Web relay unreachable` | Der Browser hat keine Verbindung zum Relay. |
| Grün | `Web relay reachable` | Das Relay antwortet. |
| Grün | `Web relay reachable; CLI offline` | Das Relay antwortet, aber seine Agent-Seite ist offline. Ein Banner lautet „CLI is offline — messages will queue until it reconnects“. |
| Bernstein | `Web relay reachable via Cloudflare Tunnel` | Das Relay antwortet und ist über seinen [Cloudflare-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) auch aus dem Internet erreichbar. |
| Grün | `Web relay reachable; Cloudflare tunnel disconnected` | Der Tunnel ist eingerichtet, aber nicht verbunden. Der Punkt bleibt grün, weil das Relay selbst antwortet. Der Tooltip ergänzt den Fehler, wenn es einen gibt. |
| Grün | `Web relay reachable; Cloudflare tunnel off: cloudflared is not installed` | Der Tunnel ist eingerichtet, aber `cloudflared` fehlt. Der eigene Fehlertext des Relays kann den letzten Teil ersetzen. |

Ist die CLI online, endet der Tooltip damit, wie viele Session-Worker
arbeiten, beeinträchtigt sind oder auf eine Rückfrage warten, in dieser
Rangfolge: zum Beispiel `2 session workers processing`. Die Tooltips für
CLI offline in der Tabelle behalten die Farbe des Punkts, der Punkt ist also
bernsteinfarben, wenn der Tunnel verbunden ist.

<a id="layout"></a>

## Layout

<kbd>Neu in 0.9.21</kbd> Das Layout ist dicht: Menüs, die Seitenleiste, Dialoge, die
Einstellungen, Karten, Blasen und Leisten haben etwa die Hälfte der Abstände
früherer Versionen, und Bedienelemente sind 28 Pixel hoch, Dialog-Buttons und
Tabs auch. Jeder Button und jedes Feld lässt sich bei 100 % Zoom auf
mindestens 28 Pixeln treffen; kleine Beschriftungen und Links bekommen eine
unsichtbare Trefferfläche dieser Größe.

<a id="desktop"></a>

### Desktop

Die Konversationsliste ist links angedockt. Der ☰-Button, **Toggle
conversations sidebar** (Konversationsleiste ein-/ausblenden), klappt sie zu
und auf, und der Browser merkt sich, was davon. Zieh den Trenner zwischen Liste
und Chat, um die Breite zu ändern, von 10 % bis 50 % der Fensterbreite. Die
Breite wird für Fenster im Hoch- und im Querformat getrennt gespeichert.

<kbd>Neu in 0.9.36</kbd> Die eigene Breite der Liste bestimmt ihren Kopf. <kbd>Neu in 0.9.42</kbd>
**📁 Projects** (Projekte) ist in den [Kopf der Konversation](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#icons) umgezogen.
**📋 Status** und **📥 Inbox** (Posteingang) zeigen
je ihr Symbol mit ihrem Wort; eine Liste, die für alle Wörter zu schmal ist,
sagt **+ New** (Neu) statt **+ New Chat** (Neuer Chat), und noch schmaler
zeigt sie nur die Symbole. Der Trenner geht hinunter bis zu der Breite, in die
nur noch die Buttons passen. Unterwegs rastet er sanft dort ein, wo
**+ New Chat** mit allen Wörtern gerade passt, und dort, wo **+ New** passt;
eingerastet hält er, bis du ein Stück weiter ziehst. Eine Liste, die auf einer
dieser Breiten eingerastet ist, bleibt darauf, wenn die Zahl der Inbox wächst
oder schrumpft, auch beim nächsten Öffnen der App, bis zur halben
Fensterbreite. Ein Ziehen, das anderswo endet, löst sie. Eine früher
gespeicherte Breite lädt wie bisher, innerhalb der neuen Grenzen.

<a id="phone"></a>

### Handy

Bei 680 Pixeln Fensterbreite oder weniger wird die Liste zu einer
ausklappbaren Leiste über dem Chat, die 92 % der Breite einnimmt. ☰ öffnet sie,
und ein Tippen auf den abgedunkelten Bereich außerhalb schließt sie. Die
Textgröße folgt innerhalb eines festen Bereichs der Bildschirmbreite, und dein
Wert für **Text scaling** multipliziert sie. <kbd>Neu in 0.9.36</kbd> Ihr Kopf zeigt
**📋** und **📥** als Symbole, jedes eine volle Fingerbreite breit, mit
der Zahl der Inbox auf ihrem Symbol, und **New** statt **+ New Chat**, sodass
die Zeile bis hinunter zu einem 320 Pixel breiten Handy bei größter Schrift in
eine Zeile passt. Ein Fenster, dessen Breite über 680 Pixel hinweg geändert
wird, schaltet die Liste sofort um.

Unterschiede unter 680 Pixeln:

- Die Enter-Taste der Bildschirmtastatur fügt eine Zeile ein. Gesendet wird mit
  dem Button **Send** (Senden).
- Nach dem Senden gibt der Eingabebereich die Tastatur frei. Auf einem
  breiteren Bildschirm behält er den Fokus.

<a id="phone-landscape"></a>

### Ein quer gehaltenes Handy

Ein quer gehaltenes Handy (ein Touchscreen, dessen kurze Seite 500 Pixel oder
weniger misst) ist oft breiter als 680 Pixel. Es behält trotzdem die
Textgröße des Handys, die sich nach der kurzen Seite des Bildschirms richtet,
damit die Bildschirmtastatur den Text nicht verkleinert. <kbd>Neu in 0.9.21</kbd> Es
behält auch das Verhalten des Handys und nutzt den Platz für die Konversation:

- **Der Header ist einzeilig**: **☰**, der Titel, die Icon-Buttons und **︙**.
  Die Zeilen unter dem Titel fallen weg; die Buttons und Menüs erreichen
  weiterhin, was sie zeigen.
- **Während du tippst**, klappt die Zeile mit der Beschriftung des
  Eingabebereichs weg, mit dem <kbd>Neu in 0.9.42</kbd> Task-Chip darin, etwa
  **2 finished**. Ein schwebendes
  **⚙** öffnet die [Chat-Einstellungen](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings)
  und lässt die Tastatur offen. Solange Hintergrund-Tasks laufen, zeigt ein
  schwebendes **🤖** die [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel)
  über dem Eingabebereich; ein zweites Tippen oder ein Tippen anderswo blendet
  sie aus. Beide kommen zurück, wenn die Tastatur verschwindet.
- **Eine Konversation in der Liste wählen** schließt die Liste und holt die
  Tastatur nicht hervor.

<a id="keyboard"></a>

## Tastatur

Auf dem Mac tritt **Cmd** an die Stelle von **Ctrl**. Nichts hier lässt sich
neu belegen.

| Wo | Taste | Was sie tut |
|---|---|---|
| Eingabebereich | **Ctrl+Enter** | Sendet die Nachricht. |
| Eingabebereich | **Enter**, **Shift+Enter** | Fügt eine neue Zeile ein. |
| Menüs `/` und `@` | **↑**, **↓** | Bewegen die Markierung. **↑** in der obersten Zeile entfernt sie. |
| Menüs `/` und `@` | **Tab** | Übernimmt die markierte Zeile oder die oberste. |
| Menüs `/` und `@` | **Enter** | Übernimmt eine Zeile, zu der du mit den Pfeilen gegangen bist. Sonst ist es eine neue Zeile. |
| Menüs `/` und `@` | **Esc** | Schließt das Menü. |
| Rückfrage-Karte, Textfeld | **Ctrl+Enter** | Sendet die Antwort. |
| Filter der Konversationsliste | **Esc** | Leert den Filter. |
| Nachrichtensuche | **Enter** | Startet die Suche. |
| Nachrichtensuche | **Esc** | Schließt die Suche. |
| Titel bearbeiten | **Enter** | Speichert den Titel. |
| Titel bearbeiten | **Esc** | Bricht ab. |
| Datei-Explorer, Umbenennen oder neuer Ordner | **Enter** | Bestätigt den Namen. |
| Datei-Explorer, Umbenennen oder neuer Ordner | **Esc** | Bricht ab. |
| Datei-Explorer, Bestätigung des Löschens | **Enter** | Bestätigt das Löschen. |
| Menü **Change CWD** (Arbeitsordner ändern) | **↑**, **↓**, **Home**, **End** | Bewegen die Markierung. |
| Menü **Change CWD** | **Enter**, **Space** | Öffnen das Menü oder wählen den markierten Ordner. |
| Menü **Change CWD** | **Esc**, **Alt+↑**, **Tab** | Schließen das Menü, ohne zu wählen. Buchstabentasten springen zu einem passenden Ordner. |
| Felder für Cloud-Repository und Branch (neue Konversation) | **↑**, **↓**, **Enter**, **Esc** | Durch die Vorschläge gehen, den markierten übernehmen, die Liste schließen. |
| Subagent-Zeile im Verlauf | **Enter**, **Space** | Klappen sie zu oder auf (wenn die Zeile den Fokus hat). |
| Datei-Viewer | **→**, **←** | Nächste oder vorige Datei in der Galerie. |
| Datei-Viewer | **Esc** | Schließt den Viewer. |
| Tabs der Einstellungen | **←**, **→**, **↑**, **↓**, **Home**, **End** | Zu einem anderen Tab wechseln und ihn öffnen. |
| Menüs per [Rechtsklick](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#menu) | **↑**, **↓**, **Esc** | Durch die Einträge gehen oder das Menü schließen. |
| `︙`-Menü | **Esc** | Schließt es. |
| Chat-Einstellungen des Eingabebereichs | **Esc** | Schließt sie. |
| Andere Fenster | **Esc** | Schließt das oberste: den Datei-Viewer, den Subagent-Viewer, das Fenster mit den Git-Änderungen und seinen Diff, den Bildeditor, die Emoji-Auswahl, den Datei-Explorer und die Dialoge wie **Suspend host** (Host in den Ruhezustand versetzen). |

Details zu den Tasten des Eingabebereichs stehen unter [Der Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#sending).
Zu den Rückfrage-Karten siehe [Rückfrage-Karten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29),
und zur Suche [Den Verlauf lesen](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29).

<a id="language"></a>

## Sprache

Die Weboberfläche ist auf Englisch. Sie hat keine Spracheinstellung.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/devices/appearance/">oar.sh/de/docs/devices/appearance/</a>. Änderungen hier werden überschrieben.</sub>
