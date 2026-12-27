# Flow Code privacy policy

Flow Code ("Flow") is an extension for VS Code, Cursor and other editors that draws flowcharts of your code. This page says what Flow sends, where it goes, what it keeps on your computer, and how to turn things off.

## Flow has no server for your code

Your code and your questions go only to the AI you pick, under that AI's own terms, and to the MCP servers you allow. Flow never sends them to us.

- **Copilot inside Flow.** The files Flow reads to answer go to your model's provider through VS Code: GitHub for Copilot, or the provider of a model you added with your own key.
- **An assistant in its own chat** (such as Cursor's agent, Claude Code or Codex). The assistant reads with its own tools and sends what it reads to its vendor, as when you use it directly. Flow's drawing tools run on your computer over a local pipe, with no network listener.
- **A command line agent.** The files it reads go to that agent's vendor, with the sign-in you already have.
- **A task you hand to your assistant** (a fix, a reply to a review comment, a workflow board step). The task and its inputs go to that assistant and its vendor, as when you use it directly. Flow removes recognised secrets from the inputs first. Flow holds no AI key of its own.
- **Pull requests** are read from GitHub with VS Code's own GitHub sign-in.
- **Discover** sends search terms, never code from the open window, to the MCP servers you allowed.

## Secret files

Flow never quotes, displays, stores or sends the content of `.env` and similar files (such as `.env.*`, `*.pem`, `*.key`, SSH keys like `id_rsa*` and `id_ed25519*`, `.npmrc`, `.netrc`, `.git-credentials`, `credentials.json` and `.aws/credentials`). An assistant that reads with its own tools may still see them, as when you use it directly.

## MCP servers

Flow uses the MCP servers you already set up, only after you agree, calls only tools that read, and never reads, stores or logs your tokens. These are the servers in your editor or agent's own settings. Tokens in those settings go only to that server's own process or connection.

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
| `chart.built` | When a chart is finished | `mode`, `assistant`, `route`, `level`, `source`, `outcome`, `duration`, `boxes`, `firstBox` |
| `chart.dropped` | When the check left steps out of a chart | `dropped`, `reason` |
| `chart.reviewed` | When another assistant reviews a chart | `assistant`, `reviewer`, `outcome` |
| `chart.struggled` | When a chart shows the trouble banner | `assistant`, `modelFamily`, `failureRatio` |
| `feature.used` | When you use a feature | `feature` |
| `error.shown` | When Flow shows an error | `category` |

**Flow: See exactly what is sent** shows every value each field can take, and the events waiting to be sent right now.

### Reset or turn off

- **Flow: Reset usage id** makes a new random id and deletes the events still waiting.
- Turning sharing off (the Get started toggle, `flowcode.usage.share`, or VS Code's telemetry setting) deletes the id and the events waiting. Turning it on again makes a new id.

## What Flow keeps on your computer

- **Charts and chat history**, in your editor's storage for Flow. Delete chats with **Delete** or **Delete all chats** in Flow's chat list.
- **Tasks waiting for your assistant**, and workflow board runs waiting on one, with secrets removed, in the workspace's storage for Flow, so they pick up again after a reload. They are removed when the task ends.
- **AI connections.** The `flow` entry Connect added to an assistant's settings. Remove it with **Disconnect** in **Manage AI connections**.
- **Secrets.** The GitHub sign-in, in VS Code's SecretStorage. Remove it with **Disconnect** in Flow's Accounts view. AI keys stored by an earlier version of Flow are deleted, unread, when Flow starts.
- **Usage counts waiting to be sent**, only while sharing is on.

To remove everything, disconnect your AI connections and accounts first, then uninstall Flow and delete every folder named `flowcode.flow-code` under your editor's `globalStorage` and `workspaceStorage` folders.

## Questions

Open an issue at https://github.com/itskarantyagi/flow-code-public/issues.
