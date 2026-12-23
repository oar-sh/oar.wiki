<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-conversation-menu) · **Deutsch** · [Español](https://github.com/oar-sh/oar/wiki/El-men%C3%BA-de-la-conversaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E8%8F%9C%E5%8D%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E9%81%B8%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Der Header einer Konversation sagt dir, in welcher Konversation du bist und wie
es ihr geht. Seine Icon-Buttons öffnen, was du oft brauchst, und das Menü `︙`
an seinem rechten Rand enthält alles andere, was du mit der Konversation oder
mit dem Relay tust und was nicht zum Schreiben einer Nachricht gehört. Diese
Seite listet alles auf, eine Zeile pro Element, mit den Beschriftungen genau
so, wie die App sie zeigt.

<a id="header"></a>

## Der Header

Von links nach rechts:

| Element | Was es zeigt |
|---|---|
| **☰** | Öffnet und schließt die Konversationsliste. Auf dem Handy gleitet die Liste über die Konversation, und so öffnest du sie. Solange die Liste geschlossen ist, tragen die Striche die Farbe des Relays (siehe [den Statuspunkt](#dot)); auf einem größeren Bildschirm bleiben sie schlicht. |
| Titel | Der Titel der Konversation. Bevor du eine öffnest, steht dort *Select or start a conversation* (Konversation auswählen oder starten). Ändern kannst du ihn mit **✍️ Edit conversation title** (Titel der Konversation bearbeiten) im Menü. |
| **👁** vor dem Titel | Erscheint, solange mindestens eine Person den geteilten Link der Konversation offen hat. Fahr mit der Maus darüber, um die Zahl der Betrachter zu sehen. Siehe [Betrachter](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#watchers). |
| Die Icon-Buttons | <kbd>Neu in 0.9.21</kbd> **📍**, **🙈**, **🔍**, **🧠**, **📊**, <kbd>Neu in 0.9.42</kbd> **📁**, **☀️** oder **🌙** und **⛶**, siehe [unten](#icons). |
| **✕** | <kbd>Neu in 0.9.42</kbd> Erscheint vor **︙**, solange Projects, die Inbox, Status oder Media an der Stelle des Verlaufs stehen. Es schließt die Ansicht wie Zurück, zurück zur Konversation, aus der sie geöffnet wurde. |
| **︙** | Das Menü, siehe [unten](#menu). Vor 0.9.21 war es **⋯**. |

Unter dem Titel sagen Zeilen mehr über die Konversation. Jede ist
ausgeblendet, wenn sie nichts zu zeigen hat:

| Zeile | Was sie zeigt |
|---|---|
| **via agent · "title"** (über Agent · „Titel“) | Erscheint, wenn ein Agent in einer anderen Konversation auf diesem Relay diese gestartet hat. Es öffnet jene Konversation, solange sie noch in deiner Liste ist; sonst ist es reiner Text. Siehe [Agent-Sessions](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29#what-you-see). |
| **👁 watching N sessions** (beobachtet N Sessions) | Ein Chip, der erscheint, solange diese Konversation andere Sessions abonniert hat; bei einem Abonnement aller Sessions zeigt er *watching all sessions* (beobachtet alle Sessions). Klick darauf für die Liste. Siehe [Sessions beobachten](https://github.com/oar-sh/oar/wiki/Sessions-beobachten-%28DE%29#chip). Eine Konversation, die andere beobachten, zeigt **watched** (beobachtet). |
| **⏰ N scheduled** (N geplant) | Die Zeitpläne der Konversation, mit der nächsten Zeit. Siehe [Geplante Prompts](https://github.com/oar-sh/oar/wiki/Geplante-Prompts-%28DE%29#see). |
| Arbeitsordner | Der Ordner, in dem die Konversation arbeitet, bei jedem Provider außer Claude Cloud. Bei einem Claude-Cloud-Chat nennt die Zeile stattdessen Repository und Branch, geschrieben wie `☁ example-org/sample-repo · main`. |
| Session-Verbrauch | Eine Zeile von GitHub Copilot wie `Session: 0.42 AIC used`, mit ` · ` verbunden mit dem Anteil am Monatsplan und den Premium-Anfragen, wenn sie bekannt sind. Andere Provider haben keine. Siehe [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28DE%29). |

<kbd>Neu in 0.9.42</kbd> Diese Chips sind eine Zeile. Sie steht neben dem Titel, wenn
Platz ist, sonst in einer zweiten Zeile; nur der Ordner schrumpft. Der Header
belegt nie mehr als zwei Zeilen.

<kbd>Neu in 0.9.21</kbd> Auf dem Handy (ein Fenster bis 680 px breit) hat der Header zwei
Zeilen. **☰**, der Titel, die Icon-Buttons und **︙** teilen sich die erste. Die
Zeilen unter dem Titel teilen sich die zweite, als eine Zeile, die seitwärts
scrollt, mit kurzen Beschriftungen: `↗ title` für den Agent, der die
Konversation gestartet hat, `👁 7` für die Sessions, die sie beobachtet,
**watched**, `⏰ 04:15` für den nächsten Zeitplan und der eigene Name des
Ordners. Tipp auf den Ordner, um seinen vollen Pfad zu sehen. Ein Header ohne
Inhalt für die zweite Zeile bleibt einzeilig. Ein quer gehaltenes Handy hat
einen einzeiligen Header, siehe
[Ein quer gehaltenes Handy](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#phone-landscape).

Modell, Reasoning-Effort und Modus stehen nicht im Header. Sie sind in den
Einstellungen des Eingabebereichs; siehe [Der Eingabebereich](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29#settings).

<a id="icons"></a>

### Die Icon-Buttons <kbd>Neu in 0.9.21</kbd>

Jeder Icon-Button bleibt im Header, solange dort Platz für ihn ist. Wird der
Header schmal, wandern die Buttons unter ihren vollen Namen ins **︙**-Menü,
die letzten zuerst, also **⛶** vor **📍**.

| Button | Im Menü | Was er tut |
|---|---|---|
| **📍** | **📍 Pinned messages** (Angepinnte Nachrichten) | Angepinnte Nachrichten. Erscheint erst, wenn die Konversation angepinnte Nachrichten hat, mit ihrer Anzahl. Siehe [Angepinnte Nachrichten](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#pins). |
| **🙈** | **🙈 Hidden from shared viewers** (Für Betrachter der Freigabe ausgeblendet) | <kbd>Neu in 0.9.11</kbd> Nachrichten, die vor Betrachtern des geteilten Links verborgen sind. Erscheint nur, solange die Konversation welche verbirgt, mit ihrer Anzahl. Siehe [Die 🙈-Liste](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#hidden-list). |
| **🔍** | **🔍 Search messages** (Nachrichten durchsuchen) | Durchsucht den Text der Nachrichten: <kbd>Neu in 0.9.44</kbd> in der offenen Konversation mit **This conversation** (Diese Konversation), oder in allen, archivierte eingeschlossen, mit **Whole relay** (Ganzes Relay). Vor 0.9.44 durchsuchte es immer alle Konversationen. Siehe [Suche](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29#search). |
| **🧠** | **🧠 Context usage** (Kontextnutzung) | **Check current context** (Aktuellen Kontext prüfen): öffnet für diese Konversation ein Fenster [*Context usage*](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29#dialog). Ohne offene Konversation sagt dir das Fenster nur, dass du eine öffnen sollst. |
| **📊** | **📊 Check Usage** (Verbrauch prüfen) | Öffnet ein Fenster [*Plan usage*](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#open) mit einem Tab und einer Karte pro Provider, beginnend beim Tab des Providers, mit dem du arbeitest. |
| **📁** | **📁 Projects** (Projekte) | <kbd>Neu in 0.9.42</kbd> Öffnet [Projects](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29#view) an der Stelle des Verlaufs, mit oder ohne offene Konversation. Solange Projects zu sehen ist, hält der Header nur **📁**, sein **✕** und **︙**. Vor 0.9.42 war es im Kopf der Konversationsliste. |
| **☀️** oder **🌙** | **☀️ Day mode** (Tagmodus) oder **🌙 Night mode** (Nachtmodus) | Wechselt zwischen hellem und dunklem Theme. Der Tooltip und der Menüeintrag nennen den Modus, zu dem du wechselst. Er setzt denselben Wert wie **Theme** unter [**Settings → Appearance**](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#theme) (Einstellungen → Darstellung). Da, sobald du angemeldet bist, mit oder ohne offene Konversation, und das einzige Element der [geteilten Nur-Lese-Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#viewer). |
| **⛶** | **⛶ Fullscreen** (Vollbild) | Schaltet den Vollbildmodus um. Erscheint nur auf dem Handy und nicht in der installierten App. |

<a id="dot"></a>

### Der Statuspunkt

Der [Statuspunkt](https://github.com/oar-sh/oar/wiki/Darstellung-und-Tastatur-%28DE%29#status-dot) des Relays sitzt oben in der Konversationsliste, neben **+ New Chat** (Neuer Chat).
Fahr mit der Maus darüber für einen Satz, der mehr sagt als die Farbe.

| Farbe | Bedeutung |
|---|---|
| Grau | Der Browser erreicht das Web-Relay nicht. Tooltip: *Web relay unreachable* (Web-Relay nicht erreichbar). |
| Grün | Das Relay antwortet. Tooltip: *Web relay reachable* (Web-Relay erreichbar). Er nennt zusätzlich, wie viele Session-Worker gerade arbeiten, beeinträchtigt sind oder auf eine Rückfrage warten, oder *CLI offline*, wenn kein Worker verbunden ist. |
| Bernstein | Das Relay antwortet und ist außerdem über einen verbundenen [Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Das-Relay-%C3%BCber-einen-Cloudflare-Tunnel-erreichen-%28DE%29) erreichbar. Tooltip: *Web relay reachable via Cloudflare Tunnel* (Web-Relay über Cloudflare Tunnel erreichbar). |

Ein Tunnel, der eingerichtet, aber nicht verbunden ist, lässt den Punkt grün und
sagt das im Tooltip, etwa *Web relay reachable; Cloudflare tunnel disconnected* (Web-Relay erreichbar; Cloudflare-Tunnel getrennt).

<a id="menu"></a>

## Das `︙`-Menü

Das Menü hat überall dieselbe Reihenfolge. Manche Einträge brauchen eine offene
Konversation und fehlen, statt ausgegraut zu sein, wenn keine offen ist; die
anderen sind da, sobald du angemeldet bist, sodass **⚙️ Settings**
(Einstellungen) auch bei einer frischen Installation erreichbar ist. Die ersten
beiden Zeilen sind Informationen; nur **🚮 Empty queue** (Queue leeren) in der
zweiten ist ein Bedienelement.
<kbd>Neu in 0.9.21</kbd> Unter **✍️ Edit conversation title** folgen die [Icon-Buttons](#icons),
die im Header keinen Platz finden, in dieser Reihenfolge: **📍 Pinned messages**,
**🙈 Hidden from shared viewers**, **🔍 Search messages**, **🧠 Context usage**,
**☀️ Day mode** oder **🌙 Night mode**, **📊 Check Usage**, <kbd>Neu in 0.9.42</kbd>
**📁 Projects** und **⛶ Fullscreen**.

> [!NOTE]
> **Das ist nicht das Zeilenmenü**
>
> Ein Rechtsklick auf eine Zeile in der Konversationsliste öffnet ein anderes,
> kürzeres Menü. Siehe [Die Konversationsliste](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#menu).

| Eintrag | Erscheint | Was er tut |
|---|---|---|
| Version der PWA-Shell | Immer | Nennt die Version der App-Shell, die dein Browser geladen hat, etwa `v0.9.19`. |
| Queue, **🚮 Empty queue** | Immer | Die Queue zählt als `pending=0, processing=0, parked=0`. **🚮 Empty queue** fragt *Drop all queue rows in pending, processing, and parked states?* und verwirft dann jede wartende, laufende und zurückgestellte Nachricht aller Konversationen. Das lässt sich nicht rückgängig machen. Siehe [Turns und die Queue](https://github.com/oar-sh/oar/wiki/Turns-und-die-Queue-%28DE%29). |
| Die Kostenzeile `OpenAI images: …` | Ein [OpenAI-Image-Chat](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image) ist offen | <kbd>Neu in 0.9.25</kbd> Was die Bilder des Chats bisher gekostet haben, etwa `OpenAI images: USD 0.84 in this chat (4 images)`, und wie viel davon geschätzt ist. Siehe [Was Bild-Turns kosten](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29#image-costs). |
| **✍️ Edit conversation title** | Eine Konversation ist offen | Macht den Titel zu einem Feld (bis zu 120 Zeichen) mit **Save** (Speichern) und **Cancel** (Abbrechen). Der Menü-Button ist gesperrt, solange du bearbeitest. Siehe [Der Titel](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#title). |
| Die Einträge der Icon-Buttons | Solange der Header keinen Platz für den Button hat | Wie der [Button](#icons). **☀️ Day mode** oder **🌙 Night mode** ist der einzige Eintrag in der [geteilten Nur-Lese-Ansicht](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#viewer). |
| **➡️ Share conversation** (Konversation teilen) | Eine Konversation ist offen | Erstellt den öffentlichen Nur-Lese-Link und kopiert ihn. Siehe [Teilen](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#create). |
| **⛔ Stop sharing** (Teilen beenden) | Die offene Konversation hat einen Link | <kbd>Neu in 0.9.11</kbd> Beendet den Link nach einer Bestätigung und löscht sein Zugriffsprotokoll. Siehe [Deine geteilten Links](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#manage). |
| **🔍 Preview as shared** (Ansicht wie geteilt) | Eine Konversation ist offen | <kbd>Neu in 0.9.11</kbd> Zeigt die Konversation so, wie ihr Link es täte, mit ersetzten Pfaden in Grün und mit dem, was noch wie ein Pfad aussieht, in Bernstein. Erstellt keinen Link. Siehe [Ansicht wie geteilt](https://github.com/oar-sh/oar/wiki/Eine-Konversation-teilen-%28DE%29#preview). |
| **🗄️ Archive conversation** (Konversation archivieren) | Eine Konversation ist offen | Archiviert die Konversation. Es fragt zuerst nach, wenn der Worker der Konversation noch läuft oder ein Turn arbeitet, und <kbd>Neu in 0.9.44</kbd> wenn sie unbeantwortete Asks hat: behalten, zurückziehen oder abbrechen, siehe [Karten archivierter Sessions](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29#archived). Eine Offline-Konversation ohne unbeantwortete Asks wird sofort archiviert. Bei einer archivierten Konversation lautet der Eintrag **📂 Unarchive conversation** (Konversation aus dem Archiv holen). Siehe [Archivieren und aus dem Archiv holen](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29#archive). |
| **🧩 Session group…** (Session-Gruppe…) | Eine Konversation ist offen | <kbd>Neu in 0.9.11</kbd> Öffnet die Gruppenauswahl für die Konversation: sie einer Gruppe hinzufügen, eine neue anlegen, sie verschieben oder herausnehmen. Siehe [Session-Gruppen](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29#menu). |
| **🤖 Telegram bots…** (Telegram-Bots…) | Eine Konversation ist offen und das Relay hat einen Bot | <kbd>Neu in 0.9.42</kbd> Verknüpft die offene Session mit einem [Telegram-Bot](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29#sessions), macht sie zum Standard des Bots oder trennt sie. |
| **📜 Worker log** (Worker-Log) | Eine Konversation ist offen | <kbd>Neu in 0.9.30</kbd> Zeigt live, was der Worker-Prozess der Konversation in sein Log geschrieben hat, mit unkenntlich gemachten Zugangsdaten. Siehe [unten](#worker-log). |
| **🤗 Select Models** (Modelle auswählen) | Immer | Wählt, welche erkannten Modelle in den Auswahlen erscheinen. Für das ganze Relay gespeichert. Siehe [Select Models](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29#select-models). |
| **🗂️ Change CWD** (Arbeitsordner ändern) | Eine Konversation ist offen, und es ist kein Claude-Cloud-Chat | Setzt den Ordner für den nächsten Start oder startet den Agent in einem neuen Ordner neu. Siehe [Später ändern](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29#change-cwd). |
| **🌿 Git changes** (Git-Änderungen) | Eine Konversation ist offen | Öffnet ein Fenster mit dem Branch und den geänderten Dateien des Git-Repositorys im Arbeitsordner der Konversation, einem Diff für jede Datei und einem Button **⬇ Pull**. Siehe [Git-Änderungen](https://github.com/oar-sh/oar/wiki/Git-%C3%84nderungen-%28DE%29). |
| **☁️ Open on claude.ai** (Auf claude.ai öffnen) | Ein Claude-Cloud-Chat, dessen Cloud-Session existiert | Öffnet die Session auf claude.ai. Siehe [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28DE%29#working). |
| **🖼️ Media** (Medien) | Immer | <kbd>Neu in 0.9.25</kbd> Zeigt die Bilder, Videos und Dateien jeder Konversation auf dem Relay, anstelle der Konversation; wähl es noch einmal, um zurückzugehen. Siehe [Die Mediengalerie](https://github.com/oar-sh/oar/wiki/Bilder%2C-Medien-und-Formeln-%28DE%29#gallery). |
| **⚙️ Settings** | Immer | Öffnet den Einstellungsdialog, mit oder ohne Konversation. Siehe [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#opening). |
| **ℹ️ About OAR · *version*** (Über OAR · Version) | Immer, aber nicht in der geteilten Ansicht | <kbd>Neu in 0.9.11</kbd> Öffnet, was dieses Relay ist und getan hat. Siehe [About OAR](#about). |
| **🌄 Restart web relay** (Web-Relay neu starten) | Immer | Reiht einen Relay-Neustart ein. Solange einer eingereiht ist, lautet die Beschriftung **🌄 Restart pending…** (Neustart ausstehend…). Siehe [unten](#restart). |
| **💤 Suspend host** (Host in den Ruhezustand versetzen) | Außer in den Einstellungen abgeschaltet | Versetzt den Rechner des Relays in den Ruhezustand, sobald die Agents fertig sind. Solange einer eingereiht ist, lautet die Beschriftung **💤 Suspend pending…** (Ruhezustand ausstehend…). Siehe [unten](#suspend). |
| **☠️ Kill session** (Session beenden) | Eine Konversation ist offen; ausgegraut, solange sie keine Worker-Session hat | Stoppt den Worker der Konversation. Siehe [unten](#kill). |

Zwei Aktionen, die ältere Versionen hatten, **🗜️ Compact** (Kompaktieren) und
**🔄️ Refresh history** (Verlauf aktualisieren), sind nicht mehr im Menü.
Kompaktieren ist der Befehl `/compact` im Eingabebereich; siehe
[Kompaktieren](https://github.com/oar-sh/oar/wiki/Eine-Konversation-kompaktieren-%28DE%29).

In der geteilten Ansicht bleibt nur Tag oder Nacht, als Button im Header oder
als einziger Eintrag des Menüs, und der Menü-Button bleibt bedienbar, auch wenn
die geteilte Konversation nicht geladen werden konnte.

<a id="about"></a>

## About OAR (Über OAR) <kbd>Neu in 0.9.11</kbd>

**ℹ️ About OAR** nennt im Menü die Version des Relays, etwa
`ℹ️ About OAR · 0.9.20`, und öffnet ein Fenster damit, was dieses Relay ist und
getan hat:

- die Version, den Commit (bei einem Git-Checkout) und wann das Relay
  gestartet ist;
- jeden eingeschalteten Provider mit seiner CLI- und SDK-Version und ob er
  online ist. DeepSeek steht nicht in dieser Liste, auch wenn es eingeschaltet
  ist;
- Konversationen, Turns und Nachrichten seit der ersten Konversation, Turns pro
  Provider und den Verbrauch, den die Provider melden: Premium-Anfragen bei
  Copilot, Tokens und Kosten bei Cursor und Grok, Kosten bei Claude Cloud.
  DeepSeek-Turns werden gezählt, ihre Ausgaben stehen aber auf der
  [Verbrauchskarte](https://github.com/oar-sh/oar/wiki/DeepSeek-%28DE%29#usage-card) von DeepSeek, nicht hier;
- <kbd>Neu in 0.9.20</kbd> die Tokens jedes Providers seit Beginn, Claude, Claude API
  und DeepSeek eingeschlossen, in einer Zeile **Tokens (all time)** (Tokens,
  gesamt): die Summe, dann frische Eingabe, Ausgabe, Cache-Schreib- und
  Cache-Lesezugriffe getrennt, mit `—`, wo kein Turn einen Wert gemeldet hat.
  Copilot-Turns auf deinem eigenen Key haben eine eigene Zeile, etwa
  **Tokens (all time), own OpenAI key** (Tokens, gesamt, eigener OpenAI-Key).
  Bei Claude API und DeepSeek sagt die Zeile, bis wann die von vor dem Upgrade
  übernommenen Tage die Cache-Schreibzugriffe in der Eingabe enthalten.
  [Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29#tokens) zeigt dieselben Tokens nach
  Tag und Modell;
- <kbd>Neu in 0.9.20</kbd> die Datenbankdatei, auf der das Relay läuft, mit Pfad und
  Größe, und eine Zeile **Backups**: das letzte Backup mit Zeit und Größe oder
  warum es keines gab, wie viele von wie vielen behalten werden, und der Ordner;
- Laufzeit und die laufenden Worker. <kbd>Neu in 0.9.21</kbd> Unter der Version steht,
  ob sie alle auf dem Build dieses Relays laufen, etwa *Workers: 14, all on
  this build* (Worker: 14, alle auf diesem Build) oder *Workers: 14, 3 on an
  older build* (Worker: 14, 3 auf einem älteren Build); siehe
  [Worker nach einem Update](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#recycle).

Ist [**Check for updates automatically**](https://github.com/oar-sh/oar/wiki/OAR-aktualisieren-%28DE%29#check) (Automatisch nach Updates suchen) eingeschaltet, nennt
es die neueste Version; ist die Prüfung aus, sagt es, wo du sie einschaltest.
Es selbst sendet nichts an oar.sh. Betrachter eines geteilten Links bekommen
den Eintrag nicht.

Das Fenster liest `GET /api/about`, wofür eine Anmeldung nötig ist. Das
Relay zählt eine große Datenbank in kleinen Schritten und behält die Summen
eine Minute lang, sodass sofortiges erneutes Öffnen dieselben Zahlen zeigt.

<a id="tmux"></a>

## Die tmux-Konsole

Vor 0.9.28 hatte das Menü **🖥️ Inspect tmux console** (tmux-Konsole ansehen),
eine Nur-Lese-Ansicht des Workers der Konversation, gezeichnet mit xterm.js.
Der Eintrag wurde in 0.9.28 entfernt.
<kbd>Neu in 0.9.30</kbd> **📜 Worker log** zeigt die Ausgabe des Workers in der Seite;
siehe [unten](#worker-log). Die Datei selbst ist die
`worker-<session>.log` des Workers; siehe [Logs](https://github.com/oar-sh/oar/wiki/Dateien-und-Ordner-%28DE%29#logs).
Session-Worker laufen weiterhin unter tmux, wo es installiert ist.

<a id="worker-log"></a>

## Worker log (Worker-Log) <kbd>Neu in 0.9.30</kbd>

**📜 Worker log** zeigt, was der Worker-Prozess der Konversation in sein Log
geschrieben hat: seine Debug-Zeilen, seine Fehler und die Ausgabe des
Providers. Es steht jedem Chat mit einem Worker zur Verfügung, Claude Cloud
eingeschlossen.

- **Wo es sich öffnet.** Wie die [Konsole](https://github.com/oar-sh/oar/wiki/Hintergrund-Tasks-%28DE%29#console)
  eines Hintergrund-Tasks: auf einem breiten Bildschirm über dem
  Eingabebereich, auf dem Handy im Vollbild. **×**, Escape, ein Klick
  außerhalb, der Zurück-Button oder das Öffnen einer anderen Konversation
  schließt es.
- **Was es zeigt.** Die letzten 2.000 Zeilen und, solange es offen ist, neue
  Zeilen live; **Jump to end ↓** (Zum Ende springen) bringt dich zurück,
  nachdem du nach oben gescrollt hast. **Load earlier** (Frühere laden)
  blättert zurück, bis zu 5 MB.
- **Der Header** nennt den Provider, die Session, Größe und letzten
  Schreibzugriff der Datei, ihren Pfad auf dem Relay-Host und die frühere Datei
  (`.1`), in die ein Neustart des Workers das bisherige Log verschoben hat.
- **Zugangsdaten werden auf dem Relay unkenntlich gemacht**, bevor etwas die
  Seite erreicht; die Datei auf dem Host bleibt unverändert. Die Bereinigung
  kennt die Formen von Keys, Tokens, Headern, Cookies und `key=value`-Paaren,
  ein Geheimnis in ungewöhnlicher Form kann also trotzdem sichtbar sein. Einen
  Download gibt es nicht.
- **Wer es lesen kann.** Du, in der Seite des Relays, und der eigene Agent der
  Konversation, mit [`read_worker_log`](https://github.com/oar-sh/oar/wiki/relay_tool-%28DE%29#read-worker-log).
  Keine andere Session und kein gekoppeltes Relay.

Ein Chat, dessen Worker noch nichts geschrieben hat, sagt *No worker log yet*
(Noch kein Worker-Log) und nennt den Log-Ordner.

<a id="restart"></a>

## Restart web relay (Web-Relay neu starten)

**🌄 Restart web relay** fragt zuerst nach und reiht dann einen Neustart des
Relays ein. Der Neustart wartet, bis kein Turn mehr läuft, unterbricht also nie
einen; ein Banner auf jedem Gerät zeigt das Warten. Das Relay ist in wenigen
Augenblicken zurück, und die offene Seite verbindet sich neu. Wie lange es
wartet, was erhalten bleibt und was verloren geht, steht unter
[Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#restart).

<kbd>Neu in 0.9.13</kbd> Das Fenster listet zuerst auf, auf die Turns welcher Sessions der
Neustart warten würde, wie viele Nachrichten er zurückhalten würde und welche
Hintergrund-Tasks weiterlaufen. **🌄 Restart when idle** (Neu starten, wenn
nichts läuft) reiht den Neustart ein; **Restart now** (Jetzt neu starten)
wartet nicht. Das Banner nennt die Sessions als Links, zeigt, wie lange es
schon wartet, und hat **Restart now** und **Cancel restart** (Neustart
abbrechen). Nach [**Ask after a queued relay
restart has waited**](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#relays) (Nachfragen, nachdem ein eingereihter Relay-Neustart gewartet hat), standardmäßig 30
Minuten, fragt es, ob jetzt neu gestartet, weiter gewartet oder abgebrochen
werden soll. Wählst du den Menüeintrag, während ein Neustart eingereiht ist,
bekommst du dieselbe Auswahl.

Jeder angemeldete Browser kann den Neustart einreihen: Dafür braucht es eine
Anmeldung und sonst nichts. <kbd>Neu in 0.9.11</kbd> Vor 0.9.11 lehnte das Relay ihn
über das lokale Netzwerk und von einem Proxy auf einem anderen Rechner ab, und
trotzdem meldete die Seite Erfolg. Lehnt das Relay die Anfrage jetzt ab, zeigt
die Seite den Grund des Relays, und eine Anfrage, die keine Antwort bekam, sagt
das. In einem Terminal auf dem Rechner des Relays tut `oar restart` dasselbe.

<a id="suspend"></a>

## Suspend host (Host in den Ruhezustand versetzen)

**💤 Suspend host** (siehe auch [Den Host in den Ruhezustand versetzen](https://github.com/oar-sh/oar/wiki/Den-Host-in-den-Ruhezustand-versetzen-%28DE%29)) öffnet ein Fenster mit dem Titel *Suspend host*, das auflistet, was
noch läuft (Turns, Hintergrund-Agents, offene CI-Läufe). Läuft nichts, fragt es
*Put this PC to sleep?* (Diesen PC in den Ruhezustand versetzen?), und der Rechner schläft 30 Sekunden nach deiner
Bestätigung ein, mit einem Countdown-Banner auf jedem Gerät, das einen Button
**Cancel** hat. Sind noch Agents aktiv, bietet es **💤 Suspend when idle**
(Ruhezustand, wenn nichts läuft) an: Der Rechner schläft ein, sobald sie fertig
sind und 2 Minuten lang alles ruhig war. Öffne den Eintrag erneut (jetzt
**💤 Suspend pending…**) oder nutze das Banner, um abzubrechen.

Das funktioniert nur, wenn das Relay unter Windows läuft. Auf einem anderen
System sagt das Fenster *Host suspend is only available when the relay runs on
Windows.* Der Eintrag erscheint standardmäßig auf jedem System.
**Show Suspend host action** (Aktion „Host in den Ruhezustand versetzen“
anzeigen) unter **Settings → Appearance** blendet ihn in deinem Browser ein
oder aus; siehe [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29#appearance).

<a id="kill"></a>

## Kill session (Session beenden)

**☠️ Kill session** fragt nach einer Bestätigung und stoppt dann den Worker der
Konversation und die Prozesse, die er gestartet hat. Ein laufender Turn endet
und braucht einen erneuten Versuch oder eine neue Nachricht; die Konversation,
ihr Verlauf und eingereihte Nachrichten bleiben, und die nächste Nachricht
startet einen frischen Worker, der die Session des Providers fortsetzt. Nutze
es, wenn eine Konversation hängt, wenn **Stop** (Stoppen) nicht funktioniert
oder wenn der Agent neu starten soll, um neue Tools oder Einstellungen zu
übernehmen. Der Eintrag ist ausgegraut, solange die Konversation keine
Worker-Session hat. Details stehen unter
[Neustarts und Fortsetzen](https://github.com/oar-sh/oar/wiki/Neustarts-und-Fortsetzen-%28DE%29#kill).

---

<sub>Diese Seite ist eine Kopie von <a href="https://oar.sh/de/docs/conversation/menu/">oar.sh/de/docs/conversation/menu/</a>. Änderungen hier werden überschrieben.</sub>
