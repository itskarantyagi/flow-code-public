# Flow Code

See how your code works, as a live flowchart. Uses the model you already have.

![Flow explaining a checkout flow as a flowchart, each box checked against the code](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/explain.png)

Ask a question about your code and Flow draws the answer as a flowchart. Then click through its layers, down to the code: a box opens into the folders or files behind it, a file opens into its functions, and a function opens the real lines. Your code only goes to the model you choose. Flow has no server for your code.

## Works with the model you already use

GitHub Copilot, Claude Code, Codex, Cursor's agent and other models that support MCP. No new account and no API key.

| Model | How Flow uses it | What Connect does |
|---|---|---|
| GitHub Copilot in VS Code (or models you added with your own key) | Inside Flow. Flow runs a read-only loop with your Copilot models; they can only call Flow's read tools. | Nothing to connect. VS Code asks for its own permission the first time Flow uses Copilot. Requests count toward your Copilot plan. |
| Claude Code | Inside Flow, when the `claude` command line is installed and signed in. Flow runs it in the background, your question and the answer stay in Flow's chat, and Claude Code's own chat does not open. Chart runs get Flow's read tools only; work that needs more runs under your own Claude Code permission settings. Tasks run this way too: a workflow board step, a fix or a plan you execute is done by Claude Code in the background and reports into Flow. What Claude may edit and run for such a step is set by **Auto mode**, on by default: see **What a board step may do** below. Your own Claude Code settings still apply, and a deny rule there still wins. | Nothing to connect: Flow uses the sign-in you already have and needs no setting. |
| Command line agents (Codex, GitHub Copilot and Gemini CLIs) | Inside Flow, with the agent's read tools only for charts. Tasks that change code run under the agent's own permission settings. Off unless you turn on `flowcode.ai.cliAgents`. | Nothing to connect. Flow uses the sign-in you already have. |

