<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fragen%2C-die-nicht-blockieren%2C-und-die-Inbox-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Preguntas-que-no-bloquean%2C-y-la-Inbox-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BD%9C%E6%A5%AD%E3%82%92%E6%AD%A2%E3%82%81%E3%81%AA%E3%81%84%E8%B3%AA%E5%95%8F%E3%81%A8-Inbox-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E9%98%BB%E5%A1%9E%E7%9A%84%E6%8F%90%E9%97%AE%E4%B8%8E-Inbox-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8D%E6%9C%83%E5%8D%A1%E4%BD%8F%E7%9A%84%E6%8F%90%E5%95%8F%E8%88%87-Inbox-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

L’outil de question propre à un agent (`ask_user`, ou une [carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29)) arrête son
travail jusqu’à ce que vous répondiez. Avec l’action [`ask`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#ask) de l’outil `relay_tool`, un
agent vous pose plutôt la question et poursuit tout ce qui ne dépend pas de la
réponse. La question s’affiche comme une carte dans sa session et dans l’[Inbox](#inbox) (Boîte de réception),
mais la session n’attend pas. <kbd>Ajouté en 0.9.22</kbd> Dans la session, la carte se trouve
dans la [liste 📓](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#notebook) de l’en-tête, et
le turn qui a posé la question affiche une ligne pour elle : **📓 Question for you** (Une question pour vous).

<a id="card"></a>

## À quoi ressemble une question

Une question comporte :

- la question elle-même, 500 caractères au plus ;
- jusqu’à huit options, affichées comme des boutons ;
- la recommandation de l’agent : l’une des options, qui est marquée, ou une
  ligne à part, **Recommended: …** (Recommandé : …) ;
- un détail, affiché replié, 2 000 caractères au plus ;
- une urgence : `now` vous envoie aussi une [notification push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29), `normal` (la
  valeur par défaut) non.

Vous pouvez toujours saisir votre propre réponse au lieu de choisir une option,
ou ignorer la question avec **Dismiss** (Ignorer). Tout ce qu’affiche une
question a été écrit par un agent, peut-être sur un autre relais : OAR l’affiche
en texte brut, jamais avec une mise en forme ni des liens.

<a id="answer"></a>

## Comment l’agent reçoit votre réponse

`ask` rend la main aussitôt avec l’id de la question. Quand vous y répondez ou
l’ignorez, l’agent en est informé immédiatement, par un [événement du relais](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) nommé
`question_answered` : votre réponse, l’option choisie ou le fait que vous l’avez
ignorée, et le relais sur lequel vous avez répondu. L’agent n’a besoin d’aucun
abonnement pour cela.

Cet événement est automatique, comme tout événement du relais, et n’approuve
rien d’autre. Sa réponse est bien la vôtre à cette seule question, mais elle ne
compte jamais comme un message de vous pour le [garde-fou anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard), le nombre de prompts que les agents peuvent s’envoyer
avant que vous n’écriviez. Répondre à une question ne permet pas aux agents de
continuer plus longtemps sans vous.

**Vous seul répondez à une question.** Aucun agent ne le peut, pas même avec
`answer_question`. Vous y répondez dans sa session ou dans l’Inbox de ce relais. <kbd>Ajouté en 0.9.27</kbd> Une question
sur un relais associé reçoit sa réponse sur ce relais-là, en y étant connecté ; l’Inbox d’un
relais associé à celui-ci l’affiche avec **Open there** (Ouvrir là-bas), voir [L’Inbox](#inbox).
<kbd>Ajouté en 0.9.44</kbd> Quand ce relais-là permet au vôtre d’y répondre, vous y
répondez aussi dans votre Inbox ; voir [Cartes d’un relais associé](#paired-answers).

Les questions n’expirent pas : une question reste jusqu’à ce que vous y
répondiez ou l’ignoriez, que l’agent la retire, ou que sa session soit
supprimée. <kbd>Ajouté en 0.9.44</kbd> Archiver la session la conserve, sauf si vous la
retirez ; voir [Les cartes des sessions archivées](#archived). Une conversation peut avoir au plus 20 questions en attente, et
une session au plus 20 qui vous attendent.

<a id="behalf"></a>

## Pour le compte d’une autre session

Un agent principal peut vous poser une question pour une session avec laquelle
il travaille, par exemple un implémenteur qu’il a démarré :

- sur ce relais, avec les [sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#setup) activées ;
- sur un [relais associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29), dont le niveau **Agents may** (Les agents peuvent) doit être au moins
  **Read and prompt** (Lecture et prompts).

Comme un prompt à cette session, la question demande d’abord votre **Allow** (Autoriser) quand
l’agent principal tourne dans le [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) *ask* ou *plan*. La carte s’affiche alors dans cette session,
et cette session comme l’agent principal reçoivent la réponse. Une question sur
une session d’un relais associé est conservée sur ce relais-là, où vit la
session ; ce relais-ci y vérifie la réponse toutes les quelques secondes tant
que la question est ouverte.

Une question d’un agent sur sa propre session ne demande ni réglage ni mention.

<a id="stubs"></a>

## Ébauches de plan <kbd>Ajouté en 0.9.40</kbd>

Un agent peut classer sa propre question comme ébauche de plan d’un
[projet](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) de ce relais, avec le droit de
planifier jalons et tranches. La question s’affiche comme carte, comme
d’habitude, et devient en même temps une tranche planifiée du premier jalon
mis de côté du projet : la question en est le titre et le détail les notes.

- **Sa clé** est `ps-NNNN`, le prochain numéro d’ébauche du relais : un seul
  compteur pour tous les projets du relais, au-delà de chaque clé `ps-` avec
  un numéro (`ps-0001`) qu’il tient. Quand des numéros ont été donnés hors
  d’OAR auparavant, le plancher des stubs du projet (`stubFloor`, 0 par
  défaut) tient le dernier d’entre eux, et la prochaine ébauche est numérotée
  au-delà. Vous seul le réglez, avec `PATCH /api/projects/:id` ; la page n’a
  pas de champ pour lui.
- **Votre réponse** à la carte, ou son rejet, est écrite dans la tranche.
- <kbd>Ajouté en 0.9.41</kbd> **Tant que le projet de l’ébauche est archivé ou en cours de
  déplacement**, une réponse est refusée et la carte reste ouverte : un toast
  en donne la raison, `PROJECT_ARCHIVED` (désarchivez le projet pour répondre,
  ou rejetez la carte) ou `PROJECT_MOVING` (réessayez sous peu). Il en va de
  même dans l’Inbox d’un relais associé. Un rejet passe toujours ; sur un tel
  projet, la tranche n’en garde alors aucune note. Avant 0.9.41, la carte se
  fermait et la réponse n’atteignait jamais la tranche.
- **Un projet sans jalon mis de côté** la refuse, et rien n’est demandé :
  mettez-en un de côté d’abord.

<a id="inbox"></a>

## L’Inbox

**📥 Inbox**, en haut de la barre latérale, à côté de **📋 Status** (Statut), indique combien
de questions vous attendent et les ouvre toutes dans une seule liste, à la
place du fil de la conversation. <kbd>Ajouté en 0.9.22</kbd> Tant qu’une question urgente
attend, c’est-à-dire une question posée avec l’urgence `now`, le badge passe au
rouge et affiche le nombre de questions urgentes ; le titre de la liste se lit
alors comme **Inbox · 1 urgent · 4 waiting** (Boîte de réception · 1 urgente ·
4 en attente). La liste contient :

- les questions, et les cartes sur lesquelles des sessions attendent : questions, intitulées **Question · the
  session waits** (Question · la session attend), et cartes d’approbation, intitulées **Approval · the session waits** (Approbation · la session attend) ;
- <kbd>Ajouté en 0.9.20</kbd> les cartes de plan, intitulées **Plan · ready for review**
  (Plan · prêt à relire), voir [Les cartes de plan dans l’Inbox](#plan-cards) ;
- <kbd>Ajouté en 0.9.28</kbd> la carte d’une planification que le garde-fou anti-boucle
  retient, une question urgente dans la conversation qui l’a créée, voir [Une
  planification retenue](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard-schedule) ;
- sur ce relais et sur chaque relais associé qui répond. Un relais qui ne
  répond pas s’affiche comme **Not reachable** (Injoignable) ;
- <kbd>Ajouté en 0.9.22</kbd> un [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check)
  (Vérification de sécurité), comme **Question · the session waits** avec la
  ligne **Safety check**, et seulement ses boutons **Allow once** (Autoriser une
  fois) et **Deny** (Refuser) ;
- <kbd>Ajouté en 0.9.36</kbd> les cartes des [projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) de
  ce relais : la carte d’un import avec **Confirm** (Confirmer) et **Discard**
  (Abandonner), un projet qui déménage ici comme **Move · waits on you**
  (Déménagement · vous attend) avec **Accept** (Accepter) et **Refuse**
  (Refuser), et une règle qu’un agent propose comme **Rule · waits on you**
  (Règle · vous attend) avec **Add** (Ajouter), **Edit and add** (Modifier et
  ajouter) et **Dismiss** (Ignorer) ;
- <kbd>Ajouté en 0.9.44</kbd> avec **Show cards from archived sessions** (Afficher les
  cartes des sessions archivées) activé, les cartes des sessions archivées,
  voir [Les cartes des sessions archivées](#archived) ;
- regroupées par relais, les plus récentes d’abord, chacune avec sa session (un
  lien qui l’ouvre), son âge et son relais. <kbd>Ajouté en 0.9.32</kbd> Au sein d’un
  relais, les éléments sont répartis selon le
  [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) de leur session, voir [Filtres,
  groupes et repli](#filters). <kbd>Ajouté en 0.9.22</kbd> Pour une question de
  ce relais, le lien ouvre la session avec sa
  [liste 📓](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#notebook) ouverte sur cette
  question ;
- **All** (Toutes), **Mine** (Les miennes), c’est-à-dire les sessions que vous avez démarrées, et **Agents**, les sessions
  qu’un agent a démarrées, pour filtrer, <kbd>Ajouté en 0.9.32</kbd> avec à côté
  **Unanswered** (Sans réponse), **This relay** (Ce relais) et **Groups ▾**
  (Groupes) ;
- ce à quoi vous avez répondu ou que vous avez ignoré dans la dernière journée,
  sous **Answered in the last day** (Répondues dans la dernière journée).

**Ce à quoi vous répondez, et où :**

| Élément | Dans l’Inbox |
|---|---|
| Une question sur ce relais | Choisissez une option, saisissez une réponse, ou **Dismiss** |
| Une carte sur laquelle attend une session de ce relais | On y répond ici comme dans sa session ; une carte à plusieurs champs ou à plusieurs choix propose **Open the session to answer** (Ouvrir la session pour répondre) |
| Une question, une carte de question, une carte de plan, un déménagement de projet ou une carte d’approbation sur un relais associé qui permet à ce relais d’y répondre | <kbd>Ajouté en 0.9.44</kbd> Les boutons propres de la carte, avec **Open there** à côté ; voir [Cartes d’un relais associé](#paired-answers) |
| Un Safety check sur un relais associé, une carte de ce relais-là à plusieurs champs ou à plusieurs choix, et toute carte d’un relais associé qui ne permet pas à ce relais d’y répondre ou qui tourne avec un OAR plus ancien | <kbd>Ajouté en 0.9.27</kbd> Affichée en lecture seule, avec la question et ses détails, et **Open there**, qui ouvre l’interface web de ce relais sur la session. On n’y répond que sur ce relais, par vous, connecté là-bas. Quand ce relais tourne en 0.9.27 ou plus récent, une question, une simple carte de question ou une approbation reçoit aussi des boutons d’option, pour une approbation **Answer there** (Répondre là-bas) ; voir [Répondre dans une fenêtre](#popup) |
| Une carte de plan sur ce relais | Les boutons propres de la carte, comme dans sa session |

<kbd>Ajouté en 0.9.27</kbd> De la 0.9.27 à la 0.9.43, l’association ne transmettait
aucune réponse. Avant la 0.9.27, l’Inbox répondait aux questions d’un relais
associé à travers l’association.

<a id="paired-answers"></a>

### Cartes d’un relais associé <kbd>Ajouté en 0.9.44</kbd>

On répond aussi ici aux cartes d’un relais associé, sans quitter la page,
quand ce relais tourne en 0.9.44 ou plus récent et permet à ce relais-ci d’y
répondre. Dans ses **Settings → Relays** (Réglages → Relais), son entrée pour
ce relais-ci doit avoir :

- **prompt** pour les questions, les cartes de question, les cartes de plan et
  les déménagements de projet ;
- **full** pour les cartes d’approbation et les autorisations Claude Cloud.

Un relais réglé sur **read** n’accepte aucune réponse d’ici. Les approbations
et les autorisations Claude Cloud demandent **full**, réglé par le
propriétaire de ce relais-là : quand ce relais-ci l’a ajouté dans un seul
sens, son niveau là-bas est celui par défaut ; on répond donc à ces cartes
là-bas, et ici elles en donnent la raison et gardent **Open there**.

La réponse passe par l’association. Ce relais-là garde le contrôle de réponse
unique : une carte à laquelle on a répondu là-bas entre-temps l’indique, et
l’Inbox l’affiche dans son état actuel. **Open there** reste à côté des
boutons. On ne répond à un Safety check que sur son propre relais. Aucun agent
ne répond par l’association.

Le titre et les cartes de chaque relais associé indiquent s’il est **online**
(en ligne) ou **offline** (hors ligne) : il a répondu à la dernière lecture de
l’Inbox, ou non.

**Réponses retenues.** Une réponse qu’un relais n’accepte pas dans les 15
secondes, parce qu’il est hors ligne par exemple, est conservée ici :

- la carte affiche **Waiting for <relay>, held since …** avec **Withdraw**
  (Retirer), et ne compte plus comme en attente ;
- ce relais-ci envoie les réponses retenues dans l’ordre dès que ce relais-là
  est de retour ;
- d’ici là, **Withdraw** reprend une réponse, qui n’est alors jamais envoyée ;
  une réponse déjà en route affiche **Sending to <relay> now** ;
- une réponse retenue que ce relais refuse ensuite, parce qu’on y a répondu
  là-bas entre-temps par exemple, est marquée **Lost** : sa carte en donne la
  raison pendant une journée, et l’Inbox vous le signale une fois
  <kbd>Ajouté en 0.9.47</kbd> dans le premier navigateur qui la voit ;
- une réponse dont la carte n’est pas listée, parce que son relais est hors
  ligne, s’affiche sous le titre de ce relais.

La session qui a posé la question reste en attente jusqu’à l’arrivée de la
réponse.

Vous seul répondez. Aucun agent ne répond à une carte ou à une question, ni ne l’ignore, qu’elle soit de sa propre
conversation ou d’une autre : `answer_question` de `relay_tool` est refusé avec
*Only the person can answer questions; ask them in the relay UI*. Voir [Ce que
les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens).

<a id="popup"></a>

### Répondre dans une fenêtre <kbd>Ajouté en 0.9.27</kbd>

<kbd>Ajouté en 0.9.44</kbd> Ceci concerne les cartes d’un relais associé qui ne permet pas
à ce relais-ci d’y répondre ici ; voir [Cartes d’un relais associé](#paired-answers). Un bouton d’option
sur un tel élément ouvre la page de ce relais dans une petite fenêtre, avec la carte complète, votre option choisie et **Confirm** (Confirmer). Le lien
lui-même ne répond à rien :

- **Confirm** devient actif un instant après l’affichage de la fenêtre, une fois que vous y bougez le
  pointeur ou appuyez sur une touche, pour qu’un double clic sur une autre page ne puisse pas
  tomber dessus. Il envoie le texte de l’option propre à ce relais.
- Si vous n’êtes pas connecté là-bas, la fenêtre affiche d’abord la boîte de connexion, *Sign in to
  <relay> to answer*, puis la question.
- La fenêtre se ferme d’elle-même après la réponse, et l’Inbox se met à jour quand vous
  revenez.
- Les cartes de plan, les cartes à champs et les cartes à choix multiples gardent **Open there**.
- Sur un iPhone ou un iPad, un OAR installé sur l’écran d’accueil ouvre la fenêtre
  dans Safari, qui garde sa propre connexion : connectez-vous une fois à l’autre relais dans
  Safari.

Pour vous connecter à vos relais associés et activer leurs notifications push, utilisez
**Settings → Relays → This browser on your paired relays** (Réglages → Relais → Ce navigateur sur vos relais associés).

Sur un téléphone, l’Inbox tient sur une colonne avec des boutons pleine largeur.

<kbd>Ajouté en 0.9.20</kbd> Une partie repliée que vous dépliez dans l’Inbox, un plan ou
les **Details** (Détails) d’une question, reste dépliée pendant que la liste
se met à jour en arrière-plan, jusqu’à ce que vous la refermiez ou que son
élément quitte la liste. Il en va de même pour les **Details** d’une question
sur sa carte dans la session. Auparavant, chaque mise à jour les refermait.

<kbd>Ajouté en 0.9.32</kbd> Ces mises à jour laissent aussi en place la carte que vous
lisez : une nouvelle question listée au-dessus, ou une question au-dessus qui
reçoit une réponse et passe sous le séparateur, ne fait plus bouger la liste
sous vos yeux. Une nouvelle question au-dessus de vous compte toujours dans le
titre et le badge ; remontez pour la voir. Sur un téléphone, ouvrir une zone
de réponse (le clavier s’ouvre) ne projette plus l’Inbox à un autre endroit ni
à sa fin.

<a id="filters"></a>

### Filtres, groupes et repli <kbd>Ajouté en 0.9.32</kbd>

La barre au-dessus de la liste regroupe les filtres et les boutons de repli :

- **All**, **Mine** et **Agents** : de qui afficher les sessions.
- **Unanswered** masque ce qui a reçu une réponse ou a été ignoré dans la
  dernière journée.
- **This relay** masque les relais associés.
- Dans chaque relais, les éléments sont répartis selon le
  [groupe](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) de leur session : un sous-titre par
  groupe, par nom, avec **No group** (Aucun groupe) en dernier, chacun avec
  ses propres parties en attente et répondues. Un relais dont tous les
  éléments sont dans le même groupe n’a pas de sous-titre.
- **Groups ▾** liste les groupes qui ont des éléments, ceux d’un relais
  associé portant le nom de ce relais. Cochez-en quelques-uns pour ne voir qu’eux ;
  si aucun n’est coché, tous s’affichent.
- **➖**, à droite de la barre, replie chaque carte sur une ligne : son type,
  **urgent** (urgente), son âge, la première ligne de la question et la
  session. Un clic sur cette ligne rouvre la carte, et **➕** les rouvre
  toutes.
- Le **›** à côté du type d’une carte replie cette carte seule. Le **›** d’un
  titre de relais ou de groupe replie toute la section pour n’en laisser que son
  nom et ses compteurs, comme *3 waiting · 2 answered*.

Une nouvelle question arrive dépliée. Les filtres et les cartes repliées sont
conservés dans ce navigateur d’un rechargement à l’autre ; un **Mine** ou **Agents**
choisi avant 0.9.32 est repris. La
[liste 📓](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#notebook-list) d’une session a
aussi **Unanswered** et **➖**, partagés avec l’Inbox.

Les éléments d’un relais associé sont répartis par groupe dès que ce relais
tourne en 0.9.32 ou plus récent ; un relais plus ancien liste ses éléments
sans groupes.

<a id="plan-cards"></a>

### Les cartes de plan dans l’Inbox <kbd>Ajouté en 0.9.20</kbd>

Pour chaque session qui n’est ni supprimée ni archivée, l’Inbox affiche sa
[carte de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) la plus récente qui vous
attend. Le plan est replié sous **The plan** (Le plan), et la carte a ses
propres boutons, qui fonctionnent comme dans la session. Sur une
[session en plan uniquement](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#plan-only), ils posent
la même question avant un bouton qui quitte le mode plan. Les cartes de plan
comptent dans le badge **Inbox**.

Les cartes de plan que vous avez réglées dans la dernière journée restent sous
le séparateur et indiquent votre choix, par exemple **Chosen: Approve plan**
(Choisi : Approuver le plan).

<kbd>Ajouté en 0.9.44</kbd> La carte de plan d’un relais associé affiche son plan et ses
boutons quand ce relais permet à celui-ci d’y répondre (voir [Cartes d’un
relais associé](#paired-answers)) ; sinon, seulement son titre et son état,
avec **Open there**.

<a id="archived"></a>

### Les cartes des sessions archivées <kbd>Ajouté en 0.9.44</kbd>

Archiver une session conserve ses questions sans réponse. Quand la session en
a, **Archive** (Archiver) demande d’abord :

- les conserver ;
- les retirer : elles se ferment, et personne n’est prévenu ;
- ou annuler.

Un agent qui archive une session avec `relay_tool` les conserve et apprend
combien, par exemple `2 unanswered cards kept`.

Une carte conservée quitte l’Inbox et son compteur. **Show cards from archived
sessions**, désactivé par défaut, liste de nouveau ces cartes, marquées
**archived session** (session archivée), ainsi que :

- les cartes qu’un archivage a retirées, en lecture seule, pendant environ une
  semaine ;
- les cartes des sessions archivées sur les relais associés qui tournent en
  0.9.44 ou plus récent.

Vous répondez à une question conservée comme à toute autre. La session
archivée n’est pas réveillée, et la session qui a posé la question est
prévenue dès qu’elle est active. Désarchiver la session ramène ses cartes
conservées dans l’Inbox.

Avant 0.9.44, l’archivage annulait les questions d’une session. Seuls les
archivages à partir de 0.9.44 les conservent : les cartes qu’un archivage
antérieur a annulées restent annulées.

<a id="paired-approvals"></a>

### Les cartes d’approbation d’un relais associé <kbd>Ajouté en 0.9.20</kbd>

La carte d’approbation d’un relais associé indique de quoi il s’agit, jamais
ce que l’agent enverrait. Sa première ligne nomme le type, puis une ligne
nomme le relais et la demande :

```text
New session · the session waits
build-box · New session requested by 'Release lead': Review server, claude-sonnet-5-5
```

Les autres types sont **Loop guard** (Garde-fou anti-boucle), par exemple `build-box · Loop guard: 30
prompts by 'Release lead'`, **Write** (Écriture), **Session settings**
(Réglages de la session), **Watch** (Surveillance) et **Start sessions**
(Démarrage de sessions). Le nom entre guillemets est la session qui demande.
Le prompt, la réponse ou la question de l’agent ne quitte jamais son relais,
et la carte a **Open there**. <kbd>Ajouté en 0.9.44</kbd> Elle a aussi ses boutons quand
ce relais permet à celui-ci de répondre aux approbations ; voir [Cartes d’un
relais associé](#paired-answers). Un relais antérieur à 0.9.20
affiche à la place « An Allow / Deny card on that relay. » <kbd>Ajouté en 0.9.28</kbd> Une
carte du garde-fou anti-boucle reçoit sa réponse sur son propre relais, avec
ses trois choix, et ce relais l’envoie toujours lui-même en notification push.

Ce relais consulte chaque relais associé environ toutes les 20 secondes, même
quand aucun navigateur n’est ouvert ; le badge **Inbox** suit donc en une
vingtaine de secondes. Une carte qu’attend un turn de là-bas peut aussi
[vous prévenir](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#paired-relays).

<kbd>Ajouté en 0.9.17</kbd> L’Inbox s’ouvre en haut la première fois après le chargement de
la page. Ensuite, elle s’ouvre là où vous l’aviez fait défiler la dernière fois
que vous l’avez quittée. Auparavant, elle s’ouvrait à la hauteur de défilement
du fil de la conversation qu’elle remplaçait.

<a id="lifetime"></a>

## Quand une question prend fin

- Vous y répondez ou l’ignorez.
- L’agent qui l’a posée la retire avec `withdraw`.
- Sa session est supprimée : ses questions en attente prennent fin
  sans prévenir personne. <kbd>Ajouté en 0.9.44</kbd> Quand elle est archivée, elles
  restent, sauf si vous les retirez ; voir [Les cartes des sessions
  archivées](#archived). Avant 0.9.44, l’archivage y mettait fin aussi. Le [compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29) les déplace plutôt vers la nouvelle conversation.
- L’association avec le relais sur lequel elle a été posée est supprimée.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/questions/">oar.sh/fr/docs/agents-together/questions/</a>. Les modifications faites ici sont écrasées.</sub>
