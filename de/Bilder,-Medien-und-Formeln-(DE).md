<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Im%C3%A1genes%2C-multimedia-y-f%C3%B3rmulas-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E7%94%BB%E5%83%8F%E3%80%81%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%80%81%E6%95%B0%E5%BC%8F-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%9B%BE%E7%89%87%E3%80%81%E5%AA%92%E4%BD%93%E4%B8%8E%E5%85%AC%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%9C%96%E7%89%87%E3%80%81%E5%AA%92%E9%AB%94%E8%88%87%E5%85%AC%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Antworten in OAR sind mehr als Text. Ein Agent kann dir einen Screenshot zeigen
oder einen Clip abspielen, den er erstellt hat, Formeln erscheinen gesetzt,
Codeblöcke haben einen Button **Copy** (Kopieren), und du kannst einen
Screenshot markieren, bevor du ihn zurückschickst. <kbd>Neu in 0.9.25</kbd> Die
Mediengalerie sammelt jedes Bild einer Konversation, oder des ganzen Relays, in
einem Raster. Diese Seite behandelt all das.

<kbd>Neu in 0.9.33</kbd> Die Bibliotheken für Markdown, Formeln und Code-Hervorhebung
(marked, KaTeX 0.19.1 mit mhchem und seinen Schriften, highlight.js) gehören zu
OAR. Die Seite lädt sie vom Relay selbst, jede mit einem Integritäts-Hash, also
braucht weder dein Browser noch der Host des Relays dafür Internetzugang. Vor
0.9.33 lud der Browser sie von `cdn.jsdelivr.net` und `cdnjs.cloudflare.com`.

<a id="media-in-replies"></a>

## Medien in der Antwort eines Agents <kbd>Neu in 0.9.2</kbd>
Ein Agent kann ein Bild, ein Video oder eine Audiodatei in seine Antwort
setzen, indem er ein Markdown-Bild schreibt, dessen Ziel der absolute Pfad der
Datei auf dem Rechner des Relays ist:

```text
![the failing page](/home/dev/projects/shop/shots/checkout.png)
![demo clip](C:\Users\dev\Videos\demo.mp4)
```

Du lädst nichts hoch, und der Agent braucht kein zusätzliches Tool. Das Relay
liest die Datei, wenn dein Browser danach fragt.

| Dateityp | Was du siehst |
|---|---|
| Bilder | Das Bild inline, auf die Breite der Nachricht skaliert. |
| `mp4`, `webm`, `m4v`, `mov` | Einen Videoplayer mit Bedienelementen. |
| `mp3`, `m4a`, `ogg`, `opus`, `wav`, `flac` | Einen Audioplayer mit Bedienelementen. |

Ob ein Bild oder ein Player erscheint, hängt von der Endung des Dateinamens ab,
nicht davon, was der Agent als Beschreibung geschrieben hat. Die Beschreibung
wird zum Tooltip eines Players.

Klick auf ein Bild, um es im [Datei-Viewer](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29) zu öffnen, mit den anderen Medien der
Konversation zum Durchwischen. Player behalten ihre eigenen Bedienelemente.
Schreib den Pfad so, wie der Rechner des Relays ihn schreibt: `/home/…` unter
Linux und macOS, `C:\…` unter Windows.

