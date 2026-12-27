# Changelog

## Unreleased

- **Deep charts with the AI you already use.** Explain is built by an assistant you already have: GitHub Copilot inside Flow, or Cursor's agent, Claude Code, Codex and other MCP assistants in their own chat, drawing through Flow's tools. Boxes appear one by one, and every box is checked against the code before it shows; steps that don't match are left out and listed with the reason. When too many fail, Flow says so and offers another assistant or Fast. The earlier pipeline stays as **Fast**, behind the **Deep | Fast** switch.
- **AI connections.** The Get started page finds the assistants in your editor and sets one up in a click. **Connect** adds Flow's drawing tools to an assistant through its own API or `mcp add` command, or adds one entry to its settings file after you see exactly what changes. **Manage AI connections** connects, disconnects, repairs and picks the default. No new account and no API key.
- **Workflow sources through your MCP servers.** Slack, Jira, Confluence, Figma and Google Docs that aren't shared by link are read only through MCP servers you already set up, with tools that read. Flow no longer keeps a token for any of them: their sign-ins and the `flowcode.google.*` settings are gone, and tokens an earlier version stored are deleted. Posting to Slack and Jira is replaced by **Copy reply** and **Open link**. Docs shared by link still need no sign-in.
- **Optional usage counts.** You can share anonymous counts like "chart built" from the Get started page. Off by default, and off whenever VS Code's telemetry is off. Never code, file names or questions. **Flow: See exactly what is sent** lists every event, and **Flow: Reset usage id** starts a new id. See PRIVACY.md.
- A one-minute **Get started with Flow Code** walkthrough opens after install: Explain code, review a pull request and search beyond this window, each with one button. **Flow: Get started** opens it again.
- For Fast charts, connecting any one AI provider is all the setup Flow needs. With `flowcode.defaultProvider` left alone, Flow uses the provider you connected instead of asking for Google AI; a provider you set yourself is always the one used.
- The README is written for new users: what Flow works with, a quick start, screenshots, a table of what is sent to which service per route and source, and the settings you're most likely to change.
- Marketplace listing: gallery banner, and the AI, Chat and Visualization categories.
- Fixes: the chat's canvas and **Flow: Chart symbols in active file** showed no boxes, and every Flow panel sat 20 px past the right edge of its tab (the chat's **Export** and **Ask** were cut off). Charts now open whole in any panel size, fit again when the panel is resized until you pan or zoom, and the PR header keeps its title readable in a narrow panel.
- Fixes: Symbol search and callers read only code files, so notebooks and data files no longer crowd out your source.
- Fixes: an open workflow board picks up an AI provider you connect in Accounts, so new nodes use it. **Continue (+$5)** at a run's budget now gives the run $5 more instead of stopping after one call. Charting a file with a very long line (minified Vue, Lua, SQL, shell) no longer freezes the editor.
- PR flow diffs work in any language Flow reads, not only the twelve with a built-in parser: a Swift, Scala, Dart, Elixir or Vue PR is charted, with callers found in those languages too. Like Explain, the PR flow asks your installed language extension for each file's symbols first. Charting a file with thousands of declarations or very long lines no longer holds up the editor.
- Fixes: zooming a chart with the + and - buttons is kept when the panel is resized; the fit button fits it again. PR flow diffs no longer read files of a language one at a time when no language server answers for them.
- A commit-msg hook that leaves something other than a text file as the message stops the commit instead of hanging it. Security: an MCP server run from a project's virtualenv, or from a package in a monorepo, asks again after a skill run in that project. **Allow again** now works while a skill run is still going (the server asks once more when it ends). Panning or zooming in a chart's minimap is kept when the panel is resized.
- Fixes: PR flow diffs no longer show unchanged declarations as added or removed when a language server answers for only one side of a file. A chart fits again when the panel goes back to an earlier size after you press the fit button.
- Security: an MCP server you allowed asks again after a skill run in a folder its code comes from, not only when the files its command line names change, so a run that edits the code those files import or a package in `node_modules` cannot start it unasked. The card names what changed when Flow can tell, and **Allow again** starts it in one click.

- Your git hooks now run for every commit and push the workflow board makes, pre-push included, as your own git would. In a folder a skill run changed, Flow never runs them, since they can run code the run wrote. The push question names the hooks it will skip before anything is committed, and offers **Commit in Source Control**, where they run; if you push from Flow anyway, it commits and pushes without them. **Run hooks in terminal** opens a terminal in the repository with the command typed for you to start, leaving out pre-commit, which cannot check a commit already made (the notice says so), and **Learn more** says why.

- Skill runs show their tokens and estimated cost in the run header. A run pauses at its budget (`flowcode.skills.runBudgetUsd`, $5 by default, 0 for no limit) and asks **Continue (+$5)** or **Stop**; it is never ended without asking.
- Windows: where Flow will not write a folder a skill run worked in (no OS sandbox), Undo, Continue, the board's checkout and the PR checkout give one clear message with the steps to do it yourself and **Open Source Control**. When Claude Code's sandbox could not start a run, the chat says so before the next **Run skill**.
- With no Claude Code skills installed (for example in Cursor), typing `/` in the chat says where skills live and links to Claude Code's guide.
- Access setup says that **Search automatically** still asks before searching a source you left off.

