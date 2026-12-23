<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-relay-token-and-who-can-reach-the-relay) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%81%A8%E3%83%AA%E3%83%AC%E3%83%BC%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%A7%E3%81%8D%E3%82%8B%E7%AF%84%E5%9B%B2-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E4%BB%A4%E7%89%8C%E4%B8%8E%E8%B0%81%E8%83%BD%E8%AE%BF%E9%97%AE%E4%B8%AD%E7%BB%A7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC-token-%E8%88%87%E8%AA%B0%E8%83%BD%E9%80%A3%E5%88%B0%E4%B8%AD%E7%B9%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein Relay hat einen Besitzer und ein Relay-Token (das Anmeldefeld nennt es
Zugriffstoken). Wer es hat, hat die volle Kontrolle über das Relay und, über
dessen Agents, über das Benutzerkonto, unter dem das Relay läuft. <kbd>Neu in 0.9.27</kbd>
Browser, Agents und gekoppelte Relays besitzen es nicht mehr: Jeder bekommt
eigene Zugangsdaten mit weniger Reichweite, beschrieben auf
[Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29). Diese Seite erklärt, woher das Token kommt, wie
ein Browser oder ein Skript es vorlegt, wer sich überhaupt verbinden kann, was
ohne Token erreichbar ist und was zu tun ist, wenn es durchsickert.

<a id="token"></a>

## Das Token

