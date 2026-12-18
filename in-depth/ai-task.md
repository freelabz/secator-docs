---
description: ... or how to run an autonomous, permission-gated pentest agent with secator.
---

# AI task

The `ai` task is an autonomous security assistant that drives `secator` from
natural language. You give it a target and a prompt; it reasons in a loop,
runs `secator` tasks and workflows, executes shell commands, queries your
workspace findings, records results, and explains what it found - all under a
permission engine you control.

It is an ordinary `secator` task, so everything you know about targets, drivers,
workspaces, and output already applies:

```bash
secator x ai testphp.vulnweb.com -p "Scan this host for vulnerabilities"
```

{% hint style="warning" %}
**Only run the `ai` task against targets you are authorized to test.** The agent
can actively scan, fuzz, and attempt exploitation. Keep it inside a scope you
own or have explicit permission to assess (see [Scope](#scope)).
{% endhint %}

***

## Installation

The AI capabilities ship as an addon. Install it, then run the setup wizard to
pick a model and store your API key:

```bash
secator install addons ai
secator x ai setup
```

If the addon is missing, the task exits with a reminder to run
`secator install addons ai`.

***

## Execution paths: TUI vs headless

How a run behaves depends on whether you launch it interactively (with a TTY) or
headless. Interactively, the task opens a full-screen **TUI** where you watch the
agent reason, answer its permission prompts, and toggle its mode/guardrails live.
Headless (no TTY, or driven from a calling application / another task), it runs
the same agent loop but resolves questions through the configured
[`--interactive`](#interactive-modes) backend instead of the terminal. Pass
`--no-tui` to force the headless loop even on a TTY.

```mermaid
flowchart TD
    A["secator x ai TARGET -p '...'"] --> B{"interactive TTY?"}
    B -- yes --> C["TUI"]
    B -- no --> D["headless loop"]
    C --> E["live view: reasoning, actions, results"]
    C --> F["shift+tab: toggle bypass (dangerous)"]
    C --> G["ctrl+t: cycle mode (auto/scan/chat/exploit)"]
    C --> H["permission prompts answered in-terminal"]
    D --> I["--interactive local|remote|auto resolves questions"]
    E --> J["agent loop: plan -> act -> observe"]
    I --> J
    J --> K{"action allowed by permission engine?"}
    K -- allow --> L["run action"]
    K -- deny --> M["blocked, agent informed"]
    K -- ask --> N["prompt operator"]
    L --> J
    N --> J
```

The TUI exposes two live toggles documented below: **shift+tab** toggles
[Dangerous mode (`--dangerous`)](#dangerous-mode) and **ctrl+t** cycles the
[mode (`--mode`)](#modes).

For everything else the TUI offers (slash commands such as `/compact`,
`/export` or `/find`, key bindings, the findings panel, links, the context meter
and the light / dark theme), see [AI terminal UI](ai-tui.md).

***

## Configuration

Configure the addon under the `addons.ai.*` keys. Every key is also settable via
an environment variable of the form `SECATOR_ADDONS_AI_<KEY>`.

```bash
secator config set addons.ai.default_model claude-sonnet-4-6
secator config set addons.ai.api_key sk-...
```

| Key | Default | What it does |
| --- | --- | --- |
| `api_key` | `''` | API key for the LLM provider. Env: `SECATOR_ADDONS_AI_API_KEY`. |
| `api_base` | `''` | Base URL of the LLM endpoint. Leave empty for the provider default. Env: `SECATOR_ADDONS_AI_API_BASE`. |
| `default_model` | `claude-sonnet-4-6` | Model used for the main agent loop. |
| `intent_model` | `claude-haiku-4-5` | Smaller/cheaper model used only to classify your prompt into a mode. |
| `fallback_model` | `''` | Model a declined turn is retried on once (see [Fallback model](#fallback-model)). Empty: no fallback. |
| `temperature` | `0.7` | Sampling temperature for the agent. |
| `stream` | `true` | Show the model's reply as it is written (TUI). Turn off for an endpoint that does not stream. |
| `max_output_tokens` | `16384` | Output-token budget: the reply cap sent to a model whose own limit litellm does not know, and the room kept free for the reply when trimming the conversation. See [Reasoning models and the output cap](#reasoning-models-and-the-output-cap). |
| `max_tokens_total` | `100000` | Hard conversation cap; the oldest messages are truncated beyond this. |
| `max_iterations` | `100` | Max agent-loop iterations. Set to `-1` (or any value `<= 0`) to **disable the cap** - the run continues until the model stops on its own (bounded by a high internal ceiling). See [Iteration cap](#iteration-cap). |
| `context_window` | `128000` | Fallback context-window size for a model litellm doesn't know about. |
| `max_subagents` | `10` | Max [subagents](#subagents) one run may spawn in total. `0` disables subagents. |
| `subagent_max_unapproved` | `3` | A subagent stops and hands back after this many denied actions in a row. `0` never stops it. |
| `background_max_jobs` | `3` | [Background jobs](#background-jobs) (background calls and subagents) running at once. |
| `background_wake` | `true` | Give the agent a turn when background jobs end while it waits for you. |
| `background_wake_debounce` | `10` | Jobs ending within this many seconds of the first one share a single wake turn. |
| `background_max_wakes` | `5` | Max wake turns per message you send. |
| `tui_bell` | `true` | Ring the terminal bell when a permission prompt waits, or when a turn of 10 s or more ends. |
| `tui_theme` | `auto` | TUI colors: `dark`, `light`, or `auto` (light when the terminal's `COLORFGBG` says its background is white). |
| `user_response_timeout` | `600` | Seconds the agent waits for an interactive answer before giving up. |
| `encrypt_pii` | `true` | Redact detected PII (emails, IPs, hostnames) before sending text to the LLM. |
| `custom_disallow_config_token` | `false` | When on, a caller-overridden `api_base` must come with its own `api_key` - the configured key is never reused on a different endpoint. |
| `extra_tools` | `[]` | Names of [custom tools](#custom-tools) added to **every** run on top of the mode's built-in tools. Env: `SECATOR_ADDONS_AI_EXTRA_TOOLS` (comma-separated). |
| `permissions` | *(see [Permission engine](#permission-engine))* | The allow/deny/ask rules the agent runs under. |

{% hint style="info" %}
`max_tokens` and `max_results` are no longer read. A config file that still sets
them keeps loading: the key is dropped with a one-time notice.
{% endhint %}

For example, to give a reasoning model more room and keep the TUI quiet:

```bash
secator config set addons.ai.max_output_tokens 32768
secator config set addons.ai.tui_bell false
```

Most of these have a matching run option so you can override them per run - e.g.
`--model`, `--api-base`, `--api-key`, `--temperature`, `--max-iterations`,
`--max-tokens-total`, `--intent-model`, `--extra-tools`.

***

## Models and providers

The `ai` task uses [litellm](https://github.com/BerriAI/litellm) under the hood,
so any model litellm supports works - just set `default_model` (and the matching
provider key) accordingly.

To point the agent at a local or OpenAI-compatible endpoint (e.g. a self-hosted
model server), pass `--api-base` and `--model`:

```bash
secator x ai testphp.vulnweb.com \
  -p "Summarize the open ports" \
  --model openai/my-local-model \
  --api-base http://localhost:8000/v1 \
  --api-key sk-local
```

{% hint style="info" %}
For a model litellm does not have registry info for (e.g. a custom/self-hosted
one), the task warns and falls back to `addons.ai.context_window` for the
context-window size. Set that config key to your model's real window.
{% endhint %}

### Streaming replies

In the TUI, the agent's reply is streamed: you see it as the model writes it.
Streaming is on by default; turn it off with
`secator config set addons.ai.stream false` if your endpoint does not support it.
When a non-streaming call gets a streamed (SSE) answer anyway, the task retries
it as a stream, so such endpoints work either way.

### Reasoning models and the output cap

A reasoning model can spend its whole output budget "thinking" and return an
empty reply (`finish_reason=length`). Two things help:

- The default output budget, `addons.ai.max_output_tokens`, is `16384`. It is
  used for a model whose own output limit litellm does not know (typically a
  custom or self-hosted model). Raise it if your model reasons at length.
- When a reply still comes back empty and truncated, the task warns and retries
  it **once** with three times the cap (up to 65536 tokens). If the retry
  answers, the raised cap is kept for that endpoint and model for the rest of
  the run, so later turns don't truncate again. Both calls are counted in the token usage.

### Fallback model

Set `addons.ai.fallback_model` (or `--fallback-model`) to a second model, served
by the same endpoint and credentials. When the main model declines a turn, the
turn is retried once on the fallback, with a notice. Most refusals, content
blocks and outages fail over on their own; to force it, type `/fallback` at the
prompt. The fallback stays on for that turn only: your next message goes back to
your own model.

```bash
secator config set addons.ai.fallback_model openai/my-other-model
```

***

## Modes

The agent operates in one of six modes. Each mode controls which actions the
agent is even allowed to attempt (see [Tools per mode](#tools-per-mode)):

| Mode | What it can do |
| --- | --- |
| `chat` | **Read-only.** Read and explain workspace data, look up run history, fetch a known page or search the web, delegate a subagent, and stop. It cannot run shell, tasks/workflows, or write findings. |
| `scan` | Actively scan: run tasks/workflows and shell commands, exploit, and write or curate findings. |
| `exploit` | Verify a single vulnerability by actually exploiting it and record a proof-of-concept. |
| `research` | Research a vulnerability (CVE or 0-day): find or craft a working PoC in a sandbox lab, using adversarial subagents, and record it. |
| `monitor` | Re-verify the **existing** findings against their targets and record what changed. It cannot scan for or add new findings, run tasks/workflows, or spawn subagents. |
| `contribute` | Author new `secator` tasks / workflows / scans (or framework code) and prove them with real, reproducible tests. It runs runners to exercise its code but does not write findings. |

Select a mode explicitly with `--mode`:

```bash
secator x ai testphp.vulnweb.com -p "Enumerate the web app" --mode scan
```

`research`, `monitor` and `contribute` are only used when you select them with
`--mode`; auto mode (below) picks between `chat`, `scan` and `exploit`.

In the TUI you can change mode live with **ctrl+t**.

When `scan` and `exploit` recap what they found, they draw the attack surface as
a compact text tree: each target, its open ports and services, and the findings
under them (with their status in `exploit`):

```
example.com
├─ 443/https — nginx 1.18 · 1 vuln (TLS 1.0 enabled, medium)
└─ 8080/http — Jenkins 2.346 · CVE-2024-23897 unauth file read (critical) — EXPLOITED
```

{% hint style="info" %}
The `scan` mode was previously called `attack`. The old name is still accepted
as an alias and maps to `scan`.
{% endhint %}

### Auto mode and self-escalation

If you don't pass `--mode` (or pass `auto`), the mode is **auto-detected** from
your prompt and **re-classified every turn**, so the agent follows the
conversation (chat ↔ scan ↔ exploit). A fast deterministic pre-classifier
handles unambiguous prompts; anything ambiguous is sent to the small
`intent_model`.

In an auto session the agent may **self-escalate** to a more capable mode when
the task needs it, via the `change_mode` action - for example, moving from
read-only chat into scan when you ask it to actually run a tool. Two guardrails
apply:

- An auto session **never silently de-escalates to `chat`** once it has entered
  an action mode (a mid-engagement aside won't strip its ability to record a
  finding).
- A **user-pinned `chat`** (you passed `--mode chat`) stays read-only - the
  agent cannot self-escalate out of it; it can only suggest that *you* switch.

A concrete `--mode` you pass is **pinned**: it sticks for the whole session and
the agent will not silently escalate out of it.

### Tools per mode

Each mode's built-in system prompt is a Markdown file under
`secator/ai/prompts/modes/` whose YAML frontmatter declares the tools that mode
exposes, in a `tools:` key. Entries are shell-style globs over tool names:
`*` matches every tool, `run_*` matches every `run_...` tool, and a leading `!`
excludes a tool:

| Mode | `tools:` |
| --- | --- |
| `scan` | `["*"]` |
| `exploit` | `["*"]` |
| `research` | `["*", "!change_mode"]` |
| `chat` | `["query_workspace", "fetch_url", "list_runners", "get_runner", "update_plan", "web_search", "run_subagent", "check_background_jobs", "cancel_background_job", "message_subagent", "change_mode", "stop"]` |
| `monitor` | `["query_workspace", "run_shell", "mark_vuln_false_positive", "mark_vuln_fixed", "update_finding", "add_note", "check_background_jobs", "cancel_background_job", "stop"]` |
| `contribute` | `["run_*", "query_workspace", "fetch_url", "update_plan", "web_search", "list_runners", "get_runner", "stop_runner", "check_background_jobs", "cancel_background_job", "message_subagent", "stop"]` |

These globs only ever match the **built-in** tools. A [custom tool](#custom-tools)
is never picked up by a mode's globs - not even by `*` - so installing one can't
silently widen what a mode can do. Custom tools are added per run (or per
installation) with `extra_tools`; a mode's `!name` exclusion still removes one.

The frontmatter of a prompt file looks like this:

```markdown
---
name: research
type: mode
modes: [research]
description: "System prompt for RESEARCH mode: ..."
tools: ["*", "!change_mode"]
---
<prompt body>
```

`name` matches the file name, `type` is one of `mode` (a full per-mode prompt),
`partial` (a fragment included into a mode prompt), `injected` (appended at
build time, e.g. the end-of-turn rules) or `utility` (a standalone prompt such
as the mode classifier). The frontmatter is metadata only and is never sent to
the model.

***

## Prompts and context

Provide the task with a prompt via `-p/--prompt`. The prompt may be a literal
string or a path to a file (local/CLI runs only):

```bash
secator x ai testphp.vulnweb.com -p "Find and rank the exploitable vulnerabilities"
secator x ai testphp.vulnweb.com -p ./prompts/engagement.txt
```

If you run interactively with no prompt, the task opens a full-screen prompt so
you can type one.

Pass structured context (findings, objective, scope hints) with
`--context` as a dict.

***

## Interactive modes

`--interactive` selects how the agent asks you questions mid-run:

- `local` (default for synchronous CLI runs) - prompts you in the terminal.
- `remote` - reads/writes answers through the workspace store, for headless runs
  driven by a calling application.
- `auto` - picks a backend automatically.

***

## Sessions and resume

Each run is a session. Name one with `-n/--name`, and resume a previous session
with `--resume`:

```bash
secator x ai testphp.vulnweb.com -p "Scan this host" --name webapp-assessment
secator x ai --resume
```

`--resume` shows a picker of prior sessions, restores the conversation and its
findings, and continues where you left off (re-detecting the mode from your next
message when the session was in auto mode).

***

## Subagents

A **subagent** is a second agent the main agent starts (the `run_subagent`
action) to work one focused objective - for example, validating and exploiting a
vulnerability end to end - in a fresh context window, then hand back a summary.
The main agent (the *parent*) keeps working meanwhile, and its own context stays
small. Each subagent has its **own conversation** (its own session id), runs on
the same model as its parent, and cannot start subagents of its own.

The agent uses a subagent for big, multi-step work, or when you ask for one:

```
Spawn a subagent to verify the SQL injection on https://app.example.com/search
and record a PoC, while you keep enumerating the other hosts.
```

A run may start up to `addons.ai.max_subagents` subagents in total (default
`10`; `0` disables them).

### Running in the background

A subagent always runs as a [background job](#background-jobs): the parent does
not wait for it. In the TUI it appears as a row with a robot head (`🤖`) and a
spinner, which turns into a green check when it hands back. Click the row to read
the subagent's own conversation (see [AI terminal UI](ai-tui.md#subagent-rows)).
When it ends, the parent reads its handback (summary and what it recorded) and
reports it to you.

### Messaging a running subagent

To change what a running subagent does, tell the main agent - it relays your
message with the `message_subagent` action:

```
Tell the subagent to also check the /admin panel, and to skip the login form.
```

The subagent reads the message at its next step, as a message from its parent,
and its answer comes back in its handback.

### Resuming a finished subagent

A subagent that already finished can be woken up with a new message. It
continues its own stored conversation from where it left off, with your message
as its next turn, and its new answer comes back as a new background job:

```
Ask the subagent that exploited the SQL injection to also dump the table names.
```

Because each subagent's conversation is stored under its own session id, this
also works after a restart, whatever driver stores your results:
[resume the session](#sessions-and-resume) with `--resume`, then ask the agent to
message the subagent again. A resumed subagent
keeps the permissions you approved when it was first started.

### Subagent permissions

Before it starts a subagent, the parent declares the shell commands and targets
the subagent will need. You are asked **once**, up front, for the ones that need
approval; what you approve applies to that subagent only. If you deny, the
subagent is not started.

When a running subagent needs something it was not granted, the request goes to
its **parent**, and the subagent's action waits:

- If the parent is allowed that action itself, it is approved.
- Otherwise, the parent can deny it, or relay it to **you**: you get a prompt
  such as `Permission request from subagent sa-1a2b3c4d: ...`, answered like any
  other permission prompt.
- In a run with nobody to answer (headless), the request is denied.

A parent alone can only deny: an allow always comes from the rules you set or
from you. After `addons.ai.subagent_max_unapproved` denials in a row (default
`3`), the subagent stops and hands back exactly what was blocked, so you can
approve it or let the parent do the work.

***

## Background jobs

Long work runs as a **background job** (id `bg-N`; subagents use `sa-...`) so the
agent can keep going without waiting:

- every subagent and every workflow;
- a task that is long-running, split into chunks, or run on many targets (for
  example `nuclei`, a fuzzer with a big wordlist, or `naabu` on more than 10
  hosts);
- a shell command the agent chooses to run in the background, such as a
  listener or a lab server.

Light tasks run in the foreground. Up to `addons.ai.background_max_jobs` jobs
(default `3`) run at once; they have no timeout of their own. The agent reads a
job's results with `check_background_jobs` and stops the ones it no longer needs
with `cancel_background_job`. Jobs still running when the run ends are cancelled;
what they produced stays stored. In the TUI, the status line shows `N running`;
press **ctrl+r** to list them.

### Waking the agent when jobs end

When background jobs end while the agent is waiting for your next message, the
agent **wakes up** and gets a turn to report them: which job, what it found, and
what to do next. You don't need to ask "so?".

- Jobs that end within `addons.ai.background_wake_debounce` seconds (default
  `10`) of the first one are reported together, in one turn.
- At most `addons.ai.background_max_wakes` wakes (default `5`) happen per message
  you send.
- Set `addons.ai.background_wake` to `false` to turn waking off; the agent then
  reports ended jobs on your next message.

A headless run with nobody to answer always gets a turn once its jobs end.

***

## Tools and actions

Depending on the mode (see [Tools per mode](#tools-per-mode)), the agent can
call the following built-in tools:

| Tool | Purpose |
| --- | --- |
| `run_task` | Run a single `secator` task (e.g. `nmap`, `httpx`, `nuclei`, `ffuf`) against targets. |
| `run_workflow` | Run a `secator` workflow (a composed sequence of tasks). |
| `run_shell` | Run an arbitrary shell command for exploration, exploitation, or data analysis. |
| `run_subagent` | Spawn an autonomous subagent for a sub-objective. |
| `message_subagent` | Send a message to a running subagent, wake and resume a finished one, or answer a subagent's permission request. |
| `check_background_jobs` | Read the status and new results of background jobs and subagents. |
| `cancel_background_job` | Cancel a running background job. |
| `query_workspace` | Query stored findings with MongoDB-style queries (every query must be targeted). |
| `list_runners` | List this workspace's run history (scans / workflows / tasks, newest first). |
| `get_runner` | Get the live status of one task / workflow / scan. |
| `stop_runner` | Stop a running task / workflow / scan. |
| `fetch_url` | Fetch a single public web page and return its readable text. |
| `web_search` | Search the public web (CVE write-ups, PoC repos, tool docs). |
| `update_plan` | Maintain a short, user-visible to-do list for a multi-step task. |
| `add_finding` | Record a new finding (vulnerability, exploit, URL, ...) in the workspace. |
| `update_finding` | Update fields (severity, tags, CVEs, extra data) on an existing finding. |
| `add_note` | Attach an append-only note to an existing finding. |
| `mark_vuln_exploited` | Mark an existing vulnerability as exploited and attach a proof-of-concept. |
| `mark_vuln_exploit_failed` | Mark a real vulnerability it could not exploit this attempt. |
| `mark_vuln_false_positive` | Mark an existing vulnerability as a false positive. |
| `mark_vuln_fixed` | Mark a previously confirmed vulnerability that no longer reproduces as fixed. |
| `change_mode` | Switch its own operating mode (auto / pinned-action sessions only). |
| `stop` | End the turn when the request is fulfilled or blocked. |

Run tasks/workflows through the worker instead of inline with `--async-tasks`,
and tune batch concurrency with `--max-workers`.

### Custom tools

You can give the agent your own tools - for example one that formats findings
for your ticketing system. A custom tool is a Python file that defines one
`BaseTool` subclass; see [Writing AI tools](../for-developers/writing-ai-tools.md).

Custom tools are loaded from your templates directory (`~/.secator/templates`
by default), plus any directories listed in the `SECATOR_AI_TOOLS_DIRS`
environment variable (`:`-separated). A loaded tool is **not** active until you
name it, either for one run with `--extra-tools` or for every run with the
`addons.ai.extra_tools` config key. Both lists are merged:

```bash
# one run
secator x ai example.com -p "Summarize the open ports" --extra-tools word_count

# every run
secator config set addons.ai.extra_tools word_count
```

An `--extra-tools` / `addons.ai.extra_tools` name that doesn't match a loaded
tool makes the run fail with an error listing the known tools, so a typo or a
missing tools directory never fails silently.

***

## Output

The agent emits `Ai` output items for its prompts, reasoning/responses, each
action, tool results, follow-up questions, and stops, alongside the normal
`secator` finding output types (vulnerabilities, exploits, URLs, ports, ...)
that its tasks produce. Findings are persisted to the workspace like any other
`secator` result, so you can query them afterwards with `secator q`.

***

## Permission engine

Every action the agent attempts is checked against an allow / deny / ask rule
set before it runs. This is the core safety boundary, and it combines with the
optional [scope](#scope) boundary and [shell isolation](#shell-isolation).

```mermaid
flowchart TD
    A["agent wants to run_shell / reach target / read / write"] --> B{"--dangerous?"}
    B -- "yes (bypass)" --> Z["ALLOW everything, no prompt (scope also dropped)"]
    B -- no --> C{"target in scope?<br/>(deny wins over allow)"}
    C -- out_of_scope --> D["deny (or ask, unless scope_hard_deny)"]
    C -- in_scope / n/a --> E{"permission rule?"}
    E -- deny --> F["blocked"]
    E -- allow --> G["run"]
    E -- ask --> H["prompt operator"]
    H -- approved --> G
    H -- refused --> F
    G --> I{"--isolated?"}
    I -- yes --> J["run_shell inside per-runner Docker sandbox"]
    I -- no --> K["run on host"]
```

Rules are grouped under `addons.ai.permissions` into `allow`, `deny`, and `ask`
lists. Each rule names an action class and a set of patterns:

- `target(<hosts/urls>)` - network targets the agent may reach.
- `read(<paths>)` - filesystem paths it may read.
- `write(<paths>)` - filesystem paths it may write.
- `shell(<commands>)` - shell command names it may run.
- `task(<names>)` / `workflow(<names>)` - runners it may invoke.

Two placeholders expand at runtime: `{targets}` (the run's targets) and
`{workspace}` (the run's workspace path). A leading `~/` expands to your home
directory.

**Evaluation order is `deny > allow > ask > default-deny`.** A deny always wins;
an unmatched action falls through to `ask` (you're prompted), and if nothing
matches at all it is denied.

The built-in defaults, roughly:

- **allow** the run's own targets and GitHub (for public PoC/exploit clones),
  reads/writes inside the workspace and `/tmp`, a curated list of common
  read-only and recon shell commands, and all tasks/workflows.
- **deny** cloud metadata/loopback targets, reads of host secrets
  (`/etc/shadow`, `~/.ssh/*`, `~/.aws/*`), writes to system paths, and
  destructive commands.
- **ask** for anything else - arbitrary targets, interpreter/compiler shell
  commands (`python`, `bash`, `node`, `gcc`, ...), and arbitrary reads/writes.

The agent is also told in its system prompt never to touch host secrets,
environment variables, the `secator` config, or the workspace database -
exploiting the *target* is in scope; exploiting the host running `secator` is
not, and such actions are blocked regardless of what the prompt says.

### How shell arguments are classified

For a `run_shell` command, the engine decides for each argument whether it is a
**network target** (checked against `target(...)` rules and the scope) or a
**path** (checked against `read(...)` / `write(...)` rules):

- UNC forms (`//host`, `//host/share`, `\\host\share`) and non-HTTP scheme URLs
  (`smb://user@host:445/share`) are targets, normalized to `host` or
  `host:port`. For `smbclient -L //10.0.0.5` you are asked to approve the target
  `10.0.0.5`, not a read of a path.
- `http(s)://` URLs, dotted hostnames (`example.com`) and IP addresses are
  targets.
- Plain paths stay paths: `cat //etc/passwd` is a read of `/etc/passwd`.

The value you approve is exactly the value that gets checked, so approving a
target (or a broad "allow all" on a top-level path such as `/foo`) lets the
command run instead of prompting again.

A few more details you may notice in prompts:

- **`cd` is followed.** In `cd /tmp/lab && git clone https://github.com/example/poc && ls poc`,
  the relative path `poc` is checked as `/tmp/lab/poc`, so you are not asked
  about a read the command never does. A `cd` into an existing directory also
  holds for the commands after it on the same line, unless an earlier command may
  remove that directory. A `cd` inside a subshell (`( ... )`, `$( ... )`, one
  side of a pipe, or a background job) only applies inside it.
- **`curl --data-urlencode`** content is sent data, not a file path to check.
- A URL with a stray bracket (e.g. `https://[example.com/api`) is read as
  `https://example.com/api` and scope-checked, instead of denied as an invalid
  target. A valid IPv6 URL such as `https://[2001:db8::1]/` is left as is.

### Guardrail levels at a glance

The flags combine into escalating trust levels - from "gate everything" to
"trust the LLM". Each row shows which guardrail layers still apply:

| Mode | Command | Path | Target / scope | Approval prompts | Shell isolation |
|---|:---:|:---:|:---:|:---:|:---:|
| **default** | ✅ gated | ✅ gated | ✅ gated | yes | no |
| **`--in-scope` / `--out-of-scope`** | ✅ | ✅ | ✅ in-scope pre-approved | fewer¹ | no |
| **`--isolated`** | ❌ dropped² | ❌ dropped² | ✅ still enforced | targets only | ✅ Docker sandbox |
| **`--dangerous`** | ❌ | ❌ | ❌ scope dropped too | none | no |

¹ In-scope targets are pre-approved, so they don't prompt; out-of-scope targets
are denied (or prompt, unless `scope_hard_deny` is set). ² The sandbox container
*is* the command/filesystem boundary, so those layers drop to *allow* - but
network egress (targets) and sensitive-env access still gate.

### Dangerous mode

`--dangerous` skips **all** permission checks. Use it only in a throwaway, fully
isolated environment you control:

```bash
secator x ai testphp.vulnweb.com -p "..." --dangerous
```

In the TUI you can toggle it live with **shift+tab** (it flips the "bypass
guardrails" / "guardrails enforced" banner).

{% hint style="danger" %}
`--dangerous` removes the entire safety boundary. It **also disables scope
filtering** - `--in-scope` / `--out-of-scope` are intentionally dropped when
`--dangerous` is on, so nothing is filtered as out-of-scope and child runners
inherit no scope boundary. The agent can then run any shell command, reach any
target, and read/write any path the process can. Never use it against a shared
host or a target you don't fully own.
{% endhint %}

***

## Scope

On top of the permission rules you can give the run a hard target boundary with
`--in-scope` (an allow-list) and `--out-of-scope` (a deny-list). Deny wins over
allow, and out-of-scope targets are dropped from the run inputs entirely:

```bash
secator x ai app.example.com \
  -p "Assess this app" \
  --in-scope app.example.com,api.example.com \
  --out-of-scope admin.example.com
```

In-scope hostnames are resolved to their current IPs so the agent can reach an
in-scope host by either name or IP. The scope applies both to the AI run itself
and to **every child task/workflow the agent spawns** - each child runner
force-inherits the parent's `in_scope` / `out_of_scope`, so the agent cannot
escape the boundary by delegating. The active scope is injected into the system
prompt so the agent knows its boundaries and won't retry a denied target.

By default an out-of-scope network target that the agent tries falls through to
an interactive `ask`. Setting `security.scope_hard_deny`
(`SECATOR_SECURITY_SCOPE_HARD_DENY=1`) makes any out-of-scope network target a
hard deny instead of a prompt.

{% hint style="warning" %}
Scope only applies while the permission engine is active. As noted above,
[`--dangerous`](#dangerous-mode) currently disables scope filtering entirely.
{% endhint %}

***

## Shell isolation

`--isolated` runs every `run_shell` command inside a **per-run Docker container**
(Docker-in-Docker) instead of on the host. The container becomes the
command/filesystem boundary, so shell-command and path permission prompts are
dropped - but **target (network egress) and sensitive-env checks still apply**.
The sandbox container is torn down when the turn ends.

```bash
secator x ai testphp.vulnweb.com -p "..." --mode exploit --isolated
```

This requires Docker to be available. The default comes from
`security.shell_isolated` (`SECATOR_SECURITY_SHELL_ISOLATED=1`), so a sandboxed
worker can force isolation on for every AI run.

***

## PII encryption

By default (`--sensitive`, config `addons.ai.encrypt_pii`) the task redacts
detected PII - emails, IPv4 addresses, and hostnames - replacing them with
reversible placeholders before any text is sent to the LLM, and restoring the
originals in output. Disable with `--no-sensitive` if you need the raw values in
the transcript (for example when the model must reason about exact hostnames).

***

## Guardrails and limits

Several limits keep a run bounded and observable:

- **Iteration cap** - `--max-iterations` (default `100`). `-1` disables the user
  cap but a high internal ceiling still bounds a runaway loop. Each mode also
  imposes a floor. See [Iteration cap](#iteration-cap) below.
- **Token caps** - `max_tokens` per response and `max_tokens_total` for the
  whole conversation (oldest messages truncated beyond it).
- **Context warnings** - on by default (`--context-warnings` /
  `--no-context-warnings`); the task warns as the context window fills (around
  50% / 75%) and auto-summarizes older history past a high threshold.

***

### Iteration cap

Each step of the agent (one model call and its actions) is an iteration. The TUI
shows the count as `iterations: n/max` in the meta bar. When the run reaches its
cap, the agent gets one last turn to wrap up and tell you it hit the limit, then
waits for you. To let it keep going:

- send any message (for example `continue`), or
- type `/iterations reset`: the count restarts at `0` with the same cap the run
  started with (the larger of the mode's own cap and `addons.ai.max_iterations`),
  and the agent continues without a new message from you.

```
/iterations reset
```

A run can be extended this way many times, but not forever: past a high limit
the task stops and asks you to start it again.

***

## Natural-language queries with `secator q`

`secator q <arg>` resolves its argument in three steps - a saved query name, a
filter expression, and otherwise **natural language**, which is routed to the
`ai` task in `chat` mode:

```bash
secator q "Show me the top 5 vulnerabilities in my workspace"
secator q "Analyze my workspace data"
```

This is the quickest way to ask read-only questions about your findings without
typing a full `secator x ai ... --mode chat` command (run `secator x ai setup`
first to configure a model).

***

## Sample use case: scope, review, exploit

A realistic end-to-end session: hunt vulns on a scoped target, review findings in
read-only chat, then exploit one in an isolated sandbox.

**1. Hunt, inside a hard scope.** Scan `app.example.com` but never let the agent
(or its child runners) wander to the admin host:

```bash
secator x ai app.example.com \
  -p "Find and rank the exploitable vulnerabilities" \
  --mode scan \
  --in-scope app.example.com,api.example.com \
  --out-of-scope admin.example.com \
  --name example-engagement
```

The agent runs recon/scan tasks (nmap, httpx, nuclei, ...), records findings into
the workspace, and stays within scope. Anything outside scope is blocked; anything
the permission engine is unsure about prompts you.

**2. Review, read-only.** Ask questions about what it found without any risk of a
write or scan - `chat` is read-only:

```bash
secator x ai app.example.com -p "What are the top 3 findings and why?" --mode chat
```

(You can also use `secator q "Show me the top 5 vulnerabilities in my workspace"`,
which routes natural language to the `ai` task in `chat` mode.)

**3. Exploit one, in isolation.** Verify a single vulnerability by actually
exploiting it, with every shell command sandboxed in a disposable Docker container:

```bash
secator x ai app.example.com \
  -p "Prove exploitability of the SQLi on /search and record a PoC" \
  --mode exploit \
  --isolated
```

The agent attempts the exploit inside the sandbox, and on success calls
`mark_vuln_exploited` to attach a proof-of-concept to the finding.

***

## Diagnostics

- `--show-prompt` renders the system prompt for the selected mode and exits -
  useful for inspecting exactly what the agent is told (including the active
  scope).
- `--dry-run` shows what the agent would do without executing actions.

```bash
secator x ai testphp.vulnweb.com --mode scan --show-prompt
```

***

## Library usage

Like any `secator` task, `ai` can be driven from Python:

```python
from secator.tasks import ai

task = ai('testphp.vulnweb.com', prompt='Scan this host for vulnerabilities', mode='scan')
for item in task:
    print(item)
```
