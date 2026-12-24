<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Telegram-bots) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Ein eigener Telegram-Bot verbindet deine Sessions mit einem Chat in Telegram.
Deine Sessions schicken ihre Antworten, Ask-Karten und Fehler dorthin, und
was du in diesem Chat schreibst, geht an eine Session. Das Relay spricht
selbst mit Telegram, per Long Poll oder, pro Bot, per Webhook. Bots findest
du unter **⚙️ Settings → Bots**.

Der Web-Push der [Push-Benachrichtigungen](https://github.com/oar-sh/oar/wiki/Push-Benachrichtigungen-%28DE%29)
bleibt, wie er ist, und ein Fehler bei Telegram hält ihn nie auf.

<a id="add"></a>

## Einen Bot hinzufügen

1. Erstelle in Telegram mit @BotFather einen Bot und kopiere sein Token.
   BotFather gibt es als `<digits>:<secret>` aus.
2. Öffne **⚙️ Settings → Bots** und füge das Token in **Bot token**
   (Bot-Token) ein, das einzige nötige Feld. <kbd>Neu in 0.9.43</kbd> **Name (optional)**
   (Name, optional) darunter setzt einen eigenen Namen; bleibt es leer, nimmt
   der Bot den Namen, den er in Telegram hat, den in BotFather gesetzten, sonst
   seinen Benutzernamen. Vor 0.9.43 fragte das Formular zuerst nach einem
   Namen.
3. Drücke **Add bot** (Bot hinzufügen). Das Feld wird sofort geleert. Das
   Relay prüft das Token bei Telegram und legt es in seiner Secrets-Datei
   `relay-secrets.json` unter dem Bot ab. Es wird nie wieder angezeigt.

<a id="link"></a>

## Deinen Chat verknüpfen

**Make a start code** (Startcode erstellen) liefert einen Code, der einmal
und 10 Minuten lang gilt, mit seinem `t.me`-Link. Öffne den Link auf dem
Handy mit Telegram und drücke „Start“, oder schicke dem Bot `/start CODE`.
Dieser Chat ist dann verknüpft, und jeder andere Chat wird ignoriert.

Ein verknüpfter Bot hat stattdessen **Unlink chat** (Chat trennen). Um einen
anderen Chat zu verknüpfen, trenne zuerst den bisherigen.

<a id="polling"></a>

## Polling und sein Zustand

Jeder Bot zeigt, ob er Telegram abfragt, etwa "Running: listening to
Telegram." direkt nach **Add bot**, **Restart polling** (Polling neu
starten) oder **Replace token** (Token ersetzen). Scheitert eine erste Runde,
wechselt er zu seiner Zeile für gestoppt oder für einen neuen Versuch.

Ein gestopptes Polling sagt, warum und seit wann: Ein anderer Abfrager oder
ein Webhook nutzt den Bot, oder Telegram lehnt sein Token ab. **Restart
polling** startet es wieder.

<a id="notices"></a>

## Was der Bot schickt

