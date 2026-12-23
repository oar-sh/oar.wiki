<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/The-composer) · [Deutsch](https://github.com/oar-sh/oar/wiki/Der-Eingabebereich-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/El-%C3%A1rea-de-redacci%C3%B3n-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E5%85%A5%E5%8A%9B%E6%AC%84-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BE%93%E5%85%A5%E5%8C%BA-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E8%BC%B8%E5%85%A5%E5%8D%80-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

La zone de saisie est le champ en bas d’une conversation. Vous y écrivez le
message suivant, choisissez comment l’agent doit le traiter, joignez des
fichiers et envoyez. Ce que vous avez tapé sans l’envoyer est conservé comme
brouillon sur le relais : il est donc toujours là quand vous rechargez la page
ou ouvrez la conversation sur un autre appareil.

<a id="controls"></a>

## Les commandes

<kbd>Ajouté en 0.9.21</kbd> Une rangée fine au-dessus du champ de texte porte les commandes,
et **Send** (Envoyer) se trouve à côté du champ de texte :

| Commande | Ce qu’elle fait |
|---|---|
| **⚙**, info-bulle **Chat settings** (Réglages du chat) | Ouvre les [réglages du chat](#settings) : mode, modèle, effort de raisonnement, fenêtre de contexte et facturation. |
| Le libellé | Indique avec quoi le message suivant s’exécute, sous la forme modèle · effort · mode, par exemple `🔒 Opus 5.5 · high · Auto`. **🔒** s’affiche tant que le chat est limité aux modèles de son fournisseur, **Auto** désigne le mode **Autopilot**, et la fenêtre de contexte s’ajoute à la fin quand ce n’est pas celle du modèle par défaut. Un appui ouvre les réglages à l’endroit sur lequel vous avez appuyé. |
| **Code** ou **API** à la fin du libellé | <kbd>Ajouté en 0.9.42</kbd> La facturation d’un chat Claude, en un mot : **Code** (orange) sur l’abonnement Claude, **API** (jaune) sur une clé d’API. Affichée tant que [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing) est activée avec une clé enregistrée. Un appui sur le mot ouvre les réglages sur **Billing** (Facturation). Avant 0.9.42, c’était une pastille à côté du libellé, **Subscription** (Abonnement) ou **API key** (Clé d’API). |
| **🧰 N off** (N désactivés) | <kbd>Ajouté en 0.9.46</kbd> Affiché tant que N outils de la session sont désactivés. Un appui ouvre la boîte de dialogue 🧠 sur son onglet [🧰 Tools](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#tools) (Outils). |
| La puce des tâches | <kbd>Ajouté en 0.9.42</kbd> Une puce dans la rangée du libellé qui résume les [tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29), comme **2 finished**. Un appui ouvre le [panneau des tâches](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#panel) au-dessus de la zone de saisie. |
| 📁, **Browse files** (Parcourir les fichiers) | Ouvre l’[explorateur de fichiers](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29). Sur un téléphone, c’est 🗂️, avec l’info-bulle **Open file explorer** (Ouvrir l’explorateur de fichiers). |
| 📎, **Attach file** (Joindre un fichier) | Ouvre le sélecteur de fichiers de votre appareil. Voir [Pièces jointes](#attachments). |
| 🙂, info-bulle **Emoji picker (Tip: Win + .)** (Sélecteur d’emoji, astuce : Win + .) | Ouvre une grille de 24 emoji. Un clic en insère un à l’emplacement du curseur et ferme la grille. Le bouton affiche ensuite le dernier utilisé ; le navigateur s’en souvient. Absent sur un téléphone. |
| Champ de texte | S’agrandit avec ce que vous tapez, jusqu’à une limite, puis défile. |
| **Send** | Envoie le message. Le libellé change pendant qu’un turn tourne, voir [Envoi](#sending). |

Avant 0.9.21, le mode, le modèle, l’effort et la fenêtre de contexte étaient
des listes déroulantes dans la zone de saisie elle-même, et l’interrupteur de
facturation se trouvait en dessous.

Au-dessus du champ de texte, la zone de saisie affiche les puces des fichiers
joints, une note quand un modèle risque de ne pas pouvoir lire les images et le
panneau des tâches décrit dans
[Tâches de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29) une fois que vous l’ouvrez.
<kbd>Ajouté en 0.9.42</kbd> La ligne qui résumait les tâches de fond au-dessus de la zone
de saisie a disparu ; son résumé est la puce des tâches dans la rangée du
libellé.
Un téléphone tenu à l’horizontale replie la rangée du libellé pendant que vous
tapez ; voir
[Un téléphone tenu à l’horizontale](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#phone-landscape).

<a id="settings"></a>

## Réglages du chat <kbd>Ajouté en 0.9.21</kbd>

**⚙**, ou un appui sur le libellé ou sur son mot de facturation, ouvre
**Chat settings**. Sur un ordinateur, ils s’ouvrent dans une petite fenêtre
au-dessus de la rangée, sur un téléphone dans un panneau qui monte du bas de
l’écran. **✕**, Échap, un appui en dehors ou le bouton retour les ferme.

| Champ | Ce qu’il règle |
|---|---|
| **Mode** | Le mode du relais du message suivant : **Agent**, **Ask**, **Plan** ou **Autopilot**. Voir [Modes du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29). |
| **Model** (Modèle) | Le modèle du message suivant. Il ne propose que les modèles du fournisseur de la conversation, et la note en dessous le dit. Voir [Modèles et raisonnement](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29). |
| **Effort** | L’intensité de la réflexion du modèle sur le message suivant. Il affiche **Unavailable** (Indisponible) et est grisé quand le modèle n’a pas ce réglage. |
| **Context window** (Fenêtre de contexte) | La [taille de contexte](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29) du modèle, quand il en propose plusieurs. |
| **Billing** | L’interrupteur `Subscription \| API key` d’un chat Claude, tant que Claude API est activée avec une clé enregistrée. Voir [Basculer un chat](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing). |
| **🧠 Context usage** (Utilisation du contexte) | Ouvre la fenêtre [*Context usage*](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#dialog). |

Les valeurs s’appliquent au message suivant, pas à la conversation. Un chat
d’image affiche **Quality** (Qualité) et **Image size** (Taille de l’image) à la
place de **Effort** et **Context window**, et <kbd>Ajouté en 0.9.25</kbd> en plus **Preset**
(Préréglage), **Count** (Nombre), **Format** et **Background** (Arrière-plan), là où le modèle les accepte ;
voir [La zone de saisie d’un chat d’image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-composer). Une conversation
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29) n’a ni mode, ni fenêtre de
contexte, ni effort de raisonnement : ses réglages n’affichent donc que
**Model**, et son libellé que le modèle.

<a id="usage-warning"></a>

## L’avertissement de consommation Claude <kbd>Ajouté en 0.9.21</kbd>

Près d’une limite d’utilisation Claude, une conversation Claude affiche une
courte ligne au-dessus de la zone de saisie, par exemple :

```text
⚠ Claude 94 % weekly · resets Tue 04:00
```

Un appui dessus, ou le pointeur au-dessus, affiche la phrase complète. **✕** la
masque jusqu’au prochain relevé. Voir
[L’avertissement avant la limite](https://github.com/oar-sh/oar/wiki/Quand-une-limite-d%E2%80%99utilisation-est-atteinte-%28FR%29#warning).

<a id="sending"></a>

## Écrire et envoyer

**Ctrl+Enter** (**Cmd+Enter** sur un Mac) envoie le message. Un simple **Enter**
n’envoie pas : il commence une nouvelle ligne, tout comme **Shift+Enter**. Vous
ne pouvez pas changer ce comportement. Sur un téléphone, la touche Entrée du
clavier virtuel ajoute une ligne et vous appuyez sur **Send**.

Après un envoi sur un écran étroit (680 pixels ou moins), la zone de saisie libère le clavier. Sur un ordinateur, elle
garde le focus.

Le libellé du bouton d’envoi dépend de l’état de la conversation :

| État | Bouton | Info-bulle |
|---|---|---|
| Aucun turn ne tourne | **Send** | **Send message** (Envoyer le message) |
| Un turn tourne, vous avez tapé quelque chose, et le fournisseur accepte un message dans un turn en cours | **Steer** (Piloter) | **Steer message into the running turn** (Piloter le turn en cours avec le message) |
| La même chose, sur un fournisseur qui ne le peut pas, ou pendant que le turn attend une réponse à une question ou compacte | **Queue** (Mettre en file) | **Queue message behind current turn** (Mettre le message en file après le turn en cours), ou la raison pour laquelle le message attend |
| Un turn tourne et la zone de saisie est vide | **Send**, désactivé | **Type a message to send** (Saisissez un message à envoyer) |
| Des pièces jointes sont encore en cours d’envoi | désactivé | **Waiting for attachments to finish uploading** (En attente de la fin de l’envoi des pièces jointes) |
| La conversation est archivée | désactivé | **This conversation is archived. Unarchive it to continue.** (Cette conversation est archivée. Désarchivez-la pour continuer.) |
| <kbd>Ajouté en 0.9.30</kbd> Un chat Copilot alors que Copilot est désactivé | **Copilot settings** (Réglages Copilot), qui ouvre Settings → Providers → Copilot (Réglages → Fournisseurs → Copilot) | **Copilot is switched off on this relay. Switch it on in Settings → Providers → Copilot to continue this chat.** (Copilot est désactivé sur ce relais. Activez-le dans Settings → Providers → Copilot pour continuer ce chat.) |
| <kbd>Ajouté en 0.9.30</kbd> Aucun chat n’est ouvert alors que Copilot est désactivé | **New chat** (Nouveau chat), qui ouvre [New Chat](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29) | **Start a chat with + New Chat: it asks for the provider and the model.** (Démarrez un chat avec + New Chat : la boîte de dialogue demande le fournisseur et le modèle.) |

Ce que fait un message de pilotage ou mis en file est décrit dans
[Pendant qu’un turn tourne](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#sending). Les
fournisseurs qui permettent le pilotage figurent dans le tableau de
[Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#matrix).

Le message est le texte du champ avec ses sauts de ligne, sans les espaces en début et en fin.

<a id="slash"></a>

## Commandes slash

Un message qui commence par `/` peut être une commande qu’OAR exécute
lui-même, sans demander à l’agent. OAR en a deux :

| Commande | Ce qu’elle fait |
|---|---|
| `/compact` | Continue dans une nouvelle conversation amorcée avec un résumé, sur le même fournisseur et le même modèle. Voir [Compacter une conversation](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#manual). |
| `/preview <port\|dir> [label]` | Publie un serveur de dev en cours d’exécution ou un dossier sur l’hôte des aperçus. `/preview list` liste les aperçus actifs et `/preview close <token>` en ferme un. Voir [Ce que vous voyez](https://github.com/oar-sh/oar/wiki/preview-%28FR%29#what-you-see). |

Taper `/` comme premier caractère ouvre un menu de ces commandes, chacune avec
une courte description. Continuez à taper pour affiner la liste. Après
`/preview `, le menu propose `list`, `close` et une indication pour chacune des
deux formes ; après `/preview close `, il liste les aperçus actifs, ceux de
cette conversation en premier. Le menu ne complète qu’au début d’un message :
un `/` ailleurs n’est qu’un caractère, tout comme un slash sur une ligne
suivante.

Touches dans le menu :

| Touche | Effet |
|---|---|
| Up / Down | Déplace la surbrillance. Rien n’est en surbrillance au départ. |
| Tab | Accepte la ligne en surbrillance, ou la première. |
| Enter | Accepte la ligne seulement si vous l’avez atteinte avec les flèches. Sinon, c’est une nouvelle ligne comme d’habitude. |
| Ctrl+Enter / Cmd+Enter | Envoie toujours. |
| Escape | Ferme le menu. |

`/compact` ne s’exécute que s’il constitue tout le message et que rien n’est
joint. `/preview` s’exécute quand rien n’est joint. Avec du texte après
`/compact`, ou avec une pièce jointe, le message part vers l’agent comme du
texte ordinaire.

<a id="unknown-command"></a>

### Une commande inconnue

Un message qui commence par `/` mais n’est pas l’une des commandes d’OAR est
probablement une faute de frappe, et l’envoyer coûterait un turn à l’agent.
OAR retient donc une fois un tel message d’une seule ligne et affiche un
avis :

```text
Unknown command /compcat — press send again to send as text.
```

Renvoyez le même texte dans les 8 secondes et il part vers l’agent comme du
texte. Cette vérification ne s’applique pas aux messages de plusieurs lignes
ni à ceux qui ont des pièces jointes.

OAR n’exécute pas les commandes slash propres à un fournisseur et ne les liste
pas dans le menu. Leur texte est envoyé à l’agent comme n’importe quel autre
message, après la retenue décrite ci-dessus.

<a id="mentions"></a>

## Mentions

Taper `@` au début d’un mot ouvre un menu des relais auxquels ce relais est
[associé](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#pairing). Il liste ceux dont le nom ou le nom d’hôte commence par ce que vous avez
tapé, avec une pastille indiquant si le relais est en ligne. En choisir un
écrit `@name ` dans le message (`@host ` quand le nom est vide ou que deux relais le partagent). C’est cette mention qui permet à l’agent de la conversation
d’utiliser ce relais. Voir [Mentionner un relais pour le déverrouiller](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#unlock).

Les touches sont celles du menu slash : Up et Down pour mettre en
surbrillance, Tab pour accepter, Enter pour accepter une ligne atteinte avec
les flèches, Escape pour fermer, et Ctrl/Cmd+Enter envoie toujours. Le menu se
ferme quand ce que vous avez tapé ne correspond à aucun relais, si bien que
`@file:` et tout autre texte après un `@` ne sont pas touchés. `@` ne propose
rien d’autre.

<a id="file-references"></a>

## Références de fichiers

Pour indiquer à l’agent un fichier ou un dossier du dossier de travail, placez
un token de référence dans le message :

```text
Please look at `@file:src/app.js` and the tests in `@folder:tests`.
```

Vous n’avez pas à les taper. Dans l’[explorateur de fichiers](https://github.com/oar-sh/oar/wiki/L%E2%80%99explorateur-de-fichiers-%28FR%29#references), cliquez sur le titre
de l’aperçu d’un fichier ouvert pour copier son token, ou sur le bouton
**Copy `@folder`** (Copier @folder) au-dessus de la liste des dossiers pour
copier celui du dossier ouvert. Les deux copient le token entouré d’accents
graves ; vous le collez dans la zone de saisie. Les chemins dans un dépôt sont
relatifs à celui-ci, et les chemins sur un lecteur gardent leur forme
complète, comme `C:/projects/shop`.

Le token reste dans le message sous forme de texte, et l’agent ouvre le
fichier lui-même. En plus, pour un token `@file:` qui désigne une image de
1 Mo au plus, le relais joint l’image au message, de sorte qu’un modèle capable
de voir les images en reçoit le contenu. Une image plus grande reste une
simple référence. Le texte et les autres fichiers ne sont jamais joints par un
token. Un token compte dans la limite de six pièces jointes.

<a id="attachments"></a>

## Pièces jointes

Joignez des fichiers avec le bouton 📎, en les collant depuis le
presse-papiers ou en les déposant sur la zone de saisie. Pendant que vous
faites glisser, la zone de saisie affiche **Drop files to attach** (Déposez
des fichiers pour les joindre). Un collage qui contient un fichier le joint et
ignore le texte qui l’accompagne ; un collage de texte seul est un collage
ordinaire. Une image collée sans vrai nom s’appelle `pasted-` suivi de la date
et de l’heure.

- **Types.** N’importe quel fichier. Une conversation Claude Cloud n’accepte
  que les images, voir [Par fournisseur](#by-provider).
- **Nombre.** Jusqu’à 6 par message. Quand il en arrive davantage, les
  premières sont gardées et un avis indique combien ont été écartées : `Only 6 attachments allowed — 2 files were dropped.`
- **Taille.** Jusqu’à 64 Mo par fichier.
- **Envoi.** Un fichier est envoyé dès que vous l’ajoutez, pas au moment où
  vous envoyez le message. La puce affiche un indicateur de chargement, et
  **Send** attend que tous les envois soient terminés. Une puce avec ⟳ est un
  envoi qui a échoué : cliquez dessus pour réessayer.
- **Retrait.** Cliquez sur le **×** d’une puce. Le fichier quitte le
  brouillon.
- **Où ils sont conservés.** Les fichiers envoyés sont stockés sur le relais.
  Un fichier envoyé avec un message reste avec ce message jusqu’à la
  suppression de la conversation. Un fichier auquel aucun message ni brouillon
  ne fait référence est supprimé une fois qu’il a plus de 24 heures. Voir
  [Fichiers et dossiers](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#retention).

Les images sont réduites avant l’envoi, quand le navigateur en est capable.
Une image de plus de 2 Mo (hors GIF, SVG et APNG) est réenregistrée en JPEG,
et redimensionnée si son plus grand côté dépasse 2560 pixels. Si le résultat
n’est pas plus petit, l’original est utilisé. Une image qui n’est ni PNG, ni
JPEG, ni GIF, ni SVG, ni APNG, comme WebP, AVIF, HEIC ou BMP, est convertie en
JPEG à sa taille, quelle que soit sa taille. Si un modèle risque de ne pas
pouvoir lire les images, une note au-dessus du champ indique que l’image
partira plutôt sous forme de référence de fichier.

Appuyer sur la puce d’une image (elle porte une marque 🖍️) l’ouvre pour
l’annoter, voir [Médias](https://github.com/oar-sh/oar/wiki/Images%2C-m%C3%A9dias-et-formules-%28FR%29).

<a id="by-provider"></a>

### Par fournisseur

Tous les fournisseurs acceptent les pièces jointes, mais ils diffèrent dans la
façon dont le fichier parvient à l’agent. Sauf sur Claude Cloud, le texte du
message nomme aussi chaque pièce jointe, avec son chemin quand il y en a un.

| Fournisseur | Images | Autres fichiers |
|---|---|---|
| GitHub Copilot et OpenAI | Intégrées jusqu’à 5 Mo, sous forme de chemin de fichier au-delà | En pièce jointe avec son chemin |
| Claude | Intégrées jusqu’à 5 Mo (JPEG, PNG, GIF, WebP), sous forme de chemin au-delà ou pour les autres types d’image | Sous forme de chemin dans le message |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | Comme Claude sur un modèle qui accepte les images (DeepSeek Flash) ; sous forme de chemin dans le message sur un modèle qui ne les accepte pas (DeepSeek V4 Pro) | Sous forme de chemin dans le message |
| Claude Cloud | Intégrées, JPEG, PNG, GIF ou WebP jusqu’à 5 Mo | Refusés |
| Cursor | Intégrées jusqu’à 5 Mo, sous forme de chemin au-delà | Sous forme de chemin dans le message |
| Grok | Sous forme de chemin dans le message | Sous forme de chemin dans le message |

Sur Claude Cloud, la zone de saisie refuse tout le reste dès que vous
l’ajoutez, avec un avis comme `Claude Cloud chats take images only (JPEG, PNG, GIF or WebP up to 5 MB). Not attached: notes.pdf.`
Le bac à sable ne peut pas lire les fichiers du relais. Voir
[Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29).
Sur Grok, l’agent reçoit une ligne `[Attached file: <path>]` après votre texte
et doit lire le fichier lui-même. Voir [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29).

<kbd>Ajouté en 0.9.17</kbd> Dès qu’une conversation DeepSeek contient une image, un message
qui la fait passer à un modèle sans entrée d’image est refusé, et le message
reste dans la zone de saisie. Les modèles qui acceptent les images :
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#models).

<a id="drafts"></a>

## Brouillons

Tout ce que vous tapez dans une conversation, ainsi que les fichiers que vous
joignez, est enregistré comme brouillon de cette conversation sur le relais.
Chaque conversation a le sien. Le brouillon est là après un rechargement, et
sur un autre appareil où la conversation est ouverte.

- **Quand il est enregistré.** Environ une demi-seconde après que vous avez
  cessé de taper, et seulement si le texte ou les pièces jointes ont vraiment
  changé. Un appareil sur lequel vous ne tapez pas récupère le nouveau
  brouillon.
- **Taille.** Le texte d’un brouillon est enregistré jusqu’à 20 000 caractères.
  Au-delà, un avis indique `Drafts are saved up to 20,000 characters; the rest stays only in this tab until you send.`
  Le message lui-même n’est pas limité.
- **Deux appareils à la fois.** Chaque enregistrement est comparé à la version
  dont il est parti, si bien qu’un appareil qui ne fait que regarder n’écrase
  jamais celui sur lequel vous tapez. Si deux appareils modifient le brouillon
  en même temps, la frappe la plus récente l’emporte. Un avis,
  `Your edit replaced a newer draft from another device.`, comporte un bouton
  **Restore** (Restaurer) qui ramène l’autre texte ; le texte remplacé attend
  alors derrière un **Undo** (Annuler) sur l’avis `Draft restored.`
- **L’envoi le vide.** Après un envoi, la zone de saisie est vide.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/conversation/composer/">oar.sh/fr/docs/conversation/composer/</a>. Les modifications faites ici sont écrasées.</sub>
