<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Verbrauch-pr%C3%BCfen%29-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Check-Usage-%28Ver-consumo%29-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Check-Usage-%28V%C3%A9rifier-la-consommation%29-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E4%BD%BF%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AE%E7%A2%BA%E8%AA%8D%EF%BC%89-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%9F%A5%E7%9C%8B%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Check-Usage%EF%BC%88%E6%AA%A2%E6%9F%A5%E7%94%A8%E9%87%8F%EF%BC%89-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**Check Usage** answers one question: how much of each provider's plan is
left, and when does it refill. It has one tab per provider, with meters for
the limits, their reset times, and folded detail underneath. Use it before you
start a long job, or to see why a turn was refused. It is not the same as the
**🧠** button, which shows how full one conversation's context window is. See
[Context window](https://github.com/oar-sh/oar/wiki/The-context-window).

<a id="open"></a>

## Opening it

Click **📊** in the [conversation header](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons) (its tooltip reads *Check usage*).
<kbd>Added in 0.9.21</kbd> When the header has no room for it, choose **📊 Check Usage** in
the [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu) instead.
It is there with or without a conversation open. It is not in a [shared
read-only view](https://github.com/oar-sh/oar/wiki/Sharing-a-conversation#viewer). The dialog is titled **Plan usage**. Its subtitle counts the
providers that report meters and the next reset, for example `3 providers
reporting · next reset in 2 h 10 min`.

The tabs, in this order:

| Tab | Shown |
|---|---|
| **Copilot** | <kbd>Added in 0.9.30</kbd> While Copilot is switched on |
| **Claude** | Always |
| **Claude Cloud** | Only while Claude Cloud is switched on |
| **Claude API** | <kbd>Added in 0.9.18</kbd> While a Claude API key is saved, also with Claude API switched off |
| **Cursor** | Always |
| **Grok** | Only while Grok is switched on |
| **DeepSeek** | <kbd>Added in 0.9.17</kbd> Only while DeepSeek is switched on |
| **OpenAI images** | <kbd>Added in 0.9.25</kbd> While an OpenAI key is saved, or when image turns cost something this month |

The dialog opens on the tab of the conversation you are in. A Claude Cloud
chat opens on **Claude Cloud**, a Claude API chat on **Claude API**, <kbd>Added in 0.9.25</kbd> an
image chat on **OpenAI images**. It opens on the first tab, **Copilot**, when
no conversation is open, or when the conversation's provider has no tab: an
OpenAI chat with your own key, or a Claude Cloud chat while
Claude Cloud is off. See [OpenAI](#openai).

<a id="card"></a>

## Reading a card

Each card has a title, badges, meters, and folded sections with detail. A
meter is a bar with a percent, a line such as `120 of 1500 used · 1380 left`,
and a reset countdown (`resets in 3 d 4 h`, or a date when it is more than 14
days away). A credit that ends for good reads `expires` instead of `resets`.
The bar is green below 50 percent, changes colour at 50 and at 75 percent, and
turns red at 90. A meter
that is an estimate carries a small *estimated* flag. A limit that is close
carries the provider's own warning word. The card ends with an
`Updated <date> <time> UTC` line and links to the provider's own usage or
billing page.

The badges say what the card is:

| Badge | Meaning |
|---|---|
| The plan name | The plan the provider reports. On Cursor without live bars it reads **Manual allowance**. |
| **Live** | Read from the provider's account |
| **Cached** | The reading of an earlier turn is shown again |
| **From last turn** | The numbers were written by the last turn of this provider |
| **Estimated** | Worked out by OAR, against figures you entered |
| **Partial**, **Unavailable**, **Not configured**, **Error** | Some or none of the card could be filled; the line under the title says why |

The **Updated** time is the time of the reading the meters come from, with two
exceptions: on Cursor it is the last turn OAR booked, and on Grok the last
turn it recorded, even when live bars are shown. A card with nothing to
report has no time.

<a id="charts"></a>

## Charts, on every tab <kbd>Added in 0.9.28</kbd>

Below the meters, before the Tokens sections, each tab draws what this relay's
turns on the provider cost or ran: a **daily chart**, one column per day
stacked by model, and a **split by model** over the same days, one line cut
into every model, each part as long as its share, with each model's amount
and share listed under it, largest first. They come from the same records as
the [Tokens sections](#tokens), by the relay's days.

<a href="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/usage-charts.png?v=0.9.46"><img src="https://oar.sh/assets/shots/usage-charts.light.png?v=0.9.46" alt="OAR Check Usage on the Claude tab: the 7, 30 and 90 days picker above a daily chart of use at API prices stacked by model, with the peak day, the total and each model's total, and below it the split by model as one line with every model listed by amount and share"></picture></a>

**Window**, above the charts, shows the last **7 days**, **30 days** or **90
days**; 30 at first. The choice holds for every tab and is remembered in this
browser, through a refresh, a reopen and a reload.

What a tab charts depends on what the provider reports:

| Tab | Charts | What they show |
|---|---|---|
| Claude API, Grok, OpenAI images | **Daily spend**, **Where the money goes** | The money: Claude Code's estimate for the key, the cost Grok's agent reports per turn, OAR's estimate per image call |
| Claude, Claude Cloud | **Daily use at API prices**, **Where it would go at API prices** | Claude Code's figure at API prices, which the subscription does not charge |
| Copilot, Cursor | **Daily tokens**, **Where the tokens go** | Tokens, because these providers report no cost per turn: fresh input, output, cache writes and cache reads |
| DeepSeek | its own charts | See [DeepSeek's usage card](https://github.com/oar-sh/oar/wiki/DeepSeek#usage-card) |

- Each chart's title names its window, for example *Daily spend, last 30 days*.
  Every chart has the same figures **As a table** below it.
- Both charts show every model, and a model has the same color in both and in
  every window, given by its rank over the 90 days: eight colors, then gray.
  Nothing is folded into **Other models**.
- Above the daily chart, a line gives the peak day and the window's total, and
  its legend gives each model's total, so the figures are there without a
  tooltip. On a narrow screen the columns are taller.
- A day without turns is an empty column. Tokens without a price are named in
  the note, never drawn as $0. A cost tab whose turns carried no cost at all
  charts tokens and says why.
- A window with nothing to chart says, for example, *Nothing to chart in the
  last 7 days.*, so you can pick a longer one. A tab with nothing in 90 days
  has no charts.
- The Copilot tab has a second pair for your own OpenAI key, titled *… — own
  OpenAI key*.
- Counting began with 0.9.20, so until late January 2027 the 90 days are partly
  empty, and the note says since when the tab counts.

<a id="tokens"></a>

## Tokens, on every tab <kbd>Added in 0.9.20</kbd>

Every tab also shows the tokens this relay's turns on that provider ran, in
two sections that are open when the dialog opens:

- **Tokens**: **Today**, **This month** and **All time**, each with the share
  of input the cache served, for example `45% of input from the cache`.
- **Tokens by model, this month**: one row per model, with that model's
  total of today and of all time beside it.

Each figure is split the same way:

```text
in 1.2M · out 340k · cache w 1.1M · cache r 45.3M
```

| Part | What it counts |
|---|---|
| `in` | fresh input: input that did not come from the cache |
| `out` | output |
| `cache w` | cache writes: input written into the provider's cache |
| `cache r` | cache reads: input the cache served |

A figure the provider does not report reads `—`, and the note under the
section says why, for example "OpenAI does not report cache writes.", or
that some turns left it out. `0` always means the provider reported zero. The
note also says since when the tab counts. Days and months follow the relay's
clock and time zone. A tab whose provider has run no turn since then has no
Tokens sections.

A model shows under the name the tab gives it elsewhere. Two model ids with
one name, such as a dated and an undated Claude id, are one row with their
tokens added up; pointing at the row shows the ids.

On the Copilot tab, turns on your own OpenAI key are a group of their own,
**Tokens — own OpenAI key** and **Tokens by model, this month — own OpenAI
key**, never mixed with the plan's figures. On the Claude API and DeepSeek
tabs, the days from before the upgrade to 0.9.20 are copied in once, with
cache writes inside `in`, and the note says until when.

Counting starts when the relay's session workers run 0.9.20. A chat you
delete takes its own token records with it; the daily sums stay. Not counted
are a Copilot compaction that finishes between two turns, and, in the first
turn of a Claude chat resumed in a new process, what its sub-agents spent.
**ℹ️ About OAR** shows each provider's tokens of all time
([The conversation menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#about)).

<a id="refresh"></a>

## Refresh and how fresh the numbers are

The dialog does not wait for every provider. It shows the reading it showed
last time at once (your browser keeps it until you close the browser tab) and
reads only the open tab's provider live. The card says `updating…` next to
its title until the answer is in. A provider the relay has no earlier answer
for is read once as well.

- **Refresh** at the top reads the open tab live. It refreshes nothing else.
- Switching to another tab reads that provider live if its reading is more
  than a minute old.
- The tabs you did not open show the relay's last live answer for that
  provider, so a card is not empty only because you have not looked at it yet.

When a live read fails, the card falls back to what it has, where there is
something:

- **Claude**: the reading of the last Claude turn, with `Live account usage
  could not be read, so this is the reading of the last Claude turn.` and the
  reason. The read gives up after 3 seconds.
- **Copilot** without billing detail: `Detailed billing data unavailable`
  and the reason, with the meters kept. If the quota itself cannot be read,
  the card shows an **Error** with the reason, and no earlier quota.
- **Claude Cloud**, **Cursor**, **Grok**: the spend OAR has counted itself.
- **DeepSeek**: the last balance that was read, with its time, and the spend
  OAR has counted itself.

A card with nothing to show says why in the line under its title and gets an
**Error**, **Unavailable** or **Not configured** badge.

<a id="by-provider"></a>

## By provider

<a id="copilot"></a>

### GitHub Copilot

<kbd>Added in 0.9.30</kbd> The tab is there while Copilot is
[switched on](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch); while it is off the
relay reads nothing from your Copilot account.

The card reads your Copilot account's quota. It uses
`GH_TOKEN` or `GITHUB_TOKEN` from the relay's environment when one is set, and
otherwise the login of `gh` on the relay's machine. Its badges are the plan
name as GitHub reports it and **Live**. It is read live whenever the tab is
refreshed, so it never carries **Cached**.

| Meter | What it is |
|---|---|
| **AI credits** or **Premium requests** | The metered quota of your plan. The label follows what GitHub meters for the plan. |
| **Plan quota** | The plan's own allowance, in the same unit |
| **Chat & completions** | A smaller meter. `Included with your plan` when it is unlimited. |

Each meter shows used, allowance, what is left and the reset date. GitHub
reports a calendar day, and OAR counts it from midnight UTC.

Folded sections add:

- **Billed usage this period**, **By model** and **By product**: what the
  period cost, in dollars. They appear only when your GitHub token may read
  personal billing; a plain `gh` token often may not, and the meters are
  complete without them.
- **Last SDK worker turn**: the AI credits that one turn
  spent, its input, output and context tokens, model calls and overage, with
  the model and how long ago it was captured. It is one turn's numbers, not a
  running total, and it disappears after seven days.

The line under each Copilot reply (`+N` credits, `month N% left`) belongs to
that one turn; the card is the account's current state. See
[GitHub Copilot](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#usage).

<a id="claude"></a>

### Claude

The Claude card shows the limits of your Claude subscription as meters:

| Meter | What it is |
|---|---|
| **Current session (5 h)** | A 5-hour window, only when Claude reports one for your account |
| **Weekly limit** | The weekly window of the whole plan |
| **Weekly** plus a model or product name, such as **Weekly Fable**, **Weekly Sonnet**, **Weekly Opus** or **Weekly (OAuth apps)** | The per-model and per-product weekly windows, when your plan has them |
| **Extra usage credits** | Spend on extra usage against its monthly limit, or `Extra usage is disabled for this account` |

Each meter shows how much of its window is used and when it resets, for
example *57% used · resets in 2 d 6 h*, with the percentage beside its name. Under its title the
card names the signed-in Claude account (see [what the dialog shows about
you](#privacy)). Folded sections show **Latest session totals** (cost, API
and wall-clock time, lines changed), **By model (session)** with tokens, and
**What is driving usage** for the last 24 hours and 7 days. The last one is
approximate: it is counted from transcripts on the relay's machine only.
<kbd>Added in 0.9.32</kbd> That count is slow, so it no longer runs at the end of every
turn: at most every half hour the relay has one Claude worker run it in a
Claude Code process of its own, and the card keeps its result for up to an
hour.

There are two sources, and the badge says which one you see:

- **Last turn.** Without Claude Cloud, the numbers are read from the live
  session at the end of a Claude turn. The relay never starts a hidden turn
  to refresh them, so the reading is as old as your last Claude turn, and the
  badge reads **Cached**. Before the first turn, the card says that no usage
  was captured yet. A session that signs in with an API key or a third-party
  provider has no plan limits, and only shows its session cost.
  <kbd>Added in 0.9.32</kbd> A turn that could not read every limit, because the read
  timed out or the answer left a window out, keeps the bars of the turn
  before: such a bar stays, with a note saying how old it is, until its
  window resets. A bar past its reset is not drawn. A reading that says the
  login has no plan limits, or is another plan, replaces the bars at once. A
  card without bars says why.
- **Live** <kbd>Added in 0.9.7</kbd>. With [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud)
  switched on, the limits are read from the account when the dialog reads the
  Claude or Claude Cloud tab (kept for a minute), with no turn involved. The
  card gets a **Live** badge, the provider's warning word on a limit that is
  getting close, **This week by product** (Claude Code, chats and the other
  products as shares of the week) and the organization's **Prepaid credits**
  when there are any. Limit resets are shown on claude.ai only; the
  card links there.

A turn that hits a limit is paused and carries on after the reset. See
[When a usage limit is reached](https://github.com/oar-sh/oar/wiki/When-a-usage-limit-is-reached).

<a id="claude-cloud"></a>

### Claude Cloud

The **Claude Cloud** tab appears only while the **Enable Claude Cloud for New
Chat** switch is on under [**Settings → Providers → Claude Cloud**](https://github.com/oar-sh/oar/wiki/Settings#providers). The switch
is also what allows the relay to read the account's figures with the Claude
CLI's login. See [Claude Cloud](https://github.com/oar-sh/oar/wiki/Claude-Cloud#usage).

The card has:

- a meter per dollar credit the account holds: used, left, and when it
  expires;
- **Cloud spend (OAR sessions)**: the cost Anthropic reports per cloud
  session, added up over the cloud conversations this relay still has. When
  you open the dialog from a cloud chat, the folded section also shows that
  chat's own cost;
- **Latest cloud session report**: its reported cost and times, and **By model
  (latest cloud session report)** with tokens.

These are Anthropic's reported costs, not a billing statement, and sessions
started elsewhere are not counted. A credit that is offered but not claimed
yet is mentioned with a link to claude.ai. Cloud turns spend the cloud credit
first; without one they count against the Claude limits on the Claude tab. If
the account cannot be read, the card says `The account usage could not be
read, so a cloud credit is not shown.` and keeps the spend it knows.

<a id="claude-api"></a>

### Claude API <kbd>Added in 0.9.18</kbd>

The **Claude API** tab is there while a key is saved in [**Settings → Providers
→ Claude API**](https://github.com/oar-sh/oar/wiki/Claude-API#api-key), also with Claude API
switched off, so the month's spend stays in view. Its card is about money: what
this relay's turns on the key are estimated to have cost today and this month,
per model, and a **Monthly cap** bar when a cap is set. <kbd>Added in 0.9.20</kbd> Its
tokens are in the [Tokens sections](#tokens), with cache writes apart. The
figures are Claude Code's own estimate from its price table; the Console's
billing page, linked from the card with **Console billing**, has the real ones
and the balance. A model Claude Code has no price for shows `no price known`,
never $0. The badge reads **From last turn**.

Everything on the card is explained on
[Claude API](https://github.com/oar-sh/oar/wiki/Claude-API#usage-card), with the [monthly
cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap).

<a id="cursor"></a>

### Cursor

Cursor does not tell OAR what your plan includes, so the card has two
sources and says which one it used. Settings, pools and the token are
described on [Cursor](https://github.com/oar-sh/oar/wiki/Cursor#usage). While Cursor is off, the
card reads `Cursor is not enabled in provider settings.`

- **Spend from OAR, an estimate.** After each turn OAR books the agent's billed
  spend to the current billing cycle, in the **Cursor Models** or **Other
  Models** pool by the model that ran it. A third, **Unclassified**, appears
  only when there is spend OAR cannot attribute. Against the monthly allowance
  you entered for a pool, the meter shows used and left; without one it shows
  spend only. The meters measure the raw model cost; the folded sections list
  what Cursor actually charged, which is often $0.00 for plan-included use.
  The badges read **Manual allowance** and **Estimated**, and the card links
  to Cursor's Spending dashboard, which is authoritative.
- **Live plan bars, from the dashboard.** With a dashboard session token, the
  card adds **Plan usage (total)**, **Auto + Composer** and **API** bars read
  live from Cursor, a plan badge with the plan name, a **Plan (live)** section
  with included and on-demand spend, and the cycle's real dates. The badge
  becomes **Live** and the pool meters step back to secondary. If Cursor
  rejects the token, or none is found, the card says so and falls back to the
  estimates.

<a id="grok"></a>

### Grok

The **Grok** tab appears only while Grok is switched on. Settings are on
[Grok](https://github.com/oar-sh/oar/wiki/Grok#usage).

- **Weekly plan usage** is a live percentage with the reset time, read with
  the Grok CLI's login on the relay's machine, with each product's share when
  the account reports it. A plan with another period reads **Plan usage** and
  the period. Without a CLI login, or when the account reports no such figure,
  the bar is missing. <kbd>Added in 0.9.32</kbd> The card then says why: Grok is not
  logged in on the relay, xAI refused the request for this login (most likely
  no subscription, or an expired login), the request failed or timed out, or
  xAI answered in a format OAR does not know, with when it last tried.
- **Estimated monthly spend** appears when you enter a **Monthly allowance
  (USD)** under **Settings → Providers → Grok**. It compares OAR's own tally of
  Grok turns with your budget, and is marked as an estimate. Grok reports no
  dollar balance. The badge reads **Estimated** when no live figure is shown.
- **Latest turn** and **By model (last turn)** come from the agent's report of
  its last turn: cost (an estimate), model, tokens and API time. **Current
  cycle (local)** sums the Grok turns of this relay since the billing reset.

With neither a live figure nor a turn yet, the card says that no Grok usage
was captured.

<a id="deepseek"></a>

### DeepSeek

<kbd>Added in 0.9.17</kbd> The **DeepSeek** tab appears only while DeepSeek is switched
on. Its card is about money, not limits. It shows the account's balance, read
with the saved key, and what the DeepSeek turns on this relay have cost, which
OAR estimates from DeepSeek's published prices. Turns made with the same key
elsewhere are not counted. The card draws a balance bar, the daily spend of
the last 7, 30 or 90 days as the [Window](#charts) picker chooses
<kbd>Added in 0.9.28</kbd>, where the money goes per model, and a monthly budget bar
when you set a budget. It links to DeepSeek's usage page and to its top-up
page. On the days of a usage export you import on the DeepSeek settings tab,
it shows DeepSeek's own figures instead of the estimate; see [Import usage
export](https://github.com/oar-sh/oar/wiki/DeepSeek#import-usage-export).

Everything on the card is explained on
[DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#usage-card), with the [monthly
budget](https://github.com/oar-sh/oar/wiki/DeepSeek#monthly-budget), the [starting
balance](https://github.com/oar-sh/oar/wiki/DeepSeek#starting-balance), and how [the
estimate](https://github.com/oar-sh/oar/wiki/DeepSeek#estimate) is made and what it leaves out.

<a id="openai"></a>

### OpenAI with your own key

OpenAI with your own key has no tab of its own: OAR does not meter its spend,
and the provider's own dashboard shows it. <kbd>Added in 0.9.20</kbd> Its tokens are on the
**Copilot** tab, under **Tokens — own OpenAI key** ([Tokens](#tokens)). From an
OpenAI chat, **Check Usage** opens on the first tab, **Copilot**, and you can
switch to any other.
OpenAI turns have no usage line under the reply either. See
[OpenAI](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image).

<a id="openai-images"></a>

### OpenAI images <kbd>Added in 0.9.25</kbd>

What [image turns](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-costs) cost this relay, as
OAR prices them, and its [daily cap](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#daily-cap). The
day is the relay's local day.

- **Today**, a bar of today's spend against the cap, the image turns still
  running included, with a mark at 80 %. Without a cap the card says `No daily cap is
  set for OpenAI images on this relay.`
- **This month** and **Daily cap** (*No cap* for 0).
- **In progress**, **Estimated** and **Unknown price**, when there are any:
  the tries running now, the tries booked at an estimate because OpenAI
  reported no usage, and the tries of a model OAR has no price for.
- **Past the cap today**: *Not allowed*, or *Allowed since 14:05* after you
  allowed image turns past the cap for today.
- **This chat**, opened from an image chat: what its pictures cost.
- From 80 % on, a message such as `Today's OpenAI image spend: USD 4.10 of
  5.00.`, and once the cap is reached what that means.

A **Cap reached** or **Allowed today** badge sits by the card's title. The
card follows each image turn as it ends, without a refresh. Its link
**OpenAI usage** opens OpenAI's own usage page, which has every request on the
key.

<a id="summary"></a>

### Summary

| Provider | Numbers come from | Needs extra setup |
|---|---|---|
| GitHub Copilot | Live quota of the account; the last SDK turn as a detail | A GitHub login (`gh`) or `GH_TOKEN` / `GITHUB_TOKEN`; a token that may read billing for the billed-usage sections |
| Claude | The last Claude turn; live from the account with Claude Cloud on | The Claude Cloud switch, for live limits |
| Claude Cloud | Live account credit; Anthropic's reported cost for cloud chats | The Claude Cloud switch |
| Claude API | Claude Code's estimate of this relay's turns on the key | The API key; a monthly cap on the Claude API tab, if you want that bar |
| Cursor | Estimate from OAR's own tally, against your allowances; live bars with a dashboard token | The pool allowances, and a token on hosts without the Cursor app |
| Grok | Live weekly plan usage when the account reports it; last turn; an estimate against your budget | The Grok CLI login, and a monthly allowance for the estimate |
| DeepSeek | The live account balance; an estimate of this relay's DeepSeek spend from DeepSeek's prices, or DeepSeek's own figures on the days of an imported usage export | The API key; a monthly budget and a starting balance on the DeepSeek tab, if you want those bars |
| OpenAI (own key) | Tokens only, on the Copilot tab | None |

<a id="privacy"></a>

## What the dialog shows about you

The dialog can be on screen while you share your screen, so this is the full
list of what it shows about you.

> [!WARNING]
> **The Claude card prints your e-mail address**
>
> Under its title the Claude card shows the e-mail address and plan of the
> Claude login on the relay's machine, for example `you@example.com · max`, or
> `Not logged in`. It appears when the Claude card is read, so it is on screen
> whenever that tab is open. Close the dialog or switch to another tab before
> you share your screen.

- **Plan names.** Each card's badge shows the plan the provider reports, such
  as the GitHub Copilot, Claude or Cursor plan.
- **Spend and usage.** Dollar amounts, credits, percentages, model names, token
  counts, on Claude Cloud this chat's cost, and on DeepSeek the account's
  balance. The Claude API card shows no balance. Claude's prepaid credits are
  the organization's.
- **Nothing else.** No card shows an API key, a login token or a session token,
  and no card shows a GitHub or xAI account name. The Cursor dashboard token
  and the Claude CLI's login stay on the relay.

Every figure is for the account the relay uses. The estimates count only
turns that ran on this relay; the live bars are the account's.

<a id="agents"></a>

## What agents see

An agent can read the same figures with the `usage` action of
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#usage), on its own
relay or a [paired](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing) one: per provider its status, plan name, meters (used,
allowance, remaining, utilization, reset time), the card's message and notes,
the rows of the folded sections, and whether a Claude usage limit has paused
turns there. It asks for every provider live, so it can take a few seconds.

The agent gets less than you do. It sees no account name, no e-mail address
and no links, so the Claude account line never reaches it, and a text that
holds an address or a long token-like string has it replaced by `[address]`
or `[hidden]`. Providers that are not set up come back with that status. Each
text is cut at 300 characters, and the reply holds at most 12 providers, 12
meters per provider and 8 detail sections.

---

<sub>This page mirrors <a href="https://oar.sh/docs/usage/check-usage/">oar.sh/docs/usage/check-usage/</a>. Changes made here are overwritten.</sub>
