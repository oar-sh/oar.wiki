<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Telegram-bots) · [Deutsch](https://github.com/oar-sh/oar/wiki/Telegram-Bots-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Bots-de-Telegram-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/Telegram-%E3%83%9C%E3%83%83%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%9C%BA%E5%99%A8%E4%BA%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Telegram-%E6%A9%9F%E5%99%A8%E4%BA%BA-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un bot Telegram à vous relie vos sessions à un chat dans Telegram. Vos
sessions y envoient leurs réponses, leurs cartes de question et leurs erreurs,
et ce que vous écrivez dans ce chat va à une session. Le relais parle lui-même
à Telegram, par long poll ou, selon le bot, par webhook. Les bots se trouvent
dans **⚙️ Settings → Bots** (Réglages → Bots).

Le web push des [notifications push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) reste tel
quel, et un échec de Telegram ne le retient jamais.

<a id="add"></a>

## Ajouter un bot

1. Créez un bot avec @BotFather dans Telegram et copiez son jeton. BotFather
   le donne sous la forme `<digits>:<secret>`.
2. Ouvrez **⚙️ Settings → Bots** et collez le jeton dans **Bot token** (Jeton
   du bot), le seul champ nécessaire. <kbd>Ajouté en 0.9.43</kbd> **Name (optional)** (Nom,
   facultatif), en dessous, fixe un nom à vous ; laissé vide, le bot prend le
   nom qu’il a dans Telegram, celui fixé dans BotFather, sinon son nom
   d’utilisateur. Avant 0.9.43, le formulaire demandait d’abord un nom.
3. Appuyez sur **Add bot** (Ajouter le bot). Le champ est vidé aussitôt. Le
   relais vérifie le jeton auprès de Telegram et le garde dans son fichier de
   secrets, `relay-secrets.json`, sous le bot. Il n’est plus jamais affiché.

<a id="link"></a>

## Lier votre chat

**Make a start code** (Créer un code de démarrage) donne un code valable une
fois, pendant 10 minutes, avec son lien `t.me`. Ouvrez le lien sur le
téléphone qui a Telegram et appuyez sur « Start », ou envoyez au bot
`/start CODE`. Ce chat est lié, et tout autre chat est ignoré.

Un bot lié a **Unlink chat** (Délier le chat) à la place. Pour lier un autre
chat, déliez d’abord.

<a id="polling"></a>

## L’interrogation et son état

Chaque bot montre s’il interroge Telegram, par exemple "Running: listening to
Telegram." juste après **Add bot**, **Restart polling** (Relancer
l’interrogation) ou **Replace token** (Remplacer le jeton). Si un premier tour
échoue, il passe à sa ligne d’arrêt ou de nouvel essai.

Une interrogation arrêtée dit pourquoi et depuis quand : un autre client
interroge le bot ou un webhook l’utilise, ou Telegram refuse son jeton.
**Restart polling** la relance.

<a id="notices"></a>

## Ce que le bot envoie

