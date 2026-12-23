<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%81%8C%E5%85%AC%E9%96%8B%E3%81%99%E3%82%8B%E3%82%82%E3%81%AE%E3%80%81%E3%81%97%E3%81%AA%E3%81%84%E3%82%82%E3%81%AE-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88%E3%80%81%E4%B8%8D%E6%9A%B4%E9%9C%B2%E4%BB%80%E4%B9%88-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC%E3%80%81%E4%B8%8D%E6%9C%83%E6%9A%B4%E9%9C%B2%E4%BB%80%E9%BA%BC-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Diese Seite fasst an einer Stelle zusammen, was OAR offenlegt und was nicht.
Jede Tatsache hat ihren eigentlichen Platz auf einer anderen Seite; jeder
Abschnitt endet mit einem Link dorthin. Die Kurzfassung: Ein Relay handelt als
du, das Relay-Token bedeutet volle Kontrolle darüber, und ein paar Links, die
du erstellst, sind absichtlich öffentlich. <kbd>Neu in 0.9.27</kbd> Wer welche
Zugangsdaten besitzt und was Agents nicht dürfen, steht auf
[Sicherheit](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29).

<a id="trust"></a>

## Das Vertrauensmodell

Ein Relay läuft als Betriebssystembenutzer, und seine Agents laufen als dieser
Benutzer mit dessen Rechten. Was immer du auf dem Rechner tun kannst, kann man
einen Agent tun lassen. Nichts sperrt die Shell eines Agents ein. Ein Agent kann
die Datenbank lesen (mit den Provider-Keys und den Zugangsdaten für gekoppelte
Relays) und die Anmeldedateien der Provider. <kbd>Neu in 0.9.27</kbd> Das Relay-Token
findet er nicht mehr: Das Relay behält nur dessen Hash und gibt jeder Session
ein eigenes [Agent-Token](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#agent-tokens), das deine Karten nicht
beantworten und weder Einstellungen noch Kopplungen ändern kann. Das
Relay-Token gibt die volle Kontrolle über das Relay und damit über das, was
seine Agents tun können: Wer es hat, kann einen Agent Befehle auf dem Host
ausführen lassen. OAR erweitert die Reichweite dieser Agents. Eine Sandbox
fügt es nicht hinzu; siehe [Grenzen dieses Schutzes](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#not-closed).

Die einzige Ausnahme ist Claude Cloud, dessen Agent auf einem Klon eines
GitHub-Repositorys in einer Sandbox bei Anthropic arbeitet, nicht auf deinem
Rechner (siehe [Was deinen Rechner verlässt](#leaves)).

<a id="touch"></a>

### Was ein Agent anfassen darf

Der Arbeitsordner ist der Ort, an dem ein Agent arbeitet. Er ist keine Mauer.
Das erzwingt OAR und das nicht:

| OAR erzwingt | OAR erzwingt nicht |
|---|---|
| `workspaceRootAllowList` begrenzt, in welchen Ordnern eine Konversation gestartet werden kann und wohin sie mit [**Change CWD**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#change-cwd) (Arbeitsordner ändern) wechseln kann. Ohne den Key ist jeder vorhandene Ordner erlaubt. | Nichts sperrt die Shell eines Agents in den Arbeitsordner ein. Sie kann lesen und schreiben, wo immer der Benutzer des Relays das kann. |
| Relay-Modi sagen dem Agent, wie frei er handeln soll. Manche Provider erzwingen einen Teil davon: GitHub Copilot und OpenAI lehnen in *plan* alles ab, was nicht nur liest, und fragen in *ask* zuerst dich. | Claude und <kbd>Neu in 0.9.17</kbd> DeepSeek führen in allen Modi jedes Tool aus, ohne dich zu fragen, <kbd>Neu in 0.9.22</kbd> außer einem Aufruf, den Claude Code als „nur durch eine Person“ markiert, und, <kbd>Neu in 0.9.27</kbd> in jedem Modus, einer Änderung an einer Datei, die es als sensibel markiert; diese warten auf einen [Safety check](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#safety-check). Die Berechtigungsanfragen von Grok werden alle genehmigt. |
| <kbd>Neu in 0.9.45</kbd> Mit einem gesetzten [Pipeline-Ordner](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#folder) müssen Skript-Schritte von Pipelines, Arbeitsordner von Executors mit Platzhaltern und Spiegeldateien darin liegen; ohne ihn im Workspace-Stammordner. Nur du setzt ihn. | Der Pipeline-Ordner beschränkt den Arbeitsordner eines Schritts, nicht sein Programm oder was dieses Programm tut: Ein Skript läuft als Benutzer des Relays. Sessions, der Dateibrowser und Previews behalten den Workspace-Stammordner. |
| Eine [statische Preview](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#static) kann nur einen Ordner innerhalb des Arbeitsordners ausliefern. | Die Allow-Liste prüft den Ordner **Default** (Standard) nicht, und sie begrenzt nicht, was du durchsuchen kannst. |

Details: [Begrenzen, wo Chats starten dürfen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#allow-list),
[Relay-Modi](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29#by-provider) und
[Agents und das Token](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#agents).

<a id="public"></a>

## Ohne Anmeldung erreichbar

Alles, was deine Konversationen, Dateien, Einstellungen oder Agents liest oder
ändert, braucht das Relay-Token oder Zugangsdaten, die das Relay ausgegeben
hat. Das sind die Ausnahmen:

| Was | Was es offenlegt | Wie du es abschaltest |
|---|---|---|
| Die Anmeldeseite und die statische App | Die Web-App und ihr Anmeldefeld. Sie enthält keine deiner Daten. | Lässt sich nicht abschalten. Halte das Relay vom Internet fern (`localhostOnly`) oder stell Zugriffsregeln davor. |
| Ein geteilter Link (`/shared/…`) | Der Verlauf der Konversation, nur lesend, mit dem Modell jeder Nachricht. Die Pfade des Relay-Hosts werden [gefiltert](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#paths) (standardmäßig nur Dateinamen), und Nachrichten, die du [ausgeblendet](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#hide) hast, werden nicht gesendet. Jedes Öffnen wird [protokolliert](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#access-log). | **Stop sharing** (Teilen beenden) oder **Renew link** (Link erneuern) unter **Settings → Sharing** (Einstellungen → Teilen), oder lösch die Konversation. Die alte Adresse antwortet dann mit einem einfachen 404. Ein Link läuft nie ab. |
| Ein Pipeline-Webhook (`/api/pipelines/hooks/…`) | <kbd>Neu in 0.9.45</kbd> Startet einen Lauf dieser [Pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29#running) mit dem JSON-Body als Eingängen, höchstens 256 KB und 30 Aufrufe pro Minute je Hook. Er braucht das Secret des Hooks im Header `X-OAR-Hook-Secret`; ein falsches oder fehlendes Secret, ein unbekannter Hook und einer, den die Datei der Pipeline nicht nennt, bekommen alle dasselbe leere `401`. | Es gibt keinen, bis du im Tab **Triggers** (Auslöser) der Pipeline einen Hook anlegst. **New secret** (Neues Secret) ersetzt das Secret, **Delete…** (Löschen…) beendet den Hook. |
| Ein Preview-Link | Der Dev-Server oder Ordner in der Preview. Das zufällige Token des Links ist sein einziger Schutz. | **Close** (Schließen) für die Preview oder `/preview close`. Die Lane ist aus, bis du sie einrichtest. Eine Preview übersteht einen Relay-Neustart und endet, wenn du sie schließt oder ihre Konversation löschst. |

Eine Cloudflare-Access-Anwendung vor dem Relay hält auch Betrachter eines
geteilten Links auf, sofern `/shared/*` und `/api/shared/*` nicht durchgelassen
werden; damit sind diese beiden Pfade absichtlich öffentlich
([Cloudflare Access](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29#access)).

Details: [Deine geteilten Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#manage),
[was ein Betrachter sieht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#viewer),
[Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29) und
[Was das Token braucht](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#table).

<a id="signed-in"></a>

## Was ein angemeldeter Browser erreicht

Ein angemeldeter Browser kann jede Konversation auf dem Relay öffnen und hat
den Dateibrowser. Unter Linux und macOS liefert die Laufwerkswurzel jede Datei
aus, die der Benutzer des Relays lesen kann, ob im Arbeitsordner oder nicht.
Umbenennen und Löschen wirken überall, wo dieser Benutzer schreiben darf, und
Gelöschtes landet nicht in einem Papierkorb. Unter Windows ist der Browser auf
die Laufwerke begrenzt, die das Relay auflistet. Die Medienroute, die die
Bilder eines Agents zeigt, funktioniert genauso: Sie liefert jeden absoluten
Pfad aus, den der Benutzer des Relays lesen kann, aber nur an eine Anfrage, die
das Token oder das Session-Cookie eines Browsers trägt.

Details: [Der Dateibrowser](https://github.com/oar-sh/oar/wiki/Der-Dateibrowser-%28DE%29#drives),
[Bilder und Medien](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#limits).

<a id="secrets"></a>

## Geheimnisse

| Geheimnis | Wo es liegt |
|---|---|
| Das Relay-Token | <kbd>Neu in 0.9.27</kbd> Nur sein Hash, in `relay-secrets.json` im Datenordner, nur für den Besitzer lesbar. Bewahre das Token in deinem Passwortmanager auf. Browser halten eine eigene Session, Agents ein Agent-Token, nie das Relay-Token. |
| Ein Token eines Cloudflare Tunnels | `config.json` (`cloudflaredTunnel.token`) oder die Umgebung. |
| API-Keys für OpenAI, Cursor, <kbd>Neu in 0.9.17</kbd> DeepSeek und <kbd>Neu in 0.9.18</kbd> Claude API | Die Datenbank. Sie werden nie an Browser gesendet. Jeder erreicht nur die Worker seines eigenen Providers; der DeepSeek-Key verlässt den Rechner nur zur DeepSeek-Basis-URL, der Claude-API-Key nur zu `https://api.anthropic.com`. |
| Der Key eines gekoppelten Relays oder das Token eines Relays älter als 0.9.27 | Die Datenbank. Er wird nie an Browser oder Agents gesendet. Ein Key öffnet dort nur die Relay-Routen. Ein Token, das das Relay gespeichert und später verworfen hat, kann in den freien Seiten der Datenbank lesbar bleiben, bis SQLite sie wiederverwendet. |
| Tokens geteilter Links, Push-Keys | Die Datenbank. |
| Secrets von Pipelines | <kbd>Neu in 0.9.45</kbd> Die Datenbank, so wie sie sind, nicht verschlüsselt. Unter **Settings → Security → Secrets** (Einstellungen → Sicherheit → Secrets) gesetzt und nie wieder gezeigt; nur http-Schritte setzen sie ein, und sie verlassen das Relay nie. Agents und gekoppelte Relays können sie weder setzen noch lesen noch auflisten, aber ein Agent kann die Datenbank lesen. Siehe [Pipelines](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#pipelines). |
| Anmeldungen bei Claude, Grok und GitHub Copilot | Die eigenen Ordner der Provider auf dem Rechner (`~/.claude`, `~/.grok`, die Anmeldung der Copilot CLI). OAR speichert keine davon. DeepSeek-Chats nutzen keine davon. <kbd>Neu in 0.9.18</kbd> Claude-API-Chats teilen den Claude-Ordner, laufen aber mit dem gespeicherten Key, nicht mit der Anmeldung. |
| Ein Claude-Anmeldetoken in der Umgebung des Relays (`CLAUDE_CODE_OAUTH_TOKEN`) | <kbd>Neu in 0.9.17</kbd> Wird auf jeder Plattform nur an Claude- und Claude-Cloud-Worker übergeben. Vorher konnten es auch andere Worker bekommen. |
| Ein Anthropic-Key oder -Token in der Umgebung des Relays (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`) | <kbd>Neu in 0.9.17</kbd> Wird an keinen Worker übergeben. Vorher bekam ihn jeder Worker, und ein Claude-Chat lief damit statt mit der Claude-Anmeldung. <kbd>Neu in 0.9.18</kbd> Ein Claude-Chat im Abo, der mit einem API-Key aus den eigenen Einstellungen von Claude Code startet, wird ebenfalls gestoppt; siehe [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29#environment). |

Agents laufen als derselbe Benutzer wie das Relay. Dateirechte, die „nur
Besitzer“ sagen, halten einen Agent daher nicht draußen: Er kann `config.json`,
die Datenbank und die Provider-Ordner lesen. Nichts in OAR verbirgt sie vor ihm.
<kbd>Neu in 0.9.27</kbd> Die Dateirouten von OAR liefern die Geheimnisse, die Datenbank
und die Config des Relays nie aus, ein Dateilink oder ein gekoppeltes Relay
kann sie also nicht abrufen; die Shell eines Agents kann es weiterhin. Siehe
[Dateien, die das Relay nie ausliefert](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#protected-files). Die eigenen Worker des Relays und die Tools, mit denen Agents
das Relay erreichen, rufen es mit dem Agent-Token der Session auf. `relay_tool`
gibt einem Agent nie den Key oder das Token eines anderen Relays: Der Aufruf
läuft über dein Relay, das ihn hinzufügt. Ein Agent könnte ihn trotzdem aus der
Datenbank lesen. Ein Backup der Datenbank enthält die Keys und Tokens oben, also halte es
so privat wie den Zustandsordner.

<kbd>Neu in 0.9.17</kbd> Der Agent eines DeepSeek-Chats kann den DeepSeek-Key aus seiner
Umgebung lesen. Das Relay ersetzt den Key durch `[redacted]` in allem, was ein
Session-Worker schickt, bevor es das speichert oder anzeigt; das hält ihn aus
dem Verlauf heraus, hält aber keinen Agent auf, der den Key haben will. Siehe
[Wo der Key aufbewahrt wird](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#key-storage).

<kbd>Neu in 0.9.18</kbd> Dasselbe gilt für den Claude-API-Key in einem Claude-API-Chat.
Dieser Chat teilt den Claude-Ordner, in dem deine Claude-Anmeldung liegt;
deshalb setzt das Relay den gespeicherten Key fest über alle Zugangsdaten in
dessen Einstellungen und stoppt einen Turn, dessen Claude Code eine andere
Quelle für seinen Key meldet. Claude Code schickt seine erste Modellanfrage
einen Moment nach dieser Meldung, also kann eine Modellanfrage vor dem Stopp
schon mit den anderen Zugangsdaten hinausgegangen sein: Die Prüfung begrenzt
falsche Zugangsdaten auf diese eine Modellanfrage, verhindert sie aber nicht.
Siehe [Claude API → Sicherheit](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#security).

<kbd>Neu in 0.9.18</kbd> In DeepSeek- und Claude-API-Chats, die mit einem Key laufen, den
das Relay hält, startet Claude Code mit allen Hooks und der Statuszeile
abgeschaltet, deinen und denen des Chat-Ordners, damit sie nicht mit dem Key in
ihrer Umgebung laufen können. Hooks in verwalteten Einstellungen laufen
weiterhin. Chats mit deiner Claude-Anmeldung behalten ihre.

<kbd>Neu in 0.9.17</kbd> Ein Relay, das aus einer Claude-Code-Session heraus gestartet
wurde (etwa aus der Shell eines Agents), gibt die Variablen dieser Session,
darunter ihre Session-ID, ihren Messaging-Socket und ihr Token, nicht mehr an
seine Worker weiter. Siehe
[Ein Relay, das aus Claude Code heraus gestartet wurde](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#host-session).

Details: [Wo Geheimnisse liegen](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#secrets),
[Welche Variablen die Worker der Agents erreichen](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29#workers).

<a id="relays"></a>

## Zwischen Relays

<kbd>Neu in 0.9.27</kbd> Gekoppelte Relays melden sich beieinander mit eigenen Keys an,
die nur die Routen öffnen, über die Relays einander aufrufen, nie
Einstellungen, Dateien, Kopplung oder eine Antwort auf eine Karte. Die Kopplung
übergibt kein Token, und die Herkunft eines Prompts ist das Relay, dessen Key
ihn angemeldet hat; ein Relay ohne Key erscheint als *claimed* (nicht verifiziert) und
öffnet nichts. Siehe [Gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#paired-relays). Die Stufe
[**Agents may**](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#agents-may) (Agents dürfen) und [**Accept prompts from other
relays' agents**](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#inbound) (Prompts von Agents anderer Relays annehmen) begrenzen, was Agents über das Tool tun, nicht, was ein
Token-Inhaber direkt tut. Die Stufen sind **Read only** (Nur lesen), **Read and prompt** (Lesen und Prompts senden)
und **Full** (Vollzugriff); neue Kopplungen beginnen mit **Full**. Ein gekoppeltes Relay ist [in einer Konversation gesperrt, bis du es erwähnst](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#unlock).
Ein Prompt, der zwei Relays durchlaufen hat, wird nicht an ein drittes
weitergegeben, und nach 30 Prompts ohne eine Nachricht von dir (der
[Schleifenschutz](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#loop-guard)) fragt dich
der nächste auf einer Karte.

<kbd>Neu in 0.9.45</kbd> Die Pipelines eines gekoppelten Relays führen hier nur dann
Skript-Schritte aus oder rufen die Pipelines dieses Relays auf, wenn du in
seiner Zeile **run pipeline scripts for it** (Pipeline-Skripte dafür
ausführen) ankreuzt, mit **Full** in beide Richtungen (**Full** für jenes
Relay hier, und seine Berechtigung für dieses Relay ebenfalls **Full**); siehe
[Pipelines](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#pipelines).

Details: [Remote-Relays und Kopplung](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29).

<a id="sessions"></a>

## Zwischen Agents auf einem Relay

[Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#setup) sind standardmäßig aus. Schaltest du sie ein, muss ein Agent
dich fragen, bevor er seine erste Session in einer Konversation startet,
höchstens 4 seiner Sessions dürfen gleichzeitig arbeiten, und eine Session, die
ein Agent gestartet hat, kann selbst keine Sessions starten. In den Modi *ask*
und *plan* fragt jede Schreibaktion zuerst.

Beantworte Freigabekarten mit ihren Buttons. Die eigenen Freigabekarten von
OAR haben kein Antwortfeld, und das Relay lehnt getippten Text für sie ab.

Details: [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#rules) und
[Freigabekarten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals).

<a id="network"></a>

## Netzwerk

- **Wer sich verbinden kann.** `localhostOnly` ist standardmäßig `true` und
  bindet das Relay an `127.0.0.1`. Jeder andere Wert bindet alle
  Schnittstellen, und das Relay prüft nicht, woher eine Anfrage kommt.
  LAN-Zugriff ist einfaches `http`, das Token geht also unverschlüsselt durch
  dein Netzwerk ([Wer sich verbinden kann](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#network)).
- **Tunnel.** Außerhalb deines Netzwerks nimm HTTPS über einen Tunnel oder
  Proxy: [SSH-Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29),
  [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29),
  [Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29).
- **Anmeldung.** <kbd>Neu in 0.9.11</kbd> Zehn falsche Tokens von einer Adresse innerhalb
  einer Minute sperren diese Adresse für den Rest der Minute (`429`), und die
  Ablehnung wird protokolliert. Anfragen vom eigenen Rechner des Relays, die
  nichts weitergeleitet hat, werden nie gesperrt. Die Sperre bremst das Raten;
  der Schutz bleibt ein langes, zufälliges Token
  ([Schutz](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#protections)). <kbd>Neu in 0.9.27</kbd> Das
  Cookie enthält eine Browser-Session, nicht das Token, und braucht den
  Proof-Key der Session; ein Schreibzugriff damit von einer anderen Website
  bekommt `403`
  ([Browser-Sessions](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#browser-sessions)).
- **Ein Token in einer Adresse.** `?token=` funktioniert nur bei der
  Seitenadresse; die Seite meldet sich mit einem Header an und entfernt es.
  Diese erste Adresse kann trotzdem im Browserverlauf und in den Logs eines
  Proxys oder Tunnels landen
  ([Wege, es vorzulegen](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#present)).
- **Die Live-Verbindung.** <kbd>Neu in 0.9.11</kbd> Sie nimmt einen Browser nur vom
  eigenen Origin des Relays an, sodass eine Seite auf einer anderen Website
  dein Anmelde-Cookie nicht dafür nutzen kann. Hinter einem Proxy, der den
  Header `Host` umschreibt, trag den öffentlichen Origin in
  [`allowedOrigins`](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#allowedorigins) ein.
- **Weitergeleitete Header.** <kbd>Neu in 0.9.11</kbd> `X-Forwarded-For`,
  `X-Forwarded-Host`, `X-Forwarded-Proto` und `X-Real-IP` zählen nur von einem
  Proxy, dem das Relay über [`trustProxy`](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#trustproxy) vertraut, standardmäßig einem auf
  Loopback. Die Client-Adresse (Sperre, Rate-Limits, das Zugriffsprotokoll geteilter
  Links) sowie Host und Schema neuer geteilter Links werden darüber
  gelesen, sodass ein direkter Client sie nicht wählen kann.
- **Neustart und Queue leeren.** Der Neustart, das Abbrechen eines Neustarts
  und [**Empty queue**](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29#empty) (Queue leeren) brauchen nur das Token, von jedem Gerät aus.
  Wenn Nutzer aus der Ferne sie nicht nutzen dürfen, lehne sie am Proxy ab
  ([Endpunkte, die nur der Rechner des Relays nutzen darf](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#localhost-only)).
- **Der Pfadschutz des Session-Workers.** Der Pfad, den die Worker deiner
  Agents nutzen, und das Ausführen von Bildoperationen antworten nur einem
  Loopback-Peer, dessen Anfrage keinen Tunnel-Marker (`cf-ray` oder einen aus
  `tunnelMarkerHeaders`) und kein `X-Forwarded-For`, `Forwarded` oder
  `X-Real-IP` trägt. Ein Weiterleiter, der nichts davon hinzufügt, etwa ein
  SSH-Reverse-Tunnel, sieht lokal aus; dann schützt nur das Token den Pfad
  ([Pfadschutz](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#path-guard)).
- **Das Token des Cloudflare Tunnels.** Es wird `cloudflared` in der
  Befehlszeile übergeben, also können andere Benutzer des Rechners es in der
  Prozessliste sehen ([Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29)).
- **Aufräumen beim SSH-Tunnel.** `autoReclaimPort` (standardmäßig an) beendet
  den Prozess deiner SSH-Anmeldung, der den Remote-Port hält;
  `reclaimStaleSshSessions` beendet dort außerdem deine untätigen SSH-Sessions
  ([Remote-Port belegt](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-SSH-Tunnel-erreichen-%28DE%29#reclaim)).

<a id="page-policy"></a>

## Nur der eigene Origin der Seite <kbd>Neu in 0.9.33</kbd>

- **Eine Seitenrichtlinie.** Die Seite der App, der Reader eines geteilten Links
  und **Preview as shared** (Ansicht wie geteilt) senden eine
  `Content-Security-Policy`, die die Seite nur von ihrem eigenen Origin laden und
  nur zu ihm verbinden lässt: Skripte, Styles, Schriften, Bilder, Anfragen, die
  Live-Verbindung, den Service Worker und Formulare, dazu `data:`- und
  `blob:`-Bilder für den eigenen Gebrauch der Seite. Sie nennt keinen Host,
  keine Adresse und keinen Port und liest keine Einstellung, deshalb gilt sie
  gleich bei einer IP-Adresse, einem Hostnamen aus einem Wort, hinter HTTPS mit
  selbstsigniertem Zertifikat oder unter einem Pfadpräfix. Die eigenen
  Inline-Skripte der Seite laufen weiter. Blockiert wird, dass die Seite dazu
  gebracht wird, Code von einer anderen Website zu laden oder Daten dorthin zu
  schicken.
- **Kein Einbetten durch andere Websites.** Dieselbe Richtlinie enthält
  `frame-ancestors 'self'`, neben `X-Frame-Options: SAMEORIGIN` bei jeder
  Antwort, damit keine andere Website die App unter einen Köder legen und
  anklicken lassen kann.
- **Bilder auf anderen Websites sind Links.** Ein Bild, Video oder Ton unter der
  Adresse einer anderen Website in der Antwort eines Agents wird nicht geladen,
  weil die Adresse Daten nach draußen tragen kann; die Antwort zeigt einen Link
  ([Bilder, Medien und Formeln](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#media-in-replies)).
- **Bibliotheken mit Integritäts-Hashes.** marked, KaTeX und highlight.js
  gehören zu OAR und werden vom Relay geladen, jede gegen ihren Hash geprüft. Ein
  Proxy oder Tunnel, der JavaScript umschreibt, bricht das Markdown-Rendering
  ([Reverse Proxy](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29)).
- **Die Seitenvorlage.** Das Relay liefert seine Seite nur über die eigenen
  Routen der App aus, und die Seite übernimmt ihren Basispfad nur aus einer
  Adresse auf dem eigenen Host des Relays. Vor 0.9.33 konnte ein präparierter
  Link zu einem Relay die Seite dazu bringen, ihre Skripte von einer anderen
  Website zu laden. Ein Pfad mit `:` wird nicht aus dem Ordner der Seite
  ausgeliefert (unter Windows kann er einen Stream einer Datei benennen).

<a id="leaves"></a>

## Was deinen Rechner verlässt

OAR hat keine Telemetrie. Das Relay sendet keine Nutzungsdaten an OAR oder an
irgendwen sonst. Es kontaktiert diese Hosts, und nur aus diesen Gründen:

- **oar.sh, nur wenn du zustimmst.** **Check for updates automatically**
  (Automatisch nach Updates suchen) unter **Settings → General** (Einstellungen
  → Allgemein) ist standardmäßig aus. Schaltest du es ein, fragt das Relay
  `https://oar.sh/latest.json` sofort ab, bei jedem Start und dann etwa alle
  12 Stunden. Die Anfrage ist ein einfaches `GET` mit
  `Accept: application/json` und, sobald es eine Antwort gibt,
  `If-None-Match`. Sie trägt keine Version, kein Token, kein Konto und keine
  Informationen über den Rechner. Der Button **Check for updates** (Nach
  Updates suchen) und `oar
  update` ohne `--to` lesen dieselbe Datei. `OAR_NO_UPDATE_CHECK=1` in der
  Umgebung des Relays stoppt das alles. Siehe
  [Die Update-Prüfung](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#check).
- **npm, wenn du aktualisierst.** `npm install -g` spricht mit der
  npm-Registry.
- **Jeder Provider, bei jedem Turn.** Deine Nachrichten und alles, was der Agent
  für die Aufgabe liest, gehen an den Provider hinter der Konversation: GitHub
  Copilot, OpenAI (oder die Basis-URL, die du setzt), Claude, Claude API,
  Cursor, Grok oder DeepSeek (oder die Basis-URL, die du setzt). Es gelten
  deren Bedingungen, nicht die von OAR.
- **DeepSeek.** <kbd>Neu in 0.9.17</kbd> Das Relay sendet den DeepSeek-Key an
  `https://api.deepseek.com` oder an die Basis-URL, die unter **Advanced**
  (Erweitert) in **Settings → Providers → DeepSeek** (Einstellungen → Provider
  → DeepSeek) gesetzt ist (`https` oder `http` nur auf demselben Rechner), und
  an keinen anderen Host: um die Modelle aufzulisten, wenn du den Key oder die
  Basis-URL speicherst oder die Liste in **🤗 Select Models** (Modelle
  auswählen) aktualisierst, und um das Guthaben zu lesen (unten). Das Claude
  Code eines DeepSeek-Chats schickt seine Turns an `/anthropic` unter dieser
  Adresse, mit demselben Session-Kontext wie jeder Claude-Code-Chat. OAR
  schaltet den eigenen Verkehr von Claude Code zu Anthropic ab (Updates,
  Telemetrie). Siehe
  [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#folder-and-session).
- **Claude API.** <kbd>Neu in 0.9.18</kbd> Das Relay sendet den Claude-API-Key an
  `https://api.anthropic.com` und an keinen anderen Host: um die Modelle des
  Keys aufzulisten, wenn du ihn speicherst, Claude API einschaltest oder die
  Liste aktualisierst. Das Claude Code eines Claude-API-Chats schickt seine
  Turns mit dem Key dorthin. Siehe
  [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28DE%29#security).
- **Claude Cloud.** Der Agent läuft bei Anthropic, auf einem Klon deines
  Repositorys. Das Relay sendet das Claude-Anmeldetoken an
  `https://api.anthropic.com` und an keinen anderen Host. Siehe
  [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29).
- **Plan-Verbrauch, wenn du Check Usage öffnest.** Das Relay liest deine Konten
  mit den Anmeldungen, die es auf dem Rechner findet: GitHub
  (`api.github.com`, mit `GH_TOKEN`, `GITHUB_TOKEN` oder der Anmeldung von
  `gh`), Grok (`cli-chat-proxy.grok.com`, mit der Anmeldung der Grok CLI),
  Anthropic (bei eingeschaltetem Claude Cloud), <kbd>Neu in 0.9.17</kbd> DeepSeek (das
  Guthaben, an der DeepSeek-Basis-URL mit dem gespeicherten Key, solange
  DeepSeek an ist) und, nur wenn du ein Dashboard-Session-Token eingegeben
  hast, `cursor.com`. Siehe
  [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29).
- **GitHub Actions.** Für die Prüfung vor dem Ruhezustand führt das Relay
  `gh run list` für die Repositorys deiner Arbeitsordner aus
  ([Host-Ruhezustand](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29)).
- **Gekoppelte Relays.** Was ein Agent über `relay_tool` schickt, geht an die
  Adresse jenes Relays, mit dessen Token
  ([Remote-Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29)).
- **Installer der Provider, wenn du bestätigst.** **Install** (Installieren)
  für Claude oder Grok führt das eigene Installer-Skript des Providers
  (`claude.ai`, `x.ai`) als Benutzer des Relays aus
  ([Claude](https://github.com/oar-sh/oar/wiki/Claude-%28DE%29), [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29)).
  <kbd>Neu in 0.9.28</kbd> **Install** für GitHub Copilot führt unter Linux und macOS das
  Installationsskript von GitHub aus, geladen von `raw.githubusercontent.com`,
  unter Windows `npm install -g @github/copilot`; **Update** (Aktualisieren) führt
  `copilot update` aus ([GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29#install)).
- **Push-Benachrichtigungen.** Sie laufen über den Push-Dienst des Herstellers
  deines Browsers, und der Text ist allgemein gehalten, sofern du nichts anderes
  wählst ([Was eine Benachrichtigung zeigt](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29#content)).

<kbd>Neu in 0.9.33</kbd> Die Bibliotheken für Markdown, Mathematik und Syntaxhervorhebung
gehören zu OAR, und die Seite lädt sie vom Relay, deshalb kontaktiert das Öffnen
der App keinen anderen Host. Vor 0.9.33 lud jeder Browser, der die App öffnete,
sie von `cdn.jsdelivr.net` und `cdnjs.cloudflare.com`. Siehe
[Bilder, Medien und Formeln](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29).

<a id="logs"></a>

## Logs

Das Relay kopiert seine Konsole nach `logs/relay-console.log` im
Zustandsordner, mit einem Zeitstempel pro Zeile. Die Datei rotiert bei 5 MB,
und drei ältere Dateien bleiben erhalten. Bevor eine Zeile geschrieben wird,
ersetzt das Relay dein Relay-Token und jeden Wert nach `?token=` oder
`&token=` durch `[token]`. <kbd>Neu in 0.9.27</kbd> Außerdem schneidet es alle
Zugangsdaten, die es ausgegeben hat (Agent-Tokens, Browser-Sessions,
Anmeldelinks, Relay-Keys), anhand ihrer Form heraus. `OAR_NO_CONSOLE_LOG=1` schaltet die Datei ab. Ein
einzelnes falsches Token wird nicht protokolliert; eine gesperrte Adresse
schon, mit einer Zeile, die mit `[auth]` beginnt. Eine Preview wird mit einem
kurzen Hash benannt, nie mit ihrem Token. Ein Lesezugriff auf einen geteilten Link
wird mit der Adresse des Betrachters protokolliert oder mit `not stored`, wenn
**Store viewer IP addresses** (IP-Adressen der Betrachter speichern) aus ist.

Die Worker-Logs (`worker-<session>.log`) enthalten die Ausgabe jedes
Session-Workers und werden von den Workern geschrieben, nicht über diese
Maskierung. Dateien gelöschter Konversationen bleiben. Ein Reverse Proxy oder
Tunnel vor dem Relay führt eigene Logs, die `?token=`-Adressen enthalten
können, und der verwaltete Cloudflare Tunnel zeigt sein Token als
`<redacted>`. Behandle alle Logs als privat und lies sie, bevor du sie irgendwo
postest.

Details: [Logs](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs).

<a id="checklist"></a>

## Bevor du ein Relay offenlegst

1. Halte das Token zufällig, in deinem Passwortmanager und aus Adressen heraus,
   die du teilst. Ist es durchgesickert, [erzeuge ein neues](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#rotate)
   und melde unter **Settings → Security** (Einstellungen → Sicherheit) die
   Browser ab, die du nicht kennst. Ersetze es nach dem Update auf 0.9.27
   einmal, wenn vorher Agents auf dem Relay liefen.
2. Erreiche das Relay über HTTPS: einen Tunnel oder einen Reverse Proxy. Lass
   `localhostOnly` an, wenn der Proxy oder Tunnel auf demselben Rechner läuft.
3. Hinter einem Proxy auf einem anderen Rechner setz `trustProxy` auf ihn und
   `allowedOrigins`, wenn er `Host` umschreibt
   ([Ein Proxy auf einem anderen Rechner](https://github.com/oar-sh/oar/wiki/Das-Relay-hinter-einem-Reverse-Proxy-betreiben-%28DE%29#other-host)). Ein Weiterleiter, der gar keinen
   Header hinzufügt, braucht einen Marker-Header in `tunnelMarkerHeaders`.
   Wenn Nutzer aus der Ferne das Relay nicht neu starten dürfen, lass den Proxy
   diese Endpunkte ablehnen.
4. Lass das Relay als Benutzer laufen, dessen Rechte, Dateien und Anmeldungen
   du den Agents geben würdest. Setz `workspaceRootAllowList`, wenn
   Konversationen nur in bestimmten Ordnern starten sollen, und denk daran, dass
   das keine Shell einsperrt.
5. Teile eine Konversation erst, nachdem du sie mit
   [**Preview as shared**](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#preview) (Ansicht wie geteilt) gelesen hast, und blende aus, was nicht hinein darf. Das Filtern von Pfaden
   ist in freiem Text nur ein bestmöglicher Versuch. Beende Links, die du nicht
   mehr brauchst, unter **Settings → Sharing**.
6. Veröffentliche eine [Preview](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#keep-in-mind) nur für etwas, das du jedem mit dem Link zeigen kannst,
   und schließ sie, wenn du fertig bist. Sie übersteht einen Relay-Neustart.
7. Lass [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29) aus, solange du sie nicht brauchst. Wähl für [gekoppelte Relays](https://github.com/oar-sh/oar/wiki/Remote-Relays-und-Kopplung-%28DE%29#limits) die
   Stufe **Agents may** bewusst und schalte **Accept prompts from other
   relays' agents** ab, wo du es nicht brauchst. Kopple Relays, die noch
   **Legacy token** (Altes Token) oder **Old version** (Alte Version) zeigen,
   neu, sobald beide 0.9.27 nutzen.
8. Klick auf die Buttons der [Freigabekarten](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29#approvals).
9. Wenn du gar keinen Kontakt zu oar.sh willst, setz `OAR_NO_UPDATE_CHECK=1`.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/remote-access/security/">oar.sh/de/docs/remote-access/security/</a>. Änderungen hier werden überschrieben.</sub>
