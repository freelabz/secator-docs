---
description: ... or how to drive the AI agent from its full-screen terminal UI.
---

# AI terminal UI

When you run the [`ai` task](ai-task.md) in an interactive terminal, it opens a
full-screen **TUI**: you watch the agent work, answer its questions and
permission prompts, steer it mid-turn, and inspect what it found without leaving
the conversation.

```bash
secator x ai example.com -p "Map the attack surface of this host"
```

Pass `--no-tui` to use the plain headless loop instead (see
[Execution paths](ai-task.md#execution-paths-tui-vs-headless)).

***

## Layout at a glance

From top to bottom:

| Area | What it shows |
| --- | --- |
| **Conversation** | The agent's replies, one card per action (task, workflow, shell command, query), finding rows, subagent rows and permission prompts. |
| **Status line** | What the agent is doing right now, with a pulsing dot and the elapsed time, then the number of background jobs still running. |
| **Input box** | Where you type. The session name sits on its top rule; key hints sit at its right. |
| **Meta bar** | Guardrails (enforced / bypass), mode, model, `iterations: n/max`, the context meter and the workspace. |

Two side panels open on the right on demand: the [findings panel](#findings-panel)
(**ctrl+f**) and the [background jobs panel](#background-jobs-panel) (**ctrl+r**).

***

## Typing and steering

Press **enter** to send a message. For a new line, use **alt+enter**,
**shift+enter** or **ctrl+j**.

While the agent is working, the key hints change to `esc stop · enter steer`:

- To **steer** a running turn, type a message and press **enter**. The agent
  reads it at its next step, without stopping what it is doing.
- To **stop** the current turn, press **esc**.

When the agent is idle, the hints read `↑ recall · / commands · ? keys`.

### Recalling earlier messages

To send something again, press **up** on the first line of the input (or
**down** on the last line) to walk through the messages you already sent. If you
type some text first, up and down only recall the messages that match it.

### Answering questions and multi-select

When the agent offers choices, they appear as a list under its message:

- **Single choice**: move with **↑/↓**, send with **enter**.
- **Multiple choices** ("Pick one or multiple choices"): toggle entries with
  **space** (a `✓` marks a chosen entry, a `○` the others), then send with
  **enter**.
- Press **tab** to add more details in the input before sending, or **esc** to
  dismiss the list and type your own answer.

A permission prompt works the same way (**↑/↓**, **enter**), and **esc** denies
it. If the list lost focus, click it once to focus it again.

***

## Slash commands

Type a command at the start of the input. **tab** completes a command name, and
`/help` lists them all. A message that only starts with `/` (a path, for
example) still goes to the agent.

| Command | What it does |
| --- | --- |
| `/help [command]` | List every command and the keyboard shortcuts, or show one command's details (`/help export`). |
| `/compact` | Summarize the conversation so far to free context. The latest turns stay as they are; the older ones are replaced by a summary the model writes (one model call). Runs at once at the end of a turn, or at the agent's next step while it works. |
| `/export [md\|html]` | Save the conversation as `session.md` (default) or `session.html` in the session's reports folder. Every message, tool call and tool result is included (long results are cut at 4000 characters). Hosts stay as they are; secrets are replaced by `[REDACTED]` (see [What `/export` masks](#what-export-masks)). |
| `/find [text]` | Jump to the latest line containing `text` (case-insensitive), unfolding the cards around it. `/find` alone goes to the next older match, and wraps around. |
| `/name <name>` | Rename the conversation. The name shows on the input box and is saved with the session, so you can find it again with `--resume`. |
| `/fallback` | Re-run the last turn on the fallback model (see [Fallback model](ai-task.md#fallback-model)). Your next message goes back to your own model. `/retry-fallback` is an older alias. |
| `/iterations reset` | After the run reached its [iteration cap](ai-task.md#iteration-cap), restart the count at 0 with the run's cap and let the agent continue, without typing a message. Typed with anything other than `reset`, it shows its usage. |
| `/model-view` | Toggle the model view: the conversation exactly as the model receives it (system prompt, injected instructions, raw tool calls, tool results). With PII encryption on, hosts, IPs and emails show as the placeholders the model saw. Display only; run it again to go back. |

{% hint style="info" %}
`/compact`, `/export`, `/name`, `/fallback`, `/iterations` and `/help` also work
at the prompt of the headless terminal loop (`--no-tui`). `/find` and
`/model-view` are TUI-only.
{% endhint %}

Example: free some context, then save a shareable copy of the session.

```
/compact
/export html
```

### What `/export` masks

An export shows real hosts, IPs and emails (not the placeholders the model saw),
but replaces credentials with `[REDACTED]`:

- secret values of your environment variables (names containing words such as
  key, token, secret or password);
- passwords in URLs (`https://user:[REDACTED]@example.com`), `Authorization`
  headers, API tokens and private keys;
- `password=...` / `"password": "..."` style values;
- command-line credentials: the password of `-u user:pass` (`curl -u admin:[REDACTED]`)
  and the value of `--password` / `--pass`.

A `-u` followed by a URL (as in `sqlmap -u http://example.com/?id=1`) is a URL,
not a credential, and stays as is.

***

## Keyboard shortcuts

Press **?** in an empty input (or type `/help`) to see this list in the TUI.

| Key | Action |
| --- | --- |
| **enter** | Send the message, or answer the pending question. |
| **alt+enter** / **shift+enter** / **ctrl+j** | New line. |
| **tab** | Complete a `/command`. |
| **shift+tab** / **ctrl+g** | Toggle guardrails (enforced / bypass, see [Dangerous mode](ai-task.md#dangerous-mode)). |
| **ctrl+t** | Cycle the mode (auto / scan / chat / exploit). |
| **ctrl+o** | Expand / collapse all cards. |
| **ctrl+f** | Open / close the findings panel. |
| **ctrl+r** | Open / close the background jobs panel (or click the running count on the status line). |
| **ctrl+l** | Context usage: tokens by kind of content (or click the context %). |
| **esc** | Stop the current turn while the agent works; deny a permission prompt; otherwise back to the choice list. |
| **up** / **down** | Recall the messages you sent (on the first / last line of the input). |
| **down** | Scroll to the latest message. |
| **pageup** / **pagedown** | Scroll the conversation by a page. |
| **home** / **end** | First / latest message (when the input is empty). |
| **?** | Keys and commands (in an empty input). |
| **ctrl+c** | Copy the selection, otherwise quit. |

### Copying text and opening links

Select text with the mouse and press **ctrl+c** to copy it. With a selection
active, ctrl+c never quits or cancels the run. If no clipboard tool is
installed, the TUI tells you which one to install.

To open a link, **ctrl+click** it. This works on URLs (`http://`, `https://`,
`file://`) and on existing absolute or `~/` file paths, including paths followed
by a line number such as `/tmp/poc.py:12`. They open with your system's default
handler (browser, editor or file manager).

***

## Reading the conversation

### Streaming replies

The agent's reply appears as it is written, word by word. To turn streaming off
(for example with an endpoint that does not support it), set:

```bash
secator config set addons.ai.stream false
```

### Action cards and grouped command rows

Each action is a card with a status icon: a spinner while it runs, then a check
or a red cross. Click a card (or press **ctrl+o** for all of them) to expand its
output.

When the agent runs several commands in a row without commenting between them,
they fold into one row:

```
Ran 4 commands  ·  1 failed  ▶
```

Click it (or focus it and press **enter**) to unfold the commands.

### Finding-action rows

When the agent records or changes a finding, the row reads like a diff line:

| Mark | Meaning |
| --- | --- |
| `+` (green) | A finding or a proof-of-concept was added. |
| `~` (amber) | A finding was changed in place: an update, or a status such as exploited, false positive or fixed. |

The row shows the finding on one line followed by what changed
(`· severity: medium → high`). Click it to see the whole finding and the text the
agent recorded with it, such as a proof-of-concept or a reason.

### Blocked actions

An action the guardrails denied shows with a shield, `🛡 Blocked`, so you can
tell a guardrail decision from a failed command.

### Subagent rows

A [subagent](ai-task.md#subagents) shows as a row with a robot head (`🤖`), a
spinner while it runs and a green check once it hands back, plus the start of the
objective it was given. Click the row (`· open`) to read the subagent's own
conversation. That view is read-only; click **← Back to conversation** to return.

### Attack surface trees

In `scan` and `exploit` modes, the agent recaps the attack surface as a compact
text tree, for example:

```
example.com
├─ 443/https — nginx 1.18 · 1 vuln (TLS 1.0 enabled, medium)
└─ 8080/http — Jenkins 2.346 · CVE-2024-23897 unauth file read (critical) — EXPLOITED
```

***

## Panels

### Findings panel

Press **ctrl+f** to open the findings panel on the right. It lists the
workspace's findings sorted by severity, and updates while tasks run. Drag its
edge to resize it, and press **ctrl+f** again to close it.

### Background jobs panel

Press **ctrl+r** (or click `N running` on the status line) to list the
background jobs and subagents running right now. Move with **↑/↓**, open one with
**enter**, close the panel with **esc**.

***

## Status and meta bar

### Iterations

The meta bar shows `iterations: n/max`: how many agent steps the run used out of
its budget. When `n` reaches `max`, see [Iteration cap](ai-task.md#iteration-cap).

### Context meter

The context meter shows how full the model's context window is, as a small
bar and a percentage. It is grey under 50%, amber from 50% and red from 85%.
When the context passes 50% and 75%, the TUI offers to compact the conversation.
Click the percentage (or press **ctrl+l**) to see which kinds of content use the
tokens; press **esc** or **ctrl+l** to go back.

***

## Notifications and theme

The TUI rings the terminal bell when a permission prompt is waiting for you, and
when a turn that took 10 seconds or more ends. To turn it off:

```bash
secator config set addons.ai.tui_bell false
```

The colors follow your terminal: with `addons.ai.tui_theme` set to `auto` (the
default), the TUI draws for a light background when the terminal's `COLORFGBG`
variable says its background is white. To force a theme:

```bash
secator config set addons.ai.tui_theme light   # or: dark, auto
```
