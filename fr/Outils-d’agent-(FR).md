<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agent-tools) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%83%84%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%B7%A5%E5%85%B7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%B7%A5%E5%85%B7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Chaque agent de code apporte ses propres outils : lire des fichiers, lancer des
commandes, modifier du code. OAR en ajoute un petit ensemble par-dessus, pour
qu’un agent puisse faire ce que seul le relais sait faire : [travailler avec d’autres sessions](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29), publier un [aperçu web](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29), et vous poser
une [question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) à laquelle vous répondez d’un simple appui.

Vous n’appelez jamais ces outils vous-même. Vous demandez avec des mots simples, et
l’agent choisit l’outil. Cette section sert à savoir ce qu’un agent *peut* faire, ce
pour quoi il a besoin de votre approbation, et ce qu’il envoie et reçoit exactement.

<a id="the-tools"></a>

## Les outils

| Outil | Ce qu’un agent en fait | Page |
|---|---|---|
| `relay_tool` | Liste, lit, envoie des prompts à, démarre, arrête et surveille d’autres sessions, sur ce relais ou sur un relais associé. Un seul outil, 31 actions. | [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29) |
| `preview` | Publie un serveur de dev local ou un dossier sur un lien public, liste les aperçus de sa conversation et les ferme. | [preview](https://github.com/oar-sh/oar/wiki/preview-%28FR%29) |
| `ask_user` | Vous pose une question sous forme de carte avec des boutons et attend la réponse. | [ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29) |

- **[relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29)**: L’outil d’agent relay_tool — travailler avec les sessions de ce relais et des relais associés. Les 31 actions, leurs paramètres et résultats, les permissions, les limites et les erreurs.
- **[preview](https://github.com/oar-sh/oar/wiki/preview-%28FR%29)**: L’outil d’agent preview — publier un serveur de dev local ou un dossier sur un lien public. Actions, paramètres, résultats, mise en place et limites.
- **[ask_user](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29)**: Comment les agents vous posent une question sous forme de carte à boutons — l’outil ask_user d’OAR et les propres outils de question des fournisseurs, avec les paramètres par fournisseur.

<a id="asking"></a>

## Ce que vous pouvez demander

Quelques demandes et l’outil qu’un agent utiliserait :

| Vous écrivez | L’agent utilise |
|---|---|
| « Démarre trois sessions qui examinent chacune l’un de ces dossiers, puis résume ce qu’elles ont trouvé. » | `relay_tool` : `create_session`, `wait`, `read_session` |
| « Demande à la session sur @build-box si le déploiement est passé. » | `relay_tool` : `list_sessions`, `send` |
| « Surveille ces sessions et préviens-moi quand l’une pose une question ou échoue. » | `relay_tool` : `subscribe` |
| « Combien reste-t-il de mon forfait Claude sur ce relais ? » | `relay_tool` : `usage` |
| « Lance le serveur de dev et donne-moi un lien que je peux ouvrir sur mon téléphone. » | `preview` : `create` |
| « Avant de changer le schéma, demande-moi. » | `ask_user` |

<a id="by-provider"></a>

## Par fournisseur

Ce que fait un outil est identique pour tous les fournisseurs. Ce qui diffère, c’est
si les agents d’un fournisseur reçoivent l’outil, et le nom sous lequel ils le voient.

| Fournisseur | `relay_tool` | `preview` | Cartes de question |
|---|---|---|---|
| Claude | oui, sous le nom `mcp__relay__relay_tool` | oui, sous le nom `mcp__relay__preview` | Le `AskUserQuestion` propre à Claude, affiché par OAR comme une carte |
| Claude API <kbd>Ajouté en 0.9.18</kbd> | oui, sous le nom `mcp__relay__relay_tool` | oui, sous le nom `mcp__relay__preview` | Le `AskUserQuestion` propre à Claude, affiché par OAR comme une carte |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | oui, sous le nom `mcp__relay__relay_tool` | oui, sous le nom `mcp__relay__preview` | Le `AskUserQuestion` de Claude Code, affiché par OAR comme une carte |
| GitHub Copilot et OpenAI | oui, sous le nom `relay_tool` | pas d’outil : l’agent apprend plutôt comment appeler l’API d’aperçu du relais | Le `ask_user` d’OAR |
| Cursor | oui, sous le nom `relay_tool` | oui, sous le nom `preview` | Le `ask_user` d’OAR |
| Grok | oui, via le serveur MCP d’OAR (`oar`) | oui, via le serveur MCP d’OAR (`oar`) | aucune |
| Claude Cloud | non | non | Le `AskUserQuestion` propre à Claude, affiché par OAR comme une carte |

> [!NOTE]
> **Pourquoi les noms diffèrent**
>
> Les fournisseurs qui reçoivent des outils via le Model Context Protocol (MCP) placent le
> nom du serveur devant celui de l’outil. Les agents de Claude, de Claude API et de DeepSeek reçoivent
> les outils d’OAR d’un serveur appelé `relay` : `preview` apparaît donc comme `mcp__relay__preview`.
> Grok les reçoit d’un serveur appelé `oar`, et préfixe le nom à sa façon.
> C’est le même outil dans tous les cas.

Les chats **Claude API** et **DeepSeek** font tourner Claude Code sur l’hôte du relais ;
leurs agents reçoivent donc les outils exactement comme ceux d’un chat Claude. Voir
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29) et [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29).

Les sessions **Claude Cloud** tournent dans un bac à sable chez Anthropic, pas sur votre machine.
Les outils du relais n’y pénètrent pas : une session cloud n’a ni `relay_tool`
ni `preview`. Les agents d’autres sessions peuvent quand même démarrer, lire, envoyer des prompts à et
arrêter une session cloud avec `relay_tool`.

**Grok** reçoit les outils d’un petit serveur MCP qu’OAR attache à l’agent ; la
Grok CLI les nomme `oar__relay_tool` et `oar__preview`.
Définir la [variable d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29)
`OAR_MCP_SERVER=0` pour le relais désactive ce serveur ; les agents de Grok
n’ont alors pas de `relay_tool`, et apprennent comment appeler l’API d’aperçu
au lieu d’avoir un outil `preview`. Avant 0.9.28, le moteur d’extension de
Copilot utilisait le même serveur.

<a id="availability"></a>

## Quand un outil est disponible

| Outil | Les agents l’ont quand |
|---|---|
| `relay_tool` | au moins un relais est associé, ou **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay** (Réglages → Relais → Sessions d’agents → Les agents peuvent démarrer et utiliser des sessions sur ce relais) est activé. Sans l’un ni l’autre, l’outil n’est pas proposé du tout. |
| `preview` | toujours, chez les fournisseurs qui l’ont. La possibilité de publier dépend de la preview lane, désactivée tant que vous ne l’avez pas [mise en place](https://github.com/oar-sh/oar/wiki/preview-%28FR%29#setup) ; lane désactivée, l’outil répond en donnant la raison. |
| `ask_user` | toujours, chez les fournisseurs qui l’ont. |

Une session apprend si elle reçoit `relay_tool` au démarrage du processus de son
agent. Après que vous avez associé le premier relais ou activé les sessions d’agents, une
conversation qui tournait déjà peut ne pas avoir l’outil tant que son agent
n’a pas redémarré. <kbd>Ajouté en 0.9.18</kbd> Il en va de même pour le nouveau nom de l’outil : une
session qui tournait quand vous êtes passé à 0.9.18 peut encore l’avoir sous le nom
`remote_relay` ; voir [Le nom](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#name).

<a id="control"></a>

## Ce dont vous gardez le contrôle

- **Rien de ce qui va au-delà de la conversation n’est activé par défaut.** Les sessions
  d’agents sont désactivées tant que vous ne les activez pas, un [relais associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#unlock) est verrouillé dans chaque
  conversation tant que vous ne le mentionnez pas, et la preview lane est désactivée tant que vous
  ne la configurez pas.
- **Cartes d’approbation.** La première session qu’un agent démarre dans une conversation, la
  première fois qu’il surveille des sessions sur un relais, et chaque action d’écriture dans les [modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) *ask*
  et *plan* vous demandent d’abord, sur une [carte de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29#approvals).
- **Les outils ne donnent jamais de token à un agent.** Les appels vers un autre relais passent par
  votre propre relais, qui détient le token de ce relais. Ce n’est pas un bac à sable : un
  agent tourne avec l’utilisateur du relais et pourrait lire le fichier de config et la
  base de données sur le disque. Voir
  [Ce qu’OAR expose](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29#secrets).
- **Les liens d’aperçu sont publics.** Quiconque a un lien d’aperçu peut l’ouvrir
  sans se connecter. L’agent a pour consigne de le dire quand il vous en donne un. Un
  agent ne liste et ne ferme que les aperçus de sa propre conversation <kbd>Ajouté en 0.9.14</kbd> ;
  **Settings → Previews** (Réglages → Aperçus) les affiche et les ferme tous.

Les détails se trouvent sur la page de chaque outil :
[relay_tool → Permissions et approbations](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#permissions)
et [preview → Limites](https://github.com/oar-sh/oar/wiki/preview-%28FR%29#limits).

<a id="not-tools"></a>

## Ce qui n’est pas un outil

Certaines choses que font les agents dans OAR fonctionnent sans outil d’OAR :

- **Images, vidéo et audio dans une réponse.** Les agents savent qu’ils peuvent intégrer un
  fichier média par son chemin absolu ; le relais [l’affiche directement dans la réponse](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29). C’est une
  consigne dans le prompt, pas un outil. Les agents de Claude Cloud ne la
  reçoivent pas.
- **`/preview` dans la zone de saisie.** Vous pouvez publier, lister et fermer des aperçus
  vous-même en tapant `/preview` ([zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#slash)). Cela ne coûte aucun turn d’agent et fonctionne avec tous les
  fournisseurs.
- **Le tableau de plan.** Quand un agent termine sa planification, OAR affiche un [tableau](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29) **Plan
  ready** (Plan prêt). Sur Claude et DeepSeek, il vient de l’outil de plan propre à Claude Code, qu’OAR
  récupère.

<details>
<summary>Dans le code source</summary>

Pour les contributeurs et les curieux : où vivent ces outils dans le
[dépôt OAR](https://github.com/oar-sh/oar). Chaque outil est défini une seule fois,
indépendamment du fournisseur, sous `shared/`, et attaché à chaque fournisseur par un petit
adaptateur.

| Fichier | Ce qu’il contient |
|---|---|
| [shared/remote-relay-contract.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/shared/remote-relay-contract.mjs) | `relay_tool` : description, paramètres, actions, permissions, limites, codes d’erreur, vérification des entrées |
| [shared/remote-relay-tool-core.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/shared/remote-relay-tool-core.mjs) | `relay_tool` : l’appel que fait l’adaptateur de chaque fournisseur, et quand l’outil est proposé |
| [server/services/remote-relay-dispatcher.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/services/remote-relay-dispatcher.mjs) | `relay_tool` : ce que fait chaque action, les vérifications qui la précèdent, l’attente d’une réponse |
| [server/services/pipeline-tool.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/services/pipeline-tool.mjs) | <kbd>Ajouté en 0.9.45</kbd> `relay_tool` : les actions sur les pipelines, leurs autorisations et leurs vérifications |
| [shared/relay-events.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/shared/relay-events.mjs) | Abonnements aux événements : types d’événements, limites, texte d’un message d’événement |
| [server/services/relay-event-service.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/services/relay-event-service.mjs) | Abonnements aux événements : leur stockage et la remise des événements |
| [shared/preview-tool-core.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/shared/preview-tool-core.mjs) | `preview` : description, paramètres, vérification des entrées, l’appel |
| [server/services/preview-registry-service.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/services/preview-registry-service.mjs) | `preview` : les aperçus eux-mêmes et leurs limites |
| [shared/ask-user-bridge.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/shared/ask-user-bridge.mjs) | Cartes de question : de la question de l’agent à la carte, et retour |
| [server/claude-worker/claude-sdk-adapter.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/claude-worker/claude-sdk-adapter.mjs) | Claude, Claude API et DeepSeek : le serveur MCP `relay` et le pont `AskUserQuestion` |
| [server/cursor-worker/cursor-turn-runner.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/cursor-worker/cursor-turn-runner.mjs) | Cursor : `relay_tool`, `preview` et `ask_user` comme outils personnalisés |
| [server/copilot-worker/copilot-sdk-session-process.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/copilot-worker/copilot-sdk-session-process.mjs) | GitHub Copilot et OpenAI : `relay_tool` et `ask_user` comme outils de session |
| [server/mcp/oar-mcp-server.mjs](https://github.com/oar-sh/oar/blob/v0.9.46/server/mcp/oar-mcp-server.mjs) | Le serveur MCP `oar` pour Grok |
| [server/relay-tools.md](https://github.com/oar-sh/oar/blob/v0.9.46/server/relay-tools.md) | Les instructions permanentes que reçoit le worker Copilot au sujet de ces outils |

</details>

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/agent-tools/">oar.sh/fr/docs/reference/agent-tools/</a>. Les modifications faites ici sont écrasées.</sub>
