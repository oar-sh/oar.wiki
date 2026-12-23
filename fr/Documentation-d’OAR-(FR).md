<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/OAR-documentation) · [Deutsch](https://github.com/oar-sh/oar/wiki/OAR-Dokumentation-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Documentaci%C3%B3n-de-OAR-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/OAR-%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%96%87%E6%A1%A3-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/OAR-%E6%96%87%E4%BB%B6-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

OAR est un relais auto-hébergé qui vous permet de piloter les agents de code de
votre propre machine depuis n’importe quel navigateur. Ces pages expliquent son
fonctionnement et donnent la référence exacte de ses commandes, de ses réglages
et de ses outils d’agent.

<a id="start-here"></a>

## Pour commencer

- [Installation](https://github.com/oar-sh/oar/wiki/Installation-%28FR%29) : installez la commande `oar` sur votre machine.
- [Premier lancement](https://github.com/oar-sh/oar/wiki/Premier-lancement-%28FR%29) : configurez OAR, démarrez le relais et connectez-vous.
- [Les fournisseurs en un coup d’œil](https://github.com/oar-sh/oar/wiki/Les-fournisseurs-en-un-coup-d%E2%80%99%C5%93il-%28FR%29) : les agents qu’OAR peut faire tourner et ce qu’il faut à chacun.
- [Démarrer une conversation](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29) : la boîte de dialogue New chat (Nouveau chat), champ par champ.
- [Des agents qui travaillent ensemble](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29) : des agents qui se démarrent, s’envoient des messages et se surveillent les uns les autres.
- [Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29) : premières étapes et solutions par symptôme.

<a id="sections"></a>

## Sections

- **[Prise en main](https://github.com/oar-sh/oar/wiki/Prise-en-main-%28FR%29)**: Installer OAR, démarrer le relais, l’ouvrir dans votre navigateur et le garder en marche — de la première commande à la première conversation.
- **[Fournisseurs](https://github.com/oar-sh/oar/wiki/Fournisseurs-%28FR%29)**: Les huit agents qu’OAR peut faire tourner — GitHub Copilot, OpenAI (avec OpenAI Image), Claude, Claude API, Claude Cloud, Cursor, Grok et DeepSeek — comment mettre chacun en place et en quoi ils diffèrent.
- **[Sessions](https://github.com/oar-sh/oar/wiki/Sessions-%28FR%29)**: Les conversations dans OAR du début à la fin — en démarrer une, les modes du relais, les turns et la queue, les redémarrages, la liste et ses groupes de sessions, l’archivage et le compactage.
- **[Dans une conversation](https://github.com/oar-sh/oar/wiki/Dans-une-conversation-%28FR%29)**: Travailler avec un agent dans OAR — suivre un turn, le piloter, répondre aux questions, les plans, le travail en arrière-plan, la zone de saisie et le fil de la conversation.
- **[Fichiers et aperçus](https://github.com/oar-sh/oar/wiki/Fichiers-et-aper%C3%A7us-%28FR%29)**: Parcourir le workspace depuis OAR, afficher des fichiers, relire les modifications Git et publier un aperçu web de ce qu’un agent a construit.
- **[Des agents qui travaillent ensemble](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29)**: Comment les agents d’OAR travaillent avec d’autres sessions — confier des parties d’une tâche sur un relais ou entre relais associés, et surveiller des sessions.
- **[Pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29)**: Les pipelines dans OAR — ce qu’est un pipeline, la vue Pipelines et l’éditeur, le fichier en bref, lancer une exécution et l’autorisation d’exécution, suivre les exécutions et répondre à leurs attentes, les interrupteurs, les étapes et les appels sur un relais associé, les étapes d’image, les scripts propres d’un pipeline, le dossier des pipelines et les outils d’agent.
- **[Consommation et contexte](https://github.com/oar-sh/oar/wiki/Consommation-et-contexte-%28FR%29)**: Ce qu’il reste sur vos forfaits et soldes de fournisseurs, à quel point la fenêtre de contexte d’une conversation est remplie, et ce qu’OAR affiche sur les deux.
- **[Appareils](https://github.com/oar-sh/oar/wiki/Appareils-%28FR%29)**: Utiliser OAR depuis un téléphone ou un second ordinateur — l’installer comme app, les notifications push, l’apparence et la mise en veille de l’hôte.
- **[Accès à distance et sécurité](https://github.com/oar-sh/oar/wiki/Acc%C3%A8s-%C3%A0-distance-et-s%C3%A9curit%C3%A9-%28FR%29)**: Joindre votre relais depuis l’extérieur de votre réseau — le token du relais, les tunnels et les proxys inverses — et ce qui est exposé quand vous le faites.
- **[Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29)**: Qui peut faire quoi sur un relais — tokens d’agent, sessions de navigateur et liens de connexion, le token du relais gardé sous forme de hash, les clés propres aux relais associés, et les limites de cette protection.
- **[Mises à jour](https://github.com/oar-sh/oar/wiki/Mettre-%C3%A0-jour-OAR-%28FR%29)**: Comment un relais apprend qu’une nouvelle version d’OAR est sortie et l’installe — la vérification des mises à jour à activer soi-même, le bouton Update, oar update, les canaux, et ce qu’une mise à jour laisse intact.
- **[Référence](https://github.com/oar-sh/oar/wiki/R%C3%A9f%C3%A9rence-%28FR%29)**: Les informations de référence exactes d’OAR — les outils qu’il donne aux agents, avec chaque action, paramètre, limite et erreur.
- **[Dépannage](https://github.com/oar-sh/oar/wiki/D%C3%A9pannage-%28FR%29)**: Par où commencer quand OAR ne marche pas — oar status et oar doctor, les journaux, redémarrer une session ou le relais, et un tableau qui mène d’un symptôme à sa solution.

<a id="about-these-pages"></a>

## À propos de ces pages

- Elles décrivent la dernière version, affichée à côté de **Docs** (Documentation)
  dans la barre du haut. Un badge comme <kbd>Ajouté en 0.9.10</kbd> indique la version où
  une fonction est arrivée.
- OAR fait tourner des agents de huit fournisseurs : GitHub Copilot, OpenAI
  (avec OpenAI Image), Claude, Claude API, Claude Cloud, Cursor, Grok et
  DeepSeek. Les pages décrivent ce qui est commun à tous et contiennent un
  tableau **Par fournisseur** là où ils diffèrent.
- Les noms des boutons et des réglages sont écrits tels que l’app les affiche,
  par exemple **Settings → Relays** (Réglages → Relais).

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/">oar.sh/fr/docs/</a>. Les modifications faites ici sont écrasées.</sub>
