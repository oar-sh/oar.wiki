<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-plan-board) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Plan-Board-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-tablero-del-plan-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%A9%E3%83%B3%E3%83%9C%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%AE%A1%E5%88%92%E7%9C%8B%E6%9D%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%A8%88%E7%95%AB%E7%9C%8B%E6%9D%BF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Quand un agent en mode *plan* a un plan, OAR l’affiche dans un tableau : le
texte du plan et quelques boutons qui décident de la suite. Vous lisez le plan,
puis vous le faites exécuter ou vous reprenez la main. Le tableau permet de
transformer un plan en travail sans rien retaper.

Le tableau a pour titre **Plan ready for review** (Plan prêt à relire) chez tous les fournisseurs. Il se trouve dans la
réponse de l’agent, sous le texte et au-dessus de ses pièces jointes et de ses
lignes d’outils. Tant que le turn tourne encore, il se trouve dans la bulle du
turn en cours, et passe dans la réponse quand celle-ci arrive. Si la réponse
contient déjà le plan, le plan n’est affiché qu’une fois, comme réponse, et le
tableau n’ajoute que ses boutons.

Pour savoir ce qu’est le mode *plan* et avec quelle rigueur chaque fournisseur
s’y tient, voir [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29).

<a id="actions"></a>

## Les boutons

Les boutons apparaissent dans cet ordre chez tous les fournisseurs :

| Bouton | Ce qu’il fait |
|---|---|
| **Approve plan** (Approuver le plan) <kbd>Ajouté en 0.9.20</kbd> | Marque le plan comme approuvé sans lancer le travail. Envoie pour vous un message : « Plan approved by the user. Do not implement. Finish only the plan-only steps you were given, then stop. » Ce turn unique tourne en mode *agent*, parce que *plan* bloque les écritures et que le document du plan peut avoir besoin d’un commit. La session reste en *plan* : votre message suivant planifie donc à nouveau. |
| **Implement in autopilot** (Implémenter en autopilot) | Envoie pour vous un message en mode *autopilot* : « Please implement the approved plan now. » La zone de saisie passe sur **Autopilot**. |
| **Stop here and prompt myself** (S’arrêter ici, je rédige le prompt moi-même) | Envoie pour vous un message en mode *agent* : « I approved the plan. Let's proceed interactively with implementation. » La zone de saisie passe sur **Agent**. |
| **Stop here** (S’arrêter ici) | Ferme le tableau. N’envoie rien et laisse le mode tel quel (toujours *plan*). |

Les messages apparaissent dans le fil de la conversation comme vos propres
messages et s’exécutent comme des turns ordinaires. Ils utilisent le dernier
modèle de la conversation. <kbd>Ajouté en 0.9.20</kbd> Ils ne portent que leur ligne, pas le
plan : la session a écrit le plan et l’a déjà. Les cartes qui attendaient
encore quand le relais a été mis à jour vers 0.9.20 reçoivent aussi
**Approve plan**.

Le tableau n’a pas de champ pour des instructions. Pour modifier le plan, tapez
un message dans la [zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29) comme d’habitude, par exemple « Supprime l’étape 3 et utilise plutôt
le helper existant ». Si la zone de saisie est toujours sur **Plan**, l’agent révise le plan
et un nouveau tableau peut suivre.

Un tableau n’accepte qu’un seul choix. Après votre clic, les boutons laissent
place à une ligne qui indique le choix fait, par exemple `Chosen: Implement in autopilot`. Le plan
reste dans la réponse. Si le tableau a été fermé sans choix enregistré, la ligne
indique `Dismissed` ou `Closed`. Dans une [vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer), les boutons ne sont pas
affichés.

<a id="waiting"></a>

## Tant que le tableau est ouvert

Avec Claude, DeepSeek et Copilot, l’agent n’attend pas. L’outil
de plan est refusé exprès, pour que l’agent n’enchaîne pas sur
l’implémentation, et l’agent reçoit la consigne de terminer le turn par un court
message de clôture : votre décision arrive comme un nouveau message. Avec Cursor
et Grok, le tableau est construit à partir de la réponse terminée : le turn est
donc déjà fini. Ainsi, le turn est terminé quand vous voyez le tableau, et la
conversation est inactive.

Le tableau n’a pas de limite de temps et rien ne le ferme de lui-même. Il reste
jusqu’à ce que vous utilisiez un bouton ou supprimiez la conversation. Taper un
message normal ne le ferme pas, et ses boutons continuent de fonctionner
ensuite. La liste des conversations n’affiche aucun état particulier pour un
tableau en attente : la couleur du titre suit la session, comme décrit dans
[La liste des conversations](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29).

Si vous appuyez sur un bouton alors que le turn du plan tourne encore, son
message ne corrige pas le cap de ce turn : il attend et tourne comme un turn à
part une fois le turn du plan terminé.

