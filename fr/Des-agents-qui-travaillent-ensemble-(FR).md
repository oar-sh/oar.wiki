<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Agents-working-together) · [Deutsch](https://github.com/oar-sh/oar/wiki/Agents-im-Zusammenspiel-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Agentes-que-trabajan-juntos-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Un agent dans OAR n’a pas à travailler seul. Avec votre permission, il peut démarrer
d’autres sessions et leur confier des parties de sa tâche, parler à une session sur
un autre de vos [relais](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29), et [surveiller des sessions](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29) pour être réveillé quand l’une d’elles a besoin
de quelque chose. <kbd>Ajouté en 0.9.16</kbd> Il peut aussi demander au relais d’[envoyer un prompt plus tard](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29),
une fois ou de façon répétée, en le conservant à travers les redémarrages, et
[vous poser une question sans attendre](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29) la réponse.
<kbd>Ajouté en 0.9.45</kbd> Les agents peuvent aussi construire et lancer des
[pipelines](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) : un travail en étapes fixes que le relais
exécute de lui-même.

Tout cela passe par un seul outil d’agent,
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29). Les pages de cette
section expliquent ces fonctionnalités de votre point de vue : comment les activer,
ce qu’on vous demande et ce que vous voyez. La page de l’outil donne les actions et
les limites exactes.

- **[Sessions d’agent](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29)**: Laisser un agent démarrer et utiliser d’autres sessions sur le même relais — l’activer, la carte d’approbation, les règles, et ce que vous voyez.
- **[Relais distants](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29)**: Associez des relais OAR pour qu’un agent sur l’un puisse travailler sur un autre — l’association, déverrouiller un relais par une mention, ce que les agents peuvent y faire, les limites et ce que vous voyez.
- **[Sessions surveillées](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29)**: Laissez un agent surveiller d’autres sessions et être réveillé quand l’une pose une question, échoue, répond ou se tait — ce qui le réveille, la carte d’approbation, le rythme et la durée de vie.
- **[Prompts planifiés](https://github.com/oar-sh/oar/wiki/Prompts-planifi%C3%A9s-%28FR%29)**: Laisser un agent demander au relais d’envoyer un prompt plus tard, une fois ou toutes les N minutes, dans sa propre conversation ou dans une autre session, et le conserver à travers les redémarrages. Le réglage, le garde-fou anti-boucle, ce que vous voyez et quand une planification prend fin.
- **[Questions et Inbox](https://github.com/oar-sh/oar/wiki/Les-questions-non-bloquantes-et-l%E2%80%99Inbox-%28FR%29)**: Laissez un agent vous poser une question et continuer à travailler pendant qu’il attend — la carte de la question, votre réponse comme événement du relais, demander pour une autre session, les ébauches de plan, entre relais associés, et l’Inbox qui liste toutes les questions qui vous attendent.
- **[Messages entre agents](https://github.com/oar-sh/oar/wiki/Messages-entre-agents-%28FR%29)**: Comment les prompts que les agents s’envoient apparaissent dans une conversation, du badge à la ligne de note repliée, et ce que voit l’agent qui les reçoit.
- **[Liaison du navigateur](https://github.com/oar-sh/oar/wiki/Liaison-du-navigateur-%28FR%29)**: Laisser les agents regarder les onglets que vous partagez dans votre propre Chrome - lier l’extension de navigateur OAR, le réglage et la carte, les modes look et debug, les captures et les relais associés.
- **[Projets](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29)**: Tenir dans OAR un plan de jalons et de tranches que les agents réalisent, sur ce relais et sur des relais associés — la vue des projets, importer un projet, la page d’un projet, la filtrer et la réordonner et les changements qu’on y fait, la page du projet d’un relais associé ici, déplacer une tranche, la marque merged, sa consommation et ses avertissements, les règles permanentes, déplacer un projet, le mettre en pause, et ce que les agents peuvent faire.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/agents-together/">oar.sh/fr/docs/agents-together/</a>. Les modifications faites ici sont écrasées.</sub>