- **Une session liée au bot** envoie dans le chat du bot sa réponse finale de
  chaque tour, ses cartes de question et ses erreurs. Une liaison réglée sur
  **Agent decides** (L’agent décide) <kbd>Ajouté en 0.9.47</kbd> envoie moins ; voir
  [Le mode de liaison](#link-mode).
- **Les autres sessions** envoient selon les interrupteurs du bot sous **Send
  to Telegram** (Envoyer à Telegram) :

| Interrupteur | Par défaut | Ce qu’il envoie |
|---|---|---|
| **Forward urgent cards** (Transférer les cartes urgentes) | Activé | Les questions qu’un agent a marquées urgentes. |
| **Forward all ask cards** (Transférer toutes les cartes de question) | Désactivé | Chaque question qu’un agent vous pose. |
| **Forward errors** (Transférer les erreurs) | Désactivé | Les tours échoués et les workers arrêtés. |
| **Skip while the app is open** (Ignorer tant que l’app est ouverte) | Désactivé | Rien n’est envoyé tant qu’OAR est ouvert dans un navigateur. |

À quoi ressemble une carte dans Telegram :

- **La carte de question `relay_tool` d’un agent** arrive avec son texte et un
  bouton par option.
- **La propre question d’un agent** arrive avec son texte et une note
  invitant à y répondre dans OAR.
- **Les approbations, les contrôles de sécurité, les permissions d’outils et
  toute autre carte** arrivent sans boutons et sans leur texte, avec seulement
  une note invitant à ouvrir OAR pour y répondre.

Les messages sont coupés aux 4096 caractères de Telegram. <kbd>Ajouté en 0.9.47</kbd> Les
réponses finales, les erreurs et les textes de `notify` gardent leur Markdown
sous forme de mise en forme Telegram : gras, italique, barré, code, blocs de
code, liens et citations. Un titre devient une ligne en gras, un tableau une
ligne de texte brut par rangée. Un morceau que Telegram refuse est renvoyé en
texte brut, avec un lien sous la forme *libellé (url)*. Les textes et les
boutons des cartes restent tels quels.

<kbd>Ajouté en 0.9.47</kbd> **Une carte fermée dans OAR** met à jour son message Telegram
une fois : quand vous y répondez ou l’écartez dans OAR, ou que son agent la
retire, la ligne *Answered in OAR: …*, *Dismissed in OAR* ou *Withdrawn by the
agent* est ajoutée et les boutons disparaissent. Seuls les messages du chat
lié au bot sont modifiés.

<a id="link-mode"></a>

### Le mode de liaison <kbd>Ajouté en 0.9.47</kbd>

Chaque liaison d’une session à un bot a un mode. **Every reply** (Chaque
réponse), le mode avec lequel chaque liaison commence, envoie comme ci-dessus.
**Agent decides** (L’agent décide) envoie :

- la réponse finale et l’erreur d’un tour que vous avez lancé depuis Telegram,
  ou dans lequel un message Telegram a été injecté pour l’orienter ;
- les cartes urgentes toujours, même avec **Forward urgent cards** désactivé ;
- les autres cartes de question et les erreurs selon les interrupteurs
  **Send to Telegram** du bot ;
- ce que l’agent envoie lui-même avec [`notify`](#notify).

Changez-le sous **Linked sessions** (Sessions liées) sur la carte du bot dans
Settings → **Bots**, ou dans le menu de la ligne de la session : **Let the
agent decide for bot** (Laisser l’agent décider pour le bot) et **Send every
reply to bot** (Envoyer chaque réponse au bot). Vous seul pouvez le changer ;
un agent ne le peut pas.

<a id="notify"></a>

### Les agents qui écrivent dans Telegram <kbd>Ajouté en 0.9.47</kbd>

Sur un relais avec un bot lié à un chat, les agents ont `relay_tool` `notify`,
dans l’un ou l’autre mode de liaison :

- `{text}` envoie un message par les bots liés à la propre session de
  l’agent, précédé du titre de la session, avec *Urgent ·* devant pour
  `urgency: "now"`. Une réponse à ce message dans Telegram revient à cette
  session comme prompt.
- `{forward_reply: true}` envoie la réponse finale du tour en cours quand le
  tour se termine, une fois.

Au plus 10 textes par session et par heure ; un envoi qui a échoué ne compte
pas. Refus : `NO_BOT_LINKED`, `SESSION_ARCHIVED`, `NO_RUNNING_TURN`,
`NOTIFY_RATE_LIMITED`, `BOT_SEND_FAILED`. Sans bot lié à un chat, `notify`
n’est pas montré aux agents. Une session dont le worker a démarré avant qu’un
bot soit lié le voit à son prochain démarrage. Quand l’utiliser, c’est à vous
de le dire à vos agents, par exemple dans vos propres instructions.

<a id="sessions"></a>

## Sessions et bots

Le [menu de la ligne](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#menu) d’une session
(clic droit, ou appui long sur un téléphone) a **Link to bot** (Lier au bot),
puis **Make default for bot** (Définir par défaut pour le bot) et **Unlink
from bot** (Délier du bot), et indique quelle session est celle par défaut du
bot. Avec plusieurs bots, il a une seule entrée, **Telegram bots…** (Bots
Telegram…), qui liste chaque bot avec ce qu’il est pour la session. Le
[menu **︙**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu) de l’en-tête a aussi **Telegram
bots…**, pour la session ouverte, tant que le relais a un bot.

- **La session par défaut.** La première session d’un bot est sa session par
  défaut. Quand celle-ci est déliée, la plus ancienne session restante prend
  le relais, une session active avant une session archivée.
- **Une session compactée** <kbd>Ajouté en 0.9.43</kbd> garde ses bots : ses liaisons, et sa
  place de session par défaut d’un bot, passent à la nouvelle session. Avant
  0.9.43, l’ancienne session, archivée, les gardait, et le bot se taisait.
- **Une session archivée** n’est proposée ni pour une liaison ni comme
  session par défaut, et garde les liens qu’elle a. Tant qu’elle est archivée,
  les bots auxquels elle est liée la sautent : pas d’avis, et un message qui
  lui est adressé reçoit une courte réponse disant qu’elle est archivée, et
  rien n’est mis en file. Le menu indique *skipped while archived*. Une fois
  désarchivée, elle fonctionne de nouveau. Un lien qu’elle a peut être défait.
  Les autres bots gardent leurs avis habituels.

<a id="chat"></a>

## Ce que vous écrivez dans le chat

- **Un message** dans le chat lié est un prompt pour la session par défaut du
  bot.
- **Une réponse à l’un des messages du bot** est un prompt pour la session de
  ce message ; sur le message d’une carte de question, c’est une réponse
  saisie à la carte.
- Un prompt entre comme un envoi d’agent et oriente un tour en cours. Un échec
  est signalé dans le chat.
- <kbd>Ajouté en 0.9.47</kbd> Quand un message simple est allé à la session par défaut
  alors qu’une autre session liée a écrit en dernier, le bot répond par une
  ligne qui nomme la session par défaut et dit comment joindre l’autre
  session : répondre à son message, ou `/use`.
- **Un appui sur un bouton** répond à une carte de question `relay_tool` tant
  qu’elle est ouverte. Toute autre carte reste ouverte, et l’appui indique d’y
  répondre dans OAR.
- Seuls les messages texte sont pris.

| Commande | Ce qu’elle fait |
|---|---|
| `/sessions` | Liste les sessions liées. |
| `/use` | Avec un numéro ou un nom, choisit la session par défaut. |
| `/status` | Dit ce que fait la session par défaut. |
| `/help` | Liste les commandes. |

Une session archivée reçoit une courte réponse « archivée » et rien n’est mis
en file : un simple message à une session par défaut archivée, une réponse à
son message, ou `/use` sur elle par numéro ou par un nom qui ne correspond
qu’à elle. Une session active à laquelle le nom correspond l’emporte.
`/sessions` et `/status` la signalent.

<a id="webhook"></a>

## Mode webhook

**Switch to webhook** (Passer au webhook) fait envoyer par Telegram les mises
à jour du bot à l’adresse https publique du relais au lieu d’être interrogé.
**Switch to polling** (Passer à l’interrogation) supprime le webhook chez
Telegram et interroge de nouveau. Un bot n’interroge jamais et ne reçoit
jamais de webhooks en même temps.

- **Il faut l’adresse https publique du relais** : celle réglée dans
  **Settings → Remote relays** (Réglages → Relais distants), ou OAR ouvert en
  https.
- **La route** `POST /api/telegram/:botId/webhook` est publique. Elle
  n’accepte une mise à jour que pour un bot en mode webhook dont l’en-tête
  secret correspond, vérifié en temps constant contre un hachage ; le secret
  lui-même n’est conservé nulle part. Tout le reste, y compris un bot en mode
  interrogation, reçoit le même 401 vide, donc en mode interrogation la route
  n’accepte rien. Voir [Ce qui demande le token](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29#table).
- **Une mise à jour que Telegram livre deux fois** est traitée une fois.
- **Un nouveau jeton** en mode webhook supprime le webhook et interroge de
  nouveau.

<a id="manage"></a>

## Remplacer le jeton, supprimer le bot

- **Replace token** prend le nouveau jeton du bot après une révocation dans
  BotFather et garde le chat lié. Le jeton d’un autre bot est refusé.
- **Remove bot** (Supprimer le bot) supprime le bot, son jeton et ses liens.

Revenir à 0.9.41 peut faire perdre les jetons des bots ; voir
[Revenir à 0.9.41](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#downgrade-0-9-41).

<a id="routes"></a>

## Routes

| Route | Ce qu’elle fait |
|---|---|
| `GET /api/bots` | Liste les bots, chacun avec ses sessions et si chacune est archivée. |
| `PATCH /api/bots/:id` | Modifie les réglages d’un bot. |
| `POST /api/bots/:id/token` | Remplace le jeton d’un bot. |
| `POST /api/bots/:id/mode` | Fait passer un bot de l’interrogation au webhook ou l’inverse. |
| `POST` et `DELETE /api/bots/:id/sessions/:conversationId` | Lie une session à un bot, ou la délie. |
| `POST /api/bots/:id/sessions/:conversationId/default` | Fait d’une session la session par défaut du bot. |
| `POST /api/bots/:id/sessions/:conversationId/mode` | <kbd>Ajouté en 0.9.47</kbd> Définit le mode d’une liaison, `all` ou `agent`. |
| `POST /api/telegram/:botId/webhook` | Les mises à jour de Telegram en mode webhook. La seule qui n’a pas besoin de token. |

Toutes sauf la dernière sont des routes du propriétaire.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/devices/telegram-bots/">oar.sh/fr/docs/devices/telegram-bots/</a>. Les modifications faites ici sont écrasées.</sub>
