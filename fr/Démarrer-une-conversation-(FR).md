<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Starting-a-conversation) · [Deutsch](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**+ New Chat** (Nouveau chat) ouvre une boîte de dialogue où vous décidez sur
quoi la conversation tourne et où elle travaille : le fournisseur, le modèle,
l’intensité de réflexion du modèle et le dossier sur l’hôte du relais. Vous les
choisissez avant que la conversation n’existe. Le fournisseur ne peut plus être
changé ensuite, donc il vaut la peine d’y jeter un œil avant d’appuyer sur
**Start chat** (Démarrer le chat). <kbd>Ajouté en 0.9.36</kbd> Dans une liste de
conversations étroite, le bouton affiche **+ New** (Nouveau), et sur un
téléphone **New**.

<a id="dialog"></a>

## La boîte de dialogue

La boîte de dialogue s’intitule **Choose model for new chat** (Choisir le
modèle du nouveau chat). Les champs n’apparaissent que lorsqu’ils
s’appliquent : quand vous choisissez un autre fournisseur, des lignes
apparaissent et disparaissent, et rien du fournisseur précédent ne reste à
l’écran.

| Champ | Ce que c’est | Par défaut |
|---|---|---|
| **Working directory** (Dossier de travail) | Le dossier dans lequel l’agent travaille, sur l’hôte du relais. | **Default** (Par défaut), affiché avec son chemin, sauf si votre dernier chat a démarré dans un autre dossier encore présent dans la liste (voir [Le dossier de travail](#folder)). |
| **Provider** (Fournisseur) | L’agent qui fait tourner la conversation. <kbd>Ajouté en 0.9.30</kbd> Il liste les fournisseurs activés, et est masqué tant qu’un seul l’est. | <kbd>Ajouté en 0.9.30</kbd> Le fournisseur avec lequel vous avez démarré un chat en dernier dans ce navigateur, s’il est encore activé ; sinon le premier de la liste. Avant 0.9.30, **Copilot** à chaque fois. |
| **Model** (Modèle) | Les modèles que ce fournisseur propose. <kbd>Ajouté en 0.9.43</kbd> Le chat démarre toujours sur le modèle affiché, jamais sur un modèle par défaut du relais. Un fournisseur sans modèles affiche « No models — Refresh models » et ne propose rien à démarrer. | <kbd>Ajouté en 0.9.43</kbd> Le modèle sur lequel ce navigateur a démarré en dernier un chat de ce fournisseur, si la liste l’a ; sinon la première entrée. Avant 0.9.43, le modèle utilisé en dernier, sinon `auto` là où la liste l’avait, sinon la première entrée. |
| **Reasoning effort** (Effort de raisonnement) | À quel point le [modèle réfléchit](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#effort). Ses options sont celles que le modèle choisi prend en charge. | L’effort utilisé en dernier, ou le plus proche que ce modèle propose. À défaut, la première option qui n’est pas `none` ; sur DeepSeek, `high`. |
| **Context window** (Fenêtre de contexte) | La fenêtre du modèle choisi. En lecture seule. | Copilot uniquement, et seulement quand la fenêtre est connue. Vous changez le palier dans les [réglages](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#context-size) de la zone de saisie une fois le chat ouvert. |

« Utilisé en dernier » désigne le dernier effort que vous avez choisi dans la
zone de saisie ou avec lequel vous avez démarré un chat, dans ce navigateur ;
pour **Model**, le dernier modèle sur lequel a démarré un chat de ce
fournisseur. Une boîte de dialogue que vous annulez, ou un chat que le relais
refuse, ne change rien. Un chat Claude Cloud ne les change jamais non plus.

Les options d’effort reprennent les paliers propres au modèle (`low`, `medium`,
`high` et ainsi de suite). Un modèle qui ne peut pas désactiver le raisonnement
affiche `none` comme **default**. Sur les modèles Claude qui prennent en charge
`xhigh`, la liste se termine par **Ultracode**. Il n’est présélectionné que
s’il était votre dernier choix.

Le chat démarre aussi dans le mode du relais sélectionné dans les réglages de
la zone de saisie ; voir [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29). Un chat Claude
Cloud n’a pas de modes du relais et démarre en *agent*.

<a id="setup"></a>

### Quand aucun fournisseur n’est prêt

Si aucun fournisseur n’est prêt, la boîte de dialogue l’indique au-dessus des
boutons :

```text
Turn on a provider in Settings → Providers: Copilot, Claude, Cursor, OpenAI, Grok or DeepSeek.
```

[**Open Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#providers) (Ouvrir les réglages → Fournisseurs) devient le bouton principal, et **Start chat**
devient **Start chat anyway** (Démarrer le chat quand même), car la
vérification de disponibilité peut se tromper. <kbd>Ajouté en 0.9.30</kbd> Quand aucun
fournisseur n’est activé, il n’y a pas de bouton **Start**. Si le fournisseur choisi n’a
aucun modèle à proposer, la boîte de dialogue ne s’ouvre pas et une
notification indique « No model is currently available for a new conversation. »

<a id="claude-api-refused"></a>

### Quand Claude API refuse le chat <kbd>Ajouté en 0.9.18</kbd>

Un nouveau chat **Claude API** est refusé tant que Claude API n’a pas de clé,
est désactivé ou a atteint son [plafond mensuel](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap).
La boîte de dialogue reste alors ouverte et indique pourquoi, avec **Claude API
settings** (Réglages Claude API) et, tant que Claude est activé, **Start on
subscription** (Démarrer sur l’abonnement), qui démarre le même chat sur votre
abonnement Claude à la place. Rien n’a été créé. Sur un téléphone, la boîte de
dialogue défile jusqu’au message.

<a id="provider"></a>

## Un fournisseur par conversation

Le fournisseur est choisi dans cette boîte de dialogue et reste attaché à la
conversation. Pour utiliser un autre fournisseur, démarrez une autre
conversation. <kbd>Ajouté en 0.9.18</kbd> Un chat Claude est l’exception : il peut [basculer
entre votre abonnement et la clé d’API Claude
API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing) entre deux turns. <kbd>Ajouté en 0.9.21</kbd> Le libellé de la zone de saisie commence par **🔒**,
et une note sous **Model** dans ses [réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings)
indique de quel fournisseur il s’agit, dans la couleur du fournisseur :

```text
🔒 Session locked to GitHub Copilot models.
```

Le verrou s’affiche dès que le chat est ouvert, avant même le premier message. Le
nom qu’elle contient est l’un des suivants : GitHub Copilot, OpenAI, OpenAI
Image, Claude SDK, Claude API, Cursor SDK, Grok, DeepSeek ou ☁ Claude Cloud. La
zone de saisie ne propose que les modèles que le fournisseur de la conversation
peut servir.

Une fois le premier message envoyé, les conversations OpenAI et Grok fixent
aussi leur modèle. La note le nomme alors entre parenthèses, et le champ
**Model** l’affiche comme une entrée verrouillée que vous ne pouvez pas changer.

<a id="switched-off"></a>

### Un fournisseur désactivé

<kbd>Ajouté en 0.9.30</kbd> Désactiver un fournisseur, ou supprimer sa clé, le retire de
cette boîte de dialogue et ne déplace aucune conversation. Une conversation qui
n’a pas envoyé son premier message garde elle aussi son fournisseur. Son
premier message se passe alors comme dans un chat déjà démarré de ce
fournisseur :

| Fournisseur | Le premier message, tant que le fournisseur est désactivé ou n’a pas de clé |
|---|---|
| GitHub Copilot | Refusé : la zone de saisie est verrouillée et renvoie vers **Copilot settings** (Réglages Copilot). Voir [Activer et désactiver Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch). |
| Claude API | Échoue avec sa note, comme dans un chat Claude API déjà démarré. |
| OpenAI, Cursor, DeepSeek | Échoue au niveau du worker une fois la clé supprimée. Les désactiver sans supprimer la clé ne change rien pour un chat ouvert. |
| Claude, Grok, Claude Cloud | Tourne comme dans un chat déjà démarré : les désactiver ne fait que les retirer de la boîte de dialogue. |

Réactivez le fournisseur, ou démarrez un nouveau chat sur un fournisseur
activé. Avant 0.9.30, une conversation qui n’avait pas envoyé de message
passait sur Copilot quand Claude, Claude API ou Grok était désactivé, ou quand
la clé OpenAI, Cursor, DeepSeek ou Claude API était supprimée, et activer Grok
faisait passer sur Grok les chats Copilot vides.

OpenAI, Cursor, DeepSeek et Claude API ne vous laissent pas supprimer la clé
tant que l’une de leurs conversations a envoyé un message ou en a un en file.
Désactivez plutôt le fournisseur pour les nouveaux chats.

<a id="folder"></a>

## Le dossier de travail

L’agent travaille dans un dossier sur l’hôte du relais. La liste **Working
directory** propose, dans cet ordre :

| Entrée | Ce que c’est |
|---|---|
| **Default** | Le dossier que le relais utilise quand vous ne choisissez rien. C’est le **Default CWD for new sessions** (Dossier de travail par défaut des nouvelles sessions) de [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#general) (Réglages → Général), ou le dossier de workspace propre au relais quand ce champ est vide. Si le dossier enregistré a disparu, une notification indique « Saved default CWD is unavailable. Update it in Settings. » |
| Le dossier de la conversation ouverte | Son dossier de travail actuel. |
| Le workspace du relais | Le dossier de workspace propre au relais. |
| Le dossier de l’explorateur de fichiers | Le dossier ouvert dans [**Browse files**](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29) (Parcourir les fichiers). |
| Dossiers récents | Les dossiers utilisés par les conversations récentes ; le relais retient les 12 derniers. |
| **Custom path…** (Chemin personnalisé…) | Un champ de texte pour le chemin complet d’un dossier sur l’hôte du relais. |

Le bouton 📁 à côté de la liste ouvre l’[explorateur de fichiers](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#picker) pour choisir un dossier. Le
dossier choisi atterrit dans le champ **Custom path…** et il est vérifié de la
même façon qu’un dossier saisi. **📁+ New folder** (Nouveau dossier) dans cet
explorateur peut créer le dossier dont vous avez besoin.

En dessous, la boîte de dialogue indique où le chat va démarrer, par exemple
`This chat starts in /home/dev/projects/shop.` Le dossier de votre dernier chat
est de nouveau sélectionné la fois suivante s’il est encore dans la liste. Il
est retenu par navigateur, et seulement une fois la conversation créée, de
sorte qu’un chemin refusé ne devient jamais le prochain dossier par défaut.

Le dossier est appliqué avant le premier lancement du worker de la
conversation, si bien que ce premier lancement a déjà lieu dedans. Un chemin
doit être un chemin absolu vers un dossier existant. Si ce n’est pas le cas, ou
s’il est en dehors de la [liste d’autorisation](#allow-list), le relais le
refuse, la boîte de dialogue reste ouverte et vous pouvez le corriger. Si le
dossier disparaît entre la vérification et le démarrage, le chat est quand même
créé, dans le dossier par défaut, et une notification le signale.

<a id="change-cwd"></a>

### Le changer plus tard

[**🗂️ Change CWD**](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu) (Changer le dossier de travail) dans le menu `︙` de la conversation ouvre une boîte de dialogue qui affiche le
**Current CWD** (Dossier de travail actuel) et le dossier **Next launch**
(Prochain lancement). Saisissez un **Manual path** (Chemin manuel) (📁 ouvre
l’explorateur) ou choisissez dans **Known CWDs** (Dossiers de travail connus) ;
un chemin manuel l’emporte sur la liste. Deux boutons décident du moment où il
prend effet :

| Bouton | Effet |
|---|---|
| **🗂️ Save next-launch CWD** (Enregistrer le dossier de travail du prochain lancement) | Enregistre le dossier. L’agent en cours garde son dossier actuel ; le nouveau s’applique au prochain lancement de l’agent de la conversation. |
| **🚀 Set new CWD and (re)launch** (Définir le nouveau dossier de travail et lancer ou relancer) | Enregistre le dossier, arrête l’agent et le redémarre dans le nouveau dossier. Il attend la fin d’un turn en cours : « Wait for the active turn to finish before changing CWD. » |

Si l’agent en cours garde son dossier après une relance, une notification le
signale et vous dit de l’arrêter et de le relancer. Une conversation Claude
Cloud n’a pas de **Change CWD** : elle travaille sur un clone chez Anthropic.

<a id="allow-list"></a>

### Limiter les dossiers où les chats peuvent démarrer

Pour garder les conversations dans certains dossiers, définissez
`workspaceRootAllowList` dans le [fichier de config](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29) du relais avec une liste de chemins absolus :

```json
{
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"]
}
```

Un dossier est autorisé s’il est l’un des dossiers listés ou s’il se trouve à
l’intérieur de l’un d’eux. `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` définit la même
liste depuis l’[environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29), avec le
séparateur de chemins de votre plateforme ; si les deux sont définis, la
variable l’emporte. Le relais la lit au démarrage. Non définie, ou vide, la
liste autorise n’importe quel dossier existant. La liste vérifie chaque dossier
que vous choisissez ou saisissez dans la boîte de dialogue New chat et dans
**Change CWD**, et refuse ceux qui sont en dehors. **Default** n’envoie aucun
dossier, donc la liste ne le vérifie pas. Une entrée qui n’est pas un dossier
existant est consignée dans le journal et ignorée, pour qu’une faute de frappe
ne puisse pas vous bloquer.

<a id="title"></a>

## Le titre

Une nouvelle conversation s’appelle **New Conversation** (Nouvelle
conversation). Renommez-la dans le [menu `︙`](https://github.com/oar-sh/oar/wiki/Le-menu-de-la-conversation-%28FR%29#menu) de la conversation avec **✍️ Edit conversation title** (Modifier le titre de la conversation), ou faites un clic droit
sur sa ligne dans la [liste](https://github.com/oar-sh/oar/wiki/La-liste-des-conversations-%28FR%29#menu) (un appui long sur un téléphone) et choisissez **Edit title** (Modifier le titre). Un
titre ne peut pas être vide et compte au plus 120 caractères.

<a id="start"></a>

## Quand vous appuyez sur Start chat

1. Le bouton est désactivé pendant que le relais travaille, et la boîte de
   dialogue reste ouverte.
2. Le relais vérifie le dossier, crée la conversation avec votre fournisseur,
   votre modèle et votre effort, et enregistre le dossier.
3. Le relais démarre ensuite le processus worker de la conversation. Le chat
   s’ouvre quand cela a réussi.
4. Le chat s’ouvre vide, avec **No messages yet** (Aucun message pour
   l’instant) et la ligne **Start the conversation below** (Commencez la
   conversation ci-dessous). Le dossier est affiché dans l’en-tête.

Si le worker n’a pas pu démarrer, la conversation existe quand même et s’ouvre,
avec une notification : « The chat was created, but its session could not start: … ». Si le relais a refusé quelque chose, comme le dossier,
la boîte de dialogue reste ouverte avec le message, et vous pouvez corriger
puis appuyer de nouveau sur **Start chat**.

Un chat Claude Cloud crée sa session chez Anthropic avec votre premier message,
pas quand vous appuyez sur **Start chat**.

<a id="cloud"></a>

## Claude Cloud : dépôt et branche

Un [chat Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#start) travaille sur un clone d’un dépôt GitHub, donc la boîte de dialogue
affiche **Repository** (Dépôt) et **Branch** (Branche) au lieu d’un effort de
raisonnement. Le **Working directory** ne sert qu’à les préremplir : le relais
y lit son remote GitHub et sa branche actuelle, et rien n’y tourne.

| Champ | Ce que vous saisissez |
|---|---|
| **Repository** | `owner/repo` ou une URL GitHub. La liste suggère les dépôts que l’app GitHub Claude peut atteindre, et **↻** la relit. |
| **Branch** | Un nom de branche, avec des suggestions pour le dépôt choisi. Vide signifie la branche par défaut du dépôt. |

La liste des modèles est celle du fournisseur Claude, sans les variantes
`[1m]`. <kbd>Ajouté en 0.9.43</kbd> Le modèle présélectionné est celui sur lequel ce
navigateur a démarré en dernier un chat cloud, sinon le premier ; avant 0.9.43,
c’était le **Default model** (Modèle par défaut) de l’onglet Claude Cloud. Les erreurs
apparaissent à côté du champ qu’elles concernent, par exemple
« Enter a GitHub repository. » La boîte de dialogue signale aussi les commits non
poussés, les modifications non commitées et un dépôt que l’app ne peut pas
atteindre.

<a id="image"></a>

## OpenAI Image : qualité et taille

Un chat [**OpenAI Image (BYOK)**](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-start) ne propose que des modèles d’image. La ligne de
raisonnement s’appelle alors **Quality** (Qualité), et une ligne **Size**
(Taille) apparaît :

| Modèle | Tailles |
|---|---|
| `gpt-image-*` et autres modèles d’image | `auto`, `1024x1024`, `1536x1024`, `1024x1536` |
| `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` |
| `dall-e-2` | `256x256`, `512x512`, `1024x1024` |

La taille utilisée en dernier est présélectionnée quand le modèle la propose ;
sinon, la première taille de la liste.

<kbd>Ajouté en 0.9.25</kbd> Une fois le chat ouvert, sa zone de saisie offre davantage : une
taille personnalisée, `xhigh` et `max` sur les modèles les plus récents, jusqu’à
quatre images par message, le format et l’arrière-plan, et des préréglages. Voir
[La zone de saisie d’un chat d’image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-composer).

<a id="by-provider"></a>

## Par fournisseur

Ce qui diffère d’un fournisseur à l’autre figure ci-dessous.

| Fournisseur | Affiché dans la liste comme | Proposé quand | Différences dans la boîte de dialogue |
|---|---|---|---|
| GitHub Copilot | **Copilot** | <kbd>Ajouté en 0.9.30</kbd> Copilot est activé | Affiche le **Context window** en lecture seule quand il est connu. |
| OpenAI | **OpenAI (BYOK)** | OpenAI est activé | Les modèles sont ceux enregistrés pour la clé. |
| OpenAI Image | **OpenAI Image (BYOK)** | OpenAI est activé | Modèles d’image uniquement. **Quality** et **Size**. |
| Claude | **Claude SDK** | Claude est activé | Efforts par modèle ; **Ultracode** sur les modèles `xhigh`. |
| Claude Cloud | **Claude Cloud** | Claude Cloud est activé | **Repository** et **Branch**, pas d’effort, pas de **Change CWD**. |
| Cursor | **Cursor SDK** | Cursor est activé | Efforts par modèle ; certains modèles affichent `none` comme **default**. |
| Grok | **Grok** | Grok est activé | Aucune. |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | **DeepSeek** | **Enable DeepSeek for New Chat model selection** (Activer DeepSeek dans le choix du modèle des nouveaux chats) est activé, ce qui demande une clé d’API enregistrée | Effort `low`, `high` ou `max` sur tous les modèles ; `high` quand il n’y a pas de dernier effort à reprendre. Voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#reasoning-effort). |

Les fournisseurs à activer, et comment, sont décrits dans [Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#switching-on).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/sessions/starting-a-conversation/">oar.sh/fr/docs/sessions/starting-a-conversation/</a>. Les modifications faites ici sont écrasées.</sub>
