<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Open-Agent-Relay-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

# Open Agent Relay

**Row your coding agents from anywhere.**

A self-hosted web relay that lets you drive the coding agents running on your machine from any browser — phone, tablet, or a second computer.

**macOS / Linux**

```sh
curl -fsSL oar.sh/install | sh
```

**Windows**

```powershell
irm oar.sh/install.ps1 | iex
```

<a href="https://oar.sh/install">Read the script</a> before you run it. Linux and macOS need no Node.js — the installer brings its own when yours is missing or too old. Windows needs Node.js 22.13 or newer.

The package is on npm: <a href="https://www.npmjs.com/package/@oar-sh/oar">@oar-sh/oar</a>.

<a href="https://github.com/oar-sh/oar">View on GitHub</a> · <a href="#quickstart">Quickstart</a> · <a href="#changelog">What's new · 0.9.47</a>

<p><a href="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-run.light.png?v=0.9.47" alt="OAR's Pipelines view: the Demo Shop release check caught half-way. Build and release notes are done, the unit, API and browser test suites run side by side, and the review gate asks “Ship Demo Shop 1.4.0?” with Ship it and Hold"></picture></a><br><sub>Pipelines — scripts, agents and your own yes, drawn as one run you can watch.</sub></p>

self-hosted · your machine, your keys · MIT · no telemetry in the relay

<a id="changelog"></a>

## What's new

<a href="https://oar.sh/changelog/#v0-9-47">0.9.47</a> 2026-12-24

Agents prompt sessions only through relay_tool, with its loop guard, limits and cards, and change only their own sessions. Telegram bots get a link mode, Agent decides, and agents a way to write to you there; replies arrive formatted. The pipeline editor arranges a pipeline in columns with its lines clear of the cards, and a failed step can be skipped instead of holding the run.

<a href="https://oar.sh/changelog/#v0-9-47">0.9.47 →</a> <a href="https://oar.sh/changelog/">All releases</a>

**Works with**

- <a href="https://github.com/oar-sh/oar/wiki/GitHub-Copilot">GitHub Copilot</a>
- <a href="https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image">OpenAI</a>
- <a href="https://github.com/oar-sh/oar/wiki/Claude">Claude</a>
- <a href="https://github.com/oar-sh/oar/wiki/Cursor">Cursor</a>
- <a href="https://github.com/oar-sh/oar/wiki/Grok">Grok</a>
- <a href="https://github.com/oar-sh/oar/wiki/DeepSeek">DeepSeek</a>

Not affiliated with or endorsed by these companies. Names and marks belong to their owners.

<a id="features"></a>

## What you get

- <strong>Installable PWA</strong>: Add it to your home screen; it feels like an app, because it is one.
- <strong>Steer mid-turn</strong>: Send while the agent works — your message joins the running turn.
- <strong>Background agents</strong>: Run agents in parallel and watch them work from the panel.
- <strong>Question cards</strong>: Agents ask mid-turn; pick one answer or several, from the couch.
- <strong>Drafts that follow you</strong>: Start a message on your laptop, finish it on your phone.
- <strong>Files &amp; previews</strong>: Browse the workspace and preview files without leaving the chat.
- <strong>Preview lanes</strong>: Publish a dev server on a public URL straight from a conversation.
- <strong>Push notifications</strong>: Know when a turn finishes or an agent needs you.
- <strong>Folders, too</strong>: Create, rename and delete files and folders in the file browser — on a phone with a long press.
- <strong>Back to the latest</strong>: Scrolled up? A ⌄ button counts what arrived meanwhile and takes you back to the end.
- <strong>Room to read</strong>: Mode, model and effort sit behind one ⚙ label above the message box, header buttons move into ︙ when space runs out, and a pinch zooms the whole app.
- <strong>Back means back</strong>: Back and forward walk through the sessions you opened; back closes an open menu or dialog first.
- <strong>Archive with care</strong>: Archiving a session whose process is still running asks you first.
- <strong>Settings from the start</strong>: Open Settings before the first chat exists, and switch on a provider on a fresh install.
- <strong>Your retention</strong>: Choose how long sub-agent tool output is kept: a week, up to 90 days, or for good.
- <strong>Media gallery</strong>: Every picture of every session in one grid and their files in a list, or one session's in its 🧠 dialog.
- <strong>Pictures from agents</strong>: Agents start image chats and get the files back; each reply says what it cost, under a daily cap.
- <strong>Plans, checked by agents</strong>: An agent can ask what each provider’s plan has left — here or on a paired relay — before it starts costly work.

<a id="in-use"></a>

## Real work, from wherever you are

