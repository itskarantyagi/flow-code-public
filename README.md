# Flow Code

See how your code works, as a live flowchart. Uses the AI you already have.

![Flow explaining a checkout flow as a flowchart, each box checked against the code](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/explain.png)

Ask a question about your code and Flow draws the answer as a flowchart you can click through to the real lines. Your code only goes to the AI you choose. Flow has no server for your code.

## Works with the AI you already use

GitHub Copilot, Claude Code, Codex, Cursor's agent and other assistants that support MCP. No new account and no API key.

| Assistant | How Flow uses it | What Connect does |
|---|---|---|
| GitHub Copilot in VS Code (or models you added with your own key) | Inside Flow. Flow runs a read-only loop with your Copilot models; they can only call Flow's read tools. | Nothing to connect. VS Code asks for its own permission the first time Flow uses Copilot. Requests count toward your Copilot plan. |
| Copilot Chat | In its chat, through the Flow agent. | Registers Flow's drawing tools with VS Code. No file is written. |
| Cursor's agent | In its chat. | Registers Flow's drawing tools through Cursor. No file is written. |
| Claude Code | Inside Flow, when the `claude` command line is installed and signed in. Flow runs it in the background, your question and the answer stay in Flow's chat, and Claude Code's own chat does not open. Chart runs get Flow's read tools only; work that needs more runs under your own Claude Code permission settings. Without the command line, Flow uses Claude Code's chat and says so before you send. | Nothing to connect for the command line: Flow uses the sign-in you already have and needs no setting. For its chat, the same as Codex. |
| Codex | In its chat. | Adds Flow's tools to the assistant's user settings with its own `mcp add` command, after you agree. Without the command on your PATH, Flow shows the command for you to run. |
| Cline, Roo Code, Windsurf | In its chat. | Adds one `flow` entry to the assistant's settings file after you see exactly what changes. Nothing else in the file is touched. |
| Continue and any other assistant that supports MCP | In its chat. | Shows the entry to add to its settings yourself. Flow writes no file. |
| Command line agents (Codex, GitHub Copilot and Gemini CLIs) | Inside Flow, with the agent's read tools only for charts. Tasks that change code run under the agent's own permission settings. Off unless you turn on `flowcode.ai.cliAgents`. | Nothing to connect. Flow uses the sign-in you already have. |

In the assistant's chat, Flow fills in the question where the assistant allows it, and you press Send. The assistant explores with its own tools and draws through Flow's, and Flow checks every box against the code.

When something needs code written, like fixing a review finding or a Code step on the workflow board, Flow hands it to your assistant as a task. The prompt lands in its chat, you press Send, and the assistant works as it normally would and tells Flow when it's done. Flow never writes code itself and holds no AI key.

## Quick start

1. Install Flow Code (VS Code 1.95 or later, Cursor, Windsurf or another editor that installs from Open VSX, on macOS, Linux or Windows).
2. Pick your AI. Flow uses the one your editor already has. To choose, run **Flow: Get started**, which lists the assistants Flow found. If Flow finds none, it says so once, with a button to set one up.
3. Ask a question: run **Flow: Explain…**, or select code and choose **Flow: Explain selection**. Click a box to see its files, then a file to open the code at that line.

## Features

![A pull request drawn as a Flow flowchart, with added, changed and removed boxes](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/pr-flow.png)

- **Explain.** Charts are built by your AI, which reads the code and draws one box at a time. Flow checks every box against the code, and leaves out and lists any step that doesn't match. Ask a follow-up and your AI answers on the same chart, pointing at the boxes it means. Your AI sees the chart and your last few questions: ask for more of the same flow ("also show refunds") and it adds boxes to the chart, ask about something else and it draws a new one, and if it can't tell what you mean it asks one short question. With the chart pinned, answers stay on it and offer **Add to this chart** or **Draw this**. A run that fails leaves your chart in place. A question that is not a flow ("where is the retry limit set?", "which version of express do we use?") is answered in words, with links to the lines that prove it. Ask about the whole repository ("help me understand this", or paste the link to the repository you have open) and Flow gives your AI a map of it and draws the whole product, up to 40 boxes you can drill into.
- **Chart this file.** **Flow: Chart symbols in active file** charts the file open in the editor at once, on your machine, with no AI.
- **Pull request flow.** **Flow: Open PR as flowchart** shows every changed file at once, then your AI draws the pull request as added, changed and removed boxes, each checked against the PR's code. Click through to each file's diff, ask for a review only when you want one, and hand a finding's fix to your assistant.
- **Discover.** **Flow: Search other sources** asks your AI to look beyond this window with its own tools and MCP servers: other repositories, tickets, docs, threads. You watch what it finds as it goes, then the chart opens in the chat, with every box tagged by where it came from, like "from Jira, found by your AI". A box only shows when its quote is in something your AI found. Before the chart opens, the same AI checks the sources again in a new session.
- **Questions with links.** Paste a Slack thread, a ticket, a doc or any web page with your question ("what should I do?") and your AI reads it with its own tools, checks the code it is about and answers in words, with what the link says quoted under the answer. A link by itself asks what it wants and what code it touches. A chart is drawn only when the link explains how code works, and then it is a chart of the code. If your AI could not open a link, Flow says so and never shows a guess. Copilot inside Flow cannot open links, so Flow moves the question to another assistant you have connected and says which. **Plan this** under the answer turns it into a plan.
- **Plans from links.** Paste Slack, Jira, Confluence, Figma, Google Docs, GitHub issue, Linear or Notion links, or any web page, in a chat and ask for a plan ("plan this", "implement this"). Your AI reads each link with its own tools and draws a plan: a box per link, then the steps, each with the files it changes. **Execute plan** shows the steps and files, then hands them to your assistant in order; the play button on a step runs just that one. From your assistant's chat, reply "execute plan" or "execute step 2"; Flow then asks you to confirm in the editor, naming the plan and how many files it changes, before anything starts.
- **Watch for changes.** Turn on **Watch for changes** on a board source, a plan's source box or a link you pasted in a chat, and pick how often: 15 minutes to a day. While your editor is open, your AI checks the source on that schedule, one check at a time. When something you would act on changes (a requirement, a decision, a status, a due date, the scope, or a question for you), Flow shows what changed and suggests one thing to do, like updating the plan. Nothing runs until you press the button that names it, such as **Redraw plan**, and you can **Dismiss** it or **Stop watching**. Reply "allow" in your assistant's chat and Flow still asks you to confirm in the editor before it runs a board again, since a board's steps can change files. Small edits go to a quiet digest in the **Watched** view, and reaction emoji or "thanks" never alert you. A suggested reply is a draft you copy yourself.
- **The workflow board.** Link Slack threads, Jira tickets, Confluence pages, Figma files and Google Docs to code and review steps. Your AI reads each source, and each AI step is a task your assistant does, with its progress on the board.

