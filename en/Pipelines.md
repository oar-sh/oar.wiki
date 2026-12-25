<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Pipelines-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Pipelines-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Pipelines-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%91%E3%82%A4%E3%83%97%E3%83%A9%E3%82%A4%E3%83%B3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%B5%81%E6%B0%B4%E7%BA%BF-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E7%AE%A1%E7%B7%9A-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A pipeline is a piece of work in fixed steps that the relay runs for you: an
agent drafts, a script renders, a second agent checks, you approve, an HTTP
call publishes. You build it once in the browser, as a graph or as text, and
the relay runs it by hand, on a schedule, from a webhook or on a relay event,
and keeps every run, step and attempt. Agents read, change and run pipelines
with [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#pipelines),
on your Allow.

This page is the user's guide. The full reference, with every segment type,
property, limit and two worked examples, is the
[pipelines guide in the repository](https://github.com/oar-sh/oar/blob/v0.9.48/docs/pipelines.md).

<a id="concepts"></a>

## What a pipeline is

- **Pipeline**: a named file, stored with every revision. Its *key* is its
  short name, such as `nightly-report`. A pipeline is a **draft** or
  **active**: a draft may still have problems and never runs; an active
  pipeline has none and runs when something starts it.
- **Segment**: one part of the work, with a type: `agent`, `check`,
  `script`, `image`, `audio` <kbd>Added in 0.9.46</kbd>, `owner_gate`, `branch`, `http`, `fanout`, `join`,
  `pipeline` (runs another pipeline), `wait_control` (waits for a switch),
  `resources` (reads what the relay has free) or `pick` (chooses one of its
  inputs).
- **Port**: a named, typed value a segment takes or gives: text, a number,
  JSON, a file, an image, a list and more. A *wire* connects an input to a
  pipeline input or to another segment's output.
- **Route**: a jump by a decision: a branch's condition, the option you pick
  at a gate, or where a failed step goes. A route back to an earlier segment
  runs it again with feedback.
- **Run**: one pass through the pipeline, numbered per pipeline. A run keeps
  the revision it started on, so a change to the file does not touch runs
  that are already going.
- **Step**: one segment's work in a run. Each try is an *attempt*; earlier
  attempts stay on record.
- **Executor**: who does an agent or check step: a fresh session per step, one
  session for the whole run, a session the pipeline keeps, or one of your
  existing sessions.

**Resources, pick and the GPU queue.** A `resources` step reads what this
relay has free now (memory, CPUs, the 1-minute load, free disk at a path, the
GPU slot and its queue) and can check minimums, with `enough` and `why` as
outputs. A `pick` chooses one of several candidates by a `where` condition,
`order_by` and `prefer`; every input is optional, so it is where branches
meet again, and it still succeeds with `none` when nothing is left. Steps
that need the GPU wait in one queue per relay: a script segment with
`needs: [gpu]` waits for the relay's one GPU slot, in order across pipelines
and runs, also over a restart, and reads *waiting for GPU (2nd in line)*
while it waits.

<a id="view"></a>

## The Pipelines view

**🔀 Pipelines** in the header, or in the **︙** menu, opens the list of this
relay's pipelines: each with its state (*draft*, *active* or *active ·
paused*), revision, problems, when it changed, its last run (*last run
succeeded …*), how many runs wait, and *queue full (N)* when the queue is
full. A pipeline with switches shows them under its row. **+ New pipeline**
asks for a key and a title and makes an empty draft. An address with
`?pipeline=<key>` opens a pipeline, and `?pipeline=<key>&run=<run id>` one of
its runs.

<a id="editor"></a>

## The editor

An open pipeline has six tabs:

- **Canvas**: the segments as a graph. The **palette** above it has one entry
  per segment type, each with an icon and a tooltip that says what it does:
  tap one to add a segment, or drag it onto the canvas. Draw a wire from an
  output port to an input port; a wire the pipeline cannot take is refused
  with the reason (*Not wired: …*). Select a segment to edit it in the
  **properties panel** beside the canvas, which shows a short help text under
  each label. **Delete** or **Backspace** removes the selected wire or
  segment.
- **Text**: the file itself, checked as you type, each error and problem
  marked on its line. While the text has errors, the canvas is read-only
  until it reads again.
- **Scripts** <kbd>Added in 0.9.46</kbd>: the pipeline's own scripts; see
  [The Scripts tab](#scripts-tab).
- **History**: every revision with its diff and who made it, and **Revert to
  revision N**.
- **Triggers**: the schedules, the webhooks with their secrets, and the
  triggers that were ignored.
- **Runs**: the pipeline's runs; see [Watching runs](#runs).

<kbd>Added in 0.9.47</kbd> Lines on the canvas keep clear of the cards: a soft curve
where that fits, else at right angles around them, and straight into the card
for the last stretch. **Arrange**, beside the zoom buttons, lays all segments
out anew in columns, from the inputs on the left; **Save** keeps it. A
pipeline without positions, new or imported as text, is arranged when it
opens; positions you placed stay until you press **Arrange**. In very large
or crowded layouts some lines may still cross a card; **Arrange** fixes it.

<kbd>Added in 0.9.48</kbd> Every press of **Arrange** gives another compact layout.
**Arrange+** beside it takes more room and places the segments so that the
lines can run as plain curves with no card in their way. It cannot always
clear every line (segments wired in a circle, many lines to one segment,
hundreds of segments), but it never takes a placement where more lines have a
card in their way than now. Press either a few times to find the layout
easiest to read.

The **Executor** box in the properties panel sets who does the agent and
check steps, for the whole pipeline or one segment: its kind (*temporary*,
*spawned* or *permanent*), the relay, and provider, model, effort and mode
from the same lists as **New Chat**. Picking a provider clears a model or
effort it does not offer; a value from the file that the lists lack stays,
marked as not available. Name a model: a step whose executor
names none fails without making a session. The working directory (`cwd`)
goes here too; with placeholders in it, it must lie inside the
[pipeline folder](#folder).

**Save** keeps your change as a new revision. **Make active** and **Make
draft** switch the state; only a pipeline without problems can be active. If
someone saved in between, the editor offers **Load theirs (drop mine)** or
**Keep mine**. The properties panel's **Controls** section adds, renames and
removes [switches](#controls), and its **Use** field holds one line for
agents on when to run the pipeline and with which inputs.

**On a phone** held upright (a screen up to 600 pixels wide) the editor is
read-only: you can look at the canvas, the text and the history, and **Run…**
and the switches still work. **+ New pipeline** is hidden, and the list says
*To create or edit a pipeline, turn your phone sideways or use a wider
screen.* A phone held sideways can create and edit. The Runs tab shows the list, then the run with its steps, then the step's
detail, without the canvas, and the buttons of a held run take the full
width.

<a id="file"></a>

## The file in short

A pipeline is one Markdown file: a header between two `---` lines in a small,
strict subset of YAML that names the segments, their wiring and settings,
then one `##` section per segment that holds its prompt.

```markdown
---
pipeline: nightly-report
title: Nightly report from the build log
version: 1
use: Run after the nightly build; give the log as inputs.log.
executor:
  kind: temporary
  provider: claude
  model: claude-sonnet-5-5
inputs:
  - name: log
    type: text
segments:
  draft:
    type: agent
    inputs: { log: inputs.log }
    outputs:
      - name: report
        type: text
    timeout_minutes: 30
  review:
    type: check
    inputs: { report: draft.report }
    executor_must_differ_from: draft
    timeout_minutes: 20
    failure: { then: draft }
  approve:
    type: owner_gate
    inputs: { report: draft.report }
    options: [Send, Drop]
    on: { Send: post }
  post:
    type: http
    method: POST
    url: https://reports.example.com/api/nightly
    headers:
      authorization: "Bearer {{ secret.REPORT_TOKEN }}"
    body: { text: "{{ draft.report }}" }
---
Writes the nightly report and has a second agent check it.

## draft
Summarise the build log below for the team: what failed, what is new, in
at most ten lines.

## review
Check that the report matches the log and leaves nothing that failed out.

## approve
Send the nightly report?
```

- `{{ inputs.<port> }}`, `{{ <segment>.<port> }}`, `{{ run.id }}` and
  `{{ run.marker }}` (such as `nightly-report#12`) are filled in when a step
  starts. `{{ secret.NAME }}` works only in an http segment's `url`, `headers`
  and `body`; you set secrets in **⚙️ Settings → Security → Secrets**, and a
  secret's value is replaced by `[secret NAME]` wherever it would show. <kbd>Added in 0.9.47</kbd> Each
  secret can carry a description of your own there, such as which bot or
  platform it is for; it is not part of the value.
- An agent or check step reports its result with `relay_tool` `step_result`;
  the relay checks it against the output ports. A turn that ends without a
  result leaves the step running, so give agent and check segments a
  `timeout_minutes`.
- A check answers `{ "ok": true or false, "findings": [...] }`. Not ok fails
  the attempt, and `failure: { then: draft }` sends the work back to `draft`
  with the findings as feedback.
- <kbd>Added in 0.9.47</kbd> `failure: { skip: true }` lets a run go on past a step that
  failed: once its retries are spent, the step ends as *skipped after
  failure* instead of holding the run. It keeps its error, and its outputs
  are left out, so steps that need them are skipped too, and an input marked
  `required: false` runs without the value. It cannot be combined with
  `then`. Some failures still hold the run, such as a cancel, a stopped
  child, a restart loss or a limit. The run's head, `read_run` and
  `run_pipeline` with `wait_seconds` count such steps
  (`skippedAfterFailure`).
- A gate puts a card in your Inbox; the option you pick decides where the run
  goes. In the example, **Drop** has no route, so `post` is left out and the
  run ends with nothing sent.
- A file that cannot be read is refused and not saved. A file with
  *problems*, such as a wire to a port that is not there, can be saved as a
  draft, but cannot be made active. Every problem names its line.

<a id="running"></a>

## Running a pipeline

**Run…** in the editor opens a form with one field per input of the
pipeline, a default shown as the placeholder, and **Start run**. The line
under it says whether the run started, waits in the queue or was skipped,
and why. Your own **Run…** always starts an active pipeline.

Other ways to start a run are entries under `triggers:` in the file:

- **schedule**: at a time with a zone, and again every 5 to 10080 minutes.
  A time missed while the relay was down fires once when it is back.
- **webhook**: in the **Triggers** tab, enter a hook name and press **Make
  hook**. The secret is shown once; keep it and press **Done, I kept it**.
  Another program then starts a run with a `POST` to the URL the tab shows,
  the secret in the `X-OAR-Hook-Secret` header. **New secret** replaces it,
  **Delete…** ends the hook.
- **event**: a relay event, such as a session's `turn_end` or a project's
  slice that moved to `verified`. <kbd>Added in 0.9.48</kbd> Also `session_idle_stopped`,
  when the relay [stops an idle session's
  worker](https://github.com/oar-sh/oar/wiki/Restarts-and-resuming#idle-stop) (its detail names the
  session, its provider, model, folder, project and slice, and the idle
  minutes), and `bot_message_received`, a message or button press from a
  linked [Telegram chat](https://github.com/oar-sh/oar/wiki/Telegram-bots), filtered with `bot`
  and `session`. Events cannot loop: a pipeline is not
  started by its own changes, and a chain of event-started pipelines stops
  after 3.

The `run:` settings say how runs line up: `parallel` (default 1) runs at once,
`queue_cap` (default 10) runs may wait, and `max_steps` (1–16, default 4)
steps of one run work at once. A trigger that cannot start a run still
records one as **skipped**, with the reason: a draft, paused, inputs that do
not fit, or a full queue.

**Autostart.** With `run.autostart: false`, runs from schedules, webhooks,
events and agents wait queued, *waiting for a manual start*; the run list
marks them *waits for Start*. Your own **Run…** always starts.

<a id="grant"></a>

### The run grant

An agent may read pipelines and runs without asking. To run or control an
existing pipeline it needs a grant for that pipeline, and a card on its turn
asks you, with the narrowest level the call needs:

- A **run grant** covers `run_pipeline` and `control_run`. Its card reads
  *Allow this agent ("…") to run and control the pipeline "…" on …?* It leaves the pipeline
  as it is: when the pipeline has script segments, the card says that it runs
  their commands as they are and does not let the agent change them.
- An **edit grant** (*… to edit, run and control …*) also lets the agent
  change, delete and revert the pipeline, script commands included.
  <kbd>Added in 0.9.46</kbd> It also covers the pipeline's own scripts: the agent can
  create, change, rename, revert and delete them without asking again, and
  the card says so.

The answers are **Allow once**, **Allow for this session** and **No**; a grant
ends with the agent's session. Creating a new pipeline needs the agent right
**Create pipelines** in **⚙️ Settings → Relays → Agent rights** (**Ask** or
**Always allow**); the session that created a pipeline may edit, run and control it for the rest of its session. An agent that saves a pipeline which calls other
pipelines needs a run grant for each of them as well. Linking a pipeline to a
[project](#project) (adding or changing `project:`) needs the agent right to
plan slices, **Plan milestones and slices**, as well.

<a id="agents-may-run"></a>

### Agents may run and control <kbd>Added in 0.9.46</kbd>

**Agents may run and control** is a switch on a pipeline's page, under its
title, off by default. With it on, agents run the pipeline and control its
runs without a card and without a grant: every agent on this relay, and the
agents of paired relays whose pairing has *prompt* or *full* permission.

<a href="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-agents-may-run.png?v=0.9.47"><img src="https://oar.sh/assets/shots/pipeline-agents-may-run.light.png?v=0.9.47" alt="An active pipeline, Benchmark report, open in OAR's pipeline editor: under its title the switch Agents may run and control is on, with the line on what it does and the note It has script segments (collect, render): agents run its commands as they are; below, the canvas with its three segments, collect, render and review, and the Pipeline inputs box"></picture></a>

- Changing, deleting and reverting still need an edit grant; reading stays
  free.
- When the pipeline has script segments, the page says so: agents then run
  their commands as they are.
- Only you set the switch, in the browser; no agent can, and no field in the
  pipeline's file does.
- When an agent changes, deletes or reverts the pipeline, or a pipeline it
  calls on this relay, the switch turns off, and the page says which session
  did it and when. Your own changes keep it on.
- The switch gives no new rights on the pipelines it calls: a call on a
  paired relay is still checked by that relay on every run.
- `list_pipelines` and `read_pipeline` show it as `agentsMayRun`.

<a id="runs"></a>

## Watching runs

The **Runs** tab lists the pipeline's runs, newest first, with **Load older
runs** at the end. Each row shows *Run n*, its state (*queued*, *running*,
*held*, *ok*, *failed*, *cancelled* or *skipped*), how it started, when, how
long it took, its revision, and why it holds, waits or failed.

Open a run to see it drawn on the canvas as the revision it runs: each
segment shows its step's state and attempt. Running steps have a coloured
border, succeeded ones green, failed ones red; waiting steps a dashed
border; skipped and cancelled ones are dimmed; a held step has a warning
border, and a gate that waits for you glows. The head of the run says which
revision it runs, when it started and ended, why it waits, its error and its
inputs. **← Runs** goes back to the list.

Pick a segment, or a step in the list beside the canvas, for its detail: the
attempt, the fan-out item, the paired relay it ran on, the route it took,
what it waits for, its error, the feedback for the next attempt, and its
inputs and outputs. **Refused N×** lists the results its agent sent that did
not fit the outputs. **Open session** opens the step's session; **Log** shows
the last 80 lines of a script's log and follows a running step. A session
that works on a step shows a chip in its header (*Started by pipeline K for
run n, step s*) that opens the pipeline.

**The pipeline pill.** While a session holds a step of a run that has not
ended, a pill names the pipeline it works for: in its row in the
conversation list (with *+N* when it works for more), and first among the
chips in its header. A tap on the pill opens that run.

**The call tree.** A run that calls other pipelines, or was called, shows its
**Call tree**, each run a link with its state; a child run's row and head
name the run that called it, and a pipeline step's detail has **Open child
run**.

<a id="holds"></a>

### Holds and answering them

A run *holds* when it needs you: a gate waits for your choice, a step failed
after its retries and send-backs, a branch jumped back 20 times, or an
[image step](#images) would pass a limit. A card then goes to the session of
the step, or to the conversation that started the run. A run with neither,
one you started with **Run…** or one a schedule, webhook or event started,
puts its card in the Inbox as *Not in a session*. A hold that waits without a
card gets its card when the relay starts, once.

- A gate's card asks *Pipeline \<key\>, run \<n\>: \<segment\> — …* with the
  gate's inputs and its options; its detail lists each image input with a
  link to its file. Typing
  other text adds it to the gate's note and asks again.
- A failed step's card offers **Retry \<segment\>**, **Send back to
  \<segment\>** for the segments before it, and **Stop run**.
- A fan-out item that is out of retries holds the run as a failed step does:
  its card offers **Retry this item**, **Drop this item and go on** and **Stop
  run**.
- After 20 jumps back by branch rules: **Continue (20 more)** or **Stop
  run**.

The same question shows in the open run's head in the Runs tab, *Held: …
Answer here or on its card in the Inbox.*, with the same buttons and a field
for a typed answer. Answer in either place: the other one closes, and a
second answer is refused with *This was answered already*. A dismissed card
does not end the run; it keeps holding until you answer it in the run view.
Only you answer holds; agents and paired relays act on runs with
`control_run`.

Besides answering, the Runs tab only shows runs. Pausing, resuming,
cancelling, stopping, retrying a step, sending work back, or retrying and
dropping a fan-out item is done by an agent with `control_run`.
When an agent retries or drops an item with `control_run`, that is its own
control, not the answer to the hold.

<a id="controls"></a>

## Switches

A pipeline can declare switches under `controls:` in its header, each on or
off, such as a *Maintenance window*. Their values live on the relay, not in
the file, so flipping one makes no new revision.

- Every switch starts off, a renamed one too, until someone turns it on; a
  `default:` in the file does not turn it on.
- The Pipelines list shows them under the pipeline's row, and the open
  pipeline under its title. A tap flips one; when the relay refuses, it goes
  back and a short note says why. Every flip is kept in the pipeline's
  history.
- A segment reads a switch as the input `controls.<key>` when its step
  starts. A `wait_control` segment holds the run until the switch has the
  value it waits for; flipping it lets the run on at once.
- An agent flips switches with `control_run` and `controls`, on its run
  grant.

<a id="paired"></a>

## Steps on a paired relay

An executor with `relay:` runs its session on a [paired relay](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing),
and a script segment with `relay:` runs its program there. Both need the
pairing's permission *Full* here. A script there needs *Full* both ways:
that relay's permission for this one must be *Full* too, and its owner ticks
**run pipeline scripts for it** on this relay's row in
**⚙️ Settings → Relays**. Before an agent or check step here starts, its
file inputs from the other relay are copied here, at most 2 GiB each and
checked against their hash.

<a id="remote-call"></a>

### Calling a pipeline there

A `pipeline` segment with `relay:` runs a pipeline of that paired relay and
takes its outputs:

```yaml
resize:
  type: pipeline
  pipeline: resize-photos
  relay: relay-b
  inputs: { folder: inputs.folder }
  offline: skip
  timeout_minutes: 60
```

- It goes the way of scripts there: permission *Full* both ways and
  **run pipeline scripts for it** ticked on this relay's row of
  **⚙️ Settings → Relays** there, checked on every call.
- The child run is a run of that relay: its autostart, queue, holds and cards
  stay there, and the step here waits with the reason (*waiting for start on
  relay "…"*, *held on relay "…": …*). Its outputs come back when it
  succeeds.
- The step's timeout, a cancel and the end of the run cancel the child there;
  a cancel that relay cannot take now is sent once it answers again, also
  after a restart here, for up to 24 hours.
- Call levels count across relays: three levels in all, and no pipeline that
  is already among the calling runs.

<a id="offline"></a>

### When the other relay is offline

`offline: fail`, the default, fails a step whose relay does not answer at the
start (its retries apply). `offline: skip` ends the step as **skipped**
instead, with no retry, no hold and no card; the steps that need its outputs
are skipped too. A run output read straight from such a step is left out of
the run's outputs, even a required one, instead of failing the run; a
required run output read from a step that was skipped because it needed
that step still fails the run, so declare such an output `required: false`.
While a script runs, the step is skipped only once the
pairing reads offline or its checks have failed for 90 seconds. A refusal of
that relay, such as permission below *Full*, still fails the step.

A branch rule can also ask first: `if: "relay relay-b online"` (or
`offline`) holds while that relay answers.

<a id="images"></a>

## Image steps

An `image` segment sends its prompt to an image session (an executor with
provider `openai` and a gpt-image or dall-e model) and gives the pictures the
turn made as its outputs. `preset`, `size`, `quality` and `count` are the
turn's image options, as in an image chat. Image inputs (PNG, JPEG or WebP)
go along for the model to edit or work from, at most 4 per step.

Limits, in this order:

1. The relay's daily image cap from the image settings: a step that would
   pass it fails with the cap's text, with no card.
2. The pipeline's own limits under `limits:`: `images_per_run` and
   `image_spend_per_day_usd`. A step that would pass one holds the run with a
   card: **Allow N more images for this run**, **Raise the pipeline limit to
   M images** (a new revision for later runs) or **Stop run**; the spend
   limit offers the same in dollars. **Allow** and **Raise** count only when
   you answer on this relay's own page; **Stop run** counts from anywhere.

An image step runs on this relay only; one on a paired relay fails.

<a id="audio"></a>

## Audio steps <kbd>Added in 0.9.46</kbd>

An `audio` segment speaks its prompt with OpenAI's Realtime API, with the
relay's OpenAI key, and hands the clip on as a file.

```yaml
narrate:
  type: audio
  outputs: [{ name: clip, type: audio }, { name: transcript, type: text }]
  voice: marin
  instructions: Warm and calm, a little slower than usual.
```

- The prompt is the words, at most 4096 characters; split longer text with
  a fanout. One voice per step: a dialogue is a fanout of audio steps and a
  script step that joins the clips.
- `model` defaults to `gpt-realtime-2.1-mini`, the model OpenAI names in
  place of its speech endpoint's models, which shut down on 2027-01-06.
  `voice` (default `marin`), `instructions` (tone, emotion, pace) and `speed`
  (0.25 to 1.5, default 1; 1.1 is a little faster).
- `format` is `wav` (default) or `pcm` (raw audio without a header). For MP3
  or other formats, convert in a script step.
- A `text` output named `transcript` gets what the model says it spoke.
  OpenAI warns the speech may not match the text word for word.
- Each clip is booked at the usage OpenAI reports, against the relay's own
  **Daily audio cap (USD)** in **⚙️ Settings → Providers → OpenAI** (USD 2 by
  default, with **Allow past the cap for today**). A step past the cap fails
  with `OPENAI_AUDIO_DAILY_CAP_REACHED` and its failure policy applies. The
  pipeline's `limits: audio_per_run` holds a run with the same card as
  `images_per_run`. A run's counters add up its audio:
  `audio: { clips, seconds, usd }`.
- No music: the Realtime API makes speech only. Local audio models run as
  script steps.

<kbd>Added in 0.9.46</kbd> Files are recognised by their bytes as MP3, AAC, OGG, FLAC,
WAV, WebM/Matroska and plain text, so audio ports with a `mime` limit no
longer fail with `file_unmeasured`. The length of WAV, FLAC, MP3, OGG and
WebM files is read from their headers, and `maxSeconds` is checked against
it instead of the claimed length.

<a id="scripts"></a>

## A pipeline's own scripts <kbd>Added in 0.9.46</kbd>

A pipeline can keep its scripts itself, instead of relying on files on the
relay's disk. A script segment then names one with `script` instead of
`command`:

```yaml
render:
  type: script
  script: render_sheet.py
  args: [--ref, "{{ inputs.ref }}", --out, sheet.png]
  needs: [gpu]
  outputs:
    - name: sheet
      type: image
```

- A script is a name and its code, with revisions of its own, apart from
  the pipeline's text: saving a script makes no new pipeline revision; only
  a rename does, since it renames the script in the segments too. A
  pipeline has at most 50 scripts, each at most 256 KB of text.
- A name is at most 64 characters: letters, digits, `_` and `-`, with dots
  between them, such as `render_sheet.py` or `tools.sh`; it starts with a
  letter or digit. Refused as well: `..`, the Windows device names (`con`,
  `prn`, `aux`, `nul`, `com0`–`com9`, `lpt0`–`lpt9`, also with an ending,
  such as `con.txt`, in any case) and names that start with `psc_`, which
  starts a script's id. Its ending chooses the program and the colours in
  the editor. `script` is always a name,
  never a placeholder; `script` and `command` exclude each other.
- **Which code runs.** A run takes the newest revision of each script its
  segments name when it starts, and its steps run that code, also on a
  retry, a send-back or after a relay restart. A change to a script counts
  from the next run. The runs a run calls on this relay take their scripts
  as they were when the first run of the call tree started.
- **Values.** `args` are the script's arguments and take placeholders. The
  code itself is never filled: a `{{ ... }}` in a script stays as written. A
  script reads its values as arguments, from the `OAR_STEP_INPUTS` file or
  from the environment, and writes its result to `OAR_STEP_OUTPUTS`, like
  any script step.
- **Program.** `program` says what runs the script, without a shell:
  `auto` (the default: `.py` Python, `.sh` and `.bash` Bash, `.js`, `.mjs`
  and `.cjs` the relay's own Node.js, `.ps1` PowerShell, `.cmd` and `.bat`
  cmd), `python`, `bash`, `node`, `powershell`, `cmd` (Windows only), or a
  list for your own command line, such as `[/home/dev/venv/bin/python, -u]`.
  <kbd>Added in 0.9.47</kbd> On Windows a Python installed from the Microsoft Store is
  found too. On Windows `auto` never picks Bash: choose it. Elsewhere, a script whose
  ending `auto` does not know but whose code starts with a `#!` line runs
  as its own program. A program that is not there
  fails the step with `script_program`; what cannot run on the relay at all
  is a problem when you save.
- **cmd** reads its command line again, so for a script that cmd runs no
  argument may hold `&`, `|`, `<`, `>`, `^`, `%`, `!`, `"` or a line break:
  such an argument is refused (`script_args_cmd`), not quoted by guess. Pass
  such values in `OAR_STEP_INPUTS` instead.
- **Files.** For each attempt the run's scripts are written side by side to
  a folder `<step id>.scripts` in the run's folder, so one script can call
  or import another. The working directory stays the pipeline's `cwd`.
- **Relay.** A pipeline's scripts run on its own relay only; a segment that
  names one and runs on a paired relay is a problem (`script_ref_relay`). To
  run such work there, give that relay a pipeline with the script and
  [call it](#remote-call).
- `script-programs`, like `check` and `schema`, cannot be a pipeline's key
  (`PIPELINE_KEY_RESERVED`).

<a id="scripts-tab"></a>

### The Scripts tab

- The list shows each script with its lines and the segments that use it
  (*used by render, pack* or *not used*). **+ New script** asks for a name.
- Pick a script to edit its code, coloured by its ending. **Tab** indents
  and **Shift+Tab** takes the indent away; press **Escape**, then **Tab**, to
  leave the field.
- **Save script** keeps the code as the script's next revision, with an
  optional note; the pipeline's own **Save** is apart from it. If someone
  else changed the script in between, the tab offers **Load theirs (drop
  mine)** or **Keep mine**.
- **History** lists the script's revisions with their diffs; reverting to one
  makes its code a new revision.
- **Rename…** renames the script and the segments that name it. **Delete…**
  is refused while a segment uses the script.
- Deleted scripts keep their history and are listed under **Deleted (n)**;
  **Restore** brings one back under its name while no other script has it.

In a script segment's properties, choose **Script of this pipeline** or
**Program on this relay**. For a script, **Script** picks one (with **New
script** and **Edit script** beside it) and **Program** offers
**Automatic**, which shows what this relay finds, such as *Automatic
(python3)*, then **Python**, **Bash**, **Node.js**, **PowerShell**, **Windows
batch** or **Own**, your own command line, one argument per line.

<a href="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/pipeline-scripts-tab.png?v=0.9.46"><img src="https://oar.sh/assets/shots/pipeline-scripts-tab.light.png?v=0.9.46" alt="OAR's pipeline editor on the Scripts tab: + New script above the list with collect_numbers.mjs, 9 lines, used by collect, and render_sheet.py, 17 lines, used by render; render_sheet.py is open in the coloured code editor with History, Rename and Delete above it and Save script below"></picture></a>

Agents read and write a pipeline's scripts through `relay_tool`; see
[For agents](#agents).

<a id="project"></a>

## Mirroring runs into a project

A pipeline can mirror its runs into a [project](https://github.com/oar-sh/oar/wiki/Projects)
of this relay. With `project:` in its header, each run gets a milestone and a
slice per segment, claimed and implemented by the steps' sessions, verified
by a passing check or by the owner who answered a gate.

```yaml
project:
  key: website
  milestone: per_run     # or the key of an open milestone
```

- `milestone: per_run` makes a milestone per run, keyed
  `<pipeline>-<run number>`; with a milestone's key, the slices go into that
  open milestone.
- The run is the source: editing a slice does not steer the run. If the
  project or milestone cannot be found, or the milestone is not open, the run
  goes on without the mirror.
- Linking a pipeline to a project (adding or changing `project:`) needs the
  agent right to plan slices; see [The run grant](#grant).

<a id="folder"></a>

## The pipeline folder

Without it, pipeline work happens inside the relay's workspace root. To keep
it in a folder of its own, set **⚙️ Settings → Security → Pipeline folder**
to the absolute path of an existing folder, such as `/home/dev/pipelines` or
`C:\oar-pipelines`, and press **Save**. Empty the field to go back to the
workspace root.

- With it set, a script step's `cwd`, an executor's `cwd` with placeholders
  and the folder of a pipeline's mirror file (`mirror:`, the file every saved
  revision is also written to) must lie inside it. A relative
  `cwd` is read from it. Links out of it are refused.
- Once the folder is set, a script step whose `cwd` was inside the workspace
  root but outside the new folder fails with `cwd_refused`, and an agent or
  check step whose executor `cwd` has placeholders and lies outside it fails
  with `executor_cwd_refused`: move the work into the folder or give it a
  `cwd` there. An executor `cwd` without placeholders is not checked against
  the folder.
- A relative path, a file or a missing folder is refused when you save; on
  Windows the path needs a drive letter or a network share. If the folder is
  gone later, script steps fail with `cwd_refused` and agent or check steps
  with placeholders in their executor `cwd` with `executor_cwd_refused`; the
  relay never falls back to the workspace root.
- A change applies to the steps that start after it, without a restart.
- `COPILOT_PIPELINE_ROOT` in the relay's environment wins over the setting
  (see [Environment variables](https://github.com/oar-sh/oar/wiki/Environment-variables#relay)),
  and Settings then shows it read only.
- Only you set it. Agents and paired relays can neither read nor change it.
  A script this relay runs for a paired relay uses this relay's folder.
- Sessions are not affected: new chats, the file browser and previews keep
  the workspace root.

<a id="agents"></a>

## For agents

Agents work with pipelines through `relay_tool`, on this relay or a paired
one; the details are on [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#pipelines).

- `list_pipelines`: the pipelines, each with its `use` line.
- `read_pipeline`: one pipeline's text, problems, revisions, switches, and
  the pipelines it calls and that call it.
- `update_pipeline`: create, change, activate, delete or revert one.
- <kbd>Added in 0.9.46</kbd> With `script`, `read_pipeline` reads one of the pipeline's
  own scripts and its revisions, and `update_pipeline` creates, changes,
  renames, reverts or deletes one, on the pipeline's edit grant. An agent
  cannot restore a deleted script or empty one's code; on a paired relay
  this needs 0.9.46 or later there.
- `run_pipeline`: start a run; with `wait_seconds` it then answers the run's
  end with its outputs, or *held* with its cards or *paused* as soon as the
  run holds or pauses, or *queued* or *running* when the wait runs out.
- `read_run`: a run, its steps and outputs, and its call tree; or a pipeline's
  runs.
- `control_run`: pause, resume, cancel, stop, retry or send back a run, and
  set a pipeline's switches.
- `step_result`: hand in the result of the agent's own step.

`subscribe` with `pipeline_changed` and `pipeline_step_changed` wakes an agent
when a run of that pipeline or one of its steps changes.

---

<sub>This page mirrors <a href="https://oar.sh/docs/pipelines/">oar.sh/docs/pipelines/</a>. Changes made here are overwritten.</sub>
