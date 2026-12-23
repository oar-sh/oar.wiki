<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Question-cards) · [Deutsch](https://github.com/oar-sh/oar/wiki/R%C3%BCckfrage-Karten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Tarjetas-de-pregunta-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E8%B3%AA%E5%95%8F%E3%82%AB%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E9%97%AE%E5%8D%A1%E7%89%87-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%8F%90%E5%95%8F%E5%8D%A1%E7%89%87-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Quand un agent a besoin que vous preniez une décision, il vous la demande avec
une carte de question dans la conversation au lieu de deviner. Vous répondez
sur la carte, depuis n’importe quel appareil, et l’agent poursuit avec votre
réponse. La carte est la même chez tous les fournisseurs ; cette page explique
comment y répondre. L’outil qu’un agent appelle pour poser la question, et ses
paramètres, sont décrits sur la page [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29).

<a id="where"></a>

## Où vous voyez une carte

- **Dans la conversation.** La carte se trouve à la fin du fil de la
  conversation. Sa ligne du haut nomme le fournisseur qui pose la question,
  par exemple *Claude question* (Question de Claude) ou *Cursor question* (Question de
  Cursor), le mode du relais de la conversation et l’heure. Sous la
  question vient une courte note expliquant pourquoi elle a été posée et, en
  bas, la ligne *Waiting for your answer* (En attente de votre réponse), avec
  l’heure à laquelle la carte expire.
- **Dans la liste des conversations.** La ligne affiche **N open** (N
  ouvertes), et le titre passe au rouge tant que la session vous attend. Voir
  [La liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#row).
- **Dans l’en-tête.** Un bouton affiche **❓ 1 open question** (1 question
  ouverte) (ou le nombre). Quand les cartes ouvertes sont dans une autre
  conversation, il ajoute *latest in* (dernier dans) et le titre de cette
  conversation. Un clic ouvre la conversation qui a la carte la plus
  récente. <kbd>Ajouté en 0.9.21</kbd> Le bouton se place entre le titre et les boutons de
  l’en-tête, de sorte que **︙** reste au bord droit. Quand la place manque, comme sur un
  téléphone tenu à l’horizontale ou dans une fenêtre étroite, il se réduit à
  une puce **❓ N** ; dans un en-tête plus large, il occupe au plus 40 % de la
  ligne et se termine par « … ». Quand même la puce ne tient pas à côté du
  titre, il prend une ligne à lui, et sur un téléphone tenu à la verticale il
  le fait toujours. <kbd>Ajouté en 0.9.22</kbd> Les questions qu’un agent pose sans attendre
  n’y sont pas comptées : elles se trouvent derrière
  [📓](#notebook).
- **Sous forme de [notification push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events)**, si vous avez activé **Questions from the agent** (Questions de l’agent)
  dans **Settings → Notifications** (Réglages → Notifications). Les
  notifications ne partent que tant qu’aucun appareil n’a OAR au premier plan.
  Une notification peut porter jusqu’à trois des choix sous forme de boutons,
  autant que votre appareil en affiche, pour que vous puissiez répondre sans
  ouvrir OAR. Un choix de plus de 120 caractères n’a pas de bouton. Si la
  réponse n’aboutit pas (la carte a reçu une réponse ailleurs, a expiré, ou
  vous êtes hors ligne), un appui ouvre la conversation à la place. Voir
  [Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#notifications).

<a id="answering"></a>

## Répondre à une carte

<a id="choices"></a>

### Choix

Une question avec des choix affiche un bouton par choix. Un clic vaut
réponse ; il n’y a pas de seconde étape.

Si un choix demande plus d’explications, l’agent peut le décrire. Les
descriptions s’affichent en lignes sous la question.

<a id="several"></a>

### Réponses multiples

Certaines questions acceptent plus d’une réponse. La carte affiche alors une
case à cocher par choix et un seul bouton **Reply with selection** (Répondre
avec la sélection). Cocher ne répond à rien. **Reply with selection** envoie
tous les choix cochés, dans l’ordre où la carte les liste, plus ce que vous
avez tapé dans le champ comme élément supplémentaire, séparés par `, ` :

```text
PostgreSQL, SQLite, needs a read replica
```

Sans rien de coché ni de tapé, le bouton ne fait rien.

Claude, DeepSeek, Claude Cloud et Cursor indiquent d’eux-mêmes quand plusieurs
réponses sont acceptées. Sur Copilot, la carte affiche les cases à cocher quand
l’agent l’a indiqué ou a formulé la question « select all that apply » <kbd>Ajouté en 0.9.3</kbd>. Toute carte Copilot
avec au moins deux choix a aussi un interrupteur **Select several**
(Sélectionner plusieurs) sous les choix, pour que vous puissiez donner
plusieurs réponses quand l’agent ne l’a pas proposé. L’activer ou le
désactiver conserve ce que vous avez coché. Une requête Copilot qui exige
exactement un des choix proposés n’a pas d’interrupteur. Les cartes Claude et
DeepSeek n’ont jamais cet interrupteur : elles suivent ce que l’agent a
demandé.

<a id="free-text"></a>

### Texte libre

Toutes les cartes sauf les formulaires et les [cartes d’approbation](#approvals)
ont un champ *Type a reply…* (Saisissez une réponse…), pour que vous puissiez répondre avec vos propres mots
au lieu de choisir. Tapez votre texte et appuyez sur **Reply** (Répondre), ou
sur Ctrl+Enter (Cmd+Enter sur un Mac).
Sur une carte avec des cases à cocher, le champ affiche *Add another answer or
a note (optional)…*, et Ctrl/Cmd+Enter envoie les choix cochés avec votre
texte, comme le fait **Reply with selection**.

Une question sans choix se répond uniquement en texte libre. Les cartes
d’approbation n’ont pas de champ, sauf la carte de permission de Copilot ; voir
[Cartes d’approbation](#approvals).

<a id="forms"></a>

### Formulaires

Quand un agent a besoin de plusieurs valeurs à la fois, la carte est un
formulaire avec un champ par valeur et un bouton **Submit** (Valider). Un champ
marqué d’un `*` est obligatoire. Un champ peut porter une description sous son
nom et une valeur par défaut déjà remplie.

| Champ | Ce que vous voyez |
|---|---|
| Texte | Un champ de texte. Un champ que l’agent a marqué comme adresse e-mail ou comme lien reçoit un champ adapté. |
| Nombre | Un champ numérique. Pour un nombre entier, une valeur décimale est ramenée à sa partie entière. |
| Oui ou non | Une case à cocher libellée **Yes** (Oui). Non cochée, elle envoie *no*. |
| Un parmi plusieurs | Une liste déroulante. Sa première ligne est *Select…* (Sélectionner…) pour un champ obligatoire et *(none)* (aucun) pour un champ facultatif. |
| Une liste | Une case à cocher par valeur autorisée. Sans liste de valeurs, un champ de texte où vous séparez les entrées par des virgules. |

**Submit** envoie le formulaire au relais, qui le vérifie. Un problème
s’affiche au-dessus du bouton et rien n’est envoyé : par exemple *Port is
required*, ou *Environment: value not allowed*. Un champ laissé vide prend sa
valeur par défaut, s’il en a une. L’agent reçoit vos valeurs champ par champ.
Vos saisies restent dans le formulaire tant que la carte est ouverte.

<a id="questions"></a>

### Plusieurs questions

Claude, DeepSeek, Claude Cloud et Cursor peuvent poser plusieurs questions en
un seul appel d’outil (jusqu’à quatre sur Cursor). Elles n’arrivent pas sous
forme d’une seule carte en plusieurs parties. Vous recevez une carte à la fois :
la question suivante apparaît quand vous avez répondu à la précédente, et
chaque carte se répond comme n’importe quelle autre et a son propre délai.
Quand un agent a besoin de plusieurs valeurs ensemble, il utilise un
[formulaire](#forms).

<a id="approvals"></a>

## Cartes d’approbation

OAR lui-même, et certains fournisseurs, vous demandent d’approuver une action.
Ces cartes proposent deux boutons, et vous seul pouvez répondre à celles
d’OAR : un autre agent, sur ce relais ou sur un autre, ne peut pas y répondre.

| Carte | Demandée quand | Boutons |
|---|---|---|
| Démarrer des sessions | Un agent veut démarrer sa première session sur ce relais. Voir [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#approval). | **Allow** (Autoriser), **Deny** (Refuser) |
| Surveiller des sessions | Un agent veut s’abonner à ce qui se passe dans d’autres sessions. Voir [Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29). | **Allow**, **Deny** |
| Action d’écriture | En mode *ask* ou *plan*, un agent veut envoyer, démarrer, répondre, arrêter ou archiver dans une autre session ou sur un relais associé. | **Allow**, **Deny** |
| Garde-fou anti-boucle | Un agent a envoyé 30 prompts à d’autres agents sans message de votre part, ou <kbd>Ajouté en 0.9.28</kbd> le nombre fixé sous **Loop guard** (Garde-fou anti-boucle). Voir [Le garde-fou anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard). | **Allow**, <kbd>Ajouté en 0.9.28</kbd> **Allow for this session** (Autoriser pour cette session), **Deny** |
| Permission d’outil sur Claude Cloud | L’agent cloud demande à utiliser un outil. | **Allow**, **Deny** |
| Permission d’outil sur Copilot en mode *ask* | Copilot veut exécuter un outil qui modifie quelque chose. La lecture n’est pas demandée. La carte décrit l’action. | **Approve** (Approuver), **Deny** |
| **Safety check** (Vérification de sécurité) <kbd>Ajouté en 0.9.22</kbd> | Claude Code marque un appel d’outil d’une session Claude, Claude API ou DeepSeek comme réservé à une personne, ou <kbd>Ajouté en 0.9.27</kbd> une modification d’un fichier qu’il marque comme sensible. Voir [Safety check](#safety-check). | **Allow once** (Autoriser une fois), **Deny** |

> [!WARNING]
> **Les cartes d’approbation ne prennent que leurs boutons**
>
> Les cartes d’approbation d’OAR, la carte de permission d’outil de Claude Cloud
> et le [Safety check](#safety-check) n’ont pas de champ de réponse. On y répond
> avec leurs seuls boutons, et le relais refuse le texte tapé pour elles ; la
> carte reste ouverte. Cliquez sur **Allow** ou **Deny**, et sur un Safety check
> sur **Allow once** ou **Deny**.

La carte de permission de Copilot est la seule qui garde son champ de réponse.
Tout ce que vous y tapez et qui n’est pas *Approve* refuse l’action, et votre
texte est transmis à l’agent comme raison. Un simple **Deny** lui indique
seulement que vous avez refusé.

Le moment où chacune des cartes du relais apparaît, et ce que couvre
**Allow**, sont décrits sur la page
[relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#approvals). Un plan que
l’agent veut vous faire relire n’est pas une carte de question ; voir le
[tableau de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29).

<a id="safety-check"></a>

### Safety check (Vérification de sécurité) <kbd>Ajouté en 0.9.22</kbd>

Les sessions [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29), [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29)
et [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29) tournent sur Claude Code, et le relais
autorise les appels d’outil sur lesquels Claude Code l’interroge. Il y a un
type qu’il n’autorise plus : un appel que Claude Code marque comme réservé à
une personne, qu’aucune règle ni approbation automatique ne peut autoriser. Un
`rm -rf` du dossier de travail ou d’un dossier système en est un. Un tel appel
attend désormais sur une carte **Safety check**, dans sa session et dans
l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox), jusqu’à ce que vous
décidiez.

La carte affiche, de haut en bas :

- la ligne fixe *Claude Code marks this as person-only: no rule or automatic
  approval may allow it. Allow it once?* ;
- `Reason:` et la raison que donne Claude Code, sur une ligne ;
- l’outil et ce qu’il exécuterait, puis la commande entière, chaque ligne
  derrière `│`, avec les sauts de ligne marqués `⏎`. Les caractères que vous ne
  pourriez pas voir ou qui réordonnent le texte, comme les caractères de
  contrôle, les espaces sans largeur et les marques de direction, s’affichent
  sous la forme `\u{…}` avec leur code, par exemple `\u{200B}`, dans la
  commande et dans la raison. <kbd>Ajouté en 0.9.27</kbd> Il en va de même des traits d’union conditionnels, des
  opérateurs invisibles (U+2060 à U+2064), des caractères d’étiquette (U+E0000 à U+E007F),
  des sélecteurs de variante (U+FE00 à U+FE0F, U+E0100 à U+E01EF), du
  graphème combinant invisible, du séparateur de voyelles mongol, des caractères de remplissage hangûl et du
  motif braille vide ;
- la note *Claude Code needs a person to approve this before it runs. Nothing
  runs until you choose.*

```text
Claude Code marks this as person-only: no rule or automatic approval may allow it. Allow it once?

Reason: Dangerous rm operation on working directory or its ancestor: /home/dev/projects/shop

Bash command:
│ rm -rf /home/dev/projects/shop
```

Ce qu’il fait :

- **Allow once** laisse passer cet appel-là. Il n’ajoute
  aucune règle, donc le prochain appel de ce genre redemande.
- **Deny** laisse la commande non exécutée. La carte n’a pas de champ de
  réponse, et une réponse tapée est refusée.
- Vous seul pouvez y répondre. Aucun agent, de ce relais ou d’un autre, ne le
  voit parmi les questions d’une session, et `answer_question` est refusé pour
  lui. Un agent qui [surveille](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) la
  session reçoit tout de même un événement `question_asked` pour lui, marqué
  *(a Safety check: the user's to answer)* et sans son identifiant de question. <kbd>Ajouté en 0.9.27</kbd>
  L’événement ne porte que la première ligne fixe de la carte et, pour un fichier sensible, la
  ligne `File:` : jamais la commande ni le changement.
- La commande n’est pas exécutée non plus quand aucune réponse n’arrive dans le
  [délai](#waiting) de la question, quand le turn est arrêté et quand le relais
  ne peut pas afficher la carte. Une commande de plus de 8 000 caractères est
  refusée sans carte.
- L’agent apprend que la commande n’a pas été exécutée et pourquoi, et qu’il ne
  doit pas la contourner en la découpant, en l’écrivant dans un script ou en la
  lançant par un autre outil.

Ce qu’il ne fait pas : <kbd>Ajouté en 0.9.27</kbd> en dehors des modifications de fichiers sensibles
(ci-dessous), il ne demande rien d’autre. Tous les autres appels
d’outil de ces sessions restent autorisés comme avant. Claude Cloud a ses
propres cartes de permission d’outil et pas de Safety check. Une session
fonctionne avec le Safety check dès que son worker exécute 0.9.22 ; voir les
[notes de mise à niveau](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-22).

<a id="sensitive-files"></a>

#### Modifications de fichiers sensibles <kbd>Ajouté en 0.9.27</kbd>

La même carte demande avant une modification (Write, Edit, MultiEdit, NotebookEdit) d’un
fichier que Claude Code marque comme sensible, parce qu’un changement à cet endroit peut modifier le comportement de git,
d’un shell ou d’un outil. Elle apparaît dans tous les modes du relais : *plan*, *ask*,
*agent* et *autopilot*. Avant 0.9.27, une telle modification était autorisée. La carte
affiche :

- la ligne fixe *Claude Code marks this file as sensitive: a change here can
  alter how git, your shell or your tools behave. Allow this edit once?* ;
- `Reason:` et la raison que donne Claude Code ;
- `File:` et le chemin du fichier ;
- tout le nouveau texte du changement, chaque ligne derrière `│`, avec les caractères cachés ou
  qui réordonnent le texte sous la forme `\u{…}` (`Change, 3 lines:` ; un MultiEdit affiche
  `Change 1 of 2`, `Change 2 of 2`) ;
- la note *Claude Code needs a person to approve a change to a sensitive
  file. Nothing changes until you choose.*

```text
Claude Code marks this file as sensitive: a change here can alter how git, your shell or your tools behave. Allow this edit once?

Reason: …

File: /home/dev/projects/shop/.git/hooks/pre-commit

Change, 2 lines:
│ #!/bin/sh ⏎
│ npm test
```

**Allow once** autorise cette seule modification et rien d’autre : il n’ajoute aucune règle et
n’active aucun mode, et les propositions propres à Claude Code, comme accepter les modifications pour
la session, sont ignorées. La prochaine modification de ce genre redemande ; il n’y a pas de « toujours
autoriser ». **Deny**, l’absence de réponse dans le délai, un turn arrêté ou un relais
qui ne peut pas afficher la carte laissent le fichier inchangé, et l’agent a pour consigne de ne pas
le contourner. Un changement de plus de 8 000 caractères est refusé sans carte,
`Not changed: too large to show for approval; make the change in smaller
edits.` Une commande shell que Claude Code signale lui-même pour un tel fichier reçoit la
même carte, qui montre la commande.

Le relais ne tient pas de liste à lui : il suit celle de Claude Code, dans le Claude
Agent SDK que le relais épingle. Cette liste couvre, entre autres :

- tout chemin qui contient l’un de ces dossiers, quelle que soit la casse : `.git`,
  `.vscode`, `.idea`, `.claude`, `.husky`, `.cargo`, `.devcontainer`,
  `.yarn`, `.mvn` ou `.config/git`. Sous `.claude`, `skills/`, `agents/`,
  `commands/`, `worktrees/` et un `scheduled_tasks.json` à la racine ne
  déclenchent pas de demande, pas plus que le fichier de plan de la session sous `~/.claude/plans` ;
- les fichiers de démarrage du shell comme `.bashrc`, `.bash_profile`, `.zshrc`,
  `.profile` et `.envrc` ; `.gitconfig` et `.gitmodules` ; les réglages des gestionnaires de paquets
  comme `.npmrc`, `.yarnrc` et `bunfig.toml` ; `.mcp.json` et
  `.claude.json` ; les réglages des hooks et des outils de build comme
  `.pre-commit-config.yaml`, `lefthook.yml` et `.bazelrc` ;
- les fichiers de réglages de Claude Code.

Non couvert : lire un tel fichier, ou en envoyer un par le relais comme pièce jointe,
fichier d’un lecteur ou aperçu, ne demande rien. Une commande shell qui écrit un tel fichier d’une façon que Claude Code
ne signale pas, par un script ou un autre programme, s’exécute comme toute autre
commande. La carte vérifie les modifications de l’agent ; ce n’est pas un bac à sable.

<a id="waiting"></a>

## Tant qu’une carte est ouverte

- **Le turn attend.** L’agent ne fait rien tant que vous n’avez pas répondu.
  Un turn qui attend une carte n’est jamais considéré comme bloqué, quelle que
  soit la durée.
- **Le bouton d’envoi.** Sur Claude, DeepSeek et Copilot, un
  message que vous envoyez pendant un turn pilote normalement ce turn. Avec une
  carte ouverte, le bouton affiche **Queue** (Mettre en file) à la place, et
  son info-bulle dit *Will steer in after you answer the question*. Le message
  est retenu et entre dans le turn une fois que vous avez répondu. Sur les
  autres fournisseurs, le bouton affiche **Queue** de toute façon. Voir
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29).
- **Combien de temps elle attend.** 8 heures ;
  voir [Combien de temps une carte attend](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29#timeout).
  La carte indique quand elle expire. Ensuite, elle disparaît, et l’agent
  reçoit :

  ```text
  [No user response before timeout — continue according to the current relay mode.]
  ```

  Ce qu’il fait ensuite dépend de l’agent et du
  [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools).
- **Stop** (Arrêter). Arrêter le turn met fin à l’attente de l’agent. La carte
  disparaît et on ne peut plus y répondre. Un turn annulé ou qui échoue ferme
  ses cartes de la même façon. <kbd>Ajouté en 0.9.29</kbd> Il en va de même quand vous
  annulez un message en file ou de pilotage : une carte posée par une
  tentative précédente de ce message apparaît aussitôt comme annulée.
- **Un redémarrage du relais.** Le relais conserve ses cartes ouvertes à
  travers un redémarrage, et l’attente de l’agent y survit. Une carte ne se
  répond pas toute seule parce que le relais a été brièvement injoignable.

<a id="elsewhere"></a>

## Répondre depuis ailleurs

<kbd>Ajouté en 0.9.16</kbd> L’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox) (Boîte de réception) de la barre latérale liste toutes les cartes qu’une session attend, sur
ce relais et sur les relais associés, avec les questions que des agents ont
posées sans attendre. Une carte de ce relais s’y répond comme dans sa session ;
la carte d’un relais associé s’ouvre là-bas.

- **Un autre appareil.** Les cartes appartiennent au relais, pas au
  navigateur. Une réponse sur votre téléphone ferme la carte sur votre
  ordinateur portable. Une seconde réponse à une carte qui a déjà reçu une
  réponse est refusée.
- **Hors ligne.** Si votre appareil n’a pas de connexion quand vous répondez,
  la réponse est mise en file avec l’avis *You are offline. Answer queued — it
  will send when the connection returns.*
- **claude.ai.** Une carte d’une conversation [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29), question ou permission d’outil,
  peut aussi recevoir une réponse sur claude.ai. La carte disparaît dans OAR.
- **Pas un autre agent.** <kbd>Ajouté en 0.9.27</kbd> Aucun agent ne répond à une
  carte ni ne l’ignore, de sa propre session ou d’une autre, sur ce relais ou sur un relais associé :
  [`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#answer-question)
  est refusé avec *Only the person can answer questions; ask them in the
  relay UI*. Avant 0.9.27, un agent pouvait répondre à une carte de question ordinaire
  d’une autre session. Voir [Ce que les agents peuvent faire](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#agent-tokens).
- **La carte d’un relais associé** reçoit sa réponse sur ce relais, en y étant connecté.
  L’Inbox d’ici l’affiche avec **Open there** (Ouvrir là-bas), et pour un relais en 0.9.27 avec
  des boutons d’option qui l’ouvrent là-bas dans une petite fenêtre ; voir
  [Répondre dans une fenêtre](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#popup).
  <kbd>Ajouté en 0.9.44</kbd> Quand ce relais permet à celui-ci d’y répondre, on y répond
  aussi dans l’Inbox d’ici ; voir
  [Cartes d’un relais associé](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#paired-answers).

<a id="after"></a>

## Après votre réponse

La carte disparaît de la conversation sur tous les appareils. Sur l’appareil
où vous avez répondu, un court avis s’affiche quelques secondes : *Answer
received: …* (Réponse reçue : …) avec votre réponse, puis *Agent continuing…*
(L’agent continue…). L’agent reçoit votre réponse : le texte du choix, les
choix joints, vos mots, ou les valeurs du formulaire. Le turn continue.

OAR ne conserve ni la carte, ni la question, ni votre réponse comme message
dans la conversation, et un rechargement n’en affiche aucune. Ce que l’agent
écrit à propos de votre réponse fait partie de sa réponse. Les cartes qui ont
expiré ou ont été fermées par Stop disparaissent de la même façon.

Une réponse est définitive. Une carte ne peut être ni rouverte ni modifiée. Si
vous vous êtes trompé, envoyez un message à l’agent pour le lui dire ; c’est un
message ordinaire dans la conversation.

<a id="notebook"></a>

## 📓 Les questions non bloquantes <kbd>Ajouté en 0.9.22</kbd>

Une question qu’un agent pose avec l’action [`ask`](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29)
de `relay_tool` n’arrête pas son turn ; ce n’est donc pas une carte à la fin de
la conversation. La conversation la garde derrière **📓** dans l’en-tête, et le
turn qui l’a posée affiche une ligne pour elle.

<a id="notebook-button"></a>

### 📓 dans l’en-tête

- **📓** s’affiche tant que la conversation ouverte a une question en attente,
  avec le nombre à côté. Il vient en premier parmi les boutons à icône de
  l’en-tête. Quand l’en-tête n’a pas la place, c’est **📓 Questions (2 open)**
  (Questions, 2 ouvertes) dans le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons). Son
  info-bulle se lit comme *Questions (2 open)*.
- Tant qu’une question urgente attend, c’est-à-dire une question que l’agent a
  posée avec l’urgence `now`, le nombre est celui des questions urgentes, en
  rouge, et l’info-bulle se lit comme *Questions (1 urgent of 3 open)*. L’entrée
  du menu `︙` se lit alors **📓 Questions (1 urgent)** (Questions, 1 urgente).
  Le badge **Inbox** (Boîte de réception) de la barre latérale passe au rouge de
  la même façon et affiche le nombre de questions urgentes.
- Seules comptent les questions non bloquantes de cette conversation. Les
  cartes qu’un turn attend gardent le bouton **❓** [plus haut](#where). Une vue
  partagée en lecture seule n’a pas de 📓.

<a id="notebook-list"></a>

### La liste

Un clic sur 📓 ouvre la liste en dessous, avec un titre comme **📓 Questions ·
1 urgent · 3 open** (Questions · 1 urgente · 3 ouvertes) :

- les questions en attente, les urgentes d’abord, chaque groupe de la plus
  récente à la plus ancienne. Chacune est la carte entière : la question, la
  recommandation de l’agent, ses **Details** (Détails) déjà dépliés, les
  options, un champ *Or type an answer…* (Ou saisissez une réponse…),
  ou *Your answer…* (Votre réponse…) quand la question n’a pas d’options,
  **Answer** (Répondre) et **Dismiss** (Ignorer) ;
- sous **Answered in the last day** (Répondues dans la dernière journée), les
  questions qui ont reçu une réponse ou ont été ignorées, retirées ou annulées
  dans les dernières 24 heures, chacune avec son issue, comme *Answered: Option B*
  (Répondu : Option B).

Répondre laisse la liste ouverte, vous pouvez donc traiter plusieurs questions
à la suite. Un pli **Details** que vous refermez reste fermé tant que la liste
est ouverte. **✕**, Esc, un clic hors de la liste ou l’ouverture d’une autre
conversation la ferme.

<kbd>Ajouté en 0.9.32</kbd> Le haut de la liste propose **Unanswered** (Sans réponse), qui
masque ce qui a reçu une réponse dans la dernière journée, et **➖** / **➕**,
qui replient chaque question sur une ligne et les rouvrent. Les deux sont
partagés avec l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#filters) : une carte
repliée ici l’est aussi là-bas. Tant que le pointeur ou le focus est dans la
liste, elle ne bouge plus quand l’en-tête au-dessus d’elle change ; elle est
replacée dès que vous la quittez.

Sur un téléphone, d’une largeur de 680 pixels ou moins ou tenu à
l’horizontale, la liste occupe toute la largeur sous l’en-tête, au-dessus d’une
page assombrie, et un appui sur la partie assombrie la ferme. Les boutons
d’option, **Answer** et **Dismiss** prennent la moitié de la largeur, l’autre
moitié reste donc libre pour faire défiler.

<a id="notebook-line"></a>

### Une ligne dans le turn qui a posé la question

La question s’affiche comme une ligne dans la bulle du turn qui l’a posée : en
direct pendant que ce turn tourne, puis dans sa réponse. Tant qu’elle attend,
la ligne se lit **📓 Question for you** (Une question pour vous), avec
**· urgent** (urgente) pour une question urgente. Ensuite elle se lit
**📓 Answered: …** (Répondu : …) avec l’option ou le début de votre réponse,
**📓 Dismissed** (Ignorée) ou **📓 Withdrawn** (Retirée). Un appui sur la ligne
ouvre 📓 sur cette question. Avant 0.9.22, les cartes entières se trouvaient à
la fin de la conversation. <kbd>Ajouté en 0.9.32</kbd> Quand une telle ligne au-dessus de
vous change, de l’attente à *Answered: …*, le texte que vous lisez ne bouge
plus.

Une question en attente dont le turn n’est pas sur la page se présente à la
place comme une ligne à la fin de la conversation : une question posée pour une
autre session, une question reprise par un [compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29),
et une question posée avant 0.9.22.

<a id="notebook-inbox"></a>

### Depuis l’Inbox

Dans l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#inbox), le lien de session
d’une question de ce relais ouvre cette session avec 📓 ouvert sur la question.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | Cartes |
|---|---|
| Claude, Claude Cloud | Choix, réponses multiples et plusieurs questions, une carte après l’autre. Claude Cloud demande aussi la permission d’outil avec **Allow** et **Deny**. <kbd>Ajouté en 0.9.22</kbd> Claude et Claude API soumettent un appel réservé à une personne à un [Safety check](#safety-check). |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude, Safety check compris. |
| GitHub Copilot et OpenAI | Choix et réponses multiples, avec l’interrupteur **Select several** ; une question à la fois. Un formulaire, quand un serveur d’outils connecté demande une saisie structurée. Copilot en mode *ask* demande la permission d’outil avec **Approve** et **Deny**. |
| Cursor | Choix, réponses multiples et jusqu’à quatre questions, une carte après l’autre. |
| Grok | Pas de cartes. Son protocole d’agent n’a aucun moyen de poser une question : un agent Grok pose donc la question dans le texte de sa réponse et attend votre message suivant. |

L’outil par lequel chaque fournisseur pose ses questions, et ses paramètres,
sont dans le [tableau de la page ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29#by-provider).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/question-cards/">oar.sh/fr/docs/conversation/question-cards/</a>. Les modifications faites ici sont écrasées.</sub>
