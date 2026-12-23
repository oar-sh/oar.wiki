<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Session-Gruppen-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Grupos-de-sesiones-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Groupes-de-sessions-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%AF%9D%E5%88%86%E7%BB%84-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Session-%E7%BE%A4%E7%B5%84-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

When an agent starts other sessions, the conversation list could fill up with
rows that belong together. OAR keeps them together: a session that an agent on
this relay starts with the [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool#create-session) tool sits in a group under
the session that started it, or in the group that session is already in.
<kbd>Added in 0.9.16</kbd> An agent can also name an existing group for the session it
starts, and move a session into a group or out of it, on this relay or on a
paired one. <kbd>Added in 0.9.34</kbd> With your leave it can make a new group too. You
can make groups by hand, name them, and move sessions in and out.

A group changes only how the list looks. Every session in it is still a
conversation of its own, with its own worker, history and menu.

<a id="look"></a>

## What a group looks like

- **The head row** is the session that started the others. A group you made
  by hand, or one whose starter was archived or deleted, has a line with the
  group's name instead. <kbd>Added in 0.9.21</kbd> Under the name it says when the group
  was last active and how many sessions it has, for example `14:02 · 4 sessions`.
- **The members** are indented under the head row.
- **The fold chevron ›** on the head row opens and closes the group. It
  turns down while the group is open. Before 0.9.21 it was ▾ or ▸.
- **The pill** on the head row sums up the members, for example:

```text
3 · 1 waiting for you, 2 running
```

The first number counts the sessions. The rest names how many wait for an
answer from you, how many run, and how many failed, when there are any.
<kbd>Added in 0.9.21</kbd> On a line with the group's name, which already counts the
sessions, the pill shows only what waits, runs or failed, and is left out
when there is none of that.

<kbd>Added in 0.9.21</kbd> **The group's name** takes the colour of its sessions, like a
[conversation title](https://github.com/oar-sh/oar/wiki/The-conversation-list#colours):

| Colour | When |
|---|---|
| Red | A session in the group waits for you. |
| Bright green | A session works. |
| Darker green | A session is idle with its session process ready. |
| Plain text | None of these. |

The first that applies wins.

A group that was never renamed shows the starter's title.

<a id="folding"></a>

## Folding

A group is open while something in it runs or waits for you. Once everything
in it has finished, it folds away by itself, unless you opened or closed it
yourself: your choice is remembered by the browser and wins.

Every group stays open while a filter is active, so a match is never hidden.

<kbd>Added in 0.9.21</kbd> You can fold a group while one of its sessions is open. That
session stays visible under the folded head row until you open another one,
and opening a member of a folded group leaves the group folded. Before 0.9.21
the group of the open conversation always stayed open.

When a member waits for an answer to a [question or an
approval](https://github.com/oar-sh/oar/wiki/Question-cards), the pill says so, also while
the group is folded. A tap on the pill opens that member.

<a id="fold-all"></a>

### Fold all <kbd>Added in 0.9.21</kbd>

While the list has groups, the row with **Filter conversations…** has a
fold-all button. While a group is open it reads **➖** (tooltip **Fold all
groups**) and folds every group. Once all are folded it reads **➕** (tooltip
**Unfold all groups**) and opens them all again. It counts as your own
choice for each group, and it is greyed out while a filter is active.

The live list and the [archived view](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive)
keep their folds apart: folding all in one leaves the other as it was.

<a id="order"></a>

## Order

Groups sit in the list like single rows, by their newest activity. Activity in
any member lifts the whole group to the top. Inside a group the members keep
the order you set (see [Moving rows](#moving)).

<kbd>Added in 0.9.17</kbd> A session that joins a group you ordered by hand comes first,
right under the head row: a session an agent starts in the group, and one
moved in by a menu or by an agent. Before, it was added at the end. The order
you set for the others stays, and your next drag numbers the members again
from the order you see. In a group nobody ordered, the members go by their
newest activity, so a new session is on top there anyway.

<a id="head-menu"></a>

## The head row's menu

Right-click the head row, or press and hold it on a phone. Besides the [row
menu's](https://github.com/oar-sh/oar/wiki/The-conversation-list#menu) own entries it has:

| Entry | What it does |
|---|---|
| **Archive group (N)** | Archives the N sessions of the group after a confirmation. Members that are still working are kept and named in the notice; stop them first. See [Archive](https://github.com/oar-sh/oar/wiki/The-conversation-list#archive). |
| **Stop all running (N)** | Stops every running turn and background task in the group after a confirmation. Each session stops at its next safe point. A task without a **Stop** button is named; use **Kill session** there. |
| **Rename group** | Gives the group a name of its own, up to 60 characters. |
| **Dissolve group** | Ends the group after a confirmation. Its sessions stay, as single rows. |
| **Attach to project…** | <kbd>Added in 0.9.35</kbd> Attaches the group to a project of this relay. Under the group's name the sidebar then shows the project's progress; a tap on it opens the project's page. <kbd>Added in 0.9.45</kbd> The group's sessions show under **Running now** there. The list also offers the projects of paired relays that let this relay attach (both on 0.9.45 or later); the group's line then says *on* and that relay's name and opens the project's page here, read from there, and greys with *its relay is not paired* once that relay is no longer paired. See [Projects](https://github.com/oar-sh/oar/wiki/Projects#group). |
| **Detach from …** | <kbd>Added in 0.9.35</kbd> Detaches the group from that project, one entry per attached project; <kbd>Added in 0.9.45</kbd> also from a paired relay's project, except one whose relay is no longer paired. |

<a id="menu"></a>

## Adding and moving sessions

Every row's menu has the group entries:

| Row | Entries |
|---|---|
| A single session | **Add to group…**: pick a group, or type a name under **New group** to make one. |
| A session in a group | **Move to another group…**, **Remove from group**, and for a member also **Move up** and **Move down**. |

**🧩 Session group…** in the conversation's [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu) opens the same picker for
the open conversation.

<a id="moving"></a>

## Moving rows

Drag a session into a group, out of it, or to another place inside it. The
order you set stays, and a session that joins later comes first (see
[Order](#order)). Drop one single session onto the middle of another single
session and the two make a new group.

- **With a mouse**, drag the row.
- **On a phone**, press and hold the row until it lifts, then move your finger
  to drag it. A press that does not move opens the row's menu when your finger
  lifts.
- **With the keyboard**, use **Move up** and **Move down** in a member's
  menu.

Rows do not move in the archived view, while a filter is active, or on a
group's own name line. There a long press opens the menu while you still hold.

<a id="agents"></a>

## What agents see

[`list_sessions`](https://github.com/oar-sh/oar/wiki/relay_tool#list-sessions) names the group each
session is in, and [`read_session`](https://github.com/oar-sh/oar/wiki/relay_tool#read-session) adds the
other members of the group and what each is doing.

<kbd>Added in 0.9.16</kbd> [`relay_info`](https://github.com/oar-sh/oar/wiki/relay_tool#relay-info) lists a relay's groups with their id, name and
number of sessions, but no member titles. <kbd>Added in 0.9.32</kbd> It lists the 15 with
the latest activity, and all of them with `verbose: true`. An agent on this relay sees them, and
so does an agent on a relay you paired with this one. With that list an agent
can start a session straight into an existing group:
[`create_session`](https://github.com/oar-sh/oar/wiki/relay_tool#create-group) takes `group`, the group's id or its name in any case.
The [approval card](https://github.com/oar-sh/oar/wiki/Agent-sessions#approval) names the group. A name that fits two groups is refused,
and so is an id that is not there; no session is created.

<kbd>Added in 0.9.34</kbd> A name that is not a group there makes one only when you allow
agents to make session groups: **Create session groups** at **Always allow**
in **Settings → Relays → Agent sessions**, an earlier **Allow for this
session** in that conversation, or a card on the agent's turn with **Allow
once**, **Allow for this session**, **Always allow** and **No**. Without your
leave nothing is created or started, and the agent is told why. A paired relay
that runs an older OAR makes no groups for agents: the session starts in no
group, and the agent is told so. See
[Session groups for agents](https://github.com/oar-sh/oar/wiki/Agent-sessions#groups).
From 0.9.27 to 0.9.33 a group that did not exist did not stop the call: the
session started in no group, and the agent was told to tell you. Before 0.9.27
it was refused.

| An agent's new session | Lands in |
|---|---|
| On this relay, without `group` | The group of the session that started it, or a new group with that session as head |
| On a paired relay, without `group` | No group |
| With `group` | The group named, on either relay; <kbd>Added in 0.9.34</kbd> a new one only with your leave |

<kbd>Added in 0.9.16</kbd> With [`update_session`](https://github.com/oar-sh/oar/wiki/relay_tool#update-session) an agent moves a session into a
group (by id or name), or takes it out with `"none"`. <kbd>Added in 0.9.34</kbd> A new
name makes a group only with your leave, as above; without it nothing is
changed. From 0.9.27 to 0.9.33 a new name was refused, and before 0.9.27 it
made a new group. Moving a session that the agent's own
conversation did not start needs your **Allow** once per conversation.

- **A group you made is never removed by an agent.** When an agent takes out
  its last session, the group stays in the list as **group · empty**. Rename
  or dissolve it from its menu (right-click, or press and hold on a phone);
  nothing removes it by itself, and agents can still name it.
- **A group that formed when an agent started sessions** goes once it is
  empty, <kbd>Added in 0.9.34</kbd> and so does a group an agent made with your leave.

Renaming, dissolving and rearranging groups stay yours. <kbd>Added in 0.9.34</kbd> Agents
make groups only with your leave; from 0.9.27 to 0.9.33 only you made them.

<a id="by-provider"></a>

## By provider

Nothing differs by provider. Any session can be in a group, and an agent on
any provider that has the [`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool) tool puts the sessions it
starts into one.

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/session-groups/">oar.sh/docs/sessions/session-groups/</a>. Changes made here are overwritten.</sub>
