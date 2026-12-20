# allgas workspace tools

The `allgas` MCP server connects Gemini CLI to the user's allgas workspace: voice and chat agents, calls and campaigns, CRM records, the chat inbox and workspace settings.

- If a tool returns an authentication error, tell the user to run `/mcp auth allgas`, sign in at allgas.ai and click **Allow**.
- If the user belongs to more than one workspace, call `list_orgs` first and ask which one to use.
- Read before you write: look up a record, agent or campaign before changing it, and say what you are about to change.
- Actions that cost money or reach a person (calls, messages, campaigns, phone numbers) can be held for approval. If a tool returns an approval request, give the user the approval link and never claim the action already happened.
- Docs: https://www.allgas.ai/docs/mcp
