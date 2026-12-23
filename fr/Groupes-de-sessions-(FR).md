<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Session-groups) · [Deutsch](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Quand un agent démarre d’autres sessions, la liste des conversations pourrait
se remplir de lignes qui vont ensemble. OAR les garde ensemble : une session
qu’un agent de ce relais démarre avec l’outil [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#create-session) se range dans un groupe sous
la session qui l’a démarrée, ou dans le groupe où se trouve déjà cette session.
<kbd>Ajouté en 0.9.16</kbd> Un agent peut aussi nommer un groupe existant pour la session
qu’il démarre, et faire entrer une session dans un groupe ou l’en sortir, sur
ce relais ou sur un relais associé. <kbd>Ajouté en 0.9.34</kbd> Avec votre accord, il peut
aussi créer un nouveau groupe. Vous pouvez créer des groupes à la main, les
nommer, et y faire entrer ou en sortir des sessions.

Un groupe ne change que l’apparence de la liste. Chaque session qu’il contient
reste une conversation à part entière, avec son propre worker, son historique
et son menu.

<a id="look"></a>

## À quoi ressemble un groupe

- **La ligne d’en-tête** est la session qui a démarré les autres. Un groupe que
  vous avez créé à la main, ou dont la session de départ a été archivée ou
  supprimée, a à la place une ligne avec le nom du groupe.
  <kbd>Ajouté en 0.9.21</kbd> Sous le nom, elle indique quand le groupe a été actif pour la
  dernière fois et combien de sessions il compte, par exemple `14:02 · 4 sessions`.
- **Les membres** sont en retrait sous la ligne d’en-tête.
- **Le chevron de repli ›** sur la ligne d’en-tête ouvre et ferme le groupe.
  Il pointe vers le bas tant que le groupe est ouvert. Avant 0.9.21, c’était
  ▾ ou ▸.
- **La pastille** sur la ligne d’en-tête résume les membres, par exemple :

```text
3 · 1 waiting for you, 2 running
```

Le premier nombre compte les sessions. Le reste indique combien attendent une
réponse de votre part, combien tournent et combien ont échoué, s’il y en a.
<kbd>Ajouté en 0.9.21</kbd> Sur une ligne avec le nom du groupe, qui compte déjà les
sessions, la pastille n’affiche que ce qui attend, tourne ou a échoué, et
disparaît quand il n’y a rien de cela.

<kbd>Ajouté en 0.9.21</kbd> **Le nom du groupe** prend la couleur de ses sessions, comme un
[titre de conversation](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#colours) :

| Couleur | Quand |
|---|---|
| Rouge | Une session du groupe vous attend. |
| Vert vif | Une session travaille. |
| Vert plus sombre | Une session est inactive, avec son processus de session prêt. |
| Texte normal | Aucun de ces cas. |

Le premier cas qui s’applique l’emporte.

Un groupe qui n’a jamais été renommé affiche le titre de la session de départ.

<a id="folding"></a>

## Repli

Un groupe est ouvert tant que quelque chose y tourne ou vous attend. Une fois
que tout y est terminé, il se replie de lui-même, sauf si vous l’avez ouvert ou
fermé vous-même : votre choix est retenu par le navigateur et l’emporte.

Tous les groupes restent ouverts tant qu’un filtre est actif, pour qu’un
résultat ne soit jamais masqué.

<kbd>Ajouté en 0.9.21</kbd> Vous pouvez replier un groupe pendant qu’une de ses sessions est
ouverte. Cette session reste visible sous la ligne d’en-tête repliée jusqu’à ce
que vous en ouvriez une autre, et ouvrir un membre d’un groupe replié laisse le
groupe replié. Avant 0.9.21, le groupe de la conversation ouverte restait
toujours ouvert.

Quand un membre attend une réponse à une [question ou une
approbation](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29), la pastille l’indique, même
quand le groupe est replié. Un appui sur la pastille ouvre ce membre.

<a id="fold-all"></a>

### Tout replier <kbd>Ajouté en 0.9.21</kbd>

Tant que la liste a des groupes, la rangée de **Filter conversations…**
(Filtrer les conversations…) a un bouton pour tout replier. Tant qu’un groupe
est ouvert, il affiche **➖** (info-bulle **Fold all groups**, Replier tous les
groupes) et replie tous les groupes. Une fois qu’ils sont tous repliés, il
affiche **➕** (info-bulle **Unfold all groups**, Déplier tous les groupes) et
les rouvre tous. Il compte comme votre propre choix pour chaque groupe, et il
est grisé tant qu’un filtre est actif.

La liste active et la [vue des archives](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive)
gardent leurs replis séparés : tout replier dans l’une laisse l’autre telle
qu’elle était.

<a id="order"></a>

## Ordre

Les groupes se placent dans la liste comme des lignes simples, selon leur
activité la plus récente. Une activité dans n’importe quel membre fait remonter
tout le groupe en haut. À l’intérieur d’un groupe, les membres gardent l’ordre
que vous avez fixé (voir [Déplacer des lignes](#moving)).

<kbd>Ajouté en 0.9.17</kbd> Une session qui rejoint un groupe que vous avez ordonné à la
main arrive en premier, juste sous la ligne d’en-tête : une session qu’un agent
démarre dans le groupe, et une session déplacée par un menu ou par un agent.
Avant, elle était ajoutée à la fin. L’ordre que vous avez fixé pour les autres
reste, et votre prochain glisser renumérote les membres d’après l’ordre que
vous voyez. Dans un groupe que personne n’a ordonné, les membres suivent leur
activité la plus récente, donc une nouvelle session y est de toute façon en
haut.

<a id="head-menu"></a>

## Le menu de la ligne d’en-tête

Faites un clic droit sur la ligne d’en-tête, ou un appui long sur un téléphone.
En plus des entrées propres au [menu de la
ligne](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#menu), il propose :

| Entrée | Ce qu’elle fait |
|---|---|
| **Archive group (N)** (Archiver le groupe, N) | Archive les N sessions du groupe après une confirmation. Les membres qui travaillent encore sont conservés et nommés dans la notification ; arrêtez-les d’abord. Voir [Archiver](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#archive). |
| **Stop all running (N)** (Arrêter toutes les sessions actives, N) | Arrête chaque turn en cours et chaque tâche de fond du groupe après une confirmation. Chaque session s’arrête à son prochain point sûr. Une tâche sans bouton **Stop** (Arrêter) est nommée ; utilisez **Kill session** (Tuer la session) pour celle-là. |
| **Rename group** (Renommer le groupe) | Donne au groupe un nom propre, de 60 caractères au plus. |
| **Dissolve group** (Dissoudre le groupe) | Met fin au groupe après une confirmation. Ses sessions restent, comme lignes simples. |
| **Attach to project…** (Rattacher à un projet…) | <kbd>Ajouté en 0.9.35</kbd> Rattache le groupe à un projet de ce relais. Sous le nom du groupe, la barre latérale montre alors la progression du projet ; appuyer dessus ouvre la page du projet. Voir [Projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#group). <kbd>Ajouté en 0.9.45</kbd> Les sessions du groupe y apparaissent sous **Running now**. La liste propose aussi les projets des relais associés qui laissent ce relais rattacher (tous deux en 0.9.45 ou plus récent) ; la ligne du groupe affiche alors *on* et le nom de ce relais, ouvre ici la page du projet, lue là-bas, et s’estompe avec *its relay is not paired* dès que ce relais n’est plus associé. |
| **Detach from …** (Détacher de …) | <kbd>Ajouté en 0.9.35</kbd> Détache le groupe de ce projet, une entrée par projet rattaché. <kbd>Ajouté en 0.9.45</kbd> Aussi du projet d’un relais associé, sauf celui dont le relais n’est plus associé. |

<a id="menu"></a>

## Ajouter et déplacer des sessions

Le menu de chaque ligne contient les entrées de groupe :

| Ligne | Entrées |
|---|---|
| Une session seule | **Add to group…** (Ajouter au groupe…) : choisissez un groupe, ou saisissez un nom sous **New group** (Nouveau groupe) pour en créer un. |
| Une session dans un groupe | **Move to another group…** (Déplacer vers un autre groupe…), **Remove from group** (Retirer du groupe), et pour un membre aussi **Move up** (Monter) et **Move down** (Descendre). |

**🧩 Session group…** (Groupe de sessions…) dans le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu) de la conversation ouvre le même sélecteur pour
la conversation ouverte.

<a id="moving"></a>

## Déplacer des lignes

Faites glisser une session dans un groupe, hors d’un groupe, ou à un autre
endroit à l’intérieur. L’ordre que vous fixez reste, et une session qui arrive
plus tard passe en premier (voir [Ordre](#order)). Déposez une session seule au
milieu d’une autre session seule, et les deux forment un nouveau groupe.

- **Avec une souris**, faites glisser la ligne.
- **Sur un téléphone**, maintenez la ligne appuyée jusqu’à ce qu’elle se
  soulève, puis déplacez le doigt pour la faire glisser. Un appui sans
  mouvement ouvre le menu de la ligne quand vous levez le doigt.
- **Au clavier**, utilisez **Move up** et **Move down** dans le menu d’un
  membre.

Les lignes ne se déplacent pas dans la vue des archives, quand un filtre est
actif, ni sur la ligne de nom d’un groupe. Là, un appui long ouvre le
menu pendant que vous maintenez encore.

<a id="agents"></a>

## Ce que voient les agents

[`list_sessions`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#list-sessions) nomme le groupe dans lequel se trouve
chaque session, et [`read_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#read-session) ajoute les
autres membres du groupe et ce que fait chacun.

<kbd>Ajouté en 0.9.16</kbd> [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#relay-info) liste les groupes d’un relais avec leur id, leur nom et
leur nombre de sessions, mais sans les titres des membres. <kbd>Ajouté en 0.9.32</kbd> Il
liste les 15 à l’activité la plus récente, et tous avec `verbose: true`. Un agent de ce
relais les voit, de même qu’un agent sur un relais que vous avez associé à
celui-ci. Avec cette liste, un agent peut démarrer une session directement dans
un groupe existant :
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#create-group) accepte `group`, l’id du groupe ou son nom, sans tenir compte de la casse.
La [carte d’approbation](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#approval) nomme le groupe. Un nom qui correspond à deux groupes est refusé,
tout comme un id qui n’existe pas ; aucune session n’est créée.

<kbd>Ajouté en 0.9.34</kbd> Un nom qui n’est pas un groupe là-bas n’en crée un que si vous
permettez aux agents de créer des groupes de sessions : **Create session
groups** (Créer des groupes de sessions) sur **Always allow** (Toujours
autoriser) dans **Settings → Relays → Agent sessions** (Réglages → Relais →
Sessions d’agents), un **Allow for this session** (Autoriser pour cette
session) donné plus tôt dans cette conversation, ou une carte sur le turn de
l’agent avec **Allow once** (Autoriser une fois), **Allow for this session**,
**Always allow** et **No** (Non). Sans votre accord, rien n’est créé ni
démarré, et l’agent apprend pourquoi. Un relais associé qui fait tourner un OAR
plus ancien ne crée pas de groupes pour les agents : la session démarre hors de
tout groupe, et l’agent en est informé. Voir
[Groupes de sessions pour les agents](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups).
De la 0.9.27 à la 0.9.33, un groupe qui n’existait pas n’arrêtait pas l’appel :
la session démarrait hors de tout groupe, et l’agent recevait la consigne de
vous le dire. Avant la 0.9.27, il était refusé.

| La nouvelle session d’un agent | Arrive dans |
|---|---|
| Sur ce relais, sans `group` | Le groupe de la session qui l’a démarrée, ou un nouveau groupe avec cette session comme en-tête |
| Sur un relais associé, sans `group` | Aucun groupe |
| Avec `group` | Le groupe nommé, sur l’un ou l’autre relais ; <kbd>Ajouté en 0.9.34</kbd> un nouveau seulement avec votre accord |

<kbd>Ajouté en 0.9.16</kbd> Avec [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#update-session), un agent fait entrer une session dans un
groupe (par id ou par nom), ou l’en sort avec `"none"`. <kbd>Ajouté en 0.9.34</kbd> Un
nouveau nom ne crée un groupe qu’avec votre accord, comme ci-dessus ; sans lui,
rien ne change. De la 0.9.27 à la 0.9.33, un nouveau nom était refusé, et avant
la 0.9.27 il créait un nouveau groupe. Déplacer une session que la propre
conversation de l’agent n’a pas démarrée demande votre **Allow** (Autoriser)
une fois par conversation.

- **Un groupe que vous avez créé n’est jamais supprimé par un agent.** Quand un
  agent en sort sa dernière session, le groupe reste dans la liste comme
  **group · empty** (groupe · vide). Renommez-le ou dissolvez-le depuis son
  menu (clic droit, ou appui long sur un téléphone) ; rien ne le supprime de
  lui-même, et les agents peuvent encore le nommer.
- **Un groupe formé quand un agent a démarré des sessions** disparaît une fois
  vide, <kbd>Ajouté en 0.9.34</kbd> tout comme un groupe qu’un agent a créé avec votre
  accord.

Renommer, dissoudre et réorganiser les groupes restent de votre ressort.
<kbd>Ajouté en 0.9.34</kbd> Les agents ne créent des groupes qu’avec votre accord ; de la
0.9.27 à la 0.9.33, vous seul les créiez.

<a id="by-provider"></a>

## Par fournisseur

Rien ne diffère selon le fournisseur. N’importe quelle session peut faire
partie d’un groupe, et un agent de n’importe quel fournisseur qui dispose de
l’outil [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) range les sessions qu’il démarre dans un groupe.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/sessions/session-groups/">oar.sh/fr/docs/sessions/session-groups/</a>. Les modifications faites ici sont écrasées.</sub>
