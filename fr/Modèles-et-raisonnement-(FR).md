<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Models-and-reasoning) · [Deutsch](https://github.com/oar-sh/oar/wiki/Modelle-und-Reasoning-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Modelos-y-razonamiento-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%8E%A8%E8%AB%96-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8E%E6%8E%A8%E7%90%86-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E6%A8%A1%E5%9E%8B%E8%88%87%E6%8E%A8%E7%90%86-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Deux choix déterminent ce que coûte un turn et sa qualité : le modèle, et la
quantité de raisonnement. Vous faites les deux dans la boîte de dialogue **New chat** (Nouveau chat), puis de nouveau dans les
[réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings) de la zone de saisie
avant chaque message. Cette page présente les sélecteurs, l’origine de la liste
de modèles de chaque fournisseur et le sens des valeurs d’effort. La mise en
place des fournisseurs se trouve sur leurs pages, et la boîte de dialogue champ
par champ dans
[Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#dialog).

<a id="where"></a>

## Où choisir

| Endroit | Ce que vous réglez |
|---|---|
| Boîte de dialogue **New chat** | Le modèle et le réglage **Reasoning effort** (Effort de raisonnement) d’une conversation qui n’existe pas encore. |
| **Model** (Modèle) dans les réglages **⚙** de la zone de saisie | Le modèle du prochain message. |
| **Effort** dans les mêmes réglages | L’effort de raisonnement du prochain message. Son infobulle indique **Reasoning effort** ; les modèles d’image l’appellent **Quality** (Qualité). |
| **Context window** (Fenêtre de contexte) dans les mêmes réglages | La taille de contexte du modèle, quand le modèle en a plusieurs. Pour les modèles d’image, c’est **Image size** (Taille de l’image). |
| **🤗 Select Models** (Sélectionner des modèles) dans le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu) de la conversation | Quels modèles apparaissent dans toutes ces listes. |

<kbd>Ajouté en 0.9.21</kbd> Le libellé de la zone de saisie affiche le modèle et l’effort,
par exemple `🔒 Opus 5.5 · high · Auto` ; un appui sur l’un ou l’autre ouvre
les réglages sur ce champ. Voir [La zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings).

Une conversation utilise un seul fournisseur : la zone de saisie ne liste donc
que les modèles que ce fournisseur sert. Le modèle et l’effort valent par
message : le choix que vous faites avant d’envoyer est celui avec lequel part ce
message. Une conversation se souvient de son dernier modèle et de son dernier
effort, et le navigateur se souvient des derniers que vous avez choisis, où que
ce soit. Un nouveau chat part de ceux du navigateur. Si un effort mémorisé n’est
pas proposé par le modèle vers lequel vous passez, l’effort le plus proche que
propose ce modèle prend sa place ; **Ultracode** n’est jamais choisi de cette
façon.

Sur une conversation qui n’a pas encore de message, le champ **Model** propose aussi
**Auto**, là où le fournisseur l’a. Après le premier message, **Auto** est
désactivé, avec l’infobulle « Auto is available only for a new conversation ».

<a id="mid-conversation"></a>

### Le modèle peut-il changer en cours de conversation ?

Cela dépend du fournisseur. Là où il est figé, le champ **Model** affiche le
modèle comme une entrée verrouillée (🔒) qu’on ne peut pas changer.

| Fournisseur | Changer de modèle entre deux messages |
|---|---|
| GitHub Copilot | Oui. |
| OpenAI | Jusqu’au premier message. Ensuite, le modèle est figé. |
| Claude | Oui. |
| Claude API <kbd>Ajouté en 0.9.18</kbd> | Oui. Un [changement de facturation](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing) garde le modèle, et il est refusé quand l’autre côté ne le liste pas. |
| Claude Cloud | Oui. Le bac à sable change avant le message suivant. |
| Cursor | Oui. |
| Grok | Non. Le modèle est fixé à la création du chat. |
| DeepSeek | Oui. Le Claude Code du chat redémarre avec le nouveau modèle avant le message suivant. Un modèle sans entrée d’image est refusé dès que le chat contient des images. |

OpenAI et Grok verrouillent le champ **Model** dès le premier message. Le relais
refuse un autre modèle Grok avec « Grok model switching requires creating a new
Grok conversation ». Pour utiliser un autre modèle chez un fournisseur où il est
figé, démarrez une nouvelle conversation. La note sous **Model**, dans les réglages
de la zone de saisie, nomme le modèle figé ; voir
[Un fournisseur par conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider).

<a id="select-models"></a>

## Select Models

**🤗 Select Models** (sous-titre : « Choose model variants shown in the composer
selector ») décide lesquels des modèles découverts apparaissent dans les
listes **Model**. Le choix est enregistré pour tout le relais, pas par navigateur ni
par conversation. La boîte de dialogue indique aussi quand les listes ont été
actualisées pour la dernière fois.

La boîte de dialogue a un onglet par runtime : **Copilot**, **OpenAI**, **Claude SDK**,
<kbd>Ajouté en 0.9.18</kbd> **Claude API**, **Cursor SDK**, **Grok** et <kbd>Ajouté en 0.9.17</kbd> **DeepSeek**. Un onglet est désactivé quand il n’a aucun modèle à afficher,
par exemple tant que son fournisseur est désactivé. Claude Cloud n’a pas d’onglet : sa
liste suit celle du fournisseur Claude (voir plus bas). Chaque modèle a un en-tête avec son
nom, sa fenêtre de contexte et une ligne **Reasoning** (Raisonnement) de puces, une par effort qu’il
propose. Sous l’en-tête se trouvent les lignes du modèle, avec une case à cocher.

- **💾 Save enabled models** (Enregistrer les modèles activés) enregistre les cases cochées de l’onglet ouvert. Les autres onglets gardent
  ce qu’ils avaient. Une notification indique « Saved model selection. »
- Sur un onglet de modèles Copilot, au moins un doit rester coché : « Select at
  least one model variant. »
- <kbd>Ajouté en 0.9.43</kbd> Tout modèle peut être décoché. Avant 0.9.43, un modèle Claude,
  Claude API, Cursor, Grok, DeepSeek ou OpenAI marqué **default model** (Modèle
  par défaut) était fixe et ne pouvait pas être décoché. Un modèle marqué **unavailable** (Indisponible) a été coché
  auparavant et n’est plus signalé ; il est conservé, pour qu’une mise à jour ne
  réinitialise pas votre choix.
- <kbd>Ajouté en 0.9.24</kbd> L’onglet **OpenAI** liste les modèles de la clé avec chacun une
  case à cocher, comme les autres fournisseurs. Après la mise à niveau, tous
  restent activés.
- **Refresh** (Actualiser) relit les listes de modèles, pas seulement celle de l’onglet ouvert : celle de la CLI
  Copilot, et celles de tous les autres fournisseurs activés. Une lecture OpenAI,
  Claude, Claude API, Cursor, Grok ou DeepSeek qui échoue affiche une notification comme « Claude model discovery
  failed. Cached Claude models were kept: … ».

Quand les données des modèles ne peuvent pas être chargées du tout, la zone de saisie affiche « Model metadata
is unavailable. Refresh to choose a model and reasoning effort. » avec un
bouton **Refresh models** (Actualiser les modèles), et les sélecteurs restent désactivés jusqu’à ce que cela fonctionne.

<a id="remembered"></a>

### Mémorisé par modèle <kbd>Ajouté en 0.9.24</kbd>

Chaque fournisseur se souvient de chaque modèle qu’il a proposé et de s’il est
activé.

- Un modèle que vous désactivez reste désactivé. Un modèle qui quitte la liste
  et y revient garde son état.
- <kbd>Ajouté en 0.9.43</kbd> Décocher tous les modèles n’en laisse aucun activé : aucun
  modèle par défaut ne les remplace. Avant 0.9.43, le modèle par défaut restait
  activé, et avant 0.9.24 tous les modèles étaient réactivés.
- Supprimer une clé Cursor, DeepSeek, Claude API ou OpenAI puis en ajouter une
  de nouveau retrouve les modèles tels qu’ils étaient.
- Quand tous les modèles que vous avez activés ont quitté la liste, l’onglet du
  fournisseur l’indique : <kbd>Ajouté en 0.9.43</kbd> « ⚠️ None of the models you turned on
  are offered any more. Turn on others. » Avant 0.9.43, le modèle par défaut
  les remplaçait.

Les sélecteurs affichent les mêmes modèles après la mise à niveau vers 0.9.24
qu’avant.

<a id="new-models"></a>

### Nouveaux modèles <kbd>Ajouté en 0.9.24</kbd>

Chaque onglet, Copilot et OpenAI compris, commence par l’interrupteur **Turn new
models on automatically** (Activer automatiquement les nouveaux modèles),
activé par défaut : « While this is on, a … model found from now on starts on.
A model you turned off stays off either way. » Il est enregistré avec
**💾 Save enabled models**. Les modèles qui étaient désactivés lors de la mise à
niveau restent désactivés ; seuls les modèles trouvés à partir de là suivent
l’interrupteur. Un nouveau niveau d’effort d’un modèle Copilot suit les autres
niveaux du modèle.

Une actualisation qui trouve des modèles que le relais n’a encore jamais vus
affiche pendant 10 secondes une notification, comme `2 new Cursor models (on)`,
avec plusieurs fournisseurs sur une seule ligne. Son bouton **Show** (Afficher)
ouvre **Select Models** sur le premier fournisseur nommé. Le **🤗 Select Models**
du menu `︙` porte un point, et chaque nouveau modèle une étiquette **New**
(Nouveau), jusqu’à ce que **Select Models** soit ouvert.

<a id="sources"></a>

## D’où vient chaque liste de modèles

Le relais lit la liste de chaque fournisseur, et **Select Models** la restreint.
<kbd>Ajouté en 0.9.43</kbd> Il n’y a pas de modèle par défaut : un nouveau chat ne démarre
que sur le modèle qu’il nomme, et les onglets des fournisseurs n’ont ni champ
**model ID** (ID de modèle) ni **Default model** (Modèle par défaut). La
découverte n’ajoute plus un tel modèle à la liste d’un fournisseur. Avant
0.9.43, le réglage **model ID** d’un fournisseur était son modèle par défaut,
celui avec lequel démarrait une conversation quand vous ne choisissiez rien
d’autre.

| Fournisseur | La liste vient de | Quand elle est lue |
|---|---|---|
| GitHub Copilot | La Copilot CLI installée | Quelques secondes après le démarrage du relais, par les sessions qui tournent, et sur **Refresh**. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |
| OpenAI | La liste `/models` de l’endpoint | Quand vous enregistrez la clé ou réactivez OpenAI, et sur **Refresh**. La liste est conservée quand une lecture échoue. Démarrer un chat utilise la liste enregistrée. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |
| Claude | Le Claude Agent SDK | Quand vous activez Claude, après une connexion, et sur **Refresh**. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |
| Claude API <kbd>Ajouté en 0.9.18</kbd> | Le `GET /v1/models` d’Anthropic avec la clé enregistrée | Quand vous enregistrez la clé ou réactivez Claude API, et sur **Refresh** ou le **Refresh models** de l’onglet. Jusqu’à la première lecture : la liste du fournisseur Claude. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |
| Claude Cloud | Les modèles du fournisseur Claude. Avant 0.9.43, plus le **Default model** de l’onglet | Aucune lecture propre. |
| Cursor | Le Cursor Agent SDK | Quand vous enregistrez la clé d’API ou réactivez Cursor, et sur **Refresh**. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |
| Grok | La CLI Grok | Quand vous activez Grok, après une connexion, après une installation de la CLI depuis le panneau, et sur **Refresh**. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |
| DeepSeek | La liste `/models` de DeepSeek, ses ID `deepseek-*` | Quand vous enregistrez la clé, réactivez DeepSeek ou changez son URL de base, et sur **Refresh**. Jusqu’à la première lecture : `deepseek-flash` et `deepseek-v4-pro`. <kbd>Ajouté en 0.9.24</kbd> Et par la [recherche de nouveaux modèles](#model-refresh). |

Si une lecture échoue, le relais garde la dernière liste qu’il avait. Quand c’est
la liste Copilot qui est périmée, la zone de saisie affiche une bannière, « Model list is cached from CLI;
selection may be stale. » Appuyez sur **Refresh** quand une liste semble ancienne.

La liste de Copilot commence par `auto`, puis regroupe les modèles par éditeur, la version la plus récente
en premier. Jusqu’à la première lecture, un nouveau relais propose une courte liste intégrée ; voir
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#models). Que faire quand un
modèle d’un autre fournisseur manque se trouve sur sa page :
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29), [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#models),
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#models),
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29),
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#models).

<a id="model-refresh"></a>

### Rechercher de nouveaux modèles <kbd>Ajouté en 0.9.24</kbd>

Quand **Check for new models** (Rechercher de nouveaux modèles) est activé dans
[**Settings → General → Models**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general-models) (Réglages → Général → Modèles),
ce qui est le cas par défaut, le relais demande de lui-même sa liste de modèles
à chaque fournisseur activé : une minute après son démarrage pour les
fournisseurs dont c’est le tour, puis chaque fois que la liste d’un fournisseur
est plus ancienne que **How often** (Fréquence), soit 6 h, 12 h, 24 h, 3 jours
ou 7 jours, 24 h par défaut. Claude et Grok ne sont interrogés que quand leur
CLI est installée ou qu’ils sont connectés.

- Une liste actualisée d’une autre façon, par **Refresh**, l’enregistrement des
  réglages, une connexion, ou pour Copilot la lecture qu’il fait au démarrage du
  relais, attend de nouveau un intervalle complet. <kbd>Ajouté en 0.9.30</kbd> Tant que
  Copilot est désactivé, sa liste n’est pas lue du tout.
- Une vérification échouée est retentée au plus tôt une heure après.
- Une case **Check …** (Vérifier …) par fournisseur, comme **Check Cursor**
  (Vérifier Cursor), exclut ce fournisseur. À côté se trouve sa dernière
  vérification, ou `Not set up`.

Les modèles que la vérification trouve sont annoncés comme décrit sous
[Nouveaux modèles](#new-models).

<a id="context-size"></a>

## Taille du contexte

Le champ **Context window** affiche les fenêtres qu’un modèle propose, par exemple
`400K` et `1M`. Il n’a qu’une entrée pour la plupart des modèles, et le champ se contente alors
d’indiquer la fenêtre.

Pour Claude, un modèle à long contexte comme `claude-opus-5[1m]` n’est pas listé comme un
second modèle. Choisir `1M` dans le champ fait tourner le modèle de base avec la
variante à long contexte. Le catalogue de Claude ne donne aucun chiffre pour la fenêtre
par défaut : cette entrée affiche donc `—`. Un modèle qui n’existe qu’en variante `[1m]`
ne propose que `1M`. La conversation se souvient de la fenêtre que vous avez choisie. Plus de détails sur [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#context).
<kbd>Ajouté en 0.9.18</kbd> Un chat Claude API propose `1M` pour un modèle dont Anthropic
annonce une fenêtre de 1M tokens ou plus, ou dont le fournisseur Claude liste la variante 1M ;
voir [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#models).

Pour les modèles Copilot qui ont une fenêtre à long contexte, le champ la propose comme
seconde entrée, et les détails de prix sous la zone de saisie suivent l’entrée que vous
choisissez. Le choix est enregistré avec le message. La boîte de dialogue **New chat** affiche la
fenêtre en lecture seule. Un chat Claude Cloud
n’a pas de taille à choisir ; le champ est masqué.

Un chat DeepSeek a une seule fenêtre, 1 048 576 tokens, que le champ affiche comme
`1.05M`, sans rien à choisir. Il compacte à 400K, sauf si la
[fenêtre de compactage auto](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#window) est réglée ; voir
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#folder-and-session).

<a id="effort"></a>

## Effort de raisonnement

Le champ **Effort** indique combien le modèle peut réfléchir avant de répondre. Des valeurs
plus élevées signifient plus de réflexion avant la réponse. Ses options sont celles que le modèle
choisi prend en charge : elles changent donc quand vous changez de modèle. Les valeurs ci-dessous
sont les seules qui existent ; un modèle en propose une partie :

| Valeur | Signification |
|---|---|
| `none` | Aucun effort n’est demandé. Là où le modèle liste `none`, il est envoyé tel quel ; sinon, le modèle tourne avec sa propre valeur par défaut. |
| `minimal` | Le niveau le plus bas qu’un modèle propose, en dessous de `low`. |
| `low`, `medium`, `high` | Un effort croissant. |
| `xhigh`, `max` | Les niveaux les plus élevés. |
| **Ultracode** | Claude uniquement. Voir plus bas. |

Les niveaux de DeepSeek sont `low`, `high` (par défaut) et `max`, pour tous les modèles ;
voir [plus bas](#deepseek-controls).

**default.** Un modèle qui ne peut pas désactiver le raisonnement affiche `none` comme **default** (Par défaut).
Le choisir envoie `none`, et le modèle tourne avec son propre raisonnement par défaut.
C’est le cas des modèles Cursor.

Un effort est envoyé avec chaque message. Le champ ne propose que les valeurs que le modèle
accepte. Si un message nomme un effort que le modèle n’accepte pas (un agent peut le
faire), Claude, Cursor, Grok et Claude Cloud utilisent `none`. GitHub Copilot et
OpenAI refusent le message avec une erreur. DeepSeek le ramène à ses propres niveaux.
Un message qui ne nomme aucun effort reçoit `none`, ou la première valeur de la liste si
le modèle n’a pas de `none` ; sur DeepSeek, il garde l’effort de la conversation, ou
`high`.

<a id="claude-controls"></a>

### Claude

Le champ **Effort** de Claude propose `none` et les niveaux que le modèle annonce (`low`,
`medium`, `high`, `xhigh`, `max`). `none` ne demande aucun niveau d’effort.
**Ultracode** est ajouté sur les modèles qui prennent en charge `xhigh`. Son infobulle indique
« xhigh effort plus multi-agent workflow orchestration — expect much higher
token use ». Ce n’est pas un niveau mais un mode : le relais demande un effort `xhigh` et
active l’[orchestration de workflows](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#workflows) de la session ; le quitter la désactive.

Le thinking a deux interrupteurs à lui, par conversation, dans le [panneau de contexte
**🧠**](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) : **Thinking** (Raisonnement) (activé ou désactivé, activé par défaut) et **Thinking text** (Texte du raisonnement),
qui vaut **Summarized** (Résumé) ou **Hidden** (Masqué), résumé par défaut. **Hidden** ne fait que masquer le
texte. Désactiver le thinking est le contrôle qui économise des tokens, et cela s’applique à
la session CLI suivante, pas en cours de session. Voir
[Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#thinking-control).

<kbd>Ajouté en 0.9.18</kbd> Un chat Claude API a le même champ et les mêmes contrôles. Ses niveaux
viennent de la liste de modèles d’Anthropic pour la clé : `none` et ce que le modèle
annonce, plus **Ultracode** sur les modèles `xhigh`, ou seulement `none` pour un modèle qui
n’annonce aucune prise en charge de l’effort. Voir [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#reasoning-effort).

<a id="deepseek-controls"></a>

### DeepSeek <kbd>Ajouté en 0.9.17</kbd>

Les modèles de DeepSeek réfléchissent toujours : il n’y a donc pas de `none`. Le champ propose
`low`, `high` et `max` ; `high` est la valeur par défaut. Un autre effort redémarre
le Claude Code du chat entre deux turns. Un effort venu d’ailleurs, comme
`medium`, est ramené à l’un de ces trois. Il n’y a pas de contrôles **Thinking**. La
correspondance et le reste se trouvent sur
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#reasoning-effort).

<a id="agents"></a>

## Quand un agent démarre une session

Un agent qui démarre une session sur un relais avec
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#create-session)
peut passer `model` et `effort`. S’il ne passe aucun modèle, la nouvelle
session reçoit le modèle de la session dans laquelle travaille l’agent quand le
relais cible le propose pour ce fournisseur (un modèle Claude `[1m]` correspond
à son modèle de base), pour Claude Cloud et les sessions d’image aussi.
<kbd>Ajouté en 0.9.43</kbd> Sinon rien n’est créé : « Name a model: <les ID proposés>. No
session was created. » Avant 0.9.43, le modèle par défaut de la cible prenait
sa place, et une session Claude Cloud recevait le **Default model** de l’onglet
Claude Cloud. Une session Claude Cloud ne prend aucun effort. Si la cible ne propose pas l’effort de
l’appelant pour ce modèle, la session utilise l’effort par défaut de la cible.
[`send`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#send) prend les deux mêmes
paramètres ; sans eux, la session garde son propre modèle et son propre effort.

<kbd>Ajouté en 0.9.13</kbd> Un modèle que le relais cible ne liste pas pour le fournisseur est
refusé avant que quoi que ce soit ne soit créé ou envoyé, avec les correspondances proches ; Claude
accepte aussi `opus`, `sonnet` et `haiku`, et un id Copilot accompagné de son effort,
comme `gpt-5.4-high`, tourne comme ce modèle avec cet effort. Voir [Quels
modèles sont acceptés](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#models).

<kbd>Ajouté en 0.9.13</kbd> Tout message qui arrive dans une conversation sans modèle, depuis
un agent ou un script plutôt que depuis la zone de saisie, tourne avec le modèle, l’effort et le [mode](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) de la
conversation, et ne change aucun des trois. Auparavant, une conversation Copilot recevait le premier modèle du catalogue pour
un tel message et le gardait. Quand le modèle d’une conversation Copilot a quitté le
catalogue, un tel message est refusé avec *This conversation's model "…" is no
longer available. Choose a model and send again.* (Le modèle « … » de cette conversation n’est plus disponible. Choisissez un modèle et renvoyez.) au lieu de passer à
un autre modèle.

<kbd>Ajouté en 0.9.43</kbd> Un message ne tourne jamais sur un modèle par défaut. Un message
qui ne nomme aucun modèle garde le modèle propre du chat. Un ancien chat sans
modèle propre prend, depuis l’interface web, le modèle qu’affiche la zone de
saisie. Une planification, un événement du relais ou un `send` d’un agent qui
ne nomme aucun modèle prend le modèle que les messages du chat ont nommé en
dernier ; s’il n’y en a aucun, rien ne tourne. L’envoi d’un agent vers un tel
chat Copilot est refusé aussitôt (`CONVERSATION_MODEL_REQUIRED`, « Choose a
model in ⚙ and send again. Nothing was sent. »), et le tour d’une planification
ou d’un événement du relais échoue avec « This conversation has no model of its
own, so this turn did not run. Choose a model in ⚙ and send the message
again. » Voir les [notes de mise à jour de 0.9.43](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#upgrade-0-9-43).

<kbd>Ajouté en 0.9.45</kbd> Un chat Claude, Claude API ou DeepSeek sans modèle propre
tourne sur sa préférence de modèle enregistrée. Un envoi sans modèle que le
chat propose tourne sur son modèle figé, sinon sur sa préférence
enregistrée, qui peut être tout ce qu’a un ancien chat, et le fige. Un
chat sans l’un ni l’autre est refusé avec 409 `CONVERSATION_MODEL_REQUIRED`
et les modèles de ce fournisseur, au lieu d’un 400 *Claude model is not
configured*. Un `auto` enregistré ou figé compte comme aucun modèle pour
ces fournisseurs, et démarrer un tel chat sur `auto` est refusé avec
`MODEL_REQUIRED`. Le `auto` de Copilot ne change pas.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | Liste des modèles | Changement en cours de conversation | Valeurs de raisonnement | Contrôles supplémentaires |
|---|---|---|---|---|
| GitHub Copilot | Runtime de la Copilot CLI | Oui | Ce que le runtime annonce pour le modèle : `none` et `minimal` à `xhigh`, selon ce qu’a le modèle | **Context window**, quand le modèle a une longue fenêtre |
| OpenAI | La liste `/models` de l’endpoint | Jusqu’au premier message | Selon le nom du modèle : `gpt-5*`, `codex*` : `none`, `low`, `medium`, `high`, `xhigh` ; `o1*`, `o3*`, `o4*` : `low`, `medium`, `high` ; les autres : `none` | Aucun |
| OpenAI Image | Les modèles d’image de l’endpoint | Jusqu’au premier message | **Quality** : `auto`, `low`, `medium`, `high` | **Size** (Taille) au lieu de la fenêtre de contexte |
| Claude | Claude Agent SDK | Oui | `none` et ce que le modèle annonce, plus **Ultracode** sur les modèles `xhigh` | Contexte `1M`, **Thinking**, **Thinking text** |
| Claude API <kbd>Ajouté en 0.9.18</kbd> | Le `/v1/models` d’Anthropic pour la clé | Oui | Comme Claude, d’après la liste d’Anthropic | Comme Claude |
| Claude Cloud | La liste de Claude | Oui | Rien à choisir | Aucun |
| Cursor | Cursor Agent SDK | Oui | Ce que chaque modèle annonce ; certains affichent `none` comme **default** | Aucun |
| Grok | CLI Grok | Non | Ce que le modèle annonce, sinon `none`, `low`, `medium`, `high`. Toute valeur autre que `none` est transmise à la CLI Grok comme une indication, qu’elle peut ignorer | Aucun |
| DeepSeek | La liste `/models` de DeepSeek | Oui, entre deux turns | `low`, `high` (par défaut), `max` pour tous les modèles | Aucun ; une seule fenêtre, affichée `1.05M` |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/providers/models-and-reasoning/">oar.sh/fr/docs/providers/models-and-reasoning/</a>. Les modifications faites ici sont écrasées.</sub>
