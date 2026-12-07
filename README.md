# Flow Code

> This repository holds Flow's documentation, changelog and issue tracker. Flow's source code is private.

Ask how your code works and get a flowchart of the answer. Click a box to see the files behind it, then open the code at the exact line. The same canvas shows pull requests as a flowchart diff, answers questions from sources outside the open window, and shows Claude Code skill runs live, step by step.

Flow Code works in VS Code 1.95 or later and in Cursor, on macOS, Linux and Windows.

![A pull request drawn as a Flow flowchart](media/screenshots/pr-flow.png)

## Quick start (60 seconds)

1. **Install** Flow Code. VS Code opens the **Get started with Flow Code** walkthrough; **Flow: Get started** reopens it at any time.
2. **Connect one AI provider.** Open **Accounts** in the Flow activity bar (or run **Flow Code: Manage Accounts**) and add your API key for Anthropic, OpenAI or Google AI. Any one is enough: with nothing else set, Flow uses the provider you connected.
3. **Ask.** Run **Flow: Explain…**, or select some code and choose **Flow: Explain selection** from the editor's context menu. The flowchart appears beside Flow's chat; click a box, then a file, to land on the code.
4. **Review a pull request.** Run **Flow: Open PR as flowchart** and pick a PR. Flow signs in with VS Code's own GitHub account.
5. **Search beyond this window** (optional). **Access setup** opens once after install: allow the local folders and MCP servers Flow may search, or keep it to this window.

That is all the setup Flow needs. Every setting has a default that works.

## Features

### A. Explain a system

![A question answered in Flow's chat, with its flowchart on the canvas beside it](media/screenshots/explain.png)

Ask a question in Flow's chat, or run **Flow: Explain…** (or **Flow: Explain selection** from the editor's context menu). Flow reads the code's real symbols and calls through the language server, then draws a flowchart of the answer at four levels: L1 System, L2 Modules, L3 Functions and Code. Every box is checked against the code before it is drawn. Boxes that point at code that does not exist are dropped. The answer comes with a short explanation whose node names and `file.ts:71` citations you can click. **Flow: Chart symbols in active file** draws the current file without a question. In VS Code's Chat view, `@flow` asks the same kind of question and opens the answer on Flow's canvas.

### B. From a box to its files and code

Click a box to list the files and functions behind it. Click one to open it in a new editor tab with the block highlighted. A CodeLens takes you back to the box, and **Ask about this block** asks a follow-up about that code. A chart drawn at an older commit shows **Rebuild this flowchart** when the code has moved on, and anchors are found again by symbol rather than by a stale line number.

### C. Pull requests as a flowchart diff

**Flow: Open PR as flowchart** (or **Flow: Review a pull request**) draws a PR as a flowchart. Each box is marked added, modified or unchanged, and paths the PR removes are marked as removed. Click a box to see the changed files behind it, and click a file to open its before-and-after diff. Added files open on their own. An AI review runs only when you click for one. Its findings appear on the boxes and in the diff, where you can stage them as PR comments, fix them in your local checkout of the PR branch, then approve or request changes.

### D. Discover beyond this window

![Access setup, where you choose the folders and MCP servers Flow may search](media/screenshots/access-setup.png)

On first start, **Access setup** asks which sources Flow may read: local folders that hold git repositories, and the MCP servers it finds in your VS Code, Cursor and Claude Desktop configuration. When the answer to a question is not in the open window, Flow searches only the sources you allowed. A source you left off is used only after you choose **Allow once** for that question. You pick which results to build from, and every box on the chart is tagged with the source it came from. Change access at any time with **Flow: Manage sources** or from the **Flow: sources** view.

