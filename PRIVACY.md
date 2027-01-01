# Flow Code privacy policy

Flow Code ("Flow") is an extension for VS Code, Cursor and other editors that draws flowcharts of your code. This page says what Flow sends, where it goes, what it keeps on your computer, and how to turn things off.

## Flow has no server for your code

Your code and your questions go only to the model you pick, under that model's own terms. Flow never sends them to us.

- **Copilot inside Flow.** The files Flow reads to answer go to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key. That covers what Flow looks up for the model: file text, search hits, folder and file names, symbol names, a short map of the folder with each question (folder names with file counts, entry point paths and facts from the manifest such as the package name), and for a file's history the commit dates, subjects and author names. Flow never sends an author's email address, never reads a secret file such as `.env` for the model, and removes recognised secrets (tokens, private keys, passwords in URLs) from the lines it does send.
- **A model you ask from its own chat** (such as Copilot Chat, Cursor's agent, Claude Code or Codex). Flow never opens that chat by itself: this applies when you start there, or when you click **Open in …'s chat** on a message that says no model is set up inside Flow. The model reads with its own tools and sends what it reads to its vendor, as when you use it directly. When it asks Flow where a name is defined, called or used, Flow answers with file paths, line numbers and the text of those lines. Flow's drawing tools run on your computer over a local pipe, with no network listener.
- **Claude Code inside Flow.** When the `claude` command line is installed and signed in, Flow runs it in the background on your computer and shows the answer in Flow's chat. Your question and what Flow looks up for it (the same list as above) go to Anthropic, or to the provider your Claude Code is set up to use, with the sign-in Claude Code already has. Flow never reads, stores or passes that sign-in or any key. A chart run has no tool but Flow's read and drawing tools, loads no other MCP server, and uses your own Claude Code settings but not the repository's. A task (a workflow board step, a fix, a reply, a plan you execute, a watch check) runs the same way in the background, with the task and its inputs going to the same place; there Claude Code works with its own tools, skills, hooks, plugins and MCP servers under your own Claude Code settings, the folder's `.claude` settings included, as when you run `claude` in that folder yourself. Nothing can ask you a question in the background, so anything your settings would ask about is refused. Without the command line, Flow does not fall back to Claude Code's own chat: nothing is sent, and Flow says what is missing.
- **A command line agent.** The files it reads go to that agent's vendor, with the sign-in you already have. What Flow looks up for it (the same list as above) goes there too. A chart run loads Flow's tools only. A run under the agent's own permissions (a plan, Discover, a source check, a question with links, a task) loads the agent's own settings; with Gemini CLI that can include MCP servers named in the repository's own `.gemini/settings.json`, depending on Gemini CLI's own folder trust settings.
- **A task you hand to your model** (a fix, a reply to a review comment, a workflow board step). The task and its inputs go to that model and its vendor, as when you use it directly. Flow removes recognised secrets from the inputs first. Flow holds no model key of its own.
- **Pull requests** are read from GitHub with VS Code's own GitHub sign-in. To draw a pull request's flow, your model gets the pull request's title, a list Flow makes up front (the path and status of each changed file, the names of the functions changed in it and of up to three functions that call each), and what it then asks Flow to read: the diff and the content of the changed files as they were before the pull request and as they are after it. Files with secret names are left out of all of it.
- **Discover** sends your question to your model. Your model searches with its own tools and MCP servers, as when you use it directly, and tells Flow what it found. Flow itself contacts no other source.
- **The source check.** Before a plan or a Search other sources chart is shown, its sources are checked again. Flow sends the question and the quoted notes from your links to the same model that drew the chart, in a new session inside Flow, and to no one else. A chart you asked for from a model's own chat is checked by that model in the same conversation, since Flow opens no new chat for it. A different model receives them only if you set `flowcode.factCheck.verifier` to `ask` and pick that model when Flow asks; Flow names what it sends before you pick, remembers the pick for that workspace, and goes back to the same model when you set `same` again. Only your user setting counts, so a repository cannot change it.
- **Questions with links** send your question and the links in it to the model you picked, or your default; if that is Copilot inside Flow, which cannot open links, to a command line model you have set up, and the answer names it; with none, nothing is sent. Your model reads each link with its own tools and sign-ins, as when you use it directly, and tells Flow the passages it used. Flow shows those under the answer and keeps them in the chat on your machine. Flow itself opens no link.
- **Plans from links** send your message and the links in it to the model you picked, or your default. Any web link counts, and Flow itself never opens one. Before a link is passed on or saved, Flow removes what its address carries as a secret: a password, a token or key in the query, a signature of a signed link. A link that only worked with that secret will then show as not read. Your model reads each link with its own tools and sign-ins, as when you use it directly. Executing a plan is a task like the ones above; when it is asked for from your model's own chat, Flow first asks you to confirm in the editor.
- **Workflow board sources** (Slack, Jira, Confluence, Figma, Google Docs) are read by your model with its own tools, as a task. Google Docs shared by link are fetched by Flow from Google with no sign-in.
- **Watched sources.** When you turn on Watch for changes on a link, Flow asks your model to check that source on the schedule you set, only while your editor is open, as a task like the ones above. Your model reads it with its own tools; Flow keeps a short summary and excerpt of the last check to compare with the next one. With no command line model set up the check does not run and no chat is opened. Nothing runs until you press Allow, and replies are drafts you copy yourself. If you reply "allow" in your model's own chat instead, Flow starts nothing in Restricted Mode or while watches are paused, and before it runs a board again it asks you to confirm in a dialog of its own that names the board, because a board's steps can change files. A reply in a chat is never that confirmation. If you set a watch to **Apply automatically**, which Flow asks you to confirm once per watch, a meaningful change starts that same action on your model without asking: the same task, sent to the same model, only sooner. It sends nothing new and nothing to anyone else, never commits, pushes or posts, and is off unless you turn it on for that watch.

## Secret files

Flow never quotes, displays, stores or sends the content of `.env` and similar files (such as `.env.*`, `*.pem`, `*.key`, SSH keys like `id_rsa*` and `id_ed25519*`, `.npmrc`, `.netrc`, `.git-credentials`, `credentials.json` and `.aws/credentials`). A model that reads with its own tools may still see them, as when you use it directly.

## Your model's access

Flow asks for no access of its own. It uses exactly what your model can already reach, with your model's own tools, MCP servers and sign-ins, and never stores or logs their tokens. Flow doesn't start your MCP servers or sign in to your tools; your model does, under its own settings and permissions. What a step that changes files may do on Claude Code is yours to set through Flow. With **Auto mode** on, which it is by default, Flow shows one notice the first time in each folder and then starts Claude Code there in its own auto permission mode: Claude edits files and runs commands without asking, and Claude Code checks each action first. With Auto mode off, Flow asks once per folder whether Claude may edit files there and once for each new shell command, and starts Claude Code in its accept-edits mode with the commands you allowed. In both, Flow refuses a short list of commands (administrator commands, deletes outside the folder, force pushes and pushes to main or master, publishing, disk tools, anything that reads saved sign-ins), your deny rules still win, and Flow never skips Claude Code's permission checks. Flow reaches nothing more because of your answers. When Connect adds Flow to a model's settings file, it changes only Flow's own entry.

## Optional usage counts

Flow can send anonymous counts, like "chart built", to help us see which features are used and where Flow fails. They are:

- **Off by default.** Nothing is sent unless you turn on **Share anonymous feature counts** on the Get started page, or the setting `flowcode.usage.share`.
- **Off while VS Code's telemetry is off.** If you turn VS Code's telemetry off, Flow stops at once and deletes anything waiting to be sent.
- **Never your content.** No code, file names, paths, repository names, questions, prompts or answers. Every field is a fixed value, a range or a small number.
- **Sent to our own endpoint**, a Cloudflare Worker in the Flow owner's Cloudflare account, and to no analytics company.
- **Stored without your IP address or user agent.** The endpoint never reads them and keeps no request logs.
- **Kept for 90 days as raw events.** After that only daily totals remain.

### What is sent

Every event also carries these fields:

| Field | What it holds |
|---|---|
| `event` | The event name below. |
| `schema` | The version of this list. |
| `ext` | Flow's version, such as 1.0.0. |
| `app` | The editor: `vscode`, `cursor`, `windsurf` or `other`. |
| `appVersion` | The editor's version, major and minor only. |
| `os` | The operating system: `darwin`, `win32` or `linux`. |
| `install` | A random id made when you turn sharing on. It is not derived from your computer, your account or VS Code's own ids. |
| `sentAt` | The hour, rounded down, in UTC. |

| Event | When | Fields |
|---|---|---|
| `usage.enabled` | Once, when you turn sharing on | None |
| `onboarding.step` | At each Get started step | `step`, `outcome` |
| `assistant.detected` | When Flow looks for models | `found`, `connected`, `routes` |
| `assistant.connected` | When you connect a model | `assistant`, `route`, `outcome`, `method` |
| `assistant.disconnected` | When you disconnect a model | `assistant`, `route` |
| `chart.built` | When a chart or a written answer is finished | `mode`, `assistant`, `route`, `level`, `source`, `outcome`, `duration`, `boxes`, `firstBox` |
| `chart.dropped` | When the check left steps out of a chart | `dropped`, `reason` |
| `chart.reviewed` | When another model reviews a chart | `assistant`, `reviewer`, `outcome` |
| `chart.struggled` | When a chart shows the trouble banner | `assistant`, `modelFamily`, `failureRatio` |
| `feature.used` | When you use a feature | `feature` |
| `error.shown` | When Flow shows an error | `category` |
| `watch.added` | When you turn on Watch for changes | `source`, `origin`, `interval` |
| `watch.removed` | When you stop watching a source | `origin` |
| `watch.checked` | When a check of a watched source ends | `result` |
| `watch.answered` | When you answer a watch suggestion | `answer` |
| `task.claude_edits` | When Flow asks whether Claude may edit files in a folder, and when you answer. Never the folder. | `answer` |
| `task.claude_command` | When Flow asks whether Claude may run a shell command in a folder, when you answer, and when Flow refuses a command it never allows. Never the command or the folder. | `answer` |
| `task.auto_mode` | When you turn auto mode on or off, and when you answer its first notice in a folder. Never the folder. | `action` |

**Flow: See exactly what is sent** shows every value each field can take, and the events waiting to be sent right now.

### Reset or turn off

- **Flow: Reset usage id** makes a new random id and deletes the events still waiting.
- Turning sharing off (the Get started toggle, `flowcode.usage.share`, or VS Code's telemetry setting) deletes the id and the events waiting. Turning it on again makes a new id.

## Your installed skills

To suggest your skills in a workflow step's Prompt box, Flow looks on your computer for the skills, custom commands and prompt files your models have installed: folders such as `~/.claude/skills`, `~/.agents/skills`, `~/.gemini/commands`, the folders of installed Claude Code plugins, and, only in a workspace you trust, the same kinds of folders in your project. It reads the start of each definition file for its name and one line of description, with recognised secrets removed. It never reads a model's settings, sign-in or credential files. The list stays on your computer, in Flow's own panel, and is not saved. A skill's name goes to your model only when you write it into a step's prompt and run that step.

When you open the workflow board's **+ Add** menu or add a skill to a board, Flow reads that skill's whole file (up to 256 KB) to find its steps, with recognised secrets removed. The steps of a skill you add are saved in the board's file in your project, `.vscode/flowcode-workflows.json`, so they travel with that file if you commit or share it. When you run the skill's box, its name, or your edited steps, go to your model as part of that task, like any other step. Flow changes a skill file only when you choose **Save to skill…** and confirm.

## What Flow keeps on your computer

- **Charts and chat history**, in your editor's storage for Flow. Delete chats with **Delete** or **Delete all chats** in Flow's chat list.
- **Tasks waiting for your model**, and workflow board runs waiting on one, with secrets removed, in the workspace's storage for Flow, so they pick up again after a reload. They are removed when the task ends.
- **Models.** The `flow` entry Connect added to a model's settings. Remove it with **Disconnect** in **Manage models**.
- **Secrets.** The GitHub sign-in, in VS Code's SecretStorage. Remove it with **Disconnect** in Flow's Accounts view. Keys and settings stored by an earlier version of Flow are deleted, unread, when Flow starts.
- **Watches**, in the workspace's storage for Flow: each source's link, how often to check, the last check's short summary and excerpt (secrets removed), a waiting suggestion, the last few small changes, whether it asks first or applies automatically, and its last 20 automatic runs (what changed, what Flow did, when). **Stop watching** removes a watch; **Pause all watches** is kept for every window.
- **What you let Claude do in a folder**: the folders where you answered OK to the auto mode notice or allowed Claude to edit files, and the shell commands you allowed in each. They are kept in the workspace's storage for Flow, never in your repository, and never sent anywhere. See and remove a folder's with **Flow: Forget what Claude may do in this folder**.
- **Usage counts waiting to be sent**, only while sharing is on.
- **Whether Flow told you it found no model**, so that notice shows only once.

To remove everything, disconnect your models and accounts first, then uninstall Flow and delete every folder named `flowcode.flow-code` under your editor's `globalStorage` and `workspaceStorage` folders.

## Questions

Open an issue at https://github.com/itskarantyagi/flow-code-public/issues.