Flow never opens another chat window. Whatever you ask, draw, plan, review, watch or run, the model works inside Flow and the answer shows in Flow. If no model is set up to run inside Flow, nothing starts: Flow says so in one line and points you to **Flow: Manage models**. Where a model's own chat is connected, that message has one button, **Open in GitHub Copilot's chat** (or **Open in Cursor's chat**, and so on). Only that click puts your question in the other chat, and there you press Send yourself.

You can also start from the other side. Copilot Chat, Cursor's agent, Claude Code, Codex, Cline, Roo Code, Windsurf, Continue and any other model that supports MCP can call Flow's drawing tools from their own chat once you connect them in **Flow: Manage models**: Copilot Chat and Cursor register with the editor and no file is written; Codex and Claude Code use their own `mcp add` command after you agree; Cline, Roo Code and Windsurf get one `flow` entry in their settings file after you see exactly what changes; for anything else Flow shows the entry to add yourself. Ask there, and the chart opens in Flow, checked against the code like any other.

When something needs code written, like fixing a review finding or a Code step on the workflow board, Flow hands it to a command line model as a task. The model works in the background as it normally would and tells Flow when it's done. Flow never writes code itself and holds no model key.

## Quick start

1. Install Flow Code (VS Code 1.95 or later, Cursor, Windsurf or another editor that installs from Open VSX, on macOS, Linux or Windows).
2. Pick your model. Flow uses the one your editor already has. To choose, run **Flow: Get started**, which lists the models Flow found. If Flow finds none, it says so once, with a button to set one up.
3. Ask a question: run **Flow: Explain…**, or select code and choose **Flow: Explain selection**. Click a box to open what is behind it, then keep clicking: a box opens into its folders or files, a file into its functions, and a function shows its code at that line, right there in the same tab. To open the file in the editor, right-click a file, a function or the code and choose **Open in new tab**.

## Features

![A pull request drawn as two Flow flowcharts, before and after, with the changed steps marked](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/pr-flow.png)

- **Explain.** Charts are built by your model, which reads the code and draws one box at a time. Flow checks every box against the code, and leaves out and lists any step that doesn't match. Ask a follow-up and your model answers on the same chart, pointing at the boxes it means. Your model sees the chart and your last few questions: ask for more of the same flow ("also show refunds") and it adds boxes to the chart, ask about something else and it draws a new one, and if it can't tell what you mean it asks one short question. With the chart pinned, answers stay on it and offer **Add to this chart** or **Draw this**. A run that fails leaves your chart in place. A question that is not a flow ("where is the retry limit set?", "which version of express do we use?") is answered in words, with links to the lines that prove it. Ask about the whole repository ("help me understand this", or paste the link to the repository you have open) and Flow gives your model a map of it and draws the whole product, up to 40 boxes, each of which opens into its files when you click it.
- **Data flow.** Arrows move in the direction the data goes and say what the next step receives ("payment id"), only when the quoted line of code says it. A database is drawn as a cylinder under the step that uses it, with one arrow for what is written and one for what is read. The arrows stay still if you turned on reduced motion.
- **Chart this file.** **Flow: Chart symbols in active file** charts the file open in the editor at once, on your machine, with no model.
- **Pull request flow.** **Flow: Open PR as flowchart** draws the part of the code a pull request runs through twice, **Before** and **After**, side by side. Unchanged steps are dimmed and sit in the same place on both sides. Changed steps say ADDED, MODIFIED, REMOVED or MOVED, and show the one thing that changed where there is one, for example `"Answered in 21157 ms"` before and `"Answered in 21 s"` after. Above the chart, one or two lines say what the pull request changes; a pure refactor says "Refactor. Behaviour is unchanged." Files that are not part of the flow, such as tests and docs, are listed under the chart. Click a step to open it into its files, click a file for its diff, ask for a review only when you want one, and hand a finding's fix to your model. With no model connected you still get a before and after drawn from the diff alone.
- **Pull request links in chat.** Paste a pull request link, or type "PR 12", and say what you want: "review it" draws the flow on the chat's own canvas and starts the review, "explain it" draws the before and after flowchart there, "fix the failing tests" draws a plan you run step by step, and a question like "why is CI failing?" is answered in words.
  Paste the link alone and Flow asks whether to review, explain or work on it. Flow never switches branch, pushes or comments on the pull request for you.
- **Discover.** **Flow: Search other sources** asks your model to look beyond this window with its own tools and MCP servers: other repositories, tickets, docs, threads. You watch what it finds as it goes, then the chart opens in the chat, with every box tagged by where it came from, like "from Jira, found by your model". A box only shows when its quote is in something your model found. Before the chart opens, the same model checks the sources again in a new session.
- **Questions with links.** Paste a Slack thread, a ticket, a doc or any web page with your question ("what should I do?") and your model reads it with its own tools, checks the code it is about and answers in words, with what the link says quoted under the answer. A link by itself asks what it wants and what code it touches. A chart is drawn only when the link explains how code works, and then it is a chart of the code. If your model could not open a link, Flow says so and never shows a guess. Copilot inside Flow cannot open links, so Flow moves the question to another model you have connected and says which. **Plan this** under the answer turns it into a plan.
- **Plans from links.** Paste links in a chat and ask for a plan ("plan this", "implement this"). Any link your model can open works: Slack, Jira, Confluence, Figma, Google Docs, Datadog, Sentry, a GitHub issue, a status page, anything else on the web. Your model reads each link with its own tools (up to 8 per message) and draws a plan: a box per link, then the steps, each with the files it changes. **Execute plan** shows the steps and files, then hands them to your model in order; the play button on a step runs just that one. From your model's own chat, reply "execute plan" or "execute step 2"; Flow then asks you to confirm in the editor, naming the plan and how many files it changes, before anything starts.
- **Watch for changes.** Turn on **Watch for changes** on a board source, a plan's source box or a link you pasted in a chat, and pick how often: 15 minutes to a day. While your editor is open, your model checks the source on that schedule, one check at a time. When something you would act on changes (a requirement, a decision, a status, a due date, the scope, or a question for you), Flow shows what changed and suggests one thing to do, like updating the plan. Nothing runs until you press the button that names it, such as **Redraw plan**, and you can **Dismiss** it or **Stop watching**. Reply "allow" in your model's own chat and Flow still asks you to confirm in the editor before it runs a board again, since a board's steps can change files. Small edits go to a quiet digest in the **Watched** view, and reaction emoji or "thanks" never alert you. A suggested reply is a draft you copy yourself.
  - **Where you set a watch.** Anywhere you see **Watch for changes**: under a link in a chat, on a source box of a workflow board, or on a source box of a plan. Or run **Flow: Watch a link…** from the Command Palette, or press **+** in the **Watched** view. Each asks the same three things: how often, what a change does, and Start. Change either later next to the toggle or from the watch's row.
  - **How often.** Every 15 minutes, 30 minutes, hour, 4 hours or day, or type your own from 5 minutes to 7 days. New watches start hourly; `flowcode.watch.defaultCadence` changes that. Checks run while this window is open.
  - **Ask me first or Apply automatically.** Ask me first is the default: the change waits for you. Apply automatically runs the same action without asking, for that one watch, after you confirm it once. Flow then tells you what it did, and keeps every automatic run in the watch's history. It works only in a trusted workspace, never while watches are paused, at most once per check, and edits land in your working tree only: Flow never commits, pushes or sends a message on its own. If a run would need a permission your model asks you for, or fails three times in a row, the change waits for you instead.
  - **The Watched view** appears once you watch something. Each row shows the source and its state: up to date, checking, changed and needs you, changed and applied, paused, or failed. Changes that need you come first, with a count on the view.
- **The workflow board.** Link Slack threads, Jira tickets, Confluence pages, Figma files and Google Docs to code and review steps. Your model reads each source, and each model step is a task your model does, with its progress on the board. Type `/` in a step's Prompt box to pick one of the skills your models have installed; Flow finds them on your computer and tells the step's model to run it.
  - **Add a skill as steps.** **+ Add** lists the skills your models have installed. Add one and its steps appear on the board in a dashed frame, ready to link to your sources. Click a step to change its instructions for this board only; the skill itself stays as it is unless you choose **Save to skill…** and confirm.
  - **Choose the model for a workflow.** Next to Run, **Model** shows which model runs the board's steps. Click it to pick another; the board remembers it, and **Set as default** makes it your default.
  - **One step can differ.** Open a Requirements, Code, Review or Prompt step and set its **Model**. It starts as "Same as board", and a step that differs shows its model under its name.

![Discover's chart in the chat, each box tagged with the Jira ticket it came from](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/discover.png)

![A plan drawn from a Jira link: the ticket, then three steps with a play button each and Execute plan](https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/plan-chart-1920x1080-dark.png)

<img src="https://raw.githubusercontent.com/itskarantyagi/flow-code-public/HEAD/media/screenshots/plan-chart-390x844-dark.png" alt="The same plan on a phone-sized screen: the ticket as a chip, then the numbered steps with their files and a play button each, and Execute plan at the bottom" width="300">

## Workflow sources

Your model reads the board's Slack, Jira, Confluence, Figma and Google Docs sources with its own tools and sign-ins, as it would if you asked it directly. Flow keeps no token for them.

- When the board runs, each source becomes a short task for your model: read this thread, ticket, page or file, and change nothing. If your model has no tool for that source, or isn't signed in, the task stops and the node says so. Add the tool to your model, then press **Retry**.
- Google Docs shared as "Anyone with the link can view" are read by Flow directly, with no sign-in. Other docs are read by your model.
- Sources your model finds linked from what it read (a ticket named in a thread, a page linked from a ticket) are offered as chips you can add to the board.
- Flow never posts to Slack or Jira. **Copy reply** copies the text for you to paste, and **Open link** opens the thread or ticket.

## Privacy and data use

Flow has no server for your code. Your code and questions go only to the model you pick, under that model's own terms.

| What you do | What leaves your machine, and where it goes |
|---|---|
| Chart or answer with Copilot inside Flow | What Flow reads to answer (file text, search hits, file and symbol names, and commit subjects and author names for a file's history, never email addresses), to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key. |
| Chart or answer you asked for from a model's own chat | Whatever the model reads with its own tools, to that model's vendor, as when you use it directly. Flow's drawing tools run on your machine over a local pipe, with no network listener. |
| Chart or answer with a command line agent, or with Claude Code inside Flow | The files the agent reads, to that agent's vendor (Anthropic for Claude Code), with your existing sign-in. |
| Task handed to your model (a fix, a reply, a workflow board step) | The task and its inputs, to that model's vendor, as when you use it directly. Flow removes recognised secrets from the inputs first. |
| Chart this file | Nothing. |
| Pull request flow | Requests to GitHub with VS Code's own GitHub sign-in. Local git objects are used first. |
| Discover | Your question, to your model's vendor. Your model searches with its own tools and MCP servers, as when you use it directly. Flow itself contacts no source. |
| Source check (plans and Search other sources) | The question and the quoted notes from your links, to the same model that drew the chart, in a new session. They go to a different model only if you set `flowcode.factCheck.verifier` to `ask` and pick one. |
| Workflow sources | A task to read each source, to your model's vendor; your model reads the source with its own tools. Link-shared Google Docs are fetched by Flow from Google with no sign-in. |
| Watch for changes | A task to check the source on your schedule, to your model's vendor; your model reads it with its own tools. Flow keeps a short summary of the last check on your machine. |
| Usage counts | Nothing, unless you turn sharing on (below). |

**Secret files.** Flow never quotes, displays, stores or sends the content of `.env` and similar files. A model that reads with its own tools may still see them, as when you use it directly.

**Your model's access.** Flow asks for no access of its own. It uses exactly what your model can already reach, with your model's own tools, MCP servers and sign-ins, and never stores or logs their tokens.

**Usage counts (optional, off by default).** If you turn on **Share anonymous feature counts** on the Get started page (or `flowcode.usage.share`), Flow sends counts like "chart built" to its own endpoint on Cloudflare. They never hold code, file names, paths, repository names, questions or answers, and nothing is sent while VS Code's telemetry is off. No IP address or user agent is stored, and raw events are deleted after 90 days. **Flow: See exactly what is sent** lists every event and field, and the events waiting to be sent. **Flow: Reset usage id** starts a new random id. Turning sharing off deletes the id and anything waiting. Read the [privacy policy](https://github.com/itskarantyagi/flow-code-public/blob/HEAD/PRIVACY.md) for the details.

## Security

**Read-only by default**

- Explain, PR flow, Discover and chat questions never change your files, git or GitHub through Flow. Flow's own tools can't write, and Copilot inside Flow can call nothing else.
- A model you ask from its own chat keeps its own tools and permissions. Flow asks it to only read, and after the chart warns you about any file that changed.
- Code changes only when you hand a task to your model yourself, with **Fix**, **Fix All**, **Reply**, a workflow board step or a plan you execute. "Execute plan" typed in your model's own chat starts nothing until you confirm in Flow's own dialog. The model works under its own permissions, as when you use it directly; Flow adds no sandbox. What a step that changes files may do on Claude Code is yours to set: see **What a board step may do** below. Flow never skips Claude Code's permission checks, and your deny rules still win.
- The workflow board's pull request step asks before it commits and pushes, showing the branch, where it goes and the files.
- Flow doesn't run in Restricted Mode, and checks workspace trust again before starting git or any other process.

**Sealed git**

- Every git and gh process Flow starts gets a clean environment and overrides any repository setting that names a program (hooks, fsmonitor, filters, credential helpers).

**Your model's access, nothing more**

- Flow doesn't search outside this window, start MCP servers or sign in to anything on its own. Anything beyond this window is read by your model, with the access you already gave it.
- A command line agent that runs under its own permissions (a plan, Search other sources, a source check, a question with links, a task) loads its own settings. With Gemini CLI that can include MCP servers named in the repository's own `.gemini/settings.json`, depending on Gemini CLI's own folder trust settings. Chart runs load Flow's server only. A Claude Code chart run has no tool but Flow's, and loads your own Claude Code settings but not the repository's.
- A file a chart cites from outside this window opens only in a trusted workspace, read-only unless it is inside one of the window's folders, and only from a folder a chart Flow stored for this window cites. Secret files never open.

**Secrets**

- Flow holds no model key. The GitHub sign-in is kept in VS Code's SecretStorage.
- When Connect edits a model's settings file, it shows only Flow's own entry, and the tokens in that file stay where they are.
- What your model reports back to Flow, task inputs and saved tasks are redacted of secrets before they are sent, shown or saved.

**Untrusted content**

- Every file, diff, ticket, doc and thread is fenced as data in the prompt, and nothing reaches a chart until Flow has checked it.
- Flow's panels use a strict content security policy and load no remote images or frames.

**What a board step may do**

A board step, a fix or a plan step that changes files runs on Claude Code's command line in the background. What Claude may do there is one choice, **Auto mode**. It shows in the title of the first section of the Flow sidebar as "Auto mode: On" or "Auto mode: Off"; click it to change it, or set `flowcode.tasks.autoMode`.

- **Auto mode on (the default).** Claude edits files and runs commands in the step's folder without asking. Flow starts Claude Code in its own auto permission mode, where Claude Code checks each action before it runs and blocks the ones it judges risky. The first time in each folder, Flow shows one notice: "Auto mode is on: Claude will edit files and run commands in <folder> without asking.", with **OK** and **Turn off auto mode**. It needs a Claude model and account that Claude Code offers auto mode to; when Claude Code does not start in it, the step says so.
- **Auto mode off.** Flow asks once per folder before Claude edits files, and once for each new command: "Let Claude run `npm test` in <folder>?", with **Allow** and **Don't allow**. A command with options also offers "Allow `npm test` with any options". Allow is remembered for that folder, so the command runs without a question from then on. No answer in 10 minutes counts as Don't allow and the step goes on without the command.
- **Never, in either mode:** administrator commands (`sudo`), deletes outside the folder, a download piped to a shell, force pushes and pushes to `main` or `master`, `git reset --hard` and `git clean`, permission changes on a whole tree, disk and power tools, publishing a package, anything that reads saved sign-ins or keys, and dumps of the environment. A push has to name a branch other than `main` or `master`. With auto mode off Flow reads each command and refuses these itself. With auto mode on Flow hands the list to Claude Code as deny rules, which match a command's text: a delete is refused for any absolute, home or parent path, and a download piped to a shell is left to Claude Code's own check.
- **Underneath, always.** Your own Claude Code settings still apply and a deny rule there still wins. Flow never passes a flag that skips Claude Code's permission checks.
- **Afterwards.** The step's card lists each command Claude ran and each file it edited. **Stop** on the card ends the run at once.
- **Taking it back.** **Flow: Forget what Claude may do in this folder** shows what Flow remembers for a folder (the notice, the edit Allow, each command) and removes it. Auto mode is always off in a workspace you have not trusted; a workspace's settings can turn it off, never on. `flowcode.tasks.claudeEdits` = `never` turns all of this off, so Claude Code follows your own Claude settings alone.
- Steps that only read (reviews, requirements, source reads) and chart runs never get any of this. Codex, Copilot CLI and Gemini CLI run a step under their own settings; Flow passes them nothing more.

## Settings

Every setting has a working default. The ones you're most likely to change:

| Setting | Default | What it does |
|---|---|---|
| `flowcode.ai.default` | `auto` | The model that builds charts, answers follow-ups and takes tasks. `auto` picks the first model that is set up to run inside Flow: Copilot's models in VS Code, then Claude Code and the other command line models. It never picks a model's own chat. To change it without opening settings, pick a model in the chat's picker or a board's **Model** list and click **Set as default**. |
| `flowcode.ai.backgroundModel` | empty | The model Copilot inside Flow uses, by id or family. Empty: Flow picks a capable one (not a mini, nano, small, haiku, flash or lite model when another is listed) and shows its name. |
| `flowcode.ai.cliAgents` | `false` | Let Flow use the other command line agents you have installed (Codex, GitHub Copilot, Gemini), for charts and tasks. Claude Code inside Flow needs no setting. |
| `flowcode.tasks.autoMode` | `true` | Auto mode for steps that change files on Claude Code. On: Claude edits files and runs commands without asking, after one notice per folder. Off: Flow asks once per folder about edits and once per new command. A workspace can turn it off, never on. |
| `flowcode.tasks.claudeEdits` | `ask` | `ask`: Auto mode decides. `never`: no auto mode, no question and no permission mode from Flow; Claude Code follows your own Claude settings alone. Only your user setting counts. |
| `flowcode.usage.share` | `false` | Share anonymous feature counts. Only your user setting counts. |
| `flowcode.watch.enabled` | `true` | Check watched sources on their schedule. Off pauses every watch without removing it. |
| `flowcode.watch.defaultCadence` | `60` | Minutes between checks for a new watch: 15, 30, 60, 240 or 1440. You can pick another when you start one. |
| `flowcode.factCheck.verifier` | `same` | Who checks a chart's sources again. `same`: the model that drew it, in a new session. `ask`: Flow asks you once per workspace which connected model checks, and tells you what it sends. Only your user setting counts. |

See the rest in the Settings UI under **Flow Code**.

## Limits

- A chart is as good as the model that draws it. When too many of its steps fail the check, Flow says so and offers another model.
- When you ask from a model's own chat, Flow can't see its reads or cost, and can't stop it; Stop ends the chart on Flow's side.
- Cursor shares no models with extensions, so Copilot inside Flow is not offered there.
- A chart with Copilot inside Flow uses at most 30 Copilot requests (160 for a whole repository). If the model repeats itself, keeps failing or stops finding anything new, Flow tells it so, then asks it to finish with what it has and says why the run ended. A request your provider fails is tried again a few times before the run stops.
- If a model isn't set up (not signed in, not allowed by VS Code, out of requests, not connected), Flow doesn't start on it: it says what is missing in one line and offers a model that is ready. After you sign in or install it, pick **Check again** in the message or in **Flow: Manage models**.
- Discover, plans from links and questions with links need a model with tools of its own. When Copilot inside Flow is your default they run with a command line model such as Claude Code, and the answer names it. With none set up, nothing starts and Flow says what to connect. What a model can find depends on the tools and MCP servers it has.
- A task needs a command line model. Copilot inside Flow can't take one, so with no command line model set up the step waits with one line saying so, **Copy prompt**, **Retry** and, where a chat is connected, **Open in …'s chat**. A prompt you opened or copied that nothing starts within 30 minutes expires, and you can copy it again.
- Watched sources are checked only while your editor is open, by a command line model. With none set up, the watch shows that it needs you instead of opening a chat.
- Charts made with Fast mode in an earlier version open read-only. **Rebuild** draws them again with your model.
- Flow reads files on disk, so virtual workspaces aren't supported, and it skips files over 1 MB and binary files.

## Licence

Proprietary. The source code is not public. Flow is free to use; see LICENSE. Brand marks are listed in THIRD_PARTY_NOTICES.

## Feedback

Flow is new, and your feedback decides what comes next.

The **Feedback** button in the status bar, or **Flow: Send feedback** in the Command Palette, opens the same forms.

- [Report a bug](https://github.com/itskarantyagi/flow-code-public/issues/new?template=bug.yml)
- [Report a wrong or weak chart](https://github.com/itskarantyagi/flow-code-public/issues/new?template=wrong-chart.yml)
- [Share an idea](https://github.com/itskarantyagi/flow-code-public/issues/new?template=idea.yml)
- [Ask a question or say what you think](https://github.com/itskarantyagi/flow-code-public/discussions)
- Security problems: report privately, see [SECURITY.md](https://github.com/itskarantyagi/flow-code-public/blob/HEAD/SECURITY.md)
