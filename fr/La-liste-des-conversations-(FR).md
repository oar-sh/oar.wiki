<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-conversation-list) · [Deutsch](https://github.com/oar-sh/oar/wiki/Die-Konversationsliste-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/La-lista-de-conversaciones-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%83%AA%E3%82%B9%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%AF%B9%E8%AF%9D%E5%88%97%E8%A1%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%8D%E8%A9%B1%E6%B8%85%E5%96%AE-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La barre latérale liste toutes les conversations du relais, l’activité la plus
récente en premier. Une ligne vous dit comment s’appelle la conversation, quel
fournisseur la fait tourner et si elle a besoin de vous. Depuis la ligne, vous
ouvrez une conversation, l’arrêtez, la rangez avec **Archive** (Archiver) ou la
supprimez avec **Delete** (Supprimer).

<a id="row"></a>

## Ce qu’affiche une ligne

| Élément | Ce qu’il vous dit |
|---|---|
| Titre | Le titre de la conversation. Sa couleur indique l’état de sa session : voir [Couleurs du titre](#colours). |
| Date et nombre | Quand la conversation a changé pour la dernière fois (l’heure pour aujourd’hui, la date et l’heure pour un jour antérieur), et combien de messages elle contient (`1 msg`, `12 msgs`). |
| Fournisseur | [Copilot, OpenAI, Claude, Cursor, Grok ou DeepSeek](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29). Une conversation Claude Cloud affiche **☁ Claude Cloud**. Une conversation OpenAI Image affiche OpenAI. Une conversation dont le fournisseur n’est pas encore connu ne porte aucune étiquette. |
| **N open** (N ouvertes) | La conversation a N [cartes de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) qui attendent une réponse. |
| **ⓘ** | <kbd>Ajouté en 0.9.21</kbd> Un agent a démarré cette conversation, une autre conversation la surveille, ou une planification s’y déclenche. Voir [Le bouton ⓘ](#info). |
| **›** et une pastille comme `3 · 1 running` | <kbd>Ajouté en 0.9.11</kbd> La ligne est en tête d’un groupe de sessions. Voir [Groupes de sessions](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#look). |

La liste est triée par l’heure du dernier changement, le plus récent en
premier. Archiver et désarchiver comptent comme un changement. Les sessions
qu’un agent a démarrées se placent en retrait sous la session qui les a
démarrées, dans un [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) qui se déplace d’un
seul bloc. Le relais envoie la liste par pages de 40 : la page suivante se
charge quand vous faites défiler vers le bas. La conversation que vous avez
ouverte est mise en évidence.

<a id="info"></a>

### Le bouton ⓘ <kbd>Ajouté en 0.9.21</kbd>

Une ligne a un **ⓘ** dans sa deuxième ligne quand un agent a démarré la
conversation, quand une autre conversation la surveille, ou quand une
planification s’y déclenche. Son info-bulle indique lequel, par exemple
*Details: started by an agent, watched* (Détails : démarrée par un agent,
surveillée). Un clic ouvre un menu avec une ligne pour chacun :

| Ligne | Ce qu’elle signifie |
|---|---|
| *Started by an agent in “title”* (démarrée par un agent dans « title ») | Un agent de la conversation `title` sur ce relais a démarré celle-ci. La ligne ouvre cette conversation tant qu’elle est encore dans votre liste. Voir [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#what-you-see). |
| *Started by an agent on relay “name”* (démarrée par un agent sur le relais « name ») | Un agent du relais associé `name` l’a démarrée. La ligne ouvre là-bas la session de l’agent. Voir [Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#what-you-see). |
| *Watched by …* (surveillée par …) | Une autre conversation surveille celle-ci nommément. Voir [Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#badge). |
| *Scheduled · next …* (planifié · prochain …) | Une planification se déclenche dans cette conversation, avec l’heure suivante. Voir [Prompts planifiés](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29#see). |

Un membre d’un [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) placé sous la session
qui l’a démarré omet la première ligne : le groupe le dit déjà. Avant 0.9.21,
la ligne affichait **via agent · "title"** (via un agent · « title »),
**↗ name**, **watched** (surveillé) et **scheduled** (planifié) sous forme
d’étiquettes séparées.

<a id="colours"></a>

### Couleurs du titre

La couleur du titre suit la session de la conversation :

| Couleur | État |
|---|---|
| Texte normal | *Offline* (Hors ligne) : aucun processus de session ne tourne. La conversation est au repos. |
| Vert vif | *Ready* (Prête) et au travail : le processus de session exécute un turn ou du travail de fond. |
| Vert plus sombre | *Ready* et inactive : le processus de session tourne et attend un message. Dans le thème clair, un vert atténué. |
| Rouge | *Question* : la session attend une saisie, comme la réponse à une carte de question. |
| Ambre | *Error* (Erreur) : la session a signalé un problème. |

<kbd>Ajouté en 0.9.12</kbd> Le titre de la conversation ouverte, dans l’en-tête, suit la même règle. Avant 0.9.12, le titre de toute session prête était du même vert, et une session au travail avait des points animés après son titre.

<a id="find"></a>

## Retrouver une conversation

- **Filter conversations…** (Filtrer les conversations…) au-dessus de la liste
  cherche dans les titres sans tenir compte de la casse. Tant qu’un filtre est
  actif, la liste charge aussi les pages plus anciennes ; elle cherche donc
  dans toutes les conversations, pas seulement dans celles déjà chargées.
  **×** ou Escape l’efface.
- <kbd>Ajouté en 0.9.27</kbd> **🔥**, à gauche du filtre, n’affiche que les sessions actives :
  celles qui travaillent (un turn en cours ou en queue, ou du travail en arrière-plan), celles actives
  dans la fenêtre (un turn terminé ou en streaming), et celles où une carte
  vous attend : une question, un Safety check, une carte de plan, une demande d’un relais.
  <kbd>Ajouté en 0.9.32</kbd> Quand 🔥 est activé, un curseur sous le filtre règle la
  fenêtre : 1, 2, 5, 10, 15 ou 30 minutes, ou 1, 2, 4, 8, 12 ou 24 heures.
  Il démarre à 5 minutes, la fenêtre d’avant 0.9.32, et est conservé par
  navigateur. Les sessions qui travaillent ou qui attendent s’affichent quel
  que soit son réglage. Le bouton compte les lignes qu’il affiche, et son
  infobulle indique la fenêtre. Il se combine avec le filtre de titre et garde
  les sessions correspondantes sous l’en-tête de leur groupe, et le fait qu’il
  soit activé ou non est mémorisé par navigateur. La liste suit le
  mouvement : les sessions y entrent quand elles démarrent ou posent une
  question, et en sortent dès que leur dernière activité est plus ancienne que
  la fenêtre. Sans rien d’actif, la liste affiche
  **Nothing active right now** (Rien d’actif pour le moment), avec **Show all sessions** (Afficher toutes les sessions) pour désactiver 🔥.
  Les pages plus anciennes ne se chargent que dans la mesure nécessaire pour trouver toutes les sessions actives ;
  avec une fenêtre large, cela peut faire beaucoup de pages.
  Les sessions archivées n’apparaissent jamais ; dans la vue des archives, 🔥 est désactivé.
- **🔍** dans l’en-tête de la conversation [cherche](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#search) dans le texte des messages,
  <kbd>Ajouté en 0.9.44</kbd> dans la conversation ouverte (**This conversation**, Cette
  conversation) ou dans toutes les conversations, archivées comprises
  (**Whole relay**, Tout le relais). Avant 0.9.44, il cherchait toujours dans
  toutes les conversations. <kbd>Ajouté en 0.9.21</kbd> Quand l’en-tête n’a
  pas de place pour lui, c’est **🔍 Search messages** (Rechercher dans les
  messages) dans le menu **︙**. Il faut au moins 2 caractères.
  <kbd>Ajouté en 0.9.45</kbd> Une recherche qui dure plus de 20 secondes est arrêtée avec
  *Search took longer than 20 s and was stopped. Try more specific words.*
  Les recherches passent une à une, dans l’ordre.
- Le bouton **🗄️** à côté du filtre fait passer la liste aux conversations
  archivées. Une bannière, **Archived conversations** (Conversations
  archivées), l’indique ; **Back to the list** (Retour à la liste) vous ramène.
  Le filtre fonctionne dans les deux vues.
- <kbd>Ajouté en 0.9.21</kbd> Tant que la liste a des [groupes](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29),
  la même rangée a un bouton pour tout replier : **➖** replie tous les
  groupes, **➕** les rouvre tous. Voir
  [Tout replier](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#fold-all).

<a id="menu"></a>

## Le menu de la ligne

Faites un clic droit sur une ligne, ou un appui long sur un téléphone, pour
ouvrir son menu. Vous pouvez utiliser ces entrées sans ouvrir la conversation
au préalable.

<kbd>Ajouté en 0.9.11</kbd> Sur un téléphone, le menu s’ouvre quand votre doigt se lève. Un appui qui
se déplace fait glisser la ligne à la place (voir [Déplacer des lignes](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#moving)). Là où les lignes ne peuvent pas bouger,
dans la vue des archives, tant qu’un filtre est actif et sur la ligne de nom
d’un groupe, le menu s’ouvre pendant que vous maintenez l’appui.

| Entrée | Ce qu’elle fait |
|---|---|
| **Open** (Ouvrir) | Ouvre la conversation. |
| **Edit title** (Modifier le titre) | Ouvre la conversation et met son titre en mode édition. |
| **Stop turn** (Arrêter le turn) | Arrête le turn en cours après une confirmation. Grisé quand aucun turn ne tourne. |
| **Kill session** (Tuer la session) | Arrête le [processus de session](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#kill) de la conversation après une confirmation. Grisé quand elle n’en a pas. |
| **Add to group…** (Ajouter au groupe…), ou **Move to another group…** (Déplacer vers un autre groupe…) et **Remove from group** (Retirer du groupe) | Place la session dans un [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#menu), l’y déplace ou l’en retire. Un membre a aussi **Move up** (Monter) et **Move down** (Descendre), et la ligne d’en-tête d’un groupe a les [entrées propres au groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29#head-menu). |
| **Link to bot** (Lier au bot), **Make default for bot** (Définir par défaut pour le bot), **Unlink from bot** (Délier du bot) | <kbd>Ajouté en 0.9.42</kbd> Lie la session à un [bot Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#sessions), en fait la session par défaut du bot ou la délie ; le menu dit quelle session est celle par défaut d’un bot. Avec plusieurs bots, une seule entrée, **Telegram bots…** (Bots Telegram…), les liste. |
| **Archive** ou **Unarchive** (Désarchiver) | Voir ci-dessous. |
| **Delete** | Voir ci-dessous. Affiché en rouge. |

Les flèches du clavier parcourent le menu ; Escape ou un clic ailleurs le
ferme.

<a id="archive"></a>

## Archiver et désarchiver

L’archivage retire une conversation de la liste sans rien supprimer.
Utilisez-le pour les conversations que vous avez terminées mais que vous
voudrez peut-être relire.

Lancez-le avec le bouton **🗄️** de la ligne (il s’affiche quand le pointeur
survole la ligne), **Archive** dans le menu de la ligne, ou **🗄️ Archive
conversation** (Archiver la conversation) dans le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu) de la conversation. Dans la vue des archives, ces mêmes endroits affichent
**Unarchive**, avec **📂** sur la ligne.

Ce que fait l’archivage :

- La conversation quitte la liste et apparaît sous **🗄️**. Son historique, son
  titre et ses réglages restent.
- Son processus de session est arrêté, et rien ne le redémarre tant qu’elle est
  archivée. Un processus qu’une autre conversation active utilise encore
  reste, de même que le processus Copilot d’une session importée que le relais
  n’a jamais fait tourner.
- La surveillance prend fin : les abonnements de la conversation archivée, et
  ceux qui la surveillent, se terminent. Voir [Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29).
- La session d’une conversation Claude Cloud chez Anthropic est archivée avec
  elle, et restaurée par **Unarchive**.
- <kbd>Ajouté en 0.9.29</kbd> Ses messages en file sont annulés : les prompts planifiés,
  les événements et les relances qui l’attendaient, ainsi qu’une relance
  retenue à la [limite d’utilisation](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29), si
  bien qu’aucun ne redémarre la conversation archivée. Une seule note dans le
  fil de la conversation indique ce qui a été annulé. **Unarchive** ne les
  restaure pas ; renvoyez-les.
- <kbd>Ajouté en 0.9.44</kbd> Ses questions sans réponse sont conservées, sauf si vous les
  retirez quand l’archivage le demande. Elles quittent l’Inbox et son
  compteur, peuvent toujours recevoir une réponse, et reviennent dans l’Inbox
  avec **Unarchive**. Voir [Les cartes des sessions
  archivées](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#archived). Avant 0.9.44,
  l’archivage y mettait fin.

Ce qu’il ne fait pas : il ne supprime ni historique ni fichiers, et
l’enregistrement de session du fournisseur reste.

Une conversation archivée peut être lue, mais sa zone de saisie est
désactivée : *This conversation is archived. Unarchive it to continue.* (Cette
conversation est archivée. Désarchivez-la pour continuer.) Un message qui lui
parvient malgré tout, comme celui d’un agent sur un relais associé, la
désarchive.

<a id="archive-confirm"></a>

### La confirmation

<kbd>Ajouté en 0.9.10</kbd> Archiver une conversation dont le processus de session tourne encore (verte dans la
liste, inactive ou au travail) demande d’abord confirmation, car l’archivage arrête le processus :

```text
Archive this session? Its process is still active.
```

**Archive** poursuit ; **Cancel** (Annuler) ou Escape garde la conversation.
Une conversation sans processus en cours est archivée aussitôt, <kbd>Ajouté en 0.9.44</kbd>
sauf si elle a des questions sans réponse.

<kbd>Ajouté en 0.9.44</kbd> Quand la conversation a des questions sans réponse, **Archive**
demande d’abord ce qu’elles deviennent : les conserver, les retirer (elles se
ferment, et personne n’est prévenu) ou annuler, ce qui n’archive rien. Voir
[Les cartes des sessions archivées](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#archived).

Une conversation encore au travail n’est pas archivée. Si un turn tourne (y
compris un turn qui attend une carte de question ou une approbation), la
question est *Archive this session? It is still working on a reply.* (Archiver
cette session ? Elle travaille encore à une réponse.) Même si vous confirmez,
le relais refuse avec un avis et n’archive pas plus tard. Il en va de même
tant que des tâches de fond de la conversation tournent. Arrêtez d’abord le turn ou les tâches, ou utilisez
**Kill session**, puis archivez. Si le processus de session ne peut pas être
arrêté, rien n’est archivé ; voir [Quand la session ne s’arrête
pas](#stop-failed).

<a id="delete"></a>

## Supprimer

**🗑** sur la ligne, ou **Delete** dans le menu de la ligne, supprime une
conversation définitivement. Le navigateur demande *Delete this conversation?*
(Supprimer cette conversation ?) et rien n’est supprimé avant votre
confirmation.

La suppression retire :

- la conversation, ses messages, ses cartes de question et tableaux de plan,
  et ses cartes d’[aperçu](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29) ;
- les fichiers que vous avez [joints](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#attachments) et qu’aucune autre conversation n’utilise, ainsi que les images que l’agent
  a générées pour elle ;
- le processus de session de la conversation, arrêté au préalable ;
- l’enregistrement de session du fournisseur, s’il y en a un : voir
  [Par fournisseur](#by-provider).

Rien de tout cela ne peut être annulé. Supprimer n’est pas non plus archiver :
utilisez l’[archivage](#archive) si vous voudrez peut-être récupérer la
conversation.

Une conversation encore au travail n’est pas supprimée, et un avis en donne la
raison : un turn tourne, ou des tâches de fond. Arrêtez le turn, arrêtez les
tâches dans le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel), ou utilisez **Kill session** pour une tâche sans bouton **Stop** (Arrêter),
puis supprimez. Si le processus de session ne peut pas être arrêté, rien n’est
supprimé et l’avis vous demande de réessayer ; voir [Quand la session ne
s’arrête pas](#stop-failed).

Une conversation supprimée ne revient pas depuis les sessions Copilot de
l’hôte au prochain démarrage du relais.

<a id="stop-failed"></a>

### Quand la session ne s’arrête pas

Archiver et supprimer arrêtent d’abord le processus de session de la
conversation. Quand l’un de ses processus tourne encore après que le relais
l’a arrêté, rien n’est modifié, et l’avis le dit :

```text
Couldn't stop this conversation's session, so it was not archived. Try again in a moment.
Couldn't stop this conversation's session, so nothing was deleted. Try again in a moment.
```

Sous Linux et macOS, un tel processus est un processus dont la ligne de
commande nomme la session, y compris celui d’un autre utilisateur, que le
relais n’a peut-être pas le droit d’arrêter. Réessayez dans un instant ; si
l’échec persiste, terminez vous-même ce processus.

<kbd>Ajouté en 0.9.26</kbd> Un worker déjà terminé ne bloque plus l’archivage ni la
suppression, même quand son ancien identifiant de processus appartient
désormais à un autre programme, pas plus que les processus qui étaient en
train de se terminer d’eux-mêmes. Un processus que le relais n’a pas le droit
d’arrêter ne l’empêche plus d’arrêter les autres. Avant 0.9.26, une
conversation inactive sous Linux et macOS pouvait recevoir cet avis encore et
encore.

<a id="import"></a>

## Sessions Copilot importées

Au démarrage, le relais importe les sessions GitHub Copilot stockées sur
l’hôte, par l’intermédiaire du runtime Copilot installé. Elles apparaissent
dans la liste avec leur historique ; les sessions commencées dans la CLI
Copilot peuvent donc être poursuivies ici. L’import s’exécute une fois, au
démarrage : il n’y a pas de bouton pour cela dans l’app. Si le runtime n’est
pas disponible, l’import échoue et le relais ne devine pas les sessions à
partir des fichiers. Une session que vous supprimez n’est pas réimportée.

Une session importée que le relais n’a jamais fait tourner est seulement
masquée quand vous la supprimez : sa session Copilot reste sur l’hôte, et aucun
processus n’est arrêté pour elle. Une fois que le relais l’a fait tourner, la
suppression la traite comme n’importe quelle autre conversation.

<a id="by-provider"></a>

## Par fournisseur

La liste et le menu sont les mêmes pour tous les fournisseurs. Ce qui diffère,
c’est ce que **Delete** retire en plus de la copie du relais :

| Fournisseur | Delete retire aussi |
|---|---|
| GitHub Copilot, OpenAI | La session Copilot, par l’intermédiaire du runtime. Si le runtime ne peut pas la retirer tout de suite, la demande est conservée et retentée. <kbd>Ajouté en 0.9.31</kbd> Tant que [Copilot est désactivé](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch), la session d’un chat Copilot reste dans le dossier des sessions de la Copilot CLI, et Copilot n’est pas démarré. |
| Claude | Les fichiers du fil de la conversation de la session, sous le dossier de projet Claude de son dossier de travail. |
| DeepSeek | <kbd>Ajouté en 0.9.17</kbd> La session Claude Code dans le dossier DeepSeek propre au relais : son fil de la conversation, ses dossiers de session, les fichiers que son Claude Code arrêté a laissés, et le dossier de projet dès qu’aucune autre session ne l’utilise. Les dépenses qu’elle a ajoutées restent dans les totaux de la carte DeepSeek. Voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session). |
| Claude Cloud | Rien : la session chez Anthropic est archivée, pas supprimée. Archiver une conversation Claude Cloud l’archive aussi là-bas. |
| Cursor, Grok | Rien au-delà de la copie du relais. |
| OpenAI Image | Les images générées de la conversation, qui sont des fichiers sur la machine du relais. |

L’archivage et le désarchivage fonctionnent de la même façon pour tous, à part
la session Claude Cloud mentionnée plus haut.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/sessions/conversation-list/">oar.sh/fr/docs/sessions/conversation-list/</a>. Les modifications faites ici sont écrasées.</sub>
