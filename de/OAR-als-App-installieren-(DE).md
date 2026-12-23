<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Install-OAR-as-an-app) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Instalar-OAR-como-app-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%97%E3%81%A6%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%B0%86-OAR-%E5%AE%89%E8%A3%85%E4%B8%BA%E5%BA%94%E7%94%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8A%8A-OAR-%E5%AE%89%E8%A3%9D%E6%88%90-App-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Die OAR-Weboberfläche ist eine Progressive Web App (PWA). Installiert bekommt
sie ein eigenes Icon und ein eigenes Fenster und startet ohne Adressleiste und
Tabs des Browsers. Es ist dieselbe Weboberfläche, die der Browser zeigt, geliefert
von deinem Relay: Auf dem Gerät ist sonst nichts zu installieren, und das Relay
behält alle Sessions.

<a id="needs"></a>

## Was es braucht

Die Installation und [Push-Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29) brauchen einen sicheren Kontext: Das Relay muss
über HTTPS oder über `localhost` erreicht werden. Ein Relay in deinem Netzwerk unter einer einfachen
`http`-Adresse reicht nicht. Das ist der übliche Grund, für ein Handy einen
Tunnel einzurichten: siehe [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29),
[SSH-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29) oder
[Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29). Ob und wie der Browser die
Installation dann anbietet, bestimmt der Browser.

<a id="install"></a>

## Installieren

