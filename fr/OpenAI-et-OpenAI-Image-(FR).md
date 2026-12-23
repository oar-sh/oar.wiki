<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image) · [Deutsch](https://github.com/oar-sh/oar/wiki/OpenAI-und-OpenAI-Image-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/OpenAI-y-OpenAI-Image-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/OpenAI-%E3%81%A8-OpenAI-Image-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E4%B8%8E-OpenAI-Image-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OpenAI-%E8%88%87-OpenAI-Image-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR propose deux fournisseurs qui tournent sur votre propre clé d’API OpenAI, et
vous n’enregistrez la clé qu’une fois pour les deux.

- **OpenAI (BYOK)** est un agent de code. C’est le runtime GitHub Copilot, dirigé
  vers l’API OpenAI (ou un endpoint compatible) avec votre clé au lieu des modèles
  d’un forfait Copilot. Il lit des fichiers, lance des commandes et modifie du code
  comme une conversation Copilot.
- **OpenAI Image (BYOK)** n’est pas un agent. C’est un chat dans lequel chaque message
  devient une requête à l’API Images d’OpenAI, et chaque réponse est une ou plusieurs
  images. <kbd>Ajouté en 0.9.25</kbd> Un agent dans une autre session peut aussi
  en piloter un ; voir [Des agents dans les chats d’image](#image-agents).

Les deux sont facturés sur votre compte OpenAI. Les deux ont besoin de la
GitHub Copilot CLI sur l’hôte du relais, installée et lancée une fois, mais
pas forcément connectée, <kbd>Ajouté en 0.9.33</kbd> en version 1.0.113 ou plus récente : l’agent OpenAI tourne sur le runtime Copilot, et le worker d’un chat
d’image est celui de Copilot, même si ses images viennent du relais.
**Settings → Providers → Copilot** (Réglages → Fournisseurs → Copilot) peut
l’installer ; voir [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install).

<a id="setup"></a>

## La mise en place

Ouvrez [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#openai) (Réglages → Fournisseurs → OpenAI).

| Champ | Ce que c’est | Par défaut |
|---|---|---|
| **OpenAI API key** (Clé d’API OpenAI) | Votre clé. Tant qu’aucune clé n’est enregistrée, le texte indicatif montre le début d’une clé OpenAI ; ensuite, il affiche `Saved API key (enter to replace)` (Clé d’API enregistrée, saisir pour la remplacer). | aucune |
| **Enable OpenAI API key for New Chat model selection** (Activer la clé d’API OpenAI dans le choix du modèle des nouveaux chats) | Propose OpenAI (BYOK) et OpenAI Image (BYOK) dans **New Chat** (Nouveau chat). Il est activé dès que vous enregistrez une clé, et indisponible tant qu’aucune clé n’existe. | activé après le premier enregistrement |
| **Base URL** (URL de base) (facultatif) | Où partent les requêtes. Laissez-le vide pour OpenAI lui-même. | `https://api.openai.com/v1` |

<kbd>Ajouté en 0.9.43</kbd> Il n’y a plus de champ **OpenAI model ID** (ID de modèle
OpenAI) : un chat démarre sur le modèle qu’il nomme. Avant 0.9.43, ce champ
fixait le modèle par défaut, `gpt-4o`.

Appuyez sur **Save OpenAI settings** (Enregistrer les réglages OpenAI). Le relais demande alors à l’endpoint sa liste de modèles
(`/models` sous l’URL de base) et ajoute ce qu’il trouve aux sélecteurs de modèle.
Si cela échoue, les réglages sont quand même enregistrés et une notification en indique la raison ; les modèles
d’avant restent.

La clé est stockée dans la [base de données](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#database) du relais, sur l’hôte. Le champ ne l’affiche plus
jamais : une fois une clé enregistrée, son texte indicatif affiche `Saved API key (enter to
replace)`. Laissez-le vide pour garder la clé enregistrée, ou tapez-en une nouvelle pour la
remplacer.

La ligne d’état sous les champs vous indique où vous en êtes :

```text
OpenAI API is enabled. Select OpenAI in New Chat to use it.
API key saved but currently disabled. Enable it to allow OpenAI selection in New Chat.
Not configured.
```

<kbd>Ajouté en 0.9.46</kbd> Le statut sous la clé indique si elle fonctionne : *saved, not
tested yet* (enregistrée, pas encore testée) tant qu’aucun appel n’a été fait
avec elle, puis le résultat du dernier vrai appel (la liste des modèles, un
turn d’image ou l’étape audio d’un pipeline), avec l’erreur d’OpenAI en cas
d’échec. Une nouvelle clé ou une nouvelle URL de base redevient non testée.
Les erreurs d’OpenAI ne montrent jamais aucune partie de la clé : sa réponse
à une mauvaise clé cite la clé masquée, et cette citation est coupée, comme
tout morceau plus long de la clé enregistrée.

<kbd>Ajouté en 0.9.30</kbd> Tant que la Copilot CLI manque, le sous-onglet indique aussi
*Needs the GitHub Copilot CLI: OpenAI chats run in its worker. No Copilot login
is needed.* (Nécessite la GitHub Copilot CLI : les chats OpenAI tournent dans
son worker. Aucune connexion Copilot n’est nécessaire.) avec un bouton
**Install** (Installer), qui installe la CLI comme le fait le
[sous-onglet Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install). OpenAI n’a pas
besoin de l’[interrupteur](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch) de Copilot.

<a id="off"></a>

### Désactiver OpenAI ou supprimer la clé

| Ce que vous faites | Ce qui se passe |
|---|---|
| Vous désactivez l’interrupteur d’activation | **New Chat** ne propose plus les deux fournisseurs. La clé et la liste des modèles restent enregistrées. Les conversations qui n’ont pas encore envoyé de message restent où elles sont. |
| Vous appuyez sur **Remove saved key** (Supprimer la clé enregistrée) | Après une confirmation, la clé et la liste des modèles sont supprimées et OpenAI est désactivé. <kbd>Ajouté en 0.9.24</kbd> Les modèles qui étaient activés sont conservés pour une clé ajoutée plus tard. <kbd>Ajouté en 0.9.30</kbd> Aucune conversation n’est déplacée : une conversation qui n’a pas encore envoyé de message garde OpenAI, et son premier message échoue au niveau du worker jusqu’à ce qu’une clé soit de nouveau enregistrée. Avant 0.9.30, ces conversations passaient sur Copilot. |
| Vous appuyez sur **Remove saved key** alors qu’une conversation OpenAI a un message ou un élément en file | Refusé. Une alerte affiche `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist. Disable OpenAI for new conversations instead.` et la clé reste. |

Les chats d’image comptent ici comme des conversations OpenAI. En pratique, la clé ne peut
être supprimée qu’une fois supprimées toutes les conversations OpenAI ou OpenAI Image qui ont un
message. Si vous voulez seulement arrêter les nouveaux chats OpenAI, désactivez plutôt
l’interrupteur. Les conversations des autres fournisseurs ne comptent pas.

<a id="base-url"></a>

## Un autre endpoint

Mettez dans **Base URL** l’adresse de n’importe quel endpoint qui parle l’API OpenAI, par
exemple `https://llm.example.com/v1`, et dans **OpenAI API key** la clé qu’attend cet
endpoint. L’agent s’adresse à lui pour les conversations, le relais pour la découverte
des modèles et pour les images. Enregistrer de nouveau l’adresse par défaut efface la
valeur stockée.

L’agent a besoin d’un modèle qui prend en charge l’appel d’outils et le streaming, avec une
fenêtre de contexte d’au moins 128k tokens pour de meilleurs résultats. C’est l’exigence de
la Copilot CLI pour tout modèle apporté avec votre propre clé ; OAR ne le vérifie pas. Un chat
d’image a besoin d’un endpoint qui a la route de génération d’images et, pour les modifications,
la route de modification d’images, et qui liste un modèle d’image.

<a id="agent"></a>

## OpenAI, l’agent

Choisissez **OpenAI (BYOK)** comme **Provider** (Fournisseur) dans **New Chat**. La liste des modèles
est celle enregistrée pour votre clé. <kbd>Ajouté en 0.9.24</kbd> [**🤗 Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models) (Sélectionner des modèles → OpenAI)
choisit lesquels de ses modèles proposent les sélecteurs. La conversation se comporte ensuite comme une conversation
Copilot : le même champ **Mode**, la même queue, le même pilotage, les mêmes cartes de question et les mêmes
outils de fichiers. Voir [Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29)
pour la boîte de dialogue et [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29) pour les modes.

Ce qui découle du fait de tourner sur le runtime Copilot :

- **Le même worker que Copilot.** Chaque conversation tourne dans un worker
  sans interface, sur le SDK fourni avec la Copilot CLI : elle a donc le
  [pilotage](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#sending), le [panneau des tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) et
  les [cartes de question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) comme Copilot ; voir
  [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#worker).
- **Le modèle est figé.** Après le premier message, la zone de saisie est verrouillée sur le
  modèle avec lequel la conversation a démarré, et la note de verrouillage sous **Model** (Modèle),
  dans les réglages de la zone de saisie, le nomme.
- **L’effort de raisonnement dépend du modèle.** Les options de **Reasoning effort** (Effort de raisonnement)
  suivent le nom du modèle. La première option est présélectionnée, sauf si vous en avez
  utilisé une autre la dernière fois.

  | Le nom du modèle commence par | Options |
  |---|---|
  | `gpt-5`, `codex` | `none`, `low`, `medium`, `high`, `xhigh` |
  | `o1`, `o3`, `o4` | `low`, `medium`, `high` |
  | tout le reste | `none` |

- **Format d’échange.** Les modèles `gpt-5`, `codex-`, `o1`, `o1-`, `o3`, `o3-` et `o4-`
  utilisent la Responses API ; les autres utilisent Chat Completions. Cela compte si votre
  endpoint ne prend en charge que l’une des deux.
- **Pas de consommation du forfait.** Les turns OpenAI n’ont pas de ligne de consommation sous la réponse et pas
  d’entrée dans [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#openai) (Vérifier la consommation) ; elles sont réservées à Copilot. Le compactage, les redémarrages et
  la reprise fonctionnent comme pour Copilot : voir [Compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29) et
  [Redémarrages et reprise](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29).

<a id="image"></a>

## OpenAI Image, le chat d’image

Un chat d’image sert à créer et retravailler des images à partir d’une description. Il n’y a
pas d’agent : le relais envoie votre message à l’API Images et affiche ce qui revient
dans le chat.

<a id="image-start"></a>

### En démarrer un

1. Ouvrez **New Chat** et réglez **Provider** sur **OpenAI Image (BYOK)**. Il apparaît
   à côté d’**OpenAI (BYOK)** dès qu’OpenAI est activé.
2. Choisissez un **Model**. Seuls les modèles d’image sont listés : ceux dont le nom commence par
   `gpt-image-` ou `dall-e-`. La découverte des modèles du relais ne garde que les noms qui
   commencent par `gpt-`, `chatgpt-`, `o1`, `o3`, `o4-`, `codex-` ou `openai/` : les modèles
   `gpt-image-*` sont donc trouvés sur votre endpoint, et un modèle `dall-e-*`
   ne l’est pas. Avant 0.9.43, un modèle `dall-e-*` apparaissait si vous
   saisissiez son ID comme **OpenAI model ID**. Si aucun modèle d’image n’est
   listé, il n’y a rien à choisir.
3. Réglez **Quality** (Qualité) et **Size** (Taille).
4. Appuyez sur **Start chat** (Démarrer le chat), puis décrivez l’image.

Un chat avec un modèle qui n’est pas un modèle d’image est refusé : `OpenAI image provider requires an
image model (received "model-name")`.

| Sélecteur | Options | Par défaut |
|---|---|---|
| **Quality** | `auto`, `low`, `medium`, `high` | L’option utilisée la dernière fois (elle partage la mémoire de **Reasoning effort**), sinon `auto` |
| **Size**, `gpt-image-*` et autres modèles d’image | `auto`, `1024x1024`, `1536x1024`, `1024x1536` | La taille utilisée la dernière fois, sinon `auto` |
| **Size**, `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` | La taille utilisée la dernière fois si elle est proposée, sinon `1024x1024` |
| **Size**, `dall-e-2` | `256x256`, `512x512`, `1024x1024` | La taille utilisée la dernière fois si elle est proposée, sinon `256x256` |

« Utilisée la dernière fois » est mémorisé par navigateur. Dans le chat ouvert, les
[réglages](#image-composer) de la zone de saisie prennent le relais, avec plus de
tailles, plus de qualités sur les modèles les plus récents et jusqu’à quatre images
par message. La qualité et la taille se règlent aussi dans
[Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#image).

<kbd>Ajouté en 0.9.43</kbd> Un agent qui démarre un chat d’image sans modèle reçoit le
modèle de sa propre session quand ce modèle fait des images ; sinon rien n’est
créé, et le refus liste les modèles d’image proposés. Avant 0.9.43, un tel chat
tournait sur le premier de `gpt-image-2.5-flare`, son instantané daté et
`gpt-image-2` que contenait la liste des modèles de votre clé, sinon sur le
premier modèle `gpt-image-*` listé.

<a id="image-composer"></a>

### La zone de saisie d’un chat d’image <kbd>Ajouté en 0.9.25</kbd>

Ouvrez **⚙** dans la zone de saisie d’un chat d’image. À côté de **Mode** et de
**Model** (Modèle), les [réglages du chat](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#settings)
contiennent les champs d’image :

| Champ | Options | Ce qu’il règle |
|---|---|---|
| **Preset** (Préréglage) | **None** (Aucun), les cinq intégrés, les vôtres | Remplit les champs ci-dessous en un choix, et **Save as preset…** (Enregistrer comme préréglage…) garde les champs tels qu’ils sont. Voir [Préréglages](#image-presets). |
| **Quality**, à la place de **Effort** | `auto`, `low`, `medium`, `high` ; aussi `xhigh` et `max` sur les modèles `gpt-image-2.5` et `gpt-image-2.6` | Le travail consacré à chaque image. |
| **Image size** (Taille de l’image), à la place de **Context window** (Fenêtre de contexte) | Les tailles du modèle, et **Custom…** (Personnalisée…) sur les modèles `gpt-image-*` | La taille de chaque image. |
| **Count** (Nombre) | 1 à 4 | Images par message. Absent pour `dall-e-3`, qui en crée une. |
| **Format** | **PNG**, **WebP**, **JPEG** | Le type de fichier qu’OpenAI renvoie. Modèles `gpt-image-*` seulement. |
| **Background** (Arrière-plan) | **Auto** (Automatique), **Transparent**, **Opaque** | Si l’image peut avoir un arrière-plan transparent. **Transparent** demande PNG ou WebP : avec JPEG il est grisé, et choisir JPEG règle **Auto**. Modèles `gpt-image-*` seulement. |

**Custom…** ouvre un champ sous le sélecteur avec l’indication `2048x1152`.
Tapez la largeur et la hauteur en pixels, reliées par un `x` ; le champ vérifie
la taille pendant la saisie et dit ce qui ne va pas, par exemple `Enter
WIDTHxHEIGHT, e.g. 2048x1152`. Un message avec une taille que le modèle
n’accepte pas n’est pas envoyé : il reste dans la zone de saisie, et le champ dit
pourquoi.

Ce que chaque famille de modèles accepte, dans la zone de saisie comme de la part
des agents :

| | `gpt-image-*` | `dall-e-3` | `dall-e-2` |
|---|---|---|---|
| Taille | `auto`, ou toute largeur × hauteur dont les deux côtés sont des multiples de 16, le plus long côté au plus 3840, au plus 3840 × 2160 pixels en tout, et un rapport entre 1:3 et 3:1. `gpt-image-2` et les modèles 2.x suivants prennent au moins 655 360 pixels, comme 1024x640 | `1024x1024`, `1792x1024`, `1024x1792` | `256x256`, `512x512`, `1024x1024` |
| Qualité | `auto`, `low`, `medium`, `high` ; `xhigh` et `max` sur les modèles 2.5 et 2.6 | `standard`, `hd` | `standard` |
| Images par message | 1 à 4 | 1 | 1 à 4 |
| Format et arrière-plan | PNG, WebP ou JPEG ; auto, transparent avec PNG ou WebP, ou opaque | aucun | aucun |

Sur un modèle `dall-e-*`, `auto` comme taille ou qualité n’envoie rien : c’est la
valeur par défaut d’OpenAI qui s’applique.

Ce navigateur garde la taille, le nombre, le format, l’arrière-plan et le
préréglage par chat : un chat s’ouvre avec ce que vous y avez utilisé en dernier.
La qualité est enregistrée avec le chat lui-même.

<a id="image-presets"></a>

### Préréglages <kbd>Ajouté en 0.9.25</kbd>

Un préréglage est un ensemble nommé d’options d’image. Cinq sont intégrés :

| Préréglage | Taille | Qualité | Format et arrière-plan |
|---|---|---|---|
| **Draft square** (Brouillon carré) | `1024x1024` | `low` | |
| **Photo landscape** (Photo paysage) | `1536x1024` | `medium` | |
| **Portrait** | `1024x1536` | `medium` | |
| **Wallpaper 4K** (Fond d’écran 4K) | `3840x2160` | `high` | |
| **Sticker** (Autocollant) | `1024x1024` | `medium` | PNG, arrière-plan transparent |

En choisir un dans **Preset** règle les champs qu’il nomme, et une note sous le
sélecteur dit ce qu’il a réglé. Un champ que le modèle du chat n’accepte pas
garde sa valeur, et la note le nomme : `Not for dall-e-3: size 3840x2160. Those
fields keep what they show.` Ce que vous changez après avoir choisi un
préréglage l’emporte sur lui.

**Save as preset…** demande un nom et enregistre la taille, la qualité, le
nombre, le format et l’arrière-plan qu’affichent les champs. Un nom déjà utilisé
demande d’abord : `A preset "Name" exists. Replace it with the options shown
now?`

- Au plus 30 préréglages à vous, avec des noms de 40 caractères au plus.
- Un nom ne peut pas être celui d’un préréglage intégré, quelle que soit la
  casse, ni contenir de caractères de contrôle ou invisibles.
- Vos préréglages sont gardés sur le relais : chaque navigateur et chaque chat
  d’image les propose, et les agents peuvent les nommer.
- Supprimez-les dans [**Settings → Providers → OpenAI**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#openai)
  (Réglages → Fournisseurs → OpenAI), dans la liste **Image presets**
  (Préréglages d’image), avec **Delete** (Supprimer) à côté de chacun. Les
  intégrés portent l’étiquette *built-in* (intégré) et ne peuvent pas être
  supprimés.

Un message garde les options avec lesquelles il a été envoyé : un préréglage
changé ou supprimé ensuite ne change pas un message qui attend encore dans la
file.

<a id="image-progress"></a>

### Pendant que l’image se crée <kbd>Ajouté en 0.9.25</kbd>

La bulle de la réponse montre l’image qui arrive :

1. **Making the image** (Création de l’image), un minuteur (`0:12`) et une ligne
   avec la taille, la qualité, le nombre et le modèle, par exemple `1536x1024 ·
   high · 2 images · gpt-image-2.5-flare`. En dessous, une vignette par image,
   à la forme de la taille demandée : rien ne bouge quand l’image arrive.
2. Deux aperçus par image, au fil du flux d’OpenAI. Chacun prend la place du
   précédent dans sa vignette. Les modèles `dall-e-*` n’envoient pas d’aperçus.
3. Les images terminées, comme réponse.

Si le premier essai échoue et qu’un second commence, *trying again* (nouvel
essai) s’affiche à côté du minuteur, et les vignettes recommencent.

Les aperçus sont réservés à vos navigateurs ouverts. Ils ne font partie ni de
la transcription, ni d’une [vue partagée](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29), ni de la
[galerie de médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery), ni de ce que lisent les
agents, et leurs fichiers sont supprimés à la fin du turn, qu’il ait réussi ou
non.

<a id="image-edit"></a>

### Modifications et suites

Un nouveau message donne une image nouvelle. Pour retravailler une image que vous avez déjà, utilisez **Edit
this image** (Modifier cette image) sous celle-ci :

1. Appuyez sur **Edit this image** sous l’image. Une puce au-dessus de la zone de saisie affiche
   *Editing* (Modification) et le nom de l’image, avec un bouton pour annuler, et le champ de saisie demande
   `Describe how to edit this image…`.
2. Tapez ce qu’il faut changer et envoyez. Le relais envoie exactement cette image et votre texte
   à la route de modification de l’API Images, et la nouvelle image apparaît comme réponse.
3. La nouvelle image a elle aussi **Edit this image**, et un lien **Edited from
   previous image** (Modifiée à partir de l’image précédente) qui ramène à celle dont elle est issue.

Comme la modification part de l’image sous laquelle vous avez appuyé sur le bouton, vous pouvez
créer des branches : modifier de nouveau une image plus ancienne sans entraîner les suivantes. La
puce disparaît une fois le message envoyé.

Vous pouvez aussi [joindre vos propres images](https://github.com/oar-sh/oar/wiki/La-zone-de-saisie-%28FR%29#attachments)
à un message dans un chat d’image. <kbd>Ajouté en 0.9.25</kbd> Toutes partent dans la
modification, dans l’ordre où vous les avez jointes, la première comme base ;
avant 0.9.25, seule la première était utilisée. Le format et l’arrière-plan que
vous avez réglés parviennent aussi à OpenAI.

Avant 0.9.28, **Edit this image** pouvait être désactivé avec *Generated-image
continuity* (Continuité des images générées) dans [**Settings →
Features**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#features) (Réglages → Fonctionnalités).
Cet interrupteur a disparu, et le bouton est toujours là.

<a id="image-storage"></a>

### Où vivent les images

Le relais enregistre chaque image générée comme un fichier sur l’hôte, dans le dossier
d’état de session de la Copilot CLI (`~/.copilot/session-state`, ou le dossier indiqué par
`COPILOT_SESSION_STATE_DIR`), sous la conversation. Il les affiche dans le chat
à partir de là, et un [lien partagé en lecture seule](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) les affiche aussi. Elles restent aussi longtemps que la
conversation ; supprimer la conversation supprime ses images.
<kbd>Ajouté en 0.9.25</kbd> Les aperçus d’un turn en cours sont à côté, dans un dossier
`partials`, jusqu’à la fin du turn. Les images apparaissent aussi dans la
[galerie de médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29#gallery), marquées ✨.

<a id="image-failures"></a>

### Quand une requête échoue <kbd>Ajouté en 0.9.25</kbd>

Un message coûte au plus deux requêtes à OpenAI.

- **Le temps.** OpenAI dispose de 3 minutes pour une nouvelle image et de 5
  minutes pour une modification, flux d’aperçus compris. Les deux limites sont
  [`openaiImageGenerateTimeoutMs` et `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29#turns)
  dans `config.json`.
- **Un second essai.** Un délai dépassé, une erreur serveur, ou une connexion
  ou un flux d’aperçus qui se coupe, est essayé une seconde fois. Si cela échoue
  aussi, le turn se termine sur une note qui dit si la requête a pu être
  facturée, comme `OpenAI did not answer within 180 s (tried twice); the request
  may have been billed; retry the message.`
- **Pas de second essai.** Un refus d’OpenAI, dont une limite de débit ou un
  quota épuisé, termine le turn tout de suite avec le message d’OpenAI :
  `OpenAI refused the image request (400): …`. Une exception : un endpoint
  compatible OpenAI qui refuse les champs de flux reçoit la requête une fois de
  plus sans eux, et c’est la seconde requête.
- **Les deux ont pu être facturés.** Quand le second essai réussit après un
  premier qui a pu atteindre OpenAI, la réponse le dit après sa ligne : `Note:
  OpenAI did not answer the first try within 180 s; it was sent once more and
  the first try may have been billed as well.` Un endpoint injoignable est lui aussi essayé une
  seconde fois ; quand OpenAI n’a pas pu être joint du tout, il n’y a pas de telle note : `OpenAI could not be reached;
  nothing was billed; retry the message.`
- **Jamais remis en file.** Un turn d’image dont la requête est partie ne
  retourne pas dans la file, et un redémarrage du relais pendant l’appel le
  termine sur une note « may have been billed ». Avant 0.9.25, un turn d’image
  en échec retournait dans la file jusqu’à cinq fois, chaque fois une nouvelle
  requête, et finissait en « Relay timeout after 5 attempts ».

<a id="image-not"></a>

### Ce qu’un chat d’image n’a pas

La requête se compose seulement de votre texte et, pour une modification, des images. Il n’y a donc pas
de dossier de travail à lire ou à écrire, pas d’outils, pas de questions d’un agent, pas de
pilotage d’un turn en cours, pas de tâches de fond et pas de compactage. Le champ
**Mode** s’affiche toujours, mais n’a aucun effet ; voir
[Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#openai-image). Rien ne tourne sur l’hôte du
relais à part la requête.

<a id="image-agents"></a>

### Des agents dans les chats d’image <kbd>Ajouté en 0.9.25</kbd>

Un agent dans une autre session, sur ce relais ou sur un relais appairé, peut
démarrer un chat d’image et lui envoyer des prompts avec le `relay_tool`, avec la
taille, la qualité, le nombre, le format, l’arrière-plan ou un préréglage pour
chaque turn, et avec des images tirées des fichiers du relais à modifier. Ses
turns coûtent et comptent dans le [plafond journalier](#daily-cap) comme les
vôtres. Voir [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#images) et
la [référence de `relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#images).

<a id="costs"></a>

## Coûts

Les deux fournisseurs sont facturés sur votre compte OpenAI, ou sur le compte auquel appartient
votre endpoint. OAR ne mesure pas l’agent OpenAI : ses turns n’ont pas de ligne de
coût, et leurs tokens figurent dans l’onglet **Copilot** de
[**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#tokens) (Vérifier la consommation).
Surveillez ces dépenses dans le tableau de bord de votre fournisseur. Un turn
d’agent peut faire de nombreuses requêtes au modèle, car chaque étape d’outil est
un aller-retour de plus.

<a id="image-costs"></a>

### Ce que coûtent les turns d’image <kbd>Ajouté en 0.9.25</kbd>

Le relais chiffre chaque essai d’un turn d’image quand il se termine, à partir
de la consommation qu’OpenAI rapporte et des tarifs publiés d’OpenAI pour ce
modèle, qu’OAR garde dans une table à lui. Vous le voyez à trois endroits :

- **La ligne de la réponse** se termine par le coût :
  `2 images · 1536x1024 · gpt-image-2.5-flare · ~USD 0.42`. Elle ajoute
  *(estimate)* quand une partie est estimée, et *(price unknown, estimated)*
  pour un modèle que la table ne connaît pas. À partir de 80 % du [plafond
  journalier](#daily-cap), elle nomme aussi la dépense du jour : `· today USD
  4.10 of 5.00 (82 %)`.
- **Le menu `︙` de la conversation** a une ligne avec ce qu’ont coûté les
  images du chat : `OpenAI images: USD 0.84 in this chat (4 images)`.
- **[Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#openai-images)** a un onglet
  **OpenAI images** (Images OpenAI) avec aujourd’hui, ce mois-ci et le plafond.

Quand OpenAI ne rapporte aucune consommation pour un essai qui a pu être
facturé quand même (un délai dépassé, une erreur serveur, une connexion ou un
flux coupés), le relais compte une estimation à partir du modèle, de la taille
et de la qualité : la sortie de l’image, 100 tokens de sortie pour chaque aperçu
arrivé, et une provision pour l’entrée, 500 tokens pour le prompt et 4 000 pour
chaque image jointe, puisqu’OpenAI ne publie pas de chiffres d’entrée. Un modèle
que la table ne connaît pas est compté au prix le plus élevé que la table donne
pour cette taille et cette qualité. Ce sont les chiffres d’OAR, pas la facture
d’OpenAI : la page de consommation d’OpenAI a chaque requête de la clé.

<a id="daily-cap"></a>

### Le plafond journalier <kbd>Ajouté en 0.9.25</kbd>

Le relais arrête les turns d’image dès qu’ils ont coûté **USD 5** dans la
journée, sauf si vous changez le plafond dans [**Settings → Providers → OpenAI →
Daily image cap (USD)**](https://github.com/oar-sh/oar/wiki/Settings-%28R%C3%A9glages%29-%28FR%29#openai) (Réglages →
Fournisseurs → OpenAI → Plafond journalier des images, USD). `0` signifie pas de
plafond ; <kbd>Ajouté en 0.9.46</kbd> tout autre plafond vaut au moins USD 0,01 (un plus
petit était arrondi à 0, donc sans plafond, auparavant). La journée est la
journée locale du relais, et elle recommence à minuit. <kbd>Ajouté en 0.9.46</kbd> Les
[étapes audio](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#audio) d’un pipeline ont leur propre plafond,
**Daily audio cap (USD)** (Plafond journalier de l’audio, USD), USD 2 par
défaut, qui fonctionne de la même façon.

- **Avant chaque requête**, le relais ajoute l’estimation de cette requête à
  ce que la journée a déjà coûté, estimations et requêtes en cours comprises. Si
  la somme devait dépasser le plafond, la requête n’est pas envoyée, et le turn se
  termine sur une note comme `Today's estimated OpenAI image spend on this relay,
  USD 4.95, and this turn's estimate, USD 0.17, would pass the daily cap of USD
  5.00, so nothing was sent to OpenAI.`, avec un bouton **OpenAI image cap**
  (Plafond d’images OpenAI) qui ouvre le réglage.
- **Une fois le plafond atteint**, un nouveau message à un modèle d’image est
  refusé avant d’entrer dans la file, de votre part comme de celle des agents,
  et il dit `Nothing was sent.` Un turn déjà en cours se termine. Les chats sur
  d’autres modèles ne sont jamais concernés.
- **Avertissements.** À partir de 80 % du plafond, un chat d’image affiche la
  dépense du jour au-dessus de la zone de saisie, `Today's OpenAI image spend:
  USD 4.10 of 5.00`, en ambre ; au plafond elle passe au rouge : `Daily image
  cap reached: image turns are refused until tomorrow (relay time) or until you
  allow more today in Settings → Providers → OpenAI`.
- **Autoriser pour aujourd’hui.** Sous le champ du plafond, après son texte d’aide et la dépense du jour, **Allow past the cap for
  today** (Autoriser aujourd’hui au-delà du plafond), ou **Allow for today**
  (Autoriser pour aujourd’hui) une fois le plafond atteint, laisse les turns
  d’image tourner jusqu’à minuit, heure du relais. **Stop allowing** (Ne plus
  autoriser) l’annule. Vous seul pouvez le faire, dans les réglages : ni un agent
  ni un relais appairé.

<a id="compare"></a>

## Côte à côte

| | OpenAI (BYOK) | OpenAI Image (BYOK) |
|---|---|---|
| Ce qui tourne | Le runtime Copilot, avec votre clé | Le relais, qui appelle l’API Images |
| A besoin de la Copilot CLI | Installée et lancée une fois | Installée et lancée une fois |
| Réponse | Texte, code, activité des outils | De 1 à 4 images par message, avec une ligne de coût |
| Modèles | Les modèles de chat découverts | `gpt-image-*` et `dall-e-*` |
| Sélecteurs de New Chat | **Reasoning effort** | **Quality** et **Size** |
| Réglages de la zone de saisie | **Effort** | **Preset**, **Quality**, **Image size**, **Count**, **Format**, **Background** |
| Outils, dossier de travail, modes du relais | Oui | Non (le champ **Mode** n’a aucun effet) |
| Pilotage, tâches de fond, cartes de question | Oui | Non |
| Suite | La conversation continue | **Edit this image**, ou des images jointes |
| Dépenses | Non mesurées par OAR | Chiffrées par turn, avec un [plafond journalier](#daily-cap) |

<a id="troubleshooting"></a>

## Si ça ne marche pas

| Vous voyez | Cause et solution |
|---|---|
| OpenAI (BYOK) et OpenAI Image (BYOK) n’apparaissent pas dans **Provider** | Aucune clé n’est enregistrée, ou l’interrupteur d’activation est désactivé. Ouvrez **Settings → Providers → OpenAI**. |
| `OpenAI API key is not configured` au démarrage d’un chat | Aucune clé n’est enregistrée. Enregistrez-en une de nouveau. |
| `Save an OpenAI API key before enabling OpenAI.` | Vous avez activé l’interrupteur sans clé enregistrée. Saisissez une clé et appuyez sur **Save OpenAI settings**. |
| Une notification après l’enregistrement indique que la découverte des modèles a échoué, comme `OpenAI model discovery failed (401)` | L’endpoint a refusé la clé, ou l’URL de base est fausse. Les réglages sont enregistrés ; corrigez la clé ou l’URL et enregistrez de nouveau. |
| `OpenAI model "name" is not available` | Le modèle n’est pas dans la liste enregistrée. Vérifiez la liste des modèles de l’endpoint, ou appuyez sur **Refresh** (Actualiser) dans [**Select Models**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models). |
| Un chat d’image n’a aucun modèle à choisir | L’endpoint ne liste aucun modèle `gpt-image-*` ou `dall-e-*`. |
| `Name a model: … No session was created.` | <kbd>Ajouté en 0.9.43</kbd> Un agent a démarré un chat d’image sans modèle, et le modèle de sa propre session ne fait pas d’images. Nommez l’un des modèles d’image que liste le refus, ou activez-en un dans [**Select Models → OpenAI**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#select-models). |
| `OpenAI refused the image request (401): …` ou un autre statut | L’endpoint a rejeté la requête. Le message d’OpenAI suit le statut. Une mauvaise clé, l’absence d’accès à ce modèle, ou une taille ou une qualité refusée en sont les causes habituelles. |
| `OpenAI could not be reached; nothing was billed; retry the message.` | Le relais n’a pas pu joindre l’endpoint. Vérifiez l’URL de base et le réseau de l’hôte. |
| Une réponse qui se termine par `the request may have been billed; retry the message.`, comme `OpenAI did not answer within 180 s (tried twice); …` | OpenAI n’a pas répondu à temps, a répondu par une erreur serveur, la connexion s’est coupée ou le relais a redémarré pendant l’appel. Le relais essaie au plus deux fois, jamais une troisième : réessayez seulement si le coût vous convient. Un endpoint lent obtient plus de temps avec [`openaiImageGenerateTimeoutMs` et `openaiImageEditTimeoutMs`](https://github.com/oar-sh/oar/wiki/config.json-%28FR%29#turns), jusqu’à 5 minutes. Voir [Quand une requête échoue](#image-failures). |
| Une ligne rouge sous **Custom…**, et le message reste dans la zone de saisie | Le modèle n’accepte pas cette taille. Voir le tableau de [La zone de saisie](#image-composer). |
| `Not for <model>: …` sous **Preset** | Le préréglage nomme un champ que ce modèle n’accepte pas ; le champ garde sa valeur. |
| *Daily image cap reached* (Plafond journalier des images atteint) au-dessus de la zone de saisie, une réponse qui se termine par `… would pass the daily cap of USD 5.00, so nothing was sent to OpenAI.`, ou un envoi d’agent refusé avec `OPENAI_IMAGE_DAILY_CAP_REACHED` | La dépense d’images du jour a atteint le [plafond journalier](#daily-cap). Appuyez sur **OpenAI image cap** sur la réponse en échec, ou ouvrez **Settings → Providers → OpenAI** : relevez **Daily image cap (USD)** ou appuyez sur **Allow for today**. Le plafond recommence à minuit, heure du relais. |
| Un chat Copilot sur un modèle `gpt-image-*` est refusé : `"gpt-image-2" makes images: start an OpenAI Image chat (provider openai) for it.` | <kbd>Ajouté en 0.9.25</kbd> Le runtime Copilot ne sait pas créer d’images. La liste des modèles de Copilot les laisse de côté ; démarrez un chat OpenAI Image. |
| Une modification indique `The parent generated image is unavailable` | Le fichier de l’image a disparu de l’hôte. Repartez d’une nouvelle image. |
| `Cannot remove OpenAI API key while N active OpenAI conversation(s) still exist…` | Voir [Désactiver OpenAI ou supprimer la clé](#off). |
| L’agent OpenAI ne démarre pas | Vérifiez que la Copilot CLI est installée sur l’hôte (voir [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install)) et que le modèle convient à l’endpoint, y compris le format d’échange décrit plus haut. |
| Un chat échoue avec *Copilot SDK not found. Install the GitHub Copilot CLI and run it once (copilot --version); no relay restart is needed. Looked in: …* | <kbd>Ajouté en 0.9.28</kbd> Le relais n’a trouvé aucun runtime de la Copilot CLI, dont les chats OpenAI et OpenAI Image ont aussi besoin. Installez la CLI depuis **Settings → Providers → Copilot**, ou installez-la vous-même et lancez une fois `copilot --version`, puis renvoyez le message. Voir [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install). |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/providers/openai/">oar.sh/fr/docs/providers/openai/</a>. Les modifications faites ici sont écrasées.</sub>
