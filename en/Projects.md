<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Projekte-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Proyectos-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Projets-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E9%A1%B9%E7%9B%AE-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E5%B0%88%E6%A1%88-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

A project holds a plan: milestones, the slices of work in each, and the
sessions that work on them. Agents read it with
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#projects), take the
next slice that is ready, and mark their work implemented and verified, with
the commit checked. You follow it all in **📁 Projects** and on each
project's page.

Typical uses:

- **A release in slices.** "Take the next ready slice of walnut, implement it,
  and mark it implemented with the commit."
- **A second pair of eyes.** "Verify the slices of walnut another session
  implemented, and check each commit."
- **Work on two machines.** A project kept on one relay is read and updated by
  agents on a paired relay too, and it can move there whole.
- **A project you already have.** <kbd>Added in 0.9.36</kbd> Import it: a session reads
  its folder and git history into a draft you confirm.

<a id="view"></a>

## The Projects view

**📁 Projects** opens the list of projects in the transcript's place, like
the Inbox: this relay's projects first, then each paired relay's. One tap on
it always opens the list, and the button shows while it is open.
<kbd>Added in 0.9.42</kbd> It is among the [conversation header's icons](https://github.com/oar-sh/oar/wiki/The-conversation-menu#icons),
right after **📊**, and in the **︙** menu after **📊 Check Usage** when the
header has no room for it, with a conversation open or none. While Projects
shows, the header holds only **📁**, a **✕** and **︙**; the **✕** closes
Projects as Back does. Before 0.9.42 **📁 Projects** was in the sidebar's
header, beside **📋 Status** and **📥 Inbox**.

- **A row** shows the project's name, its state ("Active", "Paused until …",
  "Done", "Draft"), the current milestone, a bar with its progress ("3 of 8
  verified") and how many verified slices still wait for their commit check.
  <kbd>Added in 0.9.36</kbd> It also shows how many warnings the project has ("⚠ 2
  warnings"), also for a paired relay's project. The current milestone is the
  first open one, never a parked one, and the progress leaves out the slices
  of parked milestones.
- **A paired relay's projects** are read-only here. <kbd>Added in 0.9.36</kbd> Each has
  its own **Open there**, which opens that project's page on its relay; a
  paired relay with no project listed here has one **Open there** to its page
  instead. A project that moved to another relay says so on its page here,
  and its **Open there** opens it on that relay. A relay that does not answer
  within a few seconds shows as not reachable, and one that runs an older OAR
  says so. Drafts and archived projects of a paired relay are not listed.
  <kbd>Added in 0.9.44</kbd> That relay is each of its projects' home: the row says
  **Home:** with the relay's name, and you change the project on the home's
  own page, never from this list. Each paired relay's heading has the
  [dot of **Settings → Relays**](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing#status)
  and says **Online**, or its state and when it was last seen, such as
  *Offline · last seen 5 min ago*. A relay that is not reachable says when it
  was last seen, when that is known.
  <kbd>Added in 0.9.45</kbd> With that relay on 0.9.45 or later, a tap on one of its
  projects opens the project's page here, read from there, with **Open
  there** beside it; see [A paired relay's project here](#remote-page).
- **Show archived** adds this relay's archived projects.
- <kbd>Added in 0.9.46</kbd> **The list's order** is your own. **Order: Manual** in the
  toolbar switches to **Order: A–Z** (by name), **Order: Z–A** and back. In
  manual order, drag a row to another place in its relay's list (on a phone,
  a long press lifts it; Esc leaves it where it was), or use its **⋮**:
  **Move to top**, **Move up**, **Move down**, **Move to bottom**. A row with
  the focus moves with Alt+↑ and Alt+↓. A paired relay's rows move too. The
  order is kept in this browser, per relay; a new project joins at the
  bottom. Sorted A–Z or Z–A, a row does not drag: a press says
  *Sorted by name. Switch the order to Manual to move projects.*
- **Import a project** <kbd>Added in 0.9.36</kbd> in the view's toolbar starts an
  [import](#import).

Switching to another app and back, or the connection dropping and returning,
leaves Projects and the project you have open as they are; the page updates
in place with the same milestones open. Leaving Projects, with Back, with
its button or <kbd>Added in 0.9.42</kbd> with the header's **✕**, shows the session's
conversation again.

<kbd>Added in 0.9.37</kbd> **Projects remembers where you were.** This browser remembers
the project whose page was open when you left Projects, and **📁 Projects**
opens at it again, also after a reload or a relay restart. Leave a project
with **← Projects** or Back, and Projects opens at the list next time. A link
to a project wins over it, and a remembered project that is gone, archived or
moved opens the list instead. If the relay does not answer, the list shows
this time and the project is tried again next time.

<kbd>Added in 0.9.42</kbd> **Projects opens where it was left.** A project's page and the
project list keep their scroll position in this browser, per relay and
project, and come back to it once the page has painted.

<a id="link"></a>

### A link to a project <kbd>Added in 0.9.36</kbd>

`?project=<project id>` after the relay's address opens OAR at that
project's page. The session that would have opened anyway, the one the link
names with `conv=` or your last one, is where **Projects** and Back take you
after it. A link naming no project here, such as `?project=.`, opens the
list and says so. A relay running an older OAR opens your last session
instead.

<kbd>Added in 0.9.38</kbd> A link may name the project by its key. The page it opens
remembers the same as the page opened from the list: the milestones opened
or closed, the slices unfolded and the last visit are kept once per project.
What a page opened by a link kept before joins them when you next open it,
and where the two disagree on a milestone, the list's page wins.

<a id="page"></a>

## A project's page

A tap anywhere on a project's row opens its page in the list's place;
**← Projects** goes back to the list. <kbd>Added in 0.9.36</kbd> **← Projects** and
**🔄** stay at the top while the page scrolls under them; on a phone or a
window up to 680 pixels wide each is a full finger's size. <kbd>Added in 0.9.42</kbd> The
pinned bar holds **← Projects**, the [funnel](#filter), **⚙** for the
[project settings](#settings) on a project of this relay, and **🔄**, which
refreshes the page; before 0.9.42 it was a button named **Refresh**.
<kbd>Added in 0.9.46</kbd> **+ Add milestone** sits beside **← Projects** (a **+**
alone on a phone); see [Changing a project on its page](#edit). Back goes from the
page to the list, then to where you opened Projects from. The page has five
parts:

- **Milestones**, the current one open. <kbd>Added in 0.9.37</kbd> A milestone you
  closed stays closed and one you opened stays open: this browser remembers
  it, per project. Each slice shows its state, the session that owns it, its
  commit and the commit check. A check that could not answer yet has
  **Check again**. See [Slices and milestones](#slices).
- **Waiting on you**: the slices to verify, with **Verify** and **Reject**, and
  the questions, asks and plans the project's sessions are waiting on. A
  paired relay's cards show only their kind, slice and age, never their text,
  with **Open there**.
- **Running now**: the sessions that carry the project, here and on paired
  relays, working ones first. A paired relay that does not answer is shown as
  it last answered, with when. <kbd>Added in 0.9.45</kbd> The sessions of the
  [session groups attached](#group) to the project come after them, here and
  on paired relays, each with its group's name as a small label; archived
  sessions are left out. A paired relay's rows that are not current are
  greyed, a working one reads *was working*, and a relay whose last answer is
  too old shows only *not reachable since …*. <kbd>Added in 0.9.47</kbd> A session that
  waits on a running background task after its turn counts as working and
  reads *working: waiting on* with the task's description (only its kind
  when the description is its command line).
- **Usage** <kbd>Added in 0.9.36</kbd>: the tokens and cost of the turns the project's
  sessions ran. See [Usage](#usage).
- **Changes**: who changed what, newest first, and how many changes came since
  your last visit.

Opening the page and **🔄** ask the paired relays; a change while it is
open reloads it from this relay. A draft or archived project's page is
read-only. <kbd>Added in 0.9.36</kbd> The page's head shows the project's
[warnings](#warnings).

<kbd>Added in 0.9.42</kbd> The page filters from its pinned bar, and each milestone
filters its own slices; see [Filtering the page](#filter). You reorder slices
and milestones by dragging them; see [Reordering](#reorder).

<kbd>Added in 0.9.40</kbd> You change the plan on the page itself: each milestone and
each slice has a **⋮** menu. See [Changing a project on its page](#edit).

<a id="filter"></a>

### Filtering the page <kbd>Added in 0.9.42</kbd>

**The page's funnel** sits in the pinned bar beside **← Projects**, so the
list can be filtered at any scroll position. It opens a small popover:

- **A search field** filters as you type, over milestone titles and keys and
  slice keys, titles and owner sessions, and opens the milestones it finds.
  The search is not kept.
- **All**, **Unfinished** (open and parked) or **Finished** (closed)
  milestones, each with its count. This browser keeps the choice per
  project. Under **Unfinished**, open milestones stay even when all their
  slices are verified.
- While the list is filtered, the funnel lights up with the number of
  milestones left out.

Before 0.9.42 the page's head had **Hide finished** for the closed
milestones. A **Hide finished** that was on reads as **Unfinished**.

**A milestone's funnel** sits beside its **⋮**, shown when it has slices. Its
popover has a search over slice keys, titles and owner sessions, and the six
states, **Planned**, **Ready**, **In progress**, **Implemented**, **Verified**
and **Dropped**, with their counts, **All** and **None**.

- The funnel lights up with the number of slices left out. The milestone's
  progress still counts every slice, and with none left it says *No slice
  matches*.
- This browser keeps the states per project and milestone; the search is not
  kept.
- The page's own funnel applies as well. A slice the Inbox opens shows even
  when a funnel leaves it out.

<a id="reorder"></a>

### Reordering <kbd>Added in 0.9.42</kbd>

Drag a slice by its head to another place within its milestone, or a
milestone by its head to another place among the milestones. On a phone, a
long press lifts it and a move drags it. A line shows where it lands, and Esc
or a drop outside the list leaves it where it was. The new order shows at
once and is saved on the relay.

- **A closed milestone** and its slices stay put.
- <kbd>Added in 0.9.46</kbd> **While the list is filtered**, by a funnel or the
  search, a row still moves: it lands right next to the row you drop it at
  (before the first one shown, or after the last), and the rows left out
  keep their order among themselves. Before 0.9.46 nothing moved while the
  list was filtered. Under **Unfinished** the closed milestones left out
  keep their places.
- **A list someone else changed meanwhile** is not overwritten: the page says
  so and reloads.

<a id="edit"></a>

### Changing a project on its page <kbd>Added in 0.9.40</kbd>

**A milestone's ⋮** sits in its head:

- **Rename…** changes its title, goal and key. A closed milestone keeps its
  key.
- **Close** closes it. It is off, with the reason under it, while slices of
  the milestone are open or a verification waits on you.
- **Reopen** opens a closed milestone again.
- **Park** or **Unpark** sets it aside or takes it back; see
  [Parked milestones](#parked).
- **Add slice…** adds a slice to it, with its key, title, notes, and planned
  or ready, while the milestone is not closed.

**+ Add milestone** <kbd>Added in 0.9.46</kbd> sits in the page's pinned bar, a **+**
alone on a phone; before 0.9.46 **Add milestone** ended the list of
milestones. It is not there on a read-only page, nor where the project's
home relay does not let this relay add one. The new milestone opens with its
**⋮** focused and scrolls into view.

<a href="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header.light.png?v=0.9.46" alt="A project's page in OAR, scrolled down a little: the pinned bar on top with ← Projects, + Add milestone, the funnel, ⚙ and 🔄, over Milestones and progress with the first milestone open"></picture></a>

<a href="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46"><picture><source media="(prefers-color-scheme: dark)" srcset="https://oar.sh/assets/shots/project-page-header-mobile.png?v=0.9.46"><img src="https://oar.sh/assets/shots/project-page-header-mobile.light.png?v=0.9.46" alt="The same project's page on a phone: the pinned bar with ← Projects and a + alone for Add milestone, then the funnel, ⚙ and 🔄"></picture></a>

<kbd>Added in 0.9.46</kbd> **Where a new milestone or slice goes.** At the bottom of its
list, or at the top when **⚙️ Settings → General → Projects** says Top
(**New milestones** and **New slices** apart; see
[Settings](https://github.com/oar-sh/oar/wiki/Settings#general-projects)). This holds for the
page, for agents and for pipelines alike, and the relay that keeps the
project decides. A place an agent names (`after`) always wins, a slice moved
to another milestone still goes last, and an import keeps the order it read.
Several adds of one agent call stay one block in their given order. The
current milestone and the next slice an agent is given follow the list, so
with Top a new open milestone becomes the current one.

**A slice's ⋮** sits beside its head:

- **Edit…** changes its title, notes and spec, and planned or ready while it
  is one of the two.
- **Reopen…** reopens a verified slice; see [Reopening a verified
  slice](#reopen).
- **Move to milestone…** moves it; see [Moving a slice](#move-slice).
- **Drop…** drops it and asks why.
- **Restore to planned** takes a dropped slice back as planned.
- <kbd>Added in 0.9.44</kbd> **Release claim…** gives a slice in progress that a session
  holds back to ready; see [Releasing a claim](#release-claim).

Each link of a slice has a **Remove** that asks first.

- **Every change goes with the version the page showed.** When the project
  changed meanwhile, the dialog closes, says so, and the page reloads.
- **On a phone** every menu and dialog fits the screen. **Esc** or **Cancel**
  gives the **⋮** the focus back.
- <kbd>Added in 0.9.42</kbd> **The menu buttons** of a milestone and of a slice are both
  **⋮**, at one size; before 0.9.42 they were **…**. A tap beside a head's
  funnel or **⋮** no longer folds or unfolds it.
- <kbd>Added in 0.9.41</kbd> **A second click on a ⋮** closes its menu; before, it
  opened the menu again.
- **A known issue:** on a phone, the **⋮** buttons and a milestone's funnel
  are smaller (24 × 38 pixels) than the page's other touch targets of 44
  pixels.

<a id="slices"></a>

### Slices and milestones <kbd>Added in 0.9.36</kbd>

- **Folded slices.** Every slice starts folded to one line: its state, key,
  title, "waits on you" and owner session, and also its spinner while a
  session works on it and its **⚠** badge with the count of its warnings. A tap on its head, or Enter or
  Space, shows its commit, the commit check with **Check again**, its
  warnings, note and links. <kbd>Added in 0.9.40</kbd> **Reopen** and **Move to
  milestone…** are in the slice's [**⋮** menu](#edit); before, they were
  buttons in its folded body. This browser remembers the slices you
  unfolded, per relay and project, across reloads and later visits. A folded
  slice whose commit check failed, or that waits on you, shows a **!** in its
  head.
- **Warnings on a slice.** A slice with warnings has a badge with their count
  right after its state, and says each one under its title.
- **What runs now.** A slice in progress shows a small spinner while a session
  works on it, on this relay or a paired one. <kbd>Added in 0.9.42</kbd> An implemented
  slice shows the spinner too, labelled *Being verified*, while a session
  other than its implementer or claimer works in it; it stays under
  **Implemented** in the milestone's funnel. A milestone shows a spinner while
  one of its slices does, and a green check once it is closed or all its
  slices that are not dropped are verified. The marks come and go as turns
  start and end; a paired relay's sessions update on **🔄**. With reduced
  motion the spinner is a still dot, and the marks never shift the row.
- **A progress bar per milestone**, folded or not.
- <kbd>Added in 0.9.44</kbd> **Fold all / Unfold all**, a button in each milestone's
  head, folds every slice of that milestone, or unfolds them all when all are
  folded. This browser remembers it, as it does a slice's own fold.
- **parked** in a milestone's head marks a [parked milestone](#parked).
- <kbd>Added in 0.9.37</kbd> **Move to milestone…** in a slice moves it to another
  milestone of the project. See [Moving a slice](#move-slice).
- <kbd>Added in 0.9.40</kbd> **merged** beside a slice's state says that its commit has
  reached the project's target branch; **merged?** while that check is
  pending. See [The merged mark](#merged).

<a id="merged"></a>

### The merged mark <kbd>Added in 0.9.40</kbd>

Whether a slice's commit has reached the project's target branch is a mark of
its own, beside its state and apart from verified.

- **By itself.** When a verified slice's commit check answers ok, the relay
  sets the mark.
- **By an agent.** A session with the right to plan sets it on an implemented
  or verified slice of a project with a repository. The relay checks the
  commit as for a verify: ok is stored, pending is stored as pending and
  shows as **merged?**, and a commit that is missing or not on the target
  branch is refused.
- **It stays** when the slice is reopened.

<kbd>Added in 0.9.48</kbd> **A slice's own target branch.** Work meant to stay on another
branch than the project's can name its own target branch on the slice
(`target_branch`, set by an agent with the right to plan). Its verified and
merged checks then run against that branch, and a refusal names the branch it
checked. Changing it withdraws a verification that waits on you. The slice's
details on the project's page show the branch when it differs from the
project's. A project's home relay older than 0.9.48 refuses it, and **Check
again** says when an older relay checked the project's branch instead,
storing nothing.

<a id="move-slice"></a>

### Moving a slice to another milestone <kbd>Added in 0.9.37</kbd>

**Move to milestone…** in a slice (<kbd>Added in 0.9.40</kbd> in its **⋮** menu) asks for the milestone, an open or a parked
one of the same project, and the place in it: at the end, or after one of its
slices. A parked milestone is marked as counting nowhere. **Esc** or
**Cancel** leaves it. The page then opens that milestone and shows the slice
there.

- **The slice keeps everything:** its id, state, history, links, checks, usage
  and dependencies.
- **A closed milestone** on either side refuses the move. The button is not on
  a slice of a closed milestone, nor when the project has no other open or
  parked milestone.
- **When the slice or that milestone changed** since the page was drawn,
  nothing moves and the page is drawn again.
- **The project's changes** read a move as "Slice parser moved from m1 to m2".
  A milestone a move leaves empty stays open; only you close an empty
  milestone.

Agents move slices too, with the right to plan milestones and slices; see
[What needs your leave](#rights).

<a id="reopen"></a>

### Reopening a verified slice <kbd>Added in 0.9.36</kbd>

A verified slice has **Reopen**, for you only. It asks whether the slice goes
back to in progress or to implemented, and why, in up to 4,000 characters.
<kbd>Added in 0.9.40</kbd> It is **Reopen…** in the slice's [**⋮** menu](#edit), and the
Inbox's **Reopen** opens the same dialog.

- The slice loses its verified commit and its commit check. The project's
  changes keep both with your reason, which the slice's history line shows.
- The daily check of the old commit stops, and a later verify checks its own
  commit.
- A slice that changed meanwhile is not reopened; the page says so and shows
  it as it is now.
- <kbd>Added in 0.9.38</kbd> **The agents that worked on it are told.** The session that
  implemented the slice and the one that verified it (on a slice you verified,
  the session that asked you to) get a message with the slice, its new state
  and your reason, on a paired relay too. A notice says how many were told:
  those on a paired relay as being told, archived ones as not told. Until the
  slice is verified again or dropped, it says **Reopened by the owner** under
  its title.

Agents and paired relays cannot reopen a slice.

<a id="release-claim"></a>

### Releasing a claim <kbd>Added in 0.9.44</kbd>

A slice in progress that a session holds has **Release claim…** in its
[**⋮** menu](#edit), for you only. It names the session and asks why; the
reason is optional. The slice goes back to ready, for any session to take.

- **The project's changes** read it as "parser: In progress → Ready: claim
  released by the owner", with your reason after a colon.
- **When the slice changed** since the page was drawn, nothing is released;
  the page says so and shows it as it is now.
- **A session's claims end with it.** When a session is archived or deleted,
  its claims end: on this relay at once, and on a paired relay as soon as that
  relay answers, however long that takes. The changes then read "claim
  released: session archived", or "deleted" for a deleted session. Claims on
  a project that is moving, done or archived stay, and on a paired relay only
  claims made from 0.9.44 on end.
- **A relay on 0.9.43 or older** that keeps the project gets the release of a
  session's claims only once it runs 0.9.44.

<a id="parked"></a>

### Parked milestones <kbd>Added in 0.9.36</kbd>

An agent can park a milestone to set it aside for later, and unpark it again,
with the right to close, park and unpark milestones (see
[What needs your leave](#rights)). <kbd>Added in 0.9.40</kbd> You park and unpark one
with **Park** and **Unpark** in the milestone's [**⋮** menu](#edit); before,
the page had no switch for it.

- A parked milestone counts nowhere: its slices are left out of the project's
  progress, though its own line still shows its count. It is never the current
  milestone, and an agent asking for the next slice is not given one of its
  slices.
- Its slices do not warn as stale; their commit and dependency warnings stay.
- It cannot be closed while parked.
- The page shows **parked** in the milestone's head, and its changes say who
  parked and unparked it.

A relay on an older OAR leaves a park out, and refuses a project with a parked
milestone that moves to it.

<a id="usage"></a>

### Usage <kbd>Added in 0.9.36</kbd>

The **Usage** part shows the tokens and cost of the turns the project's
sessions ran: in all, per milestone, per slice, and per week for the last
eight weeks.

- A milestone is the sum of its slices. A milestone or slice shows only when it
  has counted turns; a week since counting began shows even without any.
- Turns of a session that carries the project but no slice count in the total
  and under **Without a slice**, never toward a milestone; so do turns filed
  under a slice that is gone from the project.
- Under the tables, each relay's share. A paired relay that does not answer
  shows its last known values and their time, and one that runs an older OAR
  says it needs a newer one.
- Costs on a subscription, Claude and Grok, are estimates and say so; a Grok
  cost cannot be told apart from one on an API key. Turns without a cost are
  counted and said.
- A turn split across slices or weeks counts once in each line it touched and
  once in the totals, so the lines' turns may add up to more than the total,
  while tokens and cost add up.

A turn counts where it ran, under the project and slice its session carried
when the relay first heard of the turn; moving the session later leaves it
there. A week is the Monday-to-Sunday week of the relay's own day. Counting
starts with OAR 0.9.36: earlier turns are not counted, and the page says
since when. The page reads usage when it opens, on **🔄** and on a
change to the project, not with each turn.

<a id="warnings"></a>

### Warnings <kbd>Added in 0.9.36</kbd>

The page's head shows how many warnings the project has and what each says,
with the slice it is about. The relay works them out each time the project is
read; nothing is stored. A project warns when:

- a slice is in progress with no activity for the project's stale days, 3
  unless set in **Project settings**. Activity is a change to the slice, a note or link
  by the session that claimed it, and a reply of a session that carries the
  slice, here or on a paired relay as it last answered; a turn running now
  counts. After you resume a paused project, the days count from the resume;
- a slice is implemented and not verified for as many days;
- a verified slice's commit check failed or is still pending, only with a
  repository. <kbd>Added in 0.9.38</kbd> Still pending 2 hours after the verify, it
  becomes "commit check still pending" (`commit_pending`), and the Inbox
  lists it (see [A commit check still pending](#commit-pending));
- a verified commit is no longer on the target branch. The slice stays verified
  and keeps counting in the progress;
- a slice in progress depends on a slice that is neither verified nor dropped;
  a dependency that no longer exists is fine;
- <kbd>Added in 0.9.38</kbd> a verified slice depends on a slice, in any milestone, that
  is not verified (`verified_before_dependency`); a dropped one counts, one
  that no longer exists does not. It goes once they are verified or the
  dependency is removed, and comes back when one of them is reopened;
- <kbd>Added in 0.9.38</kbd> you reopened a verified slice and it has not been verified or
  dropped since (`reopened`). Its text says the state now: "waits for a
  checker" when it is implemented, "its work is not done" when it is in
  progress. It is shown, not told: the sessions that worked on the slice had
  their own message;
- a session on this relay runs a turn while the project is paused. Only this
  relay's sessions are seen, and only those made before the pause; automated
  relay events and scheduled prompts do not count.

A paused project shows only the last of these; the others come back once it is
active again. A done project shows only the commit ones <kbd>Added in 0.9.38</kbd> and
the two above: there a reopened slice keeps its warning until you verify or
drop it, and a slice verified before its dependency keeps it until the
dependency is verified or removed. A draft, archived or moving project shows
none.

A verified commit whose check answered ok is checked again about daily for 30
days, on the relay of the session that verified it, in that session's checkout
as it was last fetched. Only a commit that is provably not on the fetched
branch counts: when the checkout is gone, or the branch or the commit is no
longer in it, nothing is found out and no warning comes.

<a id="commit-pending"></a>

### A commit check still pending <kbd>Added in 0.9.38</kbd>

When a verified slice's commit check is still pending 2 hours after the
verify, the Inbox shows a **Commit check · waits on you** card for its
project: "Commit check still pending on 2 verified slices", and each slice by
key and title with why the check is pending, newest first (past 20, "and 3
more"). It comes within about 10 minutes and goes by itself once each check
answers ok or the slice is no longer verified; nothing dismisses it, and a
slice that joins brings it up again. Per slice:

- **Check again** runs the check now, as on the project's page, and says what
  it answered. It is off, with the reason under it, once the slice's week of
  re-checks has ended, when the relay that checked has no checkout of the
  repository, or when no relay is named for the check.
- **Reopen** opens the project's page at that slice's **Reopen** dialog,
  unfolding its milestone when needed. When the slice changed meanwhile and
  shows no **Reopen**, the Inbox says so. <kbd>Added in 0.9.42</kbd> The page opens at
  that slice, not where you left it, also when no **Reopen** dialog opens.

A paired relay's Inbox shows the card with the slices' keys and titles only
and **Open there**.

<a id="group"></a>

### A session group and a project

A group's menu has **Attach to project…**, for a project of this relay, and
**Detach from …** for each project it is attached to. Under an attached
group's name the sidebar then shows the project's progress with a thin bar,
with "+1" when it is attached to more than one; a tap on it opens the
project's page. <kbd>Added in 0.9.45</kbd> The group's sessions show under **Running
now** on the project's page.

<kbd>Added in 0.9.45</kbd> **A group and a paired relay's project.** **Attach to
project…** also offers the projects of paired relays that let this relay
attach: both relays on 0.9.45 or later, paired both ways, and this relay set
to *Read and prompt* or *Full* on the project's relay. The attach goes to the
project's relay, which checks it then: a relay that is not paired, offline,
on an older OAR or without that group refuses, and nothing is stored. Under
the group's name the sidebar then shows *on* and that relay's name; a tap
opens the project's page here, read from there. **Detach from …** works the
same way.

- The project's relay is told of the attach and keeps it; the group's
  sessions show under **Running now** on its page, here and there, with
  their titles, state and cards, never a card's text.
- A group that is deleted leaves the projects it was attached to, here and on
  paired relays.
- When the project's relay is no longer paired, the group's line is greyed
  and says *its relay is not paired*; it no longer opens the page and has no
  detach. It goes 30 days later.
- A project that moves to another relay takes its attached groups along.

<a id="settings"></a>

## Settings

<kbd>Added in 0.9.42</kbd> **⚙** in the pinned bar opens **Project settings** in a
dialog, for a project of this relay. **✕**, Esc or a press outside it closes
it, and a refresh behind it keeps what you typed. Before 0.9.42 **Settings**
was a fold under the page's head, with the same form: name, goal, key, state,
repository URL and branch, and after how many days without a change it counts
as stale. The states are **Active**, **Paused** with an optional date and
note, and **Done**.

- **Save** sends only what you changed. When the project changed meanwhile,
  the page shows the new values and asks you to make your change again.
- A user name or password in the repository URL is not kept.
- <kbd>Added in 0.9.38</kbd> A repository URL or branch with an invisible or bidi control
  character (a zero-width space, a direction mark, a soft hyphen, a control
  character) is refused, and so is a branch with any space, because the
  Inbox card cannot show them as they are. A line saved under 0.9.37 stays as
  it is until you save it again.
- A new repository or branch withdraws the Verify cards waiting on you, since
  their commit checks were made against the old one; the page asks first.
- **Standing rules** <kbd>Added in 0.9.36</kbd>: see [Standing rules](#rules).
- **Archive** asks first and makes the project read-only; an archived
  project's page shows **Unarchive** alone. A draft's page has no settings.

<a id="repo-proposal"></a>

### Proposing the repository <kbd>Added in 0.9.38</kbd>

An agent can propose the project's repository: a full URL or
`user@host:path`, and the branch. The proposal is stored but not in use:
commit checks use only the line you confirmed. One proposal waits per
project, the newest.

- **On the project's page** it shows as **Proposed by …** with **Confirm**,
  **Edit** and **Dismiss**, and the Inbox of the relay that keeps the project
  has a **Repository · waits on you** card. The URL is shown as text, never as
  a link.
- **Only you decide it**, signed in on that relay: no agent, CLI or paired
  relay can. A confirm is a repository change like a save in the settings:
  Verify cards that wait on the old line are withdrawn. When the confirmed
  line changed since the card was drawn, your answer is refused and the card
  is drawn again.
- **A line proposed again after a confirm** waits for a new confirm.
- **What is kept.** A proposed URL loses its user name, password, query and
  fragment; a `user@host:path` line keeps its user (the SSH login) and loses
  only a password. The same characters are refused as in the settings.

An agent that creates a project from a git checkout passes its origin and
current branch, so you confirm them with one click. One that creates a
project without a repository gets the warning "no repository proposed", with
its checkout's origin and branch as a suggestion.

<a id="rules"></a>

## Standing rules <kbd>Added in 0.9.36</kbd>

**Standing rules** in a project's settings is a box for the rules every
session on the project gets, up to 4,000 characters. The counter under it shows
the length as you type; a screen reader hears it only from 3,600 characters on
and at the limit. When the project changed while you typed, the page keeps
your text in the box and says so; **Save** puts it in place of the rules saved
meanwhile.

- **Once per session.** Each session on the project gets the rules once, in
  its first prompt or the first after it was set to this project, after the
  note naming its project and slice, quoted as your words. This works on every
  provider, Claude Cloud included. Characters that never show are dropped.
- **A new provider session** gets them again: a fresh one after a failed
  resume, and the session OAR continues after a compaction. A compaction the
  CLI makes inside its own session, on any provider, may drop them.
- **Changed rules** do not reach a session that is running already; it reads
  the current rules with `read_project`. A Claude Cloud session cannot read
  them again.
- **A paired relay's project.** A session there gets the rules from a copy of
  that relay's rules, read when that relay last answered and read again in the
  background when older than a minute.

Agents cannot change the rules.

<a id="propose-rule"></a>

### A rule an agent proposes

An agent can propose a rule, also for a paired relay's project. It waits for
you as a **Rule · waits on you** card in the Inbox of the relay that keeps the
project, with the project, the rule as plain text and the session that
proposed it:

- **Add** adds the rule on a line of its own at the end of the rules;
- **Edit and add** opens a box with the rule to change first; **Cancel**
  closes it;
- **Dismiss** leaves the rules as they are.

Nothing changes before you answer, and each answer is kept in the project's
changes. A rule that would take the rules past 4,000 characters is refused and
the card stays. At most 10 proposals wait per project and 3 per session; the
agent hears when that is full. A paired relay's Inbox does not show the card,
and only you, signed in on that relay, can answer it.

<a id="import"></a>

## Importing a project <kbd>Added in 0.9.36</kbd>

**Import a project** in the Projects view's toolbar opens New Chat for an
import: the project's key and name, its folder on this relay, the provider and
model, and optionally its repository URL and branch. **Start import** makes
the project as a draft and a session titled with the key, such as "Project
import: walnut", whose first message is the import prompt.

- **It reads only.** The session runs in agent mode, and no agent can change
  its mode. Its agent reads the folder, nothing outside it, and the
  repository's history through a short list of read-only git commands, one at
  a time. It changes no file, and writes only the draft's milestones and
  slices, with no card. It asks you only through its question card.
- **A subfolder of a repository.** When the folder is a subfolder of its git
  repository, the agent reads only that folder, today and in its history: git
  shows it only the commits that change the folder, and of each only the
  folder's part. Of the rest of the repository it sees only the names of its
  branches and tags, the commit each one points to, which commit comes before
  which, and the authors of the folder's commits.
- **States come in as claimed.** A slice it calls verified stays verified only
  when this relay's commit check of its commit answers ok; otherwise it comes
  in as implemented with the note "claimed verified; not confirmed".
- **Providers.** An import runs on Copilot, OpenAI or Claude SDK. On Copilot
  and OpenAI the session has no shell: it reads only the folder's files, and
  of the history only what they name, and it posts no plan card. A Claude
  import's billing cannot be switched to the API key until its draft is
  confirmed or discarded.
- **It needs `relay_tool`** for the import's session, whether or not Agent
  sessions are on. <kbd>Added in 0.9.47</kbd> When **⚙️ Settings → Tools** switches it
  off for the provider (OpenAI sessions follow the Global column), the import
  is refused, and the refusal names the column to change.

**The import's card.** The Inbox shows one card per import with the draft's
counts, such as "Import of walnut: 2 milestones, 5 slices (1 verified, 4
planned)", and **Open**, **Open the session**, **Confirm** and **Discard**.
A line says where the import stands: still working, asking a question, or
stopped before it handed the draft over; the draft's page says the same. The
card changes as soon as a turn of the import ends, without a reload.

- **Confirm** shows only once the agent has handed the draft over. It makes
  the project active.
- **Discard** asks first and deletes the draft.
- Told to go on after it handed the draft over, the import works again, and
  **Confirm** waits until it hands the draft over again. A question you ask
  it, or your own edits to the draft, do not take the hand-over back.
- After **Confirm** or **Discard** the session's title gets "· confirmed" or
  "· discarded", its agent loses the import's rights, and the card offers
  **Archive the import session**.

A paired relay's Inbox does not show the card.

<a id="paused"></a>

## A paused project

An agent's new session on a paused project waits for your leave: a card on
the agent's turn, **Allow** or **Deny**, with one extra line naming the
project's key and the date it is paused until. **Allow** starts this one
session; **Deny** refuses it, and nothing is created. There is no
**Always allow** for it, and the Inbox lists the card like any other card of a
new session.

Your own New Chat, a session continued after a compaction, a restart or a
recycle, and moving a session to the project do not wait. An agent that
already runs on the project is not stopped, and writes to a paused project are
taken as before. The pause is a hold you set for your agents, not a security
boundary: a paired relay you gave *Full* access can start sessions there
anyway.

<a id="move"></a>

## Moving a project to a paired relay

A project can move to a paired relay, at your request alone. It goes over
whole, in one step: milestones, slices, links, history and verifications.
<kbd>Added in 0.9.44</kbd> Only the home starts a move, by its owner: the relay that
keeps the project.

1. Open the project's page, then **⚙** for **Project settings**, then **Home relay** and
   **Move to another relay…**. It asks the paired relays, lists those that can
   take the project, and says why the others cannot: not answering, an older
   OAR, not listing this relay, or a changed identity to confirm under
   **Remote relays**.
2. **Move** asks first.

While the project moves, the page says where to and since when, and the
project is read-only here. <kbd>Added in 0.9.42</kbd> It says so under the page's head,
with **Resolve now** and **Cancel move**, and the **⚙** has a dot; before, the
settings fold said it. Agents still read it. <kbd>Added in 0.9.44</kbd> Their writes are
refused with `PROJECT_MOVING` until the move settles, and nothing waits;
before, a slice update waited and landed once where the project ended up.
<kbd>Added in 0.9.36</kbd> While the other relay's owner has not
accepted it, the page says so. When the other relay has not answered for an
hour, the page says why it waits.

- **Resolve now** asks the other relay what became of the move: when it took
  the project, this relay sends you there; when its owner refused it or it
  never got it, the move is cancelled and the project stays here, and a
  refusal's reason shows in the changes; when it cannot be asked yet, the
  project stays moving.
- **Cancel move** <kbd>Added in 0.9.36</kbd> withdraws the move from the other relay's
  Inbox and keeps the project here.
- <kbd>Added in 0.9.44</kbd> **Only the other relay's answer ends a move**, never this
  relay alone. While that relay cannot be asked, because it is no longer
  paired with this one or runs an OAR without moves, while it does not answer,
  and also once its owner pressed **Accept**, the project stays moving: that
  relay may hold the project, and a project has one home. The page says why it
  waits and what ends it: pair the relays again, update that relay, or wait
  for its answer, then **Resolve now** or **Cancel move**. Before 0.9.44
  **Cancel move** could end the move here alone, which left the project on
  both relays when the other one had taken it.

Afterwards the old relay points to the new one. The sessions that work on the
project follow it there, with the cards they filed under it. Agents that
watched the project get a last message naming the new relay. When the other
relay refuses the project, or cannot be reached when the move starts, the
project stays where it was. A move is at most 16 MiB.

<a id="accept"></a>

### A project moving here <kbd>Added in 0.9.36</kbd>

When a paired relay moves one of its projects to this relay, your Inbox shows a
**Move · waits on you** card: the project's name and key, the relay it comes
from, a field for a reason, **Accept** and **Refuse**. Nothing lands before you
accept.

- **Accept** takes the project here, history and all, once the other relay
  confirms the move is still open. When that relay cannot be asked, or does
  not take requests from paired relays right now, **Accept** says which and
  the card stays.
- <kbd>Added in 0.9.44</kbd> **A relay without the move check.** When the relay the
  project comes from does not take that check, **Accept** imports the project
  only when that relay's identity shows an OAR from before the check. When it
  does not answer, the card stays and nothing moves, so a project never moves
  away from a home that is away.
- **Refuse** asks first, keeps the project on the other relay and sends it
  your reason, if you gave one, which that relay shows in the project's
  history.
- A move the other relay withdraws leaves the Inbox by itself.

The same move sent twice makes one card; a newer move of the same project from
the same relay replaces the older card. A relay holds at most 10 such cards per
paired relay; past that it refuses a new move, and the relay it comes from says
why. A paired relay that runs an older OAR takes a project at once, without a
card, as before; the list of relays to move to says so.

<a id="agents"></a>

## What agents may do by themselves

With `relay_tool` an agent lists and reads the projects, picks the next ready
slice, and moves slices through the plan: planned, ready, in progress,
implemented, and verified. These steps need no setting and show no approval
card, also in ask or plan mode. Drafts stay out of an agent's view and
archived projects out of its list. Each write counts toward the agent's write
limit and shows in the relay's activity like other agent writes.

- **Verifying.** A session cannot verify a slice it implemented, and neither
  can a session that the implementing session started, or one further down
  that line. In a project with a repository, verifying needs the commit, and
  the relay checks it in the verifying session's own checkout, as it was last
  fetched; the check does not prove that the remote holds the commit.
  <kbd>Added in 0.9.38</kbd> The commit must be its full id: a short hash is refused, with
  `git rev-parse` named to get the full id, and so is a full-length id ending
  in 12 or more zeros.
- **A check that could not answer yet**, because the verifying session had no
  checkout or had not fetched the branch yet, leaves the slice verified with
  the check pending. The verifying session's relay runs it again in the same
  checkout every hour, for a week counted from when the project's relay took
  the verify, and the project shows the first real result. A failed result
  keeps the slice verified but no longer counts it in the progress.
  <kbd>Added in 0.9.38</kbd> An agent can check a pending commit at once: after a fetch in
  a checkout of the repository, it sends `verified` again on the slice. Only
  an ok is stored; any other result answers unchanged with a note on why,
  never a refusal.
- **Verifying before the dependencies.** <kbd>Added in 0.9.38</kbd> A slice whose
  dependencies are not all verified can still be verified; the answer names
  the open dependencies, and the slice gets the warning
  `verified_before_dependency`.
- **A slice another session holds.** <kbd>Added in 0.9.44</kbd> An agent cannot claim a
  slice in progress under another session: it is refused with 409
  `PROJECT_CLAIMED`, naming the holder. You can give such a slice back to
  ready with [**Release claim…**](#release-claim).
- **Writing with the version it read.** <kbd>Added in 0.9.44</kbd> An agent can pass the
  version it read with a state change, a notes replace, a move or a rename.
  When the slice, milestone or project changed since, nothing is written, and
  the agent gets who changed it and when, with the slice as it is now for a
  slice write (409 `PROJECT_CONFLICT`). See the
  [reference](https://github.com/oar-sh/oar/wiki/relay_tool#projects).
- **Proposing the repository.** <kbd>Added in 0.9.38</kbd> An agent proposes the
  project's repository with `update_project`; you confirm it. See
  [Proposing the repository](#repo-proposal).
- **A session's first prompt.** A session that works on a project gets a short
  note with its first prompt, for the model only: the project, milestone,
  slice and state, and the project's relay. It is not stored, so the
  conversation shows the prompt as you wrote it. <kbd>Added in 0.9.36</kbd> A session
  whose worker takes prompts over its own connection gets the note too, and
  the project's [standing rules](#rules) follow it.
- **Warnings and usage.** <kbd>Added in 0.9.36</kbd> Agents see the project's warnings
  and the usage of this week and the last in `read_project`.
- **Moving a slice.** <kbd>Added in 0.9.37</kbd> An agent moves a slice to another
  milestone with `update_project`, with your leave (see
  [What needs your leave](#rights)). A move between milestones counts as a
  change of the slice; a move within its milestone only changes the order.
  The history keeps one line per move, under the milestone the slice went to.
- **Cards filed under their slice.** Asks, questions and plan cards a session
  makes while it works on a project are filed under that slice when they are
  made, and stay there when the session moves on.
- **Marking a slice merged.** <kbd>Added in 0.9.40</kbd> A session marks an implemented
  or verified slice merged with the right to plan; see
  [The merged mark](#merged).
- **A question as a plan stub.** <kbd>Added in 0.9.40</kbd> An agent with the right to
  plan can file its own ask as a planned slice of the project's first parked
  milestone, keyed `ps-NNNN`. See
  [Plan stubs](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox#stubs).
- **A big project read briefly.** <kbd>Added in 0.9.40</kbd> `read_project` with
  `view: "compact"` gives per milestone its key, title, state and slice
  counts, and per slice its key, title, state, claimer and kinds of warnings.
  A full answer longer than 100,000 characters says so at its top and names
  the compact view.
  <kbd>Added in 0.9.46</kbd> The compact view shows each slice's version, and
  `read_project` with `slice` reads that one slice in full (its version,
  notes, links, dependencies with their state, claimer and warnings), with
  the project's head and the slice's milestone.
- **Adding to a slice's notes.** <kbd>Added in 0.9.40</kbd> An agent adds a dated
  paragraph, signed with its session, at the end of a slice's notes. It needs
  no right, two agents' additions both land, and one that would take the notes
  past 20,000 characters is refused with the room left.
- **Renaming a milestone.** <kbd>Added in 0.9.40</kbd> An agent changes a milestone's
  key, title or goal with the right to plan; a closed milestone keeps its key.
- **Correcting an implemented commit.** <kbd>Added in 0.9.40</kbd> When the session that
  set a slice implemented is gone, another session with the right to plan
  sends the commit again with a note saying why. The slice stays its
  implementer's, the record names who corrected it, and the history keeps the
  commit and branch before and after. A session that corrected a slice may
  not verify it, also after you reopen it; you may. A verified slice is not
  changed this way.

<a id="owner-verifies"></a>

## Slices you verify yourself

On a slice marked "owner verifies", an agent's "verified" verifies nothing:
it puts a **Verify · waits on you** card into your Inbox on the relay that
keeps the project. The card shows the project, the slice, the session that
asked, and the agent's note, commit and commit check as plain text, never as
formatting or links.

- **Verify** sets the slice verified by you, with the session as the one who
  proposed it.
- **Reject** asks for a note saying why and sends the slice back to in
  progress.

Only you can answer it: agents, the `oar` CLI's token and paired relays
cannot. The agent that asked is told your decision when it runs on that relay.
While a card waits, the slice cannot be marked verified again. When the slice
is reopened or dropped meanwhile, the card goes away. When the slice changed
after the card was drawn, <kbd>Added in 0.9.37</kbd> a move to another milestone too,
your answer is refused and the card is drawn again with what is current. A
paired relay's Inbox shows the card read-only, with **Open there**.

<a id="rights"></a>

## What needs your leave

Three agent rights sit next to **Create session groups** in
**⚙️ Settings → Relays → Agent sessions**:

| Right | What it covers |
|---|---|
| **Create projects** | creating a project |
| **Plan milestones and slices** | changing a project's name or goal, adding or reordering milestones and slices, <kbd>Added in 0.9.37</kbd> moving a slice to another milestone, dropping a slice, taking a dropped one back, changing a slice's notes; <kbd>Added in 0.9.40</kbd> renaming a milestone, marking a slice merged, filing a question as a plan stub, correcting a slice's implemented commit when its implementer is gone; <kbd>Added in 0.9.45</kbd> linking a [pipeline](https://github.com/oar-sh/oar/wiki/Pipelines#project) to a project |
| **Close, park and unpark milestones** | closing a milestone, and <kbd>Added in 0.9.36</kbd> parking and unparking one; <kbd>Added in 0.9.37</kbd> with the right to plan, moving a slice from an open milestone into a parked one, since the slice then counts nowhere |

<kbd>Added in 0.9.44</kbd> An agent of a paired relay never closes a milestone or changes
the name or goal of a project kept here, whatever rights its relay granted:
it is refused with `PROJECT_OWNER_ONLY`. See
[Projects on a paired relay](#paired).

Each is **Ask** or **Always allow**, like
[Create session groups](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups). **Ask**
shows a card on the agent's turn with **Allow once**, **Allow for this
session**, **Always allow** and **No**. A call that needs several rights asks
them one after another before anything is written; the first **No** ends it,
and nothing is changed. Without your leave nothing is written. See
[Settings](https://github.com/oar-sh/oar/wiki/Settings#relays).

**What stays yours.** Agents cannot change these rights, pause, archive, move
or delete a project, change its repository or its standing rules, confirm a
draft, or reopen a verified slice. <kbd>Added in 0.9.38</kbd> They can propose a
repository; only you confirm it. <kbd>Added in 0.9.40</kbd> The project's stub floor
(`stubFloor`) is yours alone too; the page has no field for it, you set it
with `PATCH /api/projects/:id`. <kbd>Added in 0.9.41</kbd> It takes a whole JSON number
from 0 only: `true`, `"12"` or `""` are refused, as `-1` and `1.5` were, and
`null` sets it back to 0.

<a id="paired"></a>

## Projects on a paired relay

The same actions work on a paired relay's projects. The relay that keeps a
project reads it, decides and writes; the calling relay never keeps a copy.
<kbd>Added in 0.9.44</kbd> That relay is the project's one home, and a write from another
relay goes there or nowhere.

- **A mention opens them.** A paired relay's projects are open to a session
  once you mention that relay in it (`@name`). A session that works on a
  project of a paired relay reaches that project without a mention, but not
  another project there.
- **The pairing's level applies first:** *Read only* is enough for the reads,
  *Read and prompt* for slice updates and proposed rules, *Full* for changing
  the project itself. A paired relay set to *Read only* lets this relay's
  agents read its projects, not change them.
- **The home's own level holds too.** <kbd>Added in 0.9.45</kbd> The relay that keeps a
  project holds a paired relay's project calls to its own **Agents may**
  level for that relay, whatever the calling relay allows: the reads
  (`list_projects`, `read_project`, `next_slice`, a project's activity and
  commit checks, a session's origin) need *Read only*; `update_slice`,
  `propose_rule` and a commit check's result need *Read and prompt*;
  `update_project` needs *Full*. Moving a project, releasing claims and
  attaching a group answer only about the calling relay's own claims, moves,
  projects and groups, and need no level. Below the level the answer is
  `REMOTE_RELAY_FORBIDDEN`, naming the permission and the level needed, and
  nothing is read or changed. So a pairing set to *Read only* or *Read and
  prompt* on the project's relay now refuses project changes that 0.9.44 let
  through.
- **Two steps stay yours.** <kbd>Added in 0.9.44</kbd> An agent of a paired relay never
  closes a milestone or changes the project's name or goal on the relay that
  keeps it, whatever rights its relay granted. The call is refused with 403
  `PROJECT_OWNER_ONLY` before any card is shown or anything is sent, and
  nothing changes. It may still propose a repository, which you confirm,
  create a project with the right to create, and park and unpark milestones
  and move a slice into a parked one with the right to close, park and
  unpark. The agents on the project's own relay keep both steps with their
  rights, and you close and rename on that relay's project page
  (**Open there**).
- **When the other relay does not answer**, <kbd>Added in 0.9.44</kbd> a write fails at
  once with 503 `PROJECT_HOME_OFFLINE`, naming the relay and when it was last
  seen, and nothing is sent, changed or kept on this relay. Reads fail the
  same way: no copy is served as current. A write that was sent and got no
  answer may already be applied there: the agent is told its outcome is
  unknown, and reads the project before it writes again. Before 0.9.44 a slice
  update that needed none of your leave waited on this relay and was
  delivered when that relay was back.
- **Updates an older OAR queued** <kbd>Added in 0.9.44</kbd> on this relay are still
  delivered, once each and in order, and a new write to that project is
  refused until they are out. One refused there, or still waiting after 14
  days, is told once to the session that made it, if it is still open.
- **What the other relay learns.** For its project page, the relay that keeps
  a project may ask which sessions here carry it: each one's title, whether it
  is working or idle and when it was last active, and the kinds of cards it
  waits on with their slice and age; never a card's text. <kbd>Added in 0.9.36</kbd> With
  them go the tokens and cost of the turns those sessions ran under the
  project, as counts per slice, week and provider, with no session, turn or
  text. With calls from paired relays off, it is told nothing.
- **A session on a paired relay, a project here.** <kbd>Added in 0.9.40</kbd> An agent
  links a session on a paired relay to a project kept on this relay with
  `project_relay: "this"`, for a session its conversation started there; the
  paired relay takes that link only from the project's own relay. A paired
  relay's own sessions are linked from that relay. Once linked, the session's
  turns count in the project's usage, and its slices show the session. Its
  commit checks run on its own relay, in its folder: a folder that is not a
  checkout of the repository gives a pending check, and the answer names the
  cause (`no_checkout`, `not_a_repo`).

A paired relay that still runs 0.9.34 has no projects. Its line in
**Projects** reads *unavailable (OAR too old)*, and an agent's project actions
on it are refused. <kbd>Added in 0.9.36</kbd> A paired relay that still runs 0.9.35 takes
a project moved to it at once, without an **Accept**; it leaves a park out,
and refuses a project with a parked milestone that moves to it.
<kbd>Added in 0.9.37</kbd> A paired relay on an older OAR that keeps a project refuses an
agent's move of a slice with "the home relay is older: slices.move was not
applied"; the other changes of the same call are made there.
<kbd>Added in 0.9.38</kbd> A paired relay on an older OAR that keeps a project does not
take a repository proposal: the call is answered with "the home relay is
older: the repository proposal was not applied", and its other changes are
made there. A session on a paired relay that still runs 0.9.37 is not told
when you reopen a slice it worked on.
<kbd>Added in 0.9.40</kbd> A paired relay that still runs 0.9.39 and keeps a project
takes no milestone rename, no added note and no merged mark: the call answers
that the home relay is older and that it was not applied, and its other
changes are made there. A compact read of its project still comes back
compact, made by this relay from that relay's full answer. A session on it is
not linked to a project of this relay with `project_relay: "this"`; link it
from that relay's side.
<kbd>Added in 0.9.44</kbd> A write with a `version` to a paired relay that runs 0.9.43 or
older is refused here with 409 `PROJECT_HOME_OUTDATED`, since that relay
cannot check it, and nothing is sent: leave the version out or update that
relay.

<a id="remote-page"></a>

### A paired relay's project here <kbd>Added in 0.9.45</kbd>

A paired relay's project opens on its page in this relay's Projects, read
from its home, the relay that keeps it. It needs that relay on 0.9.45 or
later; for an older one the row keeps **Open there**. A link with
`?project=<id>&relay=<relay id>` opens such a page.

- **The same controls as at home.** You filter, reorder, add and change
  milestones and slices, move a slice, park and unpark a milestone, verify
  and reject, answer a proposed rule, check a commit again and attach or
  detach a group, as on the home's own page. Each change goes to the home with
  the version you saw, and the home decides; a change made there in between
  is refused as on its own page. What the home does not allow is not shown:
  with this relay set to *Read only* there, or added one way, the page is
  read-only.
- **What stays on the home.** The project settings and closing a milestone
  are done on the home's page: **Do this on** and the home's name opens it.
- **When the home does not answer**, the page is greyed as it was last read,
  *Its home relay is offline: shown as it was, read-only.* A change whose
  answer did not come is sent once more under the same id, so it is applied
  at most once; if its outcome is still unknown, the page reads the project
  again at once.
- **Up to date.** The page reads the home again every 30 seconds while it is
  visible, and when the browser is back online. Ages count by the home's
  clock. This relay's own sessions under **Running now** are read here.

<a id="same-name"></a>

### Same name on two relays <kbd>Added in 0.9.44</kbd>

Each relay's projects stay its own: nothing moves, each project keeps its own
id, and nothing is merged. Once per paired relay, this relay compares its
projects with that relay's list. The same key, or the same name with case and
outer spaces aside, makes a pair; drafts, archived and moving projects are
left out on both sides.

The pairs it finds show as one **Same name** card in this relay's Inbox,
never on a paired relay: up to 20 pairs, each with the other relay's name and
the key and name on each side, then how many more. The card only tells you;
its one button is **Dismiss**. A dismissed card comes back only when a relay
paired later brings pairs not found before. A relay that cannot be asked yet,
because it is offline, added one way, its identity held or on an older OAR,
is tried again about every ten minutes until it answers, then not again.

<a id="watching"></a>

## Watching a project

An agent can subscribe to `project_changed` for one project and is woken when
a slice changes state, <kbd>Added in 0.9.37</kbd> or moves to another milestone, a
milestone is closed, or the project is paused or resumed, here or from a
paired relay. <kbd>Added in 0.9.36</kbd> A new warning wakes it too, once. The message
names keys, ids, the old and new state and who made the change, never a title
or a note:

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) ready → in_progress, by an agent on the project's home relay
```

<kbd>Added in 0.9.37</kbd> A slice moved to another milestone names the milestone it left
and the one it went to, by key; a move within its milestone wakes nobody:

```
[relay event] project_changed: project "walnut" (<project id>) slice "parser" (<slice id>) moved from milestone "m1" to milestone "m2" (<milestone id>), by the owner
```

A watcher whose relay runs an older OAR reads such a move as a warning on the
slice (`… warning on slice "parser" (<slice id>), by the owner`); updating
that relay shows the move.

<kbd>Added in 0.9.38</kbd> A commit check is told once it is `commit_pending`, not while
it is pending for less than 2 hours, and `verified_before_dependency` is told
once. A reopen comes as a state change. A watcher on 0.9.37 reads the new
warnings by their names, for example `warning verified_before_dependency on
slice "parser" (<slice id>)`.

Such a subscription watches that project only and asks no approval card.
Deleting the project ends it, with a last message saying so; a project that
moves to another relay ends it too, the last message naming the relay that
keeps it now. See [Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions).

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/projects/">oar.sh/docs/agents-together/projects/</a>. Changes made here are overwritten.</sub>