![Discover's chart in the chat, each box tagged with the Jira ticket it came from](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/discover.png)

![A plan drawn from a Jira link: the ticket, then three steps with a play button each and Execute plan](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/plan-chart-1920x1080-dark.png)

<img src="https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/plan-chart-390x844-dark.png" alt="The same plan on a phone-sized screen: the ticket as a chip, then the numbered steps with their files and a play button each, and Execute plan at the bottom" width="300">

## Workflow sources

Your AI reads the board's Slack, Jira, Confluence, Figma and Google Docs sources with its own tools and sign-ins, as it would if you asked it directly. Flow keeps no token for them.

- When the board runs, each source becomes a short task for your assistant: read this thread, ticket, page or file, and change nothing. If your AI has no tool for that source, or isn't signed in, the task stops and the node says so. Add the tool to your AI, then press **Retry**.
- Google Docs shared as "Anyone with the link can view" are read by Flow directly, with no sign-in. Other docs are read by your AI.
- Sources your AI finds linked from what it read (a ticket named in a thread, a page linked from a ticket) are offered as chips you can add to the board.
- Flow never posts to Slack or Jira. **Copy reply** copies the text for you to paste, and **Open link** opens the thread or ticket.

## Privacy and data use

Flow has no server for your code. Your code and questions go only to the AI you pick, under that AI's own terms.

| What you do | What leaves your machine, and where it goes |
|---|---|
| Chart or answer with Copilot inside Flow | What Flow reads to answer (file text, search hits, file and symbol names, and commit subjects and author names for a file's history, never email addresses), to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key. |
| Chart or answer in an assistant's chat | Whatever the assistant reads with its own tools, to that assistant's vendor, as when you use it directly. Flow's drawing tools run on your machine over a local pipe, with no network listener. |
| Chart or answer with a command line agent, or with Claude Code inside Flow | The files the agent reads, to that agent's vendor (Anthropic for Claude Code), with your existing sign-in. |
| Task handed to your assistant (a fix, a reply, a workflow board step) | The task and its inputs, to that assistant's vendor, as when you use it directly. Flow removes recognised secrets from the inputs first. |
| Chart this file | Nothing. |
| Pull request flow | Requests to GitHub with VS Code's own GitHub sign-in. Local git objects are used first. |
| Discover | Your question, to your AI's vendor. Your AI searches with its own tools and MCP servers, as when you use it directly. Flow itself contacts no source. |
| Source check (plans and Search other sources) | The question and the quoted notes from your links, to the same AI that drew the chart, in a new session. They go to a different assistant only if you set `flowcode.factCheck.verifier` to `ask` and pick one. |
| Workflow sources | A task to read each source, to your AI's vendor; your AI reads the source with its own tools. Link-shared Google Docs are fetched by Flow from Google with no sign-in. |
| Watch for changes | A task to check the source on your schedule, to your AI's vendor; your AI reads it with its own tools. Flow keeps a short summary of the last check on your machine. |
| Usage counts | Nothing, unless you turn sharing on (below). |

**Secret files.** Flow never quotes, displays, stores or sends the content of `.env` and similar files. An assistant that reads with its own tools may still see them, as when you use it directly.

**Your AI's access.** Flow asks for no access of its own. It uses exactly what your AI can already reach, with your AI's own tools, MCP servers and sign-ins, and never stores or logs their tokens.

**Usage counts (optional, off by default).** If you turn on **Share anonymous feature counts** on the Get started page (or `flowcode.usage.share`), Flow sends counts like "chart built" to its own endpoint on Cloudflare. They never hold code, file names, paths, repository names, questions or answers, and nothing is sent while VS Code's telemetry is off. No IP address or user agent is stored, and raw events are deleted after 90 days. **Flow: See exactly what is sent** lists every event and field, and the events waiting to be sent. **Flow: Reset usage id** starts a new random id. Turning sharing off deletes the id and anything waiting. Read the [privacy policy](https://github.com/itskarantyagi/flow-code-public/blob/HEAD/PRIVACY.md) for the details.

## Security

**Read-only by default**

- Explain, PR flow, Discover and chat questions never change your files, git or GitHub through Flow. Flow's own tools can't write, and Copilot inside Flow can call nothing else.
- An assistant working in its own chat keeps its own tools and permissions. Flow asks it to only read, and after the chart warns you about any file that changed.
- Code changes only when you hand a task to your assistant yourself, with **Fix**, **Fix All**, **Reply**, a workflow board step or a plan you execute, and press Send. "Execute plan" typed in your assistant's chat starts nothing until you confirm in Flow's own dialog. The assistant works under its own permissions, as when you use it directly; Flow adds no sandbox and never presses Send.
- The workflow board's pull request step asks before it commits and pushes, showing the branch, where it goes and the files.
- Flow doesn't run in Restricted Mode, and checks workspace trust again before starting git or any other process.

**Sealed git**

- Every git and gh process Flow starts gets a clean environment and overrides any repository setting that names a program (hooks, fsmonitor, filters, credential helpers).

**Your AI's access, nothing more**

- Flow doesn't search outside this window, start MCP servers or sign in to anything on its own. Anything beyond this window is read by your AI, with the access you already gave it.
- A command line agent that runs under its own permissions (a plan, Search other sources, a source check, a question with links, a task) loads its own settings. With Gemini CLI that can include MCP servers named in the repository's own `.gemini/settings.json`, depending on Gemini CLI's own folder trust settings. Chart runs load Flow's server only. A Claude Code chart run has no tool but Flow's, and loads your own Claude Code settings but not the repository's.
- A file a chart cites from outside this window opens only in a trusted workspace, read-only unless it is inside one of the window's folders, and only from a folder a chart Flow stored for this window cites. Secret files never open.

**Secrets**

- Flow holds no AI key. The GitHub sign-in is kept in VS Code's SecretStorage.
- When Connect edits an assistant's settings file, it shows only Flow's own entry, and the tokens in that file stay where they are.
- What your AI reports back to Flow, task inputs and saved tasks are redacted of secrets before they are sent, shown or saved.

**Untrusted content**

- Every file, diff, ticket, doc and thread is fenced as data in the prompt, and nothing reaches a chart until Flow has checked it.
- Flow's panels use a strict content security policy and load no remote images or frames.

## Settings

Every setting has a working default. The ones you're most likely to change:

| Setting | Default | What it does |
|---|---|---|
| `flowcode.ai.default` | `auto` | The AI that builds charts, answers follow-ups and takes tasks. `auto` picks the best one in your editor. |
| `flowcode.ai.backgroundModel` | empty | The model Copilot inside Flow uses, by id or family. Empty: Flow picks a capable one (not a mini, nano, small, haiku, flash or lite model when another is listed) and shows its name. |
| `flowcode.ai.cliAgents` | `false` | Let Flow use the other command line agents you have installed (Codex, GitHub Copilot, Gemini), for charts and tasks. Claude Code inside Flow needs no setting. |
| `flowcode.usage.share` | `false` | Share anonymous feature counts. Only your user setting counts. |
| `flowcode.watch.enabled` | `true` | Check watched sources on their schedule. Off pauses every watch without removing it. |
| `flowcode.factCheck.verifier` | `same` | Who checks a chart's sources again. `same`: the AI that drew it, in a new session. `ask`: Flow asks you once per workspace which connected assistant checks, and tells you what it sends. Only your user setting counts. |

See the rest in the Settings UI under **Flow Code**.

## Limits

- A chart is as good as the AI that draws it. When too many of its steps fail the check, Flow says so and offers another assistant.
- When an assistant works in its own chat, Flow can't see its reads or cost, and can't stop it; Stop ends the chart on Flow's side.
- Cursor shares no models with extensions, so Copilot inside Flow is not offered there.
- A chart with Copilot inside Flow uses at most 30 Copilot requests (160 for a whole repository). If the model repeats itself, keeps failing or stops finding anything new, Flow tells it so, then asks it to finish with what it has and says why the run ended. A request your provider fails is tried again a few times before the run stops.
- Discover needs an assistant with tools of its own. When Copilot inside Flow is your default, Discover runs in Copilot Chat instead. What it can find depends on the tools and MCP servers your AI has.
- A task waits for you to press Send in your assistant's chat. If nothing starts within 30 minutes, the prompt expires and you can copy it again.
- Watched sources are checked only while your editor is open. With an assistant that works in its own chat, each check waits for you to press Send; a command line agent checks without you.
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
