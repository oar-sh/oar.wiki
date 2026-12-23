<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Relay-modes) · [Deutsch](https://github.com/oar-sh/oar/wiki/Relay-Modi-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Modos-del-relay-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%AC%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%BB%A7%E6%A8%A1%E5%BC%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%AD%E7%B9%BC%E6%A8%A1%E5%BC%8F-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un mode du relais indique à l’agent comment traiter votre prochain message :
demander d’abord, seulement planifier, travailler comme un agent de code
normal, ou continuer sans s’arrêter. Vous choisissez le mode dans les [réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings) de la zone de saisie pour chaque message ; vous pouvez donc planifier dans un
message et laisser l’agent implémenter dans le suivant.

<a id="modes"></a>

## Les quatre modes

| Mode | Ce que fait l’agent |
|---|---|
| *ask* | Pose des questions de clarification avant de commencer à implémenter, et ne devine pas là où une réponse changerait le résultat. |
| *plan* | Rédige un plan et ne l’implémente pas, sauf si vous le demandez. La lecture du code est autorisée. |
| *agent* | Travaille comme un agent de code interactif et utilise ses outils. Quand il a besoin d’une clarification, il la demande par une carte de question. C’est le mode par défaut. |
| *autopilot* | Agit directement sur la demande et continue. Il ne demande que lorsque votre réponse est vraiment bloquante. |

Une question, dans n’importe quel mode, s’affiche sous forme de [carte de question](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29).
Même en *autopilot*, l’agent a pour consigne de demander ainsi quand il a
vraiment besoin de vous.

En *plan*, la réponse se termine par un tableau **Plan ready for review** (Plan
prêt à relire) sous le plan, avec les actions **Approve plan** (Approuver le
plan), **Implement in autopilot** (Implémenter en autopilot), **Stop here and
prompt myself** (S’arrêter ici, je rédige le prompt moi-même) et **Stop here**
(S’arrêter ici). <kbd>Ajouté en 0.9.20</kbd> **Approve plan** exécute un turn en mode *agent*
et laisse la conversation en *plan*. Les deux suivantes règlent le mode de la conversation, *autopilot*
pour la première et *agent* pour la seconde, et envoient un message qui fait
exécuter le plan. **Stop here** n’envoie rien et laisse le mode sur *plan*. Voir
[Le tableau de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29).

<a id="choosing"></a>

## Choisir un mode

- <kbd>Ajouté en 0.9.21</kbd> Le **⚙** de la zone de saisie ouvre ses réglages, dont le
  champ **Mode** propose **Agent**, **Ask**, **Plan** et **Autopilot**. Un
  appui sur le mode dans le libellé de la zone de saisie les ouvre sur ce
  champ. Le mode s’applique au message que vous envoyez ensuite.
- Le libellé affiche le mode en dernier, après modèle · effort ;
  **Autopilot** s’y lit **Auto**.
- Vous pouvez le changer entre deux messages quelconques. Chaque message
  emporte le mode qui était sélectionné quand vous l’avez envoyé.
- Le choix est conservé par conversation. Quand vous rouvrez une conversation,
  le champ affiche le mode avec lequel elle a été utilisée en dernier.
- Une nouvelle conversation démarre avec le mode que vous avez choisi en
  dernier dans ce navigateur, ou **Agent** si vous n’en avez jamais choisi.
- Le champ est masqué dans une [vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) et dans un chat [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#limits). Un chat [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-not) affiche toujours les quatre modes, mais ils n’y ont aucun effet.

<a id="plan-only"></a>

## Sessions en plan uniquement <kbd>Ajouté en 0.9.20</kbd>

Une session peut être verrouillée en *plan* pour que les agents ne puissent
pas l’en faire sortir. Cela sert pour une session qui doit seulement
planifier, pendant que d’autres agents lui envoient des prompts ou changent
ses réglages.

- **Le régler.** Dans la [boîte de dialogue **🧠**](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog)
  de la session, activez **Plan only: agents can't take this session out of plan mode**
  (Plan uniquement : les agents ne peuvent pas faire sortir cette session du
  mode plan). L’interrupteur existe pour chaque session, et vous pouvez le
  désactiver à tout moment. Un agent peut poser le verrou avec
  [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#plan-only) quand
  vous le lui demandez. Choisir *plan* seul ne le pose jamais.
- **Ce que vous voyez.** Le libellé de la zone de saisie et son champ **Mode**
  affichent **Plan 🔒**, le champ avec une bordure en pointillés. Son infobulle indique « Mode · plan-only: agents can't take this session
  out of plan mode ».
- **Ce que les agents ne peuvent pas faire.** Un message ou un changement de
  réglages venant d’un agent qui nomme un autre mode est refusé, et rien n’est
  mis en file ni modifié. Un message qui ne nomme aucun mode tourne dans le
  mode propre de la session. Le verrou protège contre les erreurs : un agent
  peut encore le lever, mais seulement dans le même changement de réglages
  qui nomme le nouveau mode.
- **Ce que vous pouvez toujours faire.** Changer le mode vous-même, avec le
  champ **Mode** ou un bouton du [tableau de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29#plan-only).
  Le tableau demande confirmation avant un bouton qui quitte *plan*.

Un compactage conserve le verrou. Un turn interrompu par une limite
d’utilisation ou un redémarrage du relais reprend en *plan*, sauf le turn de
**Approve plan** lui-même, qui se termine en *agent*.

<a id="agent-tools"></a>

## Ce qu’un mode change pour les outils d’agent

- **`relay_tool`.** En *ask* et en *plan*, chaque action d’écriture de
  [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#approvals) (`send`,
  `create_session`, `answer_question`, `stop`, `archive`) vous consulte
  d’abord par une carte de question. En *agent* et en *autopilot*, ce n’est
  pas le cas, sauf si une autre règle de cet outil s’applique. <kbd>Ajouté en 0.9.20</kbd>
  L’agent d’une session en plan uniquement compte ici comme étant en *plan*,
  y compris pendant l’unique turn *agent* qui suit **Approve plan**.
- **Une carte de question à laquelle personne ne répond.** Une fois le délai
  de la carte écoulé, l’agent reçoit : « [No user response before timeout — continue according to the current
  relay mode.] » Ce qu’il fait ensuite dépend de l’agent et des instructions
  du mode. Le délai lui-même est décrit sur la page
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29#timeout).

<a id="by-provider"></a>

## Par fournisseur

Chaque mode est une demande faite à l’agent ; certains fournisseurs en imposent
aussi une partie. Le tableau montre comment chaque fournisseur applique un
mode.

| Fournisseur | *plan* | *ask* | *autopilot* | *agent* |
|---|---|---|---|---|
| GitHub Copilot et OpenAI | Mode plan natif, plus une instruction dans le prompt. Tout ce qui n’est pas en lecture seule est refusé. | Instruction dans le prompt. Chaque action qui n’est pas en lecture seule vous consulte d’abord. | Mode autopilot natif, plus une instruction dans le prompt. | Mode normal, plus une instruction dans le prompt. |
| Claude | Le mode de permission plan de l’Agent SDK. | Ajouté au prompt système. | Ajouté au prompt système. | Comportement par défaut. |
| Claude Cloud | Pas de modes. | Pas de modes. | Pas de modes. | Le seul mode. |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude. | Comme Claude. | Comme Claude. | Comme Claude. |
| Cursor | Le mode plan natif du SDK. | Instruction dans le texte du message. | Instruction dans le texte du message. | Par défaut, rien d’ajouté. |
| Grok | Instruction dans le texte du message. | Instruction dans le texte du message. | Instruction dans le texte du message. | Par défaut, rien d’ajouté. |
| OpenAI Image | Aucun effet. | Aucun effet. | Aucun effet. | Aucun effet. |

<a id="copilot-sdk"></a>

### GitHub Copilot et OpenAI

C’est sur ces fournisseurs que le mode tient le plus strictement. En plus de
l’instruction, OAR transmet le mode au runtime Copilot (*plan* comme mode plan,
*autopilot* comme mode autopilot, les autres comme mode interactif normal) et
tranche lui-même chaque demande de permission :

- Une demande qui ne fait que lire est approuvée dans tous les modes.
- En *agent* et en *autopilot*, tout le reste est approuvé.
- En *plan*, tout le reste est refusé. L’agent est informé que la conversation
  est en mode plan, que la lecture est autorisée, et qu’il doit plutôt décrire
  la modification ou vous demander de passer en mode agent.
- En *ask*, tout le reste affiche une carte de question, « Copilot wants to run: ...
  Approve this action? », avec **Approve** (Approuver) et **Deny** (Refuser).
  Vous pouvez taper une raison au lieu d’appuyer sur **Deny**, et l’agent la
  reçoit. Si la carte expire sans réponse, l’agent est informé que personne
  n’était disponible.

Sur ces fournisseurs, un tableau [**Plan ready**](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29#recognized) (Plan prêt) naît aussi d’une réponse en *ask*
quand rien n’a été approuvé pendant ce turn et que la réponse se lit comme un
plan.

La vérification des permissions suit le mode du message qui a ouvert le turn
en cours. Si vous envoyez un message dans un autre mode pendant que ce turn
tourne, l’agent est informé du nouveau mode, mais les approbations et les
refus restent sur le premier mode jusqu’à la fin du turn. Un message qui
franchit la limite de *plan* attend à la place ([plus bas](#changing)).

<a id="claude"></a>

### Claude

- *plan* utilise le mode de permission plan propre à l’Agent SDK ; c’est donc
  le fournisseur qui l’impose. Quand l’agent termine son plan, le tableau
  apparaît et le turn s’arrête pour votre relecture. L’agent n’enchaîne pas
  sur l’implémentation.
- *ask* et *autopilot* sont des phrases ajoutées au prompt système. *agent*
  n’ajoute rien.
- Claude exécute tous les outils sans vous consulter, dans tous les modes.
  *ask* ne transforme pas l’usage des outils en approbations ; il fait poser
  des questions à l’agent. <kbd>Ajouté en 0.9.22</kbd> La seule exception est un appel que
  Claude Code marque comme réservé à une personne, comme un `rm -rf` du dossier
  de travail : il attend sur une carte [Safety check](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#safety-check).

Un changement de mode prend effet avec le prochain message qui démarre un
turn. Un message que vous envoyez dans un turn encore en cours ne change pas
le mode, quoi qu’affiche le champ **Mode** ; le nouveau mode s’applique à partir du
turn suivant. Un message qui franchit la limite de *plan* n’est pas du tout
envoyé dans le turn en cours ([plus bas](#changing)). Le prompt système est
fixé au démarrage du processus de session.
Un passage vers *ask* ou *autopilot*, ou depuis l’un d’eux, démarre aussitôt
un nouveau processus si rien n’y tourne. Tant que des tâches de fond ou des
messages de suite en file sont actifs, le turn tourne plutôt avec le prompt
antérieur ; *ask* et *autopilot* peuvent donc ne prendre effet qu’une fois
ceux-ci terminés (*plan* bascule aussitôt dans tous les cas).

<a id="claude-cloud"></a>

### Claude Cloud

Un chat Claude Cloud n’a pas de modes du relais. La session tourne sous le
mode de permission propre au cloud, et les réglages de la zone de saisie n’ont
pas de champ **Mode**.

<a id="deepseek"></a>

### DeepSeek

<kbd>Ajouté en 0.9.17</kbd> Un chat DeepSeek fait tourner Claude Code sur l’hôte du relais ; il prend donc
le mode exactement comme un chat [Claude](#claude) : *plan* est le mode de
permission plan de Claude Code et se termine par le tableau **Plan ready for review**, *ask* et *autopilot*
sont ajoutés au prompt système, et un changement de mode prend effet aux mêmes
moments.

<a id="cursor"></a>

### Cursor

- *plan* exécute le message dans le mode plan natif du SDK. Tous les autres
  modes s’exécutent comme le mode agent normal.
- Le SDK n’a pas d’emplacement pour des instructions permanentes ; pour *ask*
  et *autopilot*, OAR place donc devant votre message une ligne commençant par
  `[Relay mode: ...]`. Il ne le fait que lorsque le mode change. Quand vous
  passez de l’un de ces modes à un autre mode, le message suivant porte une
  ligne qui indique que les instructions du mode précédent ne s’appliquent
  plus.
- Un turn de plan affiche un tableau **Plan ready** quand la réponse finale
  ressemble à un plan.

<a id="grok"></a>

### Grok

Grok n’a pas de mode qu’OAR puisse régler. Les trois modes autres qu’*agent*
fonctionnent par une ligne `[Relay mode: ...]` placée devant votre message,
ajoutée quand le mode change. Cela vaut aussi pour *plan* : l’agent est prié
de produire un plan avant de modifier le code et d’esquisser des étapes
plutôt que d’implémenter. Rien ne l’empêche pourtant de modifier des fichiers,
et OAR approuve chaque demande de permission de Grok dans tous les modes. Un
turn de plan affiche un tableau **Plan ready** quand la réponse finale
ressemble à un plan.

<a id="openai-image"></a>

### OpenAI Image

Un chat d’images envoie votre prompt à l’API OpenAI Images, qui n’a aucune
notion de modes. Le mode n’y a aucun effet.

<a id="changing"></a>

## Quand le mode change

Un mode s’applique à partir du message suivant.

<kbd>Ajouté en 0.9.20</kbd> Un message dont le mode est de l’autre côté de *plan* par
rapport au turn en cours attend, puis tourne comme un turn à part une fois le
turn en cours terminé : *plan* d’un côté, *agent*, *ask* et *autopilot* de
l’autre. S’il était envoyé dans le turn pour en corriger le cap, il donnerait
à un turn *plan* un accès en écriture en cours de route, ou le retirerait à un
turn qui écrit. Le bouton d’envoi affiche alors **Queue** (Mettre en file),
avec l’infobulle « Queued behind the running turn: plan mode and the writing
modes do not steer into each other ». Les messages du même côté corrigent le
cap du turn comme avant, chez les fournisseurs qui
[pilotent](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29).

Chez les fournisseurs qui
ajoutent une instruction quand le mode change (Copilot, Cursor, Grok),
l’instruction reste en vigueur jusqu’à ce que vous changiez à nouveau de mode ;
les messages suivants dans le même mode ne la répètent pas. Pour un turn déjà
en cours, voir les remarques sous Claude (qui valent aussi pour DeepSeek) et
sous GitHub Copilot et OpenAI ci-dessus. Pour les autres
fournisseurs, cette page ne le précise pas.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/sessions/relay-modes/">oar.sh/fr/docs/sessions/relay-modes/</a>. Les modifications faites ici sont écrasées.</sub>
