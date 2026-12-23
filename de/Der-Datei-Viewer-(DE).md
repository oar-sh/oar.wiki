<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-file-viewer) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/El-visor-de-archivos-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/La-visionneuse-de-fichiers-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%96%87%E4%BB%B6%E6%9F%A5%E7%9C%8B%E5%99%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%AA%94%E6%A1%88%E6%AA%A2%E8%A6%96%E5%99%A8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Datei-Viewer zeigt jeweils eine Datei über den ganzen Bildschirm. Er öffnet
sich, wenn du eine Datei in [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#open-file) (Dateien durchsuchen) anklickst, einen Dateinamen, den ein Agent in seine
Antwort geschrieben hat, oder einen Bild-, Video- oder Audio-Anhang in der
Konversation. Du kannst die Datei lesen, abspielen, hineinzoomen, speichern
und, bei Bildern, markieren.

Bilder, Video und Audio liegen auf Schwarz. Text steht in einer Spalte, die
auch auf einem breiten Bildschirm lesbar bleibt. Der Titel, die Buttons und
eine Zeile mit Art und Größe der Datei schweben über dem Inhalt. Ein Tippen
oder Klicken auf den Inhalt blendet sie aus und wieder ein. Während ein Video
oder eine Audiodatei läuft, verblassen sie außerdem nach drei Sekunden, und
eine Mausbewegung oder das Berühren eines Buttons holt sie zurück. Ein
pausierter Player zeigt sie immer.

<a id="kinds"></a>

## Wie jede Art aussieht

Das Relay bestimmt die Art an der Dateiendung und, bei Text, an einem Blick auf
die ersten Bytes.

| Art | Was du siehst |
|---|---|
| Bild | Das Bild, an den Bildschirm angepasst, mit Zoom (siehe [Zoom](#zoom)). SVG, GIF, ICO, BMP und AVIF werden ebenfalls gezeigt. |
| Video | Ein Player mit Bedienelementen. Du kannst springen, weil das Relay Video in Teilen ausliefert. |
| Audio | Eine Karte mit dem Dateinamen und einem Player. |
| Markdown (`.md`, `.mdx`, `.markdown`) | Gerendert, mit Überschriften, Tabellen, Code und Formeln. **Raw** (Roh) zeigt den Quelltext. <kbd>Neu in 0.9.11</kbd> Eine Tabelle, die breiter als der Viewer ist, scrollt wie ein Codeblock in ihrem eigenen Kasten seitwärts, und ein Wischen, das auf ihr beginnt, bleibt in der Datei. |
| Code und Text | Der Text mit Syntaxhervorhebung, wo das Relay die Sprache kennt. Keine Zeilennummern. Lange Zeilen werden nicht umbrochen: Der Block scrollt seitwärts. Jeder Block hat einen **Copy**-Button (Kopieren). |
| PDF | Eine Karte mit **Open in new tab** (In neuem Tab öffnen; der eigene PDF-Viewer deines Browsers) und **Download** (Herunterladen). Der Viewer zeigt PDFs nicht selbst. |
| Alles andere | Eine Karte mit dem Namen, der Größe, „no inline preview“ und **Download**. |

Die Zeile über dem Inhalt lautet etwa `CODE · javascript · 4.2 KB`: die Art,
die Sprache, wo es eine gibt, und die Größe.

<a id="text-buttons"></a>

### Text-Buttons

Bei Markdown-, Code- und Textdateien aus dem Workspace, den Laufwerken oder dem
Session-Ordner hat die Werkzeugleiste **Preview** (Vorschau) und **Raw**.
Preview ist die gerenderte oder hervorgehobene Ansicht, Raw der reine Text.

Eine Markdown-Datei öffnet sich mit eingeschaltetem Layout-HTML, und eine Zeile
sagt *⚠ Safe layout HTML enabled; active content is blocked*. **Show literal
HTML** (HTML-Quelltext zeigen) schaltet das aus, sodass HTML in der Datei als
Text erscheint, und **Show HTML layout** (HTML-Layout zeigen) schaltet es
wieder ein. Skripte laufen in keinem Fall.

Ein relativer Link in einer gerenderten Markdown-Datei öffnet die verlinkte
Datei im selben Viewer, und in der Werkzeugleiste erscheint ein **← Back**-Button
(Zurück), der zur vorigen Datei zurückführt. Ein Link auf eine Webadresse
öffnet sich in einem neuen Tab. Eine so geöffnete Datei hat keine Nachbarn, zu
denen du wischen kannst. <kbd>Neu in 0.9.37</kbd> Bilder und Links in einer Markdown-Datei werden relativ zum
Ordner dieser Datei geladen.

<kbd>Neu in 0.9.38</kbd> Eine Query hinter einem relativen Pfad wird ignoriert:
`x.png?v=2` lädt `x.png` aus dem Ordner der Datei; ein Anker
(`chart.svg#part`) bleibt. Ein Pfad, der einen Ordner nennt (`.`, `..`,
`img/`), lädt nichts. Ein `<picture>` zeigt ein Bild: die erste `<source>`,
deren `media` passt und deren `type` ein Bild ist, das der Browser zeigt,
sonst sein `<img>`; `prefers-color-scheme` folgt dem Theme von OAR, nicht dem
des Systems, sodass ein README-Logo mit einer dunklen und einer hellen Quelle
die für das Theme von OAR zeigt. Aus einem `srcset` nimmt es einen Kandidaten.
Ein `<video>` oder `<audio>` spielt die erste `<source>`, deren `type` es
abspielen kann, sonst seine erste `<source>`.

<a id="large"></a>

### Große und binäre Dateien

- **Großer Text.** Der Viewer liest die ersten 512 KB einer Textdatei. Bei einer
  längeren Datei ergänzt die Zeile über dem Inhalt `truncated to 512 KB`. Der
  Rest wird nicht gezeigt; **Download** liefert die ganze Datei.
- **Binärer Inhalt.** Eine Datei, die nach ihrer Endung wie Text aussieht, deren
  Bytes aber binär sind (oder die das Relay als binären Typ ausliefert),
  erscheint als „no inline preview“-Karte.
- **Bilder, Video, Audio.** Für sie gilt im Viewer keine Größengrenze.
- **Eine Datei, die sich nicht lesen lässt.** Der Viewer zeigt *Preview failed*
  mit dem Fehler, zum Beispiel *File not found*.

<a id="gallery"></a>

## Zwischen Dateien wechseln

Ob du von der offenen Datei weiterkommst, hängt davon ab, wie du sie geöffnet
hast.

| Geöffnet aus | Die Galerie ist |
|---|---|
| Einem Ordner in **📁 Browse files** | Die Dateien dieses Ordners, in der Reihenfolge, in der der Browser sie listet. Unterordner werden übersprungen. |
| Einem Bild oder einem Anhang in einer Konversation | Jeder Bild-, Video- und Audio-Anhang und jedes in eine Antwort eingebettete Bild, in der Reihenfolge der Konversation, vom ältesten zum neuesten. |
| Einem Dateinamen in einer Antwort oder einem Link in einer Markdown-Datei | Keine. Der Viewer zeigt diese eine Datei. |
| Einer Kachel der [Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery) <kbd>Neu in 0.9.25</kbd> | Alles in dieser Galerie, mit ihren Filtern, das Neueste zuerst. Der Viewer lädt mehr, wenn du ans Ende kommst. |

Ein Ordner mit einer einzigen Datei oder eine Konversation mit einem einzigen
Bild öffnet sich ohne Galerie. Gibt es eine, erscheinen unten zwei Buttons
(‹ und ›) und die Position (zum Beispiel `3 / 12`). Die Galerie springt nicht
im Kreis: An beiden Enden sind die Buttons deaktiviert. Die Nachbarn auf beiden
Seiten werden vorab geholt, sodass ein Schritt auf der Datei landet statt auf
*Fetching file preview…*.

Eine Datei in einer Konversation, die kein Bild, Video oder Audio ist (etwa ein
PDF), ist ein normaler Link unter der Nachricht und öffnet sich in einem neuen
Browser-Tab, nicht im Viewer.

<kbd>Neu in 0.9.25</kbd> Aus der Galerie geöffnet, nennt die Bildunterschrift des Viewers
die Konversation, das Datum und wer die Datei geschickt hat, und sein Zähler
zeigt etwa `60 / 60+`, solange mehr folgen. Er hat zwei Buttons mehr: **Open in
session** (In der Session öffnen), der zu der Nachricht springt, aus der die
Datei kam, und **Copy path** (Pfad kopieren) für eine Datei auf dem Rechner des
Relays oder **Copy link** (Link kopieren) für ein Bild aus dem Web.

<a id="closing"></a>

### Schließen

- **Nach unten wischen** auf einem Bild, einem Player oder einer Karte. Der
  Inhalt folgt deinem Finger und verschwindet, wenn du weit oder schnell genug
  wischst. Text scrollt stattdessen unter deinem Finger.
- **Seitwärts wischen**, um durch die Galerie zu blättern. Ziehen mit der Maus
  wischt nicht, sodass du damit weiterhin Text markieren kannst; ein
  hineingezoomtes Bild wird verschoben statt gewischt.
- **×** oben rechts oder **Esc**.
- **Back** auf einem Handy, siehe unten.

<a id="zoom"></a>

## Zoomen und Verschieben

| Aktion | Ergebnis |
|---|---|
| Mausrad | Zoomt um den Zeiger herum hinein und heraus. |
| Zusammenziehen (zwei Finger) | Zoomt um den Punkt zwischen ihnen, bis zum 8-Fachen. |
| Doppelklick oder doppeltes Tippen | Zoomt an dieser Stelle auf das 3-Fache. Ein zweiter Doppelklick kehrt zur angepassten Ansicht zurück. |
| Ziehen, wenn hineingezoomt | Verschiebt das Bild. |

Ein Bild wird zuerst in seiner angepassten Größe gezeigt und nie kleiner.
Angepasst führt ein Wischen zur Seite zur nächsten Datei, und ein Wischen nach
unten schließt den Viewer. Hineingezoomt verschieben diese Gesten stattdessen
das Bild.

<a id="back"></a>

## Zurück auf dem Handy und in der installierten App

Solange der Viewer offen ist, schließt die Zurück-Geste oder Zurück-Taste des
Systems den Viewer und sonst nichts. Die Adresse im Browser ändert sich nicht.

In der vom Browser [installierten App](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29) (Android, iOS oder Desktop) schließt Zurück
die App nie von selbst. Ist nichts mehr zu schließen, zeigt sie *Press back
again to close the app*, und ein zweiter Druck schließt sie. Bevor du die Seite
einmal berührt hast, lässt der Browser Zurück die App verlassen, was eine Seite
nicht ändern kann. In einem gewöhnlichen Browser-Tab gehört die Zurück-Taste wie
üblich dem Browser.

<a id="actions"></a>

## Aktionen

| Button | Was er tut | Wo |
|---|---|---|
| **Download** | Speichert die Datei. Eine Datei aus dem Workspace oder von den Laufwerken wird mit dem Zeitpunkt ihrer letzten Änderung im Namen gespeichert, etwa `report (1005-0719).pdf` (Monat, Tag, Stunde, Minute), damit du Versionen auseinanderhalten kannst und nie eine ältere Kopie bekommst. Ein Anhang behält seinen Namen. | Jede Datei |
| **Copy** | Kopiert das Bild als PNG in die Zwischenablage. Die Beschriftung zeigt *Copied ✓* (Kopiert) oder *Copy failed* (Kopieren fehlgeschlagen). | Bilder |
| **🖍️ Annotate** (Annotieren) | Schließt den Viewer und öffnet den Bildeditor. Die annotierte Kopie kommt in den Eingabebereich. Das Original bleibt unverändert. Nicht verfügbar für GIF und SVG. Siehe [Ein Bild annotieren](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#annotate). | Bilder, nicht in einem geteilten Link |
| **Open in new tab** | Öffnet die Datei im eigenen Viewer des Browsers. | PDF-Karten |
| **← Back** | Führt nach einem Link in einer Markdown-Datei zur vorigen Datei zurück. | Nur nach einem solchen Link |

Klick oben auf den Titel, um den Verweis auf die Datei zu kopieren, etwa
`` `@file:src/app.js` ``, den du in den [Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#file-references) einfügen kannst, damit der
Agent diese Datei liest. Der Tooltip des Titels zeigt den genauen Text. Bei
einer Datei von den Laufwerken oder aus dem Session-Ordner trägt der Verweis den
absoluten Pfad.

<a id="links"></a>

## Wohin ein Link in einer Antwort führt

- **Ein Dateiname oder Pfad im Fließtext**, etwa `src/app.js`, mit der Endung
  eines bekannten Dateityps, ist ein Link, der die Datei im Viewer öffnet. Er
  wird immer als Pfad im Workspace der Konversation gelesen. Ein absoluter Pfad
  wird auf den Teil im Workspace gekürzt. Ein absoluter Pfad, der nicht im
  Workspace liegt, etwa `/var/log/app.log`, wird ebenfalls zu einem
  Workspace-Pfad und scheitert mit *File not found*. Namen in Code-Spans und
  Codeblöcken werden nicht zu Links.
- **Ein Bild, das der Agent** über seinen absoluten Pfad **eingebettet hat**,
  öffnet sich im Viewer zusammen mit den übrigen Medien der Konversation. Das
  funktioniert auch für Dateien außerhalb des Workspace. Siehe
  [Medien in der Antwort eines Agents](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#media-in-replies).
- **Ein Markdown-Link** auf einen Dateipfad öffnet die Rohdatei in einem neuen
  Browser-Tab, nicht im Viewer, ebenso einer auf eine Webadresse. Derselbe Pfad
  als Fließtext geschrieben öffnet sich im Viewer.

<a id="access"></a>

## Was der Viewer öffnen kann

Der Viewer fragt das Relay nach der Datei, also entscheidet das Relay.

| Quelle | Welche Dateien |
|---|---|
| Workspace | Dateien im Arbeitsordner der Konversation. Ein Pfad mit `..` wird abgelehnt, ebenso ein symbolischer Link, der aus dem Ordner herausführt. |
| Laufwerke | Unter Linux und macOS jede Datei, die der Benutzer, unter dem das Relay läuft, lesen kann, überall. Unter Windows Dateien auf den Laufwerken, die das Relay unter **📁 Browse files** listet. |
| Session-Ordner | Gelesen wie die Laufwerke. |
| Anhänge | Die Dateien, die du oder ein Agent an eine Nachricht in der Konversation angehängt habt. |

Ein Pfad, der einen Ordner bezeichnet, oder eine Datei, die nicht mehr da ist,
wird abgelehnt. HTML- und XML-Dateien werden als Text gezeigt, und ein SVG kann
kein Skript ausführen, sodass eine Datei, die ein Agent geschrieben hat, nie als
Seite auf dem Relay läuft. Ein [geteilter Nur-Lese-Link](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) kann keine
Workspace- oder Laufwerksdateien holen, und ein Klick auf ein eingebettetes Bild
bewirkt dort nichts.

<kbd>Neu in 0.9.27</kbd> Die Seite öffnet eine Datei über ihren Pfad mit einer
Dateiberechtigung, `k`, in der Adresse, erzeugt für diesen Browser und genau
diese Datei. Sie gilt höchstens 10 Minuten, und die Seite erneuert sie bei
Bedarf; ein aus der Seite kopierter Dateilink funktioniert danach also nicht
mehr. Die eigene Geheimnisdatei, die Datenbank und die Config des Relays werden
nie ausgeliefert, egal aus welcher Quelle (`403 FILE_PROTECTED`). Siehe
[Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions).

<a id="keys"></a>

## Tasten

| Taste | Was sie tut |
|---|---|
| **Esc** | Schließt den Viewer. |
| **→** | Die nächste Datei in der Galerie. |
| **←** | Die vorige Datei in der Galerie. |

Die Pfeiltasten funktionieren nur, wenn es eine Galerie gibt, und nicht,
während du in ein Feld tippst.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/files/file-viewer/">oar.sh/de/docs/files/file-viewer/</a>. Änderungen hier werden überschrieben.</sub>
