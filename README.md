# allgas MCP server

Run your [allgas](https://www.allgas.ai) workspace from any AI assistant: voice and chat agents, calls and campaigns, CRM records, the chat inbox and settings.

- **Server URL:** `https://mcp.allgas.ai/mcp`
- **Transport:** Streamable HTTP. There is nothing to run locally.
- **Sign-in:** OAuth. Your assistant opens our sign-in page; you pick the workspaces and what the assistant may do, then click **Allow**. There is no key to copy.
- **Official MCP Registry name:** `ai.allgas/mcp`

This repository holds the setup guide and the Gemini CLI extension. It contains no server code and stores no keys.

## What it can do

| Area | Examples |
|---|---|
| Agents | Read voice and chat agents, create and edit drafts. Only a person publishes an agent, in the dashboard. |
| Calls and campaigns | Read calls and results, place calls, start calling campaigns. |
| CRM | Search records, add notes and follow-ups, create records, move stages. |
| Chat inbox | Read conversations and contacts, send messages. |
| Workspace | List your workspaces, read settings, see what is waiting for approval. |

A tool appears only if you granted the access it needs. The full list is in the [docs](https://www.allgas.ai/docs/mcp).

## Connect

### VS Code (GitHub Copilot agent mode)

Run **MCP: Add Server**, choose **HTTP**, paste `https://mcp.allgas.ai/mcp` and name it `allgas`. Or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "allgas": { "type": "http", "url": "https://mcp.allgas.ai/mcp" }
  }
}
```

VS Code opens your browser to sign in.

### Claude

Open **Customize → Connectors**, click **+**, choose **Add custom connector** and paste `https://mcp.allgas.ai/mcp`.

### Claude Code

```bash
claude mcp add --transport http allgas https://mcp.allgas.ai/mcp
```

Then run `/mcp`, pick `allgas` and sign in.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "allgas": { "url": "https://mcp.allgas.ai/mcp" }
  }
}
```

### Gemini CLI

Install the extension in this repository:

```bash
gemini extensions install https://github.com/allgas-ai/allgas-gemini-extension
```

Start `gemini` and run `/mcp auth allgas` to sign in. Then try `/allgas:start`.

Or add only the server:

```bash
gemini mcp add --transport http allgas https://mcp.allgas.ai/mcp
```

## Try it

- "List my workspaces."
- "Show yesterday's calls and what came out of them."
- "Find the CRM record for Asha and add a note."
- "Draft a voice agent that books clinic appointments."

## Safety

- The assistant acts as you, with your role. It can't do anything you couldn't do in the dashboard.
- The access you grant narrows that further.
- Actions that cost money or reach a person, such as placing a call, sending a message or starting a campaign, can be held until someone in your organization approves them in the dashboard.
- Disconnect an app any time in allgas, under **Settings → AI assistants → Connected apps**.

## Links

- Docs: https://www.allgas.ai/docs/mcp
- Privacy: https://www.allgas.ai/privacy
- Terms: https://www.allgas.ai/terms
- Support: support@allgas.ai

## License

MIT, for the files in this repository.
