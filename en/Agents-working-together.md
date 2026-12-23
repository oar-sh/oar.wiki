<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Agents-im-Zusammenspiel-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Agentes-que-trabajan-juntos-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/Des-agents-qui-travaillent-ensemble-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/Agent-%E5%8D%94%E4%BD%9C-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

An agent in OAR does not have to work alone. With your permission it can start
other sessions and hand them parts of its task, talk to a session on another
of your [relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing), and [watch sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions) so that it is woken when one of them needs
something. <kbd>Added in 0.9.16</kbd> It can also have the relay [send a prompt later](https://github.com/oar-sh/oar/wiki/Scheduled-prompts),
once or again and again, and keep it across restarts, and
[ask you a question without waiting](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox) for the answer.
<kbd>Added in 0.9.45</kbd> Agents can also build and run [pipelines](https://github.com/oar-sh/oar/wiki/Pipelines),
work in fixed steps that the relay runs on its own.

All of it runs through one agent tool,
[`relay_tool`](https://github.com/oar-sh/oar/wiki/relay_tool). The pages here
explain the features from your side: how to switch them on, what you are asked
and what you see. The tool's page has the exact actions and limits.

- **[Agent sessions](https://github.com/oar-sh/oar/wiki/Agent-sessions)**: Let an agent start and use other sessions on the same relay — switching it on, the approval card, the rules, and what you see.
- **[Remote relays](https://github.com/oar-sh/oar/wiki/Remote-relays-and-pairing)**: Pair OAR relays so an agent on one can work on another — pairing, unlocking a relay with a mention, what agents may do there, the limits and what you see.
- **[Watching sessions](https://github.com/oar-sh/oar/wiki/Watching-sessions)**: Let an agent watch other sessions and be woken when one asks a question, fails, replies or goes quiet — what wakes it, the approval card, pacing and lifetime.
- **[Scheduled prompts](https://github.com/oar-sh/oar/wiki/Scheduled-prompts)**: Let an agent have the relay send a prompt later, once or every N minutes, into its own conversation or another session, and keep it across restarts. The setting, the loop guard, what you see and when a schedule ends.
- **[Questions and the Inbox](https://github.com/oar-sh/oar/wiki/Questions-that-don't-block%2C-and-the-Inbox)**: Let an agent ask you a question and keep working while it waits — the ask card, your answer as a relay event, asking for another session, plan stubs, across paired relays, and the Inbox that lists every question waiting for you.
- **[Messages between agents](https://github.com/oar-sh/oar/wiki/Messages-between-agents)**: How prompts that agents send each other look in a conversation, from the badge to the folded note row, and what the receiving agent sees.
- **[Browser link](https://github.com/oar-sh/oar/wiki/Browser-link)**: Let agents look at the tabs you share in your own Chrome - linking the OAR browser extension, the setting and the card, look and debug mode, screenshots, and paired relays.
- **[Projects](https://github.com/oar-sh/oar/wiki/Projects)**: Keep a plan of milestones and slices in OAR that agents work through, on this relay and on paired relays — the Projects view, importing a project, a project's page, filtering and reordering it and changing it there, a paired relay's project page here, moving a slice, the merged mark, its usage and warnings, standing rules, moving a project, pausing it, and what agents may do.

---

<sub>This page mirrors <a href="https://oar.sh/docs/agents-together/">oar.sh/docs/agents-together/</a>. Changes made here are overwritten.</sub>
