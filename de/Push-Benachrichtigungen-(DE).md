<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Push-notifications) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Notificaciones-push-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%83%E3%82%B7%E3%83%A5%E9%80%9A%E7%9F%A5-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E9%80%81%E9%80%9A%E7%9F%A5-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8E%A8%E6%92%AD%E9%80%9A%E7%9F%A5-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Push-Benachrichtigungen sagen dir, wann ein Agent dich braucht oder fertig ist,
während OAR nicht vor dir geöffnet ist: Eine Frage wartet, ein Turn ist
fertig, ein Plan ist bereit. Sie sind standardmäßig aus, und du schaltest sie
auf jedem Gerät einzeln ein.

Dein eigenes Relay schickt sie über den Push-Dienst des Herstellers deines
Browsers an deine Geräte, mit eigenem Web-Push-Versand und eigenen
VAPID-Keys. Kein OAR-Server ist beteiligt. Das Relay erzeugt die Keys beim
ersten Start und hält sie in seiner Datenbank, sodass sie Neustarts überstehen.
Der Text einer Benachrichtigung ist nur das, was du unter
[Was eine Benachrichtigung zeigt](#content) erlaubst: standardmäßig eine
allgemeine Zeile ohne jeden Text aus der Konversation.

<kbd>Neu in 0.9.29</kbd> Das Relay verschlüsselt und signiert die Benachrichtigungen
selbst, ohne das Paket `web-push`, das frühere Versionen genutzt haben. Es gibt
nichts einzurichten: Die Keys bleiben die aus der Datenbank, und Geräte, die
vor dem Update Benachrichtigungen bekommen haben, bekommen sie weiterhin.

<kbd>Neu in 0.9.42</kbd> Ein [Telegram-Bot](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) kann die
Antworten, Ask-Karten und Fehler deiner Sessions zusätzlich in einen
Telegram-Chat schicken. Der Web-Push bleibt, wie er ist.

<a id="needs"></a>

## Was du brauchst

- **Eine sichere Seite.** Öffne OAR über HTTPS oder auf `localhost`. Unter jeder
  anderen Adresse bietet der Browser kein Push an, und die
  Benachrichtigungseinstellungen sagen „Push requires a secure context. Open the
  app over HTTPS (or localhost) to enable notifications on this device.“
  Dieselbe Regel steht unter [Als App installieren](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29).
- **Einen Browser mit Web Push.** Er braucht Service Worker, die Push API und
  die Notification API. Sonst sagen die Einstellungen „This browser does not
  support Web Push notifications.“ (oder „...service workers, which push
  notifications require.“).
- **Dasselbe auf jedem System.** OAR prüft diese Browserfunktionen und sonst
  nichts; eine eigene iOS-Regel gibt es nicht. Bietet der Browser deines iPhones
  oder iPads sie nicht an, sagen das die Benachrichtigungseinstellungen.

<a id="setup"></a>

## Einschalten

Mach das auf jedem Gerät, das Benachrichtigungen bekommen soll. Die Einstellung
wird pro Gerät gespeichert; sie im Browser deines Laptops einzuschalten, bewirkt
nichts für dein Handy.

1. Öffne [**Settings → Notifications**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#notifications) (Einstellungen → Benachrichtigungen).
2. Schalte **Enable push notifications on this device** (Push-Benachrichtigungen auf diesem Gerät aktivieren) ein.
3. Erlaube Benachrichtigungen, wenn der Browser fragt. Die Abfrage erscheint nur
   nach einem Klick auf den Schalter, nie beim Laden der Seite.
4. Die Statuszeile lautet „Push notifications are enabled on this device. They
   are only sent while no device has the app open.“, und die übrigen
   Bedienelemente werden freigegeben. (Genau gilt: Kein Gerät zeigt OAR sichtbar
   im Vordergrund; siehe [Wann keine Benachrichtigung gesendet wird](#suppressed).)
5. Wähl die Ereignisse und was die Benachrichtigungen zeigen (unten).

Einen Button für eine Testbenachrichtigung gibt es nicht. Um zu prüfen, ob es
funktioniert, lass OAR im Hintergrund (oder schließ seinen Tab) und lass einen
kurzen Turn fertig werden.

Schaltest du den Schalter wieder aus, bleibt das Gerät in der Liste, markiert
als *disabled* (deaktiviert), und bekommt nichts mehr. Wieder einschalten wirkt
sofort.

<a id="devices"></a>

### Die Geräteliste

Unten im Tab listet **Devices** (Geräte) jedes Gerät, das auf diesem Relay
abonniert ist, die jüngste Änderung zuerst. Eine Zeile zeigt:

- den Gerätenamen, zum Beispiel `Android Chrome`; er ergibt sich aus Browser und
  System, sonst *Unnamed device* (Unbenanntes Gerät). Dazu kommen *(this device)*
  (dieses Gerät) bei deinem eigenen und *disabled*, wo es ausgeschaltet ist;
- **Last delivery** (Letzte Zustellung): wann zuletzt eine Benachrichtigung
  angekommen ist, oder *never* (nie), dazu den letzten Fehler, falls der letzte
  Versuch gescheitert ist.

**Rename** (Umbenennen) fragt nach einem neuen Namen (bis zu 80 Zeichen).
**Revoke** (Widerrufen) fragt nach einer Bestätigung, entfernt das Gerät vom
Relay und entfernt auf dem Gerät, das du gerade benutzt, auch sein Abonnement
aus dem Browser. Ein anderes Gerät, das du von hier aus widerrufst, bekommt
sofort nichts mehr, aber seinem Browser kann von hier aus nichts mitgeteilt
werden: Der Browser behält sein eigenes Abonnement, bis du es dort entfernst.
Öffne auf diesem Gerät **Settings → Notifications**; der Schalter steht auf
aus. Schalte ihn wieder ein, um Benachrichtigungen zu bekommen, oder entferne
die Benachrichtigungsberechtigung der Seite in den Website-Einstellungen dieses
Browsers, um das Abonnement endgültig zu verwerfen.

<a id="events"></a>

## Die Ereignisse

Jedes Ereignis hat einen eigenen Schalter unter **Notify about** (Benachrichtigen
bei). Die Schalter gehören zum Gerät, sodass sich Handy und Laptop
unterscheiden können.

| Schalter | Standard | Titel der Benachrichtigung | Kommt, wenn |
|---|---|---|---|
| **Questions from the agent** (Rückfragen des Agents) | An | Claude needs your input (Claude braucht deine Eingabe) | Ein Agent dir eine Frage stellt und eine [Rückfrage-Karte](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) auf Antwort wartet. <kbd>Neu in 0.9.20</kbd> Auch eine Karte, auf die ein Turn auf einem [gekoppelten Relay](#paired-relays) wartet. |
| **Turn completed** (Turn abgeschlossen) | An | Turn completed | Ein Turn fertig wird (eine Nachricht, die in einen schon laufenden Turn eingeflossen ist, sendet keine eigene). Siehe [Während ein Turn läuft](https://github.com/oar-sh/oar/wiki/W%C3%A4hrend-ein-Turn-l%C3%A4uft-%28DE%29#away). |
| **Turn failed** (Turn fehlgeschlagen) | An | Turn failed | Ein Turn scheitert. Ein Turn, den du gestoppt hast, zählt als gescheitert. |
| **Boards (plan reviews)** (Boards, Plan-Prüfungen) | An | Plan ready for review (Plan bereit zur Prüfung) | Ein Agent ein [Plan-Board](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29#notifications) zur Prüfung vorlegt. |
| **CLI went offline** (CLI ist offline gegangen) | Aus | CLI offline | Das Relay seine Verbindung zum CLI-Host verliert. |
| **Host suspend fired or was dropped** (Host-Ruhezustand ausgelöst oder verworfen) | An | Host suspend (Host-Ruhezustand) | Ein eingereihter [Host-Ruhezustand](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29) ausgelöst wird oder verworfen wird, weil das Relay herunterfährt oder neu startet. |
| **A new browser signed in (sent even while the app is open)** (Ein neuer Browser hat sich angemeldet, auch bei offener App gesendet) <kbd>Neu in 0.9.27</kbd> | An | New browser signed in (Neuer Browser angemeldet) | Ein anderer Browser sich mit dem Relay-Token, einem Anmeldelink oder über das Terminal bei diesem Relay anmeldet. Gesendet, bevor die Anmeldung abgeschlossen ist, auch während ein Gerät OAR im Vordergrund hat, nie an das Gerät des neuen Browsers. Sie hat eine Aktion **Sign it out** (Abmelden), und ein Tippen öffnet **Settings → Security** (Einstellungen → Sicherheit). Mehrere innerhalb von 5 Minuten ersetzen einander, ohne erneut zu klingeln. Siehe [Hinweise auf neue Anmeldungen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** (Relay pausiert, seine Platte nimmt nichts mehr an, und wieder aufgenommen) <kbd>Neu in 0.9.46</kbd> | An | Relay on hold (Relay pausiert); Relay resumed (Relay wieder aufgenommen) | Das Relay in die [Speicherpause](https://github.com/oar-sh/oar/wiki/Fehlerbehebung-%28DE%29#storage-hold) geht (höchstens eine alle 15 Minuten), und noch einmal, wenn es weiterläuft. |
| **Queued relay restart waited its maximum time** (Eingereihter Relay-Neustart hat die Höchstzeit gewartet) <kbd>Neu in 0.9.13</kbd> | An | Relay restart waiting (Relay-Neustart wartet) | Ein eingereihter [Relay-Neustart](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#max-wait) seine Höchstzeit gewartet hat und fragt, ob jetzt neu gestartet, weiter gewartet oder abgebrochen werden soll. |

> [!NOTE]
> **Der Titel von Rückfrage-Benachrichtigungen**
>
> Eine Rückfrage-Benachrichtigung nennt den Provider, der fragt, zum Beispiel
> „Claude needs your input“. Ist der Provider der Konversation nicht bekannt,
> lautet sie „An agent needs your input“.

<a id="paired-relays"></a>

### Karten auf gekoppelten Relays <kbd>Neu in 0.9.20</kbd>

Eine Karte, auf die ein Turn auf einem [gekoppelten Relay](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29)
wartet, eine Freigabe oder eine Rückfrage, an der der Turn hängt, benachrichtigt
dich insgesamt einmal. Eine Plan-Karte und eine Frage, die nicht blockiert,
gehören nicht dazu.

- Das eigene Relay der Karte sendet wie immer an die Geräte, die dort
  eingerichtet sind.
- Hat dieser Push keines deiner Geräte erreicht, sendet ihn stattdessen das
  erste gekoppelte Relay mit eingeschaltetem Push, das die Karte prüft. Das ist
  der Fall, wenn auf dem Relay der Karte kein Gerät eingerichtet ist oder jedes
  Senden fehlschlug. Ein Gerät, auf dem jenes Relay im Vordergrund offen ist,
  gilt als erreicht.
- Ihr Titel ist `Approval waiting on relay "build-box"` oder
  `A question waits on relay "build-box"`. Sie hat keine Antwort-Buttons; ein
  Tippen darauf öffnet die Session auf jenem Relay.
- Sie folgt dem Schalter **Questions from the agent** und den Einstellungen
  unter [Was eine Benachrichtigung zeigt](#content). Steht **Message preview**
  (Nachrichtenvorschau) auf **None (generic text)** (Keine, allgemeiner Text),
  nennt der Text einer Freigabe nur ihre Art, etwa `New
  session · the session waits`. Mit Vorschau ist es die Zusammenfassungszeile
  der Karte, etwa `New session requested by 'Release lead': Review server, claude-sonnet-5-5`.
  Der Titel nennt die Session nur, wenn **Include conversation title** (Titel
  der Konversation einschließen) eingeschaltet ist.

Ein Relay prüft seine gekoppelten Relays etwa alle 20 Sekunden, auch wenn kein
Browser offen ist. Beide Relays brauchen OAR 0.9.20 oder neuer: Ein älteres
Relay sendet nie die Karte eines anderen Relays.

<kbd>Neu in 0.9.27</kbd> Jedes Relay hat seine eigene Anmeldung und seine eigenen
Push-Geräte. Um Push für ein gekoppeltes Relay von diesem Browser aus
einzuschalten, nutze **Settings → Relays → This browser on your paired relays →
Turn on push there** (Einstellungen → Relays → Dieser Browser auf deinen
gekoppelten Relays → Push dort einschalten), das den Tab **Notifications** jenes
Relays in einem neuen Fenster öffnet; **Sign in there** (Dort anmelden) meldet
dich vorher an. Ein Relay auf demselben Host wie diese Seite mit einem anderen
Port teilt sich das Anmelde-Cookie dieses Browsers, und die beiden melden sich
gegenseitig ab; die Liste warnt davor.

<a id="suppressed"></a>

### Wann keine Benachrichtigung gesendet wird

- **Solange ein Gerät OAR im Vordergrund hat.** Zeigt eines deiner Geräte OAR
  auf dem Bildschirm, wird an kein Gerät etwas gesendet. <kbd>Neu in 0.9.27</kbd> Die
  einzige Ausnahme ist eine neue Anmeldung, die immer gesendet wird. Eine sichtbare Seite
  meldet das dem Relay alle 30 Sekunden, und das Relay zählt ein Gerät noch 90
  Sekunden nach seiner letzten Meldung als aktiv. Eine Seite, die verborgen
  wird, meldet das sofort. Kann das Relay es nicht feststellen, sendet es nicht.
- **Für einen Turn, den ein anderer Agent gestartet hat.** Schickt ein Agent auf
  einem anderen Relay (oder eine von einem Agent gestartete Session) einer
  Session einen Prompt, sendet dieser Turn weder *Turn completed* noch *Turn
  failed*: Der Agent ist der Wartende und berichtet dir selbst. Siehe
  [Nachrichten zwischen Agents](https://github.com/oar-sh/oar/wiki/Nachrichten-zwischen-Agents-%28DE%29#notifications).
  Rückfragen erreichen dich weiterhin.
- **Für einen Turn, der auf Relay-Ereignisse antwortet.** Ein Turn, den ein
  Relay-Ereignis gestartet hat, sendet aus demselben Grund keins von beiden; ein
  beobachtender Agent, der auf Ereignisse antwortet, sendet selbst einen Push,
  wenn etwas wichtig ist. Rückfragen bleiben unverändert.
- **Ereignisse, die du auf diesem Gerät ausgeschaltet hast**, oder ein Gerät,
  das ausgeschaltet ist.

Eine Benachrichtigung, die nicht sofort zugestellt werden kann, hält der
Push-Dienst bis zu 12 Stunden vor.

<a id="content"></a>

## Was eine Benachrichtigung zeigt

Drei Einstellungen, ebenfalls pro Gerät, bestimmen, wie viel von der
Konversation das Relay verlässt.

| Einstellung | Standard | Optionen |
|---|---|---|
| **Include conversation title** | Aus | Eingeschaltet lautet der Titel „Turn completed — *conversation title*“, der ganze Titel, gekürzt auf 120 Zeichen. |
| **Message preview** | None (generic text) | **None (generic text)**, **Truncated** (Gekürzt), **Full text** (Volltext). |
| **Preview length (characters)** (Vorschaulänge in Zeichen) | 80 | 20 bis 500. Nur mit **Truncated** verwendet, das beim Kürzen „…“ anhängt. |

Steht **Message preview** auf **None (generic text)**, ist der Text eine feste
Zeile:

| Ereignis | Text ohne Vorschau |
|---|---|
| Question (Rückfrage) | The agent asked a question. |
| Turn completed | The agent finished its turn. |
| Turn failed | The agent turn failed. |
| Plan ready (Plan bereit) | The agent posted a board for review. |
| CLI offline | The relay lost its connection to the CLI host. |
| Host suspend | The queued host suspend changed state. |
| Relay restart waiting | The queued relay restart has waited its maximum time. |

Mit Vorschau ist der Text der Text der Frage, die Antwort (oder der Fehlertext
eines gescheiterten Turns) oder der Titel des Plan-Boards. **Full text** wird
bei 2000 Zeichen gekürzt.

Die Benachrichtigung trägt außerdem ein paar Kennungen, die die App braucht, um
die richtige Konversation zu öffnen (Konversation, Frage, Board oder
Nachricht). Die kurzen Antwortmöglichkeiten einer Frage reisen ebenfalls mit,
unabhängig von der Vorschau-Einstellung, denn aus ihnen werden die Buttons
(siehe [Aus der Benachrichtigung antworten](#answering)).

Drei Ereignisse ignorieren die Vorschau-Einstellung. **CLI went offline** zeigt
immer seine feste Zeile. **Host suspend fired or was dropped** zeigt immer seine
eigene Meldung („All agents finished; the host is suspending now.“ oder „Queued
host suspend dropped: relay ...“). **Queued relay restart waited its maximum
time** zeigt ebenfalls immer seine eigene Meldung, etwa „The queued relay
restart has waited 30 min for 2 sessions. Restart now, keep waiting or cancel
it.“.

Für mehr Privatsphäre lass Titel und Vorschau aus: Dann steht nichts aus deinen
Konversationen in der Benachrichtigung.

<a id="tapping"></a>

## Auf eine Benachrichtigung tippen

Ein Tippen auf eine Benachrichtigung öffnet OAR in dieser Konversation (eine
Benachrichtigung ohne Konversation, etwa *CLI offline*, öffnet OAR selbst). Ist
OAR schon in einem Fenster offen, kommt dieses Fenster nach vorn und zeigt die
Konversation; sonst öffnet sich ein neues Fenster. Jedes Ereignis bekommt eine
eigene Benachrichtigung: Sie stapeln sich und ersetzen einander nicht.

<a id="answering"></a>

### Aus der Benachrichtigung antworten

Eine Rückfrage-Benachrichtigung kann Buttons für die Antwortmöglichkeiten der
Frage tragen:

- bis zu drei Möglichkeiten und nicht mehr Buttons, als dein Gerät zeigt;
- eine Möglichkeit mit mehr als 120 Zeichen bekommt keinen Button, und die
  Beschriftung eines Buttons wird auf 40 Zeichen gekürzt (gesendet wird die
  vollständige Möglichkeit);
- ein Tippen auf einen Button schickt diese Antwort an das Relay, ohne OAR zu
  öffnen, solange die Frage noch wartet und der Browser beim Relay angemeldet
  ist.

Kommt die Antwort nicht an (die Frage wurde anderswo beantwortet, ist
abgelaufen, oder du bist offline), öffnet das Tippen stattdessen die
Konversation, damit du siehst, warum. <kbd>Neu in 0.9.27</kbd> Ein abgemeldeter Browser
zeigt *Signed out, open OAR*: Öffne OAR und melde dich erneut an. Siehe [Rückfrage-Karten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29).

<a id="devices-and-addresses"></a>

## Mehrere Geräte, abgelaufene Abonnements, eine neue Adresse

- **Mehrere Geräte.** Jedes Gerät, das du eingeschaltet hast, bekommt jede
  Benachrichtigung, deren Ereignis dort eingeschaltet ist. Die
  Vordergrund-Regel gilt für alle zusammen.
- **Ein abgelaufenes Abonnement.** Meldet der Push-Dienst, dass ein Abonnement
  nicht mehr existiert, entfernt das Relay das Gerät von selbst aus der Liste.
  Ein Gerät, das aus einem anderen Grund immer wieder scheitert, wird nach 8
  gescheiterten Sendungen in Folge entfernt. Schalte die Einstellung auf diesem
  Gerät wieder ein, um es neu zu abonnieren.
- **Nachdem sich die Adresse des Relays geändert hat.** Ein Abonnement gehört zu
  der Seite, auf der du es eingeschaltet hast. Öffne OAR auf jedem Gerät unter
  der neuen Adresse und sieh unter **Settings → Notifications** nach: Ein Gerät,
  das dort nicht abonniert ist, zeigt den Schalter aus. Der alte Eintrag bleibt
  in der Liste, bis du ihn mit **Revoke** entfernst oder der Push-Dienst ihn als
  verschwunden meldet. Das Relay behält seine Push-Keys über Neustarts hinweg,
  sodass ein Neustart unter derselben Adresse keine neue Einrichtung braucht.

<a id="troubleshooting"></a>

## Fehlerbehebung

| Problem | Ursache und Lösung |
|---|---|
| Der Schalter ist ausgegraut, und der Status sagt, Push braucht einen sicheren Kontext | Die Seite läuft nicht über HTTPS oder `localhost`. Öffne das Relay über HTTPS, zum Beispiel über einen Reverse Proxy oder einen Tunnel. |
| Der Status sagt, der Browser unterstützt kein Web Push oder keine Service Worker | Nimm einen Browser, der sie unterstützt. Bis dahin bleibt der Schalter aus. |
| Keine Berechtigungsabfrage erscheint | Die Abfrage erscheint erst nach einem Klick auf den Schalter. Sagt der Status „Notifications are blocked for this site“, erlaube Benachrichtigungen für die Seite in den Website-Einstellungen des Browsers und öffne dann den Einstellungsdialog neu. |
| Benachrichtigungen kommen nicht mehr an | Prüfe **Last delivery** und den letzten Fehler in der Geräteliste. Stell sicher, dass das Gerät nicht als *disabled* markiert ist, der Schalter des Ereignisses an ist und der Browser Benachrichtigungen noch erlaubt. Fehlt das Gerät in der Liste, schalte die Einstellung wieder ein. |
| Nichts kommt an, obwohl die Einstellung an ist | Vielleicht hat ein anderes Gerät OAR vor dir geöffnet; das unterdrückt alle Geräte. Schließ es oder verbirg es und warte einen Moment. |
| Benachrichtigungen kommen an, obwohl OAR auf einem anderen Gerät offen ist | Das Relay zählt ein Gerät nur als aktiv, solange seine Seite sichtbar ist und sich in den letzten 90 Sekunden gemeldet hat. Ein offener, aber verborgener Tab, ein gesperrtes Handy oder eine abgebrochene Verbindung zählen nicht. |
| Die Benachrichtigung enthält keinen Text aus der Konversation | **Message preview** steht auf **None (generic text)**, dem Standard. Wähl **Truncated** oder **Full text**. |
| Ein Turn ist fertig, und kein *Turn completed* kam an | Der Turn wurde von einem anderen Agent gestartet oder hat auf ein Relay-Ereignis geantwortet, oder **Turn completed** ist auf diesem Gerät aus. |
| Die Antwort-Buttons fehlen | Die Frage hat keine Antwortmöglichkeiten, sie sind länger als 120 Zeichen, oder dein Gerät zeigt weniger Buttons. Eine Karte auf einem gekoppelten Relay hat sie nie. Tippe auf die Benachrichtigung und antworte in OAR. |

Siehe auch [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#notifications) für die Liste der
Bedienelemente und [Pause am Nutzungslimit](https://github.com/oar-sh/oar/wiki/Wenn-ein-Nutzungslimit-erreicht-ist-%28DE%29#notifications)
dafür, wie ein pausierter Turn benachrichtigt.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/devices/notifications/">oar.sh/de/docs/devices/notifications/</a>. Änderungen hier werden überschrieben.</sub>
