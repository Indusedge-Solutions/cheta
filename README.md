# Cheta

**Hosted agent memory for coding agents.** Cheta saves your coding agents' sessions to your account and lets any of your agents search them later: in the next session, from another tool, or on another machine.

Status: **alpha**, with a waitlist. Join at <https://cheta.sh/join>.

- Website: <https://cheta.sh>
- Documentation: <https://docs.cheta.sh>
- For LLMs: <https://cheta.sh/llms.txt> and <https://docs.cheta.sh/llms.txt>

> This repository holds no source code. It says what Cheta is, how to install it and where the documentation is.

## What Cheta does

- **Saves every session.** Hooks in your coding agent upload each session as it happens: what you typed, what the agent replied, the commands it ran and what it read. The text is kept as written, not as a summary.
- **Lets the agent search it.** `cheta search` finds the matching parts of earlier sessions by meaning and by keyword, and `cheta fetch` reads one in full. Agents get the same through the local MCP server, `cheta mcp`. Cheta does not add anything to a session by itself: the agent searches when it needs to.
- **One memory for several tools.** Sessions from every tool whose hooks you install go to the same account, so what you worked out in one agent can be found from another.
- **One memory for several machines.** Each machine you sign in on is a device. A device reads its own memories and those of the devices on its read list, so a work laptop never sees your personal memories unless you allow it.
- **Scrubs secrets on your machine.** Secrets that a rule detects are replaced before anything is uploaded. It is a safety net, not a guarantee.

## Install

Linux and macOS (also WSL):

```sh
curl -fsSL https://cheta.sh/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://cheta.sh/install.ps1 | iex
```

Then sign in, install the hooks and search:

```sh
cheta login
cheta hooks install          # Claude Code; add --harness <name> for another tool
cheta search staging database
```

To let an agent search, add Cheta to the tool as an MCP server:

```json
{"command": "cheta", "args": ["mcp"]}
```

Cheta runs on Linux, macOS and Windows (amd64 and arm64). You need an approved account to save and search. Full steps: [Install](https://docs.cheta.sh/install), [Sign in](https://docs.cheta.sh/sign-in), [Capture sessions](https://docs.cheta.sh/hooks), [MCP server](https://docs.cheta.sh/mcp).

## Supported tools

| Tool | Status |
|---|---|
| Claude Code | Tested. Runs with Cheta's hooks every day on Linux. Not confirmed end to end on Windows. |
| OpenAI Codex CLI | Tested end to end. |
| GitHub Copilot CLI | Partly tested, against a recording of the real tool. |
| VS Code Copilot Chat | Built, not run with the real tool. |
| Cursor | Built, not run with the real tool. |
| Google Antigravity | Built, not run with the real tool. |

Chat apps (claude.ai and ChatGPT) can search the same memory through the [hosted connector](https://docs.cheta.sh/connector). A connection from the real apps has not been confirmed yet.

## Common questions

- [How do I give a coding agent memory across sessions?](https://docs.cheta.sh/agent-memory-across-sessions)
- [How do I use the same agent memory on several machines?](https://docs.cheta.sh/agent-memory-across-machines)
- [How do I give Claude Code a memory of earlier sessions?](https://docs.cheta.sh/claude-code-memory)
- [Does it work with GitHub Copilot?](https://docs.cheta.sh/copilot-memory)
- [Are API keys and passwords in my sessions uploaded?](https://docs.cheta.sh/secrets-in-sessions)

## Privacy

Cheta is a hosted service: what the hooks capture is sent to your Cheta account. Read [What is uploaded](https://docs.cheta.sh/what-is-uploaded) and [Secret scrubbing](https://docs.cheta.sh/scrubbing) before you install the hooks, and [Privacy](https://cheta.sh/privacy) for where it is kept. You can delete what a machine saved with `cheta forget`.

## Contact

<hello@cheta.sh>

© 2026 IndusEdge