These are staged from OAR's own history — a Cloudflare mail server and a multiplayer game, driven from a browser. Read the agent's thinking, answer its questions, and steer mid-turn.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-import-draft.png?v=0.9.47"><img src="https://oar.sh/assets/shots/project-import-draft.light.png?v=0.9.47" alt="OAR's Projects page: an imported project, Demo Shop, waits as a draft with Confirm and Discard; its milestones Catalog, Checkout and Launch, two slices already implemented, and the import session still working"></picture></a><br><sub>Import a project — an existing folder and its git history become a draft you confirm.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/settings-tools.png?v=0.9.47"><img src="https://oar.sh/assets/shots/settings-tools.light.png?v=0.9.47" alt="OAR Settings on the Tools tab: OAR's tools and the built-in tool kinds Shell, Edit files, Read files, Web, Sub-agents and Skills, each with a Global column and one column per provider, Shell switched off for DeepSeek, and Set all sessions to default below"></picture></a><br><sub>Choose the tools — what new sessions may use, for all providers or for one.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.47" alt="OAR's pipeline editor on the Scripts tab: a pipeline's two scripts with the steps that use them, and a Python script open in the coloured editor with History, a note and Save script"></picture></a><br><sub>Scripts in the pipeline — kept with it, each with its own history.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-mobile.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-mobile.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-mobile.light.png?v=0.9.47" alt="OAR on a phone: an agent reports that three subagents shipped a dependency-free SMTP client with 1,105 tests green, and the reply reads &quot;tested and works&quot;" width="300"></picture></a><br><sub>On a phone — three agents shipped an SMTP client while you were away.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-steering.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-steering.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-steering.light.png?v=0.9.47" alt="OAR steering a live turn: an earlier follow-up marked as steered mid-turn and handled together with the reply, a new request running with its Stop button, and a drafted message waiting on the Steer button"></picture></a><br><sub>Steer mid-turn — your next thought joins the work already running.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-multi-select.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-multi-select.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-multi-select.light.png?v=0.9.47" alt="OAR multi-select question card: the agent asks which mailbox events should send a web push, three of four choices are ticked, Select several is on, and Reply with selection sends them together"></picture></a><br><sub>Some questions have more than one answer — tick them all, reply once.</sub></td></tr>
</table>

<a id="agents"></a>

## One turn, a whole crew

Agents can split work across subagents that run in parallel — and OAR keeps every one of them on screen: the model it runs on, the command it is running right now, live token counters, elapsed time, and a Stop button that works from your phone.

- Background tasks keep running while you read, steer, or walk away.
- Each subagent is trackable and cancellable on its own.
- Works with Claude's and Copilot's task systems out of the box — background agents and detached shells alike.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/cfmail-agents.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/cfmail-agents.png?v=0.9.47"><img src="https://oar.sh/assets/shots/cfmail-agents.light.png?v=0.9.47" alt="OAR showing a Claude session with three background subagents running in parallel on the SMTP client, the API and send path, and the settings UI — each with live token counts, elapsed time, and Stop buttons"></picture></a><br><sub>Three agents splitting one job — live token counters, and a Stop button each.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pingcf-copilot-background.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pingcf-copilot-background.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pingcf-copilot-background.light.png?v=0.9.47" alt="OAR running Copilot background tasks: two background agents on GPT-5.6-sol and Haiku 4.5 and a watched Bash shell, each with its live command, token count, elapsed time and Stop button, under a background continuation reply"></picture></a><br><sub>The same crew on Copilot — background agents and shells, each with its model and a Stop.</sub></td></tr>
</table>

<a id="watching"></a>

## Agents that watch agents

An agent can subscribe to other sessions — on the same relay or on a paired one — and is woken when something happens there: a question waiting for an answer, an error, a reply, a background task that finished, a session that went quiet. No polling: OAR writes a short note into the watcher's conversation, and the agent takes it from there.

- Subscriptions only notify. An event approves nothing and answers nothing; the agent can do exactly what it could before.
- You approve the first subscription of a conversation on a card. The header then shows <em>watching N sessions</em> (<em>👁 N</em> on a phone), with an Unsubscribe for each.
- Across paired relays too: each event names its relay, and what happened while the link was down arrives as one replayed row.
- A burst of events is one message, and a busy hour becomes a digest — questions and errors still get through at once.
- When agents talk to each other, the note and the reply fold into one row, and every sub-agent's full record is one click away.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-watching.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-watching.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-watching.light.png?v=0.9.47" alt="OAR: a release session watching two other sessions — a finished reply arrives as a compact relay-event row, the “watching 2 sessions” list is open with Unsubscribe, and the agent&#x27;s request to also watch a session on a paired relay waits on an Allow / Deny card"></picture></a><br><sub>A session watching two others: their events arrive as compact rows, and a new subscription waits for your Allow.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/pagewright-exchange.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pagewright-exchange.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pagewright-exchange.light.png?v=0.9.47" alt="OAR: a reply listing the two sub-agents it ran, with model, tokens and run time, and below it a prompt from an agent on a paired relay and the reply to it, folded into one row: “note from ci-box · Nightly benchmark · replied”"></picture></a><br><sub>Sub-agents report back as rows that open to their full record; a note from another relay's agent and its reply fold into one line.</sub></td></tr>
</table>

