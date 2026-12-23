<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-context-window) · [Deutsch](https://github.com/oar-sh/oar/wiki/Das-Kontextfenster-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/La-ventana-de-contexto-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%A6%E3%82%A3%E3%83%B3%E3%83%89%E3%82%A6-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E7%AA%97%E5%8F%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E4%B8%8A%E4%B8%8B%E6%96%87%E8%A6%96%E7%AA%97-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La fenêtre de contexte est la quantité de texte qu’un modèle peut lire à la
fois. Elle contient le prompt système, les définitions d’outils, les éventuels
fichiers de mémoire, et chaque message, résultat d’outil et réponse de la
conversation jusqu’ici. Dans une longue conversation, elle se remplit, et une
fenêtre plus pleine signifie des turns plus lents et plus chers jusqu’à ce que
l’historique soit raccourci ; voir
[Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29).

OAR montre le remplissage de la fenêtre à deux endroits : une fine ligne le long
du bord supérieur de la [zone de saisie](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29), toujours
visible, et la boîte de dialogue de contexte **🧠**, qui détaille le chiffre.

<a id="indicator"></a>

## La ligne au-dessus de la zone de saisie

La ligne court le long du bord supérieur de la zone de saisie. Elle vous indique
d’un coup d’œil quelle part de la fenêtre la conversation utilise. Elle a deux
modes d’affichage, définis dans `config.json` avec `contextIndicatorMode` (voir
[config.json](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29)) :

| Mode | Ce que vous voyez |
|---|---|
| `default` | Une ligne sur toute la largeur. Sa couleur va du vert quand la fenêtre est vide au rouge quand elle est pleine. |
| `bar` | La même ligne, qui grandit depuis la gauche jusqu’à la part de la fenêtre utilisée. |

Quand OAR n’a aucun chiffre pour la conversation, la ligne est d’un gris neutre.
C’est le cas avant le premier turn, et pour les fournisseurs qui ne signalent
rien (voir [Par fournisseur](#by-provider)).

La ligne est mise à jour :

- quand vous ouvrez une conversation ;
- peu après l’arrivée d’un message dans la conversation que vous regardez ;
- quand un turn se termine.

Sur Claude, DeepSeek, Claude Cloud, Cursor et Grok, le chiffre est enregistré à
la fin d’un turn ; la ligne bouge donc une fois par turn.

<a id="dialog"></a>

## La boîte de dialogue de contexte 🧠

Cliquez sur **🧠** dans l’[en-tête de la conversation](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#icons) ;
son info-bulle indique *Check current context* (Vérifier le contexte actuel).
<kbd>Ajouté en 0.9.21</kbd> Quand l’en-tête n’a pas de place pour lui, c’est **🧠 Context
usage** (Utilisation du contexte) dans le menu **︙**, et les
[réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings) de la zone de saisie
ont la même entrée. La boîte de dialogue a pour titre **Context usage**. Son
sous-titre se lit comme `Claude session 1a2b3c4d` : le fournisseur et les huit
premiers caractères de l’id de session (les conversations OpenAI indiquent
*Copilot*, parce que c’est l’agent Copilot qui les exécute). Avant qu’une
session existe, il affiche `Conversation` et les huit premiers caractères de
l’id de la conversation. Sans conversation ouverte, la boîte de dialogue affiche
*Open a conversation to see its context usage.* (Ouvrez une conversation pour
voir son utilisation du contexte.)

<kbd>Ajouté en 0.9.25</kbd> Avec une conversation ouverte, des onglets figurent en haut :
**🧠 Context** (Contexte), sur lequel la boîte de dialogue s’ouvre et que
décrit cette page, et **🖼️ Media** (Médias), avec le nombre d’images et de
vidéos de la conversation sur l’onglet. **🖼️ Media** les montre en grille ; voir
[La galerie de médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery). <kbd>Ajouté en 0.9.46</kbd> Un
troisième onglet, **🧰 Tools** (Outils), active ou désactive les outils de la
session ([plus bas](#tools)) ; **🧰 N off** (N désactivés) dans la zone de
saisie ouvre la boîte de dialogue à cet endroit.

Ce que montre l’onglet **🧠 Context**, de haut en bas :

- **Le modèle**, et une ligne principale avec le total et la fenêtre. Sur Claude
  et DeepSeek, elle se lit comme `60.9k used · compaction window 100.0k · model limit 1M` ;
  la limite du modèle apparaît quand elle est connue. Sur les autres
  fournisseurs, elle se lit comme `221.3k / 1.0M tokens (22%)`.
- **Une barre** avec une partie colorée par catégorie.
- **Un tableau** avec les colonnes **Category** (Catégorie), **Tokens** et
  **Usage** (Consommation), qui donne la part de la fenêtre.
- **Des notes** sous la barre : *As of the last completed turn* (Au dernier turn
  terminé), suivi de l’heure et du modèle, vous dit quand les chiffres ont été
  relevés. D’autres notes indiquent quand un chiffre est une estimation (voir
  [Par fournisseur](#by-provider)).
- Sur Claude, le curseur de la [fenêtre de compactage auto](#slider), les
  contrôles du raisonnement et la ligne **Commit attribution** (Attribution des
  commits). Voir [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#thinking-control). Les chats
  Claude Cloud démarrés depuis un dossier montrent aussi la ligne d’attribution.
  <kbd>Ajouté en 0.9.17</kbd> Les chats DeepSeek ne montrent que le curseur : DeepSeek
  raisonne toujours, et son attribution des commits se règle sur son onglet de
  réglages. Voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#reasoning-effort).
- <kbd>Ajouté en 0.9.22</kbd> Chez tous les fournisseurs, **💭 Thoughts** (Réflexions) avec
  **Expanded** (Déplié) ou **Collapsed** (Replié), et **🧵 Stream view** (Vue en
  flux) avec **On** (Activé) ou **Off** (Désactivé) : les mêmes choix que
  [**Expand thoughts while an agent works**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#thoughts)
  (Déplier les réflexions pendant qu’un agent travaille) et
  [**Stream view**](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stream-view) sous
  **Settings → Appearance** (Réglages → Apparence), enregistrés dans ce navigateur
  pour toutes les conversations.
- <kbd>Ajouté en 0.9.16</kbd> Pour une session qu’un agent a démarrée, chez n’importe quel
  fournisseur, l’interrupteur **Agents in this conversation may start sessions**
  (Les agents de cette conversation peuvent démarrer des sessions). Voir
  [Permettre à une session démarrée de démarrer des sessions](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#may-create).
- Un bloc replié **Raw details** (Détails bruts) avec le texte propre du
  runtime, quand il y en a un.

**Refresh** (Actualiser), en haut à droite, relit les chiffres. Sur Claude,
DeepSeek, Claude Cloud, Cursor et Grok, ils ne changent qu’à la fin d’un turn ;
c’est donc surtout utile après un turn qui s’est terminé pendant que la boîte de
dialogue était ouverte.

<a id="categories"></a>

### Les catégories

Les lignes du tableau dépendent du fournisseur. Sur Claude et DeepSeek, tous
deux exécutés par Claude Code, ce sont les catégories que Claude Code signale
lui-même, sous les noms qu’il leur donne, par exemple **System prompt** (Prompt
système), **System tools** (Outils système), **Skills** (Compétences) et
**Messages**, ainsi que **MCP tools** (Outils MCP), **Memory files** (Fichiers
de mémoire) et **Custom agents** (Agents personnalisés) quand la session en a.
Deux autres lignes décrivent le reste de la fenêtre :

| Ligne | Signification |
|---|---|
| **Free space** (Espace libre) | La partie de la fenêtre encore inutilisée, que la conversation peut remplir. |
| **Auto-compact reserve** (Réserve de compactage auto) | La partie de la fenêtre au-dessus du seuil de compactage auto. La conversation est compactée avant d’y arriver, si bien que cette partie ne se remplit jamais. Affichée seulement quand le compactage auto est activé et que le seuil est connu. |

Un outil que Claude Code liste mais n’a pas chargé est marqué *(deferred)*
(différé). Il est affiché dans le tableau mais pas compté dans le total, et une
note le précise. C’est pourquoi les lignes peuvent totaliser plus que la ligne
principale.

<a id="tools"></a>

## L’onglet 🧰 Tools <kbd>Ajouté en 0.9.46</kbd>

L’onglet **🧰 Tools** liste les outils de la session en deux groupes, chacun
avec un interrupteur : **OAR tools** (Outils OAR) avec `relay_tool` et
`preview`, et **Built-in tools** (Outils intégrés) avec **Shell**, **Edit
files** (Modifier les fichiers), **Read files** (Lire les fichiers), **Web**,
**Sub-agents** (Subagents) et **Skills**. Un outil qui n’est pas tel que le
disent les valeurs par défaut est marqué d’un point bleu (son infobulle indique
*Differs from the default*, Diffère de la valeur par défaut), et **Reset to default** (Rétablir les valeurs par
défaut) remet la session sur les valeurs par défaut de
[Settings → Tools](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#tools) (Réglages → Outils).

<a href="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/session-tools-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/session-tools-tab.light.png?v=0.9.46" alt="La boîte de dialogue 🧠 d’une conversation Claude dans OAR, sur son onglet 🧰 Tools : les groupes OAR tools et Built-in tools avec un interrupteur par outil, Shell et Web désactivés et chacun marqué d’un point comme différent de la valeur par défaut, et Reset to default ; la zone de saisie derrière affiche 🧰 2 off"></picture></a>

Un changement s’applique à partir du turn suivant. Un `relay_tool` ou un
`preview` désactivé est refusé si l’agent l’appelle. Les sessions Claude,
Claude API et DeepSeek cachent aussi à l’agent les outils désactivés, tout
comme les sessions Copilot, Cursor et Grok (voir plus bas). Tant qu’un outil
est désactivé, le libellé de la zone de saisie affiche **🧰 N off**. Là où les
outils intégrés d’un fournisseur ne peuvent pas être activés ou désactivés,
l’onglet le dit ; les sessions Claude Cloud et OpenAI Image n’ont pas
d’outils OAR. Les sessions qu’une étape de pipeline crée gardent leurs
propres outils fixes.

Les sessions Claude, Claude API, DeepSeek, Copilot, Cursor et Grok cachent
toutes ce que l’onglet désactive. Sur Cursor, un subagent garde ses propres
outils sauf si **Sub-agents** est désactivé aussi, **Skills** ne peut pas être
basculé, et la génération d’images compte comme **Edit files** ; sur Grok,
seuls `relay_tool` et `preview` peuvent l’être. La sélection n’est pas un bac
à sable : une session avec **Shell** activé peut faire une bonne partie du
même travail avec des commandes (voir
[Limites de cette protection](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#not-closed)).

<a id="slider"></a>

## Le curseur de la fenêtre de compactage auto

Sur Claude et DeepSeek, la boîte de dialogue contient le curseur
**Auto-compact window** (Fenêtre de compactage auto). Il définit combien de
tokens de contexte la conversation peut accumuler avant que Claude Code la
compacte. Le réglage appartient à la conversation, pas au relais. Les autres
fournisseurs n’ont pas ce contrôle.

Le curseur a sept crans : **Auto**, 100k, 150k, 200k, 300k, 500k et 1M.
**Auto** est la valeur par défaut et laisse le choix à Claude Code, qui choisit
une fenêtre adaptée au modèle. 100k est le plancher : Claude Code ignore toute
valeur plus petite. <kbd>Ajouté en 0.9.17</kbd> Dans un chat DeepSeek, **Auto** signifie
400k tokens : le relais transmet cette fenêtre à Claude Code sauf si vous
choisissez un autre cran, si bien qu’un long chat DeepSeek est compacté bien
avant que sa fenêtre de 1M soit pleine. Le compactage lui-même, et ce que
signifie chaque cran, sont décrits dans
[Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#window).

Ce que la boîte de dialogue vous indique autour du curseur :

- **La ligne en dessous** commence par *Effective:* (Effectif :) et donne le
  seuil en vigueur, par exemple
  `compacts at 967.0k of 1.0M tokens · auto (model-tuned)`. La dernière partie
  indique d’où il vient : *auto (model-tuned)* (auto, adapté au modèle),
  *model default* (valeur par défaut du modèle), *from settings* (des réglages),
  c’est-à-dire votre curseur, *from CLAUDE_CODE_AUTO_COMPACT_WINDOW* (depuis
  CLAUDE_CODE_AUTO_COMPACT_WINDOW) ou *from client data* (des données du
  client). Avant le premier turn, elle affiche *— (known after the first turn)*
  (connu après le premier turn). La variable d’environnement est décrite
  dans [Variables d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29).
- *Auto-compact is disabled for this session.* (Le compactage auto est désactivé
  pour cette session.) apparaît quand Claude Code signale que le compactage auto
  est désactivé.
- Une note indique quand un nouveau réglage prend effet :
  *Applies after the current turn.* (S’applique après le turn en cours.),
  *Applies when background work has finished.* (S’applique une fois le travail
  de fond terminé.) ou *Applies on the next message (the session restarts
  once).* (S’applique au prochain message, la session redémarre une fois.)
- *The conversation will be compacted on the next message.* (La conversation
  sera compactée au prochain message.) vous avertit quand vous choisissez une
  fenêtre plus petite que ce que la conversation utilise déjà.

Déplacer le curseur ne change que le libellé et les notes. Le réglage est
enregistré quand vous fermez la boîte de dialogue (avec **×**, Escape ou un clic
à l’extérieur), et un court avis le confirme, par exemple
*Auto-compact window set to 200k tokens.* (Fenêtre de compactage auto réglée sur
200k tokens.) ; choisir **Auto** donne
*Auto-compact window back to the model default.* (Fenêtre de compactage auto
revenue à la valeur par défaut du modèle.) Claude Code ne lit la fenêtre qu’à
son démarrage, si bien que la session redémarre une fois avant votre prochain
message pour l’appliquer ; voir
[Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#window).

<a id="size"></a>

## La taille de la fenêtre

La taille de la fenêtre dépend du modèle. Certains modèles proposent une seconde
fenêtre, plus grande, par exemple `1M` ; vous la choisissez avant d’envoyer dans
le champ **Context window** (Fenêtre de contexte) des
[réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings) de la zone de saisie. Voir
[Taille du contexte](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#context-size).

Sur Claude et DeepSeek, la ligne principale montre deux chiffres : la
*compaction window* (fenêtre de compactage), où la conversation sera compactée,
et la *model limit* (limite du modèle), ce que le modèle peut contenir au
maximum. La fenêtre de compactage ne peut pas dépasser la limite du modèle. Sur
les autres fournisseurs, la ligne principale montre la fenêtre du modèle. Quand
un fournisseur n’indique pas la fenêtre à OAR, OAR utilise une table intégrée de
modèles connus, qui donne 1M aux modèles DeepSeek ; un modèle absent des deux
n’a pas de chiffre de fenêtre. Pour Cursor et Grok, la boîte de dialogue ne
montre alors qu’un bloc de texte simple avec les nombres de tokens, sans barre,
tableau ni pourcentage.

<a id="by-provider"></a>

## Par fournisseur

| | Origine des chiffres | Ce que montre la boîte de dialogue |
|---|---|---|
| GitHub Copilot et OpenAI | L’enregistrement de session que tient le runtime Copilot. Mesuré. | Une répartition plus grossière : **System/Tools** (Système/Outils) et **Messages**, puis **Free space** et, quand le runtime en signale une, **Auto-compact reserve**. |
| Claude | Claude Code signale la répartition après chaque turn. Mesuré. | Les catégories exactes, la ligne principale de la fenêtre, le curseur. |
| DeepSeek | Comme sur Claude : Claude Code signale la répartition après chaque turn. Mesuré. | La même chose que Claude, sans les contrôles du raisonnement ni la ligne d’attribution. |
| Claude Cloud | La session cloud signale les tokens utilisés et le maximum après chaque turn. | Le total, la fenêtre et le pourcentage, sans catégories. |
| Cursor | Calculé à partir des nombres de tokens du dernier turn. | Le total et le pourcentage de la fenêtre, sans catégories. |
| Grok | Calculé à partir des nombres de tokens du dernier turn. | La même chose que Cursor : un total, et un pourcentage quand la fenêtre est connue. |
| OpenAI Image | Rien. | Aucune donnée de contexte. |

Quelques détails :

- **Copilot.** Si le runtime ne signale plus la répartition complète, OAR ne
  montre qu’une borne inférieure tirée des tokens que le modèle a écrits
  jusqu’ici, avec le libellé *Estimated lower bound — this runtime does not
  report a full breakdown.* (Borne inférieure estimée — ce runtime ne fournit
  pas de ventilation complète.) Les parties prompt, système, outils et cache en
  sont absentes.
- **Cursor.** Chaque appel au modèle d’un turn renvoie le contexte, et Cursor
  signale la somme. OAR divise la partie prompt par le nombre d’appels et ajoute
  la sortie. Quand un turn a fait plus d’un appel, la boîte de dialogue indique
  que le chiffre est estimé à partir de la consommation de tokens agrégée du
  turn.
- **Grok.** Le total est l’entrée, les tokens en cache et la sortie du dernier
  turn, et il n’est pas signalé comme estimation. Le pourcentage n’apparaît que
  si la fenêtre du modèle est connue.
- **Claude Cloud.** Les chiffres sont lus depuis la session après la fin du
  turn. Si la session ne signale aucune consommation, la boîte de dialogue n’a
  rien à montrer.

Avant le premier turn d’une conversation Claude, DeepSeek, Claude Cloud, Cursor
ou Grok, la boîte de dialogue n’a aucun chiffre. Elle montre un bloc de texte
simple avec le modèle comme *unavailable* (Indisponible) et une ligne
**Note** : *No context data captured yet for this session; it is recorded when
a turn completes.* (Aucune donnée de contexte pour cette session ; elles sont
enregistrées à la fin d’un turn.)

<a id="full"></a>

## Quand la fenêtre est presque pleine

| Fournisseur | Ce qui se passe |
|---|---|
| Claude | Claude Code compacte la conversation au seuil de compactage auto, par défaut proche de la limite du modèle. |
| DeepSeek | Claude Code compacte la conversation au seuil de compactage auto : 400k tokens sur la fenêtre de 1M, sauf si vous choisissez une autre fenêtre. |
| Copilot et OpenAI | Le runtime compacte en arrière-plan à 80 % de la fenêtre et bloque pour un compactage à 95 %. |
| Claude Cloud | OAR ne règle rien ; le fil de la conversation montre une ligne quand la session signale un compactage. |
| Cursor, Grok | OAR ne règle et ne montre rien. |

Sur tous les fournisseurs, vous pouvez démarrer avec
[`/compact`](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#slash) une nouvelle conversation qui
emporte un résumé. Tout cela est décrit dans
[Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#by-provider).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/usage/context-window/">oar.sh/fr/docs/usage/context-window/</a>. Les modifications faites ici sont écrasées.</sub>
