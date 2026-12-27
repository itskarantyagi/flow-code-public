# Security policy

Flow reads your code, starts MCP servers you allow, and hands tasks to your own AI assistant, so security reports matter a lot to us.

## Reporting a problem

Please **don't open a public issue**. Report it privately through GitHub:
[Report a vulnerability](https://github.com/itskarantyagi/flow-code-public/security/advisories/new).

Include the Flow version, editor, operating system, and the steps to show the problem. Please don't include real tokens or private code; a made-up example is enough.

We'll reply as soon as we can, keep you updated while we fix it, and credit you in the CHANGELOG if you'd like.

## Supported versions

Only the latest release on the Visual Studio Marketplace and Open VSX gets fixes.

## Especially interesting

- A token or secret reaching a log, the Output channel, a chart, a prompt, usage counts or a URL.
- A task reaching your assistant without you pressing Send, or carrying a secret Flow should have removed.
- An MCP server or tool starting or being called without your approval.
- Flow's local drawing pipe accepting a connection it shouldn't.