<a id="pictures"></a>

## Every picture, made and kept

An agent can now make pictures: it starts an OpenAI Image chat, asks for the size, quality and count it needs, and gets the files back to use in the project. You watch the picture come in that chat, a timer and two previews before the result. Everything a session produced or received, uploads, screenshots in replies and generated images, collects in one gallery.

- <em>🖼️ Media</em> in the ︙ menu shows the pictures of every session, with filters and search; each session's 🧠 dialog has its own Media tab.
- Tap a picture to swipe through all of them, jump to the message it came from, or copy its path.
- Custom sizes, up to four pictures per message, format, background and presets, from you and from agents alike.
- Every image reply says what it cost, and a daily cap, USD 5 unless you change it, stops image turns until you allow more for the day.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/media-view.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/media-view.png?v=0.9.47"><img src="https://oar.sh/assets/shots/media-view.light.png?v=0.9.47" alt="OAR&#x27;s Media view of a relay: filter chips All, Mine, Agent and Generated, provider and session selects, a search field, and a grid of pictures from several sessions under a month header, each tile with a badge for who it came from"></picture></a><br><sub>Every session&#x27;s pictures in one grid: uploads, screenshots in replies and generated images, with filters and search.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/image-turn.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/image-turn.png?v=0.9.47"><img src="https://oar.sh/assets/shots/image-turn.light.png?v=0.9.47" alt="OAR: an OpenAI Image chat started by an agent, marked via agent in its header, with two generated hero illustrations and the reply line naming the size, the model and what the turn cost"></picture></a><br><sub>An agent asked an image chat for two hero pictures; the reply names the size, the model and the cost.</sub></td></tr>
</table>

<a id="runtimes"></a>

## One relay, eight runtimes

Pick the runtime per conversation. One queue, one history, one UI.

- <strong>GitHub Copilot</strong>: Steering and background agents; its CLI installs from Settings
- <strong>Claude</strong>: Agent SDK with steering and thinking control
- <strong>Claude API</strong>: Claude on a Console API key, with an optional monthly cap
- <strong>Claude Cloud</strong>: Experimental: Claude Code in a sandbox at Anthropic, on a GitHub repo
- <strong>Cursor</strong>: Agent with pinned subagent models
- <strong>Grok</strong>: Via the ACP protocol
- <strong>OpenAI</strong>: Bring your own key, images included, for agents too
- <strong>DeepSeek</strong>: Claude Code thinking with DeepSeek’s models, on your own key

<p><a href="https://oar.sh/assets/shots/deepseek-websearch.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/deepseek-websearch.png?v=0.9.47"><img src="https://oar.sh/assets/shots/deepseek-websearch.light.png?v=0.9.47" alt="OAR desktop view of a DeepSeek chat on deepseek-flash in Agent mode: the prompt asks for today’s top news about DeepSeek with sources; the reply gives three short bullet points and six links to DeepSeek’s API docs, and its tool activity lists three WebSearch calls, one of them in Chinese"></picture></a><br><sub>DeepSeek, too: Claude Code on DeepSeek’s API, here with deepseek-flash. Three web searches, one of them in Chinese, and an answer with its sources.</sub></p>

<a id="usage"></a>

## Know what your plan has left

OAR tracks plan usage per provider and puts all of it in one modal. Open “Check Usage” mid-turn and you can see whether an evening of agent-running still fits your plan — before the provider cuts you off, and from the same browser tab you steer the agents in.

- Claude subscriptions: the weekly limits, and what the session cost per model.
- Copilot: the monthly AI-credit allowance plus the SDK worker’s per-turn detail — AI credits, tokens, model calls.
- DeepSeek: the balance, an optional monthly budget, the estimated spend per day and per model, and the web searches counted.
- Claude API: the estimated spend of today and this month per model, and an optional monthly cap as a bar.
- Cursor and Grok get cards of their own, fed by the same panel.
- Numbers come from the workers' own reporting and the providers' quota APIs, and update as you work.

