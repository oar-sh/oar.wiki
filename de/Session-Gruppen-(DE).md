<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Session-groups) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Wenn ein Agent andere Sessions startet, könnte sich die Konversationsliste mit
Zeilen füllen, die zusammengehören. OAR hält sie zusammen: Eine Session, die ein
Agent auf diesem Relay mit dem Tool [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#create-session) startet, steht in einer Gruppe unter
der Session, die sie gestartet hat, oder in der Gruppe, in der diese Session schon ist.
<kbd>Neu in 0.9.16</kbd> Ein Agent kann für die Session, die er startet, auch eine
bestehende Gruppe nennen und eine Session in eine Gruppe oder aus ihr heraus
verschieben, auf diesem Relay oder auf einem gekoppelten. <kbd>Neu in 0.9.34</kbd> Mit
deiner Erlaubnis kann er auch eine neue Gruppe anlegen. Du kannst Gruppen von
Hand anlegen, benennen und Sessions hinein- und herausschieben.

Eine Gruppe ändert nur, wie die Liste aussieht. Jede Session darin bleibt eine
eigene Konversation, mit eigenem Worker, Verlauf und Menü.

<a id="look"></a>

## Wie eine Gruppe aussieht

- **Die Kopfzeile** ist die Session, die die anderen gestartet hat. Eine Gruppe,
  die du von Hand angelegt hast, oder eine, deren Starter archiviert oder
  gelöscht wurde, hat stattdessen eine Zeile mit dem Namen der Gruppe.
  <kbd>Neu in 0.9.21</kbd> Unter dem Namen steht, wann die Gruppe zuletzt aktiv war und
  wie viele Sessions sie hat, zum Beispiel `14:02 · 4 sessions`.
- **Die Mitglieder** stehen eingerückt unter der Kopfzeile.
- **Der Klapp-Pfeil ›** auf der Kopfzeile öffnet und schließt die Gruppe. Er
  zeigt nach unten, solange die Gruppe offen ist. Vor 0.9.21 war er ▾ oder ▸.
- **Die Plakette** auf der Kopfzeile fasst die Mitglieder zusammen, zum Beispiel:

```text
3 · 1 waiting for you, 2 running
```

Die erste Zahl zählt die Sessions. Der Rest nennt, wie viele auf eine Antwort
von dir warten, wie viele laufen und wie viele fehlgeschlagen sind, sofern es
welche gibt.
<kbd>Neu in 0.9.21</kbd> Auf einer Zeile mit dem Namen der Gruppe, die die Sessions
schon zählt, zeigt die Plakette nur, was wartet, läuft oder fehlgeschlagen ist,
und fällt weg, wenn es nichts davon gibt.

<kbd>Neu in 0.9.21</kbd> **Der Name der Gruppe** nimmt die Farbe ihrer Sessions an, wie
ein [Konversationstitel](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#colours):

| Farbe | Wann |
|---|---|
| Rot | Eine Session der Gruppe wartet auf dich. |
| Hellgrün | Eine Session arbeitet. |
| Dunkleres Grün | Eine Session ist untätig, mit bereitem Session-Prozess. |
| Normaler Text | Nichts davon. |

Die erste, die zutrifft, gewinnt.

Eine Gruppe, die nie umbenannt wurde, zeigt den Titel des Starters.

<a id="folding"></a>

## Ein- und Ausklappen

Eine Gruppe ist offen, solange etwas darin läuft oder auf dich wartet. Sobald
alles darin fertig ist, klappt sie von selbst zu, außer du hast sie selbst
geöffnet oder geschlossen: Deine Wahl merkt sich der Browser, und sie hat Vorrang.

Jede Gruppe bleibt offen, solange ein Filter aktiv ist, damit ein Treffer nie
verborgen ist.

<kbd>Neu in 0.9.21</kbd> Du kannst eine Gruppe zuklappen, während eine ihrer Sessions
offen ist. Diese Session bleibt unter der zugeklappten Kopfzeile sichtbar, bis
du eine andere öffnest, und wenn du ein Mitglied einer zugeklappten Gruppe
öffnest, bleibt die Gruppe zugeklappt. Vor 0.9.21 blieb die Gruppe der offenen
Konversation immer offen.

Wartet ein Mitglied auf eine Antwort auf eine [Rückfrage oder eine
Freigabe](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29), sagt die Plakette das, auch
während die Gruppe zugeklappt ist. Ein Tippen auf die Plakette öffnet dieses Mitglied.

<a id="fold-all"></a>

### Alle zuklappen <kbd>Neu in 0.9.21</kbd>

Solange die Liste Gruppen hat, trägt die Zeile mit **Filter conversations…**
(Konversationen filtern…) einen Button zum Zuklappen aller Gruppen. Solange
eine Gruppe offen ist, zeigt er **➖** (Tooltip **Fold all groups**, Alle
Gruppen zuklappen) und klappt jede Gruppe zu. Sind alle zugeklappt, zeigt er
**➕** (Tooltip **Unfold all groups**, Alle Gruppen aufklappen) und klappt sie
alle wieder auf. Er zählt für jede Gruppe als deine eigene Wahl und ist
ausgegraut, solange ein Filter aktiv ist.

Die aktive Liste und die [Archivansicht](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#archive)
halten ihre Klappzustände getrennt: Alle in der einen zuzuklappen lässt die
andere, wie sie war.

<a id="order"></a>

## Reihenfolge

Gruppen stehen in der Liste wie einzelne Zeilen, nach ihrer jüngsten
Aktivität. Aktivität in irgendeinem Mitglied hebt die ganze Gruppe nach oben.
Innerhalb einer Gruppe behalten die Mitglieder die Reihenfolge, die du
festgelegt hast (siehe [Zeilen verschieben](#moving)).

<kbd>Neu in 0.9.17</kbd> Eine Session, die einer von Hand sortierten Gruppe beitritt,
kommt zuerst, direkt unter die Kopfzeile: eine Session, die ein Agent in der
Gruppe startet, und eine, die per Menü oder von einem Agent hineingeschoben
wird. Vorher wurde sie ans Ende gesetzt. Die Reihenfolge, die du für die
anderen festgelegt hast, bleibt, und dein nächstes Ziehen nummeriert die
Mitglieder neu nach der Reihenfolge, die du siehst. In einer Gruppe, die
niemand sortiert hat, richten sich die Mitglieder nach ihrer jüngsten
Aktivität, sodass eine neue Session dort ohnehin oben steht.

<a id="head-menu"></a>

## Das Menü der Kopfzeile

Klicke mit Rechtsklick auf die Kopfzeile oder drücke sie auf dem Handy lange.
Neben den eigenen Einträgen des [Zeilenmenüs](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#menu) hat es:

| Eintrag | Was er tut |
|---|---|
| **Archive group (N)** (Gruppe archivieren, N) | Archiviert die N Sessions der Gruppe nach einer Bestätigung. Mitglieder, die noch arbeiten, bleiben und werden im Hinweis genannt; stoppe sie zuerst. Siehe [Archivieren](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#archive). |
| **Stop all running (N)** (Alle laufenden stoppen, N) | Stoppt nach einer Bestätigung jeden laufenden Turn und jeden Hintergrund-Task in der Gruppe. Jede Session stoppt an ihrem nächsten sicheren Punkt. Ein Task ohne **Stop**-Button (Stoppen) wird genannt; nutze dort **Kill session** (Session beenden). |
| **Rename group** (Gruppe umbenennen) | Gibt der Gruppe einen eigenen Namen, bis zu 60 Zeichen. |
| **Dissolve group** (Gruppe auflösen) | Löst die Gruppe nach einer Bestätigung auf. Ihre Sessions bleiben, als einzelne Zeilen. |
| **Attach to project…** (An Projekt anhängen…) | <kbd>Neu in 0.9.35</kbd> Hängt die Gruppe an ein Projekt dieses Relays. Unter dem Namen der Gruppe zeigt die Seitenleiste dann den Fortschritt des Projekts; ein Tipp darauf öffnet die Seite des Projekts. Siehe [Projekte](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#group). <kbd>Neu in 0.9.45</kbd> Die Sessions der Gruppe erscheinen dort unter **Running now**. Die Liste bietet auch die Projekte gekoppelter Relays an, die diesem Relay das Anhängen erlauben (beide auf 0.9.45 oder neuer); die Zeile der Gruppe sagt dann *on* und den Namen jenes Relays, öffnet die Seite des Projekts hier, von dort gelesen, und wird mit *its relay is not paired* ausgegraut, sobald jenes Relay nicht mehr gekoppelt ist. |
| **Detach from …** (Lösen von …) | <kbd>Neu in 0.9.35</kbd> Löst die Gruppe von diesem Projekt, ein Eintrag je angehängtem Projekt. <kbd>Neu in 0.9.45</kbd> Auch vom Projekt eines gekoppelten Relays, außer wenn dessen Relay nicht mehr gekoppelt ist. |

<a id="menu"></a>

## Sessions hinzufügen und verschieben

Das Menü jeder Zeile hat die Gruppeneinträge:

| Zeile | Einträge |
|---|---|
| Eine einzelne Session | **Add to group…** (Zur Gruppe hinzufügen…): Wähle eine Gruppe oder tippe einen Namen unter **New group** (Neue Gruppe), um eine anzulegen. |
| Eine Session in einer Gruppe | **Move to another group…** (In eine andere Gruppe verschieben…), **Remove from group** (Aus der Gruppe entfernen) und für ein Mitglied auch **Move up** (Nach oben) und **Move down** (Nach unten). |

**🧩 Session group…** (Session-Gruppe…) im [`︙`-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu) der Konversation öffnet dieselbe Auswahl für
die offene Konversation.

<a id="moving"></a>

## Zeilen verschieben

Ziehe eine Session in eine Gruppe, aus ihr heraus oder an eine andere Stelle
darin. Die Reihenfolge, die du festlegst, bleibt, und eine Session, die später
beitritt, kommt zuerst (siehe [Reihenfolge](#order)). Lass eine einzelne
Session auf die Mitte einer anderen einzelnen Session fallen, und die beiden
bilden eine neue Gruppe.

- **Mit der Maus** ziehst du die Zeile.
- **Auf dem Handy** drückst du die Zeile lange, bis sie sich hebt, und bewegst
  dann den Finger, um sie zu ziehen. Ein Druck, der sich nicht bewegt, öffnet
  das Menü der Zeile, wenn du den Finger hebst.
- **Mit der Tastatur** nutzt du **Move up** und **Move down** im Menü eines
  Mitglieds.

Zeilen bewegen sich nicht in der Archivansicht, solange ein Filter aktiv ist,
oder auf der Namenszeile einer Gruppe. Dort öffnet langes Drücken das Menü,
während du noch hältst.

<a id="agents"></a>

## Was Agents sehen

[`list_sessions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#list-sessions) nennt die Gruppe, in der jede
Session ist, und [`read_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#read-session) fügt die
anderen Mitglieder der Gruppe hinzu und was jedes gerade tut.

<kbd>Neu in 0.9.16</kbd> [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#relay-info) listet die Gruppen eines Relays mit ihrer ID, ihrem Namen und
der Anzahl der Sessions, aber ohne Titel der Mitglieder. <kbd>Neu in 0.9.32</kbd> Es
listet die 15 mit der jüngsten Aktivität, und mit `verbose: true` alle. Ein Agent auf diesem
Relay sieht sie, ebenso ein Agent auf einem Relay, das du mit diesem gekoppelt
hast. Mit dieser Liste kann ein Agent eine Session direkt in eine bestehende
Gruppe starten:
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#create-group) nimmt `group`, die ID der Gruppe oder ihren Namen in beliebiger Schreibweise.
Die [Freigabekarte](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#approval) nennt die Gruppe. Ein Name, der auf zwei Gruppen passt, wird abgelehnt,
ebenso eine ID, die es nicht gibt; es wird keine Session angelegt.

<kbd>Neu in 0.9.34</kbd> Ein Name, der dort keine Gruppe ist, legt nur dann eine an, wenn
du Agents erlaubst, Session-Gruppen anzulegen: **Create session groups**
(Session-Gruppen anlegen) auf **Always allow** (Immer erlauben) in **Settings →
Relays → Agent sessions** (Einstellungen → Relays → Agent-Sessions), ein
früheres **Allow for this session** (Für diese Session erlauben) in dieser
Konversation, oder eine Karte im Turn des Agents mit **Allow once** (Einmal
erlauben), **Allow for this session**, **Always allow** und **No** (Nein). Ohne
deine Erlaubnis wird nichts angelegt oder gestartet, und der Agent erfährt,
warum. Ein gekoppeltes Relay mit einem älteren OAR legt keine Gruppen für
Agents an: Die Session startet in keiner Gruppe, und der Agent erfährt das.
Siehe [Session-Gruppen für Agents](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#groups).
Von 0.9.27 bis 0.9.33 stoppte eine Gruppe, die es nicht gab, den Aufruf nicht:
Die Session startete in keiner Gruppe, und der Agent wurde angewiesen, es dir
zu sagen. Vor 0.9.27 wurde sie abgelehnt.

| Die neue Session eines Agents | Landet in |
|---|---|
| Auf diesem Relay, ohne `group` | Der Gruppe der Session, die sie gestartet hat, oder einer neuen Gruppe mit dieser Session als Kopf |
| Auf einem gekoppelten Relay, ohne `group` | Keiner Gruppe |
| Mit `group` | Der genannten Gruppe, auf beiden Relays; <kbd>Neu in 0.9.34</kbd> einer neuen nur mit deiner Erlaubnis |

<kbd>Neu in 0.9.16</kbd> Mit [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#update-session) verschiebt ein Agent eine Session in eine
Gruppe (per ID oder Name) oder nimmt sie mit `"none"` heraus. <kbd>Neu in 0.9.34</kbd>
Ein neuer Name legt nur mit deiner Erlaubnis eine Gruppe an, wie oben; ohne sie
ändert sich nichts. Von 0.9.27 bis 0.9.33 wurde ein neuer Name abgelehnt, und
vor 0.9.27 legte er eine neue Gruppe an. Eine Session zu verschieben, die die
eigene Konversation des Agents nicht gestartet hat, braucht einmal pro
Konversation dein **Allow** (Erlauben).

- **Eine Gruppe, die du angelegt hast, entfernt ein Agent nie.** Nimmt ein
  Agent ihre letzte Session heraus, bleibt die Gruppe als **group · empty** (Gruppe · leer) in
  der Liste. Benenne sie über ihr Menü um oder löse sie auf (Rechtsklick, oder
  auf dem Handy lange drücken); nichts entfernt sie von selbst, und Agents
  können sie weiterhin nennen.
- **Eine Gruppe, die entstand, als ein Agent Sessions startete**,
  verschwindet, sobald sie leer ist, <kbd>Neu in 0.9.34</kbd> ebenso eine Gruppe, die ein
  Agent mit deiner Erlaubnis angelegt hat.

Umbenennen, Auflösen und Umordnen von Gruppen bleibt deine Sache.
<kbd>Neu in 0.9.34</kbd> Agents legen Gruppen nur mit deiner Erlaubnis an; von 0.9.27 bis
0.9.33 hast nur du sie angelegt.

<a id="by-provider"></a>

## Nach Provider

Nichts unterscheidet sich je Provider. Jede Session kann in einer Gruppe sein,
und ein Agent bei jedem Provider, der das Tool [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29) hat, setzt die
Sessions, die er startet, in eine.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/sessions/session-groups/">oar.sh/de/docs/sessions/session-groups/</a>. Änderungen hier werden überschrieben.</sub>
