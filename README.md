# Flow Code

See how your code works, as a live flowchart. Uses the AI you already have.

![Flow explaining a checkout flow as a flowchart, each box checked against the code](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/explain.png)

Ask a question about your code and Flow draws the answer as a flowchart you can click through to the real lines. Your code only goes to the AI you choose. Flow has no server for your code.

## Works with the AI you already use

GitHub Copilot, Claude Code, Codex, Cursor's agent and other assistants that support MCP. No new account and no API key.

| Assistant | How Flow uses it | What Connect does |
|---|---|---|
| GitHub Copilot in VS Code (or models you added with your own key) | Inside Flow. Flow runs a read-only loop with your Copilot models; they can only call Flow's read tools. | Nothing to connect. **Use Copilot** asks for VS Code's own permission once. Requests count toward your Copilot plan. |
| Copilot Chat | In its chat, through the Flow agent. | Registers Flow's drawing tools with VS Code. No file is written. |
| Cursor's agent | In its chat. | Registers Flow's drawing tools through Cursor. No file is written. |
| Claude Code, Codex | In its chat. | Adds Flow's tools to the assistant's user settings with its own `mcp add` command, after you agree. Without the command on your PATH, Flow shows the command for you to run. |
| Cline, Roo Code, Windsurf | In its chat. | Adds one `flow` entry to the assistant's settings file after you see exactly what changes. Nothing else in the file is touched. |
| Continue and any other assistant that supports MCP | In its chat. | Shows the entry to add to its settings yourself. Flow writes no file. |
| Command line agents (Claude Code, Codex, GitHub Copilot and Gemini CLIs) | Inside Flow, with the agent's read tools only. Off unless you turn on `flowcode.ai.cliAgents`. | Nothing to connect. Flow uses the sign-in you already have. |

In the assistant's chat, Flow fills in the question where the assistant allows it, and you press Send. The assistant explores with its own tools and draws through Flow's, and Flow checks every box against the code.

## Quick start

1. Install Flow Code (VS Code 1.95 or later, Cursor, Windsurf or another editor that installs from Open VSX, on macOS, Linux or Windows).
2. Pick your AI. The **Get started** page opens after install and lists the assistants Flow found in your editor. **Flow: Get started** opens it again.
3. Ask a question: run **Flow: Explain…**, or select code and choose **Flow: Explain selection**. Click a box to see its files, then a file to open the code at that line.

## Features

![A pull request drawn as a Flow flowchart, with added, changed and removed boxes](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/pr-flow.png)

- **Explain, Deep and Fast.** Deep charts are built by your AI, which reads the code and draws one box at a time. Flow checks every box against the code, and leaves out and lists any step that doesn't match. Fast builds a quicker chart with an AI key you added in Accounts. Switch with **Deep | Fast** in the chat.
- **Chart this file.** **Flow: Chart symbols in active file** charts the file open in the editor at once, on your machine, with no AI.
- **Pull request flow.** **Flow: Open PR as flowchart** shows a pull request as added, changed and removed boxes. Click through to each file's diff, and ask for a review only when you want one.
- **Discover.** **Flow: Search other sources** answers questions from local folders and the MCP servers you allowed, with every box tagged by its source.
- **The workflow board.** Link Slack threads, Jira tickets, Confluence pages, Figma files and Google Docs to code and review steps. Sources read through your own MCP servers (see below).
- **Skill runs.** Type a Claude Code skill like `/my-skill plan.md` and watch it run as a live flowchart.

![Discover answering a question from other repositories and sources](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/discover.png)

## Workflow sources through your MCP servers

The workflow board reads Slack, Jira, Confluence, Figma and Google Docs only through MCP servers you already set up in your editor or agent (VS Code, Cursor, Claude Code and the others Access setup lists). Flow keeps no token for them and only uses tools that read.

- Add the server for the source in your editor's MCP settings, then press **Check again** on the node or in **Flow: Manage sources**.
- Press **Allow** to let Flow read from it, or **Allow once** for just the next read.
- Google Docs shared as "Anyone with the link can view" need no server and no sign-in. Docs that aren't shared that way need a Google Drive MCP server.
- Flow never posts to Slack or Jira. **Copy reply** copies the text for you to paste, and **Open link** opens the thread or ticket.

## Privacy and data use

Flow has no server for your code. Your code and questions go only to the AI you pick, under that AI's own terms, and to the MCP servers you allow.

| What you do | What leaves your machine, and where it goes |
|---|---|
| Deep chart with Copilot inside Flow | The files Flow reads to answer, to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key. |
| Deep chart in an assistant's chat | Whatever the assistant reads with its own tools, to that assistant's vendor, as when you use it directly. Flow's drawing tools run on your machine over a local pipe, with no network listener. |
| Deep chart with a command line agent | The files the agent reads, to that agent's vendor, with your existing sign-in. |
| Fast chart, and anything else run with an AI key from Accounts | The code excerpts Flow picked, to that provider, with your key. |
| Chart this file | Nothing. |
| Pull request flow | Requests to GitHub with VS Code's own GitHub sign-in. Local git objects are used first. |
| Discover | Search terms, never code from this window, to the MCP servers you allowed. |
| Workflow sources | Requests to your Slack, Jira, Confluence, Figma or Google Drive MCP servers. Link-shared Google Docs are fetched from Google with no sign-in. |
| Skill runs | Your prompt and the files the run reads, through your own Claude Code to Anthropic. Your MCP servers are not loaded in a run. |
| Usage counts | Nothing, unless you turn sharing on (below). |

**Secret files.** Flow never quotes, displays, stores or sends the content of `.env` and similar files. An assistant that reads with its own tools may still see them, as when you use it directly.

