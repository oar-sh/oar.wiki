<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Grok) · [Deutsch](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Le fournisseur Grok pilote la Grok CLI sur la machine du relais. Grok utilise le
compte sur lequel la CLI est connectée, et vous pouvez installer la CLI et vous
connecter depuis le navigateur. <kbd>Ajouté en 0.9.41</kbd> Vous pouvez aussi enregistrer une
clé d’API xAI dans OAR (voir [La clé d’API xAI](#api-key)).

Grok n’a ni [cartes de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29), ni [pilotage](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#sending), ni mode plan qu’OAR puisse faire respecter.
Le tableau de tous les fournisseurs se trouve dans
[Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#matrix).

<a id="need"></a>

## Ce qu’il vous faut

- La Grok CLI (`grok`) sur la machine où tourne le relais. OAR peut l’installer
  pour vous (voir [La ligne de la Grok CLI](#cli)).
- Un compte Grok, connecté sur cette machine. Vous pouvez vous connecter depuis le
  navigateur (voir [La connexion](#sign-in)) ou en lançant `grok login` sur la
  machine. La CLI garde la connexion dans `~/.grok/auth.json`. <kbd>Ajouté en 0.9.41</kbd> Ou
  une clé d’API xAI, enregistrée dans le même onglet (voir [La clé d’API
  xAI](#api-key)) ou définie comme `XAI_API_KEY` dans l’environnement du relais.

La ligne **Grok CLI** cherche `grok` dans le `PATH` du relais, puis dans
`~/.grok/bin`, `~/.local/bin` et `/usr/local/bin`. Les sessions, la connexion et
la découverte des modèles lancent `grok` depuis le `PATH`, ou le binaire indiqué
dans `GROK_CLI_COMMAND` (voir [Variables d’environnement](#environment)).

<a id="cli"></a>

### La ligne de la Grok CLI

En haut de [**Settings → Providers → Grok**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#grok) (Réglages → Fournisseurs → Grok), une ligne **Grok CLI** indique si
la CLI est installée. Si c’est le cas, la ligne affiche la version, son
emplacement, la façon dont elle a été installée et si elle est à jour, par exemple
`1.0.13 · ~/.grok/bin/grok · native · up to date`, ou `update available (…)`
quand une version plus récente existe. Ses boutons dépendent de l’état :

| Bouton | Quand | Ce qu’il fait |
|---|---|---|
| **Install** (Installer) | Aucune CLI trouvée | Vous demande de confirmer, en nommant la commande et le dossier où elle écrit, puis lance l’installateur de xAI lui-même avec l’utilisateur du relais. Sous Linux et macOS, c’est `curl -fsSL https://x.ai/cli/install.sh \| bash`, dans `~/.grok/bin` ; sous Windows, `irm https://x.ai/cli/install.ps1 \| iex`. |
| **Update** (Mettre à jour) | CLI trouvée | Vous demande de confirmer, puis lance `grok update`. Il ne relance pas l’installateur. |
| **Cancel** (Annuler) / **Dismiss** (Ignorer) | Pendant une exécution / une fois qu’elle est finie | Arrête l’exécution / efface le résultat. |

La sortie s’affiche en continu dans le panneau sous **Install log** (Journal d’installation), y compris
sur les autres appareils. Une seule installation tourne à la fois sur le relais,
et une installation qui dure plus de 10 minutes est arrêtée. Les commandes sont
figées dans le relais et ne tournent jamais avec `sudo`. Après une installation
ou une mise à jour, les nouvelles sessions utilisent aussitôt le nouveau binaire,
et le relais s’en souvient d’un redémarrage à l’autre ; les sessions en cours
gardent celui avec lequel elles ont démarré. Voir aussi
[Installer ou mettre à jour la CLI d’un fournisseur](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#cli).

<a id="setup"></a>

## L’activer

Grok est désactivé par défaut. Ouvrez **Settings → Providers → Grok**. Sous **Grok** :

| Contrôle | Par défaut | Ce qu’il fait |
|---|---|---|
| **Enable Grok for New Chat model selection** (Activer Grok dans le choix du modèle des nouveaux chats) | Désactivé | Fait de Grok un choix dans **New Chat** (Nouveau chat) et lance la découverte des modèles. Prend effet dès que vous l’activez. |

<kbd>Ajouté en 0.9.43</kbd> Il n’y a plus de **Grok model ID** (ID de modèle Grok) ni de
**Save Grok settings** (Enregistrer les réglages Grok) : un chat démarre sur le
modèle qu’il nomme. Avant 0.9.43, l’ID de modèle fixait le modèle par défaut,
`grok-4.5`.

Une ligne sous les contrôles indique dans quel état se trouve Grok. Désactiver
Grok le retire de **New Chat**. <kbd>Ajouté en 0.9.30</kbd> Cela ne déplace aucune
conversation : une conversation qui n’a pas encore envoyé de message garde
elle aussi Grok. Avant 0.9.30, celles-ci passaient sur Copilot, et activer Grok faisait
passer sur Grok les chats Copilot vides. Voir
[Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#switched-off).

Plus bas dans le même panneau se trouve **Grok monthly plan allowance** (Allocation mensuelle du forfait Grok) (voir
[Consommation](#usage)).

<a id="sign-in"></a>

## La connexion

Sous la ligne de la CLI, la ligne du compte indique l’état du compte. Une fois
connectée, elle affiche ce que donnent les informations de facturation de la CLI,
par exemple `70% of weekly quota used`, précédé d’un nom de produit quand il y en
a exactement un. Déconnectée, elle affiche `Not signed in`. Un token arrivé à
expiration affiche `token expired, may need a new
sign-in` ; la CLI le renouvelle normalement d’elle-même. La ligne ne reconnaît
qu’une connexion faite avec la CLI.

<a id="credential"></a>

### Quel identifiant est utilisé

<kbd>Ajouté en 0.9.41</kbd> Un chat Grok se connecte avec le premier de ceux-ci qui existe :

1. la **xAI API key** (Clé d’API xAI) enregistrée dans **Settings → Providers → Grok**
   (voir [La clé d’API xAI](#api-key)) ;
2. `XAI_API_KEY` dans l’environnement du relais ;
3. le `grok login` de l’hôte.

Sous tmux (Linux, macOS), sans aucune des deux clés, un `XAI_API_KEY` dans votre
`~/.profile` ou dans l’environnement du serveur tmux passe avant la connexion.
L’onglet ne voit pas cette clé et nomme toujours la connexion.

La ligne sous le champ de la clé dit si une clé est enregistrée et quel identifiant
est utilisé : `In use: the saved xAI API key.`, `In use: XAI_API_KEY in the relay's environment.`
ou `In use: the host's grok login.` Sans aucun, elle indique
`No Grok credential found on the relay: …`.

<a id="api-key"></a>

### La clé d’API xAI

<kbd>Ajouté en 0.9.41</kbd> Sous la ligne du compte, le champ **xAI API key** prend une clé de la
console xAI. Collez-la et appuyez sur **Save key** (Enregistrer la clé). Une clé doit
compter 8 à 512 caractères ASCII imprimables, sans espace ; toute autre est refusée
avec `The xAI API key has an invalid format`. Une fois une clé enregistrée, le champ
affiche `Key saved — paste a new one to replace it`, et **Remove saved key**
(Supprimer la clé enregistrée) apparaît ; il demande d’abord.

- **La clé reste sur le relais.** La page apprend seulement si une clé est
  enregistrée ; la clé n’est jamais réaffichée. Ce qu’affiche l’agent d’un chat Grok
  la perd, comme pour les clés DeepSeek et Claude API, et une découverte des modèles
  échouée ne la cite pas non plus.
- **Elle n’atteint que les chats Grok.** Comme `XAI_API_KEY` dans l’environnement du
  relais, elle va aux seuls workers Grok, sous tmux par un fichier que seul
  l’utilisateur du relais peut lire (voir [Variables
  d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#workers)).
- **Enregistrer une autre clé ou la supprimer** redémarre les chats Grok en cours à
  leur prochain message.
- **Dans un conteneur**, la clé enregistrée peut tenir lieu de `XAI_API_KEY` dans
  l’environnement du conteneur.

La ligne du compte et la barre hebdomadaire de Check Usage lisent toujours la seule
connexion de la CLI.

<a id="login"></a>

### Sign in (Se connecter)

1. Appuyez sur **Sign in**. Le relais lance `grok login --device-auth` sur sa machine.
2. Le panneau indique `Starting the Grok sign-in on the relay host…`, puis affiche
   le lien de connexion x.ai avec un bouton **Copy link** (Copier le lien), et à
   côté le code, sous la forme `XXXX-XXXX`.
3. Ouvrez le lien sur n’importe quel appareil, par exemple un téléphone, et
   confirmez dans le navigateur. Vérifiez que le code affiché par le navigateur
   est bien celui du panneau. Le code fait déjà partie du lien : vous ne tapez rien.
4. Le panneau passe de lui-même à `Signed in to Grok.` et, un instant plus tard,
   la zone de connexion se replie. Rien n’est recollé dans OAR : la CLI attend
   x.ai et termine d’elle-même. Une nouvelle découverte des modèles est lancée :
   vous n’avez donc pas à redémarrer le relais.

**Cancel** abandonne la connexion. Une connexion inachevée prend fin au bout de
10 minutes avec `Grok login timed out after 600s`. Une seule tourne à la fois sur
un relais, et chaque navigateur ouvert la voit : vous pouvez donc la commencer
sur un appareil et la terminer sur un autre. En cas d’échec, le panneau affiche
l’erreur et un bouton **Dismiss**.

<a id="logout"></a>

### Sign out (Se déconnecter)

**Sign out** ouvre une confirmation qui nomme le compte et indique combien de
workers Grok tournent. Confirmez avec **Sign out**. Les nouveaux turns Grok
échouent alors jusqu’à ce que vous vous reconnectiez. Le bouton est désactivé
pendant une connexion en cours ou quand aucun compte n’est connecté.

Les sessions Grok en cours gardent l’ancien compte jusqu’à ce que leur processus
worker se termine. Les nouvelles sessions utilisent le nouveau compte.

<a id="failure-buttons"></a>

### Sur une réponse en échec

Quand un turn échoue parce que la CLI manque ou n’est pas connectée, la réponse
en échec porte des boutons qui mènent à la solution :

| La réponse indique | Boutons |
|---|---|
| `Grok CLI was not found on PATH. Install it from Settings → Providers → Grok.` | **Install Grok CLI** (Installer Grok CLI) (ouvre la même confirmation que le bouton **Install**), **Grok settings** (Réglages Grok) |
| `Grok authentication failed. Sign in from Settings → Providers → Grok, or run `grok login` on the relay host / set XAI_API_KEY.` | **Sign in to Grok** (Se connecter à Grok) (ouvre les réglages et lance la connexion), **Grok settings** |

Renvoyez le message une fois l’installation ou la connexion terminée.

<a id="models"></a>

## Modèles

Activer Grok découvre les modèles que propose la CLI et les ajoute aux
sélecteurs. Le relais interroge la CLI quand vous activez Grok, après une
connexion et après une installation depuis le panneau. <kbd>Ajouté en 0.9.43</kbd> Si la CLI
n’en annonce aucun, la liste qu’avait le relais reste ; avant 0.9.43, seuls
`grok-4.5` et votre ID de modèle étaient alors proposés. Dans [**Select Models**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models) (Sélectionner des modèles),
l’onglet **Grok** choisit lesquels apparaissent dans la zone de saisie, et **💾 Save
enabled models** (Enregistrer les modèles activés) enregistre ce choix. Avant 0.9.43, le modèle par défaut restait toujours activé.

<a id="fixed"></a>

### Le modèle est fixe

Une conversation Grok garde un seul modèle. Le modèle que vous choisissez dans **New Chat** est transmis
à la CLI au démarrage de la session, et la CLI ne peut pas changer de modèle en
cours de session. Une fois le premier message envoyé, la zone de saisie fige le
champ **Model** (Modèle), et le relais refuse un autre modèle avec *Grok model switching requires creating
a new Grok conversation*. Pour utiliser un autre modèle, démarrez une autre conversation.
Voir [Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider).

<a id="effort"></a>

### Effort de raisonnement

Le champ d’[effort de raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#effort) propose `none`, `low`, `medium` et `high`, plus tout
autre niveau que la CLI annonce pour le modèle. OAR envoie le niveau choisi (sauf
`none`) avec chaque message, à titre d’indication. Un build de la CLI qui ne le
prend pas en charge l’ignore : ne comptez donc pas sur lui pour changer la réponse.

<a id="features"></a>

## Ce qui marche et ce qui ne marche pas

- **Streaming, raisonnement et Stop.** La réponse et le raisonnement de l’agent
  s’affichent en direct. [**Stop**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stop) (Arrêter) annule le turn.
- **Permissions.** OAR répond à chaque demande de permission de l’agent par
  *allow once* (autoriser une fois), dans tous les modes. On ne vous demande rien.
- **Cartes de question.** Il n’y en a pas : le protocole de Grok n’a aucun moyen
  de vous poser une question. L’agent ne peut que demander dans le texte de sa
  réponse et attendre votre message suivant. Voir
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29).
- **Modes du relais.** *ask*, *autopilot* et *plan* parviennent à l’agent sous la
  forme d’une ligne `[Relay mode: ...]` devant votre message, ajoutée quand le
  mode change. Rien ne les fait respecter. Voir [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#grok).
- **Tableau de plan.** En mode *plan*, un tableau [**Plan ready for review**](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) (Plan prêt à relire) apparaît quand
  la réponse finale contient au moins deux lignes qui ressemblent à des étapes de
  plan. Il n’y a pas d’outil de plan à attendre.
- **Pas de pilotage.** Un message envoyé pendant un turn attend derrière lui, et le
  bouton d’envoi affiche **Queue** (Mettre en file). Voir
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29).
- **Les outils d’agent d’OAR.** Grok reçoit `preview` et, quand un relais est
  associé ou que les sessions d’agent sont activées, `relay_tool`, d’un petit
  serveur MCP qu’OAR attache à chaque session Grok. La Grok CLI les nomme
  `oar__preview` et `oar__relay_tool`. <kbd>Ajouté en 0.9.32</kbd> Le premier prompt d’un
  nouveau chat attend que ce serveur soit connecté, 10 secondes au plus, si bien
  que le premier appel n’échoue plus, et la CLI transmet en entier les résultats
  d’outil jusqu’à 65 536 octets, là où elle les coupait à 20 000 et enregistrait
  le reste dans un fichier. Avec `OAR_MCP_SERVER=0`, le
  serveur n’est pas attaché : il n’y a pas de `relay_tool`, et l’agent apprend à
  la place comment appeler l’API d’aperçu. Voir
  [Outils d’agent → Par fournisseur](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29#by-provider). Une
  conversation Grok peut aussi être
  [surveillée](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) par un autre agent.
- **Pièces jointes.** Les fichiers parviennent à l’agent sous la forme d’une ligne
  `[Attached file: <path>]` après votre texte, pas sous forme de contenu. L’agent
  doit lire le fichier lui-même.
- **Subagents.** Un appel d’outil task ou agent de Grok s’affiche comme une puce de [subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29)
  avec son état. <kbd>Ajouté en 0.9.46</kbd> Les subagents que Grok démarre lui-même
  s’affichent comme des exécutions de subagent dans la bulle du turn et comme
  des lignes dans le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel).
  La ligne d’un subagent en arrière-plan reste après la fin du turn jusqu’à ce
  que le subagent ait terminé ; sa console et son exécution dans la
  visionneuse de subagent contiennent alors la sortie finale, et sa fin
  arrive comme un avis, comme pour les autres tâches de fond. L’attente des
  subagents se lit *Waiting for N sub-agents* dans l’activité. Leurs lignes
  dans le panneau des tâches n’ont pas de **Stop** : Grok n’offre aucun
  moyen d’arrêter un seul subagent. Leurs exécutions dans la bulle du turn
  affichent **Stop** comme tout subagent en cours ; si on appuie dessus
  pendant que le turn tourne, le worker Grok le refuse, le bouton devient
  **Stop unavailable** (Arrêt indisponible) et le subagent continue (voir
  [Arrêter un subagent](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29#stopping)). Fermer l’agent Grok met fin aux subagents encore ouverts.

- **Tâches de fond.** <kbd>Ajouté en 0.9.12</kbd> Le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) liste chaque terminal que
  l’agent ouvre et qui tourne plus de deux secondes, sous forme de ligne **Bash**
  avec **Stop** et une [console](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#console) de sa sortie. La ligne quitte le panneau quand
  l’agent en a fini avec le terminal ou que la commande se termine. [**Background task
  timeout**](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#timeout) (Délai des tâches de fond) ne s’applique pas à Grok.
- **Contexte.** Le [bouton **🧠**](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog) affiche les tokens du dernier turn (entrée, cache,
  sortie). Il ajoute un pourcentage de la fenêtre quand la taille de la fenêtre du
  modèle est connue. Il n’y a pas de catégories.
- **Compactage.** OAR ne règle ni n’affiche de compactage automatique et n’a pas
  de réglage de fenêtre pour Grok. Voir
  [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#by-provider).
- **Le silence et le plafond par turn.** Un turn qui reste silencieux trop
  longtemps échoue : 120 s quand rien n’est en cours, 300 s pendant une requête au
  modèle, 30 min pendant qu’un outil tourne. Le silence n’est pas compté tant que
  l’agent attend un appel `relay_tool`, ou une commande que le relais exécute pour
  lui et qui a affiché quelque chose au cours des 5 dernières minutes. Le turn
  est aussi plafonné par [**Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Durée maximale d’un turn), compté à partir du
  début du prompt, et un turn Grok qui l’atteint échoue au lieu de retourner dans
  la queue. Les fenêtres, comment les changer et le plafond sont décrits dans
  [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).
- **Après un redémarrage.** Le relais enregistre l’id de session Grok et charge
  cette session quand le worker redémarre. Si la CLI ne peut pas la charger, une
  note le signale et le turn démarre une nouvelle session sans le contexte
  antérieur. Voir
  [Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#by-provider).
- **Consommation.** Les réponses Grok n’ont pas de ligne de consommation ; voir [Consommation](#usage).

<a href="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/grok-subagents.png?v=0.9.46"><img src="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46" alt="Une conversation Grok dans OAR avec un turn en cours : deux lignes d’outil spawn_subagent, Waiting for 2 sub-agents et les deux exécutions de subagent dans la bulle du turn ; en dessous, le panneau des tâches de fond est ouvert avec les deux subagents en lignes, grok-4.5, Subagent et leur durée, sans Stop"></picture></a>

<a id="usage"></a>

## Consommation

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#grok) (Vérifier la consommation) a une carte **Grok** tant que Grok est activé. Elle affiche :

- **Weekly plan usage** (Consommation hebdomadaire du forfait), une barre de
  pourcentage en direct avec la date de réinitialisation, lue avec la connexion
  de la CLI. Sans connexion CLI, la barre manque et la carte affiche les
  estimations ci-dessous.
- **Latest turn** (Dernier turn) : le coût (une estimation), le modèle, les tokens
  en entrée, en sortie, en cache et de raisonnement, le temps passé dans l’API et
  le nombre de turns de l’agent, ainsi qu’une ventilation
  **By model (last turn)** (Par modèle, dernier turn).
- **Current cycle (local)** (Cycle en cours, local) : dépenses estimées, turns
  suivis et tokens depuis la dernière réinitialisation de la facturation, additionnés à
  partir des turns Grok de ce relais.

La carte renvoie vers la console xAI. Les coûts proviennent du propre rapport de
l’agent et sont indiqués comme des estimations.

<kbd>Ajouté en 0.9.20</kbd> La carte a aussi les [sections Tokens](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#tokens) qu’a chaque onglet : les turns Grok de ce relais pour aujourd’hui, ce mois-ci et depuis le début, et par modèle, avec à part les écritures en cache et les lectures en cache.

<a id="allowance"></a>

### Allocation mensuelle

Grok ne communique pas les crédits restants à OAR : OAR peut donc comparer sa
propre estimation à un budget que vous lui donnez. Sous **Grok monthly plan allowance** :

| Contrôle | Par défaut | Ce qu’il fait |
|---|---|---|
| **Monthly allowance (USD)** (Allocation mensuelle, USD) | vide | Votre budget mensuel. Avec lui, la carte ajoute une jauge **Estimated monthly spend** (Dépenses mensuelles estimées). Vide ou `0` signifie aucune allocation. |
| **Billing resets on day of month** (Jour du mois où la facturation repart) | `1` | Le jour où le cycle commence, de 1 à 31. |
| **Save allowances** (Enregistrer les allocations) | | Enregistre les deux champs. |
| **Reset tracked spend** (Réinitialiser les dépenses suivies) | | Après une confirmation, efface les dépenses comptées pour le cycle en cours. Utilisez-le après un changement de forfait ou de compte. |

<a id="environment"></a>

## Variables d’environnement

Définissez-les dans l’environnement dans lequel démarre le relais.

| Variable | Ce qu’elle fait |
|---|---|
| `GROK_CLI_COMMAND` | Le binaire Grok à utiliser à la place de `grok` depuis le `PATH`. Une installation ou une mise à jour depuis le panneau la définit pour vous. `GROK_COMMAND` est lue quand elle n’est pas définie. Les sessions, la connexion et la découverte des modèles l’utilisent ; la ligne **Grok CLI** non. |
| `OAR_MCP_SERVER` | `0` empêche OAR d’attacher son serveur MCP : Grok n’a alors pas de `relay_tool` et reçoit les instructions d’aperçu sous forme de texte. |
| `GROK_MAX_MCP_OUTPUT_BYTES` | <kbd>Ajouté en 0.9.32</kbd> Le nombre d’octets d’un résultat d’outil que la CLI transmet en entier. OAR définit `65536`, sauf si l’environnement du worker contient déjà cette variable, ou `MAX_MCP_OUTPUT_BYTES`. |

Les fenêtres de silence ont leurs propres variables, listées dans
[Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).

`XAI_API_KEY` est lue par la Grok CLI. <kbd>Ajouté en 0.9.41</kbd> Le relais la transmet aux
seuls workers Grok, sous tmux aussi ; les autres workers ne la reçoivent plus. Une
clé enregistrée dans l’onglet passe avant (voir [Quel identifiant est
utilisé](#credential)). La ligne du compte et la barre hebdomadaire l’ignorent.
Avant 0.9.41, le relais ne la transmettait à aucun worker sous tmux, et sans tmux
à tous.

<a id="limits"></a>

## Limites

- Le modèle est fixe par conversation, et un autre compte ne s’applique qu’aux
  nouvelles sessions.
- La connexion utilise uniquement le flux par code d’appareil ; les connexions de
  la CLI par rappel dans le navigateur et pour entreprise ne sont pas proposées.
- Il n’y a pas de bouton de désinstallation ni de moyen d’épingler une version de la CLI.

<a id="troubleshooting"></a>

## Dépannage

Une réponse en échec se termine par `Error code: relay.<code>.` ; les codes
ci-dessous en sont la partie stable.

| Problème | Que faire |
|---|---|
| Grok n’apparaît pas dans **New Chat** | Activez **Enable Grok for New Chat model selection** dans **Settings → Providers → Grok**. |
| La ligne de la CLI indique **Not installed** (Non installé) | Appuyez sur **Install**, ou placez `grok` dans le `PATH` du relais, puis rouvrez les réglages. `GROK_CLI_COMMAND` seule ne change pas la ligne. |
| `Grok CLI was not found on PATH` (`relay.grok-cli-missing`) | Appuyez sur **Install Grok CLI** sous la réponse en échec. Aucun redémarrage du relais n’est nécessaire. Tout autre échec dont le texte contient « not found » ou « spawn » s’affiche aussi de cette façon : si la CLI est installée, lisez plutôt l’erreur propre à la CLI. |
| `Grok authentication failed` (`relay.grok-authentication-failed`) | Appuyez sur **Sign in to Grok** sous la réponse en échec et confirmez le code dans un navigateur. Une session en cours garde son ancien token jusqu’à ce que son worker se termine ; renvoyez le message après vous être connecté. |
| La ligne du compte indique `Not signed in` | Appuyez sur **Sign in**. |
| `Grok login timed out after 600s` | Personne n’a confirmé le code en 10 minutes. Appuyez de nouveau sur **Sign in**. |
| `Grok login exited with code …` | La CLI a refusé ou a échoué ; le texte qui suit est la dernière sortie de la CLI. Appuyez sur **Dismiss**, puis de nouveau sur **Sign in**. |
| `Grok model discovery failed. Cached Grok models were kept: …` | Un avis après **Refresh** (Actualiser) dans **Select Models**. La CLI n’a pas répondu dans les 20 secondes, ou elle est déconnectée. Connectez-vous, puis désactivez et réactivez Grok, ou appuyez de nouveau sur **Refresh**. |
| `Grok model switching requires creating a new Grok conversation` | Le modèle est fixe. Démarrez une nouvelle conversation Grok avec le modèle voulu. |
| `the Grok runtime sent nothing for 120s…` (`relay.grok-turn-stalled`) | La fenêtre de silence est écoulée. Renvoyez le message. |
| `grok turn exceeded the 60-minute turn ceiling` (`relay.grok-turn-stalled`) | **Max turn duration** a été atteinte. Envoyez un nouveau message, ou augmentez le réglage. |
| `System note: the previous Grok session could not be restored…` | La CLI n’a pas pu charger la session enregistrée. Le turn a démarré à neuf, sans le contexte antérieur. |
| L’agent pose une question et rien ne se passe | Il n’y a pas de cartes sur Grok. Répondez dans la zone de saisie. |
| `Error code: relay.grok-turn-error` | Toute autre erreur de la CLI, précédée de son propre texte. Renvoyez le message ; si l’erreur se répète, vérifiez la CLI sur la machine du relais. |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/providers/grok/">oar.sh/fr/docs/providers/grok/</a>. Les modifications faites ici sont écrasées.</sub>
