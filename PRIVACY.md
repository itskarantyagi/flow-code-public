# Flow Code privacy policy

Flow Code ("Flow") is an extension for VS Code, Cursor and other editors that draws flowcharts of your code. This page says what Flow sends, where it goes, what it keeps on your computer, and how to turn things off.

## Flow has no server for your code

Your code and your questions go only to the AI you pick, under that AI's own terms. Flow never sends them to us.

- **Copilot inside Flow.** The files Flow reads to answer go to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key. That covers what Flow looks up for the model: file text, search hits, folder and file names, symbol names, a short map of the folder with each question (folder names with file counts, entry point paths and facts from the manifest such as the package name), and for a file's history the commit dates, subjects and author names. Flow never sends an author's email address, never reads a secret file such as `.env` for the model, and removes recognised secrets (tokens, private keys, passwords in URLs) from the lines it does send.
- **An assistant in its own chat** (such as Cursor's agent, Claude Code or Codex). The assistant reads with its own tools and sends what it reads to its vendor, as when you use it directly. When it asks Flow where a name is defined, called or used, Flow answers with file paths, line numbers and the text of those lines. Flow's drawing tools run on your computer over a local pipe, with no network listener.
- **Claude Code inside Flow.** When the `claude` command line is installed and signed in, Flow runs it in the background on your computer and shows the answer in Flow's chat. Your question and what Flow looks up for it (the same list as above) go to Anthropic, or to the provider your Claude Code is set up to use, with the sign-in Claude Code already has. Flow never reads, stores or passes that sign-in or any key. A chart run has no tool but Flow's read and drawing tools, loads no other MCP server, and uses your own Claude Code settings but not the repository's. Without the command line, Flow uses Claude Code's own chat, as in the line above.
- **A command line agent.** The files it reads go to that agent's vendor, with the sign-in you already have. What Flow looks up for it (the same list as above) goes there too. A chart run loads Flow's tools only. A run under the agent's own permissions (a plan, Discover, a source check, a question with links, a task) loads the agent's own settings; with Gemini CLI that can include MCP servers named in the repository's own `.gemini/settings.json`, depending on Gemini CLI's own folder trust settings.
- **A task you hand to your assistant** (a fix, a reply to a review comment, a workflow board step). The task and its inputs go to that assistant and its vendor, as when you use it directly. Flow removes recognised secrets from the inputs first. Flow holds no AI key of its own.
- **Pull requests** are read from GitHub with VS Code's own GitHub sign-in.
- **Discover** sends your question to your AI. Your AI searches with its own tools and MCP servers, as when you use it directly, and tells Flow what it found. Flow itself contacts no other source.
- **The source check.** Before a plan or a Search other sources chart is shown, its sources are checked again. Flow sends the question and the quoted notes from your links to the same AI that drew the chart, in a new session, and to no one else. A different assistant receives them only if you set `flowcode.factCheck.verifier` to `ask` and pick that assistant when Flow asks; Flow names what it sends before you pick, remembers the pick for that workspace, and goes back to the same AI when you set `same` again. Only your user setting counts, so a repository cannot change it.
- **Questions with links** send your question and the links in it to the AI you picked, or your default; if that is Copilot inside Flow, which cannot open links, to another assistant you have connected, and the answer names it. Your AI reads each link with its own tools and sign-ins, as when you use it directly, and tells Flow the passages it used. Flow shows those under the answer and keeps them in the chat on your machine. Flow itself opens no link.
- **Plans from links** send your message and the links in it to the AI you picked, or your default. Your AI reads each link with its own tools and sign-ins, as when you use it directly. Executing a plan is a task like the ones above; when it is asked for from your assistant's chat, Flow first asks you to confirm in the editor.
- **Workflow board sources** (Slack, Jira, Confluence, Figma, Google Docs) are read by your AI with its own tools, as a task. Google Docs shared by link are fetched by Flow from Google with no sign-in.
- **Watched sources.** When you turn on Watch for changes on a link, Flow asks your AI to check that source on the schedule you set, only while your editor is open, as a task like the ones above. Your AI reads it with its own tools; Flow keeps a short summary and excerpt of the last check to compare with the next one. Nothing runs until you press Allow, and replies are drafts you copy yourself. If you reply "allow" in your assistant's chat instead, Flow starts nothing in Restricted Mode or while watches are paused, and before it runs a board again it asks you to confirm in a dialog of its own that names the board, because a board's steps can change files. A reply in a chat is never that confirmation.

## Secret files

Flow never quotes, displays, stores or sends the content of `.env` and similar files (such as `.env.*`, `*.pem`, `*.key`, SSH keys like `id_rsa*` and `id_ed25519*`, `.npmrc`, `.netrc`, `.git-credentials`, `credentials.json` and `.aws/credentials`). An assistant that reads with its own tools may still see them, as when you use it directly.

## Your AI's access

Flow asks for no access of its own. It uses exactly what your AI can already reach, with your AI's own tools, MCP servers and sign-ins, and never stores or logs their tokens. Flow doesn't start your MCP servers or sign in to your tools; your AI does, under its own settings and permissions. When Connect adds Flow to an assistant's settings file, it changes only Flow's own entry.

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
| `assistant.detected` | When Flow looks for assistants | `found`, `connected`, `routes` |
| `assistant.connected` | When you connect an assistant | `assistant`, `route`, `outcome`, `method` |
| `assistant.disconnected` | When you disconnect an assistant | `assistant`, `route` |
| `chart.built` | When a chart or a written answer is finished | `mode`, `assistant`, `route`, `level`, `source`, `outcome`, `duration`, `boxes`, `firstBox` |
| `chart.dropped` | When the check left steps out of a chart | `dropped`, `reason` |
| `chart.reviewed` | When another assistant reviews a chart | `assistant`, `reviewer`, `outcome` |
| `chart.struggled` | When a chart shows the trouble banner | `assistant`, `modelFamily`, `failureRatio` |
| `feature.used` | When you use a feature | `feature` |
| `error.shown` | When Flow shows an error | `category` |
| `watch.added` | When you turn on Watch for changes | `source`, `origin`, `interval` |
| `watch.removed` | When you stop watching a source | `origin` |
| `watch.checked` | When a check of a watched source ends | `result` |
| `watch.answered` | When you answer a watch suggestion | `answer` |

**Flow: See exactly what is sent** shows every value each field can take, and the events waiting to be sent right now.

### Reset or turn off

- **Flow: Reset usage id** makes a new random id and deletes the events still waiting.
- Turning sharing off (the Get started toggle, `flowcode.usage.share`, or VS Code's telemetry setting) deletes the id and the events waiting. Turning it on again makes a new id.

## What Flow keeps on your computer

- **Charts and chat history**, in your editor's storage for Flow. Delete chats with **Delete** or **Delete all chats** in Flow's chat list.
- **Tasks waiting for your assistant**, and workflow board runs waiting on one, with secrets removed, in the workspace's storage for Flow, so they pick up again after a reload. They are removed when the task ends.
- **AI connections.** The `flow` entry Connect added to an assistant's settings. Remove it with **Disconnect** in **Manage AI connections**.
- **Secrets.** The GitHub sign-in, in VS Code's SecretStorage. Remove it with **Disconnect** in Flow's Accounts view. Keys and settings stored by an earlier version of Flow are deleted, unread, when Flow starts.
- **Watches**, in the workspace's storage for Flow: each source's link, how often to check, the last check's short summary and excerpt (secrets removed), a waiting suggestion and the last few small changes. **Stop watching** removes a watch; **Pause all watches** is kept for every window.
- **Usage counts waiting to be sent**, only while sharing is on.
- **Whether Flow told you it found no AI**, so that notice shows only once.

To remove everything, disconnect your AI connections and accounts first, then uninstall Flow and delete every folder named `flowcode.flow-code` under your editor's `globalStorage` and `workspaceStorage` folders.

## Questions

Open an issue at https://github.com/itskarantyagi/flow-code-public/issues.
