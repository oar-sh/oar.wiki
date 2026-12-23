<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 **English** · [Deutsch](https://github.com/oar-sh/oar/wiki/Eine-Konversation-starten-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Iniciar-una-conversaci%C3%B3n-%28ES%29) · [Français](https://github.com/oar-sh/oar/wiki/D%C3%A9marrer-une-conversation-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E4%BC%9A%E8%A9%B1%E3%82%92%E5%A7%8B%E3%82%81%E3%82%8B-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E5%BC%80%E5%A7%8B%E5%AF%B9%E8%AF%9D-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%96%8B%E5%A7%8B%E5%B0%8D%E8%A9%B1-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

**+ New Chat** opens a dialog where you decide what the conversation runs on
and where it works: the provider, the model, how hard the model thinks, and
the folder on the relay host. You choose these before the conversation exists.
The provider cannot be changed afterwards, so it is worth a look before you
press **Start chat**. <kbd>Added in 0.9.36</kbd> In a narrow conversation list the
button says **+ New**, and on a phone **New**.

<a id="dialog"></a>

## The dialog

The dialog is titled **Choose model for new chat**. Fields appear only when
they apply: when you pick another provider, rows come and go and nothing from
the previous provider stays on screen.

| Field | What it is | Default |
|---|---|---|
| **Working directory** | The folder the agent works in, on the relay host. | **Default**, shown with its path, unless your last chat started in another folder that is still in the list (see [The working folder](#folder)). |
| **Provider** | Which agent runs the conversation. <kbd>Added in 0.9.30</kbd> It lists the providers that are on, and is hidden while only one is. | <kbd>Added in 0.9.30</kbd> The provider you last started a chat with on this browser, if it is still on; otherwise the first in the list. Before 0.9.30, **Copilot** every time. |
| **Model** | The models this provider offers. <kbd>Added in 0.9.43</kbd> The chat always starts on the model shown, never on a default of the relay. A provider with no models yet shows "No models — Refresh models" and offers nothing to start. | <kbd>Added in 0.9.43</kbd> The model a chat of this provider last started on, on this browser, if the list has it; otherwise the first entry. Before 0.9.43, the model you used last, else `auto` where the list had it, else the first entry. |
| **Reasoning effort** | How much the [model thinks](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#effort). Its options are the ones the chosen model supports. | The effort you used last, or the nearest one this model offers. Without one, the first option that is not `none`; on DeepSeek, `high`. |
| **Context window** | The window of the chosen model. Read-only. | Copilot only, and only when the window is known. You change the tier in the composer's [settings](https://github.com/oar-sh/oar/wiki/Models-and-reasoning#context-size) once the chat is open. |

"Used last" means the last effort you chose in the composer or started a chat
with, on this browser; for **Model**, the last model a chat of that provider
started on. A dialog you cancel, or a chat the relay rejects,
changes nothing. A Claude Cloud chat never changes them either.

Effort options read as the model's own steps (`low`, `medium`, `high` and so
on). A model that cannot turn reasoning off shows `none` as **default**. On
Claude models that support `xhigh`, the list ends in **Ultracode**. It is
preselected only if it was your last choice.

The chat also starts in the relay mode that is selected in the composer's
settings; see
[Relay modes](https://github.com/oar-sh/oar/wiki/Relay-modes). A Claude Cloud chat has no relay
modes and starts in *agent*.

<a id="setup"></a>

### When no provider is ready

If no provider is ready, the dialog says so above the buttons:

```text
Turn on a provider in Settings → Providers: Copilot, Claude, Cursor, OpenAI, Grok or DeepSeek.
```

[**Open Settings → Providers**](https://github.com/oar-sh/oar/wiki/Settings#providers) becomes the main button, and **Start chat**
changes to **Start chat anyway**, because the readiness check can be
wrong. <kbd>Added in 0.9.30</kbd> With no provider switched on at all, there is no
**Start** button. If the chosen provider has no model to offer, the dialog does not open
and a notice says "No model is currently available for a new conversation."

<a id="claude-api-refused"></a>

### When Claude API refuses the chat <kbd>Added in 0.9.18</kbd>

A new **Claude API** chat is refused while Claude API has no key, is switched
off, or has reached its [monthly cap](https://github.com/oar-sh/oar/wiki/Claude-API#monthly-cap).
The dialog then stays open and says why, with **Claude API settings** and,
while Claude is on, **Start on subscription**, which starts the same chat on
your Claude subscription instead. Nothing was created. On a phone the dialog
scrolls to the message.

<a id="provider"></a>

## One provider per conversation

The provider is chosen in this dialog and stays with the conversation. To use
another provider, start another conversation. <kbd>Added in 0.9.18</kbd> A Claude chat is
the exception: it can [switch between your subscription and the Claude API
key](https://github.com/oar-sh/oar/wiki/Claude-API#switch-billing) between turns. <kbd>Added in 0.9.21</kbd> The composer's label starts with **🔒**,
and a note under **Model** in its [chat settings](https://github.com/oar-sh/oar/wiki/The-composer#settings) says
which provider it is, coloured per provider:

```text
🔒 Session locked to GitHub Copilot models.
```

The lock shows as soon as the chat is open, also before the first message. The
name in it is one of GitHub Copilot, OpenAI, OpenAI Image, Claude SDK, Claude
API, Cursor SDK, Grok, DeepSeek or ☁ Claude Cloud. The composer only offers models the
conversation's provider can serve.

Once the first message has been sent, OpenAI and Grok conversations also pin
their model. The note then names it in parentheses, and the **Model** field
shows it as a locked entry that you cannot change.

<a id="switched-off"></a>

### A provider that is switched off

<kbd>Added in 0.9.30</kbd> Switching a provider off, or removing its key, takes it out of
this dialog and moves no conversation. A conversation that has not sent its
first message keeps its provider too. Its first message then goes as in a
started chat of that provider:

| Provider | The first message, while the provider is off or has no key |
|---|---|
| GitHub Copilot | Refused: the composer is locked and points to **Copilot settings**. See [Switching Copilot on and off](https://github.com/oar-sh/oar/wiki/GitHub-Copilot#switch). |
| Claude API | Fails with its note, as a started Claude API chat does. |
| OpenAI, Cursor, DeepSeek | Fail at the worker once the key is gone. Switching them off without removing the key changes nothing for an open chat. |
| Claude, Grok, Claude Cloud | Run as in a started chat: switching them off only takes them out of the dialog. |

Switch the provider on again, or start a new chat on a provider that is on.
Before 0.9.30 a conversation that had not sent a message moved to Copilot when
Claude, Claude API or Grok was switched off, or the OpenAI, Cursor, DeepSeek or
Claude API key was removed, and switching Grok on moved empty Copilot chats to
Grok.

OpenAI, Cursor, DeepSeek and Claude API do not let you remove the key while one of their
conversations has sent a message or has one queued. Switch the provider off
for new chats instead.

<a id="folder"></a>

## The working folder

The agent works in a folder on the relay host. The **Working directory** list
offers, in this order:

| Entry | What it is |
|---|---|
| **Default** | The folder the relay uses when you pick nothing. It is the **Default CWD for new sessions** from [**Settings → General**](https://github.com/oar-sh/oar/wiki/Settings#general), or the relay's own workspace folder when that is empty. If the saved folder is gone, a notice says "Saved default CWD is unavailable. Update it in Settings." |
| The open conversation's folder | Its current working directory. |
| The relay workspace | The relay's own workspace folder. |
| The file browser's folder | The folder open in [**Browse files**](https://github.com/oar-sh/oar/wiki/The-file-browser). |
| Recent folders | Folders recent conversations used; the relay remembers the last 12. |
| **Custom path…** | A text field for the full path of a folder on the relay host. |

The 📁 button next to the list opens the [file explorer](https://github.com/oar-sh/oar/wiki/The-file-browser#picker) to pick a folder. The
folder you pick lands in the **Custom path…** field and is checked the same
way as one you type. **📁+ New folder** in that explorer can create the folder
you need.

Underneath, the dialog says where the chat will start, for example
`This chat starts in /home/dev/projects/shop.` The folder of your last chat is
selected again next time if it is still in the list. This is remembered per
browser, and only once the conversation exists, so a refused path never
becomes the next default.

The folder is applied before the conversation's worker first launches, so the
first launch already happens there. A path must be an absolute path to an
existing folder. If it is not, or it is outside the
[allow list](#allow-list), the relay refuses it, the dialog stays open and you
can fix it. If the folder disappears between the check and the start, the chat
is created anyway, in the default folder, and a notice says so.

<a id="change-cwd"></a>

### Changing it later

[**🗂️ Change CWD**](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu) in the conversation's `︙` menu opens a dialog that shows the
**Current CWD** and the **Next launch** folder. Enter a **Manual path** (📁
opens the explorer) or choose from **Known CWDs**; a manual path wins over the
list. Two buttons decide when it takes effect:

| Button | Effect |
|---|---|
| **🗂️ Save next-launch CWD** | Saves the folder. The running agent keeps its current folder; the new one applies the next time the conversation's agent launches. |
| **🚀 Set new CWD and (re)launch** | Saves the folder, stops the agent and starts it again in the new folder. It waits for a running turn: "Wait for the active turn to finish before changing CWD." |

If the running agent keeps its folder after a relaunch, a notice says so and
tells you to stop it and launch again. A Claude Cloud conversation has no
**Change CWD**: it works on a clone at Anthropic.

<a id="allow-list"></a>

### Limiting where chats may start

To keep conversations inside certain folders, set `workspaceRootAllowList` in
the relay's [config file](https://github.com/oar-sh/oar/wiki/config.json) to a list of absolute paths:

```json
{
  "workspaceRootAllowList": ["/home/dev/projects", "/srv/sites"]
}
```

A folder is allowed when it is one of the listed folders or inside one.
`COPILOT_WORKSPACE_ROOT_ALLOW_LIST` sets the same list from the [environment](https://github.com/oar-sh/oar/wiki/Environment-variables),
separated by your platform's path delimiter; if both are set, the variable
wins. The relay reads it when it starts. Unset, or an empty list, allows any
existing folder. The list checks every folder you pick or type in the New chat
dialog and in **Change CWD**, and refuses one outside it. **Default** sends no
folder, so the list does not check it. An entry that is not an existing folder
is logged and left out, so a typo cannot lock you out.

<a id="title"></a>

## The title

A new conversation is called **New Conversation**. Rename it in the
conversation's [`︙` menu](https://github.com/oar-sh/oar/wiki/The-conversation-menu#menu) with **✍️ Edit conversation title**, or right-click
its row in the [list](https://github.com/oar-sh/oar/wiki/The-conversation-list#menu) (a long press on a phone) and choose **Edit title**. A
title cannot be empty and is at most 120 characters.

<a id="start"></a>

## When you press Start chat

1. The button is disabled while the relay works, and the dialog stays open.
2. The relay checks the folder, creates the conversation with your provider,
   model and effort, and saves the folder.
3. The relay then starts the conversation's worker process. The chat opens
   when that has succeeded.
4. The chat opens empty, with **No messages yet** and the line **Start the
   conversation below**. The folder is shown in the header.

If the worker could not start, the conversation exists anyway and opens, with a
notice: "The chat was created, but its session could not start: …". If the relay
rejected something, such as the folder, the dialog stays open with the message
and you can correct it and press **Start chat** again.

A Claude Cloud chat creates its session at Anthropic with your first message,
not when you press **Start chat**.

<a id="cloud"></a>

## Claude Cloud: repository and branch

A [Claude Cloud chat](https://github.com/oar-sh/oar/wiki/Claude-Cloud#start) works on a clone of a GitHub repository, so the dialog
shows **Repository** and **Branch** instead of a reasoning effort. The
**Working directory** only fills them in: it is read for its GitHub remote and
current branch, and nothing runs in it.

| Field | What you enter |
|---|---|
| **Repository** | `owner/repo` or a GitHub URL. The list suggests the repositories the Claude GitHub app can reach, and **↻** reads it again. |
| **Branch** | A branch name, with suggestions for the chosen repository. Empty means the repository's default branch. |

The model list is the Claude provider's, without the `[1m]` variants.
<kbd>Added in 0.9.43</kbd> The model preselected is the one this browser last started a
cloud chat on, else the first; before 0.9.43 it was the Claude Cloud tab's
**Default model**. Errors appear next to the field they are about, for example
"Enter a GitHub repository." The dialog also warns about commits that are not
pushed, changes that are not committed and a repository the app cannot reach.

<a id="image"></a>

## OpenAI Image: quality and size

An [**OpenAI Image (BYOK)**](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-start) chat offers only image models. The reasoning row
is called **Quality** instead, and a **Size** row appears:

| Model | Sizes |
|---|---|
| `gpt-image-*` and other image models | `auto`, `1024x1024`, `1536x1024`, `1024x1536` |
| `dall-e-3` | `1024x1024`, `1792x1024`, `1024x1792` |
| `dall-e-2` | `256x256`, `512x512`, `1024x1024` |

The size you used last is preselected when the model offers it; otherwise the
first size in the list.

<kbd>Added in 0.9.25</kbd> Once the chat is open, its composer offers more: a custom size,
`xhigh` and `max` on the newest models, up to four pictures per message, the
format and background, and presets. See [The composer in an image
chat](https://github.com/oar-sh/oar/wiki/OpenAI-and-OpenAI-Image#image-composer).

<a id="by-provider"></a>

## By provider

What differs between the providers is below.

| Provider | Shown in the list as | Offered when | Differences in the dialog |
|---|---|---|---|
| GitHub Copilot | **Copilot** | <kbd>Added in 0.9.30</kbd> Copilot is switched on | Shows the read-only **Context window** when known. |
| OpenAI | **OpenAI (BYOK)** | OpenAI is switched on | Models are the ones saved for the key. |
| OpenAI Image | **OpenAI Image (BYOK)** | OpenAI is switched on | Image models only. **Quality** and **Size**. |
| Claude | **Claude SDK** | Claude is switched on | Efforts per model; **Ultracode** on `xhigh` models. |
| Claude Cloud | **Claude Cloud** | Claude Cloud is switched on | **Repository** and **Branch**, no effort, no **Change CWD**. |
| Cursor | **Cursor SDK** | Cursor is switched on | Efforts per model; some models show `none` as **default**. |
| Grok | **Grok** | Grok is switched on | None. |
| DeepSeek <kbd>Added in 0.9.17</kbd> | **DeepSeek** | **Enable DeepSeek for New Chat model selection** is on, which needs a saved API key | Effort `low`, `high` or `max` on every model; `high` when there is no last effort to take over. See [DeepSeek](https://github.com/oar-sh/oar/wiki/DeepSeek#reasoning-effort). |

Which providers to switch on, and how, is covered in [Providers at a glance](https://github.com/oar-sh/oar/wiki/Providers-at-a-glance#switching-on).

---

<sub>This page mirrors <a href="https://oar.sh/docs/sessions/starting-a-conversation/">oar.sh/docs/sessions/starting-a-conversation/</a>. Changes made here are overwritten.</sub>
