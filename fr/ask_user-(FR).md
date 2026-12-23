<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/ask_user) · [Deutsch](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/ask_user-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Quand un agent a besoin d’une décision de votre part, il la demande avec une [**carte de question**](https://github.com/oar-sh/oar/wiki/Cartes-de-question-%28FR%29) : la
question, un bouton par choix, et de la place pour une réponse en texte libre.
Vous répondez d’un seul appui, depuis n’importe quel appareil, et l’agent
continue avec votre réponse.

Derrière la carte se trouve un outil que l’agent appelle. Lequel dépend du
fournisseur : certains apportent leur propre outil de question, dont OAR fait
une carte ; pour les autres, OAR en fournit un appelé `ask_user`. C’est le seul
outil d’agent pour lequel les fournisseurs diffèrent par plus que le nom.

<a id="what-you-see"></a>

## Ce que vous voyez

- Une carte dans la conversation avec la question et ses choix. Un choix
  répond d’un seul clic.
- Une question qui accepte plusieurs réponses affiche des cases à cocher et un
  seul bouton **Reply with selection** (Répondre avec la sélection). La réponse
  liste chaque choix coché, plus tout ce que vous avez tapé.
- Une demande de plusieurs valeurs à la fois s’affiche sous forme de formulaire,
  avec un champ par valeur.
- Une [notification push](https://github.com/oar-sh/oar/wiki/Notifications-push-%28FR%29), si vous les avez activées pour les questions.
- Le turn attend tant que la carte est ouverte. Un turn qui attend sur une carte
  n’est jamais [considéré comme bloqué](https://github.com/oar-sh/oar/wiki/Les-turns-et-la-queue-%28FR%29#stuck).

<a id="by-provider"></a>

## Par fournisseur

| Fournisseur | L’outil derrière la carte | Plusieurs réponses | Plusieurs questions en un appel |
|---|---|---|---|
| Claude, Claude Cloud | le propre `AskUserQuestion` de Claude | oui | oui, une carte après l’autre |
| DeepSeek <kbd>Ajouté en 0.9.17</kbd> | le `AskUserQuestion` de Claude Code, comme sur Claude | oui | oui, une carte après l’autre |
| GitHub Copilot et OpenAI | le `ask_user` d’OAR, à la place de l’outil intégré | oui, avec `multi_select` <kbd>Ajouté en 0.9.3</kbd>, ou quand la question dit « select all that apply » | non |
| Cursor | le `ask_user` d’OAR | oui, avec `multiSelect` | oui, de 1 à 4, une carte après l’autre |
| Grok | aucun | | |

**Grok n’a pas de cartes de question.** Son protocole d’agent n’a aucun moyen
d’interroger l’utilisateur : un agent Grok ne peut donc poser sa question que
dans le texte de sa réponse, puis attendre votre message suivant.

Sur Copilot, chaque carte qui a deux choix ou plus a aussi un
interrupteur **Select several** (Sélectionner plusieurs) : vous pouvez ainsi
donner plus d’une réponse même quand l’agent ne l’a pas demandé.

<a id="timeout"></a>

## Combien de temps une carte attend

Une carte attend une réponse pendant 8 heures. Avant 0.9.28, une carte du
moteur d’extension de Copilot attendait 2 heures. Ensuite, l’agent est informé que personne n’a répondu et
continue selon le [mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#agent-tools) de la conversation.

<a id="guidance"></a>

## Ce qu’on dit aux agents

- De poser la question via l’outil de question, jamais en texte brut dans une
  réponse. Une question en texte brut n’affiche aucun bouton et termine le turn.
- De donner une courte liste de choix, et de ne s’en passer que lorsque la
  réponse doit être en texte libre.
- De demander même en *autopilot* ([mode du relais](https://github.com/oar-sh/oar/wiki/Modes-du-relais-%28FR%29#modes)) quand votre avis est vraiment nécessaire.

<a id="parameters"></a>

## Paramètres

<a id="copilot"></a>

### Le `ask_user` d’OAR sur Copilot

| Paramètre | Type | |
|---|---|---|
| `question` | texte, obligatoire | la question |
| `choices` | liste de textes | un bouton par choix ; le relais garde les 8 premiers et abandonne le reste |
| `multi_select` | true \| false | vous pouvez en choisir plusieurs ; la réponse liste chaque choix, séparés par `, ` |

```json
{
  "question": "Which database should the new service use?",
  "choices": ["PostgreSQL", "SQLite", "Keep the current one"]
}
```

L’agent reçoit en retour `User selected: PostgreSQL`, ou `User responded: …`
pour une réponse en texte libre.

<a id="cursor"></a>

### Le `ask_user` d’OAR sur Cursor

| Paramètre | Type | |
|---|---|---|
| `questions` | liste de 1 à 4 questions, obligatoire | |
| `questions[].question` | texte, obligatoire | la question |
| `questions[].header` | texte | un court libellé au-dessus de la question |
| `questions[].options` | liste de 2 à 6, obligatoire | chacune avec un `label` (obligatoire) et une `description` |
| `questions[].multiSelect` | true \| false, false par défaut | vous pouvez en choisir plusieurs |

```json
{
  "questions": [
    {
      "header": "Database",
      "question": "Which database should the new service use?",
      "options": [
        { "label": "PostgreSQL", "description": "What the other services use" },
        { "label": "SQLite", "description": "No server to run" }
      ]
    }
  ]
}
```

Vous pouvez toujours répondre en texte libre au lieu de choisir une option.
L’agent reçoit chaque question avec sa réponse.

<a id="own-tools"></a>

### Les propres outils des fournisseurs

Le `AskUserQuestion` de Claude (également utilisé par les chats DeepSeek, qui
font tourner Claude Code) et le `ask_user` intégré de Copilot appartiennent à ces fournisseurs ; c’est à eux d’en définir les paramètres, qui peuvent changer avec une
mise à jour du fournisseur. OAR prend la question telle que le fournisseur la
transmet, affiche la carte et renvoie votre réponse sous la forme qu’attend le
fournisseur.

<a id="other-sessions"></a>

## Questions venant d’autres sessions

Une carte de question peut aussi recevoir la réponse d’un autre agent, quand vous laissez [des agents
travailler avec d’autres sessions](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29) : l’action
[`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool-%28FR%29#answer-question) de `relay_tool`.
Les agents ont pour consigne de vous demander d’abord, sauf si vous leur avez
dit de décider. Les propres
[cartes d’approbation](https://github.com/oar-sh/oar/wiki/Sessions-d%E2%80%99agent-%28FR%29#approval) d’un relais (pour démarrer des sessions, pour [les surveiller](https://github.com/oar-sh/oar/wiki/Sessions-surveill%C3%A9es-%28FR%29#approval), et les approbations *ask* et *plan*)
ne peuvent recevoir de réponse que de vous.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/reference/agent-tools/ask-user/">oar.sh/fr/docs/reference/agent-tools/ask-user/</a>. Les modifications faites ici sont écrasées.</sub>
