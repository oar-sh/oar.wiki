<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Umgebungsvariablen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Variables-de-entorno-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Variables-d%E2%80%99environnement-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Most of OAR is set up in the web UI or in `config.json`. Environment variables
are for what has to be known before the relay is up, or what you want to pin
from the outside: where the relay keeps its files, whether it may [contact
oar.sh](https://github.com/oar-sh/oar/wiki/Updating-OAR#check), where a provider's program lives. This page lists the variables a
user may set, grouped by area.

<a id="where"></a>

## Where to set them

The relay reads its variables once, when it starts. Set them in the
environment of the process that starts the relay, and start the relay again
after a change.

- **`oar start` without a service:** the relay is started in the background
  with the environment of the shell you ran `oar start` in. Set the variable in
  that shell, or in the profile that shell reads.
- **The systemd user service** (`oar service install`, and the installer on
  Linux where a user session exists) does not read your shell. The unit file
  it writes sets `COPILOT_WEB_RELAY_CONFIG`, `COPILOT_WEB_RELAY_DATA_DIR`
  (always the install's own `data/`, even when your shell sets another),
  `COPILOT_WEB_RELAY_LOG_DIR`, and the `PATH` of the shell that ran the
  command with `~/.local/bin` and Node.js's folder added, and nothing else. `oar start` uses this service whenever the unit
  exists and a systemd user session answers, so a variable exported in your
  shell does not reach the relay. OAR has no setting for more variables in the
  unit, and `oar service install` and `oar setup --start` write the unit file
  again, so a line you add to it does not last. See
  [Autostart and the service](https://github.com/oar-sh/oar/wiki/Start-the-relay-automatically#linux).
- **The Windows autostart** is set in **Settings → General → Autostart
  (Windows)**, at sign-in or at system startup. It runs a small script that
  sets
  `COPILOT_WEB_RELAY_CONFIG`, `COPILOT_WEB_RELAY_DATA_DIR` and
  `COPILOT_WEB_RELAY_LOG_DIR` (the system-startup one also adds Node.js's
  folder to `PATH`) and starts the relay. It does not copy variables from a
  shell either, and OAR has no setting for more.
- **A restart** with `oar restart` of a relay that does not run as a service
  starts the new process with the same environment as the old one. To change
  a variable there, run `oar stop`, then `oar start` from a shell that has it.

The installer variables are read by the install script, on the command line
that runs it, and not by the relay. See [Install OAR](https://github.com/oar-sh/oar/wiki/Install).

<a id="agent-token"></a>

### The agent token in every session <kbd>Added in 0.9.27</kbd>

The relay sets `OAR_AGENT_TOKEN` in every session's environment, on every
platform: the session's [agent token](https://github.com/oar-sh/oar/wiki/Security#agent-tokens). Scripts
an agent runs on the relay host call the relay's API with `Authorization:
Bearer $OAR_AGENT_TOKEN`. It opens the routes agents may use, such as moving a
session into an existing group or queuing a restart, and none of yours.
Outside a session, [`oar agent-token`](https://github.com/oar-sh/oar/wiki/The-oar-command#agent-token)
prints one. The relay does not read it from its own environment, and with it
set `oar url --sign-in` refuses to run.

<kbd>Added in 0.9.39</kbd> Claude API and DeepSeek chats have it too, as a Claude chat's
Claude Code inherits it. Before 0.9.39 their Claude Code's environment left
out every `OAR_*` variable, so after a chat was switched from Claude to Claude
API a shell command that called the relay's API with `$OAR_AGENT_TOKEN` had no
token until the chat was switched back.

<a id="workers"></a>

### Which variables reach the agents' workers

Every conversation runs in a [worker process](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#worker) that the relay starts. Most of the
variables on this page are read by the relay itself. A few are read by the
worker, and whether the relay's value reaches it depends on how the worker is
started:

- **Without tmux** (Windows, and Linux or macOS where `tmux` is not
  installed), the worker is started with the relay's environment, less what
  the relay takes out for every worker (below). Setting a variable for the
  relay is enough.
- **Under tmux** (Linux and macOS with `tmux` installed), the relay passes a
  fixed list of variables to the worker and nothing else. Any other variable
  does not reach it. If no tmux server is running yet, the one that a launch
  starts may keep the rest of the relay's environment, but do not rely on
  that.

The fixed list, as far as this page covers it: `COPILOT_WEB_RELAY_CONFIG`,
`COPILOT_WEB_RELAY_LOG_DIR`, `COPILOT_WEB_RELAY_DATA_DIR`, `COPILOT_SDK_PATH`, `COPILOT_PROVIDER_MAX_PROMPT_TOKENS`,
`COPILOT_PROVIDER_MAX_OUTPUT_TOKENS`, `CLAUDE_CONFIG_DIR`,
`CLAUDE_CODE_EXECUTABLE`, `CURSOR_AGENT_STORE_DIR`, `GROK_CLI_COMMAND`,
`GROK_ALWAYS_APPROVE` and `OAR_MCP_SERVER`. <kbd>Added in 0.9.17</kbd> These, and the
values of one launch (the kind of worker, its model, its folder), go into
that worker's own command only, no longer into the environment a tmux server
keeps for every later session. Every worker's command begins by unsetting
the host Claude Code session's variables (below) and each variable of the
list, and each provider key, that this launch has no value for. A value that an earlier launch, an
older relay or the shell that started the tmux server left there does not
reach the worker.

<kbd>Added in 0.9.17</kbd> `CLAUDE_CODE_OAUTH_TOKEN` goes to Claude and Claude Cloud
workers only, on every platform, under tmux through a file that only the
relay's user can read. See [Claude Cloud](#claude-cloud).
<kbd>Added in 0.9.18</kbd> The key saved for Claude API goes to Claude API workers alone,
the same way. See [Claude API](#claude-api).
<kbd>Added in 0.9.41</kbd> `XAI_API_KEY` goes to Grok workers alone, the same way: the
xAI API key saved in **Settings → Providers → Grok**, otherwise the relay's
own. With neither, a Grok worker under tmux keeps one the tmux server or your
login profile has. See [Grok](#grok).
`ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` go to no worker at all, on
every platform; under tmux the worker's command also unsets them, whatever
the tmux server or your login profile holds. See [Claude](#claude).

| Read by the worker | Under tmux |
|---|---|
| `OAR_TURN_STALL_IDLE_MS`, `OAR_TURN_STALL_MODEL_MS`, `OAR_TURN_STALL_TOOL_MS` | **Not passed.** They have no effect on a worker that runs under tmux. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (read by Claude Code, which the Claude worker runs; a DeepSeek or <kbd>Added in 0.9.18</kbd> Claude API chat's Claude Code never gets it) | **Not passed.** |
| `OAR_MCP_SERVER`, `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_EXECUTABLE`, `CURSOR_AGENT_STORE_DIR`, `GROK_CLI_COMMAND`, `COPILOT_PROVIDER_MAX_*` | Passed. The relay hands `GROK_CLI_COMMAND`, or `GROK_COMMAND` when that is not set, to every Grok worker as `GROK_CLI_COMMAND`. |
| `XAI_API_KEY` (read by the Grok CLI) | <kbd>Added in 0.9.41</kbd> Passed to Grok workers only, through the owner-only file: the key saved in Settings, otherwise the relay's own. Before 0.9.41: **not passed**. |
| `COPILOT_SDK_PATH` | Passed: your value, or the folder the relay resolved. `COPILOT_PKG_DIR` is read by the relay only. |

<a id="host-session"></a>

#### A relay started from inside Claude Code

<kbd>Added in 0.9.17</kbd> A relay you start from a shell of a Claude Code session (an
agent's shell, for example) has that session's variables in its
environment. The relay drops them for every worker, with and without tmux,
so no worker's Claude Code takes itself for part of that session:

- by name: `CLAUDECODE`, `CLAUDE_CODE_ENTRYPOINT`, `CLAUDE_CODE_EXECPATH`,
  `CLAUDE_CODE_CHILD_SESSION`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS`,
  `CLAUDE_AGENT_SDK_VERSION`, `CLAUDE_AGENT_SDK_CLIENT_APP`, `CLAUDE_PID`,
  `CLAUDE_EFFORT`, `CLAUDE_PROJECT_DIR` and `CLAUDE_ENV_FILE`;
- by family: every `CLAUDE_CODE_SESSION_*` (the session id among them),
  every `CLAUDE_CODE_*_SESSION_ID` and every `CLAUDE_CODE_MESSAGING_*`.

Your own settings stay: every other `CLAUDE_CODE_*` variable (such as
`CLAUDE_CODE_USE_BEDROCK` or `CLAUDE_CODE_GIT_BASH_PATH`), every other
`CLAUDE_AGENT_SDK_*` variable, `CLAUDE_CONFIG_DIR`, and the two settings
inside a family, `CLAUDE_CODE_SESSION_START_ANNOUNCEMENTS_BEFORE_PROMPT` and
`CLAUDE_CODE_SESSION_LOG`. A DeepSeek chat's Claude Code gets fewer still:
see [DeepSeek](#deepseek).

<a id="precedence"></a>

## What wins

It differs by variable, and the tables say which. In short:

- **A variable beats `config.json`** for the data folder (`dataDir`), the
  workspace allow list, <kbd>Added in 0.9.45</kbd> the pipeline folder, the preview
  settings and the tunnel token, binary and mode. The tunnel marker headers of both are merged. There is no log folder
  key in `config.json`.
- **A program installed from the panel beats the variable** for
  `CLAUDE_CODE_EXECUTABLE` and `GROK_CLI_COMMAND`: the panel saves it in
  `config.json` and sets it again at every relay start.
- **A value saved in the web UI beats the variable** for the Cursor session
  token.
- **There is no variable for the relay's port or token.** They live in
  `config.json` (see [config.json](https://github.com/oar-sh/oar/wiki/config.json));
  `oar setup --port` changes the port.

<a id="installer"></a>

## The installer

Read by `oar.sh/install` (macOS and Linux) and `oar.sh/install.ps1`
(Windows). Put them in front of the shell that runs the script:

```bash
curl -fsSL oar.sh/install | OAR_VERSION=0.9.19 OAR_PORT=3400 sh
```

```powershell
$env:OAR_VERSION = '0.9.19'; irm oar.sh/install.ps1 | iex
```

| Variable | Value / default | What it does |
|---|---|---|
| `OAR_VERSION` | `x.y.z`; unset installs the latest | Installs that version. Wins over `OAR_CHANNEL`. macOS, Linux and Windows. |
| `OAR_CHANNEL` | `beta` (on Windows also `BETA`; the letter case does not matter there); any other value or unset is the stable channel | Follows the beta channel. macOS, Linux and Windows. |
| `OAR_PORT` | a port number; unset keeps the config's port, or 3333 (the next free one if that is taken) | Writes this port into the config, also over the port of an existing one. A port in use stops the install. macOS and Linux only: the Windows installer has none, and `oar setup` asks. |
| `OAR_NODE` | `private` | Uses OAR's own Node.js in `~/.oar/runtime/node` even when yours would do. macOS and Linux only. |
| `OAR_DRY_RUN` | any non-empty value, for example `1` | Prints the plan and installs nothing. Even `0` counts as set. macOS, Linux and Windows. |
| `OAR_YES` | any non-empty value | The same as `--yes`: no question before installing. macOS and Linux only. |
| `OAR_STATE_ROOT` | a folder; default `~/.oar` | Where the installer puts the config, the data and its own folders ([Where OAR keeps its files](https://github.com/oar-sh/oar/wiki/Install#files)). The relay and the `oar` command read it too: see [below](#relay). The macOS and Linux installer reads it; on Windows the script itself ignores it, but the `oar setup` it runs at the end reads it. |

<a id="relay"></a>

## The relay

| Variable | Value / default | What it does |
|---|---|---|
| `OAR_STATE_ROOT` | a folder; default `~/.oar`, `%APPDATA%\oar` on Windows | Moves the state of a global install: `config.json`, `data/` and `logs/`. Set it in every shell where you run `oar`, or the command looks in the default place. A git checkout keeps its own layout and ignores it. |
| `COPILOT_WEB_RELAY_CONFIG` | a file path; default `server/config.json` in the package | The config file the relay reads, when you start it yourself (`node server/server.js`). `oar start` and the service use the install's own `config.json`. See [`oar` command](https://github.com/oar-sh/oar/wiki/The-oar-command). |
| `COPILOT_WEB_RELAY_DATA_DIR` | a folder; default `dataDir` from `config.json`, else `server/data` | The data folder (database, uploads, Cursor agent stores and, <kbd>Added in 0.9.17</kbd> in `deepseek-claude`, the Claude Code state of DeepSeek chats). Beats `dataDir`. `oar start` passes it on to the relay; the systemd service and `oar status` use the install's own `data/`. |
| `COPILOT_WEB_RELAY_LOG_DIR` | a folder | The log folder; default `logs` in the state folder of a global install. A relay you start yourself keeps `relay-console.log` in `logs` of `COPILOT_WEB_RELAY_DATA_DIR` when that is set, else in `server/logs`, and its worker logs in `server/logs`. |
| `COPILOT_WEB_RELAY_NODE` | a path to a `node` program; default the Node.js that runs the relay | The Node.js the relay starts its [workers](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#worker) with. <kbd>Added in 0.9.11</kbd> Without it, workers run on the relay's own Node.js by its full path on every platform, so they start even when no `node` is on the relay's `PATH`. Grok's worker runs OAR's MCP server on it too. |
| `OAR_SDK_DIR` | a folder; default `sdks` in the state folder | <kbd>Added in 0.9.24</kbd> Where the relay keeps the [agent SDKs](https://github.com/oar-sh/oar/wiki/Install#agent-sdks) it downloads. On Windows only, it must be a local folder, not a network path, of at most 120 characters. `oar uninstall --purge` leaves a folder outside the state folder in place. Set it for `oar sdk` and `oar doctor` too. See [The agent SDK folder](https://github.com/oar-sh/oar/wiki/Files-and-folders#sdks). |
| `OAR_AGENT_SDK_SOURCE` | `store`; other values do nothing | <kbd>Added in 0.9.24</kbd> A git checkout uses the SDK folder like a global install. <kbd>Added in 0.9.42</kbd> It ignores agent SDK packages someone installed into its `node_modules` by hand, and outside the relay its test SDK folder. A checkout's `package.json` names no SDK, so without such packages its relay uses the store anyway. Before 0.9.42 a checkout ran the SDKs from its devDependencies unless this was set or they were missing, after `npm install --omit=dev` for example. |
| `OAR_NO_CONSOLE_LOG` | `1` switches it off; other values do nothing | Stops the relay keeping a copy of its console in `relay-console.log` in the log folder. |
| `OAR_NO_UPDATE_CHECK` | `1` | Never contacts oar.sh, not even for a manual check ([Updating OAR](https://github.com/oar-sh/oar/wiki/Updating-OAR#kill)): the update checks in **Settings → General** answer that checks are disabled, and `oar update` without `--to` refuses. `oar update --to X.Y.Z` still works. Other values do nothing. |
| `OAR_UPDATE_MANIFEST_URL` | a URL; default `https://oar.sh/latest.json` | The [update manifest](https://github.com/oar-sh/oar/wiki/Updating-OAR#channels) that the relay and `oar update` read. |
| `OAR_MCP_SERVER` | `0`, `false`, `off` or `no` switches it off | Keeps OAR's MCP server out of Grok sessions. They then get the [preview](https://github.com/oar-sh/oar/wiki/Previews) instructions as text and have no `relay_tool` tool. The other providers carry their tools in-process and are not affected. See [Agent tools](https://github.com/oar-sh/oar/wiki/Agent-tools#availability). |
| `OAR_TURN_STALL_IDLE_MS`, `OAR_TURN_STALL_MODEL_MS`, `OAR_TURN_STALL_TOOL_MS` | milliseconds; defaults 120000, 300000 and 1800000 | How long a turn may stay silent before it fails, with nothing in flight, during a model request, and during a tool call. `0` means no limit for that phase. Read by the workers, and not passed to a worker under tmux: see [Which variables reach the agents' workers](#workers) and [below](#stall). |
| `COPILOT_WORKSPACE_ROOT_ALLOW_LIST` | folders separated by `:` (`;` on Windows); unset allows any | The folders a conversation may start in, and their subfolders. Beats `workspaceRootAllowList`. Folders that do not exist are dropped with a warning; if none is left, any folder is allowed. An empty variable leaves the config key in charge. See [Starting a conversation](https://github.com/oar-sh/oar/wiki/Starting-a-conversation#allow-list). |
| `COPILOT_PIPELINE_ROOT` | an absolute path of an existing folder; on Windows with a drive letter or a network share | <kbd>Added in 0.9.45</kbd> The [pipeline folder](https://github.com/oar-sh/oar/wiki/Pipelines#folder): pipeline script steps, executor working directories with placeholders and mirror files must lie inside it, instead of the workspace root. Beats `pipelineRoot`; **Settings → Security → Pipeline folder** then shows it read only. A value that is not an existing folder (or, on Windows, has no drive letter or network share) does not stop the relay: Settings shows the problem, script steps fail with `cwd_refused`, and agent or check steps whose executor working directory has placeholders fail with `executor_cwd_refused`. |
| `COPILOT_REMOTE_<FLAG>` | ignored | Pinned a feature flag before 0.9.28; no longer read. See [below](#flags). |
| `OAR_HOST_SUSPEND_DRY_RUN` | `1`, `true`, `yes` or `on` | [**Suspend host**](https://github.com/oar-sh/oar/wiki/Suspending-the-host) (Windows) writes the suspend to the log and does not put the machine to sleep. For trying the flow out. |

<a id="stall"></a>

### Turn stall timers

The three `OAR_TURN_STALL_*` variables are read by the workers of GitHub
Copilot and OpenAI, of Cursor and of Grok, <kbd>Added in 0.9.32</kbd> and the model and
tool windows by the Claude workers. A turn that is
quiet for longer than the window of its current phase fails with a system
note; the table in [Turns and the queue](https://github.com/oar-sh/oar/wiki/Turns-and-the-queue#stuck)
shows what you see.

- A value must be a number of 0 or more. Anything else is ignored and the
  default applies.
- If you set only `OAR_TURN_STALL_IDLE_MS`, the model and tool windows keep
  their proportion to it: setting it to `240000` doubles both defaults. Set
  them as well to pin them. An idle window of `0` takes both to `0`
  unless you set them, which is no limit in all three phases.
- Claude, Claude API and <kbd>Added in 0.9.17</kbd> DeepSeek, which run on the Claude
  worker, have no idle phase. <kbd>Added in 0.9.32</kbd> They end a quiet turn: they ask
  Claude Code to interrupt it, and stop Claude Code when the turn has not
  ended a minute later (before 0.9.32 they only logged it). For them,
  `OAR_TURN_STALL_MODEL_MS` has a default of 600000, and its tool window
  scales with `OAR_TURN_STALL_IDLE_MS` in the same way. A value there that is
  set but empty or not a number gives 300000 (scaled by the idle window), not
  600000.
- Claude Cloud does not read these variables.
- On Grok an idle window of `0` does not turn the watch off: all three
  windows return to their defaults, and `OAR_TURN_STALL_MODEL_MS` and
  `OAR_TURN_STALL_TOOL_MS` are ignored.
- The workers read the variables, so under tmux they have no effect (see
  [above](#workers)).

<a id="flags"></a>

### Feature flags

Removed in 0.9.28. The four `COPILOT_REMOTE_*` variables
(`COPILOT_REMOTE_SESSION_WORKER_ROUTING_ENABLED`,
`COPILOT_REMOTE_SESSION_WORKER_CONTINUATION_ROUTING_ENABLED`,
`COPILOT_REMOTE_SESSION_WORKER_FALLBACK_RESTART_ENABLED` and
`COPILOT_REMOTE_IMAGE_CONVERSATION_CONTINUITY_ENABLED`) no longer change
anything: what they switched is always on. A relay that had one set to off
runs with it on and says so once in its log at start. You can remove them.
See [Features](https://github.com/oar-sh/oar/wiki/Settings#features).

<a id="previews"></a>

## Previews

[Previews](https://github.com/oar-sh/oar/wiki/Previews) also need a `previews` block and a hostname of their own: see
[preview](https://github.com/oar-sh/oar/wiki/preview#setup). Each variable beats the
same key in that block.

| Variable | Value / default | What it does |
|---|---|---|
| `COPILOT_PREVIEWS_ENABLED` | `1`/`true` or `0`/`false` | Switches previews on or off. Any other value leaves `previews.enabled` in charge. |
| `COPILOT_PREVIEWS_PORT` | a port number | The port of the preview listener. `0` takes a free port; otherwise 1024 or higher, and not a relay port. An unusable value leaves the `port` key in charge. Without a variable and a `port` key it is the relay's port plus one. |
| `COPILOT_PREVIEWS_BIND_HOST` | an address; default `127.0.0.1` | The address the preview listener binds to. An address other than loopback also needs `previews.allowPublicBind: true` in `config.json`, or previews stay off. |
| `COPILOT_PREVIEWS_PUBLIC_BASE_URL` | an `http(s)` URL | The public address of previews. Required when previews are on, and its hostname must differ from the relay's. A value that is not an `http(s)` URL counts as missing; the key is not used instead. |
| `COPILOT_PREVIEWS_ALLOWED_TARGET_HOSTS` | host names separated by commas | The hosts besides the relay's own machine that a port preview may point at. A variable that is set but empty means an empty list and ignores `allowedTargetHosts`. |

<a id="tunnel"></a>

## The Cloudflare tunnel

For the `cloudflaredTunnel` block of `config.json`, and the marker headers of
any tunnel. Each `COPILOT_CLOUDFLARED_*` variable beats its key; the marker
headers are merged.

| Variable | Value / default | What it does |
|---|---|---|
| `COPILOT_CLOUDFLARED_MODE` | `managed` or `disabled` | Overrides `cloudflaredTunnel.mode` ([Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Reaching-the-relay-through-a-Cloudflare-Tunnel)). Any other value is ignored. `managed` needs a token. |
| `COPILOT_CLOUDFLARED_TOKEN` | a tunnel token | Overrides `cloudflaredTunnel.token`. |
| `COPILOT_CLOUDFLARED_BINARY` | a name or path; default `cloudflared` from the `PATH` | Overrides `cloudflaredTunnel.binary`. |
| `COPILOT_TUNNEL_MARKER_HEADERS` | header names separated by commas | More marker headers, besides `cf-ray`, that make a request count as coming through a tunnel: the [session-worker path guard](https://github.com/oar-sh/oar/wiki/Running-the-relay-behind-a-reverse-proxy#path-guard) refuses it, and its wrong tokens count toward the sign-in lockout. <kbd>Added in 0.9.11</kbd> Added to `tunnelMarkerHeaders` in `config.json`, not replaced by it: `tunnelMarkerHeaders: []` no longer switches this variable off. |

<a id="providers"></a>

## Providers

<a id="copilot"></a>

### GitHub Copilot

See [GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#finding) for how the CLI
is found.

| Variable | Value / default | What it does |
|---|---|---|
| `COPILOT_SDK_PATH` | a folder | The `copilot-sdk` folder the workers of Copilot, OpenAI and OpenAI Image chats load, instead of the one next to the newest CLI in the package cache. The relay's own model list and session import do not read it. |
| `COPILOT_CONFIG_HOME` | a folder; default `~/.copilot` | Where the relay at its start and `oar update` look for the extension wrapper that `oar copilot` of an earlier version wrote, to remove it. |
| `COPILOT_PKG_DIR` | a folder | An extra package cache to search. |
| `XDG_CACHE_HOME`, `XDG_DATA_HOME` | folders | On Linux, where the two default package caches are (`copilot/pkg` inside each). |
| `GH_TOKEN`, `GITHUB_TOKEN` | a GitHub token | Used for the Copilot card in [**Check Usage**](https://github.com/oar-sh/oar/wiki/Check-Usage#copilot), instead of the result of `gh auth token`. `GH_TOKEN` is read first. |
| `COPILOT_SESSION_STATE_DIR` | a folder; default `~/.copilot/session-state` | The Copilot CLI's session-state folder, if it is elsewhere. Used only if that folder exists. |

`COPILOT_WEB_RELAY_CLI_EXECUTABLE`, `COPILOT_CLI_EXECUTABLE` and
`COPILOT_CLI_PATH` chose the Copilot CLI of the Extension engine, which was
removed in 0.9.28; they are no longer read.

<a id="openai"></a>

### OpenAI

The API key and base URL are set in **Settings → Providers → OpenAI** and have
no variable. Two variables adjust the token ceilings of OpenAI; see [OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image).

| Variable | Value / default | What it does |
|---|---|---|
| `COPILOT_PROVIDER_MAX_PROMPT_TOKENS` | a positive whole number | The prompt ceiling for the model, instead of OAR's table. An unusable value is logged and ignored. |
| `COPILOT_PROVIDER_MAX_OUTPUT_TOKENS` | a positive whole number | The same for the output. |

The folder for [generated pictures](https://github.com/oar-sh/oar/wiki/Images%2C-media-and-formulas#generated-images) follows `COPILOT_SESSION_STATE_DIR`.

<a id="claude"></a>

### Claude

See [Claude](https://github.com/oar-sh/oar/wiki/Claude#environment).

| Variable | Value / default | What it does |
|---|---|---|
| `CLAUDE_CONFIG_DIR` | a folder; default `~/.claude` | The Claude configuration folder: the login, and where session folders are looked up. <kbd>Added in 0.9.17</kbd> Not for DeepSeek chats: their Claude Code keeps its state in `deepseek-claude` in the data folder ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session)). <kbd>Added in 0.9.18</kbd> Claude API chats use it as Claude chats do. |
| `CLAUDE_CODE_EXECUTABLE` | a file path | The Claude Code program the workers use, instead of the build bundled with the Agent SDK. An install or update from the panel sets it, saves the program in `config.json`, and from then on that program wins over your variable at every start. Sign-in runs `claude` from the `PATH`. |
| `CLAUDE_CODE_OAUTH_TOKEN` | a Claude login token | Read by Claude Code in place of the login in `CLAUDE_CONFIG_DIR`. <kbd>Added in 0.9.17</kbd> Claude workers get it under tmux too. Which workers get it: see [Claude Cloud](#claude-cloud). |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` | an Anthropic key or token | <kbd>Added in 0.9.17</kbd> Not passed to any worker. A Claude chat runs on the host's Claude login (the CLI's login file, or `CLAUDE_CODE_OAUTH_TOKEN`), never on a key in the relay's environment. Before 0.9.17 every worker got them, and Claude Code preferred either to the Claude login. <kbd>Added in 0.9.18</kbd> A Claude API chat runs on the key saved in **Settings → Providers → Claude API**, not on these. |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | set by OAR | <kbd>Added in 0.9.12</kbd> Not read from the relay's environment: OAR sets them for every Claude session it starts, and <kbd>Added in 0.9.17</kbd> every DeepSeek one, from **Claude background command limit** (the limit, 8 h, and 2 min). See [Background command limit](https://github.com/oar-sh/oar/wiki/Claude#background-limit). |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | a token count | Read by Claude Code, not by OAR: it sets the auto-compact window. When Claude Code reports that it took the window from there, the line under the [slider](https://github.com/oar-sh/oar/wiki/The-context-window#slider) reads *from CLAUDE_CODE_AUTO_COMPACT_WINDOW*. Not passed to a worker under tmux. <kbd>Added in 0.9.17</kbd> A DeepSeek chat ignores it ([DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session)). See [Compacting](https://github.com/oar-sh/oar/wiki/Compacting-a-conversation). |

<a id="claude-api"></a>

### Claude API <kbd>Added in 0.9.18</kbd>

Claude API has no variable of its own. The key is set in **Settings →
Providers → Claude API**; an `ANTHROPIC_API_KEY` in the relay's environment is
not used. The relay gives the saved key to Claude API workers only, and their
Claude Code gets it as its `ANTHROPIC_API_KEY`, in its own environment. See
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#security).

A Claude API chat runs Claude Code on the relay host, so the Claude variables
apply to it, with these differences:

| Variable | In a Claude API chat |
|---|---|
| `CLAUDE_CONFIG_DIR` | Used, as for Claude: the chats share the Claude configuration folder. |
| `CLAUDE_CODE_EXECUTABLE` | Used, as for Claude. |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | Set by OAR from **Claude background command limit**, as for Claude. |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Ignored. |
| `CLAUDE_CODE_OAUTH_TOKEN`, `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, `CLAUDE_CODE_USE_FOUNDRY`, every `ANTHROPIC_*` | Ignored: OAR points Claude Code at `https://api.anthropic.com` with the saved key. |
| `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | Ignored: OAR sets the effort and the models from the chat. |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | Ignored: it would make Claude Code leave *plan* mode and run every shell command in a sandbox. |

<a id="claude-cloud"></a>

### Claude Cloud

See [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#environment).

| Variable | Value / default | What it does |
|---|---|---|
| `CLAUDE_CODE_OAUTH_TOKEN` | a Claude login token | Used for Claude Cloud instead of the CLI's credentials file, by the relay and its cloud workers. <kbd>Added in 0.9.17</kbd> It reaches Claude Cloud and Claude workers only, on every platform: under tmux through a file that only the relay's user can read, without tmux in the environment they inherit. The GitHub Copilot, OpenAI, Cursor, Grok and DeepSeek workers, and <kbd>Added in 0.9.18</kbd> the Claude API workers, are started without it. Before 0.9.17 every worker started without tmux got it, and under tmux a tmux server that a launch started kept it for every later session. A Claude chat on a host that signs in with the token alone now gets it under tmux as well. |
| `CLAUDE_CONFIG_DIR` | a folder; default `~/.claude` | Where the CLI's login (`.credentials.json`) is read from. |
| `OAR_CLAUDE_CLOUD_BRANCH_LOOKUP` | `off`, `0`, `false` or `no` (any case) | Stops the [branch list](https://github.com/oar-sh/oar/wiki/Claude-Cloud#start) in **New Chat** from asking git. Any other value leaves it on. |

<a id="deepseek"></a>

### DeepSeek

<kbd>Added in 0.9.17</kbd> DeepSeek has no variable of its own. The API key and the base
URL are set in **Settings → Providers → DeepSeek** (the base URL under
**Advanced**). A `DEEPSEEK_API_KEY` or `DEEPSEEK_BASE_URL` in the relay's
environment is not used: the relay gives DeepSeek workers the saved values,
and no other worker gets either. See [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#api-key).

A DeepSeek chat runs Claude Code on the relay host, so the Claude variables
above matter, but not all of them:

| Variable | In a DeepSeek chat |
|---|---|
| `CLAUDE_CODE_EXECUTABLE` | Used, as for Claude. |
| `BASH_DEFAULT_TIMEOUT_MS`, `BASH_MAX_TIMEOUT_MS`, `CLAUDE_CODE_AUTO_BACKGROUND_TIMEOUT_MS` | Set by OAR from **Claude background command limit**, as for Claude. |
| `CLAUDE_CONFIG_DIR` | Ignored. Claude Code keeps its state in `deepseek-claude` in the data folder ([Folder and session](https://github.com/oar-sh/oar/wiki/DeepSeek#folder-and-session)). |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Ignored. |
| `CLAUDE_CODE_OAUTH_TOKEN`, `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`, `CLAUDE_CODE_USE_FOUNDRY`, every `ANTHROPIC_*` | Ignored: OAR points Claude Code at DeepSeek's endpoint with the saved key. |
| `CLAUDE_CODE_EFFORT_LEVEL`, `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | Ignored: OAR sets the effort and the models from the chat ([Reasoning effort](https://github.com/oar-sh/oar/wiki/DeepSeek#reasoning-effort), [Models](https://github.com/oar-sh/oar/wiki/DeepSeek#models)). |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | Ignored: it would make Claude Code leave *plan* mode for its default mode, so the agent could edit files, and run every shell command in a sandbox. |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Set to `1` by OAR, whatever yours says: Claude Code's own traffic to Anthropic (updates, telemetry) is off. |

The relay's settings for its worker (the worker kind, the relay's folders
and tools file, `SESSION_ID`, and every `COPILOT_WEB_RELAY_*`,
`COPILOT_PROVIDER_*`, `DEEPSEEK_*` and `OAR_*` variable) stay with the
worker: neither Claude Code nor the commands its agent runs see them,
<kbd>Added in 0.9.39</kbd> except the session's [agent token](#agent-token),
`OAR_AGENT_TOKEN`, which is put back for Claude Code. The
key itself reaches Claude Code as its token for DeepSeek's endpoint, so the
agent's commands can read it; see [Where the key is
kept](https://github.com/oar-sh/oar/wiki/DeepSeek#key-storage). Your other variables reach it as
they reach a Claude chat.

<a id="cursor"></a>

### Cursor

The Cursor API key is saved in **Settings → Providers → Cursor**. A
`CURSOR_API_KEY` in the relay's environment is not used: the relay gives its
workers the saved key. See [Cursor](https://github.com/oar-sh/oar/wiki/Cursor).

| Variable | Value / default | What it does |
|---|---|---|
| `CURSOR_SESSION_TOKEN` | a dashboard session token | For the live plan bars ([Check Usage](https://github.com/oar-sh/oar/wiki/Check-Usage#cursor)). A token saved in the panel wins over it, and it wins over the Cursor app's login. |
| `CURSOR_AGENT_STORE_DIR` | a folder; default `cursor-agents` in the relay's data folder (<kbd>Added in 0.9.14</kbd>; before, `data/cursor-agents` in the relay's server folder) | Where the per-conversation agent state is kept. |

<a id="grok"></a>

### Grok

See [Grok](https://github.com/oar-sh/oar/wiki/Grok).

| Variable | Value / default | What it does |
|---|---|---|
| `GROK_CLI_COMMAND` | a program name or path; default `grok` | The Grok program for sign-in, model discovery and the workers. `GROK_COMMAND` is read when it is not set; the relay hands either one to the workers as `GROK_CLI_COMMAND`, under tmux too. An install or update from the panel saves the program in `config.json`, and from then on it wins over the variable at every start. |
| `GROK_ALWAYS_APPROVE` | `0`; default `1` | `0` starts Grok without `--always-approve`; OAR then answers each permission request with allow-once. Passed to workers under tmux. |
| `XAI_API_KEY` | an xAI key | Read by the Grok CLI as an alternative to its login. <kbd>Added in 0.9.41</kbd> An xAI API key saved in **Settings → Providers → Grok** comes first. Only Grok workers get it, under tmux too, through the owner-only file; other workers no longer do. With no key in the relay or in Settings, a Grok worker under tmux keeps one the tmux server or your login profile has and uses it before the `grok login`; Settings cannot see that one and names the login. Where the relay runs in a container, the saved key can stand in for this variable. Before 0.9.41 it reached every worker without tmux and no worker under tmux. |
| `GROK_MAX_MCP_OUTPUT_BYTES`, `MAX_MCP_OUTPUT_BYTES` | bytes; OAR sets `GROK_MAX_MCP_OUTPUT_BYTES=65536` | <kbd>Added in 0.9.32</kbd> Read by the Grok CLI: the bytes of an MCP tool result it passes on whole before it saves the rest to a file. OAR sets 65,536 for each Grok worker unless the worker's environment has either one. Not passed to a worker under tmux: set it in the tmux server's environment or your login profile. |

<a id="internal"></a>

## Not for you

Other names turn up in the source and in logs. They are not settings: the
stub and test hooks (`*_STUB_*`, `*_ALLOW_STUB_SPAWN`,
`COPILOT_WEB_RELAY_DISABLE_CLI_SPAWN`, `OAR_PACKAGE_SPEC`,
`OAR_CLAUDE_CLOUD_API_BASE_URL`, <kbd>Added in 0.9.18</kbd> `OAR_ANTHROPIC_API_BASE_URL`, `OAR_HYGIENE_DENYLIST`); the variables the
relay sets for its own worker processes (`COPILOT_WEB_RELAY_WORKER_KIND`,
`*_RELAY_MODEL`, `SESSION_ID`, `COPILOT_WEB_RELAY_ROOT`,
`COPILOT_WEB_RELAY_SERVER_DIR`, `OAR_MCP_SERVER_ATTACHED`, <kbd>Added in 0.9.24</kbd> `OAR_AGENT_SDK_DIR_CLAUDE` and `OAR_AGENT_SDK_DIR_CURSOR`, and the other
`COPILOT_PROVIDER_*`, which the relay fills from the OpenAI settings, and
<kbd>Added in 0.9.17</kbd> `DEEPSEEK_API_KEY`, `DEEPSEEK_BASE_URL` and
`DEEPSEEK_CLAUDE_CONFIG_DIR`, which it fills from the DeepSeek settings, and
<kbd>Added in 0.9.18</kbd> `OAR_CLAUDE_API_KEY` and `CLAUDE_API_RELAY_MODEL`, which it
fills from the Claude API settings; the keys go to a worker under tmux through
the owner-only file); and the
tuning knobs for developers (`COPILOT_SDK_RELAY_*`, `CLAUDE_RELAY_*`,
`OAR_BOOT_REPORTING_WINDOW_MS`, `OAR_RELAY_RESTART_MAX_WAIT_MS`,
`COPILOT_WEB_RELAY_CLAUDE_AUTH_BIN`, `COPILOT_WEB_RELAY_CLI_BIN_DIR`,
`COPILOT_WEB_RELAY_*_WORKER_PATH`); `GROK_DISABLE_AUTOUPDATER`, which OAR sets
to `1` for Grok; and `COPILOT_WORKSPACE_ROOT`, which the launchers set. The
`oar` menu honours `NO_COLOR`. Leave the rest alone.

---

<sub>This page mirrors <a href="https://oar.sh/docs/reference/environment-variables/">oar.sh/docs/reference/environment-variables/</a>. Changes made here are overwritten.</sub>
