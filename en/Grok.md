<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Grok-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grok-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Grok-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Grok-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Grok-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

The Grok provider drives the Grok CLI on the relay's machine. Grok uses the
account the CLI is signed in to, and you can install the CLI and sign in from
the browser. <kbd>Added in 0.9.41</kbd> You can also save an xAI API key in OAR instead
(see [The xAI API key](#api-key)).

Grok has no [question cards](https://github.com/oar-sh/oar/wiki/Question-cards), no [steering](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#sending) and no plan mode that OAR can enforce.
The table of all providers is on
[Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#matrix).

<a id="need"></a>

## What you need

- The Grok CLI (`grok`) on the machine the relay runs on. OAR can install it for
  you (see [The Grok CLI row](#cli)).
- A Grok account, signed in on that machine. You can sign in from the browser
  (see [Signing in](#sign-in)) or by running `grok login` on the machine. The
  CLI keeps the login in `~/.grok/auth.json`. <kbd>Added in 0.9.41</kbd> Or an xAI API
  key, saved in the same tab (see [The xAI API key](#api-key)) or set as
  `XAI_API_KEY` in the relay's environment.

The **Grok CLI** row looks for `grok` on the relay's `PATH`, then in
`~/.grok/bin`, `~/.local/bin` and `/usr/local/bin`. Sessions, sign-in and model
discovery start `grok` from the `PATH`, or the binary named in
`GROK_CLI_COMMAND` (see [Environment variables](#environment)).

<a id="cli"></a>

### The Grok CLI row

At the top of [**Settings → Providers → Grok**](https://github.com/oar-sh/oar/wiki/Settings#grok) a **Grok CLI** row shows whether
the CLI is installed. When it is, the row shows the version, where it is, how it
was installed and whether it is up to date, for example
`1.0.13 · ~/.grok/bin/grok · native · up to date`, or `update available (…)`
when a newer version exists. Its buttons depend on the state:

| Button | When | What it does |
|---|---|---|
| **Install** | No CLI found | Asks you to confirm, naming the command and the folder it writes to, then runs xAI's own installer as the relay's user. On Linux and macOS that is `curl -fsSL https://x.ai/cli/install.sh \| bash`, into `~/.grok/bin`; on Windows `irm https://x.ai/cli/install.ps1 \| iex`. |
| **Update** | CLI found | Asks you to confirm, then runs `grok update`. It does not run the installer again. |
| **Cancel** / **Dismiss** | While a run is going / after it ended | Stops the run / clears the result. |

The output streams into the panel as **Install log**, also on other devices.
Only one install runs at a time on the relay, and one that runs longer than 10
minutes is stopped. The commands are fixed in the relay and never run with
`sudo`. After an install or update, new sessions use the new binary at once,
and the relay remembers it across restarts; running sessions keep the one they
started with. See also
[Installing or updating a provider's CLI](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#cli).

<a id="setup"></a>

## Switching it on

Grok is off by default. Open **Settings → Providers → Grok**. Under **Grok**:

| Control | Default | What it does |
|---|---|---|
| **Enable Grok for New Chat model selection** | Off | Makes Grok a choice in **New Chat** and runs model discovery. It applies as soon as you switch it. |

<kbd>Added in 0.9.43</kbd> There is no **Grok model ID** and no **Save Grok settings** any
more: a chat starts on the model it names. Before 0.9.43 the model ID set the
default model, `grok-4.5`.

A line under the controls says what state Grok is in. Switching Grok off
takes it out of **New Chat**. <kbd>Added in 0.9.30</kbd> It moves no conversation: one
that has not sent a message yet keeps Grok too. Before 0.9.30 those moved to
Copilot, and switching Grok on moved empty Copilot chats to Grok. See
[Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#switched-off).

Further down the same panel is **Grok monthly plan allowance** (see
[Usage](#usage)).

<a id="sign-in"></a>

## Signing in

Under the CLI row, the account row names the account state. Signed in, it shows
what the CLI's billing information gives, for example `70% of weekly quota used`
with a product name in front when there is exactly one. Signed out, it reads
`Not signed in`. A token that has run out shows `token expired, may need a new
sign-in`; the CLI normally renews it by itself. The row only recognizes a login
made with the CLI.

<a id="credential"></a>

### Which credential is used

<kbd>Added in 0.9.41</kbd> A Grok chat signs in with the first of these that is there:

1. the **xAI API key** saved in **Settings → Providers → Grok** (see
   [The xAI API key](#api-key));
2. `XAI_API_KEY` in the relay's environment;
3. the host's `grok login`.

Under tmux (Linux, macOS), with neither key set, an `XAI_API_KEY` in your
`~/.profile` or in the tmux server's environment comes before the login. The
tab cannot see that key and still names the login.

The line under the key field says whether a key is saved and which credential
is in use: `In use: the saved xAI API key.`, `In use: XAI_API_KEY in the
relay's environment.` or `In use: the host's grok login.` With none of them it
reads `No Grok credential found on the relay: …`.

<a id="api-key"></a>

### The xAI API key

<kbd>Added in 0.9.41</kbd> Under the account row, the **xAI API key** field takes a key
from the xAI console. Paste it and press **Save key**. A key must be 8 to 512
printable ASCII characters with no spaces; any other is refused with `The xAI
API key has an invalid format`. Once a key is saved the field reads `Key saved
— paste a new one to replace it`, and **Remove saved key** appears; it asks
first.

- **The key stays on the relay.** The page learns only whether one is saved;
  the key is never shown back. What a Grok chat's agent prints loses it, as
  with the DeepSeek and Claude API keys, and a failed model discovery does not
  quote it either.
- **It reaches Grok chats only.** Like `XAI_API_KEY` in the relay's
  environment, it goes to Grok workers alone, under tmux through a file only
  the relay's user can read (see
  [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#workers)).
- **Saving another key or removing it** restarts the running Grok chats with
  their next message.
- **In a container**, the saved key can stand in for `XAI_API_KEY` in the
  container's environment.

The account row and the weekly bar in Check Usage still read the CLI's login
only.

<a id="login"></a>

### Sign in

1. Press **Sign in**. The relay runs `grok login --device-auth` on its machine.
2. The panel says `Starting the Grok sign-in on the relay host…`, then shows the
   x.ai sign-in link with a **Copy link** button, and next to it the code in the
   form `XXXX-XXXX`.
3. Open the link on any device, for example a phone, and confirm in the browser.
   Check that the code the browser shows is the one in the panel. The code is
   already part of the link, so you type nothing.
4. The panel changes by itself to `Signed in to Grok.` and, a moment later, the
   login area folds away. Nothing is pasted back into OAR: the CLI waits for x.ai
   and finishes on its own. A fresh model discovery runs, so you do not restart
   the relay.

**Cancel** abandons the login. An unfinished login ends after 10 minutes with
`Grok login timed out after 600s`. Only one runs at a time on a relay, and every
open browser sees it, so you can start it on one device and finish it on
another. If it fails, the panel shows the error and a **Dismiss** button.

<a id="logout"></a>

### Sign out

**Sign out** opens a confirmation that names the account and says how many Grok
workers are running. Confirm with **Sign out**. New Grok turns then fail until
you sign in again. The button is off while a sign-in is in progress or when no
account is signed in.

Running Grok sessions keep the previous account until their worker process
exits. New sessions use the new account.

<a id="failure-buttons"></a>

### On a failed reply

When a turn fails because the CLI is missing or not signed in, the failed reply
carries buttons that go to the fix:

| The reply says | Buttons |
|---|---|
| `Grok CLI was not found on PATH. Install it from Settings → Providers → Grok.` | **Install Grok CLI** (opens the same confirmation as the **Install** button), **Grok settings** |
| `Grok authentication failed. Sign in from Settings → Providers → Grok, or run `grok login` on the relay host / set XAI_API_KEY.` | **Sign in to Grok** (opens the settings and starts the sign-in), **Grok settings** |

Send the message again once the install or sign-in has finished.

<a id="models"></a>

## Models

Switching Grok on discovers the models the CLI offers and adds them to the
pickers. The relay asks the CLI when you switch Grok on, after a sign-in and
after an install from the panel. <kbd>Added in 0.9.43</kbd> If the CLI reports none, the
list the relay had stays; before 0.9.43 only `grok-4.5` and your model ID were
offered then. In [**Select Models**](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#select-models)
the **Grok** tab chooses which of them show in the composer (then **💾 Save
enabled models**). Before 0.9.43 the default model always stayed enabled.

<a id="fixed"></a>

### The model is fixed

A Grok conversation keeps one model. The model you pick in **New Chat** is passed
to the CLI when the session starts, and the CLI cannot switch models inside a
session. Once the first message has been sent, the composer pins the **Model** field, and
the relay refuses a different model with *Grok model switching requires creating
a new Grok conversation*. To use another model, start another conversation.
See [Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#provider).

<a id="effort"></a>

### Reasoning effort

The [reasoning effort](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#effort) field offers `none`, `low`, `medium` and `high`, plus any
other levels the CLI reports for the model. OAR sends the chosen level (except
`none`) with each message as a hint. A CLI build that does not support it
ignores it, so do not rely on it to change the answer.

<a id="features"></a>

## What works and what does not

- **Streaming, thoughts and Stop.** The reply and the agent's thoughts stream
  live. [**Stop**](https://github.com/oar-sh/oar/wiki/While-a-turn-runs#stop) cancels the turn.
- **Permissions.** OAR answers every permission request of the agent with
  *allow once*, in every mode. You are not asked.
- **Question cards.** There are none: the Grok protocol has no way to ask you.
  The agent can only ask in its reply text and wait for your next message. See
  [ask_user](https://github.com/oar-sh/oar/wiki/ask_user).
- **Relay modes.** *ask*, *autopilot* and *plan* reach the agent as a
  `[Relay mode: ...]` line in front of your message, added when the mode changes.
  Nothing enforces them. See [Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes#grok).
- **Plan board.** In *plan* mode a [**Plan ready for review**](https://github.com/oar-sh/oar/wiki/The-plan-board) board appears when
  the final reply has at least two lines that look like plan steps. There is no
  plan tool to wait for.
- **No steering.** A message sent during a turn waits behind it, and the send
  button reads **Queue**. See
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue).
- **OAR's agent tools.** Grok gets `preview` and, when a relay is paired or
  agent sessions are on, `relay_tool`, from a small MCP server that OAR
  attaches to every Grok session. The Grok CLI names them `oar__preview` and
  `oar__relay_tool`. <kbd>Added in 0.9.32</kbd> A new chat's first prompt waits until that
  server is connected, 10 seconds at most, so the first call no longer fails,
  and the CLI passes tool results up to 65,536 bytes whole, where it cut them
  at 20,000 and saved the rest to a file. With `OAR_MCP_SERVER=0` the server is not
  attached: there is no `relay_tool`, and the agent is told how to call the
  preview API instead. See
  [Agent tools → By provider](https://github.com/oar-sh/oar/wiki/Agent-tools#by-provider). A
  Grok conversation can also be
  [watched](https://github.com/oar-sh/oar/wiki/Watching-sessions) by another agent.
- **Attachments.** Files reach the agent as a line `[Attached file: <path>]`
  after your text, not as content. The agent has to read the file itself.
- **Sub-agents.** A task or agent tool call of Grok shows as a [sub-agent](https://github.com/oar-sh/oar/wiki/Sub-agents) chip
  with its state. <kbd>Added in 0.9.46</kbd> The sub-agents Grok starts itself show as
  sub-agent runs in the turn bubble and as rows in the
  [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel). A background
  sub-agent's row stays after the turn ends until the sub-agent finishes; its
  console and its run in the sub-agent viewer then hold the final output, and
  its end comes as a notice like other background tasks. Waiting for
  sub-agents reads as *Waiting for N sub-agents* in the activity. Their rows in
  the task panel have no **Stop**: Grok offers no way to stop a single
  sub-agent. Their runs in the turn bubble show **Stop** as every running
  sub-agent does; pressed while the turn runs, the Grok worker refuses it, the
  button changes to **Stop unavailable** and the sub-agent runs on (see
  [Stopping a sub-agent](https://github.com/oar-sh/oar/wiki/Sub-agents#stopping)). Closing the
  Grok agent ends the sub-agents still open.

- **Background tasks.** <kbd>Added in 0.9.12</kbd> The [task panel](https://github.com/oar-sh/oar/wiki/Background-tasks#panel) lists every terminal the
  agent opens that runs longer than two seconds, as a **Bash** row with
  **Stop** and a [console](https://github.com/oar-sh/oar/wiki/Background-tasks#console) of its output. It leaves the panel when the
  agent is done with the terminal or the command exits. [**Background task
  timeout**](https://github.com/oar-sh/oar/wiki/Background-tasks#timeout) does not apply to Grok.
- **Context.** The [**🧠** button](https://github.com/oar-sh/oar/wiki/The-context-window#dialog) shows the tokens of the last turn (input, cache,
  output). It adds a percentage of the window when the model's window size is
  known. There are no categories.
- **Compaction.** OAR sets and shows no automatic compaction and has no window
  setting for Grok. See
  [Compacting a conversation](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation#by-provider).
- **Silence and the turn ceiling.** A turn that is quiet for too long fails:
  120 s with nothing in flight, 300 s during a model request, 30 min while a tool
  runs. The silence is not counted while the agent waits on a `relay_tool` call,
  or on a command the relay runs for it that has printed something in the last 5
  minutes. The turn is also capped by [**Max turn duration**](https://github.com/oar-sh/oar/wiki/Settings#general), counted from the
  start of the prompt, and a Grok turn that reaches it fails instead of returning
  to the queue. The windows, how to change them and the cap are on
  [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).
- **After a restart.** The relay stores the Grok session id and loads that session
  when the worker starts again. If the CLI cannot load it, a note says so and the
  turn starts a fresh session without the earlier context. See
  [Restarts and resuming](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#by-provider).
- **Usage.** Grok replies have no usage line; see [Usage](#usage).

<a href="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/grok-subagents.png?v=0.9.46"><img src="https://oar.sh/assets/shots/grok-subagents.light.png?v=0.9.46" alt="A Grok conversation in OAR with a running turn: two spawn_subagent tool lines, Waiting for 2 sub-agents, and the two sub-agent runs in the turn bubble; below it the background-tasks panel is open with the two sub-agents as rows, grok-4.5, Subagent and their run time, without Stop"></picture></a>

<a id="usage"></a>

## Usage

[**📊 Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#grok) has a **Grok** card while Grok is switched on. It shows:

- **Weekly plan usage**, a live percentage bar with the reset date, read with
  the CLI's login. Without a CLI login the bar is missing and the card shows the
  estimates below.
- **Latest turn**: the cost (an estimate), the model, tokens in, out, cached and
  for reasoning, time spent in the API and number of agent turns, and a
  **By model (last turn)** breakdown.
- **Current cycle (local)**: estimated spend, turns tracked and tokens since the
  last billing reset, summed from Grok turns on this relay.

The card links to the xAI console. Costs come from the agent's own report and
are labeled as estimates.

<kbd>Added in 0.9.20</kbd> The card also has the [Tokens sections](https://github.com/oar-sh/oar/wiki/Check-Usage#tokens) every tab has: this relay's Grok turns by today, this month and all time, and by model, with cache writes and cache reads apart.

<a id="allowance"></a>

### Monthly allowance

Grok does not report remaining credits to OAR, so OAR can compare its own
estimate with a budget you give it. Under **Grok monthly plan allowance**:

| Control | Default | What it does |
|---|---|---|
| **Monthly allowance (USD)** | empty | Your monthly budget. With it, the card adds an **Estimated monthly spend** meter. Empty or `0` means no allowance. |
| **Billing resets on day of month** | `1` | The day the cycle starts, 1 to 31. |
| **Save allowances** | | Saves both fields. |
| **Reset tracked spend** | | After a confirmation, clears the spend counted for the current cycle. Use it after you change plan or account. |

<a id="environment"></a>

## Environment variables

Set these in the environment the relay starts in.

| Variable | What it does |
|---|---|
| `GROK_CLI_COMMAND` | The Grok binary to use instead of `grok` from the `PATH`. An install or update from the panel sets it for you. `GROK_COMMAND` is read when it is not set. Sessions, sign-in and model discovery use it; the **Grok CLI** row does not. |
| `OAR_MCP_SERVER` | `0` stops OAR attaching its MCP server, so Grok has no `relay_tool` and gets the preview instructions as text. |
| `GROK_MAX_MCP_OUTPUT_BYTES` | <kbd>Added in 0.9.32</kbd> The bytes of a tool result the CLI passes on whole. OAR sets `65536` unless the worker's environment has it, or `MAX_MCP_OUTPUT_BYTES`, already. |

The silence windows have their own variables, listed on
[Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck).

`XAI_API_KEY` is read by the Grok CLI. <kbd>Added in 0.9.41</kbd> The relay hands it to
Grok workers only, under tmux too; other workers no longer get it. A key saved
in the tab comes first (see [Which credential is used](#credential)). The
account row and the weekly bar ignore it. Before 0.9.41 the relay passed it to
no worker under tmux, and to every worker without tmux.

<a id="limits"></a>

## Limits

- The model is fixed per conversation, and a different account applies to new
  sessions only.
- The sign-in uses the device-code flow only; the CLI's browser-callback and
  enterprise sign-ins are not offered.
- There is no uninstall button and no way to pin a CLI version.

<a id="troubleshooting"></a>

## Troubleshooting

A failed reply ends with `Error code: relay.<code>.`; the codes below are the
stable part.

| Problem | What to do |
|---|---|
| Grok is missing from **New Chat** | Switch on **Enable Grok for New Chat model selection** in **Settings → Providers → Grok**. |
| The CLI row says **Not installed** | Press **Install**, or put `grok` on the relay's `PATH`, and reopen the settings. `GROK_CLI_COMMAND` alone does not change the row. |
| `Grok CLI was not found on PATH` (`relay.grok-cli-missing`) | Press **Install Grok CLI** on the failed reply. No relay restart is needed. Any other failure whose text contains "not found" or "spawn" is shown this way too, so if the CLI is installed, read the CLI's own error instead. |
| `Grok authentication failed` (`relay.grok-authentication-failed`) | Press **Sign in to Grok** on the failed reply and confirm the code in a browser. A running session keeps its old token until its worker exits; send the message again after signing in. |
| The account row says `Not signed in` | Press **Sign in**. |
| `Grok login timed out after 600s` | Nobody confirmed the code in 10 minutes. Press **Sign in** again. |
| `Grok login exited with code …` | The CLI refused or failed; the text after it is the CLI's last output. Press **Dismiss**, then **Sign in** again. |
| `Grok model discovery failed. Cached Grok models were kept: …` | A notice after **Refresh** in **Select Models**. The CLI did not answer within 20 seconds, or is signed out. Sign in, then switch Grok off and on, or press **Refresh** again. |
| `Grok model switching requires creating a new Grok conversation` | The model is fixed. Start a new Grok conversation with the model you want. |
| `the Grok runtime sent nothing for 120s…` (`relay.grok-turn-stalled`) | The silence window ran out. Send the message again. |
| `grok turn exceeded the 60-minute turn ceiling` (`relay.grok-turn-stalled`) | **Max turn duration** was reached. Send a new message, or raise the setting. |
| `System note: the previous Grok session could not be restored…` | The CLI could not load the stored session. The turn started fresh without the earlier context. |
| The agent asks a question and nothing happens | There are no cards on Grok. Answer in the composer. |
| `Error code: relay.grok-turn-error` | Any other error from the CLI, with its own text before the code. Send the message again; if it repeats, check the CLI on the relay's machine. |

---

<sub>This page mirrors <a href="https://oar.sh/docs/providers/grok/">oar.sh/docs/providers/grok/</a>. Changes made here are overwritten.</sub>
