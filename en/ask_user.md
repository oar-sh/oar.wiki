<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/ask_user-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/ask_user-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/ask_user-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/ask_user-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/ask_user-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

When an agent needs a decision from you, it asks with a [**question card**](https://github.com/oar-sh/oar/wiki/Question-cards): the
question, a button per choice, and room for a free-text answer. You answer
with one tap, from any device, and the agent continues with your answer.

Behind the card is a tool the agent calls. Which tool depends on the
provider: some bring their own question tool, which OAR turns into a card;
for the others OAR supplies one called `ask_user`. This is the one agent tool
where the providers differ in more than the name.

<a id="what-you-see"></a>

## What you see

- A card in the conversation with the question and its choices. A choice
  answers with one click.
- A question that allows several answers shows checkmarks and one **Reply with
  selection** button. The reply lists every ticked choice, plus anything you
  typed.
- A request for several values at once shows as a form with one field each.
- A [push notification](https://github.com/oar-sh/oar/wiki/Push-notifications), if you have switched them on for questions.
- The turn waits while the card is open. A turn that waits on a card is never
  [treated as stuck](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).

<a id="by-provider"></a>

## By provider

| Provider | The tool behind the card | Several answers | Several questions in one call |
|---|---|---|---|
| Claude, Claude Cloud | Claude's own `AskUserQuestion` | yes | yes, one card after another |
| DeepSeek <kbd>Added in 0.9.17</kbd> | Claude Code's `AskUserQuestion`, as on Claude | yes | yes, one card after another |
| GitHub Copilot and OpenAI | OAR's `ask_user`, in place of the built-in one | yes, with `multi_select` <kbd>Added in 0.9.3</kbd>, or when the question says "select all that apply" | no |
| Cursor | OAR's `ask_user` | yes, with `multiSelect` | yes, 1 to 4, one card after another |
| Grok | none | | |

**Grok has no question cards.** Its agent protocol has no way to ask the
user, so a Grok agent can only ask in its reply text and wait for your next
message.

On Copilot, every card with two or more choices also has a
**Select several** switch, so you can give more than one answer even when the
agent did not ask for that.

<a id="timeout"></a>

## How long a card waits

A card waits 8 hours for an answer. Before 0.9.28, a card of Copilot's
Extension engine waited 2 hours. After that the agent is told that nobody answered and continues according to
the conversation's [relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes#agent-tools).

<a id="guidance"></a>

## What agents are told

- To ask through the question tool, never as plain text in a reply. A question
  in plain text shows no buttons and ends the turn.
- To give a short list of choices, and to leave them out only when the answer
  has to be free text.
- To ask even in *autopilot* ([relay mode](https://github.com/oar-sh/oar/wiki/Relay-modes#modes)) when your input is truly needed.

<a id="parameters"></a>

## Parameters

<a id="copilot"></a>

### OAR's `ask_user` on Copilot

| Parameter | Type | |
|---|---|---|
| `question` | text, required | the question |
| `choices` | list of texts | a button per choice; the relay keeps the first 8 and drops the rest |
| `multi_select` | true \| false | you may pick several; the answer lists every pick, separated by `, ` |

```json
{
  "question": "Which database should the new service use?",
  "choices": ["PostgreSQL", "SQLite", "Keep the current one"]
}
```

The agent gets back `User selected: PostgreSQL`, or `User responded: …` for a
free-text answer.

<a id="cursor"></a>

### OAR's `ask_user` on Cursor

| Parameter | Type | |
|---|---|---|
| `questions` | list of 1 to 4 questions, required | |
| `questions[].question` | text, required | the question |
| `questions[].header` | text | a short label above the question |
| `questions[].options` | list of 2 to 6, required | each with a `label` (required) and a `description` |
| `questions[].multiSelect` | true \| false, default false | you may pick several |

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

You can always answer in free text instead of picking an option. The agent
gets each question back with its answer.

<a id="own-tools"></a>

### The providers' own tools

Claude's `AskUserQuestion` (also used by DeepSeek chats, which run Claude
Code) and Copilot's built-in `ask_user` belong to those providers; their parameters are theirs to define and can change with a
provider update. OAR takes the question as the provider hands it over, shows
the card, and returns your answer in the form the provider expects.

<a id="other-sessions"></a>

## Questions from other sessions

A question card can also be answered by another agent, when you let [agents
work with other sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions): `relay_tool`'s
[`answer_question`](https://github.com/oar-sh/oar/wiki/relay_tool#answer-question).
Agents are told to ask you first unless you told them to decide. A relay's own
[approval cards](https://github.com/oar-sh/oar/wiki/Agent-sessions#approval) (for starting sessions, for [watching them](https://github.com/oar-sh/oar/wiki/Watching-sessions#approval), and the *ask* and *plan*
approvals) can only be answered by you.

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/agent-tools/ask-user/">oar.sh/docs/reference/agent-tools/ask-user/</a>. Changes made here are overwritten.</sub>