- A PR always opens as its flowchart, however many files it changes. Files no box covers (docs, config, tests, code outside the charted steps) are in one **Other changes** box, so nothing is hidden, and if the flow cannot be drawn every file is there. Large boxes list their files 50 at a time, and screen readers hear each file's place in the whole list.
- Flow works with any language. It uses the language extensions you have installed first. Without one, it reads Python, Go, Java, C#, Rust, Ruby, PHP, C, C++ and Kotlin itself, as well as TypeScript and JavaScript, and gives any other file a simpler outline, so Explain, **Flow: Chart symbols in active file** and Discover no longer stop at unsupported files. PR flow diffs chart changes in all twelve languages. Each language's parser loads only when you first open code in it.
- Every integration Flow names shows its real logo (Jira, Confluence, Atlassian, Figma, Google Docs, Slack, GitHub, Glean, Linear, Notion) on the board, in Discover and on chart badges. Letters remain only for sources Flow does not know. The logos and their licences are listed in `THIRD_PARTY_NOTICES.md`.

## 0.9.0 - 2026-12-04

Release readiness and hardening across every feature.

- Marketplace listing: icon, repository, categories (AI, Visualization) and keywords. The README covers setup, the security model, what leaves your machine, settings and limits.
- Faster start: the extension is minified, and the Claude Agent SDK, the MCP SDK and the tree-sitter parser load the first time they are needed instead of at startup. Loading the extension at startup takes about 30% less time.
- Stop buttons on chart panels and the workflow board. Stopping the board also stops its in-flight writes.
- A PR flow diff keeps one 40 second budget from the moment you open it.
- Chat search covers the full text of every chat.
- Skill runs take their PR link only from the command Flow ran, Undo checks everything before it changes anything, and approval commands are redacted wherever they are shown or saved.
- The workflow board finds conflicting values itself and shows each quote's real age.
- Recent PR reviews and saved workflows reopen from the sidebar.
- Errors in background work are reported in the **Flow** output channel instead of being dropped.

## 0.8.0 - 2026-12-01

**H. One chat, one canvas.**

- A chat owns one canvas that builds up in three layers: System, Plan and Run.
- Scrolling back to an earlier answer shows the canvas as it was at that answer.
- Chats are saved per workspace, listed in **Flow: chats**, and can be searched (full text), renamed, pinned, exported to Markdown and deleted.
- A planning answer can be run as a skill, and the plan's boxes fill in as their tasks finish.
- **Flow: New chat** (`Cmd+Alt+L` / `Ctrl+Alt+L`) and the `@flow` participant in VS Code's Chat view.

## 0.7.0 - 2026-11-29

**G. Skill runs as a live flowchart.**

- **Flow: Run a skill…** and skill commands in the chat draw the skill from its `SKILL.md` before anything runs.
- Runs use your own Claude Code inside its OS sandbox, with writes limited to the workspace and no access to GitHub or your remotes.
- Live progress on the map, loop counts, sub-skills and an activity feed tagged by step.
- Approval cards for pushes and pull requests. Flow runs the approved command itself.
- Pause, stop, undo and re-run from a step. Run records are in **Flow: skill runs**.

## 0.6.0 - 2026-11-28

**E. Workflow board upgrades.**

- Brand logos on source nodes.
- Slack and Confluence sources. Jira and Confluence connect with an Atlassian API token, Figma with a personal access token.
- Pasted links are detected as sources, including sources mentioned inside other sources.
- The Requirements step finds conflicting values across sources and asks you to choose.

## 0.5.0 - 2026-11-28

**D. Discover beyond this window.**

- **Access setup** for local folders and detected MCP servers, reopened with **Flow: Manage sources**.
- Questions about code outside this window search only the sources you allowed, with **Allow once** for the rest.
- Read-only MCP tools only, with an audit line for every call in the **Flow** output channel.
- Charts built from search results, with every box tagged by its source.

## 0.4.0 - 2026-11-28

**C. Pull requests as a flowchart diff.**

- **Flow: Open PR as flowchart** shows a PR as added, modified and unchanged boxes, with removed paths marked.
- Changed files behind each box, and before-and-after diffs. Added files open on their own.
- An on-demand AI review whose findings can be staged as PR comments or fixed in your local checkout.

## 0.3.0 - 2026-11-27

**B. From a box to its files and code.**

- Clicking a box lists the files and functions behind it.
- Clicking one opens it at the right line with the block highlighted, with **Back to node** and **Ask about this block** CodeLenses.
- **Rebuild this flowchart** when the code has moved on since the chart was drawn.

## 0.2.0 - 2026-11-27

**A. Explain a system.**

- **Flow: Explain…**, **Flow: Explain selection** and **Flow: Chart symbols in active file**.
- Flowcharts at L1 System, L2 Modules, L3 Functions and Code, built from real symbols and calls and checked against the code.
- Answers with clickable node names and code citations.

## 0.1.0 - 2026-04-06

- Workflow board connecting Jira, Confluence, Figma and Google Docs sources to Code, Custom AI, Review and GitHub steps.
- AI review comments with Fix and Fix All.
- Anthropic, OpenAI and Google AI providers.
