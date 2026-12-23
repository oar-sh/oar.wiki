<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agent-sessions) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Sessions-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Sesiones-de-agente-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%BC%9A%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-session-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Quand les sessions d’agent sont activées, un agent peut confier des parties de sa
tâche à d’autres sessions sur le même relais. Il les démarre, donne un prompt à
chacune, les attend et lit leurs réponses. Chaque session qu’il démarre est une
conversation ordinaire dans votre liste : vous pouvez l’ouvrir, la suivre, répondre
à ses questions et l’arrêter.

Usages typiques :

- **Découper un travail.** « Démarre une session par paquet qui met à jour ses
  dépendances et lance les tests, puis dis-moi lesquels ont échoué. »
- **Avoir un second avis.** « Fais relire ce plan par une session avec un autre
  modèle avant de commencer. »
- **Utiliser un autre fournisseur.** « Laisse une session Cursor écrire la
  migration, et vérifie toi-même son résultat. »
- **Travailler dans un autre dossier.** « Démarre une session dans le dépôt de la
  documentation et fais-lui mettre à jour la page d’installation en conséquence. »

Aucun second relais n’est nécessaire pour cela. Pour des sessions sur un *autre*
relais, les relais doivent être [associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#pairing) ; voir
[Nommer un relais](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#relay).

<a id="setup"></a>

## L’activer

C’est désactivé par défaut.

1. Ouvrez [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays) (Réglages → Relais).
2. Sous **Agent sessions** (Sessions d’agents), activez **Agents may start and use sessions on
   this relay** (Les agents peuvent démarrer et utiliser des sessions sur ce relais).

Le relais a besoin pour cela d’au moins un fournisseur activé. Dès lors, les agents
de ce relais peuvent lister et lire toutes les sessions qui s’y trouvent, envoyer un
prompt à l’une d’elles, en démarrer une, l’attendre, répondre à sa question, arrêter
son turn et l’archiver. Désactiver l’interrupteur leur ferme de nouveau le relais.

> [!NOTE]
> **Une conversation déjà ouverte**
>
> <kbd>Ajouté en 0.9.44</kbd> `relay_tool` est présent dans chaque session, chez chaque
> fournisseur sauf Claude Cloud (son sandbox n’en a pas, comme avant), et le relais juge chaque appel quand il arrive. Une conversation qui
> tournait déjà avant que vous activiez l’interrupteur peut démarrer des sessions
> sans redémarrage. Avant 0.9.44, une session apprenait si elle disposait de l’outil
> au démarrage de son processus d’agent, et une telle conversation avait besoin que
> son agent redémarre :
> [**Kill session**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#kill) (Tuer la session) dans le menu `︙` de la
> conversation s’en chargeait, tout comme un redémarrage du relais. Une session
> dont l’agent avait démarré pendant que le relais redémarrait ou était occupé
> pouvait aussi rester sans l’outil jusqu’au redémarrage de son agent.

<a id="approval"></a>

## La carte d’approbation

La première fois qu’un agent d’une conversation veut démarrer une session, il doit
vous le demander. Une [carte d’approbation](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals) apparaît dans cette conversation et indique le
fournisseur, le dossier ou le dépôt, et le prompt :

```text
This agent wants to start sessions on this relay (claude, the default folder).
Sessions it starts use this relay's accounts.
```

| Votre choix | Ce qui se passe |
|---|---|
| **Allow** (Autoriser) | La session démarre. L’agent de cette conversation peut démarrer d’autres sessions sans redemander, y compris après un redémarrage du relais. |
| **Deny** (Refuser) | Cet appel précis est refusé. |

<kbd>Ajouté en 0.9.16</kbd> Quand l’agent indique un [groupe de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#agents) pour la nouvelle session, la
ligne de détails de la carte dit où elle va, par exemple `Group: Release 2.4 (grp_…)`.
Le groupe est recherché avant que la carte apparaisse ; un groupe qui n’existe pas
est refusé sans carte. <kbd>Ajouté en 0.9.34</kbd> Un nom qui n’est pas encore un groupe
n’en crée un qu’avec votre accord ; voir
[Groupes de sessions pour les agents](#groups).

L’approbation appartient à la conversation, pas au relais : un agent d’une autre
conversation demande la sienne.

Dans les [modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools) *ask* et *plan*, on vous demande plus souvent. Là, chaque
action qui modifie quelque chose demande d’abord : démarrer une session, lui envoyer
un prompt, répondre à sa question, <kbd>Ajouté en 0.9.16</kbd> modifier ses réglages, l’arrêter
et l’archiver.

<a id="rules"></a>

## Les règles

| Règle | |
|---|---|
| Au plus 4 au travail | Parmi les sessions démarrées par l’agent d’une conversation, 4 peuvent avoir un turn en file ou en cours en même temps. Une cinquième est refusée jusqu’à ce que l’une d’elles ait terminé. |
| Un seul niveau | Une session démarrée par un agent ne peut pas elle-même démarrer de sessions, <kbd>Ajouté en 0.9.16</kbd> sauf si vous l’autorisez pour cette session ([ci-dessous](#may-create)). |
| Pas sur elle-même | Un agent ne peut pas envoyer de prompt à la conversation dans laquelle il tourne, ni l’arrêter, l’archiver, l’attendre ou répondre à ses questions, <kbd>Ajouté en 0.9.16</kbd> ni modifier ses réglages. |
| <kbd>Ajouté en 0.9.16</kbd> Modifier les réglages | Un agent modifie librement les réglages des sessions que sa propre conversation a démarrées. Toute autre session, la vôtre ou celle d’un autre agent, demande votre **Allow** une fois par conversation. Voir [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#update-session). |
| Le garde-fou anti-boucle | Quand un agent a envoyé 30 prompts à d’autres agents sans message de votre part entre-temps, le suivant vous est demandé sur une carte. <kbd>Ajouté en 0.9.28</kbd> Ce nombre est un réglage. Voir [Le garde-fou anti-boucle](#loop-guard). |
| Vos comptes | Les sessions qu’un agent démarre tournent sur les comptes fournisseur de ce relais et entrent dans leur [consommation](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29). |
| Rien n’est nettoyé à votre place | Le relais n’archive jamais ces sessions de lui-même. Elles restent dans votre liste jusqu’à ce que vous les archiviez ou les supprimiez, ou que l’agent en archive une. |

<a id="may-create"></a>

## Permettre à une session démarrée de démarrer des sessions <kbd>Ajouté en 0.9.16</kbd>

Une session démarrée par un agent ne peut pas démarrer ses propres sessions. Pour
lever cette restriction pour une telle session, ouvrez sa [boîte de dialogue **🧠**](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) et activez **Agents in this
conversation may start sessions (even though an agent started it)** (Les agents de cette conversation peuvent démarrer des sessions, même si un agent l’a démarrée).
L’interrupteur n’apparaît que pour les sessions qu’un agent a démarrées.

Les autres règles s’y appliquent toujours : au plus 4 au travail, votre **Allow**
pour la première session, et **Agents may start and use sessions on this relay**.
Vous seul pouvez régler l’interrupteur : un agent, de ce relais ou d’un relais
associé, est refusé. Les agents le voient sous la forme `"mayCreateSessions": true`
dans `list_sessions` et `read_session`.

<a id="what"></a>

## Ce qu’un agent peut démarrer

Une session avec n’importe quel [fournisseur](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29) activé sur le relais : GitHub Copilot,
OpenAI, Claude, Claude API, Cursor, Grok, DeepSeek ou Claude Cloud. <kbd>Ajouté en 0.9.25</kbd> Un chat OpenAI
Image aussi : voir [Images](#images). Avant 0.9.25, un agent ne pouvait pas en démarrer.

- **Dans un dossier.** L’agent peut indiquer le dossier de travail. S’il n’en
  indique aucun, la session reçoit le dossier par défaut du relais.
- **Dans un dépôt, pour Claude Cloud.** Une session cloud prend un dépôt GitHub
  et éventuellement une branche au lieu d’un dossier. Elle travaille sur un clone
  neuf dans un bac à sable chez Anthropic : l’agent doit donc lui dire sur quelle
  branche travailler et lui demander de pousser.

L’agent peut aussi choisir le modèle, le mode du relais et l’effort de
raisonnement. Ce qu’il ne précise pas suit la session dans laquelle il travaille.

<kbd>Ajouté en 0.9.20</kbd> Quand vous le lui demandez, l’agent peut démarrer une session
[en plan uniquement](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#plan-only), ou verrouiller une
session existante : les agents ne peuvent alors plus la faire sortir de *plan*,
et un agent qui lui donne un autre mode est refusé avec `plan_only`. L’agent
d’une conversation en plan uniquement compte lui-même comme étant en *plan* :
ses actions d’écriture vous consultent donc d’abord, et une session qu’il
démarre sans nommer de mode commence en *plan*. Les détails sont dans
[la référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#plan-only).

<kbd>Ajouté en 0.9.20</kbd> Un prompt envoyé à une session existante conserve le mode du
relais de cette session, sauf si l’agent en nomme un. Avant 0.9.20, il tournait
dans le mode propre de l’agent : un agent en *plan* mettait donc en *plan* les
sessions auxquelles il envoyait un prompt.

Une nouvelle session ne sait rien de la conversation depuis laquelle elle a été
démarrée. Elle ne reçoit que le prompt que l’agent écrit pour elle. Si une session
démarrée semble manquer de contexte, c’est là qu’il faut regarder : ouvrez-la et
lisez le premier message.

<a id="images"></a>

## Images <kbd>Ajouté en 0.9.25</kbd>

Un agent peut démarrer un [chat OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image),
sur ce relais ou sur un relais appairé, et lui envoyer des prompts : « Fais
dessiner par une session d’image deux visuels d’en-tête pour le site de
documentation au format paysage, puis mets le meilleur dans `docs/assets/`. »
C’est le même chat que celui que vous démarreriez vous-même : vous pouvez
l’ouvrir et voir les images arriver, avec leurs aperçus et la ligne de coût.

- **Le chat.** L’agent demande le fournisseur `openai` et passe `images` ou
  `image` : un `image` avec seulement un préréglage, voire `{}`, suffit. Sans
  modèle, le chat tourne alors sur le modèle d’image par défaut du relais (voir
  [En démarrer un](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-start)). Le fournisseur
  `openai` seul démarre à la place un chat de texte avec l’agent OpenAI.
- **Les options.** Pour chaque prompt, il peut régler la taille, la qualité, le
  nombre (1 à 4), le format et l’arrière-plan, ou nommer un
  [préréglage](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-presets), y compris les vôtres. Il
  peut aussi régler les valeurs par défaut propres d’un chat, dont part chaque
  prompt suivant.
- **Des images dont partir.** Il peut joindre jusqu’à 4 fichiers PNG, JPEG ou
  WebP de 20 Mo chacun au plus, sous forme de chemins sur le relais où tourne le
  chat d’image. Un fichier refusé n’envoie rien ; si l’agent démarrait un nouveau
  chat d’image, le chat existe sans son premier prompt, et l’agent peut lui
  envoyer de nouveau. Seuls deux types de fichiers sont acceptés : les fichiers
  du dossier de travail du chat d’image, et les images qu’une session de ce
  relais a générées. Le relais suit les liens jusqu’au vrai fichier et refuse un
  lien qui mène ailleurs. Il ne lit jamais son propre dossier de données, les
  envois, sa base de données ou son fichier de configuration, les chemins
  réseau, ni un fichier dont les premiers octets ne sont pas du PNG, du JPEG ou
  du WebP, quoi que dise son nom.
- **Ce qui revient.** La réponse liste les images avec leurs chemins sur ce
  relais : l’agent peut en joindre une à son prompt suivant ou la copier dans le
  projet. Quand le modèle n’a écrit aucun texte, la réponse se lit comme `1 image
  · 1536x1024 · gpt-image-2`. Les aperçus n’atteignent jamais l’agent.
- **Le coût.** Les turns d’image de l’agent comptent dans le [plafond
  journalier](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap) du relais. Une fois atteint, le
  prompt de l’agent est refusé et rien n’est envoyé ; l’agent est invité à vous
  demander, et vous seul pouvez autoriser davantage pour la journée. Il peut lire
  la dépense d’images du jour avec l’action `usage`.

Pour cela, un relais appairé doit tourner en 0.9.25 ou plus récent ; un plus
ancien est refusé avant toute création ou tout envoi. Les paramètres sont dans
[la référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#images).

<a id="what-you-see"></a>

## Ce que vous voyez

- **Dans l’en-tête**, une session démarrée par un agent porte sous son titre
  **via agent · "title"** (via un agent · « titre »), avec le titre de la
  conversation dans laquelle tourne l’agent ; un clic dessus ouvre cette
  conversation. <kbd>Ajouté en 0.9.21</kbd> **Dans la
  [liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#info)**, sa ligne a
  un **ⓘ** dont le menu indique *Started by an agent in “title”* (démarrée par
  un agent dans « titre ») et ouvre aussi cette conversation. Avant 0.9.21,
  la ligne portait la mention **via agent**.
- <kbd>Ajouté en 0.9.11</kbd> **Dans un groupe.** La session apparaît en retrait sous la
  conversation qui l’a démarrée, dans un [groupe de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) dont la ligne d’en-tête résume
  ce qui tourne et ce qui vous attend. <kbd>Ajouté en 0.9.16</kbd> Quand l’agent a indiqué un
  groupe existant, la session se place plutôt dans ce groupe. <kbd>Ajouté en 0.9.34</kbd>
  Avec votre accord, un agent peut aussi [créer un nouveau groupe](#groups)
  pour elle.
- **Sur les messages**, un prompt envoyé par l’agent porte un badge avec le même
  marqueur et le modèle de l’agent, pour que vous puissiez le distinguer d’un
  message à vous.
- **Dans la réponse de l’agent**, chaque appel apparaît comme une ligne d’activité
  avec un 🛰️ : l’action et la session visée.
- **Questions.** Si une session démarrée pose une question, sa carte attend dans
  cette session comme d’habitude. L’agent qui l’a démarrée est informé de la
  question ; il a pour consigne de vous la soumettre plutôt que d’y répondre, sauf
  si vous lui avez dit de décider lui-même.

<a id="waiting"></a>

## Combien de temps un agent attend

Quand un agent envoie un prompt à une session, il attend la réponse un certain
temps et reçoit ce qui est là quand le temps est écoulé ; il peut ensuite attendre
de nouveau. Le curseur **Longest wait per tool call** (Attente maximale par appel d’outil), sous l’interrupteur, fixe
l’attente unique la plus longue : 10 minutes par défaut, de 2 à 60 minutes.

La limite s’applique aussi quand les agents de ce relais attendent une session sur
un relais associé ; c’est pourquoi le curseur peut être déplacé que l’interrupteur
soit activé ou non.

Un turn qui attend compte toujours dans **Max turn duration** (Durée maximale d’un turn) sous [**Settings →
General**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général). Pour un travail qui prend plus de temps qu’un turn ne devrait, un agent peut
plutôt [surveiller les sessions](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#watching)
et être réveillé quand elles ont terminé.

<kbd>Ajouté en 0.9.28</kbd> Une réponse que l’agent n’a pas attendue n’est pas perdue. Quand
il a envoyé le prompt sans attendre, ou que son attente a expiré, la réponse
arrive plus tard d’elle-même dans sa conversation, sous forme de
[réponse tardive](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#late-replies).

<a id="loop-guard"></a>

## Le garde-fou anti-boucle

Des agents qui s’envoient des prompts pourraient continuer sans fin. Le
garde-fou anti-boucle l’empêche : dès que l’agent d’une conversation a envoyé
un certain nombre de prompts à d’autres agents sans message de votre part
entre-temps, le suivant attend votre feu vert. Il compte les prompts vers les
sessions de ce relais et des relais associés, que le réglage **Agents may
start and use sessions on this relay** soit activé ou non. Chaque envoi de
prompt, chaque démarrage de session et chaque [prompt
planifié](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29#target) vers une autre
session compte. <kbd>Ajouté en 0.9.16</kbd> Seul un message que vous
avez écrit compte comme le vôtre : les événements du relais, la relance après
une limite d’utilisation et la note après un redémarrage ne remettent pas le
compte à zéro.

<a id="loop-guard-setting"></a>

### Le réglage <kbd>Ajouté en 0.9.28</kbd>

<a href="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-loop-guard.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-loop-guard.light.png?v=0.9.46" alt="Réglages d’OAR sur l’onglet Relays, Agent sessions : l’interrupteur des sessions d’agent, Longest wait per tool call, le champ Loop guard réglé pour demander après 30 prompts, et une ligne Loop guard off for avec un bouton Revoke"></picture></a>

**Loop guard** (Garde-fou anti-boucle), sous **Agent sessions** dans
[**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays), fixe après combien
de prompts le suivant vous est soumis : 30 par défaut, de 10 à 500 par pas
de 10, ou 0 pour ne jamais demander. Le libellé à côté indique *Ask after 30
prompts* (Demander après 30 prompts), ou *Never ask* (Ne jamais demander) à 0.
Une modification s’applique tout de suite, y compris à un compte déjà en
cours. Le compte lui-même est gardé en mémoire : un redémarrage du relais le
remet à 0 pour chaque conversation. Avant 0.9.28, la limite était de 30 et ne
pouvait pas être changée.

<a id="loop-guard-card"></a>

### La carte

La carte apparaît dans la conversation de l’agent qui veut continuer, dans
n’importe quel [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools) :

```text
The agent has sent 30 prompts to other agents since your last message. Let it go on?
```

| Votre choix | Ce qui se passe |
|---|---|
| **Allow** | Ce prompt passe, et le compte repart de zéro. |
| **Allow for this session** (Autoriser pour cette session) <kbd>Ajouté en 0.9.28</kbd> | Idem, et le garde-fou anti-boucle ne demande plus rien dans cette conversation jusqu’à ce que vous révoquiez ce choix. Cela tient à travers les redémarrages du relais, suit la conversation quand elle est [compactée](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29) et prend fin quand la conversation est archivée ou supprimée. |
| **Deny** | Ce prompt est refusé. |

<kbd>Ajouté en 0.9.28</kbd> Sous le réglage **Loop guard**, **Loop guard off for:**
(Garde-fou anti-boucle désactivé pour) liste chaque conversation pour laquelle
vous avez répondu **Allow for this session**, chacune avec **Revoke**
(Révoquer). Avec **Revoke**, le garde-fou anti-boucle recommence à compter et
à demander dans cette conversation.

<kbd>Ajouté en 0.9.28</kbd> Une carte du garde-fou anti-boucle envoie toujours une
[notification push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) depuis le relais où elle se
trouve, même quand un onglet OAR est ouvert. Avant 0.9.28, un onglet ouvert
sur n’importe quelle session comptait comme si la carte avait été vue : ni ce
relais ni un relais associé ne l’envoyaient en notification push, et l’agent pouvait attendre sur la carte sans
que personne le remarque.

<a id="loop-guard-reports"></a>

### Les comptes rendus à la session qui l’a démarrée <kbd>Ajouté en 0.9.28</kbd>

Une session démarrée par un agent peut rendre compte sans être comptée. Son
`send` vers la session dont l’agent l’a démarrée n’est pas compté tant que son
turn contient au moins un prompt de cette session, et rien d’autre que ces
prompts et vos propres messages. Un turn qui contient un événement du relais,
un prompt planifié ou une suite compte toujours, tout comme les propres
prompts que la session de départ lui envoie.

<a id="loop-guard-schedule"></a>

### Une planification retenue <kbd>Ajouté en 0.9.28</kbd>

Une [planification](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29) qui se déclenche
vers une autre session compte comme un prompt. Quand le garde-fou anti-boucle
la retient, une carte apparaît dans la conversation qui a créé la
planification. C’est une [question](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) urgente :
elle figure donc aussi dans l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox)
et envoie une notification push :

```text
Schedule '<schedule>' into '<session>' is held by the loop guard (30 prompts since your last message).
```

| Votre choix | Ce qui se passe |
|---|---|
| **Allow once** (Autoriser une fois) | Le compte repart de zéro, et le déclenchement retenu peut partir. |
| **Allow for this session** | Le garde-fou anti-boucle ne demande plus rien dans cette conversation, comme ci-dessus. |
| **Leave held** (Laisser retenu) | Le déclenchement reste retenu jusqu’à ce que vous écriviez dans la conversation qui l’a créé. |

La carte ne bloque pas l’agent de cette conversation. Elle est retirée quand un
déclenchement de cette conversation repart ; après un `unschedule`, elle reste
jusqu’à ce que vous y répondiez ou l’ignoriez.

<a id="groups"></a>

## Groupes de sessions pour les agents <kbd>Ajouté en 0.9.34</kbd>

Un agent qui démarre ou déplace une session avec `relay_tool` peut nommer un
[groupe de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#agents) qui n’existe pas
encore. Rejoindre un groupe qui existe déjà ne demande rien de plus. Un nouveau
groupe n’est créé qu’avec votre accord, donné de l’une de ces trois façons :

- **Create session groups** (Créer des groupes de sessions) sur **Always
  allow** (Toujours autoriser) dans
  [**Settings → Relays → Agent sessions**](#groups-setting) ;
- un **Allow for this session** donné plus tôt dans cette conversation ;
- une carte sur le turn en cours de l’agent.

Sans votre accord, rien n’est créé, démarré ni modifié, et l’agent apprend
pourquoi. Vous répondez sur le relais où tourne l’agent, aussi pour un groupe
sur un relais associé.

<a id="groups-card"></a>

### La carte

Tant que **Create session groups** est sur **Ask** (Demander), la carte
apparaît dans la conversation de l’agent qui veut créer le groupe :

| Vous choisissez | Ce qui se passe |
|---|---|
| **Allow once** | Ce seul groupe est créé. |
| **Allow for this session** | Ce groupe est créé, et les agents de cette conversation peuvent désormais créer des groupes sans demander. |
| **Always allow** | Ce groupe est créé, et tout agent de ce relais peut créer des groupes sans demander : **Create session groups** passe sur **Always allow**. |
| **No** (Non) | Rien n’est créé, démarré ni modifié. |

**Allow for this session** prend fin avec sa conversation, quand vous
l’archivez ou la supprimez.

<a id="groups-setting"></a>

### Le réglage

Sous **Agent sessions** dans [**Settings →
Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays), **Agent rights** (Droits des
agents) contient ce droit :

- **Create session groups** : **Ask** (par défaut) affiche la carte
  ci-dessus ; **Always allow** laisse tout agent de ce relais créer des groupes
  sans demander.
- En dessous, les sessions pour lesquelles vous avez répondu **Allow for this
  session**, la plus récente en premier, chacune avec **Revoke**. **Revoke**
  fait de nouveau demander la carte dans cette session.

<a id="groups-rules"></a>

### Ce qui ne change pas

- Un id qui n’existe pas, ou un nom que partagent plusieurs groupes, est
  refusé, et rien n’est créé.
- Un relais associé qui fait tourner un OAR plus ancien ne crée pas de groupes
  pour les agents : une session démarrée là-bas n’est dans aucun groupe, et
  l’agent en est informé ; déplacer une session de ce relais dans un groupe
  qu’il n’a pas est refusé, et rien ne change.
- Un groupe créé par un agent disparaît dès que sa dernière session le quitte.
- Renommer, dissoudre et réorganiser les groupes reste votre affaire.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | Peut démarrer et utiliser d’autres sessions | Peut être démarré par un agent |
|---|---|---|
| Claude | oui | oui |
| GitHub Copilot et OpenAI | oui | oui |
| Cursor | oui | oui |
| Grok | oui | oui |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | oui | oui |
| Claude Cloud | non : les outils du relais n’atteignent pas le bac à sable cloud | oui, avec un dépôt au lieu d’un dossier |
| OpenAI Image | non | <kbd>Ajouté en 0.9.25</kbd> oui, voir [Images](#images) |

En dehors de cela, les sessions d’agent fonctionnent de la même façon pour tous les
fournisseurs.

<a id="troubleshooting"></a>

## Si ça ne marche pas

| Ce qui se passe | Pourquoi, et que faire |
|---|---|
| L’agent dit qu’il n’a pas d’outil pour cela | L’interrupteur est désactivé, ou l’agent de la conversation a démarré avant que vous l’activiez. Voir [L’activer](#setup). |
| L’agent signale `REMOTE_RELAY_SESSION_LIMIT` | Quatre de ses sessions sont encore au travail. Il doit attendre que l’une d’elles termine. |
| L’agent signale `REMOTE_RELAY_NESTED_SESSION` | L’agent tourne lui-même dans une session qu’un agent a démarrée. Seuls les agents de vos propres conversations peuvent démarrer des sessions. |
| L’agent signale `REMOTE_RELAY_PROVIDER_UNAVAILABLE` | Le fournisseur demandé n’est pas activé sur ce relais. <kbd>Ajouté en 0.9.18</kbd> Lors d’un [changement de facturation](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#send-billing), aussi : Claude API ou Claude n’est pas configuré, ou le [plafond](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap) de ce mois est atteint ; `remoteCode` indique lequel. |
| <kbd>Ajouté en 0.9.34</kbd> L’agent signale `AGENT_RIGHT_REQUIRED` | Il a nommé un groupe de sessions qui n’existe pas, et vous ne lui avez pas permis d’en créer un. Rien n’a été modifié. Voir [Groupes de sessions pour les agents](#groups). |
| Le turn de l’agent se termine pendant qu’il attend | L’attente a atteint **Max turn duration**. Demandez-lui d’attendre moins longtemps à chaque fois, ou de surveiller plutôt les sessions. |

Tous les codes sont listés sous
[Erreurs](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#errors).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/agent-sessions/">oar.sh/fr/docs/agents-together/agent-sessions/</a>. Les modifications faites ici sont écrasées.</sub>
