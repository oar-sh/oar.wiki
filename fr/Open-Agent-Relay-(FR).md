<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki) · [Deutsch](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

# Open Agent Relay

**Gardez la barre sur vos agents de code, où que vous soyez.**

Un relais web auto-hébergé qui vous laisse piloter les agents de code lancés sur votre machine depuis n’importe quel navigateur — téléphone, tablette ou deuxième ordinateur.

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

<a href="https://oar.sh/install">Lisez le script</a> avant de l’exécuter. Sous Linux et macOS, pas besoin de Node.js — l’installeur apporte le sien si le vôtre manque ou est trop ancien. Windows demande Node.js 22.13 ou plus récent.

Le paquet est sur npm&nbsp;: <a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>.

<a href="https://github.com/oar-sh/oar">Voir sur GitHub</a> · <a href="#quickstart">Démarrage rapide</a> · <a href="#changelog">Nouveautés · 0.9.46</a>

<p><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.46" alt="La page des projets d’OAR&nbsp;: un projet importé, Demo Shop, attend en brouillon avec Confirm et Discard&nbsp;; ses jalons Catalog, Checkout et Launch, deux tranches déjà implémentées, et la session d’import encore au travail"></picture></a><br><sub>Import a project — un dossier existant et son historique git deviennent un brouillon que vous confirmez.</sub></p>

auto-hébergé · votre machine, vos clés · MIT · aucune télémétrie dans le relais

<a id="changelog"></a>

## Nouveautés

<a href="https://oar.sh/fr/changelog/#v0-9-46">0.9.46</a> 2026-12-23

Un relais qui continue quand son disque ne suit plus&nbsp;: sur un disque plein, il se met en pause et reprend de lui-même, un prompt ne s’exécute plus deux fois quand sa réponse ne peut pas être enregistrée, et un OAR plus ancien refuse une base de données plus récente. Settings → Tools choisit les outils que reçoivent les sessions, les dossiers sûrs évitent le Safety check pour les suppressions que vous autorisez, les pipelines parlent avec des étapes audio, et l’explorateur de fichiers téléverse.

<a href="https://oar.sh/fr/changelog/#v0-9-46">0.9.46 →</a> <a href="https://oar.sh/fr/changelog/">All releases</a>

**Fonctionne avec**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot-%28FR%29">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-et-OpenAI-Image-%28FR%29">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude-%28FR%29">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor-%28FR%29">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok-%28FR%29">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek-%28FR%29">DeepSeek</a>

Sans affiliation avec ces entreprises ni approbation de leur part. Les noms et les marques appartiennent à leurs propriétaires.

<a id="features"></a>

## Ce que vous obtenez

- <strong>PWA installable</strong>: Ajoutez-la à votre écran d’accueil&nbsp;: on dirait une app, parce que c’en est une.
- <strong>Pilotez en plein turn</strong>: Écrivez pendant que l’agent travaille&nbsp;: votre message rejoint le turn en cours.
- <strong>Agents en arrière-plan</strong>: Lancez plusieurs agents en parallèle et regardez-les travailler depuis le panneau.
- <strong>Questions</strong>: Les agents vous interrogent en plein turn&nbsp;; choisissez une réponse ou plusieurs, depuis le canapé.
- <strong>Des brouillons qui vous suivent</strong>: Commencez un message sur l’ordinateur, terminez-le sur le téléphone.
- <strong>Fichiers &amp; aperçus</strong>: Parcourez le workspace et prévisualisez des fichiers sans quitter le chat.
- <strong>Preview lanes</strong>: Publiez un serveur de dev sur une URL publique directement depuis une conversation.
- <strong>Notifications push</strong>: Vous savez quand un turn se termine ou qu’un agent a besoin de vous.
- <strong>Les dossiers aussi</strong>: Créez, renommez et supprimez fichiers et dossiers dans l’explorateur de fichiers — sur un téléphone, d’un appui long.
- <strong>Retour au plus récent</strong>: Remonté dans l’historique&nbsp;? Un bouton ⌄ compte ce qui est arrivé entre-temps et vous ramène tout en bas.
- <strong>De la place pour lire</strong>: Le mode, le modèle et l’effort se rangent derrière un seul libellé ⚙ au-dessus du champ de message, les boutons de l’en-tête passent dans ︙ quand la place manque, et un pincement zoome toute l’app.
- <strong>Retour veut dire retour</strong>: Précédent et suivant parcourent les sessions que vous avez ouvertes&nbsp;; le retour ferme d’abord un menu ou une boîte de dialogue ouverts.
- <strong>Archiver sans casse</strong>: Archiver une session dont le processus tourne encore vous demande d’abord confirmation.
- <strong>Réglages dès le départ</strong>: Ouvrez les Réglages avant même la première conversation, et activez un fournisseur sur une installation toute neuve.
- <strong>Conservation au choix</strong>: Choisissez combien de temps garder la sortie des outils des subagents&nbsp;: une semaine, jusqu’à 90&nbsp;jours, ou pour de bon.
- <strong>Galerie de médias</strong>: Les images de chaque session dans une grille et leurs fichiers dans une liste, ou ceux d’une session dans sa boîte de dialogue 🧠.
- <strong>Des images par les agents</strong>: Les agents démarrent des chats d’image et récupèrent les fichiers&nbsp;; chaque réponse dit ce qu’elle a coûté, sous un plafond journalier.
- <strong>Forfaits vérifiés par les agents</strong>: Un agent peut demander ce qu’il reste sur le forfait de chaque fournisseur — ici ou sur un relais associé — avant de se lancer dans un travail coûteux.

<a id="in-use"></a>

## Du vrai travail, où que vous soyez

Ces scènes sont rejouées depuis l’historique d’OAR lui-même — un serveur mail Cloudflare et un jeu multijoueur, pilotés depuis un navigateur. Lisez le raisonnement de l’agent, répondez à ses questions et corrigez le cap en plein turn.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.46"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.46" alt="Réglages d'OAR sur l'onglet Tools&nbsp;: les outils d'OAR et les types d'outils intégrés Shell, Edit files, Read files, Web, Sub-agents et Skills, chacun avec une colonne Global et une colonne par fournisseur, Shell désactivé pour DeepSeek, et Set all sessions to default en dessous"></picture></a><br><sub>Choisissez les outils — ce que les nouvelles sessions peuvent utiliser, pour tous les fournisseurs ou pour un seul.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46" alt="L'éditeur de pipelines d'OAR sur l'onglet Scripts&nbsp;: les deux scripts d'un pipeline avec les étapes qui les utilisent, et un script Python ouvert dans l'éditeur en couleurs avec History, une note et Save script"></picture></a><br><sub>Des scripts dans le pipeline — rangés avec lui, chacun avec son historique.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-mobile.fr.light.png?v=0.9.46" alt="OAR sur un téléphone&nbsp;: un agent annonce que trois subagents ont livré un client SMTP sans dépendances avec 1&#8239;105 tests au vert, et la réponse dit «&nbsp;testé et ça marche&nbsp;»" width="300"></picture></a><br><sub>Sur téléphone — trois agents ont livré un client SMTP pendant votre absence.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-incident.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-incident.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-incident.fr.light.png?v=0.9.46" alt="Vue bureau d’OAR&nbsp;: l’agent annonce que son propre déploiement a mis hors service toutes les boîtes mail, explique pourquoi l’ordre des migrations en est la cause, et note que les 37 tests d’intégration passaient pendant que la production était cassée"></picture></a><br><sub>«&nbsp;déploie&nbsp;» — un seul mot, et un agent qui rapporte sa propre panne, en détail.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-steering.fr.light.png?v=0.9.46" alt="OAR pilotant un turn en cours&nbsp;: un message précédent marqué comme envoyé en plein turn et traité avec la réponse, une nouvelle demande en cours avec son bouton Stop, et un message rédigé en attente sur le bouton Steer"></picture></a><br><sub>Pilotez en plein turn — votre idée suivante rejoint le travail déjà en cours.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-multi-select.fr.light.png?v=0.9.46" alt="Question à choix multiples dans OAR&nbsp;: l’agent demande quels événements de la boîte mail doivent déclencher un web push, trois choix sur quatre sont cochés, la sélection multiple est activée et un bouton envoie la sélection d’un coup"></picture></a><br><sub>Certaines questions ont plusieurs réponses — cochez-les toutes, répondez une fois.</sub></td></tr>
</table>

<a id="agents"></a>

## Un turn, tout l’équipage

Les agents peuvent répartir le travail sur des subagents qui tournent en parallèle — et OAR les garde tous à l’écran&nbsp;: le modèle sur lequel chacun tourne, la commande qu’il exécute à l’instant, compteurs de tokens en direct, le temps écoulé, et un bouton Stop qui marche aussi depuis votre téléphone.

- Les tâches de fond continuent pendant que vous lisez, corrigez le cap ou partez faire autre chose.
- Chaque subagent se suit et s’interrompt individuellement.
- Fonctionne d’emblée avec les systèmes de tâches de Claude et de Copilot — agents en arrière-plan comme shells détachés.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/cfmail-agents.fr.light.png?v=0.9.46" alt="OAR affichant une session Claude avec trois subagents de fond lancés en parallèle sur le client SMTP, l’API et le chemin d’envoi, et l’interface de réglages — chacun avec ses compteurs de tokens en direct, son temps écoulé et son bouton Stop"></picture></a><br><sub>Trois agents qui se partagent un seul chantier — compteurs de tokens en direct, et un bouton Stop chacun.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.fr.light.png?v=0.9.46" alt="OAR avec des tâches de fond Copilot&nbsp;: deux agents en arrière-plan sur GPT-5.6-sol et Haiku 4.5 et un shell Bash surveillé, chacun avec sa commande en cours, son compteur de tokens, sa durée et son bouton Stop, sous une réponse de continuation en arrière-plan"></picture></a><br><sub>Le même équipage sous Copilot — agents et shells en arrière-plan, chacun avec son modèle et son Stop.</sub></td></tr>
</table>

<a id="watching"></a>

## Des agents qui surveillent d’autres agents

Un agent peut s’abonner à d’autres sessions — sur le même relais ou sur un relais associé — et il est réveillé dès qu’il s’y passe quelque chose&nbsp;: une question en attente de réponse, une erreur, une réponse, une tâche de fond terminée, une session devenue silencieuse. Pas de polling&nbsp;: OAR dépose une courte note dans la conversation de l’agent qui surveille, et c’est lui qui prend la suite.

- Un abonnement ne fait que prévenir. Un événement n’approuve rien et ne répond à rien&nbsp;; l’agent peut faire exactement ce qu’il pouvait faire avant, et rien de plus.
- Le premier abonnement d’une conversation, c’est vous qui l’approuvez, sur une carte. L’en-tête affiche ensuite <em>watching N sessions</em> (<em>👁 N</em> sur un téléphone), avec un Unsubscribe pour chaque abonnement.
- Entre relais associés aussi&nbsp;: chaque événement indique son relais, et ce qui s’est passé pendant une coupure de la liaison arrive en une seule ligne rejouée.
- Une rafale d’événements tient en un seul message, et une heure chargée devient un récapitulatif — les questions et les erreurs passent quand même aussitôt.
- Quand des agents se parlent, la note et la réponse se replient en une seule ligne, et le journal complet de chaque subagent est à un clic.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pagewright-watching.fr.light.png?v=0.9.46" alt="OAR&nbsp;: une session de release surveille deux autres sessions — une réponse terminée arrive sous forme de ligne compacte d’événement du relais, la liste «&nbsp;watching 2 sessions&nbsp;» est ouverte avec Unsubscribe, et la demande de l’agent de surveiller aussi une session sur un relais associé attend sur une carte Allow / Deny"></picture></a><br><sub>Une session en surveille deux autres&nbsp;: leurs événements arrivent en lignes compactes, et un nouvel abonnement attend votre Allow.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pagewright-exchange.fr.light.png?v=0.9.46" alt="OAR&nbsp;: une réponse liste les deux subagents qu’elle a lancés, avec modèle, tokens et durée&nbsp;; en dessous, un prompt de l’agent d’un relais associé et sa réponse, repliés en une seule ligne&nbsp;: «&nbsp;note from ci-box · Benchmark de nuit · replied&nbsp;»"></picture></a><br><sub>Les subagents rendent compte en lignes qui s’ouvrent sur leur journal complet&nbsp;; la note de l’agent d’un autre relais et sa réponse se replient en une seule ligne.</sub></td></tr>
</table>

<a id="pictures"></a>

## Chaque image, créée et gardée

Un agent peut maintenant créer des images&nbsp;: il démarre un chat OpenAI Image, demande la taille, la qualité et le nombre qu’il lui faut, et récupère les fichiers pour s’en servir dans le projet. Vous voyez l’image arriver dans ce chat, un minuteur et deux aperçus avant le résultat. Tout ce qu’une session a produit ou reçu, envois, captures dans les réponses et images générées, se rassemble dans une galerie.

- <em>🖼️ Media</em> dans le menu ︙ montre les images de toutes les sessions, avec des filtres et une recherche&nbsp;; la boîte de dialogue 🧠 de chaque session a son propre onglet Media.
- Touchez une image pour les parcourir toutes, sauter au message d’où elle vient ou copier son chemin.
- Tailles personnalisées, jusqu’à quatre images par message, format, arrière-plan et préréglages, pour vous comme pour les agents.
- Chaque réponse d’image dit ce qu’elle a coûté, et un plafond journalier, USD&nbsp;5 sauf si vous le changez, arrête les turns d’image jusqu’à ce que vous autorisiez davantage pour la journée.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/media-view.fr.light.png?v=0.9.46" alt="La vue Media d’OAR pour un relais&nbsp;: puces de filtre All, Mine, Agent et Generated, sélecteurs de fournisseur et de session, un champ de recherche et une grille d’images de plusieurs sessions sous un en-tête de mois, chaque vignette avec un badge indiquant sa provenance"></picture></a><br><sub>Les images de toutes les sessions dans une grille&nbsp;: envois, captures dans les réponses et images générées, avec filtres et recherche.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/image-turn.fr.light.png?v=0.9.46" alt="OAR&nbsp;: un chat OpenAI Image démarré par un agent, marqué via agent dans son en-tête, avec deux illustrations d’en-tête générées et la ligne de la réponse qui nomme la taille, le modèle et ce qu’a coûté le turn"></picture></a><br><sub>Un agent a demandé deux visuels d’en-tête à un chat d’image&nbsp;; la réponse nomme la taille, le modèle et le coût.</sub></td></tr>
</table>

<a id="runtimes"></a>

## Un relais, huit runtimes

Choisissez la runtime conversation par conversation. Une queue, un historique, une interface.

- <strong>GitHub Copilot</strong>: Pilotage et agents en arrière-plan&nbsp;; sa CLI s’installe depuis les Réglages
- <strong>Claude</strong>: Agent SDK avec pilotage et contrôle du thinking
- <strong>Claude API</strong>: Claude sur une clé d’API de la Console, avec plafond mensuel facultatif
- <strong>Claude Cloud</strong>: Expérimental&nbsp;: Claude Code dans un bac à sable chez Anthropic, sur un dépôt GitHub
- <strong>Cursor</strong>: Agent avec modèles de subagents figés
- <strong>Grok</strong>: Via le protocole ACP
- <strong>OpenAI</strong>: Votre propre clé, images comprises, pour les agents aussi
- <strong>DeepSeek</strong>: Claude Code qui réfléchit avec les modèles de DeepSeek, avec votre propre clé

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.fr.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.fr.png?v=0.9.46"><img src="https://oar.sh/assets/shots/deepseek-websearch.fr.light.png?v=0.9.46" alt="Vue bureau d’OAR d’un chat DeepSeek avec deepseek-flash en mode Agent&nbsp;: le prompt demande les principales actus du jour sur DeepSeek avec sources&nbsp;; la réponse donne trois puces courtes et six liens vers la documentation de l’API de DeepSeek, et son activité d’outils liste trois appels WebSearch, dont un en chinois"></picture></a><br><sub>DeepSeek aussi&nbsp;: Claude Code sur l’API de DeepSeek, ici avec deepseek-flash. Trois recherches web, dont une en chinois, et une réponse avec ses sources.</sub></p>

<a id="usage"></a>

## Sachez ce qu’il reste sur votre forfait

OAR suit la consommation forfait par fournisseur et rassemble le tout dans une seule modale. Ouvrez «&nbsp;Vérifier la consommation&nbsp;» en plein turn et vous voyez si une soirée entière d’agents tient encore dans votre forfait — avant que le fournisseur ne vous coupe, et depuis l’onglet même où vous pilotez les agents.

- Abonnements Claude&nbsp;: les limites hebdomadaires et ce que la session a coûté par modèle.
- Copilot&nbsp;: l’enveloppe mensuelle d’AI credits, plus le détail par turn du worker SDK — AI credits, tokens, appels de modèle.
- DeepSeek&nbsp;: le solde, un budget mensuel facultatif, les dépenses estimées par jour et par modèle, et le nombre de recherches web.
- Claude API&nbsp;: les dépenses estimées du jour et du mois par modèle, et un plafond mensuel facultatif sous forme de barre.
- Cursor et Grok ont leurs propres cartes, alimentées par le même panneau.
- Les chiffres viennent du reporting des workers eux-mêmes et des API de quota des fournisseurs, et se mettent à jour pendant que vous travaillez.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.46" alt="Modale de consommation d’OAR sur un téléphone, carte Claude sur un forfait Max&nbsp;: limite hebdomadaire à 41 pour cent, Fable hebdomadaire à 23 pour cent, puis les 30 derniers jours en graphique quotidien aux prix de l’API, empilé par modèle, et en répartition par modèle avec le montant et la part de chacun" width="300"></picture></a><br><sub>Claude sur Max, sur téléphone — 41&#8239;% de la semaine, 23&#8239;% du Fable hebdomadaire, et les 30 derniers jours aux prix de l’API, par jour et par modèle.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.46" alt="Modale de consommation d’OAR sur un téléphone, carte GitHub Copilot sur un forfait Pro+&nbsp;: 2&#8239;418 AI credits consommés sur 3&#8239;900, chat et complétions illimités, puis les 30 derniers jours en graphique quotidien des tokens, empilé par modèle, et en répartition par modèle avec les tokens et la part de chacun" width="300"></picture></a><br><sub>Copilot sur Pro+ — 2&#8239;418 AI credits consommés sur 3&#8239;900, et les tokens des 30 derniers jours, par jour et par modèle.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.46" alt="Modale de consommation d’OAR, carte DeepSeek&nbsp;: 6,60&nbsp;$ utilisés sur un solde de départ de 25,00&nbsp;$, 3,60&nbsp;$ sur un budget mensuel de 10,00&nbsp;$, un graphique sur 30&nbsp;jours des dépenses quotidiennes de DeepSeek Flash et DeepSeek V4 Pro, les dépenses réparties entre cache hits, cache misses et output, et les dépenses estimées par modèle avec une ligne Search qui compte 6&nbsp;recherches"></picture></a><br><sub>DeepSeek — le solde face à votre solde de départ, un budget mensuel, les dépenses par jour et par modèle, et chaque recherche web comptée.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.46"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.46" alt="Modale de consommation du contexte d’OAR&nbsp;: 318,4k tokens utilisés pour une fenêtre de compactage de 1M, répartis entre système et outils, messages, espace libre et la réserve d’auto-compact, avec le curseur de la fenêtre d’auto-compact et des bascules pour le thinking et le texte du thinking"></picture></a><br><sub>La fenêtre de contexte aussi — et le choix de faire réfléchir Claude, et de lire ou non son raisonnement.</sub></td></tr>
</table>

Une réserve, en clair&nbsp;: ceci n’est pas une facture. Les chiffres de quota viennent des fournisseurs, mais les coûts de session sont des estimations qu’OAR calcule côté client à partir du nombre de tokens — à lire comme une jauge, pas comme un relevé.

<a id="quickstart"></a>

## Démarrage rapide

1. Il vous faut au moins une CLI de fournisseur que vous utilisez déjà (Copilot, Claude, Cursor ou Grok — ou une clé d’API OpenAI, DeepSeek ou Claude Console). Sous Linux et macOS, rien d’autre&nbsp;; sous Windows, il faut aussi <strong>Node.js ≥ 22.13</strong>.
2. Lancez le one-liner. Sous Linux et macOS, il annonce ce qu’il va faire et pose une seule question. Il utilise votre Node.js s’il est assez récent, sinon il en télécharge un pour OAR seul, puis installe <code>@oar-sh/oar</code> dans votre dossier personnel — rien ne demande root. Le parcours macOS n’est pas encore testé.
3. Il écrit la config, crée un token du relais et l’affiche une seule fois — gardez-le dans votre gestionnaire de mots de passe —, démarre le relais et affiche l’URL du relais avec un QR code&nbsp;: ouvrez-la et vous y êtes. Là où systemd fournit une session utilisateur, le relais tourne comme service et revient après un redémarrage. Sous Windows, l’installeur passe la main à <code>oar setup</code>, qui demande l’accès et le port et affiche une seule fois le nouveau token&nbsp;; démarrez ensuite le relais avec <code>oar start</code>.
4. Optionnel, et désactivé par défaut&nbsp;: l’accès LAN pour que votre téléphone se connecte directement — <code>oar setup</code> l’active — et un tunnel pour l’accès depuis l’extérieur de votre réseau, défini dans la config et qui utilise le <code>cloudflared</code> que vous installez. Ensuite, <code>oar</code> seul ouvre un menu avec démarrer, arrêter, redémarrer, état, URL et service.

Ensuite&nbsp;: <a href="https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29">Premier lancement</a> dans la documentation — la connexion, l’ouverture du relais sur votre téléphone, et tout ce qui suit.

<a id="security"></a>

## La sécurité, sans détour

OAR tourne sur votre matériel et n’écoute que sur localhost par défaut. Le token du relais est généré en local, affiché une seule fois et conservé uniquement sous forme de hash&nbsp;; les agents reçoivent leurs propres tokens, qui ne peuvent ni répondre à vos questions ni modifier les réglages, et chaque navigateur détient une session que vous pouvez déconnecter. L’accès à distance se fait à la demande, via un tunnel que vous contrôlez. Et autant le dire franchement&nbsp;: les agents que vous relayez tournent avec les droits de votre utilisateur — OAR vous donne de la portée, pas une sandbox.

<a id="faq"></a>

## Vos questions, nos réponses

**Faut-il un abonnement Copilot&nbsp;?**<br>
Non. Une seule runtime suffit — OAR relaie les agents que vous avez déjà.

**Puis-je écrire à un agent pendant qu’il travaille&nbsp;?**<br>
Oui. Avec Claude et avec Copilot, ce que vous envoyez rejoint le turn en cours au lieu d’attendre qu’il se termine. Si l’agent attend votre réponse à une question, votre message se met en file et suit juste après.

**Est-ce que ça tourne sous Windows&nbsp;?**<br>
Oui. Le relais tourne sous Windows, macOS et Linux&nbsp;; côté navigateur, ça marche partout.

**OAR envoie-t-il mon code quelque part&nbsp;?**<br>
OAR lui-même n’envoie rien. Votre code ne part que vers les fournisseurs de modèles que vous appelez, exactement comme il le ferait depuis leurs propres CLI.

**Comment se passent les mises à jour&nbsp;?**<br>
La vérification est opt-in — le relais ne contacte rien tant que vous ne l’activez pas dans les Réglages ou que vous n’appuyez pas sur «&nbsp;Vérifier maintenant&nbsp;». Quand une version s’affiche, vous appuyez pour mettre à jour&nbsp;; il ne redémarre que si aucun agent n’est en plein turn. Jamais automatiquement.

**Puis-je l’héberger sur un VPS ou dans un homelab&nbsp;?**<br>
Oui — partout où Node tourne. Gardez le token du relais dans votre gestionnaire de mots de passe et préférez un tunnel à un port ouvert.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/">oar.sh/fr/</a>. Les modifications faites ici sont écrasées.</sub>
