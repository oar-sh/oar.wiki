<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Agent-Tools-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Herramientas-de-agente-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Outils-d%E2%80%99agent-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%83%84%E3%83%BC%E3%83%AB-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%B7%A5%E5%85%B7-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%B7%A5%E5%85%B7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Every coding agent brings its own tools: reading files, running commands,
editing code. OAR adds a small set on top, so that an agent can do things only
the relay can do: [work with other sessions](https://github.com/oar-sh/oar/wiki/Agents-working-together), publish a [web preview](https://github.com/oar-sh/oar/wiki/Previews), and ask you
a [question](https://github.com/oar-sh/oar/wiki/Question-cards) you can answer with one tap.

You never call these tools yourself. You ask in plain words, and the agent
picks the tool. This section is for knowing what an agent *can* do, what it
needs your approval for, and what exactly it sends and gets back.

<a id="the-tools"></a>

## The tools

| Tool | What an agent does with it | Page |
|---|---|---|
| `relay_tool` | Lists, reads, prompts, starts, stops and watches other sessions, on this relay or on a paired one. One tool, 31 actions. | [relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool) |
| `preview` | Publishes a local dev server or a folder on a public link, lists its conversation's previews and closes them. | [preview](https://github.com/oar-sh/oar/wiki/preview) |
| `ask_user` | Asks you a question as a card with buttons and waits for the answer. | [ask_user](https://github.com/oar-sh/oar/wiki/ask_user) |

- **[relay_tool](https://github.com/oar-sh/oar/wiki/relay_tool)**: The relay_tool agent tool — work with sessions on this relay and on paired relays. All 31 actions, their parameters and results, permissions, limits and errors.
- **[preview](https://github.com/oar-sh/oar/wiki/preview)**: The preview agent tool — publish a local dev server or a folder on a public link. Actions, parameters, results, setup and limits.
- **[ask_user](https://github.com/oar-sh/oar/wiki/ask_user)**: How agents ask you a question as a card with buttons — OAR's ask_user tool and the providers' own question tools, with parameters per provider.

<a id="asking"></a>

## What you can ask for

Some requests and the tool an agent would reach for:

| You write | The agent uses |
|---|---|
| "Start three sessions that each review one of these folders, then sum up what they found." | `relay_tool`: `create_session`, `wait`, `read_session` |
| "Ask the session on @build-box whether the deploy went through." | `relay_tool`: `list_sessions`, `send` |
| "Watch those sessions and tell me when one asks a question or fails." | `relay_tool`: `subscribe` |
| "How much of my Claude plan is left on this relay?" | `relay_tool`: `usage` |
| "Start the dev server and give me a link I can open on my phone." | `preview`: `create` |
| "Before you change the schema, check with me." | `ask_user` |

<a id="by-provider"></a>

## By provider

What a tool does is the same for every provider. What differs is whether a
provider's agents get the tool, and the name they see it under.

| Provider | `relay_tool` | `preview` | Question cards |
|---|---|---|---|
| Claude | yes, as `mcp__relay__relay_tool` | yes, as `mcp__relay__preview` | Claude's own `AskUserQuestion`, shown by OAR as a card |
| Claude API <kbd>Added in 0.9.18</kbd> | yes, as `mcp__relay__relay_tool` | yes, as `mcp__relay__preview` | Claude's own `AskUserQuestion`, shown by OAR as a card |
| DeepSeek <kbd>Added in 0.9.17</kbd> | yes, as `mcp__relay__relay_tool` | yes, as `mcp__relay__preview` | Claude Code's `AskUserQuestion`, shown by OAR as a card |
| GitHub Copilot and OpenAI | yes, as `relay_tool` | no tool: the agent is told how to call the relay's preview API instead | OAR's `ask_user` |
| Cursor | yes, as `relay_tool` | yes, as `preview` | OAR's `ask_user` |
| Grok | yes, through OAR's MCP server (`oar`) | yes, through OAR's MCP server (`oar`) | none |
| Claude Cloud | no | no | Claude's own `AskUserQuestion`, shown by OAR as a card |

> [!NOTE]
> **Why the names differ**
>
> Providers that take tools over the Model Context Protocol (MCP) put the
> server's name in front of the tool's name. Claude's, Claude API's and DeepSeek's agents get
> OAR's tools from a server called `relay`, so `preview` appears as `mcp__relay__preview`.
> Grok gets them from a server called `oar`, and prefixes the name in its own
> way. It is the same tool in every case.

**Claude API** and **DeepSeek** chats run Claude Code on the relay host, so
their agents get the tools exactly as a Claude chat's do. See
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API) and [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek).

**Claude Cloud** sessions run in a sandbox at Anthropic, not on your machine.
The relay's tools do not reach into it: a cloud session has no `relay_tool`
and no `preview`. Agents in other sessions can still start, read, prompt and
stop a cloud session with `relay_tool`.

**Grok** gets the tools from a small MCP server that OAR attaches to the
agent; the Grok CLI names them `oar__relay_tool` and `oar__preview`. Setting the [environment variable](https://github.com/oar-sh/oar/wiki/Environment-variables)
`OAR_MCP_SERVER=0` for the relay switches that server off; Grok's agents then
have no `relay_tool`, and are told how to call the preview API instead of
having a `preview` tool. Before 0.9.28 Copilot's Extension engine used the
same server.

<a id="availability"></a>

## When a tool is there

| Tool | Agents have it when |
|---|---|
| `relay_tool` | at least one relay is paired, or **Settings → Relays → Agent sessions → Agents may start and use sessions on this relay** is on. With neither, the tool is not offered at all. |
| `preview` | always, on the providers that have it. Whether it can publish depends on the preview lane, which is off until you [set it up](https://github.com/oar-sh/oar/wiki/preview#setup); with the lane off the tool answers with the reason. |
| `ask_user` | always, on the providers that have it. |

A session finds out whether it gets `relay_tool` when its agent process
starts. After you pair the first relay or switch agent sessions on, a
conversation that was already running may not have the tool until its agent
has started again. <kbd>Added in 0.9.18</kbd> The same goes for the tool's new name: a
session that was running when you updated to 0.9.18 may still have it as
`remote_relay`; see [The name](https://github.com/oar-sh/oar/wiki/relay_tool#name).

<a id="control"></a>

## What you stay in control of

- **Nothing is on by default that reaches beyond the conversation.** Agent
  sessions are off until you switch them on, a [paired relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#unlock) is locked in each
  conversation until you mention it, and the preview lane is off until you
  configure it.
- **Approval cards.** The first session an agent starts in a conversation, the
  first time it watches sessions on a relay, and every write action in the *ask*
  and *plan* [relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes) ask you first, on a [question card](https://github.com/oar-sh/oar/wiki/Question-cards#approvals).
- **The tools never give an agent a token.** Calls to another relay go through
  your own relay, which holds that relay's token. This is not a sandbox: an
  agent runs as the relay's user and could read the config file and the
  database from disk. See
  [What OAR exposes](https://github.com/oar-sh/oar/wiki/What-OAR-exposes%2C-and-what-it-does-not#secrets).
- **Preview links are public.** Anyone who has a preview link can open it
  without signing in. The agent is told to say so when it gives you one. An
  agent lists and closes only its own conversation's previews <kbd>Added in 0.9.14</kbd>;
  **Settings → Previews** shows and closes all of them.

The details are on each tool's page:
[relay_tool → Permissions and approvals](https://github.com/oar-sh/oar/wiki/relay_tool#permissions)
and [preview → Limits](https://github.com/oar-sh/oar/wiki/preview#limits).

<a id="not-tools"></a>

## Not tools

A few things agents do in OAR work without a tool of OAR's:

- **Pictures, video and audio in a reply.** Agents are told they can embed a
  media file by its absolute path; the relay [shows it inline](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas). That is an
  instruction in the prompt, not a tool. Agents in Claude Cloud do not get it.
- **`/preview` in the composer.** You can publish, list and close previews
  yourself by typing `/preview` ([composer](https://github.com/oar-sh/oar/wiki/The-composer#slash)). That costs no agent turn and works with every
  provider.
- **The plan board.** When an agent finishes planning, OAR shows a **Plan
  ready** [board](https://github.com/oar-sh/oar/wiki/The-plan-board). On Claude and DeepSeek this comes from Claude Code's own plan tool, which
  OAR picks up.

<details>
<summary>In the source</summary>

For contributors and the curious: where these tools live in the
[OAR repository](https://github.com/oar-sh/oar). Each tool is defined once,
provider-neutral, under `shared/`, and attached to every provider by a small
adapter.

| File | What is in it |
|---|---|
| [shared/remote-relay-contract.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/remote-relay-contract.mjs) | `relay_tool`: description, parameters, actions, permissions, limits, error codes, input check |
| [shared/remote-relay-tool-core.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/remote-relay-tool-core.mjs) | `relay_tool`: the call every provider's adapter makes, and when the tool is offered |
| [server/services/remote-relay-dispatcher.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/remote-relay-dispatcher.mjs) | `relay_tool`: what each action does, the checks before it, waiting for a reply |
| [server/services/pipeline-tool.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/pipeline-tool.mjs) | <kbd>Added in 0.9.45</kbd> `relay_tool`: the pipeline actions, their grants and checks |
| [shared/relay-events.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/relay-events.mjs) | Event subscriptions: event types, limits, the text of an event message |
| [server/services/relay-event-service.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/relay-event-service.mjs) | Event subscriptions: storing them and delivering events |
| [shared/preview-tool-core.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/preview-tool-core.mjs) | `preview`: description, parameters, input check, the call |
| [server/services/preview-registry-service.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/services/preview-registry-service.mjs) | `preview`: the previews themselves and their limits |
| [shared/ask-user-bridge.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/shared/ask-user-bridge.mjs) | Question cards: from the agent's question to the card and back |
| [server/claude-worker/claude-sdk-adapter.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/claude-worker/claude-sdk-adapter.mjs) | Claude, Claude API and DeepSeek: the `relay` MCP server and the `AskUserQuestion` bridge |
| [server/cursor-worker/cursor-turn-runner.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/cursor-worker/cursor-turn-runner.mjs) | Cursor: `relay_tool`, `preview` and `ask_user` as custom tools |
| [server/copilot-worker/copilot-sdk-session-process.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/copilot-worker/copilot-sdk-session-process.mjs) | GitHub Copilot and OpenAI: `relay_tool` and `ask_user` as session tools |
| [server/mcp/oar-mcp-server.mjs](https://github.com/oar-sh/oar/blob/v0.9.48/server/mcp/oar-mcp-server.mjs) | The `oar` MCP server for Grok |
| [server/relay-tools.md](https://github.com/oar-sh/oar/blob/v0.9.48/server/relay-tools.md) | The standing instructions the Copilot worker gets about these tools |

</details>

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/agent-tools/">oar.sh/docs/reference/agent-tools/</a>. Changes made here are overwritten.</sub>
