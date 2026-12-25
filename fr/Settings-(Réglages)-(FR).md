<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Settings) · [Deutsch](https://github.com/oar-sh/oar/wiki/Settings-%28Einstellungen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Settings-%28Ajustes%29-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%AE%BE%E7%BD%AE%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Settings%EF%BC%88%E8%A8%AD%E5%AE%9A%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Settings** (Réglages) est la boîte de dialogue où vous activez les fournisseurs,
fixez les limites dans lesquelles un relais travaille, associez des relais et
choisissez comment un appareil vous notifie. Cette page est la table de
référence : une ligne par contrôle. Le fonctionnement de chaque fonctionnalité
est expliqué sur la page vers laquelle renvoie chaque ligne.

<a id="opening"></a>

## L’ouvrir

Ouvrez le menu `︙` dans l’en-tête du chat et choisissez **⚙️ Settings**. Vous
n’avez pas besoin d’une conversation ouverte. Sur une installation neuve,
l’écran vide a un bouton **Open Settings** (Ouvrir les réglages), et
**New Chat** (Nouveau chat) affiche **Open Settings → Providers** (Ouvrir les réglages → Fournisseurs)
tant qu’aucun fournisseur n’est prêt : vous pouvez ainsi activer un fournisseur
avant le premier chat.

La boîte de dialogue a onze onglets, dans cet ordre : **General** (Général),
**Appearance** (Apparence) <kbd>Ajouté en 0.9.26</kbd>, **Providers** (Fournisseurs),
**Tools** (Outils) <kbd>Ajouté en 0.9.46</kbd>, **Relays** (Relais), **Security** (Sécurité) <kbd>Ajouté en 0.9.27</kbd>, **Browser link** (Liaison du navigateur) <kbd>Ajouté en 0.9.39</kbd>, **Previews** (Aperçus), **Sharing** (Partage)
<kbd>Ajouté en 0.9.11</kbd>, **Notifications** et **Bots** <kbd>Ajouté en 0.9.42</kbd>.
<kbd>Ajouté en 0.9.42</kbd> Les bandes d’onglets défilent de côté, avec un fondu au bord, à
toute largeur de fenêtre : dans une fenêtre étroite ou avec un texte plus
grand, le dernier onglet n’est plus coupé. Avant 0.9.28, il y en avait un neuvième,
[**Features**](#features) (Fonctionnalités). Elle se rouvre
sur l’onglet utilisé en dernier, et **Providers** sur le sous-onglet utilisé
en dernier. Le navigateur mémorise les deux. La vue en lecture seule d’une
conversation partagée n’a pas de Settings.

<kbd>Ajouté en 0.9.26</kbd> L’apparence de l’interface web a son propre onglet,
[Appearance](#appearance), et le nom du relais ainsi que ses deux réglages de
redémarrage se trouvent en haut de [Relays](#relays). Avant 0.9.26, tous
étaient sur **General**. Chaque réglage a gardé sa valeur et sa valeur par
défaut.

<a id="stored"></a>

## Où un réglage est conservé

| Stockage | Signification |
|---|---|
| **Relais** | Enregistré dans la base de données du relais. S’applique à chaque navigateur qui se connecte à ce relais. |
| **Ce navigateur** | Enregistré dans le navigateur que vous utilisez. Un autre navigateur ou appareil garde sa propre valeur. |
| **Relais, par appareil** | Enregistré sur le relais, mais séparément pour chaque appareil abonné aux notifications. |

Seuls huit contrôles sont conservés dans le navigateur : **Theme** (Thème),
**Text scaling** (Mise à l’échelle du texte), <kbd>Ajouté en 0.9.22</kbd> **Expand thoughts
while an agent works** (Déplier les réflexions pendant qu’un agent travaille),
**Tool lines shown while an agent works** (Lignes d’outils affichées pendant
qu’un agent travaille), **Stream view: thoughts, tool calls and the reply in
order** (Vue en flux : réflexions, appels d’outils et réponse dans l’ordre),
**Show Suspend host action** (Afficher l’action « Mettre l’hôte en veille »),
**Jump to the end when I send a message** (Aller à la fin quand j’envoie un message) et
**Messages kept per conversation for switching back** (Messages conservés par conversation pour y revenir).
Les six premiers forment l’onglet [Appearance](#appearance), les deux derniers
sont sur **General**. Tout le reste est un réglage du relais.

<a id="saving"></a>

## Comment une modification est enregistrée

- Les interrupteurs, curseurs, listes déroulantes et options des onglets
  **General**, **Appearance**, **Relays**, **Sharing** et **Notifications**
  s’enregistrent dès que vous les modifiez. Une courte
  notification ou une ligne sous le contrôle le confirme.
- Les champs de texte s’enregistrent quand vous quittez le champ :
  **Default CWD for new sessions** (Dossier de travail par défaut des nouvelles sessions) dans **General**,
  **Relay name** (Nom du relais) et **Public address** (Adresse publique) dans **Relays**.
- Dans les sous-onglets de **Providers**, les champs de texte et les listes
  déroulantes demandent le bouton **Save …** (Enregistrer …) propre au
  sous-onglet. Les interrupteurs d’activation s’y enregistrent immédiatement.

<a id="general"></a>

## General (Général)

<kbd>Ajouté en 0.9.22</kbd> L’onglet est réparti en sections titrées : **Reading**
(Lecture), **Turns and tasks** (Turns et tâches), <kbd>Ajouté en 0.9.24</kbd> **Models**
(Modèles), <kbd>Ajouté en 0.9.26</kbd> **This computer** (Cet ordinateur) et **Updates**
(Mises à jour). La plupart des lignes indiquent où elles sont conservées : la
ligne d’aide d’un réglage du relais se termine par « A setting of this
relay. », celle d’un réglage du navigateur par « Saved in this browser. »

<kbd>Ajouté en 0.9.26</kbd> La section **Appearance** est devenue un onglet à part,
[Appearance](#appearance). **Relay name**, **After a relay restart, tell
interrupted sessions to carry on** (Après un redémarrage du relais, demander
aux sessions interrompues de continuer) et **Ask after a queued relay restart
has waited** (Demander quand un redémarrage du relais en file a attendu) sont
passés dans [Relays](#relays), et ce qui reste de la section **This relay**
(Ce relais) s’intitule **This computer**.

<a id="general-reading"></a>

### Reading (Lecture)

| Contrôle | Type, stockage | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Jump to the end when I send a message** | Interrupteur, ce navigateur | On (Activé) | | <kbd>Ajouté en 0.9.11</kbd> Envoyer un message vous amène à la fin de la conversation. Désactivé, vous restez là où vous lisez. Le fil de la conversation ne bouge jamais de lui-même pendant que vous lisez plus haut ; voir [Défilement](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#scrolling). |
| **Messages kept per conversation for switching back** | Curseur, ce navigateur | 200 messages | 100 à 1 000 par pas de 100, puis *No limit* (Sans limite) | <kbd>Ajouté en 0.9.12</kbd> Combien de messages chargés chacune des huit dernières conversations garde autour de l’endroit où vous lisiez, pour qu’en y [revenant](https://github.com/oar-sh/oar/wiki/Lire-le-fil-de-la-conversation-%28FR%29#position) vous retrouviez cet endroit avec les messages plus anciens que vous aviez chargés. *No limit* les garde tous, au prix de la mémoire de la page. |

<a id="general-turns"></a>

### Turns and tasks (Turns et tâches)

| Contrôle | Type, stockage | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Max turn duration** (Durée maximale d’un turn) | Curseur, relais | 60 min | 0 à 600 min, par pas de 5 ; 0 affiche *No limit* | La durée maximale d’un turn avant que le relais ne le remette dans la queue. Voir [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck). |
| **Background task timeout** (Délai des tâches de fond) | Curseur, relais | 4 h | 0 à 600 min, par pas de 5 ; 0 affiche *No limit* | Combien de temps le [travail de fond](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#timeout) peut, à lui seul, garder une session en vie après sa réponse. Ensuite, les tâches sont arrêtées. Voir [Les turns et la queue](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck). |
| **Mark a background task as quiet after** (Marquer une tâche de fond comme silencieuse après) | Curseur, relais | 10 min | 1 à 120 min, par pas de 1 | <kbd>Ajouté en 0.9.12</kbd> Une commande shell ou un moniteur en cours qui n’a rien écrit pendant ce temps reçoit un `no output for N min` orange sur sa ligne et dans sa console. Voir [Tâches silencieuses](https://github.com/oar-sh/oar/wiki/T%C3%A2ches-de-fond-%28FR%29#quiet). |
| **Stop idle session workers after** (Arrêter les workers des sessions inactives après) | Curseur, relais | Never (Jamais) | 1 à 24 h, par pas de 1 h ; un pas au-delà de 24 h est *Never* | <kbd>Ajouté en 0.9.48</kbd> Arrête le worker d’une session inactive depuis ce temps, pour libérer de la mémoire ; la session reste et se réveille à son message suivant. Les sessions avec **Keep awake** dans leurs réglages 🧠, et les sessions qui en surveillent d’autres ou reçoivent des planifications du relais, ne sont jamais arrêtées. Voir [Arrêter les workers inactifs](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#idle-stop). |
| **Keep sub-agent tool output** (Conserver la sortie des outils des subagents) | Liste déroulante, relais | 90 days (90 jours) | 7 days, 14 days, 30 days, 90 days, Always (Toujours) | Passé ce nombre de jours, le relais supprime, une fois par jour, les entrées et résultats d’outils des enregistrements des [subagents](https://github.com/oar-sh/oar/wiki/Subagents-%28FR%29#retention) terminés. Les réflexions, les réponses, les notes et le résumé d’une ligne de chaque appel restent. |

<a id="general-models"></a>

### Models (Modèles) <kbd>Ajouté en 0.9.24</kbd>

| Contrôle | Type, stockage | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Check for new models** (Rechercher de nouveaux modèles) | Interrupteur, relais | On | | Le relais demande de lui-même sa liste de modèles à chaque fournisseur activé. Voir [Rechercher de nouveaux modèles](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#model-refresh). |
| **How often** (Fréquence) | Liste déroulante, relais | Toutes les 24 h | Toutes les 6 h, Toutes les 12 h, Toutes les 24 h, Tous les 3 jours, Tous les 7 jours | Combien de temps la liste d’un fournisseur peut rester inchangée avant que le relais ne la redemande. Désactivé tant que l’interrupteur est éteint. |
| **Check …** (Vérifier …) | Une case à cocher par fournisseur activé, relais | On | | Décochée, elle exclut un fournisseur de la vérification. À côté de chacune : `Last checked …`, par exemple `Last checked 3 h ago`, `Last check failed …: <error>`, `Not checked yet`, ou `Not set up` pour un fournisseur sans sa clé ou sa CLI, qui n’est pas vérifié tant qu’il ne les a pas. |

Le fait qu’un nouveau modèle démarre activé se règle par fournisseur dans
[**Select Models**](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#new-models) (Sélectionner des modèles).

<a id="general-projects"></a>

### Projects (Projets) <kbd>Ajouté en 0.9.46</kbd>

<a href="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-projects.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-projects.light.png?v=0.9.46" alt="Réglages d’OAR sur l’onglet General, à Projects : New milestones sur Top, New slices sur Bottom, et en dessous le texte d’aide sur l’endroit où va un nouveau jalon ou une nouvelle tranche"></picture></a>

| Contrôle | Type, stockage | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **New milestones** (Nouveaux jalons) | Liste, relais | Bottom | Bottom, Top | Où va un jalon dans la liste du projet quand il est ajouté sans place : depuis la page d’un projet, par un agent ou par un pipeline. |
| **New slices** (Nouvelles tranches) | Liste, relais | Bottom | Bottom, Top | La même chose pour une nouvelle tranche dans son jalon. |

Une place qu’un agent nomme (`after`) l’emporte toujours ; une tranche
déplacée vers un autre jalon va quand même en dernier, et un import garde
l’ordre qu’il a lu. Le jalon en cours et la prochaine tranche qu’un agent
reçoit suivent la liste : avec Top, un nouveau jalon devient le jalon en
cours. Pour un projet gardé sur un autre relais, c’est le réglage de ce
relais qui compte. Voir
[Changer un projet sur sa page](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#edit).

<a id="general-computer"></a>

### This computer (Cet ordinateur)

| Contrôle | Type, stockage | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Default CWD for new sessions** | Texte, relais | vide (la racine du workspace du relais) | un chemin de dossier sur la machine du relais | Le dossier de travail dans lequel démarrent les nouvelles sessions quand vous n’en choisissez aucun. Voir [Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29). |
| **Autostart (Windows)** (Démarrage automatique sous Windows) | Trois options, relais | Off | Off ; At sign-in (À l’ouverture de session) — visible terminal after you log on ; At system startup (Au démarrage) — headless, no logon needed | Démarre le relais tout seul. Affiché seulement quand le relais tourne sous Windows (un groupe de boutons radio ; il est masqué sur les autres systèmes). Passer à *At system startup* ou en revenir demande une confirmation administrateur sur le PC lui-même ; une confirmation refusée ne change rien. <kbd>Ajouté en 0.9.15</kbd> Les mêmes règles que pour [`oar autostart`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#autostart) : une entrée qu’OAR n’a pas créée (une tâche de démarrage ou un lanceur modifié à la main, une tâche créée par quelqu’un d’autre, une entrée du dossier Démarrage faite à la main) n’est jamais supprimée ni remplacée, et un changement qu’elle gêne est refusé avec la raison ; `oar autostart <mode> --replace` la remplace, en gardant une copie. Voir [Démarrage automatique](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-le-relais-automatiquement-%28FR%29#windows). |
| **Windows helper (koffi)** (Utilitaire Windows, koffi) | Ligne d’état | | | <kbd>Ajouté en 0.9.24</kbd> Sous Windows uniquement : l’état de koffi, que la [vérification du verrou](https://github.com/oar-sh/oar/wiki/Fichiers-et-dossiers-%28FR%29#lock) du relais télécharge à la demande, avec **Retry** (Réessayer) après une installation échouée. Voir [Lignes des SDK d’agent](#agent-sdk-rows). |

<a id="general-updates"></a>

### Updates (Mises à jour)

| Contrôle | Type, stockage | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Check for updates automatically** (Rechercher automatiquement les mises à jour) | Interrupteur, relais | Off | | Activé, le relais [interroge oar.sh](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#check) environ deux fois par jour pour connaître la dernière version. Désactivé, OAR n’envoie rien. Verrouillé quand `OAR_NO_UPDATE_CHECK` est défini dans l’environnement du relais. |
| **Check for updates** (Rechercher des mises à jour) | Bouton | | | Vérifie tout de suite, quel que soit l’interrupteur. La ligne à côté indique quand la dernière vérification a eu lieu. Désactivé quand `OAR_NO_UPDATE_CHECK` est défini. |
| **Update** (Mettre à jour) | Bouton | | | Apparaît quand une version plus récente est trouvée, avec un lien **release notes** (notes de version). L’installe avec npm et redémarre le relais dès qu’aucun turn ne tourne ([Mettre à jour OAR](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29#web)). Affiché seulement pour une installation npm globale ; un checkout git affiche à la place une indication pour faire un pull et redémarrer. |
| **Dismiss** (Ignorer) | Bouton | | | Masque la version trouvée jusqu’à ce qu’une plus récente apparaisse. Pas proposé pour une mise à jour critique. |
| **Cancel update** (Annuler la mise à jour) | Bouton | | | Apparaît pendant l’installation d’une mise à jour. L’arrête. Un **Update log** (Journal de mise à jour) se déplie en dessous. |

Après une mise à jour, une ligne affiche `Updated to <version>.` ou indique que
la mise à jour ne s’est pas appliquée ; **Dismiss** l’efface. Le pendant en
terminal des boutons de mise à jour est [`oar update`](https://github.com/oar-sh/oar/wiki/La-commande-oar-%28FR%29#update).

La fenêtre de compactage auto n’est pas ici. Elle appartient à chaque
conversation ; voir [Compactage](https://github.com/oar-sh/oar/wiki/Compacter-une-conversation-%28FR%29#window).

<a id="appearance"></a>

## Appearance (Apparence) <kbd>Ajouté en 0.9.26</kbd>

L’apparence de l’interface web sur cet appareil, et la façon dont un turn en
cours est affiché. L’onglet s’ouvre sur la ligne *These settings are kept in
this browser; other devices keep their own.* (Ces réglages sont conservés dans
ce navigateur ; les autres appareils gardent les leurs.)

<a href="https://oar.sh/assets/shots/settings-appearance.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-appearance.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-appearance.fr.light.png?v=0.9.46" alt="Réglages d’OAR sur l’onglet Appearance : Theme sur Dark, Text scaling à 100 %, Expand thoughts while an agent works activé, Tool lines shown while an agent works à 50 lignes, Stream view désactivé et Show Suspend host action activé"></picture></a>

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Theme** | Liste déroulante | Dark (Sombre) | Dark, Light (Clair) | Les couleurs de l’interface web ([Apparence](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#theme)). Définit aussi l’icône et la couleur de la barre d’outils de l’app installée. |
| **Text scaling** | Liste déroulante | 100 % | 50 % à 150 % par pas de 10 % | <kbd>Ajouté en 0.9.21</kbd> [Zoome toute l’interface](https://github.com/oar-sh/oar/wiki/Apparence-et-clavier-%28FR%29#text-size) : texte, boutons, espacements, menus et boîtes de dialogue. Ctrl (ou Cmd) avec la molette de la souris, ou un pincement à deux doigts, le modifient aussi, dans la même plage de 50 % à 150 % ; la liste déroulante affiche alors la valeur intermédiaire. |
| **Expand thoughts while an agent works** | Interrupteur | On | | <kbd>Ajouté en 0.9.22</kbd> Déplie les réflexions dans le turn en direct, dans les bulles de subagent et dans la visionneuse de subagent. Désactivé, elles démarrent repliées. Une réflexion que vous repliez ou dépliez à la main reste ainsi. La boîte de dialogue **🧠** propose le même choix sous **💭 Thoughts** (Réflexions). Voir [Les réflexions pendant que l’agent travaille](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#thoughts). |
| **Tool lines shown while an agent works** | Curseur | 50 lignes | 10 à 500 lignes par pas de 10, puis *No limit* | <kbd>Ajouté en 0.9.22</kbd> Par agent : l’agent principal et chaque subagent gardent ce nombre de leurs lignes d’outils les plus récentes dans la bulle en direct. Le relais en conserve jusqu’à 500 par agent. Voir [Lignes d’outils](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#tool-lines). |
| **Stream view: thoughts, tool calls and the reply in order** | Interrupteur | Off (Désactivé) | | <kbd>Ajouté en 0.9.22</kbd> Affiche les réflexions et les appels d’outils d’un turn comme une seule liste dans l’ordre où ils se sont produits, avec la réponse en dernier. Les turns enregistrés avant 0.9.22 gardent la disposition groupée. La boîte de dialogue **🧠** propose le même choix sous **🧵 Stream view** (Vue en flux). Voir [Vue en flux](https://github.com/oar-sh/oar/wiki/Pendant-qu%E2%80%99un-turn-tourne-%28FR%29#stream-view). |
| **Show Suspend host action** | Interrupteur | On | | Affiche ou masque **💤 Suspend host** (Mettre l’hôte en veille) ([Mettre l’hôte en veille](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29#entry)) dans le menu `︙`. L’entrée est affichée par défaut, quel que soit le système du relais, et rien ne la masque à votre place : l’action ne fonctionne que si le relais tourne sous Windows, et sur un autre système sa fenêtre affiche « Host suspend is only available when the relay runs on Windows. » (La mise en veille de l’hôte n’est disponible que si le relais tourne sous Windows.) avec un seul bouton **Close** (Fermer). Désactivez ce réglage sur un tel relais. |

<a id="providers"></a>

## Providers (Fournisseurs)

Un sous-onglet par fournisseur, dans cet ordre : **Copilot**, **OpenAI**,
**Claude**, **Claude API** <kbd>Ajouté en 0.9.18</kbd>, **Claude Cloud**, **Grok**, **Cursor**, **DeepSeek** <kbd>Ajouté en 0.9.17</kbd>.
La page de chaque fournisseur explique ses contrôles en détail.
[Fournisseurs](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29#switching-on) montre comment les activer.

Tous les contrôles de ces sous-onglets sont stockés sur le relais.

<a id="agent-sdk-rows"></a>

### Lignes des SDK d’agent <kbd>Ajouté en 0.9.24</kbd>

Les sous-onglets **Claude**, **Claude API** et **DeepSeek** ont une ligne
**Claude Agent SDK**, le sous-onglet **Cursor** une ligne **Cursor SDK**. Elles
affichent le SDK que le relais télécharge pour le fournisseur ; voir
[SDK d’agent](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29#agent-sdks). Les trois lignes
Claude affichent un seul et même SDK.

| État | Bouton | Remarque |
|---|---|---|
| **Not installed** (Non installé) | **Install** (Installer) | Le relais l’installe aussi quand vous configurez le fournisseur, ou à son premier chat |
| **Installing…** (Installation en cours…) | **Cancel** (Annuler) | **Installing by another OAR process (pid …)…** (Installation par un autre processus OAR, pid …) quand un autre relais ou `oar sdk install` l’installe sur le même dossier des SDK |
| **Installed** (Installé) | **Reinstall** (Réinstaller) | |
| **Install failed** (Échec de l’installation) | **Retry** | L’erreur, et `Next automatic retry at <time>.` après une panne réseau |
| **Not available on this platform** (Non disponible sur cette plateforme) | aucun | Pas de build de l’éditeur pour l’hôte du relais ; jamais retenté |

Après l’état, la ligne indique la version que fixe cette version d’OAR et
celle qui est installée, par exemple `Installed · pinned 1.3.1 · installed 1.3.1`.
Un **Install log** (Journal d’installation) se déplie en dessous avec la sortie
de npm. <kbd>Ajouté en 0.9.27</kbd> Un **Reinstall** qui échoue l’indique sous la ligne, `Reinstall failed: <reason>.
<folder> stays in use.`, garde la ligne sur **Installed** et ouvre le journal
d’installation. La ligne **Windows helper (koffi)** sous **General** fonctionne de la même
façon, mais n’a pas de **Reinstall**.

<a id="copilot"></a>

### Copilot

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Enable GitHub Copilot** (Activer GitHub Copilot) <kbd>Ajouté en 0.9.30</kbd> | Interrupteur | Activé ; un nouveau relais : activé si la Copilot CLI est installée et a été lancée une fois à son premier démarrage | | Propose Copilot dans **New Chat**, les listes de modèles et **Check Usage**. Désactivé, les chats Copilot gardent leur historique mais n’acceptent aucun message. Voir [Activer et désactiver Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#switch). |
| **GitHub Copilot CLI** | Ligne d’état avec boutons | | **Install**, **Update**, **Cancel**, **Dismiss** | Indique si la CLI est [trouvée](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#finding), sa version et son emplacement. <kbd>Ajouté en 0.9.28</kbd> **Install** quand elle manque, **Update** quand elle est là, chacun après une confirmation qui nomme la commande ; la sortie se déplie sous la forme **Install log**. Voir [Installer et mettre à jour la CLI depuis les Réglages](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install). |

Avant 0.9.28, le sous-onglet avait aussi **Copilot engine** (Moteur Copilot) et
**Save Copilot settings** (Enregistrer les réglages Copilot) ; Copilot ne tourne
désormais que sur un seul worker. Voir [GitHub
Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#removed).

<a id="openai"></a>

### OpenAI

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| *Needs the GitHub Copilot CLI* (Nécessite la GitHub Copilot CLI) <kbd>Ajouté en 0.9.30</kbd> | Ligne d’état avec **Install** | | affichée tant que la Copilot CLI manque | Les chats OpenAI tournent dans le worker de la Copilot CLI : ils ont donc besoin de la CLI, mais ni d’une connexion Copilot ni de l’interrupteur de Copilot. **Install** fonctionne comme sur le [sous-onglet Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29#install). |
| **OpenAI API key** (Clé d’API OpenAI) | Champ de mot de passe | vide | | Votre clé. Laissez-le vide pour garder la clé enregistrée. |
| **Enable OpenAI API key for New Chat model selection** (Activer la clé d’API OpenAI dans le choix du modèle des nouveaux chats) | Interrupteur | activé après le premier enregistrement | indisponible tant qu’aucune clé n’est enregistrée | Propose OpenAI et [OpenAI Image](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image) dans [**New Chat**](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider). |
| **Base URL** (URL de base) | Texte | `https://api.openai.com/v1` | facultatif | [Un autre](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#base-url) point de terminaison compatible OpenAI. |
| **Save OpenAI settings** (Enregistrer les réglages OpenAI) | Bouton | | | Enregistre les champs et lit la liste des modèles du point de terminaison. |
| Statut de la clé <kbd>Ajouté en 0.9.46</kbd> | Ligne d’état | | | Si la clé fonctionne : *saved, not tested yet* (enregistrée, pas encore testée) tant qu’aucun appel n’a été fait avec elle, puis le résultat du dernier vrai appel (la liste des modèles, un turn d’image ou l’étape audio d’un pipeline), avec l’erreur d’OpenAI en cas d’échec, jamais aucune partie de la clé. Une nouvelle clé ou une nouvelle URL de base redevient non testée. |
| **Remove saved key** (Supprimer la clé enregistrée) | Bouton | | | Après confirmation, supprime la clé et désactive OpenAI. Refusé tant qu’une conversation OpenAI contient un message. <kbd>Ajouté en 0.9.24</kbd> Les modèles qui étaient activés sont conservés pour une clé ajoutée plus tard. |
| **Daily image cap (USD)** (Plafond journalier des images, USD) <kbd>Ajouté en 0.9.25</kbd> | Nombre | 5 | 0, ou <kbd>Ajouté en 0.9.46</kbd> 0,01 à 10 000, deux décimales au plus ; 0 signifie pas de plafond | Ce que les turns d’image peuvent coûter à ce relais par jour, heure du relais, estimations comprises. Dès que la dépense du jour l’atteint, les nouveaux turns d’image sont refusés. Voir [Le plafond journalier](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#daily-cap). |
| **Save cap** (Enregistrer le plafond) <kbd>Ajouté en 0.9.25</kbd> | Bouton | | | Enregistre le plafond : `Daily image cap saved: USD 5.00.`, ou `Daily image cap off: image turns are not stopped by spend.` pour 0. |
| Dépense du jour <kbd>Ajouté en 0.9.25</kbd> | Ligne d’état | | | Aujourd’hui face au plafond et ce mois-ci, par exemple `Today USD 1.20 of 5.00 · this month USD 7.80` ; en ambre dès 80 %, en rouge au plafond. |
| **Allow past the cap for today** (Autoriser aujourd’hui au-delà du plafond) <kbd>Ajouté en 0.9.25</kbd> | Bouton | | affiché tant qu’il y a un plafond et qu’aujourd’hui n’est pas autorisé ; **Allow for today** (Autoriser pour aujourd’hui) une fois atteint | Laisse les turns d’image dépasser le plafond jusqu’à minuit, heure du relais. |
| **Stop allowing** (Ne plus autoriser) <kbd>Ajouté en 0.9.25</kbd> | Bouton | | affiché seul tant qu’aujourd’hui est autorisé | Les turns d’image s’arrêtent de nouveau au plafond. Tant qu’aujourd’hui est autorisé, la ligne de dépense reste ambre, même au-delà du plafond. |
| **Daily audio cap (USD)** (Plafond journalier de l’audio, USD) <kbd>Ajouté en 0.9.46</kbd> | Nombre avec **Save cap** | 2 | 0, ou 0,01 à 10 000, deux décimales au plus ; 0 signifie pas de plafond | Ce que les [étapes audio](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#audio) des pipelines peuvent coûter à ce relais par jour, heure du relais, estimations comprises. Au-delà, les étapes audio échouent jusqu’à minuit ou jusqu’à ce que vous autorisiez davantage pour aujourd’hui. Il a sa propre ligne *Today USD x of y* et **Allow past the cap for today**, comme le plafond des images. |
| **Image presets** (Préréglages d’image) <kbd>Ajouté en 0.9.25</kbd> | Liste | les cinq intégrés | les vôtres : 30 au plus | Les [préréglages](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-presets) que les chats d’image et les agents peuvent nommer. Les vôtres ont **Delete** (Supprimer) ; vous les enregistrez depuis les réglages ⚙ d’un chat d’image avec **Save as preset…**. |

Avant 0.9.43, le sous-onglet avait aussi **OpenAI model ID** (ID de modèle
OpenAI), le modèle par défaut. <kbd>Ajouté en 0.9.43</kbd> Aucun fournisseur n’a de modèle
par défaut : un chat démarre sur le
[modèle](https://github.com/oar-sh/oar/wiki/Mod%C3%A8les-et-raisonnement-%28FR%29#sources) qu’il nomme.

Voir [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#setup).

<a id="claude"></a>

### Claude

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Claude Code CLI** | Ligne d’état | | | Affiche l’état de la CLI. Les boutons **Install**, **Update**, **Switch to native installer** (Passer à l’installateur natif), **Cancel** et **Dismiss** apparaissent selon l’état ; un **Install log** se déplie. |
| **Claude Agent SDK** | Ligne d’état | | | <kbd>Ajouté en 0.9.24</kbd> Le SDK sur lequel tournent les chats Claude. Voir [Lignes des SDK d’agent](#agent-sdk-rows). |
| **Relogin** (Se reconnecter) | Bouton | | | Lance une [connexion](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#relogin) à un compte Claude depuis le navigateur : ouvrez la page de connexion, collez le code dans le champ **Paste the code from claude.ai** (Collez le code de claude.ai), puis **Submit code** (Valider le code). **Copy link** (Copier le lien) et **Cancel** se trouvent dans la même zone. |
| **Logout** (Se déconnecter) | Bouton | | | Après confirmation, [déconnecte](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#logout) l’hôte du relais de Claude. |
| **Enable Claude for New Chat model selection** (Activer Claude dans le choix du modèle des nouveaux chats) | Interrupteur | Off | | Propose Claude dans **New Chat**. S’applique immédiatement. |
| **Commit attribution** (Attribution des commits) | Liste déroulante | OAR | OAR — Co-authored-by: Open Agent Relay (model) ; Vanilla (D’origine) — Claude Code’s own attribution ; Off — no attribution | Ce que les [commits et pull requests](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#attribution) créés par Claude disent de leur auteur. |
| **Claude background command limit** (Limite des commandes de fond Claude) <kbd>Ajouté en 0.9.12</kbd> | Curseur | 2 h | 30 min à 8 h, par pas de 30 minutes | Combien de temps une commande que Claude lance en arrière-plan peut durer avant que Claude Code ne l’arrête, quand Claude ne lui donne pas de délai propre. <kbd>Ajouté en 0.9.17</kbd> S’applique aussi aux chats DeepSeek, qui exécutent eux aussi Claude Code, et <kbd>Ajouté en 0.9.18</kbd> aux chats Claude API. Voir [Limite des commandes de fond](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#background-limit). |
| **Save Claude settings** (Enregistrer les réglages Claude) | Bouton | | | Enregistre l’attribution et la limite des commandes de fond. |

Avant 0.9.43, le sous-onglet avait aussi **Claude model ID** (ID de modèle Claude).

Voir [Claude](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#setup) et sa
[ligne CLI](https://github.com/oar-sh/oar/wiki/Claude-%28FR%29#cli).

<a id="claude-api"></a>

### Claude API <kbd>Ajouté en 0.9.18</kbd>

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Claude Agent SDK** | Ligne d’état | | | <kbd>Ajouté en 0.9.24</kbd> Le SDK sur lequel tournent les chats Claude API, le même que sur le sous-onglet **Claude**. Voir [Lignes des SDK d’agent](#agent-sdk-rows). |
| **Enable Claude API for New Chat and the billing switch** (Activer Claude API dans Nouveau chat et le sélecteur de facturation) | Interrupteur | activé après le premier enregistrement | indisponible tant qu’aucune clé n’est enregistrée | Propose Claude API dans [**New Chat**](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider) et le [sélecteur de facturation](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#switch-billing) dans les chats Claude. S’applique immédiatement. |
| Le champ de clé sous **Claude API**, *Claude Console API key…* (Clé d’API Claude Console…) | Champ de mot de passe | vide | | Votre clé. Stockée sur le relais et jamais envoyée aux navigateurs. Une fois une clé enregistrée, le champ affiche *Saved API key (enter to replace)* (Clé d’API enregistrée, saisir pour la remplacer) ; laissez-le vide pour garder la clé enregistrée. |
| **Monthly cap in US dollars (optional)** (Plafond mensuel en dollars US, facultatif) | Nombre | vide, *No cap* (Sans limite) | 0,01 à 1 000 000 | Refuse les nouveaux turns sur la clé dès que les dépenses estimées du mois l’atteignent. Voir [Plafond mensuel](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#monthly-cap). |
| **Save Claude API settings** (Enregistrer les réglages Claude API) | Bouton | | | Enregistre les champs. Une nouvelle clé lit les modèles qu’elle peut utiliser. |
| **Refresh models** (Actualiser les modèles) | Bouton | | | Redemande à Anthropic quels modèles la clé peut utiliser. |
| **Remove saved key** | Bouton | | | Après confirmation, supprime la clé et désactive Claude API. Refusé tant qu’une conversation Claude API contient un message ou un message en file. <kbd>Ajouté en 0.9.24</kbd> Les modèles qui étaient activés sont conservés pour une clé ajoutée plus tard. |
| **Claude tab** (Onglet Claude) | Bouton | | | Ouvre le sous-onglet **Claude**. L’attribution des commits, la limite des commandes de fond, les niveaux d’effort et la fenêtre de compactage sont partagés avec Claude et réglés là-bas. |

Avant 0.9.43, le sous-onglet avait aussi **Default model** (Modèle par défaut).

Voir [Claude API](https://github.com/oar-sh/oar/wiki/Claude-API-%28FR%29#api-key).

<a id="claude-cloud"></a>

### Claude Cloud

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Enable Claude Cloud for New Chat** (Activer Claude Cloud dans Nouveau chat) | Interrupteur | Off | refusé tant que l’hôte n’a pas de connexion Claude | Propose Claude Cloud dans **New Chat** et active les chiffres du compte en direct dans [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#claude-cloud) (Vérifier la consommation). |
| **Claude login** (Connexion Claude) | Bouton | | | Passe au sous-onglet **Claude**, où la connexion se change. Affiché, avec la ligne du compte, une fois les réglages chargés. |
| **Cloud environment** (Environnement cloud) | Liste déroulante | le premier environnement actif du compte, enregistré quand vous activez Claude Cloud | les environnements du compte, affichés avec leur nom et leur id | L’environnement dans lequel les nouvelles sessions cloud [tournent](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#start). |
| **Save Claude Cloud settings** (Enregistrer les réglages Claude Cloud) | Bouton | | | Enregistre l’environnement. |
| **Open claude.ai/code** (Ouvrir claude.ai/code) | Lien | | | Ouvre claude.ai/code dans un nouvel onglet. |

Avant 0.9.43, le sous-onglet avait aussi **Default model** (Modèle par défaut).

Voir [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud-%28FR%29#setup).

<a id="grok"></a>

### Grok

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Grok CLI** | Ligne d’état | | | Affiche l’état de la CLI, avec **Install**, **Update**, **Switch to native installer**, **Cancel** et **Dismiss** selon l’état. |
| **Sign in** (Se connecter) | Bouton | | | Lance une [connexion par code d’appareil](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#login) sur l’hôte du relais. La zone affiche un lien, **Copy link**, le code à confirmer et **Cancel**. |
| **Sign out** (Se déconnecter) | Bouton | | | Après confirmation, [déconnecte](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#logout) l’hôte du relais de Grok. |
| **xAI API key** (Clé d’API xAI) | Champ de mot de passe | vide | 8 à 512 caractères ASCII imprimables, sans espace | <kbd>Ajouté en 0.9.41</kbd> Une [clé d’API xAI](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#api-key) pour les chats Grok, utilisée avant `XAI_API_KEY` et le `grok login`. **Save key** (Enregistrer la clé) l’enregistre ; **Remove saved key** (Supprimer la clé enregistrée), visible une fois une clé enregistrée, demande d’abord. La clé reste sur le relais et n’est jamais réaffichée ; la ligne sous le champ dit si une clé est enregistrée et quel identifiant est utilisé. Enregistrer une autre clé ou la supprimer redémarre les chats Grok en cours à leur prochain message. |
| **Enable Grok for New Chat model selection** (Activer Grok dans le choix du modèle des nouveaux chats) | Interrupteur | Off | | Propose Grok dans **New Chat**. S’applique immédiatement. |
| **Monthly allowance (USD)** (Allocation mensuelle, USD) | Nombre | vide | 0 ou plus, en cents | Votre budget mensuel, pour la jauge du reste estimé dans [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#grok). |
| **Billing resets on day of month** (Jour du mois où la facturation repart) | Nombre | 1 | 1 à 31 | Le jour où commence le cycle de facturation. |
| **Save allowances** (Enregistrer les allocations) | Bouton | | | Enregistre les deux champs. |
| **Reset tracked spend** (Réinitialiser les dépenses suivies) | Bouton | | | Après confirmation, efface les dépenses comptées pour le cycle. À utiliser après un changement de forfait ou de compte. |

Avant 0.9.43, le sous-onglet avait aussi **Grok model ID** (ID de modèle Grok)
et **Save Grok settings** (Enregistrer les réglages Grok).

Voir [Grok](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#setup) et son
[allocation](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29#allowance).

<a id="cursor"></a>

### Cursor

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Cursor SDK** | Ligne d’état | | | <kbd>Ajouté en 0.9.24</kbd> Le SDK sur lequel tournent les chats Cursor. Voir [Lignes des SDK d’agent](#agent-sdk-rows). |
| **Cursor API key** (Clé d’API Cursor) | Champ de mot de passe | vide | | Votre clé. Stockée sur le relais et jamais envoyée aux navigateurs. Laissez-le vide pour garder la clé enregistrée. |
| **Enable Cursor for New Chat model selection** (Activer Cursor dans le choix du modèle des nouveaux chats) | Interrupteur | activé après le premier enregistrement | indisponible tant qu’aucune clé n’est enregistrée | Propose Cursor dans **New Chat**. |
| **Save Cursor settings** (Enregistrer les réglages Cursor) | Bouton | | | Enregistre la clé et lit les modèles que la clé peut utiliser. |
| **Remove saved key** | Bouton | | | Après confirmation, supprime la clé et désactive Cursor. Refusé tant qu’une conversation Cursor contient un message. <kbd>Ajouté en 0.9.24</kbd> Les modèles qui étaient activés sont conservés pour une clé ajoutée plus tard. |
| **Cursor Models pool (USD)** (Enveloppe Cursor Models, USD) | Nombre | vide | 0 ou plus, en cents | L’allocation mensuelle de l’enveloppe Cursor Models. |
| **Other Models pool (USD)** (Enveloppe Other Models, USD) | Nombre | vide | 0 ou plus, en cents | L’allocation mensuelle de l’enveloppe Other Models. |
| **Billing resets on day of month** | Nombre | 1 | 1 à 31 | Le jour où commence le cycle de facturation. |
| **Save allowances** | Bouton | | | Enregistre les trois champs. |
| **Reset tracked spend** | Bouton | | | Après confirmation, remet le suivi à zéro. À utiliser après un changement de forfait ou de compte. |
| **Dashboard session token (live plan bars)** (Token de session du tableau de bord, barres du forfait en direct) | Champ de mot de passe | vide, ou trouvé sur l’hôte | | La valeur du cookie `WorkosCursorSessionToken`. Débloque les barres *Included in plan* (Inclus dans le forfait) en direct dans [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#cursor). |
| **Save token** (Enregistrer le token) / **Remove** (Retirer) | Boutons | | | Enregistrent le token, ou le suppriment après confirmation. |

Avant 0.9.43, le sous-onglet avait aussi **Cursor model ID** (ID de modèle Cursor).

Voir [Cursor](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29#setup) et sa
[consommation](https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29#usage).

<a id="deepseek"></a>

### DeepSeek <kbd>Ajouté en 0.9.17</kbd>

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Claude Agent SDK** | Ligne d’état | | | <kbd>Ajouté en 0.9.24</kbd> Le SDK sur lequel tournent les chats DeepSeek, le même que sur le sous-onglet **Claude**. Voir [Lignes des SDK d’agent](#agent-sdk-rows). |
| **Enable DeepSeek for New Chat model selection** (Activer DeepSeek dans le choix du modèle des nouveaux chats) | Interrupteur | activé après le premier enregistrement | indisponible tant qu’aucune clé n’est enregistrée | Propose DeepSeek dans [**New Chat**](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29#provider). S’applique immédiatement. |
| Le champ de clé sous **DeepSeek**, *DeepSeek API key…* (Clé d’API DeepSeek…) | Champ de mot de passe | vide | | Votre clé. Stockée sur le relais et jamais envoyée aux navigateurs. Une fois une clé enregistrée, le champ affiche *Saved API key (enter to replace)* ; laissez-le vide pour garder cette clé. Voir [Clé d’API](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#api-key). |
| **Commit attribution** | Liste déroulante | OAR | *OAR: Co-authored-by: Open Agent Relay (DeepSeek …)* ; *Off: no attribution* (Désactivé : pas d’attribution) | Ce que les commits créés dans les chats DeepSeek disent de leur auteur. |
| **Monthly budget (optional)** (Budget mensuel, facultatif) | Nombre | vide | 0 ou plus, en cents ; vide ou 0 pour aucun budget | Le budget par rapport auquel la carte [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29#deepseek) mesure les dépenses estimées du mois civil en cours (UTC). Voir [Budget mensuel](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#monthly-budget). |
| **Budget currency** (Devise du budget) | Liste déroulante | USD ($) pour un nouveau budget | USD ($) ; CNY (¥) ; The balance’s currency (may change) (Devise du solde, peut changer) | La devise du budget mensuel. |
| **Starting balance (optional)** (Solde initial, facultatif) | Nombre | vide | 0 ou plus, en cents ; vide ou 0 pour mesurer à partir du solde après la dernière recharge vue par le relais | Le montant, dans la devise du solde, à partir duquel la barre de solde de la carte mesure, par exemple votre première recharge. L’enregistrer lit le solde. Une recharge ultérieure le remplace ; l’onglet indique alors qu’il n’est plus utilisé jusqu’à ce que vous saisissiez de nouveau un montant. Voir [Solde initial](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#starting-balance). |
| **Advanced → Base URL** (Avancé → URL de base) | URL | vide : `https://api.deepseek.com` | `https://`, ou `http://` sur cette machine uniquement ; pas de nom d’utilisateur, de mot de passe, de requête ni de fragment | Une autre adresse pour l’API de DeepSeek, par exemple un proxy. La clé est envoyée là et nulle part ailleurs. |
| **Save DeepSeek settings** (Enregistrer les réglages DeepSeek) | Bouton | | | Enregistre les champs. Une nouvelle clé ou URL de base lit les modèles que DeepSeek liste. |
| **Remove saved key** | Bouton | | | Après confirmation, supprime la clé et désactive DeepSeek. Refusé tant qu’une conversation DeepSeek contient un message ou un message en file. <kbd>Ajouté en 0.9.24</kbd> Les modèles qui étaient activés sont conservés pour une clé ajoutée plus tard. |
| **Import usage export** (Importer un export de consommation) | Deux champs de fichier, **Amount file** (Fichier des montants) et **Cost file** (Fichier des coûts), plus un bouton | | les deux fichiers CSV de l’export de consommation de DeepSeek | Importe les chiffres propres à DeepSeek pour les jours de la carte de consommation qu’ils couvrent. La ligne en dessous indique ce qui a été importé. Voir [Import usage export](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29#import-usage-export). |

Avant 0.9.43, le sous-onglet avait aussi **Default model** (Modèle par défaut).

Voir [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29).

<a id="tools"></a>

## Tools (Outils) <kbd>Ajouté en 0.9.46</kbd>

Les outils que reçoivent les nouvelles sessions : les outils propres d’OAR
(`relay_tool` et `preview`) et les types d’outils intégrés de la CLI :
**Shell**, **Edit files** (Modifier les fichiers), **Read files** (Lire les
fichiers), **Web**, **Sub-agents** (Subagents) et **Skills**. Un tableau a une
ligne par outil et une colonne pour **Global** et pour chaque fournisseur
configuré (Claude, Claude API, DeepSeek, Copilot, Cursor, Grok) ; la cellule
d’un fournisseur vaut **On** (Activé), **Off** (Désactivé) ou **Global** (suit
la colonne globale), et **—** là où les outils intégrés de ce fournisseur ne
peuvent pas être basculés. Les sessions Claude Cloud et OpenAI Image n’ont
pas d’outils OAR, donc pas de sélection d’outils. Stocké sur le relais.

<a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="Réglages d’OAR sur l’onglet Tools : un tableau avec les lignes relay_tool, preview, Shell, Edit files, Read files, Web, Sub-agents et Skills et les colonnes Global, Claude, Claude API, DeepSeek, Copilot, Cursor et Grok ; DeepSeek a Shell sur Off, Grok affiche un tiret pour ses outils intégrés et Cursor pour Skills, un bouton Apply sous chaque fournisseur et Set all sessions to default en dessous"></picture></a>

- **Les changements s’appliquent aux nouvelles sessions.** Une session garde
  les outils avec lesquels elle a été créée. **Set all sessions to default**
  (Mettre toutes les sessions sur les valeurs par défaut) et **Apply to
  <provider> sessions** (Appliquer aux sessions <provider>) donnent ces
  valeurs par défaut aux sessions ouvertes, après une confirmation qui dit
  combien changent ; les turns en cours gardent leurs outils jusqu’à leur
  fin.
- Le sous-onglet de chaque fournisseur sous [Providers](#providers) dit ce
  qu’obtient une nouvelle session, par exemple *Tools for new sessions:
  built-in tools on*.
- Les outils d’une seule session se basculent dans l’onglet **🧰 Tools** de sa
  fenêtre 🧠 ; voir [Fenêtre de contexte](https://github.com/oar-sh/oar/wiki/La-fen%C3%AAtre-de-contexte-%28FR%29#tools).
- Le relais refuse les appels `relay_tool` et `preview` d’une session qui les
  a désactivés (403 `TOOL_DISABLED`) ; les appels du propriétaire ne sont pas
  concernés. Les sessions Claude, Claude API et DeepSeek cachent aussi à
  l’agent les outils désactivés ; leur CLI redémarre une fois, en reprenant,
  quand la sélection change.
- **Copilot, Cursor et Grok** laissent aussi de côté ce qui est désactivé, à
  partir du turn suivant de la même session. Copilot laisse de côté les
  outils intégrés des types désactivés et refuse leurs appels. Cursor les
  retire de la boîte à outils de l’agent ; ses subagents gardent leurs
  propres outils sauf si **Sub-agents** est désactivé aussi, et **Skills** n’y
  peut pas être basculé ; sa génération d’images compte comme **Edit files**,
  puisqu’elle écrit l’image dans le workspace. Les outils intégrés propres de
  Grok ne peuvent pas être basculés ; son `relay_tool` et son `preview`, si.
- **Les agents** peuvent régler les outils d’une session avec `relay_tool`,
  jamais au-delà de ces valeurs par défaut ; voir
  [Les outils d’une session](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#session-tools).
- **Une sélection, pas un bac à sable.** Le relais applique les
  interrupteurs ci-dessus ; une session avec **Shell** activé peut quand même
  faire une bonne partie du même travail avec des commandes. Voir
  [Limites de cette protection](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#not-closed).

<a id="relays"></a>

## Relays (Relais)

Les réglages propres à ce relais, l’association avec d’autres relais OAR, et
ce que les agents peuvent faire d’un relais à l’autre. Tous les contrôles sont
stockés sur le relais. <kbd>Ajouté en 0.9.26</kbd> L’onglet commence par le nom et
l’adresse de ce relais et les deux réglages de redémarrage.

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Relay name** | Texte | vide | jusqu’à 60 caractères | Le nom de l’[app installée](https://github.com/oar-sh/oar/wiki/Installer-OAR-comme-app-%28FR%29#name) sur chaque appareil, et le nom sous lequel les [relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#identity) connaissent ce relais. Tant qu’il est vide, l’app s’appelle `OAR` et les relais associés voient le nom d’hôte de la machine. <kbd>Ajouté en 0.9.26</kbd> Le champ vide affiche ce nom d’hôte comme texte indicatif, là où il affichait `OAR` auparavant, et un changement de nom fait sur un autre appareil apparaît dans un Settings ouvert sans qu’il faille le rouvrir. Enregistré quand vous quittez le champ ; le vider le réinitialise. |
| **Public address** | Texte | vide ; le texte indicatif du champ affiche l’adresse de la page que vous avez ouverte, sauf si c’est `localhost` | une adresse `https://` (`http://` simple seulement en bouclage et sur les réseaux privés) | Comment les autres relais joignent celui-ci. Enregistré quand vous quittez le champ. Nécessaire pour **Also add this relay there** (Ajouter aussi ce relais là-bas) ; s’il est encore vide quand vous ajoutez un relais, l’adresse de la page depuis laquelle vous associez est enregistrée. Voir [Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#identity). |
| **After a relay restart, tell interrupted sessions to carry on** | Interrupteur | Off | | <kbd>Ajouté en 0.9.13</kbd> Une session dont un redémarrage du relais a définitivement interrompu le turn reçoit une note du relais une fois celui-ci revenu, qui demande à l’agent de vérifier ce qu’il faisait et de continuer. Votre message n’est jamais renvoyé ; les sessions inactives, archivées et en pause ne reçoivent rien. Voir [Demander à une session interrompue de continuer](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#carry-on). |
| **Ask after a queued relay restart has waited** | Liste déroulante | 30 min | 5 min, 10 min, 15 min, 30 min, 1 h, 2 h, 4 h, No limit | <kbd>Ajouté en 0.9.13</kbd> Un redémarrage du relais en file attend les turns en cours et retient les nouveaux messages entre-temps. Passé ce délai, la bannière demande s’il faut redémarrer maintenant, continuer d’attendre ou annuler ; il ne redémarre jamais pendant que des turns tournent, et redémarre toujours dès qu’ils se terminent. *No limit* attend la fin des turns. Voir [Quand l’attente est longue](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#max-wait). |
| **Accept prompts from other relays' agents** (Accepter les prompts des agents d’autres relais) | Interrupteur | On | | Désactivé, les agents des relais associés peuvent toujours lire les sessions d’ici, mais ne peuvent pas envoyer de prompts, démarrer de sessions, répondre aux questions ni arrêter de turns. Voir [Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#inbound). |
| **Agents may start and use sessions on this relay** (Les agents peuvent démarrer et utiliser des sessions sur ce relais) | Interrupteur | Off | | Permet aux agents de démarrer et d’utiliser d’autres sessions sur ce relais avec l’outil `relay_tool`. Le premier d’une conversation demande votre [approbation](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#approval). Affiché une fois que le relais répond avec ses réglages. Voir [Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#setup). |
| **Longest wait per tool call** (Attente maximale par appel d’outil) | Curseur | 10 min | 2 à 60 min, par pas de 1 min | Combien de temps un agent peut [attendre une session](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#waiting) en un seul appel, sur ce relais ou sur un relais associé. Fonctionne que l’interrupteur ci-dessus soit activé ou non. Une note à côté de l’interrupteur indique combien de sessions peuvent travailler en même temps par conversation. |
| **Loop guard** (Garde-fou anti-boucle) | Nombre | 30 (*Ask after 30 prompts*, Demander après 30 prompts) | 0, ou de 10 à 500 par pas de 10 ; 0 donne *Never ask* (Ne jamais demander) | <kbd>Ajouté en 0.9.28</kbd> Combien de prompts l’agent d’une conversation peut envoyer à d’autres agents, ici ou sur un relais associé, sans message de votre part avant que le suivant ne vous demande votre accord. Une modification s’applique immédiatement. Fonctionne que l’interrupteur ci-dessus soit activé ou non. Voir [Le garde-fou anti-boucle](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#loop-guard-setting). |
| **Loop guard off for:** (Garde-fou anti-boucle désactivé pour) | Liste | vide | | <kbd>Ajouté en 0.9.28</kbd> Les conversations pour lesquelles vous avez répondu **Allow for this session** (Autoriser pour cette session) sur une carte du garde-fou anti-boucle, chacune avec **Revoke** (Révoquer), qui fait de nouveau intervenir le garde-fou anti-boucle dans cette conversation. |
| **Agent rights: Create session groups** (Droits des agents : Créer des groupes de sessions) | Deux options | Ask (Demander) | Ask, Always allow (Toujours autoriser) | <kbd>Ajouté en 0.9.34</kbd> Si un agent peut créer un groupe de sessions qui n’existe pas encore quand il démarre ou déplace une session. **Ask** affiche une carte sur le turn de l’agent avec **Allow once**, **Allow for this session**, **Always allow** et **No** (Non) ; **Always allow** laisse tout agent de ce relais le faire sans demander. Voir [Groupes de sessions pour les agents](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#groups). |
| **Create session groups allowed for:** (Création de groupes de sessions autorisée pour) | Liste | vide | | <kbd>Ajouté en 0.9.34</kbd> Les sessions pour lesquelles vous avez répondu **Allow for this session** sur cette carte, la plus récente en premier, chacune avec **Revoke**, qui fait de nouveau demander la carte. Une telle session prend fin avec sa conversation, quand elle est archivée ou supprimée. |
| **Agent rights: Create projects** (Droits des agents : Créer des projets) | Deux options | Ask | Ask, Always allow | <kbd>Ajouté en 0.9.35</kbd> Si un agent peut créer un projet sur ce relais. **Ask** affiche une carte sur le turn de l’agent ; **Always allow** laisse tout agent de ce relais le faire sans demander. En dessous, les sessions pour lesquelles vous avez répondu **Allow for this session**, la plus récente en premier, chacune avec **Revoke**. Voir [Ce qui demande votre accord](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#rights). |
| **Agent rights: Plan milestones and slices** (Droits des agents : Planifier jalons et tranches) | Deux options | Ask | Ask, Always allow | <kbd>Ajouté en 0.9.35</kbd> Si un agent peut planifier un projet : changer son nom ou son objectif, ajouter, réordonner et abandonner ses jalons et ses tranches, reprendre une tranche abandonnée et changer les notes d’une tranche ; <kbd>Ajouté en 0.9.45</kbd> et lier un pipeline à un projet avec `project:` dans son en-tête ; voir [Refléter les exécutions dans un projet](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#project). **Ask** et **Always allow** fonctionnent comme ci-dessus. En dessous, les sessions pour lesquelles vous avez répondu **Allow for this session**, la plus récente en premier, chacune avec **Revoke**. Voir [Ce qui demande votre accord](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#rights). |
| **Agent rights: Close, park and unpark milestones** (Droits des agents : Clore, mettre de côté et reprendre des jalons) | Deux options | Ask | Ask, Always allow | <kbd>Ajouté en 0.9.35</kbd> Si un agent peut clore un jalon, et <kbd>Ajouté en 0.9.36</kbd> le mettre de côté et le reprendre. Avant 0.9.36, il s’appelait **Close milestones** (Clore des jalons). **Ask** et **Always allow** fonctionnent comme ci-dessus. En dessous, les sessions pour lesquelles vous avez répondu **Allow for this session**, la plus récente en premier, chacune avec **Revoke**. Voir [Ce qui demande votre accord](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29#rights). |
| **Agent rights: Create pipelines** (Droits des agents : Créer des pipelines) | Deux options | Ask | Ask, Always allow | <kbd>Ajouté en 0.9.45</kbd> Si un agent peut créer un pipeline sur ce relais. **Ask** (Demander) affiche une carte dans le turn de l’agent (**Allow once**, **Allow for this session**, **Always allow**, **No**) ; **Always allow** (Toujours autoriser) laisse tout agent de ce relais le faire sans demander. Modifier, lancer ou piloter un pipeline existant demande sur une carte à part. Voir [L’autorisation d’exécution](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#grant). |
| **Remote relays** (Relais distants) | Liste | vide | | Les relais associés. Chaque ligne a un menu **Agents may** (Les agents peuvent) et les boutons **Check** (Vérifier) et **Remove**, plus un lien **Open** (Ouvrir) quand le relais a une adresse utilisable. Le menu propose *Read only* (Lecture seule), *Read and prompt* (Lecture et prompts) et *Full* (Accès complet). Voir [Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#agents-may). <kbd>Ajouté en 0.9.27</kbd> Une étiquette indique comment le relais se connecte : **Keyed** (Associé par clés), **Legacy token** (Ancien token), **Old version** (Ancienne version), **One way** (Sens unique), **Inbound only** (Entrant uniquement) ou **Re-add from link** (Rajouter depuis un lien), avec *N refused claims since start* quand il y en a eu ; les boutons **Re-pair** (Réassocier), **Renew key** (Renouveler la clé) et **Revoke key** (Révoquer la clé) agissent sur ses clés, et **Confirm** (Confirmer) accepte une adresse ou un id de relais modifié. Voir [Clés et réassociation](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29#keys). <kbd>Ajouté en 0.9.39</kbd> Chaque ligne, y compris les lignes entrantes uniquement, a **may use my linked browsers** (peut utiliser mes navigateurs liés), désactivé par défaut : les agents de ce relais peuvent utiliser les navigateurs liés à ce relais-ci, et leur propre utilisateur autorise quand même chaque conversation sur une carte là-bas. Voir [Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#paired). <kbd>Ajouté en 0.9.45</kbd> Chaque ligne a aussi **run pipeline scripts for it** (exécuter des scripts de pipeline pour lui ; désactivé par défaut) : les pipelines de ce relais peuvent exécuter ici leurs étapes de script, et appeler les pipelines de ce relais-ci, sous l’utilisateur de ce relais-ci ; il faut *Full* dans les deux sens : la permission *Full* pour ce relais ici, et la permission de ce relais pour celui-ci *Full* elle aussi. Voir [Étapes sur un relais associé](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#paired). |
| **This browser on your paired relays** (Ce navigateur sur vos relais associés) | Liste | | | <kbd>Ajouté en 0.9.27</kbd> Pour chaque relais associé, **Sign in there** (Se connecter là-bas) et **Turn on push there** (Activer le push là-bas), chacun dans une nouvelle fenêtre : chaque relais garde sa propre connexion et ses propres appareils push. Un relais sur l’hôte de cette page avec un autre port est signalé : les deux partagent un même cookie de connexion et se déconnectent l’un l’autre. |
| **Add a relay** (Ajouter un relais) | Texte | vide | | L’adresse web de l’autre relais. Appuyez sur Enter ou sur **Add** (Ajouter). |
| **Token of the other relay** (Token de l’autre relais) | Champ de mot de passe | masqué | | Affiché après **Use a different token** (Utiliser un autre token), ou quand l’autre relais n’a pas accepté ce que ce relais a envoyé. <kbd>Ajouté en 0.9.27</kbd> Nécessaire quand l’adresse collée ne contient pas de `?token=` : ce relais n’envoie jamais son propre token. Utilisé une fois, jamais conservé. |
| **Use a different token** | Bouton | | | Affiche le champ du token. |
| **Also add this relay there** | Case à cocher | Cochée | | Associe dans les deux sens : l’autre relais reçoit l’adresse publique de ce relais. <kbd>Ajouté en 0.9.27</kbd> Avec la 0.9.27 ou plus récente des deux côtés, chaque relais se connecte ensuite à l’autre avec une clé à lui. Décochée, l’association est à sens unique : l’autre relais donne une clé à celui-ci et le liste comme **Inbound only**. |
| **Add** | Bouton | | | Associe le relais. |

<a id="security"></a>

## Security (Sécurité) <kbd>Ajouté en 0.9.27</kbd>

Qui peut utiliser ce relais : les navigateurs connectés, un lien de connexion pour un appareil
de plus, et le token du relais. Les agents et les relais associés ne peuvent pas ouvrir cet onglet.
Le fonctionnement est décrit dans [Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29). <kbd>Ajouté en 0.9.45</kbd> Aussi les secrets des pipelines et le dossier des pipelines.

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Browsers signed in** (Navigateurs connectés) | Liste | | | Chaque navigateur qui a une session ici, celui-ci en premier, marqué *this browser* (ce navigateur) : nom, quand et comment il s’est connecté, dernière activité, dernière adresse, ou *this host (forwarded for …)* (cet hôte, relayé pour …) pour un navigateur venu par un proxy ou un tunnel sur l’hôte du relais. Par ligne : **Rename** (Renommer) et **Sign out**. Voir [Sessions de navigateur](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#settings). |
| **Sign out all other browsers** (Déconnecter tous les autres navigateurs) | Bouton | | | Met fin à toutes les sessions sauf celle de ce navigateur, après confirmation. |
| **Sign out this browser** (Déconnecter ce navigateur) | Bouton | | | Met fin à la session de ce navigateur et affiche la boîte de connexion, après confirmation. |
| **Make a sign-in link** (Créer un lien de connexion) | Bouton | | | Crée un lien qui connecte un navigateur de plus, une seule fois, dans les 10 minutes, avec **Copy** (Copier) et **Show QR code** (Afficher le QR code). Un nouveau lien met fin au précédent. Voir [Connecter un autre appareil](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device). |
| **Generate new relay token** (Générer un nouveau token du relais) | Bouton | | | Demande d’abord, puis affiche une fois un nouveau token du relais, avec **Show** (Afficher), **Save in password manager** (Enregistrer dans le gestionnaire de mots de passe), **Copy** et **Copy pairing link** (Copier le lien d’association), ainsi que les relais associés qui en ont encore besoin. L’ancien token cesse aussitôt de fonctionner. Une étiquette *Recommended* (Recommandé) se trouve à côté tant qu’un nouveau token est recommandé. Voir [Générer un nouveau token du relais](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#rotate). |
| **Secrets** | Liste et formulaire | vide | **Name** (Nom) : une majuscule, puis jusqu’à 63 majuscules, chiffres ou `_` ; **Value** (Valeur) : jusqu’à 8 192 caractères ; 200 secrets | <kbd>Ajouté en 0.9.45</kbd> Des valeurs que les étapes http d’un pipeline utilisent comme `{{ secret.NAME }}`. **Save** (Enregistrer) enregistre un nom et sa valeur, et enregistrer un nom existant remplace sa valeur. La liste ne montre que les noms et quand chacun a été défini, modifié et utilisé pour la dernière fois ; une valeur n’est plus jamais affichée. <kbd>Ajouté en 0.9.47</kbd> Sous chaque nom, une description de votre choix (quel bot, quelle plateforme), en texte brut jusqu’à 200 caractères : cliquez dessus pour la modifier ; Entrée ou quitter le champ l’enregistre, Échap garde ce qui y était, et une description vide l’efface. Voir [Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#file). |
| **Safe folders** (Dossiers sûrs) <kbd>Ajouté en 0.9.46</kbd> | Liste et formulaire avec **Folder** (Dossier), **Label** (Libellé) et **Add** (Ajouter) | vide | chemins complets (sous Windows avec le lecteur) ; pas de chemin réseau ou de périphérique, pas de segment `.git`, ni une racine, ni votre dossier personnel ou un dossier qui le contient, ni le dossier de données ou de config du relais | Dossiers dans lesquels une suppression dont Claude Code vous demande l’accord (`rm`, `rmdir`, `Remove-Item`) s’exécute sans la carte Safety check, quand chaque chemin qu’elle nomme est un chemin complet strictement sous l’un d’eux. Tout autre Safety check garde sa carte. Sessions Claude, Claude API et DeepSeek seulement. Voir [Dossiers sûrs](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#safe-folders). |
| **Pipeline folder** (Dossier des pipelines) | Texte | vide : la racine du workspace | le chemin absolu d’un dossier existant ; sous Windows avec une lettre de lecteur ou un partage réseau | <kbd>Ajouté en 0.9.45</kbd> Le dossier auquel le travail des pipelines est limité : les étapes de script, les dossiers de travail des exécuteurs avec des espaces réservés et les fichiers miroirs doivent s’y trouver, au lieu de la racine du workspace. **Save** l’applique aux étapes qui démarrent ensuite ; le vider revient à la racine du workspace. En lecture seule quand `COPILOT_PIPELINE_ROOT` le définit. Enregistré dans `config.json` comme `pipelineRoot`. Voir [Le dossier des pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29#folder). |
| **Direct prompts from host scripts** (Prompts directs des scripts de l’hôte) <kbd>Ajouté en 0.9.47</kbd> | Interrupteur | Désactivé | | Permet à un script sur cette machine qui utilise le token CLI (`oar agent-token`) d’envoyer un prompt à une session avec `POST /api/message`, sans `relay_tool`. Ces prompts contournent le garde-fou anti-boucle, les limites de sauts et de débit, la carte du mode ask et la vérification du modèle, et sont mis en file selon l’état de la session. Le token d’agent propre à une session reste refusé. Un agent qui a un shell sur cette machine peut aussi afficher un token CLI. Voir [Prompts des agents et des scripts](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#prompts). |

<a id="browser-link"></a>

## Browser link (Liaison du navigateur) <kbd>Ajouté en 0.9.39</kbd>

Lie l’extension de navigateur OAR de cette machine au relais, pour que les
agents puissent regarder les onglets que vous y partagez. Le fonctionnement
est décrit dans [Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29).

| Contrôle | Type | Par défaut | Plage ou options | Ce qu’il fait |
|---|---|---|---|---|
| **Agents may use linked browsers** (Les agents peuvent utiliser les navigateurs liés) | Interrupteur | Désactivé | | Enregistré sur le relais. Activé, le premier appel `browser` d’un agent dans une conversation vous demande quand même sur une carte : **Allow once** (Autoriser une fois), **Allow for this session** (Autoriser pour cette session) ou **No** (Non). Désactivé, tout appel est refusé. <kbd>Ajouté en 0.9.41</kbd> Les événements d’onglet (`browser_tab_shared`, `browser_tab_unshared`) le suivent aussi : tant qu’il est désactivé, aucun agent ne s’y abonne, et le désactiver jette ceux qui attendent encore sur ce relais. Voir [Le réglage et la carte](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#allow). |
| **Make a pairing code** (Créer un code d’association) | Bouton | | | Sous **Link a browser** (Lier un navigateur). Crée un code pour l’extension, avec **Copy** (Copier) ; il vaut une fois, pendant 10 minutes, et un nouveau remplace le précédent. |
| **Relay URL for the extension** (URL du relais pour l’extension) | Texte | | | L’adresse à saisir dans l’extension, sur `127.0.0.1` : l’extension se lie uniquement par loopback. |
| **Linked browsers** (Navigateurs liés) | Liste | vide | | Chaque navigateur lié : son libellé, *Connected* ou *Not connected* (connecté ou non connecté), quand il a été lié et vu pour la dernière fois, son id d’extension et, tant qu’il est connecté, les onglets qu’il partage avec leur site, leur titre et leur mode : *look* ou *debug*, *paused*. **Revoke** (Révoquer) supprime la liaison et ferme sa connexion. <kbd>Ajouté en 0.9.44</kbd> Une entrée non connectée, suivie d’une association plus récente du même nom de navigateur, affiche *replaced* (remplacé) avec l’heure de cette association. Toute autre entrée dit *Share from the copy with this ID. Another copy of the extension cannot reach agents.* Deux navigateurs connectés qui portent le même nom fonctionnent tous les deux, et aucun n’est marqué. Voir [Lier un navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29#linking). |

<a id="previews"></a>

## Previews (Aperçus)

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Maximum live previews** (Nombre maximal d’aperçus en direct) <kbd>Ajouté en 0.9.32</kbd> | Curseur | 8, ou `previews.maxLive` | 0 à 128 | Combien d’[aperçus](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#manage) peuvent être actifs à la fois, pour tout le relais. S’applique aussitôt, sans redémarrage. L’abaisser n’en ferme aucun : les nouveaux sont refusés jusqu’à ce qu’il y en ait moins d’actifs. À 0, aucun nouvel aperçu n’est publié. Une fois enregistré, il l’emporte sur `previews.maxLive` dans `config.json`. Vous seul pouvez le changer. |
| **Live previews** (Aperçus en direct) | Liste | vide | | Chaque [aperçu](https://github.com/oar-sh/oar/wiki/Aper%C3%A7us-%28FR%29#manage) publié sur ce relais, toutes conversations confondues. Chaque ligne a **Open**, **Copy link** et **Close**, et <kbd>Ajouté en 0.9.11</kbd> indique quand l’aperçu a été publié et ouvert pour la dernière fois. Un aperçu que le relais n’a pas pu vérifier à son démarrage est listé comme non servi. Les aperçus n’expirent pas d’eux-mêmes et survivent à un redémarrage du relais ; ils vivent jusqu’à ce que vous les fermiez ou supprimiez leur conversation. Chaque lien est public. |

<a id="sharing"></a>

## Sharing (Partage) <kbd>Ajouté en 0.9.11</kbd>

Vos [conversations partagées](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29) et ce que leurs liens montrent. Tous les contrôles
sont stockés sur le relais et s’appliquent à chaque lien.

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Shared conversations** (Conversations partagées) | Liste | vide | | Chaque conversation qui a un lien, avec la date du partage et de la dernière ouverture, le nombre d’ouvertures et de lecteurs. Par ligne : **Copy link**, **Renew link** (Renouveler le lien), **Stop sharing** (Arrêter le partage) et **Access log** (Journal d’accès). Voir [Vos liens partagés](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#manage). |
| **Store viewer IP addresses** (Enregistrer les adresses IP des lecteurs) | Interrupteur | On | | Indique si les nouvelles entrées du [journal d’accès](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#access-log) gardent l’adresse IP du lecteur. Le désactiver propose de supprimer les adresses déjà enregistrées. |
| **Paths and file names** (Chemins et noms de fichiers) | Trois options | Hide the path, show the file name (Masquer le chemin, afficher le nom du fichier) | Show every path and file name (Afficher tous les chemins et noms de fichiers) ; Hide the path, show the file name ; Hide paths and file names (Masquer les chemins et noms de fichiers) | Ce que les liens partagés montrent des chemins de l’hôte du relais. Voir [Paths and file names](https://github.com/oar-sh/oar/wiki/Partager-une-conversation-%28FR%29#paths). |

Les aperçus demandent d’abord une mise en place sur le relais ; voir
[preview](https://github.com/oar-sh/oar/wiki/preview-%28FR%29#setup).

<a id="notifications"></a>

## Notifications

Les [notifications push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29) se règlent par appareil. La page doit être ouverte en HTTPS (ou sur
`localhost`) et le navigateur doit prendre en charge Web Push, sinon la section
indique pourquoi elle ne peut pas être utilisée. Les notifications ne sont
envoyées que tant qu’aucun appareil n’a l’app au premier plan. Tous les
contrôles sont stockés sur le relais, séparément pour chaque appareil.

| Contrôle | Type | Par défaut | Plage ou options | Effet |
|---|---|---|---|---|
| **Enable push notifications on this device** (Activer les notifications push sur cet appareil) | Interrupteur | Off | | Demande la permission au navigateur et abonne cet appareil. Le désactiver garde l’abonnement et arrête les envois. |
| **Include conversation title** (Inclure le titre de la conversation) | Interrupteur | Off | | Ajoute le titre de la conversation à la notification. |
| **Message preview** (Aperçu du message) | Liste déroulante | None (generic text) (Aucun, texte générique) | None (generic text) ; Truncated (Tronqué) ; Full text (Texte intégral) | Quelle part du message la notification affiche. |
| **Preview length (characters)** (Longueur de l’aperçu en caractères) | Nombre | 80 | 20 à 500 | La longueur d’un aperçu tronqué. Actif seulement avec **Truncated**. |
| **Questions from the agent** (Questions de l’agent) | Interrupteur | On | | Notifie quand un agent vous pose une [question](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29). Les choix courts (jusqu’à trois) deviennent des boutons sur la notification. |
| **Turn completed** (Turn terminé) | Interrupteur | On | | Notifie quand un turn se termine. Pas envoyé pour un turn démarré par l’agent d’un autre relais, ni pour un turn qui répond à un événement du relais. |
| **Turn failed** (Turn échoué) | Interrupteur | On | | Notifie quand un turn échoue. Mêmes exceptions que pour **Turn completed**. |
| **Boards (plan reviews)** (Tableaux, relectures de plan) | Interrupteur | On | | Notifie quand un [tableau de plan](https://github.com/oar-sh/oar/wiki/Le-tableau-de-plan-%28FR%29#notifications) attend une relecture. |
| **CLI went offline** (La CLI est passée hors ligne) | Interrupteur | Off | | Notifie quand le relais perd sa connexion à l’hôte de la CLI. Toujours en texte générique. |
| **Host suspend fired or was dropped** (Mise en veille de l’hôte déclenchée ou abandonnée) | Interrupteur | On | | Notifie quand une [mise en veille de l’hôte](https://github.com/oar-sh/oar/wiki/Mettre-l%E2%80%99h%C3%B4te-en-veille-%28FR%29#notification) en attente se déclenche ou est abandonnée. Son texte est affiché quel que soit le réglage de **Message preview**. |
| **A new browser signed in (sent even while the app is open)** (Un nouveau navigateur s’est connecté, envoyé même quand l’app est ouverte) | Interrupteur | On | | <kbd>Ajouté en 0.9.27</kbd> Notifie quand un autre navigateur se connecte à ce relais, même quand un appareil a l’app ouverte, jamais au nouveau navigateur. La notification a une action **Sign it out** (Le déconnecter). Voir [Avis de nouvelle connexion](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#new-signins). |
| **Relay on hold (its disk does not take writes) and resumed** (Relais en pause, son disque n’accepte plus d’écritures, et reprise) | Interrupteur | On | | <kbd>Ajouté en 0.9.46</kbd> Notifie quand le relais se met en pause (au plus une fois toutes les 15 minutes) et quand il reprend. Voir [Relais en pause](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29#storage-hold). |
| **Queued relay restart waited its maximum time** (Le redémarrage du relais en file a attendu le délai maximal) | Interrupteur | On | | <kbd>Ajouté en 0.9.13</kbd> Notifie quand un redémarrage du relais en file a attendu le délai [**Ask after a queued relay restart has waited**](#relays) et demande quoi faire. Son texte est affiché quel que soit le réglage de **Message preview**. |
| **Devices** (Appareils) | Liste | vide | | Chaque appareil abonné, avec sa dernière remise. Par ligne : **Rename** et **Revoke**. |

Les interrupteurs d’événements et les contrôles du contenu sont désactivés tant
que cet appareil n’est pas activé.

<a id="bots"></a>

## Bots <kbd>Ajouté en 0.9.42</kbd>

Les [bots Telegram](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29) de ce relais, une carte par bot. Tout ici est
enregistré sur le relais ; le jeton d’un bot est gardé dans son fichier de
secrets.

| Contrôle | Type | Par défaut | Plage ou options | Ce qu’il fait |
|---|---|---|---|---|
| **Bot token** (Jeton du bot), **Add bot** (Ajouter le bot) | Champ de mot de passe, bouton | vide | `<digits>:<secret>` | Ajoute un bot avec son jeton. Le relais vérifie le jeton auprès de Telegram ; il n’est plus jamais affiché, et le champ est vidé aussitôt. |
| **Name (optional)** (Nom, facultatif) <kbd>Ajouté en 0.9.43</kbd> | Texte | vide : le nom du bot dans Telegram | 60 caractères au plus | Un nom à vous pour le bot, sous **Bot token**. Laissé vide, le bot prend le nom fixé dans BotFather, sinon son nom d’utilisateur. Avant 0.9.43, le formulaire avait d’abord **Name**. |
| **Make a start code** (Créer un code de démarrage) | Bouton | | | Un code valable une fois, pendant 10 minutes, avec son lien `t.me`, pour [lier votre chat](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#link). Un bot lié a **Unlink chat** (Délier le chat) à la place. |
| État de l’interrogation, **Restart polling** (Relancer l’interrogation) | Ligne d’état, bouton | | | Si le bot interroge Telegram ; une interrogation arrêtée dit pourquoi et depuis quand. |
| **Forward urgent cards** (Transférer les cartes urgentes) | Interrupteur | Activé | | Les questions qu’un agent a marquées urgentes. Voir [Ce que le bot envoie](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#notices). |
| **Forward all ask cards** (Transférer toutes les cartes de question) | Interrupteur | Désactivé | | Chaque question qu’un agent vous pose. |
| **Forward errors** (Transférer les erreurs) | Interrupteur | Désactivé | | Les turns échoués et les workers arrêtés. |
| **Skip while the app is open** (Ignorer tant que l’app est ouverte) | Interrupteur | Désactivé | | Rien n’est envoyé tant qu’OAR est ouvert dans un navigateur. |
| **Linked sessions** (Sessions liées) <kbd>Ajouté en 0.9.47</kbd> | Liste de choix | **Every reply** (Chaque réponse) | **Every reply**, **Agent decides** (L’agent décide) | Une ligne par session liée au bot : ce que cette session envoie. Voir [Le mode de liaison](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#link-mode). |
| **Switch to webhook** (Passer au webhook), **Switch to polling** (Passer à l’interrogation) | Bouton | interrogation | | Voir [Le mode webhook](https://github.com/oar-sh/oar/wiki/Bots-Telegram-%28FR%29#webhook). |
| **Replace token** (Remplacer le jeton) | Bouton | | | Le nouveau jeton du bot après une révocation dans BotFather ; le chat reste lié. |
| **Remove bot** (Supprimer le bot) | Bouton | | | Supprime le bot, son jeton et ses liens, après une question. |

<a id="features"></a>

## Features (Fonctionnalités)

L’onglet **Features** a été retiré en 0.9.28. Ses interrupteurs, **Session
worker routing** (Routage des workers de session), **Continuation answer
routing** (Routage des réponses de suite) et **Generated-image continuity**
(Continuité des images générées), sont toujours activés : chaque conversation
a son propre [processus
worker](https://github.com/oar-sh/oar/wiki/Red%C3%A9marrages-et-reprise-%28FR%29#worker), la réponse à une question
est vérifiée par rapport à la conversation, à la suite et au worker de la
question, et [**Edit this image**](https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29#image-edit)
(Modifier cette image) est toujours là. L’interrupteur réservé **Worker
fallback restart** (Redémarrage de secours du worker) n’avait aucun effet et a
disparu lui aussi.

Une valeur que vous aviez enregistrée, une variable `COPILOT_REMOTE_…` et une
clé `features` dans `config.json` sont ignorées. Un relais dont un interrupteur
était désactivé tourne avec l’interrupteur activé et le signale une fois dans
son journal au démarrage. Une page chargée avant la mise à jour affiche *Failed
to load feature flags from the relay.* dans son onglet Features jusqu’à ce que
vous la rechargiez. Voir [Variables
d’environnement](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29#flags).
<a id="restart"></a>

## Ce qui demande un redémarrage

| Modification | Prend effet |
|---|---|
| **Loop guard** <kbd>Ajouté en 0.9.28</kbd> | Immédiatement, y compris pour un décompte déjà en cours. |
| **Relogin**, **Logout**, **Sign in**, **Sign out** | Pour les nouvelles sessions. Les sessions Claude ou Grok en cours gardent l’ancien compte jusqu’au redémarrage de leurs workers. |
| **Max turn duration**, **Background task timeout** | Immédiatement, sans redémarrage. Un worker en cours prend en compte le nouveau délai avec son message suivant. |
| **Commit attribution** | Avec le message suivant d’une session Claude, Claude API ou DeepSeek en cours. |
| Une nouvelle **DeepSeek API key** <kbd>Ajouté en 0.9.17</kbd> | Les workers DeepSeek en cours sont arrêtés, même au milieu d’un turn, et leur message suivant les redémarre avec la nouvelle clé. |
| Une nouvelle **Claude API key** (Clé d’API Claude) <kbd>Ajouté en 0.9.18</kbd> | Les workers Claude API en cours sont arrêtés, même au milieu d’un turn, et leur message suivant les redémarre avec la nouvelle clé. |
| **Enable … for New Chat** (Activer … pour les nouveaux chats), les clés | Pour les nouvelles conversations. Ce qui arrive aux conversations qui n’ont pas encore envoyé de message est décrit sur la page de chaque fournisseur. |
| **Update** | Le relais redémarre de lui-même dès qu’aucun turn ne tourne. |
| Tout le reste | Immédiatement. |

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/settings/">oar.sh/fr/docs/reference/settings/</a>. Les modifications faites ici sont écrasées.</sub>