`oar setup` erzeugt das Token (43 zufällige Buchstaben, Ziffern, `-` und `_`,
seit 0.9.27 nach dem Präfix `oaro1_`). <kbd>Neu in 0.9.27</kbd> Das Relay behält nur
seinen SHA-256-Hash, in `relay-secrets.json` in seinem Datenordner, außerhalb
von Windows nur für dich lesbar: nicht in `config.json`, der Umgebung, der
Befehlszeile oder den Logs. Ein Token aus einer früheren Version funktioniert
weiter; der erste Start von 0.9.27 verschiebt ein `authToken`, das er in
`config.json` findet, dorthin und nimmt es aus der Config. Siehe
[Wo Geheimnisse liegen](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#secrets).

`oar setup` zeigt in einem Terminal ein neues Token einmal an, mit einer
Anmeldeadresse und einem QR-Code: Bewahre es in deinem Passwortmanager auf.
Ohne Terminal (ein Dienst, ein Skript, ein Agent) gibt nichts ein Token aus,
denn diese Ausgabe landet in Logs, die Agents lesen können.
[`oar url`](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#url) gibt die Adresse ohne Token aus;
`oar url --sign-in` gibt stattdessen einen einmaligen Anmeldelink aus. Hast du
kein Token und keinen Browser mehr, der angemeldet ist, führ
`oar setup --new-token` in einem Terminal auf dem Relay-Host aus.

Ein `--token <value>` in der Befehlszeile des Relays wird nur beim allerersten
Start gelesen, wenn noch kein Token gespeichert ist. Danach wird es mit einer
Warnung ignoriert, denn andere Prozesse auf dem Host können eine Befehlszeile
lesen.

<a id="present"></a>

### Wege, es vorzulegen

| Weg | Genutzt von |
|---|---|
| Das Anmeldefeld, **Enter your access token to connect** (Gib dein Zugriffstoken ein, um dich zu verbinden), dann **Connect** (Verbinden) | Einem Browser, der nicht angemeldet ist. Ein falsches Token zeigt *Invalid token* (Ungültiges Token); ein leeres Feld zeigt *Please enter a token* (Bitte gib ein Token ein). Das Feld ist ein Formular, das dein Passwortmanager ausfüllen kann |
| Der Teil `?token=` der Seitenadresse | Einem Browser, beim ersten Mal. Die Seite nimmt das Token aus der Adressleiste und tauscht es gegen eine [Browser-Session](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions). <kbd>Neu in 0.9.11</kbd> Das funktioniert nur bei der Seitenadresse: API-, Datei- und Asset-Adressen nehmen kein `?token=` an |
| Ein Anmeldelink, `?signin=…` | <kbd>Neu in 0.9.27</kbd> Einem weiteren Browser, einmal, innerhalb von 10 Minuten, ohne das Token. Siehe [Weiteres Gerät anmelden](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device) |
| Ein Header `Authorization: Bearer <token>` | Skripten und API-Aufrufen. Er erzeugt keine Browser-Session. Auf dem Relay-Host nutzen Skripte stattdessen ein [Agent-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens) |

Das Token wird nie aus dem Body einer Anfrage gelesen und seit 0.9.11 auch
nicht aus ihrer Query. Trägt eine Anfrage sowohl einen Header als auch das
Cookie, nimmt das Relay den Header. Ein falscher Wert wird nicht übersprungen:
Ein falscher Header wird abgelehnt, auch wenn das Cookie stimmt.

> [!WARNING]
> **Ein Token in der Adresse**
>
> Die erste Anfrage nach der Seite, `/?token=...`, trägt das Token in ihrer
> Adresse. Das Token kann also im Verlauf des Browsers landen, in den Logs eines
> Reverse Proxys oder Tunnels vor dem Relay und überall, wohin du die Adresse
> kopierst. Die Seite entfernt es nach dem Laden aus der Adressleiste, und keine
> andere Anfrage nimmt das Token aus der Adresse. Nimm wo möglich lieber das
> Anmeldefeld oder einen [Anmeldelink](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#another-device).

> [!NOTE]
> **Skripte, die `?token=` nutzten**
>
> Bis 0.9.10 nahm das Relay `?token=` bei jeder Anfrage an. Ein Skript, das damit
> API-, Datei- oder Asset-Adressen abruft, bekommt jetzt `401`: Schick
> stattdessen `Authorization: Bearer <token>`. Siehe
> [Upgrade-Hinweise](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#upgrade-0-9-11).

<a id="cookie"></a>

### Das Anmelde-Cookie

<kbd>Neu in 0.9.27</kbd> Das Cookie, `copilot_auth`, enthält die Session des Browsers,
nie das Token. Es ist HttpOnly, Skripte der Seite können es also nicht lesen,
`SameSite=Lax`, host-only (andere Hosts derselben Domain bekommen es nicht) und
`Secure`, wenn das Relay über HTTPS erreicht wird, auch hinter einem
TLS-Proxy, dem das Relay [vertraut](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#trustproxy).
Eine Session hält 30 Tage nach ihrer letzten Nutzung und höchstens 400 Tage.
Mit dem Cookie schickt die Seite auch den Proof-Key der Session; das Cookie
allein öffnet nur die Anhänge, erzeugten Bilder und Medien, die ein Browser
von sich aus lädt. Eine Datei nach Pfad braucht den Proof-Key oder eine
Dateiberechtigung, `k`, die die Seite der Adresse der Datei für höchstens
10 Minuten hinzufügt. Siehe [Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions).

Ein Schreibzugriff, der mit dem Cookie von einer anderen Website kommt, auch
von einer Seite auf einem anderen Port des Relay-Hosts oder einem
Geschwister-Host derselben Domain, bekommt `403
AUTH_CROSS_SITE`. Weitere Origins, unter denen ein Proxy das Relay ausliefert,
trägst du in [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#allowedorigins) ein.

<a id="revoke"></a>

### Abmelden und ein Gerät sperren

<kbd>Neu in 0.9.27</kbd> **Settings → Security** (Einstellungen → Sicherheit) listet
jeden angemeldeten Browser, mit **Sign out** (Abmelden) pro Browser, **Sign out
all other browsers** (Alle anderen Browser abmelden) und **Sign out this
browser** (Diesen Browser abmelden). Ein dort abgemeldeter Browser verliert
seine Live-Verbindung und seine Push-Benachrichtigungen sofort. Siehe
[Settings → Security](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#settings). Abmelden ändert das Token nicht.

<a id="rotate"></a>

### Das Token rotieren

<kbd>Neu in 0.9.27</kbd> Nutze **Generate new relay token** (Neues Relay-Token erzeugen)
unter **Settings → Security** oder, in einem Terminal auf dem Relay-Host:

```bash
oar setup --new-token
```

`oar setup --new-token` braucht ein Terminal, verlangt, dass du `NEW` tippst,
zeigt das neue Token einmal an und startet das Relay neu (siehe
[oar setup](https://github.com/oar-sh/oar/wiki/Der-Befehl-oar-%28DE%29#setup)). So oder so:

- **Das alte Token funktioniert sofort nicht mehr.** Ein Skript oder ein
  gekoppeltes Relay, das es noch schickt, bekommt `401`.
- **Angemeldete Browser bleiben angemeldet**, und Agents, ihre Tokens und die
  Session-Worker laufen weiter.
- **Gekoppelte Relays**, die sich mit einem eigenen Key anmelden, funktionieren
  weiter. Ein Relay, das noch mit dem Token dieses Relays aufruft (ein OAR vor
  0.9.27), braucht den neuen Kopplungslink; siehe
  [Ein neues Relay-Token erzeugen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#rotate).
- **Geteilte Links und Preview-Links** haben eigene Tokens und sind nicht
  betroffen.

Um zusätzlich jeden Browser auszusperren, erzeuge das neue Token, melde dich
damit an und nutze dann **Sign out all other browsers**.

<a id="network"></a>

## Wer sich überhaupt verbinden kann

`localhostOnly` in der Config entscheidet, wo das Relay lauscht:

| `localhostOnly` | Setup-Option | Das Relay lauscht auf | Erreichbar von |
|---|---|---|---|
| `true` (Standard) | `oar setup --local` oder Antwort 1 | `127.0.0.1` | Nur diesem Rechner |
| alles andere | `oar setup --lan` oder Antwort 2 | `0.0.0.0` (alle Schnittstellen) | Jedem Gerät, das die Adresse und den Port des Rechners erreicht |

Nur der Boolean `true` und der Text `"true"` (beliebige Groß- und
Kleinschreibung) zählen als lokal. `false`, `null`, `1`, `"yes"` und jeder
andere Wert öffnen das Relay für das Netzwerk; der Standard gilt nur, wenn der
Key fehlt. `oar setup` schreibt den Key als `true` oder `false`. Eine Änderung
braucht `oar restart`.

`oar setup`, `oar url` und `oar status` lesen den Key anders: Für sie zählt nur
der Boolean `false` als LAN-Zugriff, und `oar doctor` zeigt
`localhostOnly: no` nur bei `false`. Mit einem Wert wie `null` oder `"no"`
lauscht das Relay auf allen Schnittstellen, während diese Befehle *this machine
only* (nur dieser Rechner) melden. Setz den Key nur auf `true` oder `false`.
Siehe [config.json](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29).

Im LAN ist das Token die einzige Schranke: Das Relay prüft nicht, woher eine
Anfrage kommt. Mit dem Zugriff *this machine only* kann sich ein Handy erst
verbinden, wenn du den LAN-Zugriff einschaltest oder einen [Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) nutzt. `localhostOnly`
wirkt sich nicht auf die verwalteten Tunnel aus, die vom Rechner nach außen
verbinden.

Ein Relay hinter einem [Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29) oder Tunnel auf demselben Rechner kann
*this machine only* bleiben. Welchen Proxys das Relay die `X-Forwarded-*`-Header
glaubt, legt `trustProxy` fest (Standard `loopback`); davon hängt ab, ob es eine
Verbindung als HTTPS behandelt und das Cookie als `Secure` markiert.

<a id="table"></a>

## Was das Token braucht

Alles, was deine Konversationen, Dateien, Einstellungen oder Agents liest oder
ändert, braucht das Token, oder seit 0.9.27 Zugangsdaten, die das Relay
stattdessen ausgegeben hat: eine Browser-Session, ein Agent-Token oder den Key
eines gekoppelten Relays. Unten steht „das Token“ für jedes davon. Das hier
sind die Ausnahmen, und zwar alle.

| Pfad | Braucht das Token? | Was es liefert |
|---|---|---|
| `/` und `/index.html` | Nein | Die Web-App und ihr Anmeldefeld |
| Die Skript-, Style- und Icon-Dateien der Web-App, `/sw.js`, `/socket.io/socket.io.js` | Nein | Die App selbst, die keine deiner Daten enthält |
| `/manifest.webmanifest` | Nein | Das Installationsmanifest. Es trägt den [App-Namen](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29#name), den du in **Settings** (Einstellungen) setzt |
| `/shared/<link token>` | Nein | Die Seite einer [geteilten Konversation](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) |
| `/api/shared/<link token>` und seine Routen für Anwesenheit, Uploads und generierte Bilder | Nein, aber ein gültiges, nicht widerrufenes Link-Token | Nur-Lese-Zugriff auf genau diese Konversation. Siehe [Teilen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29) |
| Preview-Links auf dem Preview-Host | Nein, aber ein gültiges Preview-Token | Nur die App in der Preview; der Preview-Host liefert das Relay nicht aus. Siehe [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29) |
| `POST /api/telegram/<bot id>/webhook` | <kbd>Neu in 0.9.42</kbd> Nein, aber ein Bot im Webhook-Modus und sein Secret-Header | Ein Telegram-Update für diesen Bot. Alles andere, ein Bot im Polling-Modus eingeschlossen, bekommt dieselbe leere 401. Siehe [Webhook-Modus](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#webhook) |
| `/api/...` (alle anderen Routen) | Ja | Konversationen, Einstellungen, Dateien, Status, Previews, [Kopplung](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#pairing) |
| Die Live-Verbindung (Socket.IO) | Ja, und <kbd>Neu in 0.9.11</kbd> ein Browser muss sie von der eigenen Adresse des Relays aus öffnen | Die Live-Updates der App. Siehe [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#allowedorigins) für einen Proxy, der den Host umschreibt |
| Die Verbindung der Worker zum Relay | Ja | Wird von den eigenen Prozessen deiner Agents auf diesem Rechner genutzt |
| Dateien von deinen Laufwerken und aus dem Workspace, Uploads und generierte Bilder unter ihrer eigenen Adresse | Ja | Ein Betrachter eines geteilten Links kann sie so nicht laden; die geteilten Routen oben liefern die, die diese Konversation nutzt. Siehe [Medien und Dateien](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29) |

Es gibt keinen Health- oder Versions-Endpunkt ohne Authentifizierung:
`/api/status`, das `oar status` aufruft, braucht das Token.

Geteilte Links und Preview-Links sind absichtlich öffentlich. Das zufällige
Token des Links ist ihr einziger Schutz, also schließ oder widerrufe sie, wenn
du fertig bist. Dateien, die das Relay ausliefert, werden mit einer
Sandbox-Policy gesendet, sodass eine ausgelieferte HTML- oder SVG-Datei kein
Skript auf dem Origin des Relays ausführen kann.

Die Verbindung der Worker beantwortet nur Anfragen vom eigenen Rechner des
Relays, die kein Proxy und kein Tunnel weitergeleitet hat; alles andere wird
mit `403` abgelehnt, bevor das Token geprüft wird. Geteilte Links über einen
Tunnel sind nicht betroffen. Siehe
[Der Pfadschutz des Session-Workers](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#path-guard).

<a id="protections"></a>

## Schutz bei der Anmeldung

- Bei der Anmeldung und für die Live-Verbindung vergleicht das Relay Tokens in
  konstanter Zeit.
- <kbd>Neu in 0.9.11</kbd> **Zehn falsche Tokens sperren eine Adresse für eine Minute.**
  Zehn falsche Tokens von einer Client-Adresse innerhalb einer Minute, ob im
  Header, im Cookie, im Anmeldefeld oder beim Handshake einer Live-Verbindung,
  bringen das Relay dazu, dieser Adresse mit `429` und `Retry-After` zu
  antworten, bis die Minute um ist, auch beim richtigen Token. Das Anmeldefeld
  zeigt *Too many failed sign-in attempts. Try again in 42 seconds.* (Zu viele
  fehlgeschlagene Anmeldeversuche. Versuch es in 42 Sekunden erneut.) Derselbe
  falsche Wert zählt bei Wiederholung nur einmal, ein Tab mit einem alten
  Cookie sperrt dich also nicht aus. <kbd>Neu in 0.9.27</kbd> Von mehreren
  Anmelde-Cookies in einer Anfrage werden nur die ersten zwei gelesen, und
  jedes, das zu nichts passt, zählt, viele Werte in einer Anfrage sind also
  zehn Versuche wie alle anderen. Das Relay schreibt eine Logzeile, die mit
  `[auth]` beginnt, wenn es eine Adresse abweist.
- Anfragen vom eigenen Rechner des Relays, die kein Proxy und kein Tunnel
  weitergeleitet hat, werden nie gezählt und nie gesperrt, sodass die Worker
  des Relays und die Tools der Agents weiter funktionieren.
- Die Client-Adresse ist die, der das Relay [vertraut](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#trustproxy). Hinter einem Proxy auf
  einem anderen Rechner, dem das Relay nicht vertraut, hat jeder Client die
  Adresse des Proxys, und die falschen Tokens eines Clients sperren alle aus.
- Die Sperre bremst das Raten; sie ersetzt kein gutes Token. Halte das Token
  lang und zufällig: `oar setup` erzeugt eins; ersetze es nicht durch ein
  kurzes Wort.
- Das einzige Rate-Limit auf Routen ohne Token gilt für die Anwesenheits-Pings
  geteilter Konversationen: 24 pro 10 Sekunden für jeden geteilten Link und jede
  Client-Adresse. <kbd>Neu in 0.9.11</kbd> Die Client-Adresse folgt `trustProxy`, wie bei
  der Sperre, sodass ein Client sich nicht durch Senden von `X-Forwarded-For`
  seine eigene aussuchen kann.
- <kbd>Neu in 0.9.27</kbd> Ein falscher oder schon benutzter Anmeldelink zählt für die
  Sperre wie ein falsches Token, und ebenso ein falscher Key eines gekoppelten
  Relays.
- Das Token wird nicht ins Log geschrieben. <kbd>Neu in 0.9.27</kbd> Alle Zugangsdaten des
  Relays (`oaro1_`, `oara1_`, `oars1_`, `oarc1_`, `oarp1_`) werden anhand ihrer
  Form aus seinem Log herausgeschnitten, und der Preview-Proxy leitet nie
  welche weiter.

<a id="agents"></a>

## Agents und das Token

<kbd>Neu in 0.9.27</kbd> Agents bekommen das Relay-Token nicht. Jede Session bekommt ein
eigenes Agent-Token, `OAR_AGENT_TOKEN`, das die Routen öffnet, die Agents
brauchen, und keine von deinen: Rückfrage-Karten beantworten, Einstellungen,
Kopplungen und Ähnliches bleiben bei dir. Siehe
[Was Agents dürfen](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens).

Ein Agent läuft weiterhin als der Benutzer, unter dem das Relay läuft, auf dem
Rechner des Relays: Alles, was dieser Benutzer auf dem Rechner tun kann, kann
man auch einen Agent tun lassen. Was das offen lässt, steht unter
[Grenzen dieses Schutzes](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#not-closed).

Das Relay verrät Agents weder den Key noch das Token eines gekoppelten Relays:
Agents erreichen ein gekoppeltes Relay über dieses Relay, das ihn hinzufügt
([Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#addresses)).

<a id="http"></a>

## Einfaches HTTP im LAN

Mit LAN-Zugriff und einer `http://`-Adresse gehen das Token und das Cookie
unverschlüsselt durchs Netzwerk. Wer diesen Verkehr mitlesen kann, kann das
Token lesen. Nutze das in einem Netzwerk, dem du vertraust, oder stell HTTPS
davor. Bei einfachem HTTP wird das Cookie nicht als `Secure` markiert.

Die Installation von OAR als App und Push-Benachrichtigungen brauchen HTTPS
oder `localhost`; beides funktioniert also nicht unter einer einfachen
LAN-Adresse: siehe
[Als App installieren](https://github.com/oar-sh/oar/wiki/OAR-als-App-installieren-%28DE%29) und
[Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29).

<a id="leaked"></a>

## Wenn du glaubst, das Token ist durchgesickert

1. Erzeuge ein neues Token: **Settings → Security → Generate new relay token**,
   oder `oar setup --new-token` in einem Terminal auf dem Relay-Host. Das alte
   funktioniert sofort nicht mehr.
2. Melde dich bei Bedarf mit dem neuen Token an, sieh dann unter **Browsers
   signed in** (Angemeldete Browser) nach und melde jeden Browser ab, den du
   nicht kennst, oder nutze **Sign out all other browsers**.
3. Füge auf jedem mit diesem gekoppelten Relay, das noch mit dem Token aufruft
   (ein OAR vor 0.9.27), den neuen Kopplungslink ein
   ([Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#troubleshooting)).
4. Prüf, wo das Token gespeichert war: Skripte, Shell-Verlauf, die Adresse, die
   du in einen Chat eingefügt hast, und Kopien oder Backups von `config.json`
   von vor 0.9.27.
5. Beende oder erneuere geteilte Links unter **Settings → Sharing**
   (Einstellungen → Teilen) ([Deine geteilten Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#manage)) und schließ Previews, die du
   nicht kennst. Die haben eigene Tokens.
6. Wenn jemand das Relay nutzen konnte, während es offen lag, sieh nach, was
   seine Agents getan haben. Wer das Token hat, kann Agents starten, die Befehle
   als Benutzer des Relays ausführen.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/remote-access/access/">oar.sh/de/docs/remote-access/access/</a>. Änderungen hier werden überschrieben.</sub>
