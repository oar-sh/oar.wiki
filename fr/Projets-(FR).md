<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Projects) · [Deutsch](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un projet contient un plan : des jalons, les tranches de travail de chacun et
les sessions qui y travaillent. Les agents le lisent avec
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#projects), prennent
la prochaine tranche prête et marquent leur travail comme implémenté puis
vérifié, avec le commit contrôlé. Vous suivez tout dans **📁 Projects**
(Projets) et sur la page de chaque projet.

Usages typiques :

- **Une version en tranches.** « Prends la prochaine tranche prête de walnut,
  implémente-la et marque-la comme implémentée avec le commit. »
- **Un deuxième regard.** « Vérifie les tranches de walnut qu’une autre
  session a implémentées, et contrôle chaque commit. »
- **Du travail sur deux machines.** Les agents d’un relais associé lisent et
  mettent à jour eux aussi un projet tenu sur un autre relais, et le projet
  peut y déménager en entier.
- **Un projet que vous avez déjà.** <kbd>Ajouté en 0.9.36</kbd> Importez-le : une session
  lit son dossier et son historique git dans un brouillon que vous confirmez.

<a id="view"></a>

## La vue des projets

**📁 Projects** ouvre la liste des projets à la place du fil de la
conversation, comme l’Inbox : d’abord les projets de ce relais, puis ceux de
chaque relais associé. Un appui ouvre toujours la liste, et le bouton le
montre tant qu’elle est ouverte. <kbd>Ajouté en 0.9.42</kbd> Il fait partie des [boutons à
icône de l’en-tête de la conversation](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons), juste
après **📊**, et du menu **︙** après **📊 Check Usage** (Vérifier la
consommation) quand l’en-tête n’a pas de place pour lui, avec ou sans
conversation ouverte. Tant que Projects est affiché, l’en-tête ne garde que
**📁**, un **✕** et **︙** ; le **✕** ferme Projects comme le retour. Avant
0.9.42, **📁 Projects** était dans l’en-tête de la barre latérale, à côté de
**📋 Status** (Statut) et **📥 Inbox** (Boîte de réception).

- **Une ligne** montre le nom du projet, son état (« Active », « Paused until
  … », « Done », « Draft »), le jalon en cours, une barre de progression (« 3
  of 8 verified ») et combien de tranches vérifiées attendent encore le
  contrôle de leur commit. <kbd>Ajouté en 0.9.36</kbd> Elle montre aussi combien
  d’avertissements le projet a (« ⚠ 2 warnings »), aussi pour le projet d’un
  relais associé. Le jalon en cours est le premier ouvert, jamais un jalon mis
  de côté, et la progression laisse de côté les tranches des jalons mis de
  côté.
- **Les projets d’un relais associé** sont en lecture seule ici.
  <kbd>Ajouté en 0.9.36</kbd> Chacun a son propre **Open there** (Ouvrir là-bas), qui ouvre
  la page de ce projet sur son relais ; un relais associé sans aucun projet
  listé ici a à la place un **Open there** vers sa page. Un projet qui a
  déménagé vers un autre relais le dit sur sa page ici, et son **Open there**
  l’ouvre sur ce relais. Un relais qui ne répond pas en quelques secondes
  apparaît comme injoignable, et un relais qui fait tourner un OAR plus ancien
  le dit. Les brouillons et les projets archivés d’un relais associé ne sont
  pas listés.
  <kbd>Ajouté en 0.9.44</kbd> Ce relais est le relais d’attache de chacun de ses projets :
  la ligne affiche **Home:** (Attache :) avec le nom du relais, et vous
  modifiez le projet sur la page de son propre relais d’attache, jamais depuis
  cette liste. Le titre de chaque relais associé porte le
  [point de **Settings → Relays**](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#status)
  (Réglages → Relais) et affiche **Online** (En ligne), ou son état et quand il
  a été vu pour la dernière fois, comme *Offline · last seen 5 min ago* (Hors
  ligne · vu pour la dernière fois il y a 5 min). Un relais injoignable dit
  quand il a été vu pour la dernière fois, quand on le sait.
  <kbd>Ajouté en 0.9.45</kbd> Avec ce relais en 0.9.45 ou plus récent, un appui sur un de
  ses projets ouvre ici la page du projet, lue là-bas, avec **Open there** à
  côté ; voir [Le projet d’un relais associé ici](#remote-page).
- **Show archived** (Afficher les archivés) ajoute les projets archivés de ce
  relais.
- <kbd>Ajouté en 0.9.46</kbd> **L’ordre de la liste** est le vôtre. **Order: Manual**
  (Ordre : manuel) dans la barre d’outils passe à **Order: A–Z** (Ordre : A–Z,
  par nom), **Order: Z–A** (Ordre : Z–A) et revient. En ordre manuel, faites
  glisser une ligne à une autre place dans la liste de son relais (sur un
  téléphone, un appui long la soulève ; Esc la laisse où elle était), ou
  utilisez son **⋮** : **Move to top** (Tout en haut), **Move up** (Monter),
  **Move down** (Descendre), **Move to bottom** (Tout en bas). Une ligne qui a
  le focus se déplace avec Alt+↑ et Alt+↓. Les lignes d’un relais associé se
  déplacent aussi. L’ordre est gardé dans ce navigateur, par relais ; un
  nouveau projet arrive en bas. Trié de A à Z ou de Z à A, une ligne ne se
  glisse pas : un appui dit *Sorted by name. Switch the order to Manual to
  move projects.*
- **Import a project** (Importer un projet) <kbd>Ajouté en 0.9.36</kbd>, dans la barre
  d’outils de la vue, lance un [import](#import).

Passer à une autre app et revenir, ou une connexion qui tombe et revient,
laisse Projects et le projet ouvert tels quels ; la page se met à jour sur
place, avec les mêmes jalons dépliés. Quitter Projects, avec le retour, avec
son bouton ou <kbd>Ajouté en 0.9.42</kbd> avec le **✕** de l’en-tête, montre de nouveau la
conversation de la session.

<kbd>Ajouté en 0.9.37</kbd> **Projects se souvient de l’endroit où vous étiez.** Ce
navigateur retient le projet dont la page était ouverte quand vous avez
quitté Projects, et **📁 Projects** s’ouvre de nouveau sur lui, même après un
rechargement ou un redémarrage du relais. Quittez un projet avec
**← Projects** ou le retour, et Projects s’ouvre sur la liste la fois
suivante. Un lien vers un projet l’emporte, et un projet retenu qui n’existe
plus, qui est archivé ou qui a déménagé ouvre la liste à la place. Si le
relais ne répond pas, la liste s’affiche cette fois et le projet est essayé de
nouveau la fois suivante.

<kbd>Ajouté en 0.9.42</kbd> **Projects s’ouvre là où vous l’avez laissé.** La page d’un
projet et la liste des projets gardent leur position de défilement dans ce
navigateur, par relais et par projet, et y reviennent une fois la page
dessinée.

<a id="link"></a>

### Un lien vers un projet <kbd>Ajouté en 0.9.36</kbd>

`?project=<project id>` après l’adresse du relais ouvre OAR sur la page de ce
projet. La session qui se serait ouverte de toute façon, celle que le lien
nomme avec `conv=` ou votre dernière, est celle où **Projects** et le retour
vous mènent ensuite. Un lien qui ne nomme aucun projet d’ici, comme
`?project=.`, ouvre la liste et le dit. Un relais qui fait tourner un OAR
plus ancien ouvre à la place votre dernière session.

<kbd>Ajouté en 0.9.38</kbd> Un lien peut nommer le projet par sa clé. La page qu’il ouvre
retient la même chose que la page ouverte depuis la liste : les jalons
dépliés ou repliés, les tranches dépliées et la dernière visite sont gardés
une fois par projet. Ce qu’une page ouverte par un lien avait gardé avant les
rejoint à la prochaine ouverture, et là où les deux divergent sur un jalon,
la page de la liste l’emporte.

<a id="page"></a>

## La page d’un projet

Appuyer n’importe où sur la ligne d’un projet ouvre sa page à la place de la
liste ; **← Projects** (← Projets) ramène à la liste. <kbd>Ajouté en 0.9.36</kbd>
**← Projects** et **🔄** restent en haut pendant que la
page défile dessous ; sur un téléphone ou dans une fenêtre jusqu’à 680 pixels
de large, chacun a la taille d’un doigt. <kbd>Ajouté en 0.9.42</kbd> La barre épinglée
contient **← Projects**, l’[entonnoir](#filter), **⚙** pour les [réglages du
projet](#settings) sur un projet de ce relais, et **🔄**, qui actualise la
page ; avant 0.9.42, c’était un bouton nommé **Refresh** (Actualiser).
<kbd>Ajouté en 0.9.46</kbd> **+ Add milestone** (Ajouter un jalon) se trouve à côté de
**← Projects** (un **+** seul sur un téléphone) ; voir
[Changer un projet sur sa page](#edit). Le retour va de la page à la liste,
puis là d’où vous avez ouvert Projects. La page a cinq parties :

- **Milestones** (Jalons), le jalon en cours déplié. <kbd>Ajouté en 0.9.37</kbd> Un jalon
  que vous avez replié reste replié, et un jalon que vous avez déplié reste
  déplié : ce navigateur le retient, par projet. Chaque tranche montre son
  état, la session à laquelle elle appartient, son commit et le contrôle du
  commit. Un contrôle qui n’a pas encore pu répondre a **Check again**
  (Contrôler à nouveau). Voir [Tranches et jalons](#slices).
- **Waiting on you** (En attente de vous) : les tranches à vérifier, avec
  **Verify** (Vérifier) et **Reject** (Rejeter), et les questions, demandes et
  plans qu’attendent les sessions du projet. Les cartes d’un relais associé ne
  montrent que leur type, leur tranche et leur âge, jamais leur texte, avec
  **Open there**.
- **Running now** (En cours) : les sessions qui portent le projet, ici et sur
  les relais associés, celles qui travaillent en premier. Un relais associé qui
  ne répond pas apparaît tel qu’il a répondu la dernière fois, avec la date.
  <kbd>Ajouté en 0.9.45</kbd> Les sessions des [groupes de sessions rattachés](#group)
  au projet viennent ensuite, ici et sur les relais associés, chacune avec le
  nom de son groupe en petite étiquette ; les sessions archivées n’y sont
  pas. Les lignes d’un relais associé qui ne sont pas à jour sont estompées,
  une session qui travaillait affiche *was working*, et un relais dont la
  dernière réponse est trop ancienne n’affiche que *not reachable since …*.
  <kbd>Ajouté en 0.9.47</kbd> Une session qui attend une tâche d’arrière-plan en cours
  après son turn compte comme active et affiche *working: waiting on* avec la
  description de la tâche (seulement son type quand la description est sa
  ligne de commande).
- **Usage** (Consommation) <kbd>Ajouté en 0.9.36</kbd> : les tokens et le coût des turns
  qu’ont exécutés les sessions du projet. Voir [Consommation](#usage).
- **Changes** (Modifications) : qui a changé quoi, le plus récent en premier,
  et combien de changements depuis votre dernière visite.

Ouvrir la page et **🔄** interrogent les relais associés ; un changement
pendant qu’elle est ouverte la recharge depuis ce relais. La page d’un
brouillon ou d’un projet archivé est en lecture seule. <kbd>Ajouté en 0.9.36</kbd>
L’en-tête de la page montre les [avertissements](#warnings) du projet.

<kbd>Ajouté en 0.9.42</kbd> La page se filtre depuis sa barre épinglée, et chaque jalon
filtre ses propres tranches ; voir [Filtrer la page](#filter). Vous
réordonnez tranches et jalons en les faisant glisser ; voir
[Réordonner](#reorder).

<kbd>Ajouté en 0.9.40</kbd> Vous changez le plan sur la page elle-même : chaque jalon et
chaque tranche a un menu **⋮**. Voir
[Changer un projet sur sa page](#edit).

<a id="filter"></a>

### Filtrer la page <kbd>Ajouté en 0.9.42</kbd>

**L’entonnoir de la page** est dans la barre épinglée à côté de
**← Projects**, si bien que la liste se filtre à toute position de
défilement. Il ouvre une petite fenêtre :

- **Un champ de recherche** filtre pendant la saisie, sur les titres et clés
  des jalons et les clés, titres et sessions propriétaires des tranches, et
  déplie les jalons qu’il trouve. La recherche n’est pas gardée.
- Les jalons **All** (Tout), **Unfinished** (Non terminés), c’est-à-dire
  ouverts et mis de côté, ou **Finished** (Terminés), c’est-à-dire clos,
  chacun avec son nombre. Ce navigateur garde le choix par projet. Sous
  **Unfinished**, les jalons ouverts restent même quand toutes leurs tranches
  sont vérifiées.
- Tant que la liste est filtrée, l’entonnoir s’allume avec le nombre de
  jalons laissés de côté.

Avant 0.9.42, l’en-tête de la page avait **Hide finished** (Masquer les
terminés) pour les jalons clos. Un **Hide finished** activé se lit comme
**Unfinished**.

**L’entonnoir d’un jalon** est à côté de son **⋮**, affiché quand il a des
tranches. Sa fenêtre a une recherche sur les clés, titres et sessions
propriétaires des tranches, et les six états, **Planned** (Planifiée),
**Ready** (Prête), **In progress** (En cours), **Implemented** (Implémentée),
**Verified** (Vérifiée) et **Dropped** (Abandonnée), avec leurs nombres,
**All** et **None** (Aucun).

- L’entonnoir s’allume avec le nombre de tranches laissées de côté. La
  progression du jalon compte toujours chaque tranche, et quand il n’en reste
  aucune elle dit *No slice matches*.
- Ce navigateur garde les états par projet et par jalon ; la recherche n’est
  pas gardée.
- L’entonnoir de la page s’applique aussi. Une tranche que l’Inbox ouvre
  s’affiche même quand un entonnoir la laisse de côté.

<a id="reorder"></a>

### Réordonner <kbd>Ajouté en 0.9.42</kbd>

Faites glisser une tranche par son en-tête vers une autre place dans son
jalon, ou un jalon par son en-tête vers une autre place parmi les jalons. Sur
un téléphone, un appui long la soulève et un mouvement la déplace. Une ligne
montre où elle atterrit, et Esc ou un lâcher hors de la liste la laisse où
elle était. Le nouvel ordre s’affiche aussitôt et est enregistré sur le
relais.

- **Un jalon clos** et ses tranches restent en place.
- <kbd>Ajouté en 0.9.46</kbd> **Tant que la liste est filtrée**, par un entonnoir ou la
  recherche, une ligne bouge quand même : elle atterrit juste à côté de la
  ligne où vous la lâchez (avant la première affichée, ou après la
  dernière), et les lignes laissées de côté gardent leur ordre entre elles.
  Avant 0.9.46, rien ne bougeait tant que la liste était filtrée. Sous
  **Unfinished**, les jalons clos laissés de côté gardent leur place.
- **Une liste que quelqu’un d’autre a changée entre-temps** n’est pas
  écrasée : la page le dit et se recharge.

<a id="edit"></a>

### Changer un projet sur sa page <kbd>Ajouté en 0.9.40</kbd>

**Le menu ⋮ d’un jalon** est dans son en-tête :

- **Rename…** (Renommer…) change son titre, son objectif et sa clé. Un jalon
  clos garde sa clé.
- **Close** (Clore) le clôt. Il est désactivé, avec la raison en dessous, tant
  que des tranches du jalon sont ouvertes ou qu’une vérification vous attend.
- **Reopen** (Rouvrir) rouvre un jalon clos.
- **Park** ou **Unpark** (Mettre de côté ou Reprendre) le met de côté ou le
  reprend ; voir [Jalons mis de côté](#parked).
- **Add slice…** (Ajouter une tranche…) lui ajoute une tranche, avec sa clé,
  son titre, ses notes, et planifiée ou prête, tant que le jalon n’est pas
  clos.

**+ Add milestone** <kbd>Ajouté en 0.9.46</kbd> se trouve dans la barre épinglée de la
page, un **+** seul sur un téléphone ; avant 0.9.46, **Add milestone**
terminait la liste des jalons. Il n’apparaît pas sur une page en lecture
seule, ni là où le relais d’attache du projet ne permet pas à ce relais d’en
ajouter un. Le nouveau jalon s’ouvre avec son **⋮** en focus et défile
jusqu’à être visible.

<a href="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46" alt="La page d’un projet dans OAR, un peu défilée vers le bas : la barre épinglée en haut avec ← Projects, + Add milestone, l’entonnoir, ⚙ et 🔄, au-dessus de Milestones and progress avec le premier jalon ouvert"></picture></a>

<a href="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header-mobile.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46" alt="La même page de projet sur un téléphone : la barre épinglée avec ← Projects et un + seul pour Add milestone, puis l’entonnoir, ⚙ et 🔄"></picture></a>

<kbd>Ajouté en 0.9.46</kbd> **Où va un nouveau jalon ou une nouvelle tranche.** En bas de
sa liste, ou en haut quand **⚙️ Settings → General → Projects** (Réglages →
Général → Projets) indique Top (Haut). **New milestones** (Nouveaux jalons)
et **New slices** (Nouvelles tranches) se règlent séparément ; voir
[Settings](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general-projects). Cela vaut pour la
page, pour les agents et pour les pipelines, et c’est le relais qui garde le
projet qui décide. Une place qu’un agent nomme (`after`) l’emporte toujours,
une tranche déplacée vers un autre jalon va quand même en dernier, et un
import garde l’ordre qu’il a lu. Plusieurs ajouts d’un même appel d’agent
restent un bloc dans l’ordre donné. Le jalon en cours et la prochaine
tranche qu’un agent reçoit suivent la liste : avec Top, un nouveau jalon
ouvert devient le jalon en cours.

**Le menu ⋮ d’une tranche** est à côté de son en-tête :

- **Edit…** (Modifier…) change son titre, ses notes et sa spécification, et
  planifiée ou prête tant qu’elle est l’une des deux.
- **Reopen…** rouvre une tranche vérifiée ; voir
  [Rouvrir une tranche vérifiée](#reopen).
- **Move to milestone…** la déplace ; voir
  [Déplacer une tranche](#move-slice).
- **Drop…** (Abandonner…) l’abandonne et demande pourquoi.
- **Restore to planned** (Remettre en planifié) reprend une tranche abandonnée
  comme planifiée.
- <kbd>Ajouté en 0.9.44</kbd> **Release claim…** (Libérer la réservation…) rend prête une
  tranche en cours qu’une session réserve ; voir
  [Libérer une réservation](#release-claim).

Chaque lien d’une tranche a un **Remove** (Retirer) qui demande d’abord.

- **Chaque changement part avec la version que la page montrait.** Quand le
  projet a changé entre-temps, la boîte de dialogue se ferme, le dit, et la
  page se recharge.
- **Sur un téléphone**, chaque menu et chaque boîte de dialogue tient dans
  l’écran. **Esc** ou **Cancel** rend le focus au **⋮**.
- <kbd>Ajouté en 0.9.42</kbd> **Les boutons de menu** d’un jalon et d’une tranche sont
  tous deux **⋮**, à la même taille ; avant 0.9.42, c’étaient **…**. Un appui
  à côté de l’entonnoir ou du **⋮** d’un en-tête ne le replie ni ne le déplie
  plus.
- <kbd>Ajouté en 0.9.41</kbd> **Un second clic sur un ⋮** ferme son menu ; avant, il le
  rouvrait.
- **Un problème connu :** sur un téléphone, les boutons **⋮** et l’entonnoir
  d’un jalon sont plus petits (24 × 38 pixels) que les autres cibles tactiles
  de la page, de 44 pixels.

<a id="slices"></a>

### Tranches et jalons <kbd>Ajouté en 0.9.36</kbd>

- **Tranches repliées.** Chaque tranche commence repliée sur une ligne : son
  état, sa clé, son titre, « waits on you » et la session à laquelle elle
  appartient, ainsi que son indicateur tournant pendant qu’une session y
  travaille et son badge **⚠** avec le nombre de ses avertissements. Un appui sur son en-tête, ou Entrée ou Espace, montre son
  commit, le contrôle du commit avec **Check again**, ses avertissements, sa
  note et ses liens. <kbd>Ajouté en 0.9.40</kbd> **Reopen** (Rouvrir) et **Move to
  milestone…** sont dans le [menu **⋮**](#edit) de la tranche ; avant, c’étaient
  des boutons de sa partie dépliée. Ce navigateur retient les tranches
  que vous avez dépliées, par relais et par projet, d’un rechargement et d’une
  visite à l’autre. Une tranche repliée dont le contrôle du commit a échoué, ou
  qui vous attend, montre un **!** dans son en-tête.
- **Avertissements sur une tranche.** Une tranche qui a des avertissements a
  un badge avec leur nombre juste après son état, et dit chacun sous son
  titre.
- **Ce qui tourne en ce moment.** Une tranche en cours montre une petite roue
  pendant qu’une session travaille dessus, sur ce relais ou sur un relais
  associé. <kbd>Ajouté en 0.9.42</kbd> Une tranche implémentée montre aussi la roue,
  étiquetée *Being verified*, pendant qu’une autre session que celle qui l’a
  implémentée ou réclamée y travaille ; dans l’entonnoir du jalon, elle reste
  sous **Implemented**. Un jalon montre une roue tant que l’une de ses tranches en montre
  une, et une coche verte une fois qu’il est clos ou que toutes ses tranches
  non abandonnées sont vérifiées. Les marques vont et viennent quand les turns
  commencent et finissent ; les sessions d’un relais associé se mettent à jour
  avec **🔄**. Avec les animations réduites, la roue est un point fixe, et
  les marques ne décalent jamais la ligne.
- **Une barre de progression par jalon**, replié ou non.
- <kbd>Ajouté en 0.9.44</kbd> **Fold all / Unfold all** (Tout replier / Tout déplier), un
  bouton dans l’en-tête de chaque jalon, replie toutes les tranches de ce
  jalon, ou les déplie toutes quand toutes sont repliées. Ce navigateur le
  retient, comme il retient le repli propre d’une tranche.
- **parked** (mis de côté) dans l’en-tête d’un jalon marque un
  [jalon mis de côté](#parked).
- <kbd>Ajouté en 0.9.37</kbd> **Move to milestone…** (Déplacer vers un jalon…) dans une
  tranche la déplace vers un autre jalon du projet. Voir
  [Déplacer une tranche](#move-slice).
- <kbd>Ajouté en 0.9.40</kbd> **merged** à côté de l’état d’une tranche dit que son commit
  a atteint la branche cible du projet ; **merged?** tant que ce contrôle est
  en attente. Voir [La marque merged](#merged).

<a id="merged"></a>

### La marque merged <kbd>Ajouté en 0.9.40</kbd>

Que le commit d’une tranche ait atteint la branche cible du projet est une
marque à part, à côté de son état et distincte de vérifiée.

- **D’elle-même.** Quand le contrôle du commit d’une tranche vérifiée répond
  ok, le relais pose la marque.
- **Par un agent.** Une session qui a le droit de planifier la pose sur une
  tranche implémentée ou vérifiée d’un projet avec un dépôt. Le relais
  contrôle le commit comme pour une vérification : ok est enregistré, en
  attente est enregistré comme en attente et s’affiche **merged?**, et un
  commit absent ou pas sur la branche cible est refusé.
- **Elle reste** quand la tranche est rouverte.

<kbd>Ajouté en 0.9.48</kbd> **La branche cible propre d’une tranche.** Un travail qui doit
rester sur une autre branche que celle du projet peut nommer sa propre branche
cible sur la tranche (`target_branch`, posée par un agent qui a le droit de
planifier). Ses contrôles de vérifiée et de merged portent alors sur cette
branche, et un refus nomme la branche contrôlée. La changer retire une
vérification qui vous attend. Les détails de la tranche sur la page du projet
montrent la branche quand elle diffère de celle du projet. Un relais
d’attache du projet antérieur à 0.9.48 la refuse, et **Check again** dit quand
un relais plus ancien a contrôlé la branche du projet à la place, sans rien
enregistrer.

<a id="move-slice"></a>

### Déplacer une tranche vers un autre jalon <kbd>Ajouté en 0.9.37</kbd>

**Move to milestone…** dans une tranche (<kbd>Ajouté en 0.9.40</kbd> dans son menu **⋮**) demande le jalon, ouvert ou mis de
côté, du même projet, et la place dans ce jalon : à la fin, ou après l’une de
ses tranches. Un jalon mis de côté est marqué comme ne comptant nulle part.
**Esc** ou **Cancel** (Annuler) referme le choix. La page ouvre ensuite ce
jalon et y montre la tranche.

- **La tranche garde tout :** son id, son état, son historique, ses liens, ses
  contrôles, sa consommation et ses dépendances.
- **Un jalon clos**, d’un côté ou de l’autre, refuse le déplacement. Le bouton
  n’apparaît pas sur une tranche d’un jalon clos, ni quand le projet n’a pas
  d’autre jalon ouvert ou mis de côté.
- **Si la tranche ou ce jalon a changé** depuis que la page a été dessinée,
  rien n’est déplacé et la page est redessinée.
- **Les modifications du projet** affichent un déplacement comme « Slice parser
  moved from m1 to m2 ». Un jalon qu’un déplacement laisse vide reste ouvert ;
  vous seul pouvez clore un jalon vide.

Les agents déplacent aussi des tranches, avec le droit de planifier jalons et
tranches ; voir [Ce qui demande votre accord](#rights).

<a id="reopen"></a>

### Rouvrir une tranche vérifiée <kbd>Ajouté en 0.9.36</kbd>

Une tranche vérifiée a **Reopen**, pour vous seul. Il demande si la tranche
revient en cours ou à implémentée, et pourquoi, en 4 000 caractères au plus.
<kbd>Ajouté en 0.9.40</kbd> C’est **Reopen…** dans le [menu **⋮**](#edit) de la tranche,
et **Reopen** dans l’Inbox ouvre la même boîte de dialogue.

- La tranche perd son commit vérifié et son contrôle de commit. Les
  modifications du projet gardent les deux avec votre motif, que montre la
  ligne d’historique de la tranche.
- Le contrôle quotidien de l’ancien commit s’arrête, et une vérification
  ultérieure contrôle son propre commit.
- Une tranche qui a changé entre-temps n’est pas rouverte ; la page le dit et
  la montre telle qu’elle est maintenant.
- <kbd>Ajouté en 0.9.38</kbd> **Les agents qui y ont travaillé sont prévenus.** La session
  qui a implémenté la tranche et celle qui l’a vérifiée, ou, sur une tranche
  que vous avez vérifiée, la session qui vous l’a demandé, reçoivent un
  message avec la tranche, son nouvel état et votre motif, aussi sur un
  relais associé. Un avis dit combien ont été prévenues : celles d’un relais
  associé comme en cours de notification, les archivées comme non prévenues.
  Tant que la tranche n’est pas de nouveau vérifiée ou abandonnée, elle
  affiche **Reopened by the owner** (Rouvert par le propriétaire) sous son
  titre.

Les agents et les relais associés ne peuvent pas rouvrir une tranche.

<a id="release-claim"></a>

### Libérer une réservation <kbd>Ajouté en 0.9.44</kbd>

Une tranche en cours qu’une session réserve a **Release claim…** (Libérer la
réservation…) dans son [menu **⋮**](#edit), pour vous seul. Il nomme la
session et demande pourquoi ; le motif est facultatif. La tranche redevient
prête, et n’importe quelle session peut la prendre.

- **Les modifications du projet** l’inscrivent comme « parser: In progress →
  Ready: claim released by the owner », avec votre motif après deux-points.
- **Quand la tranche a changé** depuis l’affichage de la page, rien n’est
  libéré ; la page le dit et la montre telle qu’elle est maintenant.
- **Les réservations d’une session prennent fin avec elle.** Quand une session
  est archivée ou supprimée, ses réservations prennent fin : sur ce relais
  aussitôt, et sur un relais associé dès que ce relais répond, quel que soit
  le temps que cela prend. Les modifications indiquent alors « claim released:
  session archived », ou « deleted » pour une session supprimée. Les
  réservations sur un projet en déménagement, terminé ou archivé restent, et
  sur un relais associé seules les réservations faites depuis 0.9.44 prennent
  fin.
- **Un relais en 0.9.43 ou plus ancien** qui garde le projet ne reçoit la
  libération des réservations d’une session qu’une fois qu’il tourne en
  0.9.44.

<a id="parked"></a>

### Jalons mis de côté <kbd>Ajouté en 0.9.36</kbd>

Un agent peut mettre un jalon de côté pour plus tard, puis le reprendre, avec
le droit de clore, mettre de côté et reprendre des jalons (voir
[Ce qui demande votre accord](#rights)). <kbd>Ajouté en 0.9.40</kbd> Vous en mettez un de
côté et le reprenez avec **Park** et **Unpark** dans le [menu **⋮**](#edit)
du jalon ; avant, la page n’avait pas d’interrupteur pour cela.

- Un jalon mis de côté ne compte nulle part : ses tranches sont laissées hors
  de la progression du projet, même si sa propre ligne montre encore leur
  nombre. Il n’est jamais le jalon en cours, et un agent qui demande la
  tranche suivante n’en reçoit aucune de ses tranches.
- Ses tranches n’avertissent pas comme inactives ; leurs avertissements de
  commit et de dépendance restent.
- Il ne peut pas être clos tant qu’il est mis de côté.
- La page montre **parked** dans l’en-tête du jalon, et ses modifications
  disent qui l’a mis de côté et repris.

Un relais qui fait tourner un OAR plus ancien ignore une mise de côté, et
refuse un projet avec un jalon mis de côté qui déménage vers lui.

<a id="usage"></a>

### Consommation <kbd>Ajouté en 0.9.36</kbd>

La partie **Usage** montre les tokens et le coût des turns qu’ont exécutés les
sessions du projet : au total, par jalon, par tranche et par semaine sur les
huit dernières semaines.

- Un jalon est la somme de ses tranches. Un jalon ou une tranche n’apparaît
  que s’il a des turns comptés ; une semaine depuis le début du comptage
  apparaît même sans aucun.
- Les turns d’une session qui porte le projet mais aucune tranche comptent
  dans le total et sous **Without a slice** (Sans tranche), jamais dans un
  jalon ; de même pour les turns classés sous une tranche qui n’existe plus
  dans le projet.
- Sous les tableaux, la part de chaque relais. Un relais associé qui ne répond
  pas montre ses dernières valeurs connues avec leur heure, et un relais qui
  fait tourner un OAR plus ancien dit qu’il en faut un plus récent.
- Les coûts sur un abonnement, Claude et Grok, sont des estimations et le
  disent ; un coût Grok ne se distingue pas d’un coût sur une clé d’API. Les
  turns sans coût sont comptés, et c’est dit.
- Un turn réparti sur plusieurs tranches ou semaines compte une fois dans
  chaque ligne qu’il a touchée et une fois dans les totaux, si bien que les
  turns des lignes peuvent dépasser le total, alors que les tokens et le coût
  tombent juste.

Un turn compte là où il a tourné, sous le projet et la tranche que portait sa
session quand le relais a appris l’existence du turn ; déplacer la session
ensuite l’y laisse. Une semaine va du lundi au dimanche selon le jour du
relais lui-même. Le comptage commence avec OAR 0.9.36 : les turns antérieurs
ne sont pas comptés, et la page dit depuis quand. La page lit la consommation
à l’ouverture, sur **🔄** et à un changement du projet, pas à chaque
turn.

<a id="warnings"></a>

### Avertissements <kbd>Ajouté en 0.9.36</kbd>

L’en-tête de la page montre combien d’avertissements le projet a et ce que dit
chacun, avec la tranche concernée. Le relais les calcule chaque fois que le
projet est lu ; rien n’est enregistré. Un projet avertit quand :

- une tranche en cours n’a aucune activité pendant les jours d’inactivité du
  projet, 3 sauf réglage dans **Project settings** (Réglages du projet). L’activité est un changement de la
  tranche, une note ou un lien de la session qui l’a prise, et une réponse
  d’une session qui porte la tranche, ici ou sur un relais associé tel qu’il a
  répondu la dernière fois ; un turn en cours compte. Après la reprise d’un
  projet en pause, les jours comptent à partir de la reprise ;
- une tranche est implémentée et pas vérifiée depuis autant de jours ;
- le contrôle du commit d’une tranche vérifiée a échoué ou est encore en
  attente, seulement avec un dépôt. <kbd>Ajouté en 0.9.38</kbd> Encore en attente 2 heures
  après la vérification, il devient « commit check still pending »
  (`commit_pending`), et l’Inbox le liste, voir
  [Un contrôle de commit encore en attente](#commit-pending) ;
- un commit vérifié n’est plus sur la branche cible. La tranche reste vérifiée
  et compte toujours dans la progression ;
- une tranche en cours dépend d’une tranche ni vérifiée ni abandonnée ; une
  dépendance qui n’existe plus ne pose pas de problème ;
- <kbd>Ajouté en 0.9.38</kbd> une tranche vérifiée dépend d’une tranche, dans n’importe
  quel jalon, qui n’est pas vérifiée (`verified_before_dependency`) ; une
  tranche abandonnée compte, une qui n’existe plus non. L’avertissement part
  dès qu’elles sont vérifiées ou que la dépendance est retirée, et revient
  quand l’une d’elles est rouverte ;
- <kbd>Ajouté en 0.9.38</kbd> vous avez rouvert une tranche vérifiée et elle n’a été ni
  vérifiée ni abandonnée depuis (`reopened`). Son texte dit l’état actuel :
  « waits for a checker » quand elle est implémentée, « its work is not
  done » quand elle est en cours. Il est montré, pas signalé : les sessions
  qui ont travaillé sur la tranche ont eu leur propre message ;
- une session de ce relais exécute un turn pendant que le projet est en pause.
  Seules les sessions de ce relais sont vues, et seulement celles créées avant
  la pause ; les événements automatiques du relais et les prompts programmés
  ne comptent pas.

Un projet en pause ne montre que le dernier ; les autres reviennent dès qu’il
est de nouveau actif. Un projet terminé ne montre que ceux du commit
<kbd>Ajouté en 0.9.38</kbd> et les deux ci-dessus : une tranche rouverte y garde son
avertissement jusqu’à ce que vous la vérifiiez ou l’abandonniez, et une
tranche vérifiée avant sa dépendance le garde jusqu’à ce que la dépendance
soit vérifiée ou retirée. Un brouillon, un projet archivé ou en déménagement
n’en montre aucun.

Un commit vérifié dont le contrôle a répondu ok est contrôlé de nouveau
environ chaque jour pendant 30 jours, sur le relais de la session qui l’a
vérifié, dans le checkout de cette session tel qu’il a été récupéré la
dernière fois. Seul compte un commit dont on prouve qu’il n’est pas sur la
branche récupérée : quand le checkout a disparu, ou que la branche ou le
commit n’y est plus, rien n’est établi et aucun avertissement ne vient.

<a id="commit-pending"></a>

### Un contrôle de commit encore en attente <kbd>Ajouté en 0.9.38</kbd>

Quand le contrôle du commit d’une tranche vérifiée est encore en attente
2 heures après la vérification, l’Inbox montre une carte **Commit check ·
waits on you** (Contrôle du commit · vous attend) pour son projet : « Commit
check still pending on 2 verified slices », et chaque tranche par clé et
titre avec la raison de l’attente, la plus récente d’abord (au-delà de 20,
« and 3 more »). Elle arrive en 10 minutes environ et part d’elle-même dès
que chaque contrôle répond ok ou que la tranche n’est plus vérifiée ; rien ne
la ferme, et une tranche qui s’y ajoute la fait revenir. Par tranche :

- **Check again** lance le contrôle maintenant, comme sur la page du projet,
  et dit ce qu’il a répondu. Il est désactivé, avec la raison en dessous, une
  fois la semaine de nouveaux contrôles de la tranche terminée, quand le
  relais qui a contrôlé n’a pas de checkout du dépôt, ou quand aucun relais
  n’est désigné pour le contrôle.
- **Reopen** ouvre la page du projet sur la boîte de dialogue **Reopen** de
  cette tranche, en dépliant son jalon si besoin. Quand la tranche a changé
  entre-temps et ne montre pas **Reopen**, l’Inbox le dit. <kbd>Ajouté en 0.9.42</kbd> La
  page s’ouvre sur cette tranche, et non là où vous l’avez laissée, même
  quand aucune boîte de dialogue **Reopen** ne s’ouvre.

L’Inbox d’un relais associé montre la carte avec seulement les clés et les
titres des tranches et **Open there**.

<a id="group"></a>

### Un groupe de sessions et un projet

Le menu d’un groupe a **Attach to project…** (Rattacher à un projet…), pour un
projet de ce relais, et **Detach from …** (Détacher de …) pour chaque projet
auquel il est rattaché. Sous le nom d’un groupe rattaché, la barre latérale
montre alors la progression du projet par une fine barre, avec « +1 » quand il
est rattaché à plus d’un projet ; appuyer dessus ouvre la page du projet.
<kbd>Ajouté en 0.9.45</kbd> Les sessions du groupe apparaissent sous **Running now**
sur la page du projet.

<kbd>Ajouté en 0.9.45</kbd> **Un groupe et le projet d’un relais associé.** **Attach to
project…** propose aussi les projets des relais associés qui laissent ce
relais rattacher : les deux relais en 0.9.45 ou plus récent, associés dans
les deux sens, et ce relais réglé sur *Read and prompt* ou *Full* sur le
relais du projet. Le rattachement va au relais du projet, qui le vérifie à ce
moment-là : un relais non associé, hors ligne, sur un OAR plus ancien ou sans
ce groupe refuse, et rien n’est enregistré. Sous le nom du groupe, la barre
latérale affiche alors *on* et le nom de ce relais ; un appui ouvre ici la
page du projet, lue là-bas. **Detach from …** fonctionne de la même façon.

- Le relais du projet est informé du rattachement et le garde ; les sessions
  du groupe apparaissent sous **Running now** sur sa page, ici et là-bas,
  avec leur titre, leur état et leurs cartes, jamais le texte d’une carte.
- Un groupe supprimé quitte les projets auxquels il était rattaché, ici et
  sur les relais associés.
- Quand le relais du projet n’est plus associé, la ligne du groupe est
  estompée et dit *its relay is not paired* ; elle n’ouvre plus la page et
  n’a plus de détachement. Elle disparaît 30 jours plus tard.
- Un projet qui déménage vers un autre relais emmène ses groupes rattachés.

<a id="settings"></a>

## Réglages

<kbd>Ajouté en 0.9.42</kbd> **⚙** dans la barre épinglée ouvre **Project settings** dans
une boîte de dialogue, pour un projet de ce relais. **✕**, Esc ou un appui en
dehors la ferment, et une actualisation derrière garde ce que vous avez
saisi. Avant 0.9.42, **Settings** (Réglages) était une section dépliable sous
l’en-tête de la page, avec le même formulaire : nom, objectif, clé, état, URL du dépôt et
branche, et au bout de combien de jours sans changement il est considéré
comme inactif. Les états sont **Active** (Actif), **Paused** (En pause) avec
une date et une note facultatives, et **Done** (Terminé).

- **Save** (Enregistrer) n’envoie que ce que vous avez changé. Si le projet a
  changé entre-temps, la page montre les nouvelles valeurs et vous demande de
  refaire votre changement.
- Un nom d’utilisateur ou un mot de passe dans l’URL du dépôt n’est pas
  conservé.
- <kbd>Ajouté en 0.9.38</kbd> Une URL de dépôt ou une branche avec un caractère de contrôle
  invisible ou bidirectionnel, comme une espace sans chasse, une marque de
  direction, un trait d’union conditionnel ou un caractère de contrôle, est
  refusée, tout comme une branche avec une espace quelconque, parce que la
  carte de l’Inbox ne peut pas les montrer telles qu’elles sont. Une ligne
  enregistrée sous 0.9.37 reste telle quelle jusqu’à ce que vous
  l’enregistriez de nouveau.
- Un nouveau dépôt ou une nouvelle branche retire les cartes Verify qui vous
  attendent, puisque leurs contrôles de commit ont été faits sur l’ancien ; la
  page demande d’abord.
- **Standing rules** (Règles permanentes) <kbd>Ajouté en 0.9.36</kbd> : voir
  [Règles permanentes](#rules).
- **Archive** (Archiver) demande d’abord et met le projet en lecture seule ; la
  page d’un projet archivé ne montre que **Unarchive** (Désarchiver). La page
  d’un brouillon n’a pas de réglages.

<a id="repo-proposal"></a>

### Proposer le dépôt <kbd>Ajouté en 0.9.38</kbd>

Un agent peut proposer le dépôt du projet : une URL complète ou
`user@host:path`, et la branche. La proposition est enregistrée mais pas
utilisée : les contrôles de commit n’utilisent que la ligne que vous avez
confirmée. Une proposition attend par projet, la plus récente.

- **Sur la page du projet**, elle apparaît comme **Proposed by …** (Proposé
  par …) avec **Confirm** (Confirmer), **Edit** (Modifier) et **Dismiss**
  (Ignorer), et l’Inbox du relais qui tient le projet a une carte
  **Repository · waits on you** (Dépôt · vous attend). L’URL est montrée en
  texte, jamais comme lien.
- **Vous seul en décidez**, connecté sur ce relais : aucun agent, aucune CLI
  ni aucun relais associé ne le peut. Une confirmation est un changement de
  dépôt comme un enregistrement dans les réglages : les cartes Verify qui
  attendent sur l’ancienne ligne sont retirées. Quand la ligne confirmée a
  changé depuis que la carte a été dessinée, votre réponse est refusée et la
  carte est redessinée.
- **Une ligne proposée de nouveau après une confirmation** attend une
  nouvelle confirmation.
- **Ce qui est gardé.** Une URL proposée perd son nom d’utilisateur, son mot
  de passe, sa requête et son fragment ; une ligne `user@host:path` garde son
  utilisateur, le login SSH, et ne perd qu’un mot de passe. Les mêmes
  caractères sont refusés que dans les réglages.

Un agent qui crée un projet depuis un checkout git passe son origin et sa
branche actuelle, pour que vous les confirmiez d’un clic. Un agent qui crée
un projet sans dépôt reçoit l’avertissement « no repository proposed », avec
l’origin et la branche de son checkout comme suggestion.

<a id="rules"></a>

## Règles permanentes <kbd>Ajouté en 0.9.36</kbd>

**Standing rules**, dans les réglages d’un projet, est une zone pour les
règles que reçoit chaque session du projet, jusqu’à 4 000 caractères. Le
compteur dessous montre la longueur pendant la saisie ; un lecteur d’écran ne
l’entend qu’à partir de 3 600 caractères et à la limite. Si le projet a
changé pendant la saisie, la page garde votre texte dans la zone et le dit ;
**Save** le met à la place des règles enregistrées entre-temps.

- **Une fois par session.** Chaque session du projet reçoit les règles une
  fois, dans son premier prompt ou le premier après qu’elle a été réglée sur ce
  projet, après la note qui nomme son projet et sa tranche, citées comme vos
  propres mots. Cela vaut pour tous les fournisseurs, Claude Cloud compris.
  Les caractères qui ne s’affichent jamais sont retirés.
- **Une nouvelle session du fournisseur** les reçoit de nouveau : une session
  neuve après une reprise échouée, et la session qu’OAR poursuit après un
  compactage. Un compactage que la CLI fait dans sa propre session, chez
  n’importe quel fournisseur, peut les perdre.
- **Des règles modifiées** n’atteignent pas une session déjà en cours ; elle
  lit les règles actuelles avec `read_project`. Une session Claude Cloud ne
  peut pas les relire.
- **Le projet d’un relais associé.** Une session là-bas reçoit les règles
  d’une copie des règles de ce relais, lue quand ce relais a répondu la
  dernière fois et relue en arrière-plan quand elle a plus d’une minute.

Les agents ne peuvent pas changer les règles.

<a id="propose-rule"></a>

### Une règle proposée par un agent

Un agent peut proposer une règle, aussi pour le projet d’un relais associé.
Elle vous attend comme carte **Rule · waits on you** (Règle · vous attend)
dans l’Inbox du relais qui tient le projet, avec le projet, la règle en texte
brut et la session qui l’a proposée :

- **Add** (Ajouter) ajoute la règle sur une ligne à elle à la fin des règles ;
- **Edit and add** (Modifier et ajouter) ouvre une zone avec la règle, pour la
  changer d’abord ; **Cancel** (Annuler) la ferme ;
- **Dismiss** (Ignorer) laisse les règles telles quelles.

Rien ne change avant votre réponse, et chaque réponse est gardée dans les
modifications du projet. Une règle qui ferait dépasser 4 000 caractères aux
règles est refusée, et la carte reste. Au plus 10 propositions attendent par
projet et 3 par session ; l’agent l’apprend quand c’est plein. L’Inbox d’un
relais associé ne montre pas la carte, et vous seul, connecté sur ce relais,
pouvez y répondre.

<a id="import"></a>

## Importer un projet <kbd>Ajouté en 0.9.36</kbd>

**Import a project**, dans la barre d’outils de la vue des projets, ouvre New
Chat (Nouveau chat) pour un import : la clé et le nom du projet, son dossier
sur ce relais, le fournisseur et le modèle, et en option l’URL et la branche
de son dépôt. **Start import** (Lancer l’import) crée le projet comme
brouillon et une session dont le titre porte la clé, comme « Project import:
walnut », et dont le premier message est le prompt d’import.

- **Il ne fait que lire.** La session tourne en mode agent, et aucun agent ne
  peut changer son mode. Son agent lit le dossier, rien en dehors, et
  l’historique du dépôt par une courte liste de commandes git en lecture
  seule, une à la fois. Il ne change aucun fichier, et n’écrit que les jalons
  et tranches du brouillon, sans carte. Il ne vous questionne que par sa carte
  de question.
- **Un sous-dossier d’un dépôt.** Quand le dossier est un sous-dossier de son
  dépôt git, l’agent ne lit que ce dossier, aujourd’hui et dans son
  historique : git ne lui montre que les commits qui changent le dossier, et de
  chacun que la partie du dossier. Du reste du dépôt, il ne voit que les noms
  de ses branches et tags, le commit vers lequel pointe chacun, quel commit
  vient avant quel autre, et les auteurs des commits du dossier.
- **Les états arrivent comme déclarés.** Une tranche qu’il dit vérifiée ne
  reste vérifiée que si le contrôle de commit de ce relais répond ok ; sinon
  elle arrive comme implémentée, avec la note « claimed verified; not
  confirmed ».
- **Fournisseurs.** Un import tourne sur Copilot, OpenAI ou Claude SDK. Sur
  Copilot et OpenAI, la session n’a pas de shell : elle ne lit que les fichiers
  du dossier, et de l’historique que ce qu’ils nomment, et ne publie pas de
  carte de plan. La facturation d’un import Claude ne peut pas passer à la clé
  d’API tant que son brouillon n’est pas confirmé ou abandonné.
- **Il a besoin de `relay_tool`** pour la session de l’import, que les
  sessions d’agents soient activées ou non. <kbd>Ajouté en 0.9.47</kbd> Quand
  **⚙️ Settings → Tools** (Réglages → Outils) le désactive pour le
  fournisseur (les sessions OpenAI suivent la colonne Global), l’import est
  refusé, et le refus nomme la colonne à changer.

**La carte de l’import.** L’Inbox montre une carte par import avec les
comptes du brouillon, comme « Import of walnut: 2 milestones, 5 slices (1
verified, 4 planned) », et **Open** (Ouvrir), **Open the session** (Ouvrir
la session), **Confirm** (Confirmer) et **Discard** (Abandonner). Une ligne
dit où en est l’import : il travaille encore, pose une question, ou s’est
arrêté avant de remettre le brouillon ; la page du brouillon dit la même
chose. La carte change dès qu’un turn de l’import se termine, sans
rechargement.

- **Confirm** n’apparaît qu’une fois que l’agent a remis le brouillon. Il
  rend le projet actif.
- **Discard** demande d’abord et supprime le brouillon.
- Si vous lui dites de continuer après la remise du brouillon, l’import
  travaille de nouveau, et **Confirm** attend qu’il remette de nouveau le
  brouillon. Une question que vous lui posez, ou vos propres modifications du
  brouillon, ne reprennent pas la remise.
- Après **Confirm** ou **Discard**, le titre de la session reçoit
  « · confirmed » ou « · discarded », son agent perd les droits de l’import,
  et la carte propose **Archive the import session** (Archiver la session
  d’import).

L’Inbox d’un relais associé ne montre pas la carte.

<a id="paused"></a>

## Un projet en pause

La nouvelle session d’un agent sur un projet en pause attend votre accord :
une carte sur le turn de l’agent, **Allow** (Autoriser) ou **Deny**
(Refuser), avec une ligne de plus qui nomme la clé du projet et la date
jusqu’à laquelle il est en pause. **Allow** démarre cette seule session ;
**Deny** la refuse, et rien n’est créé. Il n’y a pas de **Always allow**
(Toujours autoriser) pour cela, et l’Inbox liste la carte comme toute autre
carte d’une nouvelle session.

Votre propre New Chat, une session qui continue après un compactage, un
redémarrage ou un recyclage, et le déplacement d’une session vers le projet
n’attendent pas. Un agent qui travaille déjà sur le projet n’est pas arrêté,
et les écritures sur un projet en pause sont acceptées comme avant. La pause
est une retenue que vous posez pour vos agents, pas une frontière de
sécurité : un relais associé auquel vous avez donné *Full* (Accès complet)
peut quand même y démarrer des sessions.

<a id="move"></a>

## Déplacer un projet vers un relais associé

Un projet peut déménager vers un relais associé, à votre seule demande. Il
part en entier, en une étape : jalons, tranches, liens, historique et
vérifications. <kbd>Ajouté en 0.9.44</kbd> Seul le relais d’attache lance un déménagement,
par son propriétaire : le relais qui garde le projet.

1. Ouvrez la page du projet, puis **⚙** pour **Project settings**, puis
   **Home relay** (Relais d’attache) et **Move to another relay…** (Déplacer vers un autre
   relais…). Il interroge les relais associés, liste ceux qui peuvent
   accueillir le projet et dit pourquoi les autres ne le peuvent pas : pas de
   réponse, un OAR plus ancien, ce relais absent de leur liste, ou une
   identité changée à confirmer sous **Remote relays** (Relais distants).
2. **Move** (Déplacer) demande d’abord.

Pendant le déménagement, la page dit vers où et depuis quand, et le projet
est en lecture seule ici. <kbd>Ajouté en 0.9.42</kbd> Elle le dit sous son en-tête, avec
**Resolve now** (Régler maintenant) et **Cancel move** (Annuler le
déménagement), et le **⚙** porte un point ; avant, la section des réglages le
disait. Les agents continuent de le lire. <kbd>Ajouté en 0.9.44</kbd> Leurs écritures sont
refusées avec `PROJECT_MOVING` jusqu’à ce que le déménagement soit réglé, et
rien n’attend ; avant, une mise à jour de tranche attendait et arrivait une
fois là où le projet finissait.
<kbd>Ajouté en 0.9.36</kbd> Tant que le propriétaire de l’autre relais ne l’a pas
accepté, la page le dit. Quand l’autre relais n’a pas répondu depuis une
heure, la page dit pourquoi elle attend.

- **Resolve now** demande à l’autre relais ce qu’il est
  advenu du déménagement : s’il a pris le projet, ce relais vous y envoie ; si
  son propriétaire l’a refusé ou s’il ne l’a jamais reçu, le déménagement est
  annulé et le projet reste ici, et le motif d’un refus apparaît dans les
  modifications ; s’il ne peut pas encore être interrogé, le projet reste en
  déménagement.
- **Cancel move** <kbd>Ajouté en 0.9.36</kbd> retire le
  déménagement de l’Inbox de l’autre relais et garde le projet ici.
- <kbd>Ajouté en 0.9.44</kbd> **Seule la réponse de l’autre relais met fin à un
  déménagement**, jamais ce relais seul. Tant que ce relais ne peut pas être
  interrogé, parce qu’il n’est plus associé à celui-ci ou fait tourner un OAR
  sans déménagements, tant qu’il ne répond pas, et aussi une fois que son
  propriétaire a appuyé sur **Accept** (Accepter), le projet reste en
  déménagement : ce relais peut détenir le projet, et un projet a un seul
  relais d’attache. La page dit pourquoi elle attend et ce qui y met fin :
  associer de nouveau les relais, mettre à jour ce relais, ou attendre sa
  réponse, puis **Resolve now** ou **Cancel move**. Avant 0.9.44, **Cancel
  move** pouvait mettre fin au déménagement ici seul, ce qui laissait le
  projet sur les deux relais quand l’autre l’avait pris.

Ensuite, l’ancien relais pointe vers le nouveau. Les sessions qui travaillent
sur le projet le suivent là-bas, avec les cartes qu’elles ont classées sous
lui. Les agents qui surveillaient le projet reçoivent un dernier message qui
nomme le nouveau relais. Quand l’autre relais refuse le projet, ou ne peut pas
être joint au début du déménagement, le projet reste où il était. Un
déménagement fait au plus 16 MiB.

<a id="accept"></a>

### Un projet qui déménage ici <kbd>Ajouté en 0.9.36</kbd>

Quand un relais associé fait déménager l’un de ses projets vers ce relais,
votre Inbox montre une carte **Move · waits on you** (Déménagement · vous
attend) : le nom et la clé du projet, le relais d’où il vient, un champ pour
un motif, **Accept** et **Refuse** (Refuser). Rien n’arrive avant que vous
acceptiez.

- **Accept** prend le projet ici, avec tout son historique, dès que l’autre
  relais confirme que le déménagement est encore ouvert. Quand ce relais ne
  peut pas être interrogé, ou n’accepte pas en ce moment les demandes des
  relais associés, **Accept** dit lequel des deux, et la carte reste.
- <kbd>Ajouté en 0.9.44</kbd> **Un relais sans le contrôle du déménagement.** Quand le
  relais d’où vient le projet n’accepte pas ce contrôle, **Accept** n’importe
  le projet que si l’identité de ce relais montre un OAR antérieur au
  contrôle. Quand il ne répond pas, la carte reste et rien ne bouge, si bien
  qu’un projet ne quitte jamais un relais d’attache absent.
- **Refuse** demande d’abord, laisse le projet sur l’autre relais et lui envoie
  votre motif, si vous en avez donné un, que ce relais montre dans
  l’historique du projet.
- Un déménagement que l’autre relais retire quitte l’Inbox de lui-même.

Le même déménagement envoyé deux fois fait une seule carte ; un déménagement
plus récent du même projet depuis le même relais remplace l’ancienne carte. Un
relais garde au plus 10 de ces cartes par relais associé ; au-delà, il refuse
un nouveau déménagement, et le relais d’où il vient dit pourquoi. Un relais
associé qui fait tourner un OAR plus ancien prend un projet tout de suite,
sans carte, comme avant ; la liste des relais vers lesquels déménager le dit.

<a id="agents"></a>

## Ce que les agents peuvent faire d’eux-mêmes

Avec `relay_tool`, un agent liste et lit les projets, choisit la prochaine
tranche prête et fait avancer les tranches dans le plan : planifiée, prête,
en cours, implémentée et vérifiée. Ces étapes ne demandent aucun réglage et
n’affichent pas de carte d’approbation, même en mode ask ou plan. Les
brouillons restent hors de la vue d’un agent et les projets archivés hors de
sa liste. Chaque écriture compte dans la limite d’écritures de l’agent et
apparaît dans l’activité du relais comme les autres écritures d’agents.

- **Vérifier.** Une session ne peut pas vérifier une tranche qu’elle a
  implémentée, pas plus qu’une session démarrée par la session qui l’a
  implémentée, ou une autre plus bas dans cette lignée. Dans un projet avec un
  dépôt, vérifier demande le commit, et le relais le contrôle dans le checkout
  propre de la session qui vérifie, tel qu’il a été récupéré la dernière
  fois ; le contrôle ne prouve pas que le dépôt distant a le commit.
  <kbd>Ajouté en 0.9.38</kbd> Le commit doit être son id complet : un hash court est
  refusé, en nommant `git rev-parse` pour obtenir l’id complet, de même qu’un
  id de pleine longueur qui finit par 12 zéros ou plus.
- **Un contrôle qui n’a pas encore pu répondre**, parce que la session qui
  vérifie n’avait pas de checkout ou n’avait pas encore récupéré la branche,
  laisse la tranche vérifiée avec le contrôle en attente. Le relais de la
  session qui vérifie le relance dans le même checkout toutes les heures,
  pendant une semaine comptée depuis que le relais du projet a pris la
  vérification, et le projet montre le premier vrai résultat. Un échec garde
  la tranche vérifiée mais ne la compte plus dans la progression.
  <kbd>Ajouté en 0.9.38</kbd> Un agent peut faire contrôler tout de suite un commit en
  attente : après un fetch dans un checkout du dépôt, il envoie de nouveau
  `verified` sur la tranche. Seul un ok est enregistré ; tout autre résultat
  répond inchangé avec une note sur la raison, jamais par un refus.
- **Vérifier avant les dépendances.** <kbd>Ajouté en 0.9.38</kbd> Une tranche dont les
  dépendances ne sont pas toutes vérifiées peut quand même être vérifiée ; la
  réponse nomme les dépendances ouvertes, et la tranche reçoit
  l’avertissement `verified_before_dependency`.
- **Une tranche qu’une autre session réserve.** <kbd>Ajouté en 0.9.44</kbd> Un agent ne
  peut pas réserver une tranche en cours sous une autre session : il est
  refusé avec 409 `PROJECT_CLAIMED`, qui nomme celle qui la tient. Vous pouvez
  rendre une telle tranche prête avec
  [**Release claim…**](#release-claim).
- **Écrire avec la version lue.** <kbd>Ajouté en 0.9.44</kbd> Un agent peut passer la
  version qu’il a lue avec un changement d’état, un remplacement des notes, un
  déplacement ou un renommage. Quand la tranche, le jalon ou le projet a
  changé depuis, rien n’est écrit, et l’agent reçoit qui l’a changé et quand,
  avec la tranche telle qu’elle est maintenant pour une écriture de tranche, en
  409 `PROJECT_CONFLICT`. Voir la
  [référence](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#projects).
- **Proposer le dépôt.** <kbd>Ajouté en 0.9.38</kbd> Un agent propose le dépôt du projet
  avec `update_project` ; c’est vous qui le confirmez. Voir
  [Proposer le dépôt](#repo-proposal).
- **Le premier prompt d’une session.** Une session qui travaille sur un projet
  reçoit une courte note avec son premier prompt, pour le modèle seulement :
  le projet, le jalon, la tranche et son état, et le relais du projet. Elle
  n’est pas enregistrée, si bien que la conversation montre le prompt tel que
  vous l’avez écrit. <kbd>Ajouté en 0.9.36</kbd> Une session dont le worker prend les
  prompts par sa propre connexion reçoit aussi la note, et les
  [règles permanentes](#rules) du projet la suivent.
- **Avertissements et consommation.** <kbd>Ajouté en 0.9.36</kbd> Les agents voient les
  avertissements du projet et la consommation de cette semaine et de la
  précédente dans `read_project`.
- **Déplacer une tranche.** <kbd>Ajouté en 0.9.37</kbd> Un agent déplace une tranche vers
  un autre jalon avec `update_project`, avec votre accord (voir
  [Ce qui demande votre accord](#rights)). Un déplacement entre jalons compte
  comme un changement de la tranche ; un déplacement dans son jalon ne change
  que l’ordre. L’historique garde une ligne par déplacement, sous le jalon où
  la tranche est allée.
- **Les cartes classées sous leur tranche.** Les demandes, questions et
  cartes de plan qu’une session crée pendant qu’elle travaille sur un projet
  sont classées sous cette tranche à leur création, et y restent quand la
  session passe à autre chose.
- **Marquer une tranche merged.** <kbd>Ajouté en 0.9.40</kbd> Une session marque merged
  une tranche implémentée ou vérifiée, avec le droit de planifier ; voir
  [La marque merged](#merged).
- **Une question comme ébauche de plan.** <kbd>Ajouté en 0.9.40</kbd> Un agent qui a le
  droit de planifier peut classer sa propre demande comme tranche planifiée du
  premier jalon mis de côté du projet, avec la clé `ps-NNNN`. Voir
  [Ébauches de plan](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#stubs).
- **Un gros projet lu en bref.** <kbd>Ajouté en 0.9.40</kbd> `read_project` avec
  `view: "compact"` donne par jalon sa clé, son titre, son état et le compte
  de ses tranches, et par tranche sa clé, son titre, son état, la session qui
  l’a prise et les types de ses avertissements. Une réponse complète de plus
  de 100 000 caractères le dit tout en haut et nomme la vue compacte.
  <kbd>Ajouté en 0.9.46</kbd> La vue compacte montre la version de chaque tranche, et
  `read_project` avec `slice` lit cette seule tranche en entier (sa version,
  ses notes, ses liens, ses dépendances avec leur état, la session qui l’a
  prise et ses avertissements), avec l’en-tête du projet et le jalon de la
  tranche.
- **Ajouter aux notes d’une tranche.** <kbd>Ajouté en 0.9.40</kbd> Un agent ajoute un
  paragraphe daté, signé de sa session, à la fin des notes d’une tranche. Cela
  ne demande aucun droit, les ajouts de deux agents arrivent tous les deux, et
  un ajout qui ferait passer les notes au-delà de 20 000 caractères est refusé
  avec la place qui reste.
- **Renommer un jalon.** <kbd>Ajouté en 0.9.40</kbd> Un agent change la clé, le titre ou
  l’objectif d’un jalon avec le droit de planifier ; un jalon clos garde sa
  clé.
- **Corriger un commit implémenté.** <kbd>Ajouté en 0.9.40</kbd> Quand la session qui a
  marqué une tranche implémentée n’est plus là, une autre session qui a le
  droit de planifier renvoie le commit avec une note qui dit pourquoi. La
  tranche reste celle de son implémenteur, l’enregistrement nomme qui l’a
  corrigée, et l’historique garde le commit et la branche d’avant et d’après.
  Une session qui a corrigé une tranche ne peut pas la vérifier, même après
  que vous l’avez rouverte ; vous le pouvez. Une tranche vérifiée n’est pas
  changée ainsi.

<a id="owner-verifies"></a>

## Les tranches que vous vérifiez vous-même

Sur une tranche marquée « owner verifies », le « verified » d’un agent ne
vérifie rien : il dépose une carte **Verify · waits on you** (Vérifier · vous
attend) dans votre Inbox, sur le relais qui tient le projet. La carte montre
le projet, la tranche, la session qui demande, et la note, le commit et le
contrôle du commit de l’agent en texte brut, jamais en mise en forme ni en
liens.

- **Verify** marque la tranche comme vérifiée par vous, avec la session comme
  celle qui l’a proposée.
- **Reject** demande une note qui dit pourquoi et renvoie la tranche en cours.

Vous seul pouvez y répondre : ni les agents, ni le token de la CLI `oar`, ni
les relais associés. L’agent qui a demandé apprend votre décision quand il
tourne sur ce relais. Tant qu’une carte attend, la tranche ne peut pas être
marquée vérifiée une deuxième fois. Si la tranche est rouverte ou abandonnée
entre-temps, la carte disparaît. Si la tranche a changé après que la carte a
été dessinée, <kbd>Ajouté en 0.9.37</kbd> y compris par un déplacement vers un autre jalon,
votre réponse est refusée et la carte est redessinée avec l’état actuel. La
Inbox d’un relais associé montre la carte en lecture seule, avec
**Open there**.

<a id="rights"></a>

## Ce qui demande votre accord

Trois droits des agents se trouvent à côté de **Create session groups**
(Créer des groupes de sessions) dans **⚙️ Settings → Relays → Agent sessions** :

| Droit | Ce qu’il couvre |
|---|---|
| **Create projects** (Créer des projets) | créer un projet |
| **Plan milestones and slices** (Planifier jalons et tranches) | changer le nom ou l’objectif d’un projet, ajouter ou réordonner des jalons et des tranches, <kbd>Ajouté en 0.9.37</kbd> déplacer une tranche vers un autre jalon, abandonner une tranche, en reprendre une abandonnée, changer les notes d’une tranche ; <kbd>Ajouté en 0.9.40</kbd> renommer un jalon, marquer une tranche merged, classer une question comme ébauche de plan, corriger le commit implémenté d’une tranche quand son implémenteur n’est plus là ; <kbd>Ajouté en 0.9.45</kbd> lier un [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#project) à un projet |
| **Close, park and unpark milestones** (Clore, mettre de côté et reprendre des jalons) | clore un jalon, et <kbd>Ajouté en 0.9.36</kbd> en mettre un de côté et le reprendre ; <kbd>Ajouté en 0.9.37</kbd> avec le droit de planifier, déplacer une tranche d’un jalon ouvert vers un jalon mis de côté, puisque la tranche ne compte alors plus nulle part |

<kbd>Ajouté en 0.9.44</kbd> Un agent d’un relais associé ne clôt jamais un jalon et ne
change jamais le nom ou l’objectif d’un projet gardé ici, quels que soient les
droits que son relais lui a accordés : il est refusé avec
`PROJECT_OWNER_ONLY`. Voir
[Les projets d’un relais associé](#paired).

Chacun est sur **Ask** (Demander) ou **Always allow**, comme
[Create session groups](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups). **Ask**
affiche une carte sur le turn de l’agent avec **Allow once** (Autoriser une
fois), **Allow for this session** (Autoriser pour cette session),
**Always allow** et **No** (Non). Un appel qui demande plusieurs droits les
demande l’un après l’autre avant que rien ne soit écrit ; le premier **No**
y met fin, et rien n’est changé. Sans votre accord, rien n’est écrit. Voir
[Réglages](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays).

**Ce qui reste à vous.** Les agents ne peuvent pas changer ces droits, mettre
en pause, archiver, déplacer ou supprimer un projet, changer son dépôt ou ses
règles permanentes, confirmer un brouillon, ni rouvrir une tranche vérifiée.
<kbd>Ajouté en 0.9.38</kbd> Ils peuvent proposer un dépôt ; vous seul le confirmez.
<kbd>Ajouté en 0.9.40</kbd> Le plancher des stubs du projet (`stubFloor`) n’est qu’à vous
aussi ; la page n’a pas de champ pour lui, vous le réglez avec
`PATCH /api/projects/:id`. <kbd>Ajouté en 0.9.41</kbd> Il ne prend qu’un nombre JSON entier
à partir de 0 : `true`, `"12"` ou `""` sont refusés, comme `-1` et `1.5`
l’étaient déjà, et `null` le remet à 0.

<a id="paired"></a>

## Les projets d’un relais associé

Les mêmes actions fonctionnent sur les projets d’un relais associé. Le relais
qui tient un projet le lit, décide et écrit ; le relais appelant n’en garde
jamais de copie. <kbd>Ajouté en 0.9.44</kbd> Ce relais est l’unique relais d’attache du
projet, et une écriture venue d’un autre relais va là-bas ou nulle part.

- **Une mention les ouvre.** Les projets d’un relais associé sont ouverts à
  une session dès que vous y mentionnez ce relais (`@name`). Une session qui
  travaille sur un projet d’un relais associé atteint ce projet sans mention,
  mais pas un autre projet là-bas.
- **Le niveau de l’association s’applique d’abord :** *Read only* (Lecture
  seule) suffit pour lire, *Read and prompt* (Lecture et prompts) pour mettre
  à jour des tranches et proposer des règles, *Full* pour changer le projet
  lui-même. Un relais associé réglé sur *Read only* laisse les agents de ce
  relais lire ses projets, pas les changer.
- **Le niveau du relais d’attache compte aussi.** <kbd>Ajouté en 0.9.45</kbd> Le relais qui
  garde un projet limite les appels de projet d’un relais associé à son
  propre niveau **Agents may** (Les agents peuvent) pour ce relais, quoi
  qu’autorise le relais appelant : les lectures (`list_projects`,
  `read_project`, `next_slice`, l’activité et les vérifications de commit
  d’un projet, l’origine d’une session) demandent *Read only* ;
  `update_slice`, `propose_rule` et le résultat de la vérification d’un
  commit demandent *Read and prompt* ; `update_project` demande *Full*.
  Déménager un projet, libérer des réservations et rattacher un groupe ne
  concernent que les réservations, déménagements, projets et groupes du
  relais appelant lui-même, et ne demandent aucun niveau. En dessous du
  niveau, la réponse est `REMOTE_RELAY_FORBIDDEN`, qui nomme la permission et
  le niveau nécessaire, et rien n’est lu ni changé. Une association réglée
  sur *Read only* ou *Read and prompt* sur le relais du projet refuse donc
  désormais des changements de projet que 0.9.44 laissait passer.
- **Deux étapes restent à vous.** <kbd>Ajouté en 0.9.44</kbd> Un agent d’un relais associé
  ne clôt jamais un jalon et ne change jamais le nom ou l’objectif du projet
  sur le relais qui le tient, quels que soient les droits que son relais lui a
  accordés. L’appel est refusé avec 403 `PROJECT_OWNER_ONLY` avant qu’une
  carte ne s’affiche ou que quoi que ce soit ne soit envoyé, et rien ne
  change. Il peut toujours proposer un dépôt, que vous confirmez, créer un
  projet avec le droit de créer, et mettre de côté et reprendre des jalons et
  déplacer une tranche vers un jalon mis de côté avec le droit de clore,
  mettre de côté et reprendre. Les agents du relais même du projet gardent ces
  deux étapes avec leurs droits, et vous clôturez et renommez sur la page du
  projet de ce relais (**Open there**).
- **Quand l’autre relais ne répond pas**, <kbd>Ajouté en 0.9.44</kbd> une écriture échoue
  aussitôt avec 503 `PROJECT_HOME_OFFLINE`, qui nomme le relais et quand il a
  été vu pour la dernière fois, et rien n’est envoyé, changé ni gardé sur ce
  relais. Les lectures échouent de la même façon : aucune copie n’est servie
  comme actuelle. Une écriture envoyée qui n’a pas reçu de réponse est
  peut-être déjà appliquée là-bas : l’agent apprend que son résultat est
  inconnu, et lit le projet avant d’écrire de nouveau. Avant 0.9.44, une mise
  à jour de tranche qui ne demandait pas votre accord attendait sur ce relais
  et était livrée quand ce relais revenait.
- **Les mises à jour qu’un OAR plus ancien a mises en file** <kbd>Ajouté en 0.9.44</kbd>
  sur ce relais sont toujours livrées, une fois chacune et dans l’ordre, et
  une nouvelle écriture sur ce projet est refusée tant qu’elles ne sont pas
  toutes parties. Une mise à jour refusée là-bas, ou qui attend encore après
  14 jours, est signalée une fois à la session qui l’a faite, si elle est
  encore ouverte.
- **Ce que l’autre relais apprend.** Pour sa page de projet, le relais qui
  tient un projet peut demander quelles sessions d’ici le portent : le titre
  de chacune, si elle travaille ou est inactive et quand elle a été active
  pour la dernière fois, et les types de cartes qu’elle attend avec leur
  tranche et leur âge ; jamais le texte d’une carte. <kbd>Ajouté en 0.9.36</kbd> S’y
  ajoutent les tokens et le coût des turns que ces sessions ont exécutés sous
  le projet, en comptes par tranche, semaine et fournisseur, sans session,
  turn ni texte. Avec les appels des relais associés coupés, on ne lui dit
  rien.
- **Une session sur un relais associé, un projet ici.** <kbd>Ajouté en 0.9.40</kbd> Un
  agent lie une session sur un relais associé à un projet que ce relais garde
  avec `project_relay: "this"`, pour une session que sa conversation a
  démarrée là-bas ; le relais associé n’accepte ce lien que du relais même du
  projet. Les propres sessions d’un relais associé sont liées depuis ce
  relais. Une fois liée, les turns de la session comptent dans la
  consommation du projet, et ses tranches montrent la session. Ses contrôles
  de commit tournent sur son propre relais, dans son dossier : un dossier qui
  n’est pas un checkout du dépôt donne un contrôle en attente, et la réponse
  en nomme la cause (`no_checkout`, `not_a_repo`).

Un relais associé qui fait encore tourner 0.9.34 n’a pas de projets. Sa ligne
dans **Projects** indique *unavailable (OAR too old)*, et les actions de
projet d’un agent sur lui sont refusées. <kbd>Ajouté en 0.9.36</kbd> Un relais associé qui
fait encore tourner 0.9.35 prend tout de suite un projet qui déménage vers
lui, sans **Accept** ; il ignore une mise de côté, et refuse un projet avec un
jalon mis de côté qui déménage vers lui. <kbd>Ajouté en 0.9.37</kbd> Un relais associé
sur un OAR plus ancien qui garde un projet refuse le déplacement d’une tranche
par un agent, avec « the home relay is older: slices.move was not applied » ;
les autres changements du même appel y sont faits.
<kbd>Ajouté en 0.9.38</kbd> Un relais associé sur un OAR plus ancien qui garde un projet
n’accepte pas de proposition de dépôt : l’appel reçoit la réponse « the home
relay is older: the repository proposal was not applied », et ses autres
changements y sont faits. Une session sur un relais associé qui fait encore
tourner 0.9.37 n’est pas prévenue quand vous rouvrez une tranche sur laquelle
elle a travaillé.
<kbd>Ajouté en 0.9.40</kbd> Un relais associé qui fait encore tourner 0.9.39 et garde un
projet n’accepte ni renommage de jalon, ni note ajoutée, ni marque merged :
l’appel répond que le relais d’attache est plus ancien et que cela n’a pas été
appliqué, et ses autres changements y sont faits. Une lecture compacte de son
projet revient compacte quand même, faite par ce relais à partir de la
réponse complète de l’autre. Une session sur lui n’est pas liée à un projet
de ce relais avec `project_relay: "this"` ; liez-la depuis ce relais-là.
<kbd>Ajouté en 0.9.44</kbd> Une écriture avec une `version` vers un relais associé qui
tourne en 0.9.43 ou plus ancien est refusée ici avec 409
`PROJECT_HOME_OUTDATED`, puisque ce relais ne peut pas la contrôler, et rien
n’est envoyé : omettez la version ou mettez à jour ce relais.

<a id="remote-page"></a>

### Le projet d’un relais associé ici <kbd>Ajouté en 0.9.45</kbd>

Le projet d’un relais associé s’ouvre sur sa page dans les projets de ce
relais, lu depuis son relais d’attache, celui qui le tient. Il faut que ce
relais soit en 0.9.45 ou plus récent ; pour un plus ancien, la ligne garde
**Open there**. Un lien avec `?project=<id>&relay=<relay id>` ouvre une telle
page.

- **Les mêmes contrôles qu’au relais d’attache.** Vous filtrez, réordonnez,
  ajoutez et modifiez jalons et tranches, déplacez une tranche, mettez de
  côté et reprenez un jalon, validez et rejetez, répondez à une règle
  proposée, relancez la vérification d’un commit et rattachez ou détachez un
  groupe, comme sur la page propre du relais d’attache. Chaque changement va
  au relais d’attache avec la version que vous avez vue, et c’est lui qui
  décide ; un changement fait là-bas entre-temps est refusé comme sur sa
  propre page. Ce que le relais d’attache ne permet pas n’est pas affiché :
  avec ce relais réglé sur *Read only* là-bas, ou ajouté dans un seul sens,
  la page est en lecture seule.
- **Ce qui reste au relais d’attache.** Les réglages du projet et la clôture
  d’un jalon se font sur la page du relais d’attache : **Do this on** (Le
  faire sur …) suivi de son nom l’ouvre.
- **Quand le relais d’attache ne répond pas**, la page est estompée telle
  qu’elle a été lue la dernière fois, *Its home relay is offline: shown as it
  was, read-only.* Un changement dont la réponse n’est pas venue est envoyé
  une fois de plus sous le même identifiant, il s’applique donc une fois au
  plus ; si son issue reste inconnue, la page relit aussitôt le projet.
- **À jour.** La page relit le relais d’attache toutes les 30 secondes tant
  qu’elle est visible, et quand le navigateur revient en ligne. Les durées se
  comptent à l’horloge du relais d’attache. Les sessions de ce relais sous
  **Running now** sont lues ici.
<a id="same-name"></a>

### Même nom sur deux relais <kbd>Ajouté en 0.9.44</kbd>

Les projets de chaque relais restent les siens : rien ne bouge, chaque projet
garde son propre id, et rien n’est fusionné. Une fois par relais associé, ce
relais compare ses projets avec la liste de ce relais. La même clé, ou le même
nom sans tenir compte de la casse ni des espaces en début et en fin, forme une
paire ; les brouillons, les projets archivés et ceux en déménagement sont
laissés de côté des deux côtés.

Les paires trouvées s’affichent comme une seule carte **Same name** (Même nom)
dans l’Inbox de ce relais, jamais sur un relais associé : jusqu’à 20 paires,
chacune avec le nom de l’autre relais et la clé et le nom de chaque côté, puis
combien il en reste. La carte ne fait que vous informer ; son seul bouton est
**Dismiss**. Une carte ignorée ne revient que quand un relais associé
plus tard apporte des paires non trouvées auparavant. Un relais qui ne peut pas
encore être interrogé, parce qu’il est hors ligne, ajouté dans un seul sens,
avec son identité retenue ou sur un OAR plus ancien, est réessayé environ
toutes les dix minutes jusqu’à ce qu’il réponde, puis plus jamais.

<a id="watching"></a>

## Surveiller un projet

Un agent peut s’abonner à `project_changed` pour un projet et être réveillé
quand une tranche change d’état, <kbd>Ajouté en 0.9.37</kbd> ou est déplacée vers un autre
jalon, qu’un jalon est clos, ou que le projet est mis en pause ou repris, ici ou depuis un relais associé. <kbd>Ajouté en 0.9.36</kbd> Un
nouvel avertissement le réveille aussi, une fois. Le message nomme des clés,
des ids, l’ancien et le nouvel état et qui a fait le changement, jamais un
titre ni une note :

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) ready → in_progress, by an agent on the project's home relay
```

<kbd>Ajouté en 0.9.37</kbd> Une tranche déplacée vers un autre jalon nomme le jalon qu’elle
a quitté et celui où elle est allée, par leur clé ; un déplacement dans son
jalon ne réveille personne :

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) moved from milestone "m1" to milestone "m2" (<milestone id>), by the owner
```

Un observateur dont le relais fait tourner un OAR plus ancien lit un tel
déplacement comme un avertissement sur la tranche
(`… warning on slice "parser" (<slice id>), by the owner`) ; mettre à jour ce
relais montre le déplacement.

<kbd>Ajouté en 0.9.38</kbd> Un contrôle de commit est signalé une fois qu’il est
`commit_pending`, pas tant qu’il est en attente depuis moins de 2 heures, et
`verified_before_dependency` est signalé une fois. Une réouverture arrive
comme changement d’état. Un observateur sur 0.9.37 lit les nouveaux
avertissements par leur nom, par exemple `warning verified_before_dependency on slice "parser" (<slice id>)`.

Un tel abonnement ne surveille que ce projet et n’affiche pas de carte
d’approbation. Supprimer le projet y met fin, avec un dernier message qui le
dit ; un projet qui déménage vers un autre relais y met fin aussi, le dernier
message nommant le relais qui le tient désormais. Voir
[Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/projects/">oar.sh/fr/docs/agents-together/projects/</a>. Les modifications faites ici sont écrasées.</sub>
