<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Messages-between-agents) · [Deutsch](https://github.com/oar-sh/oar/wiki/Nachrichten-zwischen-Agents-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Mensajes-entre-agentes-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E9%96%93%E3%81%AE%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E4%B9%8B%E9%97%B4%E7%9A%84%E6%B6%88%E6%81%AF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E4%B9%8B%E9%96%93%E7%9A%84%E8%A8%8A%E6%81%AF-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Quand un agent envoie un prompt à une autre session, sur le même relais ou sur un [relais
associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29), le message arrive dans cette session comme n’importe quel autre prompt. Cette page
montre comment le distinguer de vos propres messages, comment l’échange est replié
pour ne pas encombrer le fil de la conversation, et ce qu’il advient de la réponse.

La façon dont un agent envoie un tel prompt est décrite sous
[sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) (sessions sur ce
relais) et [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) (l’outil,
et les sessions sur des relais associés).

<a id="badge"></a>

## D’où vient un prompt

Un prompt envoyé par un agent porte un badge au-dessus de son texte, pour que vous
puissiez le distinguer d’un message à vous.

| Envoyé par | Le badge indique |
|---|---|
| Un agent sur un relais associé | `↗ from relay-name · “session title” · model` |
| Un agent sur ce relais | `via agent · “session title” · model` |

Le titre de session est celui de la conversation dans laquelle tourne l’agent. Les
parties que le relais ne connaît pas sont omises. Survolez le badge pour lire une
phrase qui dit qui l’a envoyé.

- **Depuis un relais associé**, le badge est un lien vers la session émettrice sur
  ce relais, quand l’adresse du relais est connue. Il s’ouvre dans un nouvel onglet.
- **Depuis ce relais**, le badge ouvre la conversation dans laquelle tourne l’agent,
  tant que cette conversation est encore dans votre liste. Il affiche le titre
  actuel de cette conversation. Si elle a disparu, le badge reste du texte simple.
