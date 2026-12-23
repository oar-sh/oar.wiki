<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Reading-the-transcript) · [Deutsch](https://github.com/oar-sh/oar/wiki/Den-Verlauf-lesen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Leer-la-transcripci%C3%B3n-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%AA%AD%E3%82%80-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%98%85%E8%AF%BB%E5%AF%B9%E8%AF%9D%E8%AE%B0%E5%BD%95-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%B1%E8%AE%80%E5%B0%8D%E8%A9%B1%E7%B4%80%E9%8C%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Le fil de la conversation est la partie défilante d’une conversation : tout ce
que vous et l’agent avez dit, dans l’ordre. Cette page décrit sa disposition et
la façon de vous y déplacer quand il est long : défilement, recherche, messages
épinglés et liens qui ouvrent une conversation.

<a id="layout"></a>

## Ce que montre le fil de la conversation

Les lignes vont du plus ancien message chargé, en haut, au plus récent, en bas.

- **Vos messages** portent le libellé **You** (Vous).
- **Les réponses** ne portent pas de nom. Leur libellé indique le modèle,
  l’effort de raisonnement s’il y en a un, le mode du relais et l’heure (voir [Libellés](#labels)).
- **L’activité des outils, les réflexions et les [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29)** se trouvent dans la réponse
  à laquelle ils appartiennent. Voir [Pendant qu’un turn tourne](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29).
- **Les lignes d’événement** sont les lignes compactes marquées **relay event**
  (événement du relais). Voir
  [Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#rows).
- **Les notes d’agent** venues d’autres sessions sont repliées en une seule
  ligne ; la réponse à ces notes s’affiche normalement. Voir [Notes d’agent](https://github.com/oar-sh/oar/wiki/Messages-entre-agents-%28FR%29#fold).
- **Les séparateurs de jour** sont une ligne pleine largeur avec la date, en
  haut du fil de la conversation et de nouveau chaque fois que le jour local
  change. Le libellé indique `Today`, `Yesterday`, puis une date comme
  `Mon, 18 Aug`, avec l’année ajoutée pour les années précédentes.
- **Un marqueur de compactage** est une ligne pleine largeur à l’endroit où une session Claude ou DeepSeek a compacté
  son contexte, par exemple `Context compacted · 410k → 38k tokens`. Quand la
  taille après coup n’est pas connue, il indique `Context compacted · was 410k tokens`.
  Pendant le compactage, il indique `Compacting context…`. Voir
  [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29).

Les séparateurs de jour et les marqueurs de compactage apparaissent aussi sous
forme de petits points à côté de la barre de défilement, à leur place dans la
conversation. Survolez un point pour voir son libellé. Les points couvrent les
messages chargés ; une conversation sans aucune de ces lignes n’en a pas. <kbd>Ajouté en 0.9.35</kbd> Chaque message que vous avez envoyé y reçoit
aussi un point vert foncé ; le survoler montre comment le message commence,
et des messages très proches partagent un seul point. Les points bougent
pendant qu’une réponse s’écrit, pas seulement à la fin du turn.

<a id="older"></a>

### Messages plus anciens

Une conversation s’ouvre sur ses 20 messages les plus récents. Remontez, et les
20 messages plus anciens suivants se chargent d’eux-mêmes juste avant que vous
n’atteigniez le haut, tandis que la vue reste sur le message que vous lisiez.
Un bouton **Load older messages** (Charger les messages plus anciens) en haut
fait la même chose quand vous cliquez dessus.

<kbd>Ajouté en 0.9.12</kbd> Le relais ne lit dans sa base de données que la page que vous
demandez ; ouvrir une conversation et remonter les pages prend donc autant de
temps dans une conversation de quelques milliers de messages que dans une
courte.

<a id="scrolling"></a>

## Défilement

<kbd>Ajouté en 0.9.11</kbd> Le fil de la conversation ne bouge de lui-même que dans deux
cas : quand vous êtes à sa fin, et juste après que vous avez vous-même envoyé
un message. Partout ailleurs, il reste exactement là où vous lisez, quoi qu’il
arrive en dessous : une réponse, un événement du relais, la note d’un autre
agent, une question, une approbation ou un tableau de plan. Le
[bouton **⌄**](#jump) vous signale que quelque chose est arrivé.

**Jump to the end when I send a message** (Aller à la fin quand j’envoie un
message) dans [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général) décide du second
cas. Il est activé par défaut et enregistré dans le navigateur. Désactivé, votre
propre message vous laisse aussi là où vous êtes.

<a id="jump"></a>

### Aller au dernier message <kbd>Ajouté en 0.9.10</kbd>

Un bouton rond **⌄** apparaît en fondu au-dessus de la zone de saisie dès que
vous êtes à environ un écran au-dessus de la fin, ou dès que quelque chose de
nouveau arrive en dessous de vous. Une fois affiché, il reste jusqu’à ce que
vous soyez revenu à la fin.

| Le bouton | Signification |
|---|---|
| Simple | Vous êtes loin de la fin ; rien de nouveau n’est arrivé depuis que vous avez remonté. |
| Bleu avec un nombre | <kbd>Ajouté en 0.9.11</kbd> Ce nombre de lignes est arrivé en dessous depuis que vous avez remonté, jusqu’à `99+`. La note d’un agent et la réponse à cette note comptent pour deux lignes. |
| Bleu avec un point | <kbd>Ajouté en 0.9.11</kbd> Une réponse en dessous est encore en cours d’écriture, il n’y a donc pas encore de nouvelle ligne à compter. |
| Ambre avec **?** | <kbd>Ajouté en 0.9.11</kbd> Une question ou une approbation en dessous attend votre réponse. |

Les lecteurs d’écran annoncent le bouton comme *Jump to the latest message*,
avec le nombre ajouté s’il y en a un, et font entendre *New messages below.* ou
*A question is waiting for your answer below.* quand cela change.

- Un clic fait défiler jusqu’à la fin, en douceur quand vous êtes à trois
  écrans au plus, et d’un coup quand vous êtes plus loin (et d’un coup aussi si
  votre système demande des animations réduites). Le fil de la conversation
  suit ensuite de nouveau les nouvelles lignes.
- Si vous avez atteint un ancien message depuis un résultat de recherche ou un
  message épinglé, les messages les plus récents ne sont pas encore chargés. Le
  bouton charge alors d’abord la fin de la conversation. Voir [Lire loin vers le haut](#far-up).
- Un clic désactive aussi le suivi d’une section d’une réponse en cours (voir
  [Suivre une section](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#follow)).

<a id="position"></a>

### Rechargement, changement de conversation, rotation

<kbd>Ajouté en 0.9.12</kbd> Le navigateur retient, pour chaque conversation, le message que
vous lisiez, ou le fait que vous étiez à la fin.

- **Revenir** à une conversation que vous avez consultée dans cet onglet
  l’affiche aussitôt telle que vous l’avez laissée : au même message, avec les
  messages plus anciens que vous aviez chargés, et avec ce qui a été écrit
  entre-temps. La copie fraîche du relais est fusionnée dès qu’elle arrive. Si
  vous étiez à la fin, elle s’ouvre à la fin. La page garde cela pour les huit
  dernières conversations, jusqu’à **Messages kept per conversation for
  switching back** (Messages conservés par conversation pour y revenir) autour
  de votre position (200 par défaut ; voir
  [Settings](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general)).
- **Un rechargement** rouvre la dernière conversation que vous aviez ouverte,
  au message que vous lisiez, avec les messages qui l’entourent. Le reste se
  charge à mesure que vous faites défiler, vers le haut ou vers le bas.
- **Tourner un téléphone**, ouvrir le clavier ou redimensionner la fenêtre
  garde en place le message que vous lisiez, et vous garde à la fin si vous y
  étiez.

<kbd>Ajouté en 0.9.11</kbd> Le texte que vous lisez garde aussi sa place quand la réponse
au milieu de laquelle vous êtes se termine, et quand la conversation se
recharge.
<kbd>Ajouté en 0.9.12</kbd> Les images au-dessus de votre position qui se chargent tard ne
la poussent plus vers le bas, y compris dans un navigateur sans ancrage du
défilement comme Safari. Le fil de la conversation tient votre position
pendant leur chargement, et la relâche dès que vous faites défiler.

<a id="far-up"></a>

### Lire loin vers le haut <kbd>Ajouté en 0.9.12</kbd>

Une conversation ouverte sur un message épinglé, sur un résultat de recherche,
ou après un rechargement à l’endroit où vous lisiez, montre les messages
autour de cet endroit, pas ceux de la fin. Pendant que vous lisez là :

- Un message ou une réponse qui arrive n’est pas placé sous ce qui est chargé.
  Il attend, et le [bouton **⌄**](#jump) le compte.
- Faire défiler vers le bas charge tous les messages intermédiaires, dans
  l’ordre, puis ceux qui attendent. Une réponse encore en cours d’écriture
  s’affiche une fois que vous y êtes.
- **⌄** charge la fin et vous y emmène.
- Un message que vous envoyez depuis là charge la fin et vous y emmène, où
  s’affichent votre message, sa réponse et tout ce qu’il y a entre les deux.
  Cela se produit même quand **Jump to the end when I send a message** est
  désactivé.

La vue n’est pas remplacée par les messages les plus récents quand la page
s’actualise, tant que vous n’avez pas atteint la fin de l’une de ces façons.

<a id="search"></a>

## Recherche

**🔍 Search messages** (Rechercher dans les messages), dans l’en-tête de la
conversation (<kbd>Ajouté en 0.9.21</kbd> dans le menu **︙** quand l’en-tête n’a pas de
place pour lui), ouvre une recherche dans le texte des messages.
<kbd>Ajouté en 0.9.44</kbd> Deux onglets au-dessus de son champ choisissent ce qu’elle
parcourt :

- **This conversation** (Cette conversation) : la conversation ouverte.
- **Whole relay** (Tout le relais) : toutes vos conversations, archivées
  comprises.

Ce navigateur retient l’onglet utilisé en dernier. Sans conversation ouverte,
la recherche parcourt tout le relais. Avant 0.9.44, la recherche parcourait
toujours toutes les conversations, et il n’y avait pas de recherche à
l’intérieur d’une seule.

- Tapez au moins 2 caractères. Les résultats apparaissent après une courte
  pause, ou aussitôt avec Entrée. D’ici là, la zone indique *Type at least 2
  characters to search message history.*
- La recherche lit le texte des messages, pas les titres des conversations.
  Les conversations supprimées ne sont pas parcourues. Ce qu’il faut taper est
  expliqué [plus bas](#search-words).
- Les meilleures correspondances viennent en premier ; <kbd>Ajouté en 0.9.44</kbd> à
  pertinence égale, le message le plus récent vient en premier.
- Chaque résultat montre le titre de la conversation, le rôle (`user` ou
  `assistant`), l’heure et un extrait avec les mots trouvés mis en évidence.
  Les résultats se chargent par 40 ; faites défiler la liste pour en voir plus.
- Un clic ferme la recherche, ouvre cette conversation autour du message, et
  fait défiler jusqu’à celui-ci avec une brève mise en surbrillance. Un message
  situé dans un échange entre agents replié ouvre d’abord la ligne.
- Échap ou le bouton de fermeture masque la recherche et conserve votre requête
  et vos résultats pour la prochaine ouverture. Le bouton d’effacement les vide.
- <kbd>Ajouté en 0.9.44</kbd> Une nouvelle recherche n’attend plus celle qui tourne encore,
  et la recherche est plus rapide sur un gros relais.
- <kbd>Ajouté en 0.9.44</kbd> La recherche reste ouverte quand la page se reconnecte : elle
  garde ce que vous avez tapé et relance la recherche. Avant, une reconnexion
  la fermait et effaçait votre texte. Un champ que vous videz affiche de
  nouveau l’indication, pas les derniers résultats.

<a id="search-words"></a>

### Mots et expressions

Chaque mot que vous tapez doit figurer dans un message, n’importe où et dans
n’importe quel ordre. Jusqu’à 12 mots sont pris en compte.

- <kbd>Ajouté en 0.9.44</kbd> Un texte entre "guillemets doubles" est une expression
  exacte : ces mots côte à côte, dans cet ordre, comme `"target language"`.
  Mots et expressions se combinent : `German "target language"`.
- Il n’y a pas d’opérateur OU : pour trouver l’un de deux mots, cherchez l’un, puis
  l’autre. <kbd>Ajouté en 0.9.44</kbd> `OR`, `NOT` et `NEAR` sont des mots ordinaires.
- Un mot correspond au début d’un mot : `deploy` trouve *deployment*, et
  `lang` trouve *language* mais pas *metalanguage*. <kbd>Ajouté en 0.9.44</kbd> Les mots
  d’une expression sont des mots entiers, sauf le dernier tant que le
  guillemet fermant manque encore : celui-là correspond au début d’un mot.
- La casse, les trémas et les accents ne comptent pas : `schon` trouve aussi
  *schön*. <kbd>Ajouté en 0.9.44</kbd> La ponctuation entre les mots d’une expression ne
  compte pas.

Pour trouver une conversation par son titre, utilisez le filtre au-dessus de la
liste. Voir
[La liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#find).

<a id="pins"></a>

## Messages épinglés <kbd>Ajouté en 0.9.9</kbd>

Un message épinglé est un marque-page sur un message d’une longue conversation.

- Survolez un message, ou appuyez dessus sur un téléphone, pour afficher
  **Pin** (Épingler) à côté de **Hide** (Masquer). Un message épinglé est marqué
  *📍 Pinned* (Épinglé) et propose **Unpin** (Désépingler).
- Dès qu’une conversation a des messages épinglés, un bouton **📍** avec leur
  nombre apparaît dans son en-tête. Il ouvre **📍 Pinned messages** (Messages
  épinglés) : les messages épinglés dans l’ordre de la conversation, chacun avec
  son auteur (**You** ou **Agent**), l’heure et un court aperçu.
  <kbd>Ajouté en 0.9.21</kbd> Quand l’en-tête n’a pas de place pour le bouton, la même liste
  est **📍 Pinned messages** dans le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons).
- Un clic sur une ligne ferme la liste et fait défiler jusqu’au message, même
  quand il est loin dans l’historique. Si le message n’existe plus, une note
  indique *That message is no longer in this conversation.* **🗑** dans une
  ligne désépingle le message.
- Une conversation contient au plus 100 messages épinglés. À la limite, **Pin**
  répond *This conversation already has 100 pinned messages. Unpin one first.*
  (Cette conversation a déjà 100 messages épinglés. Désépinglez-en un d’abord.)
- Les messages épinglés sont conservés sur le relais, si bien que tous les
  appareils où la conversation est ouverte les affichent aussitôt. La vue
  partagée ne les affiche pas.
- Une conversation poursuivie avec `/compact` démarre sans messages épinglés ;
  ils restent avec l’original archivé. Voir
  [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29).

Les messages en file et le message du turn en cours n’ont pas de bouton **Pin**
tant qu’ils ne sont pas définitifs.

<a id="actions"></a>

## Les boutons d’un message

Un message n’a pas de menu. Voici tous les boutons qu’il peut porter :

| Bouton | Où | Ce qu’il fait |
|---|---|---|
| **Pin** / **Unpin** | À côté de **Hide**, au survol ou à l’appui | Met le message en marque-page. |
| **Hide** / **Unhide** (Afficher) | À côté de **Pin** | Tient le message à l’écart de la [vue partagée](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#hide) ; vous le voyez toujours, marqué *Hidden from shared viewers* (Masqué pour les lecteurs du partage). |
| **Cancel** (Annuler) | Sur un message en file | Le retire de la queue avant qu’il soit pris en charge. |
| **Stop** (Arrêter) | Sur la réponse en cours | [Arrête le turn](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stop). |
| **Resend** (Renvoyer) | Sur un message de pilotage qu’un Stop a interrompu | Le renvoie comme nouveau turn ; il affiche ensuite **Resent** (Renvoyé) sur tous les appareils. |
| **Retry** (Réessayer) | Sur une note indiquant qu’un worker n’a pas pu être démarré, une fois que le relais a cessé d’essayer | Redémarre le worker de la conversation. |

Les blocs de code d’une réponse ont leur propre bouton de copie. Il n’y a pas
de bouton pour copier un message entier ou pour le citer dans votre prochaine
réponse.

<a id="labels"></a>

## Libellés, heures et consommation

La ligne sous un message indique l’heure. Aujourd’hui, c’est l’heure du jour ;
un jour antérieur, c’est la date et l’heure. Le format suit la langue de votre
navigateur.

Vos messages affichent **You** et le mode du relais. La ligne d’une réponse
ajoute, dans cet ordre, le cas échéant :

- le modèle, et l’effort de raisonnement quand il n’est pas *none*,
- le [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29), comme *agent*,
- *auto* quand OAR a choisi le modèle,
- *background continuation* (suite en arrière-plan) quand l’agent a poursuivi
  de lui-même après une [tâche de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#finish),
- *ran on* (exécuté sur) un fournisseur, quand le turn a tourné sur un autre
  fournisseur que celui de la conversation,
- un chiffre de consommation.

Seuls les turns GitHub Copilot portent un chiffre de consommation : les crédits
utilisés par le turn (par exemple `+1`), la part du mois qu’il a utilisée entre
parenthèses, et `month 62.4% left` quand le chiffre du forfait est connu, avec
*stale* (périmé) quand ce chiffre est ancien. Voir
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29).

<a id="links"></a>

## Liens qui ouvrent une conversation

Deux adresses ouvrent une conversation au chargement de l’app :

- `?conv=<id>` est l’adresse de la conversation ouverte. <kbd>Ajouté en 0.9.21</kbd> La
  barre d’adresse l’affiche pour chaque conversation que vous ouvrez, si bien
  qu’un rechargement ouvre la même conversation et que précédent et suivant
  parcourent celles que vous avez ouvertes
  ([Précédent et suivant](https://github.com/oar-sh/oar/wiki/Pr%C3%A9c%C3%A9dent-et-suivant-%28FR%29)). Le badge d’origine
  sur la note d’un agent y renvoie quand la note vient d’un relais associé.
- `?push_conv=<id>` est ce qu’ouvre un appui sur une [notification push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#tapping).

L’app lit `?push_conv=<id>` une seule fois et le transforme en `?conv=<id>`.
Avant 0.9.21, elle retirait les deux de la barre d’adresse, si bien qu’un
rechargement ne rouvrait pas cette conversation.

<a id="text-size"></a>

## Taille du texte

Le fil de la conversation suit le réglage **Text scaling** (Mise à l’échelle du texte) (voir [Zoom](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#text-size)), de 50 % à 150 %. <kbd>Ajouté en 0.9.21</kbd> Il
agrandit toute l’interface, pas seulement le texte. Ctrl (ou
Cmd) avec la molette de la souris et un pincement à deux doigts le modifient
aussi. Voir
[Settings](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#appearance).

<a id="by-provider"></a>

## Par fournisseur

Le fil de la conversation fonctionne de la même façon pour tous les
fournisseurs. Seul le chiffre de consommation sous une réponse diffère (voir
[Libellés, heures et consommation](#labels)) ; les marqueurs de compactage du
contexte viennent des sessions Claude et DeepSeek.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/transcript/">oar.sh/fr/docs/conversation/transcript/</a>. Les modifications faites ici sont écrasées.</sub>
