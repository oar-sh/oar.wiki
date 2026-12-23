<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/preview) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/preview-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/preview-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/preview-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/preview-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Mit `preview` stellt ein Agent etwas mit einer Weboberfläche unter einen
öffentlichen Link, damit du es vom Handy aus öffnen oder an jemanden schicken
kannst: einen Dev-Server, der auf einem Port des Relay-Rechners lauscht, oder
einen Ordner mit einfachen Dateien. Es kann außerdem die Previews seiner eigenen
Konversation auflisten und schließen.

Frag in einfachen Worten: „Starte den Dev-Server und gib mir einen Link“, „Zeig
mir die gebaute Website“. Der Agent wird angewiesen, das Tool immer zu nutzen,
wenn du eine Weboberfläche sehen, ausprobieren oder teilen willst, und dich nie
auf `localhost` zu verweisen.

> [!WARNING]
> **Ein Preview-Link ist öffentlich**
>
> Jeder, der den Link hat, kann die App ohne Anmeldung öffnen. Das Token des
> Links ist der einzige Schutz. Der Agent wird angewiesen, das zu sagen, wenn er
> dir einen Link gibt. Schließ eine Preview, wenn du fertig bist.

<a id="what-you-see"></a>

## Was du siehst

- Eine Karte für die Preview in der [Task-Leiste](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#panel) der Konversation, mit
  **Open** (Öffnen), **Copy link** (Link kopieren) und **Close** (Schließen).
- Eine Link-Karte im Verlauf, an der Antwort, in der der Agent sie
  veröffentlicht hat. Sie zeigt ein Badge `closed`, sobald die Preview weg ist.
  Eine geteilte Ansicht der Konversation zeigt nur die Beschriftung der Karte,
  nie den Link.
- Jede Preview des Relays, über alle Konversationen hinweg, unter **Settings →
  Previews** (Einstellungen → Previews), jede mit einem Button zum Schließen.
- Ein Badge `offline` auf der Karte, wenn der Dev-Server hinter einer
  Port-Preview nicht mehr antwortet. Der Link bleibt registriert: Starte den
  Server erneut auf demselben Port, und derselbe Link funktioniert wieder.

Dasselbe geht ohne Agent, indem du `/preview` in den [Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#slash) tippst:

```text
/preview 5173 web app        publish a port
/preview ./dist built site   publish a folder
/preview list                list the previews
/preview close               close one
```

<a id="setup"></a>

## Einrichten

[Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29) sind aus, bis der Betreiber des Relays sie einrichtet. Sie brauchen
einen eigenen Hostnamen, getrennt von dem des Relays, damit eine App in der
Preview das Relay selbst nie erreichen kann. Drei Dinge:

1. Einen Hostnamen, den du kontrollierst und der sich vom Relay im Namen
   unterscheidet, nicht nur im Port.
2. Einen vorgeschalteten Proxy (Caddy, ein Cloudflare Tunnel, …), der diesen
   Hostnamen auf den Preview-Port richtet.
3. Einen Block `previews` in der [`config.json`](https://github.com/oar-sh/oar/wiki/config.json-%28DE%29) des Relays:

```json
{
  "publicHostnames": ["relay.example.com"],
  "previews": {
    "enabled": true,
    "port": 3334,
    "bindHost": "127.0.0.1",
    "publicBaseUrl": "https://preview.example.com",
    "allowedTargetHosts": [],
    "maxLive": 8
  }
}
```

Agents haben das Tool, ob das erledigt ist oder nicht. Ohne Einrichtung kommt
ein Aufruf von `create` mit dem Grund zurück, und der Agent wird angewiesen, ihn
an dich weiterzugeben: Die Lösung liegt beim Betreiber.

<a id="by-provider"></a>

## Nach Provider

| Provider | |
|---|---|
| Claude, Claude API <kbd>Neu in 0.9.18</kbd>, DeepSeek <kbd>Neu in 0.9.17</kbd>, Cursor | hat das Tool `preview` |
| Grok | hat das Tool `preview`, über den MCP-Server von OAR <kbd>Neu in 0.9.4</kbd> |
| GitHub Copilot und OpenAI | kein Tool. Solange Previews eingerichtet sind, wird dem Agent erklärt, wie er die Preview-API des Relays aufruft, mit denselben Regeln und seiner Konversation schon in die Aufrufe eingetragen. Was du siehst, ist dasselbe. |
| Claude Cloud | keins: Eine Cloud-Session läuft in einer Sandbox bei Anthropic, und es gibt keinen Port und keinen Ordner auf deinem Rechner zu veröffentlichen |

<a id="actions"></a>

## Aktionen

| Aktion | Was sie tut | Parameter |
|---|---|---|
| [`create`](#create) | einen Port oder einen Ordner veröffentlichen | `port` oder `dir`, optional `label` |
| [`list`](#list) | die Previews dieser Konversation auflisten | |
| [`close`](#close) | eine der Previews dieser Konversation schließen | `token`, optional, wenn die Konversation genau eine hat |

Ein Ergebnis ist JSON mit `"ok": true` oder `"ok": false` und einem
`error`-Text. Das Tool schlägt nie auf andere Weise fehl; ein falscher Parameter
kommt als `error` zurück, den der Agent lesen kann.

<a id="create"></a>

### `create`

Veröffentlicht entweder einen Port oder einen Ordner, nie beides in einem
Aufruf. <kbd>Neu in 0.9.11</kbd> Wird derselbe Port oder Ordner in derselben Konversation
erneut veröffentlicht, kommt die Preview zurück, die schon läuft, mit demselben
Link und unveränderter Beschriftung; das Ergebnis sagt dann `"existing": true`.

| Parameter | Typ | |
|---|---|---|
| `port` | 1024–65535 | der lokale Port eines Dev-Servers |
| `dir` | Pfad | ein Ordner, der als einfache Dateien ausgeliefert wird: absolut oder relativ zum Arbeitsordner der Konversation |
| `label` | Text, bis zu 120 Zeichen | der Name auf der Preview-Karte |

<a id="create-port"></a>

#### Ein Dev-Server (`port`)

Das Relay reicht Anfragen an einen Server durch, der auf diesem Port lauscht.
Es startet diesen Server nicht, überwacht ihn nicht und startet ihn nicht neu; das bleibt ein
gewöhnlicher Hintergrund-Task des Agents, mit eigenem Stopp-Button.

Jede Preview liegt unter einem eigenen Pfad auf dem Preview-Hostnamen. Der
Browser fragt nach `/test_<token>/…`; das Relay entfernt dieses Präfix, bevor es
die Anfrage weiterreicht, und teilt der App das Präfix in `X-Forwarded-Prefix`
mit. Es schreibt keine Seiten um. Eine App funktioniert also, wenn die Links und
Asset-Adressen, die sie ausgibt, relativ sind oder das Präfix tragen, während
sie Anfragen ohne das Präfix beantwortet. Eine App, die `/assets/app.js` von der
Wurzel des Hosts anfragt, findet es nicht.

Deshalb wird der Agent angewiesen, `create` **zuerst** aufzurufen und den
`basePath` aus dem Ergebnis zu lesen, bevor er den Dev-Server startet.

<kbd>Neu in 0.9.44</kbd> Die eigene Beschreibung des Tools sagt, was der Proxy tut: Er
nimmt das Präfix weg, bevor er eine Anfrage weiterreicht, daher passt ein
Dev-Server, der das Präfix bei jeder Anfrage erwartet, nie. Vor 0.9.44 schlug
sie vor, den Server mit gesetztem Basispfad zu starten, etwa Vite `--base`,
Next.js `basePath` oder ein Express-Mount-Präfix, was nicht passt.
[Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#base-path) zeigt, was passt: ein Build, als
Ordner veröffentlicht, für Vite und als statischer Export von Next.js; die
Dev-Server von Vite und Next.js hinter einem kleinen Proxy, der das Präfix
wieder vorne anfügt; und Express mit seinen Routen auf `/`.

```json
{ "action": "create", "port": 5173, "label": "web app" }
```

```json
{
  "ok": true,
  "existing": false,
  "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/",
  "basePath": "/test_0123456789abcdef0123456789abcdef/",
  "token": "0123456789abcdef0123456789abcdef",
  "mode": "port",
  "hint": "Serve the app under /test_0123456789abcdef0123456789abcdef/ (the proxy strips the prefix and sends X-Forwarded-Prefix). Bind the dev server to 127.0.0.1, not 0.0.0.0: the relay's proxy reaches it there and nothing else should. Tell the user the URL and that the link is public."
}
```

<kbd>Neu in 0.9.17</kbd> Der `hint` sagt dem Agent außerdem, den Dev-Server an
`127.0.0.1` zu binden, nicht an `0.0.0.0`: Der Proxy des Relays erreicht ihn
dort, und sonst soll ihn nichts erreichen. Nur Sessions mit dem Tool `preview`
bekommen diese Zeile (siehe [Nach
Provider](#by-provider)). Agents, denen statt des Tools die Preview-API
beigebracht wird, bekommen sie nicht: GitHub Copilot und OpenAI sowie Grok,
wenn das Relay mit `OAR_MCP_SERVER=0` läuft.

<a id="create-dir"></a>

#### Ein Ordner (`dir`)

Das Relay liefert die Dateien des Ordners selbst aus. Es muss nichts laufen:
gut für eine Build-Ausgabe, ein Mockup, eine einzelne HTML-Datei oder einen
Coverage-Bericht.

- Der Ordner muss innerhalb des Arbeitsordners der Konversation liegen. Das
  wird bei jeder Anfrage erneut geprüft, sodass ein Link später nicht nach
  außerhalb führen kann.
- Dateien und Ordner, deren Namen mit einem Punkt beginnen (`.git`, `.env`),
  werden nie ausgeliefert, ebenso wenig Key-Dateien (`*.pem`, `*.key`,
  `id_rsa…`).
- Für einen Ordnerpfad wird `index.html` ausgeliefert.
- Relative Asset-Pfade funktionieren, wie sie sind, ebenso Pfade, die das
  Präfix tragen (`/test_<token>/assets/app.js`). Pfade ab der Wurzel des Hosts
  ohne Präfix (`/assets/app.js`) nicht. Ein Build mit dem Präfix als Basis
  passt also: siehe [Previews](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#frameworks).
- Keine WebSocket-Verbindungen.

```json
{ "action": "create", "dir": "./dist", "label": "built site" }
```

Das Ergebnis hat dieselben Felder, mit `"mode": "static"`.

<a id="list"></a>

### `list`

Listet die Previews der eigenen Konversation des Agents auf, mit `token`,
`label`, `url`, `target` (der Ordner oder `localhost:<port>`), `online` und der
Konversation. <kbd>Neu in 0.9.14</kbd> Vor 0.9.14 umfasste die Liste jede Preview des
Relays; das Token einer Preview ist ihr einziger Schutz, deshalb sieht ein Agent
jetzt nur seine eigenen. Die Liste für das ganze Relay gehört dir, unter
**Settings → Previews** und mit `/preview list`. Eine Preview, die das Relay nach einem Neustart nicht prüfen konnte, trägt `"unverified": true`
und wird nicht ausgeliefert, bis die Prüfung antwortet (siehe
[Nach einem Relay-Neustart](https://github.com/oar-sh/oar/wiki/Previews-%28DE%29#restart)).

```json
{ "action": "list" }
```

```json
{
  "ok": true,
  "enabled": true,
  "previews": [
    { "token": "0123456789abcdef0123456789abcdef", "label": "web app", "url": "https://preview.example.com/test_0123456789abcdef0123456789abcdef/", "target": "localhost:5173", "online": true, "conversationId": "3f9c…" }
  ]
}
```

<a id="close"></a>

### `close`

Schließt den Link. Ein Dev-Server dahinter läuft weiter.

| Parameter | Typ | |
|---|---|---|
| `token` | 32 Hex-Zeichen | das `token` aus `create` oder `list`. Darf weggelassen werden, wenn die Konversation genau eine Preview hat. |

Ohne `token` und mit mehreren Previews in der Konversation kommt der Aufruf mit
einem `error` und der Liste zur Auswahl zurück.

<kbd>Neu in 0.9.14</kbd> Ein Agent schließt nur die Previews seiner eigenen Konversation.
Das Token der Preview einer anderen Konversation wird abgelehnt:

```json
{ "ok": false, "error": "This preview belongs to another conversation; a conversation can close only its own previews. The owner can close it in Settings → Previews." }
```

```json
{ "action": "close", "token": "0123456789abcdef0123456789abcdef" }
```

```json
{ "ok": true, "closed": { "token": "0123456789abcdef0123456789abcdef", "label": "web app" } }
```

<a id="limits"></a>

## Grenzen

| Grenze | Wert |
|---|---|
| Gleichzeitige Previews, ganzes Relay | 8, oder <kbd>Neu in 0.9.32</kbd> der Wert von **Maximum live previews** (Maximale Zahl an Live-Previews) in **Settings → Previews**, 0 bis 128 (bis er gespeichert ist, `previews.maxLive`). Bei 0 wird jede Veröffentlichung abgelehnt |
| Welche Previews ein Agent auflisten und schließen kann | die seiner eigenen Konversation <kbd>Neu in 0.9.14</kbd> |
| Port | 1024–65535, und nie einer der eigenen Ports des Relays |
| Wohin eine Port-Preview zeigen darf | auf den eigenen Rechner des Relays (Loopback), dazu auf Hosts, die der Betreiber in `previews.allowedTargetHosts` einträgt |
| Wohin eine Ordner-Preview zeigen darf | in den Arbeitsordner der Konversation |
| Lebensdauer | bis sie geschlossen oder ihre Konversation gelöscht wird. <kbd>Neu in 0.9.11</kbd> Sie übersteht einen Relay-Neustart; eine Port-Preview endet, wenn der Rechner neu startet, eine Ordner-Preview, wenn ihr Ordner den Arbeitsordner verlässt. Eine Preview läuft nicht von selbst ab. |
| Beschriftung | 120 Zeichen |

Previews sind vom Relay getrennt: Sie werden auf einem eigenen Port unter einem
eigenen Hostnamen ausgeliefert, wo es keine der eigenen Seiten oder APIs des
Relays gibt. Previews teilen sich diesen Hostnamen untereinander, jede unter
ihrem eigenen Pfad.

> [!NOTE]
> **Der Bezug auf die Konversation ist keine Mauer**
>
> Das Relay beschränkt eine Preview-Anfrage auf die Konversation, die sie nennt,
> in der Query `conversationId` oder im Konversations-Header, den jeder
> Session-Worker und der MCP-Server von OAR senden. <kbd>Neu in 0.9.27</kbd> Ein Agent ruft
> mit dem Agent-Token seiner Session auf (`OAR_AGENT_TOKEN`), das an seine
> Konversation gebunden ist, das Relay nimmt die Beschränkung also aus dem Token,
> nicht aus der Anfrage: Ohne genannte Konversation listet, veröffentlicht und
> schließt es nur die Previews dieser Konversation, und wer eine andere nennt,
> bekommt `403 AUTH_PERSON_REQUIRED`. Das Agent-Token `cli` von
> `oar agent-token` bekommt gar keine Previews. <kbd>Neu in 0.9.46</kbd> Eine Session,
> deren Preview-Tool in ihrer [Tool-Auswahl](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#tools)
> ausgeschaltet ist, bekommt `403 TOOL_DISABLED`; das wird bei jeder Anfrage neu
> gelesen, und deine eigenen Aufrufe sind nicht betroffen. Nur das Relay-Token und dein
> angemeldeter Browser sehen jede Preview. Das hält die Tools der Agents
> auseinander; es ist keine Mauer gegen einen Agent, der es darauf anlegt, als
> eine andere Session zu handeln. Siehe
> [Grenzen dieses Schutzes](https://github.com/oar-sh/oar/wiki/Sicherheit-%28DE%29#not-closed).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/reference/agent-tools/preview/">oar.sh/de/docs/reference/agent-tools/preview/</a>. Änderungen hier werden überschrieben.</sub>