![Discover's results from an allowed MCP server, ready to build a chart from](media/screenshots/discover.png)

### E. Workflow board

The workflow board (**Flow Code: New Workflow**) connects Jira, Confluence, Figma, Google Docs and Slack sources to Requirements, Code, Review and GitHub steps. Paste a link into the prompt bar and Flow detects the source. Sources mentioned inside other sources, such as a Jira key in a Slack thread, are offered as well. The Requirements step extracts requirements with citations from every source. When two sources disagree (Slack says 5 retries, the Jira acceptance criteria say 3), the step stops and shows both quotes with their age so you can choose. Source nodes carry the services' own logos, listed in the THIRD_PARTY_NOTICES file that ships with the extension.

### G. Skill runs as a live flowchart

Type a skill command in Flow's chat, for example `/implement-and-review docs/plans/retry-cap.md`, or run **Flow: Run a skill…**. Flow first draws the skill from its `SKILL.md`: steps, loops, decisions, calls to other skills and the steps that need your approval. It also lists what the run will touch. After you start the run, boxes light up as the agent reaches them, and every tool call is tagged with its step. Pushes and pull requests always stop on an approval card that shows the exact command. When the run ends you can open its PR as a flowchart, re-run from a step, or undo it. Recent runs and their records are in the **Flow: skill runs** view.

### H. One chat, one canvas

A chat owns one canvas, and every answer changes it, building up three layers: System (what exists), Plan (dashed new boxes and removed paths, with numbered tasks) and Run (the skill run that carries out the plan). Scroll back to an earlier answer and the canvas shows the chart as it was at that answer. Chats are saved per workspace and listed in **Flow: chats**, newest first. You can search, rename, pin, export to Markdown and delete them, as in VS Code's own chat. **Flow: New chat** (`Cmd+Alt+L` / `Ctrl+Alt+L`) starts one.

## Privacy and data use

Flow sends **no telemetry**: no usage data, no crash reports, no analytics, to anyone. It has no server of its own. Everything below goes directly from your editor to a service you connected, with your own credentials.

| When you | What is sent | Sent to |
|---|---|---|
| Ask a question, Explain, chart a file | Your question, and the names, signatures and short excerpts of the code Flow read to answer it | The AI provider you connected (Anthropic, OpenAI or Google AI) |
| Open a PR as a flowchart | Requests for the PR's files and versions (local git objects are used first) | GitHub, with VS Code's GitHub sign-in |
| | The changed symbols and their excerpts, to draw the chart | Your AI provider |
| Ask for an AI review of a PR (only when you click) | The diffs of up to 40 changed files | Your AI provider |
| Search other sources (Discover) | Search terms made from your question, never code from this window | Only the MCP servers you allowed, or allowed once for that question |
| | The question and the results you chose, to build the chart | Your AI provider |
| Run a workflow board | The text of the Jira, Confluence, Figma, Slack and Google Docs sources on the board | Those services (to read them) and your AI provider |
| Write back from the board | Exactly the Jira comment, Slack reply or PR description you confirmed in a dialog | That service, as you |
| Run a Claude Code skill | What your own Claude Code sends | Anthropic, through your Claude Code |

## Security

**What stays on your machine**

- Account tokens are kept in VS Code's SecretStorage. Flow never reads, stores or logs the tokens in your MCP configuration. They are passed only to the server's own process.
- Chats, charts and skill-run records are kept in VS Code's storage for this workspace and for Flow. They are never written into your repository and are not synced by Settings Sync. Skill-run logs and approval cards are redacted of secrets before they are shown or saved.

**Safety rules**

- Flow does not run in Restricted Mode, and it checks workspace trust again before it starts git or any other process.
- Every file, diff, ticket, document and thread is treated as untrusted. It is fenced as data in every prompt, and the model's output is validated before Flow uses it. In Explain, PR review and Discover the model cannot trigger tool calls.
- Skill runs are confined by Claude Code's OS sandbox. A run can write only inside the workspace folder, and never to git configuration, hooks, protected branches, `.claude`, `.vscode` or `.mcp.json`. It cannot reach GitHub or your remotes. A push or pull request runs only after you approve it, and Flow runs it itself as a fixed command. If the sandbox is not available on the machine, the run does not start.
- The workflow board's commit and push run your git hooks (husky, lint-staged, pre-commit, commitlint, pre-push) as your own git would. In a folder a skill run worked in, the hooks, and everything they call, may be the run's, so Flow never runs them there. The push question tells you which hooks it will skip before anything is committed, and offers **Commit in Source Control**, where they run. If you push from Flow anyway, it commits and pushes without them. **Run hooks in terminal** opens a terminal in the repository with the command typed but not run, so you start them yourself once you have looked at what changed. pre-commit is not in that command: it checks the changes staged for a commit, so after Flow's commit it would check nothing of it. Run your linters and formatters on the files Flow pushed instead. Where there is no OS sandbox (Windows, Linux without bubblewrap), Flow does not commit in such a folder and asks you to commit in Source Control or a terminal.
- Webviews use a strict content security policy with a fresh nonce on every page, and load no remote images or frames.

## Accounts and setup in detail

1. **Accounts.** Open the **Accounts** view or run **Flow Code: Manage Accounts**, then connect what you use:
   - An AI provider (Anthropic, OpenAI or Google AI) with your API key. Explain, PR reviews and the workflow board use it. With `flowcode.defaultProvider` left alone, Flow uses Google AI when its key is connected and otherwise the first provider you connected; set `flowcode.defaultProvider` and `flowcode.defaultModel` to choose yourself.
   - GitHub, through VS Code's own GitHub sign-in, for pull requests.
   - Jira and Confluence (an Atlassian site, your email and an API token), Figma (a personal access token) and Slack (a user token) for workflow board sources. A Google Doc shared as “Anyone with the link can view” is read with no sign-in. For private docs, see below.
2. **Access setup** opens once after install. Allow the local folders and MCP servers Flow may search, or keep it to this window. **Flow: Manage sources** reopens it.
3. **Skill runs** use your own installed Claude Code CLI (`claude`). Flow finds it on your `PATH` or in `~/.local/bin`, or you can set `flowcode.skills.claudeExecutable`. Your skills are the Claude Code skills in your user and project folders (`~/.claude/skills` and `.claude/skills`); when there are none, typing `/` in the chat links to Claude Code's guide to adding one. The run header shows the tokens and estimated cost so far, and a run pauses at `flowcode.skills.runBudgetUsd` ($5 by default) to ask before it spends more. Runs use the Anthropic API key from Accounts when one is connected, and Claude Code's own login otherwise. Choose the model from **Accounts › Skill runs model** (`flowcode.skills.model`).

## Private Google Docs

Connect **Google Docs** in Accounts. Your browser opens Google's sign-in, then Google's file picker, where you choose the docs Flow may read. Flow asks only for Google's `drive.file` access, so it can open the docs you chose and nothing else in your Drive. When a board run meets a private doc you have not chosen yet, the message offers **Choose in Google** with only that doc in the picker. Click the connected **Google Docs** row to choose more docs, and use **Disconnect** to sign out. The sign-in is kept in VS Code's SecretStorage.

This needs a Google OAuth client in `flowcode.google.clientId`. If your copy of Flow has none, the Accounts row says **Not set up**, and docs shared by link still work. To use your own client, create a **Desktop app** OAuth client in a Google Cloud project with the Google Drive API and the Google Picker API enabled, and put its client ID in `flowcode.google.clientId` and its client secret in `flowcode.google.clientSecret`. Google calls the secret optional for desktop apps but refuses some clients without it; if yours is one, Flow says so and opens the setting. Sign-in needs VS Code on your computer or a remote window it forwards ports for; VS Code in a browser cannot receive Google's redirect.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `flowcode.defaultProvider` | `google-ai` | AI provider for charts, reviews and new board nodes. Left alone, Flow uses Google AI when its key is connected and otherwise the provider you connected. |
| `flowcode.defaultModel` | `gemini-2.5-flash` | AI model for the provider above. |
| `flowcode.explain.maxNodesL1` | `9` | The most boxes in a top-level chart (4 to 12). |
| `flowcode.explain.callDepth` | `3` | How many calls deep Flow reads from the entry functions (1 to 6). |
| `flowcode.pr.preferLocalGit` | `true` | Read PR file versions from the local clone when it already has them. |
| `flowcode.discover.mode` | `ask` | `ask` shows the planned search first. `auto` searches allowed sources at once. Only your user setting counts, so a repository cannot widen access. |
| `flowcode.discover.localRoots` | `[]` | Folders Flow may search for git repositories (read only). User setting only. |
| `flowcode.discover.timeoutMs` | `45000` | Time budget per source for a Discover search. |
| `flowcode.discover.maxResults` | `30` | The most search results ranked before you choose. |
| `flowcode.git.backportedCheckoutFixes` | `false` | Turn on when your git has the May 2024 checkout fixes (CVE-2024-32002) backported under an older version number, as a Linux distribution's security update does. Flow then writes working trees with it (branch checkout, Stash, PR checkout, skill-run Undo). User setting only. |
| `flowcode.skills.gateCommands` | `["git push", "gh pr create", "gh pr merge"]` | Commands a skill run always asks about first. They are added to the built-in gates and never replace them. |
| `flowcode.skills.claudeExecutable` | `""` | Path to the `claude` CLI. When empty, Flow looks on `PATH` and in `~/.local/bin`. |
| `flowcode.skills.model` | `claude-opus-5-5` | Model for skill runs. |
| `flowcode.skills.runBudgetUsd` | `5` | Estimated cost in US dollars at which a skill run pauses and asks **Continue (+$5)** or **Stop**. `0` means no limit. The cost is Claude Code's estimate, not a bill. User setting only. |
| `flowcode.skills.defaultImplement` | `""` | The skill that "implement this" runs when none is named. When empty, Flow asks. |
| `flowcode.chat.readingLine` | `0.35` | Where the reading line sits in the chat, as a fraction of its height. |
| `flowcode.chat.syncDebounceMs` | `120` | How long scrolling must rest before the canvas follows. |
| `flowcode.google.clientId` | `""` | Google OAuth client ID (Desktop app) for private Google Docs. Empty: private docs are off, and docs shared by link still work. User setting only. |
| `flowcode.google.clientSecret` | `""` | That client's secret. Set it with the client ID: Google refuses some clients without it. User setting only. |

## Limits

- Charts of code in this window use the language servers you have installed, in any language. When none answers, and for code read outside the editor (PR versions, and the local folders and GitHub code Discover finds), Flow parses TypeScript, JavaScript, Python, Go, Java, C#, Rust, Ruby, PHP, C, C++ and Kotlin itself. Other files get a simpler outline from their declarations, so their calls are found less often.
- A PR flow diff is drawn within a 40 second budget, whatever the PR's size. Files the chart has no box for, or could not read in time, are under **Other changes**, so every changed file is one click away. Optional late steps, such as the summary, are skipped when time runs out, and the chart says so. The AI review reads at most 40 files and says when it skipped some.
- Discover reads local files only under the folders you allowed, after resolving symlinks. It skips files over 1 MB and binary files.
- Skill runs need Claude Code's sandbox. On Linux it needs `bubblewrap` and `socat`; on Windows it follows Claude Code's own support. When the sandbox is not available, the chat says so before you press **Run skill**. Each run keeps a redacted event log of at most 10,000 lines.
- On Windows (and Linux without a working `bubblewrap`), Flow does not write files itself in a folder a skill run worked in: Undo, Continue, the board's checkout, Stash and commit, and the PR checkout there tell you what to do by hand and offer **Open Source Control**. Everything else works as usual.
- Chat search covers the full text of every chat, up to 1 MB of text per chat.

## Issues

Found a bug, or want something Flow does not do yet? Open an issue in this repository's **Issues** tab. It helps to include your editor (VS Code or Cursor) and its version, Flow's version, your operating system, and the steps that lead to the problem.

Please never paste secrets, API keys, tokens or private code into an issue. Issues here are public. If a log or screenshot shows any of those, remove them first.

## License

Flow Code is free to use, and is proprietary software under its own license, which ships with the extension. The brand marks it shows are listed, with their licences, in the THIRD_PARTY_NOTICES file that also ships with the extension. The documentation in this repository is covered by the LICENSE file here.
