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
| Command line agents (Codex, GitHub Copilot and Gemini CLIs) | Inside Flow, with the agent's read tools only for charts. Tasks that change code run under the agent's own permission settings. Off unless you turn on `flowcode.ai.cliAgents`. | Nothing to connect. Flow uses the sign-in you already have. |

In the assistant's chat, Flow fills in the question where the assistant allows it, and you press Send. The assistant explores with its own tools and draws through Flow's, and Flow checks every box against the code.

When something needs code written, like fixing a review finding or a Code step on the workflow board, Flow hands it to your assistant as a task. The prompt lands in its chat, you press Send, and the assistant works as it normally would and tells Flow when it's done. Flow never writes code itself and holds no AI key.

## Quick start

1. Install Flow Code (VS Code 1.95 or later, Cursor, Windsurf or another editor that installs from Open VSX, on macOS, Linux or Windows).
2. Pick your AI. The **Get started** page opens after install and lists the assistants Flow found in your editor. **Flow: Get started** opens it again.
3. Ask a question: run **Flow: Explain…**, or select code and choose **Flow: Explain selection**. Click a box to see its files, then a file to open the code at that line.

## Features

![A pull request drawn as a Flow flowchart, with added, changed and removed boxes](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/pr-flow.png)

- **Explain.** Charts are built by your AI, which reads the code and draws one box at a time. Flow checks every box against the code, and leaves out and lists any step that doesn't match. Ask a follow-up and your AI answers on the same chart, pointing at the boxes it means.
- **Chart this file.** **Flow: Chart symbols in active file** charts the file open in the editor at once, on your machine, with no AI.
- **Pull request flow.** **Flow: Open PR as flowchart** shows every changed file at once, then your AI draws the pull request as added, changed and removed boxes, each checked against the PR's code. Click through to each file's diff, ask for a review only when you want one, and hand a finding's fix to your assistant.
- **Discover.** **Flow: Search other sources** searches local folders and the MCP servers you allowed, then your AI charts the results you pick, with every box tagged by its source.
- **The workflow board.** Link Slack threads, Jira tickets, Confluence pages, Figma files and Google Docs to code and review steps. Sources read through your own MCP servers (see below), and each AI step is a task your assistant does, with its progress on the board.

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
| Chart or answer with Copilot inside Flow | The files Flow reads to answer, to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key. |
| Chart or answer in an assistant's chat | Whatever the assistant reads with its own tools, to that assistant's vendor, as when you use it directly. Flow's drawing tools run on your machine over a local pipe, with no network listener. |
| Chart or answer with a command line agent | The files the agent reads, to that agent's vendor, with your existing sign-in. |
| Task handed to your assistant (a fix, a reply, a workflow board step) | The task and its inputs, to that assistant's vendor, as when you use it directly. Flow removes recognised secrets from the inputs first. |
| Chart this file | Nothing. |
| Pull request flow | Requests to GitHub with VS Code's own GitHub sign-in. Local git objects are used first. |
| Discover | Search terms, never code from this window, to the MCP servers you allowed. |
| Workflow sources | Requests to your Slack, Jira, Confluence, Figma or Google Drive MCP servers. Link-shared Google Docs are fetched from Google with no sign-in. |
| Usage counts | Nothing, unless you turn sharing on (below). |

**Secret files.** Flow never quotes, displays, stores or sends the content of `.env` and similar files. An assistant that reads with its own tools may still see them, as when you use it directly.

**MCP servers.** Flow uses the MCP servers you already set up, only after you agree, calls only tools that read, and never reads, stores or logs your tokens.

**Usage counts (optional, off by default).** If you turn on **Share anonymous feature counts** on the Get started page (or `flowcode.usage.share`), Flow sends counts like "chart built" to its own endpoint on Cloudflare. They never hold code, file names, paths, repository names, questions or answers, and nothing is sent while VS Code's telemetry is off. No IP address or user agent is stored, and raw events are deleted after 90 days. **Flow: See exactly what is sent** lists every event and field, and the events waiting to be sent. **Flow: Reset usage id** starts a new random id. Turning sharing off deletes the id and anything waiting. Read the [privacy policy](https://github.com/itskarantyagi/flow-code-public/blob/HEAD/PRIVACY.md) for the details.

## Security

**Read-only by default**

- Explain, PR flow, Discover and chat questions never change your files, git, GitHub or any MCP server. Flow's own tools can't write, and Copilot inside Flow can call nothing else.
- An assistant working in its own chat keeps its own tools. Flow asks it to only read, and after the chart warns you about any file that changed.
- Code changes only when you hand a task to your assistant yourself, with **Fix**, **Fix All**, **Reply** or a workflow board step, and press Send. The assistant works under its own permissions, as when you use it directly; Flow adds no sandbox and never presses Send.
- The workflow board's pull request step asks before it commits and pushes, showing the branch, where it goes and the files.
- Flow doesn't run in Restricted Mode, and checks workspace trust again before starting git or any other process.

**Sealed git**

- Every git and gh process Flow starts gets a clean environment and overrides any repository setting that names a program (hooks, fsmonitor, filters, credential helpers).

**MCP servers and folder access**

- **Access setup** asks which local folders Flow may search, and finds the MCP servers you set up in VS Code, Cursor, Claude Code, Claude Desktop, Codex, Windsurf, Devin, Cline, Roo Code and Gemini CLI. It starts none of them until you choose **Use my MCP servers** (or pick them one by one).
- A tool marked read-only is used, a tool marked destructive or not read-only is never used, and a tool that doesn't say is used only after you allow it. Each call is logged (server, tool, time, result) without its arguments or results.
- An MCP server asks for approval again if its definition changes.

**Secrets**

- Flow holds no AI key. The GitHub sign-in is kept in VS Code's SecretStorage.
- Tokens in your MCP and assistant settings go only to that server's own process or connection. When Connect edits an assistant's settings file, it shows only Flow's own entry.
- Task inputs, run logs and saved tasks are redacted of secrets before they are sent, shown or saved.

**Untrusted content**

- Every file, diff, ticket, doc and thread is fenced as data in the prompt, and nothing reaches a chart until Flow has checked it.
- Flow's panels use a strict content security policy and load no remote images or frames.

## Settings

Every setting has a working default. The ones you're most likely to change:

| Setting | Default | What it does |
|---|---|---|
| `flowcode.ai.default` | `auto` | The AI that builds charts, answers follow-ups and takes tasks. `auto` picks the best one in your editor. |
| `flowcode.ai.backgroundModel` | empty | The model Copilot inside Flow uses, by id or family. |
| `flowcode.ai.cliAgents` | `false` | Let Flow use the command line agents you have installed, for charts and tasks. |
| `flowcode.discover.mode` | `ask` | `ask` shows the sources to search first; `auto` searches allowed sources at once. |
| `flowcode.usage.share` | `false` | Share anonymous feature counts. Only your user setting counts. |

See the rest in the Settings UI under **Flow Code**.

## Limits

- A chart is as good as the AI that draws it. When too many of its steps fail the check, Flow says so and offers another assistant.
- When an assistant works in its own chat, Flow can't see its reads or cost, and can't stop it; Stop ends the chart on Flow's side.
- Cursor shares no models with extensions, so Copilot inside Flow is not offered there.
- A task waits for you to press Send in your assistant's chat. If nothing starts within 30 minutes, the prompt expires and you can copy it again.
- Charts made with Fast mode in an earlier version open read-only. **Rebuild** draws them again with your AI.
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