- **Eine mit dem Bot verknüpfte Session** schickt ihre letzte Antwort jeder
  Runde, ihre Ask-Karten und ihre Fehler in den Chat des Bots. Eine
  Verknüpfung auf **Agent decides** (Agent entscheidet) <kbd>Neu in 0.9.47</kbd>
  schickt weniger; siehe [Link-Modus](#link-mode).
- **Andere Sessions** schicken nach den Schaltern des Bots unter **Send to
  Telegram** (An Telegram senden):

| Schalter | Standard | Was er schickt |
|---|---|---|
| **Forward urgent cards** (Dringende Karten weiterleiten) | An | Fragen, die ein Agent als dringend markiert hat. |
| **Forward all ask cards** (Alle Ask-Karten weiterleiten) | Aus | Jede Frage, die ein Agent dir stellt. |
| **Forward errors** (Fehler weiterleiten) | Aus | Gescheiterte Runden und gestoppte Worker. |
| **Skip while the app is open** (Auslassen, solange die App offen ist) | Aus | Nichts wird geschickt, solange OAR in einem Browser offen ist. |

So sieht eine Karte in Telegram aus:

- **Die `relay_tool`-Ask-Karte eines Agents** kommt mit ihrem Text und einem
  Button pro Option.
- **Die eigene Frage eines Agents** kommt mit ihrem Text und einem Hinweis,
  sie in OAR zu beantworten.
- **Freigaben, Sicherheitsprüfungen, Tool-Berechtigungen und jede andere
  Karte** kommen ohne Buttons und ohne ihren Text, nur mit einem Hinweis,
  OAR zu öffnen, um sie zu beantworten.

Nachrichten werden bei Telegrams 4096 Zeichen geteilt. <kbd>Neu in 0.9.47</kbd> Letzte
Antworten, Fehler und `notify`-Texte behalten ihr Markdown als
Telegram-Formatierung: fett, kursiv, durchgestrichen, Code, Codeblöcke, Links
und Zitate. Eine Überschrift wird zu einer fetten Zeile, eine Tabelle zu einer
reinen Textzeile pro Reihe. Ein Stück, das Telegram ablehnt, wird erneut als
reiner Text geschickt, ein Link als *Beschriftung (URL)*. Kartentexte und
Buttons bleiben, wie sie sind.

<kbd>Neu in 0.9.47</kbd> **Eine in OAR geschlossene Karte** aktualisiert ihre
Telegram-Nachricht einmal: Wenn du sie in OAR beantwortest oder verwirfst
oder ihr Agent sie zurückzieht, kommt die Zeile *Answered in OAR: …*,
*Dismissed in OAR* oder *Withdrawn by the agent* hinzu, und die Buttons
verschwinden. Nur Nachrichten im verknüpften Chat des Bots werden bearbeitet.

<a id="link-mode"></a>

### Link-Modus <kbd>Neu in 0.9.47</kbd>

Jede Verknüpfung einer Session mit einem Bot hat einen Modus. **Every reply**
(Jede Antwort), der Modus, mit dem jede Verknüpfung beginnt, schickt wie
oben. **Agent decides** (Agent entscheidet) schickt:

- die letzte Antwort und den Fehler einer Runde, die du aus Telegram
  gestartet hast oder in die eine Telegram-Nachricht gelenkt wurde;
- dringende Karten immer, auch wenn **Forward urgent cards** aus ist;
- andere Ask-Karten und Fehler nach den Schaltern des Bots unter **Send to
  Telegram**;
- was der Agent selbst mit [`notify`](#notify) schickt.

Umschalten kannst du ihn unter **Linked sessions** (Verknüpfte Sessions) auf
der Karte des Bots in Settings → **Bots** oder im Zeilenmenü der Session:
**Let the agent decide for bot** (Den Agent für den Bot entscheiden lassen)
und **Send every reply to bot** (Jede Antwort an den Bot schicken). Nur du
kannst ihn ändern, kein Agent.

<a id="notify"></a>

### Agents schreiben an Telegram <kbd>Neu in 0.9.47</kbd>

Auf einem Relay mit einem Bot, der mit einem Chat verknüpft ist, haben Agents
`relay_tool` `notify`, in beiden Link-Modi:

- `{text}` schickt eine Nachricht über die Bots, die mit der eigenen Session
  des Agents verknüpft sind, mit dem Titel der Session als Kopf und mit
  *Urgent ·* davor bei `urgency: "now"`. Eine Antwort darauf in Telegram
  kommt als Prompt an diese Session zurück.
- `{forward_reply: true}` schickt die letzte Antwort der laufenden Runde,
  wenn die Runde endet, einmal.

Höchstens 10 Texte pro Session in einer Stunde; ein gescheitertes Senden zählt
nicht. Ablehnungen: `NO_BOT_LINKED`, `SESSION_ARCHIVED`, `NO_RUNNING_TURN`,
`NOTIFY_RATE_LIMITED`, `BOT_SEND_FAILED`. Ohne einen Bot, der mit einem Chat
verknüpft ist, bekommen Agents `notify` nicht gezeigt. Eine Session, deren
Worker startete, bevor ein Bot verknüpft wurde, sieht es ab ihrem nächsten
Start. Wann es zu nutzen ist, sagst du deinen Agents selbst, etwa in deinen
eigenen Anweisungen.

<a id="sessions"></a>

## Sessions und Bots

Das [Zeilenmenü](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#menu) einer Session
(Rechtsklick oder langes Drücken auf dem Handy) hat **Link to bot** (Mit Bot
verknüpfen), danach **Make default for bot** (Als Standard für den Bot
setzen) und **Unlink from bot** (Vom Bot trennen), und es sagt, welche
Session die Standard-Session des Bots ist. Bei mehreren Bots hat es einen
Eintrag, **Telegram bots…** (Telegram-Bots…), der jeden Bot mit dem auflistet,
was er für die Session ist. Das [**︙**-Menü](https://github.com/oar-sh/oar/wiki/Das-Konversationsmen%C3%BC-%28DE%29#menu)
im Kopf hat **Telegram bots…** ebenfalls, für die offene Session, solange das
Relay einen Bot hat.

- **Die Standard-Session.** Die erste Session eines Bots ist seine
  Standard-Session. Wird sie getrennt, übernimmt die älteste verbliebene
  Session, eine aktive vor einer archivierten.
- **Eine kompaktierte Session** <kbd>Neu in 0.9.43</kbd> behält ihre Bots: Ihre
  Verknüpfungen und ihr Platz als Standard eines Bots gehen auf die neue
  Session über. Vor 0.9.43 behielt die alte, archivierte Session sie, und der
  Bot verstummte.
- **Eine archivierte Session** wird weder zum Verknüpfen noch als Standard
  angeboten und behält ihre Verknüpfungen. Solange sie archiviert ist,
  überspringen die Bots, mit denen sie verknüpft ist, sie: keine Hinweise,
  und eine Nachricht an sie bekommt eine kurze Antwort, dass sie archiviert
  ist, und nichts wird eingereiht. Das Menü sagt *skipped while archived*.
  Nach dem Wiederherstellen funktioniert sie wieder. Eine bestehende
  Verknüpfung lässt sich lösen. Andere Bots schicken ihre gewohnten Hinweise.

<a id="chat"></a>

## Was du im Chat schreibst

- **Eine Nachricht** im verknüpften Chat ist ein Prompt an die
  Standard-Session des Bots.
- **Eine Antwort auf eine Nachricht des Bots** ist ein Prompt an die Session
  dieser Nachricht; auf die Nachricht einer Ask-Karte ist sie eine getippte
  Antwort auf die Karte.
- Ein Prompt geht so ein wie das Senden eines Agents und lenkt eine laufende
  Runde. Ein Fehler wird im Chat gemeldet.
- <kbd>Neu in 0.9.47</kbd> Ging eine einfache Nachricht an die Standard-Session,
  während zuletzt eine andere verknüpfte Session geschrieben hat, antwortet
  der Bot mit einer Zeile, die die Standard-Session nennt und wie du die
  andere Session erreichst: Antworte auf ihre Nachricht, oder `/use`.
- **Ein Druck auf einen Button** beantwortet eine `relay_tool`-Ask-Karte,
  solange sie offen ist. Jede andere Karte bleibt offen, und der Druck sagt,
  dass sie in OAR zu beantworten ist.
- Nur Textnachrichten werden angenommen.

| Befehl | Was er tut |
|---|---|
| `/sessions` | Listet die verknüpften Sessions auf. |
| `/use` | Wählt mit einer Nummer oder einem Namen die Standard-Session. |
| `/status` | Sagt, was die Standard-Session gerade tut. |
| `/help` | Listet die Befehle auf. |

Eine archivierte Session bekommt eine kurze Antwort „archiviert“, und nichts
wird eingereiht: eine einfache Nachricht an eine archivierte
Standard-Session, eine Antwort auf ihre Nachricht oder `/use` auf sie per
Nummer oder per Namen, der nur auf sie passt. Eine aktive Session, auf die
der Name passt, gewinnt. `/sessions` und `/status` kennzeichnen sie.

<a id="webhook"></a>

## Webhook-Modus

**Switch to webhook** (Auf Webhook umstellen) lässt Telegram die Updates des
Bots an die öffentliche https-Adresse des Relays schicken, statt abgefragt
zu werden. **Switch to polling** (Auf Polling umstellen) entfernt den Webhook
bei Telegram und fragt wieder ab. Ein Bot fragt nie ab und nimmt zugleich
Webhooks an.

- **Er braucht die öffentliche https-Adresse des Relays**: die unter
  **Settings → Remote relays** (Einstellungen → Remote-Relays) eingetragene,
  oder OAR über https geöffnet.
- **Die Route** `POST /api/telegram/:botId/webhook` ist öffentlich. Sie
  nimmt ein Update nur für einen Bot im Webhook-Modus an, dessen
  Secret-Header passt, in konstanter Zeit gegen einen Hash geprüft; das
  Secret selbst wird nirgends gespeichert. Alles andere, auch ein Bot im
  Polling-Modus, bekommt dieselbe leere 401, im Polling-Modus nimmt die Route
  also nichts an. Siehe [Was das Token braucht](https://github.com/oar-sh/oar/wiki/Das-Relay-Token-und-wer-das-Relay-erreicht-%28DE%29#table).
- **Ein Update, das Telegram zweimal zustellt,** wird einmal behandelt.
- **Ein neues Token** im Webhook-Modus entfernt den Webhook und fragt wieder
  ab.

<a id="manage"></a>

## Token ersetzen, Bot entfernen

- **Replace token** nimmt nach einem Widerruf bei BotFather das neue Token
  des Bots an und lässt den Chat verknüpft. Das Token eines anderen Bots wird
  abgelehnt.
- **Remove bot** (Bot entfernen) löscht den Bot, sein Token und seine
  Verknüpfungen.

Die Rückkehr zu 0.9.41 kann die Tokens der Bots verlieren; siehe
[Zurück zu 0.9.41](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#downgrade-0-9-41).

<a id="routes"></a>

## Routen

| Route | Was sie tut |
|---|---|
| `GET /api/bots` | Listet die Bots auf, jeden mit seinen Sessions und ob jede archiviert ist. |
| `PATCH /api/bots/:id` | Ändert die Einstellungen eines Bots. |
| `POST /api/bots/:id/token` | Ersetzt das Token eines Bots. |
| `POST /api/bots/:id/mode` | Schaltet einen Bot zwischen Polling und Webhook um. |
| `POST` und `DELETE /api/bots/:id/sessions/:conversationId` | Verknüpft eine Session mit einem Bot oder trennt sie. |
| `POST /api/bots/:id/sessions/:conversationId/default` | Macht eine Session zur Standard-Session des Bots. |
| `POST /api/bots/:id/sessions/:conversationId/mode` | <kbd>Neu in 0.9.47</kbd> Setzt den Modus einer Verknüpfung, `all` oder `agent`. |
| `POST /api/telegram/:botId/webhook` | Die Updates von Telegram im Webhook-Modus. Die einzige, die kein Token braucht. |

Alle außer der letzten sind Owner-Routen.

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/devices/telegram-bots/">oar.sh/de/docs/devices/telegram-bots/</a>. Änderungen hier werden überschrieben.</sub>