<table>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-claude-mobile.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-claude-mobile.light.png?v=0.9.47" alt="OAR usage modal on a phone, Claude card on a Max plan: weekly limit at 41 percent, Weekly Fable at 23 percent, then the last 30 days as a daily chart of use at API prices stacked by model and as a split by model with each model’s amount and share" width="300"></picture></a><br><sub>Claude on Max, on the phone — 41% into the week, 23% into Weekly Fable, and the last 30 days at API prices, per day and per model.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-copilot-compact.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-copilot-compact.light.png?v=0.9.47" alt="OAR usage modal on a phone, GitHub Copilot card on a Pro+ plan: 2,418 of 3,900 AI credits used, unlimited chat and completions, then the last 30 days as a daily chart of tokens stacked by model and as a split by model with each model’s tokens and share" width="300"></picture></a><br><sub>Copilot on Pro+ — 2,418 of 3,900 AI credits used, and the last 30 days of tokens, per day and per model.</sub></td></tr>
<tr><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-deepseek.png?v=0.9.47"><img src="https://oar.sh/assets/shots/usage-deepseek.light.png?v=0.9.47" alt="OAR usage modal, DeepSeek card: $6.60 of a $25.00 starting balance used, $3.60 of a $10.00 monthly budget, a 30-day chart of daily spend for DeepSeek Flash and DeepSeek V4 Pro, the spend split into cache hits, cache misses and output, and the estimated spend by model with a Search row counting 6 searches"></picture></a><br><sub>DeepSeek — the balance against your starting balance, a monthly budget, spend per day and per model, and every web search counted.</sub></td><td width="50%" valign="top"><a href="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/context-window.png?v=0.9.47"><img src="https://oar.sh/assets/shots/context-window.light.png?v=0.9.47" alt="OAR context-usage modal: 318.4k tokens used of a 1M compaction window, broken down into system and tools, messages, free space and the auto-compact reserve, with the auto-compact window slider and toggles for thinking and thinking text"></picture></a><br><sub>The context window too — plus whether Claude thinks, and whether you read it.</sub></td></tr>
</table>

One caveat, plainly: this is not a billing statement. The quota figures come from the providers, but the session costs are client-side estimates OAR computes from token counts — read them as a gauge, not an invoice.

<a id="quickstart"></a>

## Quickstart

1. You need at least one provider CLI you already use (Copilot, Claude, Cursor, or Grok — or an OpenAI, DeepSeek or Claude Console API key). Linux and macOS need nothing else; Windows also needs <strong>Node.js ≥ 22.13</strong>.
2. Run the one-liner. On Linux and macOS it says what it will do and asks once. It uses your Node.js when that is new enough and otherwise downloads one for OAR alone, then installs <code>@oar-sh/oar</code> into your home directory — nothing needs root. The macOS path is not yet tested.
3. It writes the config, makes a relay token and shows it once — keep it in your password manager — starts the relay and prints the relay URL with a QR code: open it and you're in. Where systemd runs a user session, the relay is a service and is back after a reboot. On Windows the installer hands over to <code>oar setup</code>, which asks for access and port and shows the new token once; start the relay afterwards with <code>oar start</code>.
4. Optional, and off by default: LAN access so your phone connects directly — <code>oar setup</code> turns it on — and a tunnel for access from outside your network, set in the config and run with the <code>cloudflared</code> you install. From then on, <code>oar</code> alone opens a menu with start, stop, restart, status, URL and service.

Next: <a href="https://github.com/oar-sh/oar/wiki/First-run">First run</a> in the docs — signing in, opening the relay on your phone, and everything after that.

<a id="security"></a>

## Security, plainly

OAR runs on your hardware and binds to localhost by default. The relay token is generated locally, shown once and kept only as a hash; agents get tokens of their own that cannot answer your questions or change settings, and each browser holds a session you can sign out. Remote access is opt-in via a tunnel you control. Be clear-eyed about one thing: the agents you relay run with your user's permissions — OAR adds reach, not a sandbox.

<a id="faq"></a>

## Questions, answered

**Do I need a Copilot subscription?**<br>
No. Any one runtime is enough — OAR relays whichever agents you already have.

**Can I message an agent while it's working?**<br>
Yes. On Claude and on Copilot, what you send joins the running turn instead of waiting for it to finish. If the agent is waiting on your answer to a question, your message queues and follows right after.

**Does it work on Windows?**<br>
Yes. The relay runs on Windows, macOS, and Linux; the browser side runs anywhere.

**Does OAR send my code anywhere?**<br>
OAR itself sends nothing. Your code goes only to the model providers you invoke, exactly as it would from their own CLIs.

**How do updates work?**<br>
Checking is opt-in — the relay contacts nothing until you enable it in Settings or press "Check now". When a version shows, you tap to update; it restarts only when no agent is mid-turn. Never automatic.

**Can I run it on a VPS or homelab?**<br>
Yes — anywhere Node runs. Keep the relay token in your password manager and prefer a tunnel over an open port.

---

<sub>This page mirrors <a href="https://oar.sh/">oar.sh/</a>. Changes made here are overwritten.</sub>