N’importe quel appareil connecté au relais peut répondre au tableau, et chaque
page ouverte se met à jour. <kbd>Ajouté en 0.9.20</kbd> Le tableau se trouve aussi dans
l’[Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29#plan-cards), avec les mêmes
boutons. La première réponse l’emporte : une seconde est
refusée parce que le tableau n’est plus en attente.

<a id="recognized"></a>

## Comment un plan est reconnu

Un tableau de plan vient de l’une de deux sources :

- **L’outil de plan du fournisseur.** L’agent l’appelle quand il a fini de
  planifier. OAR prend le texte du plan dans l’appel.
- **Le texte de la réponse.** Quand le fournisseur n’a pas d’outil de plan, ou
  que l’outil n’a fourni aucun texte, OAR examine la réponse finale d’un turn
  en mode *plan*. Si au moins deux lignes commencent par `- `, `* ` ou un
  nombre suivi d’un point (`1. `), la réponse est traitée comme un plan et son
  texte devient le tableau. Les espaces en début de ligne ne comptent pas : les
  lignes indentées comptent donc. Un plan rédigé en prose n’obtient pas de
  tableau. <kbd>Ajouté en 0.9.26</kbd> Cette règle ne s’applique plus avec Claude, Claude
  API et DeepSeek ; voir [plus bas](#hand-over-only).

Chaque turn reçoit au plus un tableau.

<a id="hand-over-only"></a>

### Claude, Claude API et DeepSeek : seulement sur remise <kbd>Ajouté en 0.9.26</kbd>

Avec Claude, Claude API et DeepSeek, un tableau ne vient que d’un plan que
l’agent remet avec son outil de plan. Une réponse en *plan* qui se termine
sans remise n’obtient pas de tableau, même si elle contient une liste : une
session qui reste en *plan* n’a donc plus de boutons sous chaque réponse
d’état. Les tableaux qu’une version antérieure a créés à partir de telles
réponses restent en attente jusqu’à ce que vous utilisiez un bouton.

<a id="long-plans"></a>

## Les plans longs <kbd>Ajouté en 0.9.26</kbd>

Le tableau affiche le plan entier, jusqu’à 200 000 caractères. Un plan plus
long est coupé, à un saut de ligne quand c’est possible, et se termine par une
ligne qui indique combien il manque et, si l’agent en a nommé un, le fichier
qui contient le plan entier. Une coupure à l’intérieur d’un bloc de code ferme
d’abord le bloc, pour que cette ligne ne s’affiche pas comme du code. Avant
0.9.26, chaque plan était coupé à 12 000 caractères, sans marque.

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | Origine du tableau | Quand |
|---|---|---|
| GitHub Copilot et OpenAI | L’appel de sortie du plan du runtime, sinon le texte de la réponse | La règle du texte s’applique en *plan*, et en *ask* si aucune action qui modifie quelque chose n’a été approuvée pendant ce turn |
| Claude | L’outil de plan de Claude (`ExitPlanMode`) seulement | Chaque fois que l’agent remet un plan. <kbd>Ajouté en 0.9.26</kbd> La règle du texte ne s’applique plus ; auparavant, elle s’appliquait en *plan* |
| Claude API <kbd>Ajouté en 0.9.18</kbd> | Comme Claude | Comme Claude |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude | Comme Claude |
| Claude Cloud | Pas de tableau | Un chat [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29) n’a pas de modes du relais |
| Cursor | Le texte de la réponse seulement | *plan* seulement. Voir [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29) |
| Grok | Le texte de la réponse seulement | *plan* seulement. Voir [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29) |
| OpenAI Image | Pas de tableau | Les modes n’y ont aucun effet |

Avec Claude, Claude API et DeepSeek, un plan qui arrive sous forme de chemin de fichier au lieu de texte
est lu dans ce fichier. Si aucun texte de plan n’est trouvé, l’agent reçoit la
consigne de reformuler le plan complet dans son message final. <kbd>Ajouté en 0.9.26</kbd>
Cette réponse tient alors lieu de plan sur le tableau ; auparavant, la règle
du texte avait sa chance.

<a id="plan-only"></a>

## Sur une session en plan uniquement <kbd>Ajouté en 0.9.20</kbd>

Une [session en plan uniquement](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#plan-only) est
verrouillée en *plan* face aux agents. Son tableau signale **Approve plan**
comme le bouton recommandé. Avant **Implement in autopilot**, **Implement with
autopilot fleet** (Implémenter avec une flotte en autopilot) et **Stop here and
prompt myself**, qui quittent *plan*, il demande :

```text
This session is plan-only. Implement in autopilot leaves plan mode. Go on?
```

**Approve plan** et **Stop here** ne demandent jamais rien. Le verrou reste
actif après votre confirmation ; seul le mode de la session change.

<a id="notifications"></a>

## Notifications

Un plan prêt envoie une [notification push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events) intitulée **Plan ready for review**. Si
l’aperçu des messages n’est pas activé sur l’appareil, le texte est « The agent posted a board
for review. » ; avec un aperçu, elle affiche le titre du tableau. L’interrupteur
est **Boards (plan reviews)** (Tableaux, relectures de plan) sous
**Settings → Notifications** (Réglages → Notifications), activé par défaut.
Comme toute notification push, elle n’est envoyée que tant qu’aucun appareil n’a
l’app au premier plan. Voir [Settings (Réglages)](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#notifications).

<a id="transcript"></a>

## Dans le fil de la conversation ensuite

Le tableau reste dans sa réponse : le plan, puis la ligne `Chosen: ...`. Il est
rechargé quand vous rouvrez la conversation. Le message envoyé par un bouton est
un message utilisateur normal placé après lui. Après **Stop here**, il n’y a pas
de message ; le tableau affiche `Chosen: Stop here`.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/plan-board/">oar.sh/fr/docs/conversation/plan-board/</a>. Les modifications faites ici sont écrasées.</sub>