- **Dans une [vue partagée en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#viewer)**, le badge est du texte simple, sans lien.

<a id="started"></a>

### Les sessions démarrées par un agent

Une session créée par un agent porte elle aussi un marqueur :

- **Depuis ce relais :** **via agent · “title”** (via un agent · « titre ») sous le titre
  dans l’en-tête. Un clic dessus ouvre la conversation de l’agent qui l’a
  démarrée. <kbd>Ajouté en 0.9.21</kbd> Dans la liste des conversations, le menu
  [**ⓘ**](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#info) de la ligne indique *Started by
  an agent in “title”* (démarrée par un agent dans « titre »).
- **Depuis un relais associé :** le menu **ⓘ** de la ligne indique *Started by
  an agent on relay “relay-name”* (démarrée par un agent sur le relais
  « relay-name ») ; avant 0.9.21, la ligne affichait **↗ relay-name**.
  L’en-tête n’affiche aucun marqueur pour ces sessions.

<a id="fold"></a>

## La note repliée <kbd>Ajouté en 0.9.10</kbd>

Le prompt d’un agent est replié en une seule ligne, pour qu’une session à laquelle
d’autres agents parlent beaucoup reste lisible :

```text
note from build-box · report builder · answered below
```

La ligne nomme l’expéditeur, la session d’où vient le prompt, l’état du turn et
l’heure du prompt. Pour un agent sur ce relais, l’expéditeur est le nom de ce
relais (`this relay` s’il n’en a pas) ; la session est le titre actuel de la
conversation dans laquelle tourne l’agent. Sur un téléphone, la ligne a le même aspect.

<kbd>Ajouté en 0.9.11</kbd> Seule la note elle-même se replie. La réponse de la session à cette
note s’affiche toujours, comme une réponse qui vous est adressée, car elle peut
contenir une ligne pour vous ; il en va de même du turn en cours et de chaque carte
de ce turn. En 0.9.10, la réponse était elle aussi repliée dans la ligne.

| Statut | Signification |
|---|---|
| `working…` | Le turn tourne encore. |
| `answered below` | La session a répondu ; la réponse suit la ligne. |
| `failed` | Le turn s’est terminé par une erreur. |
| `stopped` | Le turn a été arrêté. |
| `no reply yet` | Aucun turn ne tourne pour le prompt et aucun n’a répondu, par exemple tant qu’il attend dans la queue ou après son annulation. |

Cliquez sur la ligne pour ouvrir la note, avec son badge, telle qu’elle apparaîtrait
dépliée. Cliquez à nouveau pour la replier. Seul l’affichage du fil de la
conversation change ; rien n’est supprimé. Un saut vers la note, depuis la
recherche, un message épinglé ou le lien d’une image vers son image parente,
ouvre la ligne.

Le [bouton **⌄**](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#jump) compte la note et sa réponse comme deux lignes.

<a id="working"></a>

### Pendant que le turn travaille

Une note encore en cours de traitement est ouverte, pour que vous puissiez suivre.
Quand le turn a répondu, a échoué ou a été arrêté, la ligne se replie d’elle-même.
Si vous avez ouvert ou replié la ligne vous-même, elle reste telle que vous l’avez
laissée, même quand le fil de la conversation est redessiné ou que vous quittez la
conversation et y revenez. Un rechargement de la page annule cela.

<a id="never-folded"></a>

### Ce qui n’est jamais replié

Rien de ce qui vous est adressé n’est replié : vos propres messages, les réponses
à ces messages et les réponses aux notes des agents s’affichent toujours. Le prompt
d’un agent qui a servi à piloter un turn en cours n’est pas replié non plus ; il
apparaît comme une partie de ce turn. Un turn que vous avez piloté avec un de vos
messages replie sa note comme n’importe quel autre, puisque rien de vous ne se
trouve derrière la ligne.

<a id="reply"></a>

## Comment la réponse revient

Vous ne répondez pas à l’agent. La session traite le prompt comme n’importe quel
autre, et sa réponse est remise à l’agent qui a demandé, qui l’attend avec `send`
ou `wait`, ou la lit plus tard. L’agent de la session en est informé, ainsi que de
la provenance du prompt, pour qu’il termine par le résultat dont l’autre agent a
besoin.

L’agent qui reçoit le prompt voit aussi, au début de celui-ci, une ligne qui
indique qu’un autre agent lui parle :

```text
[Remote prompt from an agent on relay "build-box" · session "nightly digest" · claude-sonnet-5 · acting for the user]
```

Cette ligne fait partie de ce que lit l’agent. La conversation ne l’affiche pas sur
le message, car le badge porte les mêmes informations.

<a id="questions"></a>

## Questions

Si la session pose une question pendant qu’elle traite le prompt d’un agent, la
[carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) attend dans cette session, comme toute autre. Vous pouvez y répondre là.
L’agent qui a demandé est lui aussi informé de la question, et un agent d’un relais
associé ayant le niveau **Full** (Accès complet), ou un agent sur ce relais, peut y
répondre avec
[`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#answer-question).
Les agents ont pour consigne de vous demander d’abord, sauf si vous leur avez dit de
décider eux-mêmes. Un agent ne peut pas répondre à une question de sa propre session. La carte
d’approbation d’un appel que l’agent d’une session adresse à un autre relais
revient toujours à vous.

<a id="notifications"></a>

## Notifications

Un turn démarré par un agent n’envoie ni la
[notification](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29#events) « reply ready » ni la notification « failed » : c’est l’agent qui attend la réponse, et il vous
rend compte lui-même. Les notifications de question ne changent pas, si bien
qu’une question qui attend une réponse vous parvient toujours.

<a id="switching-off"></a>

## La désactiver

**Accept prompts from other relays' agents** (Accepter les prompts des agents d’autres relais) sous [**Settings → Relays**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#relays) (Réglages → Relais)
désactive les prompts entrants des relais associés. Ce réglage ne s’applique pas
aux agents de ce relais ; ceux-ci dépendent de l’interrupteur décrit sous
[sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#setup).

<a id="by-provider"></a>

## Par fournisseur

Rien ici ne dépend du fournisseur de la session qui reçoit le prompt. Le badge, la
ligne de note et les notifications fonctionnent de la même façon pour tous les
fournisseurs.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/agent-notes/">oar.sh/fr/docs/agents-together/agent-notes/</a>. Les modifications faites ici sont écrasées.</sub>