<kbd>Neu in 0.9.33</kbd> **Ein Bild, Video oder Ton auf einer anderen Website wird nicht
geladen.** Zeigt das Markdown-Bild eines Agents auf eine `http`- oder
`https`-Adresse, steht in der Antwort stattdessen ein Link: die Beschreibung als
Text, oder die Adresse, wenn es keine gibt. Er öffnet sich nur dann in einem
neuen Tab, wenn du ihn anklickst. Die Seite lädt nichts von anderen Websites
(siehe [Nur der eigene Origin der Seite](https://github.com/oar-sh/oar/wiki/Was-OAR-offenlegt-und-was-nicht-%28DE%29#page-policy)),
denn eine Adresse, die ein Agent gewählt hat, kann Daten nach draußen tragen.
Eine Datei auf dem Rechner des Relays, ein Upload und ein `data:`-Bild werden
wie bisher angezeigt.

<a id="limits"></a>

### Was angezeigt werden kann

- **Nur für dich.** Das Relay liefert eine Datei nur an eine Anfrage, die sein
  Token oder eine Session trägt, wie es ein am Relay angemeldeter Browser tut. Ein
  [geteilter Nur-Lese-Link](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) hat kein Token, er zeigt die Medien also nicht, und ein Klick
  auf ein Bild bewirkt dort nichts.
- **Ordner.** Unter Linux und macOS gibt es keine Liste erlaubter Ordner: Jeder
  absolute Pfad zu einer Datei, die der Benutzer, unter dem das Relay läuft,
  lesen kann, wird ausgeliefert, ob im Workspace oder nicht, und `..`-Segmente
  werden aufgelöst. Unter Windows muss die Datei auf einem der Laufwerke
  liegen, die das Relay unter [**📁 Browse files**](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#roots) (Dateien durchsuchen) auflistet.
  Eine Antwort kann keine Datei für den Agent lesen, sie bringt aber deinen
  Browser dazu, eine anzufordern, sodass alles, was der Benutzer des Relays
  lesen kann, auf deinem Bildschirm erscheinen kann.
- **Fehlende Datei oder ein Ordner.** Das Relay lehnt die Anfrage ab, und das
  Bild oder der Player lädt nicht.
- **Sichere Typen.** HTML- und XML-Dateien werden als reiner Text ausgeliefert,
  damit sie nicht in der Seite des Relays laufen können. SVG-Bilder werden
  angezeigt, können aber kein Script ausführen.
- **Größe.** OAR setzt keine Größengrenze. Video und Audio werden in Teilen
  gestreamt, sodass ein Player springen kann.
- **Kein rohes HTML.** HTML, das ein Agent in eine Antwort schreibt, erscheint
  als Text, nicht als Seite.

Nichts wird kopiert: Ändert sich die Datei auf der Festplatte, zeigt das
nächste Laden die neue Version.

<a id="by-provider"></a>

### Nach Provider

Agents müssen den Trick kennen. OAR sagt ihn ihnen in den Anweisungen, die es
dem Agent gibt, einmal pro Provider. Das ist der einzige Unterschied: Was du
siehst, ist dasselbe.

| Provider | Angewiesen, Medien einzubetten |
|---|---|
| GitHub Copilot | Ja |
| OpenAI (dein eigener Key) | Ja |
| Claude | Ja |
| DeepSeek <kbd>Neu in 0.9.17</kbd> | Ja |
| Claude Cloud | Nein |
| Cursor | Ja |
| Grok | Ja |

Chats mit OpenAI Image haben keinen Agent, es gibt also nichts zu sagen.

Siehe
[Provider im Überblick](https://github.com/oar-sh/oar/wiki/Provider-im-%C3%9Cberblick-%28DE%29) für die übrigen
Unterschiede zwischen den Providern und
[Keine Tools](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29#not-tools) dafür, warum das eine
Anweisung und kein Tool ist.

<a id="sent-images"></a>

## Bilder, die du sendest

Ein Bild, das du anhängst, erscheint als Vorschaubild in deiner Nachricht. Klick
darauf, um den Viewer zu öffnen. Wie Bilder angehängt, vor dem Hochladen
verkleinert und an jeden Provider übergeben werden, steht unter
[Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#attachments).

<a id="annotate"></a>

## Ein Bild annotieren <kbd>Neu in 0.9.2</kbd>
Mit dem Textmarker zeigst du auf den Teil eines Screenshots, den du meinst.

- **Vor dem Senden.** Klick auf ein Bild im Eingabebereich. Bilder, die du
  markieren kannst, tragen ein 🖍️-Badge. GIF- und SVG-Bilder lassen sich nicht
  markieren.
- **Aus dem Viewer.** Öffne ein Bild, aus einer Nachricht oder aus
  **📁 Browse files**, und klick auf **🖍️ Annotate** (Annotieren). Bei GIF und
  SVG und in einer geteilten Ansicht gibt es den Button nicht.

Ein Editor mit dem Titel *Annotate image* (Bild annotieren) öffnet sich über der Seite und zeigt
das Bild. Seine Buttons tragen nur Symbole; die Namen unten sind ihre
barrierefreien Beschriftungen.

| Bedienelement | Was es tut |
|---|---|
| Vier Farben | Gelb (Standard), Rot, Grün, Blau. |
| Drei Strichstärken | Dünn, mittel (Standard), dick. Die Stärke ist ein Anteil an der längsten Seite des Bilds, sodass eine Markierung auf einem Handy-Screenshot und einer großen Aufnahme gleich aussieht. |
| ↩️ **Undo** (Rückgängig) | Nimmt den letzten Strich oder das letzte Leeren zurück. |
| 🗑️ **Clear all** (Alle entfernen) | Entfernt alle Striche. Undo holt sie zurück. |
| ✅ **Accept** (Übernehmen) | Speichert. Deaktiviert, bis du etwas gezeichnet hast. |
| ✖ | Schließt ohne Speichern. Es fragt *Discard annotations?* (Annotationen verwerfen?), wenn du etwas gezeichnet hast. Escape tut dasselbe. |

Striche sind durchscheinend, sodass Text unter einer Markierung lesbar bleibt.
Ein Tippen hinterlässt einen Punkt.

**Touch.** Ein Finger zeichnet. Ein zweiter Finger wechselt zum Pinch-Zoom und
verwirft den angefangenen Strich. Doppeltippen zoomt hinein, erneutes
Doppeltippen passt das Bild ein. **Maus.** Ziehen mit der linken Taste
zeichnet, das Mausrad zoomt, und Ziehen mit der rechten oder mittleren Taste
verschiebt. Ein Doppelklick zoomt.

<a id="annotate-saving"></a>

### Speichern

**Accept** rechnet die Striche in ein PNG in voller Bildgröße ein, benannt wie
`screenshot-annotated.png` (der ursprüngliche Name, dann `-annotated.png`).
Das Original wird nie verändert. Die Kopie durchläuft dann dieselben Schritte
wie jeder Anhang, eine große wird also vor dem Hochladen verkleinert.

- Aus dem Eingabebereich gestartet, nimmt die annotierte Kopie den Platz dieses
  Anhangs ein und wird hochgeladen.
- Aus dem Viewer gestartet, wird die annotierte Kopie dem Eingabebereich als
  neuer Anhang für deine nächste Nachricht hinzugefügt und hochgeladen. Die
  schon gesendete Nachricht bleibt, wie sie war. Ist der Eingabebereich voll,
  bleibt der Editor offen, damit du einen Platz frei machen und erneut
  übernehmen kannst.

Lässt sich das Bild nicht öffnen oder speichern, sagt das ein kurzer Hinweis:
*Could not open the annotation editor* (Annotations-Editor konnte nicht geöffnet werden) oder *Could not save annotations* (Annotationen konnten nicht gespeichert werden). Der
Editor bleibt, wie er ist.

<a id="generated-images"></a>

## Generierte Bilder

In einem Chat mit OpenAI Image sind die Antworten Bilder, die das Modell
generiert hat. Sie sind unter [OpenAI und OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image) beschrieben.
<kbd>Neu in 0.9.25</kbd> Während ein Bild entsteht, zeigt seine Sprechblase einen Timer
und zwei Vorschauen vor dem fertigen Bild, und die Antwortzeile endet mit dem,
was der Turn gekostet hat; siehe [Während das Bild entsteht](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-progress)
und [Was Bild-Turns kosten](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-costs).

<a id="gallery"></a>

## Die Mediengalerie <kbd>Neu in 0.9.25</kbd>

Die Galerie zeigt die Bilder und Videos, die Konversationen erzeugt oder
bekommen haben, als Raster, und die übrigen angehängten Dateien als Liste. Es
gibt zwei Wege hinein:

- **Der Tab 🖼️ Media** (Medien) einer Konversation. Öffne den [Dialog 🧠](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog):
  Er hat jetzt zwei Tabs, **🧠 Context** (Kontext), auf dem er immer öffnet,
  und **🖼️ Media**, mit der Zahl der Bilder und Videos der Konversation auf dem
  Tab.
- **Die Ansicht 🖼️ Media** des ganzen Relays. Wähl **🖼️ Media** im
  [Menü `︙`](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu), das es mit und ohne offene
  Konversation hat. Sie nimmt den Platz der Konversation ein, wie der
  [Posteingang](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29), ohne den Eingabebereich; auf
  dem Desktop bleibt die Seitenleiste. Die Zurück-Taste, noch einmal **🖼️
  Media** oder die Wahl einer Konversation verlässt sie.

<a id="gallery-grid"></a>

### Was sie zeigt

**Media** ist ein Raster quadratischer Kacheln unter Monatsüberschriften, das
Neueste zuerst, drei Spalten auf dem Handy. Ein Video trägt ▶ und spielt im
Viewer. Ein Badge in der Ecke jeder Kachel sagt, woher sie kommt:

| Badge | Von |
|---|---|
| 👤 | Dir: ein Upload oder ein Bild, das du mit `@file:` angehängt hast |
| 🤖 | Einem Agent, der das Bild in eine Antwort gesetzt hat |
| ✨ | Einem [OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image), der es generiert hat |
| 🌐 | Einer anderen Website: ein Bild oder Video, das ein Agent aus dem Web verlinkt hat. <kbd>Neu in 0.9.33</kbd> Es wird nicht geladen: Die Kachel ist ein Platzhalter mit dem Namen der Website, so wie der Chat einen Link zeigt |

**Files** (Dateien) listet die hochgeladenen Dateien, die keine Bilder oder
Videos sind: PDFs 📄, Audio 🎵 und andere Dateien 📎, jede mit Größe, Datum und
Konversation. <kbd>Neu in 0.9.27</kbd> Eine Datei, die eine Nachricht über ihren Pfad
nennt, etwa ein Text oder ein PDF, öffnet sich aus dem Chat, nicht von hier;
die Galerie liefert eine solche Datei nur als Bild oder Video aus.

Konversationen im Archiv sind dabei, ihre Kacheln abgedunkelt. Die Galerie lädt
60 auf einmal und mehr beim Scrollen oder mit **Load more** (Mehr laden). Gibt
es nichts zu zeigen, sagt sie `No pictures or videos yet.`, `No files yet.` oder
mit gesetzten Filtern `Nothing matches these filters.`

<a id="gallery-sources"></a>

### Was sie sammelt

- Dateien, die du hochgeladen oder an eine Nachricht angehängt hast, und Bilder,
  die du mit `@file:` genannt hast.
- Bilder und Videos, die ein Agent als [Markdown-Bild](#media-in-replies) in
  eine Antwort gesetzt hat: eine Datei auf dem Rechner des Relays, ein Link mit
  `http` oder `https`, oder ein Bild als `data:`. Markdown in Code-Spans und
  Codeblöcken zählt nicht, weil der Chat es als Code zeigt.
- Die Bilder von OpenAI-Image-Chats.

Bilder, die ein Agent mit seinen Tools nur gelesen oder geschrieben hat, ohne
sie in einer Antwort zu zeigen, werden nicht gesammelt, ebenso wenig die
Vorschauen eines laufenden Bild-Turns. Ob eine Datei ein Bild, ein Video oder
Audio ist, entscheidet die Endung ihres Namens, wie in einer Antwort.

- **Einmal.** Ein Bild, das in mehreren Nachrichten vorkommt, erscheint einmal,
  bei seiner neuesten Nachricht.
- **Fehlende Dateien.** Eine Datei auf dem Rechner des Relays, die gelöscht
  oder verschoben wurde, fehlt, ebenso eine Datei, die nicht mehr ist, was ihr
  Name sagt, etwa eine `.png`, die kein Bild ist. Unter dem Raster zählt eine
  Zeile sie: `2 missing files are not shown.` Eine Datei, deren Laufwerk nicht
  innerhalb von 1,5 Sekunden antwortet, etwa ein getrenntes Netzlaufwerk, zählt
  für diese Seite als fehlend.

<a id="gallery-filters"></a>

### Filter

Die Ansicht **🖼️ Media** hat Filter; der Tab einer einzelnen Konversation hat
keine.

| Filter | Optionen |
|---|---|
| Chips | **All** (Alle), **Mine** (Meine; 👤), **Agent** (🤖), **Generated** (Generiert; ✨) |
| Provider | **All providers** (Alle Provider) oder ein Provider |
| Session | **All sessions** (Alle Sessions) oder eine Konversation, mit ihrer Zahl, und *(archived)* hinter einer archivierten |
| **Hide archived** (Archivierte ausblenden) | Lässt Konversationen im Archiv weg |
| Suche | *Search name, alt text, session*: der Dateiname, die Beschreibung, die ein Agent dem Bild gegeben hat, und der Titel der Konversation |

<a id="gallery-open"></a>

### Ein Bild öffnen

Ein Tippen öffnet das Bild oder Video im [Viewer](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29#gallery),
im Vollbild. Wisch oder nutz die Pfeiltasten, um durch die ganze Galerie zu
gehen; der Viewer lädt mehr, wenn du ans Ende kommst, und sein Zähler zeigt etwa
`60 / 60+`, solange mehr folgen. Seine Bildunterschrift nennt die Konversation,
das Datum und wer es geschickt hat, und *in 3 messages* bei einem Bild, das
mehrmals vorkommt.
<kbd>Neu in 0.9.33</kbd> Ein 🌐-Eintrag öffnet statt des Bildes eine Karte: **Open on
*site*** (Auf *site* öffnen) öffnet seine Adresse in einem neuen Tab (nur
`http`- und `https`-Adressen sind Links), und **Copy link** (Link kopieren)
kopiert sie.

- **Open in session** (In der Session öffnen) schließt die Galerie und springt
  zu der Nachricht, aus der das Bild kam.
- **Copy path** (Pfad kopieren) kopiert, wo eine Datei auf dem Rechner des
  Relays liegt, und **Copy link** (Link kopieren) die Adresse eines Bildes aus
  dem Web. Uploads, generierte Bilder und Bilder als `data:` haben keins von
  beiden.

Vom Tab 🖼️ Media aus öffnet sich der Viewer über dem Dialog 🧠, und
[🖍️ Annotate](#annotate) funktioniert dort wie von einer Nachricht aus.

<a id="gallery-index"></a>

### Wer sie sieht und wie sie sich füllt

- **Nur du.** Die Galerie ist für den Besitzer des Relays. Ein [geteilter
  Nur-Lese-Link](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) hat kein 🖼️ Media, und kein Agent
  kann sie über `relay_tool` lesen, weder auf diesem Relay noch auf einem
  gekoppelten.
- **Nur, was eine Nachricht nannte.** Die Galerie liefert eine Datei nur über
  ihren Eintrag im Index, also nur eine Datei, auf die eine Nachricht verwies.
  Sie prüft den Pfad bei jeder Anfrage erneut und liefert kein lokales Bild oder
  Video, dessen erste Bytes nicht zu seinem Namen passen.
- **Der Index.** Das Relay führt einen Index der Medien in seiner
  [Datenbank](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#database) und nimmt eine
  Nachricht auf, wenn sie geschrieben wird. Nach dem Update auf 0.9.25
  indexiert es die älteren Nachrichten im Hintergrund, in kurzen Abschnitten;
  bis es fertig ist, zeigt die Galerie, was indexiert ist, und sagt, wie viel
  übrig ist: `Indexing older messages… (1250 left)`.
- **Nach einer verlorenen Verbindung.** Bilder auf dem Bildschirm, die nicht
  laden konnten, während das Relay weg war, laden neu, sobald es zurück ist.
  Eines, das aus dem Blick gescrollt ist, wartet auf die nächste Verbindung.

<a id="formulas"></a>

## Formeln

Mathematik und Chemie werden mit KaTeX gesetzt, in Antworten und in
Überlegungen. Chemische Formeln nutzen `\ce{…}` aus der mhchem-Erweiterung von
KaTeX, die die Seite mit KaTeX lädt. <kbd>Neu in 0.9.26</kbd> Eine Formel wird nur an
ihren Begrenzern erkannt, nie aus dem Text in runden oder eckigen Klammern
erraten.

<a href="https://oar.sh/assets/shots/maths-reply.de.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/maths-reply.de.png?v=0.9.46"><img src="https://oar.sh/assets/shots/maths-reply.de.light.png?v=0.9.46" alt="OAR-Desktop-Ansicht einer Antwort, die erklärt, wie eine Docs-Suche ihre Treffer sortiert: die BM25-Formel als abgesetzte, zentrierte Gleichung und ihre Terme als Inline-Formeln in drei Aufzählungspunkten"></picture></a>

| Du schreibst | Ergebnis |
|---|---|
| `$E = mc^2$` oder `\(E = mc^2\)` | Inline-Formel in der Textzeile. |
| `$$\int_0^1 x\,dx$$` oder `\[ … \]` | Eine abgesetzte Formel in eigener Zeile, zentriert. |
| Ein Codeblock mit der Sprache `math` <kbd>Neu in 0.9.26</kbd> | Eine abgesetzte Formel, sobald der Block geschlossen ist. |
| `$\ce{2H2 + O2 -> 2H2O}$` | Eine chemische Gleichung. |

Ein eingezäunter `math`-Block enthält nur die Formel:

~~~text
```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```
~~~

Eine abgesetzte Formel beginnt mit `$$` oder `\[` am Anfang einer Zeile und
reicht bis zu der Zeile, die mit `$$` oder `\]` endet, in einer Zeile oder
über mehrere.
<kbd>Neu in 0.9.26</kbd> Sie darf auch am Ende einer Zeile beginnen, wie in `So: $$`, und in
einer eigenen Zeile enden. Mitten im Satz ist auch `$$x^2$$` ohne Leerzeichen
darin eine abgesetzte Formel. `\[ x^2 \]` in einer Zeile braucht an beiden
Enden ein Leerzeichen innen, wo es auch steht; `\[x^2\]` ohne sie ist Text.
Vor 0.9.26 war jedes einzeilige `\[…\]` eine Formel.

<kbd>Neu in 0.9.27</kbd> Eine Umgebung, die KaTeX als abgesetzte Formel setzt und die
am Zeilenanfang ohne `$$` darum steht, ist eine abgesetzte Formel bis zu der
Zeile, die mit ihrem `\end{…}` endet: `align`, `align*`, `equation`, `gather`,
`alignat`, `cases`, die Matrizen (`matrix`, `pmatrix`, `bmatrix`, `Bmatrix`,
`vmatrix`, `Vmatrix`, `smallmatrix`), `array`, `CD` und ihre Varianten. Nur
diese zählen: `\begin{itemize}` oder `\begin{document}` ist Text, ebenso ein
`\begin` mitten in einem Satz. Vor 0.9.27 wurde eine solche Umgebung roh
angezeigt und verlor ihr `\\`.

~~~text
\begin{align*}
  a &= b + c \\
  d &= e - f
\end{align*}
~~~

<kbd>Neu in 0.9.27</kbd> Ein Punkt, ein Komma oder ein schließendes Anführungszeichen
direkt hinter einer Inline-Formel bleibt in der Zeile der Formel.

<kbd>Neu in 0.9.27</kbd> `\def`, `\gdef` und `\newcommand` in einer Formel gelten für
die späteren Formeln derselben Nachricht, in Lesereihenfolge, und nur für diese
Nachricht. Einen der eigenen Befehle von KaTeX neu zu definieren wird abgelehnt,
wie KaTeX es tut.

<kbd>Neu in 0.9.26</kbd> Ein Prozentzeichen in einer einzeiligen Formel wird angezeigt,
wie in `$50%$`; in TeX würde es einen Kommentar beginnen.

<kbd>Neu in 0.9.26</kbd> TeX in bloßen runden oder eckigen Klammern wird nicht mehr
gesetzt. Vor 0.9.26 wurde eine Formel in einfachen runden Klammern gesetzt,
wenn sie nach TeX aussah, ebenso Zeilen zwischen einem bloßen `[` und `]`, die
einen TeX-Befehl verwendeten. Ältere Antworten folgen den neuen Regeln, wenn
sie wieder angezeigt werden, sodass solcher Text in ihnen so erscheint, wie er
geschrieben wurde.

<a id="dollars"></a>

### Dollarzeichen und Preise

<kbd>Neu in 0.9.26</kbd> Ein einzelnes `$` öffnet eine Formel nur dort, wo Mathematik so
geschrieben wird: am Anfang des Texts oder nach einem Leerzeichen, einer
öffnenden runden, eckigen oder geschweiften Klammer, einem Anführungszeichen,
einem Bindestrich oder einem Nicht-ASCII-Zeichen, etwa aus chinesischem oder
japanischem Text, und ohne Leerzeichen danach. Das nächste `$` schließt sie,
direkt nach der Formel und vor einem Leerzeichen, einem Satzzeichen, einem
Bindestrich, einem Nicht-ASCII-Zeichen, einem HTML-Tag oder dem Ende; `$n$th`
funktioniert auch. Eine Formel darf über einen Zeilenumbruch reichen.

So bleiben Preise wie `it cost $5 and $9`, `$5/$10` und `$5 or 10$` sowie
Shell-Variablen wie `$HOME/$PATH` und `$(date)` reiner Text, und `$x^2$` ist
eine Formel. `\$` ist immer ein einfaches Dollarzeichen.

<a id="not-formulas"></a>

### Was Text bleibt <kbd>Neu in 0.9.26</kbd>

- Alles in einem Code-Span oder einem Codeblock, außer einem Block mit der
  Sprache `math`.
- Ein Windows-Pfad wie `C:\Program Files\(x86)`.
- Maskierte Klammern: `\[1\]`, `\[x\]` und `## \[Unreleased\]`.
- `$...$` mit nichts als Punkten zwischen den Zeichen.
- Ein `$` oder `$$`, das nicht geschlossen wird. Eine Antwort, die noch
  hereinkommt, zeigt es als Text, bis das schließende Zeichen ankommt.
- TeX in bloßen runden oder eckigen Klammern.
- Jede Formel in einer Nachricht mit mehr als 100.000 Zeichen.

<a id="formula-errors"></a>

### Ungültige Eingabe

Eine Formel, die KaTeX nicht lesen kann, bricht die Antwort nicht.
<kbd>Neu in 0.9.26</kbd> Sie wird so angezeigt, wie sie geschrieben wurde, in der
normalen Textfarbe. Vor 0.9.26 erschien der Quelltext in der Fehlerfarbe.

<a id="formulas-agents"></a>

### Was Agents gesagt bekommen <kbd>Neu in 0.9.26</kbd>

Einmal pro Session erfährt der Agent, welche Schreibweise
gesetzt wird: `$…$` im Satz und `$$…$$` in eigenen Zeilen, auch `\(…\)` und
`\[…\]`, dass TeX in bloßen runden oder eckigen Klammern nicht gesetzt wird
und dass ein Dollarbetrag Text bleibt. So nutzt ein Modell, das TeX in bloße
runde Klammern schreiben würde, stattdessen `$…$`. Diesen Hinweis bekommen
Claude, Claude API, DeepSeek, Cursor, Grok, GitHub Copilot und OpenAI; Claude
Cloud bekommt ihn nicht. Der Prompt, den ein Verlauf
zeigt, lässt diesen Hinweis weg. Eine Session, deren Worker vor dem Update auf
0.9.26 gestartet ist, erfährt es, wenn sie einen neuen Worker bekommt.

<a id="code-blocks"></a>

## Codeblöcke

Ein eingezäunter Block mit Sprachnamen wird hervorgehoben. Ohne Sprachnamen
rät die Hervorhebung die Sprache. Jeder Block hat oben rechts einen Button
**Copy**, <kbd>Neu in 0.9.26</kbd> in einem eigenen Streifen über der ersten Zeile,
sodass eine lange Zeile nicht mehr darunter verschwindet. Er kopiert nur den Code, und die Beschriftung wechselt kurz zu
**✓ Copied** (Kopiert) oder zu **Copy failed** (Kopieren fehlgeschlagen). Lange
Zeilen werden nicht umgebrochen: Der Block scrollt seitlich.

<a id="links"></a>

## Links

- Ein Link auf eine Webadresse öffnet sich in einem neuen Tab. Die Seite, die
  sich öffnet, kann nicht auf OAR zurückgreifen.
- Ein Dateiname oder Pfad, der in einer Antwort als einfacher Text steht (nicht
  in einem Code-Span oder Link), mit der Endung eines bekannten Dateityps wie
  `src/app.js`, wird zu einem Link, der die Datei im [Viewer](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29#links) der App öffnet statt in einem neuen Tab.
- Nur Links mit `http`, `https` und `mailto` und Adressen innerhalb von OAR
  bleiben erhalten. Andere Arten werden entfernt.

<a id="markdown"></a>

## Weiteres Markdown

Antworten verwenden Standard-Markdown: Überschriften, fett und kursiv,
durchgestrichen, Zitate, Aufzählungen und nummerierte Listen, Tabellen,
horizontale Linien und Inline-Code. Tabellen füllen die Breite der Nachricht.
HTML in einer Antwort erscheint als Text.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/media/">oar.sh/de/docs/conversation/media/</a>. Änderungen hier werden überschrieben.</sub>