**MCP servers.** Flow uses the MCP servers you already set up, only after you agree, calls only tools that read, and never reads, stores or logs your tokens.

**Usage counts (optional, off by default).** If you turn on **Share anonymous feature counts** on the Get started page (or `flowcode.usage.share`), Flow sends counts like "chart built" to its own endpoint on Cloudflare. They never hold code, file names, paths, repository names, questions or answers, and nothing is sent while VS Code's telemetry is off. No IP address or user agent is stored, and raw events are deleted after 90 days. **Flow: See exactly what is sent** lists every event and field, and the events waiting to be sent. **Flow: Reset usage id** starts a new random id. Turning sharing off deletes the id and anything waiting. Read the [privacy policy](https://github.com/itskarantyagi/flow-code-public/blob/HEAD/PRIVACY.md) for the details.

## Security

**Read-only by default**

- Explain, PR flow, Discover and chat questions never change your files, git, GitHub or any MCP server. Flow's own tools can't write, and Copilot inside Flow can call nothing else.
- An assistant working in its own chat keeps its own tools. Flow asks it to only read, and after the chart warns you about any file that changed.
- Changing code only happens when you start it yourself: typing a skill command, pressing **Run skill**, or asking Flow to run a plan.
- Pushes and pull requests always stop on an approval card showing the exact command. Flow then runs that fixed command itself. Force pushes and pushes to the default branch are refused.
- Flow doesn't run in Restricted Mode, and checks workspace trust again before starting git or any other process.

**Sealed git and the sandbox**

- Every git and gh process Flow starts gets a clean environment and overrides any repository setting that names a program (hooks, fsmonitor, filters, credential helpers).
- Flow never runs a repository's git hooks in a folder a skill run worked in. **Run hooks in terminal** types the hook command for you to start once you've looked at what changed.
- Skill runs are confined by Claude Code's OS sandbox. A run can write only inside its workspace folder, and never to git config, hooks, `.claude`, `.vscode`, `.cursor` or `.mcp.json`. If the sandbox isn't available, the run doesn't start.

**MCP servers and folder access**

- **Access setup** asks which local folders Flow may search, and finds the MCP servers you set up in VS Code, Cursor, Claude Code, Claude Desktop, Codex, Windsurf, Devin, Cline, Roo Code and Gemini CLI. It starts none of them until you choose **Use my MCP servers** (or pick them one by one).
- A tool marked read-only is used, a tool marked destructive or not read-only is never used, and a tool that doesn't say is used only after you allow it. Each call is logged (server, tool, time, result) without its arguments or results.
- An MCP server asks for approval again if its definition changes, or if a skill run worked in a folder its code comes from.

**Secrets**

- AI provider keys and the GitHub sign-in are kept in VS Code's SecretStorage.
- Tokens in your MCP and assistant settings go only to that server's own process or connection. When Connect edits an assistant's settings file, it shows only Flow's own entry.
- Skill-run logs and approval cards are redacted of secrets before they are shown or saved.

**Untrusted content**

- Every file, diff, ticket, doc and thread is fenced as data in the prompt, and nothing reaches a chart until Flow has checked it.
- Flow's panels use a strict content security policy and load no remote images or frames.

## Settings

Every setting has a working default. The ones you're most likely to change:

| Setting | Default | What it does |
|---|---|---|
| `flowcode.ai.default` | `auto` | The AI that builds Deep charts. `auto` picks the best one in your editor. |
| `flowcode.ai.backgroundModel` | empty | The model Copilot inside Flow uses, by id or family. |
| `flowcode.charts.mode` | `deep` | Deep or Fast, unless you switch for one question. |
| `flowcode.ai.cliAgents` | `false` | Let Flow build Deep charts with the command line agents you have installed. |
| `flowcode.defaultProvider`, `flowcode.defaultModel` | Google AI | The AI key Fast charts and the workflow board use. |
| `flowcode.discover.mode` | `ask` | `ask` shows the planned search first; `auto` searches allowed sources at once. |
| `flowcode.skills.model`, `flowcode.skills.runBudgetUsd` | `claude-opus-5-5`, `5` | Model and cost limit for skill runs. A run pauses at its limit and asks before spending more. |
| `flowcode.usage.share` | `false` | Share anonymous feature counts. Only your user setting counts. |

See the rest in the Settings UI under **Flow Code**.

## Limits

- A Deep chart is as good as the AI that draws it. When too many of its steps fail the check, Flow says so and offers another assistant or Fast.
- When an assistant works in its own chat, Flow can't see its reads or cost, and can't stop it; Stop ends the chart on Flow's side.
- Cursor shares no models with extensions, so Copilot inside Flow is not offered there.
- Skill runs need Claude Code. On Windows, and on Linux without `bubblewrap`, Flow won't write files itself in a folder a skill run worked in and points you to Source Control instead.
- Flow reads files on disk, so virtual workspaces aren't supported, and it skips files over 1 MB and binary files.

## Licence

Proprietary. The source code is not public. Flow is free to use; see LICENSE. Brand marks are listed in THIRD_PARTY_NOTICES.

## Feedback

Flow is new, and your feedback decides what comes next.

- [Report a bug](https://github.com/itskarantyagi/flow-code-public/issues/new?template=bug.yml)
- [Report a wrong or weak chart](https://github.com/itskarantyagi/flow-code-public/issues/new?template=wrong-chart.yml)
- [Share an idea](https://github.com/itskarantyagi/flow-code-public/issues/new?template=idea.yml)
- [Ask a question or say what you think](https://github.com/itskarantyagi/flow-code-public/discussions)
- Security problems: report privately, see [SECURITY.md](https://github.com/itskarantyagi/flow-code-public/blob/HEAD/SECURITY.md)
