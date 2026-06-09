# GrantAgent — Claude Desktop download

Public download channel for **`GrantAgent.mcpb`**, the one-click
[MCP Bundle](https://github.com/anthropics/mcpb) for **Claude Desktop**.

> The GrantAgent source repository is private. This repo hosts **only** the
> redistributable Claude Desktop bundle — nothing else.

## Install (Claude Desktop)

1. Download **[`GrantAgent.mcpb`](https://github.com/srdjankrco/grantagent-dist/releases/latest/download/GrantAgent.mcpb)** (latest release).
2. Double-click it, or drag it onto the Claude Desktop window.
3. Claude Desktop prompts for a workspace folder and registers the GrantAgent
   tools. Node.js is **not** required — Claude Desktop supplies its own runtime.

The bundle runs the **local executor** (file-backed proposal / spec / deliverable
workflows on your machine). The hosted knowledge services
(`proposal-knowledge`, `proposal-quality` at `mcp.dunavnet.eu`) use **DunavNET
OAuth** on first use — no data leaves your machine except the explicit review
snapshots you send.

Each release lists the **sha256** of the bundle so you can verify the download.

## Other clients

For **Claude Code, Cursor, VS Code / Copilot, or Codex**, don't use the bundle —
run the public setup CLI instead:

```
npx -y @dunavnet/grantagent-setup@latest
```

## Access

GrantAgent's hosted services require a provisioned **DunavNET account**. The
bundle installs the client side; you authenticate via OAuth on first hosted call.
