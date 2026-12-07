# Flow Code

> This repository holds Flow's documentation, changelog and issue tracker. Flow's source code is private.

Ask how your code works and get a flowchart of the answer, checked against the real code.

![A pull request drawn as a Flow flowchart](media/screenshots/pr-flow.png)

## Quick start

1. Install Flow Code (VS Code 1.95 or later, or Cursor, on macOS, Linux or Windows).
2. Open **Accounts** in the Flow activity bar and add one API key: Anthropic, OpenAI or Google AI.
3. Run **Flow: Explain…**, or select code and choose **Flow: Explain selection**.
4. Click a box to see its files, then a file to open the code at that line.

## Features

- **Explain.** Ask a question and get a flowchart of the code that answers it, from system level down to functions. Boxes that don't match real code are dropped.
- **PR flow.** **Flow: Open PR as flowchart** shows a pull request as added, changed and removed boxes. Click through to each file's diff, and ask for an AI review only when you want one.
- **Discover.** Answer questions from local folders and MCP servers you allowed, with every box tagged by its source.
- **Chat canvas.** Each chat builds one canvas. Scroll back to an earlier answer and the chart goes back with it.
- **Skill runs and the workflow board.** Type a Claude Code skill like `/my-skill plan.md` and watch it run as a live flowchart. The workflow board links Jira, Confluence, Figma, Google Docs and Slack sources to code and review steps.

## Security and privacy

**What leaves your machine**

- Flow has no server of its own and sends no telemetry: no usage data, crash reports or analytics. A unit test fails if a telemetry library is added.
- Your questions and the code excerpts Flow read to answer them go only to the AI provider you connected, with your own key.
- Pull requests are read from GitHub with VS Code's own GitHub sign-in. Local git objects are used first.
- Discover sends search terms, never code from this window, to the MCP servers you allowed.
- Skill runs go through your own Claude Code to Anthropic. Your own MCP servers are not loaded in a run.

**Read-only by default**

- Explain, PR flow, Discover and chat questions never change your files, git, GitHub or any MCP server. In those modes the model can't trigger tool calls.
- Changing code only happens when you start it yourself: typing a skill command, pressing **Run skill**, or asking Flow to run a plan.
- Pushes and pull requests always stop on an approval card showing the exact command. Flow then runs that fixed command itself; the agent can't reach GitHub or your remotes. Force pushes and pushes to the default branch are refused.
- Flow doesn't run in Restricted Mode, and checks workspace trust again before starting git or any other process.

**Sealed git**

- Every git and gh process Flow starts gets a clean environment and overrides any repository setting that names a program (hooks, fsmonitor, filters, credential helpers).
- git, gh and Claude Code are only taken from PATH folders a skill run can't write to.
- Flow never runs a repository's git hooks in a folder a skill run worked in. The push question names the hooks it will skip before anything is committed and offers **Commit in Source Control** instead.
- After such a push, **Run hooks in terminal** types the hook command in a terminal without running it, so you start it once you've looked at what changed.

**The sandbox**

- Skill runs are confined by Claude Code's OS sandbox. A run can write only inside its workspace folder, and never to git config, hooks, `.claude`, `.vscode`, `.cursor` or `.mcp.json`. If the sandbox isn't available, the run doesn't start.
- On Windows, and Linux without `bubblewrap`, Flow won't write files itself in a folder a skill run worked in (Undo, checkout, commit). It points you to Source Control instead.

**MCP servers and folder access**

- **Access setup** asks which local folders and MCP servers Flow may search. Anything you left off is used only after you choose **Allow once** for that question.
- MCP calls go through a read-only session that only allows read tools, and each call is logged (server, tool, time, result) without its arguments or results.
- An MCP server asks for approval again if its definition changes, or if a skill run worked in a folder its code comes from.
- Local reads stay inside the folders you allowed, after resolving symlinks.

**Secrets**

- Account tokens (AI keys, Atlassian, Figma, Slack, Google sign-in) are kept in VS Code's SecretStorage.
- Flow never reads, stores or logs the tokens in your MCP configuration. They go only to that server's own process.
- Skill-run logs and approval cards are redacted of secrets before they are shown or saved. A PR whose title or body holds a recognised secret is refused.

**Untrusted content**

- Every file, diff, ticket, doc and thread is fenced as data in the prompt, and the model's output is validated before Flow uses it.
- Webviews use a strict content security policy and load no remote images or frames.

**Cost budget**

- A skill run shows its tokens and estimated cost as it goes, and pauses at $5 by default (`flowcode.skills.runBudgetUsd`) to ask before spending more.

## Settings

Every setting has a working default. The ones you're most likely to change:

- `flowcode.defaultProvider` and `flowcode.defaultModel`: the AI provider and model for charts and reviews.
- `flowcode.discover.mode`: `ask` (default) shows the planned search first; `auto` searches allowed sources at once.
- `flowcode.skills.model` and `flowcode.skills.runBudgetUsd`: model and cost limit for skill runs.

See the rest in the Settings UI under **Flow Code**.

## Issues

Found a bug, or want something Flow does not do yet? Open an issue in this repository's **Issues** tab. It helps to include your editor (VS Code or Cursor) and its version, Flow's version, your operating system, and the steps that lead to the problem.

Please never paste secrets, API keys, tokens or private code into an issue. Issues here are public. If a log or screenshot shows any of those, remove them first.

## License

Flow is free to use and proprietary under its own license, which ships with the extension. This repository's LICENSE covers the documentation.