Öffne das Relay im Browser des Geräts und melde dich zuerst an (siehe
[Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#open)). Dann:

| Gerät und Browser | So geht es |
|---|---|
| Android, Chrome | Öffne das Browsermenü (**⋮**) und wähl **Install app** (App installieren) oder **Add to Home screen** (Zum Startbildschirm hinzufügen). Meldet Chrome, dass die App schon installiert ist, öffne sie über den Launcher oder deinstalliere zuerst die alte Kopie. |
| iPhone und iPad, Safari | Öffne das Relay in Safari, tippe auf **Share** (Teilen) und wähl dann **Add to Home Screen**. |
| Desktop-Browser | Öffne das Browsermenü und wähl **Install app** (oder **Add to Home screen**, wo der Browser es so nennt). |

OAR hat außerdem einen eigenen **⬇**-Button, rechts im Header der
Konversationsliste, neben **+ New Chat** (Neuer Chat) und **Status** (auf einem schmalen Bildschirm öffnest du die Liste mit **☰**):

- Hat der Browser seine Installationsabfrage angeboten, lautet der Tooltip des
  Buttons *Install app to home screen*. Ein Druck darauf öffnet diese Abfrage.
  Nachdem du zugestimmt hast, zeigt OAR *Install accepted. The app will appear
  on your home screen.* und *App installed.*, sobald der Browser das meldet.
- Hat der Browser keine angeboten, lautet der Tooltip *Show install
  instructions*, und ein Druck auf den Button zeigt eine Meldung mit den
  Schritten für deine Plattform (iPhone und iPad, Android oder ein anderes
  Gerät), dieselben wie in der Tabelle oben.

In der installierten App ist der Button ausgeblendet, ebenso in einer [geteilten
Konversation](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29), wo keine Installation angeboten wird.

<a id="name"></a>

## Name und Icon

Den Namen der installierten App bestimmt **Settings → Relays → Relay name**
(Einstellungen → Relays → Relay-Name), siehe
[Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays). Er fasst bis zu 60 Zeichen;
solange er leer ist, heißt die App `OAR`. Die Beschriftung unter dem Icon ist
das erste Wort des Namens oder dessen erste 12 Zeichen, wenn das Wort länger
ist. Unter demselben Namen kennen [gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29)
dieses Relay.

Der Name ist auf dem Relay gespeichert und wird im Manifest der App an jeden
Browser und jede Adresse ausgeliefert, sodass LAN-Adresse und Tunnel-Adresse
übereinstimmen. Die App gehört zu der Adresse, von der aus sie installiert
wurde: Ein Relay hinter einem Reverse Proxy unter einem Pfadpräfix
(`remotePath`, siehe [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29)) ist eine eigene
App. Eine neue Installation übernimmt den Namen zum Zeitpunkt der Installation.
Eine auf Android schon installierte App bekommt einen neuen Namen über das
normale Manifest-Update von Chrome: Eine Bestätigungsabfrage zeigt den neuen
Namen, dann ändert sich die Beschriftung im Launcher. Was andere Systeme mit
einem geänderten Namen machen, liegt bei ihnen.

Das Icon folgt dem [**Theme**](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#theme): Day mode (Tagmodus) nutzt das helle Icon und einen weißen
Starthintergrund, Night mode (Nachtmodus) das dunkle Icon und einen dunklen. Nachdem du
das Theme geändert hast, aktualisiert sich der eigene Startbildschirm der
installierten App, wenn das System die App auffrischt; auf Android kann das
einen Tag dauern.

Um mehrere Relays auf einem Gerät auseinanderzuhalten, installiere jedes von
seiner eigenen Adresse und gib jedem einen anderen **Relay name**: Jede Adresse
ist eine eigene App mit eigenem Icon und eigener Beschriftung.

<a id="sign-in"></a>

## Anmelden in der App

Das Relay hält einen Browser mit einem Cookie angemeldet (siehe
[Erster Start](https://github.com/oar-sh/oar/wiki/Erster-Start-%28DE%29#open)). Hat die installierte
App keine gültige Anmeldung, zeigt sie das Anmeldefeld, **Enter your access
token to connect** (Gib dein Zugriffstoken ein, um dich zu verbinden). Füge das [Token](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#token) in das Feld **Access token** (Zugriffstoken) ein und drück **Connect** (Verbinden). <kbd>Neu in 0.9.27</kbd> Das Feld ist ein Formular,
dein Passwortmanager kann es also ausfüllen. Um die App ohne das Token
anzumelden, erzeuge in einem angemeldeten Browser unter **Settings → Security →
Sign in another device** (Einstellungen → Sicherheit → Weiteres Gerät anmelden)
einen Link und öffne ihn in der App; siehe
[Weiteres Gerät anmelden](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device). Ein neues Relay-Token
meldet die App nicht ab: Jeder Browser und jede installierte App hat eine
eigene Session, die **Settings → Security** auflistet.

<a id="behaviour"></a>

## Wie sich die App verhält

<a id="back"></a>

### Zurück-Taste und Zurück-Geste

Die Zurück-Taste oder -Geste des Systems schließt die installierte App nie
sofort. Zurück schließt den offenen Datei-Viewer (<kbd>Neu in 0.9.9</kbd>) oder
Subagent-Viewer. <kbd>Neu in 0.9.21</kbd> Es schließt auch ein offenes Menü, einen
Dialog, die Chat-Einstellungen des Eingabebereichs oder die
Konversationsliste und geht dann zurück durch die Konversationen, die du
geöffnet hast; auf dem Handy zeigt Zurück von der ersten die
Konversationsliste. Siehe [Zurück und vorwärts](https://github.com/oar-sh/oar/wiki/Zur%C3%BCck-und-vorw%C3%A4rts-%28DE%29).
Gibt es nichts mehr, wohin es zurückgehen kann, zeigt die App *Press back again
to close the app*; ein zweiter Druck, ohne die App dazwischen zu berühren,
schließt sie. Der Datei-Viewer ist unter [Zurück auf dem Handy
und in der installierten App](https://github.com/oar-sh/oar/wiki/Der-Datei-Viewer-%28DE%29#back) beschrieben, der
Subagent-Viewer unter [Der Subagent-Viewer](https://github.com/oar-sh/oar/wiki/Subagents-%28DE%29#viewer).

Vor deiner ersten Berührung lässt der Browser die App mit Zurück verlassen, und
eine Seite kann das nicht ändern. In einem Browser-Tab bleibt die Zurück-Taste
die des Browsers.

<a id="fullscreen"></a>

### Vollbild

Die App öffnet sich in einem eigenen, eigenständigen Fenster. Auf einem schmalen
Bildschirm fordert sie bei deiner ersten Berührung außerdem Vollbild beim System
an, wo das System es erlaubt. OARs eigener **⬇**-Installationsbutton und sein
Vollbild-Button sind in der App ausgeblendet. Die Seite nutzt den ganzen
Bildschirm, Notch eingeschlossen, und hält ihren Header unterhalb des oberen
sicheren Bereichs.

<a id="background"></a>

### Rückkehr aus dem Hintergrund

Ein kurzer App-Wechsel ändert nichts: Die App hält ihre Verbindung zum Relay
noch 45 Sekunden, nachdem sie in den Hintergrund gegangen ist. Danach schließt
sie die Verbindung. Wenn du zurückkommst, verbindet sie sich sofort neu und
liest die Konversationsliste und die aktuelle Konversation, die Modellliste,
den Zustand der Session-Worker sowie offene [Rückfragen](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) und [Plan-Boards](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) neu ein, sodass erscheint, was
in deiner Abwesenheit passiert ist, ohne dass du etwas tun musst. Dasselbe
passiert, wenn das Gerät wieder online ist oder aus dem Ruhezustand aufwacht.
Solange das Relay nicht erreichbar ist, ist der [Statuspunkt](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#status-dot)
links im Header der Konversationsliste grau, und sein Tooltip lautet *Web
relay unreachable*; die App versucht es weiter.

Solange die App im Vordergrund ist, teilt sie das dem Relay mit, und das Relay
sendet Push-Benachrichtigungen nur, wenn kein Gerät die App vorne hat.

<a id="updates"></a>

## Updates

Die Weboberfläche liefert das Relay aus, also ändert ein Update von OAR auf dem
Relay-Host auch die Oberfläche. Die installierte App behält eine Kopie ihrer
Shell, lädt die Seite und ihre Skripte aber zuerst vom Relay, wann immer sie es
erreicht. Findet sie beim Start eine neuere Version, wechselt sie ohne
Nachfrage dorthin; schlägt das einmal fehl, entfernt sie ihre gespeicherte
Shell und lädt neu. Du installierst nicht neu.

<a id="limits"></a>

## Grenzen

- Offline kann die App ihre gespeicherte Shell öffnen, aber alles, was das Relay
  braucht, funktioniert nicht: Konversationen, der Dateibrowser, das Senden
  einer Nachricht. Die Aufrufe der App an das Relay werden nie gespeichert.
- Die Installation braucht den sicheren Kontext, der unter
  [Was es braucht](#needs) beschrieben ist.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/devices/install-as-app/">oar.sh/de/docs/devices/install-as-app/</a>. Änderungen hier werden überschrieben.</sub>
